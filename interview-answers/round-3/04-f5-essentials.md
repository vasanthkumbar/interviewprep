# 04 — F5 Essentials (BIG-IP): Everything Important for an Interview

> F5 comes up constantly in enterprise/migration contexts. Know what it is, what each module
> does, the terminology, iRules vs profiles, and how it maps to AWS on migration.

---

## WHAT F5 IS

**F5** (the company) is best known for **BIG-IP** — a family of application delivery and
security products. In enterprise context, "F5" usually means a **BIG-IP appliance** (physical
or virtual) sitting in front of applications.

At its core, BIG-IP is an **ADC — Application Delivery Controller**: an enterprise-grade
**load balancer + reverse proxy + traffic manager + security device**, all in one. It's the
on-prem equivalent of several AWS services combined (ALB + WAF + networking + more).

---

## THE CORE IDENTITY: IT'S A FULL PROXY

The single most important concept: **BIG-IP is a full proxy.**

- A full proxy **terminates the client connection completely**, then makes a *separate*
  connection to the backend server.
- Two independent connections: client↔F5 and F5↔server.
- Because F5 sits fully in the middle, it can **inspect, modify, and make decisions** on all
  traffic both directions — SSL termination, header rewriting, content switching, security
  inspection.

This full-proxy nature is why F5 does far more than a simple load balancer.

---

## THE MODULES

BIG-IP is modular — you license what you need.

| Module | What it does | AWS-ish equivalent |
|---|---|---|
| **LTM (Local Traffic Manager)** | Core: load balancing, SSL offload, traffic mgmt | ALB / NLB |
| **GTM / DNS (Global Traffic Manager)** | Global load balancing across data centers via DNS | Route 53 |
| **ASM (Application Security Manager)** | Web Application Firewall (WAF) | AWS WAF |
| **APM (Access Policy Manager)** | Access control, auth, SSO, VPN | Cognito + IAM + VPN |
| **AFM (Advanced Firewall Manager)** | Network firewall (L3/L4, DDoS) | Network Firewall / Shield |
| **iRules** | Custom TCL scripting to control traffic | Lambda@Edge-ish |

Lead with **LTM** — it's the heart of F5; the others are add-ons around it.

---

## CORE FUNCTIONS (day-to-day)

1. **Load Balancing** — distributes across a backend pool. Algorithms: round robin, least
   connections, ratio/weighted, fastest/observed.
2. **SSL/TLS Offload** — terminates HTTPS so backends don't do crypto; can re-encrypt to
   backend (SSL bridging).
3. **Health Monitoring** — checks backends (ping/TCP/HTTP/custom); pulls unhealthy ones.
4. **Persistence (Stickiness)** — pins a user to the same backend (cookie, source IP) for
   stateful apps.
5. **Content Switching / Routing** — routes on URL path, host header, etc.
6. **iRules** — custom TCL scripts to inspect/manipulate any traffic (the superpower).
7. **Security** — WAF (ASM), firewall/DDoS (AFM), access/SSO (APM).

---

## KEY TERMINOLOGY (interviewers check this)

| F5 Term | Meaning |
|---|---|
| **Virtual Server (VIP)** | The listening endpoint (IP:port) clients connect to — the front door |
| **Pool** | A group of backend servers receiving traffic |
| **Pool Member / Node** | An individual backend server in a pool |
| **Monitor** | A health check assigned to pool members |
| **Profile** | Reusable config for handling traffic (TCP, HTTP, SSL profiles) |
| **iRule** | Custom TCL script controlling traffic |
| **Persistence Profile** | Defines session stickiness behavior |
| **SNAT (Secure NAT)** | Source NAT — F5 translates client source IP when talking to backends |

Flow: **client → Virtual Server (VIP) → Pool → Pool Member**, with Monitors checking health
and Profiles governing behavior.

---

## WHY "BIG-IP"? (honest answer)

Largely historical branding, not a precise acronym. It dates to F5's original mid-1990s
product — a box that load-balanced across servers and presented a "big" virtual IP fronting
many backends. So: one **big**, powerful **IP**-based traffic manager in front of a server
pool. If pushed for an official expansion, safer to call it a legacy brand name than invent an
acronym.

---

## iRULES vs PROFILES (a favorite probe)

