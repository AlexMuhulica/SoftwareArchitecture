# Verification and Validation Report: SplitSync

This report documents Task 9 of Exercise Sheet 2. **Verification** checks whether the artifacts are complete, consistent, correct and verifiable ("are we writing the requirements right?"). **Validation** checks whether they reflect what the stakeholders actually need ("are we writing the right requirements?"). Section 5 separates what has been validated from what is still an assumption.

**Artifacts checked:** [stakeholder table](../stakeholders/stakeholder-table.md) (`SH-01`–`SH-08`, `CF-01`–`CF-06`), [requirements sources](../sources/requirements-sources.md) (`RS-01`–`RS-14`), [domain model](../models/domain-model.md) (`C1`–`C10`), [goal model](../models/goal-model.md) (36 elements incl. `Q1`–`Q5`), [use case diagram](../models/use-case-diagram.md) (`UC1`–`UC12`) and [specifications](../use-cases/) (`UC1`–`UC3`), [functional requirements](../requirements/functional.md) (`FR-01`–`FR-30`), [non-functional requirements](../requirements/non-functional.md) (`NFR-01`–`NFR-15`), [traceability matrix](../traceability/traceability-matrix.md).

## 1. Consulted Sources

| Source | Used for |
|---|---|
| PIBA *SplitSync* and the tutor feedback on it (`RS-03`) | Scope, problem, benefits; the main validation input from `SH-03` |
| Exercise Sheets 1 and 2 (`RS-04`) | Required deliverables, notations and AI rules |
| Lecture material on requirements engineering, iStar 2.0 and UML | Notation rules for goal, domain and use case models |
| IEEE Std 830-1998 (`RS-08`) | Structure, wording and priority ranking of requirements |
| ISO/IEC 25010:2023 (`RS-07`) | Quality characteristics of the NFRs |
| WebKit documentation on storage in Safari | Browser assumptions in the NFRs (Section 4) |
| Pull request reviews in the team repository | Cross-checks by a second team member |

## 2. Verification Checks Performed

