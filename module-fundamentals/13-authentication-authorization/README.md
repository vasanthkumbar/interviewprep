# Authentication & Authorization (How Access Control Works)

## Authentication (WHO Are You?)

```
AUTHENTICATION = proving your identity. Different methods for different contexts.
```

### Methods

```
METHOD 1: USERNAME + PASSWORD (simplest, weakest)
├── You send: username + password
├── Server checks: match stored hash?
├── Weakness: can be stolen, guessed, phished
└── NEVER enough alone. Always add MFA.

METHOD 2: MFA (Multi-Factor Authentication)
├── Something you KNOW (password) + something you HAVE (phone/key)
├── Types:
│   ├── TOTP (authenticator app): 6-digit code, rotates 30s
│   ├── Hardware key (YubiKey/FIDO2): strongest, unphishable
│   └── SMS: weak (SIM swap attacks). Avoid.
└── Enterprise: mandatory for all human access.

METHOD 3: OAUTH / OIDC TOKENS (web apps, APIs)
├── Authenticate once with IdP → get TOKEN (JWT)
├── Token = signed proof of identity (time-limited)
├── Every request carries token → server validates signature
└── How SSO works. Login once → access many apps.

METHOD 4: SAML ASSERTION (enterprise SSO)
├── Same as OIDC but older (XML format)
├── IdP sends signed assertion: "this is vasanth, groups=[admin]"
└── Used for: AWS Console SSO, Workday, Salesforce

METHOD 5: CERTIFICATE (mTLS - service-to-service)
├── No password. Cert proves identity.
├── Issued by trusted CA (Istio CA, internal CA)
├── Used for: pod-to-pod (Istio mTLS). Automated.
└── Strongest for machine-to-machine.

METHOD 6: IAM ROLE (AWS services / pods)
├── No username, no password, no long-lived key
├── Pod → service account → IAM role → SHORT-LIVED temp creds (rotate hourly)
├── IRSA: projected JWT → STS AssumeRoleWithWebIdentity → temp creds
└── No credentials stored. Generated on demand. Expire automatically.

METHOD 7: API KEY (simple service-to-service)
├── Static string in header
├── Weakest: static, can leak, no identity
├── Store in Secrets Manager. Rotate 30 days.
└── Use OAuth client credentials instead when possible.
```

### Where Each Is Used

```
HUMAN → AWS CONSOLE:
└── Password + MFA + SAML (via Identity Center)

HUMAN → INTERNAL APP:
└── Password + MFA + OIDC (via Okta/Entra)

POD → AWS API (S3, DynamoDB):
└── IAM role via IRSA (no password, temp creds)

POD → POD:
└── Certificate (mTLS via Istio sidecars)

EXTERNAL SERVICE → YOUR API:
└── OAuth client credentials token

SIMPLE INTEGRATION:
└── API key (weakest, low-risk only)
```

### Communication Security

```
OUTSIDE WORLD (browser/client → your app):
├── HTTP + TLS = HTTPS
├── One-way: client verifies server only
├── Terminated at: ALB (ACM cert)
└── Anyone can connect (auth at app level: JWT, OAuth)

SERVICE TO SERVICE (pod → pod):
├── HTTP + mTLS
├── Two-way: both sides verify each other
├── Handled by: Istio sidecars
└── Must prove identity to even connect

mTLS EXTERNALLY (rare):
├── Bank-to-bank, payment processors, B2B, IoT
├── Both sides are known, controlled entities
├── NOT for public users (can't give millions of users certs)
└── Public users: TLS + tokens/passwords instead
```

### Enterprise Rule

```
├── Zero passwords in code
├── Zero long-lived keys
├── Everything temporary, rotated, federated
├── If it doesn't expire automatically, it's wrong
└── Humans: password+MFA+federation. Machines: roles/certs. Never API keys if avoidable.
```

---

## Authorization (WHAT Can You Do?)

```
You proved WHO you are. Now: WHAT are you allowed to do?
Checked EVERY request. EVERY time. At EVERY layer.
```

### Where Authorization Happens (Every Layer)

