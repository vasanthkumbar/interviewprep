# AI Governance & Guardrails

## Enterprise AI Governance Framework

```
WHO can access AI:
├── Model access policies per team/tier
├── Approval workflow for higher tiers
└── Revocation if misuse detected

WHAT they can do:
├── Approved models only (via IAM/Bedrock policies)
├── Token limits per user/team (rate limiting)
├── Topic restrictions (guardrails block certain topics)
└── No PCI/sensitive data in prompts (input filtering)

HOW it's monitored:
├── Every invocation logged (CloudTrail + custom audit)
├── Token usage tracked (CloudWatch metrics)
├── Cost attributed per team (CUR 2.0 + tags)
├── Anomaly detection (unusual usage spikes)
└── Quarterly review of usage patterns

COMPLIANCE:
├── Data residency: models invoked in approved regions only
├── Audit trail: 7-year retention of all AI interactions
├── Responsible AI: bias testing, output quality checks
├── Incident response: process for AI-caused issues
└── Training: all developers complete AI usage training
```

## Bedrock Guardrails Implementation

```
Guardrail configuration:
├── Content filters: hate, violence, sexual (configurable strength)
├── PII filters: detect + mask/block (SSN, credit card, email, phone)
├── Topic policy: custom denied topics ("salary negotiation", "competitor")
├── Word policy: blocked words/phrases
└── Grounding policy: check response against source documents

Apply to:
├── Model invocation: every call goes through guardrails
├── Knowledge Base queries: RAG responses filtered
├── Agent actions: tool outputs validated
└── All three for maximum coverage
```

## Cost Attribution Model

```
Tagging strategy:
├── Inference profile: tagged with Team, CostCenter, Project
├── CUR 2.0: filter by tags for per-team cost
├── Custom metric: publish tokens-per-team to CloudWatch daily
├── Budgets: per-team budget with alerts + throttling
└── Chargeback: monthly report to finance per cost center

Dashboard (QuickSight):
├── Total AI spend (monthly trend)
├── Cost by team (bar chart)
├── Cost by model (pie chart: Haiku vs Sonnet vs Opus)
├── Token usage trend (growing? stable?)
└── Budget utilization per team (RAG: red/amber/green)
```

## Key Interview Points

1. "Governance = who can access what models, with what limits, monitored how."
2. "Guardrails on input AND output. PII masking, topic blocking, content filtering."
3. "Cost attribution: inference profile tags + CUR 2.0 + custom metrics per team."
4. "Progressive budget enforcement: warn → throttle → block (not hard block on day 1)."
5. "Full audit: every AI interaction logged, encrypted, retained 7 years for compliance."
