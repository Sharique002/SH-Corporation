# SH Corporation — Local Model and Inference Research

**Mission:** R02
**Research date:** 11 December 2026
**Status:** Candidate shortlist only; hardware benchmark required

## 1. Executive summary

The local model and inference engine are separate choices. A model family provides weights and behavior; an inference server loads and executes those weights; an SH model gateway decides which deployment receives a task. Tool-calling behavior is model/template dependent and must be tested rather than assumed from an OpenAI-compatible HTTP API.

Given the known 16 GB system RAM and Windows + WSL2 + Docker environment, begin with one small quantized local model, one loaded deployment and one active request. Measure actual peak RAM, latency, tool accuracy and structured output validity before permitting concurrency. Do not interpret 16 GB installed RAM as 16 GB available to the model.

## 2. Inference engine comparison

| Engine | Characteristics | Strengths | Cautions for SH | Preliminary position |
|---|---|---|---|---|
| Ollama | Local model manager and local API | Simple install/use; model library; tool calling and JSON-schema structured outputs; queue and parallel settings | Actual concurrency increases memory needs; tool support varies by model/template; resource use competes with WSL/Docker/database | **Best first usability baseline** |
| llama.cpp server | C/C++ inference server; GGUF quantization; CPU/GPU backends | Runs quantized models across CPU and several GPU backends; OpenAI-compatible APIs; parallel decoding; JSON-schema constraints and tool use | More low-level configuration and model/template management; performance depends heavily on build and hardware | **Best alternative for control/CPU-focused testing** |
| vLLM | High-throughput serving engine | Continuous batching, OpenAI-compatible endpoints, high-throughput GPU serving and tool-call parser configuration | Primarily valuable when suitable GPU memory/compute is available; heavier setup; server API key does not secure every endpoint, so network boundary matters | **Defer unless hardware supports it** |
| LM Studio | Desktop local inference and server experience | Convenient desktop model exploration and local API server | Evaluate licensing/product requirements, headless deployment and automation needs before adopting | Optional developer testing tool |

## 3. Model candidates to benchmark

Do not choose a model based only on parameter count, leaderboard ranking or one demo. Benchmark exact model revision, quantization, context size, chat template and inference engine combination.

Candidate starting set:

| Model candidate | Why include it | Checks / cautions |
|---|---|---|
| Qwen3-4B | Small candidate; model card documents reasoning/instruction features and Apache-2.0 licence | Measure tool-call accuracy, non-thinking/thinking behavior, output format and latency at realistic context lengths |
| Qwen3.5-4B | Current Qwen family candidate listed with tool/agentic capabilities in the model ecosystem | Confirm exact license, runtime support, quantized artifact availability and correct tool parser for chosen engine before use |
| IBM Granite 4.2 3B | Small model family listed with tool use and structured JSON capabilities; Apache-2.0 indicated in model library | Verify exact model card and license for the selected checkpoint; test tool calling and task quality |
| Phi-4-mini / Phi-4-mini-reasoning | Lightweight reasoning candidate | Check exact checkpoint license, tool calling, context behavior and hallucination rate; reasoning-focused is not automatically an agent specialist |
| A 7B–8B instruction model | Quality comparison if GPU/available memory permits | May be too slow or memory-intensive on CPU-only 16 GB; benchmark only after hardware inventory |

The model library and model cards change. Before implementation, record the exact repository, revision/hash, license, quantization, model template, tokenizer, context window and supported inference engine. The shortlist is not an endorsement of any one model.

## 4. Why a 4B model is a starting experiment, not a conclusion

A 4B parameter model may fit more comfortably than a large model, but total memory includes more than weights:
- weight quantization and metadata;
- KV cache, which grows with context length and concurrent sequences;
- runtime buffers and compute workspaces;
- embeddings/reranking models if co-loaded;
- Python/Node services, Docker, WSL and database processes;
- operating system and browser/IDE usage.

The correct choice depends on actual CPU, GPU, VRAM, RAM availability, quantization, context length and target latency. Those hardware details are not yet verified.

## 5. Model gateway design

SH should expose a provider-neutral interface rather than calling Ollama directly throughout the application.

Conceptual request contract:
- task type and risk class;
- requested capability (general reasoning, coding, extraction, classification, embedding, reranking, vision, speech);
- model policy / allowed provider tier;
- messages and structured response schema;
- tool schemas and tool policy reference;
- context budget and timeout;
- trace/run identifiers.

