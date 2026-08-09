# OOMKilled and CrashLoopBackOff - Full Detail

---

## OOMKilled

```
OOM = Out Of Memory
Killed = Kubernetes TERMINATES your pod forcefully

When a pod uses more memory than its LIMIT:
├── Kubernetes says: "you exceeded your allowance"
├── Kills the pod immediately (no graceful shutdown)
├── Pod restarts (CrashLoopBackOff if it keeps happening)
├── Exit code: 137
└── Like a prepaid electricity meter: exceed limit → power cut instantly
```

---

## How Memory Works Inside a Pod

```
EKS Node (EC2 instance - e.g., 16GB RAM total)
├── Pod 1 (your app - limit: 512MB)
│   └── Container (Docker)
│       └── Process (your app running)
│           └── Your code uses memory: variables, data, objects
│
├── Pod 2 (another app - limit: 1024MB)
├── Pod 3 (another app - limit: 256MB)
└── Remaining RAM: OS, kubelet, system

EACH POD: gets a SLICE of the node's memory.
LIMIT: maximum size of that slice.
Exceed it: killed.
```

---

## What Uses Memory Inside a Pod

```
EVERYTHING your code holds in variables = memory:

users = get_all_users()            # 10,000 objects → ~50MB
transactions = db.query(...)       # 100,000 rows → ~200MB
cache = {}                         # grows over time
file_content = open("big.csv").read()  # entire file → 100MB

Timeline under load:
├── Minute 0: pod starts. 80MB. Fine.
├── Minute 5: serving requests. 200MB. Fine.
├── Minute 10: busy. 400MB. Fine.
├── Minute 15: peak traffic. 500MB. Close.
├── Minute 16: big request. 550MB. OVER 512MB LIMIT.
├── OOMKilled.
├── Restarts. Back to 80MB. Cycle repeats.
└── "Works for 15 min then crashes" = memory growing until limit hit.
```

---

## Java-Specific OOMKill Problem

```
JVM uses MORE memory than just heap:

HEAP (-Xmx): where your application objects live
├── Controlled by -Xmx flag
├── Grows with traffic (more users = more objects)

OFF-HEAP: JVM needs this to function (NOT controlled by -Xmx)
├── Thread stacks: ~50MB (1MB per thread × 50 threads)
├── Metaspace: ~40MB (class definitions)
├── NIO buffers: ~30MB (network I/O)
├── GC overhead: ~30MB (garbage collector working)
├── Code cache: ~20MB (JIT compiled code)
└── TOTAL OFF-HEAP: ~150-200MB

THE TRAP:
├── Team sets: -Xmx512m (heap max 512MB)
├── Team sets: container limit 512MB
├── Under load: heap 480MB + off-heap 170MB = 650MB
├── 650MB > 512MB container limit → OOMKilled
├── -Xmx only controls HEAP. Off-heap is ADDITIONAL.
└── Container needs room for BOTH.

FIX:
├── WRONG: -Xmx512m in 512MB container (no room for off-heap)
├── RIGHT: -XX:MaxRAMPercentage=75 (use 75% for heap, 25% for off-heap)
│   Container 1024MB: heap gets 768MB, off-heap gets 256MB ✅
│   Change container to 2048MB: heap auto-adjusts to 1536MB ✅
├── Kubernetes config:
│   requests: 768Mi (normal usage - scheduler uses this)
│   limits: 1024Mi (hard cap with burst room)
└── Never hard-code -Xmx in containers. Use MaxRAMPercentage.
```

---

## Python OOMKill (Simpler - No JVM)

```
CAUSE: app uses more memory than container limit. No heap/off-heap split.

COMMON REASONS:
├── Loading too much data: read entire large file into memory
├── Memory leak: list/dict growing forever, never cleared
├── Too many concurrent requests: each holds data
├── Large ML model loaded (pandas DataFrame, numpy arrays)

CHECK:
├── kubectl top pod <pod-name>        → current usage
├── kubectl describe pod <pod-name>   → see OOMKilled + limits
├── Memory profiling: tracemalloc in code
└── Container Insights: memory trend over time

FIX:
├── Stream data (process line by line, not entire file)
├── Process in batches (1000 rows at a time, not 1M)
├── Fix leaks (find what accumulates, add max size / clear)
├── Increase limit if genuinely needs more
└── Scale horizontally (more pods = less traffic per pod)
```

---

## Requests vs Limits

```
resources:
  requests:
    memory: 768Mi    ← "I normally use this much"
  limits:
    memory: 1024Mi   ← "NEVER allow more than this"

REQUESTS:
├── Kubernetes uses to SCHEDULE (find node with enough free)
├── Pod GUARANTEED this much
├── Like booking a hotel room

LIMITS:
├── Hard ceiling. Exceed = killed.
├── Allows BURST above request (768 → up to 1024)
├── Like hotel: room is yours, can use lobby too (up to a point)

WHY DIFFERENT:
├── Same (512/512): no burst room. Any spike = killed.
├── Different (768/1024): handles traffic spikes without dying.
└── Request = normal. Limit = peak allowed.
```

---

## Platform Engineer's Responsibility

```
├── Define STANDARDS: "never use -Xmx, use MaxRAMPercentage"
├── Default Helm template: JVM flags pre-set correctly
├── CI/CD validation: reject -Xmx in container configs
├── Share knowledge: wiki page, team meeting
├── Prevent: every Java team hitting same issue
└── Solve ONCE for everyone. Platform thinking.
```

