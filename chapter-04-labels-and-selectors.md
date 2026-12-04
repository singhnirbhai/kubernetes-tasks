# Chapter 04: Kubernetes Labels & Selectors — Organizing, Filtering & Binding Resources

## Objective
Learn how **Labels** (key-value metadata pairs) and **Selectors** (equality-based and set-based queries) work as the primary grouping and linking mechanism in Kubernetes—from filtering CLI queries and bulk operations to wiring Deployments and Services to the right Pods.

---

## Part 1: Guided Walkthrough & Commands

### 1. What Are Labels and Selectors?
- **Labels** are `key=value` pairs attached to Kubernetes objects (Pods, Deployments, Nodes, Namespaces) such as `app=payment`, `env=prod`, `tier=backend`, `release=v1.2`.
- Unlike names, **Labels are not unique**—dozens of Pods share the same labels so they can be grouped logically.
- **Selectors** query those labels so users, Deployments, ReplicaSets, Services, and NetworkPolicies can target exact subsets of objects.

---

### 2. Creating Pods with Labels & Viewing Labels

```bash
# Create multiple Pods with different environment, tier, and release labels
kubectl run auth-dev     --image=nginx:1.27-alpine --labels="app=auth,env=dev,tier=backend,release=v1"
kubectl run auth-prod    --image=nginx:1.27-alpine --labels="app=auth,env=prod,tier=backend,release=v2"
kubectl run web-dev      --image=nginx:1.27-alpine --labels="app=web,env=dev,tier=frontend,release=v1"
kubectl run web-staging  --image=nginx:1.27-alpine --labels="app=web,env=staging,tier=frontend,release=v2"
kubectl run web-prod     --image=nginx:1.27-alpine --labels="app=web,env=prod,tier=frontend,release=v2,canary=true"
kubectl run redis-prod   --image=redis:7.2-alpine  --labels="app=cache,env=prod,tier=database"

# View all Pods along with ALL attached labels
kubectl get pods --show-labels

# Display specific label keys as dedicated table columns using -L
kubectl get pods -L app,env,tier,release
```

---

### 3. Adding, Updating (`--overwrite`), and Removing (`key-`) Labels Dynamically
You can modify labels on live Kubernetes objects at any time without restarting containers:

```bash
# Add a new label 'owner=platform-team' to a single Pod
kubectl label pod auth-prod owner=platform-team

# Add a label to ALL Pods in the current namespace
kubectl label pods --all monitored=true

# Update an existing label's value (MUST pass --overwrite)
kubectl label pod web-staging release=v3 --overwrite

# Remove a label by appending a minus sign (-) right after the label key
kubectl label pod web-prod canary-

# Verify the updated labels
kubectl get pods --show-labels
```

---

### 4. Equality-Based Selectors (`=`, `==`, `!=`)
Equality-based selectors filter resources based on exact key-value matches or exclusions. Multiple conditions separated by commas act as a logical **AND**:

```bash
# 1. Select all Pods where env equals 'prod'
kubectl get pods -l env=prod --show-labels

# 2. Select all Pods where env is NOT 'prod'
kubectl get pods -l env!=prod -L env,tier

# 3. Logical AND: Select Pods where env=prod AND tier=backend
kubectl get pods -l env=prod,tier=backend --show-labels

# 4. Combine equality and inequality: tier=frontend AND env!=dev
kubectl get pods -l tier=frontend,env!=dev -L app,env,tier
```

---

### 5. Set-Based Selectors (`in`, `notin`, `key`, `!key`)
Set-based selectors allow filtering against a set of values (logical **OR** on values) or checking for the mere existence/absence of a label key:

