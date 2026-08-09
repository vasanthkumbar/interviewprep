# ImagePullBackOff and VPC Endpoints - Full Detail

---

## ImagePullBackOff

```
ImagePullBackOff = Kubernetes tried to pull container image and FAILED.
Retrying with increasing delays.
```

---

## All Causes (Most Common First)

```
1. WRONG IMAGE NAME/TAG
├── Typo: "ngnix" instead of "nginx"
├── Tag doesn't exist: "myapp:v1.5" but only v1.4 pushed
├── Wrong registry URL: wrong account ID or region
├── FIX: check image name matches ECR exactly
└── MOST COMMON. Check first.

2. NO NETWORK PATH TO REGISTRY
├── Private subnet, no NAT, missing VPC endpoints
├── Needs: ecr.api + ecr.dkr + s3 endpoints
├── Or: NAT gateway for internet path
├── FIX: add VPC endpoints or NAT
└── Check: can node resolve and reach ECR?

3. AUTHENTICATION FAILURE
├── ECR auth tokens expire every 12 hours
├── Node role needs: ecr:GetAuthorizationToken
├── For non-ECR (DockerHub, GitHub): needs imagePullSecret
├── FIX: ensure node role has AmazonEC2ContainerRegistryReadOnly
└── Check: "unauthorized" or "403" in events

4. CROSS-ACCOUNT ECR
├── Image in shared-services account (123456)
├── Pod in workload account (789012)
├── ECR repo policy must ALLOW other account to pull
├── FIX: ECR repository policy granting pull permissions
└── Check: "denied" or "not authorized" in events

5. IMAGE DOESN'T EXIST
├── ECR lifecycle policy deleted old images
├── Or: CI/CD failed, image never pushed
├── FIX: check ECR for tag existence
│   aws ecr describe-images --repository-name myapp --image-ids imageTag=v1.2
└── If missing: re-run pipeline

6. DOCKER HUB RATE LIMIT
├── 100 pulls per 6 hours (anonymous)
├── Multiple nodes restarting = hit quickly
├── FIX: copy public images to YOUR ECR (pull once, store locally)
│   OR: imagePullSecret with DockerHub credentials
└── Check: "toomanyrequests" in events

7. IMAGE TOO LARGE + TIMEOUT
├── Image 5GB+ (large ML model, bloated)
├── FIX: reduce image size (multi-stage build, alpine base)
│   OR: image caching / pre-pull on node AMI
└── Check: partial download then timeout

8. SECURITY GROUP BLOCKING
├── Node SG: no outbound 443
├── Endpoint SG: no inbound 443 from node SG
├── FIX: allow HTTPS (443) outbound on node, inbound on endpoint SG
└── Check: timeout, connection refused

9. WRONG ARCHITECTURE (ARM vs x86)
├── Image built for amd64, node is Graviton (arm64)
├── Shows as CrashLoop ("exec format error"), not ImagePullBackOff
├── FIX: build multi-arch image or match node architecture
└── Check: docker manifest inspect

10. DISK FULL ON NODE
├── No space to store pulled image
├── FIX: increase disk, enable image garbage collection
└── Check: kubectl describe node → disk pressure
```

---

## Quick Debug

```bash
# What's the error?
kubectl describe pod <pod-name>
# Events section: "Failed to pull image" with reason

# Can node reach ECR?
# On node (via SSM):
aws ecr get-login-password | docker login --username AWS --password-stdin <ecr-url>

# Does image exist?
aws ecr describe-images --repository-name myapp --image-ids imageTag=v1.2

# Node permissions?
# Node role needs: ecr:GetDownloadUrlForLayer, ecr:BatchGetImage, ecr:GetAuthorizationToken
```

---

---

## VPC Endpoints - Why ECR Needs S3

---

## The Problem

```
Private subnets + no NAT = pods can't reach AWS services over internet.
VPC endpoints = private path to AWS services WITHOUT internet.

ECR IMAGE PULL NEEDS THREE ENDPOINTS:
├── ecr.api → authenticate and get image manifest
├── ecr.dkr → Docker registry protocol (image metadata)
└── s3 → where actual image LAYERS are stored (ECR uses S3 for storage)

Miss ANY one = image pull fails.
```

