# Caching Complete (Types, Strategies, Problems, Redis vs Memcached)

## What Is Cache

```
Cache = store frequently accessed data closer to where it's needed.
WHY: avoid expensive/slow operations (DB query, API call, disk read).
RULE: cache is ACCELERATION, not dependency. App works without it (slower, not broken).
```

## Types of Cache (By Location)

### 1. Browser Cache (Client-Side)
- WHERE: user's browser
- WHAT: CSS, JS, images, fonts
- HOW: Cache-Control: max-age=86400
- INVALIDATE: change filename (style.v2.css)
- SAVES: bandwidth, latency, server load

### 2. CDN Cache (Edge)
- WHERE: CloudFront 400+ edge locations
- WHAT: static assets + optionally API responses
- TTL: images=24hrs, CSS/JS=1hr, API=seconds
- SAVES: origin load, latency (10ms vs 100ms)

### 3. Application Cache (In-Memory)
- WHERE: within app process (RAM)
- WHAT: computed results, config, parsed templates
- RISK: per-instance, not shared, inconsistent across pods
- SAVES: CPU cycles, repeated computation

### 4. Distributed Cache (Redis/ElastiCache)
- WHERE: dedicated cache cluster shared across all pods
- WHAT: DB query results, sessions, rate limit counters
- HOW: check Redis → hit? return. Miss? query DB → store → return.
- TTL: per key (profile 5min, catalog 1min, session 30min)
- SAVES: database load (90% reads from cache)

### 5. Database Cache (Buffer Pool)
- WHERE: inside database engine memory
- WHAT: recently accessed rows, index pages, query plans
- HOW: DB automatically caches hot data (shared_buffers)
- SAVES: disk I/O

### 6. DNS Cache
- WHERE: OS, browser, resolver
- WHAT: DNS results (google.com = 142.250.80.46)
- TTL: from DNS record (60s, 300s)
- SAVES: DNS lookup latency

### 7. API Response Cache
- WHERE: API Gateway or CloudFront
- WHAT: GET responses same for many users
- CACHE: GET /api/products/popular (same for everyone)
- DON'T CACHE: GET /api/my-orders (user-specific)
- SAVES: backend compute

## Caching Strategies

### Cache-Aside (Lazy Loading) - MOST COMMON (90% of cases)
- READ: check cache → hit? return. Miss? query DB → write to cache → return.
- WRITE: write to DB. Don't update cache. TTL handles expiry.
- STALE: possible (during TTL window). Acceptable for most.

### Write-Through
- WRITE: write to cache AND DB simultaneously.
- STALE: never (always in sync).
- DOWNSIDE: writes slower (two writes).
- USE: when stale reads unacceptable (balance, inventory).

### Write-Behind (Write-Back)
- WRITE: write to cache ONLY. Cache async writes to DB later.
- FAST: one write only.
- RISK: cache dies before DB write = DATA LOSS.
- USE: metrics, view counts. NEVER for financial data.

### Read-Through
- App talks to cache ONLY. Cache fetches from DB on miss.
- App doesn't know DB exists.
- Less common.

### Refresh-Ahead
- Cache proactively refreshes BEFORE TTL expires.
- No miss penalty for hot data.
- USE: homepage, trending (must never be stale).

## Cache Invalidation

### TTL (Most Common)
- Key expires after X seconds. Auto-deleted.
- Simple. Slightly stale during window. Good enough 95%.

### Explicit Invalidation
- DB updates → delete/update cache key in code.
- Always fresh. More complexity. Race conditions possible.

### Event-Driven
- DB update → event → Lambda → invalidate cache.
- Decoupled. Clean separation between services.

### Versioned Keys
- Key includes version: "product:123:v5"
- Update → new version → old expires naturally. No delete needed.

## Cache Problems

### Cache Stampede (Thundering Herd)
- Popular key expires → 1000 requests hit DB simultaneously
- FIX: lock (one refreshes, others wait) OR jittered TTL

### Hot Key
- One key accessed millions of times → single node overloaded
- FIX: replicate across nodes, or local in-app cache for that key

### Cache Avalanche
- Many keys expire SAME TIME → DB flooded
- FIX: random jitter on TTL (60 ± random(10) seconds)

### Cache Penetration
- Request for data that DOESN'T EXIST → miss every time → DB hit every time
- FIX: cache the NULL ("product:999 = NOT_FOUND, TTL=60s") OR bloom filter

### Cache Inconsistency
- Cache says X, DB says Y
- FIX: short TTL (eventually corrects), explicit invalidation on write

## Redis vs Memcached

```
REDIS:
├── Data structures: strings, lists, sets, sorted sets, hashes, streams
├── Persistence: can survive restart
├── Replication: primary + replicas (HA + read scaling)
├── Cluster mode: shard across nodes
├── Features: pub/sub, TTL, geo, streams, scripting
├── Use: sessions, caching, rate limiting, leaderboards, queues
└── CHOOSE: 95% of cases

MEMCACHED:
├── Simple key-value only (strings)
├── No persistence, no replication
├── Multi-threaded (high-throughput simple cache)
├── Use: pure simple caching at extreme scale
└── CHOOSE: only if simple cache + don't need features

DEFAULT: Redis.
```

## Cache in Architecture

```
LAYER           CACHE              WHAT                    TTL
Browser         Browser cache      CSS, JS, images         24hrs
Edge            CloudFront         Static + API            varies
Application     In-process         Config, keys            app lifetime
Distributed     Redis              DB results, sessions    1-60min
Database        Buffer pool        Hot rows, indexes       automatic
DNS             OS/resolver        IP lookups              60-300s
```

## Design Rules
- Every read hits cache first. DB is last resort.
- 90% reads from cache = healthy.
- App WORKS without cache (slower, not broken).
- Cache failure = degraded (100ms instead of 5ms). Not outage.

## Interview One-Liner

> "Cache at every layer: browser for assets, CloudFront at edge, Redis for DB data and sessions. Cache-aside with TTL for 90% of cases. Design so app works without cache. Key challenges: invalidation (TTL + events), stampede (lock/jitter), hot keys (replicate). Redis over Memcached for versatility. 90% reads from cache, DB only on miss."
