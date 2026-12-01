# Requirements Sources
# Task 3 – Identified Requirements Sources for SplitSync

## 1. Purpose of this document

Requirements do not appear out of nowhere. They are elicited from existing systems, technical documentation, standards, and regulations that shape what a product must do and how well it must do it. This document lists the sources identified for **SplitSync**, explains what each source is, and describes what kind of requirements it contributes.

SplitSync is understood here as an **offline-first, multi-user expense-splitting application**. Users record shared expenses, the system calculates balances, and data must stay usable without a network connection and synchronize reliably once connectivity returns. This product profile explains why the sources fall into several distinct groups.

## 2. Overview of sources

| ID  | Source | Category |
| --- | ------ | -------- |
| R1  | Splitwise | Competitor / domain analysis |
| R2  | Tricount | Competitor / domain analysis |
| R3  | Settle Up | Competitor / domain analysis |
| R4  | PowerSync | Offline-first and sync architecture |
| R5  | Replicache | Offline-first and sync architecture |
| R6  | Automerge | Offline-first and sync architecture |
| R7  | IndexedDB (MDN) | Client-side technology |
| R10 | PWA Documentation | Client-side technology |
| R8  | PostgreSQL Documentation | Server-side technology |
| R9  | Node.js and TypeScript Documentation | Server-side technology |
| R13 | HTTP Semantics (RFC 9110) | Server-side technology / API design |
| R11 | GDPR | Legal and security |
| R12 | OWASP ASVS | Legal and security |
| R14 | Docker Documentation | Infrastructure and testing |
| R15 | Toxiproxy Documentation | Infrastructure and testing |
| R16 | ISO/IEC 25010 | Quality framework |

## 3. Detailed explanation

### 3.1 Competitor and domain analysis (R1–R3)

These are existing products solving the same problem. Analyzing them reveals the **functional baseline** that users already expect, and shows where SplitSync can differentiate itself (primarily through robust offline behavior).

**R1 – Splitwise**
- *What it is:* A widely used application for managing and splitting shared expenses.
- *Contribution:* The core functional feature set: creating expenses, splitting them (equally, by share, by amount), managing groups, and calculating who owes whom.
- *Example derived requirements:*
  - The user shall be able to create an expense with payer, amount, and participants.
  - The system shall calculate the net balance of each group member.

**R2 – Tricount**
- *What it is:* An expense-sharing application oriented toward groups and trips.
- *Contribution:* Requirements around group-level tracking, a visible expense history, and per-person contribution overviews.
- *Example derived requirements:*
  - The system shall display a chronological expense history for each group.
  - The system shall show each participant's total contribution and share.

**R3 – Settle Up**
- *What it is:* An application for tracking shared expenses and computing debts between participants.
- *Contribution:* Examples of distribution models, balance calculation, and settlement workflows (how debts are paid off).
- *Example derived requirements:*
  - The system shall support recording a settlement payment between two participants.
  - The system shall be able to propose a reduced set of transactions to settle all debts.

### 3.2 Offline-first and synchronization architecture (R4–R6)

SplitSync's defining quality is that it works offline and converges correctly afterwards. These sources are **architectural references** for how to achieve this. They are not copied directly, but they inform design requirements and trade-offs.

**R4 – PowerSync**
- *What it is:* An offline-first database synchronization solution.
- *Contribution:* A reference model for keeping a local database on the client and syncing it with a backend.
- *Example derived requirements:*
  - All expense data needed for normal use shall be available from local storage without network access.
  - Local changes shall be queued and uploaded when connectivity is restored.

**R5 – Replicache**
- *What it is:* A client-side synchronization framework built on local mutations that are reconciled by the server.
- *Contribution:* Concepts such as mutation logs, retries, idempotent operations, and consistency management.
- *Example derived requirements:*
  - Each client change shall be recorded as a uniquely identified mutation.
  - Repeated delivery of the same mutation shall not cause duplicate effects (idempotency).
  - Failed synchronization attempts shall be retried automatically.

**R6 – Automerge**
- *What it is:* A CRDT (Conflict-free Replicated Data Type) framework for merging concurrent modifications.
- *Contribution:* Insight into how simultaneous edits by different users can be merged without data loss, and which conflict-resolution strategies exist.
- *Example derived requirements:*
  - The system shall define a deterministic conflict-resolution policy for concurrent edits to the same expense.
  - Concurrent edits by different users shall not silently overwrite each other.

### 3.3 Client-side technologies (R7, R10)

**R7 – IndexedDB (MDN Documentation)**
- *What it is:* The browser's built-in persistent, transactional storage API.
- *Contribution:* Defines what is feasible for local storage: capacity, asynchronous access, transactions, and versioned schemas.
- *Example derived requirements:*
  - Expenses, groups, and pending mutations shall be persisted locally in IndexedDB.
  - Local schema changes shall be handled through versioned migrations.

