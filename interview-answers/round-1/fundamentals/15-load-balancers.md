# Load Balancers Complete (ALB, NLB, GLB, F5, Algorithms, Patterns)

## What Is a Load Balancer

Distributes incoming traffic across multiple targets. Without it: single point of failure + can't scale.

## Three Types in AWS

### ALB (Application Load Balancer) - Layer 7
- Sees HTTP content (URL, headers, cookies, method)
- Routes by: path, host, header, query string
- Supports: WAF, OIDC auth, redirects, fixed responses, WebSocket, gRPC
- TLS termination with ACM cert
- Health check: HTTP (GET /health → 200)
- Target types: IP (pods), instance (EC2), Lambda
- Use: web apps, REST APIs, microservices (95% of cases)
- Cost: ~$25/month + LCU usage

### NLB (Network Load Balancer) - Layer 4
- Sees IP + port only. Doesn't open packet.
- Routes by: port + protocol (TCP/UDP/TLS)
- Supports: static IP (Elastic IP), preserve source IP, PrivateLink, TLS passthrough
- Ultra-fast: millions/sec, microsecond latency
- Target types: IP, instance (not Lambda)
- Use: non-HTTP, static IP, PrivateLink, extreme performance
- Cost: ~$25/month + LCU usage

### GLB (Gateway Load Balancer) - Layer 3
- Transparently inserts security appliances into traffic path
- GENEVE encapsulation (preserves source/dest)
- Use: centralized inspection with Palo Alto/Fortinet
- Cost: ~$0.0125/hour + $0.004/GB

## Thumb Rule

```
Need path routing or WAF? → ALB
Need static IP or non-HTTP? → NLB
Need third-party security appliance? → GLB
Default: ALB. Switch to NLB only when you need something ALB can't do.
```

## ALB Deep Dive

### Listeners + Rules
- Port 443 (HTTPS): TLS termination, rules route to target groups
- Port 80: redirect to HTTPS (301)
- Rules evaluated in order: path, host, header → forward/redirect/fixed response

### Target Groups
- Group of targets receiving traffic
- Own health check settings
- Algorithm set HERE (not on ALB)
- Types: instance, IP (pod), Lambda

### Key Settings
- Deregistration delay: set 30s (default 300s too slow)
- Health check: real /health path testing app + DB
- Cross-zone: enabled (default on ALB)
- Healthy/unhealthy thresholds: 3 successes / 2 failures

## NLB Deep Dive

### When to Use (Not ALB)
- Static IP: partners whitelist your IP. ALB IP changes.
- PrivateLink: expose service to other accounts. Requires NLB.
- Non-HTTP: raw TCP, UDP, TLS passthrough
- Preserve source IP: NLB passes client IP through
- Extreme performance: millions/sec, sub-ms latency

### NLB Does NOT
- Route by URL path or host
- Attach WAF
- Do redirects or authentication
- Read cookies for stickiness

## Load Balancing Algorithms

```
Round Robin (ALB default): rotate equally across targets
Least Outstanding Requests (ALB option): send to least busy target
Flow Hash (NLB - fixed): hash of src IP + port + dest IP + port + protocol
Weighted: % split across target groups (canary: 90/10)
Least Connections (Nginx/HAProxy/Envoy): fewest active connections
IP Hash (Nginx/HAProxy): source IP → same target
Random (some meshes): pick randomly
Consistent Hashing (Envoy/Istio): key-based, cache-friendly
```

AWS gives you 2 on ALB (round robin, least outstanding). Set on TARGET GROUP attributes.
NLB: flow hash fixed. No choice.
Want more: use Istio/Envoy (client-side LB in service mesh).

## Common Patterns

```
Pattern 1: Internet-facing web app
CloudFront → ALB (public) → EKS pods

Pattern 2: Internal microservice
ALB (internal) → EKS pods (not internet-facing)

Pattern 3: Static IP for partners
NLB (Elastic IP) → ALB (routing + WAF) → pods
(NLB = fixed IP for partner whitelist. ALB = smart routing behind it.)

Pattern 4: PrivateLink service
NLB (internal) → pods
(Other accounts connect via VPC endpoint → your NLB)

Pattern 5: gRPC
NLB (TLS passthrough) → pod terminates TLS
OR: ALB with gRPC support
```

## F5 LTM / GTM (On-Prem Load Balancers)

```
F5 LTM (Local Traffic Manager):
├── Layer 4-7 LB (like ALB + NLB combined)
├── Self-managed (you deploy, patch, scale, license)
├── iRules: custom scripting (very flexible, ALB can't match)
├── Expensive: $50K-200K hardware or $10K-50K/year virtual
└── AWS equivalent: ALB (L7) + NLB (L4)

F5 GTM (Global Traffic Manager):
├── DNS-based global load balancer
├── Routes to closest/healthiest data center
├── AWS equivalent: Route53 routing policies (latency, failover, geo)
└── Works for on-prem DCs (Route53 for AWS endpoints)

Together: GTM decides which site → LTM distributes within that site
Same as: Route53 (global) → ALB (local)

Migration: LTM → ALB/NLB. GTM → Route53. iRules = biggest blocker.
```

## Troubleshooting

```
502 Bad Gateway: target not listening, crashed, SG blocks from ALB, health check non-200
504 Gateway Timeout: target too slow (exceeds idle timeout)
Unhealthy targets: wrong path, app not ready (set grace period), SG blocks health check
Slow deployments: deregistration delay 300s → set 30s
Uneven distribution: cross-zone disabled, sticky sessions on
```

## Two Connections (ALB in the Middle)

```
Client ──TCP+TLS──→ ALB ──TCP──→ Pod

NOT one connection. TWO separate ones.
├── Connection 1: Client ↔ ALB (ALB terminates TLS, reads HTTP)
├── Connection 2: ALB ↔ Pod (new TCP, ALB adds X-Forwarded-For)
├── ALB sees everything in plain text between the two
└── Pod sees ALB's IP as source (needs X-Forwarded-For for real client IP)

NLB: passes SAME connection through. One connection. Client ↔ Pod directly.
```

## Interview One-Liner

> "ALB for HTTP: path routing, WAF, auth, TLS termination. NLB for static IP, PrivateLink, non-HTTP, extreme perf. Default ALB. Key settings: deregistration 30s, real health check path, 3 AZs. Algorithm on target group: round robin default, least outstanding for variable-duration requests. F5 LTM/GTM on-prem maps to ALB+NLB+Route53 in cloud."
