# Universal System Design Formula (Fits Any Problem)

## The Pattern (Same Every Time, Different Details)

> "Every system design question follows the same skeleton. Only the DETAILS change."

---

## The 6-Step Formula

```
STEP 1: CLARIFY (2 min)
├── Scale: how many users? (changes EVERYTHING)
├── Geography: local or global?
├── Availability: how critical? (social media ≠ payment system)
├── Budget: startup or enterprise?
├── Special constraints: real-time? compliance? offline support?
└── "These answers tell me if I'm building a bicycle or a spaceship."

STEP 2: IDENTIFY CORE ENTITIES + ACTIONS (1 min)
├── What are the NOUNS? (users, orders, recipes, drivers, restaurants)
├── What are the VERBS? (search, order, deliver, rate, cook, track)
├── What's the CRITICAL PATH? (the ONE flow that MUST work perfectly)
└── "The critical path gets the most attention. Everything else can degrade."

STEP 3: DRAW THE STANDARD SKELETON (2 min)
├── Users → DNS → CDN → LB → Compute → Database
├── Same boxes every time. Now fill with specifics.
└── "I start with this every time. Then customize per problem."

STEP 4: MAKE DECISIONS (10 min)
├── For each box: pick technology + WHY + WHY NOT alternative
├── Identify: sync (user waiting) vs async (background)
├── Identify: real-time vs eventual consistency
└── "Every choice has a reason tied to a requirement."

STEP 5: IDENTIFY WHAT'S UNIQUE (2 min)
├── E-commerce: payment idempotency + spike scaling
├── Food delivery: real-time location + driver matching
├── Chat: WebSocket fan-out + message ordering
├── Streaming: transcoding pipeline + CDN-heavy
├── THE UNIQUE PART is usually just 1-2 components.
└── "The rest is proven patterns I reuse."

STEP 6: NON-FUNCTIONALS (5 min)
├── Reliability: what if X dies?
├── Scalability: what at 10x?
├── Security: what's the attack surface?
├── Cost: what's expensive?
└── Same approach every time, different specifics.
```

---

## The Decision Matrix (Use for EVERY Component)

### Compute
```
├── Sustained traffic + multiple services → EKS/ECS
├── Simple + small team → Fargate
├── Event-triggered + bursty → Lambda
├── Legacy single process → EC2
└── MATCH: traffic pattern + team skills + number of services
```

### Database (Changes Most Per Problem)
```
├── Relationships + complex queries → PostgreSQL/Aurora
├── Key-value + fast + scale → DynamoDB
├── Full-text search + facets → OpenSearch/Elasticsearch
├── Time-series (metrics, IoT) → TimestreamDB
├── Graph (social connections) → Neptune
├── Document (flexible schema) → MongoDB/DocumentDB
├── Cache (hot data, sessions) → Redis
├── File/blob storage → S3
└── MATCH: access pattern, not brand loyalty
```

### Communication
```
├── User waiting for result → sync (HTTP/gRPC)
├── User NOT waiting → async (SQS/EventBridge)
├── One event, many consumers → SNS/EventBridge fan-out
├── Need ordering + replay → Kafka/Kinesis
├── Real-time to client → WebSocket/AppSync
└── MATCH: who needs the result and when
```

### Load Balancer
```
├── Path/host routing needed → ALB
├── Static IP / non-HTTP → NLB
├── Low-volume + serverless → API Gateway
└── Always ALB for web apps. Always.
```

---

## Applied to Different Problems

### E-Commerce
```
NOUNS: products, users, carts, orders, payments
CRITICAL PATH: browse → cart → checkout → payment
SPECIAL: spike handling (Black Friday), payment idempotency
DB: Aurora (products, orders), DynamoDB (cart), OpenSearch (search), Redis (cache)
ASYNC: email, analytics, warehouse notification
REAL-TIME: stock count (strong consistency at purchase)
```

