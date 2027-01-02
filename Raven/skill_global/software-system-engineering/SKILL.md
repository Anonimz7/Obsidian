---
name: software-system-engineering
description: Design or audit software architecture, evaluate a new system capability or plan a migration across data, runtime or service boundaries. Use for component ownership, interaction paths, workload, capacity, consistency, reliability or cost trade-offs. Skip folder and import cleanup, routine feature implementation, local bug diagnosis and test-only tasks.
---

# Choose the smallest architecture that meets the need

Follow safety, authorization, user scope and project constraints first. A design request permits analysis and proposals within scope. Get specific approval before actions affecting live data, access, cost or service availability.

## Frame the decision

Start with the user outcome, essential actions, correctness invariants and unacceptable failures. State what is out of scope. Separate known constraints, measurements, assumptions and open questions. Ask only for missing facts that could reverse the decision. Otherwise give a conditional recommendation and a way to validate it.

- **Greenfield** — Trace one complete use case with the simplest viable deployment and storage model. Add a process, queue, replica or service only when a concrete requirement justifies its operational burden.
- **Audit** — Reconstruct the current path from authorized code, configuration, documentation and runtime evidence. Compare observed behavior with requirements. Rank gaps by consequence and confidence, including where evidence is missing.
- **New capability** — Identify the smallest change to the existing path. Check shared limits, failure isolation, ownership and compatibility for existing users.
- **Local feature or fix** — If boundaries, invariants and operating targets stay intact, keep the change local. Skip the architecture exercise.

## Quantify the workload and map the path

1. Specify requests or jobs per interval, peaks and bursts, read/write mix, payload sizes, retention, growth and concurrency. Define measurable service level objectives (SLOs) for relevant outcomes such as successful completion, tail latency or freshness. Give each a population, target, evaluation window and measurement point. Record acceptable downtime and data loss, privacy and residency rules, staffing and budget.
2. Draw or describe the system context. Trace a representative request or job from actor to visible result across components, stores and external dependencies. For each handoff name its owner, trust boundary, input, result and dependencies. Mark synchronous waits, asynchronous work and the precise point at which success is acknowledged.
3. Identify the authoritative writer and record for each key fact. Explain storage choices from access patterns, consistency and durability needs. Track creation, validation, transaction boundaries, replication or cache lag, retention, deletion and recovery. Specify who can read or mutate data and what happens to derived copies.
4. Estimate critical path latency, throughput, backlog, storage and cost with units and assumptions. For example, 120 jobs/minute arriving at a worker pool completing 100/minute adds 200 queued jobs over ten minutes. Check how long they take to drain at the subsequent arrival rate. Include retry traffic and downstream quotas. Measure end-to-end percentiles separately from component budgets.

## Challenge the design

Compare the simplest option and a credible alternative against the same constraints. Consider keeping the current design. Explain where each fails and what evidence would change the choice. A background worker can shorten the request path but makes completion, cancellation and reconciliation visible design decisions.

Walk through the highest-impact failures, including a crash after commit but before acknowledgment. For each, describe what persisted, what the user sees, who repairs it and how to detect and verify recovery.

- Budget timeouts across dependencies. Bound retry count and delay. Repeat side effects only with an enforced idempotency or deduplication guarantee. For uncertain outcomes, reconcile against authoritative state before replay.
- For asynchronous paths define delivery and ordering needs, duplicate handling, queue limits, backpressure, abandoned work and replay rules. Handle partial failure with an explicit recovery or compensation path.
- Evaluate the loss of a dependency or failure domain. Specify safe degradation, availability impact, recovery order, restore checks and how to meet the agreed recovery targets.

## Deliver a decision and a way to verify it

Record the chosen design, rejected alternatives, trade-offs and trigger for reconsideration. Tie each important requirement to a signal and an acceptance check. Specify what to log safely, which metrics or traces reveal a breach, who responds and how to demonstrate recovery. Use authorized isolated experiments for the riskiest assumptions. Label estimates and unrun checks explicitly.

For migration, propose small reversible steps. Identify compatibility periods, data reconciliation, limited rollout, measurable stop criteria and the rollback owner. Explain how to preserve writes made during transition. If reversal is unsafe, define a forward recovery path before cutover. Retire the old path only after parity and recovery are demonstrated.

Consult other skills only for the relevant detail. Use `project-structure-engineering` for folders and imports, `application-security-contracts` for application policy and API compatibility, `cybersecurity-operations` for infrastructure operations, `debugging-root-cause` for fault isolation and `software-testing-verification` for test execution.
