# Full Request Flow - Edge to Database (Enterprise)

---

## The Complete Flow

```
USER (browser/mobile)
  │
  ▼
1. DNS (Route 53)
   ├── User types: app.company.com
   ├── Route53 resolves to CloudFront IP
   ├── Routing policy: latency-based (nearest edge)
   └── Health checks: if primary down → DR

  ▼
2. EDGE (CloudFront CDN)
   ├── Static content (JS, CSS, images): served from edge cache
   ├── Dynamic content (API calls): forwarded to origin
   ├── SSL termination (ACM certificate)
   └── Geographic: 400+ edge locations

  ▼
3. WAF (Web Application Firewall)
   ├── Attached to: CloudFront or ALB
   ├── Blocks: SQL injection, XSS, bad IPs, rate limiting, bots
   ├── Managed rules (AWS, F5, Fortinet)
   └── If blocked → 403 (never reaches backend)

  ▼
4. LOAD BALANCER (ALB)
   ├── SSL termination (or re-encryption)
   ├── Path-based routing:
   │   /api/payments/* → payments TG
   │   /api/accounts/* → accounts TG
   ├── Health checks: only sends to healthy targets
   ├── Cross-AZ distribution
   └── Access logs → S3

   OR: API Gateway (for serverless/Lambda)
   ├── Authentication (JWT validation)
   ├── Rate limiting, throttling
   ├── Request validation
   └── Usage plans

  ▼
5. COMPUTE (where code runs)
   ├── EKS/ECS (containers): pods, service mesh, HPA, multi-AZ
   ├── Lambda (serverless): per-request, auto-scales, pay per use
   └── EC2 (VMs): ASG, legacy/monolith

  ▼
6. APP LOGIC
   ├── Validates input
   ├── Authenticates/authorizes (JWT claims)
   ├── Business logic
   ├── Calls other services (sync: REST/gRPC, async: SQS/SNS)
   └── Needs data → cache or DB

  ▼
7. CACHE (ElastiCache Redis/Memcached)
   ├── App checks cache FIRST:
   │   HIT: return immediately (<1ms)
   │   MISS: go to DB
   ├── What's cached: sessions, frequent reads, API responses, config
   ├── TTL: expire after X minutes
   ├── Invalidation: data changes → delete from cache
   ├── Patterns:
   │   Cache-aside: check cache → miss → read DB → write cache
   │   Write-through: write DB AND cache simultaneously
   └── Multi-AZ replicas for HA

  ▼
8. DATABASE (Aurora/RDS/DynamoDB)
   ├── Cache MISS or write operation
   ├── READs: read replica (offload), response 5-50ms
   ├── WRITEs: primary only, replicated to standby
   ├── Aurora PostgreSQL:
   │   Multi-AZ, up to 15 read replicas, auto-scales storage
   │   Encrypted (KMS), Global Database for DR
   ├── DynamoDB (NoSQL):
   │   Single-digit ms, auto-scales, global tables
   └── Connection pooling: RDS Proxy (for Lambda)

  ▼
9. RESPONSE BACK (reverse path)
   DB → App → ALB → CloudFront → User
   Total: 50-200ms (cache hit), 100-500ms (cache miss)
```

---

## Cross-Cutting Concerns

```
OBSERVABILITY:
├── CloudWatch Metrics: latency, errors, CPU at each layer
├── X-Ray: traces across ALL services (end-to-end)
├── CloudWatch Logs: application logs
├── ALB access logs → S3
└── Dashboard: single view of health

SECURITY:
├── WAF: edge protection
├── Security Groups: per-service rules
├── IAM: per-service permissions
├── KMS: encryption everywhere
├── Secrets Manager: credentials
└── CloudTrail: audit trail

ASYNC FLOWS (outside request path):
├── SQS → worker (send email, process later)
├── EventBridge → Lambda (event-driven)
├── Kinesis → real-time analytics
└── User doesn't wait for these
```

---

## ALB vs API Gateway

```
ALB:
├── Container workloads (EKS/ECS), EC2
├── Path-based routing, WebSocket
├── Cheaper at high throughput
└── You manage scaling, cert, WAF

API Gateway:
├── Lambda backends (serverless)
├── Auth, rate limiting, usage plans, API keys
├── Request/response transformation
└── AWS handles scaling (fully managed)
```

---

## Interview Line

> "Request hits Route53 for DNS, CloudFront for edge caching and TLS termination, WAF filters malicious traffic, ALB routes by path to correct target group. Compute on EKS with Istio mTLS between services. App checks ElastiCache first - hit returns under 1ms. Miss goes to Aurora read replica. Writes to primary, sync-replicated. X-Ray traces end-to-end, CloudWatch at every layer."
