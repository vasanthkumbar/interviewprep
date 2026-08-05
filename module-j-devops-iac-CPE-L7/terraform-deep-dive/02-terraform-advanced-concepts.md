# Terraform - Advanced Concepts (Theory + Simple Examples)

---

## Workspaces

### Theory

```
Workspace = separate state file for the SAME code.

Problem: One Terraform codebase but need dev, staging, prod.
Option 1: Copy the code 3 times (bad - drift between copies)
Option 2: Workspaces - same code, different state per environment

Each workspace gets its own .tfstate file:
- default (always exists)
- dev    -> terraform.tfstate.d/dev/terraform.tfstate
- staging -> terraform.tfstate.d/staging/terraform.tfstate
- prod   -> terraform.tfstate.d/prod/terraform.tfstate

Resources in "dev" workspace are INVISIBLE to "prod" workspace.
```

### Commands

```bash
terraform workspace list         # show all workspaces
terraform workspace new dev      # create "dev" workspace
terraform workspace select prod  # switch to "prod"
terraform workspace show         # which workspace am I in?
```

### Example

```hcl
locals {
  env = terraform.workspace  # "dev", "staging", "prod"

  instance_type = {
    dev     = "t3.small"
    staging = "t3.medium"
    prod    = "m5.large"
  }

  instance_count = {
    dev     = 1
    staging = 2
    prod    = 3
  }
}

resource "aws_instance" "app" {
  count         = local.instance_count[local.env]
  ami           = var.ami_id
  instance_type = local.instance_type[local.env]
  tags = {
    Name        = "app-${local.env}-${count.index + 1}"
    Environment = local.env
  }
}
```

```bash
terraform workspace select dev
terraform apply    # creates 1 x t3.small

terraform workspace select prod
terraform apply    # creates 3 x m5.large (different state, no conflict)
```

### When NOT to Use Workspaces

```
DON'T use for:
- Completely different infrastructure per env (use separate directories)
- Different AWS accounts per env (use separate backends)
- Teams managing their own infra (modules + separate state better)

DO use for:
- Same code, different sizing/count per env
- Single account, same structure across envs
- Quick experimentation

Production pattern (preferred over workspaces):
environments/
  dev/       -> main.tf (source = "../../modules/app") + terraform.tfvars
  staging/   -> ...
  prod/      -> ...

Each env: own backend, own state, own variables. Safer than workspaces.
```

---

## Data Sources

### Theory

```
Data source = READ existing resources that Terraform DOESN'T manage.

resource "aws_vpc":  Terraform CREATES and MANAGES it.
data "aws_vpc":      Terraform READS it. Doesn't create. Doesn't modify.

Use when:
- Reference something created outside Terraform (console, another team)
- Look up dynamic values (latest AMI, current account ID, AZ list)
- Cross-stack references (Team A manages VPC, Team B reads it)
```

### Example 1: Look Up Latest AMI

```hcl
data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["al2023-ami-*-x86_64"]
  }

  filter {
    name   = "state"
    values = ["available"]
  }
}

resource "aws_instance" "app" {
  ami           = data.aws_ami.amazon_linux.id  # always latest
  instance_type = "t3.medium"
}
```

### Example 2: Reference VPC Created By Another Team

```hcl
data "aws_vpc" "main" {
  filter {
    name   = "tag:Name"
    values = ["production-vpc"]
  }
}

data "aws_subnets" "private" {
  filter {
    name   = "vpc-id"
    values = [data.aws_vpc.main.id]
  }
  filter {
    name   = "tag:Tier"
    values = ["private"]
  }
}

resource "aws_lb" "app" {
  name            = "my-app-alb"
  internal        = true
  subnets         = data.aws_subnets.private.ids
  security_groups = [aws_security_group.alb.id]
}
```

### Example 3: Current Account Info

```hcl
data "aws_caller_identity" "current" {}
data "aws_region" "current" {}

locals {
  account_id = data.aws_caller_identity.current.account_id  # "123456789012"
  region     = data.aws_region.current.name                  # "eu-west-1"
}
```

---

## Remote State (Manage Terraform Remotely)

### Theory

