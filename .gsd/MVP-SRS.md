# Minimal Viable Product (MVP) - SRS
**Project:** ChainERP 
**Focus:** Proving the unshakeable foundation of the Unified Ledger Ecosystem.

## 1. Objective
To prevent the scope of the massive ChainERP ecosystem from causing development stalls, this MVP focuses strictly on the ~5% core logic that serves as the mathematical foundation for the remaining 95% of the system. We will not build complex production stage monitoring in this iteration.

## 2. In Scope for MVP

### 2.1 Foundation & Identity
- **Local Event Sourced Database:** SQLite (Drift) backend handling the append-only cryptographic event log.
- **Tenant Keypairs:** Asymmetric keypair generation for a single device to act as a Tenant identity.

### 2.2 Intra-Tenant Sync (The Warehouse)
- **LAN Peer-to-Peer:** Devices strictly on the same local Wi-Fi network must be able to discover each other and sync the event log to achieve cross-device consensus without an external internet connection. 
- *(Note: WAN Server routing for different warehouses is out of scope for MVP).*

### 2.3 Basic Modules
- **Ledger Operations:** Creating Account Heads, tracking Payables & Receivables based on recorded events.
- **Manual Inventory:** A simple CRUD-like UI (backed by the immutable log) to manually adjust stock levels of Thread and Shawls.
- **Bill/PDF Generation:** Generating a PDF snapshot of a transaction.

### 2.4 The Unified Ledger PR (Cross-Tenant)
- **Basic Pull Request Flow:** A bare-bones implementation mapping the flow of Tenant A sending a basic Invoice Event to Tenant B via a simple central relay server, and Tenant B accepting it securely.

## 3. Out of Scope for MVP
- Tracking the intricate Textile Production Pipeline (Dyeing, Loom operator assignments, Stone working).
- WAN (External Server) routing for internal company syncing across multiple warehouses.
- Complex reporting dashboards.
- MCP Server integration for programmatic control.
