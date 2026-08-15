# TLS Certificates (ACM, Trust Stores, Validation, RDS Rotation)

## TLS Termination at ALB - Why

```
ALB is Layer 7. It NEEDS to decrypt to do its job:
├── Can't route by path (/api vs /web) without reading URL (encrypted)
├── Can't attach WAF (WAF reads HTTP body - encrypted)
├── Can't add headers (X-Forwarded-For)
├── Can't do health checks on HTTP path
├── Can't do authentication (OIDC at ALB)
└── Without TLS termination: ALB is just a TCP passthrough (= NLB)

AFTER ALB (backend traffic):
├── Non-PCI: HTTP inside VPC (SG isolation is enough, most common)
├── PCI: re-encrypt HTTPS to backend (ALB → HTTPS → Pod/EC2)
├── Kubernetes: Istio mTLS handles pod-to-pod encryption anyway
└── Trade-off: compliance requirement vs simplicity
```

## ACM (AWS Certificate Manager) - Complete Flow

### Step 1: Request Certificate
```
AWS Console → ACM → Request Certificate
├── Domain: payments.company.com (or *.company.com wildcard)
├── Validation: DNS (recommended)
├── ACM generates: CNAME record to prove domain ownership
│   Name:  _abc123.payments.company.com
│   Value: _xyz789.acm-validations.aws
└── Status: PENDING_VALIDATION
```

### Step 2: Validate Domain
```
Add CNAME to Route53 (or your DNS provider):
├── _abc123.payments.company.com → _xyz789.acm-validations.aws
├── ACM checks: CNAME exists? → YES → VALIDATED
├── Status: ISSUED
├── ARN: arn:aws:acm:eu-west-1:123456789012:certificate/abc-def-123
└── NEVER delete this CNAME (needed for auto-renewal)
```

### Step 3: Attach to ALB
```
ALB HTTPS Listener:
├── Port: 443
├── Certificate: arn:aws:acm:...:certificate/abc-def-123
├── Security policy: TLSv1.2 minimum
├── Default action: forward to target group
└── ALB now handles TLS using this cert
```

### Step 4: Point DNS to ALB
```
Route53: payments.company.com → A record (Alias) → ALB DNS name
Now: users type https://payments.company.com → reaches ALB
```

### Step 5: TLS Handshake (Every Request)
```
1. Browser connects to ALB port 443
2. Browser sends ClientHello (TLS version, ciphers, SNI=payments.company.com)
3. ALB sends ServerHello + CERTIFICATE:
   ├── Subject: payments.company.com
   ├── Issuer: Amazon
   ├── Public key + Signature (Amazon CA signed it)
4. Browser validates (see below)
5. Key exchange → encrypted tunnel established
6. All traffic encrypted from here
```

### Where Cert Is Stored
```
IN ACM (AWS-managed):
├── Public cert: visible to you
├── Private key: AWS HSM (hardware security module) - NEVER exportable
├── Only accessible BY: ALB, CloudFront, API Gateway, NLB (AWS services)
├── NOT in: S3, Secrets Manager, EC2, anywhere you can download it
└── That's WHY you can't put ACM certs on EC2 directly

Multiple certs on one ALB:
├── ALB uses SNI to pick correct cert per request
├── Browser says "I want api.company.com" → ALB uses that cert
└── Wildcard *.company.com covers all subdomains with one cert
```

### Auto-Renewal
```
├── Cert valid: 13 months
├── At 60 days before expiry: ACM checks DNS validation CNAME still exists
│   ├── Still there → renewed automatically → ALB picks up new cert → zero downtime
│   └── Deleted → renewal FAILS → cert expires → SITE DOWN
├── You do: NOTHING. Ever. Just don't delete the CNAME.
└── Cost: $0 (public certs are free)
```

## Where ACM Attaches
```
SERVICE              WHY                              EXAMPLE
ALB                  HTTPS listener                   *.company.com on 443
CloudFront           HTTPS at edge                    cdn.company.com (must be us-east-1)
API Gateway          Custom domain HTTPS              api.company.com
NLB (TLS listener)   TLS termination at L4            tcp.company.com
```

## Where ACM Does NOT Work
```
CAN'T use on: EC2, containers, on-prem (private key not exportable)
FOR THESE use: ACM Private CA ($400/month), Let's Encrypt, self-signed, Istio CA
```

## Browser Certificate Validation

