# SH Corporation — Vision and Scope

**Document status:** Baseline  
**Project type:** Greenfield  
**Architecture status:** Not frozen

## 1. Vision

Build a persistent, founder-led, local-first AI company operating system. The system represents a structured organization and coordinates AI employees to perform useful work across business departments.

The founder gives objectives. Executives interpret and coordinate them. Departments plan and execute responsibilities. Employees produce outputs. Reviewers inspect deliverables. The system records decisions, evidence, approvals and outcomes.

## 2. Product definition

SH Corporation is not only a chatbot, collection of independent agents, task board, animated office, workflow engine or conventional HR/ERP installation. It is an integrated operating system combining:

1. Corporate structure and governance.
2. Persistent workforce identities.
3. AI reasoning and specialist capabilities.
4. Project, task and workflow execution.
5. Communication and collaboration.
6. Institutional memory and knowledge.
7. Tool access and execution environments.
8. Quality control and evidence.
9. Observability and operational recovery.
10. Founder-facing command and visualization.

## 3. Founder relationship

The human founder is the highest authority in the application. AI executives may coordinate delegated work but cannot override founder policies, expand their own permissions or approve actions reserved for the founder.

The founder interface must expose company status, objectives, executive and department reports, employee directory and reporting lines, tasks and projects, messages and meeting records, deliverables and verification evidence, pending approvals, risks, incidents, audit history and emergency pause/stop controls.

## 4. Core product outcomes

A successful system should be able to:

- accept a natural-language business objective;
- transform it into structured goals, projects and tasks;
- identify accountable owners and dependencies;
- assign work to appropriate employees;
- execute tool-supported tasks within permissions;
- let employees request information and collaborate;
- preserve progress across service restarts;
- validate deliverables against acceptance criteria;
- escalate blockers, uncertainty and consequential actions;
- present evidence-backed results to the founder.

## 5. Known constraints

- Greenfield repository; no starter kit is assumed.
- Intended development environment: Windows 11, WSL2 Ubuntu and Docker Desktop.
- Known system memory: 16 GB RAM.
- Local-first operation and no recurring cloud expenditure are preferred.
- The system should remain useful when hosted model services are unavailable.
- Paid APIs, cloud services and third-party subscriptions must be optional and cost-transparent.
- CPU, GPU, VRAM, disk capacity and real inference throughput must be measured before choosing models or concurrency limits.

## 6. Product principles

1. **Reality over simulation:** Visible activity must correspond to actual events.
2. **Authority before autonomy:** Employees act only within explicit permissions.
3. **One source of truth:** Important business records have authoritative owners.
4. **Persistent identity, ephemeral execution:** An employee exists independently of a model process.
5. **Human accountability:** AI recommendations do not transfer legal or moral accountability away from responsible humans.
6. **Evidence-backed completion:** A completion claim requires the expected artifact or verification evidence.
7. **Least privilege:** Employees receive only the tools and data needed for assigned responsibilities.
8. **Modular growth:** Departments and capabilities can be added without rewriting the whole system.
9. **Local-first by default:** Data and inference remain locally controlled where practical.
10. **Deterministic code first:** Use ordinary software for calculations, authorization, scheduling and state transitions; use LLMs where language understanding and reasoning are genuinely useful.

## 7. Initial scope

### Included in the target product

- simulated corporate organization;
- AI employee identities and profiles;
- executive and department coordination;
- task, project and workflow management;
- internal communication;
- company memory and artifacts;
- controlled tools and automation;
- founder dashboard and virtual office;
- governance, approval and audit functions.

### Not automatically authorized

- real financial transactions;
- legal representation or binding legal commitments;
- autonomous hiring or dismissal of human employees;
- public publishing or external communication without configured approval;
- production infrastructure changes outside an approved environment;
- unrestricted internet, terminal or filesystem access.

## 8. Definition of success

End-to-end scenarios must demonstrate objective decomposition, correct assignment and ownership, bounded execution, recoverability, collaboration, review and evidence, appropriate approvals, traceable decisions and useful final deliverables.

A visually impressive office without real underlying work does not satisfy the vision.
