# UC3: Resolve Expense Conflict

*SplitSync: Task 6 Use Case Model | Team New York | PIBA Software Architecture Lab, WS 2026/27*

| Field | Description |
|---|---|
| **ID / Name** | UC3 – Resolve Expense Conflict |
| **Primary Actor** | Group Member (inherited by Group Admin) |
| **Goal** | Inspect conflicting concurrent edits and commit a valid, user-approved resolution that restores convergence across all replicas. |

**Preconditions**
1. Server conflict resolution is configured to *Manual Resolution*.
2. Synchronization (UC2) detected a `baseVersion` mismatch and surfaced a conflict record on the client.

**Postconditions**
- **Success:** A single valid expense version is saved locally, queued in the outbox with the latest server head version, synced to the server, and the conflict flag is cleared on all clients.
- **Failure / Deferred:** If the member cancels or enters an invalid split, the conflict stays flagged until a valid resolution is submitted.

**Main Success Scenario**
1. The Group Member sees a Conflict indicator on an expense and opens the resolution view.
2. SplitSync shows a side-by-side comparison: *Server Head Version* (e.g., Bob's €60.00 split €40/€20) vs. *Local Conflicting Edit* (e.g., Alice's €80.00), highlighting differing fields.
3. The member resolves by choosing one version or entering a custom combination (e.g., €80.00 split €50/€30).
4. The member submits the resolution.
5. **«include» Validate Expense & Shares:** the domain core confirms positive integer cents and that shares sum to the total.
6. The client persists the resolved expense, clears the local conflict marker, and writes a new outbox op (`opId`, latest-head `baseVersion`, resolved payload) in one IndexedDB transaction.
7. The client syncs the resolution (UC2); the server commits the new head version and propagates the confirmed state to all members.

**Alternative & Exception Flows**

| # | Flow | Handling |
|---|---|---|
| 5a | Custom resolution violates share-sum invariant | Domain core rejects, highlights mismatch, returns to Step 3. |
| 7a | Another concurrent edit during resolution | Server rejects the stale `baseVersion`; the comparison view refreshes with the newest head version (returns to Step 2). |
| 7b | Resolution submitted offline | Resolved expense stored locally (provisional badge) and queued in the outbox until connectivity returns. |

## UC3 – Activity Diagram

```mermaid
flowchart TD
    A(["Conflict indicator shown<br/>on expense"]) --> B["Open conflict resolution view"]
    B --> C["Show side-by-side:<br/>Server Head vs. Local Edit<br/>(differences highlighted)"]
    C --> D["Member chooses: server version,<br/>local version, or custom split"]
    D --> E["Submit resolution"]
    E --> F{"«include» Validate:<br/>positive integer cents &<br/>sum(shares) = total?"}
    F -- "No (5a)" --> F1["Highlight mismatch,<br/>ask to correct shares"]
    F1 --> D
    F -- Yes --> G["Single IndexedDB transaction:<br/>save resolved expense,<br/>clear conflict marker,<br/>write outbox op (latest baseVersion)"]
    G --> H{"Online?"}
    H -- "No (7b)" --> H1["Stored as provisional,<br/>queued until connectivity returns"]
    H1 --> H2["Sync later (UC2)"]
    H -- Yes --> I["Sync resolution (UC2)"]
    H2 --> I
    I --> J{"Server head changed<br/>during resolution?"}
    J -- "Yes (7a)" --> J1["Server rejects stale baseVersion,<br/>refresh comparison with newest head"]
    J1 --> C
    J -- No --> K["Server commits new head version,<br/>propagates confirmed state<br/>to all members"]
    K --> Z([End: conflict cleared])
```

## UC3 – Sequence Diagram

```mermaid
sequenceDiagram
    actor M as Group Member
    participant UI as PWA UI
    participant DC as Domain Core
    participant DB as IndexedDB
    participant SC as Sync Coordinator
    participant API as Sync API

    M->>UI: Open expense with Conflict indicator
    UI->>DB: Load conflict record (server head + local op)
    DB-->>UI: Both versions
    UI-->>M: Side-by-side comparison, differences highlighted

    loop Until a valid resolution is submitted
        M->>UI: Pick a version or enter custom split, submit
        UI->>DC: validate(resolved expense)
        alt Shares ≠ total (5a)
            DC-->>UI: ValidationError
            UI-->>M: Highlight mismatch
        else Valid
            DC-->>UI: OK
        end
    end

    UI->>DB: TX: save resolved expense, clear conflict marker, add outbox op (latest baseVersion)
    DB-->>UI: COMMIT
    UI-->>M: Resolved (provisional)

    alt Offline (7b)
        Note over DB,SC: Op queued, sync on reconnect
    else Online
        UI->>SC: requestSync()
        SC->>API: POST /sync {resolution op}
        alt Stale baseVersion (7a)
            API-->>SC: Rejected + newest server head
            SC->>DB: Update conflict record
            UI-->>M: Refreshed comparison (back to Step 2)
        else Accepted
            API-->>SC: Ack + new head version
            SC->>DB: Mark confirmed, remove op
            API-->>API: Propagate confirmed state to other members
        end
    end
```
