# Terraform Constructs - Production Examples (2 Each)

---

## Locals

**Purpose:** Compute values once, reuse everywhere. Reduce repetition. Build naming conventions.

---

### Example 1: Standard Naming Convention + Tags

```hcl
locals {
  env         = terraform.workspace  # dev, staging, prod
  project     = "payments"
  name_prefix = "${local.project}-${local.env}"

  common_tags = {
    Project     = local.project
    Environment = local.env
    ManagedBy   = "terraform"
    CostCenter  = "CC-4521"
    Owner       = "platform-team"
  }
}

resource "aws_vpc" "main" {
  cidr_block = var.vpc_cidr
  tags       = merge(local.common_tags, { Name = "${local.name_prefix}-vpc" })
}

resource "aws_subnet" "private" {
  count      = length(var.private_subnet_cidrs)
  cidr_block = var.private_subnet_cidrs[count.index]
  vpc_id     = aws_vpc.main.id
  tags       = merge(local.common_tags, { Name = "${local.name_prefix}-private-${count.index + 1}" })
}
```

**Why:** Every resource gets consistent naming and mandatory tags. Change one local - all resources update. Audit-friendly.

---

### Example 2: Computed CIDR Blocks for Multi-AZ

```hcl
locals {
  azs = ["eu-west-1a", "eu-west-1b", "eu-west-1c"]

  private_subnets  = [for i, az in local.azs : cidrsubnet(var.vpc_cidr, 4, i)]
  public_subnets   = [for i, az in local.azs : cidrsubnet(var.vpc_cidr, 4, i + 4)]
  database_subnets = [for i, az in local.azs : cidrsubnet(var.vpc_cidr, 4, i + 8)]
}

resource "aws_subnet" "private" {
  count             = length(local.azs)
  vpc_id            = aws_vpc.main.id
  cidr_block        = local.private_subnets[count.index]
  availability_zone = local.azs[count.index]
}
```

**Why:** No manual CIDR math. Change VPC CIDR - all subnets recalculate. Scales to any region.

---

## Output

**Purpose:** Expose values for other modules, pipelines, or human reference after apply.

---

### Example 1: Outputs for CI/CD Pipeline Consumption

```hcl
output "eks_cluster_endpoint" {
  description = "EKS API server endpoint for kubectl"
  value       = aws_eks_cluster.main.endpoint
}

output "ecr_repository_url" {
  description = "ECR repo URL for docker push"
  value       = aws_ecr_repository.app.repository_url
}

output "alb_dns_name" {
  description = "ALB DNS for Route53 alias record"
  value       = aws_lb.main.dns_name
}

output "rds_endpoint" {
  description = "RDS connection string for app config"
  value       = aws_db_instance.main.endpoint
  sensitive   = true
}
```

**Usage in pipeline:**
```bash
EKS_ENDPOINT=$(terraform output -raw eks_cluster_endpoint)
ECR_URL=$(terraform output -raw ecr_repository_url)
docker push ${ECR_URL}:${BUILD_NUMBER}
```

---

### Example 2: Cross-Module Outputs (Network to App)

```hcl
# modules/network/outputs.tf
output "private_subnet_ids" {
  value = aws_subnet.private[*].id
}

output "vpc_id" {
  value = aws_vpc.main.id
}

# Root module consumes:
module "network" {
  source = "./modules/network"
}

module "application" {
  source     = "./modules/application"
  vpc_id     = module.network.vpc_id
  subnet_ids = module.network.private_subnet_ids
}
```

**Why:** Network team manages network module. App team consumes outputs. Clean separation.

---

## For Loop / for_each / count

---

### Example 1: for_each - Multiple S3 Buckets (Different Config Each)

```hcl
variable "buckets" {
  default = {
    logs = {
      versioning     = true
      lifecycle_days = 90
    }
    artifacts = {
      versioning     = true
      lifecycle_days = 30
    }
    backups = {
      versioning     = false
      lifecycle_days = 365
    }
  }
}

resource "aws_s3_bucket" "this" {
  for_each = var.buckets
  bucket   = "${local.name_prefix}-${each.key}"
  tags     = merge(local.common_tags, { Name = each.key })
}

resource "aws_s3_bucket_versioning" "this" {
  for_each = { for k, v in var.buckets : k => v if v.versioning }
  bucket   = aws_s3_bucket.this[each.key].id
  versioning_configuration {
    status = "Enabled"
  }
}
```

**Why for_each over count:** Remove "artifacts" bucket - only that one destroyed. With count, removing index 1 would shift index 2 - destroy and recreate (dangerous).

---

### Example 2: count - Conditional Resource Creation

```hcl
variable "create_nat_gateway" {
  type    = bool
  default = true
}

# Single NAT in dev (cost saving), one per AZ in prod (HA)
resource "aws_nat_gateway" "this" {
  count         = var.create_nat_gateway ? (var.environment == "prod" ? length(local.azs) : 1) : 0
  allocation_id = aws_eip.nat[count.index].id
  subnet_id     = aws_subnet.public[count.index].id
}
```

**Why count here:** Simple conditional. Prod: 3 NATs (HA). Dev: 1 NAT (save $100/month). Sandbox: 0 NATs.

---

## Provisioners / Vendor Provisioners

**Purpose:** Execute commands AFTER resource creation. Last resort (prefer user_data, SSM, Ansible).

---

### Example 1: local-exec - Register Instance in CMDB

