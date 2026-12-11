# Practical-secret-and-configmap
## Create a ConfigMap
```bash
vi configmap.yml
```
```bash
apiVersion: v1
kind: ConfigMap
metadata:
  name: web-config
data:
  index.html: |
    <html>
    <body style="background:black;color:lime;text-align:center;">
      <h1>Welcome Students!</h1>
      <h2>This page is powered by ConfigMap</h2>
      <p>No image rebuild needed.</p>
    </body>
    </html>
```
## Apply configmap file
```bash
kubectl apply -f configmap.yaml
```
## create deploymnet
```bash
vi deploy-cm.yml
```
```bash
apiVersion: apps/v1
kind: Deployment
metadata:
  name: configmap-demo
spec:
  replicas: 1
  selector:
    matchLabels:
      app: cm-demo
  template:
    metadata:
      labels:
        app: cm-demo
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        ports:
        - containerPort: 80
        volumeMounts:
        - name: web-content
          mountPath: /usr/share/nginx/html
      volumes:
      - name: web-content
        configMap:
          name: web-config
```
## Apply pod.yml file
```bash
kubectl apply -f deploy-cm.yaml
```
## Create servcie.yml file 

```bash
apiVersion: v1
kind: Service
metadata:
  name: cm-service
spec:
  selector:
    app: cm-demo
  ports:
  - port: 80
    targetPort: 80
  type: NodePort
```
## apply service.yml
```bash
kubectl apply -f service.yaml
```
## Modify ConfigMap (LIVE MAGIC)
```bash
kubectl edit configmap web-config
```
## Change message:

```bash
<h1>Hello DevOps Engineers!</h1>
<h2>ConfigMap Updated Live</h2>
```

Now restart pod:

```bash
kubectl rollout restart deployment configmap-demo
```
-------

# Secret practical 

## Create a Secret
```bash
secret.yaml
```
## Encrypt  password
```bash
echo -n "myjls123" | base64
```
```bash
apiVersion: v1
kind: Secret
metadata:
  name: mysql-secret
type: Opaque
data:
  mysql-root-password: bXlqbHMxMjM=   # echo -n "myjls123" | base64
```
## apply secret file
```bash
kubectl apply -f secret.yaml
```
## create deployment 
```bash
vi mysql-deploy.yml
```
```bash
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mysql
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
        - name: mysql
          image: mysql:8
          env:
            - name: MYSQL_ROOT_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: mysql-secret
                  key: mysql-root-password
          ports:
            - containerPort: 3306
```
## Apply deploy
```bash
kubectl apply -f mysql-deploy.yaml
```
## change the password
```bash
echo -n "NewStrongPass" | base64
```
## Edit secret yml file
```bash
kubectl edit secret <yml file name>
```
```bash
data:
  mysql-root-password:  # edit the myql-root-passsword <echo -n "NewStrongPass" | base64> new encrypted password
```
## Apply secret.yml 
```bash
kubectl apply -f mysql-secret.yaml
```
## Rollout the deployment
```bash
kubectl rollout restart deployment mysql # mandatory to rollout
```
