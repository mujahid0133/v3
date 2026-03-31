# ROADMAP.md

> **Current Phase**: Not started
> **Milestone**: v1.0

## Must-Haves (from SPEC)
- [ ] Immutable local-first storage foundation.
- [ ] P2P local Wi-Fi synchronization for internal users.
- [ ] Cryptographic B2B connection and transaction "Pull Request" flow.
- [ ] Textile pipeline modeling and role-specific UI.

## Phases

### Phase 1: Local-First Immutable Data Foundation
**Status**: ⬜ Not Started
**Objective**: Build the core, headless event-sourced data engine in Dart. Define the models for ledgers, inventory, and the append-only mutation rules with SHA checksum locking.
**Requirements**: REQ-01, REQ-02, REQ-06

### Phase 2: P2P Sync & Basic Operations
**Status**: ⬜ Not Started
**Objective**: Implement local Wi-Fi peer-to-peer communication to synchronize the event log across internal devices. Build standard CRUD UIs for ledger and inventory.
**Requirements**: REQ-03, REQ-09

### Phase 3: B2B Unified Ledger & Cryptography
**Status**: ⬜ Not Started
**Objective**: Generate Tenant keypairs. Build the central relay server integration to pass B2B Pull Requests. Implement the mutual-consent UI for invoice approval and ledger locking.
**Requirements**: REQ-04, REQ-05, REQ-07

### Phase 4: Roles, Dashboards, & UI Polish
**Status**: ⬜ Not Started
**Objective**: Scaffold tenant-specific dashboards (Loom, Stone Worker, Accountant). Polish the iOS-first UI and generate the PDF bill functionality.
**Requirements**: REQ-08
