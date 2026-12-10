# Functional Requirements — SplitSync

This specification defines the functional requirements for **SplitSync: Offline-First Expense Splitting**, structured according to **IEEE Std. 830-1998** (Section 3.2, organized by functional feature).

**Derived from:** Stakeholder Analysis (`SH-01`–`SH-08`), Requirements Sources (`RS-01`–`RS-14`), Domain Model (`C1`–`C10`), Goal Model (`G0`–`G7`, `O1`, `T1.1`–`T7.2`, `TO1.1`–`TO1.3`, `Q1`–`Q5`), and Use Case Model (`UC1`–`UC12`, including detailed flows in `use-case-specification-1.md`, `use-case-specification-2.md`, and `use-case-specification-3.md`).

---

## Specification Conventions (IEEE Std. 830-1998)

- **Unique Identifiers:** Every requirement is uniquely numbered `FR-01` through `FR-35`.
- **Mandatory Wording:** All requirements use the imperative form *"The system shall..."* with terminology strictly matching the [Domain Model Glossary](../models/domain-model.md).
- **Priority Ranking (IEEE 830):**
  - **Essential:** Minimum core logic required for the 2-week architectural prototype (offline expense add/edit, shared domain invariants, atomic outbox persistence, idempotent sync, conflict detection & manual resolution, derived zero-sum balances, and provisional/conflicted state badges).
  - **Conditional:** Secondary workflows, group-management CRUD, edge-case hardening, privacy controls, and evaluation baselines (e.g., seeded groups replaced by full group onboarding, periodic sync timers, change history UI, settlements, LWW baseline, and metrics export) implemented after the core prototype.
  - **Optional:** Stretch capability explicitly marked optional in the PIBA (rule-based auto-merging).
- **Verifiability:** Every requirement specifies an objective verification criterion testable via unit/integration tests, Toxiproxy fault injection, or UI acceptance checks.
- **Explicit Out-of-Scope Boundaries (`RS-03`):** Real payment execution, bank links, and multi-currency conversion are intentionally excluded.

---

## 1. Group & Membership Management

| ID | Priority | Functional Requirement | Traceability (Goals / UCs / Constraints / Sources) | Verification Criterion |
|---|---|---|---|---|
| **FR-01** | Conditional | The system shall allow a user to create a new `Group` with a non-empty `name` and a single ISO 4217 `currency` code (e.g., `EUR`), automatically creating an active `Membership` for the creator with role `ORGANIZER`. | `O1`, `TO1.1`, `UC11`, `C9`, `SH-05`, `RS-03`, `RS-06` | Creating a group with valid name and currency persists the group and exactly one active `ORGANIZER` membership; empty name or invalid currency code is rejected. |
| **FR-02** | Conditional | The system shall allow a `Group Organizer` to generate an invitation (invite link or code) for an existing group so other users can join. | `O1`, `TO1.2`, `UC12`, `SH-05` | An organizer can generate an active invitation token bound to the group; non-organizers cannot generate or revoke group invitations. |
| **FR-03** | Conditional | The system shall allow a user to join a group either (a) with a registered account (`name` and optional `email`) or (b) via a valid group invite link by supplying only a display `name` without creating an email-based account, creating an active `Membership` with role `MEMBER`. | `G1`, `T1.1`, `T1.2`, `Q2`, `UC9`, `SH-04`, `SH-06` | Both registration-based join and invite-link join without email create an active `MEMBER` membership; invalid or expired invite links are rejected. |
| **FR-04** | Conditional | The system shall allow a `Group Organizer` to remove a member, and a `Group Member` to leave a group, only if (a) the member's derived `/balance` in the group is `0` (`C10`) and (b) at least one active `ORGANIZER` remains in the group (`C9`). Upon removal or leaving, the system shall set `leftAt` on the `Membership` without deleting past expenses, shares, settlements, or `ExpenseChange` records. | `O1`, `TO1.3`, `UC10`, `UC12`, `C9`, `C10`, `SH-04`, `SH-05` | Attempting to remove/leave with non-zero balance or as the last active organizer is rejected with an explanatory message; valid leaving sets `leftAt` while historical expenses and balances remain intact. |

