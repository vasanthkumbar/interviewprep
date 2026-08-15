# Protocols, Attacks & AWS Security Services

## Protocols - How Data Moves

### Transport Layer
```
TCP (Transmission Control Protocol):
├── Connection-based: 3-way handshake (SYN → SYN-ACK → ACK)
├── Guarantees delivery + order (resends lost packets)
├── Used by: HTTP, HTTPS, SSH, databases, APIs
└── Ports: 80 (HTTP), 443 (HTTPS), 22 (SSH), 5432 (PostgreSQL)

UDP (User Datagram Protocol):
├── Connectionless: no handshake, just send
├── No delivery/order guarantee (fast, lossy)
├── Used by: DNS (53), video streaming, gaming, VoIP
└── 95% of enterprise = TCP. UDP for speed-critical only.
```

### Application Protocols
```
HTTP:  plain text on port 80. Never for production (unencrypted).
HTTPS: HTTP + TLS on port 443. ALL production traffic. Encrypted.
REST:  API style over HTTP. GET/POST/PUT/DELETE. Returns JSON. Most APIs use this.
SOAP:  Old API protocol. XML. Verbose. Legacy (banking, SAP, government).
gRPC:  Fast binary protocol (HTTP/2 + protobuf). Service-to-service. Needs NLB.
WebSocket: Persistent two-way connection. Real-time (chat, live dashboards).
```

### TLS/SNI Key Concept
```
TLS encrypts everything INSIDE the connection.
SNI (Server Name Indication): sent in CLEAR during TLS handshake.
├── Firewall can see DOMAIN (from SNI) even in encrypted traffic
├── Firewall CANNOT see URL path, headers, body (encrypted)
└── This is how Network Firewall does domain filtering without decryption
```

## Attacks

```
DDoS (Distributed Denial of Service):
├── Layer 3/4: flood with SYN/UDP packets → exhaust bandwidth
│   Stopped by: Shield Standard (always-on), NACLs
├── Layer 7: flood with valid HTTP requests → exhaust app resources
│   Stopped by: WAF rate limiting, CloudFront (absorbs at edge)
└── Defense stack: CloudFront + Shield + WAF

SQL Injection:
├── Attacker puts SQL in input: GET /api?id=1;DROP TABLE users
├── Layer 4 can't see it (inside encrypted payload)
├── Stopped by: WAF (pattern match) + app code (parameterized queries)
└── Need BOTH: WAF is first line, app is last line

XSS (Cross-Site Scripting):
├── Attacker injects JavaScript: <script>steal_cookies()</script>
├── Stopped by: WAF + app (escape input) + CSP header + HttpOnly cookies
└── Layer 7 attack

Brute Force:
├── Try thousands of passwords on /login
├── Stopped by: WAF rate limit + account lockout + MFA
└── Each request looks valid. Only volume is suspicious.

Man-in-the-Middle:
├── Attacker reads traffic between client and server
├── Stopped by: TLS/HTTPS (encrypted, attacker sees gibberish)
├── mTLS: both sides verify each other
└── Why HTTPS is mandatory everywhere
```

## AWS Security Services

### Preventive (Stop Before It Happens)
```
WAF:
├── WHERE: CloudFront, ALB, API Gateway
├── INSPECTS: HTTP content (Layer 7)
├── BLOCKS: SQLi, XSS, bots, rate limit, geo-block, bad IPs
├── COST: $5/month + $0.60/M requests
└── ALWAYS on internet-facing ALB/CloudFront

Shield:
├── Standard (free): L3/4 DDoS protection, always-on, every resource
├── Advanced ($3K/month): L7 DDoS, DRT team, cost protection
└── Works with: CloudFront, ALB, NLB, Elastic IP

Network Firewall:
├── WHERE: inspection VPC (traffic routes through it)
├── INSPECTS: IP/port (stateless) + domain/SNI (stateful) + IPS
├── BLOCKS: unapproved egress domains, lateral movement, threats
└── COST: ~$930/month for 1TB traffic
```

