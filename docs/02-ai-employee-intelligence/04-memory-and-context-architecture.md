# SH Corporation — Employee Memory and Context Architecture

**Mission:** R02
**Research date:** 11 December 2026
**Status:** Conceptual architecture; detailed storage design belongs to Mission R07

## 1. Executive summary

Memory must not mean "keep the entire chat forever" or "put every company document into one vector database". SH needs distinct stores and policies for execution state, conversation history, employee memory, department knowledge and canonical corporate facts.

Recommended direction: start with SH-owned memory contracts and a relational/provenance model. Evaluate PostgreSQL full-text search and pgvector as a simple baseline. Study Mem0, Letta and Graphiti for specific patterns, but do not adopt a separate memory platform until retrieval quality and operational benefits justify the added components.

## 2. Memory categories

| Category | Content | Scope | Example |
|---|---|---|---|
| Working context | Current task inputs, recent messages, plan and tool results | One run/session | Current research assignment and its source set |
| Episodic memory | Past tasks, outcomes, failures and lessons | Employee / project / department with policy | Similar earlier deployment failure and resolution |
| Semantic memory | Facts, entities and relationships | Employee / department / company | Approved product facts, department capabilities |
| Procedural memory | Validated instructions and repeatable methods | Role / department / company | Engineering release checklist |
| Canonical corporate records | Approved policies, decisions, roles and organizational facts | Company-controlled | Current approval policy and reporting structure |
| Audit/event history | What actually happened, by whom, when and with what result | System of record | Tool invocation, approval event, task state transition |

Audit events are evidence, not editable agent memory. Working context is bounded and may be discarded after a run once durable outputs and required history are saved.

## 3. Memory scopes and access

Suggested access scopes:
- employee-private;
- task/run-scoped;
- project-shared;
- department-shared;
- company-wide approved;
- restricted/confidential;
- public/reference material.

Retrieval must apply access policy before ranking or injecting content. A model must never receive a document merely because it is semantically similar if the employee lacks access to it.

Project access expires or is reviewed when assignments end. Department transfers must not silently retain access to prior restricted information. Canonical policy is write-protected from ordinary employee memory updates.

## 4. Memory item metadata

Every persisted memory candidate should carry:
- stable memory ID;
- content or structured fact;
- memory category;
- owner/scope/tenant identifiers;
- source artifact, event or message reference;
- provenance and authoring identity;
- created time and last validated time;
- validity/effective dates where applicable;
- confidence/evidence quality;
- sensitivity/classification;
- retention/expiry policy;
- version and supersession/conflict reference;
- approval status for governed knowledge.

Do not turn an LLM-generated statement into a canonical fact without validation and provenance.

## 5. Memory write pipeline

1. Candidate fact or lesson is proposed after a task or interaction.
2. Extract a concise, atomic statement or structured object.
3. Attach source reference and responsible identity.
4. Classify scope, sensitivity and memory category.
5. Check for duplicates, conflicts, staleness and policy restrictions.
6. Validate against source evidence and schema.
7. Route canonical, sensitive or consequential changes for approval.
8. Store approved item with version and effective date.
9. Make it retrievable only to authorized scopes.
10. Support correction, supersession, expiry and audit.

Retrieved memory should be labelled as data with provenance, not inserted as privileged system instructions. Treat untrusted or externally sourced text as untrusted input.

## 6. Context construction at run time

Build the context in a deterministic order:
1. platform safety and immutable runtime rules;
2. employee identity and active role profile;
3. task charter, owner, acceptance criteria and delegated scope;
4. approved department/company policy relevant to the task;
5. relevant project and employee memories, filtered by access;
6. recent run conversation/tool history within budget;
7. current tool definitions and response schemas.

Context should be minimal and task-relevant. Do not dump all employee memories, whole department records or complete company transcripts into every prompt.

## 7. Candidate memory technologies

| Candidate | Useful pattern | Trade-off | SH recommendation |
|---|---|---|---|
| PostgreSQL + full-text search + pgvector | One relational source for scoped facts and metadata; lexical and semantic retrieval | Requires building extraction, ranking, lifecycle and governance | **Baseline to test first** |
| Mem0 | Extracts useful memories from interactions; scopes by user/agent/app/run identifiers; supports metadata and expiration; can sit between application and model | Extraction/updating still needs governance; memory service adds a component and storage/provider choices | Evaluate as an optional extraction/retrieval layer |
| Letta | Stateful agents, memory blocks, archival memory and git-backed MemFS; local backend supported; inference provider selected separately | Its persistent agent model can overlap SH's employee/session/memory domain | Study as design reference; avoid duplicate source of truth |
| Graphiti | Temporal knowledge graph with entities, relationships, validity windows, episode provenance and hybrid retrieval; Apache-2.0 repo | Requires graph database and surrounding ingestion, tenancy and access-control service | Defer until evolving relationships and temporal queries justify graph complexity |
| Framework-native stores | LangGraph Store/checkpoint store or framework context providers | Can be convenient but may couple memory model to runtime framework | Adapter only; SH domain remains authoritative |

## 8. Important distinctions

- Workflow checkpoint = execution state, not long-term memory.
- Chat transcript = conversation history, not necessarily useful memory.
- Embedding = a retrieval representation, not a truth score.
- Similarity = relevance hint, not access permission or factual correctness.
- Agent confidence = model output, not evidence validation.
- Company policy = approved canonical record, not an employee-generated memory.

## 9. Retrieval and memory evaluation

Create evaluation cases for:
- exact fact retrieval;
- semantic paraphrase retrieval;
- conflicting values with different effective dates;
- stale memory expiry;
- employee-private memory isolation;
- department and project boundaries;
- prompt injection inside retrieved data;
- source provenance and quote accuracy;
- memory write duplication;
- mistaken memory correction/supersession;
- context-budget pressure and retrieval ranking.

Measure precision/recall on labelled cases, source correctness, leakage rate, stale-fact rate, write amplification, latency and token/context savings.

## 10. Recommendation status

Start with SH-owned memory APIs, relational metadata/provenance and an evaluation set. PostgreSQL plus full-text search and pgvector is the leading minimal baseline because it can share the system's relational source of truth; exact schema and extension choice belong to R07. Mem0, Letta and Graphiti remain candidates for targeted proof-of-concept work, not mandatory dependencies.
