# Design Round: Build a Highly Scalable, Reliable, Cost-Budgeted E-Commerce Platform

## Phase 1: Clarifying Requirements (First 5 Minutes)

> "Before I draw anything, I need to understand the problem."

**Questions I'd ask:**

```
SCALE:
- How many users? (10K concurrent? 100K? 1M?)
- Peak traffic patterns? (Black Friday 10x? Steady?)
- How many products in catalog? (1K? 1M? 100M?)
- Geographic reach? (single country? global?)

RELIABILITY:
- What's the availability target? (99.9%? 99.99%?)
- What's acceptable downtime during deploy? (zero? 30s?)
- RPO/RTO? (how much data loss acceptable? how fast recover?)

BUDGET:
- Monthly cloud budget? ($10K? $100K? $500K?)
- Optimizing for cost or speed-to-market first?

FEATURES (scope):
- Product catalog + search
- User accounts + auth
- Shopping cart + checkout
- Payment processing
- Order management + fulfillment
- Reviews/ratings, recommendations, notifications

CONSTRAINTS:
- PCI compliance? (handling card data directly or via Stripe/Adyen?)
- Data residency? (EU data stays in EU?)
- Existing systems to integrate? (ERP, warehouse, CRM?)
- Team size and expertise?
```

**Assumed for this design:**
- 100K concurrent users, 10x spike on sales events
- 99.95% availability (4hr downtime/year max)
- Global (US + EU primarily)
- PCI via payment provider (Stripe) - no card data stored
- Budget-conscious but not cutting corners on reliability
- 5M products in catalog

---

## Phase 2: High-Level Architecture (The Whiteboard)

```
USERS (global)
    │
    ▼
ROUTE53 (DNS, latency-based routing)
    │
    ▼
CLOUDFRONT (CDN - static assets, edge caching, WAF, Shield)
    │
    ├─── Static content (S3): images, CSS, JS, product photos
    │
    └─── Dynamic content (API):
         │
         ▼
    ALB (Layer 7, path-based routing, WAF)
         │
         ├─── /api/catalog/*    → Catalog Service
         ├─── /api/cart/*       → Cart Service
         ├─── /api/checkout/*   → Checkout Service
         ├─── /api/user/*       → User Service
         ├─── /api/search/*     → Search Service
         └─── /api/orders/*     → Order Service
              │
              ▼
    EKS (Kubernetes - all services)
         │
         ├─── Catalog Service → Aurora PostgreSQL (read replicas)
         ├─── Cart Service → DynamoDB (session-like, fast, TTL)
         ├─── Checkout Service → SQS → Payment Worker → Stripe API
         ├─── User Service → Aurora PostgreSQL + Cognito (auth)
         ├─── Search Service → OpenSearch (product search, facets)
         ├─── Order Service → Aurora PostgreSQL + SQS → Fulfillment
         └─── Recommendation → DynamoDB + ML (pre-computed, cached)
              │
              ├─── Redis (ElastiCache): catalog cache, session, rate limiting
              ├─── SQS: async processing (email, notifications, analytics)
              └─── EventBridge: event-driven (order.placed → email + inventory + analytics)
```

---

## Phase 3: Component Decisions (Why Each Choice)

### Frontend
- React SPA, server-rendered critical pages (SEO: product pages)
- Hosted on S3 + CloudFront (global, fast, cheap, infinite scale)
- Product images: S3 + CloudFront + Lambda@Edge (responsive resize)
- Why not EC2: static content doesn't need servers. S3 = $0.023/GB.

### API Layer
- ALB with path-based routing to different services
- Why ALB not API Gateway: cost at scale. 100K concurrent = millions of requests. API Gateway $3.50/M. ALB ~$20/month fixed. 10x cheaper at scale.
- Rate limiting: WAF rate-based rules on ALB
- Auth: JWT validation (Cognito integration)

