# System Design Concepts for a Principal Architect

## 1. CAP Theorem

```
You can only guarantee 2 of 3:
├── Consistency: every read gets the latest write
├── Availability: every request gets a response
├── Partition tolerance: system works despite network splits

IN PRACTICE:
├── CP: banking transactions (correct > available)
├── AP: product catalog (available > perfectly consistent)
├── CA doesn't exist in distributed systems (network WILL partition)

"I choose based on business need. Payment ledger: CP. Product recommendations: AP."
```

## 2. Consistency Models

```
STRONG: read always returns latest write (RDS, DynamoDB consistent read)
EVENTUAL: read might return stale, catches up shortly (DynamoDB default, S3, DNS)
READ-AFTER-WRITE: you see your own writes. Others might not yet.

Bank balance: strong. Shopping cart: read-after-write. Product reviews: eventual.
```

## 3. Horizontal vs Vertical Scaling

```
VERTICAL (scale up): bigger machine. Has ceiling. Single point of failure.
HORIZONTAL (scale out): more machines. No ceiling. Must design for distribution.

Database: vertical first, horizontal when forced (read replicas, sharding)
Compute: always horizontal (pods, ASG)
Cache: horizontal (Redis cluster, add shards)
```

## 4. Load Balancing Strategies

```
ROUND ROBIN: rotate equally. Simple.
LEAST CONNECTIONS: send to least busy target.
WEIGHTED: 80/20 split. Canary. Gradual migration.
CONSISTENT HASHING: same key → same target (cache affinity, sharding).
GEOGRAPHIC: route to nearest region (latency-based).

ALB: round robin + slow start + stickiness
NLB: flow hash (src IP + port + protocol)
DNS: weighted, latency, failover, geolocation
Service mesh: client-side load balancing (smarter than kube-proxy)
```

## 5. Caching Strategies

```
CACHE ASIDE (most common):
├── Check cache → hit? return. Miss? query DB → store in cache → return.
├── 90% of cases. Redis + RDS pattern.

WRITE THROUGH:
├── Write to cache AND DB simultaneously. Cache always fresh. Writes slower.

WRITE BEHIND:
├── Write to cache only. Cache async writes to DB. Fast writes. Risk: data loss if cache dies.

TTL: cache expires after X seconds. Short = more DB hits. Long = stale data.

CACHE STAMPEDE:
├── Cache expires → 1000 requests hit DB simultaneously
├── Fix: lock (one refreshes, others wait) or staggered TTL (random jitter)
```

## 6. Database Sharding & Partitioning

```
VERTICAL PARTITIONING: split columns (profile table vs photos table)
HORIZONTAL SHARDING: split rows (users A-M shard 1, N-Z shard 2)

SHARD KEY CHOICE:
├── Bad (timestamp): hot partition (all writes to same shard)
├── Good (user_id): evenly distributed
├── Best: high-cardinality, even distribution, matches query pattern

"I avoid sharding until forced. Read replicas first. Vertical scaling first. Shard as last resort."

DynamoDB: automatic sharding (partition key)
Aurora: read replicas for read scaling. Write = single writer.
```

## 7. Event-Driven Architecture

```
WHAT: services communicate via events, not direct calls.
WHY: loose coupling, independent scaling, failure isolation.

PATTERNS:
├── Event notification: "order.placed" → consumers react independently
├── Event sourcing: store ALL events as source of truth (replay to rebuild state)
├── CQRS: separate read model from write model

EVENT SOURCING:
├── Store events, not state. Replay to any point. Full audit trail.
└── Used: financial systems, ledgers, compliance

CQRS:
├── Write side: events (Kafka). Read side: materialized view (DynamoDB, OpenSearch)
└── Used: dashboards, reporting (read pattern ≠ write pattern)
```

## 8. Idempotency

```
WHAT: same operation applied multiple times = same result as once.
WHY: networks unreliable. Retries happen. Must not double-charge.

HOW:
├── Unique request ID (client generates, server deduplicates)
├── Database constraint (unique order reference)
├── SQS FIFO deduplication (MessageDeduplicationId)

"Every write operation in my system is idempotent. Retries are safe by design."
```

## 9. Circuit Breaker Pattern

```
STATES:
├── CLOSED: normal. Requests flow. Count failures.
├── OPEN: too many failures. Stop calling. Return fallback immediately.
├── HALF-OPEN: after timeout, try one request. Success → CLOSED. Fail → OPEN.

WHY: prevents cascade. One slow service doesn't bring down everything.
IMPLEMENTED VIA: Istio (built-in), Resilience4j (Java), Polly (.NET)

"Without circuit breaker: one dependency brings down everything.
 With it: one dependency degrades, rest continues."
```

