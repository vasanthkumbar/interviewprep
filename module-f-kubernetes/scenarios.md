# Kubernetes - Scenarios

## Scenario 1: Design Multi-Tenant EKS for 5 Teams
> "5 application teams sharing one EKS cluster. Isolation, resource fairness, security."

**Answer:** Per-team namespace with: RBAC (admin in own namespace only), Resource Quotas (CPU/memory limits per namespace), Network Policies (default-deny, allow only within namespace), Pod Security Standards (restricted), separate ServiceAccounts with IRSA (own IAM role per team). Shared: ingress controller, monitoring (Prometheus), logging (Fluent Bit → CloudWatch). NOT shared: secrets (namespace-scoped), storage (team-specific PVCs).

## Scenario 2: GitOps Rollback After Bad Deployment
> "ArgoCD deployed broken config. Users impacted. How to rollback in under 2 minutes?"

**Answer:** `git revert HEAD` → push → ArgoCD auto-syncs → reverts cluster state. Under 60 seconds if auto-sync enabled. Alternative: ArgoCD UI → click "Rollback" to previous sync. ArgoCD keeps history of all synced states. Key: rollback is ALWAYS a git operation (new commit that reverts). Never: kubectl apply manually (breaks GitOps, causes drift).

## Scenario 3: Pod-to-Pod Traffic Encrypted (Zero-Trust)
> "Security requires all internal cluster traffic encrypted and authenticated."

**Answer:** Service mesh with mTLS (Istio or App Mesh). Sidecars handle TLS automatically - apps unchanged. Configure: PeerAuthentication policy with mode=STRICT (all traffic must be mTLS). Certificate rotation: automatic every 24 hours. Evidence for auditor: mesh dashboard showing 100% mTLS connections, cert rotation logs. No unencrypted pod-to-pod traffic possible with STRICT mode.

## Scenario 4: EKS Cluster Upgrade Strategy
> "Running EKS 1.28. Need to upgrade to 1.31. 50 workloads running. Minimize risk."

**Answer:** (1) Test: create new 1.31 cluster, deploy workloads, validate (blue/green cluster approach). (2) Or in-place: upgrade control plane (managed by AWS, no downtime) → then upgrade node groups (rolling: one node at a time, pods reschedule). (3) Check: deprecated APIs between versions (kubectl convert). (4) Sequence: control plane first, then add-ons, then node groups. (5) Timeline: control plane ~15 min, node groups ~30 min per group. (6) Rollback: can't downgrade control plane. If issues: route traffic to old cluster (if blue/green).

## Scenario 5: Cost-Optimize EKS - $50K/Month Cluster Bill
> "EKS cluster costs $50K/month. Mostly EC2 instances (managed node groups). Optimize."

**Answer:** (1) Right-size: are nodes underutilized? (kubectl top nodes → if < 50% CPU average, downsize). (2) Graviton: switch to Graviton nodes (20% cheaper). (3) Spot: fault-tolerant workloads on Spot node groups (70% savings). (4) Karpenter: node auto-provisioner (picks cheapest instance type, consolidates workloads, terminates empty nodes). (5) Fargate for batch: periodic jobs on Fargate (scale to zero, pay only when running). (6) Resource requests: ensure pods have correct requests (prevents over-provisioning nodes). Target: 40-50% reduction ($20-25K savings).
