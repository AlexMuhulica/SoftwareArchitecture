# UC3: Resolve Expense Conflict

*SplitSync: Task 6 Use Case Model | Team New York | Software Architecture Lab, WS 2026/27*

| Section | Content |
|---|---|
| **ID** | UC3 |
| **Name** | Resolve Expense Conflict |
| **Author** | Team New York (Alexander Muhulica, Yasin Tuezen, Rahul Bane, Malik Usman Arshad) |
| **Version** | V 1.2 |
| **Actor** | Primary: Group Member (`SH-04`, `SH-06`; inherited by Group Organizer `SH-05`) |
| **Related Goals & Constraints** | Goals: `G6`, `G3`, `G3.1`, `G5`, `T6.1`, `T5.1`, `Q1`, `Q2`<br>Domain Constraints: `C1`, `C2`, `C3`, `C4`, `C5`, `C6`, `C8` |
| **Goal** | Inspect conflicting concurrent edits to a shared expense and commit a single valid, user-approved resolution that restores convergence across all group replicas. |
| **Description** | The Group Member opens a conflict-flagged expense and compares the authoritative server version with the local conflicting edit side by side. The Group Member picks one version or enters a combined resolution, SplitSync validates domain invariants (`UC5`), and the resolved expense is queued and synchronized (`UC2`) so every member sees the same confirmed state. |
| **Input data / functions** | Conflict record (authoritative server head version, local conflicting edit, differing fields), resolved expense (`description`, `amount`, `splitMethod`, `Share`s); functions: side-by-side diff view, `UC5` Validate Expense & Shares (shared domain core), `ExpenseChange` append, atomic local save + outbox enqueue, synchronization (`UC2`). |
| **Result** | The conflict marker is cleared, a single valid expense version is confirmed across all group replicas, and derived balances converge. |
| **Preconditions** | 1. The Sync Server is configured to the *Manual Resolution* conflict policy.<br>2. Synchronization (`UC2`, extension `4c`) has detected a `baseVersion` mismatch and stored a conflict record for the expense on the client. |
| **Postconditions** | **Success:** SplitSync has saved the resolved valid expense locally, cleared the local conflict flag, recorded an `ExpenseChange` entry, and queued an outbox operation referencing the latest server head `baseVersion`. Once synchronized (`UC2`), the Sync Server commits the new version and clears the conflict across all clients.<br>**Failure / deferred:** If the Group Member cancels or submits an invalid split, the conflict flag remains active until a valid resolution is submitted. |

> **Diagram reference:** See the system-wide UML Use Case Diagram in [`../models/use-case-diagram.md`](../models/use-case-diagram.md) ([PDF](../models/use-case-diagram.pdf)).

## Main Scenario

| Step | Actor | Action |
|---|---|---|
| 1 | Group Member | Sees the *Conflict* badge on an expense in the group ledger and opens the conflict resolution view. |
| 2 | SplitSync | Displays a side-by-side comparison of the *Server Head Version* (e.g., Alice's updated €80.00 dinner) and the *Local Conflicting Edit* (e.g., Bob's offline €40.00/€20.00 split on the €60.00 dinner), highlighting differing fields and change metadata. |
| 3 | Group Member | Resolves the conflict by accepting either version or entering a combined valid resolution (e.g., €80.00 total split €50.00/€30.00). |
| 4 | Group Member | Submits the resolution. |
| 5 | SplitSync | **`«include»` UC5 (Validate Expense & Shares):** the shared domain core checks that all amounts are positive integer minor units (`C8`), percentages sum to 100% if applicable (`C3`), and shares add up strictly to the total (`C1`, `C2`). |
| 6 | SplitSync | In one atomic local transaction, saves the resolved expense, appends an `ExpenseChange` entry, clears the local conflict flag, recalculates derived balances (`C5`, `C6`), and enqueues a new outbox operation (`opId`, latest server head `baseVersion`, resolved payload). |
| 7 | SplitSync | Synchronizes the resolution with the Sync Server (`UC2`). The Sync Server commits the new head version and distributes the confirmed state to all group members. |

## Alternative Scenarios

| # | Condition | Handling |
|---|---|---|
| 7a | The Group Member submits the resolution while offline | SplitSync saves the resolved expense locally with a *provisional* badge and keeps the resolution operation in the outbox until connectivity returns (`UC2`). |

## Extensions / Exceptions

| # | Condition | Handling |
|---|---|---|
| 5a | The custom resolution violates domain invariants (e.g., €80.00 total with shares €40.00 + €20.00) | SplitSync rejects the submission, highlights the exact mismatch, and returns to Step 3 without modifying local state. |
| 7b | Another member commits an even newer version while the Group Member is resolving the conflict | The Sync Server rejects the stale `baseVersion`. SplitSync refreshes the side-by-side comparison with the newest server head version and returns to Step 2. |

## Quality Requirements

| ID | Requirement |
|---|---|
| Q3.1 | The side-by-side conflict comparison renders within 500 ms of opening the flagged expense, without network access. |
| Q3.2 | Domain validation feedback on a submitted resolution appears within 200 ms. |
| Q3.3 | Convergence: after a valid resolution is synchronized, 100% of connected group replicas converge to the identical expense version and derived balances. |
| Q3.4 | Invariant enforcement: 0 resolutions are committed whose shares differ from the expense amount (`C1`). |
