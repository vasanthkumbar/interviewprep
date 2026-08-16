# Design Round: E-Commerce Platform (Human-Spoken, Reasoning-First)

> **📌 For the universal design formula that applies to ANY system design question (food delivery, chat, streaming, ride-sharing, etc.), see: [module-fundamentals/08-system-design-formula](../../module-fundamentals/08-system-design-formula/README.md)**

## Opening

> "Alright, before I draw anything - let me understand what we're building."

---

## Gathering Context (Collaborative)

> "A few things that'll completely change my design:
>
> How many users? 100 concurrent or 100K? At 100 I'd build a monolith on Fargate and go home. At 100K with 10x spikes, different architecture entirely.
>
> Global or single region? Global means CDN, multi-region, data residency.
>
> PCI - handling cards ourselves or Stripe? PCI in-house adds 6 months. Stripe tokenization removes that problem.
>
> Availability target? 99.9% = multi-AZ. 99.99% = multi-region active-active = double the cost.
>
> Team size? 3 engineers can't operate 30 microservices."

**Assumed:** 100K concurrent, 10x on Black Friday, global (US+EU), 99.95%, Stripe, 5-7 engineers, cost-conscious.

> "Good. Let me sketch basic boxes first, then we refine each one."

---

## Starting Point

> "At the highest level, every web app is: **Users → DNS → CDN → Load Balancer → Compute → Database.** Now let's make each box real."

---

## DNS & CDN (Route53 + CloudFront)

> "DNS is Route53. No decision needed - 100% SLA, health checks, failover routing.
>
> CDN is CloudFront. My thumb rule: **if content is the same for every user → put it at the edge.**
>
> Product images, CSS, JavaScript - don't change per user. Serving them from your server is waste. S3 stores them ($0.023/GB), CloudFront caches at 400 edge locations. User in Dublin gets image from Dublin, not Virginia. 10ms vs 100ms.
>
> But CloudFront does more:
> - Origin failover: backend down → tries secondary automatically
> - WAF attaches here: attacks stopped at edge, never reach my VPC
> - Shield: DDoS absorbed at edge, my infrastructure doesn't feel it
> - Cheaper data transfer than direct from ALB
>
> So it's my shield, performance layer, AND cost optimization. Always there.
>
> At 100 users? Still CloudFront for static. At 100K? Non-negotiable."

---

## Load Balancer (ALB vs NLB vs API Gateway)

> "Traffic hits my load balancer. Three options. My thumb rule:
>
> **Need path routing or WAF? → ALB. Need static IP or non-HTTP? → NLB. Selling API to third parties? → API Gateway.**
>
> For this:
> - I need /api/catalog → one service, /api/cart → another. Path-based routing → ALB.
> - I need WAF (SQLi, XSS, bots). WAF only works on ALB.
> - I need real health checks (HTTP 200 on /health, not just port open) → ALB.
>
> Why NOT API Gateway? Cost. 500M requests/month at scale = $1,750/month just for routing. ALB is ~$25/month. 10-50x cheaper at volume. API Gateway is for low-traffic serverless or monetized third-party APIs.
>
> Why NOT NLB? It's Layer 4. Can't route by path. Can't attach WAF. Can't read HTTP. I need NLB only for static IPs, PrivateLink, or non-HTTP protocols.
>
> So: ALB. Multi-AZ. TLS termination (ACM cert, free, auto-renewing). Health checks every 30s. Deregistration delay 30s (not default 300)."

---

## Compute (EKS vs EC2 vs Lambda vs Fargate)

