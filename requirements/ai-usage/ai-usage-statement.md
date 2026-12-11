# AI Usage Statement

As allowed and encouraged by the course (Exercise Sheet 1, Task 1), Team New York used AI tools for this deliverable. This statement lists which tools and models were used, for which tasks and purposes, and how the results were checked. All content was reviewed by the team, and every team member can explain and justify the parts they are responsible for.

## Rules we followed

- **No personal or confidential data** was sent to external AI tools, including the team's OpenRouter access (Sheet 1, Task 1; Sheet 2, Task 1). Inputs were limited to our own project documents, the exercise sheets and public information.
- **AI output was treated as a draft.** It was compared against the exercise sheets, the PIBA, the lecture material and the other artifacts before being accepted (see also Task 9).
- **Ownership stays with the team.** Each task has a responsible team member who reviewed, corrected and approved the AI-assisted content through a pull request reviewed by another team member.

## Planned use of AI per task (Sheet 2, Task 1)

| Task | AI used? | Why |
|---|---|---|
| 2 Stakeholders, 3 Sources | Yes, for brainstorming | Helps find candidates we might miss; the team decides which ones are relevant. |
| 4 Domain model, 5 Goal model | Yes, for drafting and review | Speeds up drafting; correctness of notation and content is checked against the lecture and the PIBA. |
| 6 Use cases, 7 Functional, 8 Non-functional requirements | Yes, for drafting and wording | Helps with consistent IEEE 830 phrasing; content is derived from our goals and use cases. |
| 9 Verification and validation | Limited, for checks only | Validation with real people cannot be replaced by AI. |
| 10 Traceability, 11 Packaging | Yes, for consistency checks | Cross-checking identifiers across many files is tedious and error-prone by hand. |

## Tools and models used

| Task(s) | Tool / model | Purpose | How the output was checked | Responsible |
|---|---|---|---|---|
| 4 Domain model, 5 Goal model | Claude (Anthropic, Claude Opus 5.5) | Drafting the UML class diagram, constraints and glossary, and the iStar 2.0 goal model; an independent AI review pass of the drafts | Checked against the PIBA problem, benefits and scope (e.g. multi-currency removed as out of scope), against the stakeholder and sources IDs, and against iStar 2.0 rules using PiStar's built-in validation; reviewed in pull request #2 | Malik Usman Arshad |
| 10 Traceability matrix | Claude (Anthropic, Claude Opus 5.5) | Generating the matrix from the traceability columns of the other artifacts; independent AI review pass | Every referenced ID checked against the source files; coverage gaps and revisions verified against the files and the git history | Malik Usman Arshad |
| 11 README, this statement, consolidated PDF | Claude (Anthropic, Claude Opus 5.5) | Drafting the folder overview and this statement; assembling `requirements-specification.pdf` from our Markdown files in the IEEE 830 structure; independent AI review pass of the PDF | Checked against the actual folder contents and Sheet 2, Task 11; all IDs, cross-references and page numbers in the PDF verified against the Markdown files | Malik Usman Arshad |
| 2 Stakeholders | OpenCode via OpenRouter (Google, Gemini 4 Neon) | Structuring the stakeholder table and conflict analysis, creating the LaTeX/TikZ importance–influence matrix from the team's brainstormed board, and checking for missing or out-of-scope stakeholders | Checked against the team's brainstormed matrix and PIBA scope (removed *App Store / Play Store* as out of scope for a PWA; renamed *System Infrastructure* to *Infrastructure Providers*); visually inspected the compiled `stakeholder-matrix.pdf` | Alexander Muhulica |
| 3 Sources | ChatGPT (OpenAI, GPT-6) and Claude (Anthropic, Claude Opus 5.5) | Brainstorming and identifying candidate sources for requirements, evaluating their relevance to the PIBA project scope, and structuring the sources table | Sources checked for relevance, credibility and alignment with the project scope; referenced information verified against the original sources |Rahul Bane |
| 6 Use cases, 7 Functional requirements | OpenCode via OpenRouter (Google, Gemini 4 Neon) | Creating the system-wide UML use case diagram (`UC1`–`UC12` in Mermaid and LaTeX/TikZ), aligning `UC1`–`UC3` with the domain and goal models, drafting IEEE Std. 830-1998 functional requirements (`FR-01`–`FR-30`), and rewording FRs and use cases to remove premature technical details | Checked against `domain-model.md`, `goal-model.md`, IEEE 830 criteria and peer-review feedback in pull requests #1 and #3 (trimmed *Essential* FRs to 16 core prototype requirements; verified 0 remaining mechanism terms via search; checked Mermaid dark/light rendering and PDF layout) | Alexander Muhulica |
| 8 Non-functional requirements | Claude (Anthropic, Claude Opus 5.5) | Writing up our own ideas: the selection of the ISO/IEC 25010 quality characteristics and the NFRs came from the team; AI was used to phrase them as IEEE Std. 830-1998 requirements (`NFR-01`–`NFR-15`) with measurable criteria, operating contexts and verification approaches, and to keep the list compact | Checked against the ISO/IEC 25010:2023 characteristics, the quality goals `Q1`–`Q5`, the stakeholder concerns, `FR-01`–`FR-30` and the PIBA; measurable values checked for feasibility in our setup; reviewed in pull request #4 | Yasin Tüzen |
| 9 Verification and validation | Claude (Anthropic, Claude Opus 5.5) | Running consistency, scope and wording checks across all artifacts; drafting the report | Every finding checked in the files; facts from AI-assisted drafting checked against the standards and WebKit documentation; validation status of end users kept as an assumption, not invented | Malik Usman Arshad |

