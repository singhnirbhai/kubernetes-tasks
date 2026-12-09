# Chapter 06: Node Labels, `nodeSelector`, Node Affinity & Node Anti-Affinity

## Objective
Learn how to classify worker nodes with **Node Labels**, pin Pods using simple **`nodeSelector`**, write expressive scheduling rules with **Node Affinity** (`required` vs `preferred`, `In`, `Exists`, `Gt`, `Lt`), enforce **Node Anti-Affinity** (using `NotIn` and `DoesNotExist` to keep workloads off specific nodes), and combine **Taints + Tolerations + Node Affinity** for dedicated node pools.

---

## Part 1: Guided Walkthrough & Commands

### 1. Labeling Worker Nodes & Inspecting Node Labels
Before scheduling Pods onto specific hardware or zones, nodes must carry descriptive labels:

```bash
# Identify two worker nodes
NODE1=$(kubectl get nodes --selector='!node-role.kubernetes.io/control-plane' -o jsonpath='{.items[0].metadata.name}')
NODE2=$(kubectl get nodes --selector='!node-role.kubernetes.io/control-plane' -o jsonpath='{.items[1].metadata.name}')
echo "NODE1=$NODE1 | NODE2=$NODE2"

# View built-in labels Kubernetes automatically attaches to every node
kubectl get nodes --show-labels

# Add custom labels to simulate hardware and zone differences
kubectl label node $NODE1 disk=ssd cpu-gen=5 tier=compute
kubectl label node $NODE2 disk=hdd cpu-gen=3 tier=memory spot=true

# Display custom label keys as columns
kubectl get nodes -L disk,cpu-gen,tier,spot
```

---

### 2. Simple Placement with `nodeSelector`
`nodeSelector` is the simplest way to constrain a Pod to nodes carrying exact `key: value` labels (only supports exact equality):

```bash
cat <<EOF > nodeselector-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: ssd-db
spec:
  nodeSelector:
    disk: ssd
  containers:
    - name: redis
      image: redis:7.2-alpine
EOF

kubectl apply -f nodeselector-pod.yaml
kubectl get pod ssd-db -o wide

# Clean up before exploring Node Affinity
kubectl delete pod ssd-db
rm -f nodeselector-pod.yaml
```

---

### 3. Node Affinity: `required` (Hard) vs `preferred` (Soft)

`spec.affinity.nodeAffinity` replaces `nodeSelector` with rich operators (`In`, `NotIn`, `Exists`, `DoesNotExist`, `Gt`, `Lt`) and supports **hard** and **soft** rules:

1. **`requiredDuringSchedulingIgnoredDuringExecution` (Hard):**
   - Pod **must** match the rule to be scheduled; otherwise it stays `Pending`.
   - `IgnoredDuringExecution` means if a node's label changes *after* the Pod starts running, the Pod is **not** evicted.
2. **`preferredDuringSchedulingIgnoredDuringExecution` (Soft):**
   - Scheduler **tries** to satisfy the preference (weighted `1`–`100`), but if no matching node is available, the Pod is still scheduled elsewhere instead of staying `Pending`.

```bash
cat <<EOF > node-affinity-demo.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: analytics-engine
spec:
  replicas: 3
  selector:
    matchLabels:
      app: analytics
  template:
    metadata:
      labels:
        app: analytics
    spec:
      affinity:
        nodeAffinity:
          # HARD RULE: Must run on a node whose 'cpu-gen' integer label is > 3 (NODE1 has cpu-gen=5)
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
              - matchExpressions:
                  - key: cpu-gen
                    operator: Gt
                    values: ["3"]
          # SOFT RULE: Prefer nodes with tier=compute (weight 80 out of 100)
          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 80
              preference:
                matchExpressions:
                  - key: tier
                    operator: In
                    values: ["compute"]
      containers:
        - name: engine
          image: nginx:1.27-alpine
EOF

kubectl apply -f node-affinity-demo.yaml
kubectl rollout status deployment/analytics-engine

# All 3 Pods must be on $NODE1 because only $NODE1 has cpu-gen > 3!
kubectl get pods -l app=analytics -o wide

kubectl delete -f node-affinity-demo.yaml
rm -f node-affinity-demo.yaml
```

