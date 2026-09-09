# 03 — API Security: The Must-Know Essentials (On-Prem + Cloud)

> The high-value things to know for an interview. API security is LAYERED — each layer
> answers a different question. Know the layers, know the on-prem ↔ AWS mapping, and know
> the gotchas.

---

## THE MENTAL MODEL (say this first)

API security is not one thing — it's a stack of controls a request passes through:

```
Client → [Edge protection] → [Authentication] → [Authorization]
       → [Traffic control] → [Transport security] → [Validation] → API
```

Each layer answers a different question:
- **Edge** → is this traffic malicious? (block early)
- **AuthN** → who are you?
- **AuthZ** → what are you allowed to do?
- **Traffic control** → are you abusing/overloading me?
- **Transport** → is the data encrypted in transit?
- **Validation** → is the payload well-formed and safe?
- **Private connectivity** → should this even be public?
- **Monitoring** → do I know when something's wrong?

**The core on-prem vs cloud difference:** concepts are identical — on-prem you **build and
run** these (appliances, platforms); in AWS you **configure managed services**.

---

## THE LAYER-BY-LAYER MAP (on-prem ↔ AWS)

### 1. Edge protection — block bad traffic before it hits the API
| On-Prem | AWS |
|---|---|
| WAF appliance (F5, Imperva) | **AWS WAF** (L7 filtering: SQLi, XSS, bad IPs) |
| DDoS appliance / ISP scrubbing | **AWS Shield** (Std free / Advanced paid) |
| Reverse proxy (NGINX, HAProxy) | **CloudFront** (edge) |

### 2. Authentication — who is calling?
| On-Prem | AWS |
|---|---|
| API keys | **API keys** (API Gateway usage plans) |
| OAuth/OIDC (Keycloak, Okta, Ping) | **Cognito**, OIDC via ALB / API Gateway |
| mTLS (mutual TLS certs) | **mTLS** (API Gateway supports it) |
| LDAP / Active Directory | **IAM auth**, Cognito, IAM Identity Center |

### 3. Authorization — what can they do?
| On-Prem | AWS |
|---|---|
| Custom app logic | **Lambda authorizers** (custom) |
| OAuth scopes | **Cognito scopes**, JWT authorizers |
| RBAC via IdP | **IAM policies**, resource policies |

### 4. Traffic control — stop abuse & overload
| On-Prem | AWS |
|---|---|
| API mgmt platform (Apigee, Kong, MuleSoft) | **API Gateway** throttling + usage plans |
| LB rate limiting | **WAF** rate-based rules |

### 5. Transport security — encrypt data in transit
| On-Prem | AWS |
|---|---|
| TLS/SSL certs (manual) | **ACM** (managed certs) + TLS |
| Internal CA | **ACM Private CA** |
| VPN for internal APIs | **PrivateLink**, VPC endpoints |

### 6. Input validation & payload security
| On-Prem | AWS |
|---|---|
| Schema validation in app/gateway | **API Gateway request validation** |
| WAF payload inspection | **WAF** rules (SQLi, XSS, size limits) |

### 7. Private connectivity — don't expose it publicly at all
| On-Prem | AWS |
|---|---|
| Internal network / firewall zones | **Private API Gateway** (VPC endpoint) |
| VPN / MPLS for partners | **PrivateLink**, Direct Connect |

### 8. Monitoring, logging & threat detection
| On-Prem | AWS |
|---|---|
| SIEM (Splunk, QRadar) | **CloudWatch**, **GuardDuty**, Security Hub |
| API access logs | **API Gateway access logs**, CloudTrail |
| IDS/IPS appliances | **AWS Network Firewall** |

---

## THE LAYERED AWS STACK (what a real secure API looks like)

```
Client
  │
CloudFront + WAF + Shield        ← edge: block bad traffic, DDoS
  │
API Gateway                      ← the managed front door
  ├─ mTLS / Cognito / authorizer ← authentication
  ├─ Lambda authorizer / scopes  ← authorization
  ├─ throttling + usage plans    ← traffic control
  ├─ request validation          ← input validation
  └─ access logs → CloudWatch    ← monitoring
  │
Backend (Lambda / ALB+containers)  ← private, TLS via ACM
  │
GuardDuty + CloudTrail             ← detection + audit
```

---

## THE MUST-KNOW ESSENTIALS (the high-value bullets)

1. **Authentication ≠ Authorization.** AuthN = who you are (Cognito, OIDC, mTLS, API keys).
   AuthZ = what you can do (scopes, Lambda authorizers, IAM policies). Interviewers love this
   distinction.

2. **Always use TLS/HTTPS** — encrypt every API in transit. Use ACM for managed certs; never
   ship plaintext HTTP.

3. **API keys are for identification/metering, NOT authentication.** They identify the caller
   and enable usage plans/throttling — they are not a security control on their own. Pair with
   real auth.

