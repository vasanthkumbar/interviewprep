# Security Groups & NACLs - Scenarios

## Scenario 1: App Works Outbound But Responses Never Return

> "EC2 instance can initiate connections (curl works from instance) but external services timeout when calling back. Security group allows inbound on port 8080. What's wrong?"

**Answer:**
```
Most likely: NACL blocking return traffic.

Security Group: STATEFUL (response auto-allowed) → not the issue if outbound works.
NACL: STATELESS (must explicitly allow both directions).

Check NACL:
├── Inbound: allows TCP 8080 from 0.0.0.0/0? ✅ (you said this is set)
├── Outbound: allows TCP ephemeral ports (1024-65535) to 0.0.0.0/0? 
│   If MISSING: response packets blocked by NACL on the way OUT
└── Fix: add outbound rule allowing TCP 1024-65535 to 0.0.0.0/0

Why this happens:
├── SG handles responses automatically (stateful)
├── NACL doesn't remember the inbound connection (stateless)
├── Response packet is treated as NEW outbound traffic by NACL
└── Without explicit outbound allow: dropped silently
```

## Scenario 2: Microservices Can't Communicate After SG Refactor

> "You refactored security groups from IP-based to SG-reference-based. Now Service-A can't reach Service-B on port 8080. Both are in same VPC."

**Answer:**
```
Check: does Service-B's SG allow inbound from Service-A's SG?

Common mistake during refactor:
├── Old rule: allow inbound TCP 8080 from 10.1.0.0/24 (CIDR) ✅ working
├── New rule: allow inbound TCP 8080 from sg-serviceA ← did you reference correct SG?
├── If Service-A's instances are in sg-app-a but you referenced sg-web-a → mismatch

Debug:
├── aws ec2 describe-instances → what SG is Service-A actually in?
├── aws ec2 describe-security-groups --group-ids sg-serviceB → inbound rules
├── Match: source SG in rule = actual SG on Service-A instances?
└── Fix: reference the correct SG ID

Why SG-reference is better:
├── IPs change (scaling, redeployment). SG follows the instance.
├── Self-documenting: "allow from web-tier" vs "allow from 10.1.5.0/24"
└── But: only works WITHIN same VPC (can't reference cross-VPC SG)
```

## Scenario 3: PCI Auditor Asks Why You Use Allow-Only (No Explicit Deny)

> "Auditor says 'show me your deny rules.' Security Groups only have allow rules. How do you explain and what evidence do you provide?"

**Answer:**
```
Explanation:
├── Security Groups are ALLOW-ONLY by design (AWS architecture)
├── IMPLICIT deny: everything NOT explicitly allowed is denied
├── You don't need deny rules because default = deny all
├── "If I allow port 443 from 10.1.0.0/24, EVERYTHING ELSE is denied"
└── This is actually MORE secure than allow+deny (no accidental deny-order issues)

Evidence for auditor:
├── SG rules showing ONLY specific ports from specific sources
├── VPC Flow Logs showing REJECT for anything not in SG rules
├── "Only 3 ports allowed, all other 65532 ports are implicitly denied"
└── If auditor insists on explicit deny: NACLs have deny rules
    Add NACL deny rules for known-bad CIDRs + documentation

Additional defense-in-depth (for auditor satisfaction):
├── NACL on PCI subnets: explicit DENY for non-PCI CIDRs (belt + suspenders)
├── Network Firewall: explicit DROP rules for cross-zone traffic
└── Both provide the "explicit deny" evidence auditors want
```

## Scenario 4: Security Group Rule Limit Hit

> "Team can't add more inbound rules to their security group - hitting the 60-rule limit. They have rules for 50 different IP ranges (partner APIs). Solutions?"

**Answer:**
```
Options:

1. Prefix lists (managed or customer):
   ├── Group 50 IPs into a prefix list
   ├── One SG rule references prefix list (counts as 1 rule)
   ├── Prefix list can hold up to 1000 entries
   └── Best: clean, scalable, one rule covers all partners

2. Consolidate CIDRs:
   ├── 50 individual /32s from same subnet? Combine into /24
   ├── Fewer rules, same access
   └── Only if IPs are in contiguous ranges

3. Multiple security groups on instance:
   ├── EC2 supports up to 5 SGs (rules are UNION of all)
   ├── Split: SG-base (standard rules) + SG-partners (partner IPs)
   └── Effective: 60 × 5 = 300 rules capacity

4. NLB/ALB in front (recommended for 50+ partners):
   ├── Partners hit NLB/ALB (one endpoint)
   ├── Backend SG only allows from NLB/ALB SG (one rule)
   ├── WAF on ALB handles IP allow-listing
   └── Better pattern: single entry point, centralized control

Recommendation: Option 4 for partner APIs (ALB + WAF IP set).
Option 1 (prefix list) for quick fix without architecture change.
```

## Scenario 5: Multi-Tier Application Security Group Design

> "Design security groups for a 3-tier app: web (ALB), application (ECS), database (RDS). Follow least privilege."

**Answer:**
```
sg-alb (on ALB):
├── Inbound: TCP 443 from 0.0.0.0/0 (or CloudFront prefix list)
├── Outbound: TCP 8080 to sg-app
└── Purpose: accepts HTTPS from internet, sends to app tier

sg-app (on ECS tasks):
├── Inbound: TCP 8080 from sg-alb ONLY
├── Outbound: TCP 5432 to sg-db
├── Outbound: TCP 443 to VPC endpoints (ECR, Logs, S3)
└── Purpose: receives from ALB only, talks to DB + AWS services

sg-db (on RDS):
├── Inbound: TCP 5432 from sg-app ONLY
├── Outbound: none needed (DB doesn't initiate)
└── Purpose: only app tier can reach database

Result:
├── Internet → ALB ✅ (sg-alb allows 443)
├── Internet → App ❌ (sg-app only allows from sg-alb)
├── Internet → DB ❌ (sg-db only allows from sg-app)
├── ALB → DB ❌ (sg-db doesn't allow from sg-alb)
├── App → App ❌ (sg-app doesn't allow from sg-app, unless added)
└── Each tier ONLY reaches the next tier. Minimum blast radius.
```
