# Chapter 07: Kubernetes Pod Affinity & Pod Anti-Affinity — Co-Locating & Spreading Workloads

## Objective
Learn how to schedule Pods **relative to other running Pods** rather than node labels—using **`podAffinity`** to co-locate tightly coupled services (such as an API server and its in-memory cache) on the same node or zone, and **`podAntiAffinity`** to spread High-Availability (HA) replicas across nodes and isolate noisy neighbors using **`topologyKey`**.

---

## Part 1: Guided Walkthrough & Commands

### 1. How Pod Affinity & Anti-Affinity Work
While **Node Affinity** evaluates labels on **Nodes**, **Pod Affinity / Pod Anti-Affinity** evaluates labels on **other Pods** already running inside a topology domain:

- **`topologyKey`** defines the boundary ("same what?"):
  - `kubernetes.io/hostname` -> Same **Node**
  - `topology.kubernetes.io/zone` -> Same **Availability Zone**
  - Any custom node label key (e.g., `rack`) -> Same **Rack**
- **`podAffinity`**: *"Schedule me in the SAME topology domain where Pods matching `labelSelector` are already running."*
- **`podAntiAffinity`**: *"Do NOT schedule me in a topology domain where Pods matching `labelSelector` are already running."*

Check the built-in topology labels on your nodes first:

```bash
kubectl get nodes -L kubernetes.io/hostname,topology.kubernetes.io/zone
```

---

### 2. Hard `podAffinity`: Co-Locating App Pods with Their Cache

Suppose you have a `redis-cache` Deployment (`1` replica) running on whichever node the scheduler chose, and you want `checkout-api` (`3` replicas) to **always run on that exact same node** to eliminate cross-node network hops:

```bash
cat <<EOF > pod-affinity-demo.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis-cache
spec:
  replicas: 1
  selector:
    matchLabels:
      app: cache
  template:
    metadata:
      labels:
        app: cache
    spec:
      containers:
        - name: redis
          image: redis:7.2-alpine
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: checkout-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: checkout
  template:
    metadata:
      labels:
        app: checkout
    spec:
      affinity:
        podAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            - labelSelector:
                matchExpressions:
                  - key: app
                    operator: In
                    values: ["cache"]
              topologyKey: kubernetes.io/hostname
      containers:
        - name: api
          image: nginx:1.27-alpine
EOF

kubectl apply -f pod-affinity-demo.yaml
kubectl rollout status deployment/redis-cache
kubectl rollout status deployment/checkout-api

# Verify that ALL 3 checkout-api Pods landed on the EXACT same node as redis-cache!
kubectl get pods -o wide

# Clean up before testing Anti-Affinity
kubectl delete -f pod-affinity-demo.yaml
rm -f pod-affinity-demo.yaml
```

> **Note:** If `redis-cache` had `0` running Pods, `checkout-api` would remain **`Pending`** because `requiredDuringSchedulingIgnoredDuringExecution` requires at least one matching target Pod to exist in a topology domain!

---

### 3. Hard `podAntiAffinity`: Strictly One Replica per Node (High Availability)

In production, if `2` replicas of your authentication service land on the **same** node and that node crashes, the entire service goes down! Use **hard `podAntiAffinity`** so **at most 1 replica** runs per node (`kubernetes.io/hostname`):

```bash
# Count how many schedulable worker nodes you have (e.g., 2 workers)
kubectl get nodes --selector='!node-role.kubernetes.io/control-plane'

cat <<EOF > hard-pod-antiaffinity.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: auth-ha
spec:
  replicas: 2
  selector:
    matchLabels:
      app: auth-ha
  template:
    metadata:
      labels:
        app: auth-ha
    spec:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            - labelSelector:
                matchLabels:
                  app: auth-ha
              topologyKey: kubernetes.io/hostname
      containers:
        - name: auth
          image: httpd:2.4-alpine
EOF

kubectl apply -f hard-pod-antiaffinity.yaml
kubectl rollout status deployment/auth-ha

# Notice each replica landed on a DIFFERENT worker node!
kubectl get pods -l app=auth-ha -o wide
```

