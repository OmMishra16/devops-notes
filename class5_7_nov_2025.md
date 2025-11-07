# Class 5 - Introduction to Docker
**Date:** 7 Nov 2025

---

## What is Docker?

Docker is a platform for creating and managing containers. It lets me package applications along with all their dependencies into a standardized unit called a container.

### Philosophy: "If It Fits, It Ships"
As a developer, my primary concern should be ensuring code fits within a Docker container. Once packaged, it can be deployed to any machine running Docker.

---

## Key Concepts

### Containers
- Lightweight, portable, self-sufficient package
- Includes everything needed: code, runtime, system tools, libraries, settings
- Similar to VMs but more lightweight - share the host system's kernel while operating in isolated user space

### Images
- Read-only templates used to create containers
- Include the application and its dependencies
- Foundation of a container

### Docker Daemon
- Background service running on the host machine
- Responsible for running and managing containers
- Listens for Docker API requests
- Manages images, containers, networks, and volumes

### Docker Client
- Command-line interface (CLI) to issue commands to the daemon
- Client and daemon can run on same system or connect remotely

---

## Volumes and Networking

### Volumes
Provide persistent storage for containers. Important for data that shouldn't be stored in a container's writable layer.

### Networking
Docker has its own networking capabilities, allowing containers to communicate with each other and with non-Docker workloads.

---

## Working with Docker

### Running Containers
```bash
docker run
```
- Creates and starts a new container
- Use `-i` (interactive) and `-t` (tty) flags to access shell within container

### Docker Hub
Cloud-based repository where users find and share container images. Default source for Docker images.

---

## Hands-on
We practiced creating Docker containers using Cloud Shell, working with Docker commands and image deployment.
