# SH Corporation — Agent Framework Comparison

**Mission:** R02
**Research date:** 11 December 2026
**Status:** Comparative research; no framework selected

## 1. What kind of framework does SH need?

SH Corporation needs more than an agent loop. It needs a way to run bounded AI work while its own corporate system remains responsible for employee identity, reporting hierarchy, permissions, task ownership, approvals, memory scopes, audit records and business state.

The framework should therefore be evaluated for:
- control over state and multi-step execution;
- checkpointing and recovery;
- human approval/pause/resume;
- model provider compatibility, especially local inference;
- tool integration and middleware;
- observability and testability;
- maturity, license and API stability;
- dependency and operational footprint.

A framework's built-in role/team abstraction must not become the source of truth for SH's corporate org chart.

## 2. Candidate comparison

| Candidate | Core abstraction | Strengths relevant to SH | Concerns / trade-offs | Preliminary fit |
|---|---|---|---|---|
| LangGraph | Stateful graph runtime | Low-level control flow; deterministic and agentic nodes; persistence/checkpoints; interrupts; Postgres checkpoint support; supervisor/swarm patterns available separately | More orchestration design owned by SH; some higher-level products are commercial/hosted, but core OSS runtime can be used independently | **Leading POC candidate** |
| Microsoft Agent Framework | Agents, harnesses and graph workflows | Provider/model clients; sessions/context providers; middleware; MCP; graph workflows, checkpointing and human-in-loop; documented Ollama connector | Package maturity varies; current Python package lifecycle marks core/orchestrations released but Ollama connector beta; must validate connector/model compatibility | **Strong alternative / benchmark** |
| CrewAI | Role-based agents, Crews and Flows | High-level role/task abstraction; flows for deterministic routing; persistent memory; guardrails and human-in-loop | More opinionated; need to inspect exact persistence and local-model behavior; keep corporate identity outside framework; Enterprise platform features must not be confused with OSS core | Useful prototype candidate; not default yet |
| AG2 v1 | Async-first agents and composable harness | Async API; tools/toolkits; handoffs and subtask delegation; middleware; persistent history/streams via external backends; Ollama provider support listed | v1 APIs differ from AutoGen Classic; more flexible multi-agent conversations can encourage unconstrained interactions if not bounded | Strong alternative for async agent execution |
| OpenAI Agents SDK | Agent + Runner, handoffs, tools and guardrails | Small primitives; Python-first; tracing; sessions; human-in-loop; sandbox-agent concepts | Defaults to OpenAI Responses API for OpenAI models; evaluate provider abstraction/local endpoint compatibility and cost/privacy path carefully | Secondary candidate, not local-first default |
| Letta | Stateful agent server and memory-centric agent model | Self-hosted local backend option; persistent agent state and MemFS; supports connection to Ollama/LM Studio/llama.cpp | Inference localness depends on separately selected provider; brings its own agent/memory model; risk of duplicating SH employee/task/memory domain | Valuable reference and optional specialist evaluation |

## 3. Detailed observations

### 3.1 LangGraph

LangGraph describes itself as a low-level orchestration runtime for long-running, stateful agents. Its graph model combines shared state, nodes and edges; deterministic functions and model-driven steps can coexist. Documentation emphasizes persistence, durable execution, human-in-the-loop interrupts, streaming and memory. The reference includes PostgreSQL-backed checkpoint and store implementations.

**Where it fits:** Business workflows that must pause for approval, survive service interruption, branch deterministically, retry selected steps and retain a state history.

**What SH still owns:** Employee registry, task database, permission service, tool broker, model routing policy, department data and business approval records. A workflow checkpoint is not a substitute for authoritative corporate records.

### 3.2 Microsoft Agent Framework

Current documentation organizes capabilities around agents, a harness, workflows and integrations. It provides sessions for state, context providers for memory, middleware for intercepting actions, MCP clients and graph-based workflows with checkpointing/human-in-the-loop features.

The current Python package status register distinguishes stable and beta packages. At research time, the root package and core/orchestrations are listed as released; the Ollama integration is beta. That makes the framework credible and particularly relevant for Microsoft-oriented development, but it should be benchmarked rather than treated as fully uniform in maturity.

**Where it fits:** A unified agent-plus-workflow programming model with useful integrations and an Ollama connector.

**What to test:** model tool-call support through the Ollama connector; pause/resume and checkpoint durability; provider-specific features; dependency footprint; API changes across packages.

### 3.3 CrewAI

