# Claude Code - Enterprise Access Patterns

## What It Is

Terminal-based AI coding assistant. Developers use it locally to write, refactor, debug code with AI assistance. Connected to AI models (Claude) via API.

## Enterprise Concerns

```
Security:
├── Source code leaves developer machine → goes to AI model
├── Must not traverse public internet (PrivateLink/VPC endpoints)
├── Sensitive code (PCI, secrets) must be filtered/blocked
├── API keys must not be hardcoded (use IAM/SSO auth)
└── Code suggestions may introduce vulnerabilities (review still required)

Cost:
├── 5,000 developers × average usage = significant token cost
├── Need per-developer/team attribution
├── Budget limits per developer ($10/day) and per team ($2K/month)
└── Heavy users need approval for higher tiers

Governance:
├── Which models are approved? (only Claude via Bedrock, not direct API)
├── What can be sent? (no PCI code, no secrets in prompts)
├── Audit trail: who used AI, for what, when
└── Responsible use policy + training
```

## Architecture Pattern

```
Developer Machine (corporate network)
├── Claude Code CLI/IDE plugin
├── Authenticates via corporate SSO (short-lived token)
├── Calls: ai-gateway.internal.company.com (private DNS)
    │
    ▼
AI Gateway (centralized, private VPC):
├── API Gateway (private, VPC endpoint only)
├── Lambda authorizer (validates SSO token, extracts team/tier)
├── Rate limiter (per-user, per-team)
├── Guardrails check (PII filter on input)
├── Bedrock invocation (model based on user's tier)
├── Response guardrails (output filtering)
├── Metering (log tokens, cost to CloudWatch)
└── Audit log (full request/response to S3, encrypted)
    │
    ▼
Amazon Bedrock (PrivateLink, never internet):
└── Claude model processes request, returns response
```

## Onboarding Experience

```
Day 1 for new developer:
├── Install Claude Code CLI (approved company package)
├── Run: claude-code login → opens SSO in browser → authenticated
├── Default tier: Haiku (fast, cheap)
├── Usage tracked automatically (no config needed)
└── Docs: internal wiki with approved use cases + prohibited patterns

Tier upgrade:
├── Developer requests via internal portal
├── Manager approves
├── Backend: team's Bedrock permissions updated
├── Developer now has access to Sonnet/Opus
└── Higher budget limit applied
```

## Key Interview Points

1. "All AI traffic via PrivateLink. Source code never touches internet."
2. "SSO auth, not API keys. Short-lived tokens. Per-user rate limiting."
3. "Guardrails on input (block PCI/secrets) and output (filter harmful content)."
4. "Tiered access: Haiku default, Sonnet/Opus by approval. Controls cost."
5. "Full audit trail: every prompt/response logged (encrypted) for compliance."
