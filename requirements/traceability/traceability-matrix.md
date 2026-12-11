# Traceability Matrix: SplitSync

This matrix links the **goals**, **use cases**, **functional requirements (FR)** and **non-functional requirements (NFR)** of SplitSync, so that every requirement can be traced back to why it exists and forward to how its quality is constrained. It is generated from the traceability columns of the existing artifacts, not written separately, so it stays consistent with them.

**Based on:** [goal model](../models/goal-model.md) (`G`, `T`, `O`, `Q`), [use case diagram](../models/use-case-diagram.md) and [use case specifications](../use-cases/) (`UC1`–`UC12`), [domain model](../models/domain-model.md) (`C1`–`C10`), [functional requirements](../requirements/functional.md) (`FR-01`–`FR-30`), [non-functional requirements](../requirements/non-functional.md) (`NFR-01`–`NFR-15`), [stakeholders](../stakeholders/stakeholder-table.md) (`SH`, `CF`) and [requirements sources](../sources/requirements-sources.md) (`RS`).

**Scope:** as defined in the PIBA (`RS-03`), real payments, bank links and multi-currency support are out of scope. All requirements describe *what* the system must do and *how well*, not *how* it is built; architecture decisions follow in a later deliverable.

**How to read:** forward traceability (goal → use case → FR → NFR) shows that every goal is realized; backward traceability (requirement → origin) shows that every requirement is justified.

---

## 1. Goals → Use Cases → Functional → Non-Functional Requirements

For each goal of the goal model, the elements that refine it, the use cases that realize it, the FRs that specify it and the NFRs that constrain those FRs.

| Goal | Refining elements | Use cases | Functional requirements | Non-functional requirements |
|---|---|---|---|---|
| **G1** Member is in the group | `T1.1`, `T1.2` | UC9 | FR-03 | NFR-11 |
| **G2** Expenses are recorded | `T2.1`, `G2.1`, `T2.3`, `T2.4`, `T2.5`, `G2.2`, `T2.6`, `T2.7` | UC1, UC2, UC4, UC6 | FR-05, FR-06, FR-11, FR-12, FR-13, FR-14, FR-15, FR-16 | NFR-01, NFR-02, NFR-03, NFR-09, NFR-10, NFR-15 |
| **G3** Balances known to all members | `G3.1`, `T3.1`, `T3.2` | UC1, UC2, UC3, UC4, UC5, UC6 | FR-08, FR-09, FR-10, FR-14, FR-17, FR-25, FR-26 | NFR-04, NFR-05, NFR-07, NFR-09, NFR-10 |
| **G4** Debts are settled | `T4.1`, `T4.2` | UC8 | FR-28 | — |
| **G5** Changes are transparent | `T5.1` | UC1, UC3, UC7 | FR-20, FR-27 | NFR-08, NFR-09 |
| **G6** Members agree on expenses | `T6.1` | UC1, UC2, UC3, UC5 | FR-07, FR-18, FR-19, FR-20, FR-21, FR-22, FR-23, FR-24 | NFR-01, NFR-05, NFR-06, NFR-08, NFR-09, NFR-13 |
| **G7** Own data under control | `T7.1`, `T7.2` | UC10 | FR-29 | NFR-11, NFR-12 |
| **O1** Group is managed (Group Organizer) | `TO1.1`, `TO1.2`, `TO1.3` | UC10, UC11, UC12 | FR-01, FR-02, FR-04 | NFR-11 |

**G0** (*Expenses tracked reliably despite poor connectivity*) is the AND-composition of `G1`–`G6`, so it is realized by all rows `G1`–`G6` together; FRs referencing `G0` directly: FR-11, FR-17.


---

## 2. Quality Goals → Non-Functional Requirements

Each quality goal (soft goal) of the goal model is made measurable by NFRs; the last column shows which FRs those NFRs constrain.

