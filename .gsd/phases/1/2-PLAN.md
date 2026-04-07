---
phase: 1
plan: 2
wave: 2
---

# Plan 1.2: Credit Bill & Billbook Deep Dive

## Objective
To rigorously document the life cycle of a "Credit Bill" and the function of the "Billbook" in the Textile ERP ecosystem. This expands the SRS to exactly match the real-world accounting workflows, particularly how items are attached to bills and how bills hit the Unified Ledger.

## Context
- .gsd/SRS.md
- Daybook logic (from previous wave)

## Tasks

<task type="auto">
  <name>Deep Dive: The Credit Bill</name>
  <files>.gsd/SRS.md</files>
  <action>
    Create a new section in `SRS.md` specifically for "Credit Bill Mechanics".
    Detail out:
    - How a credit bill is formed (step-by-step logic, not UI).
    - What items or goods are attached to a credit bill.
    - How it affects the ledger (increases receivables/payables).
  </action>
  <verify>grep -q "Credit Bill Mechanics" .gsd/SRS.md</verify>
  <done>The anatomy and flow of a Credit Bill is formally recorded.</done>
</task>

<task type="checkpoint:human-verify">
  <name>Deep Dive: The Billbook</name>
  <files>.gsd/SRS.md</files>
  <action>
    Create a new section for "The Billbook Workflow".
    Detail:
    - The distinction between cash bills and credit bills.
    - How the aggregate of the Billbook feeds the right side of the Daybook.
    - How external ledgers are updated.
  </action>
  <verify>User reviews the new sections.</verify>
  <done>The user verifies the Billbook constraints align exactly with their physical ledger habits.</done>
</task>

## Success Criteria
- [ ] "Credit Bill" lifecycle is fully mapped.
- [ ] "Billbook" aggregation into the Daybook is fully documented.
