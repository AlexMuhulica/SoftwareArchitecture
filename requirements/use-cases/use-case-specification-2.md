# UC2: Synchronize Offline Changes

*SplitSync: Task 6 Use Case Model | Team New York | PIBA Software Architecture Lab, WS 2026/27*

| Field | Description |
|---|---|
| **ID / Name** | UC2 – Synchronize Offline Changes |
| **Primary Actor** | Group Member (or initiated by the secondary actor Connectivity / Sync Timer) |
| **Goal** | Reliably transmit queued outbox operations and pull remote changes so all replicas converge without duplicate bookings or silent invariant violations. |

**Preconditions**
1. The client has network connectivity to the Sync Server.
2. The client holds a valid group membership session and local replica (zero or more pending outbox operations).

**Postconditions**
- **Success:** Acknowledged operations are removed from the outbox, remote changes are merged into IndexedDB, affected expenses move from provisional to confirmed, and balances reflect the latest server version.
- **Conflict / Partial failure:** Conflicting operations are flagged for resolution (manual mode); unacknowledged operations remain in the outbox for idempotent retry.

**Main Success Scenario**
1. Connectivity is restored (detected by the Timer) or the member triggers sync manually.
2. The Sync Coordinator reads pending operations from the outbox in FIFO order per entity.
3. The client sends a batch (`opId`, `expenseId`, `baseVersion`, mutation) plus its last change-log cursor to the Sync API.
4. For each operation the server checks whether `opId` was already processed (idempotency) and whether `baseVersion` equals the current head version of `expenseId`.
5. The server runs shared domain core validation, increments the version, appends to the change log, and records `opId` as processed.
6. The server returns acknowledgments for committed `opId`s plus remote changes since the client's cursor.
7. In one local transaction the client deletes acknowledged outbox entries, applies remote changes, updates the cursor, and switches provisional indicators to confirmed.

**Alternative & Exception Flows**

| # | Flow | Handling |
|---|---|---|
| 4a | Duplicate `opId` (lost ack retry) | Server finds `opId` in its processed log, skips re-applying, and returns the original acknowledgment. No duplicate booking. |
| 4b | Outdated `baseVersion` (concurrent edit) | **Manual Resolution policy:** server rejects auto-commit and flags a conflict with both server version and incoming op (→ UC3). **LWW policy (optional, for experiments):** server applies the latest timestamped valid state and logs the overwritten edit. |
| 6a | Network drops mid-sync | Unacknowledged ops remain in the outbox with provisional badges and are retried next cycle via 4a. |

## UC2 – Activity Diagram

```mermaid
flowchart TD
    A(["Connectivity restored /<br/>timer tick / manual trigger"]) --> B["Read pending outbox ops<br/>(FIFO per entity)"]
    B --> C["Send batch + last cursor<br/>to Sync API"]
    C --> D{"Network drops<br/>before response?"}
    D -- "Yes (6a)" --> D1["Ops stay in outbox<br/>(provisional)"]
    D1 --> D2["Retry next sync cycle"]
    D2 --> B
    D -- No --> E{"opId already<br/>processed?"}
    E -- "Yes (4a)" --> E1["Skip mutation,<br/>return original ack"]
    E -- No --> F{"baseVersion =<br/>server head version?"}
    F -- "No (4b)" --> G{"Resolution<br/>policy?"}
    G -- Manual --> G1["Reject auto-commit,<br/>flag conflict<br/>(server + client versions)"]
    G1 --> G2(["→ UC3: Resolve Expense Conflict"])
    G -- "LWW (variant)" --> G3["Apply latest timestamped<br/>valid state, log overwrite"]
    G3 --> H
    F -- Yes --> H["Domain core validation,<br/>increment version,<br/>append change log,<br/>record opId"]
    E1 --> I
    H --> I["Return acks +<br/>remote changes since cursor"]
    I --> J["Client TX: delete acked ops,<br/>apply remote changes,<br/>update cursor,<br/>provisional → confirmed"]
    J --> Z([End])
```

## UC2 – Sequence Diagram

```mermaid
sequenceDiagram
    participant T as Connectivity / Sync Timer
    actor M as Group Member
    participant SC as Sync Coordinator<br/>(Client)
    participant DB as IndexedDB
    participant API as Sync API
    participant CL as Change Log +<br/>Processed Ops
    participant DC as Domain Core

    alt Auto trigger
        T->>SC: online / interval event
    else Manual trigger
        M->>SC: Tap "Sync now"
    end

    SC->>DB: Read outbox (FIFO per entity)
    DB-->>SC: Pending ops
    SC->>API: POST /sync {ops[], cursor}

    loop For each operation
        API->>CL: opId processed?
        alt Duplicate opId (4a)
            CL-->>API: yes
            API-->>API: Reuse original ack
        else New opId
            API->>CL: Head version of expenseId?
            alt baseVersion mismatch (4b)
                API-->>API: Apply resolution policy
                Note over API: Manual: flag conflict (→ UC3)<br/>LWW: apply latest, log overwrite
            else baseVersion matches
                API->>DC: validate(resulting expense)
                DC-->>API: OK
                API->>CL: Append change, version++, store opId
            end
        end
    end

    alt Response received
        API-->>SC: acks[] + conflicts[] + remoteChanges[] + newCursor
        SC->>DB: TX: delete acked ops, apply changes, set cursor, mark confirmed
        DB-->>SC: COMMIT
    else Network drops (6a)
        API--xSC: connection lost
        Note over SC,DB: Outbox untouched, retry next cycle
    end
```
