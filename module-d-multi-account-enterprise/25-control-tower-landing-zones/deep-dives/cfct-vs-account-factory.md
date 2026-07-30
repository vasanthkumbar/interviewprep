# CfCT vs Service Catalog Account Factory

## They Are Two Different Things

```
Service Catalog Account Factory:
  → CREATES new accounts (account vending)

CfCT (Customizations for Control Tower):
  → CUSTOMIZES accounts after creation (baseline deployment)
```

They work TOGETHER:
```
Step 1: Account Factory creates the account
Step 2: CfCT deploys customizations into it
```

---

## Service Catalog Account Factory

**Purpose:** Create new AWS accounts within Control Tower.

```
User opens Service Catalog → fills form → clicks Provision
    ↓
Control Tower creates account, places in OU, sets up SSO
    ↓
Result: bare account with basic governance (no VPC, no custom roles)
```

---

## CfCT (Customizations for Control Tower)

**Purpose:** Deploy infrastructure to accounts AFTER creation.

**manifest.yaml:**
```yaml
resources:
  - name: SecurityAuditRole
    resource_file: templates/security-roles.yaml
    deployment_targets:
      organizational_units:
        - Root
    deploy_method: stack_set

  - name: ProductionVPC
    resource_file: templates/vpc-baseline.yaml
    deployment_targets:
      organizational_units:
        - Production
    deploy_method: stack_set

  - name: PCIEncryptionSCP
    resource_file: templates/pci-encryption-scp.json
    deployment_targets:
      organizational_units:
        - PCI-Production
    deploy_method: scp
```

---

## How They Work Together

```
1. Account Factory creates account → bare, basic governance
2. CT emits lifecycle event "CreateManagedAccount SUCCEEDED"
3. CfCT pipeline triggers → deploys VPC, roles, SCPs based on OU
4. Account fully ready
```

---

## Comparison

| Aspect | Account Factory | CfCT |
|--------|----------------|------|
| Purpose | Create accounts | Customize accounts |
| Interface | GUI form | Git + CodePipeline |
| Language | Form fields | CloudFormation + manifest |
| Deploys | Nothing (just creates) | VPCs, IAM, SCPs, anything |
| Targets | One account | Entire OUs |
| Existing accounts | No | Yes (StackSets) |

---

## vs AFT (Terraform replaces BOTH)

| | Account Creation | Account Customization |
|---|---|---|
| CloudFormation | Account Factory | CfCT |
| Terraform | AFT account-request | AFT customizations |

---

## When to Use

```
Small org, CloudFormation: Account Factory + CfCT
Large org, Terraform:      AFT (replaces both)
Hybrid:                    Mix based on team preference
```
