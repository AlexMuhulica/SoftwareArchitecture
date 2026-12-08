# UC3: Resolve Expense Conflict

*SplitSync: Task 6 Use Case Model | Team New York | PIBA Software Architecture Lab, WS 2026/27*

| Section | Content |
|---|---|
| **ID** | UC3 |
| **Name** | Resolve Expense Conflict |
| **Author** | Team New York (Alexander Muhulica, Yasin Tuezen, Rahul Bane, Malik Usman Arshad) |
| **Version** | V 1.1 |
| **Actor** | Primary: Group Member (inherited by Group Organizer) |
| **Goal** | Inspect conflicting concurrent edits of a shared expense and commit a valid, user-approved resolution that restores convergence across all group replicas. |
| **Description** | The Group Member opens a flagged expense and compares the server version with the local edit side by side. The Group Member chooses one version or enters a combined resolution, SplitSync validates it, and the resolution is synchronized so that all group members see the same confirmed expense. |
| **Input data / functions** | Conflict record (server head version, local conflicting operation), resolved expense; functions: side-by-side comparison, Validate Expense & Shares (shared domain core), outbox append, synchronization (UC2). |
| **Result** | The expense has one valid, confirmed version on all replicas, and the conflict flag is cleared. |
| **Preconditions** | 1. The server's conflict resolution is configured to *Manual Resolution*.<br>2. Synchronization (UC2) has detected a `baseVersion` mismatch on an expense and has shown a conflict record on the client. |
| **Postconditions** | **Success:** SplitSync has saved a single valid expense version locally and queued it in the outbox with the latest server head version. After synchronization, the Sync Server has committed it and the conflict flag is cleared on all clients.<br>**Failure / deferred:** If the Group Member cancels or enters an invalid split, the conflict stays flagged until a valid resolution is submitted. |

## UML Use Case Diagram

![UC3 Use Case Diagram](use-case-diagram-3.svg)

## Main Scenario

| Step | Actor | Action |
|---|---|---|
| 1 | Group Member | Sees the Conflict indicator on an expense in the group ledger and opens the conflict resolution view. |
| 2 | SplitSync | Displays a side-by-side comparison of the *Server Head Version* (e.g., Bob's €60.00 bill split €40.00/€20.00) and the *Local Conflicting Edit* (e.g., Alice's €80.00 total) and highlights the differing fields. |
| 3 | Group Member | Resolves the conflict by choosing one of the two versions or by entering a custom combination (e.g., €80.00 split €50.00/€30.00). |
| 4 | Group Member | Submits the resolution. |
| 5 | SplitSync | **«include» Validate Expense & Shares:** the shared domain core checks that all amounts are positive integer cents and that the shares add up to the total. |
| 6 | SplitSync | Saves the resolved expense, clears the local conflict marker, and writes a new outbox operation (`opId`, `baseVersion` of the latest server head, resolved payload) in one IndexedDB transaction. |
| 7 | SplitSync | Synchronizes the resolution with the Sync Server (UC2). The Sync Server commits the new head version and sends the confirmed state to all group members. |

## Alternative Scenarios

| # | Condition | Handling |
|---|---|---|
| 7b | The Group Member submits the resolution while offline | SplitSync stores the resolved expense locally with a provisional badge and keeps the operation in the outbox until connectivity returns. |

## Extensions / Exceptions

| # | Condition | Handling |
|---|---|---|
| 5a | The custom resolution violates the share-sum invariant (e.g., €80.00 total with €40.00 + €20.00) | SplitSync rejects the submission, highlights the mismatch, and returns to Step 3 so the Group Member can correct the shares. |
| 7a | Another member commits a newer version while the Group Member reviews the conflict | The Sync Server rejects the stale `baseVersion`. SplitSync refreshes the comparison with the newest server head version and returns to Step 2. |

## Quality Requirements

| ID | Requirement |
|---|---|
| Q3.1 | The side-by-side comparison appears within 500 ms of opening the conflict, without network access. |
| Q3.2 | Validation feedback on a submitted resolution appears within 200 ms. |
| Q3.3 | Convergence: after a valid resolution is synchronized, 100% of group replicas hold the same expense version. |
| Q3.4 | A resolution is never committed with shares that differ from the total: 0 invariant violations. |
