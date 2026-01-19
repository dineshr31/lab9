# lab9
Below is a **clean, exact, step-by-step guide for Program-9**
❌ No extra theory
❌ No optional steps skipped
✅ Exactly follows the lab manual flow shown in your image

---

# ✅ Program-9

## Create & Manage Kubernetes Pods using Namespaces and Labels

---

## 🔹 Step 0: Prerequisites

Ensure Minikube is running and kubectl is configured.

```bash
minikube status
```

---

## 📁 Step 1: Create Project Folder

```bash
mkdir Program-9
cd Program-9
```

---

## 🧩 Step 2: Create Namespace YAML (`namespaces.yaml`)

```bash
nano namespaces.yaml
```

**Paste EXACT content:**

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: dev
---
apiVersion: v1
kind: Namespace
metadata:
  name: prod
```

Save → **CTRL + X → Y → Enter**

---

## 📦 Step 3: Create Pod YAML (`pods.yaml`)

```bash
nano pods.yaml
```

**Paste EXACT content (dev + prod pods):**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: frontend-pod
  namespace: dev
  labels:
    app: frontend
    env: dev
spec:
  containers:
  - name: frontend
    image: nginx
    ports:
    - containerPort: 80
---
apiVersion: v1
kind: Pod
metadata:
  name: backend-pod
  namespace: prod
  labels:
    app: backend
    env: prod
spec:
  containers:
  - name: backend
    image: nginx
    ports:
    - containerPort: 80
```

Save and exit.

---

## 🚀 Step 4: Apply Namespace & Pod YAML Files

```bash
kubectl apply -f namespaces.yaml
kubectl apply -f pods.yaml
```

---

## 🔍 Step 5: Verify Pods by Namespace

```bash
kubectl get pods -n dev
kubectl get pods -n prod
```

---

## 📊 Step 6: Check Pod Status (All Namespaces)

```bash
kubectl get pods
```

---

## 🏷️ Step 7: Filter Pods by Label

### ▶ List all frontend pods in **dev** namespace

```bash
kubectl get pods -n dev -l app=frontend
```

### ▶ List all backend pods in **prod** namespace

```bash
kubectl get pods -n prod -l app=backend
```

---

## 🧹 Step 8: Clean-up – Delete All Pods

```bash
kubectl delete pods --all
```

---

## 🧹 Step 9: Delete All Services

```bash
kubectl delete svc --all
```

---

## 📁 Final Project Structure

```
Program-9/
│
├── namespaces.yaml
└── pods.yaml
```

---

