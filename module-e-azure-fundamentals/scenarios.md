# Azure Fundamentals - Scenarios

## Scenario 1: Compare AWS and Azure for Multi-Cloud Architecture
> "Company uses both AWS and Azure. How do you ensure consistent governance?"

**Answer:** Terraform for IaC (works on both). OPA/Sentinel for policy (evaluates both). SCPs (AWS) + Azure Policy (Azure) for guardrails. Consistent tagging strategy. Single identity provider (Entra ID) federating into both. Centralized observability (Grafana pulling from both CloudWatch + Azure Monitor).

## Scenario 2: Azure ExpressRoute vs AWS Direct Connect
> "Compare connectivity options for hybrid with both clouds."

**Answer:** Both provide dedicated private connectivity. ExpressRoute supports Global Reach (connect two ER sites directly). DX uses Transit VIF → DX Gateway → TGW. Both support BGP failover. Key difference: ExpressRoute native peering with Microsoft 365. For dual-cloud: separate physical connections (DX + ER) or SD-WAN overlay on internet for secondary path.

## Scenario 3: Migrate Workload from Azure to AWS
> "Team's app runs on Azure VMs + Azure SQL. Moving to AWS. Plan?"

**Answer:** (1) Map: Azure VM → EC2 or ECS Fargate. Azure SQL → RDS/Aurora. Azure Blob → S3. (2) Networking: ExpressRoute stays (for other Azure workloads). Add DX for AWS. (3) Migration: replatform (Azure SQL → Aurora with DMS). VM → re-deploy on EC2/containers (don't lift-shift VMs). (4) DNS: update to point to AWS endpoints. (5) Timeline: 4-8 weeks per application.

## Scenario 4: Azure OpenAI vs AWS Bedrock Decision
> "Which AI platform for enterprise: Azure OpenAI or Bedrock?"

**Answer:** Depends on models needed. GPT-4/4o → Azure OpenAI (only place). Claude → Bedrock (only place). Multi-model strategy: use BOTH (some tasks better with GPT, some with Claude). Both support: private endpoints, IAM/RBAC, guardrails, cost tracking. Architecture: abstract model behind API gateway → can swap providers without app changes.

## Scenario 5: Identity Federation Between AWS and Azure
> "Users in Entra ID need access to both Azure resources and AWS accounts."

**Answer:** Entra ID as identity provider for both: (1) Azure: native (Entra IS the Azure IdP). (2) AWS: SAML federation or AWS IAM Identity Center + external IdP (Entra ID). Users sign in once (Entra ID SSO) → can access both Azure portal and AWS console/CLI. Single source of truth for users, groups, MFA. Offboarding: disable in Entra → loses access everywhere.
