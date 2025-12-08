# Class 15 - Kubernetes Services & Load Balancers
**Date:** 8 Dec 2025

---

## Recap: Core Components

### Pods
- Basic building block of Kubernetes
- Represents a running process
- One or more containers per pod
- Containers share same network namespace (IP and port space)

**Analogy:** A Pod is like a house that can contain one or several rooms (containers). The IP address is assigned to the house (Pod), not the rooms.

### Replica Sets
- Ensures specified number of pod replicas are running
- If a pod fails, regenerates a new one
- Supports scaling out/in
- Even with one Pod, use a Replica Set for fault tolerance

### Deployments
- Declarative updates for Pods and Replica Sets
- Features: scale management, updates and rollbacks
- Internally uses Replica Sets and Pods

---

## Services

Services provide a stable endpoint (IP address) for network traffic. They expose applications running on Pods as a network service.

### Types of Services

| Type | Description |
|------|-------------|
| **ClusterIP** | Exposes service on cluster-internal IP. Only reachable from within cluster |
| **NodePort** | Exposes service on each Node's IP at a static port. Auto-creates a ClusterIP service |

### Key Concepts
- **Service Discovery** - Find services via labels associated with Pods
- **Load Balancing** - Evenly distributes traffic among all Pods in the Service

**Analogy:** Imagine several attendants at a movie theater. Customers can ask any attendant to enter, and their request gets handled without standing in queue at one window.

---

## Load Balancers

Distribute incoming network traffic across multiple targets (Pods).

- **Internal Load Balancer** - Within the cluster, distributes load across Pods
- **External Load Balancer** - Manages outside (internet) traffic to service nodes

---

## YAML Files in Kubernetes

Resource configurations include:

| Field | Description |
|-------|-------------|
| **API Version** | Version of Kubernetes API to use |
| **Kind** | Type of object (Deployment, Service) |
| **Metadata** | Data to identify object (name, namespace) |
| **Spec** | Desired behavior of the object |

---

## Key Takeaway
Understanding these components forms the foundation of Kubernetes - enabling efficient management, scaling, and deployment of containerized applications.
