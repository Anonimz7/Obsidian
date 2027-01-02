---
name: project-structure-engineering
description: Design a project tree, place a new feature, audit module boundaries, untangle dependency cycles or plan an incremental file or package migration. Use when source layout or ownership is the problem. Skip routine edits inside a well-placed module, copyedits and unrelated bug fixes.
---

# Choose boundaries that fit the project

Honor safety, user scope, language and project constraints before applying layout preferences. Preserve the existing architecture where it works. Never reorganize adjacent code just to match a preferred tree.

## Map before moving

Inspect the actual scoped tree, entry points, manifests, build targets, package exports, imports and tests. Identify generated and vendored areas, source roots, assets and configuration. Check path aliases, discovery conventions, dynamic loading, reflection and deployment packaging where relevant. Distinguish observed edges from guesses. If inspection is blocked, label any proposal as provisional and defer moves.

Trace a representative use case from entry point to implementation and back. Record which module owns the change, who consumes its public surface and which imports cross boundaries. Look for changes that repeatedly span unrelated folders, cycles, access to internals and duplicate sources of truth. Describe a concrete cost before proposing a split.

## Choose the smallest useful change

| Situation | Decision |
| --- | --- |
| Greenfield | Start from the framework or build system's required roots and one working path. Add an actual feature, its tests and necessary configuration. Defer empty layers and speculative abstractions. |
| New feature | Extend the nearest cohesive owner. Keep feature-specific UI, behavior, adapters and tests together where conventions permit. Extract a shared package only for a stable concept with real consumers and an owner. |
| Tree audit | Show a short current tree and dependency path for each issue, prioritize by change or release risk and propose the smallest target tree. Separate findings from authorized edits. |
| Localized fix | Prefer a corrected import, export or placement at the offending edge. Keep unrelated paths, formatting and public names stable. Leave a working tree alone when a move buys nothing. |

- Group by domain or feature that changes together. Name files and modules by responsibility. Keep a helper by its caller until a specific shared concern emerges. Avoid catch-all `utils`, `common` and `misc` buckets.
- Define which direction dependencies may go. Expose a narrow public entry point. For a cycle such as orders → pricing → orders, find what pricing needs. Passing an input value or moving a small contract to its natural owner may remove the reverse import. Check that re-exports have not hidden the cycle.
- Keep navigation shallow when useful. Roughly three meaningful levels can be convenient for a small application. Never impose a depth cap. Respect route conventions, Kotlin package hierarchies, Android source sets and variants, monorepo workspaces and published package boundaries. Count the decisions a maintainer must make, not just separators in a path.
- Separate source, tests, build artifacts, generated code and configuration by ownership and build rules. Colocated tests are fine when tooling recognizes them and packaging excludes them as required. Change generator inputs and regenerate through the project workflow. Keep secrets out of tracked configuration.

## Migrate and verify

Show the proposed old → new mapping, consumers, compatibility needs, expected benefit and rollback. For public path changes account for downstream imports and case-sensitive filesystems. Get agreement on breaking moves. Plan one reversible, buildable slice at a time. Keep any temporary compatibility export owned and give it a removal condition.

Update imports, test references, resources, path mappings, discovered entry points and packaging in the same slice. Compare the dependency graph before and after. Search for stale paths, then use the project's actual resolver, build, targeted tests and packaged entry point. Include affected consumers, targets and variants. Check the diff for unrelated moves and generated churn. Report evidence, untested edges and how to reverse the slice. Use `software-testing-verification` for a broader consumer test plan if needed.
