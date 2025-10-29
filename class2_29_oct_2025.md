# Class 2 - DevOps Deep Dive
**Date:** 29 Oct 2025

---

## What is DevOps?

DevOps is a set of practices, cultural philosophies, and tools that integrate software development and IT operations. The goal is to deliver applications and services more rapidly and reliably.

Three components work together:
- Practices
- Cultural philosophies
- Tools

### The Hardest Part
The cultural aspect is the most challenging. DevOps often requires convincing teams with long-established processes to adopt new methodologies. Change management is tough.

---

## Key Concepts

### DevOps Philosophy
Unifying software development (Dev) and software operation (Ops) together.

### Shift Left Approach
Integrate testing earlier in the development process to detect and address issues sooner. Don't wait until the end to find bugs.

---

## Security Testing in DevOps

### Types of Security Testing I Need to Remember:

**SAST (Static Application Security Testing)**
- Analyzes application code for vulnerabilities
- Doesn't execute the code - just looks at it

**DAST (Dynamic Application Security Testing)**
- Analyzes applications while they're running
- Identifies vulnerabilities in a live state

**SCA (Software Composition Analysis)**
- Checks for vulnerabilities in open source and third-party components/libraries

### Example: SQL Injection
In Java, using `Statement` has a risk of injection attacks if inputs aren't sanitized. Using `PreparedStatement` mitigates this by safely escaping input parameters.

---

## Continuous Integration (CI) Process

The CI pipeline has these steps:

1. **Code Checkout** - Download the latest codebase from repo
2. **Dependency Management** - Install necessary dependencies to build correctly
3. **Linting** - Use tools to ensure code quality and maintainability
4. **Building** - Compile and package the code
5. **Testing** - Run unit tests to validate functionalities
6. **Security Checks** - Run SCA and SAST tools to identify vulnerabilities
7. **Artifact Creation** - Generate build artifacts (Docker images, binary packages)
8. **Deployment** - Deploy to staging environment for further testing

---

## Continuous Deployment (CD)

CD automates deployment once code passes CI. Manual intervention is only needed when predetermined thresholds or issues arise. The goal is smooth, automated pipelines that handle updates efficiently.

---

## Communication and Coordination

### API Gateway
- Routes requests to appropriate microservices
- Handles authorization and throttling

### Inter-Service Communication
Microservices communicate either:
- **Synchronously** - Real-time, blocking
- **Asynchronously** - Non-blocking, using message brokers like RabbitMQ or Kafka

---

## Key Takeaway
DevOps is about integrating and aligning dev and ops teams to automate and improve delivery and monitoring. It improves delivery processes, enhances collaboration, and increases efficiency.