---

## What Is a VPC Endpoint

```
WITHOUT endpoint:
  Pod → NAT → Internet → AWS Service → back
  ├── Costs money (NAT: $32/mo + $0.045/GB)
  ├── Traffic goes to internet
  └── If NAT down: nothing works

WITH endpoint:
  Pod → VPC Endpoint → AWS Service (directly, AWS backbone)
  ├── Cheaper (gateway = free, interface = ~$7/mo)
  ├── Traffic stays private
  └── Faster, more reliable
```

---

## Two Types

```
GATEWAY ENDPOINT (free):
├── Only for: S3 and DynamoDB
├── Route table entry (catches traffic by IP prefix)
├── FREE. Always use for S3/DynamoDB.
└── No DNS change needed.

INTERFACE ENDPOINT (costs ~$7/mo each):
├── For: everything else (ECR, CloudWatch, STS, SSM, etc.)
├── Creates ENI in your subnet with private IP
├── DNS resolves service URL to private IP (via private_dns_enabled)
└── Pod calls same URL, DNS resolves to private IP instead of public.
```

---

## How DNS Knows (Private DNS)

```
BEFORE endpoint:
  Pod asks DNS: "ecr.eu-west-1.amazonaws.com?"
  → VPC resolver: no private zone → forwards to public DNS
  → Returns: 52.95.x.x (public IP)
  → No route to internet → TIMEOUT

AFTER endpoint (private_dns_enabled = true):
  AWS automatically creates hidden private hosted zone in your VPC.
  Overrides public DNS ONLY INSIDE this VPC.

  Pod asks DNS: "ecr.eu-west-1.amazonaws.com?"
  → VPC resolver: private zone EXISTS → returns 10.1.5.100 (endpoint ENI)
  → Pod connects to 10.1.5.100 (local VPC route)
  → WORKS ✅

SAME URL. Pod doesn't know the difference.
DNS transparently switches to private IP.
Zero config on pod/node side.
```

---

## How ECR Image Pull Actually Works

```
Step 1: AUTHENTICATE
├── Node calls ecr.api endpoint
├── "Give me auth token"
└── Needs: ecr.api VPC endpoint

Step 2: GET MANIFEST
├── Node calls ecr.dkr endpoint
├── "Image myapp:v1 - what layers?"
├── Returns: list of layer SHA hashes + S3 locations
└── Needs: ecr.dkr VPC endpoint

Step 3: DOWNLOAD LAYERS
├── Node calls S3 (where ECR stores actual image files)
├── Downloads binary layer data (the big download)
└── Needs: S3 gateway endpoint ← COMMONLY MISSED

Without S3 endpoint:
├── Steps 1-2 work (know WHAT to download)
├── Step 3 fails (CAN'T download it - no route to S3)
└── Result: ImagePullBackOff (timeout)
```

---

## S3 Gateway vs Interface Endpoints (Different Mechanisms)

```
INTERFACE (ecr.api, ecr.dkr, logs, sts):
├── DNS trick: resolves to private IP
├── private_dns_enabled = true
├── ENI in your subnet
└── Cost: ~$7/month per endpoint per AZ

GATEWAY (s3, dynamodb):
├── Routing trick: route table catches traffic by IP prefix
├── S3 public IP ranges → redirected through gateway
├── No ENI, no DNS change
├── Just a route table entry
└── Cost: FREE
```

---

## All Endpoints You Need (Standard Baseline)

```
| Endpoint           | Type      | What For                                    | Cost    |
|--------------------|-----------|---------------------------------------------|---------|
| s3                 | Gateway   | Image layers, Terraform state, logs archive | FREE    |
| ecr.api            | Interface | ECR authentication                          | ~$7/mo  |
| ecr.dkr            | Interface | Docker registry protocol                    | ~$7/mo  |
| logs               | Interface | CloudWatch Logs (pod logs)                  | ~$7/mo  |
| sts                | Interface | IRSA (pod assumes IAM role)                 | ~$7/mo  |
| ssm                | Interface | Systems Manager (Session Manager)           | ~$7/mo  |
| ssmmessages        | Interface | SSM session data (ECS Exec)                 | ~$7/mo  |
| secretsmanager     | Interface | Pods fetching secrets                       | ~$7/mo  |
| ec2                | Interface | Node registration, ENI management           | ~$7/mo  |
| elasticloadbalancing| Interface | LB Controller creating ALBs                | ~$7/mo  |

ADD ALL TO ACCOUNT BASELINE TERRAFORM.
Every new VPC gets them automatically.
```