```
Problem: terraform.tfstate stored locally
- Only YOU can run terraform (nobody else has the state)
- Laptop dies = state GONE (can't manage infra)
- Two people run simultaneously = STATE CORRUPTION
- Secrets in state file on your laptop (security risk)

Solution: store state REMOTELY (S3 + DynamoDB)
- Everyone reads same state from S3
- State backed up (S3 versioning)
- Locking prevents simultaneous runs (DynamoDB)
- Encrypted at rest (S3 encryption)

NON-NEGOTIABLE in production. Local state = hobby only.
```

### Example: S3 Backend

```hcl
terraform {
  backend "s3" {
    bucket         = "company-terraform-state"
    key            = "payments/prod/terraform.tfstate"
    region         = "eu-west-1"
    encrypt        = true
    dynamodb_table = "terraform-locks"
  }
}
```

```
S3 bucket structure:
company-terraform-state/
  networking/prod/terraform.tfstate
  networking/dev/terraform.tfstate
  payments/prod/terraform.tfstate
  payments/dev/terraform.tfstate
  platform/eks/terraform.tfstate
  security/iam/terraform.tfstate
```

### Reading Another Team's State

```hcl
data "terraform_remote_state" "network" {
  backend = "s3"
  config = {
    bucket = "company-terraform-state"
    key    = "networking/prod/terraform.tfstate"
    region = "eu-west-1"
  }
}

resource "aws_instance" "app" {
  subnet_id = data.terraform_remote_state.network.outputs.private_subnet_ids[0]
}
```

---

## DynamoDB Locking

### Theory

```
Problem: two people run "terraform apply" at the same time
- Person A reads state
- Person B reads state (same version)
- Person A writes changes
- Person B writes changes -> OVERWRITES Person A's changes
- State corrupted.

Solution: DynamoDB lock table
- Before apply: Terraform writes a LOCK record
- Another person tries: sees lock -> "Error: state locked"
- After apply: Terraform REMOVES the lock
- Crash: lock expires or force-unlock

It's a MUTEX for state operations.
```

### Setup

```hcl
resource "aws_dynamodb_table" "terraform_locks" {
  name         = "terraform-locks"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "LockID"

  attribute {
    name = "LockID"
    type = "S"
  }
}
```

### How It Works

```bash
# Person A runs:
terraform apply
# -> DynamoDB: writes lock { LockID: "payments/prod/terraform.tfstate" }
# -> Proceeds with apply...
# -> Done: removes lock

# Person B runs simultaneously:
terraform apply
# -> Checks DynamoDB: lock EXISTS
# -> Error: "Error acquiring the state lock. Lock Info: ID: xxx"
# -> Must wait.

# Stuck lock (crashed):
terraform force-unlock <LOCK_ID>
```

### Backend Config (Putting It Together)

```hcl
terraform {
  backend "s3" {
    bucket         = "company-terraform-state"
    key            = "payments/prod/terraform.tfstate"
    region         = "eu-west-1"
    encrypt        = true
    dynamodb_table = "terraform-locks"   # enables locking
  }
}
```

---

## Archive File (Zip Code for Lambda)

### Theory

```
Lambda needs a .zip file of your code.
Option 1: Manually zip, upload to S3 (manual, breaks automation)
Option 2: Terraform zips it using data "archive_file"

Flow:
- You write Lambda code in your repo
- data "archive_file" zips during plan
- aws_lambda_function references the zip
- Terraform uploads on apply
- Fully automated. Code changes -> terraform apply -> Lambda updated.
```

### Example 1: Simple Python Lambda

```hcl
data "archive_file" "lambda_zip" {
  type        = "zip"
  source_file = "${path.module}/lambda/handler.py"
  output_path = "${path.module}/builds/handler.zip"
}

resource "aws_lambda_function" "processor" {
  function_name    = "${local.name_prefix}-processor"
  role             = aws_iam_role.lambda_role.arn
  handler          = "handler.lambda_handler"
  runtime          = "python3.12"
  filename         = data.archive_file.lambda_zip.output_path
  source_code_hash = data.archive_file.lambda_zip.output_base64sha256  # triggers update on change
}
```

### Example 2: Directory with Dependencies

