# Class 6 - Docker Deep Dive
**Date:** 10 Nov 2025

---

## What is Docker?

Docker is an open platform for developing, shipping, and running applications. It lets me separate applications from infrastructure for faster delivery. I can manage infrastructure the same way I manage applications.

---

## Running Applications in Containers

Containers let me package an application with all its parts (libraries, dependencies) and ship it as one package. This ensures the app runs reliably regardless of environment.

---

## Basic Docker Commands

### Running a Container
```bash
docker run -it ubuntu bash
```
Starts a new Ubuntu container with terminal access.

### Entering an Existing Container
```bash
docker exec -it <container_id> bash
```
Opens a terminal for a running container. Different from `docker run` - this is for existing containers.

### Inspecting Containers
```bash
docker ps                                  # List running containers
docker container inspect <container_id>    # Get detailed info including IP address
```

---

## Working with Docker Images

### Creating and Managing Images
1. Start with an existing image
2. Make changes inside the container
3. Create a new image capturing changes with `docker commit`

```bash
docker images                                      # List available images
docker commit -m "message" <container_id> <new_image_name>  # Create new image from container
```

### Pushing to Docker Hub
```bash
docker push <image_name>
```
Image name must start with your Docker Hub username to push.

---

## Networking and Container Communication

Finding container IP is crucial for communication between containers.
```bash
docker container inspect <container_id>
```

With the IP, I can use `curl` to communicate with the container.

---

## Dockerfile and Image Layers

- Images are created using a Dockerfile
- Defines a multi-step build process
- Each step creates a new layer
- Understanding layers is key for efficient Docker image caching

---

## Detached vs Attached Modes

```bash
docker run -d    # Runs container in detached mode (background)
```

---

## Layered Filesystems

Each Docker image consists of layers. When I make modifications and commit to a new image, I'm saving a new layer that encapsulates those changes.

---

## Docker vs VMs

Docker doesn't carry the overhead of a full OS like VMs do. It uses the host OS, making it more efficient.

### Architecture Note
Multi-architecture environments can have compatibility issues (ARM vs AMD). Need to use consistent architecture during image creation and deployment.
