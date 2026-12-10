# SVS: Upstream PR #1577 (open implementation)

[← SVS Migration: Status](SVS-valkey‐search-submodule-Migration-Plan)

**Status: In progress (updated 2026-12-09).** Feature-complete, approved once, in sync with upstream main after 1.3.0, DCO passing and mergeable. It waits for a maintainer to approve the CI workflows and for a second review. What's left before merge: [#1577 merge readiness](SVS-1577-Merge-Readiness).

[valkey-io/valkey-search#1577](https://github.com/valkey-io/valkey-search/pull/1577) adds the `SVS_VAMANA` vector index, built from the SVS C API compiled as a git submodule into `libsearch.so`. Its head is fork branch `intel-svs-vamana-submodule`. The SVS RFC is [#1256](https://github.com/valkey-io/valkey-search/pull/1256).

## Scope

- **`TYPE`:** `FLOAT32` and `FLOAT16`.
- **`DISTANCE_METRIC`:** `L2`, `IP` and `COSINE`.
- **`COMPRESSION`:** `NONE`, `FP16` and `SQ8`. SQ8 starts uncompressed and converts in place at `TRAINING_THRESHOLD`.
- **Not in scope:** LVQ and LeanVec, which are proprietary (see [LVQ and LeanVec](SVS-LVQ-and-LeanVec)).

## Branch (as of 2026-12-09)

| | |
|---|---|
| Head | `a29c25bc`. After the sync (`f2076ee6`), the 2026-12-09 commits build SVS_VAMANA on aarch64 Linux too, redact the field name in SVS log lines, bound `GRAPH_MAX_DEGREE`, the window sizes and `ALPHA`, move SVS_VAMANA's docs to their own topic page, and let a change queued at save time reach SVS after a load Unit and integration pass on `a29c25bc`. |
| Base | merges upstream `main` through `6c8f2723` (2026-12-08, after the 1.3.0 release); the earlier base was `4d50a150` (rebased 2026-10-27) |
| SVS pin | `265a8f8` (v0.5.0 plus 13 commits). Fork [#83](https://github.com/eshenayo/valkey-search/pull/83) moves it to SVS main with #470 and #487 |

## Steps to merge

| Step | Status |
|---|---|
| Sync to valkey-search 1.3.0. The merge resolved 17 conflicting files and ported the SVS index to upstream's new range-search interface, cancellation tokens and RDB load path; [#1542](https://github.com/valkey-io/valkey-search/pull/1542) (vector NaN fix) adds no core check, so SVS's non-finite rejection stays | **Done 2026-12-08** |
| DCO: remediation commits for the three flagged commits (one individual, two third-party with the authors' permission) | **Done 2026-12-08**; the DCO check passes |
| Re-run the suites on the synced head: unit, integration (Valkey 9.2.0-rc2), ASAN and TSAN unit, ASAN integration, CI pre-checks | **Done 2026-12-08**, all passing (one test fix: the SVS thread checks no longer count jemalloc's background threads) |
| Second review. Approved by yairgott on 2026-10-22, with a note to account for [#1572](https://github.com/valkey-io/valkey-search/pull/1572) (ShardedAtomic, still open); Frank-Gu-81 and BCathcart are requested | Waiting |
| Upstream CI: all workflows wait for a maintainer to approve them on this fork PR | Waiting |
| Update the PR description for the sync (shared-code changes below, behaviour changes in range search) | Not started |

## Open reviewer questions (in the PR description)

1. Which release SVS targets for the minimum-version stamp (still `kRelease13`), together with fork [#58](https://github.com/eshenayo/valkey-search/issues/58).
2. Whether to keep sharing HNSW's limit configs.
3. Whether the synchronous SQ8 conversion pause is acceptable until [#1585](https://github.com/valkey-io/valkey-search/pull/1585) (background rebuild).

## Other open items for the open implementation

| Item | Status |
|---|---|
| [#65](https://github.com/eshenayo/valkey-search/issues/65): the huge-page allocator assumes 2 MiB pages. With a 1 GiB default page size it leaks a page on every free. Plan: allocate SVS's large blocks through upstream's huge-page helper ([#1647](https://github.com/valkey-io/valkey-search/pull/1647)), which has no `MAP_HUGETLB` tier and follows `search.vector-chunk-huge-pages` | Not started |
| [#91](https://github.com/eshenayo/valkey-search/issues/91): maintenance spreads its parallel work over threads it starts per call; the community asked (2026-12-03) that it use the existing thread pools | Not started |
| Behaviour near `maxmemory`: maintenance doesn't check the limit before allocating; defer consolidation and compaction when memory is near it | Not started |
| [#86](https://github.com/eshenayo/valkey-search/issues/86): repeated FP16 searches can differ on Xeon 6975P (SVS [#504](https://github.com/intel/ScalableVectorSearch/issues/504)); one LVQ test is flaky there | Waiting on SVS |
| [#58](https://github.com/eshenayo/valkey-search/issues/58): builds without SVS accept SVS schemas, then fail on create. Needs a capability check or a core metadata change. Since 2026-12-09 SVS builds on x86_64 and aarch64 Linux, so this applies to other platforms | Not started |
| [#14](https://github.com/eshenayo/valkey-search/issues/14) `RAW_VECTOR_STORAGE DROP`: the user-facing flag is gone, but its proto enum and field remain unused. Remove them, and close #14 or reframe it under RFC [#1586](https://github.com/valkey-io/valkey-search/pull/1586) | Not started |
| SVS keeps its own copy of the vectors on top of the keyspace's (memory). To raise at the Valkey community call / in the RFC | Not started |
| Redis naming and query-time parameter differences, to raise on #1577 or the RFC | Not started |
| SVS metrics: the open P1 and P2 gaps on [SVS Metrics Coverage](SVS-Metrics-Coverage). Those independent of [#77](https://github.com/eshenayo/valkey-search/pull/77) (SVS version, errors by SVS code, conversion latency, huge-page tier hits) go first; the rest build on #77 | Not started |
| Deleted slots and updates | See [Deleted slots and updates](SVS-Deleted-Slots-and-Updates) |
| Save without a full rewrite | See [Save and load](SVS-Save-and-Load) |
| Range and filtered search | See [Search features](SVS-Search-Features) |

## Core-file changes in #1577

The SVS work stays inside the SVS index, except for these approved changes to shared code:
- vector-type checks: [#15](https://github.com/eshenayo/valkey-search/issues/15), [#49](https://github.com/eshenayo/valkey-search/issues/49) (`IsVectorIndex`);
- `GetMinVersion`: [#25](https://github.com/eshenayo/valkey-search/issues/25);
- `vector_base` hooks: [#26](https://github.com/eshenayo/valkey-search/issues/26), [#30](https://github.com/eshenayo/valkey-search/issues/30);
- `cancel::Token::IsCancelledNow` (on upstream's value-type token since the sync): [#29](https://github.com/eshenayo/valkey-search/issues/29). SVS [#484](https://github.com/intel/ScalableVectorSearch/pull/484)'s cancellation callback may make it unnecessary once the SVS pin includes it;
- from the 1.3 sync: `ShareIfUnchangedSinceSave` takes an optional saved vector (SVS's records hold no saved copy at load), and `LoadFromRDB` takes upstream's new key-labels argument, which SVS ignores;
- `$EPSILON`: [#34](https://github.com/eshenayo/valkey-search/issues/34);
- shared tests and the `test_info.py` baseline: [#28](https://github.com/eshenayo/valkey-search/issues/28), plus a shared thread-count helper in `integration/utils.py` (2026-12-08).

## Upstream PRs to watch

- [#1669](https://github.com/valkey-io/valkey-search/pull/1669) (`FT.SEARCH` reply path): merged 2026-11-30, so #1577 has it since the sync; the LVQ / LeanVec branch gets it with its own sync. LeanVec QPS improves a lot with it, so any LeanVec throughput number should say whether it was in the build.
- [#1647](https://github.com/valkey-io/valkey-search/pull/1647) (vector index memory in transparent huge pages): merged; in #1577 since the sync. SVS's records follow `search.vector-chunk-huge-pages`; SVS's own blocks don't yet (see #65 above).
- [#1585](https://github.com/valkey-io/valkey-search/pull/1585) (background rebuild / conversion) and [#1586](https://github.com/valkey-io/valkey-search/pull/1586) (serving vectors from the index): draft RFCs.
- [#1225](https://github.com/valkey-io/valkey-search/pull/1225) / [#1236](https://github.com/valkey-io/valkey-search/pull/1236): build-system rewrites, which mostly affect the prebuilt path.
- [#1417](https://github.com/valkey-io/valkey-search/issues/1417): the eviction-test flake under parallel load.
