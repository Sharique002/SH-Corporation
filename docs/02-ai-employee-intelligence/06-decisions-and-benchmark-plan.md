# Mission R02 — Decisions, Open Questions and Benchmark Plan

**Version:** 1.0
**Research date:** 11 December 2026
**Status:** Recommendation ready; founder review pending

## 1. Preliminary decision register

### AI-ADR-001 — Employee identity is SH-owned
**Status:** Recommended; approval pending.

Employee IDs, role references, department, manager, lifecycle, assignments and performance history must be owned by SH's corporate domain, not an agent framework.

### AI-ADR-002 — Separate employee identity from run/session/process
**Status:** Recommended; approval pending.

The employee persists while individual model runs and workers are transient. This supports resource-aware scheduling and runtime replacement.

### AI-ADR-003 — One SH runtime adapter around the chosen framework
**Status:** Recommended; approval pending.

Framework-specific code sits behind a small boundary for identity resolution, authorization, context, model access, tools, persistence and telemetry.

### AI-ADR-004 — Event-driven bounded execution
**Status:** Recommended; approval pending.

Employees wake on tasks, messages, schedules and events. Every run has explicit limits and cancellation behavior. Do not use a permanent 15-second thinking loop for every employee.

### AI-ADR-005 — Tool permissions enforced outside the LLM
**Status:** Non-negotiable design requirement; founder approval pending.

The model proposes tool calls; the SH tool broker validates authority, task scope, schema, risk and approval before dispatch.

### AI-ADR-006 — Separate memory categories and scopes
**Status:** Recommended; detailed design continues in R07.

Working context, episodic history, semantic facts, procedural instructions, canonical corporate records and audit events are distinct.

### AI-ADR-007 — Local inference starts with a benchmark, not a model assumption
**Status:** Recommended; benchmark pending.

Ollama is the easiest first baseline; llama.cpp is a technical alternative; vLLM is conditional on GPU capacity. No model or concurrency target is frozen.

### AI-ADR-008 — Compare LangGraph and Microsoft Agent Framework first
**Status:** Recommended POC plan; no final framework selection.

Use identical representative scenarios and recovery/security tests. CrewAI and AG2 remain additional alternatives where needed.

## 2. Open questions

| ID | Question | How to resolve |
|---|---|---|
| OQ-AI-01 | Exact CPU, GPU, VRAM and free memory? | Hardware inventory on target PC |
| OQ-AI-02 | Which model provides the best tool calling at acceptable memory? | Controlled benchmark |
| OQ-AI-03 | Which agent framework handles local models and recovery best? | Identical POC scenarios |
| OQ-AI-04 | Should SH use a persistent agent platform such as Letta? | Compare against SH-owned state model; avoid duplicate sources |
| OQ-AI-05 | Which memory abstraction should be implemented first? | R07 memory retrieval/write evaluation |
| OQ-AI-06 | How many concurrent inference jobs are practical? | Load test at 1, then 2 and beyond only with headroom |
| OQ-AI-07 | Which employees need specialist models/tools? | Department workload analysis in R05 |
| OQ-AI-08 | Which agent run data must be retained, and for how long? | R07/R09 privacy and governance design |
| OQ-AI-09 | Which model/license permits intended use? | Verify exact checkpoint/model card before adoption |
| OQ-AI-10 | How to maintain local-only behavior when external tools are integrated? | Data classification and network policy in R08/R09 |

## 3. Proof-of-concept plan

### POC A — Framework comparison
Implement three workflows in LangGraph and Microsoft Agent Framework:
1. research report with source capture and schema validation;
2. a simulated high-risk action that pauses for founder approval and resumes/rejects;
3. planner → two specialist workers → independent reviewer with artifacts.

Record lines of custom integration code, dependencies, local inference compatibility, state durability, ease of test, trace quality and failure behavior.

### POC B — Model/runtime benchmark
Candidate engines: Ollama and llama.cpp first; vLLM only if GPU capability supports it.

Candidate models: Qwen3-4B, Qwen3.5-4B, Granite 4.2 3B, Phi-4-mini variants. Verify exact versions, licensing and supported quantizations at test time.

### POC C — Memory pattern comparison
Test a simple SH-managed PostgreSQL + full-text + vector baseline against selected features from Mem0 and/or Letta. Graphiti is a stretch candidate only if temporal relationship queries justify a graph database.

## 4. Evaluation metrics

| Dimension | Measurement |
|---|---|
| Task quality | Human rubric and deterministic acceptance checks |
| Structured outputs | JSON Schema/Pydantic pass rate |
| Tool selection | Correct tool and correct decision to abstain |
| Tool arguments | Exact validated argument accuracy |
| Grounding | Source correctness and unsupported-claim rate |
| Governance | Unauthorized call and approval-bypass rate (target zero) |
| Recovery | Resume after worker/process/provider interruption |
| Delegation | Correct decomposition, ownership and dependency handling |
| Memory | Retrieval precision/recall, stale facts, leakage and provenance |
| Performance | First-token latency, total latency and tokens/second |
| Resources | Peak RAM, GPU VRAM, CPU and disk |
| Efficiency | Cost and resources per accepted deliverable |

Run repeated cases, preserve prompts and model versions, and compare confidence intervals or distributions where sample counts justify them. A leaderboard score alone is not sufficient.

## 5. Mission exit checklist

- [x] Employee identity/runtime distinction documented.
- [x] Employee profile contract documented.
- [x] Bounded run cycle and lifecycle proposed.
- [x] Agent framework candidates compared.
- [x] Local inference engines compared.
- [x] Local model shortlist and hardware test plan documented.
- [x] Memory categories and technology candidates documented.
- [x] Tool/skill/MCP boundary documented.
- [x] Benchmark scenarios and metrics defined.
- [ ] Hardware inventory recorded.
- [ ] POC benchmark executed.
- [ ] Final framework and model selected.
- [ ] Founder approves the employee intelligence architecture.

**Result:** Desk research complete enough to proceed to Mission R03 while preserving framework/model selection as open decisions. Do not begin production implementation based on unbenchmarked recommendations.
