# Chapter 03: Kubernetes Deployments — Scaling, Self-Healing, Rolling Updates & Rollbacks

## Objective
Learn how to deploy stateless applications reliably using **Kubernetes Deployments**, understand how Deployments manage **ReplicaSets** and **Pods**, test automatic self-healing, scale workloads horizontally, and perform zero-downtime rolling updates and rollbacks.

---

## Part 1: Guided Walkthrough & Commands

### 1. Why Use a Deployment Instead of a Standalone Pod?
A standalone Pod is mortal—if it gets deleted or its worker node crashes, it will **not** be recreated. A **Deployment** solves this by:
- Maintaining a desired number of identical Pod **replicas** via a **ReplicaSet**.
- Automatically replacing crashed or deleted Pods (**Self-Healing**).
- Scaling replicas up or down seamlessly.
- Performing controlled **Rolling Updates** and instant **Rollbacks**.

---

### 2. Creating a Deployment Imperatively & Generating YAML

```bash
# Create a Deployment named 'quick-web' with 3 replicas imperatively
kubectl create deployment quick-web --image=nginx:1.26-alpine --replicas=3 --port=80

# Check the Deployment, its underlying ReplicaSet, and its 3 Pods
kubectl get deployments
kubectl get replicasets
kubectl get pods -o wide

# Generate a starter Deployment YAML using dry-run without creating it
kubectl create deployment sample-app --image=httpd:2.4-alpine --replicas=2 --dry-run=client -o yaml > sample-deploy.yaml

# Delete 'quick-web' before moving to our declarative walkthrough
kubectl delete deployment quick-web
rm -f sample-deploy.yaml
```

---

### 3. Creating a Production-Style Deployment Declaratively (YAML)

Create a file named `webapp-deployment.yaml`:

```bash
cat <<EOF > webapp-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp-deploy
  labels:
    app: webapp
spec:
  replicas: 3
  revisionHistoryLimit: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 1
  selector:
    matchLabels:
      app: webapp
      tier: frontend
  template:
    metadata:
      labels:
        app: webapp
        tier: frontend
    spec:
      containers:
        - name: nginx
          image: nginx:1.26-alpine
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: "50m"
              memory: "64Mi"
            limits:
              cpu: "200m"
              memory: "128Mi"
EOF
```

Apply and inspect the hierarchy (`Deployment -> ReplicaSet -> Pods`):

```bash
# Apply the Deployment manifest
kubectl apply -f webapp-deployment.yaml

# Watch rollout progress until all 3 replicas are ready
kubectl rollout status deployment/webapp-deploy

# View Deployment, ReplicaSet, and Pods together
kubectl get deploy,rs,pods -l app=webapp

# Inspect detailed Deployment configuration and events
kubectl describe deployment webapp-deploy
```

**Important Spec Fields Explained:**
- `replicas: 3` : Desired number of running Pods at all times.
- `selector.matchLabels` : Tells the Deployment which Pods belong to it (must match `template.metadata.labels`!).
- `template` : The Pod blueprint used whenever a new replica is launched.
- `maxSurge` / `maxUnavailable` : Controls how many extra Pods can be created and how many can be unavailable during updates.

---

### 4. Testing Self-Healing (Automatic Pod Replacement)
Delete one of the Pods managed by `webapp-deploy` and observe the ReplicaSet immediately create a replacement Pod:

```bash
# List current Pods and pick one Pod name
kubectl get pods -l app=webapp

# Grab the first Pod name dynamically and delete it
TARGET_POD=$(kubectl get pods -l app=webapp -o jsonpath='{.items[0].metadata.name}')
echo "Deleting Pod: $TARGET_POD"
kubectl delete pod $TARGET_POD

# Immediately check Pods — notice a brand-new Pod with AGE of a few seconds!
kubectl get pods -l app=webapp
```

---

### 5. Horizontal Scaling (Up and Down)
You can scale replicas imperatively with `kubectl scale` or declaratively by editing `replicas` in your YAML and running `kubectl apply`:

```bash
# Scale UP to 5 replicas
kubectl scale deployment webapp-deploy --replicas=5

# Verify 5 running Pods
kubectl get deploy webapp-deploy
kubectl get pods -l app=webapp

# Scale DOWN to 2 replicas
kubectl scale deployment webapp-deploy --replicas=2
kubectl get pods -l app=webapp

# Scale back to 3 replicas
kubectl scale deployment webapp-deploy --replicas=3
```

---

### 6. Rolling Updates, Rollout History, and Rollbacks

#### Step A: Upgrade the Container Image (Rolling Update)
```bash
# Update container 'nginx' from 1.26-alpine to 1.27-alpine and record change cause
kubectl set image deployment/webapp-deploy nginx=nginx:1.27-alpine
kubectl annotate deployment/webapp-deploy kubernetes.io/change-cause="Upgraded nginx from 1.26-alpine to 1.27-alpine" --overwrite

# Watch the zero-downtime rolling update
kubectl rollout status deployment/webapp-deploy

# Notice 2 ReplicaSets now exist: old RS (0 pods) and new RS (3 pods)!
kubectl get rs -l app=webapp

# Confirm the running image version
kubectl describe deploy webapp-deploy | grep Image:
```

