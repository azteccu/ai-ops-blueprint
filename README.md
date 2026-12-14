# IREO Ops Blueprint

An architecture note for a multi-agent AI operations platform, plus a static preview of the operator dashboard it produces.

This document describes how the system is put together: how work is scheduled, how specialist agents are coordinated, how state and approvals are kept, and how the output stays readable when the network is gone. It is written to be read by an engineer in ten minutes and by an investor in two.

---

## 1. What the system is for

Small operators do not need another chat window. They need recurring operational work to happen on time, with a record of what happened and a way to stop it before it becomes expensive. The platform therefore treats automation as a small, auditable factory:

- **Intake** - a request arrives from a person, a schedule, or an external event.
- **Planning** - the request becomes one or more typed task contracts with acceptance checks.
- **Execution** - specialist agents do the work; workers carry side effects.
- **Verification** - checks decide whether the result is acceptable.
- **Delivery** - the result is published, filed, or parked for human approval.
- **Record** - every step is written to an append-only ledger.

## 2. Architecture at a glance

The platform has six parts, each with one job: the **operator surface** (console, triggers, mobile approvals), the **edge layer** (intake, auth, validation), the **orchestration core** (scheduler, orchestrator, planner, approval gate, budget), the **execution runtime** (event queue, specialist workers, verifier), **state and records** (state store, append-only ledger, artifact storage), and **observability** (logs, metrics, audit export). One unit of work travels through them like this:

```mermaid
flowchart TB
    TRIG["Triggers: schedule, webhook, operator"] --> API["Edge API and auth"]
    SCH["Scheduler: slots and idempotency keys"] --> ORC["Orchestrator: owns run state"]
    API --> ORC
    ORC --> PLAN["Planner: task contracts"]
    PLAN --> Q["Event queue"]
    Q --> W1["Research and analysis workers"]
    Q --> W2["Build and content workers"]
    Q --> W3["QA and verification workers"]
    W1 --> VER["Verifier: acceptance checks"]
    W2 --> VER
    W3 --> VER
    VER -->|"pass"| LED["Append-only ledger"]
    VER -->|"fail: requeue"| PLAN
    W2 --> ART["Artifact storage"]
    LED --> ST["State store"]
    ORC --> GATE["Approval gate"]
    GATE -->|"approved"| DEL["Delivery: publish, file or send"]
    GATE -->|"held"| OWN["Owner decision"]
```

Each part has one job and one failure mode. The edge can fail without stopping scheduled work; the runtime can fail without corrupting the record; the record can be rebuilt into any view without touching the runtime. `architecture.mmd` holds this diagram as a standalone file.

## 3. A run, end to end

```mermaid
sequenceDiagram
    autonumber
    participant S as Scheduler engine
    participant O as Orchestrator
    participant P as Planner
    participant Q as Event queue
    participant W as Worker
    participant V as Verifier
    participant L as Task ledger
    participant H as Human owner

    S->>O: open slot (job id, idempotency key, deadline)
    O->>L: record run opened
    O->>P: decompose goal into task contracts
    P-->>O: contracts with acceptance checks and budget
    O->>Q: enqueue ready tasks
    Q->>W: deliver one task to one worker
    W->>W: do the work, stage the artifact
    W->>V: submit artifact against the contract
    alt checks pass
        V-->>O: verified
        O->>L: append result and artifact reference
    else checks fail
        V-->>O: rejected with reasons
        O->>Q: requeue with narrowed scope or new plan
    end
    O->>H: request approval when the action is external
    H-->>O: approve or reject
    O->>L: close run with outcome and cost
```

The scheduler is the only component allowed to decide *when*. The orchestrator decides *what*. Workers decide *how*. The verifier decides *whether*. Mixing those four is the most common way an agent system becomes impossible to debug.

## 4. Task lifecycle

```mermaid
stateDiagram-v2
    [*] --> queued
    queued --> planning: orchestrator picks up
    planning --> blocked: needs input or budget
    planning --> running: contracts issued
    blocked --> planning: input supplied
    running --> verifying: artifact submitted
    verifying --> running: checks failed
    verifying --> awaiting_approval: checks passed, action external
    verifying --> done: checks passed, action internal
    awaiting_approval --> done: owner approved
    awaiting_approval --> canceled: owner rejected
    running --> failed: deadline or retry limit
    failed --> queued: retried with narrower scope
    done --> [*]
    canceled --> [*]
```

