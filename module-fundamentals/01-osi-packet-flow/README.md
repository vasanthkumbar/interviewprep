# OSI Layers & Full Packet Flow

## OSI Layers (Practical - Not Textbook)

```
LAYER    NAME            REAL WORLD (what it does)           YOU CARE ABOUT
─────    ────            ──────────────────────              ──────────────
7        Application     Your browser / curl / app code      HTTP, HTTPS, DNS, API calls
6        Presentation    Encryption, compression, format     TLS/SSL (encryption lives here)
5        Session         Keeps connection alive              TCP sessions, WebSockets, keep-alive
4        Transport       Splits data into chunks, delivery   TCP (reliable) vs UDP (fast), PORTS
3        Network         Routing between networks            IP addresses, routing tables, TGW, routers
2        Data Link       Communication within same network   MAC addresses, switches, ARP, VLANs
1        Physical        Actual wires/signals                Fibre optic, ethernet cable, Direct Connect
```

## The 4 Layers You Actually Care About (Interview)

```
Layer 7 - Application:
├── What lives here: HTTP, HTTPS, DNS, API calls
├── Security here: WAF (inspects HTTP headers, body, URL patterns)
├── Load balancing: ALB (routes based on path: /api → service A, /web → service B)
├── Attack here: SQL injection, XSS (application-level attacks)
└── YOUR CONTEXT: CloudFront, API Gateway, WAF, ALB rules

Layer 4 - Transport:
├── What lives here: TCP, UDP, PORTS
├── Security here: Security Groups (allow TCP 443 from ALB-SG)
├── Load balancing: NLB (routes based on port, doesn't inspect content)
├── Attack here: SYN flood, port scan
└── YOUR CONTEXT: SGs, NACLs, NLB, target groups

Layer 3 - Network:
├── What lives here: IP addresses, routing
├── Security here: NACLs (allow/deny by CIDR), route table segmentation
├── Routing: TGW routes, VPC route tables, BGP (DX)
├── Attack here: IP spoofing, route hijacking
└── YOUR CONTEXT: TGW, route tables, CIDR planning, subnets, DX/VPN

Layer 2 - Data Link:
├── What lives here: MAC addresses, VLANs
├── Security here: VLANs isolate traffic
├── YOUR CONTEXT: Direct Connect VIFs (VLAN tags), cross-connect
└── When you set up DX: you assign VLAN IDs to VIFs - that's Layer 2
```

## Full Packet Flow: Pod Calls External API (Stripe)

### Step 1: DNS Resolution
```
Pod asks: "what's the IP of api.stripe.com?"
Pod → CoreDNS → VPC DNS → Route53 Resolver → public DNS
Answer: api.stripe.com = 52.32.178.45 (~1-5ms)
```

### Step 2: TCP + TLS Handshake
```
Pod (10.0.1.50:49821) → Stripe (52.32.178.45:443):
├── SYN → SYN-ACK → ACK (TCP established)
├── ClientHello → ServerHello → cert exchange → key exchange
└── TLS tunnel established. Everything encrypted from here. (~50-100ms)
```

### Step 3: Pod Sends Packet
```
Pod creates packet:
├── Layer 7: POST /v1/charges HTTP/1.1
├── Layer 4: Source port 49821, Dest port 443, TCP
├── Layer 3: Source IP 10.0.1.50, Dest IP 52.32.178.45
└── Layer 2: Source MAC (pod veth), Dest MAC (gateway)

Pod's route table: 52.x not local → send to default gateway (VPC router)
```

### Step 4: VPC Router
```
VPC Router:
├── Receives: src 10.0.1.50 → dst 52.32.178.45
├── Security Group: allows outbound 443? YES
├── NACL: allows outbound TCP 443? YES
├── Route table: 0.0.0.0/0 → tgw-xxxxxx → forwards to TGW
└── Time: <1ms
```

### Step 5: Transit Gateway
```
TGW:
├── Arrives on workload VPC attachment
├── Route table: 0.0.0.0/0 → inspection VPC
└── Forwards to inspection VPC. Time: ~0.1-0.5ms
```

### Step 6: Network Firewall
```
Network Firewall:
├── Stateless rules: allow TCP 443 outbound → PASS
├── Stateful rules: SNI = "api.stripe.com" → in allow-list → ALLOW
├── IPS signatures: clean
├── Logs: timestamp, src, dst, domain, action=ALLOW
└── Forwards to egress VPC. Time: ~1-2ms
```

