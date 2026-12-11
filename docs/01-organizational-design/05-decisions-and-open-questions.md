# Mission 01 — Decisions and Open Questions

**Status:** Proposed decision record  
**Last updated:** 11 December 2026

## 1. Decision register

### ORG-ADR-001 — Functional hierarchy with project-based teams
**Status:** Recommended; founder approval pending.  
**Decision:** Functional departments provide permanent accountability; project teams provide cross-functional execution.  
**Reason:** Maintains specialist ownership and one formal reporting manager while enabling flexible delivery.  
**Rejected as default:** Flat swarm, pure divisional and dual-reporting matrix.  
**Consequence:** Formal reporting and project assignment are separate relationships.

### ORG-ADR-002 — One primary formal manager
**Status:** Recommended; approval pending.  
**Decision:** One active primary manager per employee, except explicit founder/top-level handling.  
**Reason:** Prevents conflicting instructions and unclear accountability.

### ORG-ADR-003 — Position and employee are separate
**Status:** Recommended; approval pending.  
**Decision:** Position may exist while vacant; employee references a versioned role profile.  
**Reason:** Separates organization design from runtime staffing.

### ORG-ADR-004 — Employee identity and AI runtime are separate
**Status:** Recommended; approval pending.  
**Decision:** Persistent employee record is not tied to a permanently running model process.  
**Reason:** Enables resource-aware scheduling, provider changes and durable identity.

### ORG-ADR-005 — Authority and tool permissions are separate
**Status:** Recommended; approval pending.  
**Decision:** Access is not inferred from title/reporting; use explicit resource/action policies.  
**Reason:** Limits privilege escalation and data exposure.

### ORG-ADR-006 — Department staffing is workload-driven
**Status:** Recommended; approval pending.  
**Decision:** Define role profiles first; instantiate employees in response to workload and capacity.  
**Reason:** Avoids idle agents and unnecessary inference cost.

### ORG-ADR-007 — High-impact actions require human approval
**Status:** Proposed policy baseline; founder approval pending.  
**Decision:** Financial movement, legal commitments, high-impact external communication, destructive actions, elevated security policy changes and human employment decisions require human approval.  
**Reason:** Risk, reversibility and human accountability.

## 2. Open founder questions

| ID | Question | Recommendation |
|---|---|---|
| OQ-01 | Should a CEO be a persistent AI executive from first usable milestone? | Yes, after founder controls and task governance exist |
| OQ-02 | Separate AI identity for every department head initially? | Activate heads only for pilot workflows |
| OQ-03 | Separate Founder and CEO roles? | Yes; founder remains ultimate authority |
| OQ-04 | Keep Legal & Compliance separate? | Yes, to preserve independent risk review |
| OQ-05 | Combine R&D and Product? | Keep responsibilities separate; share project teams |
| OQ-06 | Finance/Operations approval authority? | Only explicitly delegated, low-risk scopes |
| OQ-07 | Initial AI employee count? | Determine from workflow and model-capacity benchmarks |
| OQ-08 | Support human employee records? | Keep extensible; no payroll/employment implementation in initial scope |
| OQ-09 | Multiple companies/subsidiaries? | Start with one company; preserve future company boundary |
| OQ-10 | Can employees propose roles/departments? | Yes, proposals only; authorized human approves structure changes |
| OQ-11 | Can project leads assign outside their department? | Only within charter and delegated scope |
| OQ-12 | Which departments are in the first pilot? | Select after workflow research |

## 3. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Overbuilt org chart | Define role profiles before activating employees |
| Unclear accountability | One task owner, project owner and primary manager |
| Executive bottleneck | Bounded delegation |
| Department silos | Cross-functional projects and service contracts |
| Self-review | Independent review for consequential outputs |
| Uncontrolled autonomy | Permission enforcement and approvals |
| Agent resource overload | Shared scheduler and measured worker pool |
| Historical data loss | Versioning and deactivation, not hard delete |
| Title-based privilege escalation | Separate authorization model |
| Unreliable metrics | Evaluate evidence and accepted outcomes, not activity volume |

## 4. Mission exit checklist

- [x] Compare organizational design alternatives.
- [x] Recommend organizational form.
- [x] Define founder and executive mandates.
- [x] Define eleven department charters.
- [x] Define role and position architecture.
- [x] Separate reporting from project assignment.
- [x] Define delegation and approval principles.
- [x] Define AI employee lifecycle.
- [x] Identify data model requirements.
- [x] Record sources and open decisions.
- [ ] Founder approves structure and key policies.
- [ ] Exact staffing and first pilot department selection approved.

**Mission result:** Research is complete enough to proceed to Mission 02 while keeping founder decisions visible. Recommendations are not approved company policy until the founder accepts them.
