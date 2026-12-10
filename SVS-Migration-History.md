# SVS Migration: History

The historical record of the SVS integration in valkey-search, moved here from [SVS valkey-search submodule Migration Plan](SVS-valkey‐search-submodule-Migration-Plan) on 2026-11-18 so that page holds current status only. Sections are kept as they were written; dates in headings say when. Newest first within the status sections; the original plan (timeline, phases, SVS deliverables) and its revision history follow.

## Contents

- [Status snapshots (2026-11-06 → 2026-11-17)](#status-snapshots-2026-11-06--2026-11-17)
- [Deleted-slot handling (2026-11-10 → 2026-11-13)](#deleted-slot-handling-status-and-measurements-2026-11-13)
- [Completed fork work](#completed-fork-work-2026-10-15---2026-11-18)
- [2026-10-15 review findings](#2026-10-15-review-findings-resolution)
- [Timeline and Ownership](#timeline-and-ownership) and the original plan (phases 0-5, SVS deliverables)
- [Revision History](#revision-history)

---

## Status snapshots (2026-11-06 → 2026-11-17)

**2026-11-17 summary:** yuejiaointel's save/load work for the concurrent index is up for review on SVS: [#470](https://github.com/intel/ScalableVectorSearch/pull/470) saves without consolidating or compacting (changes requested) and [#477](https://github.com/intel/ScalableVectorSearch/pull/477) adds `svs_index_load_stream_dynamic_ex` (approved; this is our [#427](https://github.com/intel/ScalableVectorSearch/issues/427) ask). Both apply cleanly to SVS `main` `0b4b1c3`, the pin of fork [#77](https://github.com/eshenayo/valkey-search/pull/77), so save/load can be tested now from source; a prebuilt package with both is also being built. Both change assumptions in #77 (see "SVS PR status and testing plan" below). Fork [#77](https://github.com/eshenayo/valkey-search/pull/77) took four rounds of Copilot review fixes (now 13 commits, head `0781a879`).

**2026-11-13 summary:** [#1577](https://github.com/valkey-io/valkey-search/pull/1577) still has one approval (yairgott), now conflicts with upstream `main`, and DCO needs action; fork [#77](https://github.com/eshenayo/valkey-search/pull/77) is a draft waiting on SVS; [#62](https://github.com/eshenayo/valkey-search/issues/62) R7 (LeanVec OOD) is in development with no PR yet.

**Current status (2026-11-06):** the migration is done. [#1577](https://github.com/valkey-io/valkey-search/pull/1577) is ready for review and was rebased onto upstream `main` on 2026-10-27. yairgott's approval (2026-10-22) is on the pre-rebase head. The PR is **blocked**: DCO fails because the rebase changed the commit SHAs the 2026-10-21 remediation commits name, and upstream CI has never run (all 9 workflows still wait for maintainer approval). On `intel-svs-vamana-submodule-leanvec-lvq`, LVQ / LeanVec storage now works: [#62](https://github.com/eshenayo/valkey-search/issues/62) R1, R2, R4 and R5 are merged; R3 (cost measurements) is in progress and R6 (CI lane) remains. **2026-11-12:** benchmarks showed that reusing deleted slots through the SVS update C API (SVS [#467](https://github.com/intel/ScalableVectorSearch/pull/467) / [#468](https://github.com/intel/ScalableVectorSearch/pull/468)) makes writes about 4x slower, so that work is parked; fork [#77](https://github.com/eshenayo/valkey-search/pull/77) instead pins SVS `main`, tracks deleted ids, and consolidates in the background. **2026-11-13:** #77 is a draft and won't merge until SVS changes that remove the remaining pauses exist; those changes are proposed on SVS #467 / #468 (see "Deleted-slot handling" below). "Status and Open Work" below is the current state; the Timeline follows; everything after it is the historical record.

### Status and open work (2026-11-06)

**Scope of v1** (open-source algorithms): `TYPE FLOAT32 | FLOAT16`, `DISTANCE_METRIC L2 | IP | COSINE`, `COMPRESSION NONE | FP16 | SQ8`. SQ8 uses deferred compression: uncompressed until `TRAINING_THRESHOLD` vectors (64 to 1,000,000, default 1024), then converted in place with `svs_index_convert_dynamic_ex` (SVS [#392](https://github.com/intel/ScalableVectorSearch/pull/392)). LVQ / LeanVec are proprietary and out of v1 scope. They are now removed from this branch entirely, with their proto numbers reserved ([#61](https://github.com/eshenayo/valkey-search/pull/61)), and continue on `intel-svs-vamana-submodule-leanvec-lvq` (see the last state bullet).

**State:**
- Submodule branch `intel-svs-vamana-submodule` at `78cacd6d`, which is also [#1577](https://github.com/valkey-io/valkey-search/pull/1577)'s head: 68 commits on top of upstream `main` `4d50a150` (2026-10-27). The rebase took in the 4 commits listed on 2026-10-23 ([#1472](https://github.com/valkey-io/valkey-search/pull/1472), [#1490](https://github.com/valkey-io/valkey-search/pull/1490), FLUSHALL, CI) and 5 more. Upstream `main` is now **16 commits ahead** again. The ones to check when rebasing: `eda3508f` [#1542](https://github.com/valkey-io/valkey-search/pull/1542) (stability wedge detection and a NaN fix for vectors; compare with our non-finite handling, [#37](https://github.com/eshenayo/valkey-search/pull/37)), `fb5cfc82` [#1396](https://github.com/valkey-io/valkey-search/pull/1396) (thread-safe SimSIMD dispatch), `92b779bd` [#1528](https://github.com/valkey-io/valkey-search/pull/1528) (expression compiler) and the FT.AGGREGATE / FT.HYBRID fixes (`dd28a124` [#1650](https://github.com/valkey-io/valkey-search/pull/1650), `7e7adf25` [#1634](https://github.com/valkey-io/valkey-search/pull/1634), `d11b5910` [#1606](https://github.com/valkey-io/valkey-search/pull/1606)).
- New on the branch since 2026-10-23 (after the rebase): integration fixes `178555cc` (compare distances, not order, for SVS tag => KNN) and `6bd19b6e` (wait for SVS memory to be freed after DROPINDEX); [#70](https://github.com/eshenayo/valkey-search/pull/70) (`6ee2d330`, `d7790172`: load an index whose compression this build can't create, the base part of [#62](https://github.com/eshenayo/valkey-search/issues/62) R4); `d374b2f0` (integration default Valkey 9.2.0-rc1, which has the external-memory API, valkey-io/valkey#4128; the old default 9.1 lacks it); `78cacd6d` (QUICK_START caveat: SVS memory is counted on 9.1, but huge pages and `used_memory_module_external` need 9.2.0-rc1+).
- SVS pinned to the **v0.5.0** release (`6edac2f`; fork [#52](https://github.com/eshenayo/valkey-search/pull/52)). SVS published **v0.5.1** on 2026-11-02 (`919925a`, pre-release): a patch on v0.5.0 with only "Reset visited set to buffer contents when a batch search resumes" and the GCC 16.2 build fix ([#397](https://github.com/intel/ScalableVectorSearch/pull/397)). SVS `main` is 12 commits past v0.5.0. [#418](https://github.com/intel/ScalableVectorSearch/pull/418) (real `FINE_GRAIN` locking), [#424](https://github.com/intel/ScalableVectorSearch/pull/424) (compact-mutex writer starvation) and [#444](https://github.com/intel/ScalableVectorSearch/pull/444) (stream loads use the builder logger) are still on `main` only, in no release. Newer on `main`: [#448](https://github.com/intel/ScalableVectorSearch/pull/448) (`find_medioid` returned an element that fails the predicate), [#445](https://github.com/intel/ScalableVectorSearch/pull/445), [#439](https://github.com/intel/ScalableVectorSearch/pull/439), [#416](https://github.com/intel/ScalableVectorSearch/pull/416).
- Verification on the current branch: a release build at `6bd19b6e` (2026-11-03) passes `check_module_allocators` and `check_svs_link`, and `setup_valkey_server` with the new 9.2.0-rc1 default clones, builds and yields a server with the external-memory API (2026-11-05). The full unit, integration and TSAN suites were last run on `08d3af89`, **before** the rebase (unit 16/16, TSAN 16/16 with 0 warnings, integration 1071 passed / 25 skipped; `test_eviction_with_search_index[noeviction]` is the upstream flake [#1417](https://github.com/valkey-io/valkey-search/issues/1417)). Re-run them on the rebased head.

### SVS PR status and testing plan (2026-11-17)

From the SVS PRs as of 2026-11-17. SVS `main` is still `0b4b1c3` (2026-11-04), the pin of fork [#77](https://github.com/eshenayo/valkey-search/pull/77); no tracked PR has merged since 2026-10-22.

| SVS PR | State (2026-11-17) | What it means for us |
|---|---|---|
| [#470](https://github.com/intel/ScalableVectorSearch/pull/470) save the concurrent index without consolidate / compact (yuejiaointel) | Open, changes requested (Copilot asked for a concurrency test and non-concurrent reload tests); rfsaliev reviewing | Fixes [#421](https://github.com/intel/ScalableVectorSearch/issues/421) for `FINE_GRAIN`: slots are saved as they are (format `0.0.1`, one status byte per slot, soft-deleted ids kept). Save takes a new save lock: writers wait, searches keep running. Forked save of 200K x 128-d with 10% deleted: the child copied 666 MB on `main`, 0.8 MB with the PR. Old SVS can't read `0.0.1`; files are larger (holes kept). The non-concurrent index follows in a later PR. Overlaps [#461](https://github.com/intel/ScalableVectorSearch/pull/461) (open since 2026-10-28) |
| [#477](https://github.com/intel/ScalableVectorSearch/pull/477) `svs_index_load_stream_dynamic_ex` (yuejiaointel) | Open, **approved** | Our [#427](https://github.com/intel/ScalableVectorSearch/issues/427) ask (re-requested on [#468](https://github.com/intel/ScalableVectorSearch/pull/468) 2026-11-10). Restored indexes can load as `FINE_GRAIN`, so they stop running exclusive mutations and inline consolidation |
| [#467](https://github.com/intel/ScalableVectorSearch/pull/467) `update_entries` (razdoburdin) / [#468](https://github.com/intel/ScalableVectorSearch/pull/468) C API (yuejiaointel, draft) | Open; no new commits since 2026-11-06 / 2026-11-10 | A new synchronization protocol for updates is in progress. Our benchmark script and how to run it are on [#467](https://github.com/intel/ScalableVectorSearch/pull/467) (comment 2026-11-17). The alternatives: Redis-style consolidation + compaction, or partial consolidation (one deleted node per insert) |
| [#438](https://github.com/intel/ScalableVectorSearch/issues/438) `reuse_empty` in `FINE_GRAIN` `add_points` | Open, no PR | Still the change that would let #77 stop compacting. Not among the alternatives named on Nov 17; raise it in the Nov 19 discussion with the #77 data |
| [#442](https://github.com/intel/ScalableVectorSearch/pull/442) filtered top-k in the search buffer (yuejiaointel) | Open, changes requested | C++ only (no C API files). Relates to [#415](https://github.com/intel/ScalableVectorSearch/issues/415) / [#420](https://github.com/intel/ScalableVectorSearch/issues/420); nothing to adopt until a C API exists |
| [#472](https://github.com/intel/ScalableVectorSearch/pull/472) predicated + range search, [#473](https://github.com/intel/ScalableVectorSearch/pull/473) orchestrators (rfsaliev) | Drafts, stacked; yuejiaointel reviewing | C++ only. Plan: combine filtered + range search on a dev branch through several PRs, about Dec 8. Relates to [#425](https://github.com/intel/ScalableVectorSearch/issues/425) (our radius-search ask) |
| [#471](https://github.com/intel/ScalableVectorSearch/pull/471) test logger-sink fix (rfsaliev) | Open | The flaky SIGSEGV [#470](https://github.com/intel/ScalableVectorSearch/pull/470) mentions in `tests/svs/index/vamana/index.cpp`; no effect on us |

**What #470 and #477 change in fork #77** (against #77 head `0781a879`):
- **Deleted ids survive save and load.** #77 clears `deleted_ids_` after a foreground SAVE and starts the list empty after a load, because SVS's save used to reclaim every deleted slot. With #470 the slots stay `Deleted` (or become holes), so after a reload the list would under-count and the trigger would fire late. The unit test `LoadedIndexHoldsNoDeletedSlots` is the tripwire for this and is expected to fail. Fix: keep the list across saves and persist it in `SVSIndexHeader` (a repeated id field; still format v1, since nothing has merged upstream), or ask SVS for a call that lists deleted slots. The `deleted_slots` docs ("SAVE reclaims them") change too.
- **Restored indexes become `FINE_GRAIN`.** Load through `svs_index_load_stream_dynamic_ex` with `SVS_SYNC_KIND_FINE_GRAIN`; restored indexes and replicas then consolidate in the background like new ones. Tests to update: `RestoredIndexConsolidatesInline`, `RestoredIndexMutatesUnderTheExclusiveLock`, `RestoredIndexMutationsMatchItsSyncKind`, `RestoredIndexLogsWithItsTag`; and the restored-index notes in `ft.create.md`.
- **A foreground SAVE could let searches run.** #77 takes `resize_mutex_` exclusively for SAVE because SVS's save used to consolidate and compact; with #470 it could take the shared side. Measure before changing.
- **Fork safety holds.** #470 requires writers to be stopped before `fork()`. `AtForkPrepare` already suspends the writer, reader and utility pools (suspension waits for running tasks), so no valkey-search thread holds an SVS lock in the child.

**Testing plan:**
1. **Done 2026-11-17** (results under "Save/load test results" below). **Now, from source** (no package needed): a local branch on #77 that pins SVS to `main` + [#470](https://github.com/intel/ScalableVectorSearch/pull/470) (`420cb94`) + [#477](https://github.com/intel/ScalableVectorSearch/pull/477) (`9726e98`); they merge cleanly. Make the changes above, then run the unit, integration and TSAN suites and `integration/benchmark_svs_churn.py` against #77's current pin. Measure: SAVE and BGSAVE duration and COW (`rdb_last_cow_size`) with deleted slots present, RDB size, DEBUG RELOAD time, `deleted_slots` and `memory_bytes` across a reload, searches during a foreground SAVE, a replica full sync, and BGSAVE during churn with searches and FT.INFO running.
2. **Expected:** the BGSAVE COW spike ([#421](https://github.com/intel/ScalableVectorSearch/issues/421), fork [#59](https://github.com/eshenayo/valkey-search/issues/59)) goes away for `FINE_GRAIN`, which would also supersede in-parent compaction ([#42](https://github.com/eshenayo/valkey-search/pull/42)) and [#67](https://github.com/eshenayo/valkey-search/pull/67). The pause from a BGSAVE that starts during a consolidation stays: the fork still waits for the running SVS call.
3. **Post the results on [#470](https://github.com/intel/ScalableVectorSearch/pull/470) / [#477](https://github.com/intel/ScalableVectorSearch/pull/477)** as review data (they are open PRs, so this is feedback, not a new ask).
4. **When the prebuilt package arrives:** repeat on `intel-svs-vamana-submodule-leanvec-lvq` with the prebuilt tarball, including LVQ / LeanVec indexes; bump the tarball URL / SHA256 and add `svs_index_load_stream_dynamic_ex` to `SVS_C_API_REQUIRED_ENTRY_POINTS`. **Tested 2026-11-18** (`svs-c-api-no-omp-2026-11-17-pr468-470-477`, SHA256 `d41a70cf4047f730a6ab1a111f2bbe3de232fccefe117cd1efa18ea094219f25`) on this branch with [#79](https://github.com/eshenayo/valkey-search/pull/79): the build's entry-point and OpenMP checks pass, unit 16/16, SVS integration 228 passed. Adopting it needs code changes as well as the URL bump: stop resetting the deleted-slot count after a save (#470 keeps deleted slots), count the deleted slots a reload brings back, let saves take the reader lock, and reload as `FINE_GRAIN` (#477). Planned under [#80](https://github.com/eshenayo/valkey-search/issues/80).
5. **Reuse-labels decision:** if the alternatives get benchmarked, the #77 benchmark script and its numbers are the baseline. Partial consolidation is close to the resumable-consolidation prototype measured on 2026-11-13 (worst write 33-56 ms, but it crashed once during a SAVE without coordination).


### Deleted-slot handling: status and measurements (2026-11-13)

**Fork [#77](https://github.com/eshenayo/valkey-search/pull/77) is a draft, not for merge** until SVS can remove the remaining pauses (proposal below). It now has 8 commits (head `4c6913c0`): the six listed in the 2026-11-12 section, plus two benchmark commits:
- `0894eab9`: measure at about 98% recall (`EF_RUNTIME 400` default), add the Cohere subset as a second dataset (`--dataset cohere`), and repeat every benchmark (`--repeats 3`, median and range);
- `4c6913c0`: report whole-run write p50 / p99 / p99.9 / max per phase instead of the worst per-round p99.

Results, 3 runs each, median (min-max), same host and server, 8 writers + 8 readers, 10 rounds that each delete, insert and update 5% of the keys:

| | Uniform 50K x 128-d, before -> #77 | Cohere 8K x 768-d, before -> #77 |
|---|---|---|
| Recall@10 after churn | 0.969 -> 0.971 | 1.000 -> 1.000 |
| Worst single write / search | 13.5 s -> 10.2 s | 2.3 s -> 1.1 s |
| Churn writes (ops/s) | 361 (358-372) -> 433 (419-434) | 347 (306-407) -> 318 (281-482), no difference claimed |
| Write p99.9, delete / insert / update | 40 / 44 / 45 ms -> 40 / 46 / 47 ms | 1,807 / 41 / 2,347 ms -> 40 / 1,055 / 681 ms |
| Search QPS during churn | 937 (884-970) -> 1,017 (1,005-1,105) | 808 (641-1,270) -> 653 (624-1,356), no difference claimed |
| SAVE / BGSAVE COW | 4.1 s / 107 MB -> 1.5 s / 84 MB (not comparable, see the correction below) | 1.0 s / 57 MB -> 0.6 s / 55 MB (not comparable) |

**Correction (2026-11-17):** the SAVE / BGSAVE row above doesn't compare the builds. A save consolidates and compacts the deleted slots that exist when it starts, and the counts differed: the #77 runs ended the churn with about 13.4K deleted slots, past the trigger, and that consolidation ran while the BGSAVE waited, leaving the SAVE little to reclaim; the "before" runs had about 900. With the same count (about 5.2K of 50K, uniform, 3 runs, median), #77 (`0781a879`) takes 9.3 s per SAVE and 9.0 s per BGSAVE with 133 MB COW; with SVS [#470](https://github.com/intel/ScalableVectorSearch/pull/470) and [#477](https://github.com/intel/ScalableVectorSearch/pull/477) applied (branch [`svs-save-load-470-477`](https://github.com/eshenayo/valkey-search/tree/svs-save-load-470-477)) the same saves take 0.86 s and 0.99 s with 21 MB COW. The save numbers on [#467](https://github.com/intel/ScalableVectorSearch/pull/467) for the background-consolidation build have the same caveat.

How to read the pauses: every pause stalls about one write per writer client (8) for its whole length. Before, the pause is the inline consolidate + compact, run by the delete (or the delete half of an update) that crosses the trigger. After, it is the exclusive `compact()` at the end of the background task, so it lands in whatever phase is running then, and it is shorter. Timing every write against the server log confirmed this (all 24 writes over 200 ms in a #77 run overlapped a compaction; writes during the concurrent consolidate stayed at p99 24-43 ms). An earlier "insert p99 regression" on the Cohere data was this pause showing up in a small round's p99 (8 of 400 writes), not a regression; corrected on [#467](https://github.com/intel/ScalableVectorSearch/pull/467#issuecomment-6859175064).

A BGSAVE during a consolidation pauses every client: the fork waits for the running SVS call on Valkey's main thread. Probing with a BGSAVE every 15 s, the worst BGSAVE (and the worst search) was 16.4 s with #77 and 14.6 s before.

Recall: QPS varies up to 2x between identical runs, but recall@10 varies by under 0.007 across rebuilds. On the Cohere subset the defaults already give 0.955 (`EF_RUNTIME 50` gives 1.000). On uniform random data (no structure, close to a worst case), 95% needs `EF_RUNTIME 400` (0.98) or `GRAPH_MAX_DEGREE 128` + `CONSTRUCTION_WINDOW_SIZE 400` with `EF_RUNTIME 200` (0.993); the old benchmark setting `EF_RUNTIME 100` gave 0.81 for every build.

Local prototypes for the remaining pauses (SVS patches on `main` `0b4b1c3`, all with `reuse_empty = true` so no compaction; posted on [#467](https://github.com/intel/ScalableVectorSearch/pull/467#issuecomment-6845845018)):

| | Worst BGSAVE (probe) | Worst single write | Notes |
|---|---|---|---|
| Batches via `consolidate(ids)`, 512 ids | 2.2 s | n/a | 3.45 ms per id against 0.95 ms in a full pass (each in-neighbor is repaired once per batch); falls behind, memory +40 MB. Not a good fit |
| Resumable full pass (`consolidate_step`, gather once, repair in 1,024- or 4,096-node steps) | 0.27 s (1,024) / 1.26 s (4,096) | 33-56 ms | Memory about 105 MB vs 63-80 MB with compaction; saves slower (SAVE 13 s, BGSAVE COW 162 MB, uniform). **Crashed the server during a SAVE in 1 of 3 runs**: a pass in progress and `save()`'s own consolidate + compact must be coordinated (follow-up on [#467](https://github.com/intel/ScalableVectorSearch/pull/467#issuecomment-6848493197)) |

Proposal posted for SVS review on [#467](https://github.com/intel/ScalableVectorSearch/pull/467) (concurrent index) and [#468](https://github.com/intel/ScalableVectorSearch/pull/468#issuecomment-6845845333) (C API): refill freed slots in FINE_GRAIN `add_points` ([#438](https://github.com/intel/ScalableVectorSearch/issues/438)); a resumable consolidation that restarts after any compaction; a save that keeps slot state instead of consolidating and compacting ([#421](https://github.com/intel/ScalableVectorSearch/issues/421)); and the stream load with a sync kind ([#427](https://github.com/intel/ScalableVectorSearch/issues/427)).

Local branches (not pushed): `svs-slot-reuse` (update-based reuse), `svs-consolidate-batches-experiment`, `svs-consolidate-resumable-experiment`; the matching SVS patches are not in any repo.

### Deleted-slot handling: outcome (2026-11-12; numbers superseded by the section above)

**Open:** fork [#77](https://github.com/eshenayo/valkey-search/pull/77), `svs-background-consolidation` into `intel-svs-vamana-submodule`, six commits (head `e8e3f3ff`):

| Commit | What it does |
|---|---|
| `a2fedff3` | Pins SVS to `main` `0b4b1c3` (merged code only): real `FINE_GRAIN` ([#418](https://github.com/intel/ScalableVectorSearch/pull/418)), [#424](https://github.com/intel/ScalableVectorSearch/pull/424), [#444](https://github.com/intel/ScalableVectorSearch/pull/444). Builds the concurrent dispatcher source, keeps GCC's `-Wtsan` on SVS's fences non-fatal, flips `RestoredIndexLogsAsGlobal` |
| `a17fe1af` | `deleted_ids_`: one entry per deleted slot, the consolidation trigger; cleared by consolidation and foreground saves. A unit test checks a loaded index has no deleted slots (slot capacity halves across save/load) |
| `b586ba1f` | FT.INFO `deleted_slots` (closes the "pending deletions" gap in [SVS Metrics Coverage](SVS-Metrics-Coverage)) |
| `8ac002b9` | `integration/benchmark_svs_churn.py`: delete / insert / update churn with concurrent searches; compare module builds |
| `e1b53af2` | `FINE_GRAIN` indexes consolidate and compact in a low-priority **writer-pool** task (not the utility pool: it resumes right after fork, so it could dirty pages during a BGSAVE). SVS consolidates under its shared lock; compaction is still exclusive. Restored indexes keep consolidating inline |
| `e8e3f3ff` | FT.INFO `memory_bytes` reports the last value while a consolidation, compaction or conversion runs, instead of blocking the main thread on SVS's exclusive memory query (a stall that exists on the base branch too) |

Same pin, host and server, 50K x 128-d L2, 8 writers + 8 readers, 10 rounds of 2,500 deletes, inserts and updates, one run each:

| | Before (inline) | #77 |
|---|---|---|
| Worst single write / search | 11.3-14.0 s / 14.0 s | 7.5-8.8 s / 8.8 s (exclusive compaction) |
| Churn writes; search QPS during churn | 439; 1,795 | 532; 2,618 |
| Insert / update p99 | 41.5 / 41.7 ms | 33.4 / 33.9 ms |
| Recall@10, memory | 0.785, 62.6-79.5 MB | 0.807, same |
| BGSAVE / COW | 4.0 s / 116 MB | 15.4 s / 80 MB (fork waited for a running consolidation) |

Why not update-based reuse: on the same setup it gave 4x slower writes (insert/update p99 145/153 ms), about 70% lower search QPS during churn, and linear memory growth. A profile showed writers queuing on `update_internal`'s exclusive `payload_gatekeeper_` / `payload_mutex_` (47% of writer samples) and about 65% of `update_entries` CPU in the in-edge repair. Its one win was saves (BGSAVE 1.5 s / 80 MB COW), since every slot stays valid. Data posted on [#467](https://github.com/intel/ScalableVectorSearch/pull/467) and [#469](https://github.com/intel/ScalableVectorSearch/issues/469) as information, no change requested.

Prototype (local only): with a one-line local C API change that passes `reuse_empty = true` in `ConcurrentIndexVamana::add_points`, adds refill the slots consolidation frees, so compaction can be skipped: worst write under 50 ms, memory levelling off at about 104 MB after 40 rounds (vs 63-79 MB with compaction), but saves get slower (BGSAVE 8.3 s / 170 MB COW after 40 rounds). Posted on [#467](https://github.com/intel/ScalableVectorSearch/pull/467) as exploration; no SVS change requested yet.

Open questions for the SVS team (posted 2026-11-13, see the section above):
- expose `reuse_empty` for `FINE_GRAIN` `add_points` (removes the remaining compaction pause from #77);
- a save that doesn't consolidate and compact (#421), needed for the save / COW goal under every option;
- `svs_index_load_stream_dynamic_ex` (#427), so restored indexes and replicas get `FINE_GRAIN`;
- the memory breakdown takes SVS's exclusive lock, which is why FT.INFO had to avoid it.

Parked local branch: `svs-slot-reuse` (update-based reuse on the #468 pin, `6d2e57ee`..`ca95abff`). The `reuse_empty` prototype exists only as a local patch.

Found on the way: the default `SEARCH_WINDOW_SIZE` (10) gives recall@10 of about 0.25 on uniform 128-d data (see the recall paragraph above). The "lower QPS than `EF_RUNTIME 100`" seen here came from comparing two single runs and did not reproduce.

### Slot reuse through the SVS update API (2026-11-10, superseded by the section above)

Design agreed 2026-11-09: SVS exposes an update call, and valkey-search keeps the set of deleted ids so a reusable slot is found without scanning SVS. The SVS side is [#467](https://github.com/intel/ScalableVectorSearch/pull/467) (`update_entries` on the concurrent index, razdoburdin) and [#468](https://github.com/intel/ScalableVectorSearch/pull/468) (C API `svs_index_dynamic_update_points` and `svs_index_dynamic_replace_id`, yuejiaointel); both are open.

Local branch `svs-slot-reuse`, based on `intel-svs-vamana-submodule` `405e64cf`, not yet pushed:

| Commit | What it does |
|---|---|
| `6d2e57ee` | Pins SVS to the head of [#468](https://github.com/intel/ScalableVectorSearch/pull/468), `9330e49` (v0.5.0 + 15, so it also brings [#418](https://github.com/intel/ScalableVectorSearch/pull/418) real `FINE_GRAIN`, [#424](https://github.com/intel/ScalableVectorSearch/pull/424) and [#444](https://github.com/intel/ScalableVectorSearch/pull/444)). Adds the new concurrent dispatcher source to the C API build, keeps GCC's `-Wtsan` warning on SVS's seqlock fences non-fatal, and flips `RestoredIndexLogsAsGlobal` (now `RestoredIndexLogsWithItsTag`) and its doc sentence for [#444](https://github.com/intel/ScalableVectorSearch/pull/444) |
| `984885a7` | Replaces `deleted_since_consolidate_` with `deleted_ids_` (ids deleted in SVS and not yet consolidated, guarded by `label_mutex_`); its size is the consolidation trigger; cleared by consolidation and by saves |
| `eeaca180` | FT.INFO `deleted_slots` under `algorithm` (closes the "pending deletions" gap in [SVS Metrics Coverage](SVS-Metrics-Coverage)) |
| `f71abf43` | Modify on a `FINE_GRAIN` index overwrites the vector in its slot with `update_points`; restored (`NONE`) indexes keep delete + add |
| `979d81f5` | Inserts reuse a deleted slot: `update_points(old_id)` revives it, then `replace_id(old_id, new_id)` relabels it. That order is forced: SVS's concurrent `replace_external_id` rejects a soft-deleted source. A failed update drops the id and falls back to `add_points`; a failed relabel deletes the slot again and returns the id to the set. Converting a restored index clears the set (a `NONE` index dropped those ids at delete). New `integration/test_svs_churn.py` |

Decisions: the reused slot is relabeled to the new key's id, so `VectorBase` id allocation is unchanged (it is per index, not shared with HNSW or FLAT); the set is not persisted, because SVS's save repairs every non-valid slot (also with [#461](https://github.com/intel/ScalableVectorSearch/pull/461)) and load marks every slot valid, so a loaded index starts with an empty set at no cost. A unit test fails if SVS ever saves deleted slots as-is.

Findings:
- Restored indexes and replicas can't reuse slots yet: `svs_index_load_stream_dynamic` takes no sync kind, so an RDB-loaded index is `NONE`, where `update_points` is not implemented and a delete drops the id. Same ask as SVS [#427](https://github.com/intel/ScalableVectorSearch/issues/427); re-requested on [#468](https://github.com/intel/ScalableVectorSearch/pull/468) as `svs_index_load_stream_dynamic_ex` (2026-11-10).
- Memory is not fully flat under churn: vector data stays flat (every slot is reused), but the concurrent index's reverse-edge lists keep stale entries until consolidation, which reuse makes rare. At 500 x 8-d, degree 64, the graph grows by about the graph's own size within 5,000 inserts, then by about 1.6 KB per 5,000 more. Filed as SVS [#469](https://github.com/intel/ScalableVectorSearch/issues/469) (code from [#369](https://github.com/intel/ScalableVectorSearch/pull/369), linked from [#467](https://github.com/intel/ScalableVectorSearch/pull/467)); the integration memory check is a strict xfail until it is fixed.

Verification at `f71abf43`: unit 16/16, TSAN 16/16 with no reports, full integration 1080 passed (2 cluster tests failed only while TSAN ran on the same host; they pass alone). At `979d81f5`: unit 16/16, TSAN 16/16 with no reports, full integration 1084 passed / 24 skipped / 1 xfailed (the [#469](https://github.com/intel/ScalableVectorSearch/issues/469) memory check).

Prebuilt C API: the nightly `svs-c-api-no-omp-2026-11-10-pr468.tar.gz` (SHA256 `a2d3e448c3c3d18ab81ba80ed4cc8d37eee4874b57a3b5d29fc6f2ccbbec7bc1`) is built from `9330e49`: its `svs_c.h` matches the submodule pin byte for byte and its archive has the deadlock fix. It does not add `svs_index_load_stream_dynamic_ex`. `-leanvec-lvq` still pins `svs-c-api-no-omp-2026-10-21-125.tar.gz`, which has no update API.

Next: add `integration/benchmark_svs_churn.py` and post old-vs-new results (ingest, churn write throughput and p99, QPS and recall during churn, SAVE / BGSAVE time and COW, `memory_bytes`, load time); open the PR against `intel-svs-vamana-submodule`; then bring it to `-leanvec-lvq` (prebuilt tarball `svs-c-api-no-omp-2026-11-10-pr468.tar.gz`, two new required entry points).

### Open work (as of 2026-11-18, before this split)

| Item | Where | Status / next step |
|---|---|---|
| Deleted-slot handling | Fork + SVS | Fork [#77](https://github.com/eshenayo/valkey-search/pull/77) is not for merge until SVS can remove the remaining pauses (2026-11-13; see "Deleted-slot handling" above). **2026-11-17:** marked ready only to run Copilot review; four rounds fixed (consolidation priority, FT.INFO lock waits, shutdown, emptied index) and one documented (single writer thread); head `0781a879`. Test against SVS [#470](https://github.com/intel/ScalableVectorSearch/pull/470) / [#477](https://github.com/intel/ScalableVectorSearch/pull/477) next (testing plan above). Waiting on SVS review of the proposal on [#467](https://github.com/intel/ScalableVectorSearch/pull/467) / [#468](https://github.com/intel/ScalableVectorSearch/pull/468). Then bring it to `-leanvec-lvq` (its prebuilt tarball must contain [#418](https://github.com/intel/ScalableVectorSearch/pull/418); the 2026-11-10 nightly does) |
| [#21](https://github.com/eshenayo/valkey-search/issues/21) first-batch sizing for filtered search (A9) | Fork | Not started. Measure filtered KNN across a selectivity sweep first; change only if results come up short |
| **DCO on [#1577](https://github.com/valkey-io/valkey-search/pull/1577)** (failing since the 2026-10-27 rebase) | Fork | The 2026-10-21 remediation commits name pre-rebase SHAs, so 3 identities are flagged again (commits `c76df6e5` and `df33dd98`). Add new remediation commits naming the current SHAs; the DCO check lists the exact text. Commits authored this week are signed off correctly. Blocks merge |
| Next SVS pin bump | Fork | **2026-11-12:** fork [#77](https://github.com/eshenayo/valkey-search/pull/77) pins SVS `main` `0b4b1c3`, which includes [#418](https://github.com/intel/ScalableVectorSearch/pull/418), [#424](https://github.com/intel/ScalableVectorSearch/pull/424) and [#444](https://github.com/intel/ScalableVectorSearch/pull/444); `RestoredIndexLogsAsGlobal` is flipped and TSAN is clean with real `FINE_GRAIN`. Earlier notes: v0.5.1 (2026-11-02) is now available, but it only adds the batch-search visited-set fix and the GCC 16.2 fix. [#418](https://github.com/intel/ScalableVectorSearch/pull/418), [#424](https://github.com/intel/ScalableVectorSearch/pull/424) and [#444](https://github.com/intel/ScalableVectorSearch/pull/444) are still in no release. Decide: take v0.5.1 now (small, a search fix), or pin a `main` commit to get the three. [#444](https://github.com/intel/ScalableVectorSearch/pull/444) makes restored indexes keep their `SVS[<field>]` tag, so flip `RestoredIndexLogsAsGlobal` and drop the limitation from the docs and the [#1577](https://github.com/valkey-io/valkey-search/pull/1577) description. [#418](https://github.com/intel/ScalableVectorSearch/pull/418) makes `FINE_GRAIN` real: re-run TSAN and the concurrency tests. [#67](https://github.com/eshenayo/valkey-search/pull/67) also bumps SVS (for SVS [#461](https://github.com/intel/ScalableVectorSearch/pull/461)) |
| Rebase onto upstream `main` (16 behind; done once on 2026-10-27 onto `4d50a150`) | Fork | Before [#1577](https://github.com/valkey-io/valkey-search/pull/1577) merges; full unit, integration and TSAN after (none has run since the 2026-10-27 rebase). Check [#1542](https://github.com/valkey-io/valkey-search/pull/1542) (vector NaN fix) against our non-finite handling. yairgott's approval asks to account for [#1572](https://github.com/valkey-io/valkey-search/pull/1572) (ShardedAtomic counters, still open upstream); the SVS counters are ready for it (reply on [#1577](https://github.com/valkey-io/valkey-search/pull/1577), 2026-10-27) |
| [#67](https://github.com/eshenayo/valkey-search/pull/67) COW memory and latency on BGSAVE (ahuber21, draft) | Fork + SVS | Opened 2026-10-28, updated 2026-11-03. Bumps SVS to include [#461](https://github.com/intel/ScalableVectorSearch/pull/461) (skip consolidate and compact on a clean graph; open), and consolidates and compacts in the parent in `OnForkPrepare()`, which costs latency while writers are suspended. The fix for [#59](https://github.com/eshenayo/valkey-search/issues/59) / SVS [#421](https://github.com/intel/ScalableVectorSearch/issues/421) |
| [#65](https://github.com/eshenayo/valkey-search/issues/65) huge-page allocator assumes 2 MiB pages | Fork | Open. The `MAP_HUGETLB` tier requests the host's default huge-page size; with a 1 GiB default it leaks a page on every free and the memory accounting drifts. Noted on [#1577](https://github.com/valkey-io/valkey-search/pull/1577) (2026-10-27) |
| [#72](https://github.com/eshenayo/valkey-search/issues/72) INFO SEARCH `used_memory_bytes` excludes SVS memory on Valkey 9.2+ | Fork | Open (2026-11-06). On 9.2.0-rc1+ SVS memory is reported as `used_memory_module_external` and leaves `search_used_memory_bytes` (measured 97.5 vs 45.5 MiB for 50K x 128-d). Fix: report the allocator's bytes to the module counter too |
| [#58](https://github.com/eshenayo/valkey-search/issues/58) builds without SVS accept SVS schemas | valkey-search core | Needs a capability check or a create-before-remove metadata update (core); raised in the [#1577](https://github.com/valkey-io/valkey-search/pull/1577) version question |
| [#59](https://github.com/eshenayo/valkey-search/issues/59) BGSAVE compacts in the forked child | SVS, then fork | Being addressed by [#67](https://github.com/eshenayo/valkey-search/pull/67) with SVS [#461](https://github.com/intel/ScalableVectorSearch/pull/461) (both open). SVS [#421](https://github.com/intel/ScalableVectorSearch/issues/421) (read-only save) open. Mitigated by in-parent compaction ([#42](https://github.com/eshenayo/valkey-search/pull/42)) |
| [#14](https://github.com/eshenayo/valkey-search/issues/14) `RAW_VECTOR_STORAGE DROP` | Fork | Waits on RFC [#1586](https://github.com/valkey-io/valkey-search/pull/1586) |
| Upstream [#1669](https://github.com/valkey-io/valkey-search/pull/1669) `FT.SEARCH` reply path (ethanglaser) | Upstream, affects `-leanvec-lvq` | Open since 2026-11-06. Removes main-thread reply overhead (array lengths up front, no temporary strings); reply unchanged. Its benchmark (Cohere 1M x 768, COSINE) shows LeanVec4x8 gaining the most: `RETURN 1 id` QPS +16% / +68% / +175% at k = 1 / 10 / 100, against +6% / +10% / +155% for HNSW, because LeanVec searches are fast enough that reply building is the limit. For [#62](https://github.com/eshenayo/valkey-search/issues/62) R3 and any LeanVec throughput claims or docs: record whether #1669 is in the build, and re-measure once it merges. No file overlap with either fork branch (`ft_search.cc`, `ft_search_parser.h`), so it arrives with the next rebase without conflicts. Integration tests are still TODO on the PR |
| [#51](https://github.com/eshenayo/valkey-search/issues/51) per-compression `TRAINING_THRESHOLD` bounds | `-leanvec-lvq` | The LeanVec floor (`TRAINING_THRESHOLD >= DIM`) landed in [#69](https://github.com/eshenayo/valkey-search/pull/69) ([#62](https://github.com/eshenayo/valkey-search/issues/62) R5). **Closed 2026-11-18:** no separate LeanVec cap (#62 decisions; the conversion-memory check, calibrated in [#79](https://github.com/eshenayo/valkey-search/pull/79), guards conversions), and LVQ keeps the shared 64 to 1,000,000 range |
| [#80](https://github.com/eshenayo/valkey-search/issues/80) LVQ / LeanVec follow-ups: SVS dependencies and optimizations | `-leanvec-lvq` + SVS | Opened 2026-11-18 when [#62](https://github.com/eshenayo/valkey-search/issues/62) closed. Upstream in SVS: SVS's own FP32 copy of uncompressed vectors, concurrent adds into compressed storage building worse graphs, LeanVec compressed inserts, SQ8's recall ceiling, reload sync kind (#477), slot reuse (SVS [#467](https://github.com/intel/ScalableVectorSearch/pull/467)), a versioned release. Here: the converted index's sync kind, the ~9 s LeanVec OOD training pause, separate training queries ([#63](https://github.com/eshenayo/valkey-search/discussions/63)), the estimate beyond 768-d, LeanVec window / `REDUCE` guidance, huge pages ([#65](https://github.com/eshenayo/valkey-search/issues/65)), FP16 → FP32 LeanVec memory |
| [#18](https://github.com/eshenayo/valkey-search/pull/18) review items not addressed before merge | `-leanvec-lvq` | Not in an issue yet. The source-mode `valkey_search_add_static_library` call breaks under [#1225](https://github.com/valkey-io/valkey-search/pull/1225) (needs an explicit `STATIC`). The `build.sh` `-svs-prebuilt` suffix needs moving under [#1225](https://github.com/valkey-io/valkey-search/pull/1225). The PR description says `find_package`, but the code uses FetchContent. The capability error text tells users to use `--svs-prebuilt`. Resolved before merge: symbol hiding (`--exclude-libs,libsvs_c_api.a`, and `check_svs_link` now flags MKL/BLAS/spdlog/fmt/`svs::` exports) and the support INFO field (shown only with the prebuilt C API). Accepted as-is: the nightly default URL, to move to release binaries |
| Keep `-leanvec-lvq` in sync with `intel-svs-vamana-submodule` | Fork | After every merge into `intel-svs-vamana-submodule`. Currently 2 behind by content (`d374b2f0`, `78cacd6d`); 6 by commit, since #74's docs and `3d0fee4f` are on it as equivalent commits |
| S12 Redis naming / query-time parameter differences | Upstream discussion | Not raised yet on [#1577](https://github.com/valkey-io/valkey-search/pull/1577) / the RFC |

### [#1577](https://github.com/valkey-io/valkey-search/pull/1577) review status

- **Approved by yairgott** on 2026-10-22, on commit `e6edd2ad`, before the 2026-10-27 rebase: "please consider the minor ShardedAtomic note above when rebasing" ([#1572](https://github.com/valkey-io/valkey-search/pull/1572)). The approval is still listed, but GitHub's review decision is empty and the PR is mergeable but **blocked**. Head is `78cacd6d`. Ready for review since 2026-10-21. The repo's reviewer workflow requested Frank-Gu-81 and BCathcart. The `/reviewer` lines in the description name allenss-amazon and yairgott; they weren't added automatically.
- **DCO: failing** since the rebase (see Open work). The 2026-10-21 remediation commits (one individual for 15 squash-merge commits, two third-party for izaakk's and ahuber21's) name SHAs the rebase replaced.
- **Upstream CI has never run on this PR:** all 9 workflows on `78cacd6d` (unit, ASAN, TSAN, macOS, Clang Tidy/Format, integration, integration ASAN, Codecov, Spellcheck) are `action_required`, waiting for maintainer approval of fork-PR workflows.
- **Since 2026-10-23:** our comments on [#65](https://github.com/eshenayo/valkey-search/issues/65) (huge-page size) and the BGSAVE copy, and a reply that the SVS counters are ready for [#1572](https://github.com/valkey-io/valkey-search/pull/1572) (both 2026-10-27); CodeRabbit and Greptile re-reviewed after the rebase (2026-10-27). No new maintainer comments.
- **Review threads:** all answered.
  - yairgott's 5 (2026-10-15): fork [#23](https://github.com/eshenayo/valkey-search/pull/23)/#50, [#40](https://github.com/eshenayo/valkey-search/pull/40), [#44](https://github.com/eshenayo/valkey-search/pull/44), [#54](https://github.com/eshenayo/valkey-search/pull/54) x2.
  - The 10 bot findings (Greptile, CodeRabbit, 2026-10-21): 7 fixed in [#56](https://github.com/eshenayo/valkey-search/pull/56)/#57, 2 deferred ([#58](https://github.com/eshenayo/valkey-search/issues/58), [#59](https://github.com/eshenayo/valkey-search/issues/59)), 1 duplicate.
- **Open reviewer questions** in the description:
  1. Which release SVS targets for the min-version stamp (still `kRelease13`; 1.3.0-rc1 shipped without SVS), together with [#58](https://github.com/eshenayo/valkey-search/issues/58).
  2. Whether to keep sharing HNSW's limit configs.
  3. Whether the synchronous SQ8 conversion pause is acceptable until [#1585](https://github.com/valkey-io/valkey-search/pull/1585).


### Completed fork work (2026-10-15 -> 2026-11-18)

All merged into `intel-svs-vamana-submodule`

| Issue | PR(s) | What landed |
|---|---|---|
| pin | [#35](https://github.com/eshenayo/valkey-search/pull/35), [#52](https://github.com/eshenayo/valkey-search/pull/52) | SVS `cde3771`, then the v0.5.0 tag; OMP shim deleted |
| [#25](https://github.com/eshenayo/valkey-search/issues/25) min version | [#36](https://github.com/eshenayo/valkey-search/pull/36) | SVS schemas stamped `kRelease13` |
| [#30](https://github.com/eshenayo/valkey-search/issues/30) non-finite vectors | [#37](https://github.com/eshenayo/valkey-search/pull/37) | `IsValidVectorData` hook (core exception) |
| [#32](https://github.com/eshenayo/valkey-search/issues/32) test skip | [#38](https://github.com/eshenayo/valkey-search/pull/38) | skip on Valkey without `used_memory_module_external` |
| [#27](https://github.com/eshenayo/valkey-search/issues/27) notices | [#39](https://github.com/eshenayo/valkey-search/pull/39) | SVS + fetched deps in `THIRD_PARTY_NOTICES`; source-build note |
| [#29](https://github.com/eshenayo/valkey-search/issues/29) timeouts | [#40](https://github.com/eshenayo/valkey-search/pull/40), [#56](https://github.com/eshenayo/valkey-search/pull/56) | `IsCancelledNow()` after the SVS search (core exception); range searches too ([#56](https://github.com/eshenayo/valkey-search/pull/56)) |
| [#26](https://github.com/eshenayo/valkey-search/issues/26) SVS version on load | [#41](https://github.com/eshenayo/valkey-search/pull/41) | skip payload, rebuild from keyspace (`OnTrackedKeysLoaded` hook, core exception) |
| [#24](https://github.com/eshenayo/valkey-search/issues/24) deleted slots | [#42](https://github.com/eshenayo/valkey-search/pull/42) | consolidate + compact at 25% deleted (min 1,024) |
| [#31](https://github.com/eshenayo/valkey-search/issues/31) footprint | [#43](https://github.com/eshenayo/valkey-search/pull/43) | blocks from `INITIAL_CAP`; FLOAT16 + NONE stored as FP16 |
| [#34](https://github.com/eshenayo/valkey-search/issues/34) consistency | [#44](https://github.com/eshenayo/valkey-search/pull/44) | effective alpha, `$EPSILON` (core exception), CI submodule checkouts |
| [#28](https://github.com/eshenayo/valkey-search/issues/28) coverage | [#45](https://github.com/eshenayo/valkey-search/pull/45) | SVS in shared suites; `test_svs_deployment.py` |
| [#33](https://github.com/eshenayo/valkey-search/issues/33) docs | [#47](https://github.com/eshenayo/valkey-search/pull/47), [#60](https://github.com/eshenayo/valkey-search/pull/60) | FT.CREATE / FT.INFO / json / configs / INFO / query notes; logging note |
| [#13](https://github.com/eshenayo/valkey-search/issues/13) SQ8 | [#46](https://github.com/eshenayo/valkey-search/pull/46) | deferred compression via [#392](https://github.com/intel/ScalableVectorSearch/pull/392); `TRAINING_THRESHOLD`, `compression_pending` |
| [#49](https://github.com/eshenayo/valkey-search/issues/49) vector checks | [#50](https://github.com/eshenayo/valkey-search/pull/50) | `IsVectorIndex` instead of hand-written lists (core exception, yairgott's suggestion) |
| TSAN test race | [#53](https://github.com/eshenayo/valkey-search/pull/53) | per-thread tokens in `SaveWhileSearchingIsExclusive` |
| [#48](https://github.com/eshenayo/valkey-search/issues/48) + [#10](https://github.com/eshenayo/valkey-search/issues/10) counters | [#54](https://github.com/eshenayo/valkey-search/pull/54) | query validated first; per-op exception counters; conversion counters; load failures in `create` |
| [#10](https://github.com/eshenayo/valkey-search/issues/10) rest | [#55](https://github.com/eshenayo/valkey-search/pull/55) | FT.INFO `memory_bytes`; SVS error codes mapped; RDB-load NOTICE |
| [#10](https://github.com/eshenayo/valkey-search/issues/10) logging | [#17](https://github.com/eshenayo/valkey-search/pull/17) (yuejiaointel) | SVS logs forwarded as `SVS[<field>]`; `SVS[global]` after an RDB load until SVS [#444](https://github.com/intel/ScalableVectorSearch/pull/444) is in the pin |
| [#1577](https://github.com/valkey-io/valkey-search/pull/1577) bot review | [#56](https://github.com/eshenayo/valkey-search/pull/56), [#57](https://github.com/eshenayo/valkey-search/pull/57) | `test_info` baseline, range deadline, `INITIAL_CAP` docs, parser harness; OpenMP off at configure, Linux-only guards, `persist-credentials: false` |
| LVQ / LeanVec split | [#61](https://github.com/eshenayo/valkey-search/pull/61) | LVQ / LeanVec proto values and `leanvec_dims` removed; enum values 2-8 and field 6 reserved; no behavior change |
| rebase | -- | Onto upstream `main` `4d50a150` (2026-10-27); integration fixes `178555cc` (tag => KNN compares distances) and `6bd19b6e` (wait for SVS memory release after DROPINDEX) |
| [#62](https://github.com/eshenayo/valkey-search/issues/62) R4 (base) | [#70](https://github.com/eshenayo/valkey-search/pull/70) | An index whose compression this build can't create loads without storage; missing storage reports Unimplemented |
| integration Valkey | `d374b2f0` | `VALKEY_VERSION` default 9.2.0-rc1 in `scripts/common.rc` and `testing/integration/run.sh` (external-memory API, valkey-io/valkey#4128) |
| docs | `78cacd6d` | QUICK_START caveat for SVS on Valkey 9.1 vs 9.2.0-rc1+ |

Core-file exceptions approved for this work: [#15](https://github.com/eshenayo/valkey-search/issues/15) / [#49](https://github.com/eshenayo/valkey-search/issues/49) vector-type checks, [#25](https://github.com/eshenayo/valkey-search/issues/25) `GetMinVersion`, [#26](https://github.com/eshenayo/valkey-search/issues/26) / [#30](https://github.com/eshenayo/valkey-search/issues/30) `vector_base` hooks, [#29](https://github.com/eshenayo/valkey-search/issues/29) `cancel::Base::IsCancelledNow`, [#34](https://github.com/eshenayo/valkey-search/issues/34) `$EPSILON`, [#28](https://github.com/eshenayo/valkey-search/issues/28) shared tests (and the `test_info.py` baseline, [#56](https://github.com/eshenayo/valkey-search/pull/56)).

Merged into `intel-svs-vamana-submodule-leanvec-lvq` (not part of [#1577](https://github.com/valkey-io/valkey-search/pull/1577)):

| PR / commit | What landed |
|---|---|
| [#18](https://github.com/eshenayo/valkey-search/pull/18) (ethanglaser), `d1a67437` | `--svs-prebuilt` / `SVS_C_API_PREBUILT` links the prebuilt static `libsvs_c_api.a` (Intel Simplified Software License, bundles static MKL); runtime capability probe; `FT.CREATE` keywords `LVQ4 / LVQ8 / LVQ4X4 / LVQ4X8 / LEANVEC4X4 / LEANVEC4X8 / LEANVEC8X8` and `REDUCE`; LVQ / LeanVec take `TRAINING_THRESHOLD`; storage stubbed behind a parser fence; archive symbols kept out of the module exports; proto values restored with the same numbers |
| `2d78a3d2` | clang-format on `ft_create_parser.cc` and `vector_svs.cc` (fix for the failing Clang Tidy and Format check on [#18](https://github.com/eshenayo/valkey-search/pull/18)) |
| [#64](https://github.com/eshenayo/valkey-search/pull/64) (2026-10-27) | [#62](https://github.com/eshenayo/valkey-search/issues/62) R1: create LVQ and LeanVec storage |
| [#66](https://github.com/eshenayo/valkey-search/pull/66) (2026-11-03) | [#62](https://github.com/eshenayo/valkey-search/issues/62) R2: LeanVec `REDUCE` defaults to DIM / 2 and is reported in FT.INFO ([#68](https://github.com/eshenayo/valkey-search/pull/68) closed as a duplicate) |
| [#69](https://github.com/eshenayo/valkey-search/pull/69) (2026-11-03) | [#62](https://github.com/eshenayo/valkey-search/issues/62) R5: LeanVec `TRAINING_THRESHOLD` must be at least DIM; the effective minimum is reported |
| [#71](https://github.com/eshenayo/valkey-search/pull/71) (2026-11-05) | [#62](https://github.com/eshenayo/valkey-search/issues/62) R4: LVQ / LeanVec indexes load without storage where the build or CPU lacks them; the switch test skips on non-Intel CPUs |
| [#73](https://github.com/eshenayo/valkey-search/pull/73) (2026-11-07) | [#62](https://github.com/eshenayo/valkey-search/issues/62) R4: failed conversions back off; a conversion whose estimated memory exceeds what the host or cgroup can allocate is skipped |
| [#75](https://github.com/eshenayo/valkey-search/pull/75) (2026-11-10) | Docs for the LVQ and LeanVec compressions (with #74's open-submodule fixes carried over) |
| [#76](https://github.com/eshenayo/valkey-search/pull/76) (2026-11-13) | [#62](https://github.com/eshenayo/valkey-search/issues/62) R6: `SVS` workflow lanes; `svs-prebuilt/intel` status from an Intel runner or `ci/svs_intel_evidence.sh` |
| [#78](https://github.com/eshenayo/valkey-search/pull/78) (2026-11-17) | [#62](https://github.com/eshenayo/valkey-search/issues/62) R7: LeanVec trains out-of-distribution by default (`TRAINING_QUERY_COUNT`; 0 for PCA); LeanVec default `TRAINING_THRESHOLD` 10000 |
| [#79](https://github.com/eshenayo/valkey-search/pull/79) (2026-11-18) | [#62](https://github.com/eshenayo/valkey-search/issues/62) R3: conversion costs measured at 768-d (10k–1M) and documented; the conversion-memory estimate recalibrated to cover them |


### 2026-10-15 review findings: resolution

Blockers: B1 deleted slots ([#42](https://github.com/eshenayo/valkey-search/pull/42)), B2 min version ([#36](https://github.com/eshenayo/valkey-search/pull/36)), B3 SVS version on load ([#41](https://github.com/eshenayo/valkey-search/pull/41); SVS [#426](https://github.com/intel/ScalableVectorSearch/issues/426) open), B4 notices ([#39](https://github.com/eshenayo/valkey-search/pull/39)), B5 end-to-end coverage ([#45](https://github.com/eshenayo/valkey-search/pull/45)). All fixed.

Should-fix:
- **Fixed:** S2 timeouts ([#40](https://github.com/eshenayo/valkey-search/pull/40), [#56](https://github.com/eshenayo/valkey-search/pull/56)), S3 counters ([#54](https://github.com/eshenayo/valkey-search/pull/54)), S4 non-finite input ([#37](https://github.com/eshenayo/valkey-search/pull/37)), S5 / S6 footprint ([#43](https://github.com/eshenayo/valkey-search/pull/43)), S8 docs ([#47](https://github.com/eshenayo/valkey-search/pull/47)), S9 source builds ([#39](https://github.com/eshenayo/valkey-search/pull/39)), S10 shared suites ([#45](https://github.com/eshenayo/valkey-search/pull/45)), S11 minimum Valkey version ([#38](https://github.com/eshenayo/valkey-search/pull/38), [#47](https://github.com/eshenayo/valkey-search/pull/47)).
- **Still open:** S1 save rewrites the index ([#59](https://github.com/eshenayo/valkey-search/issues/59); in progress in [#67](https://github.com/eshenayo/valkey-search/pull/67) with SVS [#461](https://github.com/intel/ScalableVectorSearch/pull/461), and SVS [#421](https://github.com/intel/ScalableVectorSearch/issues/421) open); S7 restored indexes single-writer (SVS [#427](https://github.com/intel/ScalableVectorSearch/issues/427)); S12 Redis naming (not raised yet).

Nice-to-have ([#34](https://github.com/eshenayo/valkey-search/issues/34), all in [#44](https://github.com/eshenayo/valkey-search/pull/44)): FP16 near-tie note, `search_window_size` out of the layout check, effective alpha, GRAPH_MAX_DEGREE message, `$EPSILON`, CI submodule checkouts. Overflowing finite vectors stays unreproduced.


---

## Timeline and Ownership

| Milestone | Owner | Status | Notes |
|-----------|-------|--------|-------|
| [SVS-1] Publish unified C++ runtime nightly with PRs [#315](https://github.com/intel/ScalableVectorSearch/pull/315), [#326](https://github.com/intel/ScalableVectorSearch/pull/326), [#345](https://github.com/intel/ScalableVectorSearch/pull/345) | SVS Team | **CANCELLED** | Not published; [#315](https://github.com/intel/ScalableVectorSearch/pull/315) and [#345](https://github.com/intel/ScalableVectorSearch/pull/345) landed independently; [#326](https://github.com/intel/ScalableVectorSearch/pull/326) is stale and superseded by [#392](https://github.com/intel/ScalableVectorSearch/pull/392) |
| [CEE-0a] Merge deferred compression onto intel-svs-vamana | CEE | **SUPERSEDED** | SQ8 deferred compression shipped on the submodule branch via SVS [#392](https://github.com/intel/ScalableVectorSearch/pull/392) (fork [#46](https://github.com/eshenayo/valkey-search/pull/46)); the C++ archive (`archive/svs-deferred-compression-cpp-api-unmerged`) is unused |
| [CEE-0b] Merge LeanVec OOD onto intel-svs-vamana | CEE | **DEFERRED to v2** | The C++ archive (`archive/svs-leanvec-ood-cpp-api-unmerged`) is unused; C API LVQ / LeanVec work is [CEE-16] |
| [CEE-0c] Merge RDB persistence onto intel-svs-vamana | CEE | **DONE** | PR [#7](https://github.com/eshenayo/valkey-search/pull/7) |
| [CEE-0d] Freeze intel-svs-vamana, push tag v1-cpp-baseline | CEE | **DONE** | Frozen at `91c2a78` |
| [CEE-1] Create intel-svs-vamana-submodule from upstream/main | CEE | **DONE** | Scaffolding `894e685` |
| [SVS-2] Merge C API PRs [#363](https://github.com/intel/ScalableVectorSearch/pull/363), [#305](https://github.com/intel/ScalableVectorSearch/pull/305), [#352](https://github.com/intel/ScalableVectorSearch/pull/352), [#354](https://github.com/intel/ScalableVectorSearch/pull/354), [#358](https://github.com/intel/ScalableVectorSearch/pull/358) | SVS Team | **DONE** | Plus [#364](https://github.com/intel/ScalableVectorSearch/pull/364) and [#380](https://github.com/intel/ScalableVectorSearch/pull/380) |
| [CEE-1a] / [CEE-1b] Memory reporting / VectorRegistry checks | CEE | **CLOSED -- no-op** | See Phase 3 Preconditions |
| [CEE-2] Phase 2: submodule + CMake wiring | CEE | **DONE** | 2026-09-15 |
| [CEE-3a] Stream-vs-path RDB decision | CEE | **RESOLVED** | Streams (SVS [#401](https://github.com/intel/ScalableVectorSearch/issues/401) / [#402](https://github.com/intel/ScalableVectorSearch/pull/402)) |
| [CEE-3b] Phase 3: full C API migration | CEE | **DONE** | Fork [#11](https://github.com/eshenayo/valkey-search/pull/11), [#12](https://github.com/eshenayo/valkey-search/pull/12), [#20](https://github.com/eshenayo/valkey-search/pull/20); per-index memory landed later in [#55](https://github.com/eshenayo/valkey-search/pull/55) |
| [CEE-4] / [CEE-5] sigsetjmp removal / C++ harness | CEE | **FOLDED / N/A** | -- |
| [CEE-6] BFLOAT16 for SVS_VAMANA | CEE + SVS Team | Blocked upstream | SVS [#398](https://github.com/intel/ScalableVectorSearch/issues/398), no response; rejected at FT.CREATE |
| [CEE-7] `VectorSVS<T>::SearchRange` | CEE | **DONE** | 2026-10-15; deadline check added in [#56](https://github.com/eshenayo/valkey-search/pull/56); native radius search is SVS [#425](https://github.com/intel/ScalableVectorSearch/issues/425) |
| [CEE-8] Huge-page perf sweep and monitoring | CEE | Not started | Monitoring only. Related correctness bug: [#65](https://github.com/eshenayo/valkey-search/issues/65) (non-2 MiB default huge-page size); monitoring gap: [#72](https://github.com/eshenayo/valkey-search/issues/72) (INFO SEARCH memory on Valkey 9.2+) |
| [CEE-9] SVS cancellation callback | CEE + SVS Team | Partly done | Post-search deadline checks in `Search` ([#40](https://github.com/eshenayo/valkey-search/pull/40)) and `SearchRange` ([#56](https://github.com/eshenayo/valkey-search/pull/56)); in-search cancellation still needs SVS [#400](https://github.com/intel/ScalableVectorSearch/issues/400) |
| [CEE-10] SVS logging callback | CEE + SVS Team | **DONE** (2026-10-22) | Fork [#17](https://github.com/eshenayo/valkey-search/pull/17) on SVS [#408](https://github.com/intel/ScalableVectorSearch/pull/408). Restored indexes log as `SVS[global]` until SVS [#444](https://github.com/intel/ScalableVectorSearch/pull/444) (merged 2026-10-22) is in the pin |
| [CEE-11] DISTANCE_METRIC IP / COSINE | CEE | **DONE** | Fork [#22](https://github.com/eshenayo/valkey-search/pull/22) |
| [CEE-12] Rebase onto upstream main | CEE | **DONE** (2026-10-15, 2026-10-27); again before merge | Rebased onto `4d50a150` on 2026-10-27; now 16 behind (incl. [#1542](https://github.com/valkey-io/valkey-search/pull/1542)); account for [#1572](https://github.com/valkey-io/valkey-search/pull/1572); redo the DCO remediation after each rebase |
| [CEE-13] `kSVS` vector checks | CEE | **DONE** | [#23](https://github.com/eshenayo/valkey-search/pull/23); replaced by `IsVectorIndex` in [#50](https://github.com/eshenayo/valkey-search/pull/50) |
| [CEE-14] Fine-grained concurrent writers | CEE + SVS Team | Build path done; real FINE_GRAIN at next pin | Fork [#19](https://github.com/eshenayo/valkey-search/pull/19) on SVS [#406](https://github.com/intel/ScalableVectorSearch/pull/406); SVS [#418](https://github.com/intel/ScalableVectorSearch/pull/418) (real fine-grained locking) merged 2026-10-22, not in v0.5.0 or v0.5.1. Restored indexes stay exclusive until SVS [#427](https://github.com/intel/ScalableVectorSearch/issues/427) |
| [CEE-15] SQ8 (deferred compression) | CEE | **DONE** (2026-10-21) | Fork [#46](https://github.com/eshenayo/valkey-search/pull/46) on SVS [#392](https://github.com/intel/ScalableVectorSearch/pull/392); review follow-ups [#51](https://github.com/eshenayo/valkey-search/issues/51) (bounds), [#10](https://github.com/eshenayo/valkey-search/issues/10) counters ([#54](https://github.com/eshenayo/valkey-search/pull/54)) |
| [CEE-16] LVQ / LeanVec (proprietary SVS C API) | ethanglaser, izaakk | **Done** 2026-11-18 ([#62](https://github.com/eshenayo/valkey-search/issues/62) closed) on `intel-svs-vamana-submodule-leanvec-lvq` | Prebuilt C API option and structure ([#18](https://github.com/eshenayo/valkey-search/pull/18), 2026-10-23); [#62](https://github.com/eshenayo/valkey-search/issues/62) R1 storage ([#64](https://github.com/eshenayo/valkey-search/pull/64)), R2 `REDUCE` ([#66](https://github.com/eshenayo/valkey-search/pull/66)), R3 conversion costs and the memory estimate ([#79](https://github.com/eshenayo/valkey-search/pull/79)), R4 incapable-build RDB and conversion back-off ([#70](https://github.com/eshenayo/valkey-search/pull/70), [#71](https://github.com/eshenayo/valkey-search/pull/71), [#73](https://github.com/eshenayo/valkey-search/pull/73)), R5 LeanVec floor ([#69](https://github.com/eshenayo/valkey-search/pull/69)), R6 CI lanes and Intel evidence ([#76](https://github.com/eshenayo/valkey-search/pull/76)), R7 OOD training by default ([#78](https://github.com/eshenayo/valkey-search/pull/78)); docs [#75](https://github.com/eshenayo/valkey-search/pull/75). Follow-ups: [#80](https://github.com/eshenayo/valkey-search/issues/80) |
| [CEE-PR] [#1577](https://github.com/valkey-io/valkey-search/pull/1577) into valkey-io/valkey-search main | CEE | **Blocked** (approved by yairgott 2026-10-22, pre-rebase) | Ready for review since 2026-10-21; DCO failing since the 2026-10-27 rebase; CI never run (awaiting maintainer approval); all review threads answered |

**Critical path (2026-11-06):** redo the DCO remediation for the rebased SHAs -> maintainer CI approval and the remaining review of [#1577](https://github.com/valkey-io/valkey-search/pull/1577) -> answers to the three reviewer questions (version target with [#58](https://github.com/eshenayo/valkey-search/issues/58), limit configs, SQ8 pause) -> address review -> rebase onto upstream `main` (16 behind), redo DCO remediation, run the full unit, integration and TSAN suites -> merge.

Follow-on: A9 ([#21](https://github.com/eshenayo/valkey-search/issues/21)); the next SVS pin bump (v0.5.1 now, or a `main` commit for [#418](https://github.com/intel/ScalableVectorSearch/pull/418), [#424](https://github.com/intel/ScalableVectorSearch/pull/424), [#444](https://github.com/intel/ScalableVectorSearch/pull/444)); BGSAVE copy-on-write ([#67](https://github.com/eshenayo/valkey-search/pull/67) with SVS [#461](https://github.com/intel/ScalableVectorSearch/pull/461), closing [#59](https://github.com/eshenayo/valkey-search/issues/59)); [#65](https://github.com/eshenayo/valkey-search/issues/65) huge-page size; [#72](https://github.com/eshenayo/valkey-search/issues/72) INFO SEARCH memory; [CEE-6] when SVS [#398](https://github.com/intel/ScalableVectorSearch/issues/398) lands; [#14](https://github.com/eshenayo/valkey-search/issues/14) after RFC [#1586](https://github.com/valkey-io/valkey-search/pull/1586); LVQ / LeanVec on `-leanvec-lvq` ([CEE-16]: [#62](https://github.com/eshenayo/valkey-search/issues/62) R3 and R6, [#51](https://github.com/eshenayo/valkey-search/issues/51)); [CEE-8] perf sweep.

*Everything below this point is the historical record of the migration (Phases 0-5, the SVS deliverables as they stood at each step, and the revision history). Current status is in "Status and Open Work" above.*

---

## Phase 3 Preconditions

Constraints and open questions surfaced by CEE-1a (memory allocation
rewire) and CEE-1b (VectorRegistry lifecycle) that Phase 3 must
resolve before or while rewriting `vector_svs.{cc,h}`. Treat this as
a checklist at Phase 3 kickoff.

### Memory accounting

1. **CLOSED as no-op (superseded by D3+D10, 2026-09-16).** The original
   text proposed routing SVS allocations through the SVS custom
   allocator interface (Intel SVS PR [#380](https://github.com/intel/ScalableVectorSearch/pull/380))
   with `ReportAllocMemorySize`/`ReportFreeMemorySize`-instrumented
   allocator. The RFC's finalized Memory Accounting section
   ("SVS is statically linked, allocations resolve to module-local
   malloc") supersedes this for SVS's *data-storage* path: link-time
   symbol interposition captures `svs::lib::Allocator<T>` =
   `::operator new` automatically, without any custom allocator glue.

   However, an audit at pin `5717f68` found that SVS's
   *graph-adjacency* path uses `svs::HugepageAllocator<T>` at
   `include/svs/core/allocator.h:139` -- direct
   `mmap(MAP_HUGETLB | MAP_HUGE_2MB)`, bypassing the module allocator.
   D10 addresses this by installing a custom
   `svs_allocator_interface_ops` vtable via
   `svs_index_builder_set_allocator_custom` that keeps huge pages
   *and* reports each `allocate`/`deallocate` via
   `ValkeyModule_IncrExternalMemory` / `DecrExternalMemory` (Valkey
   [PR #4128](https://github.com/valkey-io/valkey/pull/4128), merged 2026-09-14). Runtime capability check falls back
   to `SVS_ALLOCATOR_KIND_SIMPLE` on pre-[#4128](https://github.com/valkey-io/valkey/pull/4128) Valkey servers so
   graceful degradation is preserved. `UpdateReportedMemory()` is
   dropped either way; `svs_index_get_memory_usage()` is used only
   for per-index FT.INFO attribution.

2. **Unit-test builds do not link `memory_allocation_c_api.cc`.**
   Any Phase 3 test that asserts on `used_memory_bytes` must live
   in the integration-test suite; unit tests only see explicit
   `Report*` calls.

3. **CLOSED as no-op (2026-09-16).** Original text proposed dropping
   `versionscript_svs.lds`. Investigation confirmed the file was
   already absent from the tree; upstream `vmsdk/versionscript.lds`
   (post-[#1360](https://github.com/valkey-io/valkey-search/pull/1360), [#1374](https://github.com/valkey-io/valkey-search/pull/1374)) covers libstdc++ template locals via the
   `_ZNSt*` / `_ZNKSt*` / `_ZSt*` / `_ZTISt*` / `_ZTVSt*` /
   `_ZTSSt*` wildcards. No action required.

### CI gates (post-link)

4. **`ci/check_module_allocators.sh` six invariants.** Must satisfy:
   - Invariant 3 -- no undefined `GLIBCXX` symbols. The SVS submodule
     public API must not export libstdc++ heap objects across the
     DSO boundary.
   - Invariant 5 -- no libc allocate-and-return via `strdup` /
     `realpath` / `getcwd` / `asprintf`. `memory_allocation_c_api.cc`
     already reimplements the first three; anything additional must
     be added there.
   - Invariant 6 -- DSO dependency set is pinned. Static linkage is
     preferred; if SVS is added dynamically, update the pin list in
     `ci/check_module_allocators.sh` in the same PR.

### VectorRegistry / VectorBase contract

5. **Derive `VectorSVS<T>` from `VectorBase`; do not parallel-implement
   tracking.** Override only `AddRecordImpl` /
   `ModifyRecordImpl` / `RemoveRecordImpl` / `SaveIndexImpl` /
   `LoadIndexImpl` / algorithm-specific accessors. Lifecycle events
   (create/mutate/save/load/drop/flush/swap/rename/shutdown) are all
   handled centrally.

6. **`VectorSVS::Create` must use `DestructByMainThread<VectorSVS>{}`
   as the `shared_ptr` deleter.** Required by [#1325](https://github.com/valkey-io/valkey-search/pull/1325) so `~VectorBase`
   (which calls `VectorRegistry::RemoveIndexKeys`, main-thread-only)
   runs on the main thread. Model:
   `VectorHNSW::Create` at `src/indexes/vector_hnsw.cc:57-65`.

7. **Store `shared_ptr<const VectorRecord>` in the per-label slot.**
   `VectorBase::IsVectorUnchanged` uses pointer identity via
   `GetVectorLockFree`; discarding the shared_ptr defeats the
   Registry's memory-sharing benefit (correctness stays, memory
   sharing does not).

8. **Deleter parity across factories.** If Phase 3 introduces
   additional `VectorSVS` factory methods (e.g.,
   `CreateFromLoad`), each shared_ptr construction site needs the
   same `DestructByMainThread` deleter.

### SVS submodule / API contracts

9. **Confirm SVS C API tolerates externally-owned vector buffers.**
   `VectorRecord` owns the raw bytes via a shared_ptr. If the SVS
   C API requires the wrapper to hand it a buffer SVS owns, define
   the ownership contract before writing `AddRecordImpl`. If SVS
   internally copies, no action.

10. **Fork tolerance of SVS build state during BGSAVE.** The Registry
    map is fork-inherited; `AtForkPrepare` only suspends thread
    pools. Confirm SVS's in-flight build state is fork-safe (or
    that the AtForkPrepare hook needs SVS-specific handling). Plan
    a BGSAVE-during-index-build integration test that mirrors
    `test_vector_registry_lifecycle.py`.

11. **Main-thread-safe SVS destruction.** `~VectorBase` runs on
    main (per constraint 6). If SVS teardown is heavy (large
    allocations to release, long shutdown paths), design a phased
    teardown before wiring `DestructByMainThread<VectorSVS>` --
    otherwise it will stall the main thread.

12. **SVS internal normalization vs. `VectorBase::ComputeReciprocalMagnitude`.**
    `VectorBase` normalizes for COSINE metric. If SVS also normalizes
    internally, duplicated normalization is a correctness bug -- not a
    Registry issue but load-bearing for Phase 3 test parity with HNSW.

---

## Background and Motivation

### Current model (pre-built nightly tarball)

SVS is included via CMake FetchContent downloading a pre-built nightly tarball
from GitHub releases into third_party/svslib/CMakeLists.txt. All SVS operations
use a C++ abstract-class virtual-dispatch API (svs::runtime::v0::DynamicVamanaIndex).

This model has two critical problems:

1. RTLD_DEEPBIND ABI incompatibility

   Valkey loads libsearch.so with RTLD_DEEPBIND, which creates separate symbol
   scopes for each shared library. C++ RTTI metadata (typeinfo, vtables, exception
   types) is duplicated across the scope boundary. DynamicVamanaIndex::save() is
   declared noexcept but throws internally via C++ exceptions -> std::terminate()
   -> SIGABRT.

   This is the root cause of the RDB save crash. A sigsetjmp/siglongjmp workaround
   is in place; SVS graph data is skipped entirely on persistence as a result.

2. Fragile C++ vtable ABI

   The 55-symbol vtable interface breaks across compiler versions; no LTO; memory
   accounting requires polling rather than automatic __wrap_malloc interception.

### Target model (git submodule + full C API)

SVS is added as a git submodule (third_party/svs/) and compiled directly into
libsearch.so. All SVS operations go through a full extern "C" API boundary.

Benefits:
- RTLD_DEEPBIND resolved: everything in one binary, no cross-.so exception boundary
- Automatic memory accounting via vmsdk::__wrap_malloc (no polling)
- Stable C ABI independent of C++ compiler version
- Full LTO and SIMD optimization
- Single self-contained binary (no libsvs_runtime.so.x.y.z deployment artifact)
- OpenMP dependency removed (replaced by valkey-search threadpool C struct adapter)

### Branch strategy

- intel-svs-vamana: all C++ feature branches merged -> frozen as v1-cpp-baseline tag
- intel-svs-vamana-submodule: branched from frozen tag, rebased on valkey-io/main,
  all C API + submodule work lives here

---

## SVS Upstream Deliverables Required

### For Phase 0 (C++ baseline freeze) -- [SVS-1]

A single nightly tarball containing all three of:

| SVS PR | Content | Required by |
|--------|---------|-------------|
| [#315](https://github.com/intel/ScalableVectorSearch/pull/315) | get_distance() and reconstruct_at() in C++ runtime (VamanaIndex + DynamicVamanaIndex) | svs-rdb-rebased (ComputeDistance, GetValue impls) |
| [#326](https://github.com/intel/ScalableVectorSearch/pull/326) | Deferred compression C++ runtime (deferred_compression_threshold, initial_storage_kind, get_current_storage_kind) | svs-deferred-compression-rebased |
| [#345](https://github.com/intel/ScalableVectorSearch/pull/345) | C++ get_memory_usage() returning allocated bytes | memory reporting accuracy |

### For Phase 2-3 (submodule + C API migration) -- [SVS-2]

C API PRs required on `main` with a stable pinnable commit. **PR [#363](https://github.com/intel/ScalableVectorSearch/pull/363) is
merged on `main`** (2026-08-18, commit `21d4dbd5`) and subsumes the
filter-interface surface originally added in the dev-branch [#352](https://github.com/intel/ScalableVectorSearch/pull/352). The
submodule pin should target `c57d2ad` (current tip) or a later commit
that keeps the C API stable.

| SVS PR | Status | Content | Required for |
|--------|--------|---------|--------------|
| [#363](https://github.com/intel/ScalableVectorSearch/pull/363) | **Merged on main (2026-08-18, `21d4dbd5`)** | C API Production Refactor; header path `c_api/` -> `c/`; new `svs_search_results_t`; folds in the filter interface from [#352](https://github.com/intel/ScalableVectorSearch/pull/352) | Everything -- primary C API surface |
| [#305](https://github.com/intel/ScalableVectorSearch/pull/305) | **Confirmed at pin `5717f68`** | C API Threadpool: svs_index_builder_set_threadpool_custom() | Eliminate OpenMP over-subscription |
| [#352](https://github.com/intel/ScalableVectorSearch/pull/352) | **Subsumed by [#363](https://github.com/intel/ScalableVectorSearch/pull/363)** (algorithm identical, header path moved) | C API Filtered TopK: svs_id_filter_t / is_member / filter_rate | Filtered search / hybrid queries |
| [#354](https://github.com/intel/ScalableVectorSearch/pull/354) | **Confirmed at pin `5717f68`** | C API memory accounting: svs_index_get_memory_usage() / get_memory_breakdown() | FT.INFO memory reporting |
| [#358](https://github.com/intel/ScalableVectorSearch/pull/358) | Not verified in CEE-2 (out of scope) | C API LeanVec OOD exposure | LeanVec out-of-distribution training via C API |
| [#380](https://github.com/intel/ScalableVectorSearch/pull/380) | **Confirmed at pin `5717f68`** as vtable `svs_allocator_interface_ops` consumed via `svs_index_builder_set_allocator_custom()` (not the `svs_allocator_get/set` free functions the pre-plan speculated) | C API custom allocator interface | Unify memory accounting through the module allocator |

Note: [#354](https://github.com/intel/ScalableVectorSearch/pull/354) depends on [#345](https://github.com/intel/ScalableVectorSearch/pull/345) for the underlying C++ implementation.

### Confirmed C API coverage (no gaps)

The following operations have been confirmed present in PR [#363](https://github.com/intel/ScalableVectorSearch/pull/363) (verified in
C_API_Design.md Introspection section and svs_c.h patch). Their C++ runtime
implementations come from PR [#315](https://github.com/intel/ScalableVectorSearch/pull/315):

- svs_index_get_distance(h, id, query, &dist, err)
- svs_index_reconstruct(h, n, ids, out, err) -- name at pin `5717f68`; the C API dropped the `_at` suffix from the C++ symbol
- svs_storage_get_kind(storage, &out_kind, err) -- svs_storage_kind_t enum

### Open question for SVS team -- RDB streaming (RESOLVED 2026-09-16)

The current C++ path uses save(std::ostream&) with a stream adapter
(GlibcStreamBuf) that bridges Valkey's RDB I/O to SVS.

Does PR [#363](https://github.com/intel/ScalableVectorSearch/pull/363)'s svs_index_save() support a stream write-callback (write_fn +
userdata pointer), or only a file path string?

If file-path only, valkey-search will use a temp-file strategy:
  Save: mkstemp(tmp) -> svs_index_save(h, tmp) -> read into RDB chunks -> unlink
  Load: drain RDB chunks to tmp file -> svs_index_load_dynamic(h, tmp) -> unlink

If a stream callback is available, the temp-file round-trip can be avoided.
**Resolved 2026-09-16:** at pin `5717f68`, `svs_index_save` accepts a path
only (`bindings/c/include/svs/c/svs_c.h:1079`). Phase 3 ships with the
temp-file bridge (D6); the stream API is captured below as a parallel-work
contract that would unlock a follow-on optimization.

---

## SVS-side parallel work opportunities -- contracts for independent development

Added 2026-09-16 to make it possible for the SVS team and the CEE team to
work in parallel without one blocking the other. Each row names a
contract (a header signature or ABI struct) that lets both sides prototype
against the same interface. When the SVS-side PR merges upstream and CEE
bumps the submodule pin, the two implementations connect without further
coordination.

Cadence: SVS team files upstream PRs against `intel/ScalableVectorSearch`;
CEE files companion issues in `valkey-io/valkey-search` naming the
contract each SVS PR implements. A joint status doc (or a shared spreadsheet
row) tracks pairs by SVS-PR-ID / CEE-issue-ID / contract name / status.

### 1. Stream save/load callbacks -- DONE (SVS [#401](https://github.com/intel/ScalableVectorSearch/issues/401) / [#402](https://github.com/intel/ScalableVectorSearch/pull/402), merged 2026-10-08; adopted in fork #12)

**Status:** the SVS team has committed to add stream-based variants of
`svs_index_save` / `svs_index_load_dynamic` in the C API. This is no
longer an ask -- it is an in-flight upstream deliverable that this plan
tracks so the valkey-search side is ready to adopt when the pin bumps.

**Expected contract (subject to upstream refinement):**

```c
typedef bool (*svs_write_fn)(void* userdata, const void* data, size_t len);
typedef bool (*svs_read_fn)(void* userdata, void* buf, size_t len);

bool svs_index_save_stream(
    svs_index_h index,
    svs_write_fn write_fn,
    void* userdata,
    svs_error_h out_err);

bool svs_index_load_dynamic_stream(
    svs_index_builder_t builder,
    svs_read_fn read_fn,
    void* userdata,
    size_t blocksize_bytes,
    svs_error_h out_err);
```

The byte stream produced by `svs_index_save_stream` is expected to be
identical to the concatenation (in a canonical order) of files
`svs_index_save` writes, so the stream and path forms interoperate.

**SVS side:** in progress. Owner: SVS team.

**CEE side (post pin bump):** replace the temp-file bridge in
`SaveIndexImpl` / `LoadFromRDB` (~25 LoC net removal) with a direct
adapter over `RDBChunkOutputStream::SaveChunk` /
`RDBChunkInputStream::LoadChunk`. Owner: CEE.

**Interim (current):** CEE-3b Commit 6 ships with a temp-directory
bridge (`mkstemp` + `svs_index_save` + stream file bytes into RDB
chunks + `rm -rf`) against the current path-based API. Functionally
correct; adds an extra disk round-trip per BGSAVE that goes away once
the stream API lands.

**Verification points on adoption:**
- Chunk-boundary agnosticism -- `write_fn` invoked with any chunk size
  from 1 byte to 4 GiB; `read_fn` fills exactly `len` bytes or returns
  false.
- Round-trip -- bytes produced by stream save load correctly via
  stream load; recall matches D9 KPI thresholds (FP32 >= 10/10, FP16
  >= 9/10, SQ8 >= 8/10).
- Zero filesystem side effects during stream save/load -- `strace` on
  the test binary shows no SVS-owned `open/write/mkdir`.

**Impact:** eliminates `mkstemp` + one disk round-trip per BGSAVE and
per startup RDB load. Latency win scales with index size.

### 2. BFLOAT16 wire-format registration -- MEDIUM priority -- FILED as SVS [#398](https://github.com/intel/ScalableVectorSearch/issues/398) (no response)

**Contract:**

```cpp
// In bindings/c/src/data_builder/simple.hpp:93-104
XX(svs::BFloat16, bfloat16_alloc)

// In bindings/c/src/types_support.hpp:39-56
constexpr DataType to_data_type(svs_data_type_t dt) {
    switch (dt) {
        case SVS_DATA_TYPE_BFLOAT16: return DataType::bfloat16;
        // ... existing cases ...
    }
}
```

Plus lift the `StorageSimple` ctor throw at `storage.hpp:51-55` for BFLOAT16.

**SVS side:** ~10 LoC template registration + one throw removal. Owner: SVS team.

**CEE side (CEE-6):** `VectorSVS<BFloat16>` instantiation + `simsimd_bf16_to_f32`
conversion path (~30 LoC), mirror of the `VectorSVS<Fp16>` path landing in
CEE-3b Commit 5. Remove parse-time BFLOAT16 reject. Owner: CEE.

**Parallel work:** SVS implements the registration standalone; CEE
prototypes `VectorSVS<BFloat16>` against a locally-patched SVS. Wired at
next pin bump. **Impact:** parity with HNSW's BFLOAT16 support ([PR #1001](https://github.com/valkey-io/valkey-search/pull/1001)).

### 3. WITHDRAWN 2026-09-16 -- Filter-aware `greedy_search`

Originally proposed as a "planned upstream contribution" to close the
HNSW parity gap on selective predicates. SVS SME feedback: implementing
this would slow `greedy_search` for the non-filtered case, and the
`planner.cc` FLAT fallback (`0.001 * N` threshold) already handles
very-selective predicates identically for HNSW and SVS. Not a
valkey-search requirement. Withdrawn from the parallel-work list.

### 4. Partial-result return from filtered search (RFC Known Gap #2) -- SUPERSEDED by SVS [#415](https://github.com/intel/ScalableVectorSearch/issues/415) (narrowed to documenting the `filter_rate() <= 0` contract; selectivity handled on our side, fork #21)

**Contract:** unchanged from CEE-3b's perspective. SVS replaces the two
empty-result early-exits in `bindings/c/src/filtered_search.hpp:185-190`
and `:218-222` with a partial-result return. `svs_search_results_t.n_results`
may be less than the requested `k` when the filter rate was mis-hinted;
callers already treat that as a normal partial result (mirrors HNSW).

**SVS side:** replace two early-exit sites with append-and-continue. Small.
Owner: SVS team.

**CEE side:** no change. Owner: none needed.

**Parallel work:** entirely SVS-side. **Impact:** lower than Gap #1, but
useful for hybrid queries where `filter_rate` is hard to estimate.

### 5. `svs_index_convert` / `svs_index_convert_dynamic` for storage transitions -- LOW priority (v1); HIGH priority (v2) -- MERGED (SVS [#392](https://github.com/intel/ScalableVectorSearch/pull/392), 2026-10-02; in pin; candidate for SQ8, fork #13)

**Status (2026-09-29):** SVS-side implementation in flight as
[intel/ScalableVectorSearch PR #392](https://github.com/intel/ScalableVectorSearch/pull/392)
("[C API] Add Vamana index conversion functionality", branch
`rfsaliev/index-clone`, updated 2026-09-29). Supersedes the earlier
`svs_index_clone_dynamic` proposal recorded before the upstream naming
settled.

**Contract (as implemented in [PR #392](https://github.com/intel/ScalableVectorSearch/pull/392)'s `bindings/c/include/svs/c/svs_c.h`):**

```c
bool svs_index_convert(
    svs_index_h src,
    svs_storage_h new_storage,
    svs_index_h* out_h,
    svs_error_h out_err);

bool svs_index_convert_dynamic(
    svs_index_h src,
    svs_storage_h new_storage,
    svs_index_h* out_h,
    svs_error_h out_err);
```

The static form (`svs_index_convert`) is implemented; the dynamic form
(`svs_index_convert_dynamic`) lands as a stub in [PR #392](https://github.com/intel/ScalableVectorSearch/pull/392) for a follow-on.
Semantics: build a new index of the same kind but with different storage
configuration -- source `label`, `graph`, and `search_parameters` are
carried over; storage is re-materialized from source data. Intended
use case per the PR body: **deferred compression** -- build a compressed
target from a snapshot of an uncompressed source while queries continue
against the source.

**Refactoring in [PR #392](https://github.com/intel/ScalableVectorSearch/pull/392) that CEE should be aware of:**
- `c_runtime::Index` now stores a copy of its builder (extracting
  `[Dynamic]IndexVamana` into separate TUs). No API change to the
  handle we hold from `svs_index_build_dynamic`; internal storage
  layout only.
- `svs::index::vamana::auto_assemble()` accepts either a directory
  path or a "configuration loading protocol" -- relevant if CEE-3b
  Commit 6's path-based load ever wants to hand the builder a
  pre-configured storage without going through the file layout.
- Bugfix in `svs::quantization::scalar::Decompressor` -- carry forward
  when we bump the pin regardless of whether we consume the convert API.

**CEE side (v2 only, proprietary):** LeanVec transition state machine
consuming the convert entry point. Owner: CEE + Intel proprietary team.
**CEE side (v1 open):** none required; [PR #392](https://github.com/intel/ScalableVectorSearch/pull/392) lands the API but no
open v1 scenario consumes it. Watchpoint only: when we bump the pin
past [#392](https://github.com/intel/ScalableVectorSearch/pull/392)'s merge SHA, verify the C header additions don't collide
with anything CEE-3b introduces (mechanical rebase only).

**Parallel work:** SVS finishes [PR #392](https://github.com/intel/ScalableVectorSearch/pull/392) and the dynamic-form
implementation independently. Not on v1 (open) critical path.
**Impact:** unblocks LeanVec deferred compression when the v2 phase
opens.

### 5b. Fine-grained concurrent Vamana index -- MEDIUM priority (added 2026-09-29) -- PARTLY DONE (C API sync kind SVS [#406](https://github.com/intel/ScalableVectorSearch/pull/406) merged and adopted in fork #19; `FINE_GRAIN` is an alias of GLOBAL until SVS [#418](https://github.com/intel/ScalableVectorSearch/pull/418) lands)

**Status (2026-09-29):** SVS-side implementation in flight as
[intel/ScalableVectorSearch PR #369](https://github.com/intel/ScalableVectorSearch/pull/369)
("separate seqlock fine grain into separate index", branch
`dev/eglaser-finegrain-dmitry-copy`, updated 2026-09-29). Blocks the
SVS 0.5.0 release ([PR #382](https://github.com/intel/ScalableVectorSearch/pull/382),
"pending [#369](https://github.com/intel/ScalableVectorSearch/pull/369)").

**What the SVS-side PR does.** Adds a new index type
`svs::index::vamana::concurrent::MutableVamanaIndex` in a nested
namespace `svs::concurrent::`. Search runs concurrent with
`add_points`, `delete_entries`, and `consolidate` -- no coarse-grained
lock -- via a seqlock retry pattern over `std::atomic_ref`-accessed
graph adjacency slots. Additive only (~12.2k insertions, 0 deletions,
one pre-existing test-registration CMakeLists.txt file touched);
existing `DynamicVamanaIndex` is unchanged, so callers opt into the
new type. TSan-verified with a `WILL_FAIL TRUE` negative control that
proves the atomic ops are necessary (54 races when downgraded to
plain load/store; 0 races on the atomic build).

**Why this matters for valkey-search.** Today's `DynamicVamanaIndex`
serializes readers and writers under a coarse mutex. Valkey-search
today works around that by (a) using a `size()=>1` sequential threadpool
(D2) so throughput comes from concurrent searches on the reader pool
instead of intra-search parallelism, and (b) taking the SVS lock for
the duration of each ingest / search. Under a concurrent-ingest
workload (bulk HSET while FT.SEARCH keeps running) that serialization
is real -- the reader-pool concurrency does not save us because
each reader still contends on SVS's own mutex. The fine-grained
variant lifts that.

**C API exposure: NOT YET.** The PR's Scope section is explicit:

> Library level only. Nothing outside `include/svs/concurrent/`
> references the new index: no `svs::DynamicVamana` orchestrator
> support, no Python bindings, no benchmark integration. With
> seqlock, existing callers get concurrency implicitly; here they
> opt into the new type from C++. This is a direct consequence of
> not modifying the existing index.

The PR's diff to `bindings/cpp/` is 6 lines total, all threaded
through `search_params.h`'s +4/-2 change (`greedy_search_visited_set`
plumbing); no wiring of `svs::concurrent::MutableVamanaIndex` into
the C++ or C dispatchers.

**Contract we'd need for CEE consumption (proposal to raise with SVS
team once [#369](https://github.com/intel/ScalableVectorSearch/pull/369) merges):**

- **Option A -- opt-in through the existing handle.** Add a build-time
  flag to `svs_index_builder_h` (e.g.
  `svs_index_builder_set_concurrent(builder, bool, err)`) that routes
  `svs_index_build_dynamic` to construct
  `svs::concurrent::MutableVamanaIndex` instead of
  `svs::index::vamana::MutableVamanaIndex`. Same
  `svs_index_dynamic_add_points` / `svs_index_search_topk` /
  `svs_index_dynamic_delete_points` / `svs_index_save` /
  `svs_index_load_dynamic` C entry points continue to dispatch through
  the type-erased `c_runtime::Index`. No new C symbols; the internal
  dispatcher gains one more case. Preferred -- minimal C surface,
  cleanest CEE consumption.
- **Option B -- separate handle type.** New
  `svs_concurrent_index_h` with its own build/add/search/delete
  entry points. More surface; more coupling between CEE and SVS
  release cycles.

**CEE side (post pin bump):** ~15 LoC in `VectorSVS::Create` --
call the new opt-in setter on the builder. No changes to
`AddRecordImpl` / `RemoveRecordImpl` / `ModifyRecordImpl` /
`Search` if Option A. `resize_mutex_` on the valkey-search side
still guards `label_to_record_`; the SVS handle no longer needs the
coarse critical section, so we can narrow the lock scope on Search
to the label lookup only.

**Verification once available:**
- Under concurrent HSET + FT.SEARCH load, verify FT.SEARCH p99
  latency does not degrade during ingest -- today it does, because
  writers block readers inside SVS.
- Verify no correctness regressions in the smoke test.
- Recall parity -- concurrent index's search must return the same
  neighbors as the coarse-lock index for identical query sets.

**Open questions to raise with SVS team when the PR merges:**
1. Is Option A the intended consumption path, or will the C API
   land a separate handle type?
2. Does the concurrent index respect the custom allocator vtable
   (D10)? Its `SegmentedBlockedData` block-directory is a new
   dataset shape -- verify it routes through
   `svs_index_builder_set_allocator_custom` for graph adjacency
   as the non-concurrent variant does.
3. Is the concurrent index compatible with `svs_index_save` /
   `svs_index_load_dynamic` (CEE-3b Commit 6's temp-file bridge)?
   The PR's serializer story is not spelled out in the body.
4. Throughput / latency measurements against
   `DynamicVamanaIndex` -- the PR explicitly says "Not yet
   measured". CEE would want this before adopting.
5. Coverage today is `float32 SegmentedBlockedData` only -- no
   LVQ / LeanVec / SQ flavours. Does Option A opt-out gracefully
   when combined with `COMPRESSION SQ8` / `COMPRESSION FP16`, or
   must the concurrent index also gain compressed-storage support
   before CEE can consume it?

**Parallel work:** SVS lands [#369](https://github.com/intel/ScalableVectorSearch/pull/369); then the SVS + CEE teams agree
on the C API exposure contract. Not on CEE-3b's critical path.
**Impact:** eliminates the reader/writer serialization inside SVS
under mixed workloads -- direct benchmark-visible win.

### 6. WITHDRAWN 2026-09-16 -- AVX512-FP16 native kernels

Originally referenced Intel SVS [PR #365](https://github.com/intel/ScalableVectorSearch/pull/365) with a claimed ~30% QPS win on
Granite/Sapphire Rapids for Float16 workloads. SVS SME feedback: [PR #365](https://github.com/intel/ScalableVectorSearch/pull/365)
is an experiment and will not be merged. Withdrawn from the parallel-work
list. No perf uplift from that path should be expected in Phase 3
milestone checks or benchmarks.

### 7. WITHDRAWN 2026-09-16 -- Huge-page hint on custom allocator vtable

Originally proposed as a way for SVS to communicate which arrays benefit
most from huge pages. SVS SME feedback: which array is hot isn't
predictable at build time in live datasets, so the hint would apply only
to known benchmark workloads. D10's three-tier allocator vtable (MAP_HUGETLB
first, `mmap + madvise(MADV_HUGEPAGE)` second, bare `mmap` third) already
opportunistically gets huge pages on both `nr_hugepages`-configured hosts
and THP-enabled hosts without needing a per-array hint. Withdrawn.

### 8. SVS logging callback -- MEDIUM priority (added 2026-09-21) -- MERGED (SVS [#408](https://github.com/intel/ScalableVectorSearch/pull/408), 2026-10-14; not yet in pin; fork PR #17)

**Contract (proposed):** the SVS C API adds a logging callback registration
so internal SVS log lines can be routed to the host module's logger.

```c
typedef enum {
    SVS_LOG_LEVEL_DEBUG = 0,
    SVS_LOG_LEVEL_INFO,
    SVS_LOG_LEVEL_WARN,
    SVS_LOG_LEVEL_ERROR,
} svs_log_level_t;

typedef void (*svs_log_fn)(
    void* userdata,
    svs_log_level_t level,
    const char* file,
    int line,
    const char* fmt,
    va_list args);

void svs_set_log_callback(svs_log_fn fn, void* userdata);
```

**SVS side:** implement the API and route internal log calls through it.
Owner: SVS team. User confirmed 2026-09-21 that this is planned.

**CEE side (CEE-10):** register a callback that forwards to `VMSDK_LOG`
mapping SVS's level enum to WARNING/NOTICE/DEBUG. ~15 LoC. Owner: CEE.

**Parallel work:** SVS designs and implements against the header
contract; CEE prototypes the adapter behind a small internal wrapper.
Wired at next pin bump. Until this lands, SVS-internal errors surface
only via `svs_error_h.message` in returned statuses -- no equivalent of
HNSW's WARNING logs (`vector_hnsw.cc:249-252`, `hnswalg.h:938-941`).
**Impact:** operator troubleshooting parity with HNSW.

### 9. SVS cancellation callback -- HIGH priority if needed (added 2026-09-21) -- FILED as SVS [#400](https://github.com/intel/ScalableVectorSearch/issues/400) (no response)

**Contract (proposed, additive to `search_params`):**

```c
struct svs_search_params {
    // ... existing fields ...
    bool (*is_cancelled_fn)(void* userdata);
    void* cancel_userdata;
};
```

Called opportunistically during traversal; if returns true, the search
returns partial results plus an `SVS_ERROR_CANCELLED` code.

**Precondition:** verify during CEE-3b Commit 5 whether the pin's
current `search_params` already has this shape. If yes, this parallel-work
item is a no-op (already delivered by SVS). If no, this item is filed.

**SVS side (if needed):** add the callback field to the versioned
`search_params` struct (leading `version + struct_size` already present
for exactly this pattern); thread through `filtered_topk_search` and
`greedy_search` polling sites. Owner: SVS team.

**CEE side (CEE-9, if needed):** wire `cancel::Token` polling through the
callback (~15 LoC), analog of `CancelCondition` at
`vector_hnsw.cc:322-329`. Return `absl::CancelledError(query::kTimeoutMsg)`
on token fire, mirror `:353-355`. Owner: CEE.

**Parallel work:** SVS extends the struct; CEE consumes at next pin
bump. Until this lands, SVS cancellation is coarse-grained (fires only
between C API calls); long-running searches on large indexes may miss
the client-side timeout. **Impact:** timeout parity with HNSW for
long-running queries on large indexes.

### Priority summary

| Priority | Contract | Unlock | Upstream status (2026-10-15) |
|---|---|---|---|
| HIGH | Stream save/load (#1) | Eliminate temp-file RDB round-trip | **Done** -- SVS #401 / #402; adopted in fork #12. Follow-up SVS [#417](https://github.com/intel/ScalableVectorSearch/pull/417) (graph allocator on stream assemble) open, approved |
| HIGH | SVS cancellation callback (#9) | Query-timeout parity with HNSW | Filed as SVS #400; no response |
| HIGH (new) | Versioned stream-format compatibility (B3) | RDB loads across SVS patch versions; mixed-version replicas | Filed as SVS [#426](https://github.com/intel/ScalableVectorSearch/issues/426) |
| MEDIUM | Fine-grained concurrent index (#5b) | Reader/writer concurrency inside SVS | C API sync kind merged (SVS #406, in pin); real FINE_GRAIN is SVS #418 (open) + #424 |
| MEDIUM (new) | Stream load accepting `svs_dynamic_index_params_t` (S7) | FINE_GRAIN for RDB-restored indexes | Filed as SVS [#427](https://github.com/intel/ScalableVectorSearch/issues/427) |
| MEDIUM | BFLOAT16 registration (#2) | Enable CEE-6 | Filed as SVS #398; no response |
| MEDIUM | Filter contract (#4, now SVS #415) | Stable filtered search with `filter_rate() <= 0` | Docs-only ask; waiting on SVS |
| MEDIUM | Traversal-time filtering | Selective filters (RFC reviewer concern) | Filed as SVS [#420](https://github.com/intel/ScalableVectorSearch/issues/420); draft PR [#422](https://github.com/intel/ScalableVectorSearch/pull/422) |
| MEDIUM | Save without forced consolidate/compact (S1) | Avoid peak memory and live-index rewrite on save | Filed as SVS [#421](https://github.com/intel/ScalableVectorSearch/issues/421); peak-memory comment added 10-15 |
| MEDIUM | Radius search in the C API | Native `VECTOR_RANGE` (upstream #985) | Filed as SVS [#425](https://github.com/intel/ScalableVectorSearch/issues/425) |
| MEDIUM | SVS logging callback (#8) | Operator troubleshooting parity | **Merged** (SVS #408); bump pin; fork PR #17 |
| LOW | OMP threadpool guard | Drop `svs_omp_shim.h` | Filed as SVS [#399](https://github.com/intel/ScalableVectorSearch/issues/399); fix in PR [#412](https://github.com/intel/ScalableVectorSearch/pull/412) (approved) |
| LOW (v1) / HIGH (v2) | `svs_index_convert` / `_dynamic` (#5) | SQ8 build-then-convert (fork #13); LeanVec deferred compression | **Merged** (SVS #392); in pin |
| WITHDRAWN | #3 filter-aware `greedy_search` | Superseded by SVS #420 (traversal-time filtering, filed 10-14) | -- |
| WITHDRAWN | #6 AVX512-FP16 kernels | Recommendation withdrawn per SVS SME ([PR #365](https://github.com/intel/ScalableVectorSearch/pull/365) is an experiment, will not merge) | -- |
| WITHDRAWN | #7 huge-page hint | Recommendation withdrawn per SVS SME (not useful for live datasets; D10's three-tier fallback already covers production configurations) | -- |

---|---|---|---|
| HIGH | Stream save/load (#1) | Eliminate temp-file RDB round-trip | SVS team committed; in progress |
| HIGH (confirmed needed) | SVS cancellation callback (#9) | Query-timeout parity with HNSW | Commit 5 verified pin lacks callback; upstream ask drafted |
| MEDIUM | Fine-grained concurrent index C API exposure (#5b) | Reader/writer concurrency inside SVS | [PR #369](https://github.com/intel/ScalableVectorSearch/pull/369) implements the C++ index; C API exposure is a follow-on ask |
| MEDIUM | BFLOAT16 registration (#2) | Enable CEE-6 | No PR in flight |
| MEDIUM | Partial-result filtered search (#4) | Robust hybrid queries | No PR in flight |
| MEDIUM | SVS logging callback (#8) | Operator troubleshooting parity | Committed by SVS team; not yet in main |
| LOW (v1) / HIGH (v2) | `svs_index_convert` / `_dynamic` (#5) | Unblock LeanVec deferred compression | [PR #392](https://github.com/intel/ScalableVectorSearch/pull/392) in flight (static form implemented, dynamic form stub) |
| WITHDRAWN | #3 filter-aware `greedy_search` | Recommendation withdrawn per SVS SME (would slow non-filtered path; `planner.cc` FLAT fallback covers selective predicates) | -- |
| WITHDRAWN | #6 AVX512-FP16 kernels | Recommendation withdrawn per SVS SME ([PR #365](https://github.com/intel/ScalableVectorSearch/pull/365) is an experiment, will not merge) | -- |
| WITHDRAWN | #7 huge-page hint | Recommendation withdrawn per SVS SME (not useful for live datasets; D10's three-tier fallback already covers production configurations) | -- |

---

## Phase 0: Consolidate C++ Feature Branches -> intel-svs-vamana (Frozen) -- DONE

Frozen at commit `91c2a78` on 2026-09-10 with annotated tag
`v1-cpp-baseline`. This phase is complete; the sections below record what
actually landed vs. what was deferred.

### Merged into intel-svs-vamana

- SQ8 scalar quantization (PR [#3](https://github.com/eshenayo/valkey-search/pull/3))
- HNSW memory parity (PR [#2](https://github.com/eshenayo/valkey-search/pull/2))
- Epsilon fix / distance_match_epsilon_per_dim configurable (PR [#4](https://github.com/eshenayo/valkey-search/pull/4))
- Memory reporting (PR [#6](https://github.com/eshenayo/valkey-search/pull/6))
- RDB persistence (PR [#7](https://github.com/eshenayo/valkey-search/pull/7))
- v1 scope annotations (commit `91c2a78`) -- top-of-file scope notes in
  `vector_svs.h`, `vector_svs.cc`, and `docs/commands/ft.create.md`
  identifying LVQ/LeanVec code paths as v2 (proprietary)

### Deferred to v2 -- not merged into intel-svs-vamana

The unified nightly plan ([SVS-1]) that would have carried [#315](https://github.com/intel/ScalableVectorSearch/pull/315)/[#326](https://github.com/intel/ScalableVectorSearch/pull/326)/[#345](https://github.com/intel/ScalableVectorSearch/pull/345)
into one tarball was cancelled. Two feature branches are archived on
`eshenayo/valkey-search` origin:

- `archive/svs-deferred-compression-cpp-api-unmerged` -- one commit
  (`4c85ecc`) that replaces the kStaging state machine with the SVS
  runtime's `deferred_compression_threshold`. Pinned to the
  `2026-06-23-1416` nightly which exposes the required API. Blocked on
  upstream Intel SVS PR [#326](https://github.com/intel/ScalableVectorSearch/pull/326).
- `archive/svs-leanvec-ood-cpp-api-unmerged` -- 48 commits, needs
  re-implementation against post-baseline state. Adds `LEANVEC_OOD` /
  `LEANVEC_OOD_QUERY_COUNT` FT.CREATE parameters.

Both are LVQ/LeanVec-only (proprietary) and outside the narrowed v1 scope.

### Freeze tag

Actual commands used (differ from earlier plan text):

  git tag -a v1-cpp-baseline 91c2a78 -m "v1-cpp-baseline: SVS/Vamana PoC C++ integration freeze ..."
  git push origin v1-cpp-baseline

Tag name is `v1-cpp-baseline` (not `intel-svs-vamana-v1-cpp-baseline`).

The `intel-svs-vamana` branch remains at `91c2a78` and receives no further
commits.

---

## Phase 1: Create intel-svs-vamana-submodule (branched from upstream/main)

**Revised strategy.** `intel-svs-vamana` is 48 commits behind
`upstream/main` with 7 file conflicts, including a modify/delete on the
memory allocation machinery ([#1360](https://github.com/valkey-io/valkey-search/pull/1360)) that the SVS memory reporting
integration depends on. A blanket rebase would produce a merge commit
that hides the impact of each upstream change; a fresh branch from
upstream/main plus per-commit reapplication of the SVS integration keeps
each surface reviewable in isolation.

  git fetch upstream
  git checkout -b intel-svs-vamana-submodule upstream/main

The `v1-cpp-baseline` tag is used only as a **behavior parity reference**
-- when a Phase 3 change lands, `git show v1-cpp-baseline:<file>` provides
the baseline behavior to test against, without polluting the branch
history.

### SVS integration re-application order

The SVS integration is re-expressed on top of upstream/main one surface at
a time. Suggested order (each is a separate commit with CI checks +
integration tests run between):

1. **Base wiring**: proto schema, `vector_svs.{h,cc}` skeleton, FT.CREATE
   parser hooks -- copy from `v1-cpp-baseline`, adapt to any upstream
   VectorBase interface changes.
2. **Memory allocation rewire ([CEE-1a])**: adapt `Report{Alloc,Free}MemorySize`
   call sites to the post-[#1360](https://github.com/valkey-io/valkey-search/pull/1360) API. This is where the largest upstream
   divergence lives.
3. **VectorRegistry lifecycle ([CEE-1b])**: verify `LoadTrackedKeys` +
   `Track` call sites are still valid after [#1325](https://github.com/valkey-io/valkey-search/pull/1325); update SVS side if
   any signature moved.
4. **RDB persistence**: re-apply from `v1-cpp-baseline`, factoring in
   any changes to the fork drain ([#1292](https://github.com/valkey-io/valkey-search/pull/1292)) and version script ([#1374](https://github.com/valkey-io/valkey-search/pull/1374)).
5. **Memory reporting**: re-apply from `v1-cpp-baseline`, now against
   the post-[#1360](https://github.com/valkey-io/valkey-search/pull/1360) memory allocation surface.
6. **Everything else** (Phases 2-5 as originally drafted).

The C API migration (Phase 3) happens after all of the above so it works
against a stable, current-upstream valkey-search rather than a moving
target.

---

## Phase 2: Submodule Setup -- DONE (2026-09-15)

Landed as four commits on `intel-svs-vamana-submodule`; see the
2026-09-15 revision-history entry for context and dropped items.

### What shipped

- **`.gitmodules`** registers `third_party/svs` pinned at
  `5717f6855a73a9ab7524748e2a10a57ed865737d`. No `branch = main` line;
  the gitlink SHA is the sole source of truth.

- **`third_party/CMakeLists.txt`** does
  `add_subdirectory(svs ${CMAKE_CURRENT_BINARY_DIR}/svs-build)` under an
  `if(UNIX AND NOT APPLE AND CMAKE_SYSTEM_PROCESSOR MATCHES ...)` gate.
  No `third_party/svslib/` intermediary; no `svs_valkey` INTERFACE
  alias. Phase 3 consumers link `svs::svs` directly.

- **`build.sh`** auto-inits the submodule when
  `third_party/svs/CMakeLists.txt` is missing (fresh clones without
  `--recursive`). No `--svs` flag; no `ENABLE_SVS` CMake option.

- **`.github/workflows/*.yml`** (six workflows: unittests / unittests-asan
  / unittests-tsan / integration_tests / integration_tests-asan / macos)
  add `submodules: recursive` to `actions/checkout@v3`. This is the
  primary source of submodule population in CI; `build.sh`'s auto-init
  is the fallback for local fresh clones.

### What did NOT ship (dropped during implementation review)

- Dedicated CI pin-check workflow with symbol / ABI struct probes.
  Superseded by Phase 3's natural compile-time validation once
  `vector_svs.cc` `#include`s `<svs/c/svs_c.h>`.
- `third_party/svslib/` wrapper directory and `svs_valkey` INTERFACE
  alias. YAGNI.
- `--svs` build.sh flag and `ENABLE_SVS` CMake option. Not required by
  the RFC.
- `VMSDK_ENABLE_MEMORY_ALLOCATION_OVERRIDES` per-target compile
  definition. Not needed for SVS.
- `NOT SAN_BUILD` gate on the SVS `add_subdirectory`. Moot in CEE-2
  (no consumer); Phase 3 revisits.
- `vmsdk/versionscript_svs.lds`. Already absent; upstream
  `versionscript.lds` handles the libstdc++ template locals.

### Verification (all green)

- `./build.sh` builds `libsearch.so` unchanged in NEEDED set; no
  `libsvs*` or `libgomp*` entries.
- `check_module_allocators: OK` (post-build gate on `libsearch.so`).
- Docker CI flow reproduced locally against the presubmit image; 258
  compile steps green, allocator gate green. See
  the `ci-docker-local` skill in [valkey-search-claude](https://github.com/intel-sandbox/valkey-search-claude) (Intel-internal) for the proxy / UID workarounds
  used.
- `git submodule status` after `git clone` without `--recursive` +
  `./build.sh` shows the submodule auto-initialized to the pin.

---

## Phase 3: Full C API Migration (vector_svs.h / vector_svs.cc)

The VectorSVS<T> public interface (inheriting VectorBase) is UNCHANGED.
Only the internal SVS call sites switch from C++ virtual dispatch to C API.

### C++ to C API function mapping

| C++ (svs::runtime::v0)                        | C API equivalent                               | PR(s)       | Status         |
|-----------------------------------------------|------------------------------------------------|-------------|----------------|
| DynamicVamanaIndex::build(&ptr, ...)           | svs_index_build_dynamic(...)                   | [#363](https://github.com/intel/ScalableVectorSearch/pull/363)        | Verify sig     |
| DynamicVamanaIndexLeanVec::build(...) (LVQ)    | svs_index_build_dynamic() + compression params | [#326](https://github.com/intel/ScalableVectorSearch/pull/326) + [#363](https://github.com/intel/ScalableVectorSearch/pull/363) | LVQ proprietary; gate with #ifdef SVS_ENABLE_LVQ |
| build() with deferred compression params       | svs_index_build_dynamic() + initial_storage_kind / threshold | [#326](https://github.com/intel/ScalableVectorSearch/pull/326) + [#363](https://github.com/intel/ScalableVectorSearch/pull/363) | Verify C API exposes deferred compression params |
| clone-with-recompression (LeanVec transition step 4) | svs_index_clone_dynamic(...) *proposed name*   | none yet    | **GAP at pin `5717f68`**: no clone entry point on the C API surface. Blocks the LeanVec deferred-compression transition (RFC "Transition Mechanics" step 4). Phase 3 must (a) escalate to the SVS team for an upstream `svs_index_clone_dynamic` (or equivalent), or (b) rebuild-from-scratch as a fallback (higher latency, may violate the ~10ms lock-hold bound), or (c) defer LeanVec entirely to v2. Baseline / FP16 / SQ8 do not depend on this. |
| DynamicVamanaIndex::load(&ptr, istream, ...)   | svs_index_load_dynamic(h, path, ...)           | [#363](https://github.com/intel/ScalableVectorSearch/pull/363)        | Stream gap -- see Phase 4 RDB strategy |
| DynamicVamanaIndex::destroy(ptr)               | svs_index_free(h)                              | [#363](https://github.com/intel/ScalableVectorSearch/pull/363)        | Confirmed      |
| svs_index_->add(n, labels, data)               | svs_index_dynamic_add_points(h, n, labels, data, &added, err) | [#363](https://github.com/intel/ScalableVectorSearch/pull/363) | Confirmed; note added-count out-param |
| svs_index_->remove(n, labels)                  | svs_index_dynamic_delete_points(h, n, labels, &deleted, err)  | [#363](https://github.com/intel/ScalableVectorSearch/pull/363) | Confirmed      |
| svs_index_->search(1, query, k, ...)           | svs_index_search_topk(h, k, query, &results, filter, err)     | [#352](https://github.com/intel/ScalableVectorSearch/pull/352) + [#363](https://github.com/intel/ScalableVectorSearch/pull/363) | Confirmed; result layout -> svs_search_results_t. Filter semantics differ from HNSW -- see Filter integration contract below. |
| svs_index_->save(ostream)                      | svs_index_save(h, path)                        | [#363](https://github.com/intel/ScalableVectorSearch/pull/363)        | Stream gap -- see Phase 4 |
| svs_index_->get_distance(id, query, &dist)     | svs_index_get_distance(h, id, query, &dist, err) | [#363](https://github.com/intel/ScalableVectorSearch/pull/363) + [#315](https://github.com/intel/ScalableVectorSearch/pull/315) | Confirmed in C_API_Design.md Introspection |
| svs_index_->reconstruct_at(n, ids, out)        | svs_index_reconstruct(h, n, ids, out, err)     | [#363](https://github.com/intel/ScalableVectorSearch/pull/363) + [#315](https://github.com/intel/ScalableVectorSearch/pull/315) | Confirmed at pin `5717f68`. Note the C API dropped the `_at` suffix relative to the C++ name. |
| svs_index_->get_memory_usage()                 | svs_index_get_memory_usage(h)                  | [#354](https://github.com/intel/ScalableVectorSearch/pull/354) + [#345](https://github.com/intel/ScalableVectorSearch/pull/345) | Confirmed      |
| svs_index_->get_current_storage_kind()         | svs_storage_get_kind(storage, &out_kind, err)  | [#363](https://github.com/intel/ScalableVectorSearch/pull/363)        | Confirmed in svs_c.h patch |
| IDFilter virtual dispatch                      | svs_id_filter_t C struct + is_member fn pointer | [#352](https://github.com/intel/ScalableVectorSearch/pull/352) + [#363](https://github.com/intel/ScalableVectorSearch/pull/363) | Confirmed; SVSIDFilterAdapter class removed |
| omp_set_num_threads()                          | Removed; replaced by threadpool C struct with `size()=>1` and sequential `parallel_for` on the calling reader thread (D2 -- per RFC "Thread Ownership"). NOT "submits N items via reader pool and blocks" as an earlier revision proposed. | [#305](https://github.com/intel/ScalableVectorSearch/pull/305) + [#363](https://github.com/intel/ScalableVectorSearch/pull/363) | All OMP usage removed |

### Filter integration contract (svs_id_filter_t)

Filter semantics diverge from HNSW in a load-bearing way. Both codebases
were re-verified after PR [#363](https://github.com/intel/ScalableVectorSearch/pull/363)'s C API refactor merged to SVS `main`:

- HNSW: `valkey-io/valkey-search@6a5644a`
- SVS: `intel/ScalableVectorSearch` `main` at `c57d2ad` (PR [#363](https://github.com/intel/ScalableVectorSearch/pull/363) merge is
  `21d4dbd5`, 2026-08-18). [#363](https://github.com/intel/ScalableVectorSearch/pull/363) refactored header paths and added
  `svs_search_results_t`; the filter *algorithm* is byte-for-byte
  identical to the pre-[#363](https://github.com/intel/ScalableVectorSearch/pull/363) dev-branch state.

Neither backend implements true edge-gated inline filtering.

- **HNSW** consults the predicate per visited node
  (`third_party/hnswlib/hnswalg.h:550-578` in valkey-search). The filter
  gates admission to the result heap (`top_candidates`), not the
  expansion frontier (`candidate_set`). Because the result heap counts
  only filter-passing entries against `ef`, selective predicates naturally
  extend traversal length until `k` matches are found.
- **SVS** consults the predicate post-traversal per batch. The
  `filtered_topk_search` entry point lives at
  `bindings/c/src/filtered_search.hpp:155-237`; the batch-iterate loop is
  at `:200-223`. `greedy_search` receives no predicate
  (`include/svs/index/vamana/greedy_search.h:188-201`); the batch iterator
  returns a fixed-size unfiltered batch, the filter is applied to that
  batch, and the iterator is advanced until `k` filter-passing candidates
  are collected. If observed hit rate falls below the `filter_rate` hint,
  SVS returns an empty result set at two distinct sites: pre-search when
  the initial sampled batch fails the hint (`filtered_search.hpp:185-190`),
  and per-batch during the loop when `hit_rate_sufficient` returns false
  (`:218-222`). The empty-result contract is documented at
  `bindings/c/include/svs/c/svs_c.h:762-772`.

Population of `svs_id_filter_interface_ops` in `VectorSVS<T>::Search()`
(vtable struct declaration at `bindings/c/include/svs/c/svs_c.h:208-213`,
typedef at `:432-434`):

- `is_member(self, id)`: resolve internal `id` -> Valkey key and dispatch
  through `PrefilterEvaluator::Evaluate`, mirroring `InlineVectorFilter`
  in `search.cc`.
- `filter_rate(self)`: return the expected selectivity as a fraction in
  `[0.0, 1.0]`. The SVS adapter validates this range and throws
  `invalid_argument` on out-of-range at
  `bindings/c/src/types_support.hpp:85-92`, so returning `NaN`, negative
  values, or values > 1.0 is a build-fail, not a soft-fail.
    - Compute `static_cast<float>(qualified_entries) / vector_index->GetTrackedKeyCount()`.
    - Guard the zero-tracked-key case: short-circuit before entering the
      vector index, or return `1.0` if unavoidable.
    - Clamp to `[0.0, 1.0]` -- the qualified-entries estimator can
      overshoot the tracked count on unioned predicates.
- `qualified_entries` reuses the estimate `EvaluateFilterAsPrimary`
  already computes in `search.cc`; the same value drives the pre-filter
  FLAT fallback threshold at `planner.cc:21-46` (`0.001 * N`), so both
  HNSW and SVS take the exact-scan path for identically-selective
  predicates.

Empty-result mitigation until the SVS upstream ask below lands: callers
of `svs_index_search_topk` should treat `results.n_results == 0 &&
expected > 0` as a `filter_rate` misprediction, log the observed / hinted
rate at debug, and consider re-running against the FLAT fallback path
when the caller requires guaranteed partial results. Note that PR [#363](https://github.com/intel/ScalableVectorSearch/pull/363)'s
new `svs_search_results_t` struct (`svs_c.h:290-303`) is caller-preallocatable,
so a retry does not require a fresh handle allocation.

Upstream asks to SVS (RFC's Known Gaps table, re-verified 2026-09-16):

1. **WITHDRAWN 2026-09-16.** The RFC originally proposed "plumb the
   predicate through `greedy_search` so filter-passing candidates drive
   the search-buffer's full-condition" as an SVS-side improvement to
   close the HNSW parity gap on selective predicates. Intel SVS SME
   feedback: implementing this would slow `greedy_search` for the
   non-filtered case; not a valkey-search requirement; the
   `planner.cc:21-46` FLAT fallback at the `0.001 * N` threshold
   already handles very-selective predicates identically for HNSW and
   SVS via exact brute-force scan (`vector_base.cc:510-532`).
   Recommendation withdrawn -- valkey-search accepts SVS's existing
   batch-post-filter behavior.
2. Replace the empty-result early-exit in `filtered_search.hpp` with a
   partial-result return. Independent semantic fix; worth landing on
   its own merits. Both empty-result sites (`:185-190` pre-search and
   `:218-222` per-batch) need updating. Not a Phase 3 blocker;
   valkey-search's mitigation is documented in the "Filter integration
   contract" section above (log the observed/hinted rate at debug,
   consider FLAT-fallback retry when guaranteed partial results are
   required).

Edge-gated inline filtering (FilteredDiskANN-style) is deferred and not
on the migration critical path -- neither backend implements it today
and correct handling typically requires filter-aware graph construction.

### vector_svs.h shape (written fresh, not adapted from v1-cpp-baseline)

Since we are writing `vector_svs.{cc,h}` from scratch on this branch
(v1-cpp-baseline is a behavior-parity reference, not a merge base), the
correct framing is what the new files *contain*, not what they *remove*.

Contents (per D-decisions):

- `#include <svs/c/svs_c.h>`; no C++ runtime headers.
- `template <typename T> class VectorSVS : public VectorType<T>`, mirroring
  `VectorHNSW<T>` at `src/indexes/vector_hnsw.h:58-179`. `T` = `float` or
  `Fp16` (D11). Explicit instantiations at end of `.cc` for both; no
  `BFloat16` instantiation (rejected at parse).
- `svs_index_h svs_index_` opaque handle (guarded by `resize_mutex_`
  inherited from VectorBase).
- `absl::flat_hash_map<uint64_t, std::shared_ptr<const VectorRecord>> label_to_record_`
  (D4; guarded by `resize_mutex_`; consulted by `GetVectorLockFree` /
  `GetVector`; written by `LoadTrackedKeys` through `GetVectorLockFree`).
- Threadpool state: static-storage `svs_threadpool_interface_ops`
  populated once at first index creation; `size()=>1`, sequential
  `parallel_for` (D2). No per-instance ownership needed.
- Allocator state: static-storage `svs_allocator_interface_ops` vtable
  and the `is_vm_external_available` capability flag; both initialized
  once at module load. Per-instance mmap-region tracking lives inside
  the vtable's `self` if we need `deallocate` to look up sizes.
- Public API mirrors `VectorHNSW<T>`: `Create`, `LoadFromRDB`,
  `~VectorSVS()`, `GetCapacity`, `Search` (default args exactly matching
  the base signature), etc.
- Overrides: `AddRecordImpl` / `RemoveRecordImpl` / `ModifyRecordImpl` /
  `ToProtoImpl` / `RespondWithInfoImpl` / `SaveIndexImpl` / `LoadIndexImpl`
  (per current VectorBase interface -- see the exploration report), plus
  `ComputeDistance` / `GetVector` / `GetVectorLockFree` / `GetAlgoIdLockFree` /
  `GetMaxLoadedLabel` / `GetLabelCount`.
- **Not present:** `SVSIndexState`, `kStaging`, `pending_buffer_`,
  `FlushBuffer()`, `TrainAndBuildLeanVecIndex()`, `EnsureSVSIndex()`,
  `leanvec_training_data_`, `SVSIDFilterAdapter`, `GlibcStreamBuf`,
  `RDBIstreamBuf`, `PreSerializeForRDB()`, `ClearPreSerializedData()`,
  `sigsetjmp/siglongjmp` handlers. Deferred compression in the C API
  ([#326](https://github.com/intel/ScalableVectorSearch/pull/326)) makes `kStaging`+`pending_buffer_` unnecessary for FP32/FP16/SQ8.
  The C API's error-return contract makes `sigsetjmp` unnecessary. See
  D5, D6, D7 for details.

### vector_svs.cc method shape

- **Create()** -- allocates the builder, calls
  `svs_index_builder_set_threadpool_custom(builder, &threadpool_iface, err)`,
  runtime-checks `ValkeyModule_IncrExternalMemory != nullptr` and either
  installs the custom huge-page allocator via
  `svs_index_builder_set_allocator_custom(...)` (D10) or falls back to
  `svs_index_builder_set_allocator(builder, SVS_ALLOCATOR_KIND_SIMPLE, err)`,
  then `svs_index_build_dynamic(...)`. Uses
  `vmsdk::DestructByMainThread<VectorSVS<T>>{}` deleter (D4).
- **~VectorSVS()** -- `svs_index_free(h)`. That's it. `VectorRegistry`
  cleanup happens in `~VectorBase()` on the main thread (D4).
- **AddRecordImpl(id, sp)** -- move `sp` into `label_to_record_[id]`
  under `resize_mutex_` reader lock, convert vector to FP32 if `T=Fp16`
  (`simsimd_f16_to_f32`; D11), call
  `svs_index_dynamic_add_points(h, 1, &id, fp32_ptr, &added, err)`.
- **RemoveRecordImpl(id)** -- `svs_index_dynamic_delete_points`; erase
  from `label_to_record_`.
- **ModifyRecordImpl(id, sp)** -- remove + add (matches HNSW's
  `addPoint(..., replace_deleted=false)` semantics).
- **Search(query, k, cancel, filter, ef, partial)** -- validate size;
  normalize per COSINE (`NormalizeVector<T>`); convert to FP32 if
  `T=Fp16`; populate `svs_id_filter_interface_ops` inline (D7) when
  filter != nullptr with `is_member` and `filter_rate` from
  `EvaluateFilterAsPrimary`; call
  `svs_index_search_topk(h, k, fp32_query, &results, &filter_iface, err)`;
  build the `Neighbor` heap; return via `CreateReply`.
- **ComputeDistance(query, record, magnitude)** -- reuse
  `space_->get_dist_func()(query.data(), record->GetRawVector(),
  space_->get_dist_func_param(), magnitude)` from
  `VectorType<T>::Init(distance_metric)` (D8). No C API call.
- **GetVectorLockFree(id)** / **GetVector(id)** -- return reference into
  `label_to_record_`.
- **GetAlgoIdLockFree(id)** / **GetMaxLoadedLabel()** / **GetLabelCount()**
  -- consult `label_to_record_`.
- **SaveIndexImpl(chunked_out)** -- write kSVSRDBVersion=1 (D5) and
  build_config header via `SaveObject`; `mkstemp` a temp dir, call
  `svs_index_save(h, tmp_path)`, stream file bytes into
  `chunked_out.SaveChunk(...)`, `unlink` (D6).
- **LoadIndexImpl(iter)** -- reverse: parse header, drain
  `RDBChunkInputStream::LoadChunk()` into a temp file, call
  `svs_index_load_dynamic(h, tmp_path, ...)`, `unlink` (D6). Runs
  **after** `LoadTrackedKeys` per existing `IndexSchema::LoadFromRDB`
  ordering.
- **ToProtoImpl(vector_index_proto)** -- populate
  `SVSVamanaAlgorithm` from build_config; mirror of
  `VectorHNSW<T>::ToProtoImpl` at `vector_hnsw.cc:364-375`.
- **RespondWithInfoImpl(ctx)** -- emit FT.INFO fields per RFC
  "FT.INFO Response"; include `memory_bytes` from
  `svs_index_get_memory_usage(h)` (D3 -- attribution figure only).

---

## Phase 4: RDB Issue Resolution -- FOLDED INTO CEE-3b

**Status (2026-09-16):** Phase 4 as originally scoped is folded into CEE-3b.
Since we write `vector_svs.{cc,h}` from scratch on this branch, the
workarounds Issue 5.2 and Issue 5.4 addressed are never introduced. Only
Issue 5.3 (recall regression) survives as a verification concern, tracked
in CEE-3b Commit 6 milestone (D9 KPI).

### Issue 5.2 -- Foreground SAVE crash (RESOLVED by architecture)

Original root cause: `DynamicVamanaIndex::save()` declared noexcept but
threw C++ exceptions; under RTLD_DEEPBIND this caused
`std::terminate()` -> SIGABRT. The old branch's mitigation was a
`sigsetjmp/siglongjmp` workaround that skipped graph persistence.

Resolution: `svs_index_save()` (C API) returns an error code and cannot
throw. The SIGABRT crash path is architecturally eliminated. Since CEE-3b
writes `vector_svs.{cc,h}` from scratch, the `sigsetjmp/siglongjmp`
workaround, `PreSerializeForRDB()`, `ClearPreSerializedData()`, the
schema_manager pre-fork helpers, and the `AtForkPrepare()` /
`AfterForkParent()` `ENABLE_SVS` blocks are **never introduced**. No file
deletions needed on this branch -- they don't exist here.

### Issue 5.3 -- Recall degradation after save/load (2/10 top-10 recall)

Diagnosis: the integration/svs/svs/test_06_save_load.cc standalone test
using std::ofstream directly (no stream adapter) also shows 2/10 recall.
This indicates an SVS runtime bug, not a valkey-search stream adapter issue.

Resolution (D9): CEE-3b Commit 6 replaces the C++ save/load path entirely
with `svs_index_save(h, path)` / `svs_index_load_dynamic(h, path, ...)`.
Expected outcome: the C API routes through SVS's own file-based
persistence, which the SVS team's tests exercise; the regression should
disappear as a side effect. KPI enforced in Commit 6 milestone check:

| Compression | Post-restart avg-recall (100 held-out queries) |
|---|---|
| FP32 (NONE) | >= 10/10 top-10 |
| FP16 | >= 9/10 top-10 |
| SQ8 | >= 8/10 top-10 |

Contingency if FP32 fails: rerun the SVS-standalone reproducer at pin
`5717f68` to confirm SVS-side, escalate upstream against
`intel/ScalableVectorSearch`, SKIP-marker the failing branch of the
test, and continue with CEE-3b Commit 7. Not a phase blocker.

RDB strategy if C API is file-path only:

  SaveIndexImpl:
    tmp = mkstemp(...)
    svs_index_save(h, tmp_path)
    read tmp_path -> RDBChunkOutputStream
    unlink(tmp_path)

  LoadFromRDB:
    RDBChunkInputStream -> drain to tmp_path
    svs_index_load_dynamic(h, tmp_path, ...)
    unlink(tmp_path)

### Issue 5.3a -- Load ordering vs. VectorRegistry re-registration

After PR [#1316](https://github.com/valkey-io/valkey-search/pull/1316) landed in valkey-io/main (VectorRegistry), the RDB load
flow re-populates canonical raw-vector bytes from the live keyspace.
`VectorBase::LoadTrackedKeys` at `src/indexes/vector_base.cc:436-472`
runs before per-key index references are restored and, for each persisted
`(internal_id, key)` pair, re-opens the current key with the module data
type, validates the vector payload against the attribute schema, and
calls `VectorRegistry::Instance().Track` (`vector_base.cc:449-464`).
Missing or altered payloads short-circuit the load with a
`DataLossError` (`vector_base.cc:460-462`), giving deterministic failure
rather than silent divergence between the SVS graph and the live
keyspace.

Migration implication: the SVS graph deserialization
(`svs_index_load_dynamic()` in the LoadFromRDB pseudo-code above) must
run **after** `LoadTrackedKeys` completes, not before. This matches the
existing HNSW ordering; the migration must preserve it.

The consequence for `RAW_VECTOR_STORAGE=DROP`: raw bytes are available
after restart for every live source key, via `VectorRegistry` re-registration,
without SVS needing to persist them in-index. The "post-restart bytes
unavailable" framing that appeared in an earlier draft of the RFC (and
would have justified `KEEP` for RDB round-trip precision) was incorrect
and has been struck. `KEEP`'s residual value is scenarios where the
source key is deleted before the SVS entry is evicted, plus future
in-index reconstruction APIs.

### Issue 5.4 -- LeanVec staging state not persisted (RESOLVED by architecture)

Original root cause: when `index_state_ == kStaging`, `svs_index_` was
null and `SaveIndexImpl` wrote `has_graph_data=0`; the `pending_buffer_`
was silently lost.

Resolution: CEE-3b writes `vector_svs.{cc,h}` from scratch and does not
introduce `kStaging`, `pending_buffer_`, or `FlushBuffer` (D5, D6). The
C API's deferred-compression support ([#326](https://github.com/intel/ScalableVectorSearch/pull/326))
makes those state machines unnecessary for FP32/FP16/SQ8 (deferred
compression applies only to LeanVec, which is v2 proprietary and out of
scope). `svs_index_` is always non-null after `Create()`;
`svs_index_save()` serializes the full graph; `svs_index_load_dynamic()`
restores it.

`kSVSRDBVersion` starts at 1 on this branch (D5). No "bump 3 -> 4"
migration path exists here because `v1-cpp-baseline` is a behavior
reference, not a merge base -- no v3 RDBs will ever be read by
`intel-svs-vamana-submodule`.

---

## Phase 5: Integration Test Harness Fix

Problem:

  integration/svs/hnsw/third_party/hnswlib/hnswalg.h (1,412 lines) is
  pristine upstream hnswlib v0.8.0.

  third_party/hnswlib/hnswalg.h (1,776 lines) is the valkey-search fork
  with Abseil + protobuf + vmsdk extensions. This fork is actively modified
  (e.g. PR valkey-io/valkey-search[#1232](https://github.com/valkey-io/valkey-search/pull/1232) "Changing HNSWLib to store raw
  vectors"). The test harness must use the fork so behavioral contracts
  reflect what VectorHNSW actually does in libsearch.so.

Step 5a -- Replace vendored copy with relative symlink:

  rm -rf integration/svs/hnsw/third_party/hnswlib
  ln -sr third_party/hnswlib integration/svs/hnsw/third_party/hnswlib

Step 5b -- Update integration/svs/build_test.sh:

  Add build-tree include paths for Abseil and protobuf (required by the
  fork's headers):

    -I"$REPO_ROOT/.build-release/_deps/abseil-cpp-src"
    -I"$REPO_ROOT/.build-release/_deps/protobuf-src/src"
    -DVMSDK_ENABLE_MEMORY_ALLOCATION_OVERRIDES

Files: integration/svs/hnsw/third_party/hnswlib/ (symlink),
       integration/svs/build_test.sh

---

## Verification

| Check | Command | Pass Criterion |
|-------|---------|----------------|
| SVS static link | `ci/check_svs_link.sh` (runs after every module link) | No libgomp, no exported `svs_*` symbols, C API linked |
| Unit tests | ./build.sh --run-tests=indexes_test | All SVS tests pass |
| RDB foreground SAVE | redis-cli SAVE on loaded SVS index (>=10K vectors) | No crash |
| Round-trip recall (TYPE FP32, COMPRESSION NONE) | integration/test_svs_saverestore.py --type FLOAT32 --compression NONE | Post-restart avg-recall >= 10/10 (D9) |
| Round-trip recall (TYPE FP32, COMPRESSION FP16) | integration/test_svs_saverestore.py --type FLOAT32 --compression FP16 | Post-restart avg-recall >= 9/10 (D9) |
| Round-trip recall (TYPE FP32, COMPRESSION SQ8) | integration/test_svs_saverestore.py --type FLOAT32 --compression SQ8 | Post-restart avg-recall >= 8/10 (D9) **2026-10-15:** runs once the SQ8 follow-up commit lands (fork #13). |
| Round-trip recall (TYPE FP16, COMPRESSION FP16) | integration/test_svs_saverestore.py --type FLOAT16 --compression FP16 | Post-restart avg-recall >= 9/10 (D9) |
| Deferred compression RDB (LeanVec) | Deferred to v2 (proprietary) | -- |
| Memory accounting (huge pages granted) | HSET 100K vectors; INFO memory; DROPINDEX; INFO memory | `used_memory` reflects growth + return to baseline; `used_memory_module_external` accounts graph mmap; FT.INFO `memory_bytes` roughly matches `svs_index_get_memory_usage()` (D3, D10) **2026-10-15:** per-index `memory_bytes` in FT.INFO did not land (fork #10); external-memory part covered by `test_external_memory_tracks_svs_allocations` (needs Valkey 9.2+, S11). |
| Memory accounting (pre-[#4128](https://github.com/valkey-io/valkey/pull/4128) fallback) | Same but on a Valkey server without [PR #4128](https://github.com/valkey-io/valkey/pull/4128) | `used_memory` still correct via `_KIND_SIMPLE` fallback; huge pages disabled; no VM_External counter (D10) |
| BFLOAT16 rejection | FT.CREATE ... VECTOR SVS_VAMANA TYPE BFLOAT16 ... | Rejected at parse with a message referencing ALGORITHM HNSW (D11) |
| MODULE INFO section `svs` (D12) | `redis-cli MODULE INFO search \| grep '^svs_'` after a workload | 6 counters listed (`svs_{add,modify,remove,search,create}_exceptions_count`, `svs_duplicate_label_on_load_count`); non-zero after induced errors **2026-10-15:** four of the six counters are never incremented (S3). |
| MODULE INFO latency (D12) | `redis-cli MODULE INFO search \| grep svs_vector_index_search_latency` after searches | `svs_vector_index_search_latency_usec` present with p50/p90/p99 columns populated |
| Metric slot hygiene (D12) | `grep 'svs_' src/metrics.h` after Commit 2 | Only `svs_vector_index_search_latency` + the 6 exception counters present; no legacy `svs_flush_*`, `svs_pending_buffer_vectors`, or blackout-swap slots |
| FT.INFO parity (D12) | FT.INFO on an SVS index; compare fields to FT.INFO on an HNSW index | Matches RFC "FT.INFO Response"; base fields (capacity/dimensions/distance_metric/size) inherited; algorithm-specific fields (name, tuning knobs, compression, memory_bytes) all present **2026-10-15:** `memory_bytes` absent; `capacity` reports 0 (S5); `alpha` shows the -1 sentinel. |
| Cancellation semantics (D12) | Kick off a slow FT.SEARCH on a large SVS index, cancel client-side | If SVS `search_params` exposes a cancel hook (verify Commit 5): mid-search cancel returns `absl::CancelledError`. If not: cancel returns after C API call completes; behavior documented, CEE-9 filed. **2026-10-15:** pin lacks a cancel hook; filed as SVS #400. Post-search timeout check also missing (S2). |
| Test harness | ./integration/svs/build_test.sh all | All hnsw/ and svs/ tests compile and pass **Stale (2026-10-15): C++ harness not on the submodule branch (CEE-5 closed N/A).** |
| Filter parity smoke | FT.CREATE with SVS_VAMANA + a tag attribute; insert 100K vectors labeled A/B 50/50; FT.SEARCH KNN 10 with tag filter for B; verify n_results > 0 and results all match the tag | Non-empty result with correct filter selectivity |
| filter_rate range guard | Build with an intentionally miscalibrated filter_rate (returning 1e-6 while true selectivity is 0.5); verify no crash and either partial or full result set | No crash; documented behavior (empty-result until upstream ask [#2](https://github.com/eshenayo/valkey-search/pull/2) lands) **2026-10-15:** we pass `filter_rate = 0.0`; contract documented via SVS #415. |
| Parameter validation | FT.CREATE with CONSTRUCTION_WINDOW_SIZE < GRAPH_MAX_DEGREE; FT.CREATE with ALPHA=1.2 on COSINE metric | Both rejected at parse with clear error **2026-10-15:** ALPHA rules are now metric-specific (>= 1.0 for L2, (0, 1.0] for IP/COSINE); ALPHA=1.2 on COSINE is rejected. |
| Symbol / ABI CI gate | See Phase 2 "CI validation on submodule pin bump" | Pin bump fails build if a required svs_* symbol is missing or a vtable struct's leading fields deviate from `version + struct_size` |
| MODULE UNLOAD guard | Attempt `MODULE UNLOAD search` on a running server that loaded libsearch.so | Documented as unsupported; server-restart is the sanctioned path (custom data type at rdb_serialization.cc:315) |

---

## Critical Files for Implementation

*2026-10-15: historical list from the migration. Current SVS files: `src/indexes/vector_svs.{h,cc}`, `src/indexes/svs_stream_adapter.h`, `src/indexes/svs_index.proto`, `src/indexes/svs_shim/svs_omp_shim.h`, `src/indexes/CMakeLists.txt`, `third_party/svs` (submodule), `ci/check_svs_link.sh`, `testing/vector_svs*_test.cc`, `integration/test_svs_*.py`.*

- src/indexes/vector_svs.cc         -- all SVS call sites (C++ -> C API)
- src/indexes/vector_svs.h          -- VectorSVS<T> definition, opaque handle swap
- third_party/svslib/CMakeLists.txt -- FetchContent -> submodule config
- src/indexes/CMakeLists.txt        -- link target: svs::svs_runtime -> svs_valkey
- src/schema_manager.cc/.h          -- remove pre-fork serialization helpers
- src/valkey_search.cc              -- remove fork hooks for SVS sigsetjmp
- integration/svs/build_test.sh     -- hnswlib include path update

---

## Revision History

### 2026-11-06 -- Rebase, LVQ / LeanVec progress, Valkey 9.2.0-rc1 default; [#1577](https://github.com/valkey-io/valkey-search/pull/1577) blocked on DCO

Status update covering 2026-10-23 to 2026-11-06:

- **LVQ / LeanVec split (2026-10-23).** [#61](https://github.com/eshenayo/valkey-search/pull/61) removed LVQ / LeanVec from the submodule branch (proto numbers reserved); [#18](https://github.com/eshenayo/valkey-search/pull/18) (prebuilt SVS C API) merged on the new `intel-svs-vamana-submodule-leanvec-lvq` branch.
- **Rebase (2026-10-27)** of both branches onto upstream `main` `4d50a150`, taking in [#1472](https://github.com/valkey-io/valkey-search/pull/1472), [#1490](https://github.com/valkey-io/valkey-search/pull/1490) and 7 other commits. Side effects: DCO now fails on [#1577](https://github.com/valkey-io/valkey-search/pull/1577) because the remediation commits name the old SHAs, and yairgott's approval is on the pre-rebase head. Upstream `main` has since moved 16 commits ahead.
- **[#62](https://github.com/eshenayo/valkey-search/issues/62) on `-leanvec-lvq`:** R1 ([#64](https://github.com/eshenayo/valkey-search/pull/64)), R2 ([#66](https://github.com/eshenayo/valkey-search/pull/66)), R4 ([#70](https://github.com/eshenayo/valkey-search/pull/70) on the submodule branch, [#71](https://github.com/eshenayo/valkey-search/pull/71)) and R5 ([#69](https://github.com/eshenayo/valkey-search/pull/69)) merged; R3 measurements started; R6 not started. OOD training design in discussion [#63](https://github.com/eshenayo/valkey-search/discussions/63).
- **BGSAVE copy-on-write:** [#67](https://github.com/eshenayo/valkey-search/pull/67) (ahuber21, draft) with SVS [#461](https://github.com/intel/ScalableVectorSearch/pull/461) (skip consolidate and compact on a clean graph) addresses [#59](https://github.com/eshenayo/valkey-search/issues/59).
- **Valkey version for tests.** The integration default was 9.1, which lacks the external-memory API (valkey-io/valkey#4128, first in 9.2.0-rc1). `d374b2f0` sets 9.2.0-rc1 in `scripts/common.rc` and `testing/integration/run.sh`. Measured on 9.1.2 vs 9.2.0-rc1 (50K x 128-d): SVS memory is counted in `used_memory` and enforced by `maxmemory` on both; 9.2.0-rc1 adds huge pages and moves SVS memory to `used_memory_module_external`, out of INFO SEARCH `used_memory_bytes` (new issue [#72](https://github.com/eshenayo/valkey-search/issues/72)). `78cacd6d` adds the QUICK_START caveat.
- **New issues:** [#65](https://github.com/eshenayo/valkey-search/issues/65) (huge-page allocator assumes 2 MiB pages), [#72](https://github.com/eshenayo/valkey-search/issues/72).
- **SVS:** v0.5.1 released 2026-11-02 as a small v0.5.0 patch; [#418](https://github.com/intel/ScalableVectorSearch/pull/418), [#424](https://github.com/intel/ScalableVectorSearch/pull/424) and [#444](https://github.com/intel/ScalableVectorSearch/pull/444) remain unreleased. SVS [#422](https://github.com/intel/ScalableVectorSearch/pull/422) (single-pass filtered top-k) closed without merging.
- **Tracking upstream [#1669](https://github.com/valkey-io/valkey-search/pull/1669)** (ethanglaser, opened 2026-11-06): `FT.SEARCH` reply building on the main thread limits throughput for fast indexes; its benchmark shows up to +175% QPS for LeanVec4x8 at k=100. LeanVec performance numbers should state whether it is in the build.
- **Observability audit** of SVS metrics against the published monitoring pages: wiki page [SVS-Metrics-Coverage](https://github.com/eshenayo/valkey-search/wiki/SVS-Metrics-Coverage).

### 2026-10-22 -- Remaining-issues plan executed; [#1577](https://github.com/valkey-io/valkey-search/pull/1577) ready for review

Status update. Since 2026-10-15 (one PR per issue):

- **Every 2026-10-15 finding resolved or tracked.** Fork PRs [#35](https://github.com/eshenayo/valkey-search/pull/35)-[#57](https://github.com/eshenayo/valkey-search/pull/57) and [#60](https://github.com/eshenayo/valkey-search/pull/60) merged (table in "Completed fork work"). Issues [#10](https://github.com/eshenayo/valkey-search/issues/10), [#13](https://github.com/eshenayo/valkey-search/issues/13), [#24](https://github.com/eshenayo/valkey-search/issues/24)-[#34](https://github.com/eshenayo/valkey-search/issues/34), [#48](https://github.com/eshenayo/valkey-search/issues/48) and [#49](https://github.com/eshenayo/valkey-search/issues/49) are closed.
- **SQ8 in v1 ([#46](https://github.com/eshenayo/valkey-search/pull/46)).** Reworked onto SVS [#392](https://github.com/intel/ScalableVectorSearch/pull/392) conversion instead of staging. The index converts synchronously at `TRAINING_THRESHOLD` (64 to 1,000,000), the graph is kept, and the RDB header gets `compression_pending`. [#326](https://github.com/intel/ScalableVectorSearch/pull/326) is stale.
- **[#1577](https://github.com/valkey-io/valkey-search/pull/1577) out of draft (2026-10-21).**
  - DCO remediation commits for 17 commits.
  - SVS pinned to the v0.5.0 release ([#52](https://github.com/eshenayo/valkey-search/pull/52)).
  - RFC [#1256](https://github.com/valkey-io/valkey-search/pull/1256) updated for SQ8.
  - Full integration and TSAN suites run clean (the TSAN test-token race was fixed in [#53](https://github.com/eshenayo/valkey-search/pull/53)).
- **Reviews answered.**
  - yairgott's 5 threads: [#23](https://github.com/eshenayo/valkey-search/pull/23) -> [#50](https://github.com/eshenayo/valkey-search/pull/50) (`IsVectorIndex`, at his suggestion), [#40](https://github.com/eshenayo/valkey-search/pull/40), [#44](https://github.com/eshenayo/valkey-search/pull/44), [#54](https://github.com/eshenayo/valkey-search/pull/54).
  - Copilot on [#46](https://github.com/eshenayo/valkey-search/pull/46)/#55, Izaak on [#46](https://github.com/eshenayo/valkey-search/pull/46) (minimum threshold 64, `compression_pending`).
  - 10 bot findings on [#1577](https://github.com/valkey-io/valkey-search/pull/1577): [#56](https://github.com/eshenayo/valkey-search/pull/56) and [#57](https://github.com/eshenayo/valkey-search/pull/57) fixed 7; [#58](https://github.com/eshenayo/valkey-search/issues/58) and [#59](https://github.com/eshenayo/valkey-search/issues/59) deferred.
- **[#10](https://github.com/eshenayo/valkey-search/issues/10) observability done.** Counters ([#54](https://github.com/eshenayo/valkey-search/pull/54)), memory / error codes / load NOTICE ([#55](https://github.com/eshenayo/valkey-search/pull/55)), log forwarding ([#17](https://github.com/eshenayo/valkey-search/pull/17) by yuejiaointel, after a request-changes round).
- **Mistakes caught.** The `test_info` APP-metrics baseline missed the conversion counters, because only SVS suites ran after [#54](https://github.com/eshenayo/valkey-search/pull/54) (found by Greptile, fixed in [#56](https://github.com/eshenayo/valkey-search/pull/56)). The first TSAN attempts aborted on ASLR (`setarch -R` fixes it). See "Working rules".
- **New since v0.5.0 upstream.** SVS [#418](https://github.com/intel/ScalableVectorSearch/pull/418) (real FINE_GRAIN), [#424](https://github.com/intel/ScalableVectorSearch/pull/424) and [#444](https://github.com/intel/ScalableVectorSearch/pull/444) (stream-load logger) merged on 2026-10-22, for the next pin bump. Upstream valkey-search `main` gained [#1472](https://github.com/valkey-io/valkey-search/pull/1472) (search-path locking); rebase before merge.
- **Plan cleanup.** Status and Open Work rewritten for 2026-10-22. The old "In flight" log is folded into the "Completed fork work" table; the 2026-10-15 findings table is condensed into a resolution summary; housekeeping is replaced by "Working rules". The previous version is saved as `/tmp/svs-migration-plan.2026-10-22.bak`.

### 2026-10-15 -- IP/COSINE, rebase onto main, range search, upstream draft; open-work review

Status update. Since 2026-09-29:

- **CEE-3b done.** Fork PRs #11 (core), #12 (RDB via the SVS stream C API) and #20 (RDB follow-ups) merged; #19 adds concurrent writers (SVS #406 sync kind), C API built without OpenMP, threadpool tests. Per-index memory in FT.INFO (planned Commit 7) did not land.
- **IP / COSINE (CEE-11, fork #16 / PR #22).** `1 - similarity` conversion; COSINE pre-normalized onto SVS dot product so a zero vector scores 1.0; metric-specific ALPHA ranges.
- **Rebase (CEE-12).** Submodule branch force-pushed onto upstream `main` `78eaedf` (now `e6edd2a`). Adapted to the `VectorRecord` handle (upstream #1487) and implemented `SearchRange` (upstream #985). Fork PRs #17 and #18 now conflict and need rebasing.
- **Upstream draft.** [valkey-io/valkey-search#1577](https://github.com/valkey-io/valkey-search/pull/1577) opened from the submodule branch; C++ POC #1300 closed. Mergeable; no reviews yet.
- **Dispatcher lists (CEE-13, fork #15 / PR #23).** `kSVS` added to the VECTOR_RANGE, FT.HYBRID, FT.AGGREGATE and INFO checks. Core-file scope exception approved for #15 only.
- **SVS asks filed:** #398 BFLOAT16, #399 OMP guard (fix in #412), #400 cancellation, #401 stream save/load (done), #415 filter contract, #420 traversal-time filtering, #421 save always compacts, #425 radius search. SVS #408 (logging) and #414 (concurrent-update fix) merged but are not in the pin.
- **Review.** Inventory of fork / SVS / upstream items and a code audit for blind spots in the first PR's scope. Results are in the new "Status and Open Work (2026-10-15)" section: five blockers (B1 runtime slot reclamation, B2 min-version gate, B3 exact SVS version check on RDB load, B4 third-party notices, B5 JSON / cluster / replica / AOF tests) and twelve should-fix items, none filed yet. One audit claim corrected on verification: on Valkey without `IncrExternalMemory` the allocator falls back to `SVS_ALLOCATOR_KIND_SIMPLE`, so memory is still accounted and only huge pages are lost (S11).
- **Filed (same day).** Fork issues #24-#34 (B1 #24, B2 #25, B3 #26, B4/S9 #27, B5/S10 #28, S2 #29, S4 #30, S5/S6 #31, S11 #32, S8 #33, nice-to-haves #34); SVS asks #426 (stream-format compatibility) and #427 (stream load with dynamic params); comments on fork #10 (S3) and SVS #421 (S1). B2 approved as a core-file exception like #15. Fork #8 closed (fixed by #19).
- **Separate RFCs.** Drafted the two RFCs agreed in the #1256 review and opened them as draft PRs: #1585 (background index rebuild) and #1586 (serving vectors from the index). SQ8 clarified as part of v1: open source, landing as a follow-up commit to #1577, not with the proprietary backends.
- **RFC #1256.** Reviewer points answered (one top-level comment, four thread replies) and the RFC text aligned with the implementation (`e5ebcf6`): present-tense architecture, v1 scope, deferred topics pointed to #1585 / #1586, and the search and status sections streamlined.
- **Plan cleanup.** Status and Open Work refreshed (SQ8 scope, RFC status, open-only housekeeping); a marker now separates the current status from the historical record; the broken Verification row fixed.

### 2026-09-29 (afternoon) -- Post-review fix cycle on `intel-svs-vamana-submodule-wip`

Adversarial code review of the branch tip (`a082b11`) surfaced 12
findings. Cross-referenced against the six local issue drafts
(`/tmp/svs-issue-*.md`, all C API / current-implementation) and the
four upstream asks (`/tmp/svs-upstream-ask-*.md`): three findings are
owned by another team member via `svs-issue-metrics-logging.md`
(exception counter bumps, cancellation wiring, FT.INFO alpha field);
one has a filed upstream ask that reduces but does not eliminate the
local bug (`svs-upstream-ask-filtered-search-partial-results.md`); one
was deferred to the threadpool issue as an addendum; one was
determined not worth fixing on cost/benefit. The remaining six were
fixed on this branch across ten commits.

**Fix commits landed (all against `a082b11`):**

| # | SHA | Subject | Finding |
|---|---|---|---|
| 1 | `4e10c6c` | svs: apply clang-format to SVS-owned sources | Housekeeping (CI) |
| 2 | `9d637e4` | ci: exclude third_party/svs from typos scan | Housekeeping (CI) |
| 3 | `00fbe6f` | integration: add SVS APP metrics to baseline whitelist | Housekeeping (test) |
| 4 | `5f5f4e1` | svs: hint filter_rate=0.0 to preserve filtered KNN results | #1 |
| 5 | `11f7f5d` | svs: keep label map and SVS state consistent on mutation failures | #3, #4, #9 |
| 6 | `c6f96da` | svs: enforce upper bounds on SVS_VAMANA parameters | #5 |
| 7 | `27b2198` | svs: skip MAP_HUGETLB for allocations smaller than the huge-page size | #7 |
| 8 | `501208a` | integration: verify SVS external memory is tracked and reclaimed | Test |
| 9 | `c14ec79` | svs: drop unused distance_match_epsilon_per_dim proto field | #11 |
| 10 | `03c5332` | svs: apply clang-format | CI follow-up |

Branch tip now `03c5332`. CI checks (clang-format, clang-tidy
thread-safety, clang syntax, typos) all pass against
`a082b11..HEAD`.

**Key correctness item worth flagging (finding #1):** `SvsFilterRate`
was hard-coded to 1.0. Per the SVS C API contract at
`svs_c.h:762-772`, a hint of 1.0 means "100% pass-through expected";
SVS's adaptive batch iterator takes an empty-return early-exit
whenever the observed rate falls below the hint. Any filtered KNN
with a real predicate would silently return zero results. Corrected
to 0.0 ("no estimate") until VectorBase::Search plumbs the planner's
selectivity through. New smoke test
`test_knn_with_tag_filter_returns_only_matching` guards against
regression. This bug would have invalidated any filtered-query
benchmark on the pre-fix branch.

**Memory-tracking sanity check (added as smoke test):**
`test_external_memory_tracks_svs_allocations` verifies
`used_memory_module_external` (Valkey PR #4128) moves 0 -> positive
-> back near zero across the create / populate / drop lifecycle,
confirming the custom allocator vtable is reached and Valkey's
external-memory counter reflects it. Manual probe with a 500-vector
DIM=16 index showed the counter moving ~1.5 GB through
VM_IncrExternalMemory during ingest -- SVS's builder is aggressive
about capacity reservation, which is worth noting for benchmark
memory planning but is unrelated to accounting correctness.

**Findings deliberately not addressed on this branch:**

- **#2 (six exception counters never incremented), #6 (cancellation
  token ignored), #10 (FT.INFO alpha sentinel):** all covered by
  `svs-issue-metrics-logging.md`. Whoever picks up the CEE-3b
  observability subtask owns these; touching the same code here
  would create merge friction.
- **#8 (SvsThreadpoolParallelFor ignores out_err):** the reference
  implementation in `svs-issue-threadpool.md` has the same gap.
  Added a "Additional contract point" addendum to that issue calling
  it out; implementer folds the fix into the threadpool
  deliverable.
- **#12 (`VectorSVS<bfloat16>` explicit instantiation is dead):**
  the finding is technically correct -- the parser rejects BFLOAT16
  at FT.CREATE, so `VectorSVS<bfloat16>` runtime paths are dead --
  but removing the explicit instantiation would break linkage
  because `CreateVectorIndexForType<VectorSVS>` (the same generic
  dispatcher `VectorHNSW` and `VectorFlat` use) has a BFLOAT16
  branch, and both HNSW and Flat keep their `<bfloat16>`
  instantiation for the identical reason. The fix would require
  adding SVS-specific dispatch that skips BFLOAT16, which is more
  code than the dead symbol saves. Skipped.

### 2026-09-29 -- CEE-3b Commits 1-5 landed on `intel-svs-vamana-submodule-wip`; Commits 6-7 pending

Status update, not a plan revision. Working branch is
`intel-svs-vamana-submodule-wip` (suffix picked so a review PR can open
against `intel-svs-vamana-submodule` before the branch merges to
upstream `main`). Book-end Step 0 (rebase + pre-implementation doc
sync) executed; upstream `main` was pulled and the plan's file:line
references were re-verified against the post-rebase tree.

**Landed (5 of 7 code commits, in order):**

| # | SHA | Subject | LoC delta (net) |
|---|---|---|---|
| 1 | `964d0dd` | svs: wire vector_svs CMake target and SVS C API header path | +37 |
| 2 | `3b8fe2f` | svs: introduce `VectorSVS<T>` skeleton and reporting parity with HNSW | +323 |
| 3 | `24c4534` | svs: fold SVS C API, wire FT.CREATE `SVS_VAMANA` parser and config | +404 |
| 4 | `c3a2003` | svs: implement Add/Remove/Modify with first-add bootstrap and FP16 conversion | +223 |
| 4b | `0e3106f` | svs: opt `VectorSVS::GetAlgoIdLockFree` out of algo-id return | -4 |
| 5 | `cdd348a` | svs: implement Search, ComputeDistance, and ToProtoImpl | +110 |
| smoke | `a082b11` | integration: add SVS_VAMANA smoke test | +215 |

Total: ~1.3k lines net across 28 files.

**Deviations from the pre-implementation plan (D1-D11 in the 2026-09-16
entry, D12 in the 2026-09-21 entry):**

1. **Commit 3 grew beyond D2+D10 scope.** The plan slotted only the
   threadpool adapter, huge-page-aware custom allocator, and
   `svs_index_build_dynamic` into Commit 3. The actual commit also
   folded the SVS C API sources into a scoped `svs_c_api_static`
   static library (separate CMake target from `svs_compile_options`)
   because valkey-search headers' warnings-as-errors flags were
   propagating into the SVS TUs and failing the build. Not a
   design change -- purely mechanical isolation. Also: because
   `svs_index_build_dynamic` requires `num_vectors > 0` at pin
   `5717f68`, `Create()` validates config only; the SVS handle is
   bootstrapped from `AddRecordImpl` on the first HSET (pattern
   modeled on the `intel/SVS-Extension-for-PostgreSQL` deferred-
   bootstrap). This is documented in `vector_svs.cc` and referenced
   in the smoke test's `test_knn_on_empty_index_returns_no_results`.
   Not an upstream ask -- no valkey-search behavior depends on empty
   builds and the deferred-bootstrap pattern is small and localized.

2. **Commit 4b (`0e3106f`) added between Commits 4 and 5** to resolve
   the `hnswlib::tableint` (uint32_t) truncation risk in
   `VectorBase::GetAlgoIdLockFree`. Three options were considered:
   (A) `VectorSVS<T>::GetAlgoIdLockFree` returns `std::nullopt`;
   (B) widen the base return type; (C) remove it from the base
   interface. Option A chosen to maintain the SVS-only scope
   discipline -- do not touch other algorithm code from SVS work.
   SVS filters resolve labels directly against `label_to_record_`;
   the algo-id path is a HNSW optimization we opt out of cleanly.

3. **Cancellation verification (Commit 5): SVS pin does NOT expose a
   cancellation callback** in `svs_index_search_topk`'s
   `search_params`. Coarse-grained cancellation is the current
   behavior (fires only between C API calls). Upstream ask drafted
   for submission to `intel/ScalableVectorSearch`; CEE-9 status:
   **Filed upstream, valkey-search side wiring blocked on pin bump.**

4. **Filter adapter uses `hnswlib::BaseFilterFunctor` as the
   caller-supplied predicate type.** The name is misleading -- it is
   in the `hnswlib::` namespace but is a generic virtual base class
   used by every algorithm's `Search` overload; nothing in it is
   HNSW-specific. Commit 5's `svs_id_filter_interface_ops` wraps it
   inline. Follow-on cleanup ticket drafted to rename the type to
   `valkey_search::SearchFilter` and decouple `VectorBase::Search`
   from the `hnswlib` header entirely. Not Phase 3 scope; not an
   SVS upstream ask.

5. **Smoke test added ad-hoc as commit `a082b11`, outside the 7-code-
   commit plan.** Twelve pytest cases covering FT.CREATE / HSET /
   FT.SEARCH KNN / FT.INFO / delete / modify / FP16 wire-format /
   parametrized compression NONE/FP16/SQ8. Not a recall test and not
   a stress test -- those live in `test_svs_saverestore.py`
   (Commit 6). Serves as the canonical "did I break SVS?" check
   during iteration. Committed to the repo so teammates get it via
   `./integration/run.sh -k svs_smoke`.

6. **Book-end Step 0 doc sync deferred to a follow-on commit** rather
   than a pre-Commit-1 landing. The plan expected Step 0 doc edits
   to book-end the code work; they were tracked in scratchpad form
   during the implementation and are being retro-applied here plus
   in Step 8 at completion.

**Upstream asks drafted during Commits 1-5, awaiting submission to
`intel/ScalableVectorSearch`:**

- Cancellation callback in `svs_index_search_topk`'s `search_params`
  -- HIGH; blocks CEE-9.
- BFLOAT16 registration in `bindings/c/src/data_builder/simple.hpp`
  and `types_support.hpp` -- MEDIUM; parity gap with HNSW (CEE-6).
- Partial-result return from filtered search -- MEDIUM; RFC Known
  Gap #2.
- Preprocessor-gate the OMP branch in SVS's threadpool dispatcher
  -- LOW; cleanup to drop `libgomp.so.1` from `NEEDED`. The
  dispatcher currently references the OpenMP path unconditionally;
  valkey-search's custom sequential threadpool renders the code
  dead at runtime but the linkage remains. `ALLOWED_NEEDED` in
  `ci/check_module_allocators.sh` was extended to accept
  `libgomp.so.1` for now.

**Verification state (per-commit milestones):**

- **Commit 1 milestone:** GREEN. `./build.sh` succeeds on x86_64
  Linux; `readelf -d libsearch.so | grep NEEDED` shows only the
  expected entries plus `libgomp.so.1` (D2 sequel: OMP linkage
  present, path dead; upstream ask drafted).
- **Commit 2 milestone:** GREEN. `FT.CREATE ... ALGORITHM
  SVS_VAMANA ...` creates an empty index; HSET returns
  `UnimplementedError`; `MODULE INFO svs` returns the six counters
  at zero; `kVectorAlgoByStr` reports `"SVS_VAMANA"` (RFC syntax --
  initial attempt had `"SVS"` and failed the parser; the
  `SVS_VAMANA` string is now used throughout).
- **Commit 3 milestone:** GREEN. FT.CREATE succeeds for FP32/FP16/
  SQ8; `~VectorSVS` frees via `svs_index_free`. Deferred-bootstrap
  means the empty-index memory-parity table row in the plan does
  not yet apply -- HSET-triggered growth is verified end-to-end in
  the Commit 4 milestone.
- **Commit 4 milestone:** GREEN. `test_ingest_bootstrap_and_add_points`,
  `test_delete_decrements_size`, `test_modify_preserves_size` all
  pass. Force-error tests deferred to Commit 6/7 milestone (need
  RDB path).
- **Commit 5 milestone:** GREEN.
  `test_knn_returns_correct_neighbors_and_distances` (exact L2 on
  axis-aligned set), `test_knn_caps_k_at_index_size`,
  `test_knn_on_empty_index_returns_no_results`,
  `test_fp16_wire_format_ingest_and_search`,
  `test_type_bfloat16_rejected_at_parse`, and the parametrized
  compression cases all pass. Cancellation gap documented (item 3
  above).

**Not yet landed:**

- **Commit 6** -- RDB `SaveIndexImpl` + `LoadFromRDB` via temp-file
  bridge (D6), duplicate-label-on-load counter (D12 item 6),
  optional load WARNING. Depends on the temp-file pattern; will
  simplify to a direct stream adapter once the SVS-side stream
  API in progress upstream (see section "SVS-side parallel work
  opportunities" #1) lands. `integration/test_svs_saverestore.py`
  and the D9 recall KPI enforcement land here.
- **Commit 7** -- per-index `memory_bytes` in `RespondWithInfoImpl`
  via `svs_index_get_memory_usage(h)` (D3 attribution figure).

**Housekeeping done in parallel with the code work (not tracked in
the plan, noted here for onboarding).** The Claude skills for
`svs-build`, `svs-test-unit`, `svs-test-integration`, `svs-ci-checks`,
and `ci-docker-local` live in an internal repo at
[intel-sandbox/valkey-search-claude](https://github.com/intel-sandbox/valkey-search-claude).
They have been updated to reflect the current branch state (no
`ENABLE_SVS` flag; SVS compiled unconditionally on x86_64 Linux;
`libgomp.so.1` in NEEDED is expected; `PYTHONPATH` prepend required
when invoking pytest directly; `TYPOS_BIN` env-var override for
non-systemwide `typos`).

### 2026-09-21 -- Production-quality reporting parity (D12)

New Phase 3 requirement surfaced during pre-implementation review: for an
operator debugging a live production incident, SVS_VAMANA must expose the
same class of introspection HNSW exposes -- per-phase exception counters,
a search-latency histogram, a `MODULE INFO` section that surfaces those
counters, algorithm-specific FT.INFO fields, and WARNING-level log lines
for user-visible events (resize, load-validation failures). Not scoped in
the RFC or the original migration plan; hard requirement for shipping.

**Audit finding:** 9 of the 10 SVS-prefixed metric slots in the scaffolding
commit `894e685` (`src/metrics.h:81-98`) are **dead** -- they were sized
for the v1-cpp-baseline `FlushBuffer` / `kStaging` / blackout-swap
machinery that D-decisions eliminate. Zero `svs_*` fields are registered
in the module's `MODULE INFO` output today. `RespondWithInfoImpl` for
SVS_VAMANA does not exist.

**Concrete changes in `src/metrics.h`:**
- **Remove** 9 dead slots: `svs_flush_latency`, `svs_search_core_latency`,
  `svs_search_lock_wait_latency`, `svs_flush_cnt`,
  `svs_flushed_vectors_cnt`, `svs_pending_buffer_vectors`,
  `svs_search_cnt` (redundant with `query_vector_requests_cnt`),
  `svs_searches_during_flush_cnt`, `svs_search_blackout_us_total`.
- **Keep** `svs_vector_index_search_latency` (line 81-83; analog of
  `hnsw_vector_index_search_latency` at `:75-77`).
- **Add** six new counters (mirror HNSW `:40-45`):
  `svs_add_exceptions_cnt`, `svs_modify_exceptions_cnt`,
  `svs_remove_exceptions_cnt`, `svs_search_exceptions_cnt`,
  `svs_create_exceptions_cnt`, `svs_duplicate_label_on_load_cnt`.

**Concrete changes in `src/valkey_search.cc`:** new `MODULE INFO` section
`svs` with `info_field::Integer` entries for all six counters (mirror the
`hnswlib` section at `:508-542`); new `svs_vector_index_search_latency_usec`
under section `latency` (mirror HNSW at `:890-901`).

**FT.INFO fields (`RespondWithInfoImpl`):** per RFC "FT.INFO Response" --
`data_type`, `name = "SVS"`, `SVSVamanaAlgorithm` tuning knobs
(graph_max_degree, construction_window_size, search_window_size, alpha,
compression, raw_vector_storage), and `memory_bytes` from
`svs_index_get_memory_usage(h)` (D3 -- attribution figure).

**Log lines:** mirror HNSW's index-growth WARNING at
`vector_hnsw.cc:249-252` and load-validation WARNING at
`hnswalg.h:938-941` where the SVS C API surfaces the equivalent events.

**Structured errors:** map `svs_error_h` codes to `absl::Status`
categories -- `InvalidArgumentError` for size/dim/metric mismatch,
`ResourceExhaustedError` for OOM, `NotFoundError` for missing labels,
`InternalError` for everything else. `svs_error_h.message` goes into the
status message. Parity with HNSW's per-phase exception folding.

**Cancellation:** open verification during Commit 5 -- does
`svs_index_search_topk`'s `search_params` (`svs_c.h:1026-1035`) accept a
cancellation callback? If yes, wire `cancel::Token` through (analog of
`CancelCondition` at `vector_hnsw.cc:322-329`). If no, cancellation is
coarse-grained (fires only between C API calls) and CEE-9 is filed
against SVS for an upstream cancellation callback.

**New follow-on tickets:**
- **[CEE-9]** SVS cancellation callback plumbing -- conditional on
  Commit 5 verification finding the current pin lacks a poll callback in
  `search_params`. If needed: file upstream ask against
  `intel/ScalableVectorSearch` for a `bool (*)(void*)` cancellation-poll
  field in the versioned `search_params` struct; valkey-search wires
  `cancel::Token` through when the pin bumps.
- **[CEE-10]** SVS logging callback plumbing -- user note (2026-09-21):
  SVS C API will expose a logging API. When it lands, valkey-search
  registers a `VMSDK_LOG`-forwarding callback (~15 LoC) mapping SVS log
  levels to WARNING/NOTICE/DEBUG.

Commit assignment: metric-slot cleanup + MODULE INFO section in
**Commit 2**; per-phase exception bumps in **Commits 3-5** matching their
respective error paths; latency `SubmitSample`, cancellation wiring, and
`RespondWithInfoImpl` in **Commit 5**; duplicate-label counter and load
WARNING in **Commit 6**.

### 2026-09-16 -- Phase 3 scope-align pre-implementation

Pre-implementation review of Phase 3 against RFC [PR #1256](https://github.com/valkey-io/valkey-search/pull/1256)
(`docs/rfc/svs-vamana.md`) and a targeted audit of pin `5717f68` produced
eleven design decisions (D1--D11) that supersede parts of this document
that were drafted before the RFC's Memory Accounting and Thread Ownership
sections finalized. Summary of what changed:

1. **Compile-time gate (D1).** No `--svs` flag, no `ENABLE_SVS` build-time
   option surface. `src/indexes/vector_svs.cc` is added as a CMake OBJECT
   target gated on `UNIX AND NOT APPLE AND CMAKE_SYSTEM_PROCESSOR MATCHES
   x86_64`, with `ENABLE_SVS=1` applied as a per-target compile definition
   that lights up the existing `#ifdef ENABLE_SVS` entry in
   `src/indexes/vector_base.h`.

2. **Threadpool (D2) -- `size()=>1` sequential.** The C++ to C API function
   mapping table row for `omp_set_num_threads()` is corrected: SVS's
   `svs_threadpool_interface_ops` runs `parallel_for(func, param, n)`
   sequentially on the calling reader thread. Matches HNSW's concurrency
   shape (one search occupies one reader thread; throughput scales with
   concurrent searches on the reader pool). ~10 lines. The prior "submits
   N items via reader pool and blocks on completion" language is struck.

3. **Memory accounting (D3, D10) -- link-time interposition for data;
   custom-allocator vtable with three-tier huge-page fallback +
   `VM_IncrExternalMemory` accounting for graph.** Pin audit found the
   RFC's "SVS is statically linked, allocations resolve to module-local
   malloc" is precise for SVS's *data-storage* path
   (`svs::lib::Allocator<T>` = `::operator new`) but NOT its
   *graph-adjacency* path, which uses `svs::HugepageAllocator<T>` at
   `include/svs/core/allocator.h:139` -- direct
   `mmap(MAP_HUGETLB | MAP_HUGE_2MB)`, bypassing the module allocator.

   Phase 3 fixes this by installing a custom `svs_allocator_interface_ops`
   vtable via `svs_index_builder_set_allocator_custom`. The vtable's
   `allocate` tries three tiers in order, so we opportunistically get
   huge pages across the range of realistic production admin configs
   without depending on any single one:

   - **Tier 1:** `mmap(MAP_HUGETLB | MAP_HUGE_2MB)`. Wins when the admin
     has reserved a huge-page pool (`sysctl vm.nr_hugepages > 0`).
     Matches SVS's own default. Immediate huge-page grant.
   - **Tier 2:** bare `mmap()` + `madvise(MADV_HUGEPAGE)`. Wins when THP
     is enabled (`/sys/kernel/mm/transparent_hugepage/enabled` set to
     `always` or `madvise`) -- the common distro default. Kernel does
     opportunistic THP promotion for the region. This tier is the one
     that lets us actually get huge pages on typical production hosts
     (the referenced [PR #1193](https://github.com/valkey-io/valkey-search/pull/1193) for HNSW aligns to 2 MiB but does NOT
     `madvise`, so it silently gets 4 KiB pages unless THP is set to
     `always`).
   - **Tier 3:** bare `mmap()`. 4 KiB fallback when neither huge-page
     mechanism is available; still VM_External-accounted so
     `used_memory` stays correct.

   Every tier calls `ValkeyModule_IncrExternalMemory(size)` after a
   successful allocation and `ValkeyModule_DecrExternalMemory(size)`
   before `munmap` (Valkey [PR #4128](https://github.com/valkey-io/valkey/pull/4128), **merged 2026-09-14**). Runtime
   capability check: if `ValkeyModule_IncrExternalMemory == nullptr`
   (pre-[#4128](https://github.com/valkey-io/valkey/pull/4128) Valkey), fall back to
   `svs_index_builder_set_allocator(builder, SVS_ALLOCATOR_KIND_SIMPLE, err)`
   -- huge pages off, all memory captured through `::operator new` via
   the module allocator.

   Precondition #1 (route SVS allocs through the custom allocator
   interface with `Report{Alloc,Free}MemorySize`-instrumented wrappers)
   is CLOSED -- superseded by D10's specific design.

4. **Precondition #3 CLOSED -- no-op.** Upstream `vmsdk/versionscript.lds`
   (post-[#1360](https://github.com/valkey-io/valkey-search/pull/1360), [#1374](https://github.com/valkey-io/valkey-search/pull/1374)) already covers libstdc++ template locals via the
   `_ZNSt*` / `_ZNKSt*` / `_ZSt*` / `_ZTISt*` / `_ZTVSt*` / `_ZTSSt*`
   wildcards. The SVS-specific `versionscript_svs.lds` from
   v1-cpp-baseline is not needed.

5. **VectorRegistry / VectorBase (D4).** Every `VectorSVS<T>` factory
   uses `vmsdk::DestructByMainThread<VectorSVS<T>>{}` as the shared_ptr
   deleter (required by ~VectorBase's main-thread assertion). VectorSVS
   maintains an internal
   `absl::flat_hash_map<uint64_t, std::shared_ptr<const VectorRecord>>`
   under `resize_mutex_`, returned by reference from
   `GetVectorLockFree(internal_id)` so `LoadTrackedKeys` can plant into
   it.

6. **RDB versioning (D5).** `kSVSRDBVersion` starts at 1 on this
   branch -- we are writing this from scratch. The prior "bump from 3
   to 4" language, inherited from the v1-cpp-baseline plan, is struck.

7. **RDB save/load path (D6).** Path-based (`svs_index_save(h, path)` /
   `svs_index_load_dynamic(h, path, ...)`) via temp file bridged into
   `RDBChunkOutputStream::SaveChunk` / `RDBChunkInputStream::LoadChunk`.
   No `GlibcStreamBuf`, no `RDBIstreamBuf`, no `sigsetjmp/siglongjmp`,
   no `PreSerializeForRDB`. Those were C++-API workarounds the C API
   architecturally eliminates.

8. **Filter (D7).** `svs_id_filter_interface_ops` populated inline at
   the `Search` call site; no standalone adapter class. `filter_rate`
   computed from `qualified_entries / GetTrackedKeyCount()` clamped to
   `[0, 1]`, guarded against zero tracked keys.

9. **ComputeDistance (D8).** Reuse `space_->get_dist_func()` from
   `VectorType<T>::Init(distance_metric)` (identical shape to HNSW at
   `vector_hnsw.cc:377-383`). Do not need `svs_index_get_distance` /
   `svs_index_reconstruct` -- `VectorBase` no longer has
   `ComputeDistanceFromRecordImpl` or `GetValueImpl`.

10. **Recall KPI (D9).** Phase 4 Issue 5.3's 2/10 recall regression is
    inside SVS's C++ save/load path (`test_06_save_load.cc` reproducer
    uses `std::ofstream` directly, no valkey-search glue). Phase 3
    replaces those C++ entry points entirely with `svs_index_save` /
    `svs_index_load_dynamic`; the regression is expected to disappear as
    a side effect. KPI enforced in Commit 6 milestone: FP32 >= 10/10,
    FP16 >= 9/10, SQ8 >= 8/10 avg-recall on 100 held-out queries after
    a BGSAVE/restart cycle. If FP32 fails: rerun the SVS-standalone
    reproducer at the pin to confirm SVS-side, escalate upstream,
    SKIP-marker the branch, continue. Not a Phase-3 blocker.

11. **TYPE vs COMPRESSION scope (D11).** SVS's C ABI is `const float*`
    everywhere; wire-format conversion happens on the valkey-search
    side. At pin `5717f68`, the C API dispatch registers `StorageSimple`
    for FLOAT32 and FLOAT16 (see `bindings/c/src/data_builder/simple.hpp:93-104`),
    `StorageSQ` for INT8/UINT8, and LVQ/LeanVec gated by
    `SVS_RUNTIME_ENABLE_LVQ_LEANVEC`. **BFLOAT16 is declared in the
    enum but not registered in the dispatcher** (`storage.hpp:51-55`
    throws for BFLOAT16 in `StorageSimple`; no open upstream PR unlocks
    it). Phase 3 scope:
    - Wire `TYPE`: FLOAT32 (`VectorSVS<float>`) and FLOAT16
      (`VectorSVS<Fp16>` with `simsimd_f16_to_f32` conversion at
      ingest/search). BFLOAT16 rejected at parse with a message pointing
      at `ALGORITHM HNSW`.
    - `COMPRESSION`: NONE (FP32), FP16, SQ8 (open v1 subset). LVQ/LEANVEC
      rejected at parse as "proprietary / v2", matching the existing
      v1 scope annotation. `SVSCompressionType` has no BF16 storage
      kind.

12. **v1-cpp-baseline `kStaging` / `FlushBuffer` / `TrainAndBuildLeanVecIndex`
    machinery is not carried forward.** SVS [PR #348](https://github.com/intel/ScalableVectorSearch/pull/348) (two-step add_points)
    and [PR #326](https://github.com/intel/ScalableVectorSearch/pull/326) (deferred compression) supersede the pending-buffer and
    kStaging state machines. Deferred compression only applies to
    LeanVec (v2 proprietary). For v1 (FP32/FP16/SQ8), compression is
    ready immediately after `svs_index_build_dynamic`; no state machine
    needed.

**Upstream watchpoint audit (2026-09-16).** Recent valkey-io/valkey-search
activity that could conflict at merge time:

| PR | Status | Severity | Handling |
|---|---|---|---|
| [#1392](https://github.com/valkey-io/valkey-search/pull/1392) VM_ExternalMemory shim | Open | Coordinated | Phase 3 depends on the same vmsdk shim entries in `vmsdk/src/valkey_module_api/valkey_module.h` that #1392 adds. First to merge lands the shim; the other rebases mechanically. |
| [#1083](https://github.com/valkey-io/valkey-search/pull/1083) FT.Hybrid | Open | Medium | Adds `src/filter_expr.{h,cc}` and refactors filter integration. Commit 5's `svs_id_filter_interface_ops` wiring re-derived against post-1083 filter surface if it merges first. |
| [#985](https://github.com/valkey-io/valkey-search/pull/985) Vector Range | Open | Medium | Adds a `Range` method on `VectorBase`. If it lands before Commit 2, `VectorSVS<T>` adds a stub override; CEE-7 tracks the SVS implementation. |
| [#1396](https://github.com/valkey-io/valkey-search/pull/1396) SimSIMD startup dispatch | Open | Low | Rebase-only. |
| [#1321](https://github.com/valkey-io/valkey-search/pull/1321) HNSW allow-replace-deleted | Open | Low | Rebase-only. |

Baseline PRs already assumed by Phase 3 (no revision needed):
[#1316](https://github.com/valkey-io/valkey-search/pull/1316),
[#1232](https://github.com/valkey-io/valkey-search/pull/1232),
[#1325](https://github.com/valkey-io/valkey-search/pull/1325),
[#1287](https://github.com/valkey-io/valkey-search/pull/1287),
[#1345](https://github.com/valkey-io/valkey-search/pull/1345),
[#1360](https://github.com/valkey-io/valkey-search/pull/1360),
[#1374](https://github.com/valkey-io/valkey-search/pull/1374),
[#1362](https://github.com/valkey-io/valkey-search/pull/1362),
[#1310](https://github.com/valkey-io/valkey-search/pull/1310),
[#1292](https://github.com/valkey-io/valkey-search/pull/1292),
[#1264](https://github.com/valkey-io/valkey-search/pull/1264),
#1331. Explicitly ignored: [#1300](https://github.com/valkey-io/valkey-search/pull/1300)
(drafted SVS impl on the old C++ approach; superseded by this branch).

**Commit shape:** 7 code commits book-ended by two docs alignment steps
(pre + post). See CEE-3b implementation plan for the per-commit sequence.

**New follow-on tickets added to Timeline & Ownership:**
- **[CEE-6]** BFLOAT16 wire-format support for SVS_VAMANA -- blocked
  upstream on SVS registering BFLOAT16 in
  `bindings/c/src/data_builder/simple.hpp:93-104` and matching
  `to_data_type()` at `types_support.hpp:39-56`. No PR in flight.
- **[CEE-7]** `VectorSVS<T>::Range` implementation -- unblocked if PR
  [#985](https://github.com/valkey-io/valkey-search/pull/985) (Vector Range on VectorBase) merges. Currently open upstream.
- **[CEE-8]** Huge-page tuning and monitoring -- perf sweep of 1 GiB vs
  2 MiB page-size preference and NUMA locality on huge-page-enabled
  kernels. Not a code task; monitoring only.

### 2026-09-15 -- CEE-2 landed with tightened scope

Phase 2 (SVS submodule + CMake wiring) merged to
`intel-svs-vamana-submodule`. The branch was reviewed against a
"minimum valkey-search-side surface" principle before push and trimmed:

| SHA | Subject |
|---|---|
| `0428ad2` | svs: add intel/ScalableVectorSearch as a git submodule |
| `0e24a20` | svs: build SVS submodule on x86_64 Linux |
| `fb4397d` | build.sh: init git submodules on first configure |
| `159215c` | ci: fetch git submodules on checkout in all workflows |

Net surface: 33 lines added across 10 files. Tip pushed to origin at
`159215c`.

**Key findings vs. the pre-implementation plan:**

1. **`svs::svs` is header-only INTERFACE.** Upstream `add_subdirectory`
   compiles nothing until a translation unit `#include`s SVS headers.
   Phase 3 introduces the first consumer via `src/indexes/vector_svs.cc`.

2. **The C API is a separate CMake project at `bindings/c/`.** It is
   hard-coded `add_library(... SHARED ...)`, `find_package(OpenMP REQUIRED)`,
   and includes a generated `svs_c_version.h` produced by
   `configure_file` at configure time. CEE-2 does not build the C API;
   Phase 3 must decide whether to `add_subdirectory(bindings/c)`
   (accepting `libgomp.so.1` as a new NEEDED entry and updating
   `ci/check_module_allocators.sh` `ALLOWED_NEEDED`) or fold the C API
   sources directly into `vector_svs`.

3. **No CMake option / no `--svs` flag.** Per RFC (svs-vamana.md) section
   "Deployment Architecture" and the Configuration table, SVS is
   compiled unconditionally on x86_64 Linux. Per the Memory Accounting
   section, no per-target `VMSDK_ENABLE_MEMORY_ALLOCATION_OVERRIDES`
   compile definition is required either -- SVS source files do not
   reference the macro.

4. **Pinned at `5717f6855a73a9ab7524748e2a10a57ed865737d`** (SVS `main`
   HEAD as of 2026-09-14; commit title "fix another ABI break",
   [intel/ScalableVectorSearch#388](https://github.com/intel/ScalableVectorSearch/pull/388)). `.gitmodules` intentionally
   omits `branch = main` so `git submodule update --remote` cannot
   silently shift the pin.

5. **Symbol map corrections against the actual pin:**
   - `svs_index_reconstruct_at` (planned) -> **`svs_index_reconstruct`**
     in pin (the `_at` suffix was dropped).
   - `svs_index_clone_dynamic` (planned) -> **not present** in pin.
     No clone entry point is exposed on the current C API surface.
     Phase 3 must pick an alternative deferred-compression path or
     escalate to SVS.
   - Custom allocator ([PR #380](https://github.com/intel/ScalableVectorSearch/pull/380)) is exposed as a **vtable struct
     `svs_allocator_interface_ops`** (with `version + struct_size`
     leading) consumed via `svs_index_builder_set_allocator_custom`,
     not the `svs_allocator_get/set` free functions the pre-plan
     speculated.

**Dropped from the pre-implementation plan** (design-principle review):

- **Dedicated pin-check CI workflow** (proposed Commit 5). Symbol and
  ABI struct probes would duplicate what Phase 3's normal build will
  validate the moment `vector_svs.cc` `#include`s `<svs/c/svs_c.h>` and
  references those functions. Any probe on our side would also have to
  duplicate SVS's `configure_file` substitution of
  `svs_c_version.h.in` -- ongoing maintenance the valkey-search side
  should not carry.

- **`third_party/svslib/` wrapper directory and `svs_valkey` INTERFACE
  alias.** Speculative; Phase 3 links `svs::svs` directly. YAGNI.

- **`--svs` build.sh flag / `ENABLE_SVS` CMake option.** Not required
  by the RFC; SVS builds unconditionally on x86_64 Linux.

- **`VMSDK_ENABLE_MEMORY_ALLOCATION_OVERRIDES` per-target compile
  definition.** SVS source files do not reference the macro (unlike
  hnswlib).

- **`NOT SAN_BUILD` gate on the SVS `add_subdirectory`.** Moot in
  CEE-2 (no TU consumes SVS yet); Phase 3 revisits if sanitizer builds
  need to skip SVS.

- **`vmsdk/versionscript_svs.lds`.** Already absent from the tree;
  upstream `versionscript.lds` covers the libstdc++ template locals.

**Local docker CI verification.** The full CI flow was exercised in the
presubmit docker image on the corporate proxy environment. Findings
captured in the `ci-docker-local` skill in [valkey-search-claude](https://github.com/intel-sandbox/valkey-search-claude) (Intel-internal) for future runs:
proxy propagation via `--build-arg`/`-e`, `--user 0:0` override to
bypass host-vs-container UID mismatch, `BUILD_DIR_SUFFIX=-docker` to
isolate build artifacts, and `git config --add safe.directory` only
needed for local testing (real CI does not hit it because
`submodules: recursive` populates the submodule on the runner before
docker starts).

**[CEE-2] status: DONE.** [CEE-3a] and [CEE-3b] are the next work.

### 2026-09-11 (late) -- SVS-2 completed; submodule pin identified; CEE-2 unblocked

All five C API PRs required by [SVS-2] are merged to
`intel/ScalableVectorSearch:main`:

| PR | Merged | Title |
|---|---|---|
| [#363](https://github.com/intel/ScalableVectorSearch/pull/363) | 2026-08-18 | C API refactor -- main branch ready |
| [#305](https://github.com/intel/ScalableVectorSearch/pull/305) | 2026-04-16 | Threadpool getter/setter for C API |
| [#352](https://github.com/intel/ScalableVectorSearch/pull/352) | 2026-07-17 | Filtered TopK search in C API |
| [#354](https://github.com/intel/ScalableVectorSearch/pull/354) | 2026-07-17 | Memory accounting (`svs_index_get_memory_usage` / `get_memory_breakdown`) |
| [#358](https://github.com/intel/ScalableVectorSearch/pull/358) | 2026-09-09 | Expose LeanVec OOD |

Two additional C API PRs merged since the plan was drafted and are
relevant to Phase 3:

- **[#364](https://github.com/intel/ScalableVectorSearch/pull/364)** (2026-09-11) -- memory estimation for index build/search.
- **[#380](https://github.com/intel/ScalableVectorSearch/pull/380)** (2026-09-11) -- **custom allocator interface**. This is
  exactly the mechanism referenced in Phase 3 Preconditions item #1
  ("verify no double-count against automatic malloc accounting"):
  the SVS submodule can now be told to route its allocations through
  the module's `malloc`, unifying memory accounting.
- **[#385](https://github.com/intel/ScalableVectorSearch/pull/385)** (2026-09-09) -- fix ABI safety by appending new
  `VamanaIndex` virtuals instead of inserting.

**Submodule pin recommendation:** `ffe9cec028` (current `main` tip as
of 2026-09-11), which includes [#380](https://github.com/intel/ScalableVectorSearch/pull/380) and [#385](https://github.com/intel/ScalableVectorSearch/pull/385). The prior "C API stable
reference" `c57d2ad7de` cited in earlier plan revisions predates the
custom allocator interface; pinning at the newer tip removes the
Phase 3 memory-accounting uncertainty.

**[SVS-2] status: DONE.** [CEE-2] Phase 2 Submodule Setup is
unblocked.

### 2026-09-11 (evening) -- CEE-1b closed as no-op; Phase 3 preconditions consolidated

Investigation of upstream PR `[#1325](https://github.com/valkey-io/valkey-search/pull/1325)` (VectorRegistry lifecycle
management, multi-DB isolation, server event handling) confirms:

- `v1-cpp-baseline` predates VectorRegistry entirely. No SVS-side
  wiring exists to reconcile.
- All Registry lifecycle events (create, mutate, save, load, drop,
  flush, swap, rename, shutdown) are handled centrally in `VectorBase`,
  `IndexSchema`, and `SchemaManager` -- never per-algorithm. Once Phase 3
  rewrites `vector_svs.{cc,h}` deriving from `VectorBase`, the Registry
  works for free via inherited paths.

**Decision:** CEE-1b closed as a no-op. Five design constraints
surfaced by the investigation belong to Phase 3 planning, not a
pre-Phase-3 verification step; consolidated into the new "Phase 3
Preconditions" section below (previously scattered across CEE-1a and
CEE-1b revision entries).

### 2026-09-11 -- CEE-1 landed as scaffolding-only; CEE-1a closed as no-op

CEE-1 branch (`intel-svs-vamana-submodule`) created from current
`upstream/main` and pushed to origin. First commit (`894e685`) lands
the SVS scaffolding that does not depend on the `VectorBase` interface:
proto (`SVSVamanaAlgorithm`, `SVSCompressionType`, `RawVectorStorage`),
`IndexerType::kSVS`, SVS metric counters, and placeholder comments in
`src/indexes/CMakeLists.txt` / `third_party/CMakeLists.txt` marking
`vector_svs` and `svslib` wiring as deferred to Phase 3 / Phase 2.

**Key finding during CEE-1:** the upstream `VectorBase` interface has
diverged substantially from what `v1-cpp-baseline` targets. Method
signatures changed (`AddRecordImpl` / `ModifyRecordImpl` now take
`std::shared_ptr<const VectorRecord>&&` not `absl::string_view`), and
several methods were removed (`ComputeDistanceFromRecordImpl`,
`GetValueImpl`, `TrackVector`, `IsVectorMatch`, `UnTrackVector`) --
replaced by `ComputeDistance` / `GetVector` / `GetVectorLockFree` /
`GetAlgoIdLockFree` / `GetMaxLoadedLabel` / `GetLabelCount`.

**Decision:** `vector_svs.{cc,h}` is deferred entirely to Phase 3 rather
than adapted twice (once for interface, once for C API). This is the
Option 3 path from the CEE-1 branch review.

**CEE-1a (memory allocation rewire) closed as no-op.** Investigation
into upstream `[#1360](https://github.com/valkey-io/valkey-search/pull/1360)` (New memory allocation machinery) confirms:

- `vmsdk::ReportAllocMemorySize(uint64_t)` and `ReportFreeMemorySize(uint64_t)`
  still exist with identical signatures. The 10 call sites in the
  `v1-cpp-baseline` `vector_svs.cc` would compile unchanged against
  the current `vmsdk/src/memory_allocation.h`.
- Since CEE-1 deferred `vector_svs.{cc,h}` to Phase 3, there are no
  SVS memory-reporting call sites to rewire in the current branch.
  CEE-1a is closed with no code changes.

**Phase 3 must handle these memory-related items** (documented here so
they are not lost):

1. **Double-count risk.** The new upstream `memory_allocation_c_api.cc`
   automatically routes all module-side `malloc`/`free` through
   `ReportAllocMemorySize` / `ReportFreeMemorySize`. If the Intel SVS
   submodule (Phase 2) is statically linked and its allocations funnel
   through the module `malloc`, they are already counted -- and the
   polled `UpdateReportedMemory()` in the C++ wrapper would
   double-count. Phase 3 must empirically test this against the
   submodule build; if confirmed, `UpdateReportedMemory()` is dropped
   and reliance shifts to automatic C-allocator accounting.

2. **`ci/check_module_allocators.sh` gate** (six invariants that run
   post-link on the module). Phase 3 / Phase 2 must satisfy:
   - Invariant 3 -- no undefined `GLIBCXX` symbols. SVS submodule public
     API must not export libstdc++ heap objects across the DSO boundary.
   - Invariant 5 -- no libc allocate-and-return via `strdup` /
     `realpath` / `getcwd` / `asprintf`. `memory_allocation_c_api.cc`
     already reimplements the first three; anything additional must be
     added there.
   - Invariant 6 -- DSO dependency set is pinned. Static linkage is
     preferred; if SVS is added dynamically, the pin list in
     `ci/check_module_allocators.sh` must be updated in the same PR.

3. **`versionscript_svs.lds` from v1-cpp-baseline is not needed.** The
   upstream `vmsdk/versionscript.lds` now covers libstdc++ template
   locals via `_ZNSt*` / `_ZNKSt*` / `_ZSt*` / `_ZTISt*` / `_ZTVSt*` /
   `_ZTSSt*` wildcards. Drop the SVS-specific version script during
   Phase 3.

4. **Unit-test builds do not link `memory_allocation_c_api.cc`.** Any
   Phase 3 test that asserts on `used_memory_bytes` must live in the
   integration-test suite; unit tests only see explicit `Report*`
   calls, not the automatic malloc-side accounting.

### 2026-09-10 -- v1-cpp-baseline frozen; unified nightly plan abandoned

The upstream unified C++ runtime nightly ([SVS-1]) with PRs [#315](https://github.com/intel/ScalableVectorSearch/pull/315), [#326](https://github.com/intel/ScalableVectorSearch/pull/326), and
[#345](https://github.com/intel/ScalableVectorSearch/pull/345) will not be published. Deferred compression ([#326](https://github.com/intel/ScalableVectorSearch/pull/326)) and LeanVec OOD
remain open upstream; the phase plan for merging them into the C++ baseline
is therefore obsolete. The C++ baseline was frozen and tagged instead, and
the scope of v1 was narrowed.

Summary of what changed:

- **v1 scope narrowed to open compression only (FP32/FP16/SQ8).** LVQ and
  LeanVec variants remain wired in the code for PoC continuity but are
  annotated `v2 (proprietary)` in `src/indexes/vector_svs.h`, `.cc`, and
  `docs/commands/ft.create.md`. This is documented via the annotation
  commit `91c2a78` on `intel-svs-vamana`.
- **[CEE-0a] (deferred compression merge) and [CEE-0b] (LeanVec OOD) did
  not happen and will not happen on this branch.** Their branches are
  preserved as `archive/svs-deferred-compression-cpp-api-unmerged` and
  `archive/svs-leanvec-ood-cpp-api-unmerged` on `eshenayo/valkey-search`
  origin.
- **[CEE-0c] (RDB persistence) merged as PR [#7](https://github.com/eshenayo/valkey-search/pull/7).** Memory reporting merged
  as PR [#6](https://github.com/eshenayo/valkey-search/pull/6). Both are in `intel-svs-vamana`.
- **[CEE-0d] complete.** Frozen at `91c2a78` with annotated tag
  `v1-cpp-baseline` (not `intel-svs-vamana-v1-cpp-baseline` -- the shorter
  name was used).
- **[CEE-1] rebase strategy changed.** `intel-svs-vamana` is now 48 commits
  behind `upstream/main` (was 6 at the earlier snapshot). Attempting to
  merge/rebase produces 7 conflicts, one of which is a modify/delete on
  the memory allocation machinery deleted by upstream `[#1360](https://github.com/valkey-io/valkey-search/pull/1360)` -- a rework
  that valkey-search's SVS memory reporting integration depends on for
  `ReportAllocMemorySize` / `ReportFreeMemorySize`.

  **Decision:** Phase 1 will branch from current `upstream/main` directly
  and re-express the SVS integration against the new upstream state
  one-by-one with per-commit verification. The `v1-cpp-baseline` tag is a
  reference point (for behavior parity checks), not a merge base.

- **Upstream context to fold into Phase 1 work (new work surface beyond
  the original plan):**
  - **`[#1360](https://github.com/valkey-io/valkey-search/pull/1360)` New memory allocation machinery** -- deletes
    `vmsdk/src/memory_allocation_overrides.cc` (405 lines), rewrites
    `.h`, and adds `deferred_init.{cc,h}` + `memory_allocation_c_api.cc`.
    The SVS memory reporting integration must be re-wired against the
    new `VMSDK_ENABLE_MEMORY_ALLOCATION_OVERRIDES` API surface. Also
    changes `versionscript.lds` (may obsolete `versionscript_svs.lds`).
  - **`[#1325](https://github.com/valkey-io/valkey-search/pull/1325)` VectorRegistry lifecycle, multi-DB isolation, server
    event handling** -- changes the lifecycle expectations that
    `LoadTrackedKeys` and `VectorRegistry::Track` were built on. The
    RDB load-ordering note in the earlier revision is still valid but
    the callsite plumbing may have shifted.
  - **`[#1360](https://github.com/valkey-io/valkey-search/pull/1360)` also changes the `vmsdk::memory_allocation` include
    graph** -- SVS integration includes must be audited when re-wiring.
  - **`[#1310](https://github.com/valkey-io/valkey-search/pull/1310)` Reapplies indexing for zero-length keys** -- orthogonal
    but touches the vector-base indexing path.
  - **`[#1292](https://github.com/valkey-io/valkey-search/pull/1292)` Multi/exec fork drain** -- affects the fork-based RDB
    save path the SVS integration piggybacks on.
  - **`[#1374](https://github.com/valkey-io/valkey-search/pull/1374)` versionscript.lds keeps std symbols local** -- may
    interact with the SVS integration's symbol visibility.
  - **`[#1001](https://github.com/valkey-io/valkey-search/pull/1001)` FLOAT16/BFLOAT16** -- VectorBase now natively supports
    additional element types. SVS wraps its own FP16 storage kind;
    the mapping may need alignment.

- **Ordering for Phase 1:** apply one upstream-affected surface at a
  time, run the CI checks skill after each, verify no regressions
  against `v1-cpp-baseline`. Suggested order:
  1. Memory allocation rewiring ([#1360](https://github.com/valkey-io/valkey-search/pull/1360)).
  2. VectorRegistry lifecycle adjustments ([#1325](https://github.com/valkey-io/valkey-search/pull/1325)).
  3. Everything else in the C API migration (Phases 2-5 as originally
     drafted, but starting from the post-merge state).

### 2026-08-27 -- Findings folded in from RFC review rounds

Reviewer comments and background research on the RFC branch surfaced several
items that revise or tighten this plan. Summary of what changed downstream in
this document:

- **Filter parity (Phase 3, C API mapping row for `svs_index_search_topk`):**
  Verified both codebases -- valkey-io/valkey-search@6a5644a for HNSW, and
  intel/ScalableVectorSearch `main` at `c57d2ad` (post-PR [#363](https://github.com/intel/ScalableVectorSearch/pull/363) production
  refactor; [#363](https://github.com/intel/ScalableVectorSearch/pull/363) merged to `main` at `21d4dbd5` on 2026-08-18) for SVS.
  The [#363](https://github.com/intel/ScalableVectorSearch/pull/363) refactor did not touch the filter algorithm: all five
  behavioral gates verified identical to the [#352](https://github.com/intel/ScalableVectorSearch/pull/352) dev-branch code.
  Neither backend implements true edge-gated inline filtering. HNSW gates
  only result-heap admission (`third_party/hnswlib/hnswalg.h:550-578`),
  not the expansion frontier; SVS applies the filter post-traversal per
  batch (`bindings/c/src/filtered_search.hpp:200-223`, `filtered_topk_search`
  at `:155-237`) and returns an empty result set when observed hit rate
  falls below the `filter_rate` hint (pre-search at `:185-190`; per-batch
  at `:218-222`; documented contract at `bindings/c/include/svs/c/svs_c.h:762-772`).
  Two distinct upstream asks captured below; one is a behavior fix, one
  is a semantic fix.
- **`filter_rate` population contract:** the C API expects the fraction of
  the index that passes the filter, in `[0.0, 1.0]`. valkey-search populates
  it from `qualified_entries / vector_index->GetTrackedKeyCount()` (float,
  clamped, zero-index guarded). Not a raw count.
- **RDB load ordering (Phase 4):** `LoadTrackedKeys` at
  `vector_base.cc:449-464` re-opens each persisted key in the live keyspace
  and re-registers it with `VectorRegistry::Instance().Track` before per-key
  index references are restored. Missing or altered payloads short-circuit
  with `DataLossError` (`vector_base.cc:460-462`). The SVS load path must
  run after this so it sees canonical raw bytes for any post-load
  consistency check. `RAW_VECTOR_STORAGE=DROP` remains correct under this
  ordering; the "post-restart bytes unavailable" framing that appeared in
  the RFC was wrong.
- **Submodule CMake target names (Phase 2):** SVS exports its CMake package
  as `svs`, not `svs_pro` / `svs_runtime` / `svs_c`. Use
  `find_package(svs REQUIRED)` with `svs::svs` / `svs::svs_shared_library`
  targets. The prior "verify CMake target name" TODO is resolved.
- **Parameter validation at FT.CREATE:** `CONSTRUCTION_WINDOW_SIZE` must be
  `>= GRAPH_MAX_DEGREE`; `ALPHA` default is metric-specific (1.2 for L2,
  0.95 for IP/COSINE, with `>= 1.0` and `< 1.0` ranges respectively).
- **CI validation gate on SVS pin bumps:** the submodule pin is a specific
  immutable commit SHA (drawn from SVS `main` post-PR [#363](https://github.com/intel/ScalableVectorSearch/pull/363) merge). Every
  bump runs symbol-presence probes for the required `svs_*` exports and
  ABI layout checks on the versioned vtable structs.
- **MODULE UNLOAD/LOADEX is not a supported reload path** for
  valkey-search: the module registers a custom data type via
  `ValkeyModule_CreateDataType` at `rdb_serialization.cc:315`. Deployment
  guidance in downstream docs must document server-restart or rolling
  replacement instead. Not a Phase blocker; a deployment-doc concern.
- **ARM64:** architecturally possible from the submodule integration but
  not shipped or CI-exercised in this migration. Any ARM64 target requires
  adopter-side validation (build enablement + create/add/search/delete
  smoke test).

