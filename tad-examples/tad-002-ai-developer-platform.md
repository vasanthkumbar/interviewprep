# TAD-002: Enterprise AI Developer Platform

| Field | Value |
|-------|-------|
| **Document ID** | TAD-002 |
| **Title** | Enterprise AI Developer Platform (Claude Code + Bedrock) |
| **Author** | Principal Platform Architect, Infrastructure Design Services |
| **Status** | Draft → Under Review → Approved |
| **Version** | 1.0 |
| **Date** | 2026-07-30 |
| **Reviewers** | CTO Office, Security Architecture, SRE, Developer Experience |
| **Classification** | Internal - Confidential |
| **Depends On** | TAD-001 (Landing Zone) |

---

## 1. Overview & Context

### 1.1 Purpose

This TAD defines the infrastructure architecture for an enterprise AI developer platform enabling 5,000+ developers to use Claude Code and Amazon Bedrock securely, with full governance, cost attribution, and compliance controls.

### 1.2 Business Drivers

| Driver | Requirement |
|--------|-------------|
| Developer Productivity | 30% reduction in time-to-delivery through AI-assisted coding |
| Security | No source code exfiltration, no sensitive data in prompts |
| Cost Control | Per-team cost attribution, budget enforcement, usage visibility |
| Compliance | Audit trail of all AI interactions, responsible AI framework |
| Scale | 5,000 developers across 50+ teams, globally distributed |
| Governance | Model access policies, approved models only, content guardrails |

### 1.3 Scope

**In Scope:**
- Bedrock account strategy and model access architecture
- Claude Code enterprise deployment pattern
- Guardrails, observability, and governance
- Cost attribution and chargeback model
- Network architecture for AI services
- MCP (Model Context Protocol) integration for internal tools

**Out of Scope:**
- Custom model training/fine-tuning
- Application-level RAG implementations (per-app TADs)
- Specific IDE plugin development (DevEx team scope)

---

## 2. Requirements

### 2.1 Functional Requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-01 | Developers can use Claude Code from corporate IDE (VS Code, JetBrains) | Must |
| FR-02 | Bedrock model invocation with guardrails for 50+ application teams | Must |
| FR-03 | Per-team cost attribution and monthly chargeback reporting | Must |
| FR-04 | Model access policies (team X can use Claude Sonnet, not Opus) | Must |
| FR-05 | Content guardrails: block PII in prompts, filter harmful outputs | Must |
| FR-06 | Audit log of all prompts and responses (compliance) | Must |
| FR-07 | MCP integration with internal APIs (Jira, Confluence, GitHub Enterprise) | Should |
| FR-08 | Self-service onboarding for new teams (< 1 day) | Should |
| FR-09 | Token usage dashboards per developer, team, project | Must |

### 2.2 Non-Functional Requirements

| ID | Requirement | Target |
|----|-------------|--------|
| NFR-01 | Model invocation latency (p99) | < 3 seconds |
| NFR-02 | Availability | 99.9% |
| NFR-03 | Concurrent users | 2,000 peak |
| NFR-04 | Max tokens per request | Configurable per team (default: 4096 output) |
| NFR-05 | Cost per developer per month (target) | < $50 average |
| NFR-06 | Onboarding time for new team | < 24 hours |
| NFR-07 | Audit log retention | 7 years |

### 2.3 Constraints

| Constraint | Impact |
|------------|--------|
| Source code must not leave corporate network boundary | Bedrock via PrivateLink only (no public endpoints) |
| Only approved models (no self-hosted, no direct Anthropic API) | All access through centralized Bedrock accounts |
| PCI-scoped code cannot be sent to AI models | Guardrail + developer education |
| Budget hard cap per team per month | Prevents runaway costs from automated agents |
| All interactions auditable for 7 years | CloudTrail + custom audit logging to S3 |

---

## 3. Target State Architecture

