

---

# PostgreSQL Deployment on Kubernetes Using Helm (Custom Chart)

This project demonstrates how to deploy **PostgreSQL on Kubernetes using a custom Helm chart built from raw manifest files**, and how to run a **Kubernetes Job** that connects to PostgreSQL and executes an SQL command (`CREATE DATABASE test;`).

---

## 📦 Project Structure

```
postgres-k8s/
│
├── Chart.yaml
├── values.yaml
├── templates/
│     └── postgres.yaml          # templated manifests
│
├── job/
│     └── job.yaml               # SQL Job to create DB
│
└── README.md
```

---


##  Prerequisites

* Kubernetes Cluster (Minikube, Kind, EKS, etc.)
* kubectl installed
* Helm installed

Check versions:

```bash
kubectl version 
helm version
```

---

# Create Namespace

```bash
kubectl create namespace database
```

---

# Create the Helm Chart

Generate a starter chart:

```bash
helm create my-postgres
```

Remove default templates and replace with your own:

```bash
rm -f my-postgres/templates/*
```

---

# 3️⃣ Add PostgreSQL Template (templates/postgres.yaml)

This file defines:

* Secret
* Service
* Deployment

Based on the vanilla `postgres:16` image and parameterized to use `values.yaml`.

---

# 4️⃣ Configure values.yaml

Example values:

```yaml
namespace: database

postgresql:
  image:
    repository: postgres
    tag: "16"

  password: "supersecret"
```

---

# 5️⃣ Install PostgreSQL (Using Manifests Only)

Render the Helm chart to manifests:

```bash
helm install my-postgres ./my-postgres 
```


Verify resources:

```bash
kubectl get pods -n database
kubectl get svc -n database
kubectl get secret -n database
```

Service should look like:

```
NAME         TYPE        CLUSTER-IP      PORT(S)
postgress    ClusterIP   <cluster-ip>    5432/TCP
```

---

# 6️⃣ Run the SQL Job To Create `test` Database

Apply the Job manifest:

```bash
kubectl apply -f job.yaml
```

Check logs:

```bash
kubectl logs job/create-test-db-job -n database
```

Expected output:

```
Creating DB 'test'...
CREATE DATABASE
```

This confirms the Job successfully executed the SQL.

---

