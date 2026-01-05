# Class 20 - CI/CD with Kubernetes & GitHub Actions
**Date:** 5 Jan 2026

---

## Overview

Deploying applications into a Kubernetes cluster, focusing on CI/CD - critical components in modern DevOps.

---

## CI vs CD

### Continuous Integration (CI)
- Automates integration of code changes from multiple contributors
- Key objectives:
  - Frequent code merges
  - Automated testing
  - Keep mainline code base in deployable state

### Continuous Deployment (CD)
- Extends automation to deploying changes to production
- Involves infrastructure configuration
- Provides updates without downtime

---

## Setting Up Kubernetes Environment

### Creating a Virtual Machine
- Need at least a one-node Kubernetes cluster
- Use tools like VirtualBox and Vagrant
- Vagrant scripts automate creation of virtual environments with necessary configs

### Deploying on Kubernetes
- Ensure Kubernetes is pre-installed on VM
- Can use existing AMI with pre-installed Kubernetes as a shortcut

---

## GitHub Actions

### What is it?
Automates CI/CD workflows directly in your repository. Can build, test, package, release, and deploy code right on GitHub.

### Custom Runners
Instead of GitHub-hosted runners, you can set up self-hosted runners:
1. Configure your machine (Linux recommended) as a runner
2. Register it in GitHub
3. Use for your workflows

### Configuration
```bash
# Use config.sh to register the runner
# Set up with necessary labels and security configs
```

---

## Project Work

Each team forms a project and presents it:
- Implement CI/CD using GitHub Actions
- Individual contributions matter - especially during presentations
- Everyone responsible for their unique contributions

---

## Testing and QA

Structured testing approach using environments:
- **SIT** - System Integration Testing
- **Performance Testing**
- **Security Testing**

Testing phases are often automated to minimize human error and ensure comprehensive coverage.

---

## Practical Considerations

- CI and CD are usually **separate processes** in well-structured environments
- Maintains clear separation of concerns
- CD pipelines may need specific configs tailored to your app and hosting infrastructure
