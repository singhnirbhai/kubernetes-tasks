# Chapter 02: Kubernetes Namespaces — Isolation, Context Switching & Multi-Environment Management

## Objective
Learn how to organize, isolate, and manage Kubernetes resources across multiple virtual clusters (**Namespaces**) using imperative commands, declarative YAML manifests, kubeconfig context switching, cross-namespace DNS communication, and resource quotas.

---

## Part 1: Guided Walkthrough & Commands

### 1. Understanding Default Namespaces in Kubernetes
Namespaces divide a physical Kubernetes cluster into isolated logical environments (such as `dev`, `qa`, `staging`, and `prod`). Resource names must be unique **within** a Namespace, not across different Namespaces.

```bash
# List all existing Namespaces in the cluster (short alias: ns)
kubectl get namespaces
kubectl get ns

# List Pods in the kube-system Namespace (control plane & cluster add-ons)
kubectl get pods -n kube-system

# List ALL Pods across ALL Namespaces at once
kubectl get pods --all-namespaces
kubectl get pods -A

# Check which resources in Kubernetes are namespaced vs cluster-scoped
kubectl api-resources --namespaced=true | head -n 15
kubectl api-resources --namespaced=false | head -n 15
```

**Built-in Namespaces Explained:**
- `default` : Default workspace when no `-n` flag is provided.
- `kube-system` : System Pods managed by Kubernetes (`coredns`, `kube-proxy`, API server, scheduler, etc.).
- `kube-public` : World-readable cluster info ConfigMaps.
- `kube-node-lease` : Heartbeat leases used to monitor node health.

---

### 2. Creating Namespaces (Imperative & Declarative)

#### Imperative Method:
```bash
# Create development and testing namespaces directly via CLI
kubectl create namespace dev
kubectl create ns testing

# Verify creation
kubectl get ns
```

#### Declarative YAML Method:
```bash
# Generate Namespace YAML with dry-run or write it directly
cat <<EOF > prod-namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: prod
  labels:
    environment: production
    managed-by: devops-team
EOF

# Apply the Namespace YAML
kubectl apply -f prod-namespace.yaml

# Inspect Namespace details
kubectl describe ns prod
```

---

### 3. Deploying Resources Inside Specific Namespaces
You can deploy identically named Pods (`web-app`) into `dev` and `prod` simultaneously without any naming conflict!

```bash
# Create a Pod named 'web-app' inside the 'dev' namespace imperatively
kubectl run web-app --image=nginx:1.27-alpine -n dev

# Create a Pod with the EXACT SAME NAME 'web-app' inside 'prod' using YAML
cat <<EOF > prod-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-app
  namespace: prod
  labels:
    app: web
    env: prod
spec:
  containers:
    - name: nginx
      image: nginx:1.27-alpine
      ports:
        - containerPort: 80
EOF

kubectl apply -f prod-pod.yaml

# Notice 'default' namespace has no 'web-app' Pod:
kubectl get pods

# Query specific namespaces explicitly:
kubectl get pods -n dev
kubectl get pods -n prod

# View both Pods side-by-side across all namespaces:
kubectl get pods -A | grep web-app
```

---

### 4. Switching Your Default Namespace in Kubeconfig Context
Typing `-n dev` on every command gets repetitive when working in one environment. You can update your active context's default namespace:

```bash
# View current context and active namespace
kubectl config get-contexts

# Switch default namespace of current context to 'dev'
kubectl config set-context --current --namespace=dev

# Verify — now 'kubectl get pods' automatically queries 'dev'!
kubectl config view --minify | grep namespace:
kubectl get pods

# Switch back to the 'default' namespace when finished
kubectl config set-context --current --namespace=default
kubectl get pods
```

---

### 5. Cross-Namespace Service DNS Resolution
While Pods in different Namespaces are logically separated, they can communicate over the cluster network (unless restricted by a `NetworkPolicy`) using Kubernetes DNS:
`<service-name>.<namespace-name>.svc.cluster.local`

```bash
# Expose 'web-app' in 'prod' as a ClusterIP Service on port 80
kubectl expose pod web-app --name=web-svc --port=80 --target-port=80 -n prod

# Verify the Service inside 'prod'
kubectl get svc -n prod

# Test reaching the 'prod' Service from a temporary Pod running inside the 'dev' namespace!
kubectl run dns-client -n dev --rm -it --image=busybox:1.36 --restart=Never -- \
  wget -qO- http://web-svc.prod.svc.cluster.local:80
```

---

### 6. Setting Resource Quotas on a Namespace (Bonus Best Practice)
Administrators often attach a `ResourceQuota` to prevent one team's Namespace from consuming the entire cluster:

```bash
cat <<EOF > dev-quota.yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: dev-compute-quota
  namespace: dev
spec:
  hard:
    pods: "5"
    requests.cpu: "1"
    requests.memory: 1Gi
    limits.cpu: "2"
    limits.memory: 2Gi
EOF

kubectl apply -f dev-quota.yaml

# Check used vs hard quota limits on the 'dev' namespace
kubectl describe ns dev
```

---

### 7. Deleting Namespaces (Cascade Deletion Warning!)
> **Important:** Deleting a Namespace **permanently deletes every Pod, Service, Deployment, Secret, and ConfigMap inside it!**

```bash
# Delete the namespaces created above
kubectl delete ns dev testing
kubectl delete -f prod-namespace.yaml

# Clean up local YAML files
rm -f prod-namespace.yaml prod-pod.yaml dev-quota.yaml
```

---

### 8. Guided Practice Exercise (Step-by-Step)
Follow these commands to create two isolated team namespaces (`alpha` and `beta`), deploy workloads in each, verify cross-namespace communication, and clean up:

```bash
# Step 1: Create 'alpha' and 'beta' namespaces
kubectl create ns alpha
kubectl create ns beta

# Step 2: Deploy an Apache backend in 'beta' and expose it via a Service
kubectl run backend-api --image=httpd:2.4-alpine --port=80 -n beta
kubectl wait --for=condition=Ready pod/backend-api -n beta --timeout=60s
kubectl expose pod backend-api --name=api-service --port=8080 --target-port=80 -n beta

# Step 3: Switch active context to 'alpha' and deploy a client Pod
kubectl config set-context --current --namespace=alpha
kubectl run frontend-client --image=busybox:1.36 -- sleep 3600
kubectl wait --for=condition=Ready pod/frontend-client --timeout=60s

# Step 4: Call 'beta' service from 'alpha' using full cross-namespace DNS name
kubectl exec frontend-client -- wget -qO- http://api-service.beta.svc.cluster.local:8080

# Step 5: Reset default namespace back to 'default' and delete lab namespaces
kubectl config set-context --current --namespace=default
kubectl delete ns alpha beta
```

---
---

## Part 2: Final Assessment Tasks (No Help / No Hints)

> **Instructions:** Complete all of the tasks below on your own. **No hints, flags, YAML templates, or sample commands are provided.** Record every command, manifest file, and output.

1. **Task 1 — Hybrid Namespace Provisioning:**
   Create three Namespaces in your cluster:
   - `ecommerce-dev` (created imperatively from the command line)
   - `ecommerce-stage` (created declaratively using a YAML manifest with labels `team=platform` and `tier=staging`)
   - `ecommerce-prod` (created declaratively using a YAML manifest with labels `team=platform` and `tier=production`)
   Verify all three Namespaces exist and display their labels.

2. **Task 2 — Identical Workload Names Across Environments:**
   Deploy a Pod named `checkout-pod` inside **all three** Namespaces (`ecommerce-dev`, `ecommerce-stage`, and `ecommerce-prod`), each running `nginx:1.27-alpine`:
   - Customize the homepage of `checkout-pod` in `ecommerce-dev` to say `"Checkout Service - DEV"`.
   - Customize the homepage of `checkout-pod` in `ecommerce-stage` to say `"Checkout Service - STAGING"`.
   - Customize the homepage of `checkout-pod` in `ecommerce-prod` to say `"Checkout Service - PRODUCTION"`.
   List all three `checkout-pod` instances together in a single command output showing their respective Namespaces and internal IPs.

3. **Task 3 — Context Switching Workflow:**
   Modify your current kubeconfig context so `ecommerce-stage` becomes your active default Namespace. Run a Pod listing command **without** passing any namespace flag to prove only `ecommerce-stage` Pods are returned. Afterward, switch your context back to `default` and prove `default` is active again.

4. **Task 4 — Cross-Namespace Service Discovery:**
   Expose `checkout-pod` in `ecommerce-prod` internally on port `80` under the Service name `checkout-svc`. From a temporary diagnostic container launched inside `ecommerce-dev`, query `checkout-svc` in `ecommerce-prod` using its full Kubernetes DNS name and confirm it returns `"Checkout Service - PRODUCTION"`. (Short DNS name alone must fail—test both short name and FQDN to observe the difference!)

5. **Task 5 — Enforcing Namespace Pod & Compute Quotas:**
   Apply a `ResourceQuota` named `stage-limits` to the `ecommerce-stage` Namespace that restricts the total number of Pods to a maximum of `3`, total CPU requests to `500m`, and total Memory requests to `512Mi`. Inspect `ecommerce-stage` to show both the configured hard limits and the current usage count.

6. **Task 6 — Complete Environment Cleanup:**
   Ensure your current kubeconfig context is set to `default`, delete `ecommerce-dev`, `ecommerce-stage`, and `ecommerce-prod`, and verify that all Pods, Services, and Quotas inside those Namespaces have been completely removed.