| # | Criterion | Check | Method | Result |
|---|---|---|---|---|
| V1 | Consistency | Every ID referenced anywhere (`SH`, `CF`, `RS`, `C`, `G`/`T`/`Q`, `UC`, `FR`, `NFR`) is defined in its source artifact | Script over all Markdown files | 0 undefined IDs across all specification files (dangling `T2.2` ranges resolved in R-f) |
| V2 | Completeness | Every goal, task, quality goal and use case is covered by at least one requirement, and every requirement traces back to at least one goal, use case or stakeholder | Traceability matrix, Section 6 | Complete. `FR-24` (optional), `FR-30`, `NFR-13`, `NFR-14` trace to the evaluation plan (`SH-02`) rather than a use case; this is intended |
| V3 | Consistency | Terms in requirements match the domain model glossary (`Group`, `Membership`, `Expense`, `Share`, `Settlement`, `/balance`, *provisional*) | Manual review against the glossary | Consistent. Role renamed to *Group Organizer* everywhere (PR #1) |
| V4 | Correctness | Domain rules in requirements match the domain model constraints | Manual comparison of `FR-08`–`FR-10`, `FR-25` with `C1`–`C10` | Consistent; worked example in `FR-09` (€10.00 / 3 = €3.34 + €3.33 + €3.33) satisfies `C1`/`C2` |
| V5 | Correctness | Requirements stay within the PIBA scope (no real payments, bank links or multi-currency) | Keyword search (*payment*, *bank*, *currency*, *conversion*) and review of every hit | All hits are exclusions or the external `Settlement`. Multi-currency was removed from the domain and goal model drafts (traceability R2) |
| V6 | Correctness | Requirements state needs, not design decisions (tutor feedback) | Search for design terms (*outbox*, *operation ID*, *LWW*, *IndexedDB*, *PostgreSQL*, *CRDT*, *React* …) | FRs and use cases: clean (the only hit is the statement in `functional.md` that such mechanisms are deferred to design). Stakeholder table and sources still contain them (I1) |
| V7 | Verifiability | Every FR has a verification criterion, every NFR a measurable criterion, operating context and verification method | Script and manual review | 30/30 FRs and 15/15 NFRs complete. No vague terms (*fast*, *easy*, *user-friendly*, *appropriate* …) found |
| V8 | Notation | Goal model follows iStar 2.0 | Modelled in PiStar, reviewed against the iStar 2.0 rules from the lecture | No errors after fixes in PR #2 (dependency moved to `T1.2`) |
| V9 | Correctness of AI-assisted content | Facts that came from AI-assisted drafting are checked against an independent source | See Section 4 | Checked facts are correct |

## 3. Identified Issues

### Resolved during Sheet 2

| ID | Issue | Found by | Resolution |
|---|---|---|---|
| R-a | Requirements contained design decisions (outbox, operation IDs, conflict policy fixed in advance), as criticised in the PIBA feedback | Tutor feedback, review of PR #3 | FRs reworded to user-level needs; conflict policy made configurable (`FR-19`, `FR-23`) instead of fixed |
| R-b | Multi-currency in the domain and goal model drafts although out of scope | Check V5 during drafting | Removed; one currency per group (`FR-01`) |
| R-c | Inconsistent role names (*Admin* vs *Organizer*) | Review of PR #1 | *Group Organizer* used throughout |
| R-d | Invalid iStar dependency from a refined goal | Notation review (V8) | Dependency moved to task `T1.2` |
| R-e | Stakeholder IDs in model drafts did not match the team's stakeholder table | Cross-check V1 | Remapped to `SH-04`–`SH-06` |
| R-f | Minor cross-artifact drifts: `T2.1`–`T2.5`/`T2.7` ranges implied the removed `T2.2`, `NFR-12` listed unrelated `FR-30`, `FR-21` omitted stakeholder IDs, and the traceability coverage check listed all NFRs as lacking a quality-goal origin | Cross-check V1 & Task 10 review | Updated ranges to `T2.1`, `T2.3`–`T2.5`/`T2.7`, removed `FR-30` from `NFR-12`, added `SH-04, SH-05` to `FR-21`, and fixed the coverage table to `NFR-13, NFR-14` |

### Still open (minor, do not change the meaning of any requirement)

| ID | Issue | Recommendation |
|---|---|---|
| I1 | Stakeholder table (`SH-01`, `SH-02`, `SH-08`, `CF-01`, `CF-02`, `CF-04`) and sources (`RS-03`, `RS-05`, `RS-09`–`RS-12`) still name technologies and mechanisms (React, IndexedDB, PostgreSQL, outbox, LWW, operation IDs) | Keep as *context* of the planned stack, but treat them as candidate solutions to be decided in the architecture phase, not as requirements |
| I2 | NFR operating contexts name test tools (Playwright, Toxiproxy, Docker Compose) | Acceptable as a description of the test environment; can be replaced by equivalent tools |

## 4. Check of AI-Assisted Content

Parts of the artifacts were drafted with AI support (see the [AI usage statement](../ai-usage/ai-usage-statement.md)). Besides the checks in Section 2, facts that a reader could not check from our own documents were compared with independent sources:

| Claim | Where | Source | Result |
|---|---|---|---|
| ISO/IEC 25010:2023 renamed *Usability* to *Interaction capability* and *Portability* to *Flexibility*, and added *Safety* | `non-functional.md` §1 | ISO/IEC 25010:2023 foreword; arc42 quality article | Correct |
| Safari deletes script-writable storage (incl. IndexedDB) after seven days of Safari use without interaction with the site; Home Screen web apps have their own counter | `non-functional.md`, assumptions | WebKit blog *Full Third-Party Cookie Blocking and More* (2020) | Correct |
| IEEE 830 ranks requirements as *Essential*, *Conditional*, *Optional* | `functional.md`, `non-functional.md` | IEEE Std 830-1998, §4.3.5 | Correct |
| Example split €10.00 / 3 = €3.34 + €3.33 + €3.33 | `FR-09` | Recalculated | Correct |

No hallucinated sources, standards or IDs were found in the final artifacts.

## 5. Validation Results

Per Sheet 2, Task 1 there is no external customer, so the team owns the requirements and validation uses the stakeholder representatives available to us.

| Stakeholder | Representative consulted | How | Result | Status |
|---|---|---|---|---|
| `SH-03` Course Supervisors | Tutor | Written feedback on the PIBA | Premature design decisions criticised; scope (no payments, no multi-currency) confirmed. Both incorporated (R-a, R-b) | **Validated** |
| `SH-01` Dev Team, `SH-02` Evaluation & QA | Team members themselves | Pull request reviews | Each artifact reviewed by a second team member; evaluation needs added (`FR-23`, `FR-30`, `NFR-13`, `NFR-14`) | **Validated** |
| `SH-04` Group Member, `SH-05` Group Organizer, `SH-06` Casual User | Not yet consulted with people outside the team | — | — | **Assumption** (see Section 6) |
| `SH-07` Data Protection Authorities | GDPR text (`RS-13`) as proxy | Document analysis | Data minimisation and deletion covered by `FR-29`, `NFR-11`, `NFR-12` | **Validated against the source, not with a person** |
| `SH-08` Infrastructure Providers | — | — | — | **Assumption**, low priority for a prototype |

## 6. Remaining Assumptions

End-user needs come from the PIBA, from comparable apps (`RS-01`) and from the team's own experience of sharing costs in flats and on trips. They have **not** yet been confirmed by people outside the team. The following assumptions should be checked with a few flatmates or fellow students before the architecture is fixed:

| ID | Assumption | Affects | How to validate |
|---|---|---|---|
| A1 | Users want to add and edit expenses offline and accept that they are marked *provisional* until synchronized | `G2.2`, `FR-11`, `FR-26`, `NFR-07` | Show a mock-up of the status indicators; ask whether *provisional* is understood without explanation |
| A2 | Users prefer being asked to resolve a conflict over the app silently keeping the newest change | `G6`, `FR-19`–`FR-21`, `NFR-08` | Present a conflict scenario and both behaviours; ask which one they trust more |
| A3 | Casual users join via an invitation without creating an account | `FR-03`, `SH-06` | Ask occasional trip participants whether they would create an account |
| A4 | One currency per group is enough for typical groups | `FR-01`, `C9` | Ask travel groups how often they mix currencies |
| A5 | Only the organizer may remove members, and only with a zero balance | `FR-04`, `C9`, `C10` | Ask a flat "treasurer" how leaving members are handled today |
| A6 | Performance limits in `NFR-09`/`NFR-10` match what users perceive as immediate | `NFR-09`, `NFR-10` | Measure on the prototype; ask testers |

If any of these turns out wrong, the affected requirements and the traceability matrix are revised as described in Sheet 2, Task 9 ("Revise when").
