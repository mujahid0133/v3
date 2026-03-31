# REQUIREMENTS.md

## Format
| ID | Requirement | Source | Status |
|----|-------------|--------|--------|
| REQ-01 | Architecture must use an append-only, event-sourced database structure. | SPEC goal 2 | Pending |
| REQ-02 | The application must retain "today's data" and all unsynced data in local storage. | SPEC goal 1 | Pending |
| REQ-03 | Internal team members must sync state peer-to-peer over local Wi-Fi without standard internet. | SPEC goal 1 | Pending |
| REQ-04 | The system must implement asymmetric cryptography for Tenant identities (Public/Private keypair). | SPEC goal 3 | Pending |
| REQ-05 | B2B actions must require mutual consent (PR approval flow) before locking into the ledger. | SPEC goal 3 | Pending |
| REQ-06 | Deleting operations must be implemented as appending a "void" or "reversal" record, maintaining full audit trail. | SPEC goal 2 | Pending |
| REQ-07 | A centralized relay server must be designed strictly for passing B2B encrypted messages. | SPEC goal 3 | Pending |
| REQ-08 | Dashboard views must be distinct and scoped by role (e.g., Loom vs Stone worker). | SPEC goal 4 | Pending |
| REQ-09 | Support manual stock entry and basic unified ledger components (Account heads, payables/receivables). | SPEC goal 4 | Pending |
