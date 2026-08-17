# TLS & mTLS (Transport Layer Security)

## What It Is

```
TLS = encryption for data IN TRANSIT (moving between two points).
KMS = encryption for data AT REST (stored on disk).
Different problems. Different solutions.

HTTP  = plain text communication (readable by anyone)
TLS   = encryption layer (makes anything unreadable)
HTTPS = HTTP wrapped inside TLS. That's it.

Port 80:  HTTP (no TLS)
Port 443: HTTPS (HTTP + TLS)
```

## How a Connection Is Established

```
TWO HANDSHAKES, THEN DATA:

1. TCP 3-way handshake (Layer 4) - establishes CONNECTION:
   ├── SYN →
   ├── ← SYN-ACK
   ├── ACK →
   └── Raw connection exists. Unencrypted.

2. TLS handshake (Layer 6) - establishes ENCRYPTION:
   ├── ClientHello → (I support TLS 1.3, these ciphers, SNI=payments.company.com)
   ├── ← ServerHello + Certificate (I choose TLS 1.3, AES-256, here's my cert)
   ├── Client verifies cert (trusted CA? domain match? not expired?)
   ├── Key exchange (Diffie-Hellman → both derive same session key)
   └── Encrypted channel established.

3. Data transmission:
   └── HTTP request/response flows inside the encrypted tunnel.

ORDER: TCP (connect) → TLS (encrypt) → HTTP (communicate)

NOTE: "3-way handshake" = TCP only. Don't call TLS handshake a 3-way handshake.
```

## SNI (Server Name Indication)

```
PROBLEM: one ALB (one IP) hosts multiple domains. Each has its own cert.
Client connects → server needs to know WHICH cert to present.
But encryption hasn't started yet (can't read HTTP Host header).

SOLUTION: client sends domain name in plain text DURING TLS handshake.

├── ClientHello includes: SNI = "payments.company.com"
├── Sent BEFORE encryption starts (plain text, visible on network)
├── Server reads SNI → picks correct certificate → continues handshake
└── After handshake: everything else encrypted. Only SNI was visible.

WHO USES SNI:
├── ALB: picks correct cert from multiple attached certs
├── CloudFront: picks correct distribution
├── Network Firewall: reads SNI → allows/blocks by domain
│   (can block "evil.com" even on HTTPS because SNI is visible)
└── Every HTTPS connection includes SNI

WHY PLAIN TEXT:
├── Chicken-and-egg: can't encrypt until handshake completes
├── Handshake needs SNI to pick cert
├── So SNI must be unencrypted
└── Result: domain visible, everything else hidden
```

## What's Visible vs Hidden in TLS

```
VISIBLE (anyone on network):
├── IP addresses (source, destination)
├── Port (443)
├── SNI: which domain (payments.company.com)
├── Packet sizes and timing
└── That a connection exists

HIDDEN (encrypted):
├── URL path (/api/v1/payments?amount=500)
├── HTTP headers (Authorization, cookies)
├── Request/response body
└── Everything meaningful

THAT'S WHY:
├── Network Firewall: blocks by domain (sees SNI) but can't see URL/body
├── WAF at ALB: sees everything (ALB terminates TLS, decrypts)
├── GWLB + Palo Alto: can decrypt TLS to see everything (TLS inspection)
└── Different visibility depending on position in the chain
```

## TLS Versions

```
TLS 1.0, 1.1: DEPRECATED. Insecure. Block them.
TLS 1.2: current standard. Safe. Widely supported.
TLS 1.3: newest. Faster (1 round trip vs 2). More secure. Preferred.

Enterprise standard: minimum TLS 1.2. Set on ALB security policy.
```

## TLS Termination (Where Decryption Happens)

