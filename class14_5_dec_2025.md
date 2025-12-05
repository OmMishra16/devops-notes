# Class 14 - Kubernetes Deployments
**Date:** 5 Dec 2025

---

## Overview

Building on pods and replica sets, we explored Kubernetes deployments. Everything is interconnected - each concept plays a critical role in orchestrating containerized applications.

---

## Key Concepts

### 1. Pods and Containers
Pods are the smallest deployable units - a single instance of a running process. Each pod can contain one or more containers. Containers are lightweight, fast, and efficient.

### 2. Replica Sets
Ensure a specified number of pod replicas are running at any time. Useful for:
- Scaling applications up/down
- Ensuring high availability
- Automatic pod replacement if crashes occur

### 3. Deployments
Provide declarative updates to applications and automatically manage transitions between states. A deployment wraps around a replica set, adding:
- Rolling updates
- Rollbacks

The deployment controller handles updating pods and replica sets.

---

## YAML Configurations

Deployments and replica sets are described using YAML files. The deployment YAML looks similar to replica set - the main difference is the `kind` field.

### Example Deployment YAML:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.16.1
```

---

## Scaling and Rollout Strategies

### Scaling
Use `kubectl scale` to increase/decrease replicas as needed.

### Rolling Updates
Default strategy - updates pods with zero downtime. Users won't experience service interruptions during updates.

### Upgrade and Rollback
With deployments, I can perform upgrades and rollback to previous versions if needed. Essential for CI/CD pipelines.

---

## Best Practices

1. **Use Declarative Configurations** - YAML files in version control for clarity and traceability
2. **Utilize Namespace Segregation** - Isolate dev, testing, and production environments
3. **Monitor Desired States** - Ensure actual state matches desired state
4. **Avoid Imperative Commands in Production** - Use YAML configurations for easier audits
