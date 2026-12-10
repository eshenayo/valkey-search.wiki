# SVS: Save and load

[← SVS Migration: Status](SVS-valkey‐search-submodule-Migration-Plan)

**Status (updated 2026-12-03): SVS [#470](https://github.com/intel/ScalableVectorSearch/pull/470) merged on 2026-12-02.** The LVQ / LeanVec branch has it: [#85](https://github.com/eshenayo/valkey-search/pull/85) merged on 2026-12-03 with the `2026-12-02-232` package, superseding [#82](https://github.com/eshenayo/valkey-search/pull/82). The base branch takes it in follow-up [#83](https://github.com/eshenayo/valkey-search/pull/83) (draft), which moves the SVS pin to main with [#487](https://github.com/intel/ScalableVectorSearch/pull/487) (merged 2026-12-07) and #470.

## The problem

SVS's save consolidates and compacts every deleted slot first ([#421](https://github.com/intel/ScalableVectorSearch/issues/421)):
- a SAVE rewrites the whole index;
- a BGSAVE copies most of its pages in the forked child (copy-on-write);
- an index restored from RDB came back single-writer, because the stream load took no sync kind.

## SVS fixes

| SVS PR | What it does | State |
|---|---|---|
| [#470](https://github.com/intel/ScalableVectorSearch/pull/470) | Saves the concurrent (`FINE_GRAIN`) index's slots as they are, without consolidating or compacting. The non-concurrent index follows in a later PR | Merged 2026-12-02 (`ca88893`) |
| [#477](https://github.com/intel/ScalableVectorSearch/pull/477) | `svs_index_load_stream_dynamic_ex`, a stream load that takes a sync kind (our ask [#427](https://github.com/intel/ScalableVectorSearch/issues/427), now closed) | Merged 2026-11-17 |
| [#461](https://github.com/intel/ScalableVectorSearch/pull/461) | Skips consolidate and compact on a valid graph | Closed without merging |

## valkey-search side

- **LVQ / LeanVec branch:** merged in [#85](https://github.com/eshenayo/valkey-search/pull/85) (2026-12-03), which supersedes [#82](https://github.com/eshenayo/valkey-search/pull/82). Prebuilt builds use `svs-c-api-no-omp-2026-12-02-232`, built from SVS main with #470, #477 and #487:
  - restored indexes reload as `FINE_GRAIN`;
  - the deleted-slot count carries across a save;
  - a payload that kept its slots is marked with an SVS version no release has, so older readers (including #1577's code) rebuild it from the keyspace instead of failing.

  Source builds (SVS `265a8f8`) still consolidate and compact on save, and rebuild a kept-slot payload from the keyspace. Every save / load direction between prebuilt, source and older builds was checked end to end on 2026-12-03 (see #85's reviewer notes). The version check can't tell two nightlies apart, since both report 0.5.0; it covers this once builds pin SVS releases.
- **Base branch:** branch [`svs-save-load-470-477`](https://github.com/eshenayo/valkey-search/tree/svs-save-load-470-477), on #77, tested the same changes from source. They are ported onto #77 with SVS pinned at #487's head (which includes #470): a `FINE_GRAIN` save keeps the deleted-id list and writes it to the RDB header (proto field 8), and a load restores it. This is follow-up [#83](https://github.com/eshenayo/valkey-search/pull/83) (draft); SVS #487 merged on 2026-12-07, so it waits only for review.

## Results

Same host, 3 runs, median.

| SAVE / BGSAVE COW | With #470 / #477 |
|---|---|
| NONE, 50K x 128-d | 0.75 s / 29 MB |
| LVQ4X8, 20K x 768-d | 1.1 s / 21 MB |
| LeanVec4X8, 20K x 768-d | 1.0 s / 23 MB |
| NONE, 50K x 128-d, ~5.2K deleted (base branch, #77) | 0.86 s / 21 MB |

- **Deleted slots:** save time doesn't grow with them; NONE with 8,000 deleted saves in 0.7 s.
- **Unchanged:** recall, write throughput and RDB size (within 1%).
- **Reader lock:** a foreground SAVE keeps the writer lock. The reader lock didn't shorten search waits, because a foreground SAVE blocks Valkey's main thread anyway.

## Still open

- **Save and load against HNSW** (goal: parity). Done at 50K and 80K, [posted on #470](https://github.com/intel/ScalableVectorSearch/pull/470#issuecomment-7329461741) on 2026-12-01:
  - SVS's part of a save is 1.6-3x faster than HNSW's for every kind (FP32, SQ8, LVQ4X8, LeanVec4X8);
  - BGSAVE copy-on-write, cold restart, DEBUG RELOAD and replica full sync are on par or faster;
  - the RDB is 20-50% smaller;
  - SVS FP32 uses about 1.3x HNSW's memory (its own vector copy).

  The 1M runs were dominated by disk writes and are to be rerun with the RDB on tmpfs.
- **Fork [#59](https://github.com/eshenayo/valkey-search/issues/59) / [#67](https://github.com/eshenayo/valkey-search/pull/67)** (BGSAVE compaction in the forked child): likely superseded by #470 for `FINE_GRAIN` indexes; decide when [#83](https://github.com/eshenayo/valkey-search/pull/83) merges ([#82](https://github.com/eshenayo/valkey-search/pull/82) closed).
- **SVS [#426](https://github.com/intel/ScalableVectorSearch/issues/426)** (a documented, versioned stream format): not planned. On a version mismatch, valkey-search rebuilds from the keyspace.
