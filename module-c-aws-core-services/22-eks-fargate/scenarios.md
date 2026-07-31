# EKS & Fargate - Scenarios

## Scenario 1: EKS vs ECS Decision for New Platform
> "Building new platform. Team knows Docker but not Kubernetes. 20 microservices. What do you recommend?"

**Answer:** If team doesn't know K8s: start with ECS (simpler, AWS-native, less operational overhead). EKS justified when: (1) team already knows K8s, (2) multi-cloud/portability needed, (3) need K8s ecosystem (Helm, operators, service mesh). For 20 services with Docker-only team: ECS Fargate. Less to learn, fully managed, integrated with AWS natively. Can migrate to EKS later if K8s expertise grows.

## Scenario 2: Pod Needs AWS Permissions - Node Role Too Broad
> "All pods on a node share the node's IAM role. One pod needs S3 access, another needs DynamoDB. How to separate?"

**Answer:** IRSA (IAM Roles for Service Accounts). Each pod gets its own role via ServiceAccount annotation. Setup: (1) Create IAM role with trust policy for EKS OIDC provider. (2) Create K8s ServiceAccount annotated with role ARN. (3) Assign ServiceAccount to pod. (4) Pod assumes that specific role (not the node role). Result: S3-pod gets S3-only role, DynamoDB-pod gets DDB-only role. Least privilege per pod.

## Scenario 3: EKS Running Out of Pod IPs
> "Cluster can't schedule new pods - 'insufficient IP addresses' error."

**Answer:** VPC CNI assigns real VPC IPs to each pod. /24 subnet = 251 IPs = ~250 pods max per subnet. With 3 subnets: ~750 pods. Hitting limit. Fix: (1) Enable prefix delegation (assigns /28 prefix per ENI slot = 16x more IPs per node). (2) Use larger subnets (/20 instead of /24). (3) Secondary CIDR on VPC (add more IP space). Long-term: plan subnet sizing for pod density at cluster creation. Rule of thumb: /19 or larger per AZ for EKS workloads.

## Scenario 4: Multi-Tenant EKS Cluster Security
> "3 teams sharing one EKS cluster. How to prevent Team-A from accessing Team-B's pods/secrets?"

**Answer:** Namespace isolation: (1) RBAC: Team-A gets admin only in namespace-a (RoleBinding scoped). (2) Network Policies: deny all ingress by default, allow only within same namespace. (3) Resource Quotas: prevent one team consuming all CPU/memory. (4) Pod Security: restrict privilege escalation (Pod Security Standards = restricted). (5) Secrets: team can only read secrets in their namespace. (6) Admission controller (OPA/Kyverno): enforce naming, labels, image source per namespace.

## Scenario 5: Fargate vs Managed Node Groups Decision
> "When should pods run on Fargate vs managed node groups?"

**Answer:** Fargate when: (1) Batch/periodic jobs (scale to zero between runs). (2) Team doesn't want to manage nodes. (3) Strong pod-level isolation needed (each pod on own microVM). (4) Simple scaling (pod-level, not node-level). Managed Nodes when: (1) Need DaemonSets (monitoring agents). (2) Need GPU. (3) Need instance store (NVMe scratch). (4) Cost-sensitive steady-state (nodes cheaper than Fargate for always-running). (5) Need more than 4 vCPU or 30GB RAM per pod. Default: Fargate for simplicity. Nodes when Fargate can't meet a specific requirement.