---

## Why Not Just Use NAT?

```
NAT GATEWAY:
├── $32/month per NAT × 3 AZs = $96/month
├── Plus $0.045/GB data processing
├── Monthly: $200-500 for ECR pulls + logs
├── Traffic goes to internet
└── Single point of failure per AZ

VPC ENDPOINTS:
├── S3 gateway: FREE
├── 5 interface endpoints × $7 = $35/month
├── No per-GB on gateway
├── Traffic stays private (AWS backbone)
├── Faster, more secure, cheaper
└── Enterprise standard for AWS service access

PATTERN:
├── VPC endpoints: for AWS services (ECR, S3, CloudWatch, STS)
├── NAT: only if you need third-party internet (pypi.org, github.com)
└── Some orgs: both (NAT for external, endpoints for AWS)
```

---

## Terraform (Baseline Module)

```hcl
# S3 Gateway (FREE)
resource "aws_vpc_endpoint" "s3" {
  vpc_id            = aws_vpc.main.id
  service_name      = "com.amazonaws.eu-west-1.s3"
  vpc_endpoint_type = "Gateway"
  route_table_ids   = [aws_route_table.private.id]
}

# ECR API (interface)
resource "aws_vpc_endpoint" "ecr_api" {
  vpc_id              = aws_vpc.main.id
  service_name        = "com.amazonaws.eu-west-1.ecr.api"
  vpc_endpoint_type   = "Interface"
  subnet_ids          = aws_subnet.private[*].id
  security_group_ids  = [aws_security_group.endpoints.id]
  private_dns_enabled = true
}

# ECR DKR (interface)
resource "aws_vpc_endpoint" "ecr_dkr" {
  vpc_id              = aws_vpc.main.id
  service_name        = "com.amazonaws.eu-west-1.ecr.dkr"
  vpc_endpoint_type   = "Interface"
  subnet_ids          = aws_subnet.private[*].id
  security_group_ids  = [aws_security_group.endpoints.id]
  private_dns_enabled = true
}

# CloudWatch Logs
resource "aws_vpc_endpoint" "logs" {
  vpc_id              = aws_vpc.main.id
  service_name        = "com.amazonaws.eu-west-1.logs"
  vpc_endpoint_type   = "Interface"
  subnet_ids          = aws_subnet.private[*].id
  security_group_ids  = [aws_security_group.endpoints.id]
  private_dns_enabled = true
}

# STS (for IRSA)
resource "aws_vpc_endpoint" "sts" {
  vpc_id              = aws_vpc.main.id
  service_name        = "com.amazonaws.eu-west-1.sts"
  vpc_endpoint_type   = "Interface"
  subnet_ids          = aws_subnet.private[*].id
  security_group_ids  = [aws_security_group.endpoints.id]
  private_dns_enabled = true
}

# Endpoint security group: allow HTTPS from VPC CIDR
resource "aws_security_group" "endpoints" {
  vpc_id = aws_vpc.main.id
  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = [aws_vpc.main.cidr_block]  # allow from entire VPC
  }
}
```

---

## Interview Line

> "Private subnets, no NAT by design. VPC endpoints for all AWS service access. ECR specifically needs three: ecr.api for auth, ecr.dkr for manifest, and S3 gateway for actual layer downloads - ECR stores images in S3 under the hood. Miss the S3 endpoint and pulls timeout silently. Interface endpoints use private DNS - AWS creates a hidden hosted zone that overrides public DNS inside your VPC. Pod calls same URL, DNS resolves to endpoint's private IP. All baked into our VPC baseline Terraform - every new account gets the full set automatically."
