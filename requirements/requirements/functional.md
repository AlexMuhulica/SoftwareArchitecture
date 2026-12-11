# Functional Requirements — SplitSync

This specification defines the functional requirements for **SplitSync: Offline-First Expense Splitting**, structured according to **IEEE Std. 830-1998** (Section 3.2, organized by functional feature). All requirements describe **what** the system must do in the problem space; concrete implementation mechanisms (such as local storage engines, outbox schemas, operation IDs, version numbers, or code-sharing packages) are intentionally deferred to architectural design and ADRs.

**Derived from:** Stakeholder Analysis (`SH-01`–`SH-08`), Requirements Sources (`RS-01`–`RS-14`), Domain Model (`C1`–`C10`), Goal Model (`G0`–`G7`, `O1`, `T1.1`–`T7.2`, `TO1.1`–`TO1.3`, `Q1`–`Q5`), and Use Case Model (`UC1`–`UC12`, including detailed scenarios in `use-case-specification-1.md`, `use-case-specification-2.md`, and `use-case-specification-3.md`).

---

## Specification Conventions (IEEE Std. 830-1998)

- **Unique Identifiers:** Every requirement is uniquely numbered `FR-01` through `FR-30`.
- **Mandatory Wording:** All requirements use the imperative form *"The system shall..."* with terminology strictly matching the [Domain Model Glossary](../models/domain-model.md).
- **Priority Ranking (IEEE 830):**
  - **Essential (16):** Minimum core logic required for the 2-week architectural prototype (offline expense add/edit, domain invariant validation, persistent offline storage, duplicate-free synchronization, conflict detection & manual resolution, derived zero-sum balances, and provisional/conflicted status visibility).
  - **Conditional (13):** Secondary workflows, group-management CRUD, edge-case handling, privacy controls, and evaluation capabilities implemented beyond the core prototype.
  - **Optional (1):** Stretch capability explicitly marked optional in the PIBA (rule-based automatic merging of non-overlapping edits).
- **Verifiability:** Every requirement specifies an objective verification criterion testable via automated tests, simulated network faults, or UI acceptance checks.
- **Explicit Out-of-Scope Boundaries (`RS-03`):** Real payment execution, bank links, and multi-currency conversion are intentionally excluded.

---

## 1. Group & Membership Management

| ID | Priority | Functional Requirement | Traceability (Goals / UCs / Constraints / Sources) | Verification Criterion |
|---|---|---|---|---|
| **FR-01** | Conditional | The system shall allow a user to create a new `Group` with a non-empty `name` and a single ISO 4217 `currency` code (e.g., `EUR`), assigning the creator an active `Membership` with role `ORGANIZER`. | `O1`, `TO1.1`, `UC11`, `C9`, `SH-05`, `RS-03`, `RS-06` | Creating a group with valid name and currency creates the group with one active `ORGANIZER` membership; empty name or invalid currency code is rejected. |
| **FR-02** | Conditional | The system shall allow a `Group Organizer` to create an invitation for an existing group so other users can join. | `O1`, `TO1.2`, `UC12`, `SH-05` | An organizer can create a valid invitation bound to the group; non-organizers cannot create or revoke group invitations. |
| **FR-03** | Conditional | The system shall allow a user to join a group either (a) with an account (`name` and `email`) or (b) via a valid group invitation by providing only a display `name` without an email-based account, creating an active `Membership` with role `MEMBER`. | `G1`, `T1.1`, `T1.2`, `Q2`, `UC9`, `SH-04`, `SH-06` | Both account-based join and invite-based join without email create an active `MEMBER` membership; invalid or revoked invitations are rejected. |
| **FR-04** | Conditional | The system shall allow a `Group Organizer` to remove a member, and a `Group Member` to leave a group, only when (a) the member's derived `/balance` in that group is `0` (`C10`) and (b) at least one active `ORGANIZER` remains (`C9`), recording `leftAt` without deleting historical expenses, shares, settlements, or change history. | `O1`, `TO1.3`, `UC10`, `UC12`, `C9`, `C10`, `SH-04`, `SH-05` | Attempting to remove/leave with a non-zero balance or as the last active organizer is rejected; valid leaving sets `leftAt` while historical records and group balances remain intact. |

