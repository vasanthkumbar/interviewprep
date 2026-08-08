# Identity, SSO, SAML, OAuth2, OIDC, JWT - Full Deep Dive

---

## How One Email Works Everywhere

```
You have ONE IDENTITY stored in ONE PLACE.
Every app trusts that ONE PLACE to verify you.
That one place = Identity Provider (IdP) = Okta / Entra ID / Active Directory

Each system ASKS the IdP: "Is this person real? What can they access?"
```

---

## Active Directory (AD) - The Employee Database

```
AD = database of every employee:
├── Email: xyz@company.com
├── Password (hashed)
├── Groups: ["engineering", "managers", "platform-team"]
├── Department: "Platform Engineering"
├── Job title: "Principal Architect"
├── Manager: abc@company.com
└── Account status: active/disabled

That's ALL AD is. A database of people and their groups.

Originally: Windows server in data center (on-prem AD)
Now: Entra ID (Microsoft moved AD to cloud - same thing, cloud version)
```

---

## SSO Provider - The Security Guard

```
SSO PROVIDER (Okta / Entra ID) = the LOGIN PAGE that verifies you

When you access any app:
├── App says: "Who are you? Go to the security desk."
├── You go to SSO login page
├── SSO checks your credentials against AD (employee database)
├── SSO gives you a TOKEN (signed pass):
│   "This is xyz. Verified. Groups: managers. Valid for 8 hours."
├── You show the token to the app
├── App reads token: "OK, managers can enter."
└── You DON'T show your password to each app. Only to SSO. Once.

EVERY APP = different room in the building
SSO = security desk at the front door
AD = employee list the security desk checks
TOKEN = visitor pass they give you
```

---

## How Each System Uses Your Identity

### AWS Login

```
You → AWS console → "Sign in to hertz-aws-sso"
AWS → redirects to Entra ID (SSO)
You → email + password + MFA (Microsoft Authenticator 6-digit code)
Entra ID → verifies against AD
Entra ID → sends AWS a SAML token:
  { user: "xyz@hertz.com", groups: ["platform-team", "managers"] }
AWS Identity Center → maps groups to IAM roles:
  "platform-team" → AdministratorAccess in accounts [123, 456]
  "developers" → DeveloperAccess in accounts [789]
You → land in AWS with correct permissions
No separate AWS username/password exists.
```

### Confluence / Jira

```
You → confluence.company.com
Confluence → redirects to Entra ID
You → already logged in (from laptop) → no password prompt (SSO magic)
Entra ID → sends Confluence token:
  { user: "xyz@company.com", groups: ["engineering", "managers"] }
Confluence → which SPACES can "managers" group see?
  "Engineering Runbooks" → yes
  "HR Confidential" → no
You → see only what your groups allow. No separate Confluence account.
```

### GitHub

```
You → github.com/company
GitHub → redirects to Entra ID (SAML)
Entra ID → token: { user: "xyz@company.com", groups: ["platform-team"] }
GitHub → maps:
  "platform-team" → GitHub Team "platform" → repos [infra, terraform-modules]
You → see repos your team has access to.
```

### Kiro / Claude Code

```
You → open Kiro in IDE → "Sign in"
Kiro → opens browser → redirects to Entra ID
Entra ID → token: { user: "xyz@company.com", groups: ["managers"] }
Kiro → checks:
  "managers" in groups? → YES → access granted
  Tier? → Sonnet model access
  License assigned automatically from group membership
Leave company → AD disabled → Kiro access gone instantly.
```

---

## The Protocol Flow (Same for Every App)

```
    USER          APP              IdP (Okta/Entra ID)
     |             |                      |
     |---(1) go to app--->|               |
     |             |---(2) redirect------>|
     |             |                      |
     |<-----------(3) show login page-----|
     |---(4) email+password+MFA---------->|
     |             |                      |
     |             |<---(5) signed token--|
     |<---(6) access granted---|          |
     |             |                      |

Key: the APP never sees your password.
App only gets a signed token saying "this person is verified."
```

---

## "Sign in with Google" vs Enterprise SSO (Same Pattern)

