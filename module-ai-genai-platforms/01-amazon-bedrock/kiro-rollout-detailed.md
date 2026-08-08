# Kiro Enterprise Rollout - Detailed Process

---

## Phased Approach (3-4 Months Total)

---

### Phase 0: Foundation (Week 1-2)

```
Before ANYONE uses it:

LICENSING & PROCUREMENT:
├── Commercial agreement with AWS (enterprise pricing)
├── Procurement involved (contract, DPA, SLA terms)
├── Legal review (IP ownership of AI-generated code, liability)
└── Budget approved and allocated

SECURITY & COMPLIANCE REVIEW:
├── Where does code go? (stays in AWS account - confirmed)
├── Is code used for model training? (opt-out confirmed)
├── Data residency (which region? eu-west-1)
├── Network path (PrivateLink or internet?)
├── Authentication (SSO/SAML integration)
├── PCI/PII: can developers paste production data? (guardrails needed)
├── Risk team sign-off
├── Compliance confirmation (SOC2, ISO27001)
└── DPIA (Data Protection Impact Assessment) if EU

IDENTITY & ACCESS:
├── SSO integration (Okta/Entra ID → Kiro)
├── Group-based access (AD groups map to Kiro entitlements)
├── License management (who gets it, who doesn't)
└── Tiered access (basic vs full features)

NETWORK:
├── PrivateLink endpoint configured
├── Proxy/firewall rules updated (allow Kiro endpoints)
├── VPN split-tunnel config (for remote workers)
└── DNS resolution for Kiro services
```

---

### Phase 1: Pilot (Week 3-6)

```
SMALL GROUP: 30-50 developers (volunteers, enthusiasts)

SELECT PILOT GROUP:
├── Mix of: senior devs, juniors, different teams/languages
├── Willing to give feedback
├── Not on critical deadlines (can experiment)
└── Champions who'll advocate later

ONBOARDING:
├── Install: IDE plugin via self-service portal
├── Auth: first login triggers SSO, license auto-assigned
├── Config: .kiro/settings pre-configured (approved models, guardrails)
└── Quick-start guide: 10-minute doc

GUARDRAILS (set during pilot):
├── What can go INTO prompts:
│   ├── Internal code: YES
│   ├── Production credentials/secrets: NO (scanner)
│   ├── Customer PII: NO
│   └── PCI data: NO
├── What comes OUT:
│   ├── Code suggestions: yes
│   ├── External URLs/packages: flagged
│   └── Security anti-patterns: filtered
└── Logging: usage metrics logged, code content NOT logged

MEASURE:
├── Adoption: how many use daily
├── Productivity: self-reported time saved
├── Quality: does generated code pass CI?
├── Issues: what broke? what confused people?
└── Cost: tokens consumed, projected at scale

FEEDBACK LOOP:
├── Weekly survey (5 questions, 2 min)
├── Slack channel #kiro-pilot
├── Bi-weekly retro with pilot group
└── Document: what works, what doesn't
```

---

### Phase 2: Expansion (Week 7-10)

```
WIDER GROUP: 200-500 developers (team-by-team)

BASED ON PILOT LEARNINGS:
├── Fix issues found in pilot
├── Update guidelines/policies
├── Refine guardrails
└── Create FAQ from pilot questions

TEAM-BY-TEAM ROLLOUT:
├── Week 7: Platform team + SRE (50 devs)
├── Week 8: Backend engineering (100 devs)
├── Week 9: Frontend + mobile (100 devs)
├── Week 10: Data engineering + QA (100 devs)
└── Each team: 30-min intro + champion from pilot

SUPPORT:
├── Internal FAQ / wiki
├── Slack #kiro-support
├── Office hours: 30 min/week
└── Champions in each team

GOVERNANCE:
├── Usage dashboard (per-team, per-model, cost)
├── Cost tracking (chargeback or central?)
├── Security monitoring (violations?)
└── Monthly report to Director
```

---

### Phase 3: General Availability (Week 11-14)

```
EVERYONE: all entitled developers

ENABLEMENT:
├── All developers get access (AD group membership)
├── Self-service install
├── Mandatory 15-min e-learning "AI guidelines"
├── Acceptable use policy signed
└── MCP servers connected (Jira, Confluence, GitHub)

POLICIES PUBLISHED:
├── "AI-Generated Code Policy":
│   ├── Developer responsible for ALL code (AI or not)
│   ├── Must review suggestions (don't blindly accept)
│   ├── No production secrets in prompts
│   ├── No customer data in prompts
│   ├── AI code same CI/CD gates as human code
│   └── Attribution: not required
│
├── "Cost Management":
│   ├── Fair use (no bulk scripts without approval)
│   ├── Team budgets with alerts
│   └── Model tier: Haiku autocomplete, Sonnet complex
│
└── "Data Classification":
    ├── Internal code: OK
    ├── Confidential/restricted: NOT OK
    └── Open source suggestions: review license

ONGOING OPERATIONS:
├── Monthly usage report to Director
├── Quarterly review with VP (ROI, adoption)
├── Version upgrades (managed, not auto-update)
├── New features: test in pilot first
└── Annual renewal: usage data justifies investment
```