```
LAYER 1: SCP (Account boundary)
├── "No one in this account can use ap-southeast-1"
├── Applies to everyone, even admins. Can't override.
├── Checked FIRST. SCP deny → done.
└── Broadest boundary. Structural prevention.

LAYER 2: IAM (AWS API calls)
├── "This role can s3:GetObject on bucket X only"
├── Deny by default. Must explicitly allow.
├── Permission boundary: ceiling (policy allows, boundary can deny)
├── Resource policy: on the resource (bucket policy, key policy)
└── Checked every AWS API call.

EVALUATION ORDER:
├── SCP deny → DENIED (stop)
├── Resource policy allow → ALLOWED (cross-account)
├── Permission boundary deny → DENIED
├── IAM policy allow → ALLOWED
├── Nothing allows → DENIED (default deny)
└── Explicit DENY at any level = final DENY (deny always wins)

LAYER 3: NETWORK (SG / NACL)
├── SG: "port 443 from ALB-SG only"
├── NACL: "deny from 10.99.0.0/16"
├── Not identity-based. IP/port based.
├── Even if IAM allows: SG blocks port → can't reach service.
└── Still authorization: "is this traffic allowed?"

LAYER 4: KUBERNETES RBAC
├── Role: "service account can GET pods in namespace payments"
├── RoleBinding: connects role → service account
├── Checked every K8s API call
└── Separate from AWS IAM. K8s own system.

LAYER 5: ISTIO AUTHORIZATION POLICY
├── "payments-service CAN call users-service on GET /api/user"
├── Checked at sidecar level (before reaching app)
├── No policy match → rejected at sidecar
└── Service-to-service authorization.

LAYER 6: APPLICATION LEVEL
├── JWT claims: groups=[payments-team] → app decides access
├── Row-level: user sees only THEIR orders
├── Feature flags: premium=true → advanced features
└── Finest-grained. Business logic.

LAYER 7: DATABASE LEVEL
├── DB user: SELECT on orders, not DELETE
├── Row-level security (PostgreSQL): filter rows per user
├── Schema-level: analytics_user reads reporting schema only
└── Last defense if app logic has a bug.
```

### How They Stack (Single Request Example)

```
Developer: aws s3 cp s3://prod-data/secrets.csv ./
├── SCP: S3 allowed in this account? → yes
├── IAM: role has s3:GetObject on prod-data? → NO
└── DENIED. Never reaches S3.

Pod connects to RDS:
├── SG: port 5432 from pod's SG? → yes
├── DB credentials: valid? → yes
├── DB permissions: SELECT on users table? → yes
└── ALLOWED.

Pod A calls Pod B (Istio):
├── mTLS: valid cert? → yes (authenticated)
├── AuthorizationPolicy: payments-service → users-service GET /api/user? → yes
└── ALLOWED. If no → rejected at sidecar.
```

### Key Concepts

```
DENY ALWAYS WINS:
├── Any layer says deny → denied
├── Explicit deny > explicit allow > default deny
└── One NO anywhere = blocked

LEAST PRIVILEGE:
├── Start with zero. Add only what's needed.
├── Scope to specific resources (not *)
├── Review regularly (Access Analyzer finds unused)
└── "If in doubt, don't grant. They'll ask."

SEPARATION OF DUTIES:
├── Deploy code ≠ approve production access
├── KMS admin ≠ key user
├── Network admin ≠ app admin
└── No single person can do everything sensitive.

TEMPORARY > PERMANENT:
├── IAM role (temp, 1-12hr) > IAM user (permanent keys)
├── SSO session (expires) > always-on VPN
├── OAuth token (short-lived) > API key (never expires)
└── Access should expire. Renewal = re-verification.
```

### Interview One-Liner

> "Authorization is layered: SCPs set account boundaries, IAM controls AWS API access, Security Groups control network reach, Kubernetes RBAC controls cluster ops, Istio policies control service-to-service, app logic controls business rules, DB permissions are last defense. Deny wins at every layer. Each independent - even if IAM allows, SG can block. Least privilege everywhere, temporary over permanent, separation of duties for sensitive operations."
