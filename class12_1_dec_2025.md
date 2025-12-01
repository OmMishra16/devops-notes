# Class 12 - Kubernetes Hands-On Setup
**Date:** 1 Dec 2025

---

## Setting Up Kubernetes Environment

Instructor set up three machines:
- 1 **Master Node** - handles control plane functions
- 2 **Worker Nodes** - execute application workloads

---

## Setting Up Master Node

Used a shell script for installations to convert a node to master:
```bash
sudo su
kubectl init  # part of kubeadm
```

This process downloads and sets up necessary Kubernetes YAML manifests:
- etcd
- API server
- controller
- scheduler

---

## Understanding Pods

### What is a Pod?
Smallest deployable unit that can be created, deployed, and managed. Can contain one or more containers.

### Key Characteristics:
- **Co-located** - Containers in a pod share the same network and resources
- **Co-scheduled** - All containers in a pod are scheduled on the same node

---

## Architecture Review

### Control Plane
Contains:
- API server
- etcd (key-value store for config data)
- controller
- scheduler

### Data Plane
Contains:
- kubelet
- Runs actual applications

### kubectl and API Server
`kubectl` interacts with the cluster and communicates with API server using REST (or gRPC). API server handles:
1. Authentication
2. Authorization
3. Validation
4. Relays info to etcd

---

## Hands-On: Creating and Managing Pods

Created pods using kubectl commands. Important commands:
```bash
kubectl get pod  # Monitor pod status and deployment
```

---

## Namespaces in Kubernetes

Namespaces allow isolation and organization of resources within the cluster.

Default namespaces:
- `kube-system`
- `default`
- others

---

## Network Configuration

### CoreDNS
Handles domain name resolution within the cluster. Requires appropriate network plugins (e.g., Weave).

### Resource Scheduling
Scheduling and resource allocation based on available CPU and RAM on nodes.
