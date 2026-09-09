# 02 — OAuth 2.0 + OIDC: Auth Flow, Tokens, JWT (Full Walkthrough)

> The complete picture: OAuth vs OIDC, authentication vs authorization, the token
> types (ID / access / refresh / session), what a JWT actually is, and the full
> Authorization Code flow with a line diagram — explained with a real example.

---

## THE ONE-PARAGRAPH SUMMARY

OAuth 2.0 handles **authorization** ("what can this app access?"). OIDC is a thin identity
layer on top of OAuth that adds **authentication** ("who is this user?"). In the standard
Authorization Code flow, the user authenticates with the identity provider, which returns a
one-time code; the app exchanges that code for tokens — an **ID token** (always a JWT, proves
identity), an **access token** (grants API access, may be JWT or opaque), and a **refresh
token** (renews access). The app verifies the ID token, then mints its **own session token**
to keep the user logged in. **JWT is just a format**; a session token is a *purpose* — it can
be a JWT or an opaque cookie.

---

## PART 1 — OAuth vs OIDC (the two layers)

```
┌─────────────────────────────────────────────┐
│  OIDC (OpenID Connect)                        │
│  → adds AUTHENTICATION (who are you?)         │
│  ┌─────────────────────────────────────────┐ │
│  │  OAuth 2.0                                │ │
│  │  → handles AUTHORIZATION (what can you    │ │
│  │    access?)                               │ │
│  └─────────────────────────────────────────┘ │
└─────────────────────────────────────────────┘
```

- **OAuth 2.0** = authorization framework. "Can this app access these resources on your
  behalf?" NOT designed to tell you *who* the user is.
- **OIDC** = a thin identity layer built *on top of* OAuth 2.0. Adds the "who are you"
  (authentication) part OAuth lacks.

So **OIDC = OAuth 2.0 + an identity layer.** "Log in with Google" is OIDC (using OAuth
underneath).

---

## PART 2 — The Players (roles)

```
┌──────────┐     ┌──────────────┐     ┌─────────────────┐     ┌──────────────┐
│  User    │     │  Client      │     │  Authorization  │     │  Resource    │
│ (you, in │     │  (the app    │     │  Server / IdP   │     │  Server      │
│  browser)│     │   you use)   │     │  (Google,       │     │  (the API    │
│          │     │              │     │   Cognito, Okta)│     │   with data) │
└──────────┘     └──────────────┘     └─────────────────┘     └──────────────┘
```

- **User** — the human logging in (the "resource owner").
- **Client** — the application the user is using.
- **Authorization Server / IdP** — issues tokens after verifying identity (Google, Cognito,
  Okta, Auth0).
- **Resource Server** — the API holding protected data, which accepts access tokens.

---

## PART 3 — The Tokens (what each one is for)

| Token         | Answers                      | Spec         | Format        |
|---------------|------------------------------|--------------|---------------|
| ID token      | "Who is this user?"          | OIDC         | Always JWT    |
| Access token  | "What can they access?"      | OAuth 2.0    | JWT or opaque |
| Refresh token | "Get a new access token"     | OAuth 2.0    | Usually opaque|
| Session token | "Keep them logged into MY app"| App's own   | JWT or opaque |

Key point: **JWT is a format; session token is a purpose.** The ID token is always a JWT.
The session token is the app's own thing, created *after* login.

---

## PART 4 — JWT: what it actually is

A JWT (JSON Web Token) is a self-contained, signed token with three parts:

```
header.payload.signature
```

- **Self-contained** — carries claims (user ID, roles, expiry) inside itself.
- **Signed** — the server verifies it wasn't tampered with, without a database lookup.
- **Stateless** — the server doesn't store it; it just validates the signature.

JWT is *just the container format*. What the token is *for* is a separate question.

---

## PART 5 — The Full Line Diagram (Authorization Code flow)

Example: signing in to **PrintApp**, which needs access to your **Google Photos**.