| Quality goal | Non-functional requirements | Constrained functional requirements |
|---|---|---|
| **Q1** Balances are trustworthy | NFR-04, NFR-05, NFR-06, NFR-07, NFR-08, NFR-10 | FR-08, FR-09, FR-13, FR-14, FR-17, FR-18, FR-19, FR-20, FR-21, FR-23, FR-25, FR-26 |
| **Q2** Quick and easy to use | NFR-06, NFR-08, NFR-09, NFR-15 | FR-05, FR-06, FR-10, FR-11, FR-18, FR-19, FR-20, FR-21 |
| **Q3** Usable without internet | NFR-01, NFR-02, NFR-10, NFR-15 | FR-11, FR-12, FR-13, FR-14, FR-21 |
| **Q4** Personal data protected | NFR-11, NFR-12 | FR-02, FR-03, FR-04, FR-29 |
| **Q5** No lost or duplicate expenses | NFR-02, NFR-03 | FR-12, FR-15, FR-16 |

NFRs without a quality-goal origin: NFR-13, NFR-14 (see section 6).

---

## 3. Use Cases → Requirements

| Use case | Functional requirements | Non-functional requirements |
|---|---|---|
| **UC1** Edit Shared Expense | FR-06, FR-07, FR-08, FR-09, FR-10, FR-11, FR-12, FR-26, FR-27 | NFR-01, NFR-02, NFR-04, NFR-07, NFR-09, NFR-15 |
| **UC2** Synchronize Offline Changes | FR-12, FR-13, FR-14, FR-15, FR-16, FR-17, FR-18, FR-19, FR-23, FR-26, FR-30 | NFR-02, NFR-03, NFR-05, NFR-06, NFR-07, NFR-10, NFR-13, NFR-14 |
| **UC3** Resolve Expense Conflict | FR-07, FR-09, FR-10, FR-17, FR-18, FR-19, FR-20, FR-21, FR-22, FR-26, FR-27, FR-30 | NFR-01, NFR-04, NFR-05, NFR-06, NFR-07, NFR-08, NFR-09, NFR-14 |
| **UC4** Add Shared Expense | FR-05, FR-09, FR-11 | NFR-01, NFR-04, NFR-09, NFR-15 |
| **UC5** Validate Expense & Shares | FR-08, FR-09, FR-10, FR-21 | NFR-01, NFR-04, NFR-08, NFR-09 |
| **UC6** View Balances & Provisional Status | FR-11, FR-25, FR-26 | NFR-01, NFR-04, NFR-07, NFR-09, NFR-15 |
| **UC7** View Expense Change History | FR-27 | — |
| **UC8** Record Settlement | FR-28 | — |
| **UC9** Join Group | FR-03 | NFR-11 |
| **UC10** Manage Own Data & Account | FR-04, FR-29 | NFR-11, NFR-12 |
| **UC11** Create Group | FR-01 | — |
| **UC12** Manage Group Members | FR-02, FR-04 | NFR-11 |

---

## 4. Functional Requirements → Origin

