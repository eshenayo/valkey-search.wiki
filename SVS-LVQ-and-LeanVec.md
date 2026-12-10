# SVS: LVQ and LeanVec (proprietary implementation)

[← SVS Migration: Status](SVS-valkey‐search-submodule-Migration-Plan)

**Status: In progress.** The feature is complete ([#62](https://github.com/eshenayo/valkey-search/issues/62), closed 2026-11-18). Tuning and SVS dependencies are tracked in [#80](https://github.com/eshenayo/valkey-search/issues/80). The upstream PR (PR2) isn't opened yet.

LVQ and LeanVec are proprietary, so they live on fork branch `intel-svs-vamana-submodule-leanvec-lvq`. It links the prebuilt SVS C API with `--svs-prebuilt`. All seven kinds are created, convert at `TRAINING_THRESHOLD`, and save and load:
- `LVQ4`, `LVQ8`, `LVQ4X4`, `LVQ4X8`;
- `LEANVEC4X4`, `LEANVEC4X8`, `LEANVEC8X8`.

LeanVec trains out-of-distribution by default (`TRAINING_QUERY_COUNT`; 0 for PCA). CI runs the `SVS` workflow, and `ci/svs_intel_evidence.sh` posts results from an Intel host.

## Branch (as of 2026-12-09)

| | |
|---|---|
| Head | `8ddda913` (merge of [#85](https://github.com/eshenayo/valkey-search/pull/85)) |
| Behind the submodule branch | 92 commits: the submodule branch merged valkey-io main after 1.3.0 on 2026-12-08 (79 upstream commits, then DCO remediation, test and format fixes) and added six commits on 2026-12-09; this branch hasn't yet |
| SVS | prebuilt nightly `svs-c-api-no-omp-2026-12-02-232` (SVS main with #470, #477, #487); source builds use SVS `265a8f8` |
| Known issue | On the Xeon 6975P (AWS r8i), repeated searches on FP16 / LVQ / LeanVec storage can return different results; `test_converts_at_threshold_and_survives_reload` can fail there. Fork [#86](https://github.com/eshenayo/valkey-search/issues/86), SVS [#504](https://github.com/intel/ScalableVectorSearch/issues/504) |

## Remaining work

| Item | Status |
|---|---|
| Sync to valkey-search 1.3.0, after the submodule branch | Ready to start: merge the submodule branch (synced 2026-12-08), which also brings upstream [#1669](https://github.com/valkey-io/valkey-search/pull/1669) (`FT.SEARCH` reply path) |
| Adopt the SVS save/load package; see [Save and load](SVS-Save-and-Load) | **Done 2026-12-03** ([#85](https://github.com/eshenayo/valkey-search/pull/85)) |
| The ~9 s pause while LeanVec trains out-of-distribution (it runs under the index's write lock) | Not started |
| Conversion cost and tuning beyond 768-d: the memory estimate, LeanVec window and `REDUCE` guidance, FP16 → FP32 memory | Not started |
| File the SVS asks below, with data | Not started |
| Separate training queries ([#63](https://github.com/eshenayo/valkey-search/discussions/63)); the converted index's sync kind | Not started |
| [#18](https://github.com/eshenayo/valkey-search/pull/18) review leftovers: under upstream [#1225](https://github.com/valkey-io/valkey-search/pull/1225) the source-mode library needs `STATIC` and the `-svs-prebuilt` suffix moves; the PR text says `find_package` but the code uses FetchContent; move to release binaries once there are any | Not started |
| LTO: release builds pass `-flto` only at link time, so no object carries LTO data. Add it at compile time and measure | Not started |

## SVS asks (from [#80](https://github.com/eshenayo/valkey-search/issues/80))

1. **SVS keeps its own copy of the uncompressed vectors.** A `NONE` index holds 3,787 B per 768-d vector on top of the keyspace's 3,072 B; HNSW indexes the keyspace's vectors in place. This needs an SVS storage that reads FP32 vectors from caller-owned memory.
2. **Concurrent adds into compressed storage build worse graphs on IP and COSINE.** With compressed inserts, `FINE_GRAIN` needs 15-45% larger windows than `NONE` at recall 0.98 (Cohere, OpenAI). DBpedia with L2 shows no penalty. An untested lead: SVS builds with alpha 1.2 for L2 and 0.95 for IP / COSINE.
3. **Converting after the full load builds better LeanVec graphs than converting early.** On Cohere 1M x 768, LeanVec at 0.98 needs about W70 against W260 when converted at 10k. A live index can't convert late.
4. **SQ8's recall tops out at about 0.94-0.96.** Its scale comes from the calibration sample's min and max.
5. **The pin is a nightly built from an open PR.** It should move to a versioned release.

## Graph-quality findings

From C API runs, report of 2026-11-12 and follow-up of 2026-11-20:
- **Build-to-build variance:** it comes from insertion order (about 25% on LeanVec's 0.98 window), so benchmarks should report more than one build.
- **Compressed from the start:** inserting everything into compressed storage is about as good as converting at 10k.
- **Not factors:** batch size (1, 1k or 10k) and the matrix training sample.
- **Open:** Redis windows measured elsewhere are about 3x these for the same setup, so the two setups differ somewhere.
