# 08 — ECS vs EKS + Kubernetes Components + Containerization

> Containers on AWS: ECS vs EKS, what each needs in Terraform, Kubernetes components, and the
> goal of containerization.

---

## CONTAINERIZATION — THE GOAL

**Main goal: consistency/portability.** Package an app with everything it needs (code, runtime,
libraries, config) into one portable unit that runs **identically everywhere** — killing
"it works on my machine."

Also delivers:
- **Isolation** — apps don't clash (different lib versions coexist).
- **Efficiency** — containers share the host OS kernel (vs VMs bundling a full OS), so they're
  MBs not GBs, boot in seconds, and pack densely.
- **Scalability & speed** — spin up/tear down fast; deploy reliably.

```
VMs:  App + Libs + FULL Guest OS  (heavy, GBs, slow boot)
Cont: App + Libs (share host kernel)  (light, MBs, seconds)
```
VMs virtualize hardware; containers virtualize the OS.

---

## ECS vs EKS

- **ECS** = AWS's own orchestrator — simpler, AWS-integrated, lower ops.
- **EKS** = managed Kubernetes — industry-standard, portable, more powerful, more complex.

| | ECS | EKS |
|---|---|---|
| What | AWS-native orchestrator | Managed Kubernetes |
| Complexity | Simpler | Steeper learning curve |
| Portability | AWS-only | Portable (K8s runs anywhere) |
| Ecosystem | AWS services | Huge Kubernetes ecosystem |
| Ops overhead | Lower | Higher |

**Choose ECS:** all-in on AWS, want simplicity, no K8s skills.
**Choose EKS:** team knows K8s, wants portability/ecosystem (Helm, operators), complex needs.

Both run on **Fargate** (serverless) or **EC2** (you manage nodes).

---

## ECS COMPONENTS (Terraform, on Fargate)

Answer four questions: where it runs, what runs, how it's exposed, what it's allowed to do.

1. **Networking** — VPC, subnets (private for tasks, public for ALB), security groups
   (ALB SG + task SG). Private subnets need NAT or VPC endpoints.
2. **ECS cluster** — logical grouping (on Fargate, just a namespace).
3. **ECR repository** — stores the container image.
4. **Task definition** — the blueprint: image, CPU/memory (valid Fargate combos), port
   mappings, env vars, secrets, `awsvpc` network mode, log config.
5. **Two IAM roles:**
   - **Execution role** — ECS agent pulls image, fetches secrets, writes logs.
   - **Task role** — the app's own AWS permissions (S3, DynamoDB, etc.).
   - *Don't confuse them.*
6. **ECS service** — maintains desired task count, replaces unhealthy, rolling deploys, LB
   integration.
7. **ALB + target group + listener** — the entry point.
8. **CloudWatch log group** — container logs.
9. **(Optional) App Auto Scaling** — scale task count on CPU/memory/requests.

---

## EKS COMPONENTS (Terraform) — more than ECS

You provision the K8s control plane + workers + networking glue.

1. **Networking** — VPC; **multi-AZ** subnets that need **specific EKS tags**
   (`kubernetes.io/role/elb` etc.); security groups. NAT/VPC endpoints for private clusters.
2. **IAM roles:**
   - **Cluster role** — control plane manages AWS resources (`AmazonEKSClusterPolicy`).
   - **Node role** — workers (`AmazonEKSWorkerNodePolicy`, `AmazonEC2ContainerRegistryReadOnly`,
     `AmazonEKS_CNI_Policy`).
   - **OIDC provider** — enables **IRSA** (IAM Roles for Service Accounts) so pods get scoped
     permissions.
3. **EKS cluster** — the managed control plane (K8s version, subnets, cluster role).
4. **Compute** — managed node groups (EC2) and/or Fargate profiles and/or self-managed nodes.
5. **Core add-ons** — VPC CNI (pod networking), CoreDNS, kube-proxy; often EBS CSI driver and
   AWS Load Balancer Controller.
6. **Auth wiring** — aws-auth configmap / EKS access entries (map IAM identities → K8s RBAC).
7. **(Then) Kubernetes/Helm providers** — deploy workloads.

**Practical shortcut:** use the community `terraform-aws-eks` module rather than hand-wiring —
it bundles cluster, node groups, IAM, OIDC, and add-ons.

---

## KUBERNETES COMPONENTS

Two groups: control plane (brain) + worker nodes (muscle).

```
CONTROL PLANE:  API Server · etcd · Scheduler · Controller Manager
WORKER NODES:   kubelet · kube-proxy · Container Runtime
```

### Control plane (brain)
- **API Server** — the front door; everything talks to it; only it talks to etcd.
- **etcd** — key-value store holding all cluster state (the memory; back this up).
- **Scheduler** — decides which node a pod runs on.
- **Controller Manager** — runs controllers that reconcile actual state → desired state.
- *(Cloud Controller Manager — integrates with the cloud provider.)*

### Worker nodes (muscle)
- **kubelet** — agent on each node; runs and monitors pods.
- **kube-proxy** — node networking; routes traffic to pods (Services).
- **Container Runtime** — actually runs containers (containerd).

### The flow ("run 3 replicas")
```
kubectl → API Server → stores desired state in etcd
Controller Manager notices gap → creates pods
Scheduler assigns pods to nodes
kubelet tells Container Runtime to start containers
kube-proxy sets up networking
Controllers keep reconciling (pod dies → recreate)
```

### Key objects to know
| Object | What it is |
|---|---|
| **Pod** | Smallest unit — one+ containers together |
| **Deployment** | Manages replicas + rolling updates |
| **Service** | Stable network endpoint to reach pods |
| **Namespace** | Logical partition within a cluster |
| **ConfigMap / Secret** | Inject config / sensitive data |
| **Ingress** | External HTTP access to services |

---

## CRISP INTERVIEW LINES

**ECS vs EKS:**
> "ECS is AWS's own orchestrator — simpler, lower ops, great if you're all-in on AWS. EKS is
> managed Kubernetes — portable and powerful with a huge ecosystem, but more complex. No K8s
> skills and AWS-only → ECS; already on Kubernetes or want portability → EKS. Both run on
> Fargate or EC2."

**Kubernetes components:**
> "Control plane: API server is the front door, etcd stores all state, the scheduler places
> pods, the controller manager reconciles desired versus actual state. Worker nodes: kubelet
> runs pods, kube-proxy handles networking, the container runtime runs containers. It's
> declarative — you state the desired end state and controllers make it real."

---

## ONE-LINE TAKEAWAYS

- **Containerization** = package app + dependencies for identical-everywhere runs (consistency,
  isolation, efficiency via shared kernel).
- **ECS** = simple AWS-native; **EKS** = managed Kubernetes (portable, complex). Both on
  Fargate/EC2.
- **ECS Terraform:** networking → cluster → ECR → task definition → execution role + task role
  → service → ALB → logs (+auto scaling).
- **EKS Terraform:** multi-AZ tagged subnets → cluster role + node role (+OIDC/IRSA) → cluster →
  node groups/Fargate → add-ons (CNI/CoreDNS/kube-proxy) → auth wiring. Use `terraform-aws-eks`.
- **K8s:** control plane (API server, etcd, scheduler, controller manager) + nodes (kubelet,
  kube-proxy, runtime); declarative reconciliation.