Every transition writes the same tuple to the ledger: run id, state, actor, reason, cost, timestamp. That tuple is what makes the system auditable and what makes a dashboard honest.

## 5. Core design principles

**Deterministic scheduled work.** A recurring job owns an explicit slot. Slots are keyed by job and period, so a retried or duplicated trigger resolves to the same slot instead of a second execution. Two triggers can never publish the same content twice or bill the same month twice.

**Task contracts, not conversations.** A task carries a goal, inputs, acceptance checks, a deadline and a budget. The agent's output is judged against the checks, not against plausibility. A contract that cannot be verified is not accepted into the system at all.

**Approvals are state, not etiquette.** Any action that reaches another person in the owner's name, spends money beyond a pre-authorized ceiling, or is hard to undo parks in the approval gate. The gate holds the exact payload, so approval covers a specific action rather than a category of actions.

**Budget before scale.** Token, request and spend limits live on the contract and are enforced by the orchestrator, not self-reported by the agent. When a run hits its ceiling it stops and reports, which is cheaper than discovering it the next morning.

**Read and write are separated.** Analysis agents hold read-only credentials. Write credentials exist only inside the delivery workers, and only for the destinations named in an approved contract.

**Static output by default.** Reports, dashboards and client deliverables are generated as self-contained HTML and CSS: no external fonts, no CDN scripts, no analytics beacons. An artifact mailed to a client or attached to a grant application still renders years later, offline.

**Record before acknowledge.** Side effects are written to the ledger before a worker reports success, so a crash produces a duplicate candidate that the idempotency key can absorb, never a silent loss.

## 6. Components

| Component | Responsibility | Fails by | Mitigation |
| --- | --- | --- | --- |
| Edge API | Auth, request validation, tenant routing | Rate limits, cold starts | Static console, retry with backoff |
| Scheduler engine | Turns time into slots with idempotency keys | Missed slot, duplicate slot | Slot ledger, catch-up window per job |
| Orchestrator | Owns run state and dispatch | Stuck run | Heartbeats and deadline expiry |
| Planner | Decomposes goals into contracts | Over-broad contracts | Contract size limits, verifier rejection |
| Event queue | Durable handoff to workers | Backlog | Visible queue depth, priority classes |
| Workers | Stateless execution of one task | Timeout, partial write | Deadline enforced, staged artifacts |
| Verifier | Acceptance checks on output | False pass | Deterministic checks plus sampled human review |
| State store | Current view of every run | Stale projection | Rebuild projections from the ledger |
| Task ledger | Append-only history | Unbounded growth | Periodic compaction into sealed periods |
| Approval gate | Human decision on external actions | Never answered | Reminder, then expiry with safe default |

## 7. The dashboard preview

`preview/index.html` and `preview/styles.css` render a static view of the operator console with sample data: the agent fleet and its load, today's scheduler slots, the F&B growth pipeline, and the recent event queue.

- Open `preview/index.html` directly in any browser. No server, no build step, no network.
- All numbers are illustrative sample data, not production figures.
- Everything is hand-written HTML and CSS with inline SVG only. There are no external fonts, scripts, stylesheets, trackers or images.
- To serve it over HTTP instead: run `python3 -m http.server` inside `preview/` and open the local address it prints.

![Dashboard preview](preview/preview.png)

## 8. Repository layout

```
ai-ops-blueprint/
  README.md                  this document
  architecture.mmd           standalone Mermaid source of the diagram above
  docs/architecture.md       deeper notes on contracts, state and failure handling
  preview/
    index.html               static operator console preview
    styles.css               all styling, no imports
    preview.png              full page render of the preview
  LICENSE                    MIT
```

## 9. Security and privacy posture

- No credentials, tokens, tenant identifiers, account identifiers or production hostnames appear in the blueprint or the preview.
- The preview is sample data only; it is safe to publish and safe to open offline.
- Logs are structured and redacted at the writer, not at the reader.
- Tenant data is separated at the state store key level, and every read path is scoped by tenant before it reaches a query.

## 10. License

MIT. See [LICENSE](LICENSE). Copyright (c) 2026 Kay Kwon / IREO Trading.
