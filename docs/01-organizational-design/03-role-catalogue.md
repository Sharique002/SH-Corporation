# SH Corporation — Role and Responsibility Catalogue

**Status:** Initial role architecture  
**Purpose:** Define roles independently from individual employee instances.

## 1. Role architecture

- **Department:** functional unit responsible for a business capability.
- **Position:** approved seat in the organization.
- **Designation:** readable job title.
- **Role profile:** purpose, responsibilities, outputs, skills and boundaries.
- **Employee:** persistent human or AI workforce identity.
- **Agent profile:** AI execution configuration attached to an AI employee.
- **Reporting relationship:** formal manager line.
- **Project assignment:** temporary delivery participation.
- **Permission grant:** explicit resource/action authorization.

A job title is not a security role.

## 2. Executive role catalogue

| Role ID | Designation | Reports to | Accountability |
|---|---|---|---|
| EXE-FOUNDER | Founder / Chairman | None | Vision, policy and ultimate authority |
| EXE-CEO | Chief Executive Officer | Founder | Company execution and coordination |
| EXE-CTO | Chief Technology Officer | CEO | Technology & Engineering |
| EXE-COO | Chief Operating Officer | CEO | Operations & Project Management |
| EXE-CFO | Chief Financial Officer | CEO | Finance & Accounting |
| EXE-CPO | Chief Product Officer | CEO | Product Management |
| EXE-CMO | Chief Marketing Officer | CEO | Marketing |
| EXE-CRO | Chief Revenue / Business Development Officer | CEO | Sales & Business Development |
| EXE-CHRO | Chief Human Resources Officer | CEO | Human Resources |
| EXE-RND | Head of Research & Development | CEO | R&D |
| EXE-SUPPORT | Head of Customer Support | CEO | Customer Support |
| EXE-LEGAL | General Counsel / Compliance Lead | CEO | Legal & Compliance |

Founder may elect not to instantiate a CEO in the earliest milestone. Founder remains the top-level authority regardless.

## 3. Candidate specialist role families

### Executive Office
Strategy & Planning Analyst; Executive Operations Coordinator; Corporate Reporting Analyst; Risk & Decision Analyst.

### Technology & Engineering
Software Architect; Backend Engineer; Frontend Engineer; Full-Stack Engineer; AI/Agent Engineer; Data Engineer; QA/Test Engineer; DevOps/Platform Engineer; Application Security Specialist; Technical Writer.

### Research & Development
Research Lead; Market Research Analyst; Technical Research Analyst; Literature Review Analyst; Experimentation Engineer; Prototype Developer; Research Librarian/Knowledge Curator.

### Product Management
Product Manager; Product Analyst; Business Analyst; UX Researcher; UX/UI Designer; Requirements Analyst; Product Operations Coordinator.

### Marketing
Brand Strategist; Content Strategist; Content Writer; SEO Analyst; Campaign Analyst; Social Media Analyst; Marketing Data Analyst.

### Sales & Business Development
Sales Operations Analyst; Lead Research Analyst; Business Development Analyst; Proposal Writer; Partnership Analyst; Account Research Analyst; CRM Coordinator.

### Finance & Accounting
Financial Planning Analyst; Cost Analyst; Management Reporting Analyst; Accounts Reconciliation Analyst; Invoice Processing Assistant; Financial Controls Reviewer.

### Human Resources
Workforce Planning Analyst; Organization Design Analyst; AI Employee Onboarding Coordinator; Skills & Competency Analyst; Learning Coordinator; Performance Review Coordinator; Human HR Specialist (only if a human workforce is introduced).

### Operations & Project Management
Program Manager; Project Manager; Project Coordinator; Resource/Capacity Analyst; Process Improvement Analyst; Risk & Issue Coordinator; Operations Analyst.

### Customer Support
Support Manager; Ticket Triage Agent; Product Support Specialist; Technical Support Specialist; Knowledge Base Editor; Customer Feedback Analyst; Escalation Coordinator.

### Legal & Compliance
Compliance Analyst; Privacy Analyst; Contract Review Assistant; Policy Research Analyst; Vendor Risk Analyst; Legal Operations Coordinator.

These are candidate role profiles, not a directive to create one employee for every title.

## 4. Reusable role profile template

Every role profile records:

| Field | Content |
|---|---|
| Role ID | Stable identifier |
| Title | Human-readable designation |
| Department | Primary functional home |
| Purpose | Why the role exists |
| Reports to | Formal manager position |
| Responsibilities | Specific accountabilities |
| Exclusions | Work outside the role |
| Inputs | Required information and triggers |
| Outputs | Deliverables and formats |
| Competencies | Required knowledge and skills |
| Tools | Allowed tool capability classes |
| Data scope | Information required for work |
| Decision scope | Decisions the role may make |
| Approval requirements | Actions requiring review |
| KPIs | Quality, timeliness and outcome measures |
| Review method | Independent verification method |
| Version | Profile version and effective date |

## 5. AI employee profile

An AI employee record should reference its role profile rather than duplicate it. It needs persistent employee ID, display name/status, employee type, department/position, formal manager, role profile version, agent profile reference, allowed tool grants, approved model/provider policy, memory namespace/access policy, assignments/workload, onboarding state and performance/audit references.

Never place API keys, passwords or raw secrets in employee profiles or prompts.

## 6. Skills and competency model

Use a capability taxonomy covering domain knowledge, task capabilities, tool capabilities, communication, review/verification and security sensitivity. A skill record should include ID, description, proficiency or confidence, evaluation evidence, validation date, limitations and known failure modes. Do not infer competence solely from a model name or prompt.

## 7. Position versus headcount

A position is an approved responsibility; employee count is a deployment decision. A role profile may be reused by multiple AI employee identities. An employee may have multiple project assignments, but the workload scheduler decides when the employee is active. Staffing follows workload and hardware benchmarks.

## 8. Role lifecycle

Draft → Reviewed → Approved → Active → Revised or Retired. Every change is versioned. Historical tasks retain the role profile version applicable at assignment time.
