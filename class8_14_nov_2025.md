# Class 8 - Container Internals
**Date:** 14 Nov 2025

---

## What are Containers?

Containers package applications with their dependencies in a standardized unit. They create isolated environments on a shared OS, providing consistent environments for dev, testing, and deployment.

---

## Historical Background

The concept of isolated environments isn't new. Unix `chroot` command was introduced in the late 1960s/early 1970s. It creates a "jail" for processes within the file system - users perceive they're in a separate environment while still sharing the same kernel.

---

## Docker Containers Explained

### What is a Container?
A lightweight, standalone, executable software package that includes everything needed to run software:
- Code
- Runtime
- Libraries
- System tools

Unlike VMs, containers don't require a complete OS instance - they share the underlying OS kernel.

### Containers vs Virtual Machines

| Aspect | Containers | Virtual Machines |
|--------|------------|------------------|
| Weight | Lightweight | Heavy |
| Startup | Fast | Slow |
| Resources | Shared OS resources | Bundled entire OS |
| Isolation | Namespaces + cgroups | Hypervisor |

---

## How Containers Work

### Namespace Isolation
Linux namespaces provide isolation for:
- Process IDs
- Hostnames
- Network access
- User IDs
- Inter-process communication
- File systems

### Control Groups (Cgroups)
Manage resource allocation to containers. Ensures each container gets fair share of CPU and memory without interfering with other processes.

---

## Docker's Kernel Interaction

- **Linux:** Docker installs directly and uses host's kernel to manage containers efficiently (no hypervisor needed)
- **Windows/MacOS:** Docker uses a lightweight Linux VM to enable container functionalities

### Running Containers on Different Systems
- **Linux:** Native, uses host's kernel
- **Windows/MacOS:** Requires a VM because these systems don't natively support Linux kernel

---

## Ephemeral Nature of Containers

Containers are ephemeral by design - they can be started, stopped, and destroyed without affecting the system. This allows easy scaling and fault tolerance, but means:
- Applications should be stateless, OR
- Data must be persisted externally

---

## Port Mapping and Networking

Containers run isolated with their own networking stack. Map ports from host to container to enable communication:
```bash
docker run -p 8080:80 nginx
```
This is crucial for networked environments since direct communication is limited for isolation purposes.
