# Topic 13: Route 53 Basics

## Core Concepts

```
Route53 = DNS service + health checks + traffic routing
├── Public hosted zones: internet-facing DNS (company.com)
├── Private hosted zones: internal DNS (internal.company.com, VPC-only)
├── Health checks: monitor endpoints, trigger failover
└── Routing policies: how to answer DNS queries
```

## Routing Policies

| Policy | How It Works | Use Case |
|--------|-------------|----------|
| Simple | One record, one answer | Single resource |
| Weighted | Split by percentage (70/30) | Canary deploys, gradual migration |
| Latency | Route to lowest-latency region | Multi-region active-active |
| Failover | Primary/secondary, switch on health check fail | Active-passive DR |
| Geolocation | Route by user's country/continent | Data residency (GDPR) |
| Geoproximity | Route by distance with bias | Fine-tuned geographic |
| Multi-value | Multiple healthy IPs returned | Simple load distribution |

## Health Checks

```
Types:
├── Endpoint: HTTP/HTTPS/TCP check to your resource
├── Calculated: combine multiple health checks (AND/OR)
├── CloudWatch alarm: healthy if alarm is OK

Used for:
├── Failover routing (switch to DR if primary unhealthy)
├── Removing unhealthy endpoints from weighted/latency answers
└── Triggering alarms when endpoints go down
```

## Private vs Public Hosted Zones

```
Public: api.company.com → 52.1.2.3 (internet can resolve)
Private: db.internal.company.com → 10.1.0.50 (only VPCs can resolve)

Split-horizon:
├── Same name in both public AND private zone
├── Internal clients see private IP (private zone wins inside VPC)
├── External clients see public IP (only public zone visible)
```

## Key Points for Interview

1. "Failover routing for active-passive DR. Latency routing for active-active. Geolocation for data residency."
2. "Private hosted zones shared via RAM for consistent internal DNS across all accounts."
3. "Health checks drive failover: 3 consecutive failures → DNS auto-switches to secondary."
4. "Split-horizon: same domain, different answers. Private zone wins inside VPC."
