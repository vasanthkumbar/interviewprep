# Caching Strategies

## Cache Layers

```
Client-side: browser cache, app cache (fastest, least control)
    ↓
CDN: CloudFront (edge, <50ms globally for static/API responses)
    ↓
Application: in-memory (Redis/Memcached via ElastiCache)
    ↓
Database: query cache, materialized views
    ↓
Origin: actual database/service (slowest, most authoritative)
```

## When to Cache

```
Cache when:
├── Data is read frequently, changes rarely
├── Expensive to compute/fetch (complex DB query, external API call)
├── Latency-sensitive (every ms counts)
└── Source system has rate limits (external API)

Don't cache when:
├── Data changes constantly (stock prices in real-time)
├── Every request needs latest data (banking balance)
├── Data is unique per request (user's real-time location)
└── Cache hit rate would be very low (random access patterns)
```

## CloudFront (CDN Layer)

```
Use for:
├── Static assets (JS, CSS, images): TTL hours-days
├── API responses (if cacheable): TTL seconds-minutes
├── Entire web pages (SSR): TTL varies
└── Video streaming, downloads

Benefits beyond caching:
├── Reduced latency (served from edge)
├── Reduced origin load (fewer requests reach backend)
├── Cheaper data transfer ($0.01-0.02/GB vs $0.09/GB from origin)
└── DDoS protection (absorbed at edge)
```

## ElastiCache (Application Layer)

```
Redis vs Memcached:
├── Redis: data structures, persistence, replication, pub/sub, Lua scripting
├── Memcached: simple key-value, multi-threaded, no persistence
└── Default: Redis (more features, covers 95% of use cases)

Patterns:
├── Cache-aside: app checks cache → miss → fetch from DB → store in cache
├── Write-through: write to cache + DB simultaneously (always consistent)
├── Write-behind: write to cache → async write to DB (faster but risk)
└── TTL-based expiry: data auto-expires after N seconds (eventual consistency)
```

## Key Interview Points

1. "Cache at every layer: CloudFront (edge), ElastiCache (app), DB query cache. Each reduces load on the next."
2. "Cache-aside is most common: check cache → miss → fetch → store. Simple and safe."
3. "TTL = eventual consistency. Choose TTL based on: how stale can this data be?"
4. "CloudFront for APIs too (not just static). Even 5-second TTL at edge reduces origin load massively."
5. "Cache invalidation is the hard part. Use short TTLs rather than manual invalidation where possible."
