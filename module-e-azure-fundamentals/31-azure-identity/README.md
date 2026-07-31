# Azure Identity (Entra ID)

## AWS ↔ Azure Identity Mapping

| AWS | Azure | Purpose |
|-----|-------|---------|
| IAM Users | Entra ID Users | Human identities |
| IAM Roles | Managed Identities + RBAC Roles | Machine/service identity |
| IAM Policies | Azure RBAC + Azure Policy | Permissions |
| SSO (IAM Identity Center) | Entra ID (is the SSO) | Federation |
| SCPs | Azure Policy (deny effect) | Guardrails |
| Permission Boundaries | Deny assignments | Max permission ceiling |

## Entra ID (formerly Azure AD)

```
Entra ID = the identity platform (global, per-tenant)
├── Users, groups, applications
├── Authentication (MFA, passwordless, conditional access)
├── Federation with on-prem AD (AD Connect / AD Sync)
├── SSO to thousands of SaaS apps
└── Basis for Azure RBAC (who gets what role on what scope)
```

## Azure RBAC

```
Role assignment = WHO + WHAT + WHERE
├── WHO: user, group, or managed identity
├── WHAT: role (Reader, Contributor, Owner, custom)
├── WHERE: scope (management group → subscription → resource group → resource)

Built-in roles:
├── Owner: full access + can assign roles
├── Contributor: full access, can't assign roles
├── Reader: view only
└── Custom: define exact permissions needed
```

## Managed Identities (Like IAM Roles for EC2)

```
System-assigned: tied to one resource, deleted with resource
User-assigned: standalone, can be shared across resources

Use: VM/App Service/Function → needs to call Azure SQL or Key Vault
Instead of: storing credentials in code (never do this)
Equivalent to: EC2 instance profile / IRSA in EKS
```

## Key Interview Points

1. "Entra ID is global (not per-region). One tenant, all Azure subscriptions share it."
2. "Managed Identity = Azure's version of IAM roles for services. No credentials to manage."
3. "RBAC scope is hierarchical: Management Group → Subscription → Resource Group → Resource."
4. "Azure Policy at management group = like SCPs at OU level (deny unapproved resources/regions)."
