# Enterprise AI Evaluation Process (How It Actually Works)

---

## The Order (Internal First, Vendors Second)

```
STEP 1: Internal research (YOU do first - before talking to vendors)
├── Read docs, pricing pages, whitepapers
├── Try free tiers / trials (hands-on)
├── Build quick POCs yourself
├── Talk to peers (other companies who've used it)
├── Form YOUR opinion FIRST (so vendors can't sell you what you don't need)

STEP 2: Vendor engagement (THEN you talk to sales teams)
├── Request enterprise pricing (public != enterprise pricing)
├── Technical deep-dives with their Solutions Architects
├── Security questionnaires (you send THEM your requirements)
├── References (ask for similar customers)
└── POC support (vendors help you run a pilot)

STEP 3: Internal decision (paper, committee, sign-off)
├── Comparison document / architecture decision record
├── Present to Architecture Review Board
├── Security team sign-off
├── Procurement / Legal (contract)
└── Decision made
```

---

## Week by Week

```
WEEK 1-2: INTERNAL RESEARCH (no vendors)
├── You + 1-2 senior engineers
├── Check basic requirements per option:
│   ├── SSO integration? (must have)
│   ├── Data residency in our region? (must have)
│   ├── PrivateLink/private connectivity? (must have)
│   ├── SOC2/ISO27001 certified? (compliance)
│   └── Supports our languages/IDEs? (practical)
├── Eliminate options that don't meet basics
├── Build quick POC for remaining (1-2 days each)
└── Output: shortlist + initial assessment

WEEK 3-4: VENDOR ENGAGEMENT
├── AWS account team (you already have TAM/SA):
│   ├── "Evaluating Kiro + Bedrock for enterprise"
│   ├── They arrange: call with product specialists
│   ├── You ask: pricing, roadmap, support, SLA
│   ├── They provide: enterprise discount, support contact
│   └── They help: pilot environment, reference customers
│
├── Microsoft (for Copilot comparison):
│   ├── Microsoft account rep (you have one if using M365)
│   ├── "Walk us through Copilot enterprise deployment"
│   ├── They present: features, security, pricing
│   └── You push: "data residency? custom guardrails? cost at scale?"
│
├── Security questionnaire sent to each vendor:
│   "Where is data processed? Encrypted how? SOC2 report?
│    Penetration test results? Data retention?"
│   Vendors respond (1-2 weeks)
│   Security team reviews answers

WEEK 5-6: STRUCTURED PILOT (optional)
├── 10 devs try Kiro, 10 try GitHub Copilot
├── Same tasks, same codebase
├── Compare: speed, quality, satisfaction, cost
└── Output: pilot report with data

WEEK 7-8: DECISION AND SIGN-OFF
├── Write comparison paper (weighted scoring matrix)
├── Present to: Architecture Review Board, Security, Director/VP
├── Contract signed
└── Move to implementation
```

---

## The Comparison Document You Produce

```
ENTERPRISE AI TOOLING EVALUATION
Author: Vasanth Kumar, Principal Platform Architect
Reviewed by: Director of Platform Engineering

| Criteria (weighted)    | Copilot | GitHub CP | Kiro | Bedrock |
|------------------------|---------|-----------|------|---------|
| Data residency (25%)   | 2/5     | 2/5       | 5/5  | 5/5     |
| Cost at scale (20%)    | 1/5     | 3/5       | 4/5  | 5/5     |
| Integration (20%)      | 3/5     | 4/5       | 4/5  | 5/5     |
| Customization (15%)    | 2/5     | 2/5       | 4/5  | 5/5     |
| Security controls (10%)| 3/5     | 3/5       | 4/5  | 5/5     |
| Maturity (10%)         | 5/5     | 5/5       | 3/5  | 4/5     |
| WEIGHTED TOTAL         | 2.3     | 2.9       | 4.1  | 4.9     |
```

---

## Copilot vs Kiro vs Bedrock - Quick Comparison

```
MICROSOFT COPILOT (M365):
├── What: AI assistant integrated into Office apps (Word, Excel, Teams)
├── Strengths: instant integration with M365, SharePoint search
├── Weaknesses:
│   ├── $30/user/month x 5000 = $1.8M/year
│   ├── Data through Microsoft infrastructure
│   ├── Limited customization (can't add your own guardrails)
│   ├── Locked to GPT-4 model
│   └── Not AWS-aligned
├── Verdict: opted out (cost, data residency, not our cloud)

GITHUB COPILOT:
├── What: AI code completion in IDE
├── Strengths: strong autocomplete, mature product
├── Weaknesses:
│   ├── Microsoft-owned, GitHub infrastructure
│   ├── GPT-4 only, can't choose model
│   ├── No custom guardrails
│   ├── Code goes through GitHub servers
│   └── No MCP for internal tools
├── Verdict: good but doesn't fit our security model

AWS KIRO:
├── What: AI coding assistant (IDE integration)
├── Strengths:
│   ├── Runs on AWS (our primary cloud)
│   ├── Claude models (strong for code + architecture)
│   ├── SSO integration with our existing Okta/Entra ID
│   ├── MCP for internal tools (Jira, Confluence, etc.)
│   ├── PrivateLink available
│   └── Fits our cloud strategy
├── Weaknesses: newer product, smaller ecosystem
├── Verdict: RECOMMENDED for developer coding assistance

AMAZON BEDROCK:
├── What: API to call AI models (build custom tools)
├── Strengths:
│   ├── Multi-model (Claude, Llama, Nova - not locked in)
│   ├── Full AWS integration (IAM, PrivateLink, CloudTrail)
│   ├── Guardrails native
│   ├── Build anything: KB bot, code review, custom agents
│   └── Already in our landing zone
├── Weaknesses: you build and maintain
├── Verdict: RECOMMENDED for custom AI tools platform
```

---

## Why Company Opted Out of Copilot

```
DECISION RATIONALE (what you present to leadership):

1. COST: $1.8M/year vs <$50K/year (Kiro + Bedrock combined)
2. DATA RESIDENCY: Copilot routes through Microsoft. Ours stays in AWS.
3. CLOUD STRATEGY: we're AWS-primary. Adding Microsoft dependency = complexity.
4. CUSTOMIZATION: can't enforce our specific guardrails (PCI, denied topics)
5. LOCK-IN: Copilot = GPT-4 only. Bedrock = multi-model, switch anytime.
6. CONTROL: can't audit prompt content, can't set per-team limits

WHAT WE CHOSE INSTEAD:
├── Kiro: developer coding assistance (same job as Copilot for devs)
├── Bedrock: custom AI tools (Confluence bot, future: code review, agents)
├── Combined cost: fraction of Copilot
└── Full control: data, models, guardrails, audit - all ours
```

---

## Interview Narrative

> "I led a structured evaluation: internal POCs first to form our own opinion, then vendor engagement for enterprise pricing and security deep-dives. Produced a weighted comparison matrix, presented to Architecture Review Board. Decision was clear: Kiro + Bedrock. Data stays in our AWS account, cost is a fraction of Copilot, and we have full customization. The key was doing hands-on POCs before talking to vendors - you make better decisions when you already know the technology."