### Compute (EKS)
- Why EKS: multiple services, team autonomy, independent deployments, proven at scale
- Why not Lambda: checkout needs consistent latency (no cold starts on payment path)
- Karpenter, Graviton (arm64), mixed instance types
- 3+ replicas per service across 3 AZs, HPA, Istio mTLS

### Databases (Fit-for-Purpose)

```
WHAT                  DATABASE            WHY
Product catalog       Aurora PostgreSQL    Relational, complex queries, joins
Shopping cart         DynamoDB             Key-value, fast, TTL, scales infinitely
User accounts        Aurora PostgreSQL    Relational (orders, addresses, prefs)
Orders               Aurora PostgreSQL    Transactional, relational
Search               OpenSearch           Full-text, facets, autocomplete
Sessions/cache       Redis                Sub-ms, ephemeral, invalidation
Recommendations      DynamoDB             Pre-computed key-value, fast reads
Events               Kinesis/Kafka        Ordered, replay, multiple consumers
```

- Multiple databases: each optimized for access pattern, independent scaling, failure isolation

### Async Processing

```
WHAT                  HOW                     WHY ASYNC
Payment processing    SQS → Payment Worker    Don't block checkout
Email notifications   SQS → Email Service     User doesn't wait for email
Inventory update      EventBridge → Lambda    Eventually consistent OK
Analytics             Kinesis → Firehose → S3 Don't block user
Recommendations       Batch nightly           Pre-compute → DynamoDB
```

- Rule: if user isn't waiting for it, async.

---

## Phase 4: Reliability Design

- **DNS:** Route53 health checks, failover to DR region
- **CDN:** CloudFront origin failover (primary ALB → secondary region)
- **LB:** ALB multi-AZ, health checks 30s, deregistration 30s
- **Compute:** 3+ replicas, 3 AZs, PDB, HPA, rolling deploys
- **Database:** Aurora Multi-AZ (auto-failover 30s), read replicas for catalog
- **Cache:** Redis cluster multi-AZ. App works without cache (slower, not broken).
- **Queues:** SQS inherently HA. DLQ for failed messages.
- **Payment:** Idempotent. Retry-safe. Unique order-reference prevents double-charge.
- **Deploys:** Canary (5% → 25% → 100%). Circuit breaker rollback.

Availability math: single service 99.99%, chain of 5 = 99.95%. Meets target.

---

## Phase 5: Scalability (10x Spike - Black Friday)

- **CloudFront:** absorbs static at edge (no origin scaling needed)
- **ALB:** auto-scales (AWS managed)
- **EKS + HPA:** pods scale out. Karpenter adds nodes in 60s.
- **Aurora:** add read replicas for catalog reads
- **DynamoDB:** on-demand mode (scales instantly to any traffic)
- **Redis:** cluster mode (add shards pre-event)
- **SQS:** unlimited throughput. Absorbs async spike.
- **OpenSearch:** pre-scale data nodes before event

**Pre-event prep:** load test 2 weeks before, pre-scale (HPA min, readers, Redis), feature flags (disable non-critical under stress), war room on standby.

---

## Phase 6: Cost Design

```
STEADY STATE (~$30-40K/month):
├── EKS (Graviton, Karpenter): ~$8K
├── Aurora (Multi-AZ + 2 readers): ~$5K
├── DynamoDB (on-demand): ~$2K
├── Redis (cluster, r6g): ~$3K
├── CloudFront + S3: ~$2K
├── OpenSearch (3-node): ~$3K
├── NAT/networking: ~$2K
├── Monitoring/logging: ~$1K
├── Misc (SQS, Lambda, secrets): ~$1K
└── With Savings Plans (30% off): ~$19-25K/month

COST CONTROLS:
├── Savings Plans for steady-state compute (30% off)
├── Karpenter consolidation off-peak
├── DynamoDB on-demand (pay per use)
├── Non-prod auto-stop nights/weekends (65% saving)
├── S3 lifecycle (IA after 30d, Glacier after 90d)
├── Aurora RIs for prod DBs
├── CloudFront caching (reduces origin hits)
└── Budgets: alert at $35K, cap alarm at $100K (event)
```

