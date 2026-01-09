# Class 22 - Introduction to Terraform
**Date:** 9 Jan 2026

---

## What is Terraform?

An open-source tool for managing cloud infrastructure through code. Automates and controls IT resources across multiple providers (AWS, Azure, Google Cloud).

### Key Characteristics

**Platform Agnostic** - Works with various cloud providers, giving flexibility in managing infrastructure across different platforms.

**Infrastructure as Code (IaC)** - Automates infrastructure management using code, ensuring consistency and reducing manual configuration errors.

---

## Terraform Lifecycle Commands

### 1. Terraform Init
```bash
terraform init
```
- Initializes working directory with Terraform config files
- Downloads necessary modules and providers
- Locks provider versioning for compatibility

### 2. Terraform Plan
```bash
terraform plan
```
- Compares current state with desired state
- Generates an execution plan
- Preview changes without applying them

### 3. Terraform Apply
```bash
terraform apply
```
- Executes changes to reach desired state
- Modifies infrastructure based on the plan

### 4. Terraform Destroy
```bash
terraform destroy
```
- Removes all configurations defined in Terraform files
- Cleans up infrastructure

---

## Advantages of Terraform

| Benefit | Description |
|---------|-------------|
| **Speed & Efficiency** | Automates creating and updating infrastructure, reducing time and cost |
| **Consistency** | Ensures uniformity, reduces manual config discrepancies |
| **Version Control** | Scripts can be maintained in Git for easy rollback and audit |

---

## Supporting Tools

### Configuration Management Tools
Complementary tools alongside Terraform:
- Ansible
- Puppet
- Chef

These manage software configurations and updates on infrastructure.

### Server Templating Tools
- **Vagrant** - Creates virtual environments
- **Docker** - Containerized services

---

## Practical Example: Creating an EC2 Instance

1. Define infrastructure in `.tf` configuration files
2. Specify resources like EC2 instances
3. Run Terraform commands:
   ```bash
   terraform init    # Initialize
   terraform plan    # Preview changes
   terraform apply   # Create resources
   ```
4. Manage changes and deletions with Terraform state management

---

## Key Takeaway
Terraform is powerful for modern infrastructure management. Promotes best practices through IaC capabilities - provides speed, consistency, and clear audit trail through version control.
