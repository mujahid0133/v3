---
phase: 1
plan: 3
wave: 3
---

# Plan 1.3: Integrating Manufacturing & Procurement

## Objective
To strictly integrate "Section 1" of the `ShawlBusinessWorkflow.pdf` into `SRS.md`. We are replacing the generic 6-step textile pipeline with the highly-detailed, real-world flow of acquiring raw material and engaging the Loom Partner.

## Context
- .gsd/SRS.md
- referenceDocs/ShawlBusinessWorkflow.pdf (Section 1)

## Tasks

<task type="auto">
  <name>Rewrite Production Pipeline Foundation</name>
  <files>.gsd/SRS.md</files>
  <action>
    Remove the generic 'Textile Production Pipeline' numbering.
    Establish a newly titled "Production & Logistics Workflow" encompassing Manufacturing & Procurement.
  </action>
</task>

<task type="auto">
  <name>Map Raw Materials and Resale</name>
  <files>.gsd/SRS.md</files>
  <action>
    Define exactly what raw materials enter the system: Thread, Chokra (4-shawl uncut square), Thaans (long reels).
    Define the logic allowing these base items to completely bypass production and hit the Unified Ledger as raw resale (Credit Bills) to trusted customers.
  </action>
</task>

<task type="checkpoint:human-verify">
  <name>Map Loom Partner & Ledgering Mechanics</name>
  <files>.gsd/SRS.md</files>
  <action>
    Add the precise accounting maneuver: Thread is delivered to the Loom Partner. The system records the Thread against the Loom Partner's ledger at the explicitly declared purchase price (which may natively factor in the inflation/waste penalty). 
    The ERP must track consumption not by weight returning, but by the Loom operator reporting "X thread used per shawl" to deduce remaining balances.
  </action>
  <verify>User validates the Loom interaction logic.</verify>
</task>

## Success Criteria
- [ ] Raw materials precisely defined.
- [ ] Thread ledgering accounting exception implemented.
- [ ] Base production (weaving) mapped.