### 3.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    AI DEVELOPER PLATFORM                                  │
│                                                                           │
│  Developer Workstation                                                    │
│  ┌──────────────────────┐                                                │
│  │ IDE + Claude Code     │                                                │
│  │ (VS Code/JetBrains)  │                                                │
│  └──────────┬───────────┘                                                │
│             │ HTTPS (corporate network)                                   │
│             ▼                                                             │
│  ┌──────────────────────────────────────────────────────┐                │
│  │            AI Gateway Account                          │                │
│  │                                                        │                │
│  │  ┌─────────────┐  ┌──────────────┐  ┌─────────────┐ │                │
│  │  │ API Gateway  │→│ Lambda Auth   │→│ Bedrock      │ │                │
│  │  │ (private)    │  │ + Rate Limit  │  │ (Converse)  │ │                │
│  │  └─────────────┘  └──────────────┘  └──────┬──────┘ │                │
│  │                                             │        │                │
│  │  ┌─────────────┐  ┌──────────────┐         │        │                │
│  │  │ Guardrails   │←─│ Input/Output │←────────┘        │                │
│  │  │ (PII, toxic) │  │ Filtering    │                  │                │
│  │  └─────────────┘  └──────────────┘                  │                │
│  │                                                        │                │
│  │  ┌─────────────────────────────────────────────────┐  │                │
│  │  │ Observability Layer                              │  │                │
│  │  │ • Token usage per user/team (CloudWatch Metrics) │  │                │
│  │  │ • Cost attribution (custom metrics + tags)       │  │                │
│  │  │ • Audit trail (CloudTrail + S3)                  │  │                │
│  │  │ • Latency/error dashboards                       │  │                │
│  │  └─────────────────────────────────────────────────┘  │                │
│  └──────────────────────────────────────────────────────┘                │
│                                                                           │
│  ┌──────────────────────────────────────────────────────┐                │
│  │            MCP Server Account                          │                │
│  │                                                        │                │
│  │  ┌─────────────┐  ┌──────────────┐  ┌─────────────┐ │                │
│  │  │ MCP Gateway  │  │ Jira Server   │  │ GitHub      │ │                │
│  │  │ (AgentCore)  │  │ (MCP adapter) │  │ Server      │ │                │
│  │  └─────────────┘  └──────────────┘  └─────────────┘ │                │
│  └──────────────────────────────────────────────────────┘                │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Account Strategy

```
OU: AI Platform (within Workloads)
│
├── Account: ai-gateway-prod
│   ├── API Gateway (private, VPC endpoint)
│   ├── Lambda authorizer + request router
│   ├── Bedrock model invocation
│   ├── Guardrails enforcement
│   └── Usage metering + audit logging
│
├── Account: ai-gateway-nonprod
│   └── (mirrors prod for testing)
│
├── Account: ai-bedrock-models
│   ├── Bedrock model access enabled
│   ├── Inference profiles (cross-region)
│   ├── Custom model imports (if needed)
│   └── Provisioned throughput (for high-volume teams)
│
├── Account: ai-mcp-servers
│   ├── MCP server hosting (AgentCore Gateway)
│   ├── Connectors to internal tools
│   └── Tool registry
│
└── Account: ai-observability
    ├── Cost dashboards (per team/developer)
    ├── Usage analytics
    ├── Anomaly detection
    └── Compliance reporting
```

### 3.3 Model Access Architecture

```
Model Access Tiers:

Tier 1: Claude Haiku (fast, cheap - default for all developers)
├── Who: All 5,000 developers
├── Rate limit: 100 requests/minute per user
├── Max output tokens: 4,096
└── Cost: ~$5/developer/month average

Tier 2: Claude Sonnet (balanced - application teams)
├── Who: Approved teams (application to platform team)
├── Rate limit: 50 requests/minute per user
├── Max output tokens: 8,192
└── Cost: ~$30/developer/month average

Tier 3: Claude Opus / Sonnet (thinking) (complex tasks - senior engineers)
├── Who: Principal+ engineers, approved use cases
├── Rate limit: 20 requests/minute per user
├── Max output tokens: 16,384
└── Cost: ~$100/developer/month average

Enforcement:
├── IAM policies on inference profiles control who can invoke which model
├── Lambda authorizer checks team membership against tier assignment
└── Bedrock inference profile tags enable cost tracking per tier
```

