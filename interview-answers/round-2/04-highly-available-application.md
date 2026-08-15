# How Do You Build a Highly Available Application?

## 5-Minute Interview Answer (Layered Approach)

**Opening:**

> "I design HA at every layer of the stack. Each layer has its own failure mode, so each needs its own resilience strategy. Single point of failure at ANY layer breaks the whole chain."

---

### DNS & Global Routing

> "Route53 with health checks. Primary region dead? Detected in 30 seconds, traffic auto-switches to DR. TTL at 60 seconds so failover propagates fast. For critical: Global Accelerator gives Anycast IPs - failover in under 30 seconds without DNS propagation delay."

---

### Edge / CDN

> "CloudFront across 400+ edge locations. Static content cached at edge - survives origin outage. Origin failover group configured: primary down → CloudFront tries secondary automatically. Users get cached pages, not error pages. Shield Advanced absorbs DDoS."

---

### Load Balancer

> "ALB across 3 AZs. Health checks every 30 seconds. Unhealthy target removed from rotation within seconds. AZ goes down → ALB stops routing there automatically. Deregistration delay set to 30 seconds (not default 300). Health check path is real: /health that actually tests app + DB connection."

---

### Compute (Pods/EC2)

> "Minimum 3 replicas across 3 AZs. Pod anti-affinity ensures Kubernetes doesn't cluster all replicas in one AZ. HPA scales under load. Liveness probe catches dead pods - Kubernetes restarts them. Readiness probe catches overloaded pods - removes from load balancer.
>
> PodDisruptionBudget: never take more than 1 pod down simultaneously. Rolling updates: new pods must be healthy before old ones die. maxUnavailable=0. For EC2: ASG across 3 AZs, health check type set to ELB, not just EC2 status."

---

### Application Design

> "Stateless - no session in memory. Session in Redis/DynamoDB. Any pod serves any request. Pod dies, user doesn't notice.
>
> Every external call has a timeout (3 seconds, never infinite). Circuit breaker: dependency failing? Stop calling it, return degraded response. Retry with backoff and jitter, max 3 attempts. Idempotent operations so retries are safe.
>
> Async for non-critical: email, analytics, audit go through SQS. If consumer is down, message waits. Core path still works. Graceful degradation: recommendations service down? Show generic content, not error page."

---

### Data Layer

> "RDS Multi-AZ: synchronous replication, auto-failover in 30-60 seconds. Same endpoint, app reconnects. For critical: Aurora with 6 copies across 3 AZs, failover under 30 seconds, up to 15 read replicas.
>
> Redis clustered with multi-AZ failover. But designed so app works WITHOUT cache - slower, not broken. Cache is acceleration, not a dependency.
>
> Backups: automated daily, point-in-time recovery enabled, cross-region for DR. Tested quarterly - a backup you've never restored is not a backup."

---

### Network Infrastructure

> "NAT Gateway per AZ - not shared. One AZ's NAT dies, others unaffected. Same for firewall endpoints, VPC endpoints. TGW attachments in all 3 AZs. Direct Connect: dual circuits from different physical locations, VPN as tertiary backup, BGP handles failover automatically. Nothing shared across AZs."

---

### Observability & Auto-Recovery

> "Synthetic canaries every 5 minutes simulate a real user journey. Error rate above 1% for 2 minutes → alarm → page on-call. Before customers complain.
>
> Auto-recovery everywhere: Kubernetes restarts pods, ASG replaces EC2s, RDS fails over - all without human intervention. Page a human only when auto-heal fails after 5 minutes."

---

### Deployments (The Real #1 Cause of Outages)

> "Never all-at-once. Rolling update with readiness gates. Canary for major changes: 5% traffic → monitor 10 minutes → expand or rollback. Deployment circuit breaker: new pods keep crashing → auto-rollback. Feature flags: deploy dark, enable gradually, kill switch if broken.
>
> In my experience: bad deployments cause more outages than infrastructure failure. That's why safe deploys get as much attention as infrastructure HA."

---

### Closing

> "The principle: redundancy at every layer, self-healing at every layer. If I kill any single component at any layer, does the user notice? If yes, that's a gap to fix. I test this by intentionally breaking things - kill pods, simulate AZ failure, inject latency. If I haven't tested it, I don't trust it."

---

## Quick Reference Card

```
COMPONENT           WHAT MAKES IT HA
─────────           ────────────────
DNS                 Route53 health checks + failover + low TTL + Global Accelerator
CDN                 CloudFront origin failover group. Cache survives origin outage.
Load Balancer       ALB 3 AZs. Health check 30s. Deregistration 30s. Cross-zone.
Pods                3+ replicas, 3 AZs, anti-affinity, HPA, liveness/readiness, PDB, rolling update.
EC2                 ASG 3 AZs, ELB health check type, instance refresh, mixed types.
App Design          Stateless. Timeouts (3s). Retry (max 3). Circuit breaker. Async (SQS). Degrade gracefully.
RDS                 Multi-AZ (sync standby, 30-60s failover). Backups. Point-in-time recovery.
Aurora              6 copies, 3 AZs, <30s failover, 15 read replicas. Self-healing storage.
DynamoDB            Inherently HA (3 AZ built-in). Global tables for multi-region.
Redis               Cluster + replicas + multi-AZ failover. App works without it (slower).
Network             NAT per AZ. Firewall per AZ. TGW all 3 AZs. Dual DX + VPN backup.
Observability       Canaries. Alarms (5xx, latency, restarts). Auto-recovery. Page only if auto-heal fails.
Deployments         Rolling. Canary. Circuit breaker rollback. Feature flags. Never all-at-once.
```

---

## Key Numbers

```
99.9%   = 8.7 hours downtime/year
99.95%  = 4.4 hours/year (typical production target)
99.99%  = 52 minutes/year (high-availability target)
99.999% = 5 minutes/year (five nines - extreme, very expensive)

RDS Multi-AZ failover:        30-60 seconds
Aurora failover:              <30 seconds
Route53 failover:             30-90 seconds (TTL dependent)
ALB deregistration:           30s (set this, default is 300)
Kubernetes pod restart:       seconds (image cached)
```

---

## Follow-Up: "What's Your Availability Target?"

> "99.95% for most services - 4 hours downtime per year. For payment-critical: 99.99% - 52 minutes per year. The jump from 99.95 to 99.99 requires multi-region active-active, which doubles cost. I only do that for revenue-critical paths. Everything else: single-region, multi-AZ, 99.95% is the sweet spot."

---

## Follow-Up: "What Actually Causes Outages?"

> "In order of frequency:
> 1. Bad deployments (regression, config error, memory leak)
> 2. Database saturation (connection pool exhausted, slow queries)
> 3. Dependency cascade (one slow service → thread pool full → everything hangs)
> 4. Certificate expiry (someone deleted the renewal record)
> 5. Actual infrastructure failure (rare - maybe once a year)
>
> Infrastructure almost never fails. It's code and dependencies. That's why safe deployments and circuit breakers get more investment than extra redundancy."

---

## Follow-Up: "How Do You Test HA?"

> "Chaos engineering. Kill a pod: does traffic failover? Kill an AZ: does the app survive? Inject 5-second latency: does circuit breaker trigger? Terminate a DB primary: does failover happen cleanly? I run these monthly in staging, quarterly in production (during low-traffic windows). If I haven't broken it intentionally, I don't know if it'll survive when it breaks unintentionally."
