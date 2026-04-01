---
phase: 1
level: 2
researched_at: 2026-04-01
---

# Phase 1 Research

## Questions Investigated
1. **Database Selection**: Which local database in Flutter/Dart is best suited for an offline-first, append-only event-sourced ledger (Drift vs Isar vs others)?
2. **Immutable Hashing**: How to implement SHA-256 checksum locking for immutable event logs in Dart to ensure a tamper-evident audit trail?
3. **P2P/CRDT Foundation**: Should we use an existing CRDT package or hand-roll the event log merging logic for the future P2P phase?

## Findings

### Database Selection: Drift (SQLite)
While Isar is faster for simple object storage, Drift (built on SQLite) is the industry standard for financial/transactional data requiring strict ACID compliance. Because Event Sourcing requires querying the event stream to project application state (materialized views), SQL's relational power and robust schema migrations make Drift the superior choice for a "bulletproof and unbreakable" foundation.

**Sources:**
- Flutter Offline First Architectural Patterns
- Medium: Drift vs Isar data modeling

**Recommendation:** Use `drift` (SQLite) as the local database foundation. The event store will be an append-only table, and materialized views will be relational tables rebuilt from the events.

### Immutable Hashing: SHA-256 with `crypto`
To guarantee the event log is immutable and tamper-evident (like a Git commit history), each event must contain a cryptographic hash of its own contents *plus* the hash of the previous event. The `crypto` Dart package provides standard `sha256` hashing. `dart:convert` (JSON) is used to serialize the event map before hashing. The keys in the JSON must be deterministically sorted before serialization to guarantee the same hash across devices.

**Recommendation:** Create a core `Event` class using `freezed` for immutability. Implement a deterministic JSON serialization step that feeds into `sha256.convert()`.

### P2P/CRDT Foundation: Custom Event Merging vs `crdt` package
There is a robust Dart package called `crdt` (with `sqlite_crdt`) that handles Hybrid Logical Clocks (HLC) and automatic state merging. However, because our architecture uses *Event Sourcing* where every action is an explicit append-only log (like a ledger), true CRDTs might abstract away too much of the audit trail we strictly require. Building a custom event sync engine that resolves conflicts by appending both events (and requiring a new event to reverse/void if necessary) aligns perfectly with the "Pull Request" vision.

**Recommendation:** Hand-roll the event log synchronization logic using standard Event Sourcing principles rather than adopting a generic CRDT library that mutates state inherently.

## Decisions Made
| Decision | Choice | Rationale |
|----------|--------|-----------|
| Local Database | `drift` (SQLite) | Provides ACID compliance, relational queries for materialized views, and predictable data integrity crucial for finance. |
| Event Modeling | `freezed` & `json_serializable` | Ensures deep immutability and generates consistent boilerplate for JSON encoding necessary for hashing. |
| Cryptography | `crypto` (SHA-256) | Standard library implementation for creating a tamper-evident, chain-linked audit log. |
| Event Sync Strategy | Custom Event Log Merge | Prioritizes the "immutable log" aspect over automatic silent merging (CRDTs), ensuring everything remains an explicit audit entry. |

## Patterns to Follow
- **Append-Only Repositories**: The database layer must never execute `UPDATE` or `DELETE` on the `events` table, only `INSERT`.
- **Deterministic Serialization**: Always sort JSON keys before hashing to guarantee consistent checksums across devices.
- **Isolate Processing**: Replaying the event log to rebuild materialized views should eventually happen in a Dart Isolate to avoid blocking the UI thread.

## Anti-Patterns to Avoid
- **Direct UI State Mutation**: UI should only ever dispatch an *Event* (e.g., `AddTransactionEvent`), never directly mutate the projected database tables.
- **Trusting the Server**: The local device generates the truth (the signed event). The server/peer only verifies the SHA hash chain.

## Dependencies Identified
| Package | Version | Purpose |
|---------|---------|---------|
| `drift` | latest | Robust SQLite database for event store and materialized views. |
| `sqlite3_flutter_libs` | latest | Native SQLite binaries. |
| `crypto` | latest | SHA-256 hashing for the immutable event chain. |
| `freezed` | latest | Immutable data classes and union types for Events. |
| `json_serializable` | latest | Converting events to standard JSON for hashing. |

## Risks
- **Performance of Replaying Events**: As the log grows, replaying all events from day 1 becomes slow.
  - *Mitigation*: Implement "Snapshots" (periodic consolidated states) saved against a specific event hash. Only replay events that occurred after the snapshot.
- **P2P Clock Drift**: If relying on device time for ordering, devices might have wrong clocks.
  - *Mitigation*: Our "Pull Request" model requires cryptographic consent; actual order can be resolved by the relay/consensus, and local events can just be strictly ordered by the hash chain.

## Ready for Planning
- [x] Questions answered
- [x] Approach selected
- [x] Dependencies identified
