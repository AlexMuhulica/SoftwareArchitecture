# UC2: Synchronize Offline Changes

*SplitSync: Task 6 Use Case Model | Team New York | Software Architecture Lab, WS 2026/27*

| Section | Content |
|---|---|
| **ID** | UC2 |
| **Name** | Synchronize Offline Changes |
| **Author** | Team New York (Alexander Muhulica, Yasin Tuezen, Rahul Bane, Malik Usman Arshad) |
| **Version** | V 1.3 |
| **Actor** | Primary: Group Member (`SH-04`, `SH-06`; inherited by Group Organizer `SH-05`)<br>Secondary: Connectivity / Sync Timer (`«actor»`, triggers synchronization automatically on reconnect or interval) |
| **Related Goals & Constraints** | Goals: `G0`, `G2.2`, `G3`, `G6`, `T2.6`, `T2.7`, `T3.2`, `Q1`, `Q3`, `Q5`<br>Domain Constraints: `C1`–`C8` |
| **Goal** | Share pending offline changes with the group and retrieve changes confirmed by other members so all devices converge without duplicate bookings or silent invariant violations. |
| **Description** | SplitSync transmits pending changes recorded on the device in recorded order, prevents duplicate application of retried changes, checks for concurrent edits by other group members, validates domain invariants, and retrieves newly confirmed group changes. Once confirmed, local changes switch from *provisional* to *confirmed*. |
| **Input data / functions** | Pending local expense changes, group synchronization state; functions: duplicate-submission detection, concurrent-edit detection, configured conflict-handling policy, domain validation (`C1`–`C4`, `C8`), remote change retrieval. |
| **Result** | The device and shared group state agree on all confirmed non-conflicting expenses, and only unconfirmed changes remain pending on the device. |
| **Preconditions** | 1. The device has network connectivity.<br>2. The Group Member holds an active group membership session and a local group copy with zero or more pending offline changes. |
| **Postconditions** | **Success:** All confirmed pending changes are cleared from the pending queue, remote changes from other members are reflected locally, affected expenses transition from *provisional* to *confirmed*, and derived balances reflect the latest confirmed group state.<br>**Conflict / partial failure:** Under *Manual Resolution*, conflicting concurrent edits are preserved and flagged for `UC3`. Unconfirmed changes due to network drops remain pending and *provisional* for duplicate-free retry. |

> **Diagram reference:** See the system-wide UML Use Case Diagram in [`../models/use-case-diagram.md`](../models/use-case-diagram.md) ([PDF](../models/use-case-diagram.pdf)).

## Main Scenario

| Step | Actor | Action |
|---|---|---|
| 1 | Connectivity / Sync Timer or Group Member | Initiates synchronization automatically upon restored connectivity or periodic interval, or manually via the Group Member's sync action. |
| 2 | SplitSync | Collects all pending offline changes on the device in the order they were recorded for each expense. |
| 3 | SplitSync | Transmits the pending changes and requests any newer confirmed changes made by other group members. |
| 4 | SplitSync | Verifies for each incoming change that it has not already been applied (duplicate protection) and that no other member has confirmed a concurrent modification to the same expense in the meantime. |
| 5 | SplitSync | Validates the resulting expense against all domain invariants (`C1`–`C4`, `C8`), confirms the change as the latest group state, and records it in the group's change history. |
| 6 | SplitSync | Returns confirmations for all accepted changes together with all remote changes confirmed by other members since the device's last sync. |
| 7 | SplitSync | Updates the device consistently: clears confirmed pending changes, applies remote changes, recalculates derived balances (`C5`, `C6`), and transitions confirmed expenses and balances from *provisional* to *confirmed*. |

## Alternative Scenarios

| # | Condition | Handling |
|---|---|---|
| 4a | An incoming change was already applied during an earlier attempt (e.g., retried after a lost confirmation) | SplitSync skips re-applying the change so no duplicate expense or double edit occurs and returns the original confirmation. The flow continues at Step 6. |
| 4b | A concurrent modification is detected and the system is configured with an automatic overwrite baseline policy (evaluation mode) | SplitSync resolves the conflict automatically according to the configured baseline policy, logs the overwritten edit in the change history, and continues at Step 6. |

## Extensions / Exceptions

| # | Condition | Handling |
|---|---|---|
| 4c | A concurrent modification is detected under the default **Manual Resolution** policy (another member confirmed a newer edit while this device was offline) | SplitSync rejects silent overwriting, preserves both the currently confirmed group version and the conflicting local edit, and flags the expense as *conflicted*. The flow extends to **`UC3` (Resolve Expense Conflict)**. |
| 6a | Network connectivity drops before the device receives and stores the confirmation | SplitSync keeps unconfirmed changes pending on the device with *provisional* badges and retries safely in the next synchronization cycle (handled via `4a`). |

## Quality Requirements

| ID | Requirement |
|---|---|
| Q2.1 | Duplicate prevention: 0 duplicate expense bookings regardless of how many times a change is retried or redelivered after lost confirmations. |
| Q2.2 | Durability: 0 pending offline changes are lost on interrupted synchronization, dropped confirmations, or app restarts prior to confirmation. |
| Q2.3 | Convergence: after a conflict-free synchronization cycle, 100% of synchronized expenses and derived balances match the confirmed group state. |
| Q2.4 | Performance: synchronizing a batch of 100 changes completes within 5 seconds on a typical mobile connection. |
