# SH Corporation — AI Employee Intelligence Architecture

**Mission:** R02 — AI Employee Identity and Intelligence
**Version:** 1.0 research dossier
**Research date:** 11 December 2026
**Status:** Recommendation ready; founder review and local benchmarks pending

## 1. Executive summary

SH Corporation should own its **corporate employee domain** and use an agent framework only as an execution/orchestration component. An employee is a durable organizational identity; a model process, conversation, workflow run or worker is temporary execution infrastructure.

Recommended direction:

1. Define a framework-neutral SH employee contract and lifecycle.
2. Keep reporting lines, job role, task ownership, permissions and model configuration as separate records.
3. Use a bounded, event-driven runtime. Employees wake for assigned tasks, messages, approved schedules or events; do not run a permanent think loop for every employee.
4. Execute multi-step business work through explicit, persisted workflows with checkpoints and human approval gates.
5. Put every tool call through an SH-controlled policy broker outside the model.
6. Separate working context, episodic history, semantic knowledge, procedural instructions and canonical company policy.
7. Benchmark local models and inference engines on the actual computer before choosing model size, quantization or worker concurrency.

**Provisional leading orchestration candidate:** LangGraph, because it provides low-level stateful graph orchestration, persistence/checkpoints and interruptible human-in-the-loop execution. **Microsoft Agent Framework is a serious alternative** and should be prototyped alongside it because it offers agents, workflow orchestration, sessions, context providers, middleware and an Ollama integration; however, the current package lifecycle is mixed, with the Ollama connector listed as beta. No final framework decision is made in this mission.

## 2. Scope

This mission covers:
- persistent AI employee identity;
- role instructions and agent profile;
- agent runtime and lifecycle;
- task execution cycle;
- model/provider abstraction and local inference candidates;
- employee working context and memory boundaries;
- tools, skills and MCP integration model;
- scheduling, budgets, retries and recovery;
- delegation and collaboration patterns;
- observability and evaluation requirements.

Not selected here: corporate database schema, final workflow engine, full memory product, tool sandbox implementation, security architecture, final model, department staffing or UI technology. These are linked missions and architecture decisions.

## 3. Core concepts: do not collapse these entities

| Concept | Meaning | Persistence |
|---|---|---|
| Employee | Durable workforce identity, human or AI | Persistent, versioned |
| Position | Approved seat in the organizational structure | Persistent, may be vacant |
| Role profile | Purpose, responsibilities, required skills, boundaries and deliverables | Versioned |
| Agent profile | AI-specific configuration: instructions, model policy, skills and memory policy | Versioned |
| Model deployment | An inference endpoint/model build/quantization | Operational configuration |
| Agent session | A bounded interaction context | Persistent only as needed |
| Agent run | One execution attempt for a task or trigger | Durable run record |
| Workflow instance | Multi-step execution state and checkpoints | Durable |
| Task | Assigned unit of work with owner and acceptance criteria | Durable business record |
| Tool grant | Explicit authorization for a capability/resource/action | Versioned and revocable |
| Memory item | A scoped, provenance-bearing piece of retained knowledge | Governed persistence |
| Project assignment | Temporary participation in a project | Time-bounded record |

An AI employee must continue to exist when no model is loaded. Conversely, a model process must not inherit all the permissions or memory of the employee identity that happened to start it.

## 4. Employee profile contract

Every AI employee should have a stable profile containing at least:

### Organizational identity
- immutable employee ID;
- display name and optional avatar/visual metadata;
- employee type = AI;
- active/suspended/retired status;
- department and position references;
- primary formal manager reference;
- role-profile version;
- approved project assignments.

### Intelligence configuration
- agent-profile ID and version;
- model routing policy (not a hard-coded API key or credential);
- capability/skill references;
- supported input/output modalities;
- context construction policy;
- response schema and validation rules;
- fallback behavior and model limitations.

### Memory and access
- employee memory namespace;
- authorized department/corporate knowledge scopes;
- retention and sensitivity policy;
- allowed tool capability references;
- resource scopes and data-access grants;
- approval policy references.

### Operations
- current workload and active run references;
- task history and deliverable references;
- performance/evaluation history;
- run/resource limits;
- created/updated timestamps and profile version.

**Never store raw API keys, passwords, refresh tokens or other secrets in prompts, agent profiles, memory or Git.** Credentials belong in a separate secret-management mechanism and should be exposed only through narrowly scoped execution adapters.

## 5. Reference architecture

```text
Corporate Domain (SH-owned)
  Employee Registry ─ Role Profiles ─ Reporting / Project Assignments
       │
       ▼
Task & Event Scheduler
       │ chooses an employee identity and a bounded run
       ▼
SH Agent Runtime Adapter
  - loads identity + role/agent profile versions
  - builds scoped context
  - obtains task-specific grants
  - enforces turn/time/token/tool budgets
       │
       ├── Model Gateway ── Ollama / llama.cpp / optional other provider
       │
       ├── Workflow Runtime ── LangGraph or Microsoft Agent Framework
       │
       ├── Tool Broker ── native SH tools / MCP adapters / sandbox jobs
       │
       ├── Memory Service ── working / episodic / semantic / procedural
       │
       └── Observability ── runs, traces, tool events, metrics, audit events
       │
       ▼
Deliverable + Evidence + Review + Task State
```

The SH runtime adapter is a boundary, not a requirement to build a new LLM framework. Its purpose is to make employee identity, corporate permissions, task contracts, model routing and audit semantics independent from the chosen orchestration library.

## 6. Bounded agent execution cycle

