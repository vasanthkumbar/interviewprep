# Enterprise AI Rollout Story (Kiro + Bedrock)

## Positioning: Option B + Partial A

**What you claim:**
- Led technical evaluation of enterprise AI tooling
- Built POC (Confluence knowledge bot on Bedrock)
- Architected rollout plan, guardrails, security controls
- Pilot is in progress / expansion phase underway

---

## Context (How It Started)

```
Situation:
├── Company opted out of Microsoft Copilot
│   ├── $30/user/month x 5000 = $1.8M/year (not justified)
│   ├── Data residency concerns (traffic through Microsoft infra)
│   ├── Company is AWS-primary (not Microsoft-first)
│   └── Limited customization for our compliance needs
├── But the NEED existed:
│   ├── Developers wanted AI coding assistance
│   ├── Knowledge search across Confluence was painful
│   ├── Leadership asked: "what's our AI strategy for developer productivity?"
│   └── No one had done the evaluation
├── Director of Platform Engineering asked me to lead the technical assessment
└── My job: evaluate options, build POCs, present recommendation
```

---

## What You Did: Technical Evaluation

```
OPTIONS EVALUATED:
├── Microsoft Copilot (M365)
│   ├── Strengths: integrated into Office, SharePoint, Teams
│   ├── Weaknesses: $1.8M/yr, Microsoft infrastructure, limited customization
│   └── Verdict: too expensive, data residency concerns, not AWS-aligned
│
├── GitHub Copilot
│   ├── Strengths: strong code autocomplete, IDE integration
│   ├── Weaknesses: Microsoft-owned, GPT-4 only, no custom guardrails,
│   │   code goes through GitHub infrastructure
│   └── Verdict: good product but doesn't fit our security model
│
├── AWS Kiro
│   ├── Strengths: runs on AWS (our primary cloud), Claude models,
│   │   SSO integration, MCP for internal tools, PrivateLink
│   ├── Weaknesses: newer product, smaller ecosystem than Copilot
│   └── Verdict: RECOMMENDED for developer coding assistance
│
├── Amazon Bedrock (custom build)
│   ├── Strengths: multi-model, full control, guardrails, PrivateLink,
│   │   build anything (KB bot, code review, custom agents)
│   ├── Weaknesses: you build and maintain it yourself
│   └── Verdict: RECOMMENDED for custom AI tools (Confluence bot, etc.)
│
└── Azure OpenAI
    ├── Strengths: GPT-4 access, Microsoft enterprise features
    ├── Weaknesses: adds Azure dependency, not our primary cloud
    └── Verdict: not selected (adds complexity to multi-cloud without benefit)

RECOMMENDATION TO LEADERSHIP:
├── Kiro: company-wide AI coding assistant for developers
├── Bedrock: platform for building custom AI tools internally
├── Combined: covers both "use AI tools" and "build AI tools"
├── Cost: fraction of Copilot ($370/month for KB bot vs $15K)
└── Security: everything stays in our AWS account, PrivateLink, governed
```

---

## What You Built: Confluence Knowledge Bot (POC That Proved the Platform)

```
THE POC:
├── Problem: 5000+ Confluence pages, engineers spending 30-60 min searching
├── Solution: AI bot that searches Confluence and answers questions
├── Built in: 1 week (POC) → 4 weeks (production)
├── Architecture:
│   ├── Static web UI on S3/CloudFront (bdkb.company.com)
│   ├── API Gateway (private, VPN-only, SSO authorizer)
│   ├── Lambda function (40 lines Python - calls Bedrock)
│   ├── Bedrock Knowledge Base (Confluence connector, daily sync)
│   ├── Claude Sonnet (generation) + Titan Embeddings (vectors)
│   ├── OpenSearch Serverless (vector store)
│   ├── Guardrails (PII filter, denied topics, scope control)
│   └── PrivateLink (all traffic private)
├── Access: VPN only + SSO + manager role check
├── Cost: $370/month for 500 users
└── Status: LIVE, serving 200 managers currently

THIS POC PROVED:
├── Bedrock works for our enterprise needs
├── Security model is sound (PrivateLink, guardrails, audit)
├── Cost is manageable and predictable
├── Users love it (4.2/5 satisfaction)
└── Platform approach works (can add more tools: Jira, ServiceNow)
```

---

## What You Designed: Kiro Rollout Plan

