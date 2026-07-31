# Azure Core Concepts

## AWS ↔ Azure Mapping

| AWS | Azure | Purpose |
|-----|-------|---------|
| Account | Subscription | Billing + resource boundary |
| Organization | Management Group | Hierarchy of subscriptions |
| Region | Region | Geographic deployment |
| AZ | Availability Zone | Fault isolation |
| VPC | VNet (Virtual Network) | Isolated network |
| EC2 | Virtual Machine | Compute |
| S3 | Blob Storage | Object storage |
| RDS | Azure SQL / CosmosDB | Managed database |
| IAM | Entra ID + RBAC | Identity + access |
| CloudFormation | ARM Templates / Bicep | IaC |
| SCP | Azure Policy | Guardrails |
| Control Tower | Azure Landing Zone | Governed multi-subscription |

## Resource Hierarchy

```
Tenant (Entra ID - one per company)
└── Management Groups (like OUs)
    └── Subscriptions (like AWS Accounts)
        └── Resource Groups (logical grouping within subscription)
            └── Resources (VMs, storage, databases)
```

## Key Differences from AWS

```
├── Subscriptions = billing boundary (like AWS accounts)
├── Resource Groups = logical grouping WITHIN subscription (no AWS equivalent)
├── No concept of "account factory" - subscriptions created via Azure Portal/API
├── Azure Policy = similar to SCPs (deny/audit at management group level)
├── Entra ID is GLOBAL (not per-region like AWS IAM)
└── ARM/Bicep for IaC (or Terraform which works on both)
```