```
 User              PrintApp            Google (IdP/          Google Photos
(browser)          (Client)            Auth Server)          API (Resource)
   │                   │                    │                     │
   │ 1. "Sign in with Google &              │                     │
   │     let me access your Photos"         │                     │
   │──────────────────▶│                    │                     │
   │                   │                    │                     │
   │                   │ 2. redirect browser to Google with:      │
   │                   │    • client_id (who PrintApp is)         │
   │                   │    • redirect_uri (where to come back)   │
   │                   │    • scope = openid + photos.readonly    │
   │                   │    • response_type = code                │
   │◀──────────────────│                    │                     │
   │                   │                    │                     │
   │ 3. browser follows redirect to Google  │                     │
   │───────────────────────────────────────▶│                     │
   │                   │                    │                     │
   │ 4. Google shows login page             │                     │
   │    you enter Google credentials        │                     │
   │───────────────────────────────────────▶│                     │
   │                   │                    │                     │
   │ 5. Google shows CONSENT screen:        │                     │
   │    "PrintApp wants to: know who you    │                     │
   │     are + view your photos. Allow?"    │                     │
   │───────────────────────────────────────▶│                     │
   │    you click ALLOW                     │                     │
   │                   │                    │                     │
   │ 6. Google redirects browser back to    │                     │
   │    PrintApp's redirect_uri with a      │                     │
   │    one-time AUTHORIZATION CODE         │                     │
   │◀───────────────────────────────────────│                     │
   │                   │                    │                     │
   │ 7. browser delivers the CODE to PrintApp                     │
   │──────────────────▶│                    │                     │
   │                   │                    │                     │
   │                   │ 8. PrintApp exchanges CODE (server-to-   │
   │                   │    server) + client_id + client_secret  │
   │                   │───────────────────▶│                     │
   │                   │                    │                     │
   │                   │ 9. Google returns THREE tokens:          │
   │                   │    • ID token (JWT)  → who you are       │
   │                   │    • Access token    → key to Photos API │
   │                   │    • Refresh token   → renew access later│
   │                   │◀───────────────────│                     │
   │                   │                    │                     │
   │                   │ 10. PrintApp VERIFIES the ID token (JWT):│
   │                   │     signature, expiry, issuer            │
   │                   │     → "this is jane@gmail.com" ✓         │
   │                   │                    │                     │
   │                   │ 11. PrintApp creates ITS OWN SESSION     │
   │                   │     (sets a session cookie in browser)   │
   │◀──────────────────│                    │                     │
   │  session cookie   │                    │                     │
   │                   │                    │                     │
   │══════ you're now logged into PrintApp ══════════════════════│
   │                   │                    │                     │
   │ 12. "Print my vacation album"          │                     │
   │──────────────────▶│                    │                     │
   │                   │                    │                     │
   │                   │ 13. PrintApp calls Photos API,           │
   │                   │     sending the ACCESS token             │
   │                   │─────────────────────────────────────────▶│
   │                   │                    │                     │
   │                   │                    │  14. Photos API      │
   │                   │                    │      validates access│
   │                   │                    │      token + scope   │
   │                   │                    │      (photos.readonly)│
   │                   │                    │      returns photos  │
   │                   │◀─────────────────────────────────────────│
   │                   │                    │                     │
   │ 15. PrintApp shows/prints your photos  │                     │
   │◀──────────────────│                    │                     │
   │                   │                    │                     │
   │  ...later, access token expires...     │                     │
   │                   │ 16. PrintApp uses REFRESH token to get   │
   │                   │     a new access token (no re-login)     │
   │                   │───────────────────▶│                     │
   │                   │◀───────────────────│ new access token    │
```

---

## PART 6 — What each phase achieves (plain English)

**Phase A — Authorization request (steps 1–5):** You tell PrintApp "use my Google Photos."
PrintApp never sees your Google password — it sends you to Google. You log in *directly with
Google*, and Google asks *your* permission (the consent screen) for PrintApp to (a) know who
you are and (b) read your photos.
- `scope = openid` → the OIDC part ("tell PrintApp who I am")
- `scope = photos.readonly` → the OAuth part ("let PrintApp read my photos")

**Phase B — Code exchange (steps 6–9):** Google hands back a one-time **authorization code**
via the browser. PrintApp exchanges it *server-to-server* (with its secret) for the tokens.
Why the code step? So tokens never travel through the browser URL where they could leak.

**Phase C — Identity + session (steps 10–11):** PrintApp verifies the **ID token** (a JWT) to
confirm you're jane@gmail.com — this is **authentication**. Then it creates **its own session**
(a cookie) so you stay logged in without re-authenticating each click.

**Phase D — Accessing resources (steps 12–15):** When you print, PrintApp uses the **access
token** to call the **Photos API**. The API checks the token and its **scope**
(`photos.readonly` — read but not delete) and returns your photos. This is **authorization**
in action.