### What Browser Already Has (Trust Store)
```
Every browser ships with ~100-150 trusted root CAs pre-installed:
├── Amazon, DigiCert, Let's Encrypt, Google, Microsoft...
├── Pre-installed in OS/browser (not downloaded by user)
├── Each CA's public key is in this store
├── Browser trusts: "any cert signed by these CAs is legitimate"
└── Amazon CA: already in every trust store → ACM certs trusted globally
```

### Validation Steps (ALL Must Pass)
```
1. DOMAIN MATCH: cert says payments.company.com, connecting to payments.company.com ✅
2. NOT EXPIRED: current date within cert validity period ✅
3. TRUSTED ISSUER: cert signed by Amazon CA → Amazon in trust store → trusted ✅
4. NOT REVOKED: check CRL/OCSP → not on revoked list ✅

ALL 4 PASS → padlock 🔒 → connection proceeds
ANY FAIL → "Your connection is not private" error
```

### Trust Chain
```
Amazon ROOT CA (in browser trust store)
  └── Signs → Amazon INTERMEDIATE CA
       └── Signs → YOUR cert (payments.company.com)

Browser follows chain UP to trusted root:
"I trust Amazon Root CA (in my store)"
"Root signed intermediate" (verify ✅)
"Intermediate signed this cert" (verify ✅)
"Therefore: legitimate. Trust this connection."
```

### App (Not Browser) Calling HTTPS
```
Same validation. Different trust store location:
├── Python: certifi package (bundled CA list)
├── Java: cacerts keystore ($JAVA_HOME/lib/security/cacerts)
├── Node.js: OS trust store
├── Linux: /etc/ssl/certs/
├── ALL include Amazon CA → ACM certs trusted automatically
└── Developer writes: requests.get("https://...") → JUST WORKS. No cert config.
```

### Self-Signed Certs (Why Warnings)
```
Self-signed: YOU created it, YOU signed it
Browser: "who signed this? You? Not in my trust store." → WARNING ⚠️
Encryption still works. But identity not verified.
Use for: dev/test only. Never internet-facing production.
```

## RDS Certificate Rotation (What You Did)

```
WHY NEEDED:
├── RDS uses Amazon's PRIVATE RDS-specific CA (not public CA)
├── This CA is NOT in OS trust stores by default
├── When CA expires → apps with SSL verification → connection fails
├── AWS updates CA periodically: rds-ca-2019 → rds-ca-rsa2048-g1
└── YOU must: update RDS instance + update app trust bundle

WHAT YOU DID:
├── Step 1: modify-db-instance → switch to new CA (brief restart/failover)
├── Step 2: update app's CA bundle (global-bundle.pem from AWS)
├── Step 3: verify connections work with new cert
└── This is manual because RDS CA is PRIVATE (not in global trust stores)

WHY RDS IS DIFFERENT FROM ALB:
├── ALB + ACM: uses Amazon PUBLIC CA (in every trust store) → auto-renews → zero action
├── RDS: uses Amazon PRIVATE RDS CA (not in trust stores) → manual update required
└── App explicitly references RDS CA bundle → when CA changes → bundle must update

CONNECTION STRING:
postgresql://user:pass@my-db.region.rds.amazonaws.com:5432/mydb
  ?sslmode=verify-full
  &sslrootcert=/app/certs/global-bundle.pem   ← points to RDS CA bundle

INTERVIEW CONTEXT:
"I've done RDS CA rotations across the fleet - coordinating instance-level 
CA updates with app trust store changes during maintenance windows with 
Multi-AZ failover. We now bake the combined CA bundle into base container 
images so future rotations only need the instance-side change."
```

## ACM Private CA (Enterprise)
```
ACM PUBLIC (free):
├── For PUBLIC domains (company.com)
├── Must prove ownership (DNS validation)
├── Only attaches to AWS services (can't export)
└── Free. Auto-renews.

ACM PRIVATE CA ($400/month):
├── For INTERNAL domains (service.internal, pod names)
├── No domain proof needed (your own CA)
├── CAN export certs (put on EC2, containers, on-prem)
├── Use for: backend re-encryption, hybrid, IoT devices
└── Expensive. Only when ACM public can't attach to the target.
```

## Summary
```
INTERNET-FACING: ACM public cert → ALB/CloudFront (free, auto-renew, zero management)
INTERNAL (mesh): Istio CA → sidecars (automatic mTLS, hourly rotation)
INTERNAL (EC2/on-prem): ACM Private CA or self-signed
RDS: AWS RDS private CA → manual rotation when CA changes
APP DEVELOPERS: do nothing. Trust stores are pre-installed. HTTPS just works.
```