---

## 4. Network Architecture

### 4.1 Private Connectivity

```
Developer Workstation (corporate network)
    │
    │ HTTPS (port 443)
    ▼
Corporate Network / VPN
    │
    │ Private DNS resolves ai-gateway.internal.company.com
    ▼
┌─────────────────────────────────────────┐
│ AI Gateway Account VPC                   │
│                                         │
│ VPC Endpoint (API Gateway - private)     │
│    │                                     │
│    ▼                                     │
│ API Gateway (PRIVATE, no public access)  │
│    │                                     │
│    ▼                                     │
│ Lambda (authorizer + orchestrator)       │
│    │                                     │
│    ▼                                     │
│ Bedrock VPC Endpoint (PrivateLink)       │
│    │                                     │
│    ▼ (AWS backbone, never internet)      │
│ Bedrock Service                          │
└─────────────────────────────────────────┘

Key: NO traffic touches the public internet.
     Source code stays within corporate + AWS private network.
```

### 4.2 DNS Configuration

```
Route53 Private Hosted Zone (shared via RAM):
├── ai-gateway.internal.company.com → API Gateway VPC endpoint
├── mcp.internal.company.com → MCP Gateway VPC endpoint
└── ai-docs.internal.company.com → Internal documentation
```

---

## 5. Security Architecture

### 5.1 Authentication & Authorization

```
Authentication Flow:

Developer → Claude Code CLI
    │
    ├── 1. Developer authenticates via corporate SSO (SAML/OIDC)
    │      → Gets short-lived token (1 hour)
    │
    ├── 2. Token presented to AI Gateway API
    │      → Lambda authorizer validates token
    │      → Extracts: user_id, team_id, tier, roles
    │
    ├── 3. Authorization check:
    │      → Is user's team approved for this model?
    │      → Is user within rate limit?
    │      → Is user within budget?
    │
    └── 4. If authorized → invoke Bedrock with team's inference profile
         If denied → return 403 with reason
```

### 5.2 Guardrails Architecture

```
┌──────────────────────────────────────────────────────┐
│                  Guardrails Pipeline                    │
│                                                        │
│  Input (developer prompt):                             │
│  ┌──────────┐   ┌───────────┐   ┌─────────────────┐ │
│  │ PII      │ → │ Sensitive  │ → │ Topic Block     │ │
│  │ Detection │   │ Code      │   │ (no internal    │ │
│  │ (SSN,    │   │ Detection  │   │  secrets, no    │ │
│  │  credit  │   │ (API keys, │   │  competitor     │ │
│  │  cards)  │   │  passwords)│   │  analysis)      │ │
│  └──────────┘   └───────────┘   └─────────────────┘ │
│       │                │                │              │
│       ▼                ▼                ▼              │
│  [BLOCK if PII]  [MASK secrets]  [BLOCK if topic]    │
│                                                        │
│  Output (model response):                              │
│  ┌──────────┐   ┌───────────┐                        │
│  │ Harmful  │ → │ Code      │                        │
│  │ Content  │   │ Injection │                        │
│  │ Filter   │   │ Detection │                        │
│  └──────────┘   └───────────┘                        │
└──────────────────────────────────────────────────────┘
```

### 5.3 Data Protection

| Concern | Control |
|---------|---------|
| Source code exfiltration | PrivateLink only, no public endpoints, VPC endpoint policies |
| PII in prompts | Bedrock Guardrails PII filter (block/mask) |
| Credentials in prompts | Custom regex filter for API keys, passwords, tokens |
| Model responses with harmful content | Bedrock Guardrails content filter |
| Audit trail | Every request logged: user, team, model, tokens, timestamp |
| PCI code to AI | Policy: PCI-scoped repos blocked from Claude Code integration |

---

## 6. Cost Management & Attribution

