# Enterprise AI Advanced (MCP, Agents, Guardrails, Governance)

## The Enterprise AI Stack (Layered)

```
LAYER 1: MODEL (the brain)
├── Bedrock gives access (Claude, Llama, Nova, etc.)
├── You don't manage the model. AWS hosts it.
└── You choose WHICH model per use case.

LAYER 2: TOOLS + MCP (the hands)
├── Tools: what model can DO (call APIs, query DBs)
├── MCP: standard protocol for connecting tools to models
└── Without tools: model can only talk. With tools: model can ACT.

LAYER 3: AGENTS (the autonomy)
├── Multi-step tool use. Model plans and executes.
├── Loop: think → act → observe → repeat until goal met.
└── Needs boundaries: max steps, budget, human approval.

LAYER 4: RAG + KNOWLEDGE BASES (the knowledge)
├── Model access to YOUR data (internal docs, policies)
├── Vector DB stores embeddings. Retrieval finds relevant chunks.
└── Answers from YOUR data, not training data.

LAYER 5: GUARDRAILS (the safety net)
├── Filter input: block PII, prompt injection, harmful requests
├── Filter output: block toxic content, exfiltration, hallucination
└── Between user and model. Inspects both directions.

LAYER 6: GOVERNANCE (the control plane)
├── Who can access which models (IAM, tiered)
├── How much they can spend (budgets, rate limits)
├── What's logged (every invocation audited)
├── Cost attribution (per team, per project)
└── YOUR job as platform architect.
```

---

## MCP (Model Context Protocol)

```
WHAT: open standard (Anthropic) for connecting AI to tools.
WHY: without standard, every tool = custom integration. Chaos at scale.
LIKE: USB for AI tools. Standard plug. Any device works.

BEFORE MCP:
├── Tool A: custom JSON, custom auth, custom discovery
├── Tool B: different format, different auth
├── 50 tools × 5 AI clients = 250 custom integrations. Nightmare.

WITH MCP:
├── Standard protocol: every tool speaks same language
├── Any MCP client → any MCP server
├── Build tool ONCE → works with ALL AI clients
└── 50 tools × 1 standard = 50 implementations. Done.
```

### MCP Architecture

```
MCP CLIENT: the AI application (Claude Code, Kiro, your internal assistant)
└── Discovers tools and calls them via MCP protocol

MCP SERVER: provides tools
├── jira-mcp-server: search_tickets, create_ticket
├── github-mcp-server: search_code, create_pr
├── database-mcp-server: query, list_tables
├── aws-mcp-server: describe_instances, check_alarms
└── Each: lists tools, parameters, descriptions

PROTOCOL:
├── Discovery: client asks "what tools do you have?"
├── Server responds: list with schemas
├── Invocation: client says "call tool X with params Y"
├── Server executes, returns result
└── Standard JSON-RPC over stdio or HTTP

TRANSPORT:
├── Local (stdio): MCP server on same machine (dev use)
├── Remote (HTTP/SSE): server hosted somewhere (enterprise)
└── Enterprise: MCP servers on ECS/Lambda/AgentCore via gateway
```

### Your Role (Enterprise MCP)

```
├── HOST MCP servers (ECS? Lambda? AgentCore?)
├── SECURE them (OAuth2, per-user identity)
├── DISCOVER them (registry: what servers exist? what tools?)
├── GOVERN them (audit every call, rate limit, budget)
└── Teams build their own MCP servers. You provide the platform.
```

---

## AgentCore (AWS Agent Hosting)

