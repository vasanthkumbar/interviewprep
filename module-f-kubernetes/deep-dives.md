# Kubernetes Deep Dives - Concepts Explained

---

## Ingress (External Traffic → Cluster)

**Problem:** Pods have internal IPs. How does internet traffic reach them?

**Solution:** Ingress = ONE shared load balancer routing external traffic to multiple services based on URL path or hostname.

```
Without Ingress: 20 services = 20 ALBs = $320/month (expensive, unmanageable)
With Ingress:    20 services = 1 ALB with path routing = $16/month

Internet → ALB (created by Ingress) → /rates → rates-service → pods
                                     → /bookings → booking-service → pods
                                     → /admin → admin-service → pods
```

**Ingress Controller:** A regular pod (not control plane) that watches Ingress YAML and creates real ALBs in AWS. On EKS: AWS Load Balancer Controller. You install it via Helm. It has IAM role to call AWS APIs.

```
You write Ingress YAML → Controller sees it → calls AWS API → ALB created
Delete Ingress → Controller deletes ALB
Pods change → Controller updates target group (auto)
```

---

## Service Types (Internal Traffic)

| Type | Who Reaches It | Use |
|------|---------------|-----|
| ClusterIP | Other pods only (internal) | 90% of services. Pod-to-pod. |
| NodePort | Anyone with node IP + port | Almost never in prod. |
| LoadBalancer | External (creates dedicated AWS LB) | Single service exposed. Non-HTTP. |
| Headless | Pods needing direct pod IPs | Databases, Kafka (stateful). |
| ExternalName | Pods calling external DNS | Abstract RDS/external endpoints. |

```
Production pattern:
├── Ingress + ClusterIP: external HTTP access (shared ALB)
├── ClusterIP: internal pod-to-pod (99% of services)
├── ExternalName: abstract external dependencies (RDS)
└── LoadBalancer: rarely (only non-HTTP or special)
```

---

## Full Request Flow (Internet → App → Response)

```
1. DNS: api.company.com → ALB IP (Route53)
2. TLS: browser ↔ ALB handshake (ACM cert)
3. ALB: path /rates → target group → picks healthy pod IP
4. Network: ALB → pod IP directly (VPC CNI, same VPC)
5. Istio sidecar: receives first, passes to app container
6. App: processes request (reads ConfigMap, calls DB, calls other services)
7. Response: app → sidecar → ALB → internet → browser
```

---

## ECS vs EKS

```
ECS: AWS-native, simpler, AWS-only. Tasks, Services, Task Definitions.
EKS: Kubernetes, complex, portable, massive ecosystem. Pods, Deployments, Helm, Istio.

Use ECS: small team, few services, don't know K8s, AWS-only forever.
Use EKS: large team, many services, need K8s ecosystem, possible multi-cloud.
```

---

## ArgoCD

```
GitOps tool. Watches Git repo → auto-deploys to K8s when changes detected.
Alternative to Jenkins CD. Merge = deploy (no manual trigger needed).

Jenkins: merge → human clicks "deploy" → deploys
ArgoCD: merge → ArgoCD auto-deploys → also reverts manual cluster changes

Enterprise often uses Jenkins (manual control, change tickets).
Cloud-native teams prefer ArgoCD (speed, auto-sync).
```

---

## CNI (Container Network Interface)

```
Plugin that gives pods their IP addresses.

On EKS: AWS VPC CNI
├── Each pod gets a REAL VPC IP (not virtual)
├── Directly routable from anywhere in VPC
├── Limited by: ENI slots on EC2 instance (m5.large = max 29 pods)
└── Why instance type matters for pod count
```

---

## HPA (Horizontal Pod Autoscaler)

```
Scales PODS based on metrics (CPU, memory, custom).

├── CPU > 40% → add pods (up to max)
├── CPU < 40% → remove pods (down to min)
├── Checks every 15 seconds
├── NOT enabled by default (you define per Deployment)
└── Works with Karpenter: HPA adds pods → Karpenter adds nodes if needed
```

---

## Karpenter (Node Autoscaler)