---

## 2. Expense Recording, Editing & Domain Validation

| ID | Priority | Functional Requirement | Traceability (Goals / UCs / Constraints / Sources) | Verification Criterion |
|---|---|---|---|---|
| **FR-05** | Essential | The system shall allow an active `Group Member` to add a new `Expense` to a group with a non-empty `description`, a positive `amount` in the group's single `currency`, a `date`, a payer `Membership`, a `splitMethod` (`EQUAL`, `PERCENTAGE`, or `EXACT_AMOUNTS`), and one or more member `Share`s. | `G2`, `G2.1`, `T2.1`, `T2.3`–`T2.5`, `UC4`, `C1`–`C4`, `C8`, `SH-04`, `RS-01` | Submitting valid inputs for each split method creates the expense and its corresponding shares. |
| **FR-06** | Essential | The system shall allow an active `Group Member` to select an existing expense from the group ledger and modify its `description`, `amount`, `date`, payer `Membership`, `splitMethod`, or `Share`s. | `G2`, `G2.1`, `T2.1`, `T2.3`–`T2.5`, `UC1` (Steps 1–4), `SH-04`, `RS-03` | Opening a confirmed or provisional expense displays its current fields and status, and submitting valid edits updates the expense. |
| **FR-07** | Conditional | The system shall prevent direct editing of any expense currently flagged with an unresolved conflict and prompt the user to resolve the conflict first (`UC3`). | `G6`, `UC1` (Ext. `1a`), `UC3`, `SH-04`, `SH-05` | Attempting to edit a conflict-flagged expense blocks edit submission and directs the user to `UC3`. |
| **FR-08** | Essential | The system shall require every `Expense`, `Share`, and `Settlement` amount to be strictly greater than zero (`C8`) and shall represent and compute all monetary values with exact smallest-currency-unit precision so no rounding drift occurs. | `G3.1`, `Q1`, `UC1` (`Q1.3`), `UC5`, `C8`, `RS-06`, `SH-01` | Automated tests verify 0 floating-point drift across repeated splits and balance derivations and confirm that `0` or negative amounts are rejected. |
| **FR-09** | Essential | The system shall enforce the following domain invariants both immediately when a member records or edits an expense (including offline) and before any synchronized change is accepted for the group: (a) the shares of an expense add up exactly to the expense amount (`C1`); (b) under `EQUAL` split, any indivisible remainder is allocated deterministically across shares so `C1` holds (`C2`); (c) under `PERCENTAGE` split, every share carries a percentage summing to exactly `100`, while `percentage` is unset for other methods (`C3`); and (d) the payer and every share debtor belong to the expense's group (`C4`). | `G3.1`, `Q1`, `UC1` (Step 5), `UC3` (Step 5), `UC4`, `UC5`, `C1`–`C4`, `SH-01`, `RS-03`, `RS-06` | Automated validation tests run both offline and during synchronization confirm `C1`–`C4` (e.g., €10.00 split 3 ways yields €3.34 + €3.33 + €3.33). |
| **FR-10** | Essential | The system shall reject any expense creation, edit, or conflict resolution that violates `FR-08` or `FR-09`, display an inline validation error stating the exact discrepancy, and leave all stored expense data unchanged. | `G3.1`, `Q1`, `UC1` (Ext. `5a`), `UC3` (Ext. `5a`), `UC5`, `SH-04` | Submitting an €80.00 expense with shares €40.00 + €20.00 shows an inline €20.00 mismatch error and writes 0 changes. |

---

## 3. Offline Operation & Synchronization

