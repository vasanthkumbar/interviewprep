# OSI Model & TCP/IP

## OSI Layers (Interview Quick Reference)

| Layer | Name | What It Does | Protocols/Examples | AWS Equivalent |
|-------|------|-------------|-------------------|----------------|
| 7 | Application | User-facing protocols | HTTP, HTTPS, DNS, SMTP | ALB, API Gateway, CloudFront |
| 6 | Presentation | Encryption, encoding | TLS/SSL, JPEG, JSON | ACM certificates |
| 5 | Session | Connection management | TCP sessions, WebSocket | Sticky sessions |
| 4 | Transport | End-to-end delivery | TCP (reliable), UDP (fast) | NLB, Security Groups |
| 3 | Network | Routing between networks | IP, ICMP, BGP | Route tables, TGW, DX |
| 2 | Data Link | Local network frames | Ethernet, MAC, ARP, VLAN | ENI, MACsec on DX |
| 1 | Physical | Bits on wire | Fiber, copper, radio | Direct Connect physical |

## TCP vs UDP

```
TCP (Transmission Control Protocol):
├── Reliable (guarantees delivery, order, no duplicates)
├── Connection-oriented (3-way handshake: SYN → SYN-ACK → ACK)
├── Slower (overhead from acknowledgements)
└── Use: HTTP, HTTPS, SSH, databases, file transfer

UDP (User Datagram Protocol):
├── Unreliable (no guarantee of delivery or order)
├── Connectionless (just send, no handshake)
├── Faster (no overhead)
└── Use: DNS, video streaming, gaming, VoIP
```

## TCP 3-Way Handshake

```
Client              Server
  │── SYN ──────────→│  "I want to connect"
  │←── SYN-ACK ─────│  "OK, I'm ready"
  │── ACK ──────────→│  "Great, let's talk"
  │                   │
  │←── DATA ────────→│  (communication)
  │                   │
  │── FIN ──────────→│  "I'm done"
  │←── ACK ─────────│  "OK"
  │←── FIN ─────────│  "Me too"
  │── ACK ──────────→│  "Bye"
```

## How a Web Request Flows (Full Stack)

```
User types: https://api.company.com/orders

1. DNS (Layer 7): resolve api.company.com → 52.1.2.3
2. TCP (Layer 4): 3-way handshake to 52.1.2.3:443
3. TLS (Layer 6): negotiate encryption (certificate exchange)
4. HTTP (Layer 7): GET /orders HTTP/2
5. Routing (Layer 3): packets routed through internet/DX to AWS
6. Load Balancer (Layer 7): ALB routes to healthy target
7. Application: processes request, returns response
8. Response traverses same path back
```

## Key Interview Points

1. "ALB operates at Layer 7 (HTTP-aware: path routing, headers). NLB at Layer 4 (TCP: fast, static IP)."
2. "Security Groups are Layer 4 (port/protocol). WAF is Layer 7 (HTTP content inspection)."
3. "TCP for reliability (HTTP, databases). UDP for speed (DNS, video, gaming)."
4. "TLS terminates at different points: CloudFront edge, ALB, or the application itself."
