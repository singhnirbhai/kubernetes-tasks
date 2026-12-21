# Kubernetes Ingress Practical on a kubeadm Cluster

## Objective

In this practical, you will deploy two applications in a Kubernetes cluster and expose both applications through a single Ingress Controller.

By the end of this exercise, you will understand:

- What Kubernetes Ingress is and why it is used.
- The difference between an Ingress Controller and an Ingress Resource.
- How traffic flows from a client to an application Pod.
- How to configure host-based routing.
- How to verify and troubleshoot Ingress.

## Lab Architecture

```text
                         Client / Browser
                         /              \
              app1.local                app2.local
                    \                    /
                     \                  /
                      Traefik Ingress Controller
                                |
                         Ingress Resource
                         /              \
                app1-service          app2-service
                     |                    |
                 Nginx Pods           Apache Pods
```

## 1. Prerequisites

Make sure you have:

- A working kubeadm Kubernetes cluster.
- `kubectl` configured to communicate with the cluster.
- Helm installed on the machine from which you manage the cluster.
- Working cluster networking (CNI) and CoreDNS.
- Network access to a Kubernetes node on the chosen NodePort.
- Permission to create Deployments, Services, Ingresses, and resources in a namespace.

Check the cluster:

```bash
kubectl get nodes -o wide
kubectl get pods -A
kubectl get svc -A
helm version
```

All nodes should be `Ready`. Resolve any cluster networking or DNS issues before continuing.

## 2. Install Traefik Ingress Controller

This lab uses Traefik as the Ingress Controller and exposes its HTTP and HTTPS entry points through NodePorts.

Add the Traefik Helm repository:

```bash
helm repo add traefik https://traefik.github.io/charts
helm repo update
```

Install Traefik:

```bash
helm install traefik traefik/traefik \
  --namespace traefik \
  --create-namespace \
  --set service.type=NodePort \
  --set ports.web.nodePort=30080 \
  --set ports.websecure.nodePort=30443
```

Check the installation:

```bash
kubectl get pods -n traefik
kubectl get svc -n traefik
kubectl get ingressclass
```

Wait until the Traefik Pod is running and ready.

> **Important:** Confirm the actual Service ports shown by `kubectl get svc -n traefik`. If your installed chart version does not accept the NodePort values above, inspect its values with `helm show values traefik/traefik` and configure the NodePorts using the values supported by that chart version. Make sure TCP ports `30080` and `30443` are allowed through the node firewall if you use them.

## 3. Deploy the First Application (Nginx)

Create an Nginx Deployment with two replicas:

```bash
kubectl create deployment app1 \
  --image=nginx \
  --replicas=2
```

Expose it through a ClusterIP Service:

```bash
kubectl expose deployment app1 \
  --port=80 \
  --target-port=80 \
  --name=app1-service
```

## 4. Deploy the Second Application (Apache)

Create an Apache Deployment with two replicas:

```bash
kubectl create deployment app2 \
  --image=httpd \
  --replicas=2
```

Expose it through a ClusterIP Service:

```bash
kubectl expose deployment app2 \
  --port=80 \
  --target-port=80 \
  --name=app2-service
```

Verify the resources:

```bash
kubectl get deployments
kubectl get pods -o wide
kubectl get services
```

Both Services should have ClusterIP addresses and port `80`.

## 5. Create the Ingress Resource

Create a file named `ingress.yaml`:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-ingress
spec:
  ingressClassName: traefik
  rules:
    - host: app1.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: app1-service
                port:
                  number: 80
    - host: app2.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: app2-service
                port:
                  number: 80
```

Apply the configuration:

```bash
kubectl apply -f ingress.yaml
```

Verify the Ingress:

```bash
kubectl get ingress
kubectl describe ingress my-ingress
```

The Ingress Resource contains routing rules. The `ingressClassName: traefik` field tells Kubernetes which Ingress Controller should handle these rules.

## 6. Access the Applications

Find the IP address of a node that can receive the Traefik NodePort traffic:

```bash
kubectl get nodes -o wide
```

For this example, assume the node IP is `192.168.1.20`. Replace it with the real IP address of your node.

On the client machine, edit the hosts file:

**Linux/macOS:**

```bash
sudo vim /etc/hosts
```

**Windows:** Edit the file as Administrator:

```text
C:\Windows\System32\drivers\etc\hosts
```

Add these entries:

```text
192.168.1.20 app1.local
192.168.1.20 app2.local
```

Now open these URLs in a browser:

```text
http://app1.local:30080
http://app2.local:30080
```

Expected results:

- `app1.local` displays the Nginx welcome page.
- `app2.local` displays the Apache HTTP Server test page.

The NodePort is used because this lab runs on a kubeadm cluster without assuming that an external cloud LoadBalancer is available.

## 7. Test Using curl

You can also test host-based routing without changing DNS or the hosts file:

```bash
curl -H "Host: app1.local" http://192.168.1.20:30080
curl -H "Host: app2.local" http://192.168.1.20:30080
```

Replace `192.168.1.20` with your node IP.

The HTTP `Host` header tells the Ingress Controller which host rule should match. This demonstrates that DNS name resolution and Ingress routing are two separate steps.

## 8. Understand the Traffic Flow

For a request to `http://app1.local:30080`:

