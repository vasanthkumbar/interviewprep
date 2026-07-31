# Amazon Bedrock - Enterprise Architecture

## What It Is

Managed service to access foundation models (Claude, Llama, Titan, Nova) via API. No infrastructure to manage. Pay per token.

## Key Concepts

```
Model invocation: call a model → get response (Converse API)
Inference profiles: cross-region routing for higher throughput (us. prefix)
Guardrails: content filtering, PII detection, topic blocking
Knowledge Bases: RAG (connect models to your data via vector search)
Agents: models that can take actions (call APIs, query DBs)
```

## Enterprise Account Strategy

```
Option A: Centralized (one account for all Bedrock access)
├── All teams call through central account
├── Pro: one place for guardrails, cost tracking, model access
├── Con: single point of failure, blast radius
└── Pattern: API Gateway (central) → Lambda → Bedrock

Option B: Federated (each team account has Bedrock access)
├── Each account enables model access independently
├── Pro: no dependency on central account
├── Con: harder to enforce consistent guardrails, cost tracking
└── Pattern: team account → Bedrock directly

Option C: Hub with guardrails (recommended)
├── Central account runs API layer + guardrails + metering
├── Teams call central API (not Bedrock directly)
├── Pro: consistent governance + team flexibility
└── This is what the TAD-002 describes
```

## Model Selection

| Model | Best For | Speed | Cost |
|-------|---------|-------|------|
| Claude Haiku | Fast tasks, simple queries | Fastest | Cheapest |
| Claude Sonnet | Balance of quality + speed | Medium | Medium |
| Claude Opus | Complex reasoning, analysis | Slowest | Expensive |
| Llama | Open-source, fine-tuning | Medium | Medium |
| Titan | Embeddings, simple text | Fast | Cheap |
| Nova | AWS-native, multimodal | Fast | Cheap |

## Converse API (Always Use This)

```
Why Converse over InvokeModel:
├── Unified format across ALL models (no per-provider body format)
├── Tool use (function calling) built in
├── Multi-turn conversations native
├── Streaming support
└── InvokeModel = provider-specific format (legacy, error-prone)

CRITICAL: always set maxTokens explicitly
├── Default = model maximum (e.g., 64K for Claude)
├── This silently reserves quota (causes ThrottlingException)
└── Set to what you actually need (1024 for most responses)
```

## Guardrails

```
What they filter:
├── Content types: hate, violence, sexual, insults, misconduct
├── PII: SSN, credit cards, phone numbers, email (mask or block)
├── Topics: custom denied topics (e.g., "competitor analysis", "salary info")
├── Word filters: specific blocked words/phrases
└── Grounding: check if response is grounded in provided context

Apply to:
├── Input (before sending to model): block sensitive prompts
├── Output (before returning to user): filter harmful responses
└── Both for maximum protection

IMPORTANT: PII masking only in API response. Original content still in CloudWatch Logs!
For compliance: encrypt CloudWatch Logs with KMS, restrict log access.
```

## Cost Tracking

```
Per-team attribution:
├── Inference profiles with tags (CostCenter, Team)
├── CUR 2.0: query by tag for per-team cost
├── CloudWatch custom metric: tokens per team per day
└── Budget alarms per team: alert at 80%, block at 120%
```

## Key Interview Points

1. "Converse API always. Unified format. Set maxTokens explicitly (default wastes quota)."
2. "Hub with guardrails: central API layer enforces content filtering, PII masking, cost metering."
3. "Guardrails on input AND output. PII masking doesn't protect CloudWatch Logs (encrypt those)."
4. "Cost attribution via inference profile tags + CUR 2.0 + custom CloudWatch metrics."
5. "Cross-region inference profiles (us. prefix) for higher throughput and availability."