1. **Trigger:** scheduler receives a task assignment, message, approved schedule or event.
2. **Resolve identity:** load employee, role and agent profile versions; ensure employee is active.
3. **Authorize run:** verify that task is within the employee's role, project and delegated scope.
4. **Construct context:** load only necessary task data, recent run history and permitted memories.
5. **Plan:** create a structured plan with deliverables, dependencies, tool needs and uncertainty.
6. **Validate plan:** deterministic policy code checks scope, risk, resource budgets and approval requirements.
7. **Execute step:** model may request a registered tool; tool broker reauthorizes each call.
8. **Record:** save input/output references, tool arguments/results, state changes and checkpoint.
9. **Repeat within limits:** stop at completion, approval pause, budget limit, repeated failure or escalation condition.
10. **Verify:** an independent reviewer or deterministic validation checks acceptance criteria.
11. **Close or escalate:** persist artifact, evidence, status, lessons and the report to the task owner/manager.

The model's statement that a task is complete is not completion evidence. The runtime must verify expected artifacts and acceptance checks.

## 7. Runtime state machine

Employee lifecycle and run lifecycle are separate.

### Employee lifecycle

```text
PROPOSED → CONFIGURED → VALIDATED → ACTIVE
                                  ├── IDLE
                                  ├── ASSIGNED
                                  ├── SUSPENDED
                                  └── RETIRED
```

`ACTIVE` is the authorization status; `IDLE` and `ASSIGNED` are operational availability. A persistent employee may be idle while no process is running.

### Run lifecycle

```text
QUEUED → STARTING → RUNNING → VERIFYING → SUCCEEDED
                       │          │
                       ├→ WAITING_APPROVAL → RUNNING
                       ├→ WAITING_INPUT
                       ├→ RETRY_PENDING
                       ├→ BLOCKED
                       ├→ FAILED
                       └→ CANCEL_REQUESTED → CANCELLED
```

A suspended or retired employee cannot receive new runs. Existing runs must be safely paused, cancelled or reassigned with a recorded reason. Do not erase history when an employee is retired.

## 8. Runtime budgets and scheduling

Every run should have explicit limits:
- maximum wall-clock duration;
- maximum model turns/iterations;
- maximum tool calls and per-tool timeout;
- maximum token/context budget where provider reports it;
- maximum retries and backoff policy;
- maximum file size, output size and artifact count;
- memory/CPU/container quota where sandboxed;
- allowed network destinations;
- approval gates and cancellation semantics.

Use a shared worker pool and a scheduler that accounts for priority, dependency readiness, employee availability, model capacity and resource limits. Do not create one continuously running model process per employee. Begin local testing with one active inference request and then benchmark higher concurrency; two simultaneous jobs is a test point, not a promised capacity.

## 9. Delegation and multi-agent collaboration

Recommended pattern:
- manager/executive receives an objective;
- it decomposes the objective into explicit tasks;
- each task has one accountable owner, acceptance criteria, due/priority metadata and scoped grants;
- specialists execute bounded assignments;
- deliverables are returned as artifacts with evidence;
- a distinct reviewer validates work where risk requires it;
- the manager coordinates and escalates unresolved decisions.

Prefer explicit task and message records over free-running group chat. Avoid letting agents delegate indefinitely. Each delegation must include the delegator, delegate, objective, scope, allowed tools, deadline, resource budget, prohibited actions and expiry/revocation conditions. Formal reporting lines from Mission 01 remain unchanged by project assignment.

## 10. Employee specialization

Specialization is a versioned role profile plus demonstrated capabilities, not simply a different personality prompt. A role profile should define:
- mission and responsibilities;
- domain knowledge and capability tags;
- approved skills and tools;
- input and output contracts;
- quality rubric;
- forbidden activities;
- data/memory scopes;
- escalation conditions;
- evaluation suite and validated limitations.

Avoid over-specializing by creating a separate agent for every tiny task. Reuse a role profile where responsibilities are equivalent, while maintaining distinct employee identities and execution histories.

## 11. Preliminary recommendation

Adopt a custom SH-owned employee/identity contract and runtime boundary. Keep orchestration and inference replaceable. Use event-driven bounded execution, persistent run records, explicit task scopes, a tool broker and separate memory service.

For the first technical proof of concept, benchmark LangGraph and Microsoft Agent Framework against the same three workflows: (1) structured internal research with source capture; (2) a multi-step document task that pauses for approval; and (3) a two-specialist task with independent verification. Compare implementation complexity, state recovery, tool integration, local model compatibility, tracing and failure behavior.

No production framework or model is approved by this dossier alone.

## 12. Acceptance criteria for the future implementation

- [ ] An employee remains in the registry while no inference process is running.
- [ ] Employee identity and role/agent profile versions are auditable.
- [ ] One task creates one attributable run record.
- [ ] Every tool invocation is authorized by an external policy layer.
- [ ] A run pauses and resumes without losing state at an approval gate.
- [ ] Runs enforce iteration, time, tool and resource limits.
- [ ] A failed worker can resume from a checkpoint or enter a recoverable state.
- [ ] An employee cannot access another employee's private memory without a grant.
- [ ] A delegated worker receives only the task's scoped permissions.
- [ ] Completion requires artifact/evidence validation.
- [ ] A distinct reviewer can inspect the exact deliverable version.
- [ ] Emergency stop prevents new runs and revokes relevant execution grants.

## 13. Research limitations

This is a desk-research architecture. It does not claim measured performance on the founder's PC, successful local tool use, production reliability or comparative benchmark results. Those require a hardware inventory and controlled proof-of-concept tests in later missions.
