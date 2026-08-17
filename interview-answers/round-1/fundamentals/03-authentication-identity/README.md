# Authentication & Identity (OAuth, OIDC, SAML, AD, Entra, Identity Center)

## Core Concepts

```
AUTHENTICATION (AuthN): "WHO are you?" (prove your identity)
AUTHORIZATION (AuthZ): "WHAT can you do?" (check your permissions)

IdP (Identity Provider): system that stores and verifies identities
├── Examples: Active Directory, Entra ID, Okta, Cognito
├── Users exist HERE. Passwords verified HERE. MFA enforced HERE.
└── Apps NEVER store passwords. They ask the IdP.
```

## OAuth 2.0 - Authorization Framework

```
WHAT: lets App X access your data on Service Y WITHOUT giving App X your password.
EXAMPLE: "Let PhotoApp read my Google Photos" (without giving Google password)

FLOW:
1. You click "Login with Google" on PhotoApp
2. PhotoApp redirects browser to Google (with client_id, scopes, redirect_uri, state)
3. You authenticate at Google (password + MFA)
4. Google asks consent: "PhotoApp wants email + photos. Allow?"
5. You click Allow → Google redirects back with AUTHORIZATION CODE
6. PhotoApp's server exchanges code + client_secret → gets TOKENS
7. PhotoApp uses access_token to call Google Photos API on your behalf

TOKENS:
├── Access Token: short-lived (1 hour), used to call APIs
├── Refresh Token: long-lived (persistent until revoked), gets new access tokens
├── ID Token: JWT containing user identity (OIDC addition)
└── Authorization Code: one-time, 60-second ticket exchanged for tokens

KEY POINT: refresh token = PERSISTENT access until manually revoked.
Enterprise fix: token lifetime policies (max 30 days), conditional access, auto-revocation.
```

## OIDC (OpenID Connect) - Authentication on Top of OAuth

```
WHAT: adds IDENTITY (who you are) to OAuth (which only does authorization).
OAuth alone: "this app can access repos" (doesn't tell app WHO you are)
OIDC adds: ID Token (JWT) telling the app: name, email, groups

ID TOKEN (JWT):
{
  "sub": "1234567890",           (unique user ID)
  "email": "vasanth@gmail.com",  (email)
  "name": "Vasanth Kumar",       (name)
  "aud": "photoapp-12345",       (intended for this app)
  "iss": "https://accounts.google.com",  (issued by Google)
  "exp": 1723654800              (expires at)
}

Signed by IdP's private key. Verified by IdP's public key. Can't be tampered.
```

## JWT (JSON Web Token)

```
FORMAT: header.payload.signature (base64, dot-separated)
├── Header: {"alg": "RS256"} (algorithm)
├── Payload: claims (sub, email, groups, exp, iss)
├── Signature: cryptographic proof (IdP signed with private key)
├── NOT encrypted (anyone can decode and read)
├── BUT signed (tamper = signature breaks = rejected)
└── Verified by: checking signature against IdP's PUBLIC key (no DB call)
```

## SAML - Same Job, Older Protocol

```
WHAT: federated identity (same as OIDC, but older XML format)
WHEN: enterprise SSO to SaaS (Workday, Salesforce), AWS Console SSO, ADFS

FLOW: same concept as OIDC but:
├── OIDC: redirect → code → exchange → JWT (JSON, compact)
├── SAML: redirect → assertion POST'd via browser (XML, verbose)
└── Same outcome: app knows who you are without handling passwords

USE SAML WHEN: legacy app only supports it, AWS IAM federation, existing ADFS
USE OIDC WHEN: anything new, mobile, SPAs, APIs
```

## Microsoft Identity Stack

```
ACTIVE DIRECTORY (AD) - 1999:
├── On-prem server (Windows Server in your data center)
├── Stores: users, groups, passwords, policies
├── Protocol: LDAP + Kerberos (internal network only)
├── Handles: Windows laptop login, on-prem apps
├── IS an IdP for: internal/on-prem only
└── Every enterprise has this

ENTRA ID (formerly Azure AD) - 2010/renamed 2023:
├── Cloud service (Microsoft manages)
├── Protocol: SAML + OIDC + OAuth 2.0 (modern web protocols)
├── Handles: SSO to cloud apps (O365, Salesforce, AWS, custom apps)
├── IS an IdP for: everything modern (web, cloud, mobile)
└── What apps actually integrate with

ENTRA CONNECT (bridge):
├── Syncs users + groups + password hashes from AD → Entra ID
├── Result: same user exists in both on-prem and cloud
├── User changes password on-prem → synced to cloud within minutes
└── One identity across on-prem + cloud

ADFS (legacy bridge):
├── Made on-prem AD speak SAML to web apps
├── Before Entra ID existed
├── Mostly replaced by Entra ID now
└── Still in older enterprises
```

## AWS IAM Identity Center (SSO)

