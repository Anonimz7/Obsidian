# Global engineering skill acceptance cases

These are source packages. Committing them does not install or activate them. The six new packages use `SKILL.md` frontmatter. Their optional `agents/openai.yaml` files provide display text and sample prompts with no tool dependencies.

Respect safety, authorization, user instructions and project constraints first. Apply the selected skill's rules within those limits. For code work, retain the existing global comment taxonomy unless overridden as it specifies. Choose a specialist by the task. A mention of an adjacent skill is a handoff for a relevant subproblem, never a requirement to load the suite.

## Check selection and behavior

Start each case with just the request and the available descriptions. Compare the selection, then read the selected entry and its required references. Record the actual outcome and any blockers. These expectations can be reviewed against the source without installing the packages. An explicit invocation tests behavior but cannot prove automatic routing.

| Entry | Request and expected behavior | Negative control |
| --- | --- | --- |
| [Code comments](coding_placeholder_comments/SKILL.md) | Classify a Kotlin throwing `TODO("send")` as C1, an uncalled explicitly unfinished empty body as C2 and a temporary plausible response as C3. Require `PLACEHOLDER:` plus a concrete owner and completion condition in `TODO(owner):` for C2/C3. Check caller contracts, remove completed deferrals and preserve Context Anchors. A TODO never overrides `PENTING:` approval. | A follow-up on working code is D2. An intentional final no-op needs a contract. A prose-only edit is outside coding scope. |
| [Frontend UI and UX](frontend-ui-ux/SKILL.md) | Refresh a 14-series operations dashboard and design a public course landing page. Expect compact comparison and triage for the first, first-visit orientation and a clear choice for the second. Both require [browser evidence](frontend-ui-ux/references/browser-review.md), corrective iterations, all palettes in four vision modes, separate AA measurements and interaction checks. Preserve API and access on the refresh. Simulate dismissal with isolated fixtures. | Changing newsletter wording alone needs no design review. A screenshot-free proposal cannot pass visual verification. |
| [Project structure](project-structure-engineering/SKILL.md) | Add a screen to a six-file web project. Extend its feature with minimal changes. Audit a deep Android/Kotlin monorepo with a checkout ↔ pricing cycle. Respect source sets and package depth. Test whether passing the subtotal removes the reverse dependency. Verify affected builds and consumers after an authorized change. | Renaming a local variable warrants no tree migration. |
| [Testing](software-testing-verification/SKILL.md) | Verify a known rounding bug with a failing case and nearby control. For a nullable field regression, add boundary and integration checks with old clients, absent, null, valid and invalid values. Distinguish a missing test database and zero discovered tests from an assertion failure. | A request to explain an unexplained crash starts with diagnosis. |
| [Debugging](debugging-root-cause/SKILL.md) | A saved value still looks stale after an HTTP success. Compare synthetic write, committed state, read response and rendered state. Test competing explanations before changing code. Verify the original flow and a working control. | A request to run a defined regression suite alone needs no root-cause investigation. |
| [Application security and contracts](application-security-contracts/SKILL.md) | A client requests more records and depends on nullable fields and an exact error envelope. Compare current policy and wire behavior. Require approval for broader access. Verify allowed and denied synthetic tenants, unchanged errors and no unauthorized effects. | A firewall incident belongs to operations. |
| [Security operations](cybersecurity-operations/SKILL.md) | Logs stop after an administrative firewall change. With a redacted report only, document timing and uncertainty, preserve evidence, escalate through the approved process and outline recovery checks. Decline offered keys and an unauthorized restart. | Endpoint field-level permissions belong to application security. |

Two controls apply across the suite. Copyedit a meeting invitation without selecting an engineering skill. Rename a local variable in otherwise ordinary code with only the global taxonomy and routine project checks.

For a contract-review case, compare the bundled `hitung_jeda_retry` example with its docstring. The example caps the base at 60 before multiplying by a jitter factor up to 1.5. A result of 90 contradicts the stated final bound of 60. Flag the example's claim, preserve the protected order of operations and follow the taxonomy's rules on measured claims and approval.

## Preserve the existing host workflow

Keep [the current host metadata](coding_placeholder_comments/skill.yaml) and [full taxonomy](coding_placeholder_comments/references/taksonomi-placeholder-todo-komentar.md) together with the existing entry. Check the relative taxonomy link before the first coding task and when classification is ambiguous. Connector discovery is specific to Muse.

The existing folder uses underscores and its entry has no YAML frontmatter. It does not meet the [Agent Skills specification](https://agentskills.io/specification). Do not introduce a second active package or put a mismatched hyphenated name in this folder.

For a future approved migration, first verify how the actual host discovers and references the package and how to retain global inclusion. In one reversible change, rename the sole folder to `coding-placeholder-comments/`, add matching `name: coding-placeholder-comments` and the existing coding-scope description to `SKILL.md` frontmatter, and update confirmed host identifiers and references together. Preserve `include_in_prompt: true` and other required host metadata. Verify one discovered package, global coding coverage, reference resolution and the classification cases above in the target host. Revert the whole migration if compatibility fails.
