# Multi-Region Architecture - Quick Revision

> Last-minute refresher. Read this 10 minutes before the interview.

## One-Liner

Multi-region = redundancy across AWS regions for DR, latency, or data residency. Choose strategy based on RPO/RTO vs cost.

## Four DR Strategies

| Strategy | RPO | RTO | Cost | Use When |
|----------|-----|-----|------|----------|
| Backup & Restore | hours | hours | $ | Non-critical |
| Pilot Light | minutes | 10-30 min | $$ | Business-critical |
| Warm Standby | seconds | 5-10 min | $$$ | Critical production |
| Active-Active | ~zero | ~zero | $$$$ | Payments, trading |

## Data Replication Cheat Sheet

| Service | Pattern | RPO |
|---------|---------|-----|
| DynamoDB Global Tables | Active-active (both write) | ~0 |
| Aurora Global Database | One writer, read replicas | < 1 sec |
| ElastiCache Global Datastore | Active-passive | < 1 sec |
| S3 CRR | Async replication | minutes |

## DNS Routing

| Policy | Use For |
|--------|---------|
| Failover | Active-passive DR |
| Latency | Active-active (best UX) |
| Geolocation | Data residency (GDPR) |
| Weighted | Canary / gradual shift |

## Global Accelerator vs Route53

- Route53: DNS-based, 60-sec TTL delay on failover
- Global Accelerator: anycast IPs, < 30 sec failover, no DNS issue

## Key Facts

- OUs/SCPs are GLOBAL. VPCs/TGW/EC2 are REGIONAL.
- One account can have resources in multiple regions
- Different CIDRs per region (can't overlap - they'd conflict via TGW peering)
- Pre-build network in DR (cheap). Launch compute on failover.
- Data residency: separate accounts + region-locking SCPs
- Role chaining works cross-region (same account, different region = no issue)

## Architecture Pattern

```
Active-Passive:
  Route53 failover → primary ALB → app → Aurora writer
                   → DR ALB (if primary fails) → app → Aurora promote

Active-Active:
  Route53 latency → region-1 ALB → app → DynamoDB Global Table
                  → region-2 ALB → app → DynamoDB Global Table
```

## Key Talking Points

1. "Pilot light for most. Active-active only if downtime = $/second."
2. "Data replication is the hard part. DynamoDB for active-active writes, Aurora for relational."
3. "Pre-build DR network (nearly free). Only compute costs on failover."
4. "Data residency = separate accounts + SCPs. Not just routing."
5. "Test failover quarterly. A DR that's never tested is not DR."

## Common Gotchas

- DNS TTL means Route53 failover takes 60+ sec (use GA for faster)
- Aurora failover promotes secondary = old primary is orphaned (must re-establish replication)
- Cold cache in DR = performance degradation for first few minutes
- Background jobs may duplicate on failover (need idempotency)
- Fail-BACK is harder than fail-OVER (document both runbooks)
