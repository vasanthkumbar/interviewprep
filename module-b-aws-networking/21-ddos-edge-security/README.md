# Topic 21: DDoS Protection & Edge Security

## Table of Contents
- [What It Is](#what-it-is)
- [AWS Shield](#aws-shield)
- [AWS WAF](#aws-waf)
- [CloudFront as Security Layer](#cloudfront-as-security-layer)
- [Combined Architecture](#combined-architecture)
- [Architecture Decisions](#architecture-decisions)
- [Interview Talking Points](#interview-ready-talking-points)
- [References](#references)

---

## What It Is

Protect your internet-facing applications from DDoS attacks, application-layer exploits, and bot traffic. Three services work together:

```
Layer 3/4 attacks (volume floods): AWS Shield
Layer 7 attacks (app exploits):    AWS WAF
Edge caching + filtering:          CloudFront
```

---

## AWS Shield

```
Shield Standard (FREE, automatic):
├── Always on for ALL AWS customers
├── Protects against: SYN floods, UDP reflection, DNS amplification
├── Layer 3/4 protection only
└── No configuration needed

Shield Advanced ($3,000/month + per-resource fee):
├── Enhanced DDoS detection and mitigation
├── Layer 7 (application) DDoS protection
├── DDoS Response Team (DRT) 24/7 access
├── Cost protection (AWS credits for DDoS-caused scaling)
├── Real-time visibility (CloudWatch metrics)
├── Health-based detection (integrates with Route53 health checks)
└── Protects: CloudFront, ALB, NLB, Elastic IP, Global Accelerator
```

**When to use Shield Advanced:**
```
├── Internet-facing payment/transaction system
├── SLA requires 99.99%+ availability
├── Can't afford ANY downtime from DDoS
├── Need DRT support during attack
└── Want cost protection (don't pay for DDoS-caused scale-out)
```

---

## AWS WAF

Web Application Firewall - inspects HTTP/HTTPS requests at Layer 7:

```
What WAF checks:
├── IP reputation (known bad IPs, Tor exit nodes)
├── Rate limiting (block if > 2000 req/5min from same IP)
├── SQL injection patterns in query strings/body
├── XSS (cross-site scripting) in parameters
├── Geographic blocking (block countries)
├── Bot detection (known bot signatures)
├── Custom rules (your business logic)
└── Managed rule groups (AWS + marketplace vendors)

Attaches to:
├── CloudFront distribution
├── ALB (Application Load Balancer)
├── API Gateway
├── AppSync
└── Cognito User Pool
```

### WAF Rule Groups (Recommended)

```
AWS Managed Rules (free with WAF):
├── AWSManagedRulesCommonRuleSet (OWASP top 10)
├── AWSManagedRulesKnownBadInputsRuleSet (log4j, etc.)
├── AWSManagedRulesSQLiRuleSet (SQL injection)
├── AWSManagedRulesLinuxRuleSet (Linux exploits)
├── AWSManagedRulesBotControlRuleSet (bot detection - paid)
└── AWSManagedRulesATPRuleSet (account takeover - paid)

Minimum for production:
├── CommonRuleSet (covers OWASP top 10)
├── KnownBadInputsRuleSet (zero-day patterns)
├── Rate limiting rule (2000 req/5min per IP)
└── Geographic rule (block sanctioned countries if required)
```

---

## CloudFront as Security Layer

CloudFront isn't just caching - it's your first line of defense:

```
Security benefits of CloudFront:
├── Absorbs DDoS at edge (attack never reaches origin)
├── WAF attached at edge (blocks before reaching ALB)
├── TLS termination at edge (origin can be private)
├── Geographic restriction (block countries at CDN level)
├── Origin Access Control (S3 origins never public)
├── Field-level encryption (encrypt specific fields at edge)
└── Real-time logs (immediate visibility)
```

```
Without CloudFront:
  Internet → ALB (public, exposed, absorbs all attack traffic)

With CloudFront:
  Internet → CloudFront edge (400+ locations absorb attack)
           → WAF (filters malicious requests)
           → Only clean traffic reaches ALB (private, not directly exposed)
```

---

## Combined Architecture

```
                    Internet (attackers + legitimate users)
                         │
                    ┌────┴─────────────────────────────────┐
                    │         CloudFront (Edge)              │
                    │  ├── Shield Standard (auto L3/4)      │
                    │  ├── Shield Advanced (L7 DDoS)        │
                    │  ├── WAF (application rules)          │
                    │  ├── Geographic blocking              │
                    │  ├── Rate limiting                    │
                    │  └── Bot detection                    │
                    └────┬─────────────────────────────────┘
                         │ (only clean traffic passes)
                         ▼
                    ┌──────────────┐
                    │  ALB (private │  ← not directly internet-facing
                    │  in VPC)     │     CloudFront is the public endpoint
                    └──────┬───────┘
                           │
                    ┌──────┴───────┐
                    │  Application  │
                    │  (ECS/EC2)    │
                    └──────────────┘
```

---

## Architecture Decisions

| Decision | Guidance |
|----------|----------|
| Shield Standard vs Advanced | Advanced for revenue-critical internet-facing apps. Standard for everything else. |
| WAF on CloudFront vs ALB | CloudFront (blocks at edge, less traffic reaches your VPC) |
| ALB public or private? | Private behind CloudFront. ALB not directly internet-facing. |
| Managed rules vs custom | Start managed (CommonRuleSet + KnownBadInputs). Add custom for business logic. |
| Rate limiting threshold | Start 2000 req/5min per IP. Tune based on legitimate traffic patterns. |
| Bot control | Paid add-on. Use for login pages, APIs with scraping risk. |

---

## Interview-Ready Talking Points

1. "Shield Standard is free and automatic (L3/4). Shield Advanced for critical apps adds L7 DDoS protection, DRT access, and cost protection at $3K/month."

2. "WAF on CloudFront, not on ALB directly. Blocks at edge - attack traffic never reaches your VPC. ALB stays private."

3. "Minimum WAF rules: CommonRuleSet (OWASP top 10), KnownBadInputs (zero-days), rate limiting (2000/5min/IP), geo-blocking if required."

4. "CloudFront is a security tool, not just caching. It absorbs DDoS at 400+ edge locations, terminates TLS, and only forwards clean traffic to origin."

5. "Shield Advanced cost protection: if a DDoS causes auto-scaling that spikes your bill, AWS credits you. Insurance against attack-driven cost."

---

## References

- [Shield Documentation](https://docs.aws.amazon.com/waf/latest/developerguide/shield-chapter.html)
- [WAF Documentation](https://docs.aws.amazon.com/waf/latest/developerguide/waf-chapter.html)
- [WAF Managed Rules](https://docs.aws.amazon.com/waf/latest/developerguide/aws-managed-rule-groups-list.html)
- [CloudFront Security](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/security.html)
- [DDoS Best Practices Whitepaper](https://docs.aws.amazon.com/whitepapers/latest/aws-best-practices-ddos-resiliency/aws-best-practices-ddos-resiliency.html)