---

## 2. Expense Recording, Editing & Shared Domain Validation

| ID | Priority | Functional Requirement | Traceability (Goals / UCs / Constraints / Sources) | Verification Criterion |
|---|---|---|---|---|
| **FR-05** | Essential | The system shall allow an active `Group Member` to add a new `Expense` to a group with a non-empty `description`, a positive `amount` in the group's single `currency`, a `date`, a payer `Membership`, a `splitMethod` (`EQUAL`, `PERCENTAGE`, or `EXACT_AMOUNTS`), and one or more member `Share`s. | `G2`, `G2.1`, `T2.1`–`T2.5`, `UC4`, `C1`–`C4`, `C8`, `SH-04`, `RS-01` | Submitting valid expense inputs for each of the three split methods creates the expense and its corresponding `Share` records in local storage. |
| **FR-06** | Essential | The system shall allow an active `Group Member` to select an existing expense from the group ledger and modify its `description`, `amount`, `date`, payer `Membership`, `splitMethod`, or `Share`s. | `G2`, `G2.1`, `T2.1`–`T2.5`, `UC1` (Steps 1–4), `SH-04`, `RS-03` | Opening a confirmed or provisional expense displays its current fields and sync badge, and submitting valid modifications updates the local expense record. |
| **FR-07** | Conditional | The system shall prevent direct editing of any expense that currently has an unresolved conflict flag and prompt the user to open the conflict resolution workflow (`UC3`). | `G6`, `UC1` (Ext. `1a`), `UC3`, `SH-04`, `SH-05` | Attempting to edit a conflict-flagged expense disables/blocks the edit submission and navigates or prompts the user to open `UC3`. |
| **FR-08** | Essential | The system shall represent, compute, and validate all monetary values (expense amounts, shares, settlements, and balances) using exact integer minor units (e.g., Euro cents) and require every expense, share, and settlement amount to be strictly greater than zero. | `G3.1`, `Q1`, `UC1` (`Q1.3`), `UC5`, `C8`, `RS-06`, `SH-01` | Automated unit tests confirm 0 floating-point drift across cent arithmetic and verify that `0` or negative amounts are rejected on both client and server. |
| **FR-09** | Essential | The system shall execute identical validation rules in a shared domain core on both client and server to enforce that: (a) the sum of all `Share` amounts equals the `Expense` amount exactly (`C1`); (b) under `EQUAL` split, any indivisible minor-unit remainder is deterministically allocated across shares so `C1` holds (`C2`); (c) under `PERCENTAGE` split, every share has a percentage summing to exactly `100`, while `percentage` is unset for other methods (`C3`); and (d) the payer and every share debtor belong to the expense's group (`C4`). | `G3.1`, `Q1`, `UC1` (Step 5), `UC3` (Step 5), `UC4`, `UC5`, `C1`–`C4`, `SH-01`, `RS-03`, `RS-06` | Shared domain core test suite runs identically in browser/Node.js test environments and verifies `C1`–`C4` (including €10.00 split 3 ways = €3.34 + €3.33 + €3.33). |
| **FR-10** | Essential | The system shall reject any expense creation, edit, or conflict resolution that violates `FR-08` or `FR-09`, display an inline error stating the exact mismatch (e.g., share sum vs. total difference), and leave local storage and the outbox completely unchanged. | `G3.1`, `Q1`, `UC1` (Ext. `5a`), `UC3` (Ext. `5a`), `UC5`, `SH-04` | Submitting an €80.00 expense with shares €40.00 + €20.00 displays an inline €20.00 mismatch error and writes 0 records to IndexedDB or the outbox. |

---

## 3. Local-First Persistence & Transactional Outbox

