# SH Corporation — Authority, Delegation and Governance

**Status:** Proposed policy baseline  
**Approval authority:** Founder

## 1. Governance objectives

Prevent ambiguous authority, privilege escalation, self-approval, unauthorized external actions and loss of accountability.

Authority is separate from reporting hierarchy, task ownership, tool capability, model reasoning and project coordination. A manager's position does not grant unrestricted access.

## 2. Authority bands

- **A0 — Founder reserved:** foundational company policy, system-wide authority, material external commitments, financial movement, security policy and emergency recovery.
- **A1 — Executive delegated:** company or portfolio decisions within founder-approved strategy, budget and policy.
- **A2 — Department management:** department planning, work assignment and routine prioritization within scope.
- **A3 — Project coordination:** coordination of tasks and dependencies within a project charter.
- **A4 — Employee execution:** assigned work using explicitly granted tools, data and resources.

These are conceptual bands. Implementation must use explicit action/resource policies, not hierarchy integers alone.

## 3. Default decision matrix

| Action | Default authority |
|---|---|
| Draft internal report | Employee |
| Conduct approved internal research | Employee |
| Create draft task/subtask | Manager or delegated agent |
| Assign task within department | Department head/authorized manager |
| Reprioritize cross-department portfolio | COO/CEO within policy |
| Change company strategy | Founder |
| Change department charter | Founder or expressly delegated executive, with audit |
| Change employee reporting line | HR proposal + CEO approval; founder approval for executives |
| Change employee tool permissions | Authorized policy administrator; founder approval for elevated scopes |
| Run tests in approved sandbox | Authorized employee |
| Merge/release protected production changes | Independent review plus authorized release approval |
| Send external message | Approval according to channel/risk policy |
| Publish public content | Human approval initially |
| Execute financial transaction | Human approval; AI may prepare records |
| Sign contract/legal commitment | Qualified human authority |
| Delete critical records | Human approval and recovery checks |
| Disable emergency controls | Founder-only, with safeguards |

## 4. Separation of duties

For critical/high-impact work, creator and reviewer are different identities; reviewer has relevant competence; approver has explicit authority; reviewed artifact/version is preserved; approval binds to exact action and scope; material changes invalidate approval. If independent review is unavailable, escalate or remain blocked—do not silently waive controls.

## 5. Delegation contract

Record delegator, delegate, objective/deliverables, allowed actions/tools, data/resource scope, deadline/expiry, budget/compute envelope, prohibited actions, reporting expectations, revocation conditions and audit reference.

Delegation is bounded and revocable. A delegate cannot re-delegate founder-reserved authority.

## 6. Project governance

- One accountable project owner.
- Defined charter and acceptance criteria.
- One responsible owner per task; multiple contributors allowed.
- Formal manager remains responsible for employee capacity and role oversight.
- Project lead coordinates project work, not HR authority.
- Priority conflicts escalate to formal manager and COO/CEO.

## 7. Approval workflow

Proposed states:

`DRAFT → SUBMITTED → POLICY_CHECK → PENDING_APPROVAL → APPROVED/REJECTED → EXECUTING → VERIFIED → CLOSED`

Additional states: EXPIRED, CANCELLED, BLOCKED, REQUIRES_REVISION and REVOKED.

Approval record includes requester, approver, exact action/parameters or artifact hash, risk class, policy basis, decision/comments, timestamp, expiry and execution result. Approval cannot be reused for a materially different action.

## 8. AI autonomy bands

- **L0 Manual:** execute only after explicit instruction/confirmation.
- **L1 Advisory:** research and recommend, no external side effects.
- **L2 Task autonomy:** execute reversible tasks within approved scope.
- **L3 Bounded autonomy:** plan and execute multi-step tasks within a defined charter and resource/tool limits.
- **L4 Reserved-action approval:** pause for human authorization before sensitive or consequential actions.

L4 is not a higher AI permission; it is an approval gate. Risk policy can require human approval regardless of seniority.

## 9. Security principles

Deny by default; least privilege; resource-scoped grants; separate identity, role and permission; validate tool arguments outside the model; isolate untrusted code/files; protect credentials; restrict network egress; audit tool invocations/outcomes; limit worker resources; support emergency pause/revoke; defend against prompt injection and malicious inter-agent instructions.

## 10. Emergency control

The founder-facing emergency control should stop new autonomous tasks, pause/cancel queued work under safe cancellation semantics, revoke active tool grants, stop workers where safe, preserve logs/artifacts/state, report in-flight irreversible operations and require explicit authorization to resume.

A stop request must not be represented as reversal of an external operation already issued.

## 11. Governance references

Use the NIST AI Risk Management Framework and OWASP Top 10 for Agentic Applications (2026) as research baselines. This document is a proposed organizational policy, not a security certification. See the source register.
