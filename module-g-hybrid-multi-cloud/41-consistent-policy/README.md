# Consistent Policy Across Environments

## The Challenge

```
On-prem: firewall rules, AD groups, network ACLs
AWS: security groups, IAM, SCPs, NACLs
Azure: NSGs, RBAC, policies
Kubernetes: RBAC, network policies, admission controllers

How do you ensure CONSISTENT security policy across ALL?
```

## Tools

| Tool | What It Does | Where |
|------|-------------|-------|
| Terraform | IaC across any cloud/on-prem | Infra provisioning |
| OPA (Open Policy Agent) | Policy-as-code evaluation | K8s, Terraform, APIs |
| HashiCorp Sentinel | Policy on Terraform plans | Infrastructure guardrails |
| AWS Config + Conformance | Compliance rules on AWS | AWS-specific |
| Azure Policy | Compliance on Azure | Azure-specific |
| Crossplane | K8s-native cloud provisioning | Multi-cloud from K8s |

## Enterprise Pattern

```
Policy pipeline:
├── Define policies in Git (human-readable YAML/Rego)
├── CI validates: does Terraform plan comply with OPA policies?
├── If not: block deployment (shift-left)
├── If yes: deploy
├── Post-deploy: Config/Azure Policy continuously monitor
└── Drift detected: auto-remediate or alert

Example policy: "All storage must be encrypted"
├── Terraform: OPA checks plan for encryption settings
├── AWS: Config rule `encrypted-volumes` + auto-remediate
├── Azure: Azure Policy denies unencrypted storage
├── K8s: Admission controller requires encrypted PVs
└── One policy intent, enforced everywhere differently
```

## Key Interview Points

1. "Policy intent defined once (Git), enforced differently per platform (OPA, Config, Azure Policy)."
2. "Shift-left: catch policy violations in Terraform plan before deployment."
3. "Post-deploy monitoring: continuous compliance with auto-remediation for drift."
4. "Terraform + OPA for multi-cloud consistency at provisioning time."