| ID | Priority | Functional Requirement | Traceability (Goals / UCs / Constraints / Sources) | Verification Criterion |
|---|---|---|---|---|
| **FR-11** | Essential | The system shall allow Group Members to view cached group ledgers/balances and create or edit expenses when the device has no network connectivity. | `G0`, `G2.2`, `T2.7`, `Q3`, `UC1` (Alt. `7a`), `UC4`, `UC6`, `SH-04`, `RS-03` | With network disconnected (offline mode), viewing balances and creating/editing expenses succeed locally without network errors. |
| **FR-12** | Essential | When a valid local expense creation, edit, or conflict resolution is submitted, the client shall persist the updated expense state, an `ExpenseChange` summary, and an outbox operation containing a unique client-generated `opId`, `expenseId`, `baseVersion`, and mutation payload inside a single atomic local transaction (IndexedDB). | `G2.2`, `Q5`, `UC1` (Step 6, `Q1.2`), `UC3` (Step 6), `RS-05`, `RS-09`, `SH-01` | Inspecting IndexedDB after local mutations and simulated mid-write aborts confirms 0 expense writes exist without a matching outbox entry (and vice versa). |
| **FR-13** | Essential | The client shall retain its local replica, derived balances, conflict records, and all unacknowledged outbox operations persistently across application reloads, browser restarts, and extended offline periods. | `G2.2`, `T2.7`, `Q3`, `Q5`, `UC1` (Alt. `7a`), `UC2` (`Q2.2`), `SH-04`, `SH-06`, `RS-09` | Creating/editing expenses offline, closing and reopening the browser/PWA, and verifying IndexedDB confirms 100% of pending edits and outbox entries survive intact. |

---

## 4. Offline Synchronization, Idempotency & Change Log

| ID | Priority | Functional Requirement | Traceability (Goals / UCs / Constraints / Sources) | Verification Criterion |
|---|---|---|---|---|
| **FR-14** | Conditional | The client shall initiate synchronization (`UC2`) automatically when network connectivity is restored or on a configurable periodic sync timer, and shall also provide a manual sync trigger for the Group Member. | `G2.2`, `T2.6`, `T2.7`, `Q3`, `UC2` (Step 1), `SH-04`, `RS-03` | Reconnecting an offline client triggers automatic sync without user clicks; clicking the manual sync control triggers an immediate sync cycle. |
| **FR-15** | Essential | During synchronization, the client shall read pending operations from its local outbox in FIFO order per entity and transmit them together with its last synchronized change-log cursor to the Sync Server API. | `G2.2`, `UC2` (Steps 2–3), `RS-05`, `RS-10`, `SH-01` | Network/API logs confirm that multiple offline edits to the same expense are transmitted in strict FIFO order alongside the client's current cursor. |
| **FR-16** | Essential | The Sync Server shall check each incoming operation's `opId` against its log of already-processed operation IDs; if an `opId` was previously processed, the server shall skip re-applying the mutation and return the original acknowledgment so duplicate deliveries never create duplicate bookings. | `G2.2`, `Q5`, `UC2` (Step 4, Alt. `4a`, `Q2.1`), `RS-05`, `RS-10`, `RS-11`, `SH-01`, `SH-02` | Sending the same operation batch multiple times (and simulating lost ACKs via Toxiproxy) results in 0 duplicate expenses or double-applied edits on server and clients. |
| **FR-17** | Essential | For each new (unseen `opId`) operation whose `baseVersion` matches the current head version of `expenseId`, the Sync Server shall validate the resulting expense using the shared domain core (`FR-08`, `FR-09`), increment the entity version, append the change to the authoritative change log, and record `opId` as processed within a single atomic PostgreSQL transaction. | `G2.2`, `G3.1`, `Q1`, `Q5`, `UC2` (Steps 4–5), `RS-11`, `SH-01` | Integration and crash-recovery tests confirm that a committed operation atomically updates entity state, version, change log, and processed `opId` table; invalid server payloads are rejected with no partial commit. |
| **FR-18** | Essential | The Sync Server shall return acknowledgments for all committed or deduplicated `opId`s together with all remote change-log entries after the client's cursor; the client shall delete acknowledged outbox operations, apply remote changes, advance its cursor, recalculate balances, and transition affected expenses from *provisional* to *confirmed* in one atomic local transaction. | `G2.2`, `G3`, `Q1`, `Q5`, `UC2` (Steps 6–7, `Q2.3`), `RS-05`, `RS-09` | After a successful sync cycle between two clients, outbox contains 0 acknowledged ops, provisional badges switch to confirmed, and both clients hold identical head versions. |
| **FR-19** | Essential | If a network failure or timeout interrupts synchronization before the client receives and persists the server response, the client shall retain all unacknowledged operations in the local outbox with *provisional* status and retry them idempotently in a subsequent sync cycle. | `G2.2`, `Q5`, `UC2` (Ext. `6a`, `Q2.2`), `RS-12`, `SH-02` | Injecting dropped acknowledgments and mid-sync resets via Toxiproxy confirms unacknowledged operations remain queued and converge without duplicates once connectivity recovers. |

