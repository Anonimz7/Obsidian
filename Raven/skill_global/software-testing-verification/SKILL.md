---
name: software-testing-verification
description: Design or execute risk-based tests, reproduce a regression as a test, compare baseline and candidate behavior, or verify a release, integration, API contract or user journey. Skip ordinary edits with no testing question and isolated diagnosis of an unknown cause. Routine checks can stay with the task.
---

# Verify observable behavior

Follow safety boundaries, user scope and project test conventions first. A test request grants no permission to change production or trigger real external effects.

## Define the evidence

Identify the user entry point, affected consumers, old behavior, intended change and invariants. Derive expected outcomes from requirements, contracts or an independently checked example. A failing baseline documents an existing problem. Call it a regression only with evidence of prior correct behavior.

Inspect existing tests, manifests, CI configuration and supported environments within scope. Establish a baseline before editing where safe. Record version, configuration, data and exact steps so the same check can run against the candidate. Keep the baseline intact. State explicitly when it cannot be measured.

## Spend effort where failure matters

Rank potential failures by impact, likelihood, reach and difficulty of recovery. Map each material risk to the lowest layer that can expose it. Add higher-level checks where wiring or behavior could differ.

| Risk | Useful evidence |
| --- | --- |
| Local calculation or branch | Unit examples around boundaries, empty and invalid input, invariants and a representative valid control. |
| Bug with known failure | Reproduce the minimal failure on the old behavior, show the new regression test fails for the intended reason, then passes after the fix. Check a nearby case that already worked. |
| Database, queue, adapter or concurrency | Integration test against isolated representative dependencies. Check committed state, cleanup, retries, ordering, duplicates or partial failures where relevant. |
| Producer and consumer drift | Contract tests on both sides for accepted and rejected inputs, status, data shape, defaults, permissions and error behavior. Cover supported older clients. Consult `application-security-contracts` for policy or compatibility decisions. |
| User-visible workflow or packaging | Exercise the real route, command, installed artifact or import used by the intended role. Check the resulting visible state and persisted effects. Use end-to-end tests for critical handoffs and a short smoke check for basic availability. |

For a narrow change, run focused checks plus the affected user path. Expand to dependents, variants or the full suite for shared, high-impact or uncertain changes, or when project rules require it. Explain significant omissions. A passing mock cannot prove integration.

## Run safely and compare

1. Check the target, permissions, service endpoints and side effects of setup, test and teardown. Use isolated synthetic fixtures, disposable stores and controlled substitutes for payments, messaging or other risky effects. Verify what a dry run actually suppresses before relying on it. If isolation is uncertain, stop the risky step and run independent safe checks.
2. Fix or record seeds, time, locale and versions where relevant. Reset only test-owned state. Await observable conditions with bounded timeouts. Test order independence. For intermittent failures preserve the failing input and report repetition counts and outcomes.
3. Assert meaningful results and forbidden effects, including partial writes or leaked data on rejection. Check that the test would detect a wrong result. Inspect snapshot differences before accepting any update.
4. Run comparable checks through the actual entry point. Inspect discovery counts, skips, assertions, exit status and artifacts. Distinguish build or setup errors from exercised assertions. Investigate application-caused setup failures. A missing dependency, zero tests, timeout or skipped scenario cannot establish a pass.
5. Compare baseline and candidate. Separate new failures, pre-existing failures, unstable results, environmental blockers and unrun checks. Keep the first failure even if a retry succeeds. Use `debugging-root-cause` when the cause needs investigation.

Report what ran, where, expected versus actual outcomes, sanitized evidence and residual risk. Distinguish a plan from executed verification. State exactly which user path remains unverified if blocked.
