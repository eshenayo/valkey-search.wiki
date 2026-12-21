# SVS_VAMANA (open build): merge readiness for #1577

[<- Home](Home)

A one-page summary for reviewers of [valkey-io/valkey-search#1577](https://github.com/valkey-io/valkey-search/pull/1577), which adds the `SVS_VAMANA` vector index. The PR description has the details; this page shows where the PR stands and what is left before merge. Status as of 2026-12-21. The PR numbers used below are listed in [What the PR numbers mean](#what-the-pr-numbers-mean).

## Readiness

![Merge readiness board](images/svs-1577-readiness.png)

| Status | Item | Next | Tracking |
|---|---|---|---|
| DONE | Feature scope; first approval (2026-10-22) | - | [#1577](https://github.com/valkey-io/valkey-search/pull/1577) |
| DONE | Non-mutating save, two-stage delete | merged in SVS | SVS [#470](https://github.com/intel/ScalableVectorSearch/pull/470), [#477](https://github.com/intel/ScalableVectorSearch/pull/477), [#487](https://github.com/intel/ScalableVectorSearch/pull/487) |
| DONE | Sync with main and DCO | synced with main again on 2026-12-21 (4 upstream commits since the 2026-12-17 sync; two import-list conflicts, and upstream #1684 added the same `cancel::Token::IsCancelledNow()` the PR had, so the PR's copy is dropped). Mergeable, and DCO passes. Locally: unit tests, the full integration suite (1365 passed, 24 skipped), clang-format and gating clang-tidy pass | [#1577](https://github.com/valkey-io/valkey-search/pull/1577) |
| DONE | SQ8 exact re-rank | merged into the PR branch (2026-12-12) | fork [#92](https://github.com/eshenayo/valkey-search/pull/92) |
| DONE | Huge-page allocator assumes 2 MiB pages (reviewer-flagged) | merged into the PR branch (2026-12-15): SVS blocks use upstream's THP allocation ([#1647](https://github.com/valkey-io/valkey-search/pull/1647)) and follow `disable-thp` and `vector-chunk-huge-pages`; verified on AWS with THP `madvise`, `always` and `never` | fork [#65](https://github.com/eshenayo/valkey-search/issues/65), [#93](https://github.com/eshenayo/valkey-search/pull/93) |
| IN PROGRESS | Pin the SVS submodule | 26f9bccf was chosen on 2026-12-17. On 2026-12-18 the stack merged SVS main (including range search #507) and its top is now #518's head 8e75d481, which contains 26f9bccf; the commit to pin is being confirmed. What the pin needs: one commit with the fixes #1577 needs, including SVS #518: SVS main since #498 can leave a few concurrently added vectors unreachable, which a valkey-search concurrent-add test catches (20 of 1,600 runs fail on #498's commit, 0 of 1,600 with #518). Known SVS issue at this commit: a C API reproducer (5 live vectors, one-thread pool, compaction only) loses a vector in 29 of 100 rounds, from a #528 change that batches compaction's consolidation (report to SVS pending). In valkey-search, a 5-document overwrite test (17,500 updates, 17 consolidation or compaction passes per run) passes 20 of 20 runs on this commit. The commit has to stay fetchable after the stack is rebased or merged (an SVS tag or branch at it). Then merge into the PR branch; after #1577 merges, move to the SVS release | fork [#83](https://github.com/eshenayo/valkey-search/pull/83) |
| TO DO | Behavior near `maxmemory` | defer maintenance when memory is near the limit | - |
| TO DO | Maintenance on the existing thread pools (community ask, 2026-12-03) | no per-call threads | fork [#91](https://github.com/eshenayo/valkey-search/issues/91) |
| TO DO | Code-size cleanup; flaky test on one CPU | dead paths, unused proto, test consolidation | fork [#86](https://github.com/eshenayo/valkey-search/issues/86) |
| WAITING | Upstream CI and second review | upstream CI has never run on #1577: every workflow run waits on a maintainer's approval (the runs listed as failed from 2026-10-27 to 2026-11-06 expired after 30 days without running). Then the second review | [#1577](https://github.com/valkey-io/valkey-search/pull/1577) |
| BLOCKED | Background repairs and delete batching (optional, not required to merge) | the closed-loop fix (the concurrent-delete fix is merged). Both are rebased and pass the unit, integration and TSAN suites locally; not pushed yet. Found on the way: on a graph of 24 live vectors or fewer, SVS's per-delete repairs followed by a compaction can leave a vector that no search reaches (single-threaded reproducer; report to SVS pending). Workaround: an index under 256 live vectors leaves deletes to compaction. Delete batching brings the longest pass in a TTL wave from 2.0-2.5 s to 108-126 ms (1M x 768-d, AWS) | fork [#88](https://github.com/eshenayo/valkey-search/pull/88), [#94](https://github.com/eshenayo/valkey-search/pull/94), SVS [#510](https://github.com/intel/ScalableVectorSearch/issues/510) / [#528](https://github.com/intel/ScalableVectorSearch/pull/528) |
| IN PROGRESS | Regression check after the rebase onto main (1.3+) | no regression in compaction, consolidation, BGSAVE fork or copy-on-write (AWS, 1M x 768-d). SAVE is 5-9% slower on the new base, and HNSW slows by the same amount on the same hosts, so the cause is in the upstream merge, not SVS. Open: a local SQ8 churn slowdown with THP `madvise` (not seen on AWS with THP `never`); testing with `vector-chunk-huge-pages no` | - |
| FOR REVIEWERS | Compaction pause; FP32 memory | documented; next: exact reverse edges and the centroid entry point, which brings the worst search below HNSW's in testing | [meeting page](SVS-Valkey-Meeting-2026-12-10) |
| FOR REVIEWERS | Mixed-architecture clusters (SVS needs x86_64 or aarch64 Linux on every node) | documented | fork [#58](https://github.com/eshenayo/valkey-search/issues/58) |

## Path to merge

```mermaid
flowchart LR
  A["Sync with main<br/>and DCO"] --> B["CI green"]
  B --> C["Cleanup,<br/>maxmemory, #91"]
  C --> D["Pin the SVS submodule<br/>(commit being confirmed)"]
  D --> E["Update PR description"]
  E --> F["Second review"]
  F --> G["Merge"]
  G --> R["Follow-up PR: move the pin<br/>to the SVS release"]
  H["Background repairs<br/>after the closed-loop fix"] -.->|"optional"| F
  classDef done fill:#0aac23,color:#191919,stroke:none
  classDef progress fill:#fbb315,color:#191919,stroke:none
  classDef todo fill:#f18a59,color:#191919,stroke:none
  classDef wait fill:#c9c9c9,color:#191919,stroke:none
  classDef blocked fill:#dc3c3d,color:#191919,stroke:none
  class A done
  class D progress
  class C todo
  class B,E,F,G,R wait
  class H blocked
```

## Architecture

```mermaid
flowchart LR
  C["FT.CREATE / HSET / DEL / FT.SEARCH"] --> IS["IndexSchema<br/>(unchanged)"]
  IS --> H["VectorHNSW"]
  IS --> F["VectorFlat"]
  IS --> S["VectorSVS<br/>(new)"]
  S --> API["SVS C API<br/>third_party/svs submodule, linked statically"]
  subgraph pools["Existing thread pools"]
    RP["reader pool: searches"]
    WP["writer pool: writes, background<br/>consolidation and compaction"]
  end
  S -.-> RP
  S -.-> WP
  S --> RDB["RDB: SVS stream save / load<br/>inside the index's section"]
```

- **Contained:** the SVS code lives in `VectorSVS` and the build. Shared code changes only through agreed hooks (vector-type checks, `vector_base` load hooks, `GetMinVersion`). The few other shared-code touches will be listed in the PR description when it is updated for the sync.
- **Pluggable algorithms:** upstream draft [#1877](https://github.com/valkey-io/valkey-search/pull/1877) proposes a registry for vector algorithms. It isn't needed to merge #1577; SVS would register as an algorithm once #1877 lands.
- **Deletes and maintenance:** SVS marks a deleted vector and reclaims its slot later. valkey-search consolidates and compacts in the background on the writer pool ([diagram and defaults](SVS-Valkey-Meeting-2026-12-10#2a-approach)).

## What landing #1577 brings

- **A third vector index** next to HNSW and FLAT: SVS's Vamana graph ([Intel Scalable Vector Search](https://github.com/intel/ScalableVectorSearch)), built from source as a git submodule and linked statically into `libsearch.so`.
- **Open-build kinds:** `FLOAT32` / `FLOAT16` vectors, `L2` / `IP` / `COSINE`, compression `NONE`, `FP16` and `SQ8`. LVQ and LeanVec are a separate, proprietary build ([LVQ and LeanVec](SVS-LVQ-and-LeanVec)), not part of this PR.
- **Throughput under churn, at matched recall** (recall@10 0.95): FP32 serves 1.3x HNSW's searches/s and SQ8 2.2x (with SQ8 re-rank it reaches 0.95 at window 50, like FP32); FP32 takes 1.7x its writes/s and SQ8 1.9x.
- **Search p99** is below HNSW's: 3.8 ms (SQ8) and 6.9 ms (FP32), against 12.0 ms.
- **Non-mutating save** (comes with the SVS submodule update): SAVE 0.86 s, BGSAVE 0.99 s with 21 MB of copy-on-write, DEBUG RELOAD 3.32 s, on a 50K x 128-d index with about 5.2K deleted slots. Deleted slots survive the save, and the next consolidation reclaims them.

![Searches per second under churn, and server peak RSS](images/svs-1577-qps-memory.png)

![Worst search and search p99 under churn](images/svs-1577-latency.png)

**Known gaps** (stated in the PR, not hidden by the charts):
- **Worst search:** 463 ms (SQ8) and 563 ms (FP32), against 114 ms for HNSW. Compaction blocks the index while it runs; its median is 39-42 ms, and the worst search tracks the one long pass per run. Compaction runs for every compression kind (`NONE`, `FP16`, `SQ8`); the SQ8 conversion at `TRAINING_THRESHOLD` is a separate, one-time pause. Details: [2026-12-10 meeting page](SVS-Valkey-Meeting-2026-12-10#2c-cost).
  - **Next fix measured:** with the centroid entry point (SVS #525), the longest compaction drops to 52 ms (FP32) and 56 ms (SQ8), and the worst search to 92 ms and 69 ms, below HNSW's 114 ms. On the same builds without #525 they were 326 / 298 ms and 332 / 301 ms. Writes are 1-5% lower with #525 at a fixed search rate. One run per number ([results on #525](https://github.com/intel/ScalableVectorSearch/pull/525#issuecomment-7713393449)).
- **FP32 memory:** 1.8x HNSW's peak RSS (FP32 only), because SVS keeps its own copy of each vector. SQ8 is about 1.3x (1.26x).

**Coming improvement (not needed to merge):**
- **Range queries (`VECTOR_RANGE`) through inline range search** (SVS #507). Today an `SVS_VAMANA` range query fetches up to `search.max-nonvector-search-results-fetched` nearest neighbors and, when that fetch fills while still inside the radius, scans every vector exactly. With #507, the search stops at the radius instead, which will improve range-query performance. #507 is merged in SVS; it lands after #1577, once the SVS submodule is updated to include it.

**Data:**
- **Search and memory:** Cohere 1M x 768-d, COSINE, 20 minutes of overwrites, AWS r8i.4xlarge server. HNSW `M 16`, SVS `GRAPH_MAX_DEGREE 32`, both with construction window 200 and `EF_RUNTIME 50`. Best configuration: exact reverse edges and the concurrent-delete fix, background repairs, 1K-delete trigger; these are pending changes, not yet in #1577. SQ8 with re-rank at its default of 20 candidates (2026-12-11 run). One run per bar. Every kind's search window calibrated to recall@10 0.95. Full method on the [meeting page](SVS-Valkey-Meeting-2026-12-10#deep-dive-best-configuration-and-method).
- **Save:** 50K x 128-d with about 5.2K deleted slots, median of 3 runs ([SVS #470 comment](https://github.com/intel/ScalableVectorSearch/pull/470)).

## What the PR numbers mean

| Name on this page | PR | What it does | State |
|---|---|---|---|
| Non-mutating save | SVS [#470](https://github.com/intel/ScalableVectorSearch/pull/470), [#477](https://github.com/intel/ScalableVectorSearch/pull/477) | Saves an index without consolidating or compacting it first | merged |
| Two-stage delete | SVS [#487](https://github.com/intel/ScalableVectorSearch/pull/487) | Splits a delete into a quick mark and a graph-repair task run later; also refactors compaction for the concurrent index | merged |
| Exact reverse edges | SVS [#508](https://github.com/intel/ScalableVectorSearch/pull/508) | Keeps each vector's list of incoming edges exact, so compaction no longer rebuilds them by scanning the whole graph | in review |
| Concurrent-delete fix | SVS [#512](https://github.com/intel/ScalableVectorSearch/pull/512) | Fixes [#510](https://github.com/intel/ScalableVectorSearch/issues/510): concurrent two-stage deletes could leave an index whose searches return too few results | merged |
| Closed-loop fix | SVS [#528](https://github.com/intel/ScalableVectorSearch/pull/528) | Fixes the remaining case of #510: rarely, only circular connections survived a consolidation, so part of the graph could be cut off from the entry point | in review |
| Exception safety | SVS [#518](https://github.com/intel/ScalableVectorSearch/pull/518) | Makes SVS index updates exception-safe; its pruning change also fixes vectors added concurrently that searches could never reach ([repro on #518](https://github.com/intel/ScalableVectorSearch/pull/518#issuecomment-7781363262)) | in review |
| Inline range search | SVS [#507](https://github.com/intel/ScalableVectorSearch/pull/507) | Range search inside the Vamana index classes: a range query stops at the radius instead of fetching a fixed number of neighbors | merged (2026-12-17) |
| Centroid entry point | SVS [#525](https://github.com/intel/ScalableVectorSearch/pull/525) | Keeps a running centroid of the live vectors, so replacing a deleted entry point no longer computes a medoid over the whole index under the exclusive lock; builds on exact reverse edges and the closed-loop fix | in review |
| Background consolidation | fork [#77](https://github.com/eshenayo/valkey-search/pull/77) | valkey-search consolidates and compacts deleted slots in a background pass on the writer threads | merged into the PR branch |
| SQ8 re-rank | fork [#92](https://github.com/eshenayo/valkey-search/pull/92) | Re-scores each SQ8 KNN's top candidates with exact distances, so SQ8 reaches the same recall at a much smaller search window | merged into the PR branch |
| SVS submodule update | fork [#83](https://github.com/eshenayo/valkey-search/pull/83) | Moves #1577's SVS submodule from v0.5.0 to a commit at the top of the compaction stack (#528, #508, #525, #518). The PR pins [07ada20e](https://github.com/intel/ScalableVectorSearch/commit/07ada20ed5) today; [26f9bccf](https://github.com/intel/ScalableVectorSearch/commit/26f9bccf03) was chosen on 2026-12-17, and the final commit is being confirmed because the #518 head has since moved. It has non-mutating save, two-stage delete, the compaction fixes and #518. SVS main is frozen for its 0.6 release, so the stack doesn't merge there before #1577. After #1577 merges, a small follow-up PR moves the submodule to the SVS release that contains them | in review |
| Background repairs | fork [#88](https://github.com/eshenayo/valkey-search/pull/88) | Runs each two-stage delete's repair task in the background, so compaction has little left to do | in review; waits on the closed-loop fix |
| Delete batching | fork [#94](https://github.com/eshenayo/valkey-search/pull/94) | Passes deletes to SVS a batch at a time, sized to the graph, so a burst of deletes (for example a TTL wave) doesn't cause one long compaction | draft; builds on background repairs |

## Questions for the second review

1. Is the compaction pause acceptable as documented, with exact reverse edges and the centroid entry point (SVS #508, #525) as the path to shorter pauses?
2. Is FP32's memory (SVS's own copy of each vector) acceptable for a first release, with SQ8 as the lower-memory option?
3. Mixed-architecture clusters: is documenting "x86_64 or aarch64 Linux on every node" enough for now (fork #58)?
4. The open questions already in the [PR description](https://github.com/valkey-io/valkey-search/pull/1577): the minimum-version stamp, sharing HNSW's limit configs, and the SQ8 conversion pause.
