---
phase: 1
plan: 4
wave: 4
---

# Plan 1.4: Hybrid Sync Topology & Data Purging Rules

## Objective
To graft the two advanced backend architectures (Local Anchor Server and Selective Purging/Aggregate Caching) into the core structure of the Software Requirements Specification.

## Context
- `SRS.md`
- Network scaling and memory optimization mechanics.

## Tasks

<task type="auto">
  <name>Inject the Local Anchor Server Topology</name>
  <files>.gsd/SRS.md</files>
  <action>
    Update Section 2.1 (The Tenant) > Internal Sync to officially introduce the "Local Anchor Server" as a dedicated hybrid actor operating between P2P endpoints and the central WAN Cloud server.
  </action>
</task>

<task type="auto">
  <name>Declare Selective Data Purging Rule</name>
  <files>.gsd/SRS.md</files>
  <action>
    Inject Rule 5 into Section 5.2 (Sync Hierarchy & Caching).
    Define the scope of local memory bounds:
    - 1-Day (or closed) historical transaction logs are aggressively purged to compress memory footprints on phones.
    - Aggregate Khatas (total running balances) and Unclosed Bills are permanently cached natively to enable instantaneous cross-referencing and invoice clearing, entirely decoupled from deep offline logs.
  </action>
</task>

## Success Criteria
- [ ] Local Anchor Server topology is definitively mapped as an offline fallback pillar.
- [ ] Permanent caching boundary rules (Balances & Open Bills) exist in the SRS.