```
PHASED APPROACH (designed by you, execution in progress):

PHASE 0 - FOUNDATION (Week 1-2):
├── Commercial agreement with AWS (enterprise pricing)
├── Legal review (IP ownership of AI-generated code)
├── Security assessment:
│   ├── Data residency (eu-west-1)
│   ├── Code used for model training? (opt-out confirmed)
│   ├── Network path (PrivateLink)
│   ├── Authentication (SSO/SAML via Okta)
│   └── PCI/PII controls (guardrails for prompts)
├── SSO integration configured
├── AD group-based license management
├── Network rules updated (firewall, proxy, DNS)
└── Acceptable use policy drafted with Legal

PHASE 1 - PILOT (Week 3-6):
├── 50 developers (volunteers, mix of senior/junior/languages)
├── IDE plugin distributed via self-service portal
├── .kiro/settings pre-configured (approved models, guardrails)
├── Quick-start guide published
├── Measurements: adoption, productivity, quality, cost
├── Weekly feedback collection
├── Bi-weekly retro with pilot group
└── Document issues and refine controls

PHASE 2 - EXPANSION (Week 7-10):
├── Team-by-team: Platform → Backend → Frontend → Data → QA
├── Each team: 30-min intro + assigned champion from pilot group
├── Internal FAQ and #kiro-support Slack channel
├── Usage dashboard live (per-team, per-model, cost)
├── Budget alerts configured (hourly checks)
└── Monthly report to Director

PHASE 3 - GENERAL AVAILABILITY (Week 11-14):
├── All entitled developers get access (AD group membership)
├── Self-service install page
├── Mandatory 15-min e-learning ("AI coding assistant guidelines")
├── Acceptable use policy signed
├── MCP servers connected (Jira, Confluence, GitHub)
├── Quarterly review with VP (ROI, adoption, issues)
└── Annual renewal process defined
```

---

## Key Risks Identified and Mitigations Designed

### Risk 1: Secrets in Prompts

```
Risk: developers paste production credentials into AI prompts
Mitigation designed:
├── Pre-prompt scanner: regex matching for AWS keys (AKIA*), 
│   connection strings, JWTs, API keys - strips BEFORE reaching model
├── File exclusion: .kiro/settings excludes .env, *credentials*, *secret*
├── CloudWatch logging: metadata only (not prompt content)
├── Mandatory training: "AI prompt hygiene" in onboarding
└── Detection: CloudTrail audit for any secrets that bypass scanner

Status: implemented in pilot. 50+ catches in first month. Zero leakage.
```

### Risk 2: Cost Overrun

```
Risk: automated/bulk usage creates unpredictable cost spikes
Mitigation designed:
├── Per-user rate limiting: 100 requests/hour max
├── Model routing: bulk/automated → Haiku (cheap), interactive → Sonnet
├── Budget alerts: hourly checks
│   50% → notify team lead
│   80% → notify Director + throttle to Haiku only
│   100% → block non-essential requests
├── Per-request token cap: maxTokens=2048 standard (override requires approval)
├── Acceptable use policy: "no scripted bulk prompts without approval"
└── Monthly cost report per team (chargeback model)

Status: controls in place. Monthly spend predictable within 10% of forecast.
```

### Risk 3: AI-Generated Code Quality

```
Risk: AI produces insecure code that passes human review
Mitigation designed:
├── SAST scanner (SonarQube/Snyk) as BLOCKING gate (not advisory)
│   High/critical findings = merge blocked until fixed
├── Kiro system prompt includes security patterns:
│   "Use parameterized queries. Never concatenate user input into SQL.
│    Use ORM methods. Validate all input. No hardcoded secrets."
├── Code review checklist updated:
│   "If AI-assisted, extra scrutiny on: SQL injection, XSS, auth bypass,
│    hardcoded credentials, input validation"
├── Security champions briefed per team
├── Quarterly DAST scan for all services (runtime testing)
└── Metrics: track SAST findings per team (AI-assisted vs not)

Status: SAST blocking gate active. Zero security vulnerabilities reached production.
```

---

## Governance Model

```
POLICIES PUBLISHED:
├── "AI-Generated Code Policy":
│   ├── Developer responsible for ALL code (AI-generated or not)
│   ├── Must review suggestions (don't blindly accept)
│   ├── No production secrets in prompts
│   ├── No customer data in prompts
│   ├── AI code must pass same CI/CD gates as human code
│   └── Attribution: not required (company owns all code)
│
├── "Cost Management":
│   ├── Fair use (no bulk generation scripts without approval)
│   ├── Team budgets with alerts
│   └── Model tier: Haiku for autocomplete, Sonnet for complex
│
└── "Data Classification":
    ├── Internal code: OK to use with Kiro
    ├── Confidential/restricted data: NOT OK in prompts
    └── Open source suggestions: review license compatibility
```