**R10 – Progressive Web App (PWA) Documentation**
- *What it is:* Documentation of service workers, caching, and installable web app capabilities.
- *Contribution:* Establishes how the application shell and assets remain available offline.
- *Example derived requirements:*
  - The application shall load and be usable without a network connection after the first visit.
  - The application shall be installable on supported devices.

### 3.4 Server-side technologies and API design (R8, R9, R13)

**R8 – PostgreSQL Documentation**
- *What it is:* Documentation on transactions, constraints, and concurrency control in the chosen relational database.
- *Contribution:* Basis for data integrity and reliable persistence on the server.
- *Example derived requirements:*
  - Applying a batch of synchronized changes shall be atomic (all or nothing).
  - Database constraints shall enforce valid data (e.g., non-null payer, referential integrity).
  - Concurrent writes shall be handled safely using appropriate isolation levels or locking.

**R9 – Node.js and TypeScript Documentation**
- *What it is:* Documentation for the selected backend runtime and language.
- *Contribution:* Implementation guidance for type safety, asynchronous server processing, and maintainability.
- *Example derived requirements:*
  - The backend shall be implemented in TypeScript with strict type checking.
  - Shared data types between client and server should be defined once to avoid inconsistencies.

**R13 – HTTP Semantics (RFC 9110)**
- *What it is:* The standard defining HTTP methods, status codes, idempotency, and caching semantics.
- *Contribution:* A foundation for designing the synchronization API so that requests behave predictably under retries and failures.
- *Example derived requirements:*
  - Synchronization endpoints shall use appropriate HTTP methods and status codes.
  - Operations that may be retried shall be idempotent or protected by idempotency keys.

### 3.5 Legal, privacy, and security (R11, R12)

**R11 – GDPR**
- *What it is:* The European regulation on personal data processing and protection.
- *Contribution:* Mandatory legal requirements, particularly relevant because expense data identifies people and their financial relationships.
- *Example derived requirements:*
  - Only data necessary for the service shall be collected (data minimization).
  - Users shall be able to export and delete their personal data.
  - The system shall provide transparent information about how data is processed.

**R12 – OWASP ASVS**
- *What it is:* The OWASP Application Security Verification Standard, a catalogue of verifiable security requirements.
- *Contribution:* A structured source for security requirements that can later be tested.
- *Example derived requirements:*
  - Users shall be authenticated before accessing any group data.
  - The system shall verify that a user is a member of a group before reading or modifying its expenses.
  - All input received from clients, including synchronized mutations, shall be validated on the server.

### 3.6 Infrastructure and testing (R14, R15)

**R14 – Docker Documentation**
- *What it is:* Documentation on containerization and deployment.
- *Contribution:* Supports reproducible development, test, and deployment environments.
- *Example derived requirements:*
  - The backend, database, and supporting services shall be runnable via containers with a single documented command.
  - Test environments shall be reproducible across machines.

**R15 – Toxiproxy Documentation**
- *What it is:* A tool that simulates network problems such as latency, dropped connections, and timeouts.
- *Contribution:* Enables verification of the offline and synchronization requirements under realistic failure conditions.
- *Example derived requirements:*
  - The synchronization mechanism shall be tested under interrupted connections, high latency, and lost acknowledgements.
  - After any simulated failure, client and server data shall converge to the same state without duplicates or loss.

### 3.7 Quality framework (R16)

**R16 – ISO/IEC 25010**
- *What it is:* The international standard defining software product quality characteristics.
- *Contribution:* A common vocabulary for organizing and evaluating non-functional requirements.
- *Example mapping:*

| Quality characteristic | Relevance to SplitSync |
| ---------------------- | ---------------------- |
| Functional suitability | Correct expense splitting and balance calculation |
| Reliability | Data is not lost or duplicated during sync or failures |
| Security | Authentication, authorization, privacy compliance |
| Usability | Clear workflows, usable offline and online |
| Maintainability | Typed codebase, containerized setup, testability |
| Performance efficiency | Responsive local operations, efficient sync |

## 4. How the sources relate to each other

| Requirement area | Primary sources |
| ---------------- | --------------- |
| Functional (expenses, groups, balances, settlements) | R1, R2, R3 |
| Offline availability | R4, R7, R10 |
| Synchronization and consistency | R4, R5, R6, R13, R15 |
| Data integrity and persistence | R8, R7 |
| Security and privacy | R11, R12 |
| Implementation and maintainability | R9, R14, R16 |
| Verification and testing | R15, R14, R16 |

## 5. Summary

The sources fall into three layers:

1. **What the product does:** competing applications (R1–R3) provide the functional baseline.
2. **How it works reliably offline:** synchronization frameworks and browser/server technologies (R4–R10, R13) provide architectural and technical requirements.
3. **What constraints and quality criteria apply:** regulation, security standards, infrastructure, and quality models (R11, R12, R14–R16) provide legal, non-functional, and verification requirements.

Together, they cover functional requirements, technical constraints, legal obligations, and testable quality criteria, which gives a solid foundation for the requirements specification of SplitSync.