| ID | Priority | Functional Requirement | Traceability (Goals / UCs / Constraints / Sources) | Verification Criterion |
|---|---|---|---|---|
| **FR-11** | Essential | The system shall allow `Group Member`s to view cached group expenses and balances and to add or edit expenses when the device has no network connectivity. | `G0`, `G2.2`, `T2.7`, `Q3`, `UC1` (Alt. `7a`), `UC4`, `UC6`, `SH-04`, `RS-03` | With network connectivity disabled, viewing balances and adding/editing expenses succeed locally without errors. |
| **FR-12** | Essential | The system shall persist expenses, edits, and conflict resolutions recorded offline on the user's device so that no recorded change is lost if the application or browser closes or restarts before synchronization completes. | `G2.2`, `T2.7`, `Q3`, `Q5`, `UC1` (Step 6, Alt. `7a`, `Q1.2`), `UC2` (`Q2.2`), `SH-04`, `SH-06`, `RS-09` | Recording expenses offline, closing and restarting the app/browser, and reconnecting confirms 100% of offline edits survive and remain queued for sync. |
| **FR-13** | Conditional | The system shall initiate synchronization (`UC2`) automatically when connectivity is restored or periodically while online, and shall also allow a `Group Member` to trigger synchronization manually. | `G2.2`, `T2.6`, `T2.7`, `Q3`, `UC2` (Step 1), `SH-04`, `RS-03` | Reconnecting an offline device triggers automatic sync without user input; invoking the manual sync action initiates an immediate sync cycle. |
| **FR-14** | Essential | During synchronization, the system shall submit pending offline changes in the order they were recorded on the device, retrieve changes confirmed by other group members, and transition confirmed local changes from *provisional* to *confirmed*. | `G2.2`, `G3`, `T2.6`, `T2.7`, `Q1`, `Q5`, `UC2` (Steps 2–7), `SH-01`, `SH-04` | Sequential offline edits to an expense synchronize in recorded order, remote edits from other members appear locally, and synced entries switch from *provisional* to *confirmed*. |
| **FR-15** | Essential | The system shall ensure that retrying or repeating synchronization of the same change (e.g., after an interrupted connection or lost confirmation) never creates duplicate expenses or applies the same edit more than once. | `G2.2`, `Q5`, `UC2` (Alt. `4a`, `Q2.1`), `RS-05`, `RS-10`, `SH-01`, `SH-02` | Repeating the same synchronization transmission or dropping confirmations before delivery produces 0 duplicate expenses or double-applied edits. |
| **FR-16** | Essential | If synchronization is interrupted before confirmation is received and stored on the device, the system shall retain all unconfirmed changes in *provisional* state and re-attempt synchronization once connectivity recovers without losing any change. | `G2.2`, `Q5`, `UC2` (Ext. `6a`, `Q2.2`), `RS-12`, `SH-02` | Interrupting network communication mid-sync leaves unconfirmed changes intact and provisional, and all changes succeed on subsequent reconnect. |
| **FR-17** | Essential | Once all pending changes are synchronized and any conflicts are resolved, all connected group members' devices shall converge to the identical set of confirmed expenses and derived balances. | `G0`, `G3`, `Q1`, `Q5`, `UC2` (`Q2.3`), `UC3` (`Q3.3`), `SH-04`, `SH-05`, `RS-03` | After syncing multiple devices (with and without resolved conflicts), 100% of devices show identical expense versions and member balances. |

---

## 4. Conflict Detection & Resolution

