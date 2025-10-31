# Class 3 - CI/CD and Docker Introduction
**Date:** 31 Oct 2025

---

## What is CI/CD?

CI/CD = Continuous Integration and Continuous Deployment. It's about automatically building, testing, and deploying applications so changes get integrated quickly with minimal manual work.

---

## Continuous Integration (CI)

When I check code into a repo, it triggers an automated pipeline.

### Pipeline Steps:

1. **Linting** - Checking for syntax errors and code quality. Some orgs skip this but it's best practice to catch errors before building.

2. **Building** - Downloads necessary packages. Can include unit testing if configured.

3. **Unit Testing** - Testing individual parts/units of the application. Uses 'mocking' when testing functions that rely on external calls.

4. **SCA and SAST** - Security checks to ensure code adheres to security standards and has no known vulnerabilities.

### Artifacts
Artifacts are binary files generated during the build process. Depending on the language:
- Java: jars, wars
- Ruby: gems
- Windows: exes
- Containers: Docker images

These are crucial for testing and deployment.

---

## Docker and Containers

### What's Dockerization?
Docker packages applications into containers. A Docker image is a static artifact that can be deployed to various environments.

### Creating Docker Images
- Start from a base image
- Add layers containing your application
- Each layer is cached to save time during builds

### Pushing Images
After creating Docker images, push them to an artifact repository for storage and version control.

---

## Continuous Deployment (CD)

### Deployment Pipeline
- Starts from the artifact repository
- Can be independent or a continuation from CI

### System Integration Testing (SIT)
The initial platform where the app is deployed for testing interactions with other systems. Tests the application holistically, not in isolation.

---

## IPs in Deployment

**Public IPs** - Temporarily assigned, change when instance is stopped/started

**Elastic IPs** - Stay constant even when instance is rebooted or stopped. Useful for maintaining fixed endpoints in production.

---

## Key Takeaways
- CI/CD automates integration and deployment, reducing friction between dev and ops
- Docker and containerization offer portability and lightweight execution
- Elastic IPs maintain stable hostnames for apps that get rebooted frequently
