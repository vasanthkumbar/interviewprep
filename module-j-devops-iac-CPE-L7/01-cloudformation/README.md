# CloudFormation Deep Dive

## Key Concepts

```
Template: YAML/JSON definition of resources
Stack: deployed instance of a template
StackSet: deploy one template to MANY accounts/regions simultaneously
Change Set: preview changes before applying (like terraform plan)
Drift Detection: find manual changes that deviate from template
```

## StackSets (Enterprise Pattern)

```
Deploy same template to 200 accounts in one operation:
├── Permission models:
│   ├── Self-managed: you create IAM roles in each account
│   └── Service-managed: Organizations creates roles automatically (preferred)
├── Targets: by OU, by account list, or entire org
├── Auto-deploy: new accounts in OU get the stack automatically
└── Use for: security baselines, IAM roles, Config rules, GuardDuty enrollment
```

## Custom Resources

```
When CloudFormation doesn't support what you need:
├── Custom::MyResource → triggers Lambda
├── Lambda creates/updates/deletes whatever you want
├── Returns: resource ID, attributes
└── Use for: API calls to third-party, complex logic, unsupported resources
```

## Key Interview Points

1. "StackSets with service-managed permissions + auto-deploy for org-wide baselines."
2. "Change Sets = terraform plan equivalent. Always preview before updating production stacks."
3. "Drift detection finds manual console changes. Run weekly as compliance check."
4. "Custom resources via Lambda for anything CloudFormation doesn't natively support."