| ID | Priority | Functional Requirement | Traceability (Goals / UCs / Constraints / Sources) | Verification Criterion |
|---|---|---|---|---|
| **FR-18** | Essential | The system shall detect when two or more members have concurrently modified the same expense before seeing each other's changes. | `G6`, `UC2` (Step 4, Ext. `4c`), `UC3`, `SH-01`, `SH-05` | When two offline clients edit the same expense and synchronize sequentially, a conflict is detected on the second synchronization in 100% of test runs. |
| **FR-19** | Essential | Under the default conflict-handling behavior, when a concurrent edit conflict is detected, the system shall prevent silent overwriting, preserve both the currently confirmed group version and the conflicting local edit, and flag the expense as *conflicted* for user resolution. | `G6`, `T6.1`, `Q1`, `UC2` (Ext. `4c`), `UC3` (Precondition 2), `SH-04`, `SH-05`, `RS-03` | Alice's confirmed €80.00 edit followed by Bob's concurrent offline €40/€20 split produces a conflict retaining both versions with 0 edits silently dropped. |
| **FR-20** | Conditional | For any *conflicted* expense, the system shall display the currently confirmed group version and the conflicting local edit side by side, highlighting differing fields (`description`, `amount`, `date`, payer, `splitMethod`, `Share`s) and edit attribution—even while offline. | `G6`, `G5`, `T6.1`, `T5.1`, `UC3` (Steps 1–2, `Q3.1`), `SH-04`, `SH-05` | Opening a flagged conflict offline displays both versions side by side with differing fields visually highlighted. |
| **FR-21** | Essential | The system shall allow a `Group Member` to resolve a flagged conflict by (a) keeping the confirmed group version, (b) keeping the local edit, or (c) entering a combined valid expense and share breakdown; upon validation (`FR-08`, `FR-09`), the system shall clear the conflict flag and synchronize the resolved expense across the group (retaining it as *provisional* if submitted offline). | `G6`, `T6.1`, `Q1`, `Q2`, `UC3` (Steps 3–7, Alt. `7a`, `Q3.3`, `Q3.4`), `UC5`, `C1`–`C4`, `C8`, `SH-04`, `SH-05` | All three resolution options validate cleanly, clear the conflict flag, and converge all group replicas; offline submission persists as *provisional* and syncs on reconnect. |
| **FR-22** | Conditional | If another group member confirms a newer change to the same expense while a user is reviewing or submitting a conflict resolution, the system shall prevent overwriting that newer change, refresh the conflict comparison with the latest confirmed version, and let the user finalize the resolution. | `G6`, `Q1`, `UC3` (Ext. `7b`), `SH-04`, `SH-05` | A concurrent confirmation during conflict resolution rejects the stale resolution and updates the comparison view with the newest confirmed version without losing the user's draft. |
| **FR-23** | Conditional | The system shall allow configuring alternative conflict-handling policies—at minimum, the default conflict-preserving manual resolution policy and an automatic overwrite baseline policy for comparative evaluation—without modifying core expense entry or balance calculation workflows. | `G6`, `UC2` (Alt. `4b`, Ext. `4c`), `SH-01`, `SH-02`, `RS-02`, `RS-03` | Switching configuration between manual resolution and the overwrite baseline changes conflict behavior predictably while keeping expense entry and balance logic unchanged. |
| **FR-24** | Optional | The system may provide an optional automatic merge policy that combines concurrent edits to non-overlapping fields only when the merged expense satisfies all domain invariants (`C1`–`C4`, `C8`), falling back to manual resolution (`FR-19`) whenever fields overlap or invariants would be violated. | `G6`, `Q1`, `Q2`, `RS-02`, `RS-03`, `SH-01`, `SH-02` | Disjoint edits (e.g., description edit + share edit) merge automatically while preserving `C1`; overlapping or invariant-breaking edits fall back to manual resolution. |

---

## 5. Derived Balances, Provisional Status & Change History

| ID | Priority | Functional Requirement | Traceability (Goals / UCs / Constraints / Sources) | Verification Criterion |
|---|---|---|---|---|
| **FR-25** | Essential | The system shall derive every member's `/balance` strictly from recorded expenses, shares, and settlements (`balance = expenses paid − shares owed + settlements paid − settlements received`, `C5`), guaranteeing that all member balances in a group always sum to `0` (`C6`). | `G3`, `G3.1`, `T3.1`, `Q1`, `UC6`, `C5`, `C6`, `SH-04`, `SH-05`, `RS-06` | Property-based and unit tests confirm that after any valid sequence of expenses, edits, and settlements, every member's balance matches `C5` and the group sum equals `0`. |
| **FR-26** | Essential | The system shall display distinct status indicators on expenses and affected derived balances to differentiate **Confirmed** (agreed across the group), **Provisional** (recorded locally, awaiting synchronization), and **Conflicted** (awaiting conflict resolution) states. | `G3`, `T3.2`, `Q1`, `UC1` (Steps 2, 7), `UC2` (Step 7), `UC3` (Step 1), `UC6`, `SH-04`, `SH-05`, `SH-06`, `RS-03` | UI checks verify transitions: offline edit → `Provisional`, clean sync → `Confirmed`, concurrent conflict → `Conflicted`, resolved & synced → `Confirmed`. |
| **FR-27** | Conditional | The system shall record an `ExpenseChange` entry (actor `Membership`, timestamp `changedAt`, and change `summary`) for every expense creation, edit, and conflict resolution, and allow `Group Member`s to view the chronological change history of any expense. | `G5`, `T5.1`, `Q1`, `UC1` (Step 6), `UC3` (Step 6), `UC7`, `SH-04`, `SH-05` | Opening an expense's change history lists all creations, edits, and resolutions in chronological order with actor name, timestamp, and summary. |