| FR | Short name | Priority | Goals / tasks | Quality goals | Use cases | Domain constraints | Stakeholders / sources | Constrained by NFR |
|---|---|---|---|---|---|---|---|---|
| **FR-01** | Create group | Conditional | O1, TO1.1 | — | UC11 | C9 | RS-03, RS-06, SH-05 | — |
| **FR-02** | Invite members | Conditional | O1, TO1.2 | — | UC12 | — | SH-05 | NFR-11 |
| **FR-03** | Join group (account or invite link) | Conditional | G1, T1.1, T1.2 | Q2 | UC9 | — | SH-04, SH-06 | NFR-11 |
| **FR-04** | Remove member / leave group | Conditional | O1, TO1.3 | — | UC10, UC12 | C9, C10 | SH-04, SH-05 | NFR-11 |
| **FR-05** | Add expense with split | Essential | G2, G2.1, T2.1, T2.3, T2.4, T2.5 | — | UC4 | C1, C2, C3, C4, C8 | RS-01, SH-04 | NFR-09 |
| **FR-06** | Edit expense | Essential | G2, G2.1, T2.1, T2.3, T2.4, T2.5 | — | UC1 | — | RS-03, SH-04 | NFR-09 |
| **FR-07** | Block editing of a conflicted expense | Conditional | G6 | — | UC1, UC3 | — | SH-04, SH-05 | — |
| **FR-08** | Positive amounts only | Essential | G3.1 | Q1 | UC1, UC5 | C8 | RS-06, SH-01 | NFR-04 |
| **FR-09** | Enforce expense invariants | Essential | G3.1 | Q1 | UC1, UC3, UC4, UC5 | C1, C2, C3, C4 | RS-03, RS-06, SH-01 | NFR-04 |
| **FR-10** | Reject invalid changes with clear error | Essential | G3.1 | Q1 | UC1, UC3, UC5 | — | SH-04 | NFR-09 |
| **FR-11** | Use the app offline | Essential | G0, G2.2, T2.7 | Q3 | UC1, UC4, UC6 | — | RS-03, SH-04 | NFR-01, NFR-09, NFR-15 |
| **FR-12** | Keep offline changes across restarts | Essential | G2.2, T2.7 | Q3, Q5 | UC1, UC2 | — | RS-09, SH-04, SH-06 | NFR-02 |
| **FR-13** | Start synchronization automatically or manually | Conditional | G2.2, T2.6, T2.7 | Q3 | UC2 | — | RS-03, SH-04 | NFR-10 |
| **FR-14** | Exchange changes in recorded order | Essential | G2.2, G3, T2.6, T2.7 | Q1, Q5 | UC2 | — | SH-01, SH-04 | NFR-10 |
| **FR-15** | No duplicates on retried synchronization | Essential | G2.2 | Q5 | UC2 | — | RS-05, RS-10, SH-01, SH-02 | NFR-03 |
| **FR-16** | Keep unconfirmed changes after interrupted sync | Essential | G2.2 | Q5 | UC2 | — | RS-12, SH-02 | NFR-03 |
| **FR-17** | All devices converge | Essential | G0, G3 | Q1, Q5 | UC2, UC3 | — | RS-03, SH-04, SH-05 | NFR-05 |
| **FR-18** | Detect concurrent edits | Essential | G6 | — | UC2, UC3 | — | SH-01, SH-05 | NFR-06 |
| **FR-19** | Preserve both versions on conflict | Essential | G6, T6.1 | Q1 | UC2, UC3 | — | RS-03, SH-04, SH-05 | NFR-06 |
| **FR-20** | Side-by-side conflict view | Conditional | G5, G6, T5.1, T6.1 | — | UC3 | — | SH-04, SH-05 | NFR-08, NFR-09 |
| **FR-21** | Resolve a conflict | Essential | G6, T6.1 | Q1, Q2 | UC3, UC5 | C1, C2, C3, C4, C8 | SH-04, SH-05 | NFR-01, NFR-08 |
| **FR-22** | Handle a newer change during resolution | Conditional | G6 | Q1 | UC3 | — | SH-04, SH-05 | — |
| **FR-23** | Configurable conflict-handling policies | Conditional | G6 | — | UC2 | — | RS-02, RS-03, SH-01, SH-02 | NFR-05, NFR-13 |
| **FR-24** | Optional automatic merge | Optional | G6 | Q1, Q2 | — | C1, C2, C3, C4, C8 | RS-02, RS-03, SH-01, SH-02 | NFR-13 |
| **FR-25** | Derive balances from records | Essential | G3, G3.1, T3.1 | Q1 | UC6 | C5, C6 | RS-06, SH-04, SH-05 | NFR-04 |
| **FR-26** | Confirmed / provisional / conflicted indicators | Essential | G3, T3.2 | Q1 | UC1, UC2, UC3, UC6 | — | RS-03, SH-04, SH-05, SH-06 | NFR-07 |
| **FR-27** | Expense change history | Conditional | G5, T5.1 | Q1 | UC1, UC3, UC7 | — | SH-04, SH-05 | — |
| **FR-28** | Settlement overview and recording | Conditional | G4, T4.1, T4.2 | — | UC8 | C5, C6, C7, C8 | RS-01, RS-03, SH-04, SH-05 | — |
| **FR-29** | View and delete own data | Conditional | G7, T7.1, T7.2 | Q4 | UC10 | C10 | RS-13, SH-04, SH-06, SH-07 | NFR-12 |
| **FR-30** | Evaluation metrics export | Conditional | — | — | UC2, UC3 | — | RS-03, RS-12, SH-01, SH-02 | NFR-14 |

---

## 5. Non-Functional Requirements → Origin