---

## 5. Conflict Detection, Pluggable Policies & Manual Resolution

| ID | Priority | Functional Requirement | Traceability (Goals / UCs / Constraints / Sources) | Verification Criterion |
|---|---|---|---|---|
| **FR-20** | Essential | The Sync Server shall detect a version conflict whenever an incoming operation (with an unseen `opId`) references a `baseVersion` older than the current authoritative head version of `expenseId`. | `G6`, `UC2` (Step 4, Alt. `4b`, Ext. `4c`), `RS-05`, `SH-01` | Submitting two concurrent edits derived from the same `baseVersion` triggers conflict detection on the second arriving operation in 100% of test runs. |
| **FR-21** | Conditional | The Sync Server shall delegate conflict handling through a pluggable conflict-resolution policy interface configurable via server configuration to select at least (a) **Manual Resolution** (default) or (b) **Last-Write-Wins (LWW)** baseline without modifying core sync transport or client storage logic. | `G6`, `UC2` (Alt. `4b`, Ext. `4c`), `RS-02`, `RS-03`, `SH-01`, `SH-02` | Switching configuration between Manual Resolution and LWW changes server conflict behavior without code modifications to the Sync API or client outbox. |
| **FR-22** | Essential | When configured to **Manual Resolution**, the Sync Server shall reject automatic overwriting of a stale `baseVersion`, preserve both the current authoritative server head version and the incoming conflicting operation in a conflict record, and return the conflict details so the client flags the expense as *conflicted*. | `G6`, `T6.1`, `Q1`, `UC2` (Ext. `4c`), `UC3` (Precondition 2), `SH-04`, `SH-05`, `RS-03` | Under Manual Resolution, Alice's €80.00 commit followed by Bob's stale €40/€20 edit produces a conflict record containing both versions without silently dropping either edit. |
| **FR-23** | Conditional | When configured to **Last-Write-Wins (LWW)** (evaluation baseline), the Sync Server shall deterministically apply the valid version with the latest timestamp (with deterministic tie-breaking), record the overwritten state in the change log, and acknowledge the operation. | `UC2` (Alt. `4b`), `SH-02`, `RS-03` | Under LWW, concurrent valid edits converge automatically to the latest timestamped valid expense while retaining an audit entry of the overwritten edit. |
| **FR-24** | Conditional | The client shall provide a side-by-side conflict resolution view for any *conflicted* expense displaying the authoritative server head version alongside the local conflicting edit, highlighting differing fields (`description`, `amount`, `date`, payer, `splitMethod`, `Share`s) and edit attribution. | `G6`, `G5`, `T6.1`, `T5.1`, `UC3` (Steps 1–2, `Q3.1`), `SH-04`, `SH-05` | Opening a flagged conflict displays both versions side by side with differing fields visually highlighted, even while offline. |
| **FR-25** | Essential | Within the conflict resolution view, the system shall allow a Group Member to resolve the conflict by (a) accepting the server version, (b) accepting the local version, or (c) entering a custom combined expense and share breakdown; upon submission, the system shall validate invariants (`FR-08`, `FR-09`), clear the local conflict marker, record an `ExpenseChange`, and enqueue an outbox operation referencing the latest server head `baseVersion` (staying *provisional* if submitted offline). | `G6`, `T6.1`, `Q1`, `Q2`, `UC3` (Steps 3–7, Alt. `7a`, `Q3.3`, `Q3.4`), `UC5`, `C1`–`C4`, `C8` | All three resolution paths (accept server, accept local, custom valid split) pass validation, clear the conflict flag, sync cleanly, and converge all connected clients; offline submission persists as provisional and syncs on reconnect. |
| **FR-26** | Conditional | If another group member commits a newer head version while a user is reviewing or submitting a conflict resolution, the Sync Server shall reject the stale resolution `baseVersion` and the client shall refresh the conflict comparison view with the newest server head version. | `G6`, `Q1`, `UC3` (Ext. `7b`), `SH-04`, `SH-05` | Simulating a concurrent commit during conflict resolution returns a stale-version response and refreshes the UI comparison with the updated server head version without losing the user's draft. |
| **FR-27** | Optional | The Sync Server may support a pluggable rule-based **Auto-Merge** policy that automatically combines concurrent edits affecting disjoint fields only if the merged result satisfies all domain invariants (`C1`–`C4`, `C8`), falling back to **Manual Resolution** (`FR-22`) whenever fields overlap or invariants would be violated. | `G6`, `Q1`, `Q2`, `RS-02`, `RS-03`, `SH-01`, `SH-02` | Disjoint edits (e.g., description change + amount/shares change) auto-merge cleanly while preserving `C1`; overlapping or invariant-breaking edits (e.g., €60→€80 vs. €40/€20 split) fall back to Manual Resolution. |

