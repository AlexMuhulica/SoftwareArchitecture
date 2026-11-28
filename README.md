# SplitSync: Offline-First Expense Splitting

**Designing an expense splitter that stays correct when connectivity doesn't.** An architecture-focused team project about offline-first synchronisation, conflict handling and data integrity.

`offline-first` · `data sync` · `idempotency` · `outbox pattern` · `conflict resolution` · `shared domain core` · `fault injection`

> [!NOTE]
> **Work in progress.** The project concept is finished, requirements engineering is under way, and implementation has not started yet.

## The problem

Flatmates and travel groups often record shared expenses with a poor connection: on a train, abroad or in the university canteen. Imagine Alice changes a €60 dinner to €80. At the same time Bob, who is offline, changes the split to €40 / €20. What should happen once Bob reconnects?

| Naive approach | What goes wrong |
|---|---|
| Last-write-wins | One of the two edits is silently lost |
| Merging field by field | An €80 bill whose shares only add up to €60 |
| Retrying without safeguards | The same expense can be booked twice |

General-purpose sync engines move data between devices, but on their own they do not enforce domain rules such as *"the shares must add up to the total"*.

## Architecture

The interesting questions are **where state lives, where validation rules run, and how sync uncertainty is shown to the user.**

```mermaid
flowchart TB
    subgraph client["Client app (PWA)"]
        direction LR
        ui["UI with<br/>sync states"] --> coreC["Domain core<br/>(shared)"]
        coreC --> store["Local DB<br/>+ outbox"]
        store --> coord["Sync<br/>coordinator"]
    end
    subgraph server["Sync server"]
        direction LR
        api["Sync API<br/>(idempotent)"] --> policy["Pluggable<br/>conflict resolution"]
        policy --> coreS["Domain core<br/>(shared)"]
        coreS --> history["Versions +<br/>change log"]
    end
    client <-. "operations + IDs ⇄ changes" .-> server
```

*Each device holds its own replica of the data. The sync server is a modular monolith.*

### Key design decisions

| Decision | How it works | Trade-off |
|---|---|---|
| **Local-first, authoritative server** | Edits apply on the device immediately and stay *pending* until they are confirmed or flagged as a conflict | Availability vs. consistency |
| **Reliable sync** | Each edit is saved with an outbox entry in one local transaction; operation IDs make retries idempotent | Reliability vs. complexity |
| **Shared domain core** | Client and server run the same validation, so shares add up to the total and balances are derived from expenses | Offline feedback vs. version coupling |
| **Pluggable conflict resolution** | The server can switch between last-write-wins and preserving conflicts for manual resolution | Simplicity vs. transparency and user effort |

## Quality goals

- **Availability:** add and edit expenses offline, restart the app and reconnect without losing data.
- **Integrity:** shares always match the bill total, and retries never create duplicates.
- **Transparency:** unconfirmed edits are marked as provisional, and conflicts are flagged.
- **Modifiability:** conflict-resolution policies are pluggable.

## Planned evaluation

- **Fault injection:** simulate lost acknowledgements, duplicate deliveries and interrupted syncs, and verify that no duplicates appear.
- **Convergence:** all clients must reach the same state once conflicts are resolved.
- **Policy comparison:** evaluate the resolution policies, with last-write-wins as the baseline, by convergence time, traffic and manual edits.

## Tech stack (planned)

- **Language:** TypeScript on client and server, so both can share the domain core
- **Client:** React PWA with IndexedDB
- **Server:** Node.js with PostgreSQL
- **Tooling:** Docker, Toxiproxy for network fault injection, synthetic test data

## Roadmap

| Milestone | Status |
|---|---|
| Project concept: problem, idea, benefits, action plan | ✅ Done |
| Requirements, quality scenarios, domain rules and first architecture decision records (ADRs) | 🚧 In progress |
| Walking skeleton: offline entry, outbox, sync API and two clients | ⬜ Planned |
| Conflict detection and manual resolution UI (core deliverable) | ⬜ Planned |
| Last-write-wins baseline and fault injection, optionally auto-merging | ⬜ Planned |
| Evaluation of the policies and final presentation | ⬜ Planned |

**Out of scope:** real payments, multi-currency support and bank links.

## Repository guide

| Path | Content |
|---|---|
| [`PIBA/`](PIBA/) | One-page project concept ([PDF](PIBA/PIBA_SplitSync.pdf) and LaTeX source) |
| [`requirements/`](requirements/) | Requirements engineering: stakeholders, sources, domain and goal models, use cases, functional and non-functional requirements, validation, traceability and AI usage. *Currently a scaffold.* |

## Team and context

Four-person team project (**Team New York**) in the **Software Architecture Lab**, winter semester 2026/27, at the **University of Stuttgart**. Each team proposes its own system, and the challenge is meant to lie in the architecture (components, interactions, quality attributes and design trade-offs) rather than in the amount of code.

The team's roles are client and storage, server and sync, domain and policies, and evaluation, with shared reviews. The course requires AI use to be disclosed in every deliverable; for the concept, see the statement at the end of the [PDF](PIBA/PIBA_SplitSync.pdf).
