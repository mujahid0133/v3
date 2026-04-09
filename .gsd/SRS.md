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
- **Internal Sync & Storage:** The workers inside a Tenant synchronize their data in three ways:
  - *Local Area Network (LAN) P2P:* Direct device-to-device streaming (vital for warehouses with zero internet).
  - *Local Anchor Server:* A dedicated local machine running on the warehouse LAN. It acts as a massive bridge, pulling constant complete snapshots from the Global Server. This serves as a local master-node, providing mobile devices with deep historical data even when external internet infrastructure completely fails.
  - *Wide Area Network (WAN):* If workers are at different warehouses, their local devices sync directly via the central Global Relay Server.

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
- **Billbook Totals (Cash Sales):** Aggregated totals from cash sales generated out of the Billbook.
- **Cash Carryover:** "Previous Day Cash" is logged to maintain the running total.
- **Balancing Entries (The "Miracle" Match):** When goods leave on credit, the value is written to the Right side. To numerically even out the bottom-line totals of both pages, a phantom/balancing record of the exact same credit bill amount is logged here on the Left side.

### 3.2 The Right Side (Outgoing / Credit)
- **Expenses & Vendors:** Payments sent to contracted parties (e.g., Embroidery Vendors, Loom Operators—who are treated as separate Tenant boxes in the Ecosystem), shop expenses, and bank deposits.
- **Credit Bills:** Value of goods sent out to customers/partners on credit derived from the Billbook.

### 3.3 Credit-Based Focus
The entire system's underlying accounting revolves around credit. "Credit Bills" generated from an external or separate billbook dictate the bulk of the right-side values, tying directly into the Unified Ledger balances owed by other Tenants.

---

## 4. Credit Bill & Billbook Mechanics

To bridge the gap between physical inventory leaving the warehouse and monetary values hitting the Daybook, the system utilizes the **Billbook**.

### 4.1 The Billbook Workflow
The Billbook is the itemized ledger of goods leaving the business. 
- **Two Modalities:** It produces either **Cash Bills** (immediate payment) or **Credit Bills** (deferred payment).
- **Daybook Integration:** 
  - The sum of all Cash Bills feeds directly into the Left Side of the Daybook ("Cash Sale").
  - The totals for Credit Bills feed into the Right Side of the Daybook (with their phantom mirrors on the Left).

### 4.2 Anatomy of a Credit Bill
When Tenant A creates a Credit Bill for Tenant B:
1. **Item Attachment:** Specific finished goods (or raw materials) from the Textile Pipeline are attached to the bill with exact quantities and agreed rates.
2. **Ledger Impact:** The total value of the goods immediately increases the "Receivables" balance for Tenant A against Tenant B.
3. **Ecosystem Generation:** This Credit Bill is the exact payload that gets packaged into the `InvoiceEvent` during the B2B Pull Request flow. It isn't just a text record; it is the cryptographic proof of goods transferred on credit.

---

## 5. Fundamental System Rules

### 5.1 Immutable Event Logging
- **Rule 1 (Append-Only):** No existing data record can ever be modified or deleted. Every user action is recorded as a new mathematical "Event".
- **Rule 2 (Event Anatomy):** An Event contains the *Who*, *What*, *When*, and an exact cryptographic link to the *Previous Event*.
- **Rule 3 (Corrections):** Mistakes must be corrected by appending a "VOID" event followed by a new "CREATE" event. and can restore the entry too but thats also gonna be added to its event log.

### 5.2 Sync Hierarchy, Offline Bounds & Selective Caching
- **Rule 4 (Local Latency vs Server Truth):** For immediate operation, a device's local database acts as its responsive interface, yielding zero latency. However, because local devices can be unreliable or lost, **the Server acts as the ultimate absolute Source of Truth once synced**. Any conflicts between a local device and the server are strictly resolved in favor of the server's event log. 
- **Rule 5 (Selective Local Data Persistence):** Mobile devices possess finite storage and cannot harbor years of deep event logs.
  - *Historical Purging:* Granular, closed transaction logs (e.g., individual shawls sold months ago on a closed bill) are continuously purged from mobile memory to optimize space. They are stored permanently only on the Cloud and Local Anchor Servers.
  - *Permanent Aggregate Caching:* To guarantee zero-friction offline operability, the mobile device *permanently caches* two factors: **Aggregate Balances** (the running Khata of every client/vendor) and **Open Invoices** (pending/unpaid bills). An offline worker can check a running tally or accept payment for a two-year-old pending invoice instantaneously, entirely decoupled from the purged historical logs.

### 5.3 Manufacturing & Procurement (Workflow)
The ERP handles inventory not as generic "items", but through a specific transformational workflow aligned strictly with physical operations.

#### A. Raw Material Intake
Only three baseline materials enter the procurement phase:
1. **Raw Thread:** The foundational weaving input.
2. **Chokra:** A 4-shawl uncut square (mostly wool).
3. **Thaans:** Long reels of specific fabric (Lawn, Velvet, Swiss).

*(Edge Case - Raw Resale):* At any point, Thaans or Chokras can completely bypass the production pipeline and be sold raw to trusted customers via the Billbook for a clean profit margin.

#### B. Weaving & Partner Ledgering
When Raw Thread transitions into production, it is handed over to a **Loom Partner**.
- **The Ledgering Rule:** Raw thread is transferred onto the Loom Partner's ledger at the explicitly declared purchase-price rate (which factors in the waste/theft penalty padding). From the Loom Partner's perspective, this is simply the "purchased value".
- **The Consumption Rule:** The ERP does not track exactly how much raw thread physically comes back. Instead, the Loom Operator reports the amount of thread used *per woven shawl*. The system mathematically deducts this consumed amount from their ledger balance to track Work-In-Progress and efficiency.

#### C. Woven Production (WIP Phase 1)
Following the co-design of the jacquard shawls, the Loom Partner weaves the base product. This event mathematically transforms `{Raw Thread} + {Loom Labor}` into a `{Base Woven Shawl}` in the ERP's inventory, ready for the external Value Addition phases.

---

## 6. The B2B Unified Ledger Flow

Instead of two companies holding separate, misaligned ledgers for the same transaction, they share one cryptographically locked Pull Request.

- **Step 1 (Generation):** Tenant A generates an `InvoiceEvent` locally, signed with their private key.
- **Step 2 (Transmission):** Sent directly via P2P (if magically on the same network) or via the Central Relay Server. If offline, it sits in the Outbox.
- **Step 3 (Reception):** Tenant B connects to the internet and downloads the pending `InvoiceEvent` ("Pull Request").
- **Step 4 (Consensus):** Tenant B reviews the invoice. If acceptable, they press "Accept".
- **Step 5 (Locking):** Tenant B's app generates an `InvoiceAcceptedEvent`, signed by their private key, appending it to the history of Tenant A's invoice. Both ERPs are now mathematically chained together for this specific transaction.

---

## 7. Future Scope (Beyond MVP)
- **MCP Server Capabilities:** Eventually, the full ERP will be controllable programmatically via an MCP-type server interface, allowing AI or automation agents to execute full actions for users. This is documented for architectural awareness but is explicitly excluded from the MVP phase.
