# SVS: C API error handling

Back to [SVS Migration: Status](SVS-valkey%E2%80%90search-submodule-Migration-Plan)

Audit of valkey-search's SVS_VAMANA integration (`src/indexes/vector_svs.cc`), as of 2026-12-01. It covers the submodule branch with [#77](https://github.com/eshenayo/valkey-search/pull/77) (background consolidation, at `08736afa`) and the extra calls on the LVQ / LeanVec branch.

Filed with SVS as [#500](https://github.com/intel/ScalableVectorSearch/issues/500).

## Summary

- **No error-code-specific handling.** Every failing SVS call goes through one mapping,
  `SvsErrorToStatus`: INVALID_ARGUMENT to InvalidArgument, OUT_OF_MEMORY to ResourceExhausted,
  NOT_IMPLEMENTED and UNSUPPORTED_HW to Unimplemented, everything else to Internal. The code picks
  the status class and the message; no path branches on the code. So valkey-search needs no new
  error codes.
- **What it relies on is the state after a failure.** After a failed call it keeps using the index
  (and on a failed add, it untracks the key and may add the same id again later). Each guarantee
  below is a requirement on SVS.
- **No exception may escape the C API, and nothing may abort.** valkey-search runs inside the Valkey
  server process, so an escaped exception, `std::terminate` or `abort` takes the whole server down.

## How each failure surfaces

| SVS call | Where | On failure, valkey-search | What the user sees |
|---|---|---|---|
| `svs_index_build_dynamic_ex` | first vector of an index | returns the error; the add fails | key not indexed (see writes) |
| `svs_index_dynamic_add_points` | insert; second half of modify | counts `svs_add_exceptions` / `svs_modify_exceptions`, untracks the key, removes it from the index | HSET already returned OK; the key is missing from the index; the attribute's failure count and `ingest_total_failures` increase; a log line |
| `svs_index_dynamic_delete_points` | delete; first half of modify | counts `svs_remove_exceptions`, drops the key from its own map anyway | key gone from search results either way |
| `svs_index_search_topk` | FT.SEARCH | counts `svs_search_exceptions`, returns the error | FT.SEARCH returns an error |
| `svs_index_dynamic_consolidate` | background pass (inline on non-FINE_GRAIN) | logs a rate-limited warning, keeps the deleted-id count, retries on a later delete | none; deleted slots stay until a pass succeeds |
| `svs_index_dynamic_compact` | after consolidate | same as consolidate | none; memory not reclaimed until a pass succeeds |
| `svs_index_convert_dynamic_ex` | SQ8 / LVQ / LeanVec conversion at the training threshold | counts `svs_conversion_failures`; keeps the uncompressed index; retries with backoff (LVQ branch) | index stays uncompressed (more memory) |
| `svs_leanvec_training_data_build`, `svs_index_reconstruct` (LVQ branch) | LeanVec training before conversion | same as conversion | same |
| `svs_index_save_stream` | SAVE, BGSAVE (fork child), replica full sync, DEBUG RELOAD | returns the error | the whole SAVE / BGSAVE fails; persistence and full sync fail |
| `svs_index_load_stream_dynamic_ex` | RDB load | returns the error | RDB load fails, so the server doesn't start (unless `search.skip-rdb-load`) |
| `svs_storage_create_*`, builder setup | FT.CREATE (and load) | returns the error | FT.CREATE fails (for example LVQ on a CPU without the needed ISA: UNSUPPORTED_HW) |
| `svs_index_get_size`, `svs_index_get_memory_usage`, `svs_index_dynamic_get_sync_kind`, `has_id`, memory breakdown | sizing, FT.INFO, conversion checks | treated as 0 / unknown, or the calling operation fails | FT.INFO shows the last value; a load fails if the sync kind can't be read |

## Callbacks valkey-search gives SVS

- **Allocator** (`svs_index_builder_set_allocator_custom`): `mmap`-based. It returns NULL on failure,
  as the header documents, and never throws. Memory is accounted to Valkey with
  `ValkeyModule_IncrExternalMemory`.
- **Thread pool** (`svs_index_builder_set_threadpool_custom`): runs work on the calling thread, or on
  helper threads during background maintenance. It relies on SVS catching exceptions inside each
  `parallel_for` iteration, which the C API does (it records them and rethrows after the call
  returns).
- **Stream adapters** (save / load): they report I/O failure by returning false and keep the reason
  themselves; valkey-search prefers that reason over SVS's message.
- **Logger**: forwards to the Valkey log; never throws.

## What valkey-search needs from SVS

Each item is a guarantee valkey-search already relies on. For each, the question for SVS is whether
it holds, including under OUT_OF_MEMORY.

1. **Failed `add_points`:** the index is unchanged. No slot is left Pending or partly linked, the id
   isn't present, and a later `add_points` with the same id succeeds.
2. **Failed `delete_points`:** the id is either fully deleted or still fully present, never in
   between. A later `add_points` of the same id must not fail as a duplicate.
3. **Failed `consolidate`:** the index stays valid and searchable, and a later `consolidate` or
   `compact` can finish the work.
4. **Failed `compact`:** the index stays valid and searchable, with no half-moved slots or dangling
   edges. Compaction moves slots in place, so this is the strongest requirement. A later pass must
   be able to compact again.
5. **Failed `convert`:** the source index is untouched and still usable.
6. **Failed `save_stream`:** the live index stays valid. A foreground SAVE runs on the live index,
   and SVS consolidates and compacts it before writing, so a failure partway through must leave
   it as valid as items 3 and 4 do.
7. **Failed `load_stream`:** no leaked memory or threads, and the error is returned.
8. **Failed `search`:** no state change.
9. **Out of memory anywhere,** including in background consolidation and compaction on helper threads:
   reported as SVS_ERROR_OUT_OF_MEMORY, never `std::terminate` or `abort`. This includes
   destructors, `noexcept` functions, and code on threads SVS starts itself.
10. **No `assert` / `abort` in release builds** for conditions a caller could trigger (corrupt input,
    resource exhaustion). Consistency checks should throw, as `compact()`'s graph check in #487 does,
    so the C API returns an error.

## Errors that can actually happen in a deployment

- **OUT_OF_MEMORY:** `mmap` fails under memory pressure. Valkey's `maxmemory` doesn't stop SVS's
  allocations (they are accounted but not refused), so the operating system is the limit. This is
  the most likely runtime failure, and items 1, 3, 4 and 9 matter most for it.
- **Load errors:** a corrupt or truncated RDB. valkey-search checks the SVS version recorded in its
  RDB header first. If it differs, it skips SVS's data and rebuilds the index from the keys, so SVS
  only ever reads data written by its own version.
- **UNSUPPORTED_HW:** LVQ / LeanVec on a CPU without the required instructions, at FT.CREATE or on
  load.
- **INVALID_ARGUMENT / NOT_IMPLEMENTED:** only from valkey-search bugs. It validates dimensions,
  types and parameters before calling, and always passes one vector or id per call.

## Suggested way to settle the list

1. SVS confirms or corrects items 1-10 for each call (code review of the C API wrappers and the
   concurrent index's failure paths).
2. valkey-search adds failure-injection tests through its custom allocator (fail the Nth
   allocation) around add, delete, consolidate, compact, convert and save, checking afterwards
   that the index is searchable, its counts agree, and the next operation succeeds. That tests
   items 1-6 and 9 directly and finds the cases to fix.
