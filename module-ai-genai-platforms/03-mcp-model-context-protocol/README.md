# MCP (Model Context Protocol)

## What It Is

Open protocol for connecting AI models to external tools and data sources. Standardized way for AI assistants to interact with your systems.

```
Without MCP: each AI tool has custom integration code per service
With MCP:    standard protocol, any AI client can use any MCP server
```

## Architecture

```
┌─────────────────┐      ┌──────────────────┐      ┌──────────────┐
│ MCP Client      │      │ MCP Server       │      │ Backend      │
│ (Claude Code,   │─────→│ (adapter layer)  │─────→│ System       │
│  AI assistant)  │ MCP  │                  │ API  │ (Jira, Git,  │
│                 │proto  │ Exposes:         │      │  DB, etc.)   │
│                 │      │ • tools          │      │              │
│                 │      │ • resources      │      │              │
│                 │      │ • prompts        │      │              │
└─────────────────┘      └──────────────────┘      └──────────────┘
```

## Enterprise Use Cases

```
├── Jira MCP Server: AI can create tickets, search issues, update status
├── GitHub MCP Server: AI can search code, create PRs, read repo structure
├── Confluence MCP Server: AI can search internal docs, summarize pages
├── Database MCP Server: AI can run read-only queries (with guardrails)
├── Terraform MCP Server: AI can plan/apply infrastructure changes
├── Internal API MCP Server: AI calls your company's microservices
└── Monitoring MCP Server: AI queries Datadog/CloudWatch for diagnostics
```

## Security Model

```
Key principle: AI acts AS the user, not as a superuser

Developer authenticates → token passed to MCP server
MCP server calls backend WITH developer's token
Backend sees request FROM that specific developer
No privilege escalation possible

Controls:
├── OAuth2 per MCP server (user must consent)
├── Scoped permissions per tool (read-only Jira, can't delete)
├── Audit log: every tool call logged (user + tool + parameters)
├── Rate limiting per user
└── Tool allow-list (admin approves which MCP servers are available)
```

## Key Interview Points

1. "MCP = standard protocol for AI ↔ tools. Like USB for AI integrations."
2. "Security: AI acts as the authenticated user (no privilege escalation). OAuth2 per server."
3. "Enterprise: expose Jira, GitHub, internal APIs as MCP servers for developer AI tools."
4. "AgentCore Gateway on AWS can host MCP servers (managed, scalable)."
5. "Audit everything: who called which tool with what parameters. Full traceability."
