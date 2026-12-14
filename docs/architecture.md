# Architecture notes: contracts, state and failure handling

Supporting notes for the IREO Ops Blueprint. The main diagram is in `../README.md` and `../architecture.mmd`; this file explains the decisions behind it and what happens when parts of the system misbehave.

## 1. Why contracts instead of free-form prompts

A prompt answers a question. A contract closes a piece of work. The difference matters the moment more than one agent is involved, because an agent that "tried its best" is not a state the system can act on.

A task contract carries six fields:

| Field | Purpose |
| --- | --- |
| `goal` | One sentence a human can check the result against |
| `inputs` | References to data the agent may read, never raw credentials |
| `acceptance` | Machine-checkable conditions, such as file exists, hash matches, schema valid, no banned strings |
| `deadline` | Absolute time after which the task fails rather than lingers |
| `budget` | Token, request and spend ceilings for this task only |
| `writes` | Named destinations the task may touch, empty for read-only work |

Two rules follow. A contract whose `acceptance` cannot be checked is rejected at planning time, and a task that consumes its budget without meeting acceptance fails with its partial artifact attached. The failed artifact is often more useful than a retry, because it shows where the reasoning stopped.

## 2. Why the scheduler owns time

Polling loops and ad-hoc timers produce two classic failures: the same slot runs twice after a restart, and a missed window is silently skipped. Both are invisible until a client notices.

The scheduler instead materializes slots. A slot is a row keyed by `job_id` and `period`, which makes the operation idempotent by construction. Opening a slot is an insert-or-ignore; executing it is a state transition. A restart mid-run therefore resumes one slot rather than opening a second. Each job also declares a catch-up window: a job that missed 03:00 may run at 03:40, but a job that missed its window is marked skipped and reported, not quietly run out of order.

## 3. Why the ledger is append-only

Current state answers "what is true now". The ledger answers "how did we get here", which is the question asked after an incident, a refund, or a client complaint.

Every transition appends a tuple of run id, previous state, new state, actor, reason, cost and timestamp. Projections rebuildable from the ledger supply the dashboard, the daily digest and the audit export. If a projection is wrong, it is rebuilt; nothing is patched by hand. Compaction seals periods older than the retention window into immutable archives so the live table stays small.

## 4. Failure handling

| Failure | Detection | Response |
| --- | --- | --- |
| Worker dies mid-task | Missing heartbeat past deadline | Task returns to queue with the same idempotency key |
| Duplicate trigger | Slot insert conflict | Second trigger exits as a no-op and records it |
| Verifier rejects output | Acceptance check fails | Requeue with narrowed scope, one retry, then human review |
| Budget exhausted | Orchestrator counter | Task stops, reports partial result and cost |
| Approval never answered | Gate expiry timer | Task expires with a safe default, usually "do not send" |
| State store unavailable | Failed read on dispatch | Orchestrator backs off; queue holds work, nothing is dropped |

The design target is that any single component can fail without producing an irreversible external effect. That is also why external actions are the last step and are gated.

## 5. Multi-agent coordination rules

Specialist agents are workers with narrow tools, not personalities. The coordination rules are deliberately dull:

1. One agent owns one task at a time; parallel work is expressed as parallel tasks, not as one agent doing two things.
2. Agents never message each other directly. All handoff goes through the orchestrator and the queue, so every hop is recorded.
3. An agent may read the ledger, but only through a scoped view for its own task.
4. Any agent may declare a task unworkable with a reason; it may not silently substitute a different goal.
5. Output is produced as an artifact reference, so the same artifact can be verified, delivered and archived without being regenerated.

## 6. Keeping output readable for years

Client-facing artifacts are built as single folders of static HTML and CSS, with inline SVG for charts and a system font stack. There are no external stylesheets, scripts, fonts or images, and no analytics. A report generated today opens identically on an offline laptop, in a procurement portal, and in five years' time, which is the whole point of writing it down.

## 7. What this blueprint deliberately omits

No tenant names, account identifiers, database schemas, hostnames or keys appear here. The diagrams describe shapes, not deployments: component names are generic on purpose, and every concrete value lives in the private deployment. The preview dashboard is likewise sample data.