### Step 7: NAT Gateway
```
NAT Gateway:
├── Translates: src 10.0.1.50:49821 → src 54.200.100.5:32768 (public IP)
├── Remembers mapping (for return traffic)
├── Route: 0.0.0.0/0 → Internet Gateway
└── Packet leaves AWS → internet → Stripe. Time: <1ms
```

### Step 8: Return Path
```
Stripe responds: src 52.32.178.45:443 → dst 54.200.100.5:32768
├── Internet → IGW → Egress VPC
├── NAT translates back: dst → 10.0.1.50:49821
├── TGW → Firewall (stateful: return traffic auto-allowed) → TGW → workload VPC
├── SG: stateful, return traffic auto-allowed
├── NACL: stateless, needs explicit ephemeral port rule
└── Packet arrives at pod. Response delivered.
```

### Complete Path Summary
```
OUTBOUND:
Pod → SG ✓ → NACL ✓ → VPC Router → TGW → Firewall ✓ → Egress VPC → NAT → IGW → Internet

RETURN:
Internet → IGW → NAT → TGW → Firewall (stateful) → TGW → VPC Router → NACL ✓ → SG (stateful) → Pod

5 SECURITY GATES (outbound):
1. Security Group (Layer 4: port allowed?)
2. NACL (Layer 3/4: subnet allows?)
3. TGW route table (Layer 3: route exists? segmentation)
4. Network Firewall (Layer 7: domain allowed?)
5. NAT exists (no NAT = no internet)

Every one must PASS. Any "no" = packet dropped.
```

### Internal Traffic Paths
```
Same VPC (same cluster):
  Pod A → kube-proxy/iptables → Pod B (direct, CNI)
  No TGW. No firewall. Just SG + network policy. <1ms

Different VPC (cross-service):
  Pod A → SG → TGW → [Firewall if cross-boundary] → TGW → SG → Pod B
  ~2-5ms

Same VPC different subnet:
  Pod A → SG → NACL → VPC Router → NACL → SG → Pod B
  Stays within VPC. <1ms
```

## Layer 4 vs Layer 7 - Why It Matters

### What Each Sees
```
LAYER 4 sees:                    LAYER 7 sees EVERYTHING L4 sees PLUS:
├── Source IP                    ├── URL: /api/v1/payments?amount=500
├── Destination IP               ├── HTTP method: GET, POST, PUT, DELETE
├── Source port                  ├── Headers: Host, Auth, Content-Type, Cookies
├── Destination port             ├── Body: {"card_number": "4111..."}
├── Protocol: TCP/UDP            ├── SNI: which domain
└── THAT'S IT.                   └── User-Agent: what client

Layer 4 = sees the ENVELOPE. Doesn't open it.
Layer 7 = opens the ENVELOPE and reads the LETTER.
```

### Security Implication
```
SQL injection: GET /api?id=1;DROP TABLE users
├── Layer 4 (SG): port 443 allowed? YES. Let through. CAN'T SEE SQL.
├── Layer 7 (WAF): reads URL → "DROP TABLE" detected → BLOCK.
└── Layer 4 is blind to application attacks.

Port scan: probe all ports
├── Layer 4 (SG): only 443 open, rest silently drop. STOPS IT.
├── Layer 7 (WAF): irrelevant (not HTTP content issue).
└── Different layers stop different attacks.
```

### ALB vs NLB
```
ALB (Layer 7):
├── Sees HTTP content. Routes by path/host/header.
├── Can: WAF, redirects, auth, sticky sessions, canary
└── Use for: web apps, REST APIs (95% of cases)

NLB (Layer 4):
├── Sees IP + port only. Routes by port.
├── Can: static IP, PrivateLink, extreme performance, TLS passthrough
└── Use for: non-HTTP, gRPC, static IP, millions req/sec
```

## WAF vs Network Firewall
```
WAF:             INBOUND from internet. Inspects HTTP (Layer 7).
Network FW:      OUTBOUND + EAST-WEST. Inspects traffic leaving/crossing VPCs.

WAF:             "should I let this web request IN?"
Network FW:      "should I let this traffic OUT or ACROSS?"

WAF protects:    your app FROM the internet (SQLi, XSS, bots)
Network FW:      your network FROM compromised workloads (exfiltration, lateral movement)

BOTH NEEDED. Different threats. Different positions in the flow.
```

## Interview One-Liner
> "Every packet passes through at least 5 security checkpoints: Security Group at the pod, NACL at the subnet, route table segmentation at TGW, Network Firewall for domain inspection, and NAT for controlled internet exit. Each is independent - if any one denies, the packet is dropped. I design security at every OSI layer: WAF at Layer 7 stops application attacks, SGs at Layer 4 control port access, route segmentation at Layer 3 prevents network reach. Each layer stops what the others can't see."
