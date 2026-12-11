# Requirements Specification and Domain Model: SplitSync

**Team New York** · Software Architecture Lab, WS 2026/27, University of Stuttgart
Alexandru Muhulica · Yasin Tüzen · Rahul Bane · Malik Usman Arshad

SplitSync is an expense splitting app for flatmates and travel groups that keeps working with poor or no internet connection. This folder contains the requirements engineering deliverable for Exercise Sheet 2: who the stakeholders are, what the system must do, how well it must do it, and how all of this is traced back to goals and use cases. Following the feedback on our PIBA, the requirements describe needs, not design decisions; architecture decisions follow in the next deliverable.

**Scope** (from the PIBA): recording, splitting, synchronizing and settling shared expenses within a group. Real payments, bank links and multi-currency support are out of scope.

## Start here

- **[`requirements-specification.pdf`](requirements-specification.pdf)**: the consolidated requirements specification (IEEE Std 830-1998) with the results of all tasks.
- The folders below contain the individual artifacts. Diagrams come with their editable source files next to the exported PDF.

## Folder overview

| Folder / file | Sheet 2 task | Contents |
|---|---|---|
| [`stakeholders/`](stakeholders/) | Task 2 | [`stakeholder-table.md`](stakeholders/stakeholder-table.md): stakeholders `SH-01`–`SH-08` with concerns, priorities and conflicts `CF-01`–`CF-06`; `stakeholder-matrix.pdf` (source `stakeholder-matrix.tex`): importance and influence matrix |
| [`sources/`](sources/) | Task 3 | [`requirements-sources.md`](sources/requirements-sources.md): requirements sources `RS-01`–`RS-14` (existing apps, regulations, standards, project documents) |
| [`models/`](models/) | Tasks 4, 5, 6 | [`domain-model.md`](models/domain-model.md): UML class diagram, constraints `C1`–`C10` and glossary (source `domain-model.mmd`, export `domain-model.pdf`) · [`goal-model.md`](models/goal-model.md): iStar 2.0 goal model with goals, quality goals `Q1`–`Q5` and contributions (source `goal-model.pistar.json` for PiStar, export `goal-model.pdf`) · [`use-case-diagram.md`](models/use-case-diagram.md): UML use case diagram `UC1`–`UC12` (source `use-case-diagram.tex`, export `use-case-diagram.pdf`) |
| [`use-cases/`](use-cases/) | Task 6 | Textual specifications of the three main use cases: `UC1` Edit Shared Expense, `UC2` Synchronize Offline Changes, `UC3` Resolve Expense Conflict |
| [`requirements/`](requirements/) | Tasks 7, 8 | [`functional.md`](requirements/functional.md): functional requirements `FR-01`–`FR-30` · [`non-functional.md`](requirements/non-functional.md): non-functional requirements `NFR-01`–`NFR-15` based on ISO/IEC 25010 |
| [`validation/`](validation/) | Task 9 | [`verification-validation-report.md`](validation/verification-validation-report.md): checks performed, findings and remaining assumptions |
| [`traceability/`](traceability/) | Task 10 | [`traceability-matrix.md`](traceability/traceability-matrix.md): links between goals, use cases, functional and non-functional requirements, plus a summary of revisions |
| [`ai-usage/`](ai-usage/) | Task 1, Sheet 1 | [`ai-usage-statement.md`](ai-usage/ai-usage-statement.md): AI tools and models used, for what, and how the results were checked |

## Identifiers

All artifacts use the same identifiers, so every requirement can be followed back to where it comes from:

| Prefix | Meaning | Defined in |
|---|---|---|
| `SH`, `CF` | Stakeholders, stakeholder conflicts | `stakeholders/stakeholder-table.md` |
| `RS` | Requirements sources | `sources/requirements-sources.md` |
| `C` | Domain constraints | `models/domain-model.md` |
| `G`, `T`, `O`, `Q` | Goals, tasks, organizer goals, quality goals | `models/goal-model.md` |
| `UC` | Use cases | `models/use-case-diagram.md`, `use-cases/` |
| `FR`, `NFR` | Functional and non-functional requirements | `requirements/` |

Terms such as *Expense*, *Share*, *Settlement*, *Balance*, *Group Organizer* and *provisional* are used as defined in the glossary of the [domain model](models/domain-model.md).
