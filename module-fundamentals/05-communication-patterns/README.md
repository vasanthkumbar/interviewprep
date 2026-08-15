# Communication Patterns (Sync, Async, Service-to-Service)

## Pod-to-Pod Communication - All Methods

### Method 1: HTTP/REST (Synchronous - Most Common)
```
Pod A calls: http://users-service:8080/api/user/123
├── Synchronous: Pod A WAITS for response
├── Via: Kubernetes Service (ClusterIP) → routes to Pod B
├── With Istio: auto-upgraded to mTLS on the wire
├── Use when: need response immediately to proceed
└── 90% of microservice communication
```

### Method 2: gRPC (Synchronous - High Performance)
```
Pod A calls: users-service:50051 (gRPC port)
├── HTTP/2 + protobuf (binary, strongly typed, fast)
├── Bidirectional streaming supported
├── Works with Istio mTLS
├── Use when: high-perf internal calls, strict contracts, streaming
└── Common in: payment processing, ML inference, real-time pricing
```

### Method 3: Message Queue - Async (SQS, RabbitMQ, Kafka)
```
Pod A sends MESSAGE to queue → continues immediately (doesn't wait)
Pod B picks up message later → processes it
├── Decoupled: Pod A doesn't know if Pod B is alive
├── SQS: simple point-to-point queue
├── SNS + SQS: fan-out (one message → multiple queues)
├── Kafka/MSK: ordered streaming (replayable, high throughput)
├── RabbitMQ: traditional broker (routing, exchanges)
└── Use when: don't need immediate response, spike handling, guaranteed delivery
```

### Method 4: Event-Driven (EventBridge, SNS)
```
Pod A publishes EVENT: "order.created"
EventBridge routes to interested consumers
├── Loose coupling: producer doesn't know consumers
├── Multiple services react to same event independently
└── Use when: cross-service workflows, audit, analytics triggers
```

### Method 5: Service Mesh (Enhancement on HTTP/gRPC)
```
Same as Method 1/2 but with Istio adding:
├── mTLS (encryption + identity verification)
├── Automatic retries on failure
├── Circuit breaking (stop calling failed service)
├── Client-side load balancing
├── Distributed tracing (auto-injected)
└── Traffic shaping (canary: 10% to v2, 90% to v1)
```

### Method 6: WebSocket (Persistent Bidirectional)
```
Persistent two-way connection
├── Both sides send messages anytime
├── Use when: real-time (chat, live dashboards, notifications)
└── Less common for service-to-service. More for client-to-server.
```

## Sync vs Async - It's a Design Decision

```
NOT a setting or toggle. It's HOW YOU WRITE THE CODE.
The architecture decision determines the code pattern.
```

### Sync = Call and Wait
```python
def process_payment(user_id, amount):
    # BLOCKS until users-service responds
    user = requests.get(f"http://users-service:8080/api/user/{user_id}")
    if user.json()["balance"] < amount:
        return "insufficient funds"
    return "success"

# CHOSE sync because: need balance RIGHT NOW to decide.
# If users-service down: payment FAILS.
```

### Async = Send and Move On
```python
def process_payment(user_id, amount):
    result = charge_card(amount)
    # DON'T WAIT for email. Drop message and continue.
    sqs.send_message(
        QueueUrl="notifications-queue",
        MessageBody=json.dumps({"type": "payment_success", "user_id": user_id})
    )
    return "success"  # Returns immediately. Email sent later.

# CHOSE async because: user doesn't wait for email.
# If notification-service down: message sits in queue, processed later. Payment still succeeds.
```

## Decision Table

```
NEED                                    USE
────                                    ───
Immediate response needed               HTTP/REST or gRPC (sync)
High performance, typed contract        gRPC
Fire-and-forget                         SQS / Kafka (async)
One event, many consumers               SNS + SQS / EventBridge / Kafka
Guaranteed delivery + retry             SQS (built-in retry + DLQ)
Order matters                           Kafka / Kinesis (partitioned, ordered)
Service unreliable (circuit break)      Istio / service mesh
Real-time streaming both ways           WebSocket / gRPC streaming
```

## Real-World Architecture

```
SYNCHRONOUS (real-time path - user waiting):
├── API Gateway → auth-service (HTTP): validate JWT
├── API Gateway → payments-service (HTTP): process payment
├── payments-service → users-service (gRPC): fetch user (fast)
├── payments-service → fraud-service (gRPC): check fraud score
└── All via Istio: mTLS, retries, circuit breaking, tracing

ASYNCHRONOUS (background path - user NOT waiting):
├── payments-service → SQS → notifications: send email
├── payments-service → Kafka → analytics: log transaction
├── payments-service → SNS → [inventory + billing + audit]: fan-out
└── Decoupled: payment completes immediately, rest processes async

RULE OF THUMB:
├── User waiting? → sync (HTTP/gRPC)
├── User NOT waiting? → async (queue/event)
├── Need result RIGHT NOW to proceed? → sync
├── Can process later? → async
└── Start sync. Refactor to async when hitting scale.
```

## Pod-to-Pod with Istio (mTLS)

```
WITHOUT ISTIO:
├── Pod A → http://users-service:8080 (plain HTTP, unencrypted)
├── Anyone in cluster can sniff traffic
├── Any pod that reaches the URL can call it
└── Secured only by: network policy + SG

WITH ISTIO:
├── Pod A → http://users-service:8080 (app code unchanged)
├── Envoy sidecar INTERCEPTS:
│   ├── Encrypts with mTLS (automatic)
│   ├── Verifies Pod B's cert (is it really users-service?)
│   ├── Authorization policy checked (is Pod A allowed to call Pod B?)
│   └── On the wire: encrypted mTLS
├── App thinks: plain HTTP. Wire is: mTLS.
└── Zero code change. Platform delivers zero trust.
```

## What the Architect Provides

```
FOR SYNC:
├── Kubernetes Service (DNS: users-service → ClusterIP → pod)
├── Istio (mTLS, retry, circuit break, timeout)
└── Developer writes: HTTP/gRPC call

FOR ASYNC:
├── SQS queue / Kafka topic / SNS topic
├── IAM role for pod (IRSA) to send/receive
├── DLQ for failed messages
└── Developer writes: send_message() / poll()

ARCHITECT DECIDES:
├── "This call is sync, that event is async" (design the system)
├── Documents: architecture diagram (solid arrows = sync, dashed = async)
├── Provides: infrastructure (services, queues, topics, mesh)
├── Sets standards: "all sync calls through Istio with 3s timeout"
└── Developers implement using provided patterns
```

## Interview One-Liner
> "Synchronous for the real-time path where the user is waiting - HTTP or gRPC between services, secured by Istio mTLS. Asynchronous for everything else - SQS for point-to-point, SNS for fan-out, Kafka for ordered streaming. The decision: does the caller need the result right now? Service mesh handles retries, circuit breaking, and observability on the sync path. Queues provide guaranteed delivery and decoupling on the async path."
