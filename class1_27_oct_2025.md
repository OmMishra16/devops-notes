# Class 1 - Introduction to Microservices & DevOps
**Date:** 27 Oct 2025

---

## What I Learned About Microservices

Microservices are an architectural style where an application is built as a collection of loosely coupled services. Each service is fine-grained and uses lightweight protocols.

The key difference from monolithic architecture: instead of the entire application being a single unit, microservices break it down into smaller, autonomous services that can be deployed independently.

### Benefits I noted:
- **Scalability** - Different components can be scaled independently, which is more efficient
- **Flexibility in Tech Stack** - Different microservices can use different programming languages or frameworks, so teams can pick the best tool for each task
- **Independent Deployment** - Services can be deployed on their own, making releases faster

---

## Key Concepts

### REST API Communication
Microservices communicate with each other through REST APIs. This works regardless of the underlying programming language because REST uses HTTP/HTTPS.

### Statelessness
Microservices should be stateless - they don't store any state themselves. Instead, they rely on data stores for maintaining state. This makes them easy to reproduce and scale.

### Externalized Logging
Logging is externalized since we need to trace back what happened even if individual components fail. Tools mentioned:
- Fluentd
- ELK Stack
- Splunk

---

## Load Balancing and DNS

**Load Balancer:** Distributes incoming network traffic across multiple servers so no single server gets overwhelmed. This enhances stability and availability.

**DNS (Domain Name System):** Translates domain names into IP addresses. Important because human brains are better at remembering names than numeric IPs.

---

## DevOps Introduction

### Why DevOps Matters
DevOps integrates software development (Dev) and IT operations (Ops). The goal is to shorten the development lifecycle and provide continuous delivery with high software quality.

### CI/CD
- **Continuous Integration (CI)** - Automatically testing and integrating new code changes into a shared repository several times a day
- **Continuous Deployment (CD)** - Automating the deployment of code changes to production

We'll be setting up a complete CI/CD pipeline in this course.

---

## Coming Up Next
- Docker and Kubernetes
- Containerization and orchestration
- These are crucial components of the DevOps toolkit

## Class Expectations
- Daily notes submissions on GitHub
- Active participation
- Hands-on sessions will follow theoretical classes
