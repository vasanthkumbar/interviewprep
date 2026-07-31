# Kubernetes Architecture

## Control Plane

```
API Server: front door, handles all requests (kubectl, controllers, kubelet)
etcd: distributed key-value store (cluster state, config, secrets)
Scheduler: assigns pods to nodes (considers resources, affinity, taints)
Controller Manager: reconciliation loops (desired state → actual state)
```

## Worker Nodes

```
kubelet: agent on each node, ensures containers running as specified
kube-proxy: network rules for service routing (iptables/IPVS)
Container runtime: runs containers (containerd)
```

## EKS Specifics

```
AWS manages: control plane (API server, etcd) - multi-AZ, auto-patched
You manage: worker nodes (managed node groups recommended)
Networking: VPC CNI (pods get real VPC IPs)
Auth: IAM → Kubernetes RBAC mapping (aws-auth ConfigMap or Access Entries)
Storage: EBS CSI driver (persistent volumes)
```

## Key Decisions for Architect

| Decision | Options | Guidance |
|----------|---------|----------|
| EKS vs self-managed K8s | EKS (managed), kops, kubeadm | Always EKS on AWS (managed control plane) |
| Node type | Managed node groups, self-managed, Fargate | Managed node groups default. Fargate for batch. |
| Cluster per team vs shared | Multi-cluster, single multi-tenant | Multi-cluster for strong isolation. Shared for cost. |
| How many clusters? | One big, many small | Per-environment minimum (dev, staging, prod). Per-team if compliance requires. |
