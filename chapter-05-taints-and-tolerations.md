# Chapter 05: Kubernetes Taints & Tolerations — Controlling Node Repulsion & Eviction

## Objective
Learn how **Taints** (applied to Nodes) and **Tolerations** (configured on Pods) work together so a node can **repel** Pods that do not explicitly tolerate it—covering all three taint effects (`NoSchedule`, `PreferNoSchedule`, and `NoExecute`), `Equal` vs `Exists` operators, `tolerationSeconds`, and real-world dedicated node isolation.

---

## Part 1: Guided Walkthrough & Commands

### 1. Multi-Node Cluster Check (Required for Chapters 05–09)
Scheduling and node maintenance labs work best with **at least 2 worker nodes** (3 nodes total recommended). Check your current cluster nodes:

```bash
# View all nodes, their roles, and status
kubectl get nodes -o wide

# Inspect existing taints across all nodes (notice the control-plane node usually has a NoSchedule taint!)
kubectl get nodes -o custom-columns="NAME:.metadata.name,TAINTS:.spec.taints"
```

> **Need a multi-node cluster locally?**
> - **Minikube:** `minikube start --nodes 3 -p k8s-lab`
> - **Kind:** Create a 3-node cluster (1 control-plane + 2 workers) using `kind create cluster --config` with 1 `control-plane` and 2 `worker` roles.
>
> *(If you only have a single-node cluster, you can still practice Taints & Tolerations by tainting and untainting your node carefully, though a 2–3 node cluster lets you observe Pods jumping between nodes.)*

Let's store two worker node names in shell variables so the commands below work cleanly on any cluster:

```bash
# Pick your first two non-control-plane worker nodes automatically
NODE1=$(kubectl get nodes --selector='!node-role.kubernetes.io/control-plane' -o jsonpath='{.items[0].metadata.name}')
NODE2=$(kubectl get nodes --selector='!node-role.kubernetes.io/control-plane' -o jsonpath='{.items[1].metadata.name}')
echo "Worker 1: $NODE1 | Worker 2: $NODE2"
```

---

### 2. How Taints & Tolerations Work
- **Taint** (on a **Node**): *"Keep Pods away unless they have a matching key!"*
- **Toleration** (on a **Pod**): *"I am allowed to be scheduled onto a node with this matching taint."*
- **Crucial Rule:** A Toleration **permits** scheduling onto a tainted node—it does **not guarantee** the Pod will land on that node (it can still land on an untainted node unless combined with Node Affinity!).

| Taint Effect | New Pods Without Toleration | Existing Running Pods Without Toleration |
| :--- | :--- | :--- |
| **`NoSchedule`** | Strictly blocked (`Pending` if no other node fits) | Keep running undisturbed |
| **`PreferNoSchedule`** | Soft preference to avoid; scheduled there only if no other node has capacity | Keep running undisturbed |
| **`NoExecute`** | Strictly blocked | **Immediately evicted** (unless they specify `tolerationSeconds`) |

---

### 3. Applying, Inspecting & Removing Taints (`NoSchedule`)

```bash
# Apply a NoSchedule taint to NODE1 so only GPU workloads may land there
kubectl taint nodes $NODE1 hardware=gpu:NoSchedule

# Verify the taint on NODE1
kubectl describe node $NODE1 | grep -A 3 -i taints
kubectl get nodes -o custom-columns="NAME:.metadata.name,TAINTS:.spec.taints"
```

Now deploy Pods **without** a toleration and observe where Kubernetes schedules them:

```bash
# Launch a Deployment with 4 replicas and NO tolerations
kubectl create deployment normal-web --image=nginx:1.27-alpine --replicas=4
kubectl rollout status deployment/normal-web

# Check which node every Pod landed on — ZERO Pods should land on $NODE1!
kubectl get pods -l app=normal-web -o wide
```

Now create a Pod **with** a matching `Equal` toleration:

```bash
cat <<EOF > gpu-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: gpu-trainer
spec:
  containers:
    - name: trainer
      image: busybox:1.36
      command: ["sleep", "3600"]
  tolerations:
    - key: "hardware"
      operator: "Equal"
      value: "gpu"
      effect: "NoSchedule"
EOF

kubectl apply -f gpu-pod.yaml
kubectl get pod gpu-trainer -o wide
```

> Notice: `gpu-trainer` *is allowed* on `$NODE1`, though Kubernetes may place it on `$NODE2` because tolerations do not force placement.

---

### 4. `Equal` vs `Exists` Operators in Tolerations

- `operator: "Equal"` (default): Both `key` and `value` must match the taint (along with `effect`, if specified).
- `operator: "Exists"`: Matches any value for that `key` (**must NOT include `value:`** in the YAML!).
- Empty `key: ""` with `operator: "Exists"` (and no `effect`): Tolerates **every taint** in the cluster (used by system DaemonSets).

```bash
cat <<EOF > ops-toleration-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: hardware-inspector
spec:
  containers:
    - name: inspector
      image: busybox:1.36
      command: ["sleep", "3600"]
  tolerations:
    # Matches any taint with key "hardware" regardless of its value or effect
    - key: "hardware"
      operator: "Exists"
EOF

kubectl apply -f ops-toleration-pod.yaml
kubectl get pod hardware-inspector -o wide
```

---

### 5. Testing `PreferNoSchedule` (Soft Taint)

Remove the `NoSchedule` taint from `$NODE1`, apply `PreferNoSchedule`, and see what happens when cluster nodes are tested:

```bash
# Remove the previous taint (note the trailing '-' sign!)
kubectl taint nodes $NODE1 hardware=gpu:NoSchedule-

# Apply a soft PreferNoSchedule taint on BOTH workers temporarily or on NODE1
kubectl taint nodes $NODE1 tier=expensive:PreferNoSchedule

# Deploy 4 Pods without tolerations — scheduler tries to place all of them on $NODE2!
kubectl create deployment soft-test --image=nginx:1.27-alpine --replicas=4
kubectl get pods -l app=soft-test -o wide

# Clean up before testing NoExecute
kubectl delete deployment normal-web soft-test
kubectl delete pod gpu-trainer hardware-inspector
rm -f gpu-pod.yaml ops-toleration-pod.yaml
kubectl taint nodes $NODE1 tier=expensive:PreferNoSchedule-
```

---

### 6. Testing `NoExecute` & `tolerationSeconds` (Live Eviction!)

Unlike `NoSchedule`, **`NoExecute` evicts already-running Pods** that do not tolerate the taint! Let's observe this live:

```bash
# Step 1: Create two Pods targeted/placed on the cluster:
# Pod A has NO toleration; Pod B tolerates maintenance=true:NoExecute for only 15 seconds
cat <<EOF > noexecute-demo.yaml
apiVersion: v1
kind: Pod
metadata:
  name: fragile-pod
  labels:
    demo: noexecute
spec:
  nodeName: $NODE1
  containers:
    - name: app
      image: nginx:1.27-alpine
---
apiVersion: v1
kind: Pod
metadata:
  name: graceful-pod
  labels:
    demo: noexecute
spec:
  nodeName: $NODE1
  containers:
    - name: app
      image: nginx:1.27-alpine
  tolerations:
    - key: "maintenance"
      operator: "Equal"
      value: "true"
      effect: "NoExecute"
      tolerationSeconds: 15
EOF

kubectl apply -f noexecute-demo.yaml
kubectl wait --for=condition=Ready pod -l demo=noexecute --timeout=60s
kubectl get pods -l demo=noexecute -o wide
```

Now taint `$NODE1` with `NoExecute` and watch what happens immediately vs after 15 seconds:

```bash
# Apply NoExecute taint to NODE1
kubectl taint nodes $NODE1 maintenance=true:NoExecute

# Check immediately: 'fragile-pod' is terminating/gone right away, while 'graceful-pod' stays alive for 15s!
kubectl get pods -l demo=noexecute -o wide

# Wait 20 seconds and check again — 'graceful-pod' has now also been evicted!
sleep 20
kubectl get pods -l demo=noexecute -o wide

# Clean up the taint and manifest
kubectl taint nodes $NODE1 maintenance=true:NoExecute-
kubectl delete pod fragile-pod graceful-pod --ignore-not-found
rm -f noexecute-demo.yaml
```

---

### 7. Guided Practice Exercise (Step-by-Step)

Simulate reserving `$NODE2` exclusively for `payment` workloads using taints, and verify both isolation and cleanup:

```bash
# 1. Taint NODE2 with app=payment:NoSchedule
kubectl taint nodes $NODE2 app=payment:NoSchedule

# 2. Deploy a regular 3-replica Deployment (no tolerations) — all 3 Pods avoid NODE2
kubectl create deployment public-api --image=httpd:2.4-alpine --replicas=3
kubectl get pods -l app=public-api -o wide

# 3. Create a Pod with a matching toleration and verify it can run even if NODE1 is also tainted
kubectl apply -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: payment-worker
spec:
  containers:
    - name: worker
      image: nginx:1.27-alpine
  tolerations:
    - key: "app"
      operator: "Equal"
      value: "payment"
      effect: "NoSchedule"
EOF

kubectl get pod payment-worker -o wide

# 4. Clean up all resources and remove the taint
kubectl delete deployment public-api
kubectl delete pod payment-worker
kubectl taint nodes $NODE2 app=payment:NoSchedule-
```

---
---

## Part 2: Final Assessment Tasks (No Help / No Hints)

> **Instructions:** Complete all of the tasks below on your own. **No hints, flags, YAML templates, or sample commands are provided.** Record every command, manifest file, and verification output.

1. **Task 1 — Cluster Taint Audit & Dedicated Compliance Node:**
   Create a Namespace named `sec-ops`. Select one worker node in your cluster and apply a taint so that **no new Pod can be scheduled** onto it unless it explicitly matches key `compliance`, value `pci-dss`, and effect `NoSchedule`. Display a custom table of all cluster nodes showing each node's name and its current taints.

2. **Task 2 — Proving Node Repulsion:**
   Inside `sec-ops`, create a Deployment named `public-portal` with `4` replicas using `nginx:1.27-alpine` and **zero tolerations**. Prove via `kubectl` output that all `4` Pods are `Running` and **none** of them landed on your tainted compliance node.

3. **Task 3 — Exact vs Wildcard Tolerations:**
   Inside `sec-ops`, create two standalone Pods using `busybox:1.36` (running `sleep 3600`):
   - `audit-strict`: Must tolerate **only** the exact taint `compliance=pci-dss:NoSchedule` using the `Equal` operator.
   - `audit-wildcard`: Must tolerate **any** taint with the key `compliance` regardless of value or effect.
   Verify both Pods reach `Running` state.

4. **Task 4 — Live `NoExecute` Eviction & `tolerationSeconds`:**
   Choose your second worker node (or any untainted worker node) and deploy two standalone Pods directly onto that node inside `sec-ops`:
   - `cache-ephemeral` (`redis:7.2-alpine`) with **no** tolerations.
   - `cache-graceful` (`redis:7.2-alpine`) with a toleration allowing `incident=power-loss:NoExecute` for **exactly `20` seconds**.
   Once both Pods are `Running`, apply the taint `incident=power-loss:NoExecute` to that node. Capture two snapshots of `kubectl get pods -n sec-ops -o wide`:
   - Snapshot A (within `5` seconds of tainting): showing `cache-ephemeral` terminated/evicted while `cache-graceful` is still `Running`.
   - Snapshot B (after `25` seconds): showing `cache-graceful` has also been evicted.

5. **Task 5 — Multi-Taint Node & Cleanup:**
   Add a second taint `tier=gold:PreferNoSchedule` onto your `compliance=pci-dss:NoSchedule` node, verify both taints coexist on the node, then remove **only** the `tier` taint while keeping `compliance`, and finally remove all custom taints and delete the `sec-ops` Namespace so your cluster returns to a clean state.