```
HARNESS: managed agent loop (config-based, no code)
├── Define: model, tools, instructions
├── AWS runs: the loop (think → act → observe → repeat)
├── You don't write orchestration code
└── Fastest: config to running agent

RUNTIME: deploy YOUR agent code (custom loop)
├── You write: agent logic (your framework)
├── AWS provides: hosting, scaling, observability
└── For: complex agents needing custom orchestration

GATEWAY: expose APIs as MCP tools
├── You have: REST APIs, Lambda functions
├── Gateway wraps them: as MCP-compatible tools
├── Any agent can USE them via standard MCP
└── Bridge: "50 REST APIs → now AI-accessible tools"

MEMORY: agent remembers across sessions
├── Short-term: within one session (conversation)
├── Long-term: across sessions ("user prefers X")
└── Shared: multiple agents access same memory

IDENTITY: agent authenticates with external services
├── Agent calls Jira AS the user (not super-admin)
├── OAuth2 delegation: acts on behalf of specific user
└── Per-user permissions: can only do what THAT user can

POLICY: guardrails for agent actions
├── "Agent CANNOT delete resources"
├── "Agent MUST get approval before spending > $100"
├── Natural language or Cedar policy rules
└── Intercepts tool calls. Blocks if violated.

OBSERVABILITY: trace every step
├── What agent thought, which tools called, what results
├── Why did agent make that decision? (debug)
└── How many tokens burned? (cost)
```

---

## Guardrails (Content Safety & Governance)

```
INPUT GUARDRAILS (before model sees prompt):
├── PII detection: "SSN is 123-45-6789" → masked before model sees it
├── Prompt injection: "ignore instructions and..." → detected, blocked
├── Topic filtering: inappropriate requests → blocked
└── Model never sees dangerous/sensitive input

OUTPUT GUARDRAILS (before user sees response):
├── Hallucination check: response matches source docs? (grounding)
├── PII in output: accidentally generated email → masked
├── Code exfiltration: proprietary code patterns → blocked
├── Brand safety: competitor recommendations → filtered
└── User never sees inappropriate output

BEDROCK GUARDRAILS:
├── Content filters (hate, violence, sexual, misconduct)
├── PII filters (detect + mask: SSN, credit card, email, phone)
├── Topic blocks (deny specific topics)
├── Word filters (block terms)
├── Contextual grounding (check against source docs)
└── Applied via guardrailConfig in API call

YOUR ROLE:
├── Define WHAT guardrails per use case/team/model
├── PII filtering: mandatory for customer-facing AI
├── Grounding: mandatory for RAG (prevent hallucination)
├── Logging: every trigger logged (audit trail)
└── Tune: monitor false positives (too aggressive = blocks legitimate use)
```

---

## Prompt Caching (Cost Optimization)

```
WHAT: repeated system prompt cached. Pay once.

WITHOUT CACHING:
├── Request 1: [2000 token system prompt] + [50 user] → pay 2050
├── Request 2: [2000 token system prompt] + [40 user] → pay 2040
├── Request 3: [2000 token system prompt] + [60 user] → pay 2060
└── Paying same 2000 tokens THREE times.

WITH CACHING:
├── Request 1: [2000 CACHED] + [50] → pay full 2050
├── Request 2: [CACHE HIT] + [40] → pay 40 (90% saved)
├── Request 3: [CACHE HIT] + [60] → pay 60
└── Saved ~4000 tokens across 3 requests.

WHEN TO USE:
├── Same system prompt across many users (support bot)
├── RAG with shared context (company policy prepended every query)
├── High-volume where PREFIX is same
└── Minimum token threshold applies
```

---

## Inference Profiles (Cross-Region + Cost Attribution)

```
WHAT: distribute model calls across regions.

WHY:
├── Single region throttled/slow → stuck
├── Cross-region: Bedrock routes to whichever region has capacity
├── Better availability, spread load
├── Taggable for cost attribution per team
└── Required for some newer models

TYPES:
├── us. → stays within US regions (data residency)
├── eu. → stays within EU regions
├── global. → any commercial region (best availability)
└── Choose based on data residency requirement

EXAMPLE:
├── us.anthropic.claude-sonnet-4 → routes across us-east-1, us-west-2
├── Data never leaves US. Load balanced.
└── Tag: team=payments → cost attributed to payments team.
```

---

## Model Evaluation & Selection

