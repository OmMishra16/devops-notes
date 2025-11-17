# Class 9 - Docker Volumes
**Date:** 17 Nov 2025

---

## What are Docker Volumes?

Docker's native mechanism for persistent storage. Volumes store data independently of the container's lifecycle, preventing data loss if a container is removed.

Benefits:
- Can be shared and reused among containers
- Seamless data management
- Container interactions

---

## Why Volumes Matter

For databases where data persistence is crucial, volumes ensure data remains available even if the container crashes or is recreated. They decouple containerized apps from their storage.

---

## Key Concepts

### Ephemeral Nature of Containers
Containers are designed to stop after their task completes. When a container stops, all its data would be lost unless managed by volumes.

### Writable Layer
Every container has a writable layer where filesystem changes are stored. Changes persist across restarts unless explicitly removed.

---

## Types of Docker Volumes

### Named Volumes
- Managed by Docker
- Created with a specific name
- Reusable across containers
- Stored at `/var/lib/docker/volumes/`

### Anonymous Volumes
- Similar to named volumes but no user-defined name
- Created automatically by Docker
- Not meant to be reused across containers

### Bind Mounts
- Not managed by Docker - straight from host filesystem
- You specify exact path on host
- More flexibility but requires managing file permissions and locations yourself

---

## Practical Use Cases

### Database Persistence
When running a database in Docker, use volumes so data survives container crashes. Mount database data externally.

### Shared Storage Among Containers
Multiple containers can share access to the same data by associating them with a single volume. Containers collaborate in real time without duplicating data.

---

## Volume Commands

### Create a Volume
```bash
docker volume create <volume_name>
```

### Inspect a Volume
```bash
docker volume inspect <volume_name>
```
Shows where on host the volume data is stored and other metadata.

### Attach Volume to Container
```bash
docker run -v <volume_name>:<container_path> <image_name>
```
Mounts the volume inside container at given path.

### Read-Only Volumes
```bash
docker run -v <volume_name>:<container_path>:ro <image_name>
```
Container can only read from volume, not write to it.

---

## Key Takeaway
Volumes maintain data integrity across container runs, facilitate data sharing, and provide scalable persistent data handling.
