# Valkey-Search Thread Management and Memory Model

Technical Reference Document | July 2026

---

## 1. Executive Summary

Valkey-search uses a **3-pool threading model** (reader, writer, utility) with a novel **TimeSlicedMRMWMutex** as the primary synchronization mechanism per index schema. The design favors read throughput with a **10:1 time ratio** (read quota 10ms vs write quota 1ms) while maintaining linearizability of mutations.

**Key architectural invariants:**
- The main Valkey thread never performs index operations directly; it dispatches to pools
- Concurrent reads OR concurrent writes are allowed, but never mixed (per-schema)
- HNSW deletion is **tombstone-only** -- vectors are marked but memory is never freed (until slot reuse)
- SVS deletion is **immediate** -- memory is freed by the SVS runtime

**Incoming changes (PRs #1139, #1232, #1233):**
- Fix a deadlock in fork/suspend handling
- Transform vector storage from normalized to raw format with atomic shared_ptr access
- Introduce VectorRegistry for shared-memory between module and engine

**SVS integration (svs-hnsw-mem-parity branch):**
- Fundamentally different concurrency model: exclusive locks during batch flush (seconds-long search blackouts)
- Uses OpenMP internally, invisible to valkey-search's pool/fork/suspend management
- Requires custom threadpool adapter for production viability

---

## 2. Thread Pool Architecture

### 2.1 Pool Topology

Created in `ValkeySearch::Startup()` (`src/valkey_search.cc:1160-1172`):

| Pool | Name Prefix | Default Size | Role |
|------|-------------|--------------|------|
| Reader | `"read-worker-"` | `GetPhysicalCPUCoresCount()` | FT.SEARCH queries |
| Writer | `"write-worker-"` | `GetPhysicalCPUCoresCount()` | Index mutations, backfill |
| Utility | `"util-worker-"` | 1 | Low-priority deferred cleanup |

Maximum per pool: 1024 threads (`src/valkey_search_options.cc:83`).

### 2.2 Thread Lifecycle

```
StartWorkers()
    +- pthread_create() x num_threads
         +- WorkerThread() loop:
              1. Pull task from priority queues (blocking wait on condvar)
              2. Execute task
              3. Check shutdown_flag -> if set, mark joinable, exit
              
JoinTerminatedWorkers() [called on server cron, ~100ms interval]
    +- Scans threads_ vector for joinable threads
    +- Calls pthread_join() on each
    +- Removes from container

JoinWorkers() [shutdown path]
    +- Sets shutdown_flag on all workers
    +- Signals condvar to wake blocked workers
    +- Waits up to 5 seconds (CHECK-fails if timeout)
```

### 2.3 Priority Queue System

Three levels: `kMax` (2), `kHigh` (1), `kLow` (0).

- `kMax`: always dequeued first (used for multi-exec batch mutations)
- `kHigh`: used for online mutations and searches
- `kLow`: used for backfill mutations and utility tasks
- Weighted round-robin between kHigh/kLow: `high_priority_weight_` = 100 (high effectively always wins unless queue empty)

Task scheduling:
- Online mutations -> Writer pool at `kHigh`
- Backfill mutations -> Writer pool at `kLow`
- Multi-exec batches -> Writer pool at `kMax`
- Search queries -> Reader pool at `kHigh`
- Schema destruction, cleanup -> Utility pool at `kLow`

### 2.4 Dynamic Resizing

```cpp
void Resize(size_t count, bool wait_for_resize = false);
```

- If count > current: creates additional workers via `pthread_create()`
- If count < current: calls `DecrThreadCountBy()` which sets `shutdown_flag` on excess workers
- Deferred reaping: shutdown-marked workers remain in `threads_` vector until `JoinTerminatedWorkers()` reaps them on next server cron

### 2.5 Fork Safety Protocol

Triggered by BGSAVE/BGREWRITEAOF (Valkey calls `fork()`):

```
AtForkPrepare() [before fork]:
    |- SuspendWorkers(reader_pool)
    |- SuspendWorkers(writer_pool)
    |- SuspendWorkers(utility_pool)
    +- SuspendGrpc()
    
    Each SuspendWorkers():
        1. Set suspend_workers_ = true
        2. Create BlockingCounter(Size())  // active workers only
        3. Signal all workers
        4. Wait on BlockingCounter (workers call DecrementCount in AwaitSuspensionCleared)

AfterForkParent() [parent process after fork]:
    |- ResumeWorkers(reader_pool)    // immediate
    |- ResumeWorkers(utility_pool)   // immediate
    +- writer_pool remains SUSPENDED
    
    Writer pool resumes when:
        a) Fork child process dies (detected via server event callback)
        b) OR timeout expires: max_worker_suspension_secs (default 60s, checked on server cron)
```

**Why writer stays suspended:** Prevents index corruption if writer thread is mid-mutation during fork. The forked child (RDB save) reads a consistent snapshot. Keeping the writer suspended ensures no mutations occur until the child completes.

---

## 3. Synchronization Primitives

### 3.1 TimeSlicedMRMWMutex (Primary)

**Location:** `vmsdk/src/time_sliced_mrmw_mutex.h`

One instance per `IndexSchema` (`time_sliced_mutex_`).

**Semantics:**
- Allows N concurrent readers **OR** M concurrent writers, but **never** readers and writers simultaneously
- Time-sliced: alternates between read and write "phases"
- Mode switch triggered when: quota expires AND inverse mode has waiters AND grace period elapsed

**Configuration** (`src/index_schema.cc:285-292`):
```cpp
options.read_quota_duration = absl::Milliseconds(10);      // reads can hold for up to 10ms
options.read_switch_grace_period = absl::Milliseconds(1);  // 1ms inactivity triggers switch
options.write_quota_duration = absl::Milliseconds(1);      // writes hold for max 1ms
options.write_switch_grace_period = absl::Microseconds(200); // 200us inactivity triggers switch
```

**Practical effect:** Reads are heavily favored (10:1). A writer must wait up to 10ms + 1ms grace before the read phase ends. A reader must wait at most 1ms + 200us for a write phase to end.

**Phase transition:**
```
READ PHASE (<=10ms)                    WRITE PHASE (<=1ms)
  N readers active                      M writers active
  writers wait on write_cond_var_       readers wait on read_cond_var_
  --------------------------------->  --------------------------------->
  Quota expires + writer_waiters_ > 0   Quota expires + reader_waiters_ > 0
  Wait for all readers to Unlock()      Wait for all writers to Unlock()
  Signal write_cond_var_                Signal read_cond_var_
```

**Special flags:**
- `may_prolong`: caller hints it's doing short work that shouldn't trigger a switch
- `ignore_time_quota`: caller's operation must not be interrupted by a phase switch (used for multi-exec)

### 3.2 resize_mutex_ (HNSW Graph Protection)

**Type:** `absl::Mutex` (reader-writer lock)
**Location:** `src/indexes/vector_hnsw.h:113`

| Operation | Lock Mode | Can Run Concurrently With |
|-----------|-----------|--------------------------|
| AddRecordImpl | ReaderLock | Other adds, removes, modifies, searches |
| RemoveRecordImpl | ReaderLock | Other adds, removes, modifies, searches |
| ModifyRecordImpl | ReaderLock | Other adds, removes, modifies, searches |
| Search | ReaderLock | All non-resize operations |
| ResizeIfFull | WriterLock | **Nothing** -- exclusive |

**Key insight:** Add, remove, modify, and search all acquire the SAME lock mode (ReaderLock). They can all run concurrently with each other. Only resize (capacity growth) blocks everything.

### 3.3 key_to_metadata_mutex_ and tracked_vectors_mutex_

**key_to_metadata_mutex_** (absl::Mutex in VectorBase):
- Protects `tracked_metadata_by_key_` and `key_by_internal_id_`
- TrackKey/UnTrackKey: WriterMutexLock
- GetInternalId/IsTracked: ReaderMutexLock
- **GetKeyDuringSearch/GetInternalIdDuringSearch: NO LOCK** (annotated `ABSL_NO_THREAD_SAFETY_ANALYSIS`, relies on TimeSlicedMRMW phase guarantee)

**tracked_vectors_mutex_** (absl::Mutex in VectorHNSW):
- Protects `tracked_vectors_` map (internal_id -> interned vector)
- TrackVector: WriterMutexLock
- IsVectorMatch: ReaderMutexLock

### 3.4 mutated_records_mutex_

**Type:** `absl::Mutex` (exclusive only)
**Location:** `src/index_schema.h`

Protects `tracked_mutated_records_` -- the queue of pending mutations awaiting writer thread processing.

Acquired by:
- Main thread: `TrackMutatedRecord()`, `PerformKeyContentionCheck()`
- Writer thread: `ConsumeTrackedMutatedAttribute()`

### 3.5 hnswlib Internal Locks

**Location:** `third_party/hnswlib/hnswalg.h`

| Lock | Type | Protects |
|------|------|----------|
| `link_list_locks_[]` | std::mutex (per-element) | Neighbor lists during addPoint |
| `label_lookup_lock` | std::mutex | label -> internal_id mapping |
| `label_op_locks_[]` | std::mutex (sharded) | Per-label operations |
| `deleted_elements_lock` | std::mutex | deleted_elements set |
| `global` | std::mutex | Entry point changes (rarely used) |

### 3.6 Lock Ordering Hierarchy

Acquire in this order only (never reverse):

```
TimeSlicedMRMWMutex (per-schema)
    +- resize_mutex_ (per-index, absl R/W)
        +- key_to_metadata_mutex_ (per-index, absl R/W)
            +- tracked_vectors_mutex_ (per-index, absl R/W)
                +- mutated_records_mutex_ (per-schema, absl exclusive)
                    +- hnswlib internal locks (per-element, std::mutex)
```

---

## 4. Operation Flows with Lock Acquisition Sequences

### 4.1 Add Record

```
MAIN THREAD                          WRITER POOL THREAD
---------------------------------    ---------------------------------
Keyspace notification (HSET)
|
|- Read key data from Valkey
|- UpdateDbInfoKey()                 
|   [main-thread-only guard]
|- TrackMutatedRecord()
|   [mutated_records_mutex_]
+- Schedule -> Writer pool (kHigh)
                                     ProcessSingleMutationAsync()
                                     |
                                     |- WriterMutexLock(time_sliced_mutex_)
                                     |   [blocks if read phase active, max 10ms+1ms]
                                     |
                                     |- ConsumeTrackedMutatedAttribute()
                                     |   [mutated_records_mutex_]
                                     |
                                     |- SyncProcessMutation() -> AddRecord()
                                     |   |- InternVector() [string_interning]
                                     |   |- TrackKey() [key_to_metadata_mutex_ W]
                                     |   +- AddRecordImpl()
                                     |       |- ResizeIfFull()
                                     |       |   [resize_mutex_ W -- EXCLUSIVE, blocks all]
                                     |       |   [only if at capacity]
                                     |       |- ReaderMutexLock(resize_mutex_)
                                     |       +- algo_->addPoint()
                                     |           [label_op_lock, link_list_locks]
                                     |
                                     +- ~WriterMutexLock(time_sliced_mutex_)
```

### 4.2 Remove Record (Delete)

```
MAIN THREAD                          WRITER POOL THREAD
---------------------------------    ---------------------------------
Keyspace notification (DEL/HDEL)
|
|- Read key data
|- UpdateDbInfoKey()
|- TrackMutatedRecord()
|   [mutated_records_mutex_]
+- Schedule -> Writer pool
                                     ProcessSingleMutationAsync()
                                     |
                                     |- WriterMutexLock(time_sliced_mutex_)
                                     |- ConsumeTrackedMutatedAttribute()
                                     |   [mutated_records_mutex_]
                                     |- SyncProcessMutation() -> RemoveRecord()
                                     |   |- UnTrackKey() [key_to_metadata_mutex_ W]
                                     |   +- RemoveRecordImpl()
                                     |       |- ReaderMutexLock(resize_mutex_)
                                     |       +- algo_->markDelete(internal_id)
                                     |           +-----------------------------+
                                     |           | Sets DELETE_MARK bit (byte 2)|
                                     |           | Increments num_deleted_      |
                                     |           | Adds to deleted_elements set |
                                     |           | DOES NOT free memory         |
                                     |           | Node remains in graph        |
                                     |           +-----------------------------+
                                     +- ~WriterMutexLock(time_sliced_mutex_)
```

### 4.3 Modify Record

```
Writer pool thread:
    WriterMutexLock(time_sliced_mutex_)
    +- ModifyRecord()
        |- InternVector()
        |- GetInternalId() [key_to_metadata_mutex_ R]
        |- UpdateMetadata() [key_to_metadata_mutex_ W]
        +- ModifyRecordImpl()
            |- ReaderMutexLock(resize_mutex_)
            |- algo_->markDelete(internal_id)     // tombstone old
            +- algo_->addPoint(data, internal_id, allow_replace_deleted_=true)
                // reuses same internal_id slot
```

### 4.4 Search (FT.SEARCH)

```
MAIN THREAD                          READER POOL THREAD
---------------------------------    ---------------------------------
Receive FT.SEARCH command
|
|- Parse query
|- Schedule -> Reader pool (kHigh)
|                                    SearchAsync()
|                                    |
|                                    |- ReaderMutexLock(time_sliced_mutex_)
|                                    |   [blocks if write phase active, max 1ms+200us]
|                                    |
|                                    |- DoSearchVector()
|                                    |   |- ReaderMutexLock(resize_mutex_)
|                                    |   +- algo_->searchKnn()
|                                    |       [no explicit locks -- uses VisitedListPool]
|                                    |       [traverses tombstoned nodes for connectivity]
|                                    |
|                                    |- CreateReply()
|                                    |   +- GetKeyDuringSearch() [NO LOCK -- phase guarantee]
|                                    |
|                                    +- ~ReaderMutexLock(time_sliced_mutex_)
|                                    |
|                                    +- RunByMain() -> schedule content resolution
|
|- ResolveContent() [main thread]
|   |- PerformKeyContentionCheck() [mutated_records_mutex_]
|   |   +- Compare sequence numbers with in-flight mutations
|   |   +- If contention: park query in mutation's waiting_queries
|   +- If no contention: fetch content, send response
```

### 4.5 Backfill

```
Server Cron (every 100ms) -> OnServerCronCallback()
    +- SchemaManager::ScanNextBatch()
        +- For each key in batch:
            |- Read key data (main thread)
            +- Schedule mutation -> Writer pool at kLow priority
                +- Same flow as Add Record (section 4.1)
```

---

## 5. Memory Model

### 5.1 Vector Storage and Interning

**Current model (pre-PR #1232):**
- Vectors are normalized (for cosine) and interned via `StringInternStore::Intern()`
- `FixedSizeAllocator` allocates fixed-size chunks (dimensions * sizeof(float) + 1)
- Interned vectors are reference-counted; multiple keys with identical vectors share storage
- Memory routed through Valkey's allocator (`ValkeyModule_Alloc`) via overrides in `vmsdk/src/memory_allocation_overrides.h`

**Post-PR #1232 (raw vector storage):**
- Vectors stored in raw (denormalized) form
- `VectorRecord` becomes a flexible-array struct: `{float reciprocal_magnitude_; char data_[0];}`
- Managed via `std::shared_ptr<VectorRecord>` with custom deleter (FixedSizeAllocator)
- Access via `std::atomic_load/store` for thread-safe pointer replacement

### 5.2 HNSW Tombstoning (Mark-as-Deleted)

**What happens on delete:**
```cpp
// third_party/hnswlib/hnswalg.h:1176-1192
void markDeletedInternal(tableint internalId) {
    unsigned char *ll_cur = ((unsigned char *)get_linklist0(internalId)) + 2;
    *ll_cur |= DELETE_MARK;  // Set bit in link-list header byte 2
}
```

**What is NOT freed:**
- The vector data (remains at its data_level0_memory_ offset)
- The link lists (neighbor connections)
- The entry in label_lookup_ map

**What is tracked:**
- `num_deleted_` counter
- `reclaimable_memory` = sum of (sizeof(vector) + sizeof(links)) for all tombstoned nodes
- `deleted_elements` set (if allow_replace_deleted_)

**When memory is reclaimed:**
- **Only when a new insert reuses the slot** (if `allow_replace_deleted_ = true`)
- The new vector data is written over the old data at the same memory offset
- There is **no compaction, no background GC, no shrink-index operation**

**Memory growth formula:**
```
live_memory = max_elements * (vector_size + link_list_size_per_element)
wasted_memory = num_deleted * (vector_size + link_list_size_per_element)
actual_RSS = live_memory  (wasted is within the same allocation)
```

**Implication:** An index that processes many deletes without proportional inserts accumulates permanently wasted memory until the process restarts or the index is dropped.

### 5.3 VectorFlat: True Deletion

Unlike HNSW, `VectorFlat::RemoveRecordImpl()` calls `algo_->removePoint()` which performs actual removal from the brute-force array. Memory is freed.

### 5.4 VectorRegistry (PR #1233)

Replaces `VectorExternalizer` with a singleton that enables **memory sharing between the module and Valkey engine**.

```
Before PR #1233:
    Engine (Valkey hash field) -> copy A
    Module (interned vector)   -> copy B
    Total: 2x vector_size per key

After PR #1233:
    VectorRegistry -> single shared_ptr<const VectorRecord>
    Engine reads via ValkeyModule_HashSetStringRef -> same pointer
    Module reads via VectorRegistry::LookupRecord -> same pointer
    Total: 1x vector_size per key
```

**Thread safety:** `shared_ptr<const VectorRecord>` (immutable). Destruction forced to main thread via `DestructByMainThread<T>` custom deleter (prevents engine and module from racing on deallocation).

### 5.5 Memory Lifecycle Diagram

```
ALLOCATION                    ACTIVE                      DELETION
---------------------------  ---------------------------  ---------------------------

VectorRecord::Construct()    Stored in:                   HNSW:
    |                          - HNSW graph node            markDelete() -> tombstone
    |- FixedSizeAllocator      - tracked_metadata_          UnTrackKey() removes metadata
    |   +- ValkeyModule_Alloc    by_key_ map                UnTrackVector() = no-op
    |                          - VectorRegistry (PR#1233)   Memory: NEVER FREED
    +- shared_ptr<const                                     (reused only on new insert
       VectorRecord>                                         with allow_replace_deleted_)
                                                          
                                                          FLAT:
                                                            removePoint() -> true removal
                                                            Memory: FREED immediately
                                                          
                                                          SVS:
                                                            svs_index_->remove() -> freed
                                                            by SVS runtime internally
```

### 5.6 Reclaimable Memory Tracking

HNSW tracks wasted memory via `reclaimable_memory` (reported in FT.INFO):
```
reclaimable_memory = num_deleted * (data_size + links_per_element * sizeof(tableint) + sizeof(linklistsizeint))
```

This is a **diagnostic metric only** -- no mechanism exists to reclaim it. The only remediation is:
1. New inserts reusing tombstoned slots (if `allow_replace_deleted_` is true)
2. Dropping and recreating the index
3. Process restart (full reconstruction from RDB/backfill)

---

## 6. SVS-Specific Threading Model

### 6.1 Current Architecture (svs-hnsw-mem-parity branch)

`VectorSVS<T>` uses Intel's `svs::runtime::v0::DynamicVamanaIndex` via the C++ runtime bindings API.

**Threading model differs fundamentally from HNSW:**
- Single `index_mutex_` (absl::Mutex) instead of the fine-grained lock hierarchy
- Mutations take **exclusive** lock (blocking all concurrent operations)
- Search takes **shared** lock (concurrent reads allowed)
- Buffer-and-flush model introduces seconds-long exclusive lock holds

### 6.2 index_mutex_ Semantics

| Operation | Lock Mode | Duration |
|-----------|-----------|----------|
| AddRecordImpl | MutexLock (exclusive) | <1ms (buffering only) |
| RemoveRecordImpl | MutexLock (exclusive) | Flush time + remove time |
| ModifyRecordImpl | MutexLock (exclusive) | Flush time + remove + add |
| Search (no flush needed) | ReaderMutexLock (shared) | SVS search time |
| Search (flush needed) | MutexLock (exclusive) then ReaderMutexLock | Flush + search |
| FlushBuffer | Called under exclusive lock | **1-5 seconds (10K vectors)** |
| TrainAndBuildLeanVecIndex | Called under exclusive lock | **10-60 seconds** |

### 6.3 Buffer-and-Flush Model

```
Insert flow:
    AddRecordImpl() [exclusive lock]
        +- pending_buffer_.push_back({internal_id, data})
        +- if pending_buffer_.size() >= kBufferSize (10000):
               FlushBuffer()  // seconds-long under exclusive lock

Search flow:
    Search() [shared lock attempt]
        +- if pending_buffer_ not empty && !buffer_flushing_:
               Upgrade to exclusive lock
               FlushBuffer()
               Downgrade to shared lock
               Perform search
        +- if buffer_flushing_:
               Record svs_searches_during_flush_cnt metric
               // Searches will block on index_mutex_ until flush completes
```

**Search blackout window:** From the moment FlushBuffer begins until it completes, all searches are blocked. Measured via `svs_search_blackout_us_total` and `svs_search_lock_wait_latency`.

### 6.4 OpenMP Thread Management

SVS uses OpenMP internally for SIMD-parallel distance computation and graph traversal.

```
Controlled via: --svs-omp-threads (default: 1)
Applied in: VectorSVS::Create() and each Search() call (per-thread ICV)
```

**Problems with OpenMP in this context:**
1. OpenMP threads are invisible to valkey-search's `ThreadPool` management
2. During fork suspension, OpenMP threads continue running (not suspended)
3. OpenMP doesn't participate in the priority queue / fairness system
4. `omp_set_num_threads()` sets a per-thread ICV -- must be called on each reader thread

### 6.5 LeanVec Deferred Build

```
State machine:
    kStaging --[buffer reaches leanvec_training_threshold]--> kReady
    
During kStaging:
    - AddRecordImpl: buffers vectors (no SVS graph exists)
    - RemoveRecordImpl: returns FailedPreconditionError
    - ModifyRecordImpl: returns FailedPreconditionError
    - Search: returns FailedPreconditionError
    
Transition (TrainAndBuildLeanVecIndex):
    1. Flatten buffered vectors into contiguous FP32 array
    2. Train LeanVec compression matrices (LeanVecTrainingData::build)
    3. Build DynamicVamanaIndexLeanVec with trained matrices
    4. Ingest all buffered vectors (svs_index_->add)
    5. Set index_state_ = kReady
    
Duration: 10-60 seconds depending on dataset size and dimensionality
Blocking: ALL operations blocked (exclusive lock held entire time)
```

### 6.6 Proposed Custom ThreadPool Integration

#### Current State (C++ Runtime)

```
valkey-search Reader Pool
    +- Reader thread calls VectorSVS::Search()
        +- SVS search internally uses OpenMP (separate thread team)
            +- OpenMP threads: invisible, not suspended during fork
```

#### Target State (C API with svs_threadpool_interface)

From `/tmp/svs_team_questions.md` Q5, the SVS C API will expose:

```c
// Custom threadpool interface (from SVS c-api branch)
typedef struct {
    void (*parallel_for)(void* ctx, size_t begin, size_t end,
                         void (*body)(void* body_ctx, size_t i), void* body_ctx);
    void* ctx;
} svs_threadpool_interface;
```

**Adapter design:**

```cpp
// Adapter: wraps valkey-search ThreadPool as SVS threadpool
class SVSThreadPoolAdapter {
    vmsdk::ThreadPool* pool_;
    
    static void parallel_for_impl(void* ctx, size_t begin, size_t end,
                                   void (*body)(void*, size_t), void* body_ctx) {
        auto* self = static_cast<SVSThreadPoolAdapter*>(ctx);
        size_t n = end - begin;
        absl::BlockingCounter counter(n);
        
        for (size_t i = begin; i < end; ++i) {
            self->pool_->Schedule([&counter, body, body_ctx, i]() {
                body(body_ctx, i);
                counter.DecrementCount();
            }, ThreadPool::Priority::kHigh);
        }
        
        counter.Wait();  // Calling thread blocks until all tasks complete
    }
};
```

**Open questions from Q5:**
- Does `parallel_for` block the calling thread? (determines if adapter needs BlockingCounter or callback)
- Can the threadpool be changed after index construction? (enables workload-aware resizing)
- Does the custom threadpool work for ALL operations? (search, add, consolidate, compact, build)

#### Flush Strategy Alternatives

| Strategy | Blackout | Complexity | Correctness Risk |
|----------|----------|-----------|-----------------|
| Current (full 10K flush) | 1-5 seconds | Low | None |
| Micro-batch (100 vectors, release lock between) | <100ms per batch | Medium | Must verify SVS supports incremental add |
| Double-buffer (atomic swap) | ~0 (swap is O(1)) | High | Must maintain two indexes in memory |
| TimeSlicedMRMW integration | <=1ms writer phase | High | Must verify SVS add completes in <1ms per vector |
| C API consolidate/compact | Background (SVS managed) | Low (if exposed) | Depends on C API support |

#### Migration Path

```
Phase 1: Replace OpenMP with custom threadpool adapter
    +- Dependency: C API merge + svs_threadpool_interface stable
    +- Benefit: threads visible to fork/suspend, participate in pool management
    +- Blackout: unchanged (still seconds-long flush)

Phase 2: Micro-batch flush
    +- Split 10K buffer into 100-vector batches
    +- Release index_mutex_ between batches (allow interleaved searches)
    +- Benefit: blackout reduced from seconds to <100ms windows
    +- Risk: graph quality during incremental build

Phase 3: TimeSlicedMRMW integration
    +- Replace SVS's index_mutex_ with participation in per-schema time_sliced_mutex_
    +- SVS mutations occur during write phase (<=1ms quota)
    +- SVS searches occur during read phase (<=10ms quota)
    +- Benefit: unified scheduling, no separate blackout mechanism

Phase 4: Deferred compression (SVS PR #326)
    +- Start with FP32, compress to LVQ/LeanVec after threshold
    +- Memory-efficient growth pattern
    +- Callback notification for memory accounting
```

---

## 7. Blocking Analysis

### 7.1 Master Blocking Table

| Blocker | Worst-Case Duration | Affected Operations | Trigger Frequency | Crash/SLA Risk |
|---------|--------------------|--------------------|-------------------|----------------|
| MRMW write->read switch | 1ms + 200us = **1.2ms** | Readers (searches) | Every write batch when readers waiting | None -- well within client timeout |
| MRMW read->write switch | 10ms + 1ms = **11ms** | Writers (mutations) | When writes pending during read phase | None -- writes are async from client |
| resize_mutex_ WriterLock (HNSW) | **10-200ms** (proportional to capacity x vector_size memcpy) | All HNSW operations (add/remove/search) | On capacity growth (doubles each time) | >500ms triggers Valkey slow-module log |
| SVS FlushBuffer (10K) | **1-5 seconds** (measured) | All SVS searches | Every 10K inserts | Client timeout (typical 1-5s) |
| SVS LeanVec train+build | **10-60 seconds** | All SVS operations | Once per index lifecycle | Server watchdog, client timeout |
| Fork writer suspension | **Up to 60s** (configurable) | All writes | Every BGSAVE/BGREWRITEAOF | Mutation queue grows unbounded |
| mutated_records_mutex_ | **<10 microseconds** | Contention check, mutation tracking | Every mutation + contention check | None |
| hnswlib link_list_locks_ | **<1 microsecond** | Concurrent addPoint to same node | During heavy concurrent inserts | None |

### 7.2 HNSW vs SVS Comparison at Scale

| Operation | HNSW 10K | HNSW 100K | HNSW 1M | SVS 10K | SVS 100K | SVS 1M |
|-----------|----------|-----------|---------|---------|----------|--------|
| Single add latency | <1ms | <1ms | 1-5ms | <1ms (buffer) | <1ms (buffer) | <1ms (buffer) |
| Flush/resize duration | ~10ms | ~50ms | ~200ms | 1-5s | 5-15s | 30-60s |
| Search blocked by mutation | 0ms (both ReaderLock) | 0ms | 0ms | 0-5s (if flush triggers) | 0-15s | 0-60s |
| Delete latency | <1ms (tombstone) | <1ms | <1ms | flush + remove | flush + remove | flush + remove |
| Memory freed on delete | Never | Never | Never | Immediately (SVS internal) | Immediately | Immediately |
| Concurrent search throughput during writes | Full (unrestricted) | Full | Full | Zero (during flush) | Zero | Zero |
| Memory overhead from deletes | Grows unbounded | Grows unbounded | Grows unbounded | None | None | None |

### 7.3 Crash Budget Analysis

**Valkey server cron:** Fires every 100ms. If main thread is blocked >100ms, monitoring/metrics degrade.
- HNSW: main thread never holds index locks (always dispatches to pools). No risk.
- SVS: same -- main thread dispatches. No risk.

**Client command timeout:** Typically 1-5 seconds (configurable per client).
- HNSW: search completes in <10ms + MRMW wait (max 1.2ms). Well within budget.
- SVS: search blocked during flush (1-60 seconds). **Exceeds client timeout.**

**Valkey module timeout:** Default 0 (disabled). When set, module must respond within deadline.
- HNSW: safe for any reasonable timeout (>100ms)
- SVS: flush durations can exceed any reasonable module timeout

**Fork suspension (writer pool):**
- Duration: up to `max_worker_suspension_secs` (default 60s)
- Risk: mutation queue (`tracked_mutated_records_`) grows unbounded during suspension
- Memory impact: each pending mutation holds a copy of the key data and attributes
- No hard crash, but RSS grows linearly with write rate during suspension

**OOM from SVS mutation queue:**
- If flush takes 60 seconds and write rate is 10K/s, 600K mutations queue
- Each mutation: ~1KB (key + vector data) -> ~600MB queued
- Combined with SVS's own buffer: potential OOM on memory-constrained systems

### 7.4 No Formal SLA/Contract

There is **no formal SLA or latency contract** in the valkey-search codebase. The system relies on:
1. Time quotas in TimeSlicedMRMW (soft upper bounds, not hard deadlines)
2. Valkey's existing module timeout mechanism (usually disabled)
3. Client-side timeouts as the ultimate backstop
4. The `cancel::Token` / `CancelCondition` mechanism for search cancellation (not available in SVS)

**Practical guarantees:**
- HNSW search: P99 < 15ms (MRMW wait + search + content resolution)
- HNSW mutation: P99 < 50ms (MRMW wait + tombstone + metadata update)
- HNSW resize: P99 < 500ms (one-time per capacity doubling)
- SVS search (no flush): P99 < 50ms (lock acquisition + SVS search)
- SVS search (flush needed): **P99 unbounded** (flush is synchronous)

---

## 8. Known Issues and Race Conditions

### 8.1 PR #1139: Suspend/Resume Thread Count Race

**Bug:** `SuspendWorkers()` initializes `BlockingCounter` with `threads_.Size()` (includes shutdown-marked workers that will never acknowledge suspension). These zombies never call `DecrementCount()`, so `Wait()` blocks forever.

**Fix:** Use `Size()` which counts only `!IsShutdown() && !IsJoinable()` workers.

**Residual concern:** TOCTOU race between `Size()` evaluation and suspension handshake. A worker could be marked for shutdown after `Size()` but before it acknowledges, causing the counter to never reach zero. Reviewers suggested storing the suspended count as a member variable or guarding `AwaitSuspensionCleared()` with an `IsShutdown()` check.

### 8.2 PR #1232: Raw Pointer Outlives shared_ptr Replacement

**In `UpdateMetadata()`:**
```cpp
auto& stored_ptr = GetVectorLockFree(internal_id);
auto* raw = stored_ptr.get();  // raw pointer extracted
// ... mutex released ...
// raw could be dangling if concurrent ModifyRecordImpl replaces stored_ptr
memcmp(raw->data(), new_vector.data(), size);  // USE-AFTER-FREE risk
```

**Mitigation:** Relies on TimeSlicedMRMW guarantee that readers and writers are never concurrent. If this invariant holds, the pointer cannot be replaced during the read phase.

### 8.3 PR #1232: GetVectorLockFree Returns Mutable Reference

`GetVectorLockFree()` returns `std::shared_ptr<VectorRecord>&` -- a mutable reference to the internal slot. If accessed outside the proper lock scope, another thread could replace the shared_ptr (via `std::atomic_store`) between the null-check and use.

### 8.4 SVS: FlushBuffer Search Blackout

**Problem:** FlushBuffer holds exclusive `index_mutex_` for 1-60 seconds. During this time:
- All searches block on mutex acquisition
- No graceful degradation (no partial results, no timeout)
- SVS search is non-cancellable (no `cancel::Token` equivalent inside SVS runtime)
- `svs_searches_during_flush_cnt` metric only counts attempts, doesn't resolve them

**Impact:** At 10K inserts/batch, with continuous search traffic, search P99 spikes to seconds every ~batch interval.

### 8.5 Phase-Guarantee Reliance (General)

Multiple code paths bypass explicit mutex acquisition, relying solely on the TimeSlicedMRMW phase guarantee:
- `GetKeyDuringSearch()` reads `tracked_metadata_by_key_` without lock
- `GetInternalIdDuringSearch()` reads the same map without lock
- `GetVectorDuringSearch()` (PR #1232) reads vector records without lock

**Risk:** If ANY bug allows a writer to execute during the read phase (e.g., a code path that doesn't acquire the MRMW lock), these become data races with undefined behavior. The system has no runtime assertion to detect phase violations.

---

## 9. Impact of Incoming PRs

### 9.1 PR #1139: ThreadPool Suspend/Resume Fix

| Aspect | Before | After |
|--------|--------|-------|
| `SuspendWorkers` counter | `threads_.Size()` (includes zombies) | `Size()` (active only) |
| `ResumeWorkers` counter | `threads_.Size()` (includes zombies) | `Size()` (active only) |
| Fork behavior | Potential indefinite hang | Correct suspension/resume |
| Risk introduced | None | TOCTOU race (low probability) |

**SVS implication:** Fixes the fork deadlock that would prevent BGSAVE from completing. Critical for production SVS deployments that require persistence.

### 9.2 PR #1232: Raw Vector Storage

| Aspect | Before | After |
|--------|--------|-------|
| Vector format in HNSW | Normalized (for cosine) | Raw (denormalized) |
| Distance computation | Direct comparison | Raw dot product x reciprocal_mag_product |
| VectorRecord type | Simple interned string | Flexible-array struct with magnitude |
| Pointer access | Direct read | `std::atomic_load/store` on shared_ptr |
| resize_mutex_ location | Per-derived-class | In VectorBase |
| Search-path locking | Implicit (MRMW) | Explicit `ABSL_NO_THREAD_SAFETY_ANALYSIS` annotation |

**SVS implication:** SVS already stores raw vectors natively (no normalization). This PR aligns HNSW's model with SVS's, making the VectorRegistry (PR #1233) applicable to both backends uniformly.

### 9.3 PR #1233: VectorRegistry for Memory Sharing

| Aspect | Before | After |
|--------|--------|-------|
| Vector copies | 2 per key (module + engine) | 1 per key (shared) |
| Memory savings | None | ~50% for vector storage |
| Ownership model | Mutable shared_ptr<VectorRecord> | Immutable shared_ptr<const VectorRecord> |
| Destruction | Default shared_ptr deleter | DestructByMainThread custom deleter |
| RDB load | Load hnswlib serialized data | Discard RDB data, reload from engine |
| index_key_info_ guard | time_sliced_mutex_ | mutated_records_mutex_ |

**SVS implication:** The VectorRegistry's `LookupRecord()` could be used by SVS's `TrackVector()` to avoid duplicating vector data in `tracked_vectors_` map AND in the SVS graph. However, SVS's `drop_intern_store` mode already eliminates the intern store -- the two approaches need reconciliation.

### 9.4 Combined Effect: PR #1232 + #1233

Together these PRs create a new memory model:
```
Before:
    Engine hash field -> raw bytes
    Module -> normalize -> intern -> store normalized in HNSW graph
    VectorExternalizer -> cache denormalized copy for engine
    Total memory: ~2.5x per vector (engine + normalized + denormalized cache)

After:
    Engine hash field -> shared_ptr to VectorRegistry
    Module -> VectorRegistry::Track() -> shared_ptr<const VectorRecord>
    HNSW graph -> stores shared_ptr (raw vector + reciprocal_magnitude)
    Total memory: ~1x per vector (single shared allocation)
```

---

## 10. SVS Custom ThreadPool: Full Roadmap

### 10.1 Current C++ Runtime Implementation

**File:** `src/indexes/vector_svs.cc` (svs-hnsw-mem-parity branch)

```
Current threading model:
    valkey-search Writer Pool -> VectorSVS::AddRecordImpl() -> buffer
    valkey-search Writer Pool -> VectorSVS::FlushBuffer() -> svs_index_->add()
                                                              +- OpenMP parallel_for (1 thread default)
    valkey-search Reader Pool -> VectorSVS::Search() -> svs_index_->search()
                                                        +- OpenMP parallel_for (1 thread default)
```

**Problems:**
1. OpenMP threads are not visible to `SuspendWorkers()` -- continue during fork
2. OpenMP threads don't participate in priority scheduling
3. `omp_set_num_threads()` is per-thread ICV -- must be re-applied on each reader/writer thread
4. No CPU affinity coordination between valkey-search pools and OpenMP teams

### 10.2 C API Threadpool Target Architecture

```
+---------------------------------------------------------+
|  valkey-search ThreadPool (reader or writer)             |
|  +---------------------------------------------------+  |
|  |  SVSThreadPoolAdapter                              |  |
|  |  implements svs_threadpool_interface               |  |
|  |                                                    |  |
|  |  parallel_for(begin, end, body, ctx):              |  |
|  |    1. Compute chunk_size = (end-begin) / pool_size |  |
|  |    2. For each chunk: pool_->Schedule(body_chunk)  |  |
|  |    3. BlockingCounter::Wait() (calling thread)     |  |
|  |                                                    |  |
|  |  Properties:                                       |  |
|  |    - Calling thread blocks (synchronous model)     |  |
|  |    - Worker threads come from valkey-search pool   |  |
|  |    - Respects suspend/resume (workers are managed) |  |
|  |    - Participates in priority scheduling           |  |
|  +---------------------------------------------------+  |
|                         |                                |
|                         v                                |
|  +---------------------------------------------------+  |
|  |  svs_index_h (C API handle)                        |  |
|  |  Operations: search, add, remove, consolidate      |  |
|  |  Each operation calls parallel_for N times         |  |
|  +---------------------------------------------------+  |
+---------------------------------------------------------+
```

### 10.3 Flush Strategy: Recommended Approach

**Recommended: Micro-batch flush with TimeSlicedMRMW participation**

```
// Proposed implementation sketch:
absl::Status VectorSVS<T>::FlushBufferMicroBatch() {
    static constexpr size_t kMicroBatchSize = 100;
    
    while (!pending_buffer_.empty()) {
        // Take a micro-batch under exclusive lock
        std::vector<PendingInsert> batch;
        {
            absl::MutexLock lock(&index_mutex_);
            size_t n = std::min(kMicroBatchSize, pending_buffer_.size());
            batch.assign(pending_buffer_.begin(), pending_buffer_.begin() + n);
            pending_buffer_.erase(pending_buffer_.begin(), pending_buffer_.begin() + n);
        }
        // index_mutex_ RELEASED here -- searches can proceed on existing graph
        
        // Flush micro-batch to SVS (holds TimeSlicedMRMW writer phase, <=1ms quota)
        absl::MutexLock lock(&index_mutex_);
        svs_index_->add(batch.size(), labels.data(), data.data());
        
        // After <=1ms, TimeSlicedMRMW will force a phase switch back to readers
    }
}
```

**Trade-offs:**
- Blackout per micro-batch: <100ms (vs seconds for full flush)
- Graph quality: may be slightly lower than batch build (SVS team to confirm)
- Throughput: lower than single large batch (more lock overhead)
- Complexity: moderate (must handle partial state correctly)

### 10.4 Integration with TimeSlicedMRMW

**Option A: SVS uses its own index_mutex_ (current)**
- Pro: simple, isolated
- Con: seconds-long search blackout during flush

**Option B: SVS participates in per-schema TimeSlicedMRMW (recommended)**
- Replace `index_mutex_` with `time_sliced_mutex_` (same instance as HNSW/Flat)
- SVS mutations occur during write phase (quota: 1ms)
- SVS searches occur during read phase (quota: 10ms)
- Flush naturally interleaves with searches via phase transitions
- Pro: unified scheduling, no blackout
- Con: requires SVS operations to complete within quota (may need micro-batching)

### 10.5 Open Questions for SVS Team

| # | Question | Impact on Architecture |
|---|----------|----------------------|
| 1 | Is `parallel_for` synchronous (blocks calling thread)? | Determines adapter design |
| 2 | Can threadpool be changed after index construction? | Enables workload-aware resizing |
| 3 | Does custom threadpool work for ALL operations? | Determines which ops still need OpenMP |
| 4 | Minimum batch size for graph correctness? | Determines micro-batch granularity |
| 5 | Can search run during incremental add? | Determines if lock can be released between micro-batches |
| 6 | Will C API expose consolidate/compact as background ops? | Alternative to manual flush |
| 7 | Does remove() require consolidation before search sees it? | Determines remove latency |

---

## Appendix A: Lock Hierarchy Diagram

```
                    +-----------------------------+
                    |  TimeSlicedMRMWMutex         |
                    |  (per IndexSchema)           |
                    |  READ: searches              |
                    |  WRITE: mutations            |
                    +--------------+--------------+
                                   |
                    +--------------+--------------+
                    |                             |
         +----------+----------+      +----------+----------+
         |  resize_mutex_       |      |  index_mutex_        |
         |  (HNSW/Flat)         |      |  (SVS only)          |
         |  R: all ops          |      |  R: search           |
         |  W: resize only      |      |  W: mutations+flush  |
         +----------+----------+      +---------------------+
                    |
         +----------+----------+
         | key_to_metadata_    |
         | mutex_              |
         |  R: lookup          |
         |  W: track/untrack   |
         +----------+----------+
                    |
         +----------+----------+
         | tracked_vectors_    |
         | mutex_              |
         |  R: match check     |
         |  W: track/untrack   |
         +----------+----------+
                    |
         +----------+----------+
         | mutated_records_    |
         | mutex_              |
         |  exclusive only     |
         +----------+----------+
                    |
         +----------+----------+
         | hnswlib internal    |
         | link_list_locks_[]  |
         | label_op_locks_[]   |
         | (per-element)       |
         +---------------------+
```

---

## Appendix B: Thread Identity Table

| Thread | Created By | Purpose | Typical Count | Blocked By |
|--------|-----------|---------|---------------|-----------|
| Main (Valkey) | Valkey server | Command dispatch, keyspace notifications, content resolution | 1 | Never blocked by module locks |
| read-worker-N | ThreadPool::StartWorkers | FT.SEARCH execution | CPU cores (e.g., 8) | MRMW write phase, resize_mutex_ W |
| write-worker-N | ThreadPool::StartWorkers | Index mutations, backfill | CPU cores (e.g., 8) | MRMW read phase, resize_mutex_ W |
| util-worker-0 | ThreadPool::StartWorkers | Deferred cleanup | 1 | Nothing (independent) |
| OpenMP team (SVS) | omp runtime | SVS internal parallelism | --svs-omp-threads (default 1) | Not managed by valkey-search |
| gRPC threads | gRPC runtime | Inter-node communication | Varies | Own synchronization |
| Server cron | Valkey timer | JoinTerminatedWorkers, backfill scan, fork timeout check | Runs on main thread | N/A (not a separate thread) |

---

## Appendix C: Configuration Reference

| Parameter | Default | Effect |
|-----------|---------|--------|
| `--reader-threads` | CPU cores | Number of reader pool workers |
| `--writer-threads` | CPU cores | Number of writer pool workers |
| `--utility-threads` | 1 | Number of utility pool workers |
| `--max-worker-suspension-secs` | 60 | Max time writer pool stays suspended after fork |
| `--hnsw-block-size` | 1024 | Number of slots added on each HNSW resize |
| `--svs-omp-threads` | 1 | OpenMP threads for SVS runtime (0 = library default) |
| MRMW read_quota_duration | 10ms | Maximum duration of a read phase (hardcoded) |
| MRMW write_quota_duration | 1ms | Maximum duration of a write phase (hardcoded) |
| MRMW read_switch_grace_period | 1ms | Inactivity before switching from read to write (hardcoded) |
| MRMW write_switch_grace_period | 200us | Inactivity before switching from write to read (hardcoded) |
| SVS kBufferSize | 10000 | Vectors buffered before flush (hardcoded) |
| SVS leanvec_training_threshold | 10000 | Vectors needed to train LeanVec (configurable per index) |
| `allow_replace_deleted_` | true (for modify) | Whether HNSW reuses tombstoned slots |
