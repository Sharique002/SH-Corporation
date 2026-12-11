# SH Corporation — Tools, Skills and Capability Model

**Mission:** R02
**Research date:** 11 December 2026
**Status:** Contract proposal; detailed tool security and sandbox design belongs to R08/R09

## 1. Tools, skills, knowledge and memory are different

| Concept | Definition | Grants execution rights? |
|---|---|---|
| Tool | Callable operation with a defined input/output contract | Only when separately authorized |
| Skill | Versioned instructions, domain procedure, examples and reference material | No, a skill must not grant permissions |
| Knowledge source | Documents/data an employee may retrieve | No |
| Memory | Retained, scoped facts or lessons from prior work | No |
| Integration | Connector to an external system or protocol | No; individual operations still require grants |
| Role profile | Expected responsibilities and capabilities | No; titles do not create access rights |

A prompt saying "you are an administrator" must never give an agent administrator access.

## 2. Capability taxonomy

- information retrieval: search permitted local documents and indexed knowledge;
- research: public web search and source capture;
- document generation: create/update approved artifact types;
- data analysis: run approved scripts and calculations;
- development: inspect/edit code in isolated workspaces;
- testing: execute allowlisted test commands;
- project operations: create and update tasks within delegated scope;
- communication: draft/send internal messages under policy;
- external integrations: CRM, email, calendar, issue tracking and other APIs;
- administrative operations: configuration and high-risk system actions, restricted by default.

## 3. Tool registry contract

Every tool definition should include:
- stable tool ID and version;
- name and purpose;
- input/output JSON Schema or equivalent typed contract;
- side-effect class (read-only, reversible write, irreversible/high-impact);
- required capability and resource scopes;
- data classification and retention behavior;
- network destinations, if any;
- timeout, retry and idempotency semantics;
- approval requirement and risk tier;
- execution adapter and sandbox profile;
- expected audit events;
- owner/maintainer and dependency/licence metadata.

Tool arguments must be validated outside the model. A model-proposed call is only a request, not an authorization.

## 4. Tool Broker pattern

```text
Agent proposes tool call
        ↓
SH Tool Broker
  1. identify employee and run
  2. verify task/delegation scope
  3. validate tool and schema
  4. check resource/data permissions
  5. evaluate risk and approval gate
  6. enforce timeout/quota/idempotency
        ↓
Sandbox or integration adapter
        ↓
Validate and classify result
        ↓
Record invocation, output reference and audit event
        ↓
Return bounded result to agent
```

The model never receives unrestricted shell, filesystem, database or network access by default. Critical operations must use narrow purpose-built APIs instead of a generic admin tool.

## 5. MCP's role

Model Context Protocol can be used as an interoperability adapter for tools, resources and prompts. It is not the corporate authorization system and must not be treated as an automatic trust boundary.

Recommended policy:
- maintain an allowlisted MCP server registry;
- record server identity, transport, version, owner and available tools;
- approve each exposed tool independently;
- validate tool schemas and output sizes;
- use scoped credentials outside model-visible context;
- restrict network destinations;
- apply approval policies in SH even if the MCP client/server provides its own controls;
- log server, tool, arguments, result metadata and initiating employee/run;
- treat remote tool results and retrieved resources as untrusted data.

MCP's HTTP authorization specification is optional at protocol level and describes OAuth-based authorization for HTTP transports. Local stdio transport has different credential handling. SH must configure transport and credential policy deliberately rather than assume every MCP server is authenticated or safe.

## 6. Skill package contract

A skill is a reusable, versioned work method. It may contain:
- skill ID/version and description;
- target role/capability tags;
- when to use and when not to use the skill;
- prerequisites and inputs;
- step-by-step procedure;
- output format and acceptance checks;
- examples and reference documents;
- known failure modes and escalation rules;
- provenance, owner and licence;
- evaluation cases.

Installing a skill does not grant its tools. A skill may only request a registered capability; the tool broker must separately authorize it.

## 7. Secrets and credentials

- Never place credentials in prompts, chat logs, memory, source files or skill documentation.
- Use an external secret store or protected host environment.
- Prefer short-lived, task-scoped credentials and audience/resource restrictions.
- Do not forward founder credentials or a manager's full session to delegated agents.
- Redact secrets from logs and tool outputs.
- Support rotation, expiry and revocation.

## 8. Tool output handling

Tool results may contain malicious or irrelevant instructions. The agent runtime must label them as untrusted observations; they cannot override platform rules, task scope, employee policy or approval controls. Enforce size limits, MIME/type validation, path restrictions and safe rendering. For files, retain source hashes and provenance.

## 9. Initial tool access policy

| Tool category | Initial policy |
|---|---|
| Read-only internal knowledge | Allow only in employee's authorized scope |
| Create draft internal artifact | Allow in task workspace |
| Update owned task status | Allow within task scope |
| Run approved tests | Allow in isolated workspace |
| Search public web | Allow only when enabled; capture URLs and timestamps |
| Send internal message | Allow to authorized recipient/channel; log delivery |
| Send external email/social post | Human approval initially |
| Write shared corporate policy | Approval required |
| Execute shell command | Isolated allowlist/sandbox only |
| Access production environment | Deny by default; special approval |
| Delete/modify secrets | Deny to ordinary employees |
| Financial/legal commitment | Human approval and qualified review |

## 10. Acceptance tests

- A tool request without a grant is rejected regardless of model instruction.
- A delegated agent cannot inherit broader credentials than the delegated scope.
- Expired/revoked grants stop future tool calls.
- Invalid JSON arguments are rejected before execution.
- An approval for one argument set cannot authorize a changed argument set.
- Tool output containing hostile instructions cannot change system policy.
- All side-effecting tool calls have an attributable audit record.
- Skills cannot make new tools available without registry and policy approval.
