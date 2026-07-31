# DDoS & Edge Security - Scenarios

## Scenario 1: Application Under Active DDoS Attack

> "Your customer-facing API is receiving 10x normal traffic. Legitimate users getting 503s. CloudWatch shows ALB connections maxed out. You suspect DDoS. What do you do?"

**Answer:**
```
Immediate (first 5 minutes):
├── Check: is Shield Advanced enabled? If yes: engage DRT (AWS DDoS Response Team)
│   aws support create-case → severity "critical" → DRT responds
├── Check CloudWatch: ALB metrics (request count, 5xx, target response time)
├── Check WAF: is there a rate-limiting rule? Reduce threshold immediately.
│   If no WAF: add one NOW (emergency change)
└── Check: is CloudFront in front? If not: add it (absorbs attack at edge)

If Shield Advanced active:
├── DRT analyzes traffic patterns
├── Creates custom mitigations (specific to this attack)
├── Cost protection: AWS credits scaling costs caused by attack
└── 24/7 support until attack subsides

If only Shield Standard:
├── You're on your own for L7 mitigation
├── WAF rate limiting: set to 500 req/5min per IP (aggressive)
├── WAF geographic block: if attack from specific countries
├── WAF IP reputation: enable AWS managed IP reputation rule
└── CloudFront: enable geographic restrictions, request limiting

Post-attack:
├── Analyze: what IPs, what patterns, what was targeted
├── Permanent WAF rules based on attack pattern
├── Consider: Shield Advanced ($3K/month) if not already enabled
└── Document: incident report, response timeline, lessons learned
```

## Scenario 2: WAF Rule Blocking Legitimate API Requests

> "After enabling AWS Managed Rules, 5% of legitimate API requests return 403 Forbidden. How do you investigate and fix without removing protection?"

**Answer:**
```
Investigate:
├── WAF logs (S3/CloudWatch): filter for BLOCK actions
├── Find: which specific rule is triggering?
│   Look at: ruleGroupId + terminatingRuleId in logs
├── Common culprits:
│   ├── SQLi rule matching JSON bodies with SQL-like syntax
│   ├── XSS rule matching HTML in API payloads (legitimate for CMS)
│   └── SizeRestriction rule for large POST bodies

Fix options (from least to most impact):

1. Scope down the rule (best):
   ├── Change rule action from BLOCK to COUNT
   ├── Add label match: only block if MULTIPLE rules trigger
   └── Exclude specific URI paths from rule evaluation

2. Custom rule exception:
   ├── Create custom rule BEFORE managed rules:
   │   "IF path = /api/content AND method = POST → ALLOW (skip other rules)"
   └── Legitimate traffic bypasses, everything else still checked

3. Request transformation:
   ├── Body inspection limited to first 8KB? Increase.
   ├── URL encoding issues? Enable URL decode transformation.
   └── Content-type specific: skip body inspection for multipart/form-data

Never: just disable the managed rule group entirely (removes all protection)
Always: COUNT mode first (log without blocking) → tune → then BLOCK
```

## Scenario 3: Protecting API from Bot Scraping

> "Competitors are scraping your pricing API (public). 1000s of requests from rotating IPs. Rate limiting helps but they stay just under threshold. How do you stop sophisticated bots?"

**Answer:**
```
Layer 1: WAF Bot Control (paid managed rule)
├── Detects: known bot signatures, headless browsers, automated tools
├── Challenges: CAPTCHA or silent challenge for suspected bots
├── Token-based: legitimate clients get token, bots don't
└── ~$10/month + $1/million requests analyzed

Layer 2: API keys + authentication
├── Require API key for pricing endpoint
├── Rate limit per API key (not per IP)
├── Revoke keys that abuse (easier to track than IPs)
└── Free tier: 100 requests/day. Paid: unlimited.

Layer 3: Request fingerprinting
├── WAF custom rule: inspect headers, user-agent, TLS fingerprint
├── Legitimate browsers have consistent fingerprints
├── Bots often: missing headers, unusual user-agent, TLS anomalies
└── Block or challenge requests with bot-like fingerprints

Layer 4: Response obfuscation
├── Randomize HTML structure (breaks scrapers that parse DOM)
├── Return pricing as image (can't easily extract text)
├── Add honeypot fields (invisible to users, scrapers grab them → detected)
└── Rate-limit per session (not just per IP)

Recommendation: Bot Control + API keys + rate per key. Covers 95% of scraping.
```

## Scenario 4: Multi-Region DDoS Protection Strategy

> "Active-active app in us-east-1 and eu-west-1. Both regions serve traffic. Design DDoS protection that covers both."

**Answer:**
```
Architecture:
├── CloudFront (global, single distribution):
│   ├── Origins: ALB us-east-1 + ALB eu-west-1 (origin groups with failover)
│   ├── WAF attached to CloudFront (one rule set protects both regions)
│   ├── Shield Advanced on CloudFront distribution
│   └── Absorbs attacks at edge regardless of which region is targeted
│
├── Per-region (defense in depth):
│   ├── Shield Advanced on ALBs (both regions)
│   ├── WAF on ALBs (same rules, but region-specific if needed)
│   └── Auto-scaling configured for burst capacity
│
├── Route53 (DNS):
│   ├── Shield Advanced on hosted zone (DNS-level DDoS protection)
│   └── Health checks for failover if one region overwhelmed

Key: CloudFront is the single entry point. Attack hits edge, never reaches origin.
If attacker bypasses CloudFront (direct to ALB IP): ALB is private (no public IP when behind CF).
```

## Scenario 5: Cost Justification for Shield Advanced

> "Shield Advanced costs $3K/month. CFO asks why we need it when Shield Standard is free. Justify."

**Answer:**
```
Shield Standard (free):
├── Protects against: known L3/4 attacks (SYN flood, UDP reflection)
├── Automatic, no configuration
├── No visibility into attacks (no metrics)
├── No support during attack (you're alone)
└── No cost protection (you pay for scaling caused by attack)

Shield Advanced ($3K/month):
├── Everything Standard does PLUS:
├── L7 application-layer DDoS protection
├── DDoS Response Team (DRT): AWS experts help during attack 24/7
├── Cost protection: credits for scaling caused by DDoS
├── Real-time metrics: see attack happening (CloudWatch)
├── Health-based detection: detects when YOUR app is impacted (not just traffic spike)
├── Custom mitigations: DRT creates rules specific to your attack
└── Proactive engagement: DRT contacts YOU if they detect attack

ROI calculation:
├── Last year's 1-hour outage from DDoS: $200K revenue lost + $50K emergency response
├── Shield Advanced annual: $36K
├── Pays for itself if prevents ONE 15-minute outage
├── Cost protection alone: if attack causes $10K in auto-scaling → AWS credits back
└── DRT access: would cost $50K+ to hire equivalent DDoS expertise on-call

Recommendation: Shield Advanced for any internet-facing app generating > $50K/month revenue.
```
