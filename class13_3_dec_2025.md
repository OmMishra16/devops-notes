# Class 13 - Kubernetes YAML & ReplicaSets
**Date:** 3 Dec 2025

---

## Kubernetes YAML Structure

Most YAML files have four key components:

1. **API Version** - Specifies the API version (for backward compatibility and new features)
2. **Kind** - Type of Kubernetes object (Pod, ReplicaSet, Deployment, etc.)
3. **Metadata** - Data about the data (name is often mandatory)
4. **Spec** - The specification defining what you want (varies by object type)

---

## Understanding Pods

A Pod is the smallest deployable unit - a group of one or more containers. All containers in a pod share resources and are co-located and co-scheduled.

When a container crashes, Kubernetes automatically handles replacement without manual intervention. It's like a movie where the hero gets replaced every time he's "killed" - the show goes on.

---

## YAML Syntax Basics

Three data types in Kubernetes YAML:

| Type | Format | Example |
|------|--------|---------|
| **Key-Value Pair** | `key: value` | `name: my-pod` |
| **List** | Dash followed by item | `- nginx` |
| **Map** | Nested key-value pairs | Can include lists or other maps |

---

## ReplicaSets

### Purpose
Ensures a specified number of Pod replicas are running at any time. If a Pod crashes or node goes down, ReplicaSet maintains the required number by launching new instances.

### ReplicaSet YAML Structure
```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: my-replicaset
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
      - name: nginx
        image: nginx
```

Key points:
- `kind: ReplicaSet`
- Define number of replicas (e.g., `replicas: 100`)
- `selector` must match the Pod template
- Labels manage Pods collectively (like AWS tags)

---

## Kubernetes Components Interaction

| Component | Role |
|-----------|------|
| **Kubelet** | Communicates with nodes, reports status to API server, manages Pod lifecycle |
| **API Server** | Authenticates, authorizes, validates requests, communicates with etcd |
| **Controllers** | Monitor cluster state, manage Pod lifecycle through events |
| **Scheduler** | Assigns Pods to nodes based on resource availability |

---

## Pod Lifecycle and Recovery

Controller continuously watches to ensure desired state matches current state. If discrepancies are detected (Pod fails), controller instructs API server to take corrective action.

---

## Essential kubectl Commands

```bash
kubectl apply -f <file>    # Create or update resources
kubectl delete -f <file>   # Remove resources
kubectl get <resource>     # List resources
```