Now **scale `auth-ha` higher than your number of worker nodes** (for example, to `4` replicas on a 2-worker cluster) and watch what happens:

```bash
# Scale above available schedulable nodes
kubectl scale deployment auth-ha --replicas=4

# Extra Pods stay Pending because hard podAntiAffinity forbids 2 replicas on the same node!
kubectl get pods -l app=auth-ha -o wide
kubectl describe pods -l app=auth-ha | grep -A 3 -i "Events:" | tail -n 10

kubectl delete -f hard-pod-antiaffinity.yaml
rm -f hard-pod-antiaffinity.yaml
```

---

### 4. Soft `podAntiAffinity`: Spread Best-Effort Without Leaving Pods `Pending`

When you want replicas spread across nodes *if possible*, but still want extra replicas to start even when nodes are scarce, use **`preferredDuringSchedulingIgnoredDuringExecution`**:

```bash
cat <<EOF > soft-pod-antiaffinity.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-spread
spec:
  replicas: 4
  selector:
    matchLabels:
      app: web-spread
  template:
    metadata:
      labels:
        app: web-spread
    spec:
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 100
              podAffinityTerm:
                labelSelector:
                  matchLabels:
                    app: web-spread
                topologyKey: kubernetes.io/hostname
      containers:
        - name: web
          image: nginx:1.27-alpine
EOF

kubectl apply -f soft-pod-antiaffinity.yaml
kubectl rollout status deployment/web-spread

# All 4 Pods are Running AND balanced evenly across available worker nodes!
kubectl get pods -l app=web-spread -o wide

kubectl delete -f soft-pod-antiaffinity.yaml
rm -f soft-pod-antiaffinity.yaml
```

---

### 5. Cross-Namespace & Conflicting-Workload Isolation

By default, `podAffinity` / `podAntiAffinity` only inspects Pods in the **same Namespace**. To match Pods in **other namespaces**, add `namespaces: ["..."]` or `namespaceSelector: {}` (matches all namespaces):

```bash
kubectl create namespace team-data
kubectl create namespace team-api

# Launch a noisy CPU-heavy batch job in 'team-data'
kubectl run etl-cruncher -n team-data --image=busybox:1.36 --labels="workload=heavy-cpu" --command -- sleep 3600
kubectl wait --for=condition=Ready pod/etl-cruncher -n team-data --timeout=60s
kubectl get pod etl-cruncher -n team-data -o wide

# Launch a latency-sensitive API in 'team-api' that avoids ANY node running workload=heavy-cpu in ANY namespace!
cat <<EOF > cross-ns-antiaffinity.yaml
apiVersion: v1
kind: Pod
metadata:
  name: realtime-gateway
  namespace: team-api
spec:
  affinity:
    podAntiAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        - labelSelector:
            matchLabels:
              workload: heavy-cpu
          namespaceSelector: {}
          topologyKey: kubernetes.io/hostname
  containers:
    - name: gateway
      image: nginx:1.27-alpine
EOF

kubectl apply -f cross-ns-antiaffinity.yaml
kubectl wait --for=condition=Ready pod/realtime-gateway -n team-api --timeout=60s

# Verify etl-cruncher and realtime-gateway are on DIFFERENT nodes!
kubectl get pods -A -l 'workload=heavy-cpu' -o wide
kubectl get pod realtime-gateway -n team-api -o wide

# Clean up
kubectl delete namespace team-data team-api
rm -f cross-ns-antiaffinity.yaml
```

---

### 6. Guided Practice Exercise (Combining `podAntiAffinity` + `podAffinity`)

In real microservices, you often want **two rules on the same Pod**:
1. Spread `web-frontend` replicas away from each other (`podAntiAffinity`), **AND**
2. Keep each `web-frontend` close to an `in-memory-cache` (`podAffinity` — soft preference)!

