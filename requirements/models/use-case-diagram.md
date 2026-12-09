# Use Case Diagram: SplitSync

The UML use case diagram illustrates how external actors interact with **SplitSync** to achieve the goals identified in the [Goal Model](goal-model.md) within the agreed system boundary.

- Diagram in this document: Mermaid representation below (renders directly on GitHub and in Markdown viewers)
- Printable vector version: [`use-case-diagram.pdf`](use-case-diagram.pdf) (editable TikZ source: [`use-case-diagram.tex`](use-case-diagram.tex))

**Derived from:** Stakeholder analysis (`SH-01`–`SH-08`), the PIBA concept and scope (`RS-03`), existing expense-splitting apps (`RS-01`), the [Domain Model](domain-model.md) (`C1`–`C10`), and the [Goal Model](goal-model.md) (`G0`–`G7`, `O1`, `Q1`–`Q5`).

---

## UML Use Case Diagram

```mermaid
flowchart LR
  GroupMember["«actor»<br/>Group Member"]
  GroupOrganizer["«actor»<br/>Group Organizer"]
  SyncTimer["«actor»<br/>Connectivity /<br/>Sync Timer"]

  GroupOrganizer -->|"generalization"| GroupMember

  subgraph SplitSync["SplitSync System"]
    direction LR
    UC4(["UC4: Add Shared Expense"])
    UC1(["UC1: Edit Shared Expense"]):::core
    UC3(["UC3: Resolve Expense Conflict"]):::core
    UC2(["UC2: Synchronize Offline Changes"]):::core
    UC5(["UC5: Validate Expense & Shares"]):::inc
    UC6(["UC6: View Balances & Provisional Status"])
    UC7(["UC7: View Expense Change History"])
    UC8(["UC8: Record Settlement"])
    UC9(["UC9: Join Group"])
    UC10(["UC10: Manage Own Data & Account"])
    UC11(["UC11: Create Group"])
    UC12(["UC12: Manage Group Members"])

    UC4 -.->|"«include»"| UC5
    UC1 -.->|"«include»"| UC5
    UC3 -.->|"«include»"| UC5
    UC3 -.->|"«extend»<br/>[conflict detected in manual mode]"| UC2
  end

  GroupMember --- UC4
  GroupMember --- UC1
  GroupMember --- UC3
  GroupMember --- UC2
  GroupMember --- UC6
  GroupMember --- UC7
  GroupMember --- UC8
  GroupMember --- UC9
  GroupMember --- UC10

  GroupOrganizer --- UC11
  GroupOrganizer --- UC12

  UC2 --- SyncTimer

  classDef core stroke-width:3px
  classDef inc stroke-dasharray: 5 3
  style SplitSync fill:transparent,stroke-width:2px
```

> **Legend:** Ovals with a **thick border** (`UC1`, `UC2`, `UC3`) mark the three core use cases with detailed textual specifications in `../use-cases/`. Regular ovals are additional system use cases; the **dashed-border** oval (`UC5`) is an included validation sub-use case.

---

## Actors

| Actor | Type | Related Stakeholders | Role & Responsibilities |
|---|---|---|---|
| **Group Member** | Primary (human) | `SH-04`, `SH-06` | Any regular or casual participant in an expense-sharing group. Records and edits expenses (online or offline), views derived balances and provisional status, inspects change history, resolves conflicts, records settlements, triggers manual sync, and manages own data/account. |
| **Group Organizer** | Primary (human, generalizes *Group Member*) | `SH-05` | Inherits all capabilities of **Group Member** and additionally creates groups and manages group membership (inviting or removing members). |
| **Connectivity / Sync Timer** | Secondary (`«actor»`, system/time event) | `SH-01`, `SH-02` | External runtime trigger that initiates automatic synchronization (`UC2`) when network connectivity returns or at periodic sync intervals. |

---

## System Use Cases Overview

Three core use cases (**UC1**, **UC2**, **UC3**) directly embody SplitSync's central offline-first synchronization and conflict-handling challenge and are specified in detail in `../use-cases/`.