```hcl
resource "null_resource" "pip_install" {
  triggers = {
    requirements = filemd5("${path.module}/lambda/app/requirements.txt")
  }

  provisioner "local-exec" {
    command = <<-EOT
      cd ${path.module}/lambda
      rm -rf build && mkdir build
      pip install -r app/requirements.txt -t build/ --quiet
      cp app/*.py build/
    EOT
  }
}

data "archive_file" "lambda_zip" {
  type        = "zip"
  source_dir  = "${path.module}/lambda/build"
  output_path = "${path.module}/builds/function.zip"
  depends_on  = [null_resource.pip_install]
}

resource "aws_lambda_function" "processor" {
  function_name    = "${local.name_prefix}-processor"
  role             = aws_iam_role.lambda_role.arn
  handler          = "handler.lambda_handler"
  runtime          = "python3.12"
  filename         = data.archive_file.lambda_zip.output_path
  source_code_hash = data.archive_file.lambda_zip.output_base64sha256
}
```

### Example 3: Large Lambda (Upload to S3)

```hcl
data "archive_file" "lambda_zip" {
  type        = "zip"
  source_dir  = "${path.module}/lambda/build"
  output_path = "${path.module}/builds/big-function.zip"
}

resource "aws_s3_object" "lambda_code" {
  bucket = aws_s3_bucket.deployments.id
  key    = "lambda/${var.app_name}/${data.archive_file.lambda_zip.output_md5}.zip"
  source = data.archive_file.lambda_zip.output_path
  etag   = data.archive_file.lambda_zip.output_md5
}

resource "aws_lambda_function" "processor" {
  function_name    = "${local.name_prefix}-processor"
  role             = aws_iam_role.lambda_role.arn
  handler          = "handler.lambda_handler"
  runtime          = "python3.12"
  s3_bucket        = aws_s3_object.lambda_code.bucket
  s3_key           = aws_s3_object.lambda_code.key
  source_code_hash = data.archive_file.lambda_zip.output_base64sha256
}
```

---

## Secrets Handling

### Theory

```
NEVER:
- variable "db_password" { default = "MyP@ssw0rd!" }  (in code)
- terraform.tfvars: db_password = "MyP@ssw0rd!"       (committed to Git)
- Hardcoded in resource block

WHY:
- Git history: secret lives FOREVER
- State file: Terraform stores ALL values in PLAIN TEXT
- Anyone with repo/state access = has your secrets

APPROACHES (best to worst):
1. manage_master_user_password = true (AWS manages, never in Terraform)
2. random_password + Secrets Manager (random, in state but not in Git)
3. Data source reads from SM (secret managed outside TF)
4. sensitive variable + env var (in state, not shown in plan)
5. Hardcoded - NEVER
```

### Example 1: Generate Random + Store in Secrets Manager

```hcl
resource "random_password" "db_password" {
  length  = 32
  special = true
}

resource "aws_secretsmanager_secret" "db_password" {
  name = "${local.name_prefix}/db-password"
}

resource "aws_secretsmanager_secret_version" "db_password" {
  secret_id     = aws_secretsmanager_secret.db_password.id
  secret_string = random_password.db_password.result
}

resource "aws_db_instance" "main" {
  identifier = "${local.name_prefix}-db"
  engine     = "postgres"
  username   = "appuser"
  password   = random_password.db_password.result
}
```

### Example 2: AWS Managed Password (Best - Never in State)

```hcl
resource "aws_db_instance" "main" {
  identifier = "${local.name_prefix}-db"
  engine     = "postgres"
  username   = "appuser"

  manage_master_user_password = true  # AWS generates, stores in SM, rotates
  # No "password" field. Not in state. Not in plan. Not anywhere.
}

output "db_secret_arn" {
  value = aws_db_instance.main.master_user_secret[0].secret_arn
}
```

### Best Practices

```
TIER 1 (best): manage_master_user_password = true
TIER 2 (good): random_password + Secrets Manager
TIER 3 (ok):   data source reads from existing secret
TIER 4 (min):  sensitive variable + env var

ALWAYS: encrypt state (S3 SSE-KMS), restrict state access, enable versioning.
```

---

## Terragrunt

### Theory

