# Class 7 - Docker Images, Dockerfiles & Optimization
**Date:** 12 Nov 2025

---

## Docker Images and Containers

### Docker Image
More than just a template - it's a packaged environment for my application, containing everything needed to run. Images are the building blocks of containers.

### Docker Container
Similar to a virtual machine but it's an isolated environment where the Docker image runs. Containers are lightweight and use the host system's kernel, making them fast and efficient.

---

## Basic Commands

### Docker Build
```bash
docker build -t <image_name> .
```
Creates Docker images from a Dockerfile. The `-t` flag assigns a name (tag). **Tags should be lowercase.**

### Docker Run
```bash
docker run -d -p 8080:80 <image_name>
```
- `-d` = detached mode
- `-p` = port forwarding

---

## Dockerfile Essentials

A Dockerfile is a script of commands and instructions to assemble an image.

### Key Commands:

**FROM** - Specifies the base image (starting point)
```dockerfile
FROM ubuntu:20.04
```

**RUN** - Execute commands during build phase. Each RUN creates a new layer.
```dockerfile
RUN apt-get update && apt-get install -y nginx
```

**CMD vs ENTRYPOINT**
- `CMD` - Default command, can be overridden with command line arguments
- `ENTRYPOINT` - Not overridden

---

## Advanced Concepts

### Multi-stage Builds
Used to reduce image size by keeping only what's necessary in the final image. Start with JDK for building, switch to JRE for production.

### Copy On Write (CoW) Mechanism
Docker loads only necessary files and layers into memory at runtime, making the system efficient.

---

## Performance Optimization

### Reducing Layers
Create as few layers as possible. Minimize RUN statements or combine them with `&&`:
```dockerfile
RUN apt-get update && apt-get install -y nginx && rm -rf /var/lib/apt/lists/*
```

### Base Image Optimization
Choose the right base image:
- For Java apps: use JRE instead of JDK in production
- Smaller base = faster container operations

---

## Practical Example
We created a Docker image for a Java app using multi-stage builds:
1. First stage: JDK for building the application
2. Final stage: JRE to optimize production image size