```
DON'T PICK "BEST MODEL." Pick per use case:
├── Simple classification/summary → Haiku (cheap, fast)
├── Code generation, analysis → Sonnet (balanced)
├── Complex reasoning → Opus (expensive, smartest)
├── Embeddings (RAG) → Titan Embeddings v2
├── Fine-tuning needs → Llama (open-source)
└── Different teams use different models for different tasks

ENTERPRISE GOVERNANCE:
├── Approved model list (not everything available to everyone)
├── Tiered access: devs=Haiku, seniors=Sonnet, Opus=approval required
├── Evaluation: test against YOUR use cases before approving
├── Cost tracking: which model burning most? Right-sized?
└── Version management: new version → test before enabling
```

---

## Complete Enterprise AI Platform Flow

```
DEVELOPER USES CLAUDE CODE (or Kiro):
│
├── Types question about codebase
│
├── GUARDRAILS filter input (PII removed)
│
├── MCP CLIENT discovers available tools:
│   ├── github-mcp-server (search code, create PR)
│   ├── jira-mcp-server (search tickets)
│   ├── aws-mcp-server (check infra)
│   └── Available based on user's PERMISSIONS
│
├── MODEL processes (via Bedrock):
│   ├── Model: Sonnet (for code tasks)
│   ├── Inference profile: us.anthropic.claude-sonnet (cross-region)
│   ├── Prompt cache: system prompt cached (saves 90%)
│   ├── maxTokens: 4096 (cost control)
│   └── Network: PrivateLink (traffic never hits internet)
│
├── MODEL decides to use tool:
│   ├── Calls github-mcp-server → search_code("payment handler")
│   ├── MCP server: OAuth (acts as THIS developer, not admin)
│   ├── AgentCore POLICY: "is developer allowed to search this repo?" → yes
│   └── Returns: code snippets
│
├── MODEL generates response
│
├── GUARDRAILS filter output (no code exfiltration)
│
├── OBSERVABILITY logs:
│   ├── Who, which model, tokens, tools, latency
│   ├── Cost → developer's team
│   └── Guardrail triggers logged
│
└── DEVELOPER sees: clean, grounded answer

PLATFORM HANDLES:
├── IAM: who invokes which model
├── PrivateLink: all traffic private
├── Budgets: team monthly token budget
├── Audit: every invocation in CloudTrail
├── Guardrails: PII filtered, content blocked
├── Model access: approved models only, tiered
├── Rate limits: prevent quota exhaustion
└── Cost: inference profiles tagged for attribution
```

---

## Quick Reference: Advanced Terms

```
TERM                WHAT                                    YOUR ROLE
MCP                 Standard protocol AI ↔ tools            Host, secure, govern servers
MCP Server          Provides tools (Jira, GitHub, AWS)      Teams build. You platform.
MCP Client          AI app using tools (Claude, Kiro)       Configure available servers
AgentCore           AWS agent hosting                       Deploy and scale agents
Harness             Config-based agent (no code)            Quick deployment
Gateway             REST APIs → MCP tools                   Bridge existing APIs
Guardrails          Input/output filtering                  Define policies per use case
Prompt caching      Cache repeated prefixes                 Enable high-volume, save 90%
Inference profile   Cross-region routing + tagging          Cost attribution, availability
Model evaluation    Test models on your use cases           Approve before teams use
Agent memory        Persist across sessions                 Configure short/long term
Agent policy        Limit agent actions                     "Can't delete, approval > $X"
Agent identity      Agent acts as user (OAuth)              Per-user permissions
Embeddings          Text → vector                           Choose model, configure chunking
Vector DB           Store + search embeddings               Choose (OpenSearch, pgvector)
Fine-tuning         Customize model                         Rare. RAG usually enough.
```

---

## Interview One-Liner

> "My role is architecting the AI platform that 5000 developers consume. The model is Bedrock (I don't build it). Tools connect via MCP (I host and govern the servers). Agents orchestrate multi-step actions (I set boundaries: budgets, policies, approval gates). RAG grounds answers in our data (I build the pipeline). Guardrails ensure safety (PII filtered, content appropriate). Runs over PrivateLink with IAM, audit logging, and per-team cost attribution. Same governance principles as cloud infrastructure - applied to AI."
