# UC2: Synchronize Offline Changes

*SplitSync: Task 6 Use Case Model | Team New York | PIBA Software Architecture Lab, WS 2026/27*

| Section | Content |
|---|---|
| **ID** | UC2 |
| **Name** | Synchronize Offline Changes |
| **Author** | Team New York (Alexander Muhulica, Yasin Tuezen, Rahul Bane, Malik Usman Arshad) |
| **Version** | V 1.1 |
| **Actor** | Primary: Group Member<br>Secondary: Connectivity / Sync Timer (starts the use case automatically) |
| **Goal** | Send queued outbox operations to the Sync Server and pull remote changes, so that all replicas converge without duplicate bookings or silent invariant violations. |
| **Description** | The SplitSync client sends its queued outbox operations in a batch to the Sync Server. The Sync Server checks each operation for duplicates and version conflicts, commits the valid ones, and returns acknowledgments with new remote changes. The client then updates its local replica and marks the synchronized data as confirmed. |
| **Input data / functions** | Outbox operations (`opId`, `expenseId`, `baseVersion`, mutation), last change-log cursor; functions: idempotency check, version check, domain validation, change-log append. |
| **Result** | The local replica and the server agree on the latest version, and the outbox holds only operations that are not yet acknowledged. |
| **Preconditions** | 1. The client has network connectivity to the Sync Server.<br>2. The client holds a valid group membership session and a local replica with zero or more pending outbox operations. |
| **Postconditions** | **Success:** The client has removed all acknowledged operations from the outbox, merged remote changes into IndexedDB, changed the affected expenses from provisional to confirmed, and updated the balances to the latest server version.<br>**Conflict / partial failure:** The client has flagged conflicting operations for resolution (manual mode). Unacknowledged operations remain in the outbox for an idempotent retry. |

## UML Use Case Diagram

![UC2 Use Case Diagram](use-case-diagram-2.svg)

## Main Scenario

| Step | Actor | Action |
|---|---|---|
| 1 | Connectivity / Sync Timer or Group Member | Triggers synchronization: the Timer detects restored connectivity or a periodic interval, or the Group Member starts a manual sync. |
| 2 | SplitSync client | Reads the pending operations from the outbox in FIFO order per entity. |
| 3 | SplitSync client | Sends a batch of operations (`opId`, `expenseId`, `baseVersion`, mutation) with its last change-log cursor to the Sync API. |
| 4 | Sync Server | Checks for each operation that its `opId` has not been processed yet (idempotency) and that its `baseVersion` equals the current head version of `expenseId`. |
| 5 | Sync Server | Validates the resulting expense with the shared domain core, increments the version, appends the change to the change log, and records the `opId` as processed. |
| 6 | Sync Server | Returns acknowledgments for the committed `opId`s together with all remote changes since the client's cursor. |
| 7 | SplitSync client | Deletes the acknowledged operations from the outbox, applies the remote changes, updates the cursor, and switches the provisional indicators to confirmed, all in one local transaction. |

## Alternative Scenarios

| # | Condition | Handling |
|---|---|---|
| 4a | The `opId` was already processed (the client resends it after a lost acknowledgment) | The Sync Server skips the mutation, so no duplicate booking occurs, and returns the original acknowledgment. The flow continues at Step 6. |
| 4c | The `baseVersion` is outdated and the server runs the optional **Last-Write-Wins** policy (for experiments) | The Sync Server applies the latest timestamped valid state, logs the overwritten edit, and the flow continues at Step 6. |

## Extensions / Exceptions

| # | Condition | Handling |
|---|---|---|
| 4b | The `baseVersion` is outdated and the server runs the **Manual Resolution** policy (another member committed a newer version while this client was offline) | The Sync Server rejects the automatic commit and flags a conflict that holds both the current server version and the incoming operation. The client then offers UC3: Resolve Expense Conflict. |
| 6a | The network drops before the client receives or saves the server response | The client keeps the unacknowledged operations in the outbox with provisional badges and retries in the next sync cycle (see 4a). |

## Quality Requirements

| ID | Requirement |
|---|---|
| Q2.1 | Idempotency: 0 duplicate bookings, however often the same `opId` is delivered. |
| Q2.2 | Durability: 0 outbox operations are lost on network failure or app restart before they are acknowledged. |
| Q2.3 | Convergence: after a successful sync cycle, the client and the server hold the same head version for 100% of the synchronized expenses. |
| Q2.4 | Performance: a batch of 100 operations completes within 5 seconds on a typical mobile connection. |