---

---

# CrashLoopBackOff

---

## What It Is

```
CrashLoopBackOff = pod keeps CRASHING, Kubernetes keeps RESTARTING it.
It's a SYMPTOM, not a cause. Something is making your app crash repeatedly.

THE LOOP:
1. Pod starts
2. Pod crashes (app exits with error)
3. Kubernetes restarts it (immediately)
4. Pod crashes again
5. Kubernetes: "wait 10 seconds before restarting"
6. Crashes again → wait 20s → crashes → wait 40s → 80s → 160s → 300s (cap)
7. Status: CrashLoopBackOff

THE BACKOFF:
├── Each restart: waits LONGER (0s → 10s → 20s → 40s → 80s → 160s → 300s max)
├── Kubernetes won't keep restarting every second forever
└── Caps at 5 minutes between attempts
```

---

## What CAUSES CrashLoopBackOff

```
ANYTHING that makes your app crash repeatedly:

1. OOMKilled (memory exceeded - one cause of crash loop)

2. App error on startup:
   ├── Can't connect to database (wrong host, credentials, network)
   ├── Missing environment variable (app expects DB_HOST, not set)
   ├── Missing config file (app looks for /app/config.yaml, not there)
   ├── Port already in use
   └── Code bug (unhandled exception on startup)

3. Health check failing:
   ├── Liveness probe fails → Kubernetes thinks pod is dead → kills it
   ├── Pod was fine, just slow to start (needs longer grace period)
   └── Keeps killed before fully ready

4. Permission errors:
   ├── App tries to write to /data → read-only filesystem
   ├── App tries to bind port 80 → not root, denied
   └── Crashes with permission error, restarts, same error

5. Image/config issues:
   ├── Image pulled but code inside crashes immediately
   ├── Wrong image tag deployed (old broken version)
   └── Bad build
```

---

## How to Tell OOMKilled vs App Error

```
kubectl describe pod <pod-name>

LOOK AT:

State:     Waiting
Reason:    CrashLoopBackOff          ← symptom (it's crash-looping)

Last State: Terminated
Reason:     OOMKilled                ← actual cause: MEMORY
Exit Code:  137                      ← 137 = killed by OS (memory)

OR:

Last State: Terminated
Reason:     Error                    ← actual cause: APP CRASHED
Exit Code:  1                        ← 1 = app exited with error
→ Check logs: kubectl logs <pod-name> --previous

SUMMARY:
├── Exit code 137 + OOMKilled → memory problem (increase limit or fix usage)
├── Exit code 1 + Error → app bug or config problem (check logs)
├── Exit code 0 but restarting → app exits cleanly but shouldn't
│   (missing CMD in Dockerfile, process finishes and exits)
└── CrashLoopBackOff = outer symptom. Exit code/reason = actual cause.
```

---

## Debug Steps

```
# Step 1: What's the status?
kubectl get pods
# NAME          READY   STATUS             RESTARTS   AGE
# my-app-xyz    0/1     CrashLoopBackOff   5          10m

# Step 2: WHY is it crashing?
kubectl describe pod my-app-xyz
# Look for: "Last State" → Reason (OOMKilled? Error?)
# Look for: "Exit Code" (137 = memory, 1 = app error)
# Look for: Events section (scheduling issues, image pull, probes)

# Step 3: What did the app say before dying?
kubectl logs my-app-xyz --previous
# Shows logs from the LAST crash (--previous = before restart)
# Might show: "ConnectionRefused: database", "KeyError: DB_HOST"

# Step 4: Fix based on cause
├── OOMKilled (137) → increase memory limit or fix memory usage
├── DB connection error → check hostname, credentials, SG, DNS
├── Missing env var → add to deployment YAML
├── Permission denied → fix filesystem permissions or runAsUser
├── Health check killing → increase initialDelaySeconds on liveness probe
└── Code bug → fix code, rebuild image, redeploy
```

---

## Common Fixes

```
| Cause                          | Exit Code | Fix                                       |
|--------------------------------|-----------|-------------------------------------------|
| OOMKilled                      | 137       | Increase memory limit or fix memory usage |
| Can't connect to DB            | 1         | Check DB host, SG, credentials, DNS       |
| Missing env var                | 1         | Add to deployment spec env/configmap      |
| Permission denied (filesystem) | 1         | Add securityContext.runAsUser or fix perms |
| Liveness probe killing pod     | 137       | Increase initialDelaySeconds (give startup time) |
| Image has bug                  | 1         | Fix code, rebuild, push new tag           |
| Config file missing            | 1         | Mount ConfigMap or fix path               |
| Port conflict                  | 1         | Change containerPort in spec              |
```

---

## Interview Line

> "CrashLoopBackOff is a symptom, not a cause. Pod keeps crashing, Kubernetes restarts with increasing backoff delay. Actual cause is in the exit code: 137 means OOMKilled (memory), 1 means application error. Debug: `kubectl describe pod` for reason and exit code, `kubectl logs --previous` for last crash output. Most common causes I've seen: JVM memory misconfiguration, missing environment variables, database connectivity in private subnets, and liveness probes killing slow-starting Java apps."