---

## 6. Settlements, User Data Control & Evaluation Support

| ID | Priority | Functional Requirement | Traceability (Goals / UCs / Constraints / Sources) | Verification Criterion |
|---|---|---|---|---|
| **FR-28** | Conditional | The system shall compute and display a suggested settlement overview showing who owes whom how much to bring group balances to zero (`T4.1`), and shall allow an active `Group Member` to record an external `Settlement` (`amount > 0` in the group currency, `date`, payer `Membership` ≠ recipient `Membership` within the same group per `C7`, `C8`) that updates derived balances without executing real money transfers. | `G4`, `T4.1`, `T4.2`, `UC8`, `C5`–`C8`, `SH-04`, `SH-05`, `RS-01`, `RS-03` | Applying suggested settlements brings all member balances to `0`; recording a valid settlement updates both balances while self-settlements or non-positive amounts are rejected. |
| **FR-29** | Conditional | The system shall allow a user to view all personal data stored for their profile and memberships (`T7.1`) and to delete their own account—removing personal identifying data (`name`, `email`) while enforcing `C10` for unsettled groups and preserving historical group ledger validity (`T7.2`, `RS-13`). | `G7`, `T7.1`, `T7.2`, `Q4`, `UC10`, `C10`, `SH-04`, `SH-06`, `SH-07`, `RS-13` | Viewing personal data accurately lists stored profile and membership records; deleting an account with zero unsettled balances removes personal identifiers while keeping group balances valid (`C1`, `C6`). |
| **FR-30** | Conditional | To enable comparative evaluation of conflict-handling policies, the system shall record and export anonymized synchronization metrics—specifically time to convergence, volume of synchronized data transferred, duplicate attempts rejected, and conflicts manually resolved—in a machine-readable format (e.g., JSON or CSV). | `SH-02`, `SH-01`, `RS-03`, `RS-12`, `UC2`, `UC3` | Running synthetic evaluation workloads under alternative conflict policies produces complete, parseable metric exports without containing personal data. |

---

## Coverage Summary

- **Goals & Tasks Covered:** `G0`, `G1` (`T1.1`–`T1.2`), `G2`/`G2.1`/`G2.2` (`T2.1`, `T2.3`–`T2.7`), `G3`/`G3.1` (`T3.1`–`T3.2`), `G4` (`T4.1`–`T4.2`), `G5` (`T5.1`), `G6` (`T6.1`), `G7` (`T7.1`–`T7.2`), `O1` (`TO1.1`–`TO1.3`).
- **Use Cases Covered:** `UC1`–`UC12`, including all alternative and exception flows (`UC1-1a`, `UC1-5a`, `UC1-7a`, `UC2-4a`, `UC2-4b`, `UC2-4c`, `UC2-6a`, `UC3-5a`, `UC3-7a`, `UC3-7b`).
- **Domain Constraints Enforced:** All 10 constraints (`C1`–`C10`).
- **Priority Breakdown:** 16 Essential (`FR-05`–`FR-06`, `FR-08`–`FR-12`, `FR-14`–`FR-19`, `FR-21`, `FR-25`–`FR-26`), 13 Conditional (`FR-01`–`FR-04`, `FR-07`, `FR-13`, `FR-20`, `FR-22`–`FR-23`, `FR-27`–`FR-30`), 1 Optional (`FR-24`).
