# Security Fundamentals (Complete - 13 Basics + Glossary)

## 1. Encryption (At Rest + In Transit)

**At rest:** data stored encrypted. Steal the disk = gibberish without the key.
- KMS manages keys. CMK (customer-managed) for control. SCP enforces encryption.

**In transit:** data moving encrypted.
- TLS (HTTPS): browser→ALB, pod→DB, service→service
- mTLS: BOTH sides verify (Istio between pods)

**Rule:** encrypt everything, everywhere. No exceptions.

---

## 2. Authentication vs Authorization

**AuthN (WHO):** prove identity. Password+MFA, OAuth token, SAML, certificate, IAM role.
**AuthZ (WHAT):** check permissions. IAM policies, SGs, RBAC, resource policies.

Happens in order: authenticate FIRST, then authorize.

**Rule:** authenticate everything. Authorize with least privilege.

---

## 3. Least Privilege

Give minimum permissions needed. Nothing extra.
- Pod reads S3: only `s3:GetObject` on THAT bucket. Not `s3:*` on `*`.
- Credentials stolen? Damage limited to what that role can do.

**Rule:** start with zero. Add only what's needed. Never `*` in production.

---

## 4. Defense in Depth

Multiple independent layers. Each assumes the one above failed.
- WAF → SG → IAM → encryption. Attacker must bypass ALL.
- No single control is perfect. Layer them.

**Rule:** never rely on one control. Assume each will fail individually.

---

## 5. Secrets Management

Passwords, API keys, tokens - stored securely.
- Wrong: in code, env vars, Git, Slack
- Right: Secrets Manager, runtime access, auto-rotation 30 days

**Rule:** if you can grep your codebase and find a password, you've failed.

---

## 6. Network Segmentation

Split network into isolated zones. Control boundaries.
- VPCs per workload (prod ≠ dev ≠ PCI)
- Private subnets only. No IGW on workload VPCs.
- TGW route tables: no route = unreachable
- SGs reference-based: App-SG allows from ALB-SG only

**Rule:** no flat networks. Segment by sensitivity. No route = best firewall.

---

## 7. Logging & Audit Trail

Record everything. WHO did WHAT, WHEN, from WHERE.
- CloudTrail: every API call. Org-wide. Immutable.
- VPC Flow Logs: every network connection.
- DNS query logs: what domains resolved (detect C&C).
- Store in Log Archive account. Nobody can delete.

**Rule:** log everything. Store immutably. Never give permission to delete logs.

---

## 8. Threat Detection

Automated watching for active threats.
- GuardDuty: ML analyzing CloudTrail, Flow Logs, DNS. Finds compromised instances, stolen creds, mining.
- Security Hub: aggregates ALL findings. One dashboard.
- Config: continuous compliance (is S3 public? is EBS encrypted?).
- Inspector: vulnerability scanning (CVEs).
- Access Analyzer: unintended external access.

**Rule:** GuardDuty in every account. Non-negotiable. Detect in minutes, not quarters.

---

## 9. Patch Management

Keep software up to date. Known CVE = open door.
- OS: SSM Patch Manager automated.
- Containers: scan ECR on push. Block critical CVEs.
- Dependencies: Dependabot/Snyk in CI. Fail build on critical.
- Patch within: 14 days critical, 30 days high.

**Rule:** automate patching. Scan continuously. Block unpatched from production.

---

## 10. Shared Responsibility Model

AWS secures the cloud. You secure what's IN the cloud.
- AWS: physical, hardware, hypervisor, managed service engines
- You: IAM, encryption config, network config, patching (EC2), app code, firewall rules

**Rule:** if it's a configuration decision, it's YOUR responsibility.

---

## 11. Zero Trust

