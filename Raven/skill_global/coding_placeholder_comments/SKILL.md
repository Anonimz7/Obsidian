# Placeholder, TODO, and Code Comments

## Apply this skill globally

- Apply this taxonomy to every coding task in every chat and project, including writing, editing, refactoring, debugging, and reviewing code.

- Let an explicit instruction from the user or a rule in the project being edited override this skill for that task.

- Read the full taxonomy in [Taxonomy of Placeholders, TODO Markers, and Comments](references/taksonomi-placeholder-todo-komentar.md) before the first coding task in a conversation and whenever a classification is ambiguous.

- Treat code as final unless its author states that it is not final yet.

## Classify placeholders and TODO markers

- Treat `PLACEHOLDER:` as temporary code that exists to be replaced and never as final behavior.

- Classify a stub as C1 when the signature exists, the logic is missing, and calling it fails explicitly, such as `raise NotImplementedError` in Python, `TODO("...")` in Kotlin, or a thrown not implemented error in JavaScript or TypeScript. The code itself signals C1. Kotlin's throwing call is distinct from a TODO comment.

- Classify an unfinished empty body with only a comment signal as C2 and mark it with `PLACEHOLDER:`. Keep C2 only in an uncalled skeleton. Implement it or promote it to C1 before use. Document an intentional final no-op as a caller contract.

- Classify running logic that returns plausible output but is still temporary as C3 and mark it with `PLACEHOLDER:`.

- Treat a TODO marker as orthogonal to placeholders, so a TODO can attach to a placeholder or stand alone in working code.

- Write every new TODO as `TODO(owner):` followed by concrete work and its completion condition or trigger.

- Pair every `PLACEHOLDER:` with a TODO that names the owner, the completion condition, and the correct replacement.

- State the temporary status in the docstring or contract comment as well when other callers can call placeholder code.

- Prefer a C1 stub over a silent C2 body whenever callers can reach the code, and never let a placeholder reach a production path without an explicit recorded decision.

- Remove the `PLACEHOLDER:` marker and its companion TODO in the same change that lands the real logic.

- Remove a TODO in the same change that completes its work.

## Cover the required contracts

- Write the caller contract for public APIs and boundary functions, covering inputs, outputs, side effects, ownership, timing, cancellation, and failures the caller can act on.

- State each module and class role, responsibilities, dependencies, lifecycle, and non-obvious architecture choices, and link the full rationale to its one home.

- Document internal invariants, race ordering, security boundaries, ownership, and surprising failure behavior where they live.

- Name the handling owner, containment, committed or uncommitted effects, and cleanup responsibility for each failure path, and claim safe retry or safe continuation only when a guarantee enforces it.

- Explain only non-obvious test design, such as why a fixture, assertion, platform accommodation, timeout, isolation measure, or negative control is necessary.

- Explain access limits, non-obvious load order, security stance, and likely misuse in examples and configuration comments.

- Skip formal docstrings for small internal helpers whose name and body already show their meaning and reason.

- State what was measured, on which version and hardware, and where the record lives for every performance figure or measured bound written in a comment.

## Preserve propositions and public claims

- Preserve every relevant proposition when editing or trimming a comment, including actor, condition, timing, modality, negative guarantees, exceptions, ownership, side effects, failure modes, and consequences.

- Repeat an essential local contract at its point of use, keep the full rationale in one home, and link that home from every other place.

- Keep secrets, personal data, internal hosts and paths, and other non-public information out of comments and examples, and use clearly synthetic identifiers in examples and fixtures.

- Keep absolute claim words such as only, never, always, all, anonymous, private, and secure only when code enforces the claim and a test covers it, and otherwise state the enforced scope.

- Use one term for one concept, and preserve searchable mechanism names and meaningful modal or negative emphasis.

- Rewrite session residue such as change narration, review choreography, dead decision citations, and hedges as present state a reader at HEAD can verify, and promote every deferral to a `TODO(owner):` marker.

- Keep references that resolve at HEAD, such as issue references and `TODO(name):` markers.

## Write and protect comments

- Treat `PENTING:` as final and critical code that must not change without the approval named in the comment.

- Reserve `PENTING:` for critical formulas, important constants, and decisions that came from an incident, and include the reason, the source or authority, the consequence of changing it, and who may approve a change.

