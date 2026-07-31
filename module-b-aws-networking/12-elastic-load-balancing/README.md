# Topic 12: Elastic Load Balancing

## The Three Types

| Type | Layer | Use Case | Key Feature |
|------|-------|----------|-------------|
| ALB | 7 (HTTP/HTTPS) | Web apps, APIs, microservices | Path/host routing, WAF, gRPC |
| NLB | 4 (TCP/UDP) | High performance, static IP, PrivateLink | Millions req/sec, preserve source IP |
| GWLB | 3 (IP) | Third-party appliances (firewalls, IDS) | Transparent inspection, GENEVE encap |

## When to Use Which

```
ALB (Application Load Balancer):
├── HTTP/HTTPS traffic
├── Path-based routing (/api → service-A, /web → service-B)
├── Host-based routing (api.company.com → service-A)
├── WebSocket support
├── WAF integration
├── gRPC support
├── Redirect/fixed-response rules
└── MOST COMMON for web workloads

NLB (Network Load Balancer):
├── TCP/UDP (non-HTTP protocols)
├── Extreme performance (millions req/sec, ultra-low latency)
├── Static IP / Elastic IP support
├── PrivateLink (NLB required as frontend for endpoint services)
├── Preserve client source IP (ALB doesn't by default)
└── Use for: databases, gaming, IoT, PrivateLink services

GWLB (Gateway Load Balancer):
├── Transparent traffic inspection
├── Third-party firewalls (Palo Alto, Fortinet) in auto-scaling
├── GENEVE encapsulation (preserves all original headers)
├── Inserted into traffic path via routing (not as destination)
└── Use for: scaling third-party network appliances
```

## Cross-Zone Load Balancing

```
With cross-zone (enabled by default on ALB):
├── Traffic distributed evenly across ALL targets in ALL AZs
└── AZ with 2 instances gets same traffic as AZ with 8

Without cross-zone (NLB default):
├── Traffic stays within the AZ it entered
├── AZ with 2 instances: each gets 25% of total
├── AZ with 8 instances: each gets 6.25% of total
└── Enable cross-zone on NLB if uneven distribution is a problem
```

## Key Points for Interview

1. "ALB for HTTP/HTTPS with path/host routing. NLB for TCP/UDP, static IPs, or PrivateLink. GWLB for transparent appliance inspection."
2. "NLB required for PrivateLink - it's the only LB type that can front an Endpoint Service."
3. "ALB in private subnet behind CloudFront for security. Not directly internet-facing."
4. "GWLB for scaling third-party firewalls: transparent insertion, traffic never knows it's being inspected."