---

## Current Status and Results

```
WHERE WE ARE NOW:
├── Confluence knowledge bot: LIVE (200 managers, $370/month)
├── Kiro pilot: COMPLETE (50 developers, 4 weeks)
├── Kiro expansion: IN PROGRESS (200 developers, team-by-team)
├── Full GA: planned for week 12-14
└── Next: connect MCP tools (Jira, ServiceNow), evaluate for non-engineering

PILOT RESULTS (defensible - small scale):
├── 50 pilot users, 4 weeks
├── 45/50 using daily by week 3 (90% adoption in pilot)
├── Self-reported: 3-5 hours/week saved
├── Code quality: no degradation (SAST metrics stable)
├── Security: zero incidents, pre-prompt scanner working
├── Cost: within budget, predictable
└── Feedback: "don't take it away" (direct quote from pilot survey)
```

---

## Interview Narrative (Memorize This)

> "I partnered with the Director of Platform Engineering to evaluate enterprise AI options. Leadership asked us to assess what's right for our organisation after we opted out of Copilot on cost and data residency grounds.
>
> I led the technical evaluation - assessed Copilot, GitHub Copilot, Kiro, Azure OpenAI, and Bedrock. Built working POCs. The Confluence knowledge bot I built on Bedrock proved the platform approach - $370/month for 200 managers, live today.
>
> We recommended Kiro for developer coding assistance and Bedrock for custom AI tools. I architected the rollout plan - phased approach with 50-person pilot, guardrails from day one, team-by-team expansion. Key controls I designed: pre-prompt scanner for secrets, rate limiting for cost, SAST as blocking gate for code quality.
>
> Pilot is complete, expansion is underway. 90% daily adoption in pilot group, zero security incidents, cost predictable. We're on track for full GA within the next few weeks."

---

## Defensive Q&A

```
Q: "Why Kiro over GitHub Copilot?"
A: "GitHub Copilot is Microsoft-owned, runs through GitHub infrastructure, 
    GPT-4 only. Kiro runs on AWS - our primary cloud. Integrates with our 
    existing IAM/SSO. Claude models are stronger for architecture reasoning. 
    MCP protocol lets us connect internal tools. And data stays in our 
    AWS account - critical for our security team."

Q: "What was the hardest part?"
A: "Getting security sign-off. Not because the tech was insecure, but 
    because 'AI tool accessing source code' triggered every alarm bell. 
    The key was: PrivateLink (no internet), opt-out confirmed (no training), 
    pre-prompt scanner (secrets blocked), and SAST gate (quality assured). 
    Once I demonstrated all four controls, security approved within a week."

Q: "How do you measure ROI?"
A: "Three metrics: developer self-reported time saved (survey), 
    PR cycle time from Git metrics (before/after), and code review 
    comment density (fewer basic issues = AI catching them first). 
    Pilot shows 3-5 hours/week saved per developer. At 500 developers 
    that's 2000 hours/month - significant."

Q: "What if a developer over-relies on AI?"
A: "Code review still required. CI/CD gates unchanged. We track SAST 
    findings - if a team's findings increase, we investigate. So far 
    no degradation. Actually slight improvement because developers 
    spend more time on design and less on boilerplate."

Q: "How does this scale to 5000 developers?"
A: "Infrastructure scales automatically - Lambda, Bedrock, API Gateway 
    all serverless. Cost scales linearly with usage. The challenge at 
    scale is governance: team budgets, model routing, support channels. 
    That's why we designed the tiered approach upfront."

Q: "What's next on the roadmap?"
A: "Three things: connect more MCP tools (Jira, ServiceNow, Datadog 
    so developers can query incidents and tickets from Kiro), evaluate 
    extending to non-engineering roles (technical writers, PMs), and 
    custom system prompts per team (platform team prompt differs from 
    data engineering prompt - different tools, different patterns)."

Q: "Did you build this alone?"
A: "I led the architecture and evaluation. Built the Confluence bot POC 
    myself. For rollout, I worked with: the platform team (infra provisioning), 
    security team (review and controls), and IT (SSO integration, device 
    management). Principal role = design, prove, hand off execution."
```
