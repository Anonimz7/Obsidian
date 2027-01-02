---
name: debugging-root-cause
description: Investigate an unexplained error, incorrect result, crash, performance change, flaky test or intermittent regression. Use to reproduce, isolate and verify a cause. Skip straightforward known edits, pure test planning, copy changes and operational security incident handling.
---

# Trace the failure to its cause

Apply safety, user authorization and project constraints first. Keep observations, hypotheses and verified causes separate.

## Bound the problem

- Capture expected and observed behavior, first known failure and last known success, frequency, affected users or versions, environment and impact. Identify a working control. Check recent changes without assuming the newest change is responsible.
- In production, prioritize safe recovery and authorized read-only evidence. Follow the incident owner and approved recovery procedure. Preserve useful evidence when safe. Do not reproduce a harmful effect, enable verbose logging, restart, roll back or modify live state on diagnostic authority alone. Route suspected infrastructure compromise to `cybersecurity-operations`.
- Use the smallest relevant logs, traces and metrics. Correlate timestamps, request identifiers and versions across boundaries. Redact secrets, credentials, personal data and raw payloads. Keep sensitive evidence in the approved location.

## Discriminate between explanations

1. Start at the failing user entry point in a safe environment. Record reproducible synthetic inputs or sanitized input characteristics, non-sensitive configuration, timing and dependency versions. Reduce the case one factor at a time while retaining the failure. For an intermittent issue record attempts, failure rate and event order. If reproduction is blocked, compare matched successful and failing traces and identify the missing observation.
2. Trace the first divergence from expected state. Check both sides of a boundary. A late error can be the first visible symptom of bad input, stale state or a failed earlier operation.
3. Rank plausible hypotheses by evidence. For each, state a predicted observation, what would disprove it and the least risky check that separates it from the next explanation. Vary one condition, keep a control, record the result and update the ranking.
4. For example, when a saved value appears stale, compare the committed value, the read response and the rendered value for the same synthetic record. If the response is current and the screen stale, investigate client state before changing storage or cache policy.
5. Stop speculative edits when evidence cannot discriminate. State the leading explanation, alternatives, confidence, missing access or data and next safe check. A mitigation or successful retry alone does not establish cause.

## Repair and challenge the result

Make the smallest change at the point that violates the invariant. Preserve contracts, protected comments and unrelated behavior. Avoid swallowing exceptions, weakening assertions, arbitrary waits, broad rewrites and unbounded retries. Remove temporary instrumentation when done.

Re-run the original case through the same entry point and the working control. Where safe, demonstrate that the discriminating condition fails before and passes after. Check alternate explanations, nearby negative paths and recurrence under the original timing or load in isolation. Add a focused regression test where practical. Use `software-testing-verification` for wider integration coverage.

Report symptom and impact, evidence chain, rejected or unresolved alternatives, fix versus mitigation, checks actually run and any remaining uncertainty. Specify how to detect recurrence and reverse a risky change.