> "Behind the ALB, what runs my code? My thumb rules:
>
> - **Sustained traffic + multiple services → EKS**
> - **Single simple service, small team → Fargate directly**
> - **Event-driven, bursty, short-lived → Lambda**
> - **Huge legacy app, single process → EC2 with ASG**
>
> Why not Lambda for main services?
> - Checkout: user waiting. Cold start 200-500ms on payment flow. Unacceptable.
> - DB connections: Lambda creates new per invocation. 100K concurrent = 100K connections hitting Aurora. Exhaustion.
> - But I DO use Lambda for: image resizing, email, event processing. Event-triggered and short-lived.
>
> Why not plain EC2 with ASG?
> - 6 services × 3 environments = 18 ASGs, 18 launch templates, 18 AMI pipelines. Overhead.
> - Bin-packing: one EC2 per service = waste. Kubernetes shares nodes across services. Efficient.
> - Deployments: AMI rolling updates = minutes. K8s rolling update = seconds with readiness gates.
>
> Why EKS?
> - Multiple services sharing nodes efficiently
> - Standardized (every service = Helm chart, same pipeline)
> - HPA for pod scaling, Karpenter for node scaling (picks cheapest Graviton instance, consolidates off-peak)
> - Istio free: mTLS, retries, circuit breaking. No code change.
> - Team knows containers. Don't fight your team's expertise.
>
> At 100 users? Fargate directly. Maybe a monolith. At 100K with 6 services? EKS with Karpenter.
>
> Graviton nodes: 20% cheaper, 20% better performance. Same container. No reason not to."

---

## How I Split Into Services

> "I don't start with 'let's do microservices.' I ask: what are the natural boundaries?
>
> My rule: **split when there's a different scaling need, different data pattern, or different team owner.**
>
> - **Catalog:** read-heavy, cacheable. Different from cart which is write-heavy.
> - **Cart:** write-heavy, session-like, ephemeral (TTL). Completely different pattern.
> - **Checkout:** payment-critical. If catalog crashes, checkout MUST NOT be affected. Blast radius.
> - **Search:** needs its own engine (OpenSearch). Can't do this well in PostgreSQL.
> - **Users/Auth:** owns identity. Shared across services. Separate lifecycle.
> - **Orders:** write-once, audit-trail. Different retention.
>
> 6 services. Not 60. Not 2. Each has a REASON to exist independently.
>
> **If a service doesn't have a reason to be separate → it shouldn't be.** Premature splitting = distributed monolith."

---

## Databases (Fit for Purpose)

> "Each service gets its own data store. My rule: **match the database to the access pattern.**
>
> **Catalog → Aurora PostgreSQL:**
> Products have variants, prices, categories, relationships. I need JOINs, complex filters (price range + brand + rating). Relational fits. Aurora specifically: 6 copies across 3 AZs, failover 30 seconds, up to 15 read replicas for heavy catalog browsing.
>
> **Cart → DynamoDB:**
> Just user_id → list of items. Key-value. No JOINs ever. Needs sub-10ms response. Needs TTL (cart expires 7 days, auto-cleanup). Needs instant scaling on Black Friday. DynamoDB on-demand: pay per request, scales to anything.
>
> **Search → OpenSearch:**
> Full-text search, autocomplete, faceted navigation on 5M products. PostgreSQL LIKE on 5M rows = disaster. OpenSearch: inverted index, relevance scoring, typo tolerance. Purpose-built.
>
> **Orders → Aurora PostgreSQL:**
> Transactional (ACID). Order with 5 items = one atomic write. Same engine as catalog (operational simplicity) but separate instance (failure isolation).
>
> **Cache → Redis:**
> Sub-millisecond reads. Product pages, sessions, rate limiting. My rule: **app works without cache - just slower.** Redis dies → queries hit Aurora directly (100ms vs 5ms). Degraded, not dead.
>
> Why multiple databases? Each optimized for its job. DynamoDB for cart is cheaper AND better than forcing key-value into PostgreSQL. One DB for everything = mediocre at everything.
>
> At 100 users? One PostgreSQL for everything. Fine. At 100K? Fit for purpose per service."

---

## Communication Between Services