#### Step B: Simulate a Bad Release & Roll Back Instantly
```bash
# Push a broken/non-existent image tag to simulate a bad deployment
kubectl set image deployment/webapp-deploy nginx=nginx:broken-tag-999
kubectl annotate deployment/webapp-deploy kubernetes.io/change-cause="Broken release test" --overwrite

# Check Pods — notice new Pod stuck in ImagePullBackOff / ErrImagePull while old Pods stay alive!
kubectl get pods -l app=webapp

# View rollout revision history
kubectl rollout history deployment/webapp-deploy

# Roll back immediately to the previous working revision
kubectl rollout undo deployment/webapp-deploy

# (Optional) You can also roll back to a specific revision number:
# kubectl rollout undo deployment/webapp-deploy --to-revision=2

# Verify recovery and check active image
kubectl rollout status deployment/webapp-deploy
kubectl get pods -l app=webapp
```

#### Pausing & Resuming Rollouts (Batching Multiple Changes):
```bash
# Pause rollout, make multiple edits without triggering multiple ReplicaSets, then resume
kubectl rollout pause deployment/webapp-deploy
kubectl set resources deployment/webapp-deploy -c=nginx --limits=cpu=250m,memory=192Mi
kubectl rollout resume deployment/webapp-deploy
```

---

### 7. Cleaning Up Deployment Resources

```bash
# Deleting the Deployment automatically deletes its ReplicaSets and all managed Pods!
kubectl delete -f webapp-deployment.yaml
rm -f webapp-deployment.yaml
```

---

### 8. Guided Practice Exercise (Step-by-Step)
Follow these steps to deploy an Apache web cluster, expose it, scale it, perform a rolling update, and roll back:

```bash
# Step 1: Create an Apache Deployment with 2 replicas on version 2.4.59-alpine
kubectl create deployment apache-web --image=httpd:2.4.59-alpine --replicas=2 --port=80
kubectl rollout status deployment/apache-web

# Step 2: Scale the Deployment to 4 replicas
kubectl scale deployment apache-web --replicas=4
kubectl get pods -l app=apache-web -o wide

# Step 3: Upgrade image to httpd:2.4-alpine via rolling update
kubectl set image deployment/apache-web httpd=httpd:2.4-alpine
kubectl rollout status deployment/apache-web

# Step 4: Inspect rollout history and ReplicaSets
kubectl rollout history deployment/apache-web
kubectl get rs -l app=apache-web

# Step 5: Roll back to revision 1 (httpd:2.4.59-alpine) and verify image
kubectl rollout undo deployment/apache-web --to-revision=1
kubectl describe deployment apache-web | grep Image:

# Step 6: Clean up
kubectl delete deployment apache-web
```

---
---

## Part 2: Final Assessment Tasks (No Help / No Hints)

> **Instructions:** Complete all of the tasks below on your own. **No hints, flags, YAML templates, or sample commands are provided.** Record every command, manifest file, and output.

1. **Task 1 — Production Deployment Manifest in Custom Namespace:**
   Create a Namespace named `retail-prod`. Write a declarative YAML manifest named `catalog-deploy.yaml` that creates a Deployment named `catalog-api` inside `retail-prod` with the following specifications:
   - `4` replicas
   - Container name `catalog-server` running image `nginx:1.25-alpine` on port `80`
   - RollingUpdate strategy configured so **at most 1** Pod can be unavailable and **at most 2** extra Surge Pods can be created during an update
   - Labels `app=catalog` and `env=prod`
   Apply the manifest and confirm all `4` replicas reach `Running` and `Ready` status.

2. **Task 2 — Self-Healing Proof:**
   Record the exact names and ages of all `4` Pods belonging to `catalog-api`. Delete **two** of those Pods simultaneously. Immediately capture the Pod list to demonstrate that Kubernetes automatically spun up two new replacement Pods to restore the desired replica count of `4`.

3. **Task 3 — Traffic Spike Horizontal Scaling:**
   Scale `catalog-api` up from `4` replicas to `7` replicas to handle a simulated flash-sale traffic spike. Verify all `7` Pods are scheduled and running, then scale the Deployment back down to `3` replicas after the spike ends.

4. **Task 4 — Multi-Stage Rolling Upgrade with Change Annotations:**
   Perform two sequential rolling updates on `catalog-api` (recording clear change-cause descriptions for each revision):
   - **Revision 2:** Upgrade `catalog-server` image to `nginx:1.26-alpine` and wait until rollout finishes completely.
   - **Revision 3:** Upgrade `catalog-server` image to `nginx:1.27-alpine` and wait until rollout finishes completely.
   Display the rollout history showing all `3` revisions along with their recorded change descriptions, and list all ReplicaSets in `retail-prod` showing which ReplicaSet currently owns the `3` active Pods.

5. **Task 5 — Faulty Release Recovery & Specific Revision Rollback:**
   Attempt to update `catalog-api` to an invalid image `nginx:1.99-nonexistent`. Observe and capture the Deployment/Pod status proving that existing healthy Pods continue serving traffic without full outage despite the failed new Pod(s). Then roll `catalog-api` directly back to **Revision 2 (`nginx:1.26-alpine`)**—not Revision 3—and verify that all active Pods are running `nginx:1.26-alpine`.

6. **Task 6 — Complete Environment Cleanup:**
   Delete the `catalog-api` Deployment and the `retail-prod` Namespace, remove any temporary local manifest files if desired (after saving them for submission), and confirm no resources from this assessment remain on the cluster.
