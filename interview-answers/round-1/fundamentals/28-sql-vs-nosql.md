# SQL vs NoSQL Databases (When to Use Which)

## Core Difference
```
SQL (Relational): data has RELATIONSHIPS. JOIN, filter, aggregate.
NoSQL: data accessed by KEY. Simple lookups. Infinite scale.

ONE QUESTION:
"Do I need to JOIN data or query in complex ways?"
├── YES → SQL (PostgreSQL, Aurora, MySQL)
├── NO (just get/put by ID) → NoSQL (DynamoDB, Redis, MongoDB)
```

## When SQL
```
├── Orders (order→items→products→categories: relationships)
├── Users (user→addresses→payment methods→history: linked)
├── Financial transactions (ACID: all-or-nothing, consistency)
├── Reporting (SUM, AVG, GROUP BY, complex filters)
├── Multi-attribute search (price>50 AND brand=Nike AND rating>4)
├── Schema is KNOWN and STABLE
└── Rule: writing JOINs or complex WHERE → SQL
```

## When NoSQL
```
├── Session store (user_id → data. Get/put. No JOINs.)
├── Shopping cart (user_id → items. TTL. Fast.)
├── IoT/events (millions writes/sec. Append. Read by key+time.)
├── Preferences (user_123 → {theme:dark}. Key-value.)
├── Cache (product_id → details. Fast reads.)
├── Leaderboard (player → score. Sorted.)
├── Scale > query flexibility
└── Rule: "get by key / put by key" with no JOINs → NoSQL
```

## Wrong Choices
```
SQL for cart (wrong):
├── Overkill for simple key-value
├── Can't scale instantly on Black Friday
└── DynamoDB: instant scale, TTL, simpler.

NoSQL for orders (wrong):
├── "Orders last month where total>$500 with status pending"
├── DynamoDB can't do this efficiently
├── PostgreSQL: one SQL query. Done.
```

## AWS Database Mapping
```
ACCESS PATTERN              DATABASE              WHY
Relational + JOINs         Aurora PostgreSQL      Complex queries, ACID
Key-value + scale          DynamoDB              Instant scale, ms latency, TTL
Full-text search           OpenSearch            Facets, autocomplete, relevance
Cache (hot data)           ElastiCache Redis     Sub-ms, ephemeral
Document (flexible)        DocumentDB            MongoDB-compatible, nested JSON
Graph (connections)        Neptune               Social, recommendations
Time-series (metrics)      Timestream            IoT, metrics, time-based queries
File/blob storage          S3                    Objects, unlimited
```

## Interview One-Liner
```
"SQL when data has relationships and needs complex queries.
NoSQL when access is by key, needs infinite scale, patterns known upfront.
Match database to access pattern. Don't force relational into NoSQL
or simple key-value into SQL."
```