> "6 services need to talk. My thumb rule: **user waiting → sync. Nobody waiting → async.**
>
> **Sync (HTTP/gRPC):**
> - Product page → Catalog checks stock from Inventory → sync (user staring at screen)
> - Checkout → Fraud Check → sync (must have score before proceeding)
> - Any call where NEXT STEP depends on the answer → sync
>
> **Async (SQS/EventBridge):**
> - Payment succeeds → send email → SQS. User already sees 'order placed.' Email arrives later.
> - Order placed → update analytics → Kinesis. User doesn't care when.
> - Order placed → notify warehouse → EventBridge. Warehouse processes when ready.
> - Service down? Message waits in queue. Processed when back. No data lost.
>
> **HTTP vs gRPC:**
> - HTTP/REST: simple, debuggable with curl. Default for 95% of calls.
> - gRPC: when raw speed matters (2ms vs 10ms) or streaming. Internal hot paths only.
>
> **SQS vs SNS vs EventBridge vs Kafka:**
> - SQS: one producer, one consumer. Simple task. 'Send email.'
> - SNS + SQS: one event, multiple consumers. 'Order placed' → email + inventory + analytics.
> - EventBridge: rules-based routing. 'If order > $1000, also trigger fraud review.'
> - Kafka: need ordered events, replay, very high throughput.
> - My default: SQS for tasks, EventBridge for events. Kafka only if replay/ordering needed.
>
> **Istio on sync path:** every call gets mTLS + retries + circuit breaking. Free. No code change."

---

## Platform Governance (Showing Depth)

> "This doesn't live in one account.
>
> My rule: **separate accounts for production, non-prod, shared services, security.**
>
> - Prod account: locked down. SCPs prevent dangerous actions.
> - Non-prod: cheaper instances, auto-stop outside hours, wider dev permissions.
> - Shared services: CI/CD, ECR, internal tools.
> - Security: CloudTrail aggregation, GuardDuty, Security Hub. Immutable.
> - Networking: TGW, centralized egress, DNS.
>
> All governed by Organizations + SCPs. Landing zone via Control Tower. Identity via IAM Identity Center federated with corporate AD.
>
> At 100 users? One account fine. At 100K enterprise? Proper multi-account with guardrails."

---

## Security (Woven In, Not Bolted On)

> "Security isn't added at the end. It's in every decision:
>
> - Edge: CloudFront + WAF + Shield
> - Network: private subnets, no IGW, Network Firewall domain filtering
> - Identity: Cognito for customers, Identity Center for internal, IRSA per pod
> - Service: Istio mTLS (zero trust internal)
> - Data: KMS encryption everywhere (SCP enforced)
> - Egress: pods only call approved domains
> - PCI: eliminated (Stripe tokenization)
> - Audit: CloudTrail + GuardDuty + Config → central audit account
>
> My rule: **each layer assumes the one above failed.** WAF misses → SG blocks → app validates → DB parameterized. Four barriers."

---

## Observability

> "Can't fix what I can't see:
>
> - **Metrics:** request rate, error rate, latency per service. Alarm: 5xx > 1% → page.
> - **Logs:** structured JSON, trace-id in every line. Search by trace-id → full story.
> - **Traces:** one trace follows request from CloudFront → ALB → service → DB and back.
> - **Canaries:** synthetic purchase every 5 min. Fails → alarm before customers notice.
> - **Business metrics:** orders/min, cart abandonment, revenue/hour. Not just infra."

---

## Deployment

> "Number one cause of outages? Bad deployments.
>
> - Rolling: new pods healthy before old ones die. maxUnavailable=0.
> - Canary for major: 5% traffic → watch 10 min → expand or rollback.
> - Feature flags: deploy dark, enable gradually, kill switch.
> - Rollback: 30 seconds. kubectl rollout undo.
>
> **Never all-at-once. Gradual, observable, reversible.**"

---

## Scaling for Black Friday