### Food Delivery (Uber Eats / Deliveroo)
```
NOUNS: customers, restaurants, drivers, orders, menus
CRITICAL PATH: browse → order → restaurant confirms → driver assigned → delivered
SPECIAL: real-time location tracking, matching algorithm, ETA
DB: Aurora (users, restaurants, orders), DynamoDB (driver location - high write, TTL),
    Redis (ETAs, menu cache), OpenSearch (search by location + cuisine)
ASYNC: notifications, ratings, analytics, invoices
REAL-TIME: driver location → WebSocket to customer (live map)
UNIQUE: geo-matching (nearest driver within X km) → geohash in DynamoDB or Redis GEO
```

### Recipe System (AllRecipes / Cookpad)
```
NOUNS: recipes, users, ingredients, reviews, collections
CRITICAL PATH: search → view recipe → save/cook
SPECIAL: heavy search (by ingredient, dietary), user-generated content, SEO
DB: Aurora (recipes, users, reviews), OpenSearch (ingredient/dietary search),
    S3 (images, videos), Redis (popular recipes cache)
ASYNC: image processing, email digest, recommendation generation
REAL-TIME: not needed
UNIQUE: SEO → server-side rendering (Next.js or pre-render to S3 + CloudFront)
SIMPLER: no payment, no real-time. Could be monolith + Aurora + OpenSearch.
```

### Chat System (WhatsApp / Slack)
```
NOUNS: users, messages, channels/groups, media
CRITICAL PATH: send message → recipient receives instantly
SPECIAL: real-time delivery, ordering, read receipts, presence
DB: DynamoDB (messages - write-heavy, sorted by timestamp, partitioned by conversation),
    Redis (presence, unread counts), S3 (media), OpenSearch (message search)
ASYNC: push notifications (offline users), media processing, link previews
REAL-TIME: WebSocket per user. Message → fan-out to all recipients' connections.
UNIQUE: connection management (millions of WebSockets), message ordering per conversation
```

### Ride-Sharing (Uber / Lyft)
```
NOUNS: riders, drivers, trips, payments, locations
CRITICAL PATH: request → match driver → driver arrives → trip → payment
SPECIAL: real-time matching, location tracking, surge pricing, ETA
DB: Aurora (users, trips, payments), DynamoDB (driver locations - writes every 3s),
    Redis (surge zones, ETAs, available counts)
ASYNC: receipts, ratings, analytics, driver payouts
REAL-TIME: driver location → WebSocket to rider (live map)
UNIQUE: geo-matching + surge pricing (demand/supply ratio per zone)
```

### Video Streaming (Netflix / YouTube)
```
NOUNS: videos, users, metadata, subtitles, recommendations
CRITICAL PATH: search → play → stream smoothly
SPECIAL: massive storage, CDN-heavy, transcoding, personalization
DB: Aurora (users, metadata), DynamoDB (resume position, recommendations),
    OpenSearch (video search), S3 (video files)
ASYNC: transcoding (upload → Step Functions → ECS transcode → S3 → CDN)
REAL-TIME: adaptive bitrate streaming (HLS/DASH via CloudFront, not WebSocket)
UNIQUE: transcoding pipeline + CDN is 90% of architecture + recommendation ML batch
```

---

## The Key Insight

```
80% of every design is THE SAME:
├── CDN at edge
├── ALB for routing
├── Compute (EKS/Fargate/Lambda)
├── Database per service
├── Async for background
├── Auth, observability, deployment
└── Same patterns, same thumb rules

20% is UNIQUE per problem:
├── E-commerce: payment idempotency
├── Food delivery: driver geo-matching
├── Chat: WebSocket fan-out
├── Streaming: transcode pipeline
├── Ride-sharing: surge algorithm
└── THIS is where you spend design energy

FORMULA: solve the 80% with proven patterns. Focus discussion on the 20% that's interesting.
```

---

## One-Liner

> "80% of every system design is the same skeleton: CDN, load balancer, compute, database, async queues. The 20% that's unique is what makes each problem interesting. I focus my design energy on that 20%. The rest is proven patterns I reuse."
