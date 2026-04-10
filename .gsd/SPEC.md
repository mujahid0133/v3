# SPEC.md — Project Specification

> **Status**: `Not FINALIZED`

## Vision
A revolutionary, local-first ERP tailored for the textile industry. It guarantees uninterrupted internal operations through local P2P sync and an immutable database, while eliminating B2B reconciliation latency via a cryptographically secured "Unified Ledger" that treats inter-tenant transactions like GitHub Pull Requests.

## Goals
1. **Uninterrupted Local Operations**: Ensure businesses can operate smoothly during internet outages by keeping today's data and unsynced actions cached locally, syncing peer-to-peer over local Wi-Fi.
2. **Absolute Data Integrity**: Implement an event-sourced, append-only architecture. All changes are immutable logs (e.g., soft deletes/voids), creating a bulletproof, irrefutable audit trail.
3. **B2B Unified Ledger**: Connect tenants (e.g., Thread Seller -> Shawl Maker) via public/private keys. Transactions are sent as "PRs" through a central relay and require bi-lateral cryptographic consent to lock, solving reconciliation delays.
4. **Textile Production Tracking**: Track stages precisely (Thread Purchase -> Dyeing -> Loom -> Stone Working -> Washing -> Final Product) with role-specific dashboards.
5. **UI-First Principles with Ironclad Dataflow**: Deliver a premium application interface, ensuring the underlying data synchronization mathematically guarantees consistency before complex UIs are wired up.

## Non-Goals (Out of Scope for MVP)
- Auto-generated inventory transitions based on loom output (MVP will use manual stock entry; automation is planned for future phases).
- Desktop/Web applications (focus is strictly mobile environments).
- Replacing the central server completely (a server is still required for B2B relay).

## Users
- **Internal Employees**: Loom operators, stone workers, accountants who need offline-capable apps for daily tracking and data entry.
- **Tenant Owners/Admins**: Business owners needing real-time dashboards and the authority to approve B2B Unified Ledger PRs.

## Constraints
- **Platform**: Best-in-class mobile UI, architecture must remain completely framework-agnostic at the design layer.
- **Data Locality**: Devices prioritize holding only active (today's/unsynced) data to manage device storage, falling back to server for historical lookup when connected.
- **Immutability Rules**: Once a B2B connection is made and transactions exist, the relationship is permanent in the log (can only be "greyed out" when balances hit zero).

## Success Criteria
- [ ] Internal P2P sync achieves changes appearing on local devices immediately over Wi-Fi, without central server access.
- [ ] A B2B transaction PR can be proposed, reviewed, and finalized with zero accounting discrepancies (unified balance).
- [ ] System handles complete internet drop-off smoothly without blocking UI or corrupting the audit trail.
