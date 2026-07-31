# Proxy Patterns

## Forward Proxy

```
Client → Forward Proxy → Internet

Client wants to reach internet.
Proxy goes on behalf of client (hides client's identity).

Use cases:
├── URL filtering (block social media, malware sites)
├── Caching (reduce bandwidth for repeated requests)
├── Logging (see all outbound traffic centrally)
└── Corporate compliance (inspect outbound data)

AWS pattern: Squid proxy in egress VPC (URL filtering for outbound)
```

## Reverse Proxy

```
Internet → Reverse Proxy → Application Server

Client thinks it's talking to the proxy.
Proxy forwards to real backend (hides backend's identity).

Use cases:
├── Load balancing (distribute to multiple backends)
├── TLS termination (handle encryption for backends)
├── Caching (serve repeated responses from proxy)
├── WAF/security (inspect requests before reaching app)
└── Path routing (different backends for different URLs)

AWS pattern: ALB, CloudFront, API Gateway (all are reverse proxies)
```

## WAF (Web Application Firewall)

```
A specialized reverse proxy that inspects HTTP content:
├── SQL injection detection
├── XSS (cross-site scripting) detection
├── Rate limiting per IP
├── Bot detection
├── Geographic blocking
└── Custom business rules

AWS: WAF attached to CloudFront or ALB
```

## CDN as Reverse Proxy

```
CloudFront = CDN + reverse proxy + WAF + DDoS protection

Client → CloudFront edge (nearest) → Cache hit? Return cached.
                                   → Cache miss? Forward to origin.

Benefits:
├── Latency: served from edge (~10ms vs ~100ms from origin)
├── Cost: cheaper egress from CloudFront than directly from ALB
├── Security: absorbs attacks at edge, origin stays hidden
└── Offload: origin handles fewer requests (cached at edge)
```

## Key Interview Points

1. "Forward proxy: client → proxy → internet (outbound filtering). Reverse proxy: internet → proxy → app (inbound protection)."
2. "ALB, CloudFront, API Gateway are all reverse proxies with different features."
3. "CloudFront = CDN + reverse proxy + WAF + DDoS. Not just caching."
4. "Squid in egress VPC for outbound URL filtering (alternative to Network Firewall domain lists)."
