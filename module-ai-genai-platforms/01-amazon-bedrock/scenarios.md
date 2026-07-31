# Amazon Bedrock - Scenarios

## Scenario 1: Design Enterprise Bedrock Access for 5000 Developers

> "Roll out Bedrock access to 5000 developers across 50 teams. Need: cost control, model governance, audit trail, security. Design the architecture."

**Answer:**
```
Architecture: centralized AI Gateway pattern

AI Gateway Account:
├── API Gateway (private, VPC endpoint access only)
├── Lambda authorizer: validates SSO token, extracts team + tier
├── Lambda orchestrator: applies guardrails, invokes Bedrock, meters usage
├── Bedrock Guardrails: PII filter, content filter, topic blocking
├── CloudWatch: custom metrics (tokens per team, cost per team)
├── S3: full audit log (every prompt + response, encrypted, 7-year retention)
└── Budgets: per-team alerts + throttling at limits

Model access tiers:
├── Tier 1 (all devs): Claude Haiku (fast, cheap, 100 req/min limit)
├── Tier 2 (approved teams): Claude Sonnet (50 req/min, needs approval)
├── Tier 3 (senior engineers): Claude Opus (20 req/min, VP approval)
└── Enforcement: Lambda checks team tier before invoking model

Network: PrivateLink only (never internet). Source code stays private.
Authentication: corporate SSO → short-lived tokens (1 hour expiry).
Cost: per-team budget with progressive enforcement (warn → throttle → block).
```

## Scenario 2: Bedrock Throttling During Peak Hours

> "Developers report ThrottlingException from Bedrock during morning hours (9-10am). How do you diagnose and fix?"

**Answer:**
```
Diagnosis:
├── Check: is maxTokens set explicitly in every call?
│   If NOT: default is model max (64K for Claude). Reserves 64K of quota per call!
│   Even if response is 500 tokens, Bedrock reserved 64K from your quota.
│   Fix: set maxTokens to actual need (e.g., 2048).
│
├── Check: CloudWatch metric InvocationThrottles by model
│   If one model: hitting per-model quota
│   Fix: request quota increase OR use cross-region inference profile
│
├── Check: are all developers hitting same region?
│   Fix: use inference profiles with us. prefix (distributes across US regions)

Solutions:
├── Immediate: set maxTokens=2048 on all calls (reduces quota reservation by 30x)
├── Short-term: cross-region inference profiles (us.anthropic.claude-sonnet-4)
├── Medium-term: request quota increase via Service Quotas
└── Long-term: provisioned throughput for high-volume teams (guaranteed capacity)
```

## Scenario 3: Guardrails Blocking Legitimate Developer Queries

> "Developers complain the PII guardrail is blocking code-related prompts that mention email formats or phone number patterns (regex examples). How to fix without removing protection?"

**Answer:**
```
Problem: PII regex detection is too aggressive. Treats code patterns as PII.

Options:
├── Option 1: Adjust guardrail sensitivity
│   ├── PII filter has strength levels (LOW, MEDIUM, HIGH)
│   ├── Reduce from HIGH to MEDIUM for code-focused use case
│   └── Trade-off: might miss some real PII

├── Option 2: Custom PII regex exclusions
│   ├── Pre-process input: detect if content is "code" (regex patterns, variable names)
│   ├── If code context: skip PII filter, use code-specific rules instead
│   └── Implement in Lambda layer before guardrails

├── Option 3: Separate guardrail policies per use case
│   ├── Code-generation guardrail: relaxed PII, strict code security
│   ├── General Q&A guardrail: strict PII, standard content
│   ├── Route requests to correct guardrail based on use case tag
│   └── Best approach: different rules for different contexts

Recommendation: Option 3. Different guardrails for code vs general.
Code context: focus on secret detection (API keys, passwords) not email regex.
General context: full PII filtering.
```

## Scenario 4: Cost Overrun from AI Agent Running in Loop

> "A developer built an agent that calls Bedrock in a loop (researching a topic). It consumed $2,000 in tokens in one afternoon before anyone noticed. Prevent recurrence."

**Answer:**
```
Immediate: killed the process, reviewed the code.

Prevention architecture:
├── Per-request token limit: maxTokens explicitly set (API level)
├── Per-session budget: Lambda tracks cumulative tokens per session
│   If session exceeds $10: terminate and return error
├── Per-user daily limit: $50/day per developer
│   Lambda checks running total before each invocation
├── Per-team monthly budget: $2,000/month
│   Budget alarm at 80%, throttle at 100%, block at 120%
├── Anomaly detection: CloudWatch anomaly on per-user token consumption
│   Alert if developer suddenly 10x their normal usage
└── Agent guardrails:
    ├── Max iterations per agent run: 10 (hard stop)
    ├── Max total tokens per agent run: 50,000
    └── Timeout: 5 minutes max per agent session

Cost metering in Lambda:
├── Each invocation: log input_tokens + output_tokens + estimated cost
├── Running total per user stored in DynamoDB
├── Check BEFORE each call: "will this exceed limit?"
├── If yes: return 429 with "daily budget exceeded, retry tomorrow"
```

## Scenario 5: Migrating from Direct Anthropic API to Bedrock

> "Team has been using Anthropic's API directly (api.anthropic.com). Security says this must move to Bedrock (enterprise controls, private network). Plan the migration."

**Answer:**
```
Why migrate:
├── Direct API: traffic to internet, no guardrails, no central cost tracking
├── Bedrock: PrivateLink (private), guardrails, IAM auth, org-wide governance
└── Same models (Claude), different access pattern

Migration plan:
├── Week 1: Set up Bedrock access in team's account
│   ├── Enable model access (Claude Sonnet)
│   ├── Create IAM role with bedrock:InvokeModel permission
│   └── VPC endpoint for bedrock-runtime (private access)
│
├── Week 2: Code changes
│   ├── Replace: anthropic SDK → AWS SDK (Converse API)
│   ├── Change: API key auth → IAM role (SigV4 signing)
│   ├── Change: endpoint from api.anthropic.com → VPC endpoint
│   ├── Set: maxTokens explicitly (wasn't required in Anthropic API)
│   └── Test: validate responses match (same model, minor format differences)
│
├── Week 3: Add governance
│   ├── Guardrails attached to invocations
│   ├── CloudWatch metrics for cost tracking
│   ├── Budget alarms set
│   └── Audit logging enabled
│
├── Week 4: Cutover
│   ├── Route traffic to Bedrock
│   ├── Revoke Anthropic API key
│   ├── Verify: all traffic via Bedrock (no direct API calls remaining)
│   └── Monitor: latency, errors, cost for first week

Key differences to handle:
├── Request format: Anthropic messages format → Converse API format (minor)
├── Streaming: both support it, but different event structure
├── Tool use: Converse API has native tool support
└── Rate limits: Bedrock has per-model quotas (may need increase)
```