**The core distinction:**
- **Profile** = pre-built, **declarative** configuration. Pick settings F5 offers, attach them.
  "Config by values/checkboxes."
- **iRule** = custom, **programmatic** logic (TCL script). Write code for what profiles can't.
  "Config by scripting."

Hold it as: **Profiles are the settings F5 gives you; iRules are the custom code when settings
aren't enough.**

**Profiles** — reusable options defining how F5 handles a traffic type:
- TCP profile (timeouts, buffers), HTTP profile (headers, compression), SSL profile (certs,
  ciphers), Persistence profile (stickiness method). You tune knobs from what F5 supports.

**iRules** — TCL scripts running on traffic events (`HTTP_REQUEST`, `HTTP_RESPONSE`,
`CLIENT_ACCEPTED`). Read/rewrite headers, redirect, block, route to pools on arbitrary logic.

**Example — route /api to API servers, else web servers:**
- SSL profile terminates HTTPS; HTTP profile inserts `X-Forwarded-For` — **declarative**.
- But "if path starts with /api → pool A, else pool B" is **logic** → an iRule:
```tcl
when HTTP_REQUEST {
    if { [HTTP::path] starts_with "/api" } {
        pool api_servers_pool
    } else {
        pool web_servers_pool
    }
}
```

**They work together** on one Virtual Server:
```
Virtual Server (VIP)
   ├── SSL profile        → terminates HTTPS        (declarative)
   ├── HTTP profile       → HTTP behavior           (declarative)
   ├── Persistence profile→ session stickiness      (declarative)
   └── iRule              → "if /api → pool A"       (custom logic)
```

**Rule of thumb:** profiles first; iRules only when profiles can't express it (they're code
you must maintain, test, and re-implement on migration).

---

## COMPLETE BUSINESS EXAMPLE — "GlobalBank"

An online bank: customer web/mobile app, millions of users across US + EU, two data centers
(US + EU), strict security/compliance.

### Each module's job at GlobalBank

**LTM — local load balancer.** In the US DC, 10 web servers. LTM fronts them via a Virtual
Server (VIP), load-balances (least-connections) across the pool, terminates SSL, health-checks,
and keeps logged-in customers sticky to one server. *(Local traffic within one site.)*

**GTM / DNS — global routing across data centers.** A London customer requests
`banking.globalbank.com`; GTM answers DNS with the **EU** DC's IP (closest = lower latency). A
New York customer gets the **US** IP. If the EU DC dies entirely, GTM fails users over to the
US DC. *(Which site — LTM handles within a site.)*

**ASM — WAF.** Blocks a SQL injection in the login form (`' OR 1=1--`), blocks XSS, enforces
request patterns. *(App-layer / L7 attack protection, OWASP Top 10.)*

**APM — access/auth.** Enforces MFA on customer login, SSO for bank employees across internal
tools, secure remote-access portal for staff; integrates with AD/SAML/OAuth. *(Identity
gatekeeper.)*

**AFM — network firewall/DDoS.** Blocks known-bad IP ranges, mitigates network-level DDoS
(SYN floods), enforces allowed ports/protocols. *(Network L3/L4 — ASM protects the app, AFM
protects the network.)*

**iRules — custom logic.** Route `/business-banking` to a dedicated server pool while
`/personal` goes elsewhere; insert custom security headers; redirect old URLs.

### The full request flow

```
Customer in London opens banking.globalbank.com
        │
        ▼
1. GTM (DNS)  → "You're in Europe, use the EU data center"  (global routing)
        │
        ▼
2. AFM        → network firewall: not a bad IP, not DDoS → allow  (L3/L4)
        │
        ▼
3. ASM (WAF)  → inspect: no SQLi/XSS → allow  (L7 security)
        │
        ▼
4. APM        → authenticate customer, enforce MFA  (access control)
        │
        ▼
5. iRule      → path is /business-banking → route to business pool  (custom logic)
        │
        ▼
6. LTM        → load-balance healthy servers, SSL offload, sticky session  (local traffic)
        │
        ▼
   GlobalBank application server responds
```

### Summary table (GlobalBank lens)