Never trust by default. Even internal traffic.
- Being in VPC doesn't grant access (SG still blocks)
- Being on VPN doesn't mean full access (conditional access)
- Services must prove identity (mTLS)
- Outbound filtered (can't call unapproved domains)
- Short-lived credentials (expire, must re-verify)

**Rule:** no implicit trust from network location. Verify always. Trust never.

---

## 12. Traffic Directions (North-South, East-West)

```
NORTH-SOUTH: external ↔ internal (user requests in, API calls out)
├── Inbound: CloudFront → WAF → Shield → ALB
├── Outbound: Network Firewall → NAT
└── Everyone secures this (obvious boundary)

EAST-WEST: internal ↔ internal (service to service, VPC to VPC)
├── SGs, mTLS, Network Firewall at trust boundaries, TGW segmentation
├── Often NEGLECTED ("internal = safe" wrong thinking)
└── Most breaches: enter north-south, damage via east-west (lateral movement)

ZERO TRUST says: east-west needs SAME scrutiny as north-south.
```

---

## 13. Microsegmentation

Security controls at INDIVIDUAL workload/pod level (not just VPC/subnet).
- Security Groups: per-instance/pod
- Kubernetes Network Policies: per-pod ingress/egress rules
- Istio Authorization Policies: per-service, per-method, per-path

```
Traditional: "VPC A can reach VPC B" (thousands of services open to each other)
Micro: "this instance can reach this instance on this port only"

ZERO TRUST = philosophy (trust nothing, verify everything)
MICROSEGMENTATION = technique (enforce at individual workload level)
Both needed. Microseg alone isn't enough. Also need identity, encryption, least privilege.
```

### Example: 3 EC2 Instances, Same VPC, Same Subnet

```
├── web-server (10.0.1.10)
├── app-server (10.0.1.11)
├── database (10.0.1.12)

WITHOUT MICROSEGMENTATION:
├── All 3 in same subnet, same NACL, same route table
├── Any can talk to any (flat network)
├── Attacker gets into web-server → finds database → connects directly
└── Game over.

WITH MICROSEGMENTATION (Security Groups):
├── web-SG: allows inbound 443 from ALB-SG only. Nothing else.
├── app-SG: allows inbound 8080 from web-SG only. Nothing else.
├── db-SG: allows inbound 5432 from app-SG only. Nothing else.
│
├── Attacker on web-server → tries database:5432 → BLOCKED
│   (db-SG allows from app-SG only, not web-SG)
├── Attacker on web-server → tries app-server:22 → BLOCKED
│   (app-SG allows 8080 from web-SG only, not port 22)
├── Only valid path: web → app (8080) → db (5432). Can't skip tiers.
└── Same subnet. Still blocked. Per-resource control.

KEY POINT:
├── Same VPC, same subnet, same network
├── But each instance has its OWN rules on who can reach it
├── Network location doesn't grant access
└── Must be explicitly allowed per instance/pod. Default: deny.
```

**Rule:** blast radius = one instance. Not one VPC. Not one subnet. ONE INSTANCE.

SCENARIO: 3 pods in same VPC, same subnet, same namespace.

├── payments-pod (10.0.1.10)
├── users-pod (10.0.1.11)
├── analytics-pod (10.0.1.12)

WITHOUT MICROSEGMENTATION:
├── All 3 can talk to each other freely (same subnet, no restrictions)
├── Attacker compromises analytics-pod → can reach payments-pod → steal card data
└── Flat. Open. Lateral movement easy.

WITH MICROSEGMENTATION:
├── Kubernetes Network Policy:
│   payments-pod: ingress ONLY from checkout-pod on port 8080. Deny all else.
│   users-pod: ingress ONLY from payments-pod and auth-pod. Deny all else.
│   analytics-pod: ingress ONLY from event-collector. Cannot reach payments or users.
│
├── Attacker compromises analytics-pod → tries to reach payments-pod → BLOCKED
├── Same subnet. Same VPC. Still blocked. Policy enforced at pod level.
└── Blast radius: analytics only. Can't move anywhere.

THAT'S IT:
├── Same network, same subnet, same VPC
├── But each pod has its OWN rules on who can talk to it
├── Network location doesn't grant access
└── Must be explicitly allowed per pod. Default: deny everything.

SCENARIO: 3 EC2 instances in same VPC, same subnet.

├── web-server (10.0.1.10)
├── app-server (10.0.1.11)
├── database (10.0.1.12)

WITHOUT MICROSEGMENTATION:
├── All 3 in same subnet, same NACL, same route table
├── Any can talk to any (flat network)
├── Attacker gets into web-server → scans → finds database → connects directly
└── Game over. Flat = easy lateral movement.

WITH MICROSEGMENTATION (Security Groups):
├── web-SG: allows inbound 443 from ALB-SG only. Nothing else.
├── app-SG: allows inbound 8080 from web-SG only. Nothing else.
├── db-SG: allows inbound 5432 from app-SG only. Nothing else.
│
├── Attacker on web-server → tries to reach database:5432 → BLOCKED
│   (db-SG only allows from app-SG, not web-SG)
├── Attacker on web-server → tries to reach app-server:22 → BLOCKED
│   (app-SG only allows 8080 from web-SG, not 22)
├── Only valid path: web → app (port 8080) → db (port 5432)
└── Even though they're in SAME SUBNET, can't skip tiers.

REAL WORLD ANALOGY-FREE:
├── Same building, same floor, same hallway
├── But each room has its own lock
├── Room key for room A doesn't open room B
├── Must go: reception → office → vault. Can't skip to vault directly.
└── That's microsegmentation. Per-resource access control. Not per-network.

---

## Security Glossary (Must-Know Terms)

### Architecture / Strategy
```
Zero Trust          Never trust, always verify
Defense in Depth    Multiple layers, each assumes others failed
Least Privilege     Minimum access needed
Shared Responsibility  AWS secures cloud, you secure IN cloud
Microsegmentation   Per-workload access controls
Separation of Duties   No single person does everything critical
```

### Network
```
North-South     External ↔ internal traffic
East-West       Internal ↔ internal traffic
Perimeter       Boundary between trusted/untrusted (old thinking)
DMZ             Semi-trusted zone (legacy concept)
Bastion         Entry to private network (replaced by SSM)
Air Gap         Physically disconnected (military/classified)
```

### Threats
```
Lateral Movement      Attacker moves sideways inside after entry
Privilege Escalation  Attacker gains higher permissions
Data Exfiltration     Stealing data out of network
Supply Chain Attack   Compromised dependency (SolarWinds, Log4Shell)
Insider Threat        Malicious/negligent employee
Social Engineering    Tricking humans (phishing)
Credential Stuffing   Trying leaked passwords from other sites
```

### Control Types
```
Preventive      Stop it happening (SCP, SG, WAF, encryption)
Detective       Find it after (GuardDuty, Config, Flow Logs)
Corrective      Fix automatically (auto-remediation Lambda)
Compensating    Alternative when primary isn't possible (extra logging)
Deterrent       Discourage attempts (audit trails, legal warnings)
```

### Compliance
```
PCI DSS     Payment card data (credit cards)
SOC 2       Trust, availability, security (service orgs)
GDPR        EU data privacy (erasure, consent, residency)
HIPAA       Healthcare data (US)
ISO 27001   Info security management (certification)
CIS Benchmarks  Hardening standards (specific config rules)
```

### Identity
```
Federation      Trust external IdP (Entra/Okta authenticates, you accept)
SSO             Single sign-on (login once, access many)
RBAC            Role-based access (assign roles with permissions)
ABAC            Attribute-based (tag: team=payments → access payments resources)
PAM             Privileged access management (extra controls for admin)
Break-glass     Emergency access bypassing normal controls (heavily audited)
```

### Encryption
```
Envelope Encryption  Data key encrypts data, CMK encrypts data key
Key Rotation         Periodically change keys (annual CMK, 30 days secrets)
HSM                  Hardware security module (tamper-resistant)
PKI                  Public key infrastructure (CAs, certs, trust chains)
Signing              Prove data not tampered (JWT signature, code signing)
Hashing              One-way (passwords stored as hash, can't reverse)
```

### Operations
```
SIEM        Security info + event management (aggregate, correlate)
SOAR        Security orchestration + auto response
SOC         Security operations center (24/7 team)
MTTR        Mean time to recover
MTTD        Mean time to detect
IOC         Indicator of compromise (suspicious IP, malware hash)
Forensics   Post-breach investigation
```

---

## Interview Must-Know (Cold)

```
├── Zero Trust + Microsegmentation + Defense in Depth (philosophy)
├── North-South + East-West (traffic + zero trust applied)
├── Preventive / Detective / Corrective (control types)
├── Lateral Movement + Data Exfiltration (threats you design against)
├── Least Privilege + Separation of Duties (principles)
├── RBAC vs ABAC (access control models)
├── Envelope Encryption (KMS mechanism)
├── Federation + SSO (identity)
└── PCI + SOC2 (compliance for financial services)
```
