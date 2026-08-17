# Cookies (Sessions, Stickiness, Storage)

## What Is a Cookie

```
Cookie = small piece of data SERVER sends to CLIENT (browser).
Browser stores it. Sends it back with EVERY subsequent request to that domain.

WHY: HTTP is stateless. Server doesn't remember you between requests.
Cookie solves this: server says "remember this token" → client sends every time → server knows you.
```

## How It Works

```
1. Login: POST /login (username + password)
2. Server verifies → creates SESSION → responds: Set-Cookie: session_id=abc123
3. Browser stores cookie locally
4. Every next request: browser auto-adds: Cookie: session_id=abc123
5. Server reads cookie → looks up session → knows who you are
6. No re-login until cookie/session expires
```

## Where Cookies Are Stored

```
IN THE BROWSER. On your local machine.
├── Chrome: SQLite file (encrypted by browser)
├── View: DevTools → Application tab → Storage → Cookies
├── Per-domain: gmail cookies only sent to gmail. Not to stripe.
└── NOT stored on server. Server stores SESSION. Browser stores COOKIE (just the ID).

RELATIONSHIP:
├── Browser: stores cookie (session_id=abc123) ← small, just an ID
├── Server: stores session ({abc123: user=vasanth, role=admin}) ← the actual data
├── Cookie POINTS TO session. Cookie itself has no sensitive data.
```

## Cookie Attributes (Security)

```
HttpOnly: JavaScript can't read it (prevents XSS stealing session)
Secure: only sent over HTTPS (never plain HTTP)
SameSite: only sent to same domain (prevents CSRF)
Path: only sent for specific URL paths
Expires/Max-Age: when it dies (session = browser close, persistent = date)

ENTERPRISE: always HttpOnly + Secure + SameSite=Strict. No exceptions.
```

## Who Creates Cookies

```
APPLICATION creates auth cookie (after verifying login):
├── User logs in → app verifies → app responds with Set-Cookie
├── ALB just forwards it (passthrough, doesn't create it)
└── App decides who's logged in. ALB just routes traffic.

ALB creates stickiness cookie (if sticky enabled):
├── AWSALB=encoded_target (routes same user to same pod)
├── SEPARATE from app's session cookie
├── Purpose: routing (not auth)
└── Two cookies on browser: app session + ALB stickiness

DIFFERENT PURPOSES:
├── App cookie: authentication (who are you?)
├── ALB cookie: routing (which pod do you go to?)
└── Both travel with every request. Independent.
```

## Session Storage (Server-Side)

```
WHERE SERVER STORES SESSION DATA:

IN-MEMORY (bad for production):
├── Session in pod's RAM
├── Pod dies → session lost → user logged out
├── Load balancer sends to different pod → session not there → logged out
├── Only works with sticky sessions (bad practice)
└── DON'T DO THIS in production.

REDIS (correct for production):
├── Session stored in shared Redis cluster
├── Any pod reads same session (stateless pods)
├── Pod dies → user's next request goes to another pod → reads from Redis → still logged in
├── HA: Redis cluster with multi-AZ failover
└── This is the standard.

DYNAMODB (also valid):
├── Session in DynamoDB table with TTL
├── Auto-expires. Highly available. Scales.
└── Good when you don't want to manage Redis.

DATABASE (acceptable but slower):
├── Session table in PostgreSQL
├── Works. But slower than Redis (10ms vs <1ms)
└── Fine for low-traffic apps.
```

## Cookie vs JWT Token

```
COOKIE:
├── Browser stores, auto-sends every request
├── Server maintains session state
├── Works for: browser-based apps (auto-sent)
├── Stateful: server must look up session

JWT (in Authorization header):
├── App explicitly sends: Authorization: Bearer eyJhb...
├── Self-contained (claims inside token, signed)
├── Works for: APIs, mobile, SPAs (app controls sending)
├── Stateless: server validates signature, no lookup needed

BOTH carry identity. Different delivery mechanism.
├── Browser web app: cookie (auto-sent by browser)
├── API / mobile / SPA: JWT in header (app sends explicitly)
```

## ALB Stickiness (When Needed)

```
WHY: old apps store session in server memory. Different pod = lost session.
HOW: ALB generates cookie → routes same user to same target.
MODERN: don't use. Store session in Redis. Any pod serves any user. Stateless.
ONLY USE: legacy apps you can't modify to externalize session.
```

## Interview One-Liner

> "Cookies maintain state in stateless HTTP. Server creates session, sends session ID as cookie, browser sends it every request. Session data in Redis (shared, any pod reads it - stateless compute). Cookie attributes: HttpOnly + Secure + SameSite for security. ALB stickiness is a workaround for stateful apps - modern: externalize session to Redis, remove stickiness."