| ID | Use Case | Primary / Secondary Actors | Goal Model & Domain Links | Detailed Spec | Summary |
|---|---|---|---|---|---|
| **UC1** | **Edit Shared Expense** | Group Member *(inherited by Group Organizer)* | `G2`, `G2.1`, `G2.2`, `G5`, `T2.1`–`T2.7`, `C1`–`C4`, `C8` | [`use-case-specification-1.md`](../use-cases/use-case-specification-1.md) | Modify an existing expense's description, amount, payer, or shares (online or offline), validate invariants via `UC5`, persist atomically with an outbox entry, and show updated balances as provisional. |
| **UC2** | **Synchronize Offline Changes** | Group Member, Connectivity / Sync Timer | `G2.2`, `G3`, `T2.6`, `T2.7`, `Q3`, `Q5` | [`use-case-specification-2.md`](../use-cases/use-case-specification-2.md) | Push queued outbox operations with idempotent operation IDs to the Sync Server, pull remote changes, prevent duplicates on retry, and transition confirmed edits from provisional to confirmed. |
| **UC3** | **Resolve Expense Conflict** | Group Member *(inherited by Group Organizer)* | `G6`, `G3`, `G5`, `T6.1`, `Q1`, `Q2`, `C1`–`C4`, `C8` | [`use-case-specification-3.md`](../use-cases/use-case-specification-3.md) | Compare conflicting concurrent edits side by side, choose a version or enter a valid combined resolution (validated via `UC5`), and synchronize the resolved state so all replicas converge. |
| **UC4** | **Add Shared Expense** | Group Member | `G2`, `G2.1`, `G2.2`, `T2.1`–`T2.7`, `C1`–`C4`, `C8` | — | Create a new shared expense with split method (`EQUAL`, `PERCENTAGE`, or `EXACT_AMOUNTS`), validate invariants via `UC5`, save locally with an outbox operation, and display provisional balances. |
| **UC5** | **Validate Expense & Shares** | *(included sub-use case)* | `G3.1`, `Q1`, `C1`–`C4`, `C8` | *(via UC1, UC3)* | Enforce domain invariants via the shared domain core: positive integer minor-unit amounts (`C8`), shares summing strictly to expense amount (`C1`, `C2`), percentages summing to 100% (`C3`), and valid group memberships (`C4`). |
| **UC6** | **View Balances & Provisional Status** | Group Member | `G3`, `G3.1`, `T3.1`, `T3.2`, `Q1`, `C5`, `C6` | — | Inspect derived net balances for all members (zero-sum across the group) together with clear indicators distinguishing confirmed, provisional, and conflicted entries. |
| **UC7** | **View Expense Change History** | Group Member | `G5`, `T5.1`, `Q1`, `Q4` | — | View chronological `ExpenseChange` entries showing who modified an expense, when, and what changed, supporting transparency and fair conflict resolution. |
| **UC8** | **Record Settlement** | Group Member | `G4`, `T4.1`, `T4.2`, `C5`–`C8` | — | See simplified who-pays-whom amounts and record an external settlement payment between two group members to reduce debts toward zero. |
| **UC9** | **Join Group** | Group Member | `G1`, `T1.1`, `T1.2`, `Q2` | — | Join an existing expense group either with a registered account (`T1.1`) or low-friction invite link without an account (`T1.2`, supporting casual users `SH-06`). |
| **UC10** | **Manage Own Data & Account** | Group Member | `G7`, `T7.1`, `T7.2`, `Q4`, `C10` | — | View own stored personal data (`T7.1`), leave a group once balance is zero (`C10`), or delete own account (`T7.2`, GDPR `RS-13`). |
| **UC11** | **Create Group** | Group Organizer | `O1`, `TO1.1`, `C9` | — | Create a new expense group with a single group currency (ISO 4217) and initialize the creator with role `ORGANIZER`. |
| **UC12** | **Manage Group Members** | Group Organizer | `O1`, `TO1.2`, `TO1.3`, `C9`, `C10` | — | Generate/send invitations to add members (`TO1.2`) and remove members while preserving organizer and zero-balance constraints (`TO1.3`, `C9`, `C10`). |

---

## UML Relationships & Modelling Rationale

- **Actor Generalization (`Group Organizer ──▷ Group Member`):** Matches the [Goal Model](goal-model.md) (`Group Organizer is a Group Member`) and [Domain Model](domain-model.md) (`Role` enumeration). Avoids duplicating all nine `Group Member` associations for `Group Organizer`.
- **`«include»` (`UC1`, `UC3`, `UC4` → `UC5 Validate Expense & Shares`):** Every creation, edit, or conflict resolution of an expense unconditionally runs shared domain core validation so financial invariants (`C1`–`C4`, `C8`) can never be bypassed.
- **`«extend»` (`UC3 Resolve Expense Conflict` → `UC2 Synchronize Offline Changes`):** Under the *Manual Resolution* conflict policy, a `baseVersion` mismatch detected during `UC2` flags a conflict and conditionally extends the sync flow into `UC3`. Because a user can also inspect and resolve a flagged conflict later from the ledger, `Group Member` retains a direct association to `UC3`.
- **No `«include»` from `UC1`/`UC4` to `UC2`:** Recording or editing an expense succeeds offline without synchronization; therefore `UC2` is triggered asynchronously (on reconnect/timer or manual request) rather than mandatorily included.
- **System Boundary & Out-of-Scope Notes:** Real monetary transfers, bank links, and multi-currency conversion are intentionally outside the SplitSync system boundary (`RS-03`); `UC8` only records external settlements. Server-side configuration of the pluggable conflict-resolution policy (e.g., switching between *Manual Resolution* and *Last-Write-Wins* for evaluation by `SH-02`) is an operational/experimental configuration concern rather than an end-user interaction.