```
TERMINATE AT ALB (most common):
├── ALB decrypts → reads HTTP → routes/WAF/inspects → forwards to backend
├── Required for: path routing, WAF, Layer 7 features
└── Backend receives HTTP (or re-encrypted HTTPS for PCI)

TERMINATE AT POD (TLS passthrough via NLB):
├── NLB forwards encrypted traffic directly to pod
├── Pod decrypts (pod has the cert)
├── NLB can't inspect (encrypted passing through)
└── Used for: end-to-end encryption, non-HTTP

TERMINATE AT CLOUDFRONT:
├── CloudFront decrypts at edge → cache → re-encrypts to ALB
├── Two TLS connections: user↔CloudFront + CloudFront↔ALB
└── Each segment independently encrypted
```

## TLS vs mTLS

```
TLS (normal - one-way verification):
├── CLIENT verifies SERVER: "is this really payments.company.com?"
├── Server does NOT verify client (anyone can connect)
├── One-way trust.
└── Used for: browser to website, app to external API

mTLS (mutual - two-way verification):
├── CLIENT verifies SERVER (same as TLS)
├── SERVER ALSO verifies CLIENT: "prove you're payments-service"
├── Client must present valid cert. No cert = REJECTED.
├── Two-way trust. Both prove identity.
└── Used for: service-to-service, Istio, zero trust internal

mTLS = same TLS handshake + one extra step (server checks client cert).
Same encryption, same speed after handshake. Just both sides verified.
```

## mTLS with Istio (Where TLS Terminates)

```
TLS terminates at the SIDECAR PROXY (Envoy), NOT at your app.

POD A                                    POD B
┌───────────────┐                    ┌───────────────┐
│ App (HTTP)    │                    │ App (HTTP)    │
│   port 8080   │                    │   port 8080   │
│       │       │                    │       ▲       │
│       ▼       │                    │       │       │
│ Envoy sidecar │ ──── mTLS ─────── │ Envoy sidecar │
└───────────────┘    encrypted       └───────────────┘

├── App (Pod A): sends plain HTTP to localhost → Envoy intercepts
├── Envoy (Pod A): encrypts with mTLS → sends over network
├── Envoy (Pod B): receives → verifies client cert → decrypts
├── App (Pod B): receives plain HTTP from Envoy
└── Apps speak HTTP always. Envoys handle all TLS. Apps don't know.

WITHOUT ISTIO: your app code handles certs + TLS itself (more work, more code).
WITH ISTIO: sidecar does everything. Zero app change. Zero cert management in code.
```

## Where TLS Is Used (Everywhere)

```
├── Browser → CloudFront (HTTPS)
├── CloudFront → ALB (HTTPS)
├── ALB → Pod (HTTP or HTTPS depending on compliance)
├── Pod → RDS (TLS - sslmode=require in connection string)
├── Pod → Redis (in-transit encryption enabled on ElastiCache)
├── Pod → S3 (HTTPS - SDK uses TLS by default)
├── Pod → external API (HTTPS - Stripe, GitHub)
├── Pod → Pod via Istio (mTLS)
└── Every network connection. No exceptions in production.
```

## Certificate (How Server Proves Identity)

```
TLS CERTIFICATE = server's ID card
├── Contains: domain name, public key, issuer (CA), expiry
├── Signed by: Certificate Authority (Amazon, DigiCert, Let's Encrypt)
├── Client validates: domain match? expired? trusted CA? revoked?
├── Valid → connection proceeds. Invalid → error.
└── AWS: ACM provides free certs for ALB/CloudFront. Auto-renews.
```

## Interview One-Liner

> "TLS encrypts data in transit. TCP handshake establishes connection, then TLS handshake: client verifies server cert, both agree on session key via Diffie-Hellman, all data encrypted with AES-256 at hardware speed. SNI is visible (enables domain-based firewall filtering) but URL, headers, body are encrypted. mTLS adds server verifying client cert - used between services via Istio for zero trust. We enforce minimum TLS 1.2, ACM certs on all endpoints, mTLS between all pods."
