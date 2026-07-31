# Agentic Workflows

## What It Is

AI agents = models that can TAKE ACTIONS (not just answer questions). They plan, use tools, iterate, and produce results autonomously.

```
Simple AI: User asks → Model answers (one-shot)
Agent AI:  User asks → Model plans → calls tools → reviews results → iterates → final answer

Example:
├── User: "Find all EC2 instances over 80% CPU and create Jira tickets"
├── Agent plans: 1) query CloudWatch, 2) filter results, 3) create tickets
├── Agent executes: calls CloudWatch API → gets data → calls Jira API
├── Agent reviews: "created 5 tickets for instances i-abc, i-def..."
└── Returns final answer to user
```

## Architecture Patterns

### Single Agent

```
User → Agent (model + tools) → response

Tools available:
├── Search docs (RAG)
├── Call APIs (Jira, GitHub, AWS)
├── Run code (sandbox execution)
└── Query databases (read-only)
```

### Multi-Agent (Orchestrator)

```
User → Orchestrator Agent → delegates to specialist agents

Orchestrator: "Break this into subtasks"
├── Research Agent: searches knowledge base
├── Code Agent: writes/reviews code
├── Infra Agent: queries/modifies infrastructure
└── Orchestrator: combines results → responds to user
```

## Enterprise Concerns

```
Bounded autonomy:
├── Agents should NOT have unlimited access
├── Define: what tools are available (allow-list)
├── Define: what actions are permitted (read-only vs write)
├── Define: when to ask human for approval (destructive actions)
└── Example: agent can READ CloudWatch but can't TERMINATE instances

Human-in-the-loop:
├── Certain actions require human approval before execution
├── Agent proposes action → human approves → agent executes
├── Use for: production changes, financial transactions, data deletion
└── Implementation: Step Functions wait state, SNS approval

Auditability:
├── Every tool call logged (what tool, what parameters, what result)
├── Reasoning trace logged (model's plan and decisions)
├── Cost tracked per agent run (can be expensive: multiple model calls)
└── Errors logged for debugging and improvement

Cost management:
├── Agents can be expensive (multiple model calls per task)
├── Set max iterations (prevent infinite loops)
├── Set token budget per run (hard cap)
├── Monitor: cost per agent run, runs per day
└── Alert on: cost anomaly, stuck loops, excessive tool calls
```

## AWS Implementation

```
Bedrock Agents:
├── Define agent with instructions + tools (action groups)
├── Action groups: Lambda functions the agent can call
├── Knowledge bases: documents the agent can search
├── Guardrails: applied to agent's inputs/outputs
└── Invoke via bedrock-agent-runtime

AgentCore (newer, managed):
├── Harness: config-based agent (model + tools + memory, no code)
├── Runtime: deploy your own agent code (any framework)
├── Gateway: expose APIs/Lambda as tools for agents
├── Memory: short-term (conversation) + long-term (cross-session)
└── Recommended for new builds
```

## Key Interview Points

1. "Agents = models that take actions. Need bounded autonomy: allow-listed tools, permission limits."
2. "Human-in-the-loop for destructive actions. Agent proposes, human approves, agent executes."
3. "Cost control: max iterations, token budget per run. Agents can be expensive (many model calls)."
4. "Audit everything: tool calls, reasoning traces, results. Full traceability for compliance."
5. "AgentCore Harness for new agents (config-based, managed). Bedrock Agents for simpler use cases."
