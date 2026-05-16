# ☸️ Kubernetes Services — Practice Guide

> **Cluster:** `devops-cluster` (Kind on WSL2)
> **Node:** `devops-cluster-control-plane` | Internal IP: `172.18.0.2`

---

## 📁 Project Structure

```
kubernetees-practice/
├── namespace.yaml              # Custom namespace definition
├── app-deployment.yaml         # web-app Deployment (3 replicas, nginx:1.25)
├── nginx-deployment.yaml       # Standalone nginx Deployment
├── nginx-pod.yml               # Standalone nginx Pod
├── busy-box.yml                # BusyBox utility Pod
├── clusterip-service.yaml      # ClusterIP Service (internal only)
├── nodeport-service.yaml       # NodePort Service (port 30080)
└── loadbalancer-service.yaml   # LoadBalancer Service (cloud-facing)
```

---

## 🚀 Deployment — `app-deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web-app
  template:
    spec:
      containers:
      - name: nginx
        image: nginx:1.25
        ports:
        - containerPort: 80
```

### Apply & Verify
```bash
kubectl apply -f app-deployment.yaml
kubectl get pods -o wide
```

**What happens:**
- Kubernetes creates 3 Pod replicas, each running `nginx:1.25`
- Pods start in `ContainerCreating` → transition to `Running`
- All pods are scheduled on the single Kind control-plane node

---

## 🔵 Service Type 1 — ClusterIP (`clusterip-service.yaml`)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-app-clusterip
spec:
  type: ClusterIP
  selector:
    app: web-app
  ports:
  - port: 80
    targetPort: 80
```

### Apply & Verify
```bash
kubectl apply -f clusterip-service.yaml
kubectl get services
```

**Result:**
```
NAME                TYPE        CLUSTER-IP      PORT(S)   AGE
web-app-clusterip   ClusterIP   10.96.206.231   80/TCP    0s
```

### ✅ What ClusterIP Does
| Property | Value |
|----------|-------|
| Scope | **Internal cluster only** |
| Accessible from | Pods inside the cluster |
| Not accessible from | Your laptop, browser, internet |
| IP type | Virtual cluster-internal IP |

### 🧪 Testing ClusterIP (from inside the cluster)
```bash
# Spin up a temporary busybox pod and enter its shell
kubectl run test-client --image=busybox:latest --rm -it --restart=Never -- sh

# Inside the pod — test using short service name
wget -qO- http://web-app-clusterip

# Full FQDN (Fully Qualified Domain Name)
wget -qO- http://web-app-clusterip.default.svc.cluster.local

# DNS lookup
nslookup web-app-clusterip

exit
```

**Expected output:** nginx welcome page HTML ✅

### 📡 Kubernetes DNS Format
```
<service-name>.<namespace>.svc.cluster.local
      ↓              ↓
web-app-clusterip.default.svc.cluster.local  →  10.96.206.231
```

> **Note:** The `NXDOMAIN` errors for `.cluster.local` or `.svc.cluster.local` alone are **normal** — 
> CoreDNS only resolves the **full FQDN**, not partial suffixes.

> ⚠️ **Common mistake:** Do NOT type `<service-name>.<namespace>.svc.cluster.local` literally in
> your terminal — this is a **template placeholder**, not a shell command. Replace the angle-bracket
> parts with real values.

---

## 🟠 Service Type 2 — NodePort (`nodeport-service.yaml`)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-app-nodeport
spec:
  type: NodePort
  selector:
    app: web-app
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30080
```

### Apply & Verify
```bash
kubectl apply -f nodeport-service.yaml
kubectl get services
```

**Result:**
```
NAME               TYPE       CLUSTER-IP      PORT(S)        AGE
web-app-nodeport   NodePort   10.96.105.199   80:30080/TCP   1s
```

### ✅ What NodePort Does
| Property | Value |
|----------|-------|
| Scope | Node-level access |
| Port range | 30000–32767 |
| Access pattern | `<node-ip>:<nodePort>` |
| Builds on | ClusterIP (also gets a cluster IP) |

### 🐛 The Problem on Kind — Why `localhost:30080` Fails

```bash
curl http://localhost:30080   # ❌ Fails on Kind!
```

**Why?** Kind runs your cluster inside a Docker container. The node IP (`172.18.0.2`) is on Docker's
internal bridge network — `localhost` on your WSL host doesn't automatically route to port 30080
inside that container.

```
Your Browser → localhost:30080 → ??? (no route) → Kind Container (172.18.0.2:30080)
```

### ✅ Fix Options for NodePort on Kind

**Option 1 — `kubectl port-forward` (quickest)**
```bash
# Forward local port 8080 to the service's port 80
kubectl port-forward service/web-app-nodeport 8080:80

# In another terminal:
curl http://localhost:8080    # ✅ Works!
```

**Option 2 — Use the Node's Internal IP directly (from WSL)**
```bash
# Get node IP
kubectl get nodes -o wide
# Node IP is: 172.18.0.2