**Phase E — Staying alive (step 16):** Access tokens are short-lived. When it expires,
PrintApp silently uses the **refresh token** to get a new one — no re-login.

---

## PART 7 — WHERE AUTHENTICATION vs AUTHORIZATION HAPPEN

```
Step 4  → Authentication  (prove who you are — login)          [OIDC]
Step 5  → Authorization   (grant access — consent screen)      [OAuth]
Step 9  → both tokens issued: ID token (authN) + access token (authZ)
Step 14 → Authorization enforced (API checks scope)            [OAuth]
```

**Authorization is a lifecycle across three points:**

| Phase          | Step        | What happens                                   |
|----------------|-------------|------------------------------------------------|
| Granted        | 5 (consent) | You *authorize* PrintApp by clicking Allow     |
| Issued/proven  | 8–9 (token) | Google issues the access token encoding grant  |
| Enforced       | 13–14 (API) | Photos API checks the token's scope, allows/denies |

**Authentication** — proving who you are — is separate: the login (step 4) and the ID token
(step 9–10). Consent + access token = authorization; login + ID token = authentication.

---

## PART 8 — The two different "sessions" people confuse

```
 IdP tokens (from the login event)          App's own session (after login)
 ─────────────────────────────────          ────────────────────────────────
 ID token (JWT)   → who you are              Session cookie → keeps you logged
 Access token     → call APIs                                 into THIS app
 Refresh token    → renew access tokens

 Used during/around authentication          Used for every subsequent request
 Issued by the IdP (Google/Cognito)         Issued by YOUR app
```

The **ID token proves identity once at login**; the **session token keeps you logged in
afterward.** Different issuers, different lifetimes, different jobs.

---

## PART 9 — The whole thing in one picture

```
                          ┌─────────────────┐
                          │   IdP / Auth     │
                          │   Server         │
                          │  (Cognito/Google)│
                          └────────┬────────┘
                                   │ issues at login:
                                   │  • ID token (JWT)   → who you are (OIDC)
                                   │  • Access token     → API access (OAuth)
                                   │  • Refresh token    → renew access
                                   ▼
   ┌──────────┐   login    ┌──────────────┐   verifies ID token,
   │  User    │───────────▶│  Client App  │   then issues its OWN:
   │ (browser)│◀───────────│              │   • Session token → stay logged in
   └──────────┘  session   └──────┬───────┘
                 cookie            │ sends ACCESS token
                                   ▼
                          ┌─────────────────┐
                          │  Resource API    │  validates access token,
                          │  (your backend)  │  returns data
                          └─────────────────┘
```

---

## PART 10 — Are JWT / session token / OIDC tokens the same? (crisp answers)

- **JWT vs session token:** No. JWT is a *format*; session token is a *purpose*. A session
  token *can be* a JWT, but doesn't have to be.
- **OIDC ID token vs session token:** Related but distinct. The ID token (a JWT) authenticates
  the user during login; the session token is what the app uses afterward to maintain the
  logged-in state.
- **The overlap that causes confusion:** an app *can* use a JWT as its session token, and the
  OIDC ID token *is* a JWT — so people collapse them into "JWT = session = OIDC token." They're
  layers with different jobs.

---

## MENTAL MODEL TO LOCK IN

- **OAuth** = authorization ("what can be accessed"). **OIDC** = adds authentication ("who you
  are") on top.
- **ID token** = OIDC's answer to "who are you" — **always a JWT**, used at login.
- **Access token** = OAuth's key to APIs — JWT or opaque, sent to resource servers.
- **Refresh token** = get new access tokens without re-login.
- **Session token** = the *app's own* "stay logged in" mechanism, created *after* verifying the
  ID token — can be a JWT or an opaque cookie.
- **JWT** = just the *format* several of these can take (always for ID tokens).

---

## THE CRISP INTERVIEW LINE

> "OAuth handles authorization, OIDC adds authentication on top. In the Authorization Code
> flow, the user authenticates with the IdP, which returns a one-time code; the app exchanges
> that code for an ID token, access token, and refresh token. The ID token — always a JWT —
> tells the app who the user is. The app verifies it, then mints its own session token to keep
> the user logged in. Later, API calls carry the access token, which the resource server
> validates against its scope. So the ID token is for login identity, the access token is for
> API access, the refresh token renews access, and the session token is the app's own
> persistence layer — and JWT is just the format, most notably the ID token's. Authorization
> is granted at the consent screen, encoded into the access token, and enforced at the API;
> authentication is the login plus the ID token."
