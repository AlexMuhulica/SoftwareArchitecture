# Goal Model: SplitSync

The goal model shows **why** SplitSync exists and how its main goals break down into smaller goals and concrete tasks. It is drawn in iStar 2.0 notation with [PiStar](https://www.cin.ufpe.br/~jhcp/pistar/) and passes PiStar's built-in iStar 2.0 validation.

- Source file: [`goal-model.pistar.json`](goal-model.pistar.json) (open in PiStar via *File → Load model*)
- Exported diagram: [`goal-model.pdf`](goal-model.pdf)

The diagram uses short labels for readability. The IDs (G…, T…, Q…, O…) used for traceability are listed in the tables below.

**Derived from:** the problem and benefits stated in the PIBA (RS-03), the stakeholder concerns (SH-04 to SH-07), existing expense splitting apps (RS-01), GDPR (RS-13) and common cost splitting practice (RS-06). No design decisions are made here: tasks describe *what* users need to be able to do, not *how* the system does it.

**How the PIBA maps to the model:**

| PIBA | Goal model |
|---|---|
| Problem: groups log shared expenses with poor connectivity | G0, G2.2, T2.7, Q3 |
| Problem: concurrent edits are silently lost or break the bill total | G6, T6.1, G3.1, Q1 |
| Problem: retries can book an expense twice | Q5 |
| Benefit: log expenses anywhere | T2.7, Q3 |
| Benefit: no duplicate bookings on retry | Q5 |
| Benefit: trustworthy balances; unconfirmed edits marked provisional | G3, G3.1, T3.2, Q1 |
| Out of scope: real payments, multi-currency, bank links | Not modelled; settlements are only recorded (T4.2) |

## Actors

| Actor | Type | Description |
|---|---|---|
| **Group Member** | Role | Any member of an expense sharing group (SH-04, SH-06). |
| **Group Organizer** | Role, *is a* Group Member | Member who creates and manages the group (SH-05). Inherits all goals of Group Member. |

**Dependency:** to join via an invite link (T1.2), a Group Member depends on the Group Organizer for the resource **Invitation**, which the organizer provides by inviting members (TO1.2).

## Goal refinement: Group Member

Group Member has two top goals: **G0** and **G7**.

| ID | Label in diagram | Type | Refinement | Children |
|---|---|---|---|---|
| G0 | Expenses tracked reliably despite poor connectivity | Goal | AND | G1, G2, G3, G4, G5, G6 |
| G1 | Member is in the group | Goal | OR | T1.1 Join with account; T1.2 Join via invite link |
| G2 | Expenses are recorded | Goal | AND | T2.1 Enter expense details; G2.1; G2.2 |
| G2.1 | Split is defined | Goal | OR | T2.3 Split equally; T2.4 Split by percentage; T2.5 Split by exact amounts |
| G2.2 | Expense reaches the group | Goal | OR | T2.6 Share immediately online; T2.7 Record offline, share later |
| G3 | Balances known to all members | Goal | AND | G3.1 Balances follow from expenses; T3.1 View balances; T3.2 See provisional expenses |
| G4 | Debts are settled | Goal | AND | T4.1 See who pays whom; T4.2 Record settlement |
| G5 | Changes are transparent | Goal | AND | T5.1 View change history |
| G6 | Members agree on expenses | Goal | AND | T6.1 Resolve conflicting edits |
| G7 | Own data under control | Goal | AND | T7.1 View own data; T7.2 Delete own account |

## Goal refinement: Group Organizer

| ID | Label in diagram | Type | Refinement | Children |
|---|---|---|---|---|
| O1 | Group is managed | Goal | AND | TO1.1 Create group; TO1.2 Invite members; TO1.3 Remove member |

**AND** means all children are needed to reach the parent. **OR** means any one child is enough. Goals are written as states, tasks as actions.

## Quality goals

| ID | Label in diagram | Qualifies | Main stakeholders |
|---|---|---|---|
| Q1 | Balances are trustworthy | G3 | SH-04, SH-05 |
| Q2 | Quick and easy to use | G2 | SH-04, SH-06 |
| Q3 | Usable without internet | G2.2 | SH-04, SH-05 |
| Q4 | Personal data protected | (contributions only) | SH-07, SH-06 |
| Q5 | No lost or duplicate expenses | G2.2 | SH-04, SH-05 |

*Qualifies* shows the iStar 2.0 qualification links (dashed lines): the quality goal describes how well that goal should be reached.

## Contributions

Only contributions that show a real trade-off or a key effect are modelled.

| Element | Quality goal | Contribution | Reason |
|---|---|---|---|
| T2.7 Record offline, share later | Q3 Usable without internet | make | Works without a connection |
| T2.7 Record offline, share later | Q1 Balances are trustworthy | hurt | Other members see the expense later, so their balances are briefly out of date |
| T2.7 Record offline, share later | Q5 No lost or duplicate expenses | hurt | Expenses wait on the device and are shared later, which adds the risk of loss or double booking named in the PIBA |
| T2.6 Share immediately online | Q3 Usable without internet | hurt | Needs a connection |
| G3.1 Balances follow from expenses | Q1 Balances are trustworthy | make | Balances are always derived from recorded data |
| T3.2 See provisional expenses | Q1 Balances are trustworthy | help | Members know which balances may still change (PIBA benefit) |
| T5.1 View change history | Q1 Balances are trustworthy | help | Members can check what changed |
| T5.1 View change history | Q4 Personal data protected | hurt | Edits are stored together with who made them |
| T6.1 Resolve conflicting edits | Q1 Balances are trustworthy | help | No edit is silently lost |
| T6.1 Resolve conflicting edits | Q2 Quick and easy to use | hurt | Requires extra user effort |
| T1.2 Join via invite link | Q2 Quick and easy to use | help | No signup needed |
| T7.2 Delete own account | Q4 Personal data protected | make | Users can remove their personal data (GDPR, RS-13) |

Contribution values follow iStar 2.0: **make** (strongly satisfies), **help** (partly satisfies), **hurt** (partly denies), **break** (strongly denies).

## Main trade-offs visible in the model

- **Offline use vs. reliability (Q3 vs. Q5):** recording offline adds the risk of losing an expense or booking it twice when it is shared later. This is the core problem of the PIBA.
- **Offline use vs. up to date balances (Q3 vs. Q1):** recording offline makes the app usable anywhere, but other members see changes later (stakeholder conflict CF-01).
- **Transparency vs. privacy (Q1 vs. Q4):** change history makes balances easier to trust but stores more personal data (CF-06).
- **Ease vs. correctness (Q2 vs. Q1):** resolving conflicting edits keeps data correct but costs the user effort (CF-02).

These trade-offs are inputs for the non-functional requirements (Task 8). How they are resolved is an architecture decision for a later deliverable.
