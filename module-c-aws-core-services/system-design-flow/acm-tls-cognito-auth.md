# ACM, TLS Termination, Cognito, and Authentication Flow

---

## TLS (Transport Layer Security)

```
TLS = encryption for data MOVING between two points.

https://app.company.com:
├── Browser and server do a "handshake"
├── Agree on encryption method
├── All data encrypted in transit
├── Anyone intercepting sees gibberish
└── Padlock icon = TLS working

TLS needs a CERTIFICATE:
├── Certificate = proof "app.company.com" is really YOUR server
├── Like an ID card for your website
├── Issued by trusted CA (Certificate Authority)
└── Browser checks: valid? correct domain? expired?
```

---

## ACM (AWS Certificate Manager)

```
ACM = FREE TLS certificates, AUTO-MANAGED by AWS.

WITHOUT ACM (old way):
├── Buy cert from Digicert ($100-500/year)
├── Generate CSR manually
├── Upload cert files to load balancer
├── Calendar reminder: RENEW before expiry
├── Forget → site DOWN → warnings
└── Repeat per domain. Painful.

WITH ACM:
├── Request: "I need cert for app.company.com"
├── Validate: DNS validation (one CNAME, done forever)
├── FREE. Auto-renewed. Never expires.
├── Attach to: ALB, CloudFront, API Gateway (one setting)
└── Never touch cert files. Never worry about expiry.

LIMITATIONS:
├── Only on AWS services (ALB, CloudFront, API GW)
├── Can't download private key (security by design)
├── Can't use directly on EC2 (put ALB in front)
└── Free for public certs
```

---

## TLS Termination (Where Encryption Ends)

```
"TERMINATION" = where encrypted connection ENDS (gets decrypted).

PATTERN 1: TERMINATE AT ALB (90% of workloads)
User ──HTTPS──> ALB ──HTTP──> App
├── ALB decrypts
├── App receives plain HTTP
├── OK when ALB→App is within same private VPC
└── Most common

PATTERN 2: RE-ENCRYPTION (PCI/zero-trust)
User ──HTTPS──> ALB ──HTTPS──> App
├── ALB decrypts, inspects, re-encrypts
├── End-to-end encryption even inside VPC
├── Required for: compliance, regulated workloads
└── More complex (app needs cert)

PATTERN 3: PASSTHROUGH (NLB only)
User ──HTTPS──> NLB ──HTTPS──> App
├── NLB does NOT decrypt (Layer 4)
├── App terminates TLS itself
└── Used for: mTLS requirement

YOUR ARCHITECTURE:
User ──HTTPS──> CloudFront (terminates) ──HTTPS──> ALB (terminates) ──HTTP──> Pod
├── Two terminations: edge + VPC
├── For zero-trust: add Istio mTLS between pods
└── Everything encrypted at every hop
```

---

## How ALB/API GW Knows About ACM Cert

```
YOU CONFIGURE IT (one-time):

# Terraform:
resource "aws_lb_listener" "https" {
  load_balancer_arn = aws_lb.main.arn
  port              = 443
  protocol          = "HTTPS"
  certificate_arn   = aws_acm_certificate.main.arn  # ← THIS connects them
}

THAT'S IT:
├── ALB reads cert's private key (ACM keeps it secure)
├── Uses it to decrypt incoming HTTPS
├── You NEVER see the private key
├── ACM auto-renews → ALB picks up new cert automatically
└── One-time config. Never touch again.
```

---

## Cognito - Where It Sits

```
Cognito = authentication for YOUR APP'S USERS (not employees).

WHEN TO USE WHAT:
├── Internal employees (devs, managers) → Entra ID / Okta (SSO)
├── External users (customers, partners) → Cognito
├── Mobile app users → Cognito
└── Don't mix. Different stores for different populations.
```

---

## Auth Flow in the Architecture

```
STEP 0: LOGIN (one-time)
User → Cognito/Entra ID login page → verified → JWT token issued
Browser stores JWT

STEP 1+: EVERY API REQUEST
User sends: Authorization: Bearer <JWT>
  │
  ▼
CloudFront (passes JWT through, doesn't check)
  │
  ▼
WAF (checks for attacks, passes JWT through)
  │
  ▼
ALB / API Gateway ← JWT VALIDATED HERE
  ├── API Gateway: Cognito Authorizer validates automatically
  │   Invalid/expired → 401 (never reaches app)
  ├── ALB: built-in Cognito auth OR app validates
  └── Checks: signature valid? expired? correct audience?
  │
  ▼
App (EKS Pod / Lambda)
  ├── JWT already validated (by gateway)
  ├── Reads claims: {user_id, email, groups}
  ├── AUTHORIZATION: "can this user do this action?"
  └── Business logic...
```