> "Auto-scales (don't worry): CloudFront, ALB, DynamoDB, SQS.
>
> Pre-scale 24hrs before: EKS min replicas, Aurora readers, Redis shards, OpenSearch nodes.
>
> Degrade gracefully under pressure: recommendations (show generic), reviews (cache only). Core path NEVER degrades.
>
> Load test 2 weeks before. Find bottlenecks. Fix. Repeat."

---

## Closing

> "Every decision has a WHY. ALB because path routing + WAF. EKS because multi-service + team knows containers. DynamoDB for cart because key-value + TTL. Async for email because user isn't waiting.
>
> Happy to go deeper on any piece."

---

---

# FOLLOW-UP QUESTIONS (What They'll Probe)

---

## Database Drill-Downs

**"Why not DynamoDB for everything?"**
> "Can't do JOINs, complex filters, aggregations. 'Products where price 50-100 AND brand=Nike AND rating>4 sorted by popularity' - that's relational. DynamoDB is single key lookup. Wrong tool."

**"How do you keep catalog and search in sync?"**
> "Event-driven. Product updated in Aurora → event → Lambda → updates OpenSearch. 2-3 second delay. Acceptable. Not real-time but close enough."

**"What about schema migrations?"**
> "Flyway. Versioned SQL in Git. CI/CD runs pending migrations before deploy. Backward-compatible: add columns nullable, never drop. Blue-green for breaking changes."

**"What if Aurora can't handle write volume?"**
> "First check: is it genuinely writes? Usually it's reads. If writes: Aurora Global DB write forwarding. Or event sourcing. Sharding is last resort. Aurora handles 200K writes/sec. That's enormous."

---

## Failure Scenarios

**"Checkout service crashes mid-payment?"**
> "Idempotency. Unique idempotency_key per payment. Stripe processes once. Retry = deduplicates. Order status=PENDING. Payment worker confirms/fails. Never half-processed. Saga compensates if downstream fails."

**"Entire AZ goes down during Black Friday?"**
> "3 AZs. Pod anti-affinity spreads replicas. Lost 1 AZ = ~33% capacity. HPA scales remaining pods immediately. Karpenter launches nodes in healthy AZs in 60 seconds. ALB stops routing to dead AZ in seconds. Aurora fails over (30s). Users: maybe 30 seconds of degradation. Not outage."

**"Redis goes down?"**
> "App works without it. Every cache call has fallback: miss → query DB. 100ms instead of 5ms. Functional. Redis cluster + multi-AZ: auto-heals. But I never TRUST it. Code handles cache miss gracefully."

**"DynamoDB throttles on Black Friday?"**
> "On-demand mode: auto-scales, no throttling unless account limits. Cart key = user_id. Natural distribution. No hot partition. If truly hitting limits: request quota increase pre-event."

**"Service has memory leak, slowly degrades?"**
> "Liveness probe catches it (health check fails under memory pressure). Kubernetes restarts pod. Automatic. Multiple pods: memory alarm → page engineer. Rolling restart buys time."

---

## Cost Probes

**"How do you optimize cost?"**
> "Built into every choice. Graviton (20% cheaper). Karpenter (consolidates off-peak). DynamoDB on-demand (zero idle cost). S3+CloudFront (pennies for static). Non-prod auto-stop (65% saving). Savings Plans (30% off steady-state). Total: ~$20-25K/month for 100K concurrent."

**"Most expensive component?"**
> "Usually Aurora or EKS compute. Aurora: RIs for production (30% off). EKS: Karpenter + Graviton + Spot for non-critical."

**"How to prevent cost surprises?"**
> "Budgets per account + anomaly detection. Alert at 80% forecast. Tagging enforcement via SCP. Monthly review dashboard: cost by team, by service, trend."

---

## Security Probes

**"Compromised pod tries to exfiltrate data?"**
> "Five barriers: IRSA (pod's role can't read other data) + network policy (can't talk to unauthorized services) + egress firewall (unapproved domains blocked) + endpoint policies (can't write to non-company S3) + mTLS (other services reject unknown identity). All five must fail."

