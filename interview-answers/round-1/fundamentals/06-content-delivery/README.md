# Content Delivery & Storage (Where Website Data Lives)

## What Browser Downloads (One Page Load = 20-100+ Requests)

```
YOU VISIT: https://shop.company.com/products/shoes

REQUEST 1: GET /products → HTML (structure: what goes where)
REQUEST 2-5: CSS + JavaScript (how it looks + how it behaves)
REQUEST 6-20: images, icons, fonts, diagrams (visual assets)
REQUEST 21+: API calls (GET /api/products → JSON data)

Each is a separate HTTP request. Browser assembles them into the page you see.
```

## Where Things Are Stored

```
STORAGE TYPE        WHAT                           ACCESSED BY
────────────        ────                           ───────────
S3                  Images, CSS, JS, videos,       CloudFront → Browser
                    PDFs, static HTML

RDS (PostgreSQL)    Structured data: users,        App server → API → Browser
                    products, orders, accounts

DynamoDB            Session data, cart items,       App server (fast key-value)
                    counters, config

ElastiCache/Redis   Cached DB queries, sessions,   App server (avoid DB hits)
                    hot data

EFS/EBS             File uploads, documents,        App server (file system)
                    generated reports

Elasticsearch       Search indexes                  App server → search API
```

## Architecture Patterns

### Pattern 1: Static Website (Simplest)
```
All files (HTML, CSS, JS, images) in S3. Served via CloudFront.
No server. Just files in a bucket.
Examples: marketing sites, docs, blogs.
Cheapest. Fastest. Most scalable.

Browser → CloudFront (edge) → S3 (origin)
```

### Pattern 2: Dynamic Web App (Most Common)
```
Static (CSS, JS, images): S3 + CloudFront
Dynamic (API, user-specific data): Application server + Database

Browser → CloudFront → S3 (static assets)
Browser → CloudFront → ALB → Pod → Database (dynamic API)

Examples: Gmail, banking, e-commerce
```

### Pattern 3: Server-Rendered (Traditional)
```
Server generates full HTML per request (queries DB, builds page).
Static assets still on S3/CDN.
Examples: WordPress, older enterprise apps.

Browser → ALB → EC2 (renders HTML from DB)
Browser → CloudFront → S3 (images, CSS)
```

## CloudFront CDN

```
WHAT: copies static files to 400+ edge locations worldwide
WHY: user in Dublin served from Dublin edge (not us-east-1). Milliseconds.

├── First request: CloudFront fetches from S3 (origin), caches at edge
├── Next requests: served from edge cache (instant, no origin hit)
├── Cache TTL: images=1 year, CSS/JS=1 week, API=seconds/no-cache
└── REDUCES: latency (closer to user) + origin load (fewer S3 hits)
```

## Page Load Sequence

```
1. DNS: shop.company.com → CloudFront IP (nearest edge) [50ms]
2. TLS: handshake with CloudFront (ACM cert) [50ms]
3. HTML: CloudFront → ALB → app server → HTML [200ms]
4. Browser reads HTML: "I need CSS, JS, images"
5. CSS/JS/Images: CloudFront → cached at edge → instant [100ms]
6. JS runs: calls API (GET /api/products?category=shoes)
7. API: CloudFront → ALB → pod → DB query → JSON [200ms]
8. JS renders: builds product list from JSON [100ms]
TOTAL: ~1-3 seconds

Most time = network latency + DB query. CDN makes static stuff instant.
```

## Interview Relevance

```
YOUR ROLE:
├── Architect WHERE things are stored (S3, RDS, Redis, EFS)
├── Architect HOW they're served (CloudFront, ALB, API Gateway)
├── Optimize PERFORMANCE (cache at edge, reduce DB hits, Redis for hot data)
├── Secure EACH layer (S3 policy, WAF on ALB, DB SG, encryption)
└── Scale (S3=infinite, CloudFront=global, pods=auto-scale, RDS=read replicas)
```

## Interview One-Liner
> "Static assets in S3 served through CloudFront for global low-latency delivery. Dynamic content from application tier backed by RDS, with Redis caching hot queries. CloudFront reduces origin load and puts content at the edge - 400+ locations worldwide. Each layer: encrypted at rest and in transit, access-controlled, cost-optimized with appropriate caching TTLs."