```
CONSUMER (Spotify, Netflix):
App → "Go verify yourself at Google" → token → access

ENTERPRISE (AWS, Confluence):
App → "Go verify yourself at Entra ID" → token → access

IDENTICAL FLOW. Different IdP:
├── Consumer IdP: Google, Facebook, Apple, GitHub
├── Enterprise IdP: Okta, Entra ID, Ping, OneLogin

WHY COMPANIES DON'T USE GOOGLE:
├── Google doesn't know your COMPANY groups
├── Google doesn't let you CONTROL access (can't disable on leave)
├── Google doesn't enforce company policies (MFA, password rotation)
├── No governance (anyone can create a Google account)
└── Enterprise needs CONTROL, not just identity
```

---

## SAML (Security Assertion Markup Language)

```
WHAT: protocol for enterprise SSO login
WHEN: 2005 (old but still everywhere in enterprise)
FORMAT: XML (heavy, verbose)
USED BY: AWS, Confluence, Jira, Salesforce, ServiceNow

HOW IT WORKS:
├── User goes to app
├── App redirects to IdP
├── User logs in at IdP
├── IdP creates SAML assertion (XML):
│   <saml:Assertion>
│     <saml:Subject>xyz@hertz.com</saml:Subject>
│     <saml:Attribute Name="groups">
│       <saml:AttributeValue>managers</saml:AttributeValue>
│     </saml:Attribute>
│     <ds:Signature>...</ds:Signature>  (signed by IdP private key)
│   </saml:Assertion>
├── IdP sends XML back to app (via browser redirect)
├── App verifies signature (using IdP public certificate)
├── App reads: "xyz@hertz.com, groups: managers"
└── App lets user in

KEY POINTS:
├── XML based (verbose)
├── Designed for BROWSER login (redirect)
├── Enterprise standard (95% of enterprise SSO)
├── Your experience: "Sign in to hertz-aws-sso" = SAML
```

---

## OAuth2 (Open Authorization 2.0)

```
WHAT: protocol for GRANTING ACCESS (authorization, not authentication)
WHEN: 2012 (modern)
FORMAT: JSON
USED BY: Google, Facebook, GitHub, every API

WHAT IT DOES:
├── Grants LIMITED ACCESS without sharing your password
├── "Spotify can read my email, but NOT my contacts or Drive"
├── About PERMISSION, not identity

EXAMPLE:
├── Fitness app wants to read your Google Calendar
├── Google shows: "FitnessApp wants to READ your calendar. Allow?"
├── You click Allow
├── Google gives FitnessApp a TOKEN (access_token)
├── Token only allows: reading calendar (not email, not drive)
├── You never gave FitnessApp your Google password

KEY POINTS:
├── About AUTHORIZATION (what can you do) not AUTHENTICATION (who are you)
├── Scoped: limited permissions
├── Short-lived tokens (1 hour typically)
├── Designed for API access
└── Limitation: doesn't tell you WHO the person is (just what they can access)
```

---

## OIDC (OpenID Connect)

```
WHAT: OAuth2 + IDENTITY layer (adds "who is this person")
WHEN: 2014 (built on top of OAuth2)
FORMAT: JSON (JWT tokens)
USED BY: modern apps, Kiro, GitHub, Okta, Entra ID

PROBLEM IT SOLVES:
├── OAuth2 gives ACCESS but doesn't tell app WHO you are
├── OIDC adds an "ID TOKEN" (JWT format) that says who you are
├── OAuth2 = "here's a key to the room"
├── OIDC = "here's a key AND your photo ID"

TOKEN (JWT format):
{
  "sub": "1234567890",
  "email": "xyz@hertz.com",
  "name": "Vasanth Kumar",
  "groups": ["managers"],
  "iat": 1691234567,
  "exp": 1691263167,
  "iss": "https://login.microsoftonline.com/tenant-id",
  "aud": "kiro-app-id"
}

KEY POINTS:
├── OAuth2 + identity = OIDC
├── Returns JWT tokens
├── Used for: modern SSO + API access
├── Lighter than SAML (JSON not XML)
├── ENTERPRISE MOVING FROM: SAML → OIDC (gradual)
```

