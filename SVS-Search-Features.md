# SVS: Search features

[← SVS Migration: Status](SVS-valkey‐search-submodule-Migration-Plan)

**Status: Not started (updated 2026-12-09).** Range and filtered search work today through workarounds. Native support depends on SVS PRs that are still open. Interruptible searches are now possible in SVS (#484, merged 2026-12-08).

## Range search (`FT.SEARCH ... VECTOR_RANGE`)

- **Today:** SVS_VAMANA runs a top-k search with `k` up to `search.max-nonvector-search-results-fetched` (100,000) and keeps the in-range results. When the cap is reached with the farthest result still in range, it scans every stored vector. The cost is set by the cap, not by how many vectors match, and the fallback is O(N).
- **SVS [#480](https://github.com/intel/ScalableVectorSearch/pull/480)** (open, review required; closes our [#425](https://github.com/intel/ScalableVectorSearch/issues/425)) adds `svs_index_search_range`, with an ID filter and a per-query cap. The C++ side of SVS's filtered + range work moved from [#472](https://github.com/intel/ScalableVectorSearch/pull/472) / [#473](https://github.com/intel/ScalableVectorSearch/pull/473) (closed unmerged 2026-12-04) to [#507](https://github.com/intel/ScalableVectorSearch/pull/507) (range search in the core Vamana classes, open).
- **Next (not started):**
  - test #480 from source;
  - convert the radius for L2, IP and COSINE (SVS uses squared L2, and similarity for IP / COSINE);
  - check results against FLAT;
  - measure against today's approach;
  - post the results on #480.

  The mergeable change waits for #480 to merge; the 1.3 sync is done (2026-12-08).

## Filtered search

- **Today:** SVS applies the filter to batches of candidates after each graph traversal (`filter_rate = 0`). For very selective filters, the query planner evaluates the filter first and computes exact distances.
- **SVS work:**
  - [#442](https://github.com/intel/ScalableVectorSearch/pull/442) filtered top-k in the search buffer: changes requested, C++ only;
  - [#440](https://github.com/intel/ScalableVectorSearch/pull/440) adaptive filtered top-k by sampled pass rate: draft;
  - [#489](https://github.com/intel/ScalableVectorSearch/pull/489) top-k filtered search inside the Vamana indexes: open (replaces the closed [#472](https://github.com/intel/ScalableVectorSearch/pull/472));
  - [#502](https://github.com/intel/ScalableVectorSearch/pull/502) cancel predicate and completion flag for filtered search: open.

  These relate to our [#420](https://github.com/intel/ScalableVectorSearch/issues/420) (evaluate the filter during traversal) and [#415](https://github.com/intel/ScalableVectorSearch/issues/415) (document the `filter_rate() <= 0` contract). #440 would always sample the filter, even at `filter_rate() == 0`.
- **Next (not started):**
  - post the decision on #415: the C API returns everything, and Valkey decides;
  - fork [#21](https://github.com/eshenayo/valkey-search/issues/21): size the first batch of filtered searches, after measuring a selectivity sweep.

## Timeouts

Today a running SVS search can't be interrupted, so valkey-search checks the deadline right after each SVS call ([#40](https://github.com/eshenayo/valkey-search/pull/40)).

SVS [#484](https://github.com/intel/ScalableVectorSearch/pull/484) (merged 2026-12-08, closes our [#400](https://github.com/intel/ScalableVectorSearch/issues/400)) adds `svs_search_params_set_cancel`: `svs_index_search_topk` polls the callback once per visited node, and a cancelled search returns `SVS_ERROR_CANCELLED` with the neighbors found so far (from [#483](https://github.com/intel/ScalableVectorSearch/pull/483), merged 2026-12-02). It also changes filtered search: when the observed hit rate drops below `filter_rate`, it now returns the hits found so far instead of none.

- **Next (not started):** pass the query's deadline through the callback once the SVS pin includes #484 (after fork [#83](https://github.com/eshenayo/valkey-search/pull/83)'s pin); this would let a timed-out search stop early and could remove the `IsCancelledNow` addition to the shared cancellation token.
