# Enterprise AI Advanced (MCP, Agents, Guardrails, Governance)

> **PLACEHOLDER** - Review and commit what you need.

## Topics Covered:
- MCP (Model Context Protocol): standard for AI ↔ tools, client/server architecture, transport
- MCP Servers: hosting, securing, discovery, governance
- AgentCore: Harness (config-based), Runtime (custom code), Gateway (REST → MCP bridge)
- Agent Memory: short-term (session), long-term (cross-session), shared
- Agent Identity: OAuth delegation, per-user permissions on tools
- Agent Policy: boundaries, max iterations, budget, human approval
- Guardrails: input filtering (PII, injection), output filtering (hallucination, exfiltration)
- Prompt Caching: cache repeated prefixes, 90% savings
- Inference Profiles: cross-region routing, tagging for cost attribution
- Model Evaluation & Selection: per use case, tiered access, approved list
- Cost Governance: per-team budgets, token tracking, model selection impact
- Enterprise AI Platform: complete flow (developer → guardrails → MCP → model → tools → output)
- Your role as architect: host, secure, govern, observe, budget