---

## JWT (JSON Web Token)

```
WHAT: a TOKEN FORMAT (the actual ticket/pass)
NOT a protocol. It's the SHAPE of the data.

STRUCTURE (three parts separated by dots):
  eyJhbGci...  .  eyJzdWIi...  .  signature
  HEADER          PAYLOAD          SIGNATURE

HEADER:
{ "alg": "RS256", "typ": "JWT" }

PAYLOAD (the actual data):
{
  "sub": "xyz@hertz.com",
  "email": "xyz@hertz.com",
  "groups": ["managers", "platform"],
  "iat": 1691234567,        (issued at)
  "exp": 1691263167,        (expires at)
  "iss": "https://login.microsoft.com",  (who made this)
  "aud": "aws-account-123"  (who this is for)
}

SIGNATURE:
├── Header + Payload signed with IdP's PRIVATE KEY
├── Anyone can READ the payload (base64, not encrypted)
├── But nobody can FORGE it (don't have private key)
├── App verifies signature using IdP's PUBLIC KEY
└── If valid → token is legitimate, not tampered

KEY POINTS:
├── Self-contained (all info inside, no database lookup needed)
├── Base64 encoded (NOT encrypted - anyone can decode and read)
├── Signed (can't be modified)
├── Stateless (server doesn't store sessions)
├── Has expiry (built-in)
└── Used EVERYWHERE modern (APIs, microservices, SPAs)
```

---

## How They All Relate

```
SAML and OIDC = COMPETITORS (both do SSO, different era)
OIDC is BUILT ON OAuth2 (adds identity)
JWT is used BY OIDC (the token format)
OAuth2 can use JWT or opaque tokens

ENTERPRISE 2026: SAML for legacy apps, OIDC for modern apps, both exist

YOUR COMPANY:
├── AWS login: SAML (via Identity Center)
├── Kiro login: OIDC (modern app, JWT)
├── API Gateway (bot): OAuth2 + JWT (validate token per request)
├── Lambda → Bedrock: IAM (SigV4, AWS's own auth)
└── All backed by same Entra ID identity store
```

---

## What Makes Someone a "Manager" in the System?

```
IT'S JUST A GROUP MEMBERSHIP IN AD:

Active Directory:
├── Group: "managers"
│   ├── xyz@company.com (you)
│   ├── abc@company.com
│   └── def@company.com
├── Group: "developers"
│   ├── junior1@company.com
│   └── junior2@company.com

WHO ADDS YOU:
├── Manager requests via IT ticket
├── Or: HR system auto-syncs (title=Manager → auto-added)
├── Or: IT admin adds manually

REMOVE FROM GROUP = LOSE ACCESS EVERYWHERE:
├── Remove from "managers" group in AD
├── Next login: token says groups: ["developers"] (no "managers")
├── Kiro: access denied
├── Confluence: can't see manager spaces
└── ONE CHANGE = reflected EVERYWHERE (power of SSO)
```

---

## The Full Chain

```
SOURCE OF TRUTH:
Active Directory / Entra ID
    |
    | authenticates and issues tokens to:
    |
    ├──> AWS (SAML → IAM Identity Center → IAM roles)
    ├──> Confluence (SAML → space permissions)
    ├──> GitHub (SAML → team/repo access)
    ├──> Kiro (OIDC → license + model tier)
    ├──> Jira (SAML → project permissions)
    ├──> VPN (RADIUS/SAML → network access)
    └──> Laptop (Kerberos/AD → local login)

ALL FROM ONE ACCOUNT: xyz@company.com
ALL GOVERNED BY: group memberships in AD
ONE DISABLE = ALL ACCESS REVOKED
```

---

## Interview One-Liner

> "Single identity in Active Directory, federated via Entra ID to every system. SSO tokens carry group memberships. Each application maps groups to its own permission model - AWS maps to IAM roles via Identity Center, Confluence maps to space permissions, Kiro maps to license tiers. One account, one password, one MFA. Leave the company - AD disabled - access revoked everywhere instantly. SAML for legacy apps, OIDC for modern. Both backed by the same identity store."
