# EKS & Fargate

## EKS Overview

```
EKS = Managed Kubernetes control plane on AWS.
├── AWS manages: control plane (API server, etcd, scheduler)
├── You manage: worker nodes (EC2 or Fargate)
├── Networking: VPC-native (pods get real VPC IPs via VPC CNI)
└── IAM integration: IRSA (IAM Roles for Service Accounts)
```

## Worker Node Options

| Option | You Manage | Use When |
|--------|-----------|----------|
| Managed Node Groups | AMI updates, scaling groups | Most workloads (simplest) |
| Self-managed | Everything (AMI, ASG, bootstrap) | Custom AMIs, GPU, special needs |
| Fargate | Nothing (serverless pods) | Batch, intermittent, no node mgmt |

## IRSA (IAM Roles for Service Accounts)

```
Problem: how does a pod get AWS permissions?
Old way: node role (all pods on node share same permissions) ← too broad
New way: IRSA (each pod gets its own IAM role via service account) ← least privilege

Pod → ServiceAccount → IAM Role (trust: OIDC provider) → scoped permissions
```

## Networking

```
VPC CNI: every pod gets a real VPC IP address
├── Pods directly routable from outside the cluster
├── Security groups can reference pod IPs
├── No overlay network (simple, performant)
└── Limitation: IP exhaustion in small subnets (plan subnet size carefully)
```

## Key Interview Points

1. "EKS for Kubernetes workloads. Fargate when teams don't want to manage nodes."
2. "IRSA for pod-level IAM: least privilege per service, not per node."
3. "VPC CNI gives pods real IPs: directly addressable, no overlay. But plan subnet sizing."
4. "For Platform Architect: decide EKS vs ECS based on team's Kubernetes expertise."