```hcl
resource "null_resource" "register_cmdb" {
  triggers = {
    instance_id = aws_instance.app_server.id
  }

  provisioner "local-exec" {
    command = <<-EOT
      curl -X POST https://cmdb.internal.company.com/api/assets \
        -H "Authorization: Bearer ${var.cmdb_token}" \
        -d '{"instance_id": "${aws_instance.app_server.id}", "ip": "${aws_instance.app_server.private_ip}"}'
    EOT
  }

  provisioner "local-exec" {
    when    = destroy
    command = "curl -X DELETE https://cmdb.internal.company.com/api/assets/${self.triggers.instance_id}"
  }
}
```

**Why:** Terraform creates infra but company requires CMDB registration. Provisioner bridges the gap.

---

### Example 2: remote-exec - Bootstrap Node (And Why to Avoid)

```hcl
resource "aws_instance" "eks_node" {
  ami           = var.eks_ami
  instance_type = "m5.xlarge"

  provisioner "remote-exec" {
    inline = [
      "sudo /opt/bootstrap/join-cluster.sh --cluster ${var.cluster_name}",
      "sudo systemctl enable kubelet && sudo systemctl start kubelet"
    ]
    connection {
      type        = "ssh"
      user        = "ec2-user"
      private_key = file(var.ssh_key_path)
      host        = self.private_ip
    }
  }
}

# BETTER: use user_data instead (no SSH needed):
resource "aws_instance" "eks_node_better" {
  ami       = var.eks_ami
  user_data = templatefile("bootstrap.sh", { cluster_name = var.cluster_name })
}
```

**Warning:** remote-exec needs SSH (security risk). In production, prefer user_data or SSM Run Command.

---

## Dynamic Block

**Purpose:** Generate repeated nested blocks from a variable. Avoids copy-paste.

---

### Example 1: Security Group with Variable Ingress Rules

```hcl
variable "ingress_rules" {
  default = [
    { port = 443,  cidr = ["10.0.0.0/8"], description = "HTTPS from internal" },
    { port = 8080, cidr = ["10.0.0.0/8"], description = "App port from internal" },
    { port = 22,   cidr = ["10.100.0.0/24"], description = "SSH from bastion" },
  ]
}

resource "aws_security_group" "app" {
  name_prefix = "${local.name_prefix}-app-"
  vpc_id      = var.vpc_id

  dynamic "ingress" {
    for_each = var.ingress_rules
    content {
      from_port   = ingress.value.port
      to_port     = ingress.value.port
      protocol    = "tcp"
      cidr_blocks = ingress.value.cidr
      description = ingress.value.description
    }
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

**Why:** Teams define rules in a variable. Security team reviews the variable. Add/remove rules = change the list.

---

### Example 2: ALB Listener Rules (Path-Based Routing)

```hcl
variable "services" {
  default = {
    payments = { path = "/api/payments/*", priority = 100 }
    accounts = { path = "/api/accounts/*", priority = 200 }
    auth     = { path = "/api/auth/*",     priority = 300 }
  }
}

resource "aws_lb_listener_rule" "services" {
  for_each     = var.services
  listener_arn = aws_lb_listener.https.arn
  priority     = each.value.priority

  action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.this[each.key].arn
  }

  dynamic "condition" {
    for_each = [each.value.path]
    content {
      path_pattern {
        values = [condition.value]
      }
    }
  }
}
```

**Why:** Add new microservice = add one entry to the map. Listener rule auto-created.

---

## Modules

**Purpose:** Reusable, encapsulated infrastructure. Like functions in code.

---

### Example 1: Reusable VPC Module (Used Across 50 Accounts)

```hcl
# modules/vpc/variables.tf
variable "vpc_cidr" { type = string }
variable "environment" { type = string }
variable "azs" { type = list(string) }
variable "enable_nat" { type = bool, default = true }
variable "single_nat" { type = bool, default = false }

# CONSUMED:
module "vpc" {
  source      = "git::https://github.com/company/terraform-modules.git//vpc?ref=v3.2.1"
  vpc_cidr    = "10.45.0.0/16"
  environment = "prod"
  azs         = ["eu-west-1a", "eu-west-1b", "eu-west-1c"]
  enable_nat  = true
  single_nat  = false  # prod = HA (3 NATs)
}
```

**Why:** 50 accounts all need VPCs. Build once, reuse everywhere. Version pinned.

---

### Example 2: Opinionated EKS Module (Security Hardened)

```hcl
# Module bakes in: private endpoint, encryption, logging
# Teams CAN'T skip security - it's in the module.

module "eks" {
  source             = "git::https://github.com/company/terraform-modules.git//eks-cluster?ref=v2.1.0"
  cluster_name       = "payments-prod"
  k8s_version        = "1.29"
  private_subnet_ids = module.vpc.private_subnet_ids
  kms_key_arn        = module.kms.key_arn

  node_groups = {
    general = { instance_types = ["m5.xlarge"], desired = 3, min = 2, max = 10, spot = false }
    batch   = { instance_types = ["c5.2xlarge"], desired = 0, min = 0, max = 20, spot = true }
  }
}
```

**Why:** Governance by default. App teams just provide config. Security built into the module.

---

## Interview One-Liner Summary

```
locals:     "Compute once, reference everywhere. Naming, tags, CIDR math."
output:     "Expose values for pipelines and other modules. Cross-team contracts."
for_each:   "Iterate over maps. Remove one item = only that resource destroyed."
count:      "Conditional creation. Prod=3, dev=1, sandbox=0."
provisioner: "Last resort. Prefer user_data/SSM. Use for external system integration."
dynamic:    "Generate repeated nested blocks from variables. SG rules, listener rules."
modules:    "Build once, reuse everywhere. Governance by default. Version pinned."
```
