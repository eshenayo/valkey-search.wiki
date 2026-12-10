# Valkey Search community call: 2026-12-03

[<- Home](Home)

Notes from the Valkey Search community call on 2026-12-03.

## Memory use and prioritization

- To keep the responsibility inside the search module and avoid larger architectural changes in Valkey core, Allen Samuels suggested a new data type, in addition to JSON, with semantics and commands similar to Hash.
- Being able to reconstruct and query an approximation from the compressed version is sufficient.

## Policy on ingestion

- An incoming vector can be rejected if it doesn't match expectations, for example when the index is unusable. Incoming data is pre-processed at ingestion so it can be rejected there; once data is accepted, it is always expected to be queryable.
- Valkey Search currently has two paths:
  1. **Redis-style:** reject the whole record if a single field is invalid.
  2. **Per field:** valid fields are accepted, and invalid fields are set to empty (which is acceptable).
- In its next iteration, the project moves to the Redis-style path only, for compatibility.
- When a record is rejected, a delete is issued, but outside the scope of the search module.
- An index must stay valid once data is ingested; it must not reach a hard error state. A wait is acceptable; a broken index is not.
- Loading from disk applies the same rejection.

## Compaction

- Compaction maintenance tasks should use the existing read / write (mutating / immutable) locking mechanism and thread pool.
- Nothing should change during a compaction, and no index should decay to an invalid state during one.
- A compaction should be triggered through an API call, configurable by time or count, with a default policy.
- A compaction window shouldn't exceed a read or write (for example, tens of milliseconds); we don't want a compaction window longer than a query window. If it does, consider how to time-slice it over several windows until it completes.
- The setup cost of more frequent compaction / maintenance, compared with less frequent but larger passes, should be known in terms of time.
- Large operations should ideally be batched. If they aren't architected that way today, they should be.
- Reloading the cache can be considered the cost of doing business to keep queries fast.

## Upcoming changes

- **Space compaction scheme** (a strategy, not a semantic change): consolidate multiple key maps into a single contiguous chunk of memory, with a key pointing to that blob.

## Next steps

- Present the proprietary (LVQ / LeanVec) build approach and the compaction cost at next Thursday's Valkey meeting (2026-12-10).