> **AND vs OR Rule:**
> - Multiple rules inside the **same `matchExpressions` list** act as **logical AND** (all must match).
> - Multiple entries under **`nodeSelectorTerms`** act as **logical OR** (matching any one term is enough).

---

### 4. Node Anti-Affinity (`NotIn` & `DoesNotExist`)
Kubernetes does **not** have a separate `nodeAntiAffinity` field—instead, **Node Anti-Affinity** is implemented inside `nodeAffinity` using the negative operators **`NotIn`** and **`DoesNotExist`**!

Use Node Anti-Affinity when you want Pods to **avoid** specific nodes (for example: keeping critical databases off `spot=true` preemptible nodes or `disk=hdd` nodes):

```bash
cat <<EOF > node-antiaffinity-demo.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: critical-api
spec:
  replicas: 4
  selector:
    matchLabels:
      app: critical-api
  template:
    metadata:
      labels:
        app: critical-api
    spec:
      affinity:
        nodeAffinity:
          # HARD NODE ANTI-AFFINITY: Never schedule on any node that has the 'spot' label OR disk=hdd
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
              - matchExpressions:
                  - key: spot
                    operator: DoesNotExist
                  - key: disk
                    operator: NotIn
                    values: ["hdd"]
      containers:
        - name: api
          image: httpd:2.4-alpine
EOF

kubectl apply -f node-antiaffinity-demo.yaml
kubectl rollout status deployment/critical-api

# All 4 Pods avoid $NODE2 (spot=true, disk=hdd) and land on $NODE1 (or other non-spot nodes)!
kubectl get pods -l app=critical-api -o wide
```

Now test what happens when an **impossible** Node Affinity / Anti-Affinity requirement is given:

```bash
cat <<EOF > impossible-affinity.yaml
apiVersion: v1
kind: Pod
metadata:
  name: unschedulable-pod
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: hardware
                operator: In
                values: ["tpu-v5"]
  containers:
    - name: test
      image: busybox:1.36
      command: ["sleep", "3600"]
EOF

kubectl apply -f impossible-affinity.yaml

# Pod stays Pending! Inspect Events to read the exact scheduler failure reason
kubectl get pod unschedulable-pod
kubectl describe pod unschedulable-pod | tail -n 10

kubectl delete -f node-antiaffinity-demo.yaml
kubectl delete -f impossible-affinity.yaml
rm -f node-antiaffinity-demo.yaml impossible-affinity.yaml
```

---

### 5. Soft Node Anti-Affinity (Prefer Avoiding Specific Nodes)
What if you prefer to avoid `spot=true` nodes for non-critical Pods, **unless** no other node is available? Put `DoesNotExist` inside `preferredDuringSchedulingIgnoredDuringExecution`:

```bash
cat <<EOF > soft-node-antiaffinity.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: batch-worker
spec:
  replicas: 3
  selector:
    matchLabels:
      app: batch-worker
  template:
    metadata:
      labels:
        app: batch-worker
    spec:
      affinity:
        nodeAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 90
              preference:
                matchExpressions:
                  - key: spot
                    operator: DoesNotExist
      containers:
        - name: worker
          image: nginx:1.27-alpine
EOF

kubectl apply -f soft-node-antiaffinity.yaml
kubectl get pods -l app=batch-worker -o wide

kubectl delete -f soft-node-antiaffinity.yaml
rm -f soft-node-antiaffinity.yaml
```

---

### 6. Guided Practice Exercise: Dedicated Node Pattern (Taints + Tolerations + Node Affinity)
Remember from Chapter 05:
- **Taint + Toleration alone** keeps *other* Pods out of `$NODE1`, **but** does not stop your GPU Pod from accidentally landing on `$NODE2`.
- **Node Affinity alone** pulls your GPU Pod onto `$NODE1`, **but** does not stop random Pods from also landing on `$NODE1`.
- **Combining BOTH** achieves true **100% Node Dedication**!

