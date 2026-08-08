# Amazon Bedrock - What It Is (Simple to Deep)

---

## What It Is

```
Bedrock = AWS's "model marketplace"
├── You want to use AI (Claude, Llama, Titan, etc.)
├── Instead of: hosting models yourself (GPU servers, ML expertise, $$$)
├── You use: Bedrock API → pick a model → send text → get response
├── AWS manages: the infrastructure, scaling, availability
└── You pay: per token (per word basically)

Think of it like:
├── You don't buy a power plant to get electricity
├── You plug into the GRID (Bedrock) and pay per unit consumed
└── The "power plants" are AI models made by different companies
```

---

## Similar Products (Competitors)

```
| Platform         | Models                  | Enterprise Controls      | Private Network |
|------------------|-------------------------|--------------------------|-----------------|
| Bedrock (AWS)    | Claude+Llama+Titan+Nova | IAM, guardrails, CloudTrail | PrivateLink ✅ |
| Azure OpenAI     | GPT-4 only (OpenAI)     | RBAC, content filters    | Private Endpoint ✅ |
| Vertex AI (GCP)  | Gemini (Google)         | IAM, DLP, VPC-SC         | VPC Service Controls ✅ |
| Anthropic direct | Claude only             | API key only             | No ❌ (internet) |
| OpenAI direct    | GPT only                | API key only             | No ❌ (internet) |

WHY BEDROCK FOR ENTERPRISE:
├── Multi-model (not locked to one provider)
├── Full AWS integration (IAM, PrivateLink, CloudTrail, KMS)
├── Guardrails native (PII filter, content filter)
├── Cost attribution (tags, CUR, per-team tracking)
└── Already in your AWS landing zone (no new vendor)
```

---

## Why 100+ Models?

```
Different companies make different AI models. Each good at different things.
Bedrock gives ACCESS to all through ONE API:

ANTHROPIC (Claude):
├── Haiku: fastest, cheapest (simple tasks)
├── Sonnet: balanced (most tasks, code, analysis)
├── Opus: smartest, slowest, expensive (complex reasoning)
└── Best for: coding, analysis, conversation, enterprise

META (Llama):
├── Open-source, good general purpose
├── Can fine-tune (customize for your data)
└── Best for: when you want to customize

AMAZON (Titan + Nova):
├── Titan Embeddings: converting text → numbers (for RAG/search)
├── Nova: multimodal (text + images)
└── Best for: embeddings, Amazon-native integration

MISTRAL:
├── Small, fast models
└── Best for: speed-critical, cost-sensitive

100+ models because: different versions + sizes + providers
```

---

## How You Use It (Developer Perspective)

```python
import boto3

client = boto3.client('bedrock-runtime', region_name='us-east-1')

response = client.converse(
    modelId='us.anthropic.claude-sonnet-4-20250514',
    messages=[{
        'role': 'user',
        'content': [{'text': 'What is a VPC?'}]
    }],
    inferenceConfig={
        'maxTokens': 1024    # ALWAYS SET THIS (cost control)
    }
)

answer = response['output']['message']['content'][0]['text']
# "A VPC is a virtual private cloud..."
```

No ML knowledge. No GPU. No model hosting. Just an API call.

---

## What YOU Architect (The Platform, Not the Model)

```
WHO can call it:
├── IAM policies: which roles can invoke bedrock:InvokeModel
├── Tiered access: devs get Haiku, seniors get Sonnet
└── SCP: only approved models enabled at account/OU level

HOW they call it:
├── PrivateLink: traffic never hits internet
├── API Gateway: centralized entry point (rate limiting, auth)
└── SDK: Converse API (always set maxTokens!)

WHAT happens to the data:
├── Guardrails: PII filtered before model sees it
├── Logging: every request logged (audit trail)
├── Data residency: model invoked in approved region only
└── Opt-out: prompts NOT used to train models

HOW MUCH it costs:
├── Per-token pricing (input tokens + output tokens)
├── Cost attribution: tag inference profiles by team
├── Budgets: per-team limits
└── Cross-region inference profiles: better availability

HOW it's monitored:
├── Token usage (CloudWatch per model per team)
├── Latency (model response time)
├── Throttling (hitting quotas?)
├── Guardrail blocks (how often?)
└── Cost burn rate (anomaly detection)
```

---

## Key Interview Points

```
├── Bedrock = managed AI model broker (like OpenRouter but enterprise)
├── One API (Converse) → pick any model → get response
├── ALWAYS set maxTokens (cost control, prevents quota exhaustion)
├── PrivateLink = traffic never on internet
├── Guardrails = PII, content, denied topics (native, not bolt-on)
├── Cost: per-token, attributable per team
├── Your job: architect the PLATFORM around it, not build models
└── "I don't build the engine. I build the road system."
```