## 10. Rate Limiting & Backpressure

```
RATE LIMITING: reject above threshold (protect system)
├── Token bucket: steady rate with burst
├── Sliding window: count in last N seconds
├── Return 429 (client retries with backoff)

BACKPRESSURE: slow producers when consumers can't keep up
├── Queue full → reject new messages
├── Consumer lag increasing → scale consumers
├── Without backpressure: queue grows → OOM → crash
```

## 11. Saga Pattern (Distributed Transactions)

```
PROBLEM: order needs reserve inventory + charge payment + create shipment.
         Each different service. No single transaction. What if payment ok but shipment fails?

SAGA: sequence of local transactions with compensating actions.
├── Step 1: reserve inventory → success
├── Step 2: charge payment → success
├── Step 3: create shipment → FAILS
├── COMPENSATE: refund payment → release inventory

TWO TYPES:
├── Choreography: events (loose, simple, hard to debug)
├── Orchestration: central coordinator - Step Functions (clear, easy to debug)

"Orchestrated saga via Step Functions. Each step has compensation Lambda."
```

## 12. Data Replication Patterns

```
SYNCHRONOUS: confirmed after replica confirms. Zero data loss. Higher latency.
├── Used: RDS Multi-AZ

ASYNCHRONOUS: confirmed immediately. Replica catches up. Possible data loss.
├── Used: Aurora read replicas, cross-region, DynamoDB Global Tables

"Same-region HA: synchronous (zero RPO). Cross-region DR: async (accept <1s loss)."
```

## 13. Service Discovery

```
DNS-BASED (Kubernetes):
├── users-service.default.svc.cluster.local → ClusterIP → pod IPs
├── Automatic. No config. 90% of in-cluster communication.

SERVICE REGISTRY (Cloud Map):
├── Cross-VPC, ECS services, external discovery.

SERVICE MESH (Istio):
├── Sidecar knows all services. Adds mTLS, retries, circuit breaking.

"DNS in K8s. Cloud Map cross-VPC. Service mesh for zero-trust."
```

## 14. Bulkhead Pattern (Failure Isolation)

```
WHAT: isolate resources so one failure doesn't consume everything.

WITHOUT: one thread pool for all calls. Payment slow → ALL services blocked.
WITH: separate pool per dependency. Payment slow → only payment affected.

IMPLEMENTATION:
├── Separate connection pools per downstream
├── Separate K8s deployments (blast radius = one service)
├── Separate AWS accounts (blast radius = one account)

"Bulkheading at every level: code (pools), infra (pods), accounts (blast radius)."
```

## 15. Distributed Tracing & Observability

```
THREE PILLARS:
├── Metrics: WHAT is happening (counts, rates, latency)
├── Logs: WHY it happened (errors, stack traces)
├── Traces: WHERE in the chain (which service, which call)

GOLDEN SIGNALS (Google SRE):
├── Latency, Traffic, Errors, Saturation

TRACE PROPAGATION:
├── Request ID at edge → passed through every service → every log includes it
├── One trace: CloudFront → ALB → service A → service B → DB and back

"Alert on symptoms (golden signals). Traces tell me WHERE."
```

## Quick Reference Table

```
CONCEPT             WHEN TO USE                              ONE-LINER
CAP theorem         Choosing consistency                     "CP for money, AP for content"
Eventual consistency Non-critical reads                      "Acceptable stale for availability"
Horizontal scaling   Compute, stateless                      "Add more, not bigger"
Caching             Reduce DB load                           "Cache aside + TTL. Design for cache miss."
Sharding            Write exceeds single DB                  "Last resort. Replicas first."
Event-driven        Decoupling, async                        "Events for loose coupling"
Idempotency         Any write operation                      "Safe to retry. Always."
Circuit breaker     Unreliable dependencies                  "Fail fast, don't cascade"
Rate limiting       Protect from overload                    "429 > uncontrolled collapse"
Saga                Multi-service transactions               "Compensating actions"
Sync replication    Same-region HA                           "Slower writes, zero RPO"
Async replication   Cross-region DR                          "Faster writes, RPO > 0"
Service discovery   Finding services                         "DNS in K8s, Cloud Map cross-VPC"
Bulkhead            Failure isolation                        "Separate pools, separate blast"
Distributed tracing Debugging distributed systems            "One trace ID, edge to DB"
```

## Interview One-Liner

> "I design distributed systems around: eventual consistency where acceptable, horizontal scaling for compute, cache-aside with TTL, circuit breakers to prevent cascade, idempotent operations for safe retries, event-driven for decoupling, and sagas for distributed transactions. Every decision is a trade-off - I pick based on business requirement, not technical preference."
