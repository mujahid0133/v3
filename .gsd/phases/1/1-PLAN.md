---
phase: 1
plan: 1
wave: 1
---

# Plan 1.1: Initialize Foundation & Immutable Models

## Objective
To alleviate architectural anxiety, we will lock down the absolute foundation of the system first. Instead of trying to build the whole app, we will strictly build the `Event` model and verify its cryptographic integrity. By proving this atomic unit works, the rest of the architecture naturally falls into place.

## Context
- .gsd/SPEC.md
- .gsd/ROADMAP.md
- .gsd/phases/1/RESEARCH.md

## Tasks

<task type="auto">
  <name>Initialize Flutter App & Core Dependencies</name>
  <files>pubspec.yaml</files>
  <action>
    Run `flutter create .` (ignoring existing .gsd records).
    Add required foundational dependencies for our CRDT/Event Sourced architecture:
    - dependencies: `drift`, `sqlite3_flutter_libs`, `path_provider`, `crypto`, `freezed_annotation`, `json_annotation`, `path`
    - dev_dependencies: `build_runner`, `drift_dev`, `freezed`, `json_serializable`
  </action>
  <verify>flutter pub get</verify>
  <done>Project compiles and pubspec.yaml contains target dependencies.</done>
</task>

<task type="auto">
  <name>Implement Immutable Event Model & Hashing</name>
  <files>lib/src/core/models/event_log.dart, test/core/models/event_log_test.dart</files>
  <action>
    Define the `EventLog` Freezed class. 
    Fields: hash, previousHash, tenantId, eventType, payload (Map<String,dynamic>), timestamp.
    Implement a private hashing function using `crypto` (sha256) that deterministically sorts JSON keys before hashing.
    Create a test file to assert that the same data always generates the same hash, proving our immutable chain is working.
  </action>
  <verify>flutter pub run build_runner build && flutter test test/core/models/event_log_test.dart</verify>
  <done>Automated tests prove the hashing mechanism is mathematically uncorruptible.</done>
</task>

## Success Criteria
- [ ] Project structural foundation exists
- [ ] First layer of the "bulletproof" database protocol is mathematically verified via tests.
