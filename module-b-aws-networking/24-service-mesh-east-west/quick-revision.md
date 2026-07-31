# Service Mesh - Quick Revision

## One-Liner
Service mesh handles service-to-service: discovery (Cloud Map), routing/resiliency (App Mesh), cross-VPC connectivity (TGW/PrivateLink/Lattice).

## Cross-VPC Options
| Need | Use |
|------|-----|
| Full VPC connectivity | TGW |
| One service exposed | PrivateLink |
| Same-trust high-traffic | VPC Sharing |
| L7 routing + IAM auth | VPC Lattice |
| Canary, mTLS, retries | App Mesh |
| DNS discovery | Cloud Map |

## Talking Points
1. "TGW for full connectivity, PrivateLink for surgical, Lattice for modern L7"
2. "App Mesh = Envoy sidecars: canary routing, mTLS, retries without code change"
3. "Cloud Map for DNS-based discovery, integrates with ECS auto-registration"
