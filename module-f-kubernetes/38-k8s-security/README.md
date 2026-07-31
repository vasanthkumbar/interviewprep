# Kubernetes Security

## Pod Security

```
Pod Security Standards (PSS):
├── Privileged: no restrictions (avoid in production)
├── Baseline: prevents known privilege escalations
└── Restricted: hardened (recommended for production)

Key restrictions:
├── Don't run as root (runAsNonRoot: true)
├── Read-only root filesystem (readOnlyRootFilesystem: true)
├── Drop all capabilities (drop: ["ALL"])
├── No host networking/PID/IPC
└── No privilege escalation (allowPrivilegeEscalation: false)
```

## Admission Controllers

```
Validate/mutate pods BEFORE they're created:
├── OPA Gatekeeper: policy-as-code (Rego language)
├── Kyverno: K8s-native policies (YAML, simpler than OPA)
└── Pod Security Admission: built-in (PSS enforcement)

Examples:
├── "All pods must have resource limits" (prevent resource exhaustion)
├── "No images from public registries" (only private ECR)
├── "Must have specific labels" (team, app, environment)
└── "No privileged containers" (prevent host access)
```

## Image Security

```
├── Pull from private ECR only (not Docker Hub directly)
├── Image scanning: ECR scans on push (vulnerabilities)
├── Image signing: verify images haven't been tampered
├── Immutable tags: use digest (@sha256:...) not :latest
└── Admission policy: deny images without scan or from untrusted repos
```

## Secrets

```
K8s Secrets: base64 encoded (NOT encrypted at rest by default!)
├── Enable etcd encryption (EKS does this by default)
├── Better: use AWS Secrets Manager + CSI driver
├── Secrets Store CSI: mounts AWS secrets as files in pods
└── Never put secrets in: ConfigMaps, env vars in manifests, Git
```

## IRSA (IAM Roles for Service Accounts)

```
Per-pod IAM permissions:
├── ServiceAccount → annotated with IAM role ARN
├── Pod assumes that role via OIDC
├── Least privilege: each service gets only what it needs
└── Replaces: node role (overly broad for all pods on that node)
```

## Key Interview Points

1. "Pod Security Standards (Restricted) in production. No root, no privilege escalation, read-only FS."
2. "Admission controllers (OPA/Kyverno) enforce: only private ECR images, resource limits, labels."
3. "IRSA for least privilege: each pod gets its own IAM role, not the node's broad role."
4. "Secrets via Secrets Manager CSI driver, not raw K8s Secrets (which are just base64)."
5. "Image scanning on push (ECR). Deny deployment of unscanned or high-severity images."
