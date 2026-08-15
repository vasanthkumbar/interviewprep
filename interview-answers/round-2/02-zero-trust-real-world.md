# Zero Trust - Real World Implementation

## What It Actually Looks Like in Practice

```
TEXTBOOK ZERO TRUST:
"Every request authenticated, authorized, and encrypted. No implicit trust."

REAL WORLD:
Most companies implement SOME zero trust principles.
Nobody implements ALL of them perfectly.
It's a SPECTRUM, not a binary.
```

---

## What Most Enterprises Actually Do (Honest)

```
FULLY IMPLEMENTED (almost everyone does these):
├── SSO + MFA for humans (no passwords to AWS, federated identity)
├── No long-lived credentials (IAM roles, temp creds, no access keys in code)
├── TLS everywhere (in transit encryption - standard, not optional)
├── Least privilege IAM (scoped policies - not * everywhere)
└── Encrypted at rest (EBS, S3, RDS - default now, easy win)

PARTIALLY IMPLEMENTED (mature companies):
├── Network segmentation (TGW route tables separate prod/dev/PCI)
├── VPC endpoints (private access to AWS services)
├── Private subnets (no direct internet exposure for workloads)
├── Centralized egress with domain filtering
└── Pod-level identity (IRSA - per-service not per-node)

RARELY FULLY IMPLEMENTED (aspirational for most):
├── mTLS between ALL services (Istio/service mesh - complex, operational overhead)
├── East-west inspection ALL traffic (expensive, latency, most skip for non-PCI)
├── Per-request authorization at API level (most do session-based, not per-call)
├── Full microsegmentation (every pod talks only to approved pods - hard to maintain)
└── Real-time continuous verification (re-auth if context changes - very few do this)
```

---

## Implementation at Each Layer

### Layer 1: Identity (Most Impactful - Start Here)

```
WHAT: every call carries proof of identity
HOW:
├── Humans: SSO token from Identity Center (not VPN = trusted)
├── Services: IAM role with STS temp creds (rotate every hour)
├── Pods: IRSA (service account → IAM role, projected token)
├── External APIs: OAuth2 token, validated per request
└── Cross-service: JWT or mTLS cert (service proves who it is)
REAL WORLD: this is where 90% of zero trust VALUE comes from
COST: low (IAM is free, SSO is free, IRSA is free)
```

### Layer 2: Network (Complements Identity)

```
WHAT: network doesn't grant trust, just connectivity
HOW:
├── Being in VPC doesn't mean you can access DB (SG still blocks)
├── Being in same subnet doesn't mean you can call the service (no implicit allow)
├── VPN doesn't mean full access (conditional access policies)
└── Internal traffic still passes through firewall at trust boundaries
REAL WORLD: most companies do this for CROSS-BOUNDARY only
COST: medium (Network Firewall ~$0.40/GB processed + hourly)
```

### Layer 3: Service-to-Service (mTLS / Service Mesh)

```
WHAT: every service proves identity to every other service
HOW:
├── Istio sidecar on every pod
├── Automatic mTLS (cert issued per pod, rotated hourly)
├── Authorization policy: "service-A can call service-B on GET /api/orders"
├── Unknown service → rejected (even if in same namespace)
└── Cert is identity. No cert = no access.
REAL WORLD:
├── Financial services: yes (PCI DSS requires)
├── Big tech: yes (Google BeyondProd, Netflix)
├── Most enterprises: partially (critical path only, not every service)
└── Startups: rarely (overkill at small scale)
COST: high (operational complexity, latency, debugging harder, sidecar resources)
```

### Layer 4: Data (Most Overlooked)

```
WHAT: access to data is verified per request, not per session
HOW:
├── Database: row-level security (user sees only their data)
├── S3: bucket policy + IAM (role can only read specific prefix)
├── Encryption: KMS key policy (only approved roles can decrypt)
├── DynamoDB: condition expressions (can only read own tenant's items)
└── Audit: CloudTrail logs every data access (who read what when)
REAL WORLD: financial/healthcare yes, others partial
COST: low (IAM + KMS policies, just configuration)
```

---

## Is It Followed Everywhere?

```
FULL ZERO TRUST: nobody (Google comes closest with BeyondCorp/BeyondProd)

FINANCIAL SERVICES (banks, payments):
├── High implementation: 70-80% of zero trust principles
├── Driven by: PCI DSS, regulators, risk of breach = billions in fines
├── What they do: mTLS, microsegmentation, per-request auth, audit everything
├── What they skip: some internal non-PCI traffic (cost vs risk decision)
└── Your answer: "We implement zero trust at every trust boundary crossing"

BIG TECH (Google, Netflix, AWS):
├── Highest: 90%+ (they built the concept)
├── Google BeyondCorp: no VPN, every request authenticated at app layer
├── Netflix: service mesh everywhere, per-request auth
└── They have the engineering capacity to maintain it

TYPICAL ENTERPRISE (most companies):
├── Partial: 40-60%
├── What they do: SSO, MFA, IAM roles, private subnets, encryption
├── What they skip: mTLS (too complex), east-west inspection (too expensive)
├── "Zero trust" on slide decks, partially implemented in reality
└── Moving toward it. Multi-year journey.

STARTUPS / SMALL:
├── Minimal: 20-30%
├── What they do: SSO, basic IAM, TLS
├── What they skip: everything else (speed > security at early stage)
└── Will implement as they grow and face compliance requirements
```

---

## Interview Answer

> "Zero Trust is a spectrum, not a switch. In my architecture: identity is verified on every call (SSO, IRSA, short-lived tokens), network never grants implicit trust (SGs + TGW segmentation enforce regardless of location), services authenticate to each other via mTLS on critical paths, and data access is scoped and audited per request.
>
> I'm pragmatic about where to apply full enforcement vs where the cost-benefit doesn't justify it. PCI boundary: full inspection, mTLS mandatory, every call logged. Internal dev services talking to each other within same team: SGs + IRSA is sufficient - adding mTLS there adds complexity without proportional security gain.
>
> The key is: trust boundaries get full zero-trust enforcement. Within a trust boundary, proportional controls based on data sensitivity and blast radius."

---

## Simple Explanation

> "Old model: castle-and-moat. Once inside the walls, you're trusted. Zero Trust: there are no walls. Every room has its own lock. Every person proves who they are at every door."
