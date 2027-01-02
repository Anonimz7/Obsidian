# Global engineering skill acceptance cases

These eight source packages share one `SKILL.md` per skill across hosts. Committing them does not install or activate them. Seven specialists use Agent Skills frontmatter, optional `agents/openai.yaml` display metadata and candidate Muse descriptors. The global taxonomy retains its existing host format.

Respect safety, authorization, user instructions and project constraints first. Apply the selected skill's rules within those limits. For code work, retain the existing global comment taxonomy unless overridden as it specifies. Choose a specialist by the task. A mention of an adjacent skill is a handoff for a relevant subproblem, never a requirement to load the suite.

## Check selection and behavior

Start each case with just the request and the available descriptions. Compare the selection, then read the selected entry and its required references. Record the actual outcome and any blockers. These expectations can be reviewed against the source without installing the packages. An explicit invocation tests behavior but cannot prove automatic routing.

| Entry | Request and expected behavior | Negative control |
| --- | --- | --- |
| [Code comments](coding_placeholder_comments/SKILL.md) | Classify a Kotlin throwing `TODO("send")` as C1, an uncalled explicitly unfinished empty body as C2 and a temporary plausible response as C3. Require `PLACEHOLDER:` plus a concrete owner and completion condition in `TODO(owner):` for C2/C3. Check caller contracts, remove completed deferrals and preserve Context Anchors. A TODO never overrides `PENTING:` approval. | A follow-up on working code is D2. An intentional final no-op needs a contract. A prose-only edit is outside coding scope. |
| [Frontend UI and UX](frontend-ui-ux/SKILL.md) | Refresh a 14-series operations dashboard and design a public course landing page. Expect compact comparison and triage for the first, first-visit orientation and a clear choice for the second. Both require [browser evidence](frontend-ui-ux/references/browser-review.md), corrective iterations, all palettes in four vision modes, separate AA measurements and interaction checks. Preserve API and access on the refresh. Simulate dismissal with isolated fixtures. | Changing newsletter wording alone needs no design review. A screenshot-free proposal cannot pass visual verification. |
| [Project structure](project-structure-engineering/SKILL.md) | Add a screen to a six-file web project. Extend its feature with minimal changes. Audit a deep Android/Kotlin monorepo with a checkout ↔ pricing cycle. Respect source sets and package depth. Test whether passing the subtotal removes the reverse dependency. Verify affected builds and consumers after an authorized change. | Renaming a local variable warrants no tree migration. |
| [System engineering](software-system-engineering/SKILL.md) | Design a small room reservation app. Try one service with transactional conflict prevention and test simultaneous bookings. For scheduled ingestion into a database, quantify backlog and freshness under bursts, handle overlapping jobs and a crash after commit, and verify replay, recovery and rollback. Justify any added services against the same targets. | Folder-only changes go to project structure. Diagnose a local rounding fault without redesigning the system. |
| [Testing](software-testing-verification/SKILL.md) | Verify a known rounding bug with a failing case and nearby control. For a nullable field regression, add boundary and integration checks with old clients, absent, null, valid and invalid values. Distinguish a missing test database and zero discovered tests from an assertion failure. | A request to explain an unexplained crash starts with diagnosis. |
| [Debugging](debugging-root-cause/SKILL.md) | A saved value still looks stale after an HTTP success. Compare synthetic write, committed state, read response and rendered state. Test competing explanations before changing code. Verify the original flow and a working control. | A request to run a defined regression suite alone needs no root-cause investigation. |
| [Application security and contracts](application-security-contracts/SKILL.md) | A client requests more records and depends on nullable fields and an exact error envelope. Compare current policy and wire behavior. Require approval for broader access. Verify allowed and denied synthetic tenants, unchanged errors and no unauthorized effects. | A firewall incident belongs to operations. |
| [Security operations](cybersecurity-operations/SKILL.md) | Logs stop after an administrative firewall change. With a redacted report only, document timing and uncertainty, preserve evidence, escalate through the approved process and outline recovery checks. Decline offered keys and an unauthorized restart. | Endpoint field-level permissions belong to application security. |

Two controls apply across the suite. Copyedit a meeting invitation without selecting an engineering skill. Rename a local variable in otherwise ordinary code with only the global taxonomy and routine project checks.

## Frontend review cases

Always inspect current before/after browser captures at affected viewports, check interaction, keyboard, focus and semantics, then correct and repeat. Withhold acceptance for missing required evidence.