### 6.1 Cost Architecture

```
Cost Flow:

Bedrock invocation → tagged with:
├── team_id (cost center)
├── user_id (individual tracking)
├── model_id (tier tracking)
├── project_id (optional, for project-level attribution)
└── inference_profile_id (enables CUR 2.0 attribution)

Monthly cost report:
├── Per-team breakdown (chargeback to business units)
├── Per-model breakdown (which models cost most)
├── Per-user top 10 (identify heavy users)
├── Anomaly detection (sudden spikes)
└── Budget vs actual per team
```

### 6.2 Budget Enforcement

```
Budget Tiers:

Team budget (monthly):
├── Small team (< 10 devs): $500/month
├── Medium team (10-30 devs): $2,000/month
├── Large team (30+ devs): $5,000/month
└── Custom (approved by finance): negotiated

Enforcement:
├── 80% budget: Warning notification to team lead
├── 100% budget: Warning + escalation to engineering director
├── 120% budget: Rate limiting applied (reduced requests/min)
├── 150% budget: Hard block (requires VP approval to unlock)

Per-user daily limit:
├── Tier 1: $10/day
├── Tier 2: $50/day
├── Tier 3: $200/day
└── Prevents single developer from exhausting team budget
```

### 6.3 Cost Dashboard

```
CloudWatch Dashboard: "AI Platform Costs"
├── Widget: Total monthly spend (line chart, month-over-month)
├── Widget: Top 10 teams by spend (bar chart)
├── Widget: Cost by model (pie chart: Haiku vs Sonnet vs Opus)
├── Widget: Token usage trend (input vs output tokens)
├── Widget: Cost per request average (efficiency metric)
└── Widget: Budget utilization by team (table with RAG status)
```

---

## 7. Observability

### 7.1 Metrics

| Metric | Source | Alert Threshold |
|--------|--------|----------------|
| Request latency (p99) | API Gateway + Lambda | > 5 seconds |
| Error rate (4xx + 5xx) | API Gateway | > 5% |
| Throttling rate | Bedrock | > 10% of requests |
| Token usage (hourly) | Custom CloudWatch metric | Anomaly detection |
| Cost burn rate (daily) | Custom metric from CUR | > 120% of daily budget |
| Guardrail blocks (hourly) | Bedrock Guardrail metrics | > 50 blocks/hour (investigate) |
| Concurrent users | API Gateway | > 2,000 (capacity alarm) |

### 7.2 Audit Trail

```
Every AI interaction logged:

{
  "timestamp": "2026-07-30T10:15:30Z",
  "user_id": "john.smith@company.com",
  "team_id": "payments-team",
  "model_id": "anthropic.claude-sonnet-4-20250514",
  "input_tokens": 1500,
  "output_tokens": 800,
  "latency_ms": 2300,
  "guardrail_action": "none",
  "cost_usd": 0.0045,
  "request_id": "req-abc123",
  "session_id": "sess-xyz789"
}

Storage: S3 (Log Archive account) → Athena queryable
Retention: 7 years (compliance)
Access: Security team + compliance auditors only
```

---

## 8. MCP Integration

### 8.1 MCP Server Architecture

```
Claude Code (developer machine)
    │
    │ MCP Protocol (stdio or HTTP+SSE)
    ▼
┌─────────────────────────────────────────┐
│ MCP Gateway (AgentCore)                  │
│                                         │
│ Registered MCP Servers:                  │
│ ├── jira-server: Create/query tickets   │
│ ├── github-server: Search code, PRs     │
│ ├── confluence-server: Search docs      │
│ ├── datadog-server: Query metrics       │
│ ├── terraform-server: Plan/apply        │
│ └── internal-api-server: Company APIs   │
│                                         │
│ Security:                                │
│ ├── OAuth2 per-server authentication    │
│ ├── User acts on behalf of themselves   │
│ ├── Scoped permissions per tool         │
│ └── Audit log of all tool invocations   │
└─────────────────────────────────────────┘
```

