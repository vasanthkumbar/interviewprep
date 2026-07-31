# Load Balancing

## Layer 4 vs Layer 7

```
Layer 4 (Transport - TCP/UDP):
├── Routes based on: IP + port only
├── Cannot inspect: HTTP headers, URL path, cookies
├── Faster: no content inspection
├── Use: TCP services (databases, non-HTTP), extreme performance
└── AWS: NLB

Layer 7 (Application - HTTP/HTTPS):
├── Routes based on: URL path, hostname, headers, cookies
├── Can inspect: request content, modify headers
├── Slower: content inspection overhead
├── Use: web apps, APIs, microservices (most common)
└── AWS: ALB
```

## Algorithms

```
Round Robin: rotate through servers evenly (simplest)
Least Connections: send to server with fewest active connections
IP Hash: same client IP → same server (basic sticky)
Weighted: send more to bigger/faster servers
Random: random selection (surprisingly effective)
```

## Health Checks

```
LB periodically checks each target:
├── HTTP GET /health → expects 200
├── Interval: every 10-30 seconds
├── Unhealthy threshold: 2-3 consecutive failures → remove from rotation
├── Healthy threshold: 2-3 consecutive successes → add back
└── Without health checks: LB sends traffic to dead servers (bad UX)
```

## Key Interview Points

1. "ALB (L7) for HTTP routing + WAF + path-based. NLB (L4) for TCP + static IP + PrivateLink."
2. "Health checks are critical: without them, LB sends to dead targets."
3. "Cross-zone balancing: traffic distributed across ALL AZ targets evenly."
4. "Connection draining (deregistration delay): finish in-flight requests before removing target."