```
Problem with plain Terraform at scale:
- 50 environments x 20 modules = backend config copy-pasted everywhere
- terraform.tfvars duplicated (DRY violation)
- No dependency ordering BETWEEN modules
- Running apply across 50 folders = manual

Terragrunt = thin wrapper that solves:
- DRY backend config (define once, inherit)
- DRY variables (parent values inherited by children)
- Dependencies between modules (apply in correct order)
- run-all: apply/plan/destroy across ALL modules
- Still plain Terraform underneath
```

### Folder Structure

```
infrastructure/
  terragrunt.hcl              <- ROOT (backend, common vars)
  dev/
    terragrunt.hcl            <- ENV (env-specific vars)
    vpc/
      terragrunt.hcl          <- MODULE (source + inputs)
    eks/
      terragrunt.hcl
    rds/
      terragrunt.hcl
  prod/
    ...
```

### Example: Root Config

```hcl
# infrastructure/terragrunt.hcl
remote_state {
  backend = "s3"
  generate = {
    path      = "backend.tf"
    if_exists = "overwrite_terragrunt"
  }
  config = {
    bucket         = "company-terraform-state"
    key            = "${path_relative_to_include()}/terraform.tfstate"
    region         = "eu-west-1"
    encrypt        = true
    dynamodb_table = "terraform-locks"
  }
}

inputs = {
  company = "acme"
  region  = "eu-west-1"
}
```

### Example: Module with Dependency

```hcl
# infrastructure/prod/eks/terragrunt.hcl
include "root" {
  path = find_in_parent_folders()
}

terraform {
  source = "git::https://github.com/company/terraform-modules.git//eks?ref=v2.1.0"
}

dependency "vpc" {
  config_path = "../vpc"
}

inputs = {
  environment        = "prod"
  vpc_id             = dependency.vpc.outputs.vpc_id
  private_subnet_ids = dependency.vpc.outputs.private_subnet_ids
}
```

### Commands

```bash
cd infrastructure/prod
terragrunt run-all apply    # applies all in dependency order
terragrunt run-all plan     # plans all
terragrunt run-all destroy  # destroys in reverse order

cd infrastructure/prod/vpc
terragrunt apply            # single module
```

---

## Debug and Validation (TF_LOG)

### Theory

```
When Terraform fails with unclear errors:
- TF_LOG enables verbose logging (API calls, responses)
- TF_LOG_PATH writes to file

Log levels (most to least verbose):
- TRACE: everything (API requests/responses)
- DEBUG: detailed operations
- INFO:  general flow
- WARN:  warnings only
- ERROR: errors only
```

### Usage

```bash
# Enable debug (terminal):
export TF_LOG=DEBUG
terraform apply

# Write to file:
export TF_LOG=TRACE
export TF_LOG_PATH="./terraform-debug.log"
terraform apply

# Provider only:
export TF_LOG_PROVIDER=TRACE
terraform apply

# Disable:
unset TF_LOG
unset TF_LOG_PATH
```

### Validation Commands

```bash
terraform fmt       # format code
terraform validate  # syntax check (no API calls)
terraform plan      # what will change
terraform console   # test expressions interactively

# Console example:
> local.name_prefix
"payments-prod"
> cidrsubnet("10.0.0.0/16", 4, 1)
"10.0.16.0/20"
```

---

## Terraform Upgrade / tfenv

### Theory

```
tfenv = Terraform version manager (like nvm for Node):
- Install multiple versions side by side
- Switch per project via .terraform-version file
- Team uses same version (file in Git)
```

### Usage

```bash
brew install tfenv
tfenv list-remote           # available versions
tfenv install 1.9.3         # install
tfenv use 1.9.3             # switch
echo "1.9.3" > .terraform-version  # per-project (commit to Git)
```

### Upgrade Process

```bash
terraform version                    # current
terraform init -upgrade              # upgrade providers
terraform plan                       # check nothing breaks
```

### Version Constraint

```hcl
terraform {
  required_version = ">= 1.5.0, < 2.0.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}
```

---

## Terraform Template (templatefile)

### Theory

```
Template = file with placeholders that Terraform fills in.

Use when:
- User data scripts with dynamic values
- IAM policies with variables
- Config files needing environment-specific values

Syntax:
  ${variable}                     simple substitution
  %{ if condition }...%{ endif }  conditional
  %{ for item in list }...%{ endfor }  loop
```

### Example 1: EC2 User Data

