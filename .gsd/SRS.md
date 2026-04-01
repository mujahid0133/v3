# Software Requirements Specification (SRS)
**Project:** Unified Textile Ledger
**Status:** DRAFT

## 1. Introduction
This system is an offline-first, peer-to-peer enterprise resource planning (ERP) system designed specifically for the textile industry. It guarantees uninterruptible internal operations despite internet outages and completely eliminates B2B reconciliation delays through a "Unified Ledger" mutual-consent model.

---

## 2. User Personas

1. **The Tenant Admin (Business Owner)**
   - *Goal:* See real-time business health, manage inventory, and finalize B2B ledgers seamlessly.
   - *Characteristics:* Time-poor, frustrated with mismatched ledger balances (e.g., waiting 2 weeks for a bill).
   - *Tools Needed:* Unified Ledger dashboard, authorization workflows for cross-tenant billing.
2. **The Field Worker (Loom Operator / Stone Worker)**
   - *Goal:* Receive assignments, log completed quantities, generate logs without thinking about network access.
   - *Characteristics:* Operates in areas with frequent Wi-Fi/power shedding (load shedding).
   - *Tools Needed:* Simple, fast data entry screens that work 100% offline and sync seamlessly when Wi-Fi returns.
3. **The Accountant**
   - *Goal:* Maintain an irrefutable, error-free financial sequence.
   - *Characteristics:* Needs absolute mathematical certainty. Dislikes manual data entry and "hallucinated" system corrections.
   - *Tools Needed:* Immutable audit trails, payable/receivable materializations, soft-void capabilities.

---

## 3. Core Business Rules

### 3.1 Immutable Event Logging (The "Unbreakable Base")
The system completely abandons the traditional CRUD (Create, Read, Update, Delete) paradigm to ensure absolute financial integrity.
- **Rule 1 (Append-Only):** No existing data record can ever be modified or deleted. Every user action is recorded as a brand new "Event".
- **Rule 2 (Event Anatomy):** An Event contains the *Who*, *What*, *When*, and an exact cryptographic link to the *Previous Event*.
- **Rule 3 (Corrections):** If a Field Worker makes a mistake (e.g., logged 100 pounds of thread instead of 10), they must dispatch a "VOID" event for the mistake and then a new "CREATE" event with 10 pounds. Both the mistake and the correction live forever in the log.

### 3.2 Offline-First Execution
- **Rule 4 (Local Truth):** A device's local database is its absolute source of truth. If a Field Worker hits "Save", it saves locally and immediately updates their screen.
- **Rule 5 (P2P Discovery):** Devices within the same Tenant on the same local network automatically find each other and exchange missing events, meaning the warehouse and the front-office stay synced even if the external internet is dead.

### 3.3 Textile Production Pipeline
The system models inventory as it transitions through distinct, sequential production states. Tracking inventory is tied directly to the workers manipulating the state.
1. **Thread Purchase:** Raw material acquired from external supplier. (Adds to baseline stock).
2. **Dyeing:** Thread color manipulation. (Volume remains, property changes).
3. **Looming:** Thread converted into raw fabric/shawl. (Inventory type transformation).
4. **Embroidery/Stone Working:** Design elements applied depending on product requirements. Multiple workers can be assigned to different stages.
5. **Washing & Pressing:** Final polish stage.
6. **Finished Goods:** Inventory is locked and marked available for B2B or B2C sale.

---

## 4. The B2B Unified Ledger Flow

The core innovation is solving inter-tenant reconciliation (e.g., Tenant A sells thread to Tenant B). Instead of two separate, misaligned ledgers, they share one cryptographically locked transaction.

### 4.1 The B2B "Pull Request" Mechanism
- **Scenario:** Tenant A (Thread Seller) issues a bill to Tenant B (Shawl Maker).
- **Step 1 (Generation):** Tenant A generates an `InvoiceEvent` in their local app. The app cryptographically signs the event with Tenant A's private key.
- **Step 2 (Transmission):** 
  - *If Online:* The app sends the encrypted event to the Central Relay Server immediately. 
  - *If Offline:* The event is cached in the local Outbox indefinitely until an internet connection is found.
- **Step 3 (Reception):** Tenant B connects to the internet, pings the Relay Server, and receives the pending `InvoiceEvent`. It appears as a "Pending Pull Request" in Tenant B's Unified Dashboard.
- **Step 4 (Consensus):** Tenant B reviews the bill. If they agree the materials were received, they press "Accept".
- **Step 5 (Locking):** Tenant B's app generates an `InvoiceAcceptedEvent`, signed by Tenant B's private key, appending it to the exact hash history of Tenant A's invoice. This is relayed back.
- **Result:** Both databases now possess an irrefutable, cryptographically linked pair of events. Neither ledger can drift out of sync. If the ledger is incorrect, it requires mutual consent (a Void PR) to undo.
