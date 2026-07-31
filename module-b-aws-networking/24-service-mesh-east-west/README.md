# Topic 24: Service Mesh & East-West Traffic

## Table of Contents
- [What It Is](#what-it-is)
- [Service Discovery (Cloud Map)](#service-discovery-cloud-map)
- [AWS App Mesh](#aws-app-mesh)
- [Cross-VPC Service Communication](#cross-vpc-service-communication-patterns)
- [When to Use What](#when-to-use-what)
- [Interview Talking Points](#interview-ready-talking-points)

---

## What It Is

Service mesh = infrastructure layer that manages service-to-service communication. Handles: discovery (finding services), routing (sending traffic), observability (tracing), resiliency (retries, circuit breaking).

```
Without mesh: each service must implement its own retry logic, load balancing,
              circuit breaking, TLS, tracing. Inconsistent, error-prone.

With mesh:    infrastructure handles all of this. Services just call each other.
              Consistent policy across all services.
```

---

## Service Discovery (Cloud Map)

Before services can talk, they need to FIND each other.

```
Problem: Service-B's IP changes (scaling, redeployment, failover)
         Service-A hardcodes IP → breaks when B moves

Solution: Cloud Map (AWS service discovery)
├── Service registers: "I'm payment-service at 10.1.0.5"
├── When IP changes: auto-updates registration
├── Caller resolves: "payment-service.prod.local" → current IP
└── Integrated with ECS (auto-registration on task launch/stop)
```

```
Types:
├── DNS-based (Route53 private hosted zone):
│   └── service.namespace.local → A record → private IP
│   └── Simple, works with any client (no SDK needed)
│
└── API-based (HTTP):
    └── Client calls Cloud Map API → gets healthy instances
    └── More control but requires SDK/sidecar
```

---

## AWS App Mesh

Managed service mesh using Envoy proxy sidecars:

```
Architecture:
┌──────────────────────────────────────────────┐
│  Each service pod/task has:                    │
│  ├── Application container (your code)        │
│  └── Envoy sidecar proxy (injected by mesh)  │
│       ├── Intercepts all inbound/outbound     │
│       ├── Applies routing rules               │
│       ├── Handles TLS (mTLS between services) │
│       ├── Collects traces (X-Ray)             │
│       └── Enforces retry/timeout/circuit break│
└──────────────────────────────────────────────┘
```

```
What App Mesh provides:
├── Traffic routing (canary: 90% v1, 10% v2)
├── Retries and timeouts (automatic, configurable)
├── Circuit breaking (stop calling failed service)
├── mTLS (service-to-service encryption + identity)
├── Observability (metrics, traces via Envoy)
└── Health checking (mesh-level, not just LB-level)
```

---

## Cross-VPC Service Communication Patterns

### Pattern 1: TGW (Full Connectivity)

```
VPC-A (service-orders) ←→ TGW ←→ VPC-B (service-payments)

Pros: simple, any port, bidirectional
Cons: full network access (must restrict with SGs), TGW cost
Use: services in same trust boundary needing full connectivity
```

### Pattern 2: PrivateLink (Per-Service)

```
VPC-A calls → Interface Endpoint → PrivateLink → NLB → VPC-B (service-payments)

Pros: surgical (one service only), works with CIDR overlap
Cons: one direction, NLB needed per service, setup per consumer
Use: exposing one service to many consumers, different trust boundaries
```

### Pattern 3: VPC Sharing (Same VPC)

```
Service-A and Service-B both in shared VPC (different subnets)

Pros: no TGW hop, no data transfer cost, lowest latency
Cons: shared network (less isolation), one team owns VPC
Use: tightly coupled microservices, same team, high-traffic
```

### Pattern 4: VPC Lattice (Newest - AWS Service Mesh)

```
VPC Lattice: application-layer networking across VPCs without TGW.
├── Define services and target groups
├── Create service network (shared across accounts)
├── VPCs associate with service network
├── Traffic routes at L7 (HTTP/HTTPS aware)
├── Built-in auth (IAM policy per service)
└── No TGW, no peering, no PrivateLink plumbing needed

Use: modern alternative to TGW for service-to-service when you want
     L7 controls and don't need full IP connectivity.
```

---

## When to Use What

| Requirement | Solution |
|-------------|----------|
| Full VPC connectivity (any service, any port) | TGW |
| One specific service exposed to many | PrivateLink |
| Same-team microservices, high traffic | VPC Sharing |
| L7 routing + auth across VPCs (modern) | VPC Lattice |
| Traffic management (canary, retries, mTLS) | App Mesh / Istio |
| Simple DNS-based discovery | Cloud Map |

---

## Interview-Ready Talking Points

1. "For cross-VPC service communication: TGW for full connectivity, PrivateLink for surgical per-service access, VPC sharing for same-trust high-traffic."

2. "App Mesh adds: traffic routing (canary), mTLS, retries, circuit breaking, observability. The sidecar pattern means app code doesn't change."

3. "Cloud Map for service discovery: services register their IPs, callers resolve via DNS or API. Integrates with ECS for auto-registration."

4. "VPC Lattice is the modern alternative: L7 aware, cross-VPC without TGW, IAM-based auth per service. Simpler than TGW + SGs for service-to-service."

---

## References

- [Cloud Map](https://docs.aws.amazon.com/cloud-map/latest/dg/what-is-cloud-map.html)
- [App Mesh](https://docs.aws.amazon.com/app-mesh/latest/userguide/what-is-app-mesh.html)
- [VPC Lattice](https://docs.aws.amazon.com/vpc-lattice/latest/ug/what-is-vpc-lattice.html)
- [ECS Service Discovery](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-discovery.html)
