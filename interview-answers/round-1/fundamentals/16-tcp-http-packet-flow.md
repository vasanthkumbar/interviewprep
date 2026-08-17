# TCP, HTTP, HTTPS - Complete Packet Flow + OSI Layers

## Protocols at Different Layers

```
Layer 7 (Application):  HTTP, HTTPS, gRPC, WebSocket, DNS, MQTT, PostgreSQL
Layer 6 (Presentation): TLS (encryption wrapper)
Layer 4 (Transport):    TCP (reliable), UDP (fast)
Layer 3 (Network):      IP (addressing, routing)
Layer 2 (Data Link):    Ethernet, MAC addresses
Layer 1 (Physical):     Wire, fibre, radio
```

## TCP (Transmission Control Protocol)

```
Connection-based. Reliable. Ordered.

INCLUDES:
├── 3-way handshake: establish connection
├── Data transfer: sequence numbers, acknowledgments
├── Retransmission: lost packet → resend
├── Flow control: don't overwhelm receiver
├── Ordering: reassemble out-of-order packets
└── 4-way close: graceful termination

Full forms:
├── SYN = Synchronize (start)
├── ACK = Acknowledge (confirm)
├── FIN = Finish (end)
├── RST = Reset (abort immediately)
└── These are FLAGS in TCP header
```

## TCP 3-Way Handshake (Connection Open)

```
CLIENT → SERVER:  SYN        "I want to connect. Sequence starts at 100."
SERVER → CLIENT:  SYN-ACK    "OK. Acknowledge your 100. My sequence starts at 300."
CLIENT → SERVER:  ACK        "Connected."

After: connection OPEN. Data flows.
```

## TCP 4-Way Close (Connection End)

```
CLIENT → SERVER:  FIN    "I'm done sending."
SERVER → CLIENT:  ACK    "Got it."
SERVER → CLIENT:  FIN    "I'm done too."
CLIENT → SERVER:  ACK    "Closed."

OR abrupt: RST → immediate termination, no negotiation.
```

## UDP (User Datagram Protocol)

```
Connectionless. Fast. No guarantees.
├── No handshake (just send)
├── No acknowledgment (don't know if arrived)
├── No retransmission (lost = gone)
├── No ordering
└── Use: DNS, video, gaming, VoIP (speed > reliability)
```

## HTTP, TLS, HTTPS Relationship

```
HTTP  = application protocol (GET /api/users). Rides on TCP.
TLS   = encryption layer. Wraps HTTP. Makes it unreadable.
HTTPS = HTTP + TLS. Same content, encrypted.

TCP  = Layer 4 (transport - delivers reliably)
TLS  = Layer 6 (presentation - encrypts)
HTTP = Layer 7 (application - the actual content)

HTTPS = Layer 7 content inside Layer 6 encryption over Layer 4 transport.
```

## Complete Flow: https://payments.company.com/api/charge

```
STEP 1 - DNS: resolve payments.company.com → 52.1.2.3

STEP 2 - TCP (Layer 4): establish connection
├── SYN →  SYN-ACK ←  ACK →
└── Raw pipe open. Unencrypted.

STEP 3 - TLS (Layer 6): encrypt the pipe
├── ClientHello → (TLS 1.3, ciphers, SNI=payments.company.com)
├── ← ServerHello + Certificate
├── Client verifies cert
├── Key exchange (Diffie-Hellman → session key)
└── Encrypted tunnel ready.

STEP 4 - HTTP (Layer 7): send request inside tunnel
├── POST /api/charge HTTP/1.1
├── Headers + body
└── Encrypted on wire. Only endpoints read it.

STEP 5 - Response: same layers in reverse

STEP 6 - Close: keep-alive (reuse) or FIN/ACK/FIN/ACK (close)
```

## OSI Layers - Data Travels Down (Send) and Up (Receive)

```
SENDING (client, top to bottom - wrapping):
Layer 7: HTTP request created
Layer 6: TLS encrypts it
Layer 4: TCP adds port + sequence numbers
Layer 3: IP adds source/dest IP
Layer 2: Ethernet adds MAC addresses
Layer 1: Bits on wire

RECEIVING (server, bottom to top - unwrapping):
Layer 1: Receives bits
Layer 2: Strips Ethernet. Reads MAC.
Layer 3: Strips IP. Reads dest IP.
Layer 4: Strips TCP. Reads port. Reassembles.
Layer 6: TLS decrypts.
Layer 7: Reads HTTP. Processes.

Each layer wraps/unwraps its header. Nested envelopes.
```

## ALB in the Middle (Two Connections)

```
Client (down 7→1) → wire → ALB (up 1→7) → ALB (down 7→1) → wire → Pod (up 1→7)

ALB RECEIVES (Connection 1: Client → ALB):
├── Up to Layer 7: unwraps everything
├── Terminates TLS (Layer 6) → sees plain HTTP
├── Reads path, headers → makes routing decision
├── Applies WAF
└── Connection 1 done.

ALB SENDS (Connection 2: ALB → Pod):
├── Creates NEW TCP connection to pod
├── Down from Layer 7: new HTTP request (adds X-Forwarded-For)
├── Optional TLS to pod (or plain HTTP inside VPC)
├── New IP headers (src=ALB IP, dest=pod IP)
└── Pod receives on its side (up 1→7).

TWO SEPARATE CONNECTIONS:
├── Client thinks ALB is the server
├── Pod thinks ALB is the client
├── ALB: middleman seeing everything in plain text
└── NLB: doesn't do this. Passes same connection through (Layer 4 only).
```

## Non-HTTP Protocols (What NLB Handles)

```
Database: PostgreSQL (5432), MySQL (3306), Redis (6379)
Messaging: MQTT (1883), AMQP (5672), Kafka (9092)
Real-time: gaming (UDP), VoIP (UDP), video (UDP)
Legacy: SMTP (25), FTP (21), LDAP (389)
All ride on TCP or UDP. Not HTTP. Need NLB (not ALB).
```

## Interview One-Liner

> "Data travels down OSI layers on send (wrapping) and up on receive (unwrapping). HTTPS = HTTP (L7) inside TLS (L6) over TCP (L4). TCP starts with 3-way handshake for reliable connection. ALB terminates TLS, unwraps to Layer 7, reads HTTP, routes by content, creates new connection to target. NLB stays at Layer 4, passes connection through without unwrapping. Two connections with ALB, one connection with NLB."