### What Control Tower Creates
```
Control Tower enables Identity Center as part of landing zone:
├── SSO portal: https://your-company.awsapps.com/start
├── Federated with: Entra ID / Okta (external IdP)
├── SCIM sync: users + groups pushed FROM Entra INTO Identity Center
├── SAML: handles actual login authentication
└── Permission sets + assignments: maps groups → roles → accounts
```

### Two Protocols Used
```
SCIM (user sync):
├── Entra pushes users + groups to Identity Center (every ~40 min)
├── New user in Entra → appears in Identity Center automatically
├── User disabled in Entra → disabled in Identity Center → loses all AWS access
└── One place to manage (Entra). Identity Center follows.

SAML (login flow):
├── User opens SSO portal → redirected to Entra
├── Entra verifies password + MFA → creates SAML assertion
├── Assertion sent to Identity Center → validated via certificate
├── Identity Center maps groups → permission sets → shows account list
└── User clicks account → STS AssumeRole → temporary credentials → console access
```

### How Identity Center Knows Things
```
HOW IT KNOWS THE IdP:
├── One-time setup: upload IdP's SAML metadata (contains login URL + certificate)
└── Identity Center trusts: "if signed by this certificate, it's legit"

HOW IT KNOWS USERS EXIST:
├── SCIM sync from Entra (automatic, continuous)
├── Identity Center has a COPY of users + groups (not passwords)
└── If user not synced yet → SAML works but Identity Center rejects (user unknown)

HOW IT KNOWS PASSWORD IS RIGHT:
├── IT DOESN'T. Never sees your password.
├── Entra verifies password + MFA → signs assertion → Identity Center validates signature
├── Trust-based: "if Entra signed it, user is authenticated"
└── Three trust anchors: your password → Entra, Entra's signature → IC, IC's role → STS
```

### Permission Sets & Assignments
```
PERMISSION SETS (what you can do):
├── AdministratorAccess, ReadOnlyAccess, NetworkAdmin, DevOpsEngineer
└── Become IAM roles in each assigned account (auto-created by Identity Center)

ASSIGNMENTS (who gets what where):
├── Group: platform-team → Admin → accounts [prod, staging, dev]
├── Group: dev-team → DevOps → accounts [staging, dev], ReadOnly → [prod]
└── Group: security-team → SecurityAudit → ALL accounts

RESULT:
├── You login → see only YOUR accounts and roles
├── Click one → Identity Center assumes role via STS → temp creds → you're in
├── Someone else with different group → sees different accounts
└── Remove from group in AD → syncs → access gone within minutes
```

### Full SSO Login Flow
```
1. Open: https://your-company.awsapps.com/start
2. Identity Center: no session → redirect to Entra ID
3. Enter: corporate email + password + MFA at Entra
4. Entra: verified → SAML assertion → sends to Identity Center
5. Identity Center: validates signature, looks up groups, shows portal
6. You see: list of accounts + permission sets for your groups
7. Click: Account 123 → Management Console
8. Identity Center: STS AssumeRole in account 123 → temp creds (1-12hr)
9. You're in the console. Credentials auto-expire. No permanent keys.
```

## Service-to-Service Auth (No Human)

```
IRSA (pods calling AWS):
├── Pod has service account → mapped to IAM role → JWT projected into pod
├── Pod calls AWS API → presents JWT → STS validates → grants access
└── Per-pod least privilege. No shared node role.

mTLS (pod-to-pod via Istio):
├── Each pod has cert from Istio CA (rotated hourly)
├── Pod A presents cert → Pod B verifies → both authenticated
├── Authorization policy: "payments-service CAN call users-service"
└── Zero trust at service level

OAuth Client Credentials (service-to-service):
├── Service has client_id + client_secret → gets access token from IdP
├── Token: short-lived, scoped, auditable
└── Better than API keys: rotatable, auditable, time-limited

API Key (simple but weak):
├── Static key in header. Server validates.
├── Weak: can leak, no identity, no expiry
├── Store in Secrets Manager. Rotate every 30 days.
└── Use OAuth client credentials instead when possible.
```

## Enterprise OAuth vs Consumer OAuth
```
CONSUMER (Google/GitHub):
├── Refresh token: permanent (until manually revoked)
├── Those 30 apps in your Google account? Still have access.
├── User manages their own permissions (most don't)
└── Convenience over security

ENTERPRISE (Okta/Entra ID):
├── Access token: 15 minutes
├── Refresh token: max 7-30 days (admin-configured)
├── Conditional access: revoke on non-compliant device, unusual IP
├── Offboarding: disable in AD → all tokens dead within minutes
├── Auto-review: "haven't used X in 90 days, still need it?"
└── Security over convenience

Same protocol (OAuth 2.0). Different POLICIES on top.
```

## Interview One-Liner
> "Our identity architecture: Entra ID is the central IdP, synced from on-prem AD via Entra Connect. AWS Identity Center federates via SAML for authentication and SCIM for user/group sync. Permission sets map groups to roles per account. Login flow: SAML assertion from Entra → Identity Center validates signature → STS AssumeRole → temporary credentials. Zero IAM users, zero long-lived credentials, one place to manage and revoke."
