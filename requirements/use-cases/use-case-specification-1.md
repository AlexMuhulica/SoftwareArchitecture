# UC1: Edit Shared Expense

*SplitSync: Task 6 Use Case Model | Team New York | PIBA Software Architecture Lab, WS 2026/27*

| Field | Description |
|---|---|
| **ID / Name** | UC1 – Edit Shared Expense |
| **Primary Actor** | Group Member (inherited by Group Admin) |
| **Goal** | Modify an existing expense's total or shares (online or offline) while guaranteeing domain invariants and clear sync-state visibility. |

**Preconditions**
1. A Group Admin has created the group and the actor is an active member.
2. The target expense exists in the actor's local IndexedDB replica.

**Postconditions**
- **Success:** The updated expense and an outbox operation (unique `opId`, `baseVersion`) are saved in a single atomic IndexedDB transaction. Local balances update immediately; the expense and affected balances are marked *provisional* until server confirmation.
- **Failure:** If validation fails, nothing is written (no expense change, no outbox entry); the previous valid state remains.

**Main Success Scenario**
1. The Group Member opens a group ledger and selects an existing expense to edit.
2. SplitSync displays the expense details (title, total in EUR cents, payer, shares) and its sync badge (Confirmed / Provisional).
3. The Group Member modifies the total (e.g., €60.00 → €80.00) and updates shares to match.
4. The Group Member confirms and submits the edit.
5. **«include» Validate Expense & Shares:** the shared domain core checks integer cents and that the sum of shares equals the total.
6. The client persists the updated expense and appends an idempotent operation (`opId`, `expenseId`, `baseVersion`, payload) to the outbox in one atomic transaction.
7. The UI recalculates balances immediately, marks the expense and derived balances as provisional, and starts synchronization if online.

**Alternative & Exception Flows**

| # | Flow | Handling |
|---|---|---|
| 5a | Share sum ≠ total (e.g., €80.00 with €40.00 + €20.00) | System blocks saving, shows inline error with the exact difference, returns to Step 3. No writes to IndexedDB or outbox. |
| 7a | Device is offline | Operation stays durably queued in the outbox (survives restarts) with a provisional badge until connectivity returns. |
| 7b | Expense has an unresolved conflict | Edit is blocked; the member is prompted to resolve the conflict first (→ UC3). |

> Implementation note: the check for 7b logically happens *before* the edit is committed (at Step 1/2). In the diagrams below it is shown at the start.

## UC1 – Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B["Open group ledger,<br/>select expense"]
    B --> C{"Expense in<br/>Conflict state?"}
    C -- "Yes (7b)" --> C1["Block edit,<br/>prompt to resolve"]
    C1 --> UC3(["→ UC3: Resolve Expense Conflict"])
    C -- No --> D["Display details + sync badge"]
    D --> E["Modify total and shares"]
    E --> F["Submit edit"]
    F --> G{"«include» Validate:<br/>integer cents &<br/>sum(shares) = total?"}
    G -- "No (5a)" --> G1["Show inline error<br/>with exact difference"]
    G1 --> E
    G -- Yes --> H["Single atomic IndexedDB transaction:<br/>save expense + append outbox op<br/>(opId, baseVersion)"]
    H --> I["Recalculate balances,<br/>mark as provisional"]
    I --> J{"Online?"}
    J -- "No (7a)" --> J1["Op stays queued in outbox<br/>until connectivity returns"]
    J -- Yes --> J2["Trigger sync (→ UC2)"]
    J1 --> Z([End])
    J2 --> Z
```

## UC1 – Sequence Diagram

```mermaid
sequenceDiagram
    actor M as Group Member
    participant UI as PWA UI
    participant DC as Domain Core
    participant DB as IndexedDB<br/>(Expenses + Outbox)
    participant SC as Sync Coordinator

    M->>UI: Select expense to edit
    UI->>DB: Load expense + sync state
    DB-->>UI: Expense, badge

    alt Expense in Conflict state (7b)
        UI-->>M: Edit blocked, resolve conflict first
        Note over UI,M: continues in UC3
    else No conflict
        UI-->>M: Show details and badge
        M->>UI: Change total and shares, submit
        UI->>DC: validate(expense)
        alt Sum of shares ≠ total (5a)
            DC-->>UI: ValidationError(difference)
            UI-->>M: Inline error, back to editing
        else Valid
            DC-->>UI: OK
            UI->>DB: BEGIN TX: put(expense), add(outbox op)
            DB-->>UI: COMMIT
            UI-->>M: Updated balances (provisional)
            opt Online
                UI->>SC: requestSync()
            end
            Note over DB: If offline (7a), op stays in outbox
        end
    end
```
