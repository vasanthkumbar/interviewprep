# Proxy, Reverse Proxy, Load Balancer, API Gateway

## Hierarchy (Each Adds More)
```
Proxy:          hides CLIENT (client → proxy → internet)
Reverse Proxy:  hides SERVER (internet → reverse proxy → server)
Load Balancer:  reverse proxy + MULTIPLE targets + health checks
API Gateway:    LB + rate limit + auth + keys + transformation + metering
```

## Quick Comparison
```
                REVERSE PROXY      LOAD BALANCER       API GATEWAY
Targets         1 or few           Many (pods/EC2)     Many services
Health check    Basic              Built-in            Built-in
Rate limiting   Manual             WAF (global)        Per-client ✅
API keys        No                 No                  Yes ✅
Throttle/quota  No                 No                  Yes ✅
Transformation  URL rewrite        No                  Full (remap, format)
Versioning      No                 Basic (path)        Native (v1/v2/stages)
Billing/meter   No                 No                  Yes ✅
Cost            Self-managed       ~$25/month          $3.50/million req
```

## ALB vs API Gateway (The Core Difference)
```
ALB: ROUTES traffic.
├── "WHERE does this go?" (path → target group)
├── Doesn't care WHO, HOW MUCH, or WHICH VERSION
└── Fast. Cheap. Just routes.

API GATEWAY: CONTROLS traffic.
├── "WHO is calling?" (API key)
├── "ARE THEY ALLOWED?" (auth, scopes)
├── "HOW MUCH used?" (quota)
├── "HOW FAST?" (per-client rate limit)
├── "WHICH VERSION?" (v1/v2)
├── "TRANSFORM?" (remap request/response)
└── THEN routes.

ALB = dumb pipe with smart routing.
API Gateway = intelligent gatekeeper that also routes.
```

## When to Use Which
```
ALB:
├── Your own apps/users (you control both sides)
├── Internal microservice routing (path-based)
├── High traffic (millions/sec, cheap at scale)
├── No per-client controls needed
└── 95% of production web apps

API GATEWAY:
├── External consumers calling YOUR API (partners, third parties)
├── Need: keys, quotas, per-client rate limits, metering
├── Need: request/response transformation
├── Serverless backend (Lambda integration)
├── API product management (docs, portal, billing)
└── "If someone external needs a KEY to use your API → API Gateway"

BOTH TOGETHER:
├── Partners → API Gateway (control) → ALB (route) → pods
├── Your users → CloudFront → ALB (route) → pods
└── Two entry points. Different controls. Same backend.
```

## Memory Trick
```
"API Gateway = SELLING your API to OTHERS"

K - Keys (who are you?)
Q - Quotas (how much total?)
R - Rate limit (how fast?)
V - Versioning (which version?)
B - Billing (charge per call)
T - Transformation (change format)

Need any of these? → API Gateway.
Need none? → ALB.
```

## "API Gateway" in Microservices Context
```
TWO MEANINGS (confusing):
├── AWS API Gateway: the paid SERVICE (keys, metering, Lambda)
├── API Gateway PATTERN: single entry point for microservices (architecture concept)

The PATTERN is usually fulfilled by ALB:
├── One URL → ALB → path routing → different services
├── Frontend calls api.company.com → ALB routes /users, /orders, /payments
└── ALB IS the "API gateway" pattern. Not the AWS product.

Interview: "ALB as our API gateway pattern for internal routing.
AWS API Gateway only for external partner APIs needing per-client controls."
```