```bash
# Step 1: Create custom rack labels on your 2 worker nodes so you can test custom topologyKeys
NODE1=$(kubectl get nodes --selector='!node-role.kubernetes.io/control-plane' -o jsonpath='{.items[0].metadata.name}')
NODE2=$(kubectl get nodes --selector='!node-role.kubernetes.io/control-plane' -o jsonpath='{.items[1].metadata.name}')
kubectl label node $NODE1 rack=rack-a
kubectl label node $NODE2 rack=rack-b

# Step 2: Deploy a 1-replica cache Pod and wait for it to be Ready
kubectl run edge-cache --image=redis:7.2-alpine --labels="tier=cache"
kubectl wait --for=condition=Ready pod/edge-cache --timeout=60s

# Step 3: Deploy 'store-ui' (2 replicas) that:
#  - Hard-spreads across nodes (podAntiAffinity on hostname)
#  - Soft-prefers the rack running tier=cache (podAffinity on rack)
cat <<EOF > combined-pod-affinity.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: store-ui
spec:
  replicas: 2
  selector:
    matchLabels:
      app: store-ui
  template:
    metadata:
      labels:
        app: store-ui
    spec:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            - labelSelector:
                matchLabels:
                  app: store-ui
              topologyKey: kubernetes.io/hostname
        podAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 80
              podAffinityTerm:
                labelSelector:
                  matchLabels:
                    tier: cache
                topologyKey: rack
      containers:
        - name: ui
          image: nginx:1.27-alpine
EOF

kubectl apply -f combined-pod-affinity.yaml
kubectl rollout status deployment/store-ui
kubectl get pods -o wide

# Step 4: Clean up
kubectl delete -f combined-pod-affinity.yaml
kubectl delete pod edge-cache
rm -f combined-pod-affinity.yaml
kubectl label node $NODE1 rack-
kubectl label node $NODE2 rack-
```

---
---

## Part 2: Final Assessment Tasks (No Help / No Hints)

> **Instructions:** Complete all of the tasks below on your own. **No hints, flags, YAML templates, or sample commands are provided.** Record every command, manifest file, and verification output.

1. **Task 1 — Low-Latency Co-Location (`podAffinity`):**
   Create a Namespace named `stream-app`. Inside `stream-app`, deploy a `1`-replica Deployment named `kafka-broker` (`redis:7.2-alpine`) labeled `component=broker`.
   Then deploy a `3`-replica Deployment named `stream-consumer` (`busybox:1.36`, running `sleep 3600`) with **hard `podAffinity`** (`kubernetes.io/hostname`) so every consumer Pod runs on the **exact same node** as `kafka-broker`. Prove all `4` Pods share the same node.

2. **Task 2 — Strict Anti-Colocation & Overflow Behavior (Hard `podAntiAffinity`):**
   Inside `stream-app`, create a Deployment named `payment-signer` (`httpd:2.4-alpine`) with **hard `podAntiAffinity`** preventing more than one `payment-signer` Pod per node (`kubernetes.io/hostname`):
   - First deploy with `2` replicas (or equal to your schedulable worker count) and verify every Pod sits on a **distinct** node.
   - Next, scale `payment-signer` to `(number of schedulable workers + 1)` replicas and prove that the extra Pod stays `Pending` due to `podAntiAffinity`. Scale it back down after capturing proof.

3. **Task 3 — Best-Effort HA Spreading (Soft `podAntiAffinity`):**
   Inside `stream-app`, create a `4`-replica Deployment named `catalog-web` (`nginx:1.27-alpine`) using **soft `podAntiAffinity`** (weight `100`, `topologyKey: kubernetes.io/hostname`) so Kubernetes balances replicas evenly across your worker nodes without leaving any Pod `Pending`. Verify all `4` Pods are `Running` and balanced.

4. **Task 4 — Cross-Namespace Workload Separation:**
   Create two Namespaces: `ml-training` and `voice-realtime`.
   - Launch a Pod `gpu-trainer` (`busybox:1.36`, `sleep 3600`) in `ml-training` with label `profile=noisy-neighbor`.
   - Launch a Deployment `sip-proxy` (`1` replica, `nginx:1.27-alpine`) in `voice-realtime` configured with **hard `podAntiAffinity`** across **all namespaces** so it **never** lands on any node running Pods labeled `profile=noisy-neighbor`.
   Prove `gpu-trainer` and `sip-proxy` are scheduled on **different nodes**, then clean up `stream-app`, `ml-training`, and `voice-realtime`.