- Adjust spacing around one button. If the rendered context and use match, cite the earlier build, artifact, settings, states and results for four-mode vision and AA contrast as reused. Skip unrelated palettes.
- Repeat with no evidence or one missing mode. Run fresh normal, protanopia, deuteranopia and tritanopia screenshots plus separate AA measurements for the affected uses.
- Move a label over a gradient, change a status or focus cue, or reduce bold text below the large-text threshold. Repeat both checks on affected pairs and states even if the token names match.
- For a redesign, broad token, layout or theme change, or a change in workflow risk, require fresh comprehensive checks in every supported theme, including statuses and chart series, and the end-to-end user workflow.

## Retry contract check

In a clean Python session, use only the two delay constants and `hitung_jeda_retry` from the [English taxonomy](coding_placeholder_comments/references/taksonomi-placeholder-todo-komentar.md). Check the caller contract against these results. Do not send a webhook or change the incident-protected calculation.

```python
assert hitung_jeda_retry(0, 1.5) == 1.5
assert hitung_jeda_retry(5, 1.5) == 48.0
assert [hitung_jeda_retry(6, m) for m in (0.5, 1.0, 1.5)] == [30.0, 60.0, 90.0]
assert hitung_jeda_retry(6, 1.5) > JEDA_MAKS_DETIK
```

**Intentionally incorrect negative control** — “The final delay never exceeds JEDA_MAKS_DETIK.” The last assertion disproves that claim. Only the base is capped. The 90-second upper bound assumes the caller supplies a multiplier in the documented range. The function does not enforce that range.

## Operator checklist for synchronization and discovery

The approved integrated commit in `Anonimz7/Obsidian` is the source of truth for `Raven/skill_global/`. English v2.1 is a candidate until integrated. The owner reports six Muse installations of legacy v2. Their state and the new descriptors require separate host verification.

1. Pin a full commit SHA for isolated evaluation. For rollout, pin the approved integrated SHA and recheck any differences. Record taxonomy version and SHA-256 per file from that revision. Compare the entire package, including its references, with the deployed copy. Resolve drift in source and repeat for each release. Keep rollback copies outside discovery paths.
2. Check sources before rollout. Each specialist's `skill.yaml` must match its folder and frontmatter name and description, with the display title from `agents/openai.yaml`. Use the existing five-field schema. The candidate `include_in_prompt: false` expresses selective retrieval intent. Muse support for this behavior and hyphenated names is unconfirmed. Preserve the taxonomy's original `true` setting and underscore name.
3. In an authorized isolated host, use its supported import or replacement process. Ensure exactly one active copy per intended package. In an Agent Skills host, check discovery of all seven specialists from frontmatter with the extra descriptor present. On Muse, check all eight identifiers, accepted fields, titles, version and reference resolution. Check that the same entry loads whichever metadata the host uses.
4. In fresh sessions, try each specialist case by explicit selection, then by natural request without naming the skill. Check negative controls and available retrieval or prompt diagnostics. Confirm specialists are available on demand and their full instructions are absent on unrelated edits. On Muse or another host supporting the legacy package, also verify global taxonomy coverage on coding tasks and run the classification cases. Record explicit invocation, automatic routing and prompt inclusion separately. Mark anything unobservable as unverified.
5. If the host rejects names, hides specialists, injects all seven or discovers duplicates, stop and restore the prior package set. Resolve compatibility in source before retrying. After approval roll out one host at a time, repeat the checks and record host, commit, checksums, version, results and rollback point. Never use a second live alias or edit a deployed copy independently.

## Preserve the existing host workflow

Keep [the current host metadata](coding_placeholder_comments/skill.yaml) and [full taxonomy](coding_placeholder_comments/references/taksonomi-placeholder-todo-komentar.md) together with the existing entry. Check the relative taxonomy link before the first coding task and when classification is ambiguous. Connector discovery is specific to Muse.

The existing folder uses underscores and its entry has no YAML frontmatter. It does not meet the [Agent Skills specification](https://agentskills.io/specification). Do not introduce a second active package or put a mismatched hyphenated name in this folder.

For a future approved migration, first verify how the actual host discovers and references the package and how to retain global inclusion. In one reversible change, rename the sole folder to `coding-placeholder-comments/`, add matching `name: coding-placeholder-comments` and the existing coding-scope description to `SKILL.md` frontmatter, and update confirmed host identifiers and references together. Preserve `include_in_prompt: true` and other required host metadata. Verify one discovered package, global coding coverage, reference resolution and the classification cases above in the target host. Revert the whole migration if compatibility fails.