| NFR | Short name | Priority | ISO/IEC 25010 | Quality goals | Constrains FR | Goals / tasks | Use cases | Stakeholders / sources |
|---|---|---|---|---|---|---|---|---|
| **NFR-01** | Full offline operation | Essential | Reliability → Availability | Q3 | FR-11, FR-21 | G2.2, T2.7 | UC1, UC3, UC4, UC6 | CF-01, RS-09, SH-04, SH-06 |
| **NFR-02** | No saved change lost on crash | Essential | Reliability → Recoverability | Q3, Q5 | FR-12 | — | UC1, UC2 | RS-05, RS-09, SH-04 |
| **NFR-03** | Exactly-once synchronization under faults | Essential | Reliability → Fault tolerance | Q5 | FR-15, FR-16 | — | UC2 | RS-05, RS-10, RS-12, SH-02, SH-04 |
| **NFR-04** | Identical validation on device and group | Essential | Functional suitability → Functional correctness | Q1 | FR-08, FR-09, FR-25 | G3.1 | UC1, UC3 | RS-02, RS-06, SH-01, SH-04, SH-05 |
| **NFR-05** | Convergence under faults | Essential | Functional suitability → Functional correctness | Q1 | FR-17, FR-23 | G3, G6 | UC2, UC3 | RS-05, SH-02, SH-05 |
| **NFR-06** | Accurate conflict detection | Essential | Functional suitability → Functional correctness | Q1, Q2 | FR-18, FR-19 | G6, T6.1 | UC2 | CF-02, RS-01, RS-02, SH-04, SH-05 |
| **NFR-07** | Understandable status indicators | Essential | Interaction capability → Self-descriptiveness, Inclusivity | Q1 | FR-26 | G3, T3.2 | UC1, UC6 | CF-01, CF-03, RS-03, SH-04, SH-06 |
| **NFR-08** | Conflict resolution without help | Conditional | Interaction capability → Operability, Learnability | Q1, Q2 | FR-20, FR-21 | G6, T6.1 | UC3 | CF-02, SH-04, SH-05 |
| **NFR-09** | Fast local response | Conditional | Performance efficiency → Time behaviour | Q2 | FR-05, FR-06, FR-10, FR-11, FR-20 | — | UC1, UC3 | RS-03, SH-04 |
| **NFR-10** | Timely synchronization on slow networks | Conditional | Performance efficiency → Time behaviour, Capacity | Q1, Q3 | FR-13, FR-14 | T2.6, T2.7 | UC2 | CF-01, RS-12, SH-04, SH-05 |
| **NFR-11** | Access control and encrypted transfer | Conditional | Security → Confidentiality, Integrity, Authenticity | Q4 | FR-02, FR-03, FR-04 | G7 | UC9, UC12 | RS-09, RS-13, SH-07, SH-08 |
| **NFR-12** | Data minimization and timely deletion | Conditional | Security → Confidentiality (GDPR) | Q4 | FR-29 | G7, T7.1, T7.2 | UC10 | CF-06, RS-13, SH-07 |
| **NFR-13** | Add a conflict policy without core changes | Conditional | Maintainability → Modifiability, Modularity | — | FR-23, FR-24 | G6 | UC2 | CF-04, RS-03, SH-01, SH-02 |
| **NFR-14** | Reproducible evaluation runs | Conditional | Maintainability → Testability | — | FR-30 | — | — | CF-04, RS-03, RS-12, SH-02, SH-08 |
| **NFR-15** | Cross-browser and installable | Conditional | Flexibility → Adaptability, Installability | Q2, Q3 | FR-11 | — | — | RS-09, SH-04, SH-06 |

---

## 6. Coverage Check

| Check | Result |
|---|---|
| Every goal-model element (`G1`–`G7`, `O1` and their refinements) is specified by at least one FR | Yes |
| Every use case `UC1`–`UC12` is specified by at least one FR | Yes |
| Every quality goal `Q1`–`Q5` is made measurable by at least one NFR | Yes |
| Every NFR constrains at least one FR | Yes |
| FRs without a goal-model origin | FR-30 |
| FRs without a use case | FR-24 |
| NFRs without a quality-goal origin | NFR-13, NFR-14 |

**Assessment of the gaps:**

