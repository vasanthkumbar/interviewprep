# Azure OpenAI Service

## What It Is

Azure's managed service for OpenAI models (GPT-4, GPT-4o, DALL-E, Whisper). Enterprise-grade with Azure security, networking, and compliance.

## AWS Bedrock ↔ Azure OpenAI Comparison

| Feature | AWS Bedrock | Azure OpenAI |
|---------|------------|--------------|
| Models | Claude, Llama, Titan, Nova | GPT-4, GPT-4o, DALL-E |
| Multi-model | ✅ Multiple providers | OpenAI only |
| Guardrails | Bedrock Guardrails | Content Safety API |
| RAG | Knowledge Bases | Azure AI Search + OpenAI |
| Private access | PrivateLink | Private Endpoint |
| IaC | CloudFormation/CDK | ARM/Bicep/Terraform |
| Governance | IAM + Bedrock policies | Azure RBAC + Azure Policy |

## Enterprise Architecture

```
Azure OpenAI Enterprise Pattern:
├── Private Endpoint (no public internet access)
├── Managed Identity for authentication (no API keys in code)
├── Azure Policy: restrict to approved models only
├── Content Safety: PII filtering, harmful content blocking
├── Logging: Azure Monitor + Log Analytics (audit all usage)
├── Cost management: token quotas per deployment/team
└── RBAC: who can deploy models vs who can call them
```

## Key Interview Points

1. "Azure OpenAI for GPT models. Bedrock for Claude + multi-provider. Both enterprise-ready."
2. "Same enterprise patterns: private networking, guardrails, audit logging, cost control."
3. "For multi-cloud enterprise: might use Bedrock (Claude) + Azure OpenAI (GPT) depending on use case."
4. "Private Endpoint on Azure = PrivateLink on AWS. Same concept: service stays private."
