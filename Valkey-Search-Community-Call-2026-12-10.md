# Valkey Search community call: 2026-12-10

[<- Home](Home)

Notes from the Valkey Search community call on 2026-12-10. Material presented: [SVS_VAMANA build approach and compaction cost](SVS-Valkey-Meeting-2026-12-10).

## Proprietary / open delivery mechanism

The community would like vector algorithms to be better encapsulated, so that onboarding a new algorithm touches less code and follows a clear contract for implementation:

- **Table-based, pluggable instantiation** of vector algorithms.
- **A base class with virtual parsers,** so that FT.CREATE, for example, calls the parser for the specific algorithm's parameters.
- **Load and save** are tied to HNSW today; they should be defined in the base class's API.
- **Consolidate** the code that naturally belongs in the vector base class, which has sprawled, to define the contract better.
- **Proposal first:** present the new architecture for sign-off before implementing it as a PR.

One possible approach: a protobuf that instantiates a vector factory base, with new objects (a metadata manager and an instance manager), instantiated into a table at load time as singletons.

**Key takeaway:** refactor with longevity in mind, so the code scales better.

**Ask:** Intel picks up the architecture refactor and presents a proposal for sign-off before implementation. Once that is done, the PR will be prioritized for merge.

## Feedback on compaction, consolidation and memory

- **Primary goal for the community:** large maintenance batches that are interruptible, for better latency.
- **Memory:** Valkey core can now reserve an allocation up front without using it, so the memory consumption is considered a cost of the implementation.
- **Separate idea:** rebuild the entire graph in the background and swap it in (presumably at a higher memory cost).

## Open questions

1. What are the mechanics of the exact reverse-edge repair algorithm?
2. As a middle ground to sliced maintenance: is it possible to suspend maintenance, let queries drain with no mutating operations during the drain window, then resume maintenance, to bring down the worst case?
3. If slicing could be implemented, what would the delivery timeline be, and how feasible is it?
