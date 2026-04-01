---
phase: 0
level: 3
researched_at: 2026-04-01
---

# Pre-Phase Research: GSD Usage, Architecture & Data Flow

## Questions Investigated
1. **GSD Methodology**: How to effectively use the "Get Shit Done" (GSD) framework for this solo developer MVP?
2. **MVP Planning Strategy**: How to break down the textile MVP into executable, testable modules?
3. **Architecture Overview**: What is the core architectural stack required for an offline-first, local immutable ledger?
4. **Data Flow**: What is the lifecycle of a single transaction (e.g., adding a bill)?
5. **ER Diagram**: What does the normalized entity-relationship structure look like for event-sourcing?

## Findings

### 1. How to use "Get Shit Done" (GSD)
GSD is an execution engine optimized for AI + Solo Developer pair programming. It heavily emphasizes **context isolation** and **empirical verification** to prevent the exact hallucination failure you experienced previously.

**The Workflow:**
1. `/new-project`: (Done) Establish SPEC and ROADMAP.
2. `/plan {Phase N}`: The AI breaks down a roadmap phase into highly specific `PLAN.md` tasks with exact entry/exit criteria.
3. `/execute {Phase N}`: The AI executes the plan, committing atomic changes to Git file by file.
4. `/verify {Phase N}`: The AI runs empirical tests to prove the code works matching the SPEC. No "trust me".

**Your Role:** You are the architect and reviewer. You trigger the commands, answer clarifying questions, and approve the plans before execution begins.

### 2. Planning Modules for MVP
To prevent the "Day 4 Collapse," modules must be planned backwards from absolute certainty.
- **Module 1: The Core Database (Headless)**
  - Define `Event` model, serialization, and SHA-256 locking.
  - Implement Drift SQLite and write automated tests proving immutability (that we cannot edit or delete, only append).
- **Module 2: Ledger Materialization (Headless)**
  - Read the event log to calculate actual balances (Payables/Receivables) and test.
- **Module 3: Internal Synchronizer (P2P Engine)**
  - Implement local Wi-Fi multicast discovery and chunk-based event syncing.
- **Module 4: MVP UI (Flutter)**
  - Wire Riverpod/BLoC to the materialized views. Add forms to dispatch new Events.

### 3. Architecture Overview
- **App Layer**: Flutter apps running locally on iOS/Android.
- **State Management**: Reactive (Riverpod or BLoC) listening to database streams.
- **Local DB**: `drift` (SQLite) is the strictly local source of truth.
- **Crypto Layer**: `crypto` for SHA-256 event hashing. Asymmetric (Public/Private) Ed25519 keys for Tenant identity signing.
- **P2P Sync Engine**: A background Isolate that handles local multicast discovery (e.g., Bonjour/mDNS) and diff syncs the missing Hash chains over raw WebSockets/HTTP.

### 4. Data Flow
1. **Action initiated**: User clicks "Submit Bill" in the Flutter UI.
2. **Event generated**: UI dispatches a command to the business logic.
3. **Serialization & Hashing**: The logic generates a JSON `payload`, links it precisely to the `previous_hash`, and produces a `sha256` hash.
4. **Local Append**: The Signed Event is `INSERT`ed into the Drift `event_log` table.
5. **Materialization**: A background listener detects the new event and updates the fast-read `ledger_balances` table.
6. **UI Reacts**: The Flutter UI, streaming the `ledger_balances` table, instantly updates.
7. **Sync Trigger**: The P2P network listener realizes it has a new event graph node and broadcasts the signed event JSON to available peers.

### 5. ER Diagram (Normalized for Event Sourcing)

Instead of traditional generic CRUD tables, the Core Truth is the `EVENT_LOG`. All other tables are "Materialized Views" (caches) derived from the log.

```mermaid
erDiagram
    TENANT {
        string tenant_id PK
        string public_key
        boolean is_local_peer
    }

    EVENT_LOG {
        string hash PK "SHA-256"
        string previous_hash FK "Chained integrity"
        string tenant_id FK "Who signed it"
        string event_type "e.g. INVOICE_CREATED, PAYMENT_VOIDED"
        json payload "The actual business data"
        datetime timestamp
        string signature "Proof of identity"
    }

    VIEW_LEDGER {
        string entry_id PK "Derived from payload"
        float balance
        string related_tenant_id FK
        string source_event_hash FK
    }

    VIEW_INVENTORY {
        string item_id PK "Derived from payload"
        float stock_level
        string last_event_hash FK
    }

    TENANT ||--o{ EVENT_LOG : "signs"
    EVENT_LOG ||--o| EVENT_LOG : "chains to"
    EVENT_LOG ||--o{ VIEW_LEDGER : "projects state to"
    EVENT_LOG ||--o{ VIEW_INVENTORY : "projects state to"
```

## Decisions Made
| Decision | Choice | Rationale |
|----------|--------|-----------|
| GSD Execution | Strict Workflow | Adhering strictly to `/plan` then `/execute` prevents hallucinatory drift because nothing is built without a validated plan. |
| Database Model | CQRS / Event Sourcing | separating the Write (Event Log) from the Read (Materialized View) ensures the ledger is mathematically uncorruptible. |

## Ready for Planning
- [x] Questions answered
- [x] Approach selected
- [x] Dependencies identified
