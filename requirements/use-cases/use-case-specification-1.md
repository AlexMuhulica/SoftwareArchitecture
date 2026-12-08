# UC1: Edit Shared Expense

*SplitSync: Task 6 Use Case Model | Team New York | PIBA Software Architecture Lab, WS 2026/27*

| Section | Content |
|---|---|
| **ID** | UC1 |
| **Name** | Edit Shared Expense |
| **Author** | Team New York (Alexander Muhulica, Yasin Tuezen, Rahul Bane, Malik Usman Arshad) |
| **Version** | V 1.1 |
| **Actor** | Primary: Group Member (inherited by Group Organizer) |
| **Goal** | Modify the total amount or shares of an existing expense, online or offline, while guaranteeing domain invariants and clear sync-state visibility. |
| **Description** | The Group Member selects an existing expense and changes its total and shares. SplitSync validates the change, saves it locally together with an outbox operation, and shows the updated balances as provisional until the server confirms them. |
| **Input data / functions** | Expense (title, total in EUR cents, payer, member shares), sync badge, current `baseVersion`; functions: Validate Expense & Shares (shared domain core), outbox append, balance recalculation. |
| **Result** | The expense is updated locally, the change is queued for synchronization, and the balances are marked provisional. |
| **Preconditions** | 1. A Group Organizer has created the group, and the Group Member is an active member of it.<br>2. The target expense exists in the Group Member's local IndexedDB replica. |
| **Postconditions** | **Success:** SplitSync has saved the updated expense and a matching outbox operation (unique `opId`, `baseVersion`) in a single atomic IndexedDB transaction. Local balances are updated, and the expense and affected balances are marked *provisional* until the server confirms them.<br>**Failure:** SplitSync has written nothing (no expense change, no outbox entry), and the previous valid state remains. |

## UML Use Case Diagram

![UC1 Use Case Diagram](use-case-diagram-1.svg)

## Main Scenario

| Step | Actor | Action |
|---|---|---|
| 1 | Group Member | Opens a group ledger and selects an existing expense to edit. |
| 2 | SplitSync | Displays the expense details (title, total in EUR cents, payer, shares) and its sync badge (Confirmed / Provisional). |
| 3 | Group Member | Changes the total (e.g., €60.00 → €80.00) and adjusts the shares to match. |
| 4 | Group Member | Confirms and submits the edit. |
| 5 | SplitSync | **«include» Validate Expense & Shares:** the shared domain core checks that all amounts are integer cents and that the shares add up to the total. |
| 6 | SplitSync | Saves the updated expense and appends an idempotent operation (`opId`, `expenseId`, `baseVersion`, payload) to the outbox in one atomic IndexedDB transaction. |
| 7 | SplitSync | Recalculates the group balances, marks the expense and derived balances as provisional, and starts synchronization (UC2) if the device is online. |

## Alternative Scenarios

| # | Condition | Handling |
|---|---|---|
| 7a | The device is offline | SplitSync keeps the operation in the outbox, with a provisional badge, until connectivity returns. The queue survives app and browser restarts. |

## Extensions / Exceptions

| # | Condition | Handling |
|---|---|---|
| 1a | The selected expense has an unresolved conflict | SplitSync blocks the edit and prompts the Group Member to resolve the conflict first (→ UC3). The use case ends. |
| 5a | The shares do not add up to the total (e.g., €80.00 total with €40.00 + €20.00) | SplitSync rejects the edit, shows an inline error with the exact difference, and returns to Step 3. SplitSync writes nothing to IndexedDB or the outbox. |

## Quality Requirements

| ID | Requirement |
|---|---|
| Q1.1 | Saving the edit and updating the local balances takes at most 200 ms (95th percentile) without any network access. |
| Q1.2 | The expense and its outbox operation are written atomically: 0 edits are stored without a matching outbox entry, including after an app or browser restart. |
| Q1.3 | Validation uses integer cents only: 0 rounding errors in totals and shares. |
