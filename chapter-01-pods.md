# Chapter 01: Kubernetes Pods — Creation, Inspection, Multi-Container & Lifecycle

## Objective
Learn how to create, inspect, debug, interact with, and delete **Kubernetes Pods** using both **imperative `kubectl` commands** and **declarative YAML manifests**, including environment variables, port forwarding, and multi-container (sidecar) pods.

---

## Part 1: Guided Walkthrough & Commands

### 1. Verify Your Kubernetes Cluster Setup
Before creating Pods, confirm that `kubectl` can talk to your cluster and that your nodes are in the `Ready` state:

```bash
# Check kubectl client and cluster server version
kubectl version

# View cluster control plane endpoint details
kubectl cluster-info

# Check available cluster nodes and their status
kubectl get nodes -o wide
```

---

### 2. Creating a Pod Imperatively (`kubectl run`)
A **Pod** is the smallest deployable unit in Kubernetes and wraps one or more containers sharing the same network namespace (IP & ports).

```bash
# Create a simple Nginx Pod imperatively
kubectl run my-nginx --image=nginx:1.27-alpine --port=80

# List Pods in the current namespace
kubectl get pods

# View extra details (Pod IP, Node name, Status)
kubectl get pods -o wide

# Watch Pod state changes in real time (press Ctrl+C to exit)
kubectl get pods -w
```

**Important Flags Explained:**
- `--image` : Container image to pull and run inside the Pod.
- `--port` : Container port exposed inside the Pod (informational/metadata on Pod spec).
- `-o wide` : Displays additional columns including internal Pod IP and assigned worker node.

---

### 3. Generating Pod YAML Quickly with Dry-Run
Instead of memorizing every YAML field, you can generate clean starter manifests using `--dry-run=client -o yaml`:

```bash
# Preview the Pod YAML on screen without creating it on the cluster
kubectl run web-pod --image=httpd:2.4-alpine --port=80 --dry-run=client -o yaml

# Save the generated YAML into a file
kubectl run web-pod --image=httpd:2.4-alpine --port=80 --dry-run=client -o yaml > web-pod.yaml
```

---

### 4. Creating a Pod Declaratively Using a YAML Manifest
In production, Kubernetes resources are managed through declarative YAML files.

Create a file named `app-pod.yaml`:

```bash
cat <<EOF > app-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-pod
  labels:
    app: frontend
    tier: web
spec:
  restartPolicy: Always
  containers:
    - name: nginx-container
      image: nginx:1.27-alpine
      ports:
        - containerPort: 80
      env:
        - name: APP_ENV
          value: "development"
        - name: APP_PORT
          value: "80"
EOF
```

Apply and verify the manifest:

```bash
# Create/update the Pod from the YAML file
kubectl apply -f app-pod.yaml

# Verify the Pod status
kubectl get pod app-pod -o wide

# Export live Pod definition in YAML or JSON format
kubectl get pod app-pod -o yaml
```

---

### 5. Inspecting, Viewing Logs, and Executing Commands Inside a Pod

```bash
# Inspect full Pod details, container states, and cluster Events (crucial for debugging!)
kubectl describe pod app-pod

# View standard output logs of the Pod
kubectl logs app-pod

# Stream live logs continuously (press Ctrl+C to stop)
kubectl logs -f app-pod

# Execute a single command inside the running Pod
kubectl exec app-pod -- nginx -v
kubectl exec app-pod -- printenv APP_ENV

# Open an interactive shell inside the running Pod
kubectl exec -it app-pod -- sh

# Inside the Pod shell, run basic commands:
hostname
ip addr
exit
```

---

### 6. Accessing a Pod Locally with Port Forwarding & Ephemeral Test Pods

```bash
# Forward local port 8080 on your machine to port 80 of app-pod
kubectl port-forward pod/app-pod 8080:80 &
PF_PID=$!

# Test from your terminal
curl http://localhost:8080

# Stop background port-forward process
kill $PF_PID

# Run a temporary interactive Pod that deletes itself automatically on exit (--rm)
kubectl run temp-tester --rm -it --image=busybox:1.36 --restart=Never -- sh -c "wget -qO- http://<APP_POD_IP>"
```
*(Replace `<APP_POD_IP>` with the IP shown in `kubectl get pod app-pod -o wide`.)*

---

### 7. Creating a Multi-Container (Sidecar) Pod
Containers inside the same Pod share `localhost` networking and can share storage volumes (`emptyDir`).

```bash
cat <<EOF > sidecar-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: sidecar-pod
spec:
  volumes:
    - name: shared-html
      emptyDir: {}
  containers:
    - name: web-server
      image: nginx:1.27-alpine
      ports:
        - containerPort: 80
      volumeMounts:
        - name: shared-html
          mountPath: /usr/share/nginx/html
    - name: content-writer
      image: busybox:1.36
      command: ["/bin/sh", "-c"]
      args:
        - while true; do
            echo "<h1>Updated at $(date)</h1>" > /html/index.html;
            sleep 5;
          done
      volumeMounts:
        - name: shared-html
          mountPath: /html
EOF

# Apply the multi-container Pod
kubectl apply -f sidecar-pod.yaml

# Notice READY column shows 2/2
kubectl get pod sidecar-pod

# View logs of a SPECIFIC container inside a multi-container Pod using -c
kubectl logs sidecar-pod -c web-server

# Execute a command in a specific container using -c
kubectl exec sidecar-pod -c content-writer -- cat /html/index.html
```