### 8.2 MCP Security Model

```
Principle: Claude Code acts AS the developer, not as a service account.

Developer authenticates to MCP gateway
    → Gateway checks: does developer have access to Jira?
    → If yes: invoke Jira MCP server with developer's OAuth token
    → Jira sees the request as coming FROM that developer
    → No privilege escalation possible

Audit: every tool call logged with user identity + tool + parameters
```

---

## 9. Risks & Mitigations

| # | Risk | Likelihood | Impact | Mitigation |
|---|------|-----------|--------|------------|
| R1 | Developer sends PCI cardholder data to AI | Medium | Critical | Guardrails PII filter + education + repo-level block list |
| R2 | Cost overrun from automated agents in loops | High | Medium | Per-user daily limits + budget hard caps + anomaly detection |
| R3 | Bedrock throttling during peak hours | Medium | Medium | Provisioned throughput for critical teams, cross-region inference profiles |
| R4 | Prompt injection via MCP tools | Low | High | Input sanitization, tool output validation, sandboxed execution |
| R5 | Model generates insecure code recommendations | Medium | Medium | Output guardrails + mandatory code review process unchanged |
| R6 | Single AI account becomes bottleneck | Low | High | Multi-account model access, regional distribution |
| R7 | Vendor lock-in (Claude/Bedrock specific) | Low | Medium | Abstract via API gateway; can swap model providers without developer impact |

---

## 10. Decision Log

| # | Decision | Options Considered | Choice | Rationale |
|---|----------|-------------------|--------|-----------|
| D1 | Access model | Direct Bedrock access per team account vs centralized gateway | Centralized gateway | Single enforcement point for guardrails, cost control, audit |
| D2 | Network path | Public endpoint + WAF vs PrivateLink only | PrivateLink only | Source code never touches internet. Non-negotiable for fintech. |
| D3 | Cost attribution | AWS tags on Bedrock vs custom metering | Both (tags for CUR + custom for real-time) | Tags give monthly billing; custom gives real-time dashboards |
| D4 | Guardrails | Application-level filtering vs Bedrock Guardrails | Bedrock Guardrails + custom Lambda layer | Bedrock handles PII/toxicity natively; custom for org-specific rules |
| D5 | MCP hosting | Self-managed on ECS vs AgentCore Gateway | AgentCore Gateway | Managed, supports MCP natively, handles auth |
| D6 | Model tiering | Same model for everyone vs tiered access | Tiered (Haiku default, Sonnet/Opus by approval) | Controls cost; 80% of tasks work fine with Haiku |
| D7 | Budget enforcement | Soft limits (alert only) vs hard limits (block) | Progressive (warn → throttle → block) | Hard block on day 1 frustrates developers; progressive gives time to adjust |
| D8 | Audit storage | CloudWatch Logs vs S3 direct | S3 (via Firehose) + Athena | 7-year retention, cost-effective, queryable for compliance |

---

## 11. Rollout Plan

### Phase 1: Pilot (Week 1-4)
- 50 developers from 3 teams
- Claude Haiku only
- Basic guardrails (PII blocking)
- Manual onboarding
- Gather feedback

### Phase 2: Expand (Week 5-8)
- 500 developers, 10 teams
- Add Sonnet tier
- Full guardrails enabled
- Self-service onboarding
- Cost dashboards live

### Phase 3: General Availability (Week 9-12)
- All 5,000 developers
- All tiers available
- MCP integration live
- Full chargeback model active
- Anomaly detection tuned

---

## 12. Approvals

| Role | Name | Status | Date |
|------|------|--------|------|
| Security Architecture | [Name] | ☐ Pending | |
| Data Protection / Privacy | [Name] | ☐ Pending | |
| SRE Lead | [Name] | ☐ Pending | |
| CTO Office | [Name] | ☐ Pending | |
| Finance (cost model) | [Name] | ☐ Pending | |
| Developer Experience Lead | [Name] | ☐ Pending | |
| Compliance (audit requirements) | [Name] | ☐ Pending | |
