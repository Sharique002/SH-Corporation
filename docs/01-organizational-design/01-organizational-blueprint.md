# SH Corporation — Organizational Blueprint

**Mission:** R01 — Corporate Structure and Organizational Design  
**Status:** Research dossier; recommendation provisional pending founder approval  
**Version:** 1.0  
**Research date:** 11 December 2026

## 1. Executive recommendation

Adopt a **functional hierarchy with project-based cross-functional teams**.

This model combines specialist ownership within permanent departments with temporary cross-department teams for company objectives. Each employee has one formal reporting manager. A project may appoint a temporary lead, but that assignment does not change the employee's formal reporting line.

Do not begin with a large, rigid, fully staffed organization. Define departments, positions, role templates and authority first. Activate employees according to actual workload, verification needs and measured local compute capacity.

This is a reasoned design recommendation, not an empirically proven optimum for SH Corporation.

## 2. Research scope

This mission covers organizational structure, founder and executive roles, department ownership, managers and employees, reporting versus project assignment, job profiles, delegation, lifecycle, accountability and the organizational data model. It does not select the AI framework, model, database, queue or frontend.

## 3. Design principles

1. **Strategy-to-structure alignment:** organize around business outcomes, not around available agents or tools.
2. **Single formal manager:** one primary reporting manager per active employee.
3. **Clear accountability:** one accountable department head, one project owner and one responsible task owner.
4. **Separation of duties:** consequential work should receive independent review.
5. **Authority is not inferred from title:** permissions are explicit policies and scopes.
6. **Persistent identity:** an employee record exists independently of a model session or worker process.
7. **Modular organization:** departments and roles can change through versioned, auditable updates.
8. **Human accountability:** sensitive decisions remain subject to human review and applicable policy.

## 4. Structure options compared

| Structure | Advantages | Risks / limitations | SH assessment |
|---|---|---|---|
| Functional | Specialist depth, clear ownership, simple reporting | Department silos | Strong foundation |
| Divisional | End-to-end focus by product/customer/region | Duplicates specialist capabilities and management | Premature for one initial company |
| Matrix | Flexible resource sharing | Dual authority and priority conflicts | Avoid dual formal reporting; use project leads |
| Network/team-based | Adaptable collaboration | Requires strong coordination and accountability | Useful as execution layer |
| Flat agent swarm | Flexible agent interaction | Weak authority, auditability and accountability | Reject as corporate operating model |
| Functional + project teams | Stable ownership plus cross-functional delivery | Needs explicit project authority rules | **Recommended** |

SHRM's organizational design guidance treats design as more than an org chart: it includes how work is grouped, who makes decisions, how information flows, coordination, accountability, people systems and technology. It identifies functional, divisional, matrix and network-based structures. See the source register.

## 5. Proposed top-level organization

```text
FOUNDER / CHAIRMAN
└── CEO / CHIEF EXECUTIVE
    ├── CTO — Technology & Engineering
    ├── COO — Operations & Project Management
    ├── CFO — Finance & Accounting
    ├── CPO — Product Management
    ├── CMO — Marketing
    ├── CRO / CBO — Sales & Business Development
    ├── CHRO — Human Resources
    ├── Head of Research & Development
    ├── Head of Customer Support
    └── General Counsel / Compliance Lead
```

This is a target logical structure, not a requirement to instantiate ten executive AI agents at launch. At initial scale, approved portfolios may be combined in one executive identity when workload is small and independence requirements are not compromised. Position and employee records must remain separate.

Founder may choose to appoint a CEO as the executive coordinator. The CEO never supersedes founder authority.

## 6. Executive mandates

### Founder / Chairman
**Purpose:** Set vision, approve corporate policy and retain ultimate authority.

Responsibilities: define strategy and objectives; appoint/remove executives; approve company-wide policy, risk appetite and autonomy boundaries; approve reserved high-impact actions; review performance and critical incidents; pause or stop autonomous operations.

### CEO
**Purpose:** Coordinate execution of founder-approved strategy.

Responsibilities: translate objectives into initiatives; coordinate executives; resolve cross-department conflicts; review plans and performance; monitor delivery and resources; escalate decisions outside delegated authority; report to founder.

Cannot change founder policies, grant itself permissions or approve founder-reserved actions.

### CTO — Technology & Engineering
Owns technology strategy, architecture, engineering standards, software delivery, testing, technical security coordination, reliability and release readiness.

### COO — Operations & Project Management
Owns company-wide project/portfolio operations, workload and dependency coordination, operational processes, delivery reporting and incident coordination.

### CFO — Finance & Accounting
Owns budgets, financial plans, cost allocation, financial reporting, reconciliations and financial controls. AI preparation does not authorize money movement.

### CPO — Product Management
Owns product discovery, requirements, prioritization, roadmap, acceptance criteria and coordination between users, research and engineering.

### CMO — Marketing
Owns brand, positioning, content strategy, campaign planning and marketing analytics. Public publishing and paid campaigns require approval.

### CRO / CBO — Sales & Business Development
Owns opportunity research, qualification, pipeline, proposals and partnership development. AI cannot bind the company to an agreement or promise unapproved terms.

### CHRO — Human Resources
Owns organization design, role catalogue, workforce planning, AI employee lifecycle, skills, training and performance administration. Human employment decisions remain human-controlled.

### Head of R&D
Owns research planning, source quality, market/technical investigations, experiments, prototypes and knowledge handoff.

