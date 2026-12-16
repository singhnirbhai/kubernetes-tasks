# Kubernetes Services Practical Lab: ClusterIP, NodePort & LoadBalancer

Welcome! Is lab mein hum Kubernetes ke teen sabse important Service types—**ClusterIP**, **NodePort**, aur **LoadBalancer**—ko apne local Kubernetes cluster (`minikube`, `kind`, ya Docker Desktop) par practically samjhenge.

Is assignment ke **do hisse (Parts)** hain:
* **Part 1 (Guided Lab):** Yahan aapko step-by-step code aur commands diye gaye hain taaki aap concepts ko chala kar dekh sakein.
* **Part 2 (Homework Challenge):** Yahan aapko bina kisi code ya hint ke khud se tasks complete karne hain.

---

## Prerequisites

Shuru karne se pehle ensure karein ki aapke system par yeh tools working condition mein hain:
1. Ek local Kubernetes cluster (`minikube`, `kind`, ya Docker Desktop Kubernetes)
2. `kubectl` CLI tool configured aur cluster se connected (`kubectl get nodes` se check karein)

---

## Part 1: Guided Lab (Help & Step-by-Step Examples)

### Step 0: Ek Sample Application Deploy Karein
Sabse pehle hum ek Nginx web server deploy karenge jiske 2 replicas (Pods) honge. Inhi Pods par hum alag-alag Services ko test karenge.

`demo-deployment.yaml` naam ki file banayein:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo-web
spec:
  replicas: 2
  selector:
    matchLabels:
      app: demo
  template:
    metadata:
      labels:
        app: demo
    spec:
      containers:
        - name: nginx
          image: nginx:alpine
          ports:
            - containerPort: 80
```

Ise apply karein aur verify karein ki dono Pods `Running` state mein hain:
```bash
kubectl apply -f demo-deployment.yaml
kubectl get pods -l app=demo -o wide
```

---

### 1. ClusterIP (Sirf Cluster ke Andar Access)
**Concept:** Yeh default Service type hota hai. Yeh Pods ko ek internal virtual IP deta hai jo sirf cluster ke andar hi accessible hoti hai (jaise backend APIs ya databases ke liye).

`clusterip-svc.yaml` banayein:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-clusterip
spec:
  type: ClusterIP
  selector:
    app: demo
  ports:
    - port: 80
      targetPort: 80
```

**Apply & Test:**
```bash
kubectl apply -f clusterip-svc.yaml
kubectl get svc web-clusterip

# Cluster ke andar ek temporary Pod banakar Service ko access karein:
kubectl run curl-test --rm -it --image=curlimages/curl -- curl -s http://web-clusterip.default.svc.cluster.local
```
*Note: Agar aap apne laptop ke browser se seedha `ClusterIP` kholne ki koshish karenge, toh woh nahi khulega kyunki yeh sirf cluster ke andar kaam karta hai.*

---

### 2. NodePort (Bahar se Access via Node IP + Port)
**Concept:** Yeh aapke cluster ke har Node par ek static port (range `30000`–`32767`) open kar deta hai, jisse aap bahar se `<NodeIP>:<NodePort>` ke zariye app ko access kar sakte hain.

`nodeport-svc.yaml` banayein:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-nodeport
spec:
  type: NodePort
  selector:
    app: demo
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080
```

**Apply & Test:**
```bash
kubectl apply -f nodeport-svc.yaml
kubectl get svc web-nodeport
```
* **Minikube users:** `minikube service web-nodeport --url` chalayein aur milne wale URL ko browser ya `curl` se open karein.
* **Docker Desktop / kind users:** Agar seedha `http://localhost:30080` kaam na kare, toh temporary check ke liye `kubectl port-forward svc/web-nodeport 30080:80` use karein.

---

### 3. LoadBalancer (External IP ke Saath Access)
**Concept:** Cloud providers (AWS, GCP, Azure) mein yeh ek real external load balancer aur public IP assign karta hai. Local cluster mein bina kisi helper ke iska `EXTERNAL-IP` `<pending>` dikhta hai.

`loadbalancer-svc.yaml` banayein:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-loadbalancer
spec:
  type: LoadBalancer
  selector:
    app: demo
  ports:
    - port: 8080
      targetPort: 80
```

**Apply & Test:**
```bash
kubectl apply -f loadbalancer-svc.yaml
kubectl get svc web-loadbalancer
```
* **Minikube users:** Ek alag terminal mein `minikube tunnel` chalayein aur chhod dein. Ab dobara `kubectl get svc web-loadbalancer` dekhein—aapko ek `EXTERNAL-IP` mil jayega. Phir `http://<EXTERNAL-IP>:8080` open karein.

---

### Part 1 Cleanup
Part 2 shuru karne se pehle Part 1 ke resources delete kar dein:
```bash
kubectl delete svc web-clusterip web-nodeport web-loadbalancer
kubectl delete deployment demo-web
```

---

## Part 2: Homework Challenge (Bina Help ke Khud Karein!)

Ab aapko upar seekhe gaye concepts ka use karke neeche diye gaye **4 tasks** khud se complete karne hain. Is part mein koi YAML code ya command hint nahi di gayi hai.

### Task 1: Backend & Frontend Deployment Taiyar Karein
1. Ek **Backend** Deployment banayein jiska naam `backend-app` ho, image `hashicorp/http-echo` ho (ya `nginx:alpine`), replicas `2` hon, aur label `tier=backend` ho.
2. Ek **Frontend** Deployment banayein jiska naam `frontend-app` ho, image `nginx:alpine` ho, replicas `3` hon, aur label `tier=frontend` ho.

### Task 2: Backend ko Internal Rakhein (ClusterIP)
1. `backend-app` ke liye ek **ClusterIP** Service banayein jiska naam `backend-svc` ho aur jo port `80` par traffic accept kare.
2. Ek temporary Pod ke andar se DNS name ka use karke verify karein ki `backend-svc` response de raha hai.

### Task 3: Frontend ko NodePort se Expose Karein
1. `frontend-app` ke liye ek **NodePort** Service banayein jiska naam `frontend-nodeport` ho.
2. Service port `80` rakhein aur static `nodePort` **`31111`** set karein.
3. Apne host machine (browser ya terminal) se is Service ko access karke screenshot lein.

### Task 4: Frontend ko LoadBalancer se Expose Karein
1. `frontend-app` ke liye ek **LoadBalancer** Service banayein jiska naam `frontend-lb` ho, jo external port `9090` par traffic le aur container ke port `80` par bheje.
2. Local cluster par external IP generate karwayein (jaise `minikube tunnel` ya MetalLB) aur `http://<EXTERNAL-IP>:9090` ko access karke verify karein.

---

## Submission Instructions (Students ke Liye)
Assignment submit karte waqt neeche di gayi cheezein zaroor attach karein:
1. Part 2 ke liye aapne jo bhi YAML files banayi hain (`*.yaml`).
2. `kubectl get all` ka output screenshot jisme aapke saare Pods aur Services dikh rahe hon.
3. Task 2, Task 3, aur Task 4 ko access karte hue terminal ya browser ke output screenshots.
