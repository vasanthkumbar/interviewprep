# Network Segmentation - Scenarios

## Scenario 1: PCI Auditor Asks "How Is CDE Segmented?"

> "PCI QSA asks: prove that your cardholder data environment is network-segmented from non-PCI systems. What evidence do you show?"

**Answer:**
```
Evidence (in this order):

1. TGW Route Tables (primary control):
   Export RT-PCI: shows ONLY routes to other PCI VPCs + PCI on-prem
   Export RT-Standard: shows NO routes to PCI CIDRs
   → "There is no network path between PCI and non-PCI"

2. Network Firewall Deny Logs:
   Show: any attempts from non-PCI → PCI result in DROP
   → "Even if route existed, firewall blocks cross-boundary traffic"

3. Security Groups:
   PCI instances: inbound allows ONLY PCI CIDRs
   → "Instance-level control as defense in depth"

4. VPC Flow Logs:
   Query: source=non-PCI, dest=PCI → zero records
   → "No traffic has ever crossed the boundary"

5. Penetration Test Results:
   From non-PCI instance: attempted to reach PCI → all blocked
   → "Tested and confirmed by independent assessor"

QSA response: "Five independent layers of evidence. Well-segmented."
```

## Scenario 2: New Service Needs Access to Both PCI and Non-PCI

> "A reporting service needs to read data from PCI databases AND non-PCI analytics. It crosses the boundary. How do you handle this?"

**Answer:**
```
This service IS in PCI scope (it touches cardholder data).

Options:

Option 1: Put reporting service IN the PCI zone
├── Reporting VPC: associated to RT-PCI
├── Can reach PCI databases natively
├── For analytics data: expose analytics via PrivateLink INTO PCI zone
│   (analytics data crosses into PCI, not the other way)
├── Reporting service subject to PCI controls
└── Pro: simple. Con: more resources in PCI scope.

Option 2: Data extraction (PCI → sanitized → non-PCI)
├── ETL runs IN PCI zone: reads card data, strips/masks PII
├── Outputs sanitized data (no cardholder data) to non-PCI S3
├── Reporting service reads sanitized data (stays non-PCI)
├── Pro: reporting service NOT in PCI scope
└── Con: ETL complexity, potential data delay

Recommendation: Option 2 if feasible (minimize PCI scope).
Option 1 if reporting truly needs raw cardholder data.

Key: NEVER put a non-PCI service in a position to access PCI data without making it PCI-scoped.
```

## Scenario 3: Developer Accidentally Deployed to PCI Account

> "A developer's CI/CD pipeline deployed a non-PCI service into a PCI account. The PCI RT now has a route to this service. What's the risk and fix?"

**Answer:**
```
Risk: PCI audit scope expanded. Non-PCI service now in CDE.
If auditor finds it: "your CDE includes uncontrolled resources" = finding.

Immediate:
├── Remove the service from PCI account (terraform destroy or manual)
├── Verify: TGW routes return to correct state
├── Verify: no data was exchanged (check VPC Flow Logs)
└── Document: incident report for audit trail

Root cause: pipeline had access to deploy to PCI account
Fix:
├── IAM: pipeline role scoped to specific NON-PCI accounts only
├── SCP on PCI OU: deny deploy actions from CI/CD role in non-PCI account
├── Pipeline: explicit account allow-list (never deploy where not permitted)
└── Test: try deploying to PCI account → should fail (validate guardrail)

Prevention:
├── Separate deployment roles per environment (prod-deploy, pci-deploy)
├── PCI deployment requires additional approval gate
└── Alert: CloudTrail alarm on resource creation in PCI accounts from unexpected principals
```

## Scenario 4: Microsegmentation Within PCI Zone

> "You have 3 services in PCI: tokenization, processing, and settlement. Auditor asks: can processing access settlement directly? Should it?"

**Answer:**
```
Principle: even WITHIN PCI, minimize allowed communication paths.

Current: all 3 in PCI zone, can all reach each other (flat within zone).
Better: microsegmentation even within PCI.

Implementation:
├── Security Groups (primary microseg within VPC):
│   ├── tokenization-sg: allows inbound only from processing-sg on port 443
│   ├── processing-sg: allows inbound from gateway-sg, outbound to tokenization + settlement
│   └── settlement-sg: allows inbound only from processing-sg on port 443
│
├── Result: tokenization → settlement BLOCKED (no SG rule)
│   Only processing can reach both (it orchestrates)
│
├── Alternatively (if separate VPCs):
│   ├── Separate TGW routes: tokenization → processing allowed, tokenization → settlement blocked
│   └── Network Firewall rule: only allow specific 5-tuple flows

Evidence for auditor:
├── "Processing is the only service that can reach settlement"
├── "Tokenization cannot directly reach settlement - must go through processing"
└── "This limits blast radius: compromise of tokenization doesn't directly expose settlement"
```

## Scenario 5: HIPAA Workload Needs Internet for OS Patches

> "HIPAA VPC has no internet route (compliance). But instances need OS security patches. How do you provide updates without internet access?"

**Answer:**
```
Options (no direct internet):

Option 1: SSM Patch Manager via VPC Endpoints
├── SSM Patch Manager patches instances
├── Patch repository: AWS-provided (via SSM endpoint)
├── VPC endpoints needed: ssm, ssmmessages, ec2messages, s3 (for patches)
├── All traffic stays private (endpoint → AWS backbone → patch repo)
└── Pro: fully private, managed, auditable

Option 2: Private patch repository
├── WSUS (Windows) or yum mirror (Linux) in shared services VPC
├── HIPAA VPC route to shared services via TGW
├── Patches downloaded centrally, served internally
└── Pro: no AWS endpoint needed. Con: you manage the repo.

Option 3: Egress with strict domain filtering (if allowed by compliance)
├── Route 0.0.0.0/0 → TGW → Firewall → egress VPC → internet
├── Network Firewall: allow ONLY patch domains (*.amazonaws.com, *.ubuntu.com)
├── All other domains: BLOCKED
├── Pro: simple. Con: traffic technically leaves to internet (may not satisfy auditor)

Recommendation: Option 1 (SSM + VPC endpoints). Fully private. 
Auditor-friendly: "no internet route in HIPAA VPC, patches delivered via private AWS endpoints."
```
