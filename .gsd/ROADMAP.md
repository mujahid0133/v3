# ROADMAP.md

> **Current Phase**: Not started
> **Milestone**: v1.0

## Must-Haves (from SPEC)
- [ ] Immutable local-first storage foundation.
- [ ] P2P local Wi-Fi synchronization for internal users.
- [ ] Cryptographic B2B connection and transaction "Pull Request" flow.
- [ ] Textile pipeline modeling and role-specific UI.

## Phases

### Phase 1: Formal Software Requirements Specification (SRS)
**Status**: ⬜ Not Started
**Objective**: Build a comprehensive, tech-agnostic SRS document detailing User Flows, Business Rules, constraints, and Unified Ledger interaction logic.
**Requirements**: REQ-01 through REQ-09 (Analysis Stage)

### Phase 2: Local-First Immutable Data Foundation
**Status**: ⬜ Not Started
**Objective**: Execute the foundational logic modeling of the event-sourced data engine according to the SRS. Implement the append-only mutation rules with checksum locking.

### Phase 3: P2P Sync & Basic Operations
**Status**: ⬜ Not Started
**Objective**: Develop local Wi-Fi peer-to-peer event synchronizer. Wire up fundamental views for the local database read models.

### Phase 4: B2B Unified Ledger & Cryptography
**Status**: ⬜ Not Started
**Objective**: Setup asymmetric keypair generation, server relay integration, and the cross-tenant authorization flow established in the SRS.

### Phase 5: Roles, Dashboards, & UI Polish
**Status**: ⬜ Not Started
**Objective**: Complete the role-specific views. Ensure all user flows mapped in the SRS are functioning gracefully in offline scenarios.
