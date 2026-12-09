# Chapter 09: Capstone Practical — End-to-End Scheduling & Node Maintenance

## Objective
Validate everything learned across **Chapters 04–08** in one realistic multi-node production scenario—combining **Labels & Selectors**, **Taints & Tolerations**, **Node Affinity & Node Anti-Affinity**, **Pod Affinity & Pod Anti-Affinity**, and **Cordon / Uncordon / Drain**.

---

## Part 1: Pre-Flight Cluster Readiness Check (Run Before Starting)

Before beginning the No-Help Capstone Practical, run these commands to confirm your cluster has **at least 2 healthy worker nodes** and **no leftover taints, cordons, or custom labels** from earlier chapters:

```bash
# 1. Verify at least 2 Ready worker nodes exist (none should show SchedulingDisabled)
kubectl get nodes -o wide

# 2. Verify no leftover custom taints exist on worker nodes
kubectl get nodes -o custom-columns="NAME:.metadata.name,UNSCHEDULABLE:.spec.unschedulable,TAINTS:.spec.taints"

# 3. Verify no leftover test namespaces or default-namespace Pods remain
kubectl get namespaces
kubectl get pods -A
```

Once your cluster is clean and all worker nodes are `Ready`, proceed to **Part 2** and solve every challenge **without any hints or reference commands**.

---
---

## Part 2: Final Capstone Practical (No Help / No Hints)

> **Scenario:** You are the Kubernetes Platform Engineer for **NebulaPay**. Your team runs a multi-node cluster with at least two worker nodes (**Worker 1** and **Worker 2**, plus a third worker if available—otherwise use Worker 1 and Worker 2).
>
> **Rules:** **Zero hints, zero flags, and zero sample commands/YAML are provided below.** Complete every stage in order, save all YAML manifests you author, and capture verification outputs after every stage.

---

### Stage 1 — Node Classification & Dedicated Pool Hardening
1. Label your worker nodes:
   - **Worker 1:** `pool=secure-core`, `disk=nvme`, `cpu-tier=4`, `zone=az-1`
   - **Worker 2:** `pool=general`, `disk=ssd`, `cpu-tier=2`, `zone=az-2`, `spot=true`
2. Taint **Worker 1** with key `security`, value `pci`, and effect `NoSchedule`.
3. Create two Namespaces: `nebulapay-prod` and `nebulapay-batch`.
4. Verify your node labels and taints in tabular output.

---

### Stage 2 — Labels, Selectors & Service Wiring
Inside `nebulapay-prod`, deploy two Deployments:
1. `ledger-core` (`2` replicas, `httpd:2.4-alpine`):
   - Pod labels: `app=ledger`, `tier=core`, `env=prod`, `compliance=pci`
   - Must run **exclusively on Worker 1** (combine **Toleration** + **hard Node Affinity** requiring `pool=secure-core` and `cpu-tier > 3`).
2. `public-gateway` (`2` replicas, `nginx:1.27-alpine`):
   - Pod labels: `app=gateway`, `tier=edge`, `env=prod`
   - Must **never** land on Worker 1 (no `security=pci` toleration) **and** must carry **soft Node Anti-Affinity** (weight `90`) preferring nodes without `spot=true` (while still scheduling onto Worker 2 if Worker 2 is the only eligible node).
3. Expose `public-gateway` via a ClusterIP Service named `gateway-svc` on port `80` and prove its Endpoints match all `2` `public-gateway` Pod IPs.
4. Run `kubectl` selector queries to list:
   - Only Pods in `nebulapay-prod` with `env=prod` and `tier!=edge`.
   - Only Pods in `nebulapay-prod` that **do not** have the `compliance` label key.

---

### Stage 3 — Pod Affinity, Pod Anti-Affinity & Cross-Namespace Isolation
1. Inside `nebulapay-prod`, deploy `redis-session` (`1` replica, `redis:7.2-alpine`, label `app=session-store`) with **hard Node Anti-Affinity** forbidding `pool=secure-core` (so it avoids Worker 1 and runs on Worker 2).
2. Inside `nebulapay-prod`, deploy `checkout-api` (`2` replicas, `nginx:1.27-alpine`, label `app=checkout`) with **hard Pod Affinity** (`kubernetes.io/hostname`) requiring every `checkout-api` Pod to co-locate on the **same node** as `redis-session`. Prove `redis-session` and both `checkout-api` Pods share the same node.
3. Inside `nebulapay-prod`, deploy `fraud-detector` (`2` replicas, `httpd:2.4-alpine`, label `app=fraud`) that tolerates `security=pci:NoSchedule` and uses **hard Pod Anti-Affinity** (`kubernetes.io/hostname`) so **at most one** `fraud-detector` replica runs per worker node. Prove both Pods sit on **different** nodes.
4. Inside `nebulapay-batch`, launch a Pod `nightly-etl` (`busybox:1.36`, `sleep 3600`, label `workload=heavy-io`) that includes **hard Pod Anti-Affinity across all namespaces** so it cannot share a node with any Pod labeled `app=ledger`. Verify where `nightly-etl` lands.

---

### Stage 4 — Live `NoExecute` Eviction Test
1. Create a standalone Pod `canary-probe` (`busybox:1.36`, `sleep 3600`) in `nebulapay-prod` scheduled directly onto **Worker 2** with a `NoExecute` toleration for `drill=network-fault` lasting **`15` seconds**.
2. Once `canary-probe` is `Running`, apply the taint `drill=network-fault:NoExecute` to **Worker 2**.
3. Prove that `canary-probe` survives immediately after tainting, then disappears automatically after `15+` seconds.
4. Remove the `drill=network-fault:NoExecute` taint from **Worker 2**.

---

### Stage 5 — Production Maintenance: Cordon, Drain & Uncordon
1. **Cordon** **Worker 2** and verify its status becomes `Ready,SchedulingDisabled`.
2. Scale `public-gateway` in `nebulapay-prod` from `2` to `4` replicas. Observe and explain why the `2` new Pods cannot schedule while Worker 2 is cordoned and Worker 1 is tainted with `security=pci:NoSchedule`. Scale `public-gateway` back to `2`.
3. **Uncordon** **Worker 2**.
4. Now simulate maintenance on **Worker 1**:
   - First protect `ledger-core` with a `PodDisruptionBudget` (`minAvailable: 2`) and attempt to **drain** **Worker 1**. Record how Kubernetes blocks eviction of `ledger-core`.
   - Update or delete that PDB so maintenance can proceed, then **drain** **Worker 1** safely (handling DaemonSets and any `emptyDir`/standalone Pods cleanly).
   - Observe which Pods get evicted and whether they reschedule onto Worker 2 or stay `Pending` due to Affinity/Taint rules—explain why!
5. **Uncordon** **Worker 1** and remove the `security=pci:NoSchedule` taint temporarily or verify `ledger-core` recovers cleanly once **Worker 1** is uncordoned.

---

### Stage 6 — Complete Cluster Cleanup
1. Delete `nebulapay-prod` and `nebulapay-batch` Namespaces.
2. Ensure **all** worker nodes are `Ready` (uncordoned).
3. Remove **all** custom taints and **all** custom node labels (`pool`, `disk`, `cpu-tier`, `zone`, `spot`) you added during this practical.
4. Confirm with `kubectl get nodes`, `kubectl get pods -A`, and node taint/label checks that the cluster is back to its clean initial state.