---

### 8. Deleting Pods and Cleaning Up

```bash
# Delete a Pod by name
kubectl delete pod my-nginx

# Delete a Pod using its manifest file
kubectl delete -f app-pod.yaml
kubectl delete -f sidecar-pod.yaml

# Force-delete a stuck Pod immediately (useful during lab cleanup)
kubectl delete pod my-nginx --grace-period=0 --force --ignore-not-found

# Remove temporary local YAML files
rm -f web-pod.yaml app-pod.yaml sidecar-pod.yaml
```

---

### 9. Guided Practice Exercise (Step-by-Step)
Follow these steps to launch an Apache (`httpd`) Pod, customize its web page, verify access via port forwarding, and clean up:

```bash
# Step 1: Launch an Apache Pod imperatively
kubectl run apache-lab --image=httpd:2.4-alpine --port=80

# Step 2: Wait until the Pod reaches Running status
kubectl wait --for=condition=Ready pod/apache-lab --timeout=60s
kubectl get pod apache-lab -o wide

# Step 3: Customize the default index.html inside the running Pod
kubectl exec apache-lab -- sh -c 'echo "<h1>Hello from Kubernetes Chapter 01 Pod Lab!</h1>" > /usr/local/apache2/htdocs/index.html'

# Step 4: Verify the custom webpage from inside the cluster using an ephemeral curl/busybox Pod
APACHE_IP=$(kubectl get pod apache-lab -o jsonpath='{.status.podIP}')
kubectl run verify-client --rm -it --image=busybox:1.36 --restart=Never -- wget -qO- http://$APACHE_IP:80

# Step 5: Check Apache access logs
kubectl logs apache-lab

# Step 6: Delete the Pod
kubectl delete pod apache-lab
```

---
---

## Part 2: Final Assessment Tasks (No Help / No Hints)

> **Instructions:** Complete all of the tasks below on your own. **No hints, flags, YAML templates, or sample commands are provided.** Record every command, manifest file, and output.

1. **Task 1 — Specific Image Tag & Metadata Extraction:**
   Create a Pod named `cache-node` using the official `redis:7.2-alpine` image exposing port `6379`. Wait until it enters the `Running` state, then extract and display **only** the Pod's internal IP address and the worker node name it is scheduled on.

2. **Task 2 — Declarative Web Pod with Environment Variables:**
   Write a YAML manifest file named `portal-pod.yaml` to deploy a Pod named `student-portal` running `nginx:1.27-alpine` on container port `80`. Configure three environment variables inside the container:
   - `INSTITUTE_NAME` set to `"DevOps Academy"`
   - `COURSE_TRACK` set to `"Kubernetes"`
   - `BATCH_YEAR` set to `"2026"`
   Apply the manifest and verify from inside the running container that all three environment variables are set properly.

3. **Task 3 — Live Webpage Customization & Port Forwarding:**
   Without deleting or recreating `student-portal`, update its default Nginx webpage so it returns `"Welcome to Student Portal - Kubernetes Track"`. Forward local port `9090` on your machine to port `80` of `student-portal` and prove from your host terminal that `http://localhost:9090` returns your custom message.

4. **Task 4 — Ephemeral Diagnostic Pod:**
   Launch a temporary `busybox:1.36` Pod named `net-check` that sends an HTTP request to `student-portal` using its internal Pod IP, prints the HTTP response to your terminal, and automatically deletes itself immediately upon completion. Prove afterward that `net-check` does not remain in the Pod list.

5. **Task 5 — Multi-Container Pod with Shared Volume:**
   Write a YAML manifest named `monitor-pod.yaml` that creates a single Pod named `app-with-agent` containing two containers:
   - Container 1 (`main-app`): runs `nginx:1.27-alpine` and writes its access logs (or shares a mounted directory `/var/log/nginx`) via a shared `emptyDir` volume.
   - Container 2 (`log-reader`): runs `busybox:1.36` and mounts that exact same volume at `/shared-logs` in read-only mode, staying alive continuously by sleeping or tailing the access log.
   Verify that the Pod reaches `2/2` Ready status, generate at least 3 HTTP requests to `main-app`, and read the generated Nginx access log entries from inside the `log-reader` container.

6. **Task 6 — Resource Limits & Event Troubleshooting:**
   Create a YAML manifest `limited-pod.yaml` for a Pod named `api-worker` using `httpd:2.4-alpine` configured with CPU requests of `100m`, memory requests of `64Mi`, CPU limits of `250m`, and memory limits of `128Mi`. Apply it, verify its configured resource requests/limits from cluster metadata, and capture the Pod's scheduling and startup events.

7. **Task 7 — Complete Environment Cleanup:**
   Delete `cache-node`, `student-portal`, `app-with-agent`, and `api-worker` cleanly, stop any active port-forwarding processes, and confirm that zero Pods remain in your `default` namespace.
