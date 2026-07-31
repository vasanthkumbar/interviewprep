# Networking Fundamentals - Scenario-Based Questions

---

## Scenario 1: Diagnosing a Connection Timeout

### Question

> "A developer reports their app can't reach an external API (api.stripe.com). It times out after 30 seconds. The app runs on EC2 in a private subnet. Where do you start?"

### Answer

**Systematic approach (layer by layer):**

```
Layer 3 (Routing): Does the instance have a path to internet?
├── Check VPC route table: is there 0.0.0.0/0 → NAT Gateway?
├── If missing: no internet route. Fix: add NAT or use centralized egress.
└── If present: continue.

Layer 4 (Transport): Is the port reachable?
├── Check Security Group: outbound allows TCP 443 to 0.0.0.0/0?
├── Check NACL: outbound allows TCP 443 AND inbound allows ephemeral (1024-65535)?
│   (NACL is stateless - must allow BOTH directions)
└── If both allow: continue.

Layer 7 (Application/DNS): Can hostname resolve?
├── From instance: nslookup api.stripe.com
├── If fails: DNS issue. Check VPC DNS settings (enableDnsSupport=true).
├── If custom DNS: can it reach DNS server?
└── If resolves: continue.

TLS (Layer 6): Can TLS handshake complete?
├── openssl s_client -connect api.stripe.com:443
├── If fails: proxy/firewall intercepting. Check if NAT/proxy blocks.
├── Certificate issues: clock skew on instance? Expired CA?
└── If connects: app-level issue (wrong URL, auth failure).
```

**Most common cause:** Missing NACL outbound rule for ephemeral ports (stateless - people forget this).

---

## Scenario 2: Why Is DNS Resolving to the Wrong IP?

### Question

> "After migrating an API from on-prem to AWS, some users reach the new AWS ALB correctly, but others still hit the old on-prem server. It's been 2 hours since the DNS change. Why?"

### Answer

```
Root cause: DNS TTL caching

Before migration: api.company.com → 172.16.1.50 (on-prem), TTL = 3600 (1 hour)
You changed:      api.company.com → 52.1.2.3 (ALB)

Problem:
├── Some clients cached the old answer (TTL was 1 hour)
├── Their cache hasn't expired yet
├── Corporate DNS resolvers may cache longer than TTL (aggressive caching)
└── Some clients saw TTL=3600, cached at 10am, won't refresh until 11am

Why it's been 2 hours and still happening:
├── Some corporate resolvers ignore TTL (cache for 4-24 hours)
├── Java apps cache DNS forever by default (JVM DNS caching)
└── Some clients have local hosts file overrides

Fix:
├── Wait: most will resolve within 4 hours (ISP caches flush)
├── For Java: set networkaddress.cache.ttl=60 in JVM settings
├── For corporate resolvers: ask their admins to flush cache
├── Prevention: lower TTL to 60 seconds DAYS BEFORE migration
│   (so when you migrate, old cache expires in 60 sec not 3600)
└── Keep old server running as fallback until 100% migrated

Lesson: ALWAYS lower TTL before DNS changes. Then raise after stable.
```

---

## Scenario 3: Load Balancer Returns 502 Bad Gateway

### Question

> "Your ALB is returning 502 errors to users. The application was working fine yesterday. What's happening?"

### Answer

```
502 means: ALB received the request but backend returned invalid response
(or didn't respond at all)

Check in order:

1. Target health:
   aws elbv2 describe-target-health --target-group-arn <arn>
   ├── If unhealthy: targets failing health check
   ├── Reason: "Connection refused" → app not listening on configured port
   ├── Reason: "Timeout" → app too slow to respond to health check
   └── Reason: "HTTP 5xx" → app responding but with error

2. Target is listening on correct port:
   ├── Target group configured for port 8080
   ├── But app started on port 3000 (config change?)
   └── Fix: align port in target group with app's actual port

3. Security group:
   ├── Target's SG must allow inbound FROM ALB's SG on the target port
   ├── Common mistake: someone tightened the SG, removed ALB access
   └── Fix: add inbound rule allowing ALB SG on port 8080

4. App crashing:
   ├── App starts, fails immediately (OOM, missing env var, bad deploy)
   ├── ECS: check stopped task reason
   ├── EC2: check /var/log/application.log
   └── Common: new deployment broke the app (rollback!)

5. Health check misconfigured:
   ├── Health check path: /health (returns 200?)
   ├── Timeout: 5s (is app responding within 5s?)
   ├── If app takes 10s to start: increase health check grace period
   └── ALB marks healthy target as unhealthy → removes → 502

Most common cause: bad deployment (app crashing) or security group change.
```

