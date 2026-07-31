# TLS/SSL

## TLS Handshake (Simplified)

```
Client                          Server
  │── ClientHello ──────────────→│  (supported ciphers, TLS version)
  │←── ServerHello + Certificate─│  (chosen cipher, server's public cert)
  │── Verify cert (CA chain) ────│  (is this cert trusted?)
  │── Key Exchange ─────────────→│  (generate shared secret)
  │←── Finished ─────────────────│  (both now have encryption key)
  │                               │
  │←══ ENCRYPTED DATA ══════════→│  (all traffic encrypted with shared key)
```

## Certificate Chain

```
Root CA (built into browser/OS, trusted)
  └── Intermediate CA (signed by Root)
      └── Server Certificate (signed by Intermediate)
          └── Your domain: api.company.com

Browser verifies: server cert → signed by intermediate → signed by root → TRUSTED
If any link broken: "certificate not trusted" error
```

## TLS Termination Points

```
Option 1: Terminate at CloudFront (edge)
├── Client → HTTPS → CloudFront → HTTP or HTTPS → ALB → App
├── Pros: lowest latency (edge close to user), offloads crypto from app
└── Use: most web applications

Option 2: Terminate at ALB
├── Client → HTTPS → ALB → HTTP → App (in private VPC)
├── Pros: simpler cert management (ACM), app doesn't handle TLS
└── Use: when not using CloudFront

Option 3: End-to-end (terminate at app)
├── Client → HTTPS → ALB (passthrough) → HTTPS → App
├── Pros: encryption all the way to app (compliance, zero-trust)
└── Use: PCI, financial services requiring end-to-end encryption

Option 4: mTLS (mutual TLS)
├── Both client AND server present certificates
├── Server verifies client identity (not just client verifies server)
├── Use: service-to-service (zero-trust), API access control
└── AWS: API Gateway mTLS, App Mesh mTLS, NLB + target TLS
```

## ACM (AWS Certificate Manager)

```
├── Free public certificates (auto-renew)
├── Attach to: CloudFront, ALB, API Gateway, NLB
├── Cannot export private key (can't use on EC2 directly)
├── For EC2: use ACM Private CA (costs money) or bring your own cert
└── Wildcard supported: *.company.com covers all subdomains
```

## Key Interview Points

1. "Terminate TLS at CloudFront or ALB for most apps. End-to-end for PCI/zero-trust."
2. "ACM provides free auto-renewing certs. Attach to ALB/CloudFront. No manual rotation."
3. "mTLS for service-to-service: both sides authenticate. Used in service mesh (Istio/App Mesh)."
4. "Certificate chain: root → intermediate → server cert. All must be valid."
