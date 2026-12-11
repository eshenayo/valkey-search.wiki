# SVS_VAMANA: LVQ / LeanVec build approach and compaction cost (2026-12-10)

[<- Home](Home)

Agenda items for the 12/10/2026 Valkey Search community call.
* Intel SVS Proprietary Compression approach
* Compaction and consolidation approach, cost, and tradeoffs feedback

**Feedback I'm asking for:**
- Is the split between the open and the proprietary build acceptable for valkey-search? ([section 1](SVS-Valkey-Meeting-2026-12-10#1-intel-svs-proprietary-compression-approach))
- Is a worst search in the hundreds of milliseconds acceptable while the few long compactions are investigated? ([section 2c](SVS-Valkey-Meeting-2026-12-10#2c-cost))
- Exact reverse edges cost about 0.12 GB per 1M vectors (+1.6-2.8% of peak RSS), and FP32 uses 1.8x HNSW's memory (SQ8, LVQ and LeanVec about 1.3x): are these acceptable? ([section 2c](SVS-Valkey-Meeting-2026-12-10#2c-cost))

## 1. Intel SVS proprietary compression approach

- **Key result:** one valkey-search module and one SVS C API. The open build (FP32, FP16, SQ8) builds SVS from source; a prebuilt SVS package adds LVQ and LeanVec.
- **Tradeoff:** LVQ and LeanVec need the prebuilt package and an Intel CPU. Elsewhere such an index stays visible but unusable, with the reason in FT.INFO.
- **Decision:** is this split acceptable for valkey-search?

<details><summary>Build paths, CI and RDB compatibility</summary>

```mermaid
flowchart LR
  subgraph open["Open build"]
    sub["SVS submodule<br/>third_party/svs"] --> src["built from<br/>source"]
  end
  subgraph prop["Proprietary build"]
    pkg["SVS C API package<br/>--svs-prebuilt"] --> chk["SHA256 and<br/>entry-point check,<br/>no OpenMP"]
  end
  src --> mod["libsearch.so<br/>SVS linked<br/>statically"]
  chk --> mod
  mod --> kinds_open["FP32, FP16,<br/>SQ8"]
  mod --> kinds_prop["+ LVQ, LeanVec<br/>prebuilt only,<br/>Intel CPU"]
```

- **Open path:** `SVS_VAMANA` with FP32 / FP16 / SQ8 builds from the SVS submodule. This is what the upstream PR ([valkey-io/valkey-search#1577](https://github.com/valkey-io/valkey-search/pull/1577)) proposes.
- **Proprietary path:** `--svs-prebuilt` downloads the SVS C API package, verifies its SHA256, checks it has the entry points valkey-search calls and no OpenMP, and links its static archive. Only this build offers LVQ and LeanVec.
- **One module, one C API:** both paths compile the same valkey-search code against the same C API, apart from a few build-time switches.
- **Unsupported CPU:** an LVQ / LeanVec index whose storage SVS can't create stays visible but unusable, with the reason in FT.INFO; searches return an error.
- **CI:** a default lane and a prebuilt lane. LVQ / LeanVec tests run only on Intel runners; an Intel machine can post evidence for a PR when the runner isn't Intel.
- **RDB files across builds:** a payload a build can't read (another SVS version, or one that kept deleted slots) is rebuilt from the keyspace instead of failing the load.

</details>

## 2. Compaction and consolidation

SVS deletes are soft: a deleted vector keeps its slot until consolidation repairs the graph around it and compaction frees the slot. Compaction blocks the index while it runs. valkey-search runs both in the background, and repairs most deletes before compaction starts.

- **Why it matters:** as deleted vectors accumulate, HNSW's search throughput falls (to 31-36% of its start at 75% deleted), while SVS's stays flat, because consolidation and compaction keep its graph clean ([section 2b](SVS-Valkey-Meeting-2026-12-10#2b-tradeoffs)).
- **Key result:** at matched recall (recall@10 0.95 for every kind), SVS's search p99 is below HNSW's (3.7-6.9 ms against 12.0 ms) and it takes 1.5-1.7x HNSW's writes/s. LeanVec4X8, LVQ4X8 and FP32 serve 2.3x, 2.0x and 1.3x HNSW's searches/s; SQ8 serves 0.83x, because it needs a much larger search window to reach 0.95. The median compaction is 34-62 ms ([section 2c](SVS-Valkey-Meeting-2026-12-10#2c-cost)).
- **Tradeoff:** the worst search is 195-563 ms against 114 ms for HNSW, set by one long compaction per run; exact reverse edges cost about 0.12 GB per 1M vectors.

### 2a. Approach

- **Exact reverse edges** (in SVS): each vector keeps an exact list of the vectors that point to it, which keeps compaction short enough to run often, at a 1K-delete trigger.
- **Background repairs** (in valkey-search), on SVS's two-stage delete: 90-94% of the deletes are repaired before each compaction starts.

**Why deletes cost a pause:**
- **Soft deletes:** an SVS delete only marks the vector; the graph still routes through it.
- **Two cleanup steps:** consolidation repairs the graph around deleted vectors (runs alongside searches); compaction moves vectors into the freed slots and **blocks the index**.
- **When it runs:** valkey-search runs both in the background once deleted slots reach the trigger.

**When maintenance runs, and on which threads:**

```mermaid
flowchart TD
  W["HSET / DEL on a key"] --> WP["writer pool thread:<br/>two-stage delete<br/>(SVS task)"]
  WP --> Q["repair queue<br/>(per index)"]
  Q --> D["repair drains<br/>writer pool, high priority<br/>16 repairs per turn<br/>(default 256), then requeue<br/>up to svs-maintenance-threads<br/>per index"]
  WP --> T{"deleted ids >= trigger<br/>or no live keys left?"}
  T -- "no" --> X["nothing"]
  T -- "yes" --> P["maintenance pass<br/>writer pool task, high priority<br/>one per index at a time"]
  P --> C["drop queued repairs,<br/>pause drains,<br/>compact (blocks the index)"]
  C --> TH["width: min(free budget,<br/>live / 8192), at least 1<br/>= writer thread + helpers"]
  C --> R["resume drains,<br/>check the trigger again"]
  S["FT.SEARCH"] --> RP["reader pool thread:<br/>one SVS search per thread"]
```

<details><summary>Settings, defaults and what they control</summary>

| Setting / rule | Default | What it controls |
|---|---|---|
| `search.reader-threads` | physical CPU cores | searches; each search runs on one thread |
| `search.writer-threads` | physical CPU cores | writes, repair drains, maintenance passes |
| `search.svs-maintenance-threads` | 0 (follows `writer-threads`) | threads at once, across all indexes, for compaction and the `SQ8` / LVQ / LeanVec conversion; also the cap on repair drains per index (drains run as writer-pool tasks and aren't counted in the shared budget) |
| Compaction trigger | deleted ids >= max(1024, live / 4); also when no live keys remain | when a pass runs (the results here use a fixed 1K-delete trigger) |
| Pass width | min(free budget, one thread per 8192 live vectors), at least 1 | how many threads one compaction uses |

- **Checked on every delete and modify,** and again right after a pass, so deletes that arrived during it aren't missed.
- **The budget is shared:** two indexes compacting at once split `svs-maintenance-threads`; a pass never waits for threads, it takes what's free (at least its own).
- **Defaults on a 16-vCPU host** (8 physical cores): 8 reader, 8 writer and 8 maintenance threads. The AWS runs set all three to 16.
- **Open point:** a pass's extra threads are started per call (`std::thread`), not taken from a pool. The community asked for maintenance to use the existing pools; tracked in fork [#91](https://github.com/eshenayo/valkey-search/issues/91).

</details>

### 2b. Tradeoffs

- **Deleted vectors:** with HNSW's default, `hnsw-allow-replace-deleted` off (used in all runs here), HNSW's search throughput falls with the share of its graph that is deleted; SVS's stays flat. With reuse on, HNSW's throughput loss after churn drops from 22% to 6%, but its update rate halves. Overwrites aren't affected either way: they update the HNSW node in place. The SVS figures here come from an earlier build: they show its stability as deletes accumulate, not its final numbers.
- **Batch size (deletes per compaction):** below 1K, the pause shrinks only a little (a fixed per-pass cost), the index spends 2-3x as long compacting, and the worst search doesn't improve. Above 1K, every pause and the worst search grow, while the compressed kinds serve 7-17% more searches/s. 1K gives the lowest worst search with close to the best throughput; larger batches trade worst case for throughput.

![Search-only throughput as a share of the index is deleted, HNSW vs SVS LeanVec4X8](images/svs-deleted-share.png)

<details><summary>Deleted vectors: details</summary>

**What drives HNSW's loss is the share of deleted vectors in its graph**, whether or not inserts happen. HNSW keeps every deleted node, and searches walk through them. SVS consolidates and compacts in the background, so its search throughput stays flat as the share grows.

| Share of the index deleted | 10% | 30% | 50% | 75% |
|---|---|---|---|---|
| HNSW, search throughput vs start | 90-93% | 74-76% | 57-61% | 31-36% |
| SVS LeanVec4X8, search throughput vs start (earlier build) | 97-98% | 100-101% | 102-105% | 105-111% |

- **Read it as an operating point:** an HNSW index with X% of its nodes deleted searches at the throughput shown for X%, however it got there.
- **Inserts lower the share only if they reuse deleted nodes.** With valkey-search's default (`hnsw-allow-replace-deleted` off), an HNSW insert adds a new node and the deleted ones stay. Delete 30% and insert 20%, and 25% of the graph is still deleted (0.3 of 1.2). With reuse on, the inserts fill deleted nodes and the index operates at the 10% point.
- **With reuse on, HNSW's loss mostly goes away, at a write cost.** In bare-metal churn runs (112 threads, default compaction trigger, one run each), turning `hnsw-allow-replace-deleted` on cut HNSW's throughput drop after churn from 22% to 6%. It also halved the update rate and roughly doubled the churn phase:

| Bare metal, churn | LeanVec4X8, repairs | LeanVec4X8, no repairs | HNSW, reuse off | HNSW, reuse on |
|---|---|---|---|---|
| Search QPS, start -> finish | 18,759 -> 17,826 (-5%) | 19,269 -> 17,420 (-10%) | 15,209 -> 11,853 (-22%) | 15,329 -> 14,363 (-6%) |
| Finish recall | 0.945 | 0.951 | 0.956 | 0.952 |
| Search during churn, p50 / p99 / max (ms) | 7.67 / 16.0 / 386 | 0.64 / 14.2 / 835 | 1.53 / 14.2 / 53 | 1.04 / 27.7 / 40 |
| Updates/s; update p50 / p99 (ms) | 5,465; 8.7 / 22.6 | 4,349; 19.2 / 43.3 | 4,325; 18.9 / 41.6 | 2,222; 38.3 / 72.6 |
| Churn phase | 86.9 s | 109.2 s | 109.8 s | 213.8 s |
| `used_memory` | 3.52 GB | 3.51 GB | 3.96 GB | 2.20 GB |

- **So the throughput argument holds against HNSW's default** (reuse off). Against HNSW with reuse on, the remaining differences in these runs are update throughput (SVS 2-2.5x) and the worst search (HNSW 40 ms, SVS 386-835 ms). One run per column, so the smaller gaps may be within run-to-run variation.
- **Overwrites don't count:** an HSET of an existing key updates the HNSW node in place and leaves no deleted node, consistent with overwrite runs that showed no HNSW loss.
- **SVS's cost is elsewhere:** its slowest searches come during compaction ([section 2c](SVS-Valkey-Meeting-2026-12-10#2c-cost)).
- **Data:** staged-delete runs on AWS, 100 clients, search-only passes scored against exact ground truth for the remaining points. Both indexes were calibrated to precision 0.95 at top-10 before the deletes (HNSW FP16, `M 16`; LeanVec4X8 FP16, degree 32). One run per point. FP32 and SQ8 weren't in these runs.

</details>

<details><summary>Batch size: details</summary>

![Batch size tradeoff for FP32, SQ8, LVQ4X8 and LeanVec4X8: median pause, worst search, time compacting, searches/s, writes/s and recall, by deletes per compaction](images/svs-batch-size.png)

| Kind | Deletes per compaction | Compaction median / 99% / longest (ms) | Time compacting | Deletes repaired first | Worst search | Search p99 | Searches/s | Writes/s | Recall@10 start -> end |
|---|---|---|---|---|---|---|---|---|---|
| FP32 | 256 | 29 / 41 / 532 | 11.2% | 75% | 544 ms | 4.6 ms | 7,989 | 1,154 | 0.953 -> 0.943 |
| FP32 | 512 | 34 / 44 / 592 | 7.1% | 87% | 597 ms | 5.4 ms | 7,174 | 1,156 | 0.947 -> 0.943 |
| FP32 | 1K | 39 / 52 / 558 | 5.4% | 92% | 563 ms | 6.9 ms | 7,900 | 1,449 | 0.954 -> 0.940 |
| FP32 | 4K | 128 / 153 / 616 | 4.7% | 86% | 621 ms | 7.6 ms | 7,801 | 1,515 | 0.961 -> 0.942 |
| FP32 | 8K | 167 / 201 / 684 | 3.2% | 93% | 692 ms | 8.1 ms | 7,852 | 1,553 | 0.959 -> 0.933 |
| FP32 | 16K | 235 / 276 / 732 | 2.2% | 97% | 739 ms | 7.4 ms | 7,863 | 1,507 | 0.961 -> 0.929 |
| SQ8 | 256 | 33 / 47 / 429 | 14.4% | 73% | 434 ms | 4.8 ms | 4,978 | 1,290 | 0.953 -> 0.963 |
| SQ8 | 512 | 36 / 51 / 428 | 9.0% | 86% | 435 ms | 4.6 ms | 5,217 | 1,356 | 0.954 -> 0.962 |
| SQ8 | 1K | 42 / 57 / 447 | 5.7% | 92% | 451 ms | 4.6 ms | 5,227 | 1,428 | 0.953 -> 0.961 |
| SQ8 | 4K | 141 / 162 / 531 | 4.8% | 85% | 537 ms | 4.6 ms | 5,583 | 1,457 | 0.955 -> 0.960 |
| SQ8 | 8K | 178 / 197 / 599 | 3.2% | 92% | 609 ms | 4.6 ms | 5,643 | 1,490 | 0.954 -> 0.957 |
| SQ8 | 16K | 243 / 264 / 626 | 2.2% | 96% | 632 ms | 4.6 ms | 5,643 | 1,497 | 0.954 -> 0.956 |
| LVQ4X8 | 256 | 53 / 81 / 400 | 20.2% | 68% | 405 ms | 5.6 ms | 11,651 | 1,096 | 0.949 -> 0.942 |
| LVQ4X8 | 512 | 58 / 87 / 409 | 14.5% | 80% | 416 ms | 4.5 ms | 13,041 | 1,302 | 0.947 -> 0.945 |
| LVQ4X8 | 1K | 62 / 92 / 427 | 7.9% | 90% | 433 ms | 5.6 ms | 12,295 | 1,270 | 0.954 -> 0.940 |
| LVQ4X8 | 4K | 342 / 415 / 732 | 11.7% | 70% | 744 ms | 4.6 ms | 13,438 | 1,450 | 0.957 -> 0.945 |
| LVQ4X8 | 8K | 369 / 438 / 728 | 6.1% | 86% | 749 ms | 5.5 ms | 13,478 | 1,391 | 0.950 -> 0.947 |
| LVQ4X8 | 16K | 460 / 774 / 815 | 4.5% | 92% | 825 ms | 5.0 ms | 14,100 | 1,589 | 0.951 -> 0.950 |
| LeanVec4X8 | 256 | 25 / 34 / 172 | 11.9% | 78% | 177 ms | 3.7 ms | 13,477 | 1,415 | 0.945 -> 0.933 |
| LeanVec4X8 | 512 | 28 / 37 / 182 | 7.2% | 88% | 185 ms | 3.1 ms | 14,964 | 1,432 | 0.946 -> 0.943 |
| LeanVec4X8 | 1K | 34 / 44 / 191 | 4.6% | 94% | 195 ms | 3.7 ms | 14,334 | 1,411 | 0.951 -> 0.935 |
| LeanVec4X8 | 4K | 85 / 98 / 241 | 2.8% | 93% | 247 ms | 3.0 ms | 16,531 | 1,384 | 0.944 -> 0.932 |
| LeanVec4X8 | 8K | 126 / 142 / 274 | 2.2% | 96% | 277 ms | 2.9 ms | 16,812 | 1,438 | 0.946 -> 0.948 |
| LeanVec4X8 | 16K | 192 / 208 / 340 | 1.7% | 98% | 344 ms | 2.9 ms | 16,776 | 1,424 | 0.944 -> 0.942 |

Every kind ran at its recall@10 = 0.95 search window (FP32 50, SQ8 300, LVQ4X8 50, LeanVec4X8 55). Repairs per drain turn: 16 up to 1K, 256 at 4K and above (which already gives the full 16 drains at those sizes). One run per row.

- **Below 1K, a fixed per-pass cost dominates:** between 1K and 256 the median pause shrinks only from 39 to 29 ms (FP32), 42 to 33 ms (SQ8), 62 to 53 ms (LVQ4X8) and 34 to 25 ms (LeanVec4X8), while passes run about 3x as often, so the time spent compacting rises to 11-20%.
- **The worst search doesn't improve below 1K:** it is set by the one long pass per run.
- **Small batches also cost writes** for FP32, SQ8 and LVQ4X8 (10-20% fewer at 256), and leave more deletes unrepaired before each compaction (68-78% at 256, against 90-94% at 1K).
- **Above 1K, every pause and the worst search grow,** most for LVQ4X8 (median 342-460 ms at 4K-16K). In exchange, the compressed kinds serve more searches/s, because less of the run is spent compacting: SQ8 +7-8%, LVQ4X8 +9-15% and LeanVec4X8 +15-17% at 4K-16K against 1K. FP32's throughput is flat.
- **Recall:** no consistent trend with batch size.
- **So small batches are not a substitute for interruptible maintenance:** below 1K, each pass's fixed cost limits how short it gets.

</details>

### 2c. Cost

- **Search:** at matched recall, p99 is below HNSW's for every kind; the worst search is 195-563 ms against 114 ms for HNSW, and it tracks the longest compaction.
- **Compaction:** median 34-62 ms, and 99% of passes finish within 44-92 ms. One pass per 20-minute run (0.06-0.07% of 1,400-1,600) takes 191-558 ms and sets the worst search; it is always the 20th or about the 300th pass, and its cause is the next thing to look into.
- **Memory:** the 1.8x is for FP32 only (1.81x HNSW's peak RSS), because SVS keeps its own copy of each vector; SQ8, LVQ4X8 and LeanVec4X8 are about 1.3x (1.26-1.36x). Exact reverse edges add about 0.12 GB per 1M vectors.
- **Matched recall:** after the load, each kind's search window was raised until recall@10 reached 0.95: `EF_RUNTIME` 60 for HNSW, 50 for FP32 and LVQ4X8, 55 for LeanVec4X8 and 300 for SQ8.

![Worst search and search p99](images/svs-search-tail.png)

![Searches and writes per second under churn](images/svs-search-qps.png)

<details><summary>Search tail, throughput and correctness</summary>

| | HNSW | FP32 | SQ8 | LVQ4X8 | LeanVec4X8 |
|---|---|---|---|---|---|
| Worst search over 20 min | 114 ms | 563 ms | 451 ms | 433 ms | 195 ms |
| Search p99 | 12.0 ms | 6.9 ms | 4.6 ms | 5.6 ms | 3.7 ms |
| Searches/s | 6,273 | 7,900 | 5,227 | 12,295 | 14,334 |
| Writes/s | 858 | 1,449 | 1,428 | 1,270 | 1,411 |
| Search window (`EF_RUNTIME`) | 60 | 50 | 300 | 50 | 55 |
| Recall@10, start -> end | 0.950 -> 0.929 | 0.954 -> 0.940 | 0.953 -> 0.961 | 0.954 -> 0.940 | 0.951 -> 0.935 |

- **Correctness:** no search returned fewer than 10 results, out of about 48 million in the four SVS runs.
- **Recall over the run:** SVS ends at 0.935-0.961, HNSW at 0.929.
- **Why SQ8 needs a larger search window:** its recall flattens as the window grows (0.925 at 50, 0.940 at 100, 0.946 at 160, 0.950 at 250, 0.953 at 300), so reaching 0.95 takes a window 6x larger than FP32's, and each search visits that many more candidates. At window 50 SQ8 served 14,781 searches/s at recall 0.920; at 300, 5,227 at 0.953. Likely cause: SQ8 is a single 8-bit level, so its distances keep the quantization error, while LVQ4X8 and LeanVec4X8 re-rank candidates with a second, finer level (they reach 0.95 at windows 50 and 55). Consistent with the curves; not checked in the SVS code.

</details>

<details><summary>Compaction pause</summary>

![Compaction pause, median and longest](images/svs-compaction-pause.png)

| | FP32 | SQ8 | LVQ4X8 | LeanVec4X8 |
|---|---|---|---|---|
| Compaction, median / longest | 39 / 558 ms | 42 / 447 ms | 62 / 427 ms | 34 / 191 ms |
| Deletes repaired before compaction | 92% | 92% | 90% | 94% |
| Time spent compacting | 5.4% | 5.7% | 7.9% | 4.6% |

</details>

<details><summary>Memory</summary>

![Server peak RSS](images/svs-peak-memory.png)

| Peak RSS (GB) | HNSW | FP32 | SQ8 | LVQ4X8 | LeanVec4X8 |
|---|---|---|---|---|---|
| Load + 20 min churn | 4.17 | 7.56 | 5.25 | 5.66 | 5.49 |

- **SVS's own allocations (FP32):** 3.45 GB after the load, measured through valkey-search's allocator. The vectors alone are 1M x 768 x 4 bytes = 3.07 GB.
- **SVS keeps its own copy of each vector:** `add_points` copies it into the index's storage ([dynamic_index.h L1226-1229](https://github.com/intel/ScalableVectorSearch/blob/0227673/include/svs/concurrent/dynamic_index.h#L1226-L1229), then [L1066-1076](https://github.com/intel/ScalableVectorSearch/blob/0227673/include/svs/concurrent/dynamic_index.h#L1066-L1076)).
- **valkey-search's copy is the keyspace's:** valkey-search holds each vector in a record ([vector_svs.cc L1233](https://github.com/eshenayo/valkey-search/blob/88d8de5d8b6e50d7dd43a1e5f024520b2347632b/src/indexes/vector_svs.cc#L1233)) and, for HASH keys, shares that buffer with the hash field itself ([vector_registry.cc L184-217](https://github.com/eshenayo/valkey-search/blob/88d8de5d8b6e50d7dd43a1e5f024520b2347632b/src/vector_registry.cc#L184-L217), on by default). HNSW points at the same record ([hnswalg.h L154-160](https://github.com/eshenayo/valkey-search/blob/88d8de5d8b6e50d7dd43a1e5f024520b2347632b/third_party/hnswlib/hnswalg.h#L154-L160)), so HNSW has one copy and SVS two. The record is still needed for pre-filtered and range searches, returning vectors in results, and rebuilding the index from the keyspace.
- **So most of FP32's extra memory is likely SVS's copy:** SVS's 3.45-3.48 GB against 3.39 GB more than HNSW.
- **Exact reverse edges' own memory cost** (1K trigger, end of the 20-minute churn, same valkey-search build with an SVS without them):

| Exact reverse edges: without -> with | FP32 | SQ8 | LVQ4X8 | LeanVec4X8 |
|---|---|---|---|---|
| SVS's own allocations | 3.36 -> 3.48 GB (+3.5%) | 1.05 -> 1.16 GB (+11%) | 1.44 -> 1.56 GB (+8%) | 1.26 -> 1.38 GB (+9%) |
| Server RSS at the end | +0.19 GB (+2.6%) | +0.21 GB (+4%) | +0.22 GB (+4%) | +0.21 GB (+4%) |
| Server peak RSS | +0.12 GB (+1.6%) | +0.12 GB (+2.3%) | +0.14 GB (+2.5%) | +0.14 GB (+2.6%) |

- **A fixed amount, about 0.12 GB at 1M vectors,** for every kind. That matches 1M vectors x 32 edges x 4 bytes (0.128 GB), so it is likely the reverse-edge lists themselves; not checked in the SVS code. At a 16K trigger the peak RSS cost is the same (+2.0% FP32, +2.8% LeanVec4X8). Both sides start level after the load; the gap appears during churn. One run per cell.
- **Compressed kinds keep no full-precision copy:** after the conversion, LVQ / LeanVec hold only their compressed data.
- **Open question to SVS:** can uncompressed storage read caller-owned vectors instead of copying them?

</details>

## 3. Next

- **Compaction window:** the community's target is tens of milliseconds. Agreed with SVS on 2026-12-08: exact reverse edges with a small trigger; optimization work continues if necessary.
- **Long compaction passes:** find what makes the one long pass per run (191-558 ms, always the 20th or about the 300th) slow, since it sets the worst search.
- **`maxmemory`:** how SVS fails when memory runs out during a compaction, so valkey-search can degrade gracefully. Looking into it.
- **Ingestion policy:** reject writes an index can't take (an unusable index, a failed add), as agreed on 2026-12-03.

## Reference

**What the PR numbers mean** (names used on this page):

| Name on this page | PR | What it does | State |
|---|---|---|---|
| Two-stage delete | SVS [#487](https://github.com/intel/ScalableVectorSearch/pull/487) | Splits a delete into a quick mark and a graph-repair task the caller runs later | merged 2026-12-07 |
| Exact reverse edges | SVS [#508](https://github.com/intel/ScalableVectorSearch/pull/508) | Keeps each vector's list of incoming edges exact as the graph changes, which keeps compaction short | in review |
| Concurrent-delete fix | SVS [#512](https://github.com/intel/ScalableVectorSearch/pull/512) | Fixes [#510](https://github.com/intel/ScalableVectorSearch/issues/510): concurrent two-stage deletes could leave an index whose searches return too few results | in review |
| Background consolidation | fork [#77](https://github.com/eshenayo/valkey-search/pull/77) | valkey-search consolidates and compacts deleted slots in a background pass on the writer threads | merged |
| Background repairs | fork [#88](https://github.com/eshenayo/valkey-search/pull/88) | valkey-search runs each two-stage delete's repair task in the background, so compaction has little left to do | in review |

## Deep dive: best configuration and method

<details><summary>Best configuration</summary>

| Setting | Value |
|---|---|
| SVS | exact reverse edges |
| valkey-search | background repairs (fork [#88](https://github.com/eshenayo/valkey-search/pull/88)), no extra lock |
| Compaction trigger | 1K deleted ids (test-only knob; the default is 25% of live vectors) |
| Repair drains | 16 repairs per turn, so a 1K backlog gets up to 16 drains (default 256 per turn) |
| Search window | calibrated per kind to recall@10 >= 0.95 |

- **Why this one:** chosen from a sweep on FP32 and LeanVec4X8 of triggers from 1K to 16K and turn sizes from 16 to 256 ([section 2b](SVS-Valkey-Meeting-2026-12-10#2b-tradeoffs)).
- **Reproduce it:** fork branch [`bench/svs-best-config-not-for-merge`](https://github.com/eshenayo/valkey-search/tree/bench/svs-best-config-not-for-merge) (not for merge) documents the build and settings.

</details>

<details><summary>Method</summary>

- **Setup:** AWS r8i.4xlarge server (16 vCPU, Xeon 6975P-C), r8i.8xlarge client in the same placement group; Cohere 1M x 768-d, COSINE; 20 minutes of overwrites by 64 writers while 8 search; `svs-maintenance-threads 16`.
- **Matched graphs:** HNSW `M 16` / `EF_CONSTRUCTION 200`, SVS `GRAPH_MAX_DEGREE 32` / `CONSTRUCTION_WINDOW_SIZE 200`; each kind's search window calibrated after the load to recall@10 >= 0.95 (500 queries).
- **Client:** each searcher runs in its own process. Searches with fewer than 10 results are counted and left out of the latency and throughput figures.
- **Builds:**
  - Results in sections 2a and 2b: a prebuilt SVS with exact reverse edges, and valkey-search's background-repair prototype (fork [#88](https://github.com/eshenayo/valkey-search/pull/88)) without an extra lock, with test-only knobs for the trigger and repairs per turn.
  - HNSW reference: run in the same harness and calibrated to the same recall.
  - Memory cost of exact reverse edges: SVS main with and without exact reverse edges, both with background consolidation (fork [#77](https://github.com/eshenayo/valkey-search/pull/77)) and a 1K trigger.
  - Deleted-vectors runs (staged deletes on AWS, churn on bare metal): an earlier SVS build with two-stage delete and background consolidation or repairs, plus [valkey-io/valkey-search#1669](https://github.com/valkey-io/valkey-search/pull/1669). LVQ / LeanVec search results varied slightly between identical runs on this CPU (SVS [#504](https://github.com/intel/ScalableVectorSearch/issues/504)).
- **Runs:** one per cell.

</details>