---

## Scenario 4: TLS Certificate Error for Internal Service

### Question

> "Service-A calls Service-B internally via HTTPS (service-b.internal.company.com). It was working until the certificate expired. How do you prevent this from happening again?"

### Answer

```
Root cause: manually managed certificate expired without anyone noticing.

Immediate fix:
├── Issue new certificate (ACM Private CA or internal CA)
├── Deploy to Service-B's endpoint (ALB or application)
└── Service-A reconnects successfully

Prevention:

Option 1: ACM (AWS Certificate Manager) - auto-renewing
├── ACM certificates auto-renew 60 days before expiry
├── Attach to ALB/NLB (no manual rotation)
├── For internal: ACM Private CA (issues private certs, auto-renew)
└── Cost: $400/month for Private CA + $0.75/cert

Option 2: mTLS via service mesh (App Mesh / Istio)
├── Mesh auto-rotates certificates (every 24 hours)
├── No manual cert management at all
├── Both sides authenticated (mutual TLS)
└── Bonus: encrypted service-to-service without app changes

Option 3: If must manage manually (legacy)
├── CloudWatch alarm: days until cert expiry < 30 → alert
├── aws acm describe-certificate → NotAfter field
├── Automate: Lambda checks monthly, alerts if < 60 days
└── Process: calendar reminder + runbook for rotation

Recommendation: ACM on internal ALBs (auto-renew, zero maintenance).
For service-to-service: service mesh mTLS (auto-rotating, no certs to manage).
```

---

## Scenario 5: Application Slow When Calling Cross-Region Service

### Question

> "An application in eu-west-1 calls an API in us-east-1. Latency is 150ms per call. With 10 sequential calls per user request, total latency is 1.5 seconds. Users complain. How do you fix this?"

### Answer

```
Root cause: 150ms is physics (speed of light across Atlantic). Can't reduce it.
Fix: reduce the NUMBER of cross-region calls.

Option 1: Cache responses locally (ElastiCache in eu-west-1)
├── If data doesn't change frequently: cache with TTL
├── 10 calls → 0-2 calls (cache hits for repeated data)
├── Latency: 150ms × 2 = 300ms (vs 1500ms)
└── Best for: reference data, user profiles, config

Option 2: Replicate the service to eu-west-1
├── Deploy the API in eu-west-1 (same region as caller)
├── Latency: < 5ms per call (same region)
├── 10 calls × 5ms = 50ms total
├── Requires: data replication (DynamoDB Global Tables or Aurora Global)
└── Best for: high-frequency calls, latency-critical

Option 3: Batch the calls (reduce round-trips)
├── Instead of 10 sequential calls: one batch call returning all 10 results
├── Latency: 150ms × 1 = 150ms (one round-trip for all data)
├── Requires: API supports batch/bulk endpoint
└── Best for: when you can't replicate or cache

Option 4: Async (if user doesn't need immediate response)
├── Queue the work, respond to user immediately
├── Process cross-region calls in background
├── Notify user when complete (WebSocket, polling, email)
└── Best for: non-real-time operations (reports, batch processing)

Recommendation for this case: Option 3 (batch) for quick fix + Option 2 (replicate) for long-term.
```

| Evaluates | Demonstrates |
|-----------|-------------|
| Understanding of latency physics | Can't reduce speed of light |
| Multiple solutions | Cache, replicate, batch, async |
| Trade-off thinking | Each option has different cost/complexity |