```bash
# templates/userdata.sh.tpl
#!/bin/bash
echo "Joining EKS cluster: ${cluster_name}"
/etc/eks/bootstrap.sh ${cluster_name} \
  --kubelet-extra-args '--node-labels=env=${environment},team=${team}'

cat > /opt/app/config.json <<EOF
{
  "db_host": "${db_endpoint}",
  "environment": "${environment}"
}
EOF
```

```hcl
resource "aws_instance" "eks_node" {
  ami       = data.aws_ami.eks.id
  user_data = templatefile("${path.module}/templates/userdata.sh.tpl", {
    cluster_name = aws_eks_cluster.main.name
    environment  = var.environment
    team         = "payments"
    db_endpoint  = aws_db_instance.main.endpoint
  })
}
```

### Example 2: Dynamic IAM Policy

```json
// templates/lambda-policy.json.tpl
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject"],
      "Resource": "arn:aws:s3:::${bucket_name}/*"
    },
    {
      "Effect": "Allow",
      "Action": ["dynamodb:GetItem", "dynamodb:PutItem"],
      "Resource": "${table_arn}"
    }
  ]
}
```

```hcl
resource "aws_iam_policy" "lambda" {
  name   = "${local.name_prefix}-lambda-policy"
  policy = templatefile("${path.module}/templates/lambda-policy.json.tpl", {
    bucket_name = aws_s3_bucket.data.id
    table_arn   = aws_dynamodb_table.main.arn
  })
}
```

---

## null_resource

### Theory

```
null_resource = resource that DOESN'T create anything in AWS.
Exists ONLY to run provisioners or trigger actions.

Use when:
- Run a script after resources are created
- Execute something with no Terraform resource type
- Trigger re-execution when a value changes (via "triggers")
- Bridge between Terraform and external tools

"triggers" = map of values. Any change -> null_resource recreated -> provisioner runs.
```

### Example 1: kubectl After EKS

```hcl
resource "null_resource" "configure_kubectl" {
  triggers = {
    cluster_id = aws_eks_cluster.main.id
  }

  provisioner "local-exec" {
    command = <<-EOT
      aws eks update-kubeconfig --name ${aws_eks_cluster.main.name} --region ${var.region}
      kubectl apply -f ${path.module}/manifests/aws-auth-configmap.yaml
      kubectl apply -f ${path.module}/manifests/cluster-autoscaler.yaml
    EOT
  }

  depends_on = [aws_eks_cluster.main, aws_eks_node_group.main]
}
```

### Example 2: Invalidate CloudFront After S3 Upload

```hcl
resource "null_resource" "invalidate_cache" {
  triggers = {
    file_hashes = md5(join("", [for f in fileset("${path.module}/website/build", "**") : filemd5("${path.module}/website/build/${f}")]))
  }

  provisioner "local-exec" {
    command = <<-EOT
      aws cloudfront create-invalidation \
        --distribution-id ${aws_cloudfront_distribution.website.id} \
        --paths "/*"
    EOT
  }

  depends_on = [aws_s3_object.website_files]
}
```

---

## Terraform Import

### Theory

```
Resource already exists in AWS (created manually).
You want Terraform to MANAGE it without recreating.

terraform import = "this resource in code = that resource in AWS"

Flow:
1. Write resource block in code
2. Run: terraform import <address> <aws_id>
3. Terraform adds to state
4. terraform plan (shows differences)
5. Fix code to match reality
6. Plan shows "No changes" = done

Does NOT generate code. You write the block yourself.
(Terraform 1.5+: -generate-config-out=generated.tf can help)
```

### Example 1: CLI Import

```bash
# Write the block:
# resource "aws_vpc" "legacy" { cidr_block = "10.100.0.0/16" }

terraform import aws_vpc.legacy vpc-0abc123def456
terraform plan  # see what's different, fix code
```

### Example 2: Import Block (Terraform 1.5+)

```hcl
import {
  to = aws_s3_bucket.legacy_data
  id = "my-legacy-data-bucket"
}

resource "aws_s3_bucket" "legacy_data" {
  bucket = "my-legacy-data-bucket"
}
```

```bash
terraform plan -generate-config-out=generated.tf
# Creates generated.tf with all attributes
# Review, clean up, done.
```

---

## User Data in Terraform

### Theory

