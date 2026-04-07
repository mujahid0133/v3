# Software Requirements Specification (SRS)
**Project:** ChainERP (Unified Textile Ledger Ecosystem)
**Status:** DRAFT

## 1. Introduction
ChainERP is not just a single application; it is a **Chain of ERPs**—an interconnected ecosystem designed for the textile industry. It allows independent businesses (Tenants) to run their own sovereign, offline-first ERP system. When two businesses interact (e.g., a thread vendor and a shawl maker), their independent ERPs connect to form a "Unified Ledger," completely eliminating B2B reconciliation delays.

---

## 2. Network Personas & Architecture

The system models businesses as completely distinct "Boxes" (Tenants). 

### 2.1 The Tenant (The Independent Business)
- Complete isolation. A Tenant has its own secure database instance.
- **Internal Sync:** The workers inside a Tenant synchronize their data in two ways:
  - *Local Area Network (LAN):* Peer-to-Peer (P2P) sync directly between devices (vital for warehouses with zero internet).
  - *Wide Area Network (WAN):* If workers are at different warehouses, their local devices sync via a central relay server.

### 2.2 The Ecosystem
- We sell this software to *all* nodes in the supply chain (Vendors, Manufacturers, Customers).
- Because a customer also has their own production pipeline (e.g., making different varieties of shawls), they use the exact same software.
- The software automatically bridges these isolated Tenants together via the Unified Ledger when they do business together.

### 2.3 Individual User Roles (Inside a Tenant)
1. **The Tenant Admin (Business Owner):** Manages inventory across warehouses, approves B2B Unified Ledger connections, and oversees financial health.
2. **The Field Worker (Loom/Stone Operator):** Enters production logs rapidly on mobile devices. Requires a UI that never blocks due to network latency.
3. **The Accountant:** Relies on the immutable event-sourced database to guarantee an uncorruptible sequence of transactions.

---

## 3. Core Daily Workflow (The Daybook)

At the absolute center of the tenant's operation is the **Daybook** workflow. It captures everything done in a single day, driving a strict, credit-based accounting mechanism. The primary goal is that the total amounts on both sides must miraculously balance identically at the end of the day.

### 3.1 The Left Side (Incoming / Debit)
- **Primary Entries:** Incoming payments from past bills, cash received in advance.
- **Cash Carryover:** "Previous Day Cash" is logged to maintain the running total.
- **Balancing Entries (The "Miracle" Match):** When goods leave on credit, the value is written to the Right side. To numerically even out the bottom-line totals of both pages, a phantom/balancing record of the exact same credit bill amount is logged here on the Left side.

### 3.2 The Right Side (Outgoing / Credit)
- **Expenses & Vendors:** Payments sent to contracted parties (e.g., Embroidery Vendors, Loom Operators—who are treated as separate Tenant boxes in the Ecosystem), shop expenses, and bank deposits.
- **Billbook Totals:** Aggregated totals from Cash Sales.
- **Credit Bills:** Value of goods sent out to customers/partners on credit.

### 3.3 Credit-Based Focus
The entire system's underlying accounting revolves around credit. "Credit Bills" generated from an external or separate billbook dictate the bulk of the right-side values, tying directly into the Unified Ledger balances owed by other Tenants.

---

## 4. Fundamental System Rules

### 4.1 Immutable Event Logging
- **Rule 1 (Append-Only):** No existing data record can ever be modified or deleted. Every user action is recorded as a new mathematical "Event".
- **Rule 2 (Event Anatomy):** An Event contains the *Who*, *What*, *When*, and an exact cryptographic link to the *Previous Event*.
- **Rule 3 (Corrections):** Mistakes must be corrected by appending a "VOID" event followed by a new "CREATE" event.

### 4.2 Offline-First Execution
- **Rule 4 (Local Truth):** A device's local database is its absolute source of truth, yielding zero latency for standard operations.

### 4.3 Textile Production Pipeline
The system models inventory as it transitions through distinct, sequential production states:
1. **Thread Purchase:** Raw material acquired.
2. **Dyeing:** Property transformation (color).
3. **Looming:** Inventory type transformation (Thread into Shawl).
4. **Embroidery/Stone Working:** Design elements applied depending on product requirements. Multiple workers can be assigned.
5. **Washing & Pressing:** Final polish stage.
6. **Finished Goods:** Inventory is locked and marked available for sale.

---

## 5. The B2B Unified Ledger Flow

Instead of two companies holding separate, misaligned ledgers for the same transaction, they share one cryptographically locked Pull Request.

- **Step 1 (Generation):** Tenant A generates an `InvoiceEvent` locally, signed with their private key.
- **Step 2 (Transmission):** Sent directly via P2P (if magically on the same network) or via the Central Relay Server. If offline, it sits in the Outbox.
- **Step 3 (Reception):** Tenant B connects to the internet and downloads the pending `InvoiceEvent` ("Pull Request").
- **Step 4 (Consensus):** Tenant B reviews the invoice. If acceptable, they press "Accept".
- **Step 5 (Locking):** Tenant B's app generates an `InvoiceAcceptedEvent`, signed by their private key, appending it to the history of Tenant A's invoice. Both ERPs are now mathematically chained together for this specific transaction.

---

## 6. Future Scope (Beyond MVP)
- **MCP Server Capabilities:** Eventually, the full ERP will be controllable programmatically via an MCP-type server interface, allowing AI or automation agents to execute full actions for users. This is documented for architectural awareness but is explicitly excluded from the MVP phase.
