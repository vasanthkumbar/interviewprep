# Topic 10: Security Groups vs NACLs

## The Difference

| Feature | Security Group | NACL |
|---------|---------------|------|
| Level | Instance/ENI | Subnet |
| Stateful | ✅ Yes (response auto-allowed) | ❌ No (must allow both directions) |
| Rules | Allow only (implicit deny) | Allow AND Deny |
| Evaluation | All rules evaluated | Rules evaluated in NUMBER order |
| Default | Deny all inbound, allow all outbound | Allow all (default NACL) |
| Applied to | Specific instances | All traffic in/out of subnet |

## How They Work Together

```
Traffic inbound to an instance:
├── NACL: checks subnet-level rules FIRST (stateless - needs explicit allow)
├── Security Group: checks instance-level rules SECOND (stateful)
└── Both must allow for traffic to reach the instance

Response traffic outbound:
├── Security Group: AUTOMATICALLY allows (stateful - remembers inbound)
├── NACL: must EXPLICITLY allow outbound (stateless - no memory)
└── If NACL has no outbound allow rule → response blocked!
```

## Common Gotcha

```
NACL is STATELESS:
├── You allow inbound TCP 443 from 0.0.0.0/0 ✅
├── But forget to allow outbound ephemeral ports (1024-65535) ❌
├── Request arrives but response is BLOCKED (NACL doesn't remember)
└── Fix: outbound rule allowing TCP 1024-65535 to 0.0.0.0/0
```

## Enterprise Usage

```
Security Groups: primary control (99% of your rules here)
├── Per-application SGs (web-sg, app-sg, db-sg)
├── Reference other SGs as source (web-sg → allows app-sg on port 8080)
└── Easy to manage, stateful, covers most use cases

NACLs: supplement for compliance (additional deny rules)
├── Explicitly DENY known-bad CIDRs at subnet level
├── Block specific ports across entire subnet (e.g., deny SSH from internet)
├── Used for: PCI compliance requires explicit denies + SG allows
└── Most enterprises leave default NACL (allow all) and rely on SGs
```

## Key Points for Interview

1. "Security Groups = stateful, allow-only, instance-level. NACLs = stateless, allow+deny, subnet-level."
2. "SGs are primary. NACLs as additional layer for compliance (explicit deny for audit evidence)."
3. "NACL gotcha: stateless means you must allow BOTH inbound AND outbound (including ephemeral ports)."
4. "SG referencing: 'Allow inbound from sg-app' is more secure than CIDR-based rules (follows the instance)."
