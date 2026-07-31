# DDoS & Edge Security - Quick Revision

## One-Liner
Shield (L3/4 DDoS) + WAF (L7 app rules) + CloudFront (edge absorption). WAF on CloudFront, not ALB directly. ALB stays private.

## Key Facts
- Shield Standard: free, automatic, L3/4 only
- Shield Advanced: $3K/month, L7 DDoS, DRT team, cost protection
- WAF: attaches to CloudFront/ALB/API GW. Rules: IP rep, rate limit, SQLi, XSS, geo-block
- Minimum WAF: CommonRuleSet + KnownBadInputs + rate limit + geo-block
- CloudFront: absorbs DDoS at 400+ edges, TLS termination, origin stays private
- ALB should be private (not internet-facing) when behind CloudFront

## Talking Points
1. "WAF on CloudFront - blocks at edge before reaching VPC"
2. "Shield Advanced for revenue-critical: DRT + cost protection"
3. "CloudFront is security, not just caching"
4. "Managed rules as baseline, custom for business logic"
