# Networking in Kubernetes

## Pod Networking

```
Every pod gets its own IP (no port conflicts between pods).
On EKS: VPC CNI gives pods REAL VPC IPs (not overlay).
├── Pod IPs are routable from outside cluster
├── Security groups can reference pod IPs
├── Subnet sizing matters: /24 = only 251 pod IPs per subnet
└── Use prefix delegation for higher pod density
```

## Services (Internal Load Balancing)

```
ClusterIP: internal only (reachable within cluster)
NodePort: exposes on node IP + port (rarely used directly)
LoadBalancer: creates AWS ALB/NLB (external access)
```

## Ingress

```
Ingress resource → Ingress Controller (AWS LB Controller) → creates ALB
├── Path-based routing: /api → service-a, /web → service-b
├── Host-based routing: api.company.com → service-a
├── TLS termination at ALB
└── WAF integration via annotations
```

## Network Policies

```
By default: all pods can talk to all other pods (flat network)
Network Policy: restrict pod-to-pod traffic

Example: "Only pods with label 'app=frontend' can reach pods with label 'app=api' on port 8080"

Requires CNI that supports policies (VPC CNI supports since 2023, or use Calico).
```

## Key Interview Points

1. "VPC CNI: pods get real VPC IPs. No overlay. Direct routing. Plan subnet sizing."
2. "Network Policies for pod-level microsegmentation. Default = flat (everything talks to everything)."
3. "AWS LB Controller creates ALB/NLB from Kubernetes Ingress/Service resources."
4. "Pod density limited by IPs available in subnet. Use prefix delegation for large clusters."