```bash
# Step 1: Taint NODE1 exclusively for dedicated=ml:NoSchedule AND ensure it has label role=ml
kubectl taint nodes $NODE1 dedicated=ml:NoSchedule
kubectl label node $NODE1 role=ml

# Step 2: Deploy a regular app (no toleration, no affinity) -> lands ONLY on NODE2
kubectl create deployment regular-app --image=nginx:1.27-alpine --replicas=2
kubectl get pods -l app=regular-app -o wide

# Step 3: Deploy the dedicated ML app with BOTH Toleration + Node Affinity -> lands ONLY on NODE1
cat <<EOF > dedicated-ml.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ml-inference
spec:
  replicas: 2
  selector:
    matchLabels:
      app: ml-inference
  template:
    metadata:
      labels:
        app: ml-inference
    spec:
      tolerations:
        - key: "dedicated"
          operator: "Equal"
          value: "ml"
          effect: "NoSchedule"
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
              - matchExpressions:
                  - key: role
                    operator: In
                    values: ["ml"]
      containers:
        - name: ml
          image: httpd:2.4-alpine
EOF

kubectl apply -f dedicated-ml.yaml
kubectl get pods -o wide

# Step 4: Clean up Pods, Taints, and Custom Node Labels
kubectl delete deployment regular-app ml-inference
rm -f dedicated-ml.yaml
kubectl taint nodes $NODE1 dedicated=ml:NoSchedule-
kubectl label node $NODE1 disk- cpu-gen- tier- role-
kubectl label node $NODE2 disk- cpu-gen- tier- spot-
```

---
---

## Part 2: Final Assessment Tasks (No Help / No Hints)

> **Instructions:** Complete all of the tasks below on your own. **No hints, flags, YAML templates, or sample commands are provided.** Record every command, manifest file, and verification output.

1. **Task 1 — Cluster Node Taxonomy Setup:**
   Create a Namespace named `compute-grid`. Label two worker nodes in your cluster as follows:
   - **Worker A:** `storage=nvme`, `region=ap-south`, `node-cost=high`, `cpu-cores=16`
   - **Worker B:** `storage=sata`, `region=us-east`, `node-cost=low`, `cpu-cores=4`, `preemptible=true`
   Display a table of all nodes with columns showing `STORAGE`, `REGION`, `NODE-COST`, and `PREEMPTIBLE`.

2. **Task 2 — Hard Node Affinity (`In` & `Gt`):**
   Inside `compute-grid`, create a Deployment named `high-iops-db` with `2` replicas (`redis:7.2-alpine`) using **Node Affinity** (`requiredDuringSchedulingIgnoredDuringExecution`) that requires **both** `storage` to be `nvme` **and** `cpu-cores` to be strictly greater than `8`. Prove both Pods run exclusively on **Worker A**.

3. **Task 3 — Hard & Soft Node Anti-Affinity (`NotIn` & `DoesNotExist`):**
   Inside `compute-grid`, create two Deployments:
   - `zero-spot-api` (`3` replicas, `nginx:1.27-alpine`): Use **hard Node Anti-Affinity** so it **never** schedules onto any node that carries the `preemptible` label key OR has `storage=sata`.
   - `flexible-worker` (`3` replicas, `httpd:2.4-alpine`): Use **soft Node Anti-Affinity** (weight `100`) so it *prefers* nodes where `node-cost` is **not** `high`, yet can still schedule if needed.
   Verify the exact node placement of all `6` Pods.

4. **Task 4 — Multi-Term OR Logic vs Impossible Requirement:**
   Inside `compute-grid`, create a Pod named `multi-region-job` (`busybox:1.36`, `sleep 3600`) that can run if **either** `region` is `ap-south` **OR** `storage` is `sata` (using multiple `nodeSelectorTerms`). Verify it reaches `Running`.
   Then create a Pod named `broken-affinity` requiring `gpu-model` in `["a100"]`, verify it stays `Pending`, and capture the scheduler event message explaining why.

5. **Task 5 — Full Dedicated Node Isolation (Taint + Toleration + Node Affinity):**
   Taint **Worker A** with `workload=high-mem:NoSchedule`. Update or create a `2`-replica Deployment `in-memory-store` (`redis:7.2-alpine`) in `compute-grid` so that:
   - `in-memory-store` Pods **only** ever land on **Worker A**.
   - Any ordinary `2`-replica Deployment `web-smoke` (`nginx:1.27-alpine`) without tolerations **never** lands on **Worker A**.
   Prove both requirements via `kubectl get pods -n compute-grid -o wide`, then clean up the Namespace, taint, and all custom node labels.
