# SVS Migration: Status

**As of 2026-12-09.** Intel's Scalable Vector Search (SVS) as the `SVS_VAMANA` vector index in valkey-search. Each item links to a details page.

Status: **Done** · **In progress** · **Blocked** (waiting on SVS or a review) · **Not started**

## Goals

| Goal | Fork branch | Upstream PR | Status |
|---|---|---|---|
| **Open implementation**: `SVS_VAMANA` with `NONE` / `FP16` / `SQ8`, built from the SVS C API as a submodule | `intel-svs-vamana-submodule` | [#1577](https://github.com/valkey-io/valkey-search/pull/1577): in sync with upstream main after 1.3.0, DCO passing, mergeable; waits for maintainer CI approval and a second review | **In progress** |
| **Proprietary implementation**: LVQ and LeanVec through the prebuilt SVS C API | `intel-svs-vamana-submodule-leanvec-lvq` | Not opened yet (PR2). The feature is complete ([#62](https://github.com/eshenayo/valkey-search/issues/62)) | **In progress** |

## Remaining to closure

### Open implementation

| Item | Status | Waiting on | Details |
|---|---|---|---|
| Sync to valkey-search 1.3.0, DCO fix | **Done 2026-12-08** (synced head `f2076ee6`; unit, integration, ASAN and TSAN suites pass). Head now `a29c25bc` after the 2026-12-09 commits (aarch64 Linux build, redacted log field names, parameter bounds) | -- | [Upstream PR #1577](SVS-Upstream-PR-1577) Synced with upstream main again on 2026-12-17 (18 commits, merge `6bc8c5e9`): no conflicts, DCO passes, mergeable. |
| Second review, upstream CI | Blocked | Maintainer approval of the CI workflows; Frank-Gu-81 and BCathcart are requested | [#1577 merge readiness](SVS-1577-Merge-Readiness) |
| Deleted slots: background consolidation ([#77](https://github.com/eshenayo/valkey-search/pull/77), merged 2026-12-02) and the SVS submodule update ([#83](https://github.com/eshenayo/valkey-search/pull/83), draft) | In progress | #83's review. SVS [#487](https://github.com/intel/ScalableVectorSearch/pull/487) merged 2026-12-07. With the best configuration (SVS [#508](https://github.com/intel/ScalableVectorSearch/pull/508) exact reverse edges, draft, plus [#512](https://github.com/intel/ScalableVectorSearch/pull/512) and background repairs, 1K-delete trigger), the median compaction is 34-62 ms and the worst search 195-563 ms against 114 ms for HNSW, at matched recall on AWS ([meeting page](SVS-Valkey-Meeting-2026-12-10#2c-cost)) | [Deleted slots and updates](SVS-Deleted-Slots-and-Updates) |
| Background repairs ([#88](https://github.com/eshenayo/valkey-search/pull/88), draft; optional for #1577) | Blocked | SVS [#510](https://github.com/intel/ScalableVectorSearch/issues/510) (concurrent two-stage deletes), fix [#512](https://github.com/intel/ScalableVectorSearch/pull/512) in review. With SVS #508 and #512, the best-configuration runs returned no short results, but the C API repro still fails 4.5-7.5% of rounds without a lock | [Deleted slots and updates](SVS-Deleted-Slots-and-Updates) |
| Save without rewriting the index | Ready | SVS [#470](https://github.com/intel/ScalableVectorSearch/pull/470) merged 2026-12-02; #1577 gets it with [#83](https://github.com/eshenayo/valkey-search/pull/83) | [Save and load](SVS-Save-and-Load) |
| Huge-page allocator ([#65](https://github.com/eshenayo/valkey-search/issues/65)) | **Done 2026-12-15** ([#93](https://github.com/eshenayo/valkey-search/pull/93)): SVS blocks of 2 MiB or more use upstream's THP allocation from [#1647](https://github.com/valkey-io/valkey-search/pull/1647); the `MAP_HUGETLB` tier is gone. In the LVQ branch since #95 | -- | [Upstream PR #1577](SVS-Upstream-PR-1577) |
| Maintenance on the existing thread pools ([#91](https://github.com/eshenayo/valkey-search/issues/91), community ask 2026-12-03); behaviour near `maxmemory` | Not started | -- | [Upstream PR #1577](SVS-Upstream-PR-1577) |
| SVS metrics (P1 / P2 gaps) | Not started | #77 (merged) added FT.INFO `deleted_slots`; the other gaps are open | [SVS Metrics Coverage](SVS-Metrics-Coverage) |
| Native range search; filtered search; interruptible searches | Not started | SVS [#480](https://github.com/intel/ScalableVectorSearch/pull/480) (range, open) and the filtered-search PRs. The cancellation callback ([#484](https://github.com/intel/ScalableVectorSearch/pull/484)) merged 2026-12-08, after #83's SVS pin | [Search features](SVS-Search-Features) |
| Builds without SVS ([#58](https://github.com/eshenayo/valkey-search/issues/58)), `RAW_VECTOR_STORAGE` ([#14](https://github.com/eshenayo/valkey-search/issues/14)) | Not started | -- | [Upstream PR #1577](SVS-Upstream-PR-1577) |

### Proprietary implementation

| Item | Status | Waiting on | Details |
|---|---|---|---|
| Sync with the submodule branch (valkey-search 1.3.0 and later) | **Done 2026-12-18** ([#95](https://github.com/eshenayo/valkey-search/pull/95), merge `c53b3b2e`), prebuilt pin `svs-c-api-no-omp-2026-12-17-313` | A package with SVS [#518](https://github.com/intel/ScalableVectorSearch/pull/518): on 313, CI on Intel fails 2 concurrent-add unit tests (a vector added by concurrent writers isn't found), the bug #518 fixes. Background repairs (#88 stack) are not in this branch yet | [LVQ and LeanVec](SVS-LVQ-and-LeanVec) |
| SVS save/load package | **Done 2026-12-03** ([#85](https://github.com/eshenayo/valkey-search/pull/85), superseding [#82](https://github.com/eshenayo/valkey-search/pull/82)) | -- | [Save and load](SVS-Save-and-Load) |
| Repeated searches differ on Xeon 6975P (FP16, LVQ, LeanVec) ([#86](https://github.com/eshenayo/valkey-search/issues/86)) | Blocked | SVS [#504](https://github.com/intel/ScalableVectorSearch/issues/504) | [LVQ and LeanVec](SVS-LVQ-and-LeanVec) |
| LVQ / LeanVec follow-ups ([#80](https://github.com/eshenayo/valkey-search/issues/80)): OOD training pause, costs beyond 768-d, SVS asks | Not started | SVS, for the asks | [LVQ and LeanVec](SVS-LVQ-and-LeanVec) |

## Recently done

- 2026-12-18: the LVQ / LeanVec branch synced with the submodule branch and pinned to package 313 ([#95](https://github.com/eshenayo/valkey-search/pull/95), merged); two concurrent-add unit tests fail on it until a package with SVS #518 exists.
- 2026-12-17: #1577 synced with upstream main again (18 commits); the SVS_VAMANA docs page is in the search menu (`docs/nav.yml`).
- 2026-12-15: SVS blocks use upstream's THP huge-page allocation ([#93](https://github.com/eshenayo/valkey-search/pull/93)).
- 2026-12-09: best benchmark configuration chosen (1K-delete trigger, 16 repairs per drain turn) and pushed as fork branch [`bench/svs-best-config-not-for-merge`](https://github.com/eshenayo/valkey-search/tree/bench/svs-best-config-not-for-merge) ([meeting page](SVS-Valkey-Meeting-2026-12-10#2c-cost)); memory cost of exact reverse edges measured, about 0.12 GB at 1M vectors; #1577 builds SVS_VAMANA on aarch64 Linux too.
- 2026-12-08: #1577 synced with upstream main after 1.3.0, with DCO remediation for the three flagged commits; the SVS thread-count tests no longer count jemalloc's threads (the cause of [#84](https://github.com/eshenayo/valkey-search/issues/84)). SVS [#484](https://github.com/intel/ScalableVectorSearch/pull/484) merged (cancellation callback; closes our [#400](https://github.com/intel/ScalableVectorSearch/issues/400)).
- 2026-12-07: SVS [#487](https://github.com/intel/ScalableVectorSearch/pull/487) merged (cheaper compaction, two-stage delete).
- 2026-12-03: LVQ / LeanVec on the SVS save/load package ([#85](https://github.com/eshenayo/valkey-search/pull/85)).
- 2026-12-02: background consolidation ([#77](https://github.com/eshenayo/valkey-search/pull/77)) merged; SVS [#470](https://github.com/intel/ScalableVectorSearch/pull/470) merged (save without consolidating).
- 2026-12-01: save and load at or better than HNSW at 50K and 80K ([posted on SVS #470](https://github.com/intel/ScalableVectorSearch/pull/470#issuecomment-7329461741)).
- 2026-11-23: SVS [#427](https://github.com/intel/ScalableVectorSearch/issues/427) closed (done by [#477](https://github.com/intel/ScalableVectorSearch/pull/477)); SVS [#469](https://github.com/intel/ScalableVectorSearch/issues/469) closed (not needed for the Redis-style mode).

## More

- [SVS issues we filed](SVS-Issues-We-Filed): each SVS issue and its PRs.
- [SVS Metrics Coverage](SVS-Metrics-Coverage).
- [Thread Management and Memory Model](Valkey‐Search-Thread-Management-and-Memory-Model).
- [History](SVS-Migration-History): earlier status, measurements, completed work and the original plan.
- Development workflows (Claude Code skills and build / test notes): [intel-sandbox/valkey-search-claude](https://github.com/intel-sandbox/valkey-search-claude) (Intel-internal).