---

## Phase 7: Security

- **Edge:** CloudFront + WAF + Shield (SQLi, XSS, bots, rate limit, geo-block)
- **Network:** Private subnets only. NAT for egress. VPC endpoints.
- **Identity:** Cognito for customers. Identity Center for internal. IRSA for pods.
- **Data:** Encryption everywhere (KMS CMK). No card data stored (Stripe handles).
- **Service:** Istio mTLS between pods. Network policies.
- **Egress:** Network Firewall domain filtering.
- **Audit:** CloudTrail, GuardDuty, Config, Security Hub.
- **Compliance:** PCI scope minimized via Stripe tokenization.

---

## Phase 8: Observability

- **Metrics:** CloudWatch + custom (order rate, cart abandonment, payment success %)
- **Logs:** Structured JSON, centralized, correlated with trace-id
- **Traces:** X-Ray/OTEL distributed tracing (click → order → fulfillment)
- **Dashboards:** Golden signals per service (latency, traffic, errors, saturation)
- **Alarms:** 5xx > 1% → page. Latency p99 > 2s → page. Payment fail > 5% → page.
- **Canaries:** Synthetic purchase every 5 min. Fails → alarm before users notice.
- **Business:** Orders/min, revenue/hour, abandonment rate (business KPIs not just infra)

---

## Phase 9: CI/CD & Deployment

- **Code:** GitHub/Bitbucket → PR → review → merge
- **Build:** Jenkins/CloudBees → Docker → ECR
- **Deploy:** ArgoCD (GitOps) or Helm via pipeline
- **Strategy:** Rolling (standard), Canary (major), Blue-Green (DB migrations)
- **Testing:** Unit → Integration → Load test (pre-prod mirrors prod)
- **Rollback:** < 60s. kubectl rollout undo or ArgoCD sync previous.
- **Feature flags:** Deploy dark, enable gradually, kill switch.

---

## Phase 10: Interview Presentation Structure

```
2 min:  requirements clarification (ask questions)
5 min:  draw high-level architecture (boxes + arrows)
5 min:  key decisions (why Aurora, why EKS, why DynamoDB for cart)
3 min:  reliability + scalability
3 min:  cost + security highlights
2 min:  "anything you want me to go deeper on?"

TOTAL: ~20 min design. Leaves 25 min for follow-ups.
KEY: hit big decisions. Let them drill into what THEY care about.
```

---

## Common Challenges (If They Push Back)

### "Why Not Serverless?"
> "For checkout: Lambda cold starts add 200-500ms on payment flow. Unacceptable. For background (email, analytics, resize): absolutely Lambda. I use serverless WHERE it fits (async, event-driven) and containers WHERE I need consistent latency (critical path). Both, fit for purpose."

### "Why Not Microservices From Day 1?"
> "I start with 5-6 well-bounded services, not 50. Each has clear domain and independent data. Don't split further until scaling or team-ownership demands it. Premature microservices = distributed monolith with network overhead and no benefit."

### "How Do You Handle Region Failure?"
> "Active-passive DR. Primary eu-west-1, standby eu-west-2. Aurora Global Database (<1s replication lag). S3 cross-region replication. Route53 failover. RPO <1 minute. RTO <5 minutes. Tested quarterly."

### "Why Multiple Databases? Isn't That Complex?"
> "Each is optimized for its access pattern. DynamoDB for cart (key-value, TTL, infinite scale) is simpler AND cheaper than forcing it into PostgreSQL. OpenSearch for search (full-text, facets) is better than SQL LIKE queries. The complexity is bounded - each service owns its data store. Teams don't need to understand all databases - just theirs."
