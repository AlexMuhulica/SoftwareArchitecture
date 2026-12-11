# UC1: Edit Shared Expense

*SplitSync: Task 6 Use Case Model | Team New York | Software Architecture Lab, WS 2026/27*

| Section | Content |
|---|---|
| **ID** | UC1 |
| **Name** | Edit Shared Expense |
| **Author** | Team New York (Alexander Muhulica, Yasin Tuezen, Rahul Bane, Malik Usman Arshad) |
| **Version** | V 1.3 |
| **Actor** | Primary: Group Member (`SH-04`, `SH-06`; inherited by Group Organizer `SH-05`) |
| **Related Goals & Constraints** | Goals: `G2`, `G2.1`, `G2.2`, `G3`, `G5`, `T2.1`, `T2.3`–`T2.7`, `T3.2`, `Q1`, `Q3`, `Q5`<br>Domain Constraints: `C1`, `C2`, `C3`, `C4`, `C5`, `C6`, `C8` |
| **Goal** | Modify the details, amount, payer, or shares of an existing expense, online or offline, while guaranteeing domain invariants and clear sync-state visibility. |
| **Description** | The Group Member selects an existing expense and updates its description, amount, split method, or member shares. SplitSync validates the change against domain invariants (`UC5`), persists it reliably on the device for synchronization together with a change record, and displays updated balances as *provisional* until the change is confirmed for the group. |
| **Input data / functions** | Expense (`description`, `amount` in the group's single `currency`, `date`, payer `Membership`, `splitMethod` ∈ {`EQUAL`, `PERCENTAGE`, `EXACT_AMOUNTS`}, member `Share`s), current status indicator; functions: `UC5` Validate Expense & Shares, persistent offline save, `ExpenseChange` recording, derived balance recalculation (`C5`). |
| **Result** | The expense and change history are updated on the device, the change is queued reliably for synchronization, and affected balances are marked *provisional*. |
| **Preconditions** | 1. A Group Organizer has created the group (`UC11`), and the Group Member holds an active `Membership` in it (`UC9`).<br>2. The target expense is available in the Group Member's local device copy of the group. |
| **Postconditions** | **Success:** SplitSync has durably stored the updated expense, an `ExpenseChange` summary, and the pending change for synchronization on the device so it survives app restarts. Derived group balances are recalculated (summing to zero, `C6`), and the expense and affected balances are marked *provisional* until confirmed across the group.<br>**Failure:** Nothing is stored or queued, and the previous valid expense state remains unchanged. |

> **Diagram reference:** See the system-wide UML Use Case Diagram in [`../models/use-case-diagram.md`](../models/use-case-diagram.md) ([PDF](../models/use-case-diagram.pdf)).

## Main Scenario

| Step | Actor | Action |
|---|---|---|
| 1 | Group Member | Opens a group ledger and selects an existing expense to edit. |
| 2 | SplitSync | Displays the expense details (`description`, `amount`, `date`, payer, `splitMethod`, and `Share`s) along with its status indicator (`Confirmed` / `Provisional`). |
| 3 | Group Member | Modifies the expense (e.g., updates a dinner amount from €60.00 to €80.00) and adjusts the split method or member shares accordingly. |
| 4 | Group Member | Confirms and submits the edit. |
| 5 | SplitSync | **`«include»` UC5 (Validate Expense & Shares):** verifies that all amounts are positive with exact currency precision (`C8`), all referenced members belong to the group (`C4`), percentages sum to 100% if `PERCENTAGE` is selected (`C3`), and shares add up exactly to the expense amount (`C1`, `C2`). |
| 6 | SplitSync | Durably saves the updated expense, records an `ExpenseChange` entry, and queues the pending edit on the device for synchronization so that the edit and its sync state stay consistent even if the app closes unexpectedly. |
| 7 | SplitSync | Recalculates derived group balances (`C5`, `C6`), marks the expense and affected balances as *provisional*, and initiates synchronization (`UC2`) if connectivity is available. |

## Alternative Scenarios

| # | Condition | Handling |
|---|---|---|
| 7a | The device is offline | SplitSync retains the pending edit on the device with a *provisional* badge until connectivity returns. The stored edit survives app and browser restarts. |

## Extensions / Exceptions

| # | Condition | Handling |
|---|---|---|
| 1a | The selected expense has an unresolved conflict | SplitSync blocks further direct edits and prompts the Group Member to resolve the existing conflict first (→ `UC3`). The use case ends. |
| 5a | Shares do not add up to the expense amount (`C1`), an amount is ≤ 0 (`C8`), or percentages do not sum to 100% (`C3`) | SplitSync rejects the edit, displays an inline validation error showing the exact discrepancy, and returns to Step 3 without modifying any stored data. |

## Quality Requirements

| ID | Requirement |
|---|---|
| Q1.1 | Saving a valid edit and recalculating local balances completes within 200 ms (95th percentile) without network access. |
| Q1.2 | Durability & consistency: 0 recorded offline edits are lost or left unqueued across app or browser restarts before synchronization. |
| Q1.3 | Exact precision: 0 floating-point rounding errors occur in expense amounts, shares, or derived balances. |