```
Scales NODES (EC2 instances) based on pending pods.

├── Pod can't be scheduled (no room) → Karpenter launches new EC2
├── Node empty (no pods) → Karpenter terminates EC2 (save money)
├── Picks cheapest instance type that fits the pending pod requirements
├── New node ready: ~60-90 seconds (EKS-optimized AMI, pre-built)
└── Together with HPA: traffic spike → HPA adds pods → pending → Karpenter adds nodes
```

---

## Threads in Application (Inside Pods)

```
K8s manages: pods (scale, heal, schedule)
App manages: threads (concurrency inside one pod)

Thread = one concurrent task within the app.
50 threads = handle 50 requests simultaneously in ONE pod.

Config examples:
├── tomcatThreadMax: 300 (web server: 300 concurrent HTTP requests)
├── maximum-pool-size: 50 (database: 50 concurrent DB connections)
├── minThreadCount: 7 (MQ listener: 7 threads reading from queue)

More threads = need more CPU. Pod resource must match:
├── 50 threads = probably needs 2-3 CPU
├── 300 threads = probably needs 4-8 CPU
└── Under-sized CPU + many threads = threads fight for CPU = slow

Scale threads (vertical): one pod handles more (increase CPU + threads)
Scale pods (horizontal): more pods each handling some (HPA adds replicas)
Enterprise: BOTH. Right-size threads per pod, then scale pods horizontally.
```

---

## Pod Resources (How to Decide CPU/Memory)

```
Based on OBSERVATION, not guessing:

1. Start generous in dev (2 CPU, 4GB)
2. Run load tests
3. Observe: CPU peaks at 2.5, memory at 5GB
4. Set: cpu=3, memory=6GB (peak + 20% headroom)

requests = guaranteed (scheduler uses this to place pod)
limits = cap (pod can't exceed this)
requests = limits in production (predictable, no overcommit)

WHO decides:
├── App team: "my app needs 3 CPU, 6GB" (they know their app)
├── Platform team: "nodes are m5.4xlarge" (they size the infrastructure)
├── K8s scheduler: "pod needs 3 CPU, which node has room?" (automatic)
```

---

## Where Node Type Is Defined

```
NOT in app config. Defined at EKS cluster level (infrastructure/Terraform):

Option 1: Managed Node Group (Terraform)
├── instance_types = ["m5.4xlarge"]
├── min_size = 20, max_size = 100
└── Platform team decides instance type

Option 2: Karpenter (auto-selects)
├── You say: "pods need 3 CPU, 6GB"
├── Karpenter picks: cheapest instance that fits
└── More efficient (no guessing instance types)
```

---

## Microservices Mapped to Kubernetes

```
One microservice = one Deployment in K8s

Microservice (business)     → Deployment (K8s manages it)
Instance of app             → Pod (one running copy)
How many copies             → Replicas (2 for admin, 110 for calculator)
How others find it          → Service (DNS + load balancing)
Settings                    → ConfigMap (DB URLs, flags)
Passwords                   → Secret (from External Secrets → AWS SM)
Team/environment            → Namespace (prod-rates, qa-capacity)
Resources                   → requests/limits (CPU, memory per pod)
Health                      → Probes (liveness + readiness)
Traffic routing             → Istio VirtualService (canary, mTLS)
Deploy new version          → Rolling Update (zero downtime)
Package it all              → Helm Chart (template + values)
Scale automatically         → HPA (based on CPU/memory)
```

---

## EKS Nodes (EC2 Instances)

```
Nodes = EC2 instances running pods.
EKS-optimized AMI: pre-installed with kubelet, containerd, VPC CNI.
Boot → auto-joins cluster → ready in ~60 seconds.
Not blank EC2. Everything pre-built in the image.

Pod per node: limited by CPU/memory AND ENI IP slots.
├── m5.large (2 CPU, 8GB): max 29 pods (ENI limit)
├── m5.4xlarge (16 CPU, 64GB): max 234 pods (ENI)
├── But practically: 16 CPU ÷ 3 CPU per pod = 5 pods (CPU is bottleneck)
└── Whichever runs out first (CPU, memory, or IPs) = the limit
```