curl http://172.18.0.2:30080  # ✅ Works from WSL2!
```

**Option 3 — Recreate Kind cluster with port mappings (permanent fix)**

Create `kind-config.yaml`:
```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
  extraPortMappings:
  - containerPort: 30080
    hostPort: 30080
    protocol: TCP
```

```bash
# Delete old cluster and recreate with port mapping
kind delete cluster --name devops-cluster
kind create cluster --name devops-cluster --config kind-config.yaml

# Now localhost:30080 works!
curl http://localhost:30080  # ✅
```

---

## 🟢 Service Type 3 — LoadBalancer (`loadbalancer-service.yaml`)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-app-loadbalancer
spec:
  type: LoadBalancer
  selector:
    app: web-app
  ports:
  - port: 80
    targetPort: 80
```

### Apply & Verify
```bash
kubectl apply -f loadbalancer-service.yaml
kubectl get services
```

### ✅ What LoadBalancer Does
| Property | Value |
|----------|-------|
| Scope | **External** — internet-facing |
| Used in | Cloud providers (AWS, GCP, Azure) |
| Provides | A real external IP address |
| Builds on | NodePort + ClusterIP |

### 🐛 Why `EXTERNAL-IP` shows `<pending>` on Kind

```
NAME                   TYPE           CLUSTER-IP   EXTERNAL-IP   PORT(S)
web-app-loadbalancer   LoadBalancer   10.96.x.x    <pending>      80:3xxxx/TCP
```

Kind has **no cloud controller** to provision an actual load balancer, so the external IP stays
`<pending>` forever.

### ✅ Fix for LoadBalancer on Kind — Use MetalLB

```bash
# Install MetalLB
kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.14.5/config/manifests/metallb-native.yaml

# Wait for it to be ready
kubectl wait --namespace metallb-system \
  --for=condition=ready pod \
  --selector=app=metallb \
  --timeout=90s
```

Then create an IP pool (use your Kind node's subnet `172.18.0.0/16`):
```yaml
# metallb-config.yaml
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: kind-pool
  namespace: metallb-system
spec:
  addresses:
  - 172.18.255.200-172.18.255.250
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: kind-l2
  namespace: metallb-system
```

```bash
kubectl apply -f metallb-config.yaml
# Now your LoadBalancer service gets a real IP from that pool!
kubectl get services  # EXTERNAL-IP will show 172.18.255.200
```

---

## 📊 Service Types — Quick Comparison

| Feature | ClusterIP | NodePort | LoadBalancer |
|---------|-----------|----------|--------------|
| **Accessible from** | Inside cluster only | Node IP + port | External IP (cloud) |
| **Use case** | Internal microservices | Dev/testing access | Production external traffic |
| **Port range** | Any | 30000–32767 | Any (cloud assigns) |
| **Cloud required** | ❌ | ❌ | ✅ (or MetalLB) |
| **Works on Kind** | ✅ | ✅ (via node IP) | ⚠️ Needs MetalLB |
| **DNS name** | ✅ | ✅ | ✅ |

---

## 🔁 Full Practice Flow (Recommended Order)

```bash
# 1. Deploy the app
kubectl apply -f app-deployment.yaml
kubectl get pods -o wide

# 2. Create ClusterIP (internal)
kubectl apply -f clusterip-service.yaml

# 3. Test ClusterIP from inside the cluster
kubectl run test-client --image=busybox:latest --rm -it --restart=Never -- sh
# Inside: wget -qO- http://web-app-clusterip
# Inside: exit

# 4. Create NodePort (node-level access)
kubectl apply -f nodeport-service.yaml
kubectl get services

# 5. Access NodePort on Kind (use port-forward)
kubectl port-forward service/web-app-nodeport 8080:80
curl http://localhost:8080

# 6. Create LoadBalancer
kubectl apply -f loadbalancer-service.yaml
kubectl get services   # EXTERNAL-IP will be <pending> without MetalLB

# 7. Cleanup
kubectl delete -f app-deployment.yaml
kubectl delete -f clusterip-service.yaml
kubectl delete -f nodeport-service.yaml
kubectl delete -f loadbalancer-service.yaml
```

---

## 💡 Key Takeaways

1. **ClusterIP** = internal only. Use it for service-to-service communication inside the cluster.
2. **NodePort** = dev/testing access. On Kind, use `port-forward` or the node's internal IP.
3. **LoadBalancer** = production external access. Needs a cloud provider or MetalLB on local clusters.
4. **DNS** always follows the pattern: `<service>.<namespace>.svc.cluster.local`
5. **Kind ≠ Minikube** — don't use `minikube service` commands on a Kind cluster.
6. **`<pending>` external IP** on LoadBalancer is expected locally — install MetalLB to fix it.
