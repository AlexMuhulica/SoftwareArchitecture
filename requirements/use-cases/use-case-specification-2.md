# UC2: Synchronize Offline Changes

*SplitSync: Task 6 Use Case Model | Team New York | Software Architecture Lab, WS 2026/27*

| Section | Content |
|---|---|
| **ID** | UC2 |
| **Name** | Synchronize Offline Changes |
| **Author** | Team New York (Alexander Muhulica, Yasin Tuezen, Rahul Bane, Malik Usman Arshad) |
| **Version** | V 1.2 |
| **Actor** | Primary: Group Member (`SH-04`, `SH-06`; inherited by Group Organizer `SH-05`)<br>Secondary: Connectivity / Sync Timer (`«actor»`, triggers sync automatically on reconnect or interval) |
| **Related Goals & Constraints** | Goals: `G0`, `G2.2`, `G3`, `G6`, `T2.6`, `T2.7`, `T3.2`, `Q1`, `Q3`, `Q5`<br>Domain Constraints: `C1`–`C8` |
| **Goal** | Transmit queued outbox operations to the Sync Server and pull remote changes so all group replicas converge without duplicate bookings or silent invariant violations. |
| **Description** | The SplitSync client sends queued outbox operations in a batch to the Sync Server along with its last change-log cursor. The Sync Server deduplicates retried operations via `opId`, checks optimistic version preconditions (`baseVersion`), runs shared domain core validation, commits valid changes, and returns acknowledgments plus remote deltas. The client applies the response atomically and marks synchronized expenses as *confirmed*. |
| **Input data / functions** | Outbox operations (`opId`, `expenseId`, `baseVersion`, mutation payload), last change-log cursor; functions: idempotency check, version check, pluggable conflict-resolution policy, shared domain validation, change-log append. |
| **Result** | The local replica and the Sync Server agree on the latest committed head versions, and only unacknowledged operations remain in the outbox. |
| **Preconditions** | 1. The client has network connectivity to the Sync Server.<br>2. The client holds an active group membership session and a local replica with zero or more pending outbox operations. |
| **Postconditions** | **Success:** All acknowledged operations are removed from the local outbox, remote changes are merged into the local replica, affected expenses transition from *provisional* to *confirmed*, and derived balances reflect the latest server state.<br>**Conflict / partial failure:** Under *Manual Resolution*, conflicting operations are flagged as conflict records for `UC3`. Unacknowledged operations due to network drops remain in the outbox for idempotent retry. |

> **Diagram reference:** See the system-wide UML Use Case Diagram in [`../models/use-case-diagram.md`](../models/use-case-diagram.md) ([PDF](../models/use-case-diagram.pdf)).

## Main Scenario

| Step | Actor | Action |
|---|---|---|
| 1 | Connectivity / Sync Timer or Group Member | Initiates synchronization automatically upon restored connectivity or periodic timer, or manually via the Group Member's sync action. |
| 2 | SplitSync Client | Reads pending operations from the local outbox in FIFO order per entity. |
| 3 | SplitSync Client | Sends the batch of operations (`opId`, `expenseId`, `baseVersion`, mutation) together with its last change-log cursor to the Sync API. |
| 4 | Sync Server | For each operation, checks that `opId` has not already been processed (idempotency) and that `baseVersion` matches the current authoritative head version of `expenseId`. |
| 5 | Sync Server | Validates the resulting expense via the shared domain core (`C1`–`C4`, `C8`), increments the entity version, appends the event to the change log, and records `opId` as processed in one PostgreSQL transaction. |
| 6 | Sync Server | Returns acknowledgments for all committed `opId`s along with all remote changes since the client's cursor. |
| 7 | SplitSync Client | In one atomic local transaction, deletes acknowledged operations from the outbox, applies remote changes, advances the change-log cursor, recalculates balances (`C5`, `C6`), and switches synced entries from *provisional* to *confirmed*. |

## Alternative Scenarios

| # | Condition | Handling |
|---|---|---|
| 4a | `opId` was already processed (duplicate delivery after a lost acknowledgment) | The Sync Server skips re-applying the mutation so no duplicate booking occurs and returns the original acknowledgment. The flow continues at Step 6. |
| 4b | `baseVersion` is outdated and the server is configured with the **Last-Write-Wins (LWW)** baseline policy (evaluation mode) | The Sync Server applies the latest valid state according to the LWW policy, logs the overwritten edit in the change log, and continues at Step 6. |

## Extensions / Exceptions

| # | Condition | Handling |
|---|---|---|
| 4c | `baseVersion` is outdated and the server runs the **Manual Resolution** policy (another member committed a newer version concurrently) | The Sync Server rejects automatic overwrite, preserves both the current server head version and the incoming conflicting operation, and returns a conflict record. The client flags the expense and extends to **`UC3` (Resolve Expense Conflict)**. |
| 6a | The network connection drops before the client receives or persists the server response | The client keeps unacknowledged operations in the outbox with *provisional* badges and retries idempotently on the next sync cycle (handled via `4a`). |

## Quality Requirements

| ID | Requirement |
|---|---|
| Q2.1 | Idempotency: 0 duplicate expense bookings regardless of how many times an `opId` is retried or duplicated (verified via Toxiproxy fault injection). |
| Q2.2 | Durability: 0 queued outbox operations are lost on interrupted syncs, dropped acknowledgments, or app restarts before acknowledgment. |
| Q2.3 | Convergence: after a conflict-free sync cycle, client and server hold identical head versions and derived balances for 100% of synchronized expenses. |
| Q2.4 | Performance: syncing a batch of 100 operations completes within 5 seconds on a typical mobile connection. |