**"How do you handle secrets?"**
> "Secrets Manager. Auto-rotation 30 days. External Secrets Operator syncs to K8s. Never in code, never in env vars directly. If leaked: auto-rotates, old credential immediately invalid."

**"What about PCI?"**
> "Scope eliminated. Stripe tokenization. Card numbers never enter our system. Customer enters card on Stripe's form. We get a token. PCI = Stripe's problem."

---

## Trade-Off Discussions

**"Why not multi-region active-active from start?"**
> "Doubles cost. Adds data consistency complexity. For 99.95%: single-region multi-AZ is sufficient. I do active-passive DR: Aurora Global DB replicating to second region. Failover in 5 minutes. Tested quarterly. Multi-region active-active only if business pays for 99.99%."

**"Isn't DynamoDB expensive for cart?"**
> "At low volume with on-demand: $1.25 per million writes. Cart is bursty + TTL + key-value. DynamoDB: no idle cost, instant scaling, auto-cleanup. PostgreSQL: always-on instance even when idle + connection management for bursts. For this pattern: DynamoDB cheaper AND simpler."

**"What with unlimited budget?"**
> "Multi-region active-active. Dedicated WAF team. Monthly chaos engineering in production. Continuous load testing. Architecture doesn't change much - budget buys redundancy, people, and testing depth."

**"What would you cut if budget halved?"**
> "In order: OpenSearch → Aurora full-text (worse but works). Redis → rely on read replicas (slower). Aurora → plain RDS Multi-AZ (lose fast failover). EKS → Fargate (lose bin-packing, gain zero cluster ops). Each has trade-off. Present as options with impact."

---

## Kubernetes-Specific

**"Pod-to-pod auth?"**
> "Istio mTLS. Cert per pod from Istio CA, rotated hourly. Authorization policy: 'catalog CAN call inventory on GET /stock.' Unknown pod → rejected. Zero trust. No code change."

**"Resource limits?"**
> "Every pod has requests AND limits. Without requests: Karpenter can't bin-pack. Without limits: memory leak takes down node. VPA in recommend mode to right-size."

**"Config across environments?"**
> "Helm values per environment. Same chart, different values. Secrets: External Secrets Operator from AWS Secrets Manager. GitOps: ArgoCD syncs from Git."

---

## The Meta-Question

**"How would you present this to executives?"**
> "Different depth per audience. Executives: one-page (handles 10x spike, 99.95%, $25K/month). Engineering: architecture diagram + ADR per choice. Security: threat model + control mapping. Finance: cost breakdown + comparison."

**"What if a team disagrees with your choice?"**
> "I present options, not mandates. Trade-off matrix. My recommendation and why. Their concerns. If valid counter → I change my mind. If preference without data → push back with evidence. Document. Move on."

---

## What They're Really Testing

```
THEY DON'T CARE IF: you memorize exact costs or name every service perfectly.

THEY CARE IF:
├── You ask questions BEFORE designing
├── You have REASONING for every choice (not "best practice")
├── You know alternatives AND why you rejected them
├── You handle failure scenarios gracefully
├── You think about cost as part of design
├── You can simplify for small and scale for large
├── You communicate clearly (not rambling)
└── You admit trade-offs (not "this is perfect")
```

---

## Quick Recall: Thumb Rules

```
├── Same for everyone → edge (CloudFront)
├── Need path routing or WAF → ALB
├── Sustained multi-service → EKS. Event-driven → Lambda. Simple → Fargate.
├── Match DB to access pattern (relational / key-value / search / cache)
├── User waiting → sync. Nobody waiting → async.
├── Each layer assumes the one above failed (security)
├── Never deploy all-at-once (canary, rolling, flags)
├── Cache accelerates. App works without it.
├── Split services by: scaling need, data pattern, team ownership
├── At 100 users: simplify everything. At 100K: this architecture.
└── Every choice has a WHY and a WHY NOT THE ALTERNATIVE.
```