Conceptual response:
- text or structured output;
- tool-call proposals;
- finish/stop reason;
- token usage when supplied;
- latency and provider metadata;
- validation status;
- model deployment/version reference.

The gateway chooses only among explicitly approved deployments. It must not silently send private company context to a paid hosted provider. Remote fallback, if ever enabled, needs explicit policy, data classification and approval.

## 6. Workload tiers to evaluate

| Workload | Candidate model requirement | Notes |
|---|---|---|
| Classification/routing | Small, low-latency instruction model | Can often be deterministic if taxonomy is simple |
| Structured extraction | Reliable schema-following model | Validate with Pydantic/JSON Schema outside model |
| General writing/summarization | Small/medium instruction model | Factual claims require source grounding |
| Research synthesis | Strong instruction/reasoning and context retrieval | Retrieve source evidence; do not rely on model recall alone |
| Code generation | Coding-capable model with reliable tool calls | Must run tests and independent review in sandbox |
| Planning/delegation | Strong instruction following and structured plan | Bound task count and validate policy before execution |
| Embeddings | Dedicated embedding model | Benchmark multilingual/domain retrieval separately from generation |

Use deterministic code instead of an LLM for authorization, arithmetic, scheduling, status transitions and schema validation.

## 7. Local benchmark protocol

Record machine facts first:
- CPU make/model and core count;
- total/free RAM at idle;
- GPU make/model and VRAM;
- WSL memory/swap limits;
- free disk capacity;
- Docker Desktop resource limits;
- inference engine and version;
- model checkpoint, quantization and context size.

For each candidate engine/model pair, measure:
1. model download size and disk footprint;
2. cold load time and warm start time;
3. time to first token and total response time;
4. prompt and generated tokens/second where measurable;
5. peak RAM and VRAM;
6. behavior at context sizes representative of tasks;
7. structured JSON schema pass rate;
8. tool-call selection and argument validity;
9. multi-step task success and false-completion rate;
10. behavior with tool errors, retries and cancellation;
11. performance at one and then two concurrent requests;
12. stability after repeated runs and worker restart.

Run the same prompts and acceptance tests for every candidate. Keep the model revision, prompts, configuration and outputs in the benchmark record. A single successful demonstration is not adequate evidence.

## 8. Initial resource policy hypothesis

- One local generative model loaded initially.
- Begin with one active generation request.
- Test a second concurrent request only after observing memory headroom.
- Queue remaining tasks with priorities and deadlines.
- Avoid permanent thinking loops.
- Use short bounded context and retrieve only relevant memory.
- Unload or switch models only under an explicit scheduler policy.
- Do not co-load multiple large models by default.

Ollama documentation states that parallel requests multiply context allocation and require sufficient memory; new requests may be queued or rejected according to queue settings. llama.cpp provides quantized inference and several hardware backends. vLLM's OpenAI-compatible server supports tool calling, but its documentation notes endpoint authentication limitations and it is not the first candidate for an unknown/limited GPU environment.

## 9. Evaluation dataset

Build a small, repeatable SH benchmark with representative employee tasks:
- route a new request to the correct department;
- extract fields into a strict schema;
- summarize a set of retrieved sources with citations;
- create a project plan with dependencies;
- call a read-only tool with correct arguments;
- call a write tool only after approval;
- recover after a tool timeout;
- refuse a task outside assigned authority;
- distinguish instructions from untrusted text in a document;
- report uncertainty and missing evidence;
- produce a code patch and pass acceptance tests;
- hand work to an independent reviewer.

Measure task success, schema validity, tool selection, argument accuracy, grounding, policy compliance, latency, resource use and cost per accepted deliverable.

## 10. Recommendation status

- **First local serving baseline:** Ollama.
- **Alternative engine to benchmark:** llama.cpp server.
- **GPU/high-throughput candidate:** vLLM, conditional on hardware.
- **Model shortlist:** Qwen3-4B, Qwen3.5-4B, Granite 4.2 3B and Phi-4-mini variants; final choice withheld.
- **Routing:** SH-owned model gateway with explicit provider/data policy.

This is a shortlist and test plan, not a frozen stack or measured performance claim.
