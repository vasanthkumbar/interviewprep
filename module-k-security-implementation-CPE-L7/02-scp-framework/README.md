# SCP Framework Design

## Strategy: Deny-List (Enterprise Recommended)

```
Start with: FullAWSAccess (allow everything by default)
Then deny: specific dangerous things

Why deny-list over allow-list:
├── Allow-list is fragile (new service = blocked until you add it)
├── Deny-list is practical (new services work by default)
├── Deny-list is easier to manage (fewer rules)
└── Deny-list covers "known bad" patterns
```

## SCP Categories

```
Tier 1: Applied to ROOT (all accounts):
├── Region restriction
├── Protect security services (GuardDuty, CloudTrail, Config)
├── Deny leaving organization
├── Deny disabling S3 Block Public Access (account level)
└── Deny creating IAM access keys for root

Tier 2: Applied to PRODUCTION OU:
├── Deny untagged resources (CostCenter required)
├── Deny internet-facing resources (for PCI)
├── Deny unencrypted storage (EBS, RDS, S3)
└── Deny delete/terminate without approval tag

Tier 3: Applied to NON-PROD OU:
├── Deny expensive instance types (GPU, large)
├── Budget enforcement (deny after threshold - via Lambda, not SCP)
└── Deny production data access (separate DX path)

Tier 4: Applied to SANDBOX OU:
├── Deny all except approved services
├── Most restrictive (can't access any internal resource)
└── Hard spending controls
```

## Testing SCPs Safely

```
1. Write SCP
2. Create test OU (empty or one non-critical account)
3. Attach SCP to test OU
4. Move a TEST account into that OU
5. Try the denied actions → verify they fail
6. Try allowed actions → verify they still work
7. If good: attach to real OU
8. If bad: fix without impacting production
```

## Key Interview Points

1. "Deny-list strategy: allow by default, deny specific bad patterns."
2. "Tiered: root gets universal controls, each OU gets progressively specific."
3. "Test in separate OU before applying to production (SCPs are immediate, no undo)."
4. "Break-glass exclusion: condition excluding specific role from SCP (for emergencies)."
5. "SCP max 5,120 characters: forces concise, focused policies."