```bash
# Add back a 'canary=true' label on web-staging to test existence queries
kubectl label pod web-staging canary=true

# 1. 'in' operator: Pods whose env is EITHER 'dev' OR 'staging'
kubectl get pods -l 'env in (dev, staging)' -L app,env

# 2. 'notin' operator: Pods whose tier is NEITHER 'database' NOR 'backend'
kubectl get pods -l 'tier notin (database, backend)' -L app,tier

# 3. Key existence: Pods that have the 'release' label key (regardless of value)
kubectl get pods -l 'release' -L app,release

# 4. Key non-existence: Pods that do NOT have the 'release' label key (returns redis-prod!)
kubectl get pods -l '!release' --show-labels

# 5. Chaining Set-Based + Equality Selectors together:
kubectl get pods -l 'env in (prod, staging), tier!=database' -L app,env,tier
```
*(Always wrap set-based selector expressions in single quotes `'...'` so your shell does not misinterpret parentheses or `!`.)*

---

### 6. How Controllers & Services Use Selectors (`matchLabels` & `matchExpressions`)
Deployments and Services rely **entirely** on label selectors to find their Pods!
- **Deployments/ReplicaSets** support both `matchLabels` and `matchExpressions`.
- **Services** use simple key-value `selector` maps (`matchLabels` style).

```bash
cat <<EOF > selector-demo.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-service
spec:
  replicas: 2
  selector:
    matchLabels:
      app: order
    matchExpressions:
      - key: env
        operator: In
        values: ["prod", "staging"]
  template:
    metadata:
      labels:
        app: order
        env: prod
        tier: backend
    spec:
      containers:
        - name: order-api
          image: httpd:2.4-alpine
          ports:
            - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: order-svc
spec:
  selector:
    app: order
    env: prod
  ports:
    - port: 80
      targetPort: 80
EOF

kubectl apply -f selector-demo.yaml

# Verify the Service automatically discovered the 2 Deployment Pod IPs as Endpoints!
kubectl get pods -l app=order -o wide
kubectl get endpoints order-svc
```

---

### 7. Bulk Operations & Cleaning Up with Label Selectors
Selectors let you view logs or delete entire groups of resources in a single command:

```bash
# Stream logs across ALL Pods matching app=web simultaneously!
kubectl logs -l app=web --tail=5

# Delete ONLY 'dev' environment Pods in one shot
kubectl delete pods -l env=dev

# Verify 'dev' Pods are gone while 'staging' and 'prod' Pods remain untouched
kubectl get pods -L app,env

# Clean up remaining walkthrough resources
kubectl delete pods -l monitored=true
kubectl delete -f selector-demo.yaml
rm -f selector-demo.yaml
```

---

### 8. Guided Practice Exercise (Step-by-Step)
Follow this real-world scenario where a stray/misbehaving Pod is isolated from production Service traffic simply by changing its label (a classic Kubernetes debugging technique!):

```bash
# Step 1: Launch a Deployment of 3 frontend Pods and expose them via a Service
kubectl create deployment shop-ui --image=nginx:1.27-alpine --replicas=3
kubectl rollout status deployment/shop-ui
kubectl expose deployment shop-ui --name=shop-svc --port=80

# Step 2: Check Service Endpoints — notice all 3 Pod IPs receive traffic
kubectl get pods -l app=shop-ui -o wide
kubectl get endpoints shop-svc

# Step 3: Pick one Pod to "quarantine" for debugging by removing its 'app=shop-ui' label!
BUGGY_POD=$(kubectl get pods -l app=shop-ui -o jsonpath='{.items[0].metadata.name}')
kubectl label pod $BUGGY_POD app- quarantine=investigation

# Step 4: Observe TWO cool Kubernetes behaviors immediately:
# (a) The Deployment noticed only 2 Pods match 'app=shop-ui', so it automatically launched a 4th replacement Pod!
# (b) The quarantined Pod is still running for live debugging, but removed from Service Endpoints!
kubectl get pods --show-labels
kubectl get endpoints shop-svc

# Step 5: Clean up both the Deployment/Service and the quarantined Pod
kubectl delete deployment shop-ui
kubectl delete svc shop-svc
kubectl delete pod -l quarantine=investigation
```

---
---

## Part 2: Final Assessment Tasks (No Help / No Hints)

> **Instructions:** Complete all of the tasks below on your own. **No hints, flags, YAML templates, or sample commands are provided.** Record every command, manifest file, and output.