CrewAI exposes agents, crews and flows. Current documentation describes structured flows, persistent memory, tools, knowledge, guardrails and human-in-the-loop. This can help build a quick role/task-oriented proof of concept.

**Where it fits:** Rapidly expressing a specialist crew and a business process.

**What to test:** how much runtime behavior is hidden behind the abstraction; persistence and state recovery; local model compatibility; separation from SH's own organization and permission model; exact boundary between open-source framework and paid platform.

### 3.4 AG2

AG2 v1 documentation describes an async-first API, agent harness, context assembly, persistent knowledge, delegation, middleware, token limits, history management and persistent backends such as Redis. Current AG2 is not a drop-in replacement for old AutoGen Classic; migration requires attention to the new `ag2` API and Classic package boundary.

**Where it fits:** Async agent execution and composable multi-agent collaboration.

**What to test:** provider-specific tool calling under local inference, orchestration determinism, testability and whether it causes unnecessary multi-agent chat for workflows better represented explicitly.

### 3.5 OpenAI Agents SDK

The SDK keeps a small set of primitives: agents, tools, handoffs and guardrails, with tracing, sessions, human-in-the-loop and sandbox agent support. Its documentation states that it uses the Responses API by default for OpenAI models.

**Where it fits:** A compact agent harness if model/provider compatibility meets requirements.

**What to test:** whether the desired local model endpoint is supported cleanly and without assuming an OpenAI-hosted inference path; compare its execution semantics with the selected local runtime.

### 3.6 Letta

Letta supports local and remote backends for agent state. Its documentation explicitly distinguishes local state from model inference: inference follows the provider selected, and local inference requires connecting Ollama, LM Studio or llama.cpp.

**Where it fits:** Studying persistent agent identity/memory, MemFS and agent sessions; perhaps a specialist resident coding agent.

**Concern:** SH should avoid two competing corporate identities, task registries or memory authorities. If used, Letta must be behind the SH employee adapter and not own the company org chart.

## 4. Recommendation: thin SH contract + one orchestration runtime

Do not build the product directly around a framework's employee or crew abstractions. Define SH contracts first, then adapt the selected framework behind them.

Proposed contract interfaces:
- `EmployeeResolver`: resolves employee identity, role version and status.
- `RunAuthorizer`: validates assigned task, delegation and policy scope.
- `ContextBuilder`: constructs scoped run context and memory references.
- `ModelGateway`: routes requests to permitted model deployments.
- `ToolBroker`: authorizes, dispatches and records each tool call.
- `WorkflowAdapter`: starts, checkpoints, resumes, cancels and reports workflow runs.
- `RunRecorder`: records run state, evidence, errors and metrics.
- `CompletionVerifier`: evaluates artifacts against acceptance criteria.

These are conceptual boundaries, not frozen API definitions.

## 5. Proof-of-concept comparison plan

Implement the same 3 scenarios using LangGraph and Microsoft Agent Framework. CrewAI or AG2 can be added as a third candidate only if the first two expose unresolved trade-offs.

| Scenario | Required behavior | Measurements |
|---|---|---|
| Research analyst | Gather sources, produce structured evidence table and report | Source accuracy, schema validity, completion quality, latency, memory |
| Approval-gated operation | Prepare a sensitive action, pause, await human decision, resume or reject | State durability, correct pause, no action before approval, audit quality |
| Two-specialist delivery | Planner assigns subtasks, specialist workers return artifacts, independent reviewer checks | Delegation accuracy, isolation, duplicate work, reviewer detection, total cost/time |

Inject worker restart, provider timeout, malformed tool output, prompt injection in retrieved content and revoked permission. The system should fail closed and recover only from valid checkpoints.

## 6. Candidate selection gates

A framework cannot be selected unless it demonstrates:
- reliable local model interaction with the required tool format;
- bounded and inspectable execution;
- pause/resume at an approval point;
- persistence/recovery after process restart;
- no ability to bypass the external SH tool broker;
- useful traces and test hooks;
- acceptable dependency and runtime footprint;
- acceptable licence and maintenance posture.

## 7. Current recommendation status

- **Leading candidate for POC:** LangGraph.
- **Required alternative POC:** Microsoft Agent Framework.
- **Additional candidates:** AG2 and CrewAI if results warrant broader comparison.
- **Reference/optional agent platform:** Letta.
- **Secondary candidate:** OpenAI Agents SDK, subject to local provider compatibility.

No framework is approved as the final production runtime. A documented benchmark and dependency review are required first.
