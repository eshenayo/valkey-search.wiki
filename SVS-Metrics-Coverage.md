# SVS_VAMANA metrics coverage audit

- Branches (heads as of the refresh):
  - base: `origin/intel-svs-vamana-submodule` at `702313f5` ([#81](https://github.com/eshenayo/valkey-search/pull/81) on `3d0fee4f`; audited at
    `6bd19b6e` on 2026-11-02). Pin: submodule `third_party/svs` at
    `6edac2f` (v0.5.0).
  - leanvec-lvq: `origin/intel-svs-vamana-submodule-leanvec-lvq` at
    `e5aeaf5c`, LVQ and LeanVec on top of the base. Same submodule pin for
    source builds, plus the prebuilt SVS C API tarball
    `svs-c-api-no-omp-2026-11-10-pr468` for `--svs-prebuilt`.
- SVS C API header: `third_party/svs/bindings/c/include/svs/c/svs_c.h` (at the pin, the same on both branches)
- Date: 2026-11-18
- Reference pages: https://valkey.io/topics/search-monitoring/ and
  https://valkey.io/topics/search-observables/
- Upstream PR: [valkey-io/valkey-search#1577](https://github.com/valkey-io/valkey-search/pull/1577) (open). Its head is the base branch,
  so the base rows describe what [#1577](https://github.com/valkey-io/valkey-search/pull/1577) would add upstream. Rows marked "(lvq)" exist only
  on the leanvec-lvq branch.
- Related: issue [eshenayo/valkey-search#10](https://github.com/eshenayo/valkey-search/issues/10) (closed); fork PRs [#54](https://github.com/eshenayo/valkey-search/pull/54), [#55](https://github.com/eshenayo/valkey-search/pull/55), [#17](https://github.com/eshenayo/valkey-search/pull/17), [#70](https://github.com/eshenayo/valkey-search/pull/70), [#71](https://github.com/eshenayo/valkey-search/pull/71), [#73](https://github.com/eshenayo/valkey-search/pull/73)

Line numbers in the Evidence column point into the base branch at `3d0fee4f`
unless marked "(lvq)", which point into the leanvec-lvq branch. The
`used_memory_bytes` rows point at `702313f5`, where #81 shifted
`vector_svs.cc` by a few lines.
`vs.cc` means `src/indexes/vector_svs.cc`. `vsearch.cc` means
`src/valkey_search.cc`.

## At a glance

| Surface | :green_circle: Implemented | :orange_circle: Partial gap | :red_circle: Gap | :black_circle: Blocked upstream | :white_circle: n/a |
|---|---|---|---|---|---|
| A. Operator: INFO SEARCH | 30 | 0 | 1 | 0 | 2 |
| B. User: FT.INFO and errors | 13 | 0 | 2 | 0 | 0 |
| C. Server log | 9 | 0 | 0 | 2 | 0 |
| D. Candidate SVS-specific metrics | 1 | 0 | 10 | 3 | 2 |

Gaps by priority. Three D rows are the fixes for gaps in A and B
(reclaimable memory, pending deletions, memory breakdown), so each of
those is listed once here. The P0 gap, SVS memory missing from INFO SEARCH
`used_memory_bytes` on Valkey 9.2+ ([#72](https://github.com/eshenayo/valkey-search/issues/72)), is fixed on the base branch by
[#81](https://github.com/eshenayo/valkey-search/pull/81) (2026-11-20); leanvec-lvq gets it when the base branch is merged
forward.
- :red_circle: P1: `index_reclaimable_memory` (A), FT.INFO pending
  deletions (B; fork PR [#77](https://github.com/eshenayo/valkey-search/pull/77), merged 2026-12-02, added FT.INFO `deleted_slots`), consolidate/compact failure counters and consolidation
  latency (D).
- :red_circle: P2: FT.INFO memory breakdown (B), consolidate/compact
  counts, conversion latency, errors by SVS code, huge-page tier hits, SVS
  version (D).

## Status definitions

| Status | Meaning |
|---|---|
| :green_circle: Exposed | Implemented: SVS-specific code emits or feeds the value |
| :green_circle: Exposed (agnostic) | Implemented: shared code covers SVS; there is no SVS-specific code |
| :orange_circle: Missing (partial) | Gap: SVS contributes some of the value but not all of it |
| :red_circle: Missing | Gap: valkey-search could provide it today from an SVS C API call it doesn't use, or from state it already holds, but doesn't |
| :black_circle: Unavailable | Blocked upstream: needs an SVS C API primitive that doesn't exist at the pin |
| :white_circle: n/a | Not applicable to SVS |

## Priority definitions

Priority rates how much an SVS_VAMANA operator or user depends on the
field, regardless of its status. For an Exposed row it says how much the
field is worth protecting with value-level tests. For a Missing or
Unavailable row it ranks the work to add it.

| Priority | Meaning |
|---|---|
| P0 | Needed to run SVS in production: alerting on failures, memory and capacity, data safety across save/load |
| P1 | Needed to diagnose an incident or explain unexpected behavior |
| P2 | Tuning, capacity planning or nice to have |
| n/a | Not relevant to SVS (another algorithm's field, or not vector-related) |

## Table A: operator surface (INFO SEARCH)

| Metric | Section | Status | Priority | Evidence | Notes |
|---|---|---|---|---|---|
| `number_of_indexes`, `number_of_attributes`, `total_indexed_documents`, `total_active_write_threads` | index_stats | :green_circle: Exposed (agnostic) | P2 | `src/schema_manager.cc` (schema-level counts) | No per-algorithm code |
| `number_of_vector_attributes` (dev) | index_stats | :green_circle: Exposed (agnostic) | P2 | `src/index_schema.cc:1258` uses `IsVectorIndex` | |
| `ingest_field_vector` (dev), `ingest_total_failures` (dev) | global_ingestion | :green_circle: Exposed (agnostic) | P1 | `src/index_schema.cc:875`, `:554`, `:583`; `vsearch.cc:182`, `:218` | Same fix as above |
| `background_indexing_status` | indexing | :green_circle: Exposed (agnostic) | P1 | `vsearch.cc` (indexing section) | |
| `num_cursors` | cursors | :green_circle: Exposed (agnostic) | P2 | | |
| `used_memory_bytes`, `used_memory_human` | memory | :green_circle: Exposed | P0 | `vsearch.cc:97-109` read `vmsdk::GetUsedMemoryCnt` (`vmsdk/src/memory_allocation.cc:29`). On Valkey 9.2.0-rc1 and later SVS graph and data blocks are mmap'd by the custom allocator, which reports each block both to `ValkeyModule_IncrExternalMemory` and to the module counter (`vs.cc:238-239`, `:250-251`). On 9.1 SVS uses its simple allocator (`operator new`), which the module counter already sees | Fixed by [#81](https://github.com/eshenayo/valkey-search/pull/81) ([#72](https://github.com/eshenayo/valkey-search/issues/72)); before it, `search_used_memory_bytes` grew 45.5 MiB on 9.2.0-rc1 against 97.5 MiB on 9.1.2 for 50,000 x 128-dim FLOAT32. (lvq) still missing until the base branch is merged forward. Tested by `test_svs_smoke.py::test_external_memory_tracks_svs_allocations` (grows with SVS allocations, gives them back after DROPINDEX) |
| `index_reclaimable_memory` | memory | :red_circle: **Missing** | P1 | Only hnswlib writes it (`third_party/hnswlib/hnswalg.h:207,1372,1447,1492`) | SVS counts unconsolidated deletes in `deleted_since_consolidate_` (`vector_svs.h:231`, `vs.cc:1143`, `:1202`) but never converts the count to bytes. It could be synthesized as deletes x bytes per vector |
| `successful_requests_count`, `failure_requests_count` | query | :green_circle: Exposed (agnostic) | P0 | `src/commands/ft_search.cc` | SVS errors arrive as `absl::Status` |
| `vector_requests_count`, `hybrid_requests_count`, `nonvector_requests_count` | query | :green_circle: Exposed (agnostic) | P2 | `src/query/search.cc:2105`, `:2108` | Counted at parse time, regardless of algorithm |
| `prefiltering_requests_count`, `inline_filtering_requests_count` | query | :green_circle: Exposed (agnostic) | P2 | `src/query/search.cc:1451` (`IsVectorIndex` gate), `:1478`, `:1492` | SVS takes the same `DoSearchVector` path |
| `result_record_dropped_count` | query | :green_circle: Exposed (agnostic) | P2 | `src/query/response_generator.cc` | |
| `rdb_load_success_cnt`, `rdb_load_failure_cnt`, `rdb_save_success_cnt`, `rdb_save_failure_cnt` | rdb | :green_circle: Exposed (agnostic) | P0 | `src/rdb_serialization.cc`; SVS implements `SaveIndexImpl` (`vs.cc:1441`) and `LoadFromRDB` (`vs.cc:723`) | |
| `string_interning_store_size` | string_interning | :green_circle: Exposed (agnostic) | n/a | | Not vector-related |
| `query_queue_size`, `reader_resumed_cnt`, `used_read_cpu`, `used_write_cpu`, `worker_pool_suspend_cnt`, `writer_queue_size`, `writer_resumed_cnt`, `writer_suspension_expired_cnt` | thread-pool | :green_circle: Exposed (agnostic) | P1 | | SVS runs on the calling reader or writer thread (custom threadpool) |
| `vector_registry_dedup_cnt`, `_entry_cnt`, `_pending_unshare_cnt`, `_shared_externally_cnt`, `_shared_externally_errors`, `_sharing_active` | vector_registry | :green_circle: Exposed (agnostic) | P2 | `src/index_schema.cc` ingest uses `VectorRegistry::DedupOrConstruct` for every vector index | Caveat: SVS also keeps its own internal copy (fp32, FP16 or SQ8; (lvq) also LVQ or LeanVec), so registry dedup does not shrink SVS storage. `RAW_VECTOR_STORAGE` is defined (`src/index_schema.proto:140-164`) but nothing reads it |
| `search_vector_externing_*` (6 fields on search-monitoring) | vector_externing | :green_circle: Exposed (agnostic) | P2 | | Older name for the vector_registry fields |
| `compatibility-invalid_data_drops_key` | compatibility | :green_circle: Exposed (agnostic) | P2 | `src/index_schema.cc:820` (fires on `kInvalidData`) | SVS rejects non-finite vectors with `InvalidArgumentError` (`vs.cc:444`), so they count in `add_subscription_failure_count`, not here. HNSW accepts non-finite vectors, so there is no counterpart |
| `add/modify/remove_subscription_{successful,failure,skipped}_count` | subscription | :green_circle: Exposed (agnostic) | P1 | `vsearch.cc` `CreateSubscriptionInfoFields`; `src/index_schema.cc:547-590` | |
| `coordinator_*` (20 fields) | coordinator | :green_circle: Exposed (agnostic) | P2 | | Cluster gRPC; no per-algorithm data |
| `hnsw_*_exceptions_count` (6) | hnswlib | :white_circle: n/a | n/a | `vsearch.cc:510-540` | SVS equivalents are in the next row |
| `svs_add_exceptions_count` | svs | :green_circle: Exposed | P0 | Field `vsearch.cc:545`; incremented in `vs.cc:1363` (`AddPoint`) | Input-validation rejections (non-finite, wrong size) don't count; only SVS call failures do |
| `svs_remove_exceptions_count` | svs | :green_circle: Exposed | P0 | `vsearch.cc:551`; `vs.cc:1140` | |
| `svs_modify_exceptions_count` | svs | :green_circle: Exposed | P0 | `vsearch.cc:557`; `vs.cc:1198`, `:1211` | |
| `svs_search_exceptions_count` | svs | :green_circle: Exposed | P0 | `vsearch.cc:563`; `vs.cc:960`, `:974` | |
| `svs_create_exceptions_count` | svs | :green_circle: Exposed | P0 | `vsearch.cc:569`; `vs.cc:608` (build), `:863` (RDB load) | |
| `svs_duplicate_label_on_load_count` | svs | :green_circle: Exposed | P1 | `vsearch.cc:575`; `vs.cc:1541` | |
| `svs_conversions_count` | svs | :green_circle: Exposed | P1 | `vsearch.cc:581`; `vs.cc:1351`; (lvq) `vs.cc:1843` | SQ8 conversion after `TRAINING_THRESHOLD`; (lvq) also LVQ and LeanVec |
| `svs_conversion_failures_count` | svs | :green_circle: Exposed | P1 | `vsearch.cc:587`; `vs.cc:1342`; (lvq) `vs.cc:1828` | (lvq) Also counts a conversion skipped because the estimated peak memory exceeds what is available (fork PR [#73](https://github.com/eshenayo/valkey-search/pull/73)). The retry back-off after a failure (2, 4, 8, ... writes, capped at `TRAINING_THRESHOLD`) is only logged, not exposed |
| `svs_unavailable_indexes` | svs | :green_circle: Exposed | P1 | Field `vsearch.cc:593`; gauge `src/metrics.h:93`; `++` `vs.cc:684` (`Create`), `--` `vs.cc:648` (destructor). (lvq) `vsearch.cc:594`, `vs.cc:1071` | Count of SVS_VAMANA indexes loaded without storage because this build can't create their compression (from an RDB or a definition written by another build). Such an index tracks its keys and fails searches that need its storage (fork PRs [#70](https://github.com/eshenayo/valkey-search/pull/70), [#71](https://github.com/eshenayo/valkey-search/pull/71)). (lvq) Also counts LVQ/LeanVec on a build or CPU that doesn't support them |
| `svs_c_api_prebuilt` (lvq) | svs | :green_circle: Exposed | P2 | (lvq) `vsearch.cc:600`; `SvsCApiPrebuilt` in `src/indexes/svs_capabilities.h` | 1 if linked against the prebuilt SVS C API (`--svs-prebuilt`), else 0 |
| `svs_lvq_leanvec_supported` (lvq) | svs | :green_circle: Exposed | P1 | (lvq) `vsearch.cc:606` (`VisibleIf(SvsCApiPrebuilt)`); `SvsLvqLeanVecSupported` in `src/indexes/svs_capabilities.h` | 1 if this build and CPU can create LVQ and LeanVec, else 0. Reported only when `svs_c_api_prebuilt` is 1 |
| `flat_vector_index_search_latency_usec`, `hnsw_vector_index_search_latency_usec` | latency | :white_circle: n/a | n/a | `vsearch.cc:946`, `:959` | SVS equivalent is in the next row |
| `svs_vector_index_search_latency_usec` | latency | :green_circle: Exposed | P0 | Field `vsearch.cc:971`; sampled at `src/query/search.cc:223-224` (`kSVS` case) | Same sampling scheme as HNSW and FLAT |

## Table B: user surface (FT.INFO and errors)

FT.INFO output comes from `VectorBase::RespondWithInfo` (`src/indexes/vector_base.cc:445-454`) plus `VectorSVS::RespondWithInfoImpl` (`vs.cc:1384-1436`).

| Field | Status | Priority | Evidence | Notes |
|---|---|---|---|---|
| `capacity` | :green_circle: Exposed | P2 | `vector_base.cc:445`; `vs.cc:908` returns `INITIAL_CAP` | Growth happens in SVS blocks |
| `dimensions`, `distance_metric`, `size` | :green_circle: Exposed (agnostic) | P1 | `vector_base.cc:447-454` | |
| `data_type` | :green_circle: Exposed | P2 | `EmitDataTypeInfo` (`vs.cc:1385`) | |
| `algorithm.name` (`SVS_VAMANA`) | :green_circle: Exposed | P2 | `vs.cc:1390-1396` | |
| `graph_max_degree`, `construction_window_size`, `search_window_size` | :green_circle: Exposed | P2 | `vs.cc:1397-1402` | Values from `build_config_` |
| `alpha` | :green_circle: Exposed | P2 | `vs.cc:1403-1405` (`EffectiveAlpha`) | The effective value, including the per-metric default |
| `compression` | :green_circle: Exposed | P1 | `vs.cc:1406-1412` | Proto enum name, e.g. `SVS_COMPRESSION_SQ8`; a compression this build doesn't define shows its number |
| `training_threshold`, `compression_pending` | :green_circle: Exposed | P1 | `vs.cc:1417-1423`; (lvq) `vs.cc:1911-1917` | Base: SQ8 only. (lvq) Also LVQ and LeanVec. `compression_pending` is 0 for an LVQ/LeanVec field whose storage is unavailable |
| `unavailable` | :green_circle: Exposed | P1 | `vs.cc:1413-1416`; (lvq) `vs.cc:1907-1910` | Reason string, present only for an index this build can't create storage for; the same reason fails searches with `Unimplemented` (`vs.cc:921-922`). Counted in `svs_unavailable_indexes` |
| `leanvec_dims`, `training_query_count` (lvq) | :green_circle: Exposed | P2 | (lvq) `vs.cc:1918-1923` | Only for LeanVec. `leanvec_dims` is the reduced dimension count; `training_query_count` is how many training vectors act as queries (0 means PCA) |
| `memory_bytes` | :green_circle: Exposed | P0 | `vs.cc:1424-1435` (`svs_index_get_memory_usage`, svs_c.h:1686) | Tested in `integration/test_svs_smoke.py:838` |
| Memory breakdown (graph, data, metadata) | :red_circle: **Missing** | P2 | `svs_index_get_memory_breakdown` exists (svs_c.h:1698); the base `vs.cc` never calls it. (lvq) `MaybeConvert` calls it (`vs.cc:1794`) for the conversion-memory estimate but doesn't expose it | Would show graph cost vs. vector cost per index |
| Pending deletions (not yet consolidated) | :green_circle: Exposed | P1 | FT.INFO `deleted_slots`, from the deleted-id list | Added by fork PR [#77](https://github.com/eshenayo/valkey-search/pull/77) (merged 2026-12-02); explains `memory_bytes` not dropping after deletes |
| Index-level `num_docs`, `num_records`, `hash_indexing_failures`, `backfill_*`, `mutation_queue_size`, `recent_mutations_queue_delay`, `state` | :green_circle: Exposed (agnostic) | P1 | `src/index_schema.cc` `RespondWithInfo` (`:1291`; `hash_indexing_failures` at `:1367`) | `hash_indexing_failures` counts skipped records, not failures, so a rejected non-finite SVS vector doesn't show here |
| SVS error to user-error mapping | :green_circle: Exposed | P0 | `SvsErrorToStatus` in `vs.cc`: `INVALID_ARGUMENT` -> InvalidArgument; `OUT_OF_MEMORY` -> ResourceExhausted; `NOT_IMPLEMENTED` and `UNSUPPORTED_HW` -> Unimplemented; anything else -> Internal. The message is prefixed `SVS <phase>:` | |

## Table C: server log

| Log line | Level | Status | Priority | Evidence |
|---|---|---|---|---|
| SVS-internal logs forwarded as `SVS[<attribute>]` (per index) or `SVS[global]` | per SVS level | :green_circle: Exposed | P1 | `SvsLogCallback` `vs.cc:369`; per-index logger `:570`; `InitSvsLogging` `:627` |
| `SVS index loaded: attribute=..., num_elements=..., compression=...` | NOTICE | :green_circle: Exposed | P1 | `vs.cc:877`; (lvq) `:1270` |
| SVS version mismatch between the saved index and this build | WARNING | :green_circle: Exposed | P1 | `vs.cc:782` (saved by a build that couldn't create the storage), `:787` (version mismatch) |
| `SVS_VAMANA consolidate failed` / `compact failed` | WARNING (every 10 s) | :green_circle: Exposed | P0 | `vs.cc:1278`, `:1290`; (lvq) `:1678`, `:1690` |
| `SVS_VAMANA compression failed; the index stays uncompressed` | WARNING (every 10 s) | :green_circle: Exposed | P1 | `vs.cc:1343`; (lvq) `:1836`, which adds "and tries again after N more writes" and the reason (the only place the back-off is visible) |
| `SVS_VAMANA index <attribute>: LeanVec trained out-of-distribution on N data vectors and M queries` (or `with PCA` when M is 0) (lvq) | NOTICE | :green_circle: Exposed | P2 | (lvq) `vs.cc:1755-1759` |
| `SVS_VAMANA index <attribute>: <reason>. It tracks its keys; searches that need its storage fail ...` | WARNING | :green_circle: Exposed | P1 | `vs.cc:685-690`; (lvq) `vs.cc:1072-1077` |
| `SVS_VAMANA index rebuilt from N vectors in the keyspace` | NOTICE | :green_circle: Exposed | P1 | `vs.cc:1588`; (lvq) `:2088` |
| Add/Modify/Remove failed; `RemoveRecordDueToError` | WARNING (throttled) | :green_circle: Exposed (agnostic) | P1 | `src/index_schema.cc:546-590`; `src/indexes/vector_base.cc` |
| Index growth (HNSW: "Resizing HNSW Index") | WARNING | :black_circle: Unavailable | P2 | The C API has no growth or resize event; SVS grows by block internally |
| Load-validation bypass (HNSW: "load validation is disabled") | WARNING | :black_circle: Unavailable | P2 | The C API exposes no load-validation mode or soft-warning code |

## Table D: candidate SVS-specific metrics

| Candidate | Surface | Status | Priority | Source | Value / effort |
|---|---|---|---|---|---|
| Total SVS allocator bytes (module-wide) | INFO SEARCH memory | :green_circle: Exposed | P0 | Folded into `used_memory_bytes` (`vs.cc:239`, `:251`) | Done by [#81](https://github.com/eshenayo/valkey-search/pull/81); no separate field |
| Reclaimable bytes from SVS deletes | INFO SEARCH `index_reclaimable_memory` | :red_circle: **Missing** | P1 | `deleted_since_consolidate_` x bytes per vector | High value, low effort: matches HNSW |
| Consolidation and compaction counts | INFO SEARCH `svs` | :red_circle: **Missing** | P2 | valkey-search drives `MaybeConsolidate` (`vs.cc:1265`) | Medium value, low effort |
| Consolidate and compact failure counts | INFO SEARCH `svs` | :red_circle: **Missing** | P1 | Today they are only logged (`vs.cc:1278`, `:1290`) | Medium value, low effort: makes the failure alertable |
| Consolidation latency | INFO SEARCH latency | :red_circle: **Missing** | P1 | Time the `MaybeConsolidate` call | Medium value: consolidation is a full-graph pass that blocks writers |
| Compression conversion latency (SQ8; (lvq) also LVQ and LeanVec) | INFO SEARCH latency | :red_circle: **Missing** | P2 | Time `MaybeConvert` (`vs.cc:1310`) | Low to medium value: conversions are rare |
| SVS errors by `svs_error_code` (OOM, UNSUPPORTED_HW, ...) | INFO SEARCH `svs` | :red_circle: **Missing** | P2 | `SvsErrorToStatus` already switches on the code | Low to medium value |
| Huge-page tier hits (MAP_HUGETLB, THP, plain mmap) | INFO SEARCH `svs` (dev) | :red_circle: **Missing** | P2 | Allocator branches (`SvsAllocatorAllocate`, `vs.cc:208`) | Low value: useful for tuning huge pages |
| SVS library version | INFO SEARCH | :red_circle: **Missing** | P2 | `svs_get_version_string` (svs_c.h:697) | Low value: helps match the version-mismatch WARNING |
| Per-index memory breakdown | FT.INFO | :red_circle: **Missing** | P2 | svs_c.h:1698 | See Table B. (lvq) The conversion-memory estimate already calls it (`vs.cc:1794`) |
| Per-index pending deletions | FT.INFO | :green_circle: Exposed | P1 | `deleted_slots` | See Table B; added by fork PR [#77](https://github.com/eshenayo/valkey-search/pull/77) (merged 2026-12-02) |
| Search work statistics (distance computations, visited nodes, hops) | INFO SEARCH / FT.PROFILE | :black_circle: Unavailable | P2 | Not in svs_c.h | Needs an upstream C API change |
| Tombstone count reported by SVS itself | FT.INFO | :black_circle: Unavailable | P2 | `svs_index_get_size` returns only live entries (svs_c.h:1452) | valkey-search's own count (above) is the workaround |
| Graph-growth or resize events | log / INFO | :black_circle: Unavailable | P2 | Not in svs_c.h | |
| Threadpool size | FT.INFO | :white_circle: n/a | n/a | `svs_index_get_num_threads` (svs_c.h:1658) | Low value: the threadpool contract is fixed on the valkey-search side |
| Per-index search latency | FT.INFO | :white_circle: n/a | n/a | | HNSW doesn't have it either |

## Gaps and recommendations (Missing only, ranked)

1. **P1: `index_reclaimable_memory` ignores SVS deletes.** Feed it from
   `deleted_since_consolidate_` and reset it on consolidate or save, as
   hnswlib does.
2. **P1: consolidate and compact failures and latency are visible only
   in WARNING logs.** Add failure counters (so they can be alerted on) and
   a consolidation latency histogram. Plain consolidate/compact counts are
   P2.
3. **P1: FT.INFO lacks the pending-deletion count.** It explains why
   `memory_bytes` doesn't drop after deletes. Fork PR [#77](https://github.com/eshenayo/valkey-search/pull/77) (merged 2026-12-02) added `deleted_slots`. The memory breakdown is P2.
4. P2: errors by code, conversion latency, huge-page tier hits, SVS
   version.

Unavailable without upstream SVS work: search work statistics,
SVS-native tombstone count, growth events, load-validation mode.

## Documentation note

The valkey.io pages have no `svs_*` fields because SVS_VAMANA is not
upstream yet: [valkey-io/valkey-search#1577](https://github.com/valkey-io/valkey-search/pull/1577) is still open. That PR's docs
add them:
- `docs/topics/search-observables.md:42-50` lists the 9 `svs` counters
  and `:59` `svs_vector_index_search_latency_usec`. (lvq) The same page also
  lists `svs_c_api_prebuilt` and `svs_lvq_leanvec_supported`.
- `docs/commands/ft.info.md:109-122` covers the SVS_VAMANA FT.INFO block.

The published pages pick these up when [#1577](https://github.com/valkey-io/valkey-search/pull/1577) merges. In Table A, "n/a"
for the HNSW and FLAT rows and "Exposed" for the `svs_*` rows are
relative to [#1577](https://github.com/valkey-io/valkey-search/pull/1577), not to the published docs. The [#1577](https://github.com/valkey-io/valkey-search/pull/1577) docs describe the
version dependence of SVS memory accounting (`docs/commands/ft.create.md`
"SVS_VAMANA notes", and a caveat in `QUICK_START.md`). Since [#81](https://github.com/eshenayo/valkey-search/pull/81),
`ft.create.md:141` also says SVS allocations count toward INFO SEARCH
`used_memory_bytes`.

## Test coverage of exposed rows (spot check)

- `integration/test_info.py:143-160`: the `svs_*` fields (including `svs_unavailable_indexes`; (lvq) also `svs_c_api_prebuilt` and `svs_lvq_leanvec_supported`) and
  `svs_vector_index_search_latency_usec` are present. Only presence is
  checked, not values.
- `integration/test_svs_smoke.py:360-369`: `svs_conversions_count`
  increments after SQ8 conversion.
- `integration/test_svs_smoke.py:838-860`: `memory_bytes` is 0 before the
  first add and grows after.
- `integration/test_svs_smoke.py:92-104`: SVS memory is tracked through
  `used_memory_module_external` (INFO debug), not INFO SEARCH.
