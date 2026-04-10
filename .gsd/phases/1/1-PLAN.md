---
phase: 1
plan: 1
wave: 1
---

# Plan 1.1: Drafting the SRS (User Flows & Business Rules)

## Objective
To completely step away from the code stack (no Dart, no Flutter) and define exactly *what* we are building before deciding *how* to build it. We will map out the textile supply chain logic, the local-first rules, and the B2B Unified Ledger interactions logically.

## Context
- .gsd/SPEC.md
- .gsd/ROADMAP.md

## Tasks

<task type="auto">
  <name>Draft SRS Core & Business Rules</name>
  <files>.gsd/SRS.md</files>
  <action>
    Create the `.gsd/SRS.md` file. 
    Detail the core business rules for the Textile production pipeline (Thread -> Dyeing -> Loom -> Embroidery/Stone(different stage based on different designs and requirements.) -> Wash).
    Write plain-English rules regarding Event Immutability (no updating existing records, only voiding/appending).
  </action>
  <verify>test -f .gsd/SRS.md</verify>
  <done>Base business definitions map out the full data lifecycle without mentioning programming frameworks.</done>
</task>

<task type="checkpoint:human-verify">
  <name>Draft B2B Unified Ledger Flow & User Personas</name>
  <files>.gsd/SRS.md</files>
  <action>
    Appended to `.gsd/SRS.md`:
    Write detailed User Personas. 
    Write the step-by-step User Flow for Tenant A sending a B2B Pull Request to Tenant B over a relay, and what happens when they are offline versus online.
  </action>
  <verify>User reads and verifies the logical flow matches their textile business intuition.</verify>
  <done>The offline-first B2B PR flow makes cohesive business sense.</done>
</task>

## Success Criteria
- [ ] A formal `.gsd/SRS.md` document exists.
- [ ] Core business rules and textile production stages are fully explained.
- [ ] The "unified ledger" and "offline-first constraints" are modeled as user flows rather than programmatic logic.
no everything is not yet explained fully and not even correctly