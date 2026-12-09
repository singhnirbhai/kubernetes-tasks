# Chapter 08: Kubernetes Node Maintenance — Cordon, Uncordon & Drain

## Objective
Learn how cluster administrators safely take worker nodes offline for OS patching, kernel upgrades, or hardware replacement using **`kubectl cordon`**, **`kubectl uncordon`**, and **`kubectl drain`**—understanding how each command affects existing vs new Pods, DaemonSets, standalone Pods, `emptyDir` volumes, and `PodDisruptionBudget` (PDB) protections.

---

## Part 1: Guided Walkthrough & Commands

### 1. Comparing `cordon`, `uncordon`, and `drain`

| Command | Marks Node `SchedulingDisabled`? | Evicts Running Pods? | Typical Use Case |
| :--- | :--- | :--- | :--- |
| **`kubectl cordon <node>`** | Yes (`spec.unschedulable: true`) | **No** (existing Pods keep running) | Stop sending *new* Pods to a node while investigating an issue |
| **`kubectl drain <node>`** | Yes (automatically cordons first) | **Yes** (gracefully evicts Pods) | Safely empty a node before rebooting, upgrading, or decommissioning it |
| **`kubectl uncordon <node>`** | No (restores `Ready`) | **No** | Bring a repaired/upgraded node back into service for new Pods |

Identify your worker nodes first:

```bash
NODE1=$(kubectl get nodes --selector='!node-role.kubernetes.io/control-plane' -o jsonpath='{.items[0].metadata.name}')
NODE2=$(kubectl get nodes --selector='!node-role.kubernetes.io/control-plane' -o jsonpath='{.items[1].metadata.name}')
echo "NODE1=$NODE1 | NODE2=$NODE2"
kubectl get nodes -o wide
```

---

### 2. Using `kubectl cordon` (Stop New Scheduling, Keep Existing Pods Alive)

```bash
# Step 1: Launch a 4-replica Deployment across your worker nodes
kubectl create deployment web-cluster --image=nginx:1.27-alpine --replicas=4
kubectl rollout status deployment/web-cluster
kubectl get pods -l app=web-cluster -o wide

# Step 2: Cordon NODE1 so NO new Pods can be scheduled onto it
kubectl cordon $NODE1

# Notice NODE1 now shows "Ready,SchedulingDisabled"!
kubectl get nodes

# Step 3: Check existing Pods — Pods already on NODE1 are STILL Running!
kubectl get pods -l app=web-cluster -o wide

# Step 4: Scale up to 8 replicas — ALL 4 new Pods skip NODE1 and land on NODE2!
kubectl scale deployment web-cluster --replicas=8
kubectl rollout status deployment/web-cluster
kubectl get pods -l app=web-cluster -o wide
```

---

### 3. Using `kubectl uncordon` (Re-Enable Scheduling)

```bash
# Uncordon NODE1 so it returns to 'Ready'
kubectl uncordon $NODE1
kubectl get nodes

# Important observation: Existing Pods on NODE2 do NOT automatically rebalance back to NODE1!
kubectl get pods -l app=web-cluster -o wide

# However, if you trigger a rollout restart (or scale up further), new Pods CAN use NODE1 again
kubectl rollout restart deployment/web-cluster
kubectl rollout status deployment/web-cluster
kubectl get pods -l app=web-cluster -o wide
```

---

### 4. Using `kubectl drain` (Graceful Node Evacuation)

Before draining `$NODE1`, let's see what happens when a node has:
1. **Deployment-managed Pods** (safely recreated on `$NODE2`)
2. **Cluster DaemonSets** (like `kube-proxy` or CNI agents — blocked unless `--ignore-daemonsets` is passed)
3. **A Pod using `emptyDir`** (blocked unless `--delete-emptydir-data` is passed)
4. **A standalone "naked" Pod** (blocked unless `--force` is passed — and **permanently lost**!)

Let's test this step by step:

```bash
# Create a standalone Pod with an emptyDir volume pinned to NODE1
cat <<EOF > scratch-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: scratch-worker
spec:
  nodeName: $NODE1
  containers:
    - name: worker
      image: busybox:1.36
      command: ["sleep", "3600"]
      volumeMounts:
        - name: cache-vol
          mountPath: /tmp/cache
  volumes:
    - name: cache-vol
      emptyDir: {}
EOF

kubectl apply -f scratch-pod.yaml
kubectl wait --for=condition=Ready pod/scratch-worker --timeout=60s

# Step 1: Try draining WITHOUT safety flags — notice Kubernetes protects you and explains why it refused!
kubectl drain $NODE1

# Step 2: Try adding --ignore-daemonsets only — still warns about emptyDir & standalone Pod!
kubectl drain $NODE1 --ignore-daemonsets

# Step 3: Preview with --dry-run=client, then run full drain with --ignore-daemonsets --delete-emptydir-data --force
kubectl drain $NODE1 --ignore-daemonsets --delete-emptydir-data --force --dry-run=client
kubectl drain $NODE1 --ignore-daemonsets --delete-emptydir-data --force
```

Verify the aftermath of `drain`:

```bash
# 1. NODE1 is now Ready,SchedulingDisabled
kubectl get nodes

# 2. Deployment Pods from web-cluster were gracefully moved to NODE2 (all 8 replicas healthy!)
# 3. Standalone 'scratch-worker' Pod is GONE permanently because no controller owns it!
kubectl get pods -o wide

# Uncordon NODE1 and clean up
kubectl uncordon $NODE1
kubectl delete deployment web-cluster
rm -f scratch-pod.yaml
```

---

### 5. Protecting High Availability During Drain with `PodDisruptionBudget` (PDB)

What if an admin runs `kubectl drain` on a node that hosts **all** remaining replicas of a critical app? A **`PodDisruptionBudget`** (`policy/v1`) prevents `drain` from evicting Pods below a safe threshold (`minAvailable` or `maxUnavailable`).

```bash
# Deploy a 2-replica critical service
kubectl create deployment billing-api --image=httpd:2.4-alpine --replicas=2
kubectl rollout status deployment/billing-api

# Create a PodDisruptionBudget requiring at least 2 Pods to stay available (or maxUnavailable: 0)
cat <<EOF > billing-pdb.yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: billing-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: billing-api
EOF

kubectl apply -f billing-pdb.yaml
kubectl get pdb billing-pdb

# Find a node running a billing-api Pod and try to drain it with a short timeout
TARGET_NODE=$(kubectl get pods -l app=billing-api -o jsonpath='{.items[0].spec.nodeName}')
echo "Attempting drain on $TARGET_NODE (PDB blocks eviction!)"
kubectl drain $TARGET_NODE --ignore-daemonsets --timeout=15s || true

# Notice $TARGET_NODE was cordoned, but the billing-api Pod was NOT evicted because of billing-pdb!
kubectl get pods -l app=billing-api -o wide
kubectl get nodes

# Uncordon the node and clean up
kubectl uncordon $TARGET_NODE
kubectl delete -f billing-pdb.yaml
kubectl delete deployment billing-api
rm -f billing-pdb.yaml
```

---

### 6. Guided Practice Exercise (Rolling Node Upgrade Simulation)

Practice performing a **zero-downtime rolling maintenance** across two worker nodes (`$NODE1`, then `$NODE2`):

```bash
# 1. Deploy a 4-replica service and wait until all Pods are Ready
kubectl create deployment edge-proxy --image=nginx:1.27-alpine --replicas=4
kubectl rollout status deployment/edge-proxy
kubectl get pods -l app=edge-proxy -o wide

# 2. Drain NODE1 for maintenance (zero downtime: replicas shift to NODE2)
kubectl drain $NODE1 --ignore-daemonsets --delete-emptydir-data
kubectl get pods -l app=edge-proxy -o wide

# 3. Finish maintenance on NODE1 and uncordon it
kubectl uncordon $NODE1
kubectl get nodes

# 4. Now drain NODE2 for maintenance (replicas shift cleanly to NODE1!)
kubectl drain $NODE2 --ignore-daemonsets --delete-emptydir-data
kubectl get pods -l app=edge-proxy -o wide

# 5. Uncordon NODE2 and rebalance pods across both nodes via rollout restart
kubectl uncordon $NODE2
kubectl rollout restart deployment/edge-proxy
kubectl rollout status deployment/edge-proxy
kubectl get pods -l app=edge-proxy -o wide

# 6. Clean up
kubectl delete deployment edge-proxy
```

---
---

## Part 2: Final Assessment Tasks (No Help / No Hints)

> **Instructions:** Complete all of the tasks below on your own. **No hints, flags, YAML templates, or sample commands are provided.** Record every command, manifest file, and verification output.

1. **Task 1 — Cordon Behavior Verification:**
   Create a Namespace named `node-ops`. Deploy a `3`-replica Deployment named `orders-web` (`nginx:1.27-alpine`) inside `node-ops`.
   - Verify which worker node each Pod is running on.
   - **Cordon** one worker node that currently hosts at least one `orders-web` Pod.
   - Prove that the existing Pod on the cordoned node **remains `Running`**, then scale `orders-web` to `6` replicas and prove that **none** of the newly created Pods are scheduled onto the cordoned node.

2. **Task 2 — Uncordon & Non-Preemption Proof:**
   **Uncordon** the node from Task 1 and verify its status returns to `Ready`.
   Capture `kubectl get pods -n node-ops -o wide` right after uncordoning to prove existing Pods do **not** automatically move back, then trigger a controlled rolling restart of `orders-web` and show Pods now distribute across the uncordoned node again.

3. **Task 3 — Safely Draining Mixed Workloads (`emptyDir` + Standalone Pod):**
   Ensure at least one worker node hosts:
   - `orders-web` Deployment Pods (`nginx:1.27-alpine`),
   - A Deployment `session-tmp` (`1` replica, `busybox:1.36`, `sleep 3600`) that mounts an `emptyDir` volume and runs on that target node, **and**
   - A standalone Pod `manual-debug` (`busybox:1.36`, `sleep 3600`, not owned by any Deployment/ReplicaSet) placed on that same target node.
   Execute a **drain** on that target node so all controller-managed Pods move to the remaining healthy worker node(s). Document:
   - What happened to `orders-web` Pods,
   - What happened to `session-tmp`, and
   - What happened to `manual-debug`.

4. **Task 4 — Maintenance Guardrail with `PodDisruptionBudget`:**
   Uncordon all nodes first. Inside `node-ops`, deploy a `2`-replica Deployment `vault-auth` (`httpd:2.4-alpine`) and protect it with a `PodDisruptionBudget` named `vault-pdb` allowing **zero** voluntary disruptions (`maxUnavailable: 0`).
   Attempt to drain a worker node currently running a `vault-auth` Pod (using a short timeout so your terminal returns), capture the exact PDB protection message, verify the `vault-auth` Pod stayed `Running`, then uncordon the node and clean up the `node-ops` Namespace completely.