### Detective (Find Active Threats)
```
GuardDuty:
├── Monitors: CloudTrail, Flow Logs, DNS, EKS audit, S3 events
├── Finds: compromised instances, stolen creds, crypto mining, port scans,
│   data exfiltration, privilege escalation, malware
├── HOW: ML + threat intel + anomaly detection
├── OUTPUT: findings (low/med/high/critical) → Security Hub → auto-remediate
└── Enable in EVERY account. Always. No exceptions.

Inspector:
├── Scans: EC2, ECR images, Lambda for vulnerabilities (CVEs)
├── Finds: "this has Log4Shell, patch available"
├── Continuous (not one-time)
└── Feeds into Security Hub

Access Analyzer:
├── Finds: resources shared externally (unintended public/cross-account)
├── S3 bucket accessible from another account? Flags it.
├── IAM role assumable by external? Flags it.
├── Also: generates least-privilege policies from CloudTrail
└── Feeds into Security Hub

Macie:
├── Discovers: PII in S3 (credit cards, SSNs, names, addresses)
├── Uses: ML + pattern matching
├── WHEN: GDPR/PCI compliance (know where sensitive data lives)
└── Feeds into Security Hub
```

### Compliance (Is It Configured Correctly?)
```
Config:
├── Records: every resource config change
├── Rules: "is S3 public? is EBS encrypted? is MFA enabled?"
├── Auto-remediation: rule fails → Lambda fixes it
├── NOT threat detection. IS compliance checking.
└── Feeds into Security Hub

Security Hub:
├── CENTRAL DASHBOARD aggregating ALL findings
├── Inputs: GuardDuty + Inspector + Config + Access Analyzer + Macie + third-party
├── Standards: CIS Benchmark, PCI DSS, AWS Best Practices
├── Multi-account: all accounts → one Security Hub (audit account)
└── Output: prioritized findings, compliance scores, automation triggers
```

### Audit (Who Did What)
```
CloudTrail:
├── Records: EVERY API call (who, what, when, from where)
├── Example: "vasanth via admin-role called TerminateInstances from IP 1.2.3.4 at 14:23"
├── Organization trail: all accounts, all regions, one S3 bucket (immutable)
├── Query with: Athena (SQL on CloudTrail logs)
└── Always on. Every account. Non-negotiable.
```

### IDS vs IPS
```
IDS (Intrusion Detection System):
├── PASSIVE: monitors, detects, alerts. Doesn't block.
├── Example: GuardDuty (finds threats, tells you about them)
└── Security camera: records the robbery, doesn't stop it.

IPS (Intrusion Prevention System):
├── ACTIVE: monitors, detects, BLOCKS inline.
├── Example: Network Firewall in drop mode, Palo Alto inline
└── Security guard: sees AND stops.

AWS Network Firewall: has both modes per rule (alert or drop).
```

## How It All Connects
```
INTERNET → CloudFront (DDoS absorbed, Shield) → WAF (L7 attacks blocked)
→ ALB (TLS terminated, routes by path) → Security Group (L4: port check)
→ Pod (IRSA for AWS access, JWT for user identity)
→ Pod calls external (→ TGW → Network Firewall IPS → NAT → internet)
→ Pod calls DB (→ SG allows only from app-SG, encrypted at rest + in transit)

MEANWHILE (detection):
├── CloudTrail: every API call logged
├── GuardDuty: analyzing for threats
├── Config: checking compliance rules
├── Inspector: scanning for vulnerabilities
├── Access Analyzer: finding external access
├── ALL → Security Hub → EventBridge → auto-remediate or alert
└── VPC Flow Logs: every network connection recorded
```

## Quick Reference Table
```
TERM              LAYER    WHAT IT DOES                          PREVENTS/DETECTS
TCP               4        Reliable delivery                     -
UDP               4        Fast unreliable delivery              -
HTTPS/TLS         6+7      Encrypts traffic                     MitM, eavesdropping
REST              7        API style over HTTP                   -
SOAP              7        Old API protocol (XML)                -
gRPC              7        Fast binary service-to-service        -
WAF               7        Inspects HTTP, blocks attacks         SQLi, XSS, DDoS L7
Shield            3/4      DDoS protection                      Network floods
GuardDuty         -        Threat detection                     Compromised creds, mining
Security Hub      -        Aggregates all findings              -
Config            -        Compliance checking                  Misconfigured resources
Inspector         -        Vulnerability scanning               CVEs
Access Analyzer   -        External access detection            Unintended public access
Macie             -        PII detection in S3                  Data exposure
CloudTrail        -        API audit logging                    -
IDS               3/4/7    Detect threats (passive)             Alerts
IPS               3/4/7    Block threats (active)               Stops intrusion
Network Firewall  3/4/7    Domain filter + IPS                  Egress control, threats
Security Group    4        Port/IP per instance                 Unauthorized access
NACL              3/4      Port/IP per subnet (stateless)       Unauthorized access
```