---

## 6. Derived Balances, Provisional Status & Change History

| ID | Priority | Functional Requirement | Traceability (Goals / UCs / Constraints / Sources) | Verification Criterion |
|---|---|---|---|---|
| **FR-28** | Essential | The system shall compute every group member's net `/balance` dynamically from recorded expenses, shares, and settlements using the formula `balance = expenses paid − shares owed + settlements paid − settlements received` (`C5`), guaranteeing that all member balances in a group sum to exactly `0` (`C6`). | `G3`, `G3.1`, `T3.1`, `Q1`, `UC6`, `C5`, `C6`, `SH-04`, `SH-05`, `RS-06` | Property-based and unit tests verify that after any sequence of valid expenses, edits, and settlements, every member's balance matches `C5` and the group sum is `0` cents. |
| **FR-29** | Essential | The client UI shall display distinct, explicit status indicators on expenses and affected derived balances to differentiate **Confirmed** (server-acknowledged), **Provisional** (pending local outbox operation), and **Conflicted** (awaiting manual conflict resolution) states. | `G3`, `T3.2`, `Q1`, `UC1` (Steps 2, 7), `UC2` (Step 7), `UC3` (Step 1), `UC6`, `SH-04`, `SH-05`, `SH-06`, `RS-03` | UI acceptance tests verify badges transition accurately: offline edit → `Provisional`, clean sync → `Confirmed`, version mismatch → `Conflicted`, resolved & synced → `Confirmed`. |
| **FR-30** | Conditional | The system shall record an `ExpenseChange` entry (actor `Membership`, timestamp `changedAt`, and change `summary`) for every expense creation, edit, and conflict resolution, and allow Group Members to inspect the chronological change history of any expense. | `G5`, `T5.1`, `Q1`, `UC1` (Step 6), `UC3` (Step 6), `UC7`, `SH-04`, `SH-05` | Opening an expense's history lists all prior creations, edits, and resolutions in chronological order with actor display name, timestamp, and summary. |

---

## 7. Settlements & Debt Overview

