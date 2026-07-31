# Service Mesh & East-West - Scenarios

## Scenario 1: Canary Deployment Without Changing Load Balancer

> "Deploy v2 of payment service to 5% of traffic without touching the ALB configuration."

**Answer:** Service mesh traffic splitting. With App Mesh (Envoy): configure virtual router with weighted targets: v1=95%, v2=5%. Traffic split happens at sidecar level (not LB). Gradually increase v2 weight as confidence grows. Rollback: set v2=0%. No ALB change, no DNS change, no infra change. Pure mesh configuration. Alternative without mesh: ALB weighted target groups (but requires LB config change each time).

## Scenario 2: Service-to-Service mTLS Requirement

> "Security mandates all internal service communication must be mutually authenticated and encrypted (mTLS). 20 services, can't modify each app's code."

**Answer:** Service mesh with automatic mTLS. App Mesh / Istio: sidecar proxy handles TLS automatically. (1) Install mesh (App Mesh controller or Istio control plane). (2) Inject Envoy sidecars into all services (automatic via admission controller in K8s or task definition in ECS). (3) Configure: mTLS mode = STRICT. (4) Result: all traffic between services encrypted + mutually authenticated. Apps unchanged (sidecars handle crypto). Evidence for auditor: mesh shows all connections are mTLS (dashboard), cert rotation every 24 hours automatic.

## Scenario 3: Cross-VPC Service Communication Without TGW

> "10 accounts need to call a shared auth service. Don't want TGW attachment cost for accounts that only need this one service."

**Answer:** PrivateLink (not TGW). Auth service behind NLB → Endpoint Service. Each consumer account creates Interface Endpoint → gets private IP. Cost: $7/month per endpoint vs $36.50/month per TGW attachment. Consumer can ONLY reach auth service (not full VPC). Perfect for single-service access without full network connectivity. If consumer later needs more services: then add TGW attachment.

## Scenario 4: Service Discovery for ECS Microservices

> "15 ECS services need to find each other. IPs change on every deployment. How do they discover each other?"

**Answer:** Cloud Map (AWS service discovery). Each ECS service registers with Cloud Map namespace (e.g., prod.local). Service-A calls: payment.prod.local → Cloud Map DNS returns current task IPs. ECS auto-registers on task launch, deregisters on stop. No manual IP management. Alternative: ECS Service Connect (built-in mesh, creates local proxy per service, no Envoy management needed). For new builds: Service Connect > Cloud Map > manual.

## Scenario 5: VPC Lattice vs App Mesh vs TGW for New Platform

> "Building new platform from scratch. 30 microservices, 10 accounts. What's the modern approach for service communication?"

**Answer:** VPC Lattice (newest, simplest for this use case). (1) Define each service as Lattice target group. (2) Create service network (shared across accounts). (3) Associate VPCs with service network. (4) Services call each other via Lattice DNS (auto-generated). (5) IAM auth per service (no SG management). Benefits over TGW: L7-aware, per-service auth, no TGW attachment cost, no route table management. Benefits over App Mesh: no sidecar management, no Envoy complexity. Use Lattice for greenfield. Keep TGW for on-prem + full network connectivity. They complement each other.