| Module | Job at GlobalBank | Layer |
|---|---|---|
| **GTM** | Route London users to EU DC, failover if DC dies | DNS / global |
| **AFM** | Block bad IPs, stop network DDoS | Network (L3/L4) |
| **ASM** | Block SQLi/XSS on the banking app (WAF) | App (L7) |
| **APM** | Authenticate customers, MFA, staff SSO/VPN | Access/identity |
| **iRule** | Route /business-banking to dedicated pool | Custom logic |
| **LTM** | Load-balance web servers, SSL offload, stickiness | Local traffic |

---

## F5 → AWS MIGRATION MAPPING (the consulting angle)

```
F5 BIG-IP (one box) ──────────▶ decomposes into AWS services:

LTM (load balancing)      →  ALB (L7) / NLB (L4) + ACM (SSL)
GTM/DNS (global LB)       →  Route 53 (latency/geo/failover routing)
ASM (WAF)                 →  AWS WAF
AFM (network firewall)    →  AWS Network Firewall / Shield
APM (access/SSO)          →  Cognito / IAM Identity Center
iRules (custom logic)     →  Lambda@Edge / CloudFront Functions / app code
```

**Key insight:** F5 consolidates many functions into one appliance; AWS decomposes them into
specialized managed services. **iRules are the hardest part** — custom logic with no direct
AWS equivalent, usually re-implemented in Lambda@Edge or app code.

**Migration nuance:** many enterprises run **F5 BIG-IP VE (Virtual Edition) on EC2** during
migration — keeping F5's features (iRules, advanced WAF) on cloud infra rather than immediately
re-architecting to native AWS services.

---

## WHY ENTERPRISES USE F5 (vs simple load balancers)

- Feature depth (LB + WAF + firewall + access + global LB + scripting)
- iRules flexibility (handle almost any custom requirement)
- Consolidation (one platform for many concerns)
- Maturity, performance, granular control (regulated industries)

**Trade-off:** cost, complexity, operational burden — powerful but heavy and expensive to run
vs AWS managed services.

---

## DEPLOYMENT

- **Physical appliances** — dedicated hardware (high performance)
- **Virtual Edition (VE)** — F5 as a VM, including on AWS/EC2
- **Placement** — DMZ / network edge, in front of app servers, typically active/standby HA pair

---

## THE CRISP INTERVIEW LINES

**What F5 is:**
> "F5 BIG-IP is an enterprise Application Delivery Controller — a full-proxy load balancer,
> reverse proxy, and security platform in one. Core module LTM does load balancing and SSL
> offload; GTM does global DNS-based load balancing; ASM is a WAF; AFM is a network firewall;
> APM handles access and SSO; and iRules are TCL scripts for custom traffic logic. Being a full
> proxy, it terminates the client connection and opens a separate one to the backend, so it can
> inspect and modify everything."

**iRules vs profiles:**
> "A profile is declarative config — SSL, HTTP, persistence — you tune settings F5 offers. An
> iRule is a custom TCL script for logic profiles can't do, like conditional routing on path.
> Profiles first; iRules only when needed. On AWS migration, profiles map cleanly to ACM/ALB
> settings, but iRules are the hard part — they become Lambda@Edge or app code."

**GlobalBank example:**
> "For an online bank with US and EU data centers: GTM routes London users to the EU site and
> fails over if it's down; LTM load-balances within a site with SSL offload, health checks, and
> stickiness; AFM is the network firewall and DDoS; ASM is the WAF blocking SQLi/XSS; APM does
> auth, MFA, and staff SSO; iRules route /business-banking to a dedicated pool. A request flows
> GTM → AFM → ASM → APM → iRule → LTM. Migrating to AWS, that one box becomes Route 53, Network
> Firewall/Shield, WAF, Cognito, Lambda@Edge, and ALB/NLB with ACM."

---

## ONE-LINE TAKEAWAY

**F5 BIG-IP = enterprise full-proxy ADC (LB + reverse proxy + WAF + firewall + access + iRules
scripting). Core = LTM (local LB/SSL/health/stickiness); GTM = global DNS routing; ASM = WAF;
AFM = network firewall/DDoS; APM = auth/MFA/SSO; iRules = custom TCL logic. Terms: Virtual
Server (VIP) → Pool → Members, with Monitors + Profiles. Migrating to AWS splits the one box
into Route 53 + ALB/NLB + ACM + WAF + Network Firewall + Cognito + Lambda@Edge — iRules being
the trickiest.**