1. **Task 1 — Multi-Tier Microservice Fleet Labeling:**
   Create a dedicated Namespace named `fintech-grid` and launch **6 standalone Pods** inside it with the exact images and labels below:
   - `gateway-prod` (`nginx:1.27-alpine`) -> `app=gateway`, `tier=edge`, `env=prod`, `pci=compliant`
   - `gateway-stage` (`nginx:1.27-alpine`) -> `app=gateway`, `tier=edge`, `env=stage`
   - `ledger-prod` (`httpd:2.4-alpine`) -> `app=ledger`, `tier=core`, `env=prod`, `pci=compliant`
   - `ledger-dev` (`httpd:2.4-alpine`) -> `app=ledger`, `tier=core`, `env=dev`
   - `fraud-prod` (`httpd:2.4-alpine`) -> `app=fraud-engine`, `tier=core`, `env=prod`, `pci=compliant`, `gpu=enabled`
   - `session-cache` (`redis:7.2-alpine`) -> `app=cache`, `tier=data`, `env=prod`
   Display all 6 Pods in a table that shows dedicated columns for `APP`, `TIER`, `ENV`, and `PCI`.

2. **Task 2 — Precision Equality & Set-Based Queries:**
   Write and execute 5 separate `kubectl` query commands against `fintech-grid` to return:
   1. Only Pods that are in `prod` **and** belong to the `core` tier.
   2. All Pods whose `env` is either `dev` or `stage` (using a set-based selector).
   3. All `prod` Pods whose `tier` is **neither** `edge` **nor** `data`.
   4. Only Pods that carry the `pci` label key (regardless of value).
   5. Only Pods in `prod` that do **not** have the `pci` label key (identifying non-compliant production workloads!).

3. **Task 3 — Live Label Remediation & Tagging:**
   - During a security audit, `session-cache` passed compliance review: add `pci=compliant` to `session-cache` without restarting it.
   - Reassign `ledger-dev` so its `env` label changes from `dev` to `qa`.
   - Remove the `gpu` label completely from `fraud-prod`.
   - Add `team=fintech-sre` to **every** Pod in `fintech-grid` that has `pci=compliant` in a single command.
   Display the updated labels across all Pods to prove every change took effect.

4. **Task 4 — Deployment with `matchExpressions` & Canary Traffic Routing:**
   Inside `fintech-grid`, create:
   - A Deployment named `payment-v1` (`2` replicas, `httpd:2.4-alpine`) whose Pods carry labels `service=payment`, `track=stable`, `env=prod` (custom homepage: `"Payment v1 Stable"`).
   - A Deployment named `payment-canary` (`1` replica, `httpd:2.4-alpine`) whose Pod carries labels `service=payment`, `track=canary`, `env=prod` (custom homepage: `"Payment v2 Canary"`).
   - A single ClusterIP Service named `payment-svc` on port `80` whose selector routes traffic to **both** `payment-v1` and `payment-canary` simultaneously (`3` total endpoints!).
   Verify the Service has all `3` Pod IPs registered as endpoints and send multiple HTTP requests from a test client Pod inside `fintech-grid` to demonstrate responses arriving from both `Stable` and `Canary` Pods.

5. **Task 5 — Pod Quarantine Simulation:**
   Select one running Pod from `payment-v1` and remove it from `payment-svc` load-balancing **and** from `payment-v1` management without deleting or stopping that Pod, while labeling it `debug=isolated`. Prove that:
   - `payment-v1` automatically spun up a replacement Pod so `payment-svc` still has `3` healthy endpoints.
   - Your isolated Pod is still `Running` with `debug=isolated` and is **not** listed in `payment-svc` endpoints.

6. **Task 6 — Targeted Bulk Deletion & Final Cleanup:**
   First, delete **only** Pods in `fintech-grid` whose `env` is in `(qa, stage)` using a single selector-based delete command and confirm `prod` Pods were unaffected. Finally, delete the entire `fintech-grid` Namespace and verify your cluster is clean.
