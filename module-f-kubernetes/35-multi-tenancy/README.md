# Multi-Tenancy & Namespace Isolation

## Isolation Levels

```
Soft multi-tenancy (namespaces):
├── Teams share one cluster
├── Namespaces separate workloads logically
├── RBAC restricts what each team can do
├── Resource quotas prevent one team consuming all resources
├── Network policies restrict cross-namespace traffic
└── Good for: teams within same organization

Hard multi-tenancy (separate clusters):
├── Each tenant gets own cluster
├── Complete isolation (separate control plane, nodes, networking)
├── Higher cost but strongest boundary
└── Good for: different customers, different compliance zones
```

## Namespace Controls

```
RBAC: who can do what in which namespace
├── Role: permissions within a namespace
├── ClusterRole: permissions cluster-wide
├── RoleBinding: assigns role to user/group in namespace
└── Practice: teams get admin in their namespace, nothing in others

Resource Quotas: limit resource consumption
├── CPU/memory limits per namespace
├── Max pods, services, PVCs per namespace
└── Prevents: one team consuming all cluster capacity

Limit Ranges: default resource requests/limits for pods
├── If dev forgets to set memory limit: default applied
└── Prevents: pods without limits consuming unbounded resources

Network Policies: pod-to-pod traffic control
├── Default deny all ingress within namespace
├── Explicitly allow only required flows
└── Prevents: cross-namespace access unless explicitly granted
```

## Key Interview Points

1. "Namespaces for soft isolation within same org. Separate clusters for hard isolation (compliance)."
2. "RBAC + Resource Quotas + Network Policies = namespace-level multi-tenancy."
3. "Default deny Network Policy + explicit allows = Zero Trust within cluster."
4. "For PCI: separate cluster (not just namespace). Auditors won't accept shared control plane."
