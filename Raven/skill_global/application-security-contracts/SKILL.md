---
name: application-security-contracts
description: Review or change application security controls and API contracts. Use for authentication, authorization, sensitive data flows, input handling, abuse controls, API compatibility, consumer impact and migrations. Skip visual-only edits, routine tests of an unchanged contract and host, network or deployment incident response.
---

# Protect application boundaries and consumers

Apply safety rules, user authorization and project policy first. Stay within the approved application, artifacts, roles and environment. Use defensive design review and isolated verification. Do not probe live services, obtain credentials or test third parties. Route infrastructure controls and operational incidents to `cybersecurity-operations` when relevant.

## Establish intent and baseline

Identify the actor, asset, action, entry point and expected decision. Trace input from client through trust boundaries to storage, downstream services and output. Note who controls each value, where identity and tenant are established, and where a failure could disclose data, corrupt state or exhaust resources. Prioritize by impact and plausible exposure.

Compare the published contract, implementation, current tests and actual consumer assumptions. Record discrepancies rather than guessing which is intentional. For each affected operation, capture a compact before/after matrix.

| Surface | What to compare |
| --- | --- |
| Requests | Method, path, version, query encoding, headers, media type, payload shape, required vs optional fields, nullability, defaults, ranges and size limits |
| Decisions | Authentication, roles, scopes, object and field permissions, tenant isolation, state transitions, quotas and retry behavior |
| Results | Status, headers, response shape and types, omitted vs null values, ordering, pagination, error codes and bodies, side effects and idempotency |

For events or library APIs adapt the same comparison to message schemas, delivery guarantees, signatures or exceptions. Preserve unaffected behavior and access. Treat accidental exposure as a security finding. Never make it a compatibility requirement.

## Check the relevant controls

- Authenticate with established framework mechanisms. Verify session or token validity and expiry at the trusted boundary. Authorize each action and resource on the server, deny by default, scope reads and writes to the correct tenant and restrict both editable and returned fields. A hidden control cannot enforce access.
- Validate types, length, bounds, formats, allowed fields and legal transitions server-side. Use parameterized queries and safe structured APIs to prevent injection. Apply context-specific output encoding for XSS and vetted sanitization for permitted rich content. Avoid unsafe rendering paths.
- Protect state changes made with automatically sent credentials against CSRF using framework protections. Review cookie scope and attributes, origin policy and credentialed cross-origin access. Keep authorization independent of CORS.
- Minimize sensitive data in transit, storage, caches, errors and logs. Use established transport and storage protections. Keep secrets in approved secret management, outside source, fixtures, URLs and client bundles. Report potential exposure without reproducing secret values.
- Constrain dependency privileges and outbound destinations. Check changed dependencies against trusted advisories for the versions actually used. Limit request cost, rate, concurrency and retries in line with business needs. Check that shared limits cannot unnecessarily exclude legitimate users.

Use [OWASP ASVS](https://asvs.owasp.org/) and the [REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html) for applicable controls. Cite the version or section checked when making a compliance claim.

## Prove parity or manage a deliberate change

1. Before changing security policy, access, sensitive data handling or other impact-sensitive behavior, confirm explicit user approval for the intended effect. Identify affected clients and risks. Where approval is missing, provide the proposed change and continue safe analysis.
2. Prefer backward-compatible changes when safe. For a necessary break, document old and new behavior, affected consumers, rollout order, versioning or transition window, removal criteria, verification and rollback that maintains protection. Update contracts, examples and affected clients together within scope.
3. In isolation, run the same synthetic fixtures through baseline and candidate at the real application boundary. Pair a valid case with relevant negative cases such as missing identity, expired session, wrong role, other synthetic tenant, disallowed field, malformed input, duplicate request or a configured limit. Use controlled test doubles for external effects. Check the exact error contract, absence of sensitive output and absence of unauthorized writes or downstream events.
4. Exercise supported consumers, including older versions. Separate expected changes from unintended differences. For a wider test matrix consult `software-testing-verification`. Report evidence, unresolved risks, approvals needed and tests blocked. Never infer safety from a successful request alone.
