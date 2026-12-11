# Mission R02 — Research Source Register

**Research date:** 11 December 2026
**Scope:** Agent frameworks, local inference, model candidates, memory, MCP and agentic security.
**Note:** Official docs describe supported functionality, not comparative proof of suitability for SH Corporation. Confirm versions and status again before installation.

## 1. LangGraph

- Overview: https://langchain-ai.github.io/langgraph/
- Python API reference: https://reference.langchain.com/python/langgraph/overview
- Checkpointing: https://langchain-ai.github.io/langgraph/reference/checkpoints/
- Interrupts / human-in-the-loop: https://docs.langchain.com/oss/python/langgraph/interrupts

**Used for:** Low-level stateful graph orchestration, deterministic and agentic nodes, state checkpoints, persistent stores, pause/resume and supervisor/swarm extension patterns.

## 2. Microsoft Agent Framework

- Overview: https://learn.microsoft.com/agent-framework/overview/
- GitHub repository: https://github.com/microsoft/agent-framework
- Python package lifecycle/status: https://github.com/microsoft/agent-framework/blob/main/python/PACKAGE_STATUS.md
- Releases: https://github.com/microsoft/agent-framework/releases
- Ollama connector package: https://pypi.org/project/agent-framework-ollama/

**Used for:** Agents, harness, graph workflows, sessions, context providers, middleware, MCP integration and human-in-loop/checkpoint features.

**Version maturity note:** At research time, the Python root package was listed as released/stable and the Ollama connector as beta. The package status is granular; check each package/feature separately.

## 3. CrewAI

- Documentation: https://docs.crewai.com/
- Official repository: https://github.com/crewAIInc/crewAI
- Flow memory documentation: https://docs.crewai.com/en/concepts/flows

**Used for:** Role-based agents, crews and flows; memory/knowledge, guardrails, persistence and human-in-the-loop patterns.

## 4. AG2

- Documentation: https://docs.ag2.ai/
- Motivation and architecture: https://docs.ag2.ai/docs/user-guide/motivation/
- Developer guide: https://www.ag2.ai/developers
- Repository: https://github.com/ag2ai/ag2

**Used for:** Async-first agent API, composable harness, subtask delegation, persistent backends, middleware, provider abstraction and current v1 migration distinction from AutoGen Classic.

## 5. OpenAI Agents SDK

- Official Python docs: https://openai.github.io/openai-agents-python/
- GitHub repository: https://github.com/openai/openai-agents-python
- Integrations and observability: https://developers.openai.com/api/docs/guides/agents/integrations-observability

**Used for:** Agents, tools, handoffs, guardrails, sessions, human-in-loop, tracing and sandbox agents. Provider compatibility must be tested because the SDK uses the Responses API by default for OpenAI models.

## 6. Letta

- Self-hosting: https://docs.letta.com/self-hosting
- Memory and dreaming: https://docs.letta.com/configuration/memory
- Archival memory: https://docs.letta.com/v1-sdk/memory/archival-memory
- Repository: https://github.com/letta-ai/letta

**Used for:** Local/remote agent state backend distinction, MemFS, archival memory, persistent agents and separate model-provider selection.

## 7. Local inference engines

### Ollama
- FAQ and concurrency: https://ollama.readthedocs.io/en/faq/
- Tool calling: https://docs.ollama.com/capabilities/tool-calling
- Structured outputs: https://docs.ollama.com/capabilities/structured-outputs
- Model library: https://ollama.com/library

**Used for:** Local model management, tool calling, JSON Schema output and queue/concurrency behavior. Documentation states that parallel requests increase context allocation and are constrained by available memory.

### llama.cpp
- Server documentation: https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md
- Project: https://github.com/ggml-org/llama.cpp

**Used for:** Quantized inference, CPU/GPU backends, OpenAI-compatible endpoints, parallel decoding, constrained JSON and tool/function calling.

### vLLM
- OpenAI-compatible server: https://docs.vllm.ai/en/latest/serving/online_serving/openai_compatible_server/
- Project: https://github.com/vllm-project/vllm

**Used for:** OpenAI-compatible high-throughput serving and tool-call parser. Its docs warn that `--api-key` does not protect every endpoint; external network hardening is required.

## 8. Model candidates

- Qwen3-4B model card: https://huggingface.co/Qwen/Qwen3-4B
- Qwen3.5-4B model card: https://huggingface.co/Qwen/Qwen3.5-4B
- Ollama model library: https://ollama.com/library

**Used for:** Initial small-model candidate selection and tool/agent feature investigation. Verify the exact checkpoint's license, quantization, prompt/chat template and serving compatibility at test time. The model library is dynamic and may show newer families after this research date.

## 9. Memory systems

- Mem0 architecture: https://docs.mem0.ai/
- Mem0 add operation: https://docs.mem0.ai/core-concepts/memory-operations/add
- Mem0 how it works: https://docs.mem0.ai/core-concepts/how-it-works
- Letta memory: https://docs.letta.com/configuration/memory
- Graphiti repository: https://github.com/getzep/graphiti

**Used for:** Scoped fact extraction and retrieval (Mem0), persistent agent memory blocks and archival memory (Letta), temporal knowledge graphs with validity and provenance (Graphiti). The surrounding access-control and service design remains SH's responsibility if self-hosted.

## 10. MCP and agentic security

- MCP specification (2025-11-25): https://modelcontextprotocol.io/specification/2025-11-25
- MCP authorization: https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization
- OWASP Top 10 for Agentic Applications 2026: https://genai.owasp.org/top-10-for-agentic-applications-2026/
- OWASP identity and privilege abuse: https://genai.owasp.org/agentic-applications-2026/asi03-identity-and-privilege-abuse/

**Used for:** Tool/resource/prompt interoperability and transport-specific authorization; risks include goal hijack, tool misuse, identity/privilege abuse, supply chain vulnerabilities, unexpected code execution, memory/context poisoning, insecure inter-agent communication, cascading failures, human-agent trust exploitation and rogue agents.

## 11. Research limitations

- No target machine benchmark was run.
- No empirical cross-framework benchmark was run.
- Model capabilities and package maturity change rapidly; source state was sampled on 11 December 2026.
- Some documentation pages are vendor-authored and describe intended capabilities.
- Licences must be verified for the exact dependency and model checkpoint before adoption.
