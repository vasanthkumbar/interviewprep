# DevOps & IaC - Scenarios

## Scenario 1: Terraform State Corrupted
> "terraform apply failed mid-execution. State file is inconsistent. Some resources created, some not. How to recover?"

**Answer:** (1) DON'T run apply again blindly (may create duplicates). (2) Check: `terraform plan` → what does it think is different from reality? (3) For resources created but not in state: `terraform import` them. (4) For resources in state but not created: `terraform state rm` them (let next apply create fresh). (5) If state is in S3 with versioning: restore previous version, then re-apply. (6) Prevention: always use remote state with versioning + DynamoDB locking (prevents concurrent writes that corrupt).

## Scenario 2: Pipeline Deploys to Wrong Account
> "Developer's Terraform accidentally deployed resources to production account (meant for dev). What happened and how to prevent?"

**Answer:** Root cause: pipeline assumed wrong role OR wrong workspace/directory. Fix immediate: `terraform destroy` in prod (if resources are new and unused). Prevention: (1) Separate pipelines per environment (not same pipeline different vars). (2) Account ID validation in pipeline: `aws sts get-caller-identity` → assert correct account before apply. (3) IAM: dev pipeline role CANNOT assume prod deployment role. (4) SCP: deny resource creation from dev pipeline's role ARN in prod accounts. (5) Workspace naming: include account ID in state key.

## Scenario 3: StackSets Failing on 5 of 200 Accounts
> "Security baseline StackSet deployed to 200 accounts. 5 accounts show OUTDATED status. How to investigate?"

**Answer:** (1) Check: `aws cloudformation list-stack-instances --stack-set-name X --filters Name=DETAILED_STATUS,Values=FAILED` → shows which accounts and WHY. (2) Common reasons: (a) AWSControlTowerExecution role missing (account was created outside CT). (b) Resource already exists (name conflict). (c) Region not enabled in that account. (3) Fix per-cause: (a) create the role manually or re-enroll in CT. (b) import existing resource or rename. (c) enable region. (4) Re-deploy to failed instances only: `update-stack-instances` targeting those 5 accounts.

## Scenario 4: GitOps Drift - Someone Changed Prod Manually
> "Terraform plan shows drift: security group has a rule not in code. Someone added it via console. What do you do?"

**Answer:** Options: (1) Import the change into code (if legitimate): add the rule to Terraform → commit → now code matches reality. (2) Revert the drift (if unauthorized): `terraform apply` → removes the manual rule → matches code. (3) Investigate: WHO made the change? (CloudTrail: AuthorizeSecurityGroupIngress → shows principal). WHY? If emergency: import into code + document. If accidental: revert + educate. (4) Prevention: SCP/IAM restricting console access to read-only in prod. All changes via pipeline only.

## Scenario 5: Zero-Downtime Infrastructure Update
> "Need to change VPC CIDR (can't modify existing). How to migrate 20 services to new VPC without downtime?"

**Answer:** Blue-green VPC migration: (1) Create new VPC (new CIDR) alongside old. (2) Peer old ↔ new VPC temporarily (both reachable during migration). (3) Migrate services one at a time: deploy in new VPC, update DNS/LB to point to new. (4) Validate each service in new VPC. (5) Once all migrated: remove peering, delete old VPC. Timeline: 2-4 weeks for 20 services. Key: peering allows old and new to coexist (gradual, not big-bang). Services that depend on each other both reachable throughout.
