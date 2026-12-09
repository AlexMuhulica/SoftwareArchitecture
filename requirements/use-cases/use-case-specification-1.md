# UC1: Edit Shared Expense

*SplitSync: Task 6 Use Case Model | Team New York | Software Architecture Lab, WS 2026/27*

| Section | Content |
|---|---|
| **ID** | UC1 |
| **Name** | Edit Shared Expense |
| **Author** | Team New York (Alexander Muhulica, Yasin Tuezen, Rahul Bane, Malik Usman Arshad) |
| **Version** | V 1.2 |
| **Actor** | Primary: Group Member (`SH-04`, `SH-06`; inherited by Group Organizer `SH-05`) |
| **Related Goals & Constraints** | Goals: `G2`, `G2.1`, `G2.2`, `G3`, `G5`, `T2.1`–`T2.7`, `T3.2`, `Q1`, `Q3`, `Q5`<br>Domain Constraints: `C1`, `C2`, `C3`, `C4`, `C5`, `C6`, `C8` |
| **Goal** | Modify the details, amount, payer, or shares of an existing expense, online or offline, while guaranteeing domain invariants and clear sync-state visibility. |
| **Description** | The Group Member selects an existing expense and updates its description, amount, split method, or member shares. SplitSync validates the change via the shared domain core (`UC5`), persists it locally together with an outbox operation and change record, and displays updated balances as *provisional* until the Sync Server confirms them. |
| **Input data / functions** | Expense (`description`, `amount` in integer minor units of the group currency, `date`, payer `Membership`, `splitMethod` ∈ {`EQUAL`, `PERCENTAGE`, `EXACT_AMOUNTS`}, member `Share`s), sync badge, current `baseVersion`; functions: `UC5` Validate Expense & Shares (shared domain core), atomic local save + outbox append, `ExpenseChange` recording, derived balance recalculation (`C5`). |
| **Result** | The expense and change history are updated locally, an idempotent outbox operation is queued for synchronization, and affected balances are marked *provisional*. |
| **Preconditions** | 1. A Group Organizer has created the group (`UC11`), and the Group Member holds an active `Membership` in it (`UC9`).<br>2. The target expense exists in the Group Member's local device replica (IndexedDB). |
| **Postconditions** | **Success:** SplitSync has persisted the updated expense, an `ExpenseChange` summary, and a matching outbox operation (unique `opId`, `baseVersion`) in one atomic local transaction. Derived group balances are recalculated (summing to zero, `C6`), and the expense and affected balances are marked *provisional* until confirmed by the Sync Server.<br>**Failure:** Nothing is written (no expense modification, no outbox entry), and the previous valid local state remains unchanged. |

> **Diagram reference:** See the system-wide UML Use Case Diagram in [`../models/use-case-diagram.md`](../models/use-case-diagram.md) ([PDF](../models/use-case-diagram.pdf)).

## Main Scenario

| Step | Actor | Action |
|---|---|---|
| 1 | Group Member | Opens a group ledger and selects an existing expense to edit. |
| 2 | SplitSync | Displays the expense details (`description`, `amount`, `date`, payer, `splitMethod`, and `Share`s) along with its sync status badge (`Confirmed` / `Provisional`). |
| 3 | Group Member | Modifies the expense (e.g., updates dinner amount from €60.00 to €80.00) and adjusts the split method or member shares accordingly. |
| 4 | Group Member | Confirms and submits the edit. |
| 5 | SplitSync | **`«include»` UC5 (Validate Expense & Shares):** the shared domain core verifies that all amounts are positive integer minor units (`C8`), all referenced members belong to the group (`C4`), percentages sum to 100% if `PERCENTAGE` is selected (`C3`), and shares add up exactly to the expense amount (`C1`, `C2`). |
| 6 | SplitSync | Persists the updated expense, records an `ExpenseChange` entry, and appends an idempotent outbox operation (`opId`, `expenseId`, `baseVersion`, payload) in a single atomic IndexedDB transaction. |
| 7 | SplitSync | Recalculates derived group balances (`C5`, `C6`), marks the expense and affected balances as *provisional*, and triggers synchronization (`UC2`) if the device is online. |

## Alternative Scenarios

| # | Condition | Handling |
|---|---|---|
| 7a | The device is offline | SplitSync retains the operation in the local outbox with a *provisional* badge until connectivity returns. The local state and outbox survive app and browser restarts. |

## Extensions / Exceptions

| # | Condition | Handling |
|---|---|---|
| 1a | The selected expense has an unresolved conflict | SplitSync blocks further direct edits and prompts the Group Member to resolve the existing conflict first (→ `UC3`). The use case ends. |
| 5a | Shares do not add up to the expense amount (`C1`), an amount is ≤ 0 (`C8`), or percentages do not sum to 100% (`C3`) | SplitSync rejects the edit, displays an inline validation error showing the exact difference, and returns to Step 3. Nothing is written to local storage or the outbox. |

## Quality Requirements

| ID | Requirement |
|---|---|
| Q1.1 | Saving a valid edit and recalculating local balances completes within 200 ms (95th percentile) without network access. |
| Q1.2 | Expense updates and outbox entries are written atomically: 0 edits are persisted without a matching outbox entry, including across app or browser restarts. |
| Q1.3 | Domain validation uses exact integer minor units (cents) only: 0 floating-point rounding errors in expense amounts, shares, or derived balances. |