4. **Rate limiting / throttling is security, not just performance.** It defends against abuse,
   brute force, and DDoS-style overload. API Gateway usage plans + WAF rate rules.

5. **Validate all input.** Never trust the payload. Schema validation + WAF rules stop
   injection and malformed-request attacks. Treat all client input as hostile.

6. **Prefer private over public.** If an API is internal, don't expose it to the internet —
   use Private API Gateway / PrivateLink / VPC endpoints. Smallest attack surface wins.

7. **mTLS for high-trust / service-to-service / partner APIs.** Both sides present certs —
   strong mutual authentication. Common in finance, B2B, zero-trust.

8. **OAuth 2.0 + OIDC is the standard for user-facing API auth.** OAuth = authorization,
   OIDC = adds authentication. Access token authorizes API calls; ID token proves identity.
   (See file 02 for the full flow.)

9. **Use short-lived tokens + refresh.** Long-lived credentials are a liability. Short-lived
   access tokens auto-expire; refresh tokens renew without re-login.

10. **Log and monitor everything.** You can't defend what you can't see. API Gateway access
    logs + CloudTrail (audit) + GuardDuty (threat detection). On-prem = SIEM.

11. **Defense in depth.** No single layer is enough — combine edge (WAF/Shield), auth,
    throttling, validation, and monitoring. Assume any one control can fail.

12. **Least privilege on authorization.** A token/role should grant only what's needed
    (narrow scopes, scoped IAM). Limits blast radius if a token leaks.

13. **Beware prompt injection / injection generally.** Classic (SQLi, XSS) via WAF; validate
    and parameterize. For AI-backed APIs, add guardrails.

14. **Secrets never in code or config.** API keys, client secrets, certs → Secrets Manager /
    Parameter Store, rotated. Never hardcode.

15. **CORS is not security.** CORS controls which browsers can call your API from which
    origins — it's a browser policy, not an auth mechanism. Don't confuse it with access
    control.

---

## THE OWASP API SECURITY TOP 10 (know the themes, not verbatim)

The most common API vulnerabilities cluster around:
- **Broken object-level authorization (BOLA)** — user A can access user B's data by changing
  an ID. The #1 API risk. Fix: check ownership on every object access.
- **Broken authentication** — weak/missing auth, token flaws.
- **Broken function-level authorization** — user can call admin functions.
- **Excessive data exposure** — API returns more than the client needs.
- **Lack of rate limiting** — enables brute force / DoS.
- **Injection** — SQLi, command injection via unvalidated input.
- **Security misconfiguration** — default settings, verbose errors, open CORS.

**The recurring theme:** most API breaches are **authorization failures**, not fancy exploits
— someone accesses data/functions they shouldn't. Enforce authZ on every request, per object.

---

## COMMON GOTCHAS / TRAPS

- **WAF can't attach to an NLB** (L4). Needs an L7 resource — ALB, API Gateway, or CloudFront.
- **API keys ≠ auth** — the single most common misconception.
- **CORS ≠ security** — it's a browser-origin policy, not access control.
- **Authorization is where breaches happen** — BOLA/IDOR (changing an ID to see others' data).
- **Edge protection at CloudFront vs regional ALB** — CloudFront filters at the global edge
  (better); without a CDN you filter at the regional ALB (bad traffic reaches your region).
- **Confused deputy** — resource policies granting a service principal need `aws:SourceArn`
  / `aws:SourceAccount` conditions.

---

## THE CRISP INTERVIEW LINE

> "API security is layered, and the concepts map cleanly on-prem to cloud. Edge — WAF
> appliances on-prem, AWS WAF plus Shield and CloudFront in cloud. Authentication — OAuth/OIDC
> via Keycloak or Okta on-prem, Cognito or API Gateway authorizers plus mTLS in cloud.
> Authorization — app logic or IdP RBAC on-prem, Lambda authorizers, scopes, and IAM in cloud.
> Traffic control — Apigee/Kong on-prem, API Gateway throttling and usage plans in cloud.
> Transport — manual TLS on-prem, ACM in cloud. Plus private connectivity via PrivateLink
> instead of exposing the API, and monitoring through GuardDuty and CloudTrail versus a SIEM.
> The concepts are identical; on-prem you build and run these, in AWS you configure managed
> services. And the thing I always stress: most API breaches are authorization failures — like
> BOLA, changing an ID to read someone else's data — so I enforce authZ on every request, per
> object, with least-privilege scopes and short-lived tokens, behind defense in depth."

---

## ONE-LINE TAKEAWAY

**API security = layers: edge (WAF/Shield) → authN (Cognito/mTLS/OIDC) → authZ
(authorizers/IAM/scopes) → traffic control (throttling) → transport (TLS/ACM) → validation →
private connectivity (PrivateLink) → monitoring (GuardDuty/CloudTrail). Same concepts on-prem
and cloud; the difference is self-managed appliances vs AWS managed services. Most breaches are
authorization failures — enforce authZ per object, least privilege, short-lived tokens, defense
in depth.**