- FR-30, `NFR-13` and `NFR-14` support the **planned evaluation of conflict-handling policies** (PIBA, `RS-03`; Evaluation & QA Engineer, `SH-02`; `CF-04`). They are derived from stakeholder concerns, not from the goals of the end-user actors in the goal model, which is why they have no goal origin. This is intentional: they are kept as *Conditional* and serve the course evaluation, not the users.
- FR-24 has no use case because it is an *Optional* extension of the conflict handling covered by `UC2`/`UC3`.
- `G4` (debts are settled) has no NFR: settlements are recorded but not money transfers, so no specific quality target was set for `FR-28`.
- The use case diagram has a secondary actor *Connectivity / Sync Timer*. It is a non-human trigger for `UC2`, not a stakeholder, so it has no `SH` entry.

---

## 7. Revisions and Resolved Inconsistencies

| # | Artifact(s) | Inconsistency or issue | Resolution |
|---|---|---|---|
| R1 | Use cases, FRs | The PIBA feedback warned that design decisions (outbox, idempotent operation IDs, shared domain core, last-write-wins vs. manual resolution, local-first replicas) had been made before the requirements and scenarios existed. | Requirements were rewritten to state needs instead of mechanisms. The first FR draft (35 FRs naming e.g. outbox, opId, IndexedDB, PostgreSQL) was reduced to 30 user-level FRs; the use case specifications were cleaned in the same way. Mechanisms are deferred to the architecture decisions (ADRs). |
| R2 | Goal model, domain model (drafting, before pull request #2) | Drafts included a currency-selection task and per-currency balances (multi-currency is out of scope in the PIBA), used their own stakeholder and source numbering, and had an iStar dependency starting from a refined goal. | Currency handling reduced to one currency per group (`C8`); IDs aligned with the team's `SH-01`–`SH-08` and `RS-01`–`RS-14`; dependency moved to the leaf task `T1.2`, so the model passes PiStar validation. |
| R3 | Goal model (drafting, before pull request #2) | The main goal did not reflect the PIBA problem, and the PIBA benefit *no duplicate bookings* and the *provisional* marking were missing. | `G0` reworded to the PIBA problem; quality goal `Q5` and task `T3.2` added. |
| R4 | Use cases | The use cases named the role *Group Admin*, while the stakeholder table and the models used *Group Organizer*. | Unified to *Group Organizer* everywhere. |
| R5 | Goal model | The first committed diagram was hard to read (36 elements, 20 contribution links, IDs in every label). | Labels shortened and only the 12 contributions that show real trade-offs kept; IDs remain in the text for traceability. |
| R6 | Use case model | The use case diagram required by Task 6 was missing. | Added (`use-case-diagram.md` with PDF and TikZ source). |
| R7 | Stakeholders | Initial stakeholder list included *App Store / Play Store* (inconsistent with PWA scope) and *System Infrastructure* (a component rather than a human/organizational stakeholder). | Removed *App Store / Play Store* (moved to out-of-scope) and renamed to *Infrastructure Providers* (`SH-08`). |
| R8 | FRs | First FR draft classified too many secondary/CRUD items as *Essential* for a 2-week prototype. | Re-ranked priorities to 16 *Essential* (core offline, validation, sync, conflict, and balance logic), 13 *Conditional*, and 1 *Optional* (`FR-24`). |
| R9 | FRs, NFRs, Use cases, Traceability | Minor cross-artifact drifts remained: `FR-05`/`FR-06`/`UC1`/`UC4` used ranges including the removed task `T2.2`, `NFR-12` listed unrelated `FR-30`, `FR-21` omitted stakeholder IDs, and Section 6 listed all NFRs as lacking a quality-goal origin. | Updated ranges to `T2.1`, `T2.3`–`T2.5` (and `T2.3`–`T2.7`), removed `FR-30` from `NFR-12`, added `SH-04, SH-05` to `FR-21`, and corrected Section 6 to `NFR-13, NFR-14`. |

### Remaining minor inconsistencies

- The stakeholder table and the requirements sources still name some technologies (e.g. Toxiproxy in `CF-04`, `RS-09`–`RS-12`). They describe evaluation tooling and context rather than system design, but they could be phrased more neutrally in a later revision.