```
user_data = script that runs ONCE when EC2 instance FIRST BOOTS.

Key points:
- Runs as ROOT
- Runs ONLY on first boot (not reboot, not stop/start)
- Change user_data = instance REPLACED (destroyed + recreated!)
- Use templatefile() to inject values
- Check logs: /var/log/cloud-init-output.log
```

### Example

```hcl
resource "aws_launch_template" "eks_nodes" {
  name_prefix   = "${local.name_prefix}-eks-"
  image_id      = data.aws_ami.eks_optimized.id
  instance_type = "m5.large"

  user_data = base64encode(templatefile("${path.module}/templates/eks-userdata.sh.tpl", {
    cluster_name   = aws_eks_cluster.main.name
    cluster_endpoint = aws_eks_cluster.main.endpoint
    cluster_ca     = aws_eks_cluster.main.certificate_authority[0].data
    node_labels    = "team=payments,env=${var.environment}"
  }))
}
```

### Change = Replacement!

```hcl
resource "aws_instance" "app" {
  ami       = var.ami_id
  user_data = templatefile(...)

  lifecycle {
    ignore_changes = [user_data]  # prevents replacement on change
  }
  # BUT: changes won't apply until manually terminate/recreate
}
```

---

## depends_on

### Theory

```
Terraform auto-detects dependencies from references (IMPLICIT).
depends_on = EXPLICIT dependency when Terraform CAN'T detect.

Use ONLY when no reference exists but there's a hidden requirement.
If you reference the resource directly -> DON'T use depends_on (redundant).
```

### Example 1: Policy Attachment Before Lambda

```hcl
resource "aws_iam_role_policy_attachment" "lambda_logs" {
  role       = aws_iam_role.lambda.name
  policy_arn = "arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole"
}

resource "aws_lambda_function" "processor" {
  function_name = "${local.name_prefix}-processor"
  role          = aws_iam_role.lambda.arn
  handler       = "handler.lambda_handler"
  runtime       = "python3.12"
  filename      = data.archive_file.lambda_zip.output_path

  # Wait for policy ATTACHMENT (not just role)
  depends_on = [aws_iam_role_policy_attachment.lambda_logs]
}
```

### Example 2: Bucket Policy Before ALB Logging

```hcl
resource "aws_s3_bucket_policy" "logs" {
  bucket = aws_s3_bucket.logs.id
  policy = jsonencode({ ... })
}

resource "aws_lb" "main" {
  name    = "${local.name_prefix}-alb"
  subnets = var.subnet_ids

  access_logs {
    bucket  = aws_s3_bucket.logs.id
    enabled = true
  }

  # ALB fails if bucket policy doesn't exist yet
  depends_on = [aws_s3_bucket_policy.logs]
}
```

### When NOT to Use

```hcl
# WRONG (redundant - implicit dependency exists):
resource "aws_instance" "app" {
  subnet_id  = aws_subnet.private.id   # Terraform already knows!
  depends_on = [aws_subnet.private]    # REMOVE THIS
}
```

---

## Interview One-Liner Summary

```
Workspaces:      "Same code, different state per env. Prefer separate dirs for production."
Data sources:    "Read existing infra Terraform doesn't manage. Latest AMI, other team's VPC."
Remote state:    "S3 backend. Non-negotiable in production. Versioned, encrypted, shared."
DynamoDB lock:   "Mutex for state. Prevents concurrent applies corrupting state."
archive_file:    "Zip Lambda code during plan. source_code_hash triggers redeploy on change."
Secrets:         "Never hardcode. Best: manage_master_user_password. Good: random + SM."
Terragrunt:      "DRY wrapper. Shared backend, dependency ordering, run-all across modules."
TF_LOG:          "Debug mode. TRACE shows exact API calls. TF_LOG_PATH writes to file."
tfenv:           "Version manager. .terraform-version = team consistency per project."
templatefile:    "Inject Terraform values into scripts/configs. Replaces hardcoded values."
null_resource:   "Run scripts. Triggers re-run on value change. Bridge to external tools."
terraform import: "Bring existing resource under TF management without recreating."
user_data:       "Bootstrap script on first boot. Change = instance replacement."
depends_on:      "Explicit ordering for hidden dependencies. Use sparingly."
```