1. The client resolves `app1.local` to the node IP using DNS or the local hosts file.
2. The request reaches the node on NodePort `30080`.
3. Kubernetes forwards the traffic to the Traefik Service and Ingress Controller.
4. Traefik reads the HTTP host name, `app1.local`.
5. The Ingress rule selects `app1-service`.
6. The Service forwards the request to one of the ready Nginx Pods.

For `app2.local`, the same process happens, but the Ingress rule selects `app2-service` and traffic reaches an Apache Pod.

## 9. Troubleshooting

| Problem | Checks / Commands |
|---|---|
| Traefik Pod is not running | `kubectl get pods -n traefik` and `kubectl describe pod -n traefik <pod-name>` |
| Traefik logs show errors | `kubectl logs -n traefik deploy/traefik` |
| Ingress has no address or does not work | `kubectl describe ingress my-ingress` |
| Service does not exist | `kubectl get svc` |
| Service has no ready backends | `kubectl get endpointslices` |
| Application Pod is not ready | `kubectl get pods` and `kubectl describe pod <pod-name>` |
| Connection is refused or times out | Check the Traefik Service NodePorts, node reachability, and firewall rules |
| Wrong application or 404 response | Check the hostname, `ingressClassName`, and Ingress rules |

Useful commands:

```bash
kubectl get ingress
kubectl get ingressclass
kubectl get svc -n traefik
kubectl get pods -n traefik
kubectl get svc
kubectl get endpointslices
kubectl describe ingress my-ingress
kubectl logs -n traefik deploy/traefik
```

## 10. Student Assignment

Complete the following tasks independently:

1. Deploy three applications: Nginx, Apache, and Tomcat.
2. Create a separate ClusterIP Service for each application.
3. Create one Ingress Resource for all three applications.
4. Route `nginx.local` to Nginx.
5. Route `apache.local` to Apache.
6. Route `tomcat.local` to Tomcat.
7. Configure path-based routing using one host:
   - `demo.local/app1`
   - `demo.local/app2`
8. Scale one Deployment from two replicas to four replicas and verify that the application remains accessible.

## 11. Review Questions

1. What is Kubernetes Ingress?
2. What is the difference between an Ingress Controller and an Ingress Resource?
3. Can an Ingress Resource work without an Ingress Controller?
4. Does an Ingress rule send traffic directly to a Pod or to a Service?
5. What happens if a Service has no ready Pod endpoints?
6. What is host-based routing?
7. What is path-based routing?
8. Why are we using NodePort in this kubeadm lab?
9. What is the purpose of the `ingressClassName` field?
10. Is standard Kubernetes Ingress designed for general TCP/UDP routing?

## 12. Cleanup

Delete the lab applications and Ingress:

```bash
kubectl delete -f ingress.yaml
kubectl delete service app1-service app2-service
kubectl delete deployment app1 app2
```

Uninstall Traefik when it is no longer required:

```bash
helm uninstall traefik -n traefik
kubectl delete namespace traefik
```

Remove the `app1.local` and `app2.local` entries from the client machine's hosts file if you added them for this lab.

---

## Key Takeaways

- An **Ingress Controller** watches and implements Ingress routing rules.
- An **Ingress Resource** defines how HTTP/HTTPS requests should be routed.
- A **Service** provides a stable endpoint for application Pods.
- **Host-based routing** sends requests to different Services based on the hostname.
- **Path-based routing** sends requests to different Services based on the URL path.
- In this kubeadm lab, NodePort provides a reachable entry point to the Traefik Controller.

**Remember:** Creating an Ingress YAML file alone does not expose an application. You need a working Ingress Controller, valid routing rules, and reachable networking.
