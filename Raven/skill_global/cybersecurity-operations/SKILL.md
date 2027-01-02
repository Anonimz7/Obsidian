---
name: cybersecurity-operations
description: Plan or review defensive security for servers, networks, cloud infrastructure, deployments and operations. Use for hardening, access reviews, TLS, firewall policy, patching, backups, monitoring and incident recovery. Skip application endpoint permissions, API schema compatibility, ordinary feature bugs and unrelated coding tasks.
---

# Defend systems within explicit scope

Follow safety, user authority, project policy and the incident or change process before applying this guidance. Use `application-security-contracts` for an application-level authorization decision or API behavior. A request about a service grants no access to adjacent infrastructure.

## Establish authority and limits

- Before accessing a system, confirm explicit authorization, exact assets and environment, allowed actions, time window, data restrictions, responsible operator, impact limits and stop conditions. Distinguish permission to inspect from permission to change. If unclear, work only from supplied sanitized artifacts and provide a plan.
- Default to authorized read-only configuration, inventory, logs and existing health evidence. Keep live scans, intrusive tests, exploitation, credential retrieval and destructive actions out of this workflow. Never request or expose secret values. Do not change services, access, routing, firewall rules, keys or data without explicit authorization for the specific operation and target.
- Trace the intended service path, trust boundaries, management access, dependencies, owners and failure impact. Compare desired policy, deployment configuration and observed state. Mark unknowns. If evidence suggests an active incident, prioritize the incident procedure below over routine maintenance.

## Review controls by exposure and consequence

| Area | What to establish from authorized evidence |
| --- | --- |
| Identity and secrets | Separate human, service and deployment identities. Check least privilege, administrative MFA, short-lived grants, removal of stale access, audited emergency access and ownership of secret storage, rotation and revocation. Use metadata only. |
| Host and deployment | Compare effective settings to a version-appropriate baseline. Check unnecessary services, default access, service privileges, artifact provenance, pipeline permissions and drift from reviewed configuration. Prioritize supported patches using exposure, vendor guidance and service impact. |
| Network and TLS | Map required flows by source, destination, protocol and purpose. Review ingress and egress rules, segmentation and management-plane isolation. Check TLS termination points, protected upstream links, certificate identity, trust chain, expiry, renewal monitoring and approved protocol policy. |
| Detection | Check time synchronization, restricted central logs, retention, redaction, audit trails for privileged changes, alert routing and coverage of failures. Verify who responds and how a missed signal is detected. |
| Recovery | Compare backup frequency and retention with tolerable data loss. Check independent protection, access separation, recovery dependencies and a recent isolated restore. Validate integrity, application usability and elapsed recovery time against the recovery objective. A successful backup job alone leaves restoration unproven. |

Use relevant [CIS Controls](https://www.cisecurity.org/controls/cis-controls-list), platform guidance and the organization's approved baseline. Report each material gap with observed evidence, impact, recommendation, owner and verification method. Distinguish a proposed safeguard from an enforced one.

## Respond to a suspected incident

1. Record time, detection source, affected scope, confidence and immediate risks. Follow the approved escalation path. Prepare a sanitized handoff for the incident lead. Keep facts separate from hypotheses and protect evidence with restricted access and a record of collection and handling.
2. Preserve relevant logs and volatile evidence where safe. Avoid unplanned restarts, cleanup or rotation that could lose evidence, spread impact or lock out responders. Present containment options and business tradeoffs to the authorized lead. Prioritize immediate safety and the approved incident plan.
3. Coordinate authorized containment, remediation and recovery from a trusted state. Verify the control gap is closed, data is intact, legitimate access works and monitoring is healthy before staged return. Watch for recurrence and record decisions, residual risks and follow-up owners. See [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final).

## Verify and reverse authorized changes

Before any approved change, record baseline health, prerequisites, a known-good configuration, recovery access, rollback owner, exact reversal steps and thresholds for stopping. Check that reversal will not restore a known exposure or overwrite newer data. If unsafe, prepare a protected recovery alternative.

Validate policy offline first. Use an isolated rehearsal, then a limited rollout only within the authorized window. Check intended allowed and denied paths with approved fixtures in isolation. Use permitted read-only service health, access and monitoring evidence for live confirmation. Stop on unexpected impact, lost visibility or scope drift. Follow the authorized rollback plan or escalate if reversal exceeds authority. Report actual actions, timestamps, observed results, unverified controls and remaining risks.
