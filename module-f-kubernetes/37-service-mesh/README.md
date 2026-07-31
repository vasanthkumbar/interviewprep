# Service Mesh (Istio / App Mesh)

## What It Solves

```
Without mesh (every service must implement):
├── Retry logic, timeouts, circuit breaking
├── mTLS (service-to-service encryption)
├── Tracing (distributed trace propagation)
├── Traffic splitting (canary deployments)
└── Rate limiting, access control

With mesh (infrastructure handles it):
├── Sidecar proxy (Envoy) injected alongside each pod
├── All traffic goes through the proxy
├── Proxy applies: retries, TLS, tracing, routing, auth
└── Application code doesn't change
```

## Key Capabilities

| Feature | What It Does |
|---------|-------------|
| mTLS | Encrypt + authenticate service-to-service automatically |
| Traffic splitting | 90% to v1, 10% to v2 (canary without LB changes) |
| Retries | Auto-retry failed requests (configurable) |
| Circuit breaking | Stop calling failed service (prevent cascade) |
| Observability | Metrics, traces, access logs from every proxy |
| Rate limiting | Per-service request limits |
| Fault injection | Test resilience by injecting delays/errors |

## When to Use

```
Use mesh:
├── 20+ microservices communicating
├── Need mTLS between all services (zero trust)
├── Canary/traffic splitting without LB reconfiguration
├── Consistent observability across all services
└── Compliance requires service-to-service encryption proof

Don't use mesh (overkill):
├── < 10 services
├── Simple communication patterns
├── Team not ready for operational complexity
└── Latency-critical (sidecar adds ~1ms per hop)
```

## Key Interview Points

1. "Mesh = infrastructure-level service communication (mTLS, retries, routing). App code unchanged."
2. "Use for: 20+ microservices, zero-trust requirement, canary deployments."
3. "Adds operational complexity + ~1ms latency per hop. Not needed for simple architectures."
4. "Istio for K8s native. App Mesh for AWS-specific (integrates with ECS, Cloud Map)."
