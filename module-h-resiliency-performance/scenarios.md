# Resiliency & Performance - Scenarios

## Scenario 1: Design for 99.99% Availability
> "Business requires 99.99% uptime (52 minutes/year max downtime). Design the architecture."

**Answer:** Multi-AZ minimum. No single points of failure. ALB (multi-AZ) → ECS/EC2 (multi-AZ, min 2 tasks) → RDS Multi-AZ (auto-failover). NAT per AZ. Auto-scaling for capacity. Health checks everywhere. Circuit breakers on downstream calls. Route53 failover to DR region (for the 0.01% scenario = region failure). Automated recovery: no manual steps for AZ failure. Game day testing quarterly.

## Scenario 2: Cascading Failure - One Slow Service Takes Down Everything
> "Payment service slowed (external dependency). All other services backed up. Full site down."

**Answer:** Missing circuit breakers. Payment service slow → callers wait → connection pools exhausted → callers become slow → their callers back up → cascade. Fix: (1) Circuit breaker on payment calls (Resilience4j/Envoy): if 50% failures in 30 sec → open circuit, return fallback. (2) Timeouts: aggressive (2 sec, not 30 sec). (3) Bulkhead: separate connection pool for payment (doesn't exhaust shared pool). (4) Fallback: queue payment for retry, show "payment processing" to user. (5) Rate limiting: shed load when approaching capacity.

## Scenario 3: Cache Stampede After ElastiCache Restart
> "Redis restarted for maintenance. All cache entries gone. Every request hits database. DB overwhelmed. Site down."

**Answer:** Cache stampede (thundering herd). All clients miss cache simultaneously → flood database. Prevention: (1) Cache warming: pre-populate cache before cutting over (background job loads hot keys). (2) Staggered TTLs: add random jitter to TTLs (not all keys expire at same time). (3) Lock-based refresh: on miss, only ONE request fetches from DB, others wait for cache fill. (4) Multi-tier: ElastiCache Global Datastore (replica survives restart). (5) DB protection: connection pooling + query queuing (RDS Proxy). (6) Graceful degradation: serve stale data for 30 sec while cache warms.

## Scenario 4: Load Test Reveals System Breaks at 3x Normal Traffic
> "Peak traffic is 2x normal during sales. Load test shows system breaks at 3x. Enough headroom?"

**Answer:** Not enough. Rule of thumb: 2x headroom minimum (system should handle 4x normal comfortably for 2x peak). 3x breakpoint with 2x peak = only 1.5x buffer. One unexpected viral event = down. Fix: (1) Identify bottleneck at 3x (database connections? memory? thread pool?). (2) Scale that component (RDS instance size, connection pool, add read replicas). (3) Re-test until breakpoint > 4x normal (2x peak with headroom). (4) Add auto-scaling that triggers BEFORE breakpoint (scale at 2.5x, not 3x). (5) Define graceful degradation: at 4x, shed non-critical features (disable recommendations, simplify pages).

## Scenario 5: Observability Gap - Incident Took 45 Min to Detect
> "Production issue. Users complained on social media. Team found out 45 minutes later. No alerts fired. Why?"

**Answer:** Missing or wrong alerts. Investigate: (1) Were metrics collected? (CloudWatch receiving data? If not: agent issue). (2) Were alarms set? (If not: no alarm = no alert). (3) Were alarms on the RIGHT metrics? (CPU alarm at 90% won't catch a latency issue). Fix: (1) Alert on USER-FACING metrics: error rate (5xx), latency (p99), availability (health check). NOT just infrastructure metrics (CPU, memory). (2) Synthetic monitoring: Lambda pings your API every minute, alerts on failure (catches before users notice). (3) Anomaly detection: ML-based (unusual patterns even if no threshold crossed). (4) Right signal: golden signals (latency, traffic, errors, saturation) not vanity metrics.
