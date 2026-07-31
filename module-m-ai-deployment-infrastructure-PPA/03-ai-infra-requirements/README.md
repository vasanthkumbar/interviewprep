# AI Infrastructure Requirements (General)

## What AI Workloads Need From Infrastructure

```
COMPUTE:
├── Training: GPU instances (P4d, P5, A100, H100) - expensive, burst usage
├── Inference: GPU (real-time) or CPU (batch, lighter models)
├── Data processing: large memory, fast storage (for data prep)
└── Scaling: auto-scale inference, schedule training jobs

STORAGE:
├── Training data: large datasets (TB-PB), S3/Azure Blob
├── Model artifacts: versioned model files (S3, model registry)
├── Feature store: prepared features for training/inference
└── Vector databases: for RAG/embedding search (OpenSearch, pgvector)

NETWORKING:
├── GPU cluster networking: high bandwidth between training nodes (EFA/InfiniBand)
├── Data pipeline: high throughput from storage to compute
├── Inference endpoint: low latency to consumers (PrivateLink, ALB)
├── Security: private endpoints only (model + data never on internet)
└── On-prem data access: DX/ER for training on on-prem datasets

SECURITY:
├── Data: encrypted at rest + in transit
├── Model: access control (who can invoke, who can modify)
├── Inference: input/output filtering (guardrails)
├── Audit: log all inference calls (compliance)
└── Network: VPC/VNet isolation, PrivateLink for APIs

OPERATIONS:
├── Model monitoring: drift detection, accuracy degradation
├── Cost tracking: GPU is expensive ($10-32/hr per instance)
├── Scheduling: training jobs in off-peak (Spot/low-priority VMs)
├── Versioning: model versions, A/B testing, rollback
└── CI/CD: pipeline from code → train → evaluate → deploy (MLOps)
```

## Enterprise AI Platform Components

```
┌─────────────────────────────────────────────────────────┐
│ AI PLATFORM INFRASTRUCTURE                               │
│                                                           │
│  Data Layer:                                             │
│  ├── Data Lake (S3/ADLS) - raw data                    │
│  ├── Feature Store - prepared features                  │
│  ├── Vector DB - embeddings for RAG                    │
│  └── Model Registry - versioned models                  │
│                                                           │
│  Compute Layer:                                          │
│  ├── Training cluster (GPU, ephemeral)                  │
│  ├── Inference endpoints (GPU/CPU, auto-scale)          │
│  ├── Data processing (Spark, Glue, Databricks)          │
│  └── Notebooks (SageMaker, Databricks)                  │
│                                                           │
│  Serving Layer:                                          │
│  ├── API Gateway (rate limiting, auth)                  │
│  ├── Model endpoint (SageMaker, Azure ML, Bedrock)     │
│  ├── Guardrails (input/output filtering)                │
│  └── Caching (reduce repeated inference costs)          │
│                                                           │
│  Governance Layer:                                       │
│  ├── Cost tracking per team/model                       │
│  ├── Access control (who can train vs invoke)           │
│  ├── Audit logging (all interactions)                    │
│  └── Model quality monitoring (drift, bias)             │
└─────────────────────────────────────────────────────────┘
```

## Key Interview Points

1. "AI infra = compute (GPU), storage (data lake + model registry), networking (private, low-latency), security (encrypted, access-controlled, audited)."
2. "My role: build the PLATFORM. Data scientists use it. I don't build the model - I build what it runs on."
3. "GPU is expensive ($10-32/hr). Key optimization: Spot/preemptible for training, auto-scale to zero when idle."
4. "Private endpoints for inference: model API never exposed to internet. PrivateLink for consumers."
5. "MLOps pipeline: code → train → evaluate → register → deploy. Same CI/CD principles as regular software."
