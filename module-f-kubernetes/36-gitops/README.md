# GitOps Deployment

## What It Is

```
GitOps = Git is the single source of truth for desired cluster state.
├── Desired state in Git (manifests, Helm charts, Kustomize)
├── Agent in cluster watches Git for changes
├── Agent applies changes automatically (reconciliation)
├── No manual kubectl apply. No CI pipeline pushing to cluster.
└── Git history = deployment history = audit trail
```

## Tools

| Tool | Approach | When |
|------|----------|------|
| ArgoCD | Pull-based, UI + CLI, app-centric | Most popular. Rich UI. |
| Flux | Pull-based, CLI only, composable | Lighter weight. Good for simple setups. |

## ArgoCD Pattern

```
Git Repo (source of truth)
├── environments/
│   ├── dev/          (Kustomize overlay)
│   ├── staging/      (Kustomize overlay)
│   └── production/   (Kustomize overlay)
├── base/             (shared manifests)
└── charts/           (Helm charts)

ArgoCD (in cluster):
├── Watches Git repo
├── Compares: what's in Git vs what's in cluster
├── If different: syncs (applies changes)
├── Self-healing: if someone changes cluster manually, ArgoCD reverts
└── Promotes: merge PR to production/ → auto-deploys to prod cluster
```

## Promotion Strategy

```
Dev → Staging → Prod:
├── Developer commits to dev/ overlay in Git
├── ArgoCD syncs to dev cluster (automatic)
├── Team validates in dev
├── PR: copy changes from dev/ to staging/ (reviewed)
├── ArgoCD syncs to staging cluster
├── QA validates in staging
├── PR: copy changes to production/ (approved by lead + SRE)
├── ArgoCD syncs to production cluster
└── Rollback: revert Git commit → ArgoCD reverts cluster
```

## Key Interview Points

1. "Git = source of truth. No manual kubectl. No CI pushing to cluster directly."
2. "Pull-based: agent IN cluster pulls from Git (more secure than push from outside)."
3. "Self-healing: manual cluster changes get reverted automatically (prevents drift)."
4. "Promotion via PRs: dev/ → staging/ → production/ overlays in same repo."
5. "Rollback = git revert. Simple. No remembering what was deployed before."
