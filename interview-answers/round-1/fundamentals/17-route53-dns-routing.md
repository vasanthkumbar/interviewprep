# Route53 DNS Routing Policies

## Route53 = DNS-Level Global Routing (Before Traffic Hits Your LB)

```
Route53: decides WHICH endpoint/region to send user to (global)
ALB/NLB: decides WHICH target to send request to (local, within region)

Two levels:
├── Level 1: Route53 → which region/ALB
├── Level 2: ALB → which pod/EC2
└── Different decisions. Different scope. Don't mix them.
```

## Routing Policies

### Simple
- One record → one endpoint
- No intelligence. DNS resolves → done.
- Use: single region, single ALB, no failover.

### Weighted
- 80% → ALB eu-west-1, 20% → ALB us-east-1
- Gradual migration, canary at DNS level
- Use: multi-region rollout, shifting traffic gradually.

### Latency-Based
- Route to NEAREST region (lowest latency for user)
- Dublin user → eu-west-1. New York user → us-east-1.
- Route53 measures latency from user's resolver to each region.
- Use: global app, serve from closest for best UX.

### Failover
- Primary: eu-west-1. Secondary: us-east-1.
- Health check pings primary every 10-30s.
- Primary fails → Route53 switches to secondary automatically.
- Primary recovers → traffic returns.
- Use: DR. Active-passive.

### Geolocation
- Route based on USER'S LOCATION (country/continent)
- EU users → eu-west-1 (GDPR: data stays in EU)
- US users → us-east-1
- NOT about latency. About COMPLIANCE/legal.
- Use: data residency, localized content.

### Geoproximity
- Like geolocation with adjustable BIAS
- Expand/shrink a region's catchment area
- Use: fine-tuning geographic routing. Rare.

### Multivalue
- Returns up to 8 healthy IPs
- Client picks one randomly (client-side LB)
- Unhealthy → removed from response
- Use: simple, no LB needed. Not for production-critical.

## Thumb Rules

```
One region: Simple (just point to ALB)
Multi-region active-active: Latency-based (closest region)
Multi-region DR (active-passive): Failover (health check + secondary)
Data residency (GDPR): Geolocation (EU users → EU region)
Migration/canary: Weighted (shift gradually)
```

## Route53 ≠ Load Balancing Algorithm

```
"What LB algorithm?" → round robin, least outstanding (ALB target group level)
"How do you route globally?" → Route53 latency/failover/geo (DNS level)
Different question. Different answer. Different layer.
```

## Health Checks

- Route53 health checks: ping endpoint every 10s or 30s
- HTTP, HTTPS, or TCP
- Threshold: 3 consecutive failures = unhealthy → stop routing there
- Can check: specific path (/health), expected response code (200)
- Integrates with: failover, weighted, latency, multivalue routing
- CloudWatch alarm-based health checks also possible

## How They Work Together (Real Architecture)

```
User in Dublin → payments.company.com
├── Route53 (latency): closest = eu-west-1
├── Resolves to: ALB in eu-west-1
├── ALB (round robin): distributes across pods
└── User served from nearest region, balanced across pods.

eu-west-1 dies:
├── Route53 health check: ALB failing
├── Route53 (failover): switches to us-east-1
├── TTL 60s → failover in ~60 seconds
└── Automatic. No human.
```

## Interview One-Liner

> "Route53 for global routing: latency-based for closest region in active-active, failover with health checks for DR, geolocation for data residency compliance. This is DNS-level (which region). ALB handles local distribution (which pod) with round robin or least outstanding requests. Two separate layers of traffic management."