- Use `PENTING (insiden YYYY-MM):` only for a decision that came from an incident.

- Treat Context Anchors as a contract that binds people and AI, covering intent and rationale comments, emphasis comments, and the function level logic overview at the start of a function.

- Recognize an intent comment by its explanation of why a decision was made, what trade off it accepts, or which alternative was rejected.

- Recognize a logic overview by its position at the start of a module, class, or function and its summary of the whole flow, responsibilities, and lifecycle.

- Treat a comment as a Context Anchor whenever its classification is in doubt.

- Keep Context Anchors intact while editing nearby code, or update them in the same change and state why the updated anchor still holds.

- Update the docstring or contract comment whenever the contract changes, and update the logic overview whenever the flow, responsibilities, or lifecycle changes.

- Give every tool directive, such as a coverage ignore, lint disable, or type ignore, a reason naming the invariant or contract that justifies it, with the narrowest scope available.

- Fix a tool directive reason that stopped being true, or remove the directive, instead of deleting the reason alone.

- Allow an empty catch only when every discarded failure leaves the owner state valid and no caller could act on it, keep one statement in its try block, name the binding for the expected failure, and state in the catch block why discarding it is safe.

- Catch explicitly, test the failure kind, and rethrow the rest when only some failures are safe to discard.

- Name the replacement for every deprecated surface, plus its remaining callers and removal condition when removal is planned.

- Record an externally observable breaking change when it is made, naming the old and new behavior, who is affected, the migration steps, and how to confirm the migration worked.

- Edit the owning source and regenerate derived comments, catalogs, snapshots, and documentation in the same change, instead of hand editing generated output.

- Classify a superseded Context Anchor as still active, archived, or deleted by its future decision value, and keep a rejected alternative only while it remains a tempting mistake.

- Write an inline explanatory comment only for meaning that the code does not show, and delete comments that merely repeat the code.

- Avoid inflating `PENTING:` onto ordinary details, because a marker used everywhere stops working.

## Resolve conflicts and legacy markers

- Let `PENTING:` win over a TODO or `PLACEHOLDER:` that asks for a change, and ask for the named approval before changing protected code.

- Replace a placeholder inside a `PENTING:` block only within the limits that the `PENTING:` comment sets.

- Verify the code and fix the marker when a marker contradicts reality, instead of following a stale marker.

- Create no new `FIXME`, `HACK`, `NOTE`, `XXX`, or `WARNING` markers.

- Map a legacy `FIXME` to a bug fixing `TODO(owner):`, a legacy `HACK` to C3 with `PLACEHOLDER:` and a companion TODO, and a legacy `NOTE` to an explanatory or intent comment according to its content.

- Clarify a legacy `XXX` before mapping it, and map a legacy `WARNING` to `PENTING:` only when the code is final and critical.

- Map legacy markers only in code already being touched, instead of rewriting a whole file for marker cleanup alone.

- Apply a marker above a block to that block until a blank line, a dedent, or the end of the block, and apply an inline marker only to its line.

- Name the target in the marker text whenever its scope is unclear from position.

## Verify before finishing

- Search each touched file for `TODO\(`, `PLACEHOLDER:`, and `PENTING`, then confirm that every marker found is still accurate.

- Confirm that every new placeholder has a companion TODO and that no new placeholder reaches production without an explicit decision. Check every `PLACEHOLDER:` (C2 or C3) and any newly deferred C1 implementation for its `TODO(owner):`. Recognize an existing C1 by its code signal even without a comment.

- Confirm that protected code was not changed without its named approval and that Context Anchors still match the edited code.

- Confirm that no new marker falls outside the canonical syntax in the reference taxonomy.

- Confirm that required contracts are written, trimming preserved every proposition, and no session residue, duplicated rationale, unsupported absolute claim, or non-public information remains in touched comments.

- Confirm that every tool directive and empty catch carries a true reason at the narrowest scope, and that deprecated surfaces and generated comments follow their lifecycle rules.

## Available connectors in Muse

- In Muse, when available, use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills. Skip this section in other runtimes.

- If nothing here fits and the task needs a connector, look on the web for a maintained API or MCP server. With authorization, follow Muse's Custom Connectors and MCPs guidance if available, or build a custom connector.