| ID | Priority | Functional Requirement | Traceability (Goals / UCs / Constraints / Sources) | Verification Criterion |
|---|---|---|---|---|
| **FR-31** | Conditional | The system shall calculate and display a simplified settlement overview showing which members owe money to whom and in what exact amounts to settle all group balances to zero. | `G4`, `T4.1`, `UC8`, `C5`, `C6`, `SH-04`, `SH-05`, `RS-01` | Applying all suggested settlement amounts reduces every member's balance in the group to `0` cents. |
| **FR-32** | Conditional | The system shall allow an active `Group Member` to record an external `Settlement` specifying a positive `amount` in the group's currency (`C8`), a `date`, a paying `Membership`, and a different receiving `Membership` within the same group (`C7`), updating derived balances (`FR-28`) without initiating real financial transfers. | `G4`, `T4.2`, `UC8`, `C5`–`C8`, `SH-04`, `SH-05`, `RS-03` | Recording a valid settlement updates both members' balances accordingly while keeping group sum at `0`; self-settlements (`payer == recipient`) or non-positive amounts are rejected. |

---

## 8. User Data Control & Privacy

| ID | Priority | Functional Requirement | Traceability (Goals / UCs / Constraints / Sources) | Verification Criterion |
|---|---|---|---|---|
| **FR-33** | Conditional | The system shall allow a user to view all personal data stored for their user profile and group memberships (display `name`, optional `email`, active/past groups, and authored records). | `G7`, `T7.1`, `Q4`, `UC10`, `SH-04`, `SH-06`, `SH-07`, `RS-13` | Navigating to the user's data view displays their stored profile fields and associated group memberships accurately. |
| **FR-34** | Conditional | The system shall allow a user to delete their own account, removing personal identifying fields (`name`, `email`) and clearing local device credentials while preserving historical ledger consistency (enforcing `C10` for unsettled active groups and anonymizing historical expense/change attribution). | `G7`, `T7.2`, `Q4`, `UC10`, `C10`, `SH-04`, `SH-07`, `RS-13` | Deleting an account with zero unsettled balances removes personal data from user records while leaving group expense totals and balances intact and valid (`C1`, `C6`). |

---

## 9. Evaluation & Policy Instrumentation Support

| ID | Priority | Functional Requirement | Traceability (Goals / UCs / Constraints / Sources) | Verification Criterion |
|---|---|---|---|---|
| **FR-35** | Conditional | The system shall collect structured synchronization metrics during evaluation runs—specifically convergence timestamps, sync payload sizes (bytes transferred), deduplicated retry counts, and conflict/manual-resolution counts—and export them in a machine-readable format (e.g., JSON/CSV) for comparative policy evaluation. | `SH-02`, `SH-01`, `RS-03`, `RS-12`, `UC2`, `UC3` | Running a synthetic Toxiproxy evaluation scenario under both Manual Resolution and LWW produces complete, parseable metric logs for convergence time, traffic, duplicates, and manual steps. |

---

## Coverage Summary

- **Goals & Tasks Covered:** `G0`, `G1` (`T1.1`–`T1.2`), `G2`/`G2.1`/`G2.2` (`T2.1`–`T2.7`), `G3`/`G3.1` (`T3.1`–`T3.2`), `G4` (`T4.1`–`T4.2`), `G5` (`T5.1`), `G6` (`T6.1`), `G7` (`T7.1`–`T7.2`), `O1` (`TO1.1`–`TO1.3`).
- **Use Cases Covered:** `UC1`–`UC12`, including all alternative and exception flows (`UC1-1a`, `UC1-5a`, `UC1-7a`, `UC2-4a`, `UC2-4b`, `UC2-4c`, `UC2-6a`, `UC3-5a`, `UC3-7a`, `UC3-7b`).
- **Domain Constraints Enforced:** All 10 constraints (`C1`–`C10`).
- **Priority Breakdown:** 18 Essential (`FR-05`–`FR-06`, `FR-08`–`FR-13`, `FR-15`–`FR-20`, `FR-22`, `FR-25`, `FR-28`–`FR-29`), 16 Conditional (`FR-01`–`FR-04`, `FR-07`, `FR-14`, `FR-21`, `FR-23`–`FR-24`, `FR-26`, `FR-30`–`FR-35`), 1 Optional (`FR-27`).