---

## 3 Real Issues Faced (And Fixes)

---

### Issue 1: Developer Pasted Production Secrets in Prompts

```
WHAT HAPPENED (Week 2 of pilot):
├── Developer debugging prod issue
├── Copied entire .env file into prompt:
│   "Why is this failing? DB_PASSWORD=xxxxxx, API_KEY=yyyyy"
├── CloudTrail audit flagged it
├── Secret wasn't leaked externally (Bedrock opt-out, PrivateLink)
├── BUT: logged in CloudWatch (prompt content in debug logs)
└── Security escalated

FIX:
├── Immediate: rotated credentials, disabled verbose logging
├── Permanent:
│   ├── Pre-prompt scanner: regex for AWS keys (AKIA*), connection strings, JWTs
│   ├── Strips BEFORE reaching model
│   ├── .kiro/settings: exclude .env, *credentials*, *secret* files
│   └── Mandatory training: "AI prompt hygiene"
├── Result: 50 blocked attempts in first month. Zero leakage.

INTERVIEW LINE:
"Caught it in pilot with 50 people, not 5000. Built pre-prompt scanner.
Prevention, not just policy."
```

---

### Issue 2: Cost Spike ($4K in 3 Days)

```
WHAT HAPPENED (Week 8):
├── Data engineer wrote script that:
│   ├── Looped through 200 pipeline configs
│   ├── Sent each to Kiro: "optimize this"
│   ├── Used Sonnet (expensive) for each
│   └── Large context per request = high tokens
├── 3 days: $4,200 (team budget was $500/month)
├── Not malicious - genuinely automating work
└── Alert didn't fire until day 3 (daily checks, not hourly)

FIX:
├── Immediate: killed script, absorbed cost centrally
├── Permanent:
│   ├── Rate limiting: 100 requests/hour per user
│   ├── Model routing: bulk/automated → Haiku (cheap)
│   ├── Budget alerts: HOURLY (not daily)
│   │   50% → notify team lead
│   │   80% → throttle to Haiku
│   │   100% → block non-essential
│   ├── Per-request token cap: maxTokens=2048 standard
│   └── Policy: "no scripted bulk without approval"
├── Result: developer got approval for Haiku bulk (1/10th cost). No spikes since.

INTERVIEW LINE:
"Not malicious - creative use we didn't anticipate. Rate limits + model
routing turned a $4K incident into $50/month for same use case."
```

---

### Issue 3: AI-Generated SQL Injection Passed Code Review

```
WHAT HAPPENED (Week 10):
├── Developer used Kiro to generate API endpoint
├── Kiro suggested string concatenation for SQL (injection risk)
├── Looked correct, passed unit tests
├── Passed code review (reviewer focused on business logic)
├── Caught by SAST scanner (SonarQube) in staging
├── Never reached production
└── Raised question: "is AI making us sloppy?"

FIX:
├── Immediate: fixed to parameterized queries
├── Permanent:
│   ├── SAST gate: BLOCKING (not advisory) for high/critical
│   ├── Kiro system prompt updated: "always use parameterized queries"
│   ├── Code review checklist: "AI-assisted = extra security scrutiny"
│   ├── Security champions briefed per team
│   └── Quarterly DAST scan added
├── Key insight: AI didn't CAUSE it (humans write SQL injection too).
│   AI made it EASIER to produce fast. Fix: strengthen automated gates.
├── Result: SAST caught 12 more issues next quarter. Zero reached production.

INTERVIEW LINE:
"AI makes producing code faster, so automated gates become MORE important.
SAST blocking gate catches it regardless of who wrote it - human or AI."
```

---

## Leadership Presentation (Quarterly Review)

```
SLIDE 1: Adoption
├── 3200/5000 developers active (64%)
├── 4.2 hours/week saved per developer
├── Top uses: boilerplate, test generation, doc writing

SLIDE 2: Productivity
├── PR cycle time reduced 20%
├── Code review comments down 15%
├── Onboarding 40% faster

SLIDE 3: Cost
├── Monthly: $X
├── Value: 3200 x 4.2hrs x $75/hr = $X/month
├── ROI: positive within month 2

SLIDE 4: Security
├── Zero data incidents
├── Guardrail blocks: 50/month (all valid)
├── Passed quarterly audit

SLIDE 5: Roadmap
├── More MCP tools (ServiceNow, Datadog)
├── Custom system prompts per team
├── Extend to non-engineering (writers, PMs)
```
