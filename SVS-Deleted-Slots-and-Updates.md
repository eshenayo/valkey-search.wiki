# SVS: Deleted slots and updates

[← SVS Migration: Status](SVS-valkey‐search-submodule-Migration-Plan)

**Status: In progress (updated 2026-12-14).** Background consolidation ([#77](https://github.com/eshenayo/valkey-search/pull/77)) merged into `intel-svs-vamana-submodule` on 2026-12-02, and SVS [#487](https://github.com/intel/ScalableVectorSearch/pull/487) (cheaper compaction, two-stage delete) merged on 2026-12-07; fork [#83](https://github.com/eshenayo/valkey-search/pull/83) (draft) moves #1577 to SVS main with it. The remaining problem is SVS's exclusive compaction, which still pauses the index. With the best configuration measured so far (SVS [#508](https://github.com/intel/ScalableVectorSearch/pull/508) exact reverse edges, draft, plus [#512](https://github.com/intel/ScalableVectorSearch/pull/512), background repairs, a 1K-delete trigger and 16 repairs per drain turn), the median compaction on AWS at 1M is 34-62 ms and the worst search 195-563 ms against 114 ms for HNSW (at matched recall). Optimization work continues if necessary. Background repairs ([#88](https://github.com/eshenayo/valkey-search/pull/88)) wait for SVS [#510](https://github.com/intel/ScalableVectorSearch/issues/510) / [#512](https://github.com/intel/ScalableVectorSearch/pull/512): with package `2026-12-09-262`, the C API repro still fails 4.5-7.5% of rounds without a lock, although the benchmark runs returned no short results. Current results: [2026-12-10 meeting page](SVS-Valkey-Meeting-2026-12-10#2c-cost). A BGSAVE, SAVE or SHUTDOWN that lands on a compaction waits only for the rest of that pass (about 30-45 ms at 1M); see [Persistence during compaction](#persistence-during-compaction-2026-12-14).

SVS deletes are soft: a deleted vector keeps its slot until the index is consolidated, which repairs the graph, and compacted, which frees the slots. valkey-search runs both in a background pass once deleted slots reach the trigger (by default 1,024 deleted slots, whatever the index size, as of fork #88; previously 25% of the live vectors, at least 1,024); compaction blocks the index while it runs.

## Decisions

- **2026-11-19:** in-place updates through SVS `update_entries` ([#467](https://github.com/intel/ScalableVectorSearch/pull/467) / [#468](https://github.com/intel/ScalableVectorSearch/pull/468)) work but cost too much, even with fine-grained locking. Valkey uses a **Redis-style mode** instead:
  - an update is a soft delete plus an insert;
  - consolidation runs in the background;
  - compaction is triggered by the deleted count.
- **2026-11-19:** no public C API change to expose internal ids for now. Speeding up compaction with Valkey's deleted-slot ids is a separate SVS discussion.
- **2026-11-12:** update-based slot reuse was measured at about 4x slower writes and parked.

## Fork PR #77: background consolidation

[#77](https://github.com/eshenayo/valkey-search/pull/77) (merged into `intel-svs-vamana-submodule` on 2026-12-02, at `88d8de5d`) implements the Redis-style mode for `FINE_GRAIN` indexes:
- it tracks deleted ids per index, reported as FT.INFO `deleted_slots`;
- it consolidates in a writer-pool task instead of in the deleting client's request (the task queues behind the writes already waiting);
- FT.INFO no longer waits for SVS: `memory_bytes` is refreshed off the main thread;
- shutdown waits for a running consolidation instead of aborting.


## Results so far (2026-11-20)

Cohere 768-d with COSINE. HNSW and SVS use matched parameters (`M` = `GRAPH_MAX_DEGREE` / 2, the same construction window and `EF_RUNTIME`).

| Overwrites | HNSW | SVS FP32 | SVS SQ8 | SVS LVQ4X8 | SVS LeanVec4X8 |
|---|---|---|---|---|---|
| Writes/s, inline → #77 | 1,648 → 1,585 | 1,150 → 1,679 | 1,226 → 2,120 | 703 → 1,916 | 1,577 → 2,605 |
| Worst search with #77 | 0.10-0.17 s | 9.3-10.3 s | 11.2-11.4 s | 16.5-17.8 s | 5.9-8.7 s |

- **Throughput:** #77 raises SVS write throughput 1.5-2.7x, so compressed SVS now out-writes HNSW.
- **Stall:** the worst-case stall is SVS's exclusive compaction, which still pauses the index for seconds.
- **Concurrent writes:** SVS writes running alongside searches were prototyped and are doable, but not worth it. At matched parameters there was no search-QPS gain, about 6-7% more writes, and longer worst-case stalls.

## Shortening the stall

Compaction stays on the update path: the C API's `add_points` doesn't refill consolidated slots. The work is making each compaction as short as possible. The current best configuration:

- **Exact reverse edges** (SVS [#508](https://github.com/intel/ScalableVectorSearch/pull/508), in review): compaction no longer rebuilds the reverse edges over the whole graph, so a small trigger is practical.
- **Background repairs** (fork [#88](https://github.com/eshenayo/valkey-search/pull/88)) on SVS's two-stage delete ([#487](https://github.com/intel/ScalableVectorSearch/pull/487), merged) with the concurrent-delete fix ([#512](https://github.com/intel/ScalableVectorSearch/pull/512), in review): 90-94% of deletes are repaired before each compaction.
- **Background consolidation and compaction** (fork [#77](https://github.com/eshenayo/valkey-search/pull/77), merged), on `search.svs-maintenance-threads`.
- **Trigger:** 1K deletions, with 16 repairs per drain turn (the defaults in fork #88), chosen in a 2026-12-09 sweep from 1K to 16K ([meeting page](SVS-Valkey-Meeting-2026-12-10#2c-cost); configuration on fork branch [`bench/svs-best-config-not-for-merge`](https://github.com/eshenayo/valkey-search/tree/bench/svs-best-config-not-for-merge)).
- **SVS [#438](https://github.com/intel/ScalableVectorSearch/issues/438)** (`reuse_empty` in `FINE_GRAIN` `add_points`): still under investigation, but early results weren't promising, so it may not be the path forward.

Results on AWS (r8i.4xlarge server, Cohere 1M, 20 minutes of overwrites): at matched recall (recall@10 0.95), median compaction 34-62 ms, worst search 195-563 ms against 114 ms for HNSW, and search p99 below HNSW's (3.7-6.9 ms against 12.0 ms). Details on the [meeting page](SVS-Valkey-Meeting-2026-12-10#2c-cost).

## Persistence during compaction (2026-12-14)

Fork #88 (`e7ffe903`, with its defaults: 1024-delete trigger, 16 repairs per turn) on SVS `f76cbd0d`, AWS r8i.4xlarge server, Cohere 1M, 64 writers overwriting with closed-loop searches. Two runs: saves at random times (HNSW, FP32, SQ8), and an experiment build whose client fires each BGSAVE, SAVE and SHUTDOWN at the start of a compaction pass (FP32, SQ8; 35 of 36 commands sent during a running pass).

| | HNSW | SVS FP32 | SVS SQ8 |
|---|---|---|---|
| BGSAVE command (fork), random / during a pass | 51-60 ms / - | 67-83 / 88-108 ms | 53-78 / 77-87 ms |
| Writes stalled during a BGSAVE | 30-37 s | 30-36 s | 23-24 s |
| Copy-on-write | 55-56 MB | 55-62 MB | 53-63 MB |
| SAVE | 27.6-27.7 s | 26.9-27.7 s | 18.3-19.1 s |
| SHUTDOWN SAVE, random / during a pass | 30.2 s / - | 30.3 / 29.1 s | 21.1 / 20.5 s |

- **A BGSAVE during a pass** waits for the pass to finish before it forks (29-47 ms here), then saves as usual. A pass that is queued but not yet running adds nothing.
- **SAVE and SHUTDOWN** (SAVE or NOSAVE) during a pass let the pass finish first and took no longer than without overlap. Every shutdown exited with code 0.
- **Writes stall for the whole BGSAVE** on every index type, HNSW included: valkey-search suspends the writer pool until the child exits. Searches stall only for the fork.
- No short results; recall@10 0.93-0.96.
- Caveats: saves went to a RAM disk, so they exclude disk writes; one run per cell.

## Testing

Done:
- the compaction stall against index size (100K, 300K, 1M);
- a 60-minute soak (recall, memory and deleted slots stay flat);
- small machines (8 and 16 cores);
- a sweep of the compaction trigger;
- parallel compaction;
- SVS #487, with and without background repairs (local);
- LeanVec, LVQ and the best-configuration runs on AWS (2026-12-07 to 2026-12-09; [meeting page](SVS-Valkey-Meeting-2026-12-10));
- persistence during compaction: BGSAVE, SAVE and SHUTDOWN at random times and forced into running passes (AWS, 2026-12-11 and 2026-12-14).

In progress and next:
- the AWS open loop at a lower search rate, so its tails separate the stall from queueing;
- the 1M open-loop measurement, which counts each search's delay from its scheduled time;
- a second batch: other delete patterns, timeouts, query types during compaction, replication during compaction, several indexes or shards, memory headroom, and a Redis baseline.

## Related

- [Save and load](SVS-Save-and-Load): a save no longer rewrites the index (SVS #470).
- Fork [#59](https://github.com/eshenayo/valkey-search/issues/59) / [#67](https://github.com/eshenayo/valkey-search/pull/67): BGSAVE compaction.
- SVS [#469](https://github.com/intel/ScalableVectorSearch/issues/469) (closed 2026-11-23): reverse-edge growth under update churn. Only the update path is affected; reopen it if that path comes back.
