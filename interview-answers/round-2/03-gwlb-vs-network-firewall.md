# GWLB vs Network Firewall - When to Use Which

## Quick Comparison

```
AWS NETWORK FIREWALL:                    GWLB + PALO ALTO/FORTINET:
├── AWS-managed (no EC2 to maintain)     ├── YOU manage EC2 fleet (or vendor AMI)
├── Domain filtering (FQDN allow/deny)   ├── Deep L7 inspection (full payload)
├── Basic IPS (Suricata rules)           ├── Advanced IPS (vendor threat intel, zero-day signatures)
├── Stateful packet inspection (L3/4)    ├── DLP (detects CC numbers, PII in transit)
├── TLS inspection (decrypt + inspect)   ├── TLS inspection (same, but better UI/policy)
├── Simple rule syntax                   ├── Complex policies (user-based, app-aware)
├── No licensing cost (pay per GB)       ├── License per appliance + EC2 cost + GWLB cost
├── Auto-scales (AWS manages)            ├── You scale (add EC2 behind GWLB)
└── Good for: 80% of use cases           └── Good for: regulated, compliance-heavy
```

---

## Decision Table

```
USE AWS NETWORK FIREWALL WHEN:              USE GWLB + APPLIANCE WHEN:
────────────────────────────────            ──────────────────────────────
You need domain allow/deny (egress)         Compliance requires "named vendor" firewall
Basic IPS is sufficient                     You need DLP (detect sensitive data in transit)
Budget is limited                           Auditor demands Palo Alto/Fortinet/CheckPoint
Team doesn't have firewall expertise        You need advanced threat intel (vendor signatures)
Non-regulated workloads                     PCI DSS / financial regulation requires it
Standard web traffic inspection             You need application-aware policies (L7 deep)
AWS-native simplicity preferred             You already have on-prem Palo Alto (consistent policy)
                                            Need to inspect encrypted traffic with vendor tooling
                                            Advanced malware sandboxing (file detonation)
```

---

## Real World - What Companies Actually Do

```
MOST COMMON (enterprise):
├── Network Firewall for GENERAL traffic (egress domain filtering for all)
├── GWLB + Palo Alto for PCI/SENSITIVE traffic only (expensive, so limit scope)
└── Both exist in same architecture. Different traffic classes → different inspection.

WHY BOTH:
├── All traffic (200 VPCs) → Network Firewall → domain filter (cheap, simple)
│   Cost: ~$0.065/GB + $0.40/hour per endpoint
│
├── PCI traffic (10 VPCs) → GWLB → Palo Alto → deep inspection (expensive, compliant)
│   Cost: ~$0.40/GB + EC2 fleet + Palo Alto license ($50K-200K/year)
│
└── You don't put ALL traffic through Palo Alto (too expensive)
    You DO put regulated traffic through it (compliance requires it)
```

---

## Traffic Flow

```
NON-PCI pod calling Stripe API:
  Pod → TGW → Network Firewall (domain check: stripe.com allowed) → NAT → internet

PCI pod calling payment processor:
  Pod → TGW → GWLB → Palo Alto (deep inspect, DLP, threat) → NAT → internet

Same egress path, different inspection depth based on classification.
```

---

## The 5 Triggers for GWLB

```
1. COMPLIANCE REQUIREMENT:
   "Auditor says we need a named-vendor NGFW for PCI traffic"
   → GWLB + Palo Alto/Fortinet
   (AWS Network Firewall doesn't satisfy some PCI assessors yet)

2. DLP REQUIREMENT:
   "We must detect if credit card numbers leave our network"
   → GWLB + appliance with DLP capability
   (Network Firewall doesn't do data pattern matching in payload)

3. EXISTING INVESTMENT:
   "We have Palo Alto Panorama on-prem managing all firewall policies"
   → GWLB + Palo Alto in AWS (same management plane, consistent policy)
   (Hybrid consistency: one policy set across on-prem + cloud)

4. ADVANCED THREAT DETECTION:
   "We need sandbox detonation for file downloads"
   → GWLB + FortiSandbox / Palo Alto WildFire
   (Network Firewall doesn't sandbox files)

5. APPLICATION-AWARE RULES:
   "Allow Slack but block file uploads to Slack"
   → GWLB + NGFW (app-ID policies: same app, different actions)
   (Network Firewall: can allow/block domain, can't distinguish actions within app)

IF NONE OF THESE APPLY → just use Network Firewall (simpler, cheaper, sufficient)
```

---

## Cost Comparison

```
NETWORK FIREWALL:
├── Endpoint: $0.395/hour x 3 AZs = ~$865/month
├── Processing: $0.065/GB
├── 1TB/month traffic: ~$865 + $65 = ~$930/month
└── No licensing, no EC2, no patching

GWLB + PALO ALTO:
├── GWLB: $0.0125/hour x 3 AZs = ~$27/month
├── GWLB processing: $0.004/GB
├── Palo Alto EC2 (m5.xlarge x 3): ~$1,500/month
├── Palo Alto license: ~$5K-15K/month (depends on tier)
├── 1TB/month traffic: ~$27 + $4 + $1,500 + $10,000 = ~$11,500/month
└── 12x more expensive than Network Firewall

WHY PAY 12x?
├── Compliance says you must → you must
├── DLP catches a credit card leak → saved millions in fines
├── Advanced threat catches zero-day → prevented breach
└── It's insurance. You pay for what it PREVENTS, not what it processes.
```

---

## Interview Answer

> "I use both. Network Firewall for general domain filtering and basic IPS across all traffic - it's AWS-managed, auto-scales, cost-effective. For PCI-scoped or regulated traffic, I add GWLB with Palo Alto - deep L7 inspection, DLP to detect sensitive data in transit, vendor threat intelligence, and it satisfies auditors who require a named-vendor appliance. The decision is driven by data classification: general traffic gets Network Firewall, regulated traffic gets full inspection stack. You don't put everything through Palo Alto - that's cost-prohibitive. You put sensitive traffic through it, and use classification to route correctly."

---

## GWLB Architecture (How It Works)

```
WITHOUT GWLB (basic):
  Pod → TGW → NAT → Internet
  (no deep inspection)

WITH GWLB (centralized security):
  Pod → TGW → Security VPC → GWLB → Palo Alto cluster → GWLB → TGW → NAT → Internet
                                         |
                              Deep inspection happens here
                              (IPS, DLP, malware, threat intel)

The GWLB:
├── Distributes traffic across fleet of appliances (HA, scale)
├── Handles health checks (unhealthy appliance → removed from rotation)
├── Cross-zone: traffic inspected regardless of AZ
├── Transparent: source/dest IPs preserved (GENEVE tunnel)
└── Scaling: add more appliances behind GWLB as traffic grows
```

---

## Interview Paragraph (For Security Layered Answer)

> "For deep inspection: GWLB with third-party security appliances. AWS Network Firewall handles domain filtering and basic IPS. But for PCI-scoped traffic, we add Gateway Load Balancer with Palo Alto for deep packet inspection - L7 analysis, DLP to catch credit card numbers in transit, vendor-maintained threat intelligence signatures, and advanced malware detection. GWLB transparently inserts the appliances into the traffic path without changing workload routing. The appliance fleet auto-scales behind GWLB, multi-AZ, health-checked. If an appliance fails, GWLB routes around it. If we need more capacity, we add instances. Compliance teams get their named-vendor firewall, and we get centralized deep inspection at scale."
