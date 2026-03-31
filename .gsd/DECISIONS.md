# DECISIONS.md

> Architecture Decision Records (ADR). Log when technical decisions are made, avoiding circular discussions.

## 001: Event-Sourced CRDT over P2P
**Date**: [Current]
**Context**: The textile business requires uninterrupted operation despite Wi-Fi/power load shedding. B2B reconciliation causes a 2-week lag between tenants. Previous system failed due to brittle standard database logic.
**Decision**: We will use a fully offline-first, event-sourced append-only ledger for all operations. Syncing internally will happen via P2P. Syncing across B2B boundaries will utilize public/private asymmetric keys with a relay server. Actions function like "Pull Requests" requiring mutual consent.
**Status**: Accepted