---

## How API Gateway Validates JWT (No Network Call to Cognito)

```
THE TRUST CHAIN:

1. Cognito SIGNS JWT with its PRIVATE key (only Cognito has it)

2. Cognito PUBLISHES its PUBLIC key at known URL (JWKS):
   https://cognito-idp.{region}.amazonaws.com/{poolId}/.well-known/jwks.json

3. API Gateway DOWNLOADS public key (caches it)

4. On EACH request:
   ├── JWT header says: "kid": "abc123" (which key signed me)
   ├── API GW finds matching public key in cache
   ├── Verifies: public_key.verify(header + payload, signature)
   │   ├── VALID → token is real, not forged
   │   └── INVALID → reject (401)
   ├── Also checks: not expired, correct audience, correct issuer
   └── ALL LOCAL (just math, <1ms, no round-trip to Cognito)

NO NETWORK CALL TO COGNITO ON EVERY REQUEST:
├── Public keys cached (rarely change)
├── JWT is self-contained (all info inside)
└── Verification is math (public key + signature)
```

---

## How You Connect Cognito to API Gateway

```
# One-time configuration:

resource "aws_api_gateway_authorizer" "cognito" {
  rest_api_id   = aws_api_gateway_rest_api.main.id
  name          = "cognito-auth"
  type          = "COGNITO_USER_POOLS"
  provider_arns = [aws_cognito_user_pool.main.arn]  # ← THIS connects them
}

# Attach to route:
resource "aws_api_gateway_method" "get_data" {
  rest_api_id   = aws_api_gateway_rest_api.main.id
  resource_id   = aws_api_gateway_resource.data.id
  http_method   = "GET"
  authorization = "COGNITO_USER_POOLS"
  authorizer_id = aws_api_gateway_authorizer.cognito.id
}

DONE. Every request to GET /data now requires valid Cognito JWT.
```

---

## ALB + Cognito (Built-In Auth)

```
DIFFERENT from API GW (ALB handles entire login flow):

├── User hits ALB with NO token:
│   ALB redirects to Cognito login page
│   User logs in
│   Cognito redirects back to ALB with auth code
│   ALB exchanges code for tokens
│   ALB sets session cookie
│
├── User hits ALB WITH valid cookie:
│   ALB validates → forwards to app
│   Adds headers: x-amzn-oidc-data, x-amzn-oidc-identity
│   App reads headers (zero auth code in your app)
│
└── ZERO AUTH CODE IN YOUR APP:
    ALB handles login, redirect, cookie, validation.
    Your app just reads the headers.
```

---

## Cognito Alternatives

```
| Service           | Best For                        | Type         |
|-------------------|---------------------------------|--------------|
| Cognito (AWS)     | AWS-native, cheap at scale      | Managed      |
| Auth0 (Okta)      | Best DX, fastest setup          | Managed SaaS |
| Keycloak          | Self-hosted, full control       | Open Source  |
| Firebase Auth     | Mobile apps, simple             | Managed      |
| Entra External ID | Azure-native B2C                | Managed      |
| SuperTokens       | Modern, self-host or managed    | Both         |

DECISION:
├── AWS shop + budget tight → Cognito
├── Need fast implementation → Auth0
├── Strict data sovereignty → Keycloak (self-host)
├── Microsoft shop → Entra External ID
└── Internal employees → NOT Cognito (use Entra ID/Okta SSO)
```

---

## Authentication vs Authorization

```
AUTHENTICATION (who are you?):
├── Happens ONCE at login
├── Returns JWT token
├── Validated at gateway (ALB/API GW)
├── Sits BEFORE your app code runs
└── Tools: Cognito, Entra ID, Auth0

AUTHORIZATION (are you allowed?):
├── Happens EVERY request
├── INSIDE your app (after auth passes)
├── Reads JWT claims: groups, roles, scopes
├── "Can this user do this specific action?"
└── App logic: "only admins can delete"

FLOW:
Login (once) → Token → Sent with every request →
Validated at gateway → App reads claims → App decides permission
```

---

## Interview Line

> "ACM certificate attached to ALB listener - one-time config, auto-renews. Cognito authorizer on API Gateway validates JWTs using cached public keys from the JWKS endpoint - no round-trip to Cognito per request. Authentication at the gateway layer, authorization in the app. For internal tools: Entra ID SSO. For customer-facing: Cognito. Both issue JWTs, both validated the same way."