### Head of Customer Support
Owns customer request intake, triage, resolution coordination, service quality, escalation and feedback reporting.

### General Counsel / Compliance Lead
Coordinates legal, contractual, privacy, regulatory and policy risk identification. AI output is not legal representation or qualified legal advice; consequential legal conclusions and filings require qualified human review.

## 7. Eleven functional departments

1. Executive Office
2. Technology & Engineering
3. Research & Development
4. Product Management
5. Marketing
6. Sales & Business Development
7. Finance & Accounting
8. Human Resources
9. Operations & Project Management
10. Customer Support
11. Legal & Compliance

Department charters, service boundaries, inputs, outputs and KPIs are in `02-department-charters.md`.

## 8. Formal reporting versus project assignment

### Formal reporting
- exactly one primary manager at a time, except explicitly modelled top-level founder handling;
- stable relationship for role oversight, capacity and performance process;
- changes require authorization and preserve history.

### Project assignment
- employee may contribute to several projects if capacity and policy allow;
- each project has one accountable owner;
- each task has one responsible owner;
- temporary project lead coordinates assigned work;
- project assignment does not change formal manager;
- priority conflicts escalate to formal manager and project owner, with COO/CEO coordination where needed.

This preserves cross-functional flexibility without creating ambiguous dual reporting.

## 9. Role architecture

Keep these concepts separate:

- **Department:** functional unit.
- **Position:** approved organizational seat.
- **Designation:** readable job title.
- **Role profile:** purpose, responsibilities, competencies, outputs and boundaries.
- **Employee:** persistent human or AI identity.
- **Agent profile:** AI-specific model, prompt, skills, memory and tool configuration.
- **Reporting relationship:** formal manager relation.
- **Project assignment:** temporary delivery participation.
- **Permission grant:** explicit authorization to resources and actions.

A position can exist while vacant. One role profile can be used by multiple employees. Job title must never be treated as a security permission.

## 10. Department operating contract

Each department charter must define: mission/scope; accountable head; role profiles; responsibilities and exclusions; inputs; standard workflows; tools/data access; output artifacts; quality/review rules; escalation; cross-department dependencies; KPIs/service expectations; permissions/approvals; and records/audit requirements.

## 11. AI employee lifecycle

```text
PROPOSED -> CONFIGURED -> VALIDATED -> ACTIVE <-> IDLE
                                     |        |
                                     v        v
                                  BLOCKED  SUSPENDED
                                     |        |
                                     +--> RECOVERY / REVIEW
                                                |
                                           ACTIVE / RETIRED
```

Create a persistent ID; assign department, position and formal manager; attach a versioned role profile; configure an agent profile and allowed tools; validate permissions and model compatibility; activate only after checks; record work and reviews; suspend on policy violation; retire access and scheduled work while preserving audit history.

## 12. Performance and accountability

Do not evaluate an AI employee by message count, token count or apparent office activity. Measure accepted task outcomes, deliverable quality, independent review pass rate, rework/defect rate, timeliness against agreed estimates, tool failure/recovery, policy violations, resource cost per accepted outcome and meaningful stakeholder feedback.

Manager is accountable for assignment and oversight. Task owner is accountable for delivery. Reviewer is accountable for review quality. System records actual actors and evidence.

## 13. Organization change management

Version and audit department creation/deactivation, manager changes, appointments, role changes, permission changes, project assignments and employee retirement. Each change records previous/new state, reason, requester, approver, effective time, affected work and migration/reassignment plan.

Do not hard-delete departments or employees referenced by historical records. Deactivate/retire and retain references.

## 14. Organizational data model requirements

| Entity | Purpose |
|---|---|
| Company | Logical company boundary |
| Department | Functional unit; may have parent department |
| Position | Approved organizational seat |
| RoleProfile | Job purpose, responsibilities and competencies |
| Employee | Persistent human/AI identity |
| AgentProfile | AI runtime configuration reference |
| ReportingRelationship | Effective-dated formal manager relation |
| ProjectAssignment | Temporary cross-functional participation |
| Skill / Competency | Capability and validated evidence |
| PermissionGrant | Resource/action-scoped authorization |
| OrganizationChange | Versioned structural change |
| PerformanceReview | Review result and supporting evidence |
| Delegation | Time- and scope-bounded authority transfer |

Constraints to investigate in schema design: prevent reporting cycles; enforce at most one active primary manager; validate manager and employee status; preserve history; separate employee identity from login and agent runtime; separate position authority from tool permission; support multiple project assignments without multiple primary managers.

## 15. Recommendation

Adopt a functional hierarchy with project-based teams, clear executive portfolios, one primary manager, explicit role profiles, separate employee and agent runtime identities, versioned organizational changes, and independent permissions.

Avoid a flat swarm as the company structure, default dual reporting, fixed large headcount before workload evidence, title-based privilege, hard deletion of historical identities and activity-based employee performance metrics.

## 16. Mission 01 exit criteria

- [x] Compare organizational structure alternatives.
- [x] Recommend organizational form.
- [x] Define founder and executive mandates.
- [x] Define eleven department scopes.
- [x] Separate reporting from project assignment.
- [x] Define role/position architecture.
- [x] Define AI employee lifecycle.
- [x] Identify organizational data requirements.
- [x] Record authority principles and open questions.
- [ ] Founder approves final organizational model.
- [ ] Exact staffing and first pilot department selection approved.

**Mission result:** Research dossier is ready for founder review and can inform Mission 02. It is not authorization to begin implementation.
