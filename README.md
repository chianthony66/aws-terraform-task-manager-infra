# AWS Modular Infrastructure via Terraform (IaC)

A production-grade, modular Infrastructure as Code (IaC) repository built
with Terraform to provision a highly secure, 3-tier architecture on AWS.

This infrastructure is engineered to host the Team Task Manager ecosystem,
dynamically orchestrating the networking, security compliance, compute
instances, and database layers required by the React frontend and Flask API.

---

## Table of Contents

- [Overview](#overview)
- [Architecture and Security Design](#architecture-and-security-design)
- [Repository Structure](#repository-structure)
- [Module Breakdown](#module-breakdown)
- [Input Variables and Configuration](#input-variables-and-configuration)
- [Outputs](#outputs)
- [Deployment and Lifecycle Management](#deployment-and-lifecycle-management)
- [Design Assumptions and Best Practices](#design-assumptions-and-best-practices)

---

## Overview

This repository automates the lifecycle of cloud resources on AWS using
Terraform. By utilizing a highly decoupled, modular pattern, it eliminates
hardcoded values and enables repeatable, predictable environments.

It manages everything from the base networking topology down to isolated
database layers with tight firewall controls.

### Key Capabilities

- **Infrastructure as Code (IaC):**
  100% automated provisioning using HashiCorp Configuration Language (HCL)

- **Modular Multi-Tier Layout:**
  Strict separation of concerns across VPC, EC2, RDS, and Core modules

- **Secure Networking Isolation:**
  Private subnets isolate application logic and data persistence layers
  from the public internet

- **Deterministic Resource Lifecycles:**
  Optimized for clean infrastructure teardowns to eliminate configuration
  drift and avoid unnecessary cloud spend

---

## Architecture and Security Design

The infrastructure implements a strict 3-Tier Network Isolation Architecture:

**1. Web / Presentation Tier (Public Subnets)**
Hosts the React frontend EC2 instance, allowing ingress from the internet
over HTTP (80), HTTPS (443), and SSH (22).

**2. Application / Logic Tier (Private Subnets)**
Hosts the Flask API backend EC2 instance. Completely shielded from direct
internet ingress and only accepts traffic on port 5000 from the frontend
Security Group.

**3. Database / Storage Tier (Isolated Private Subnets)**
Hosts a managed PostgreSQL instance via Amazon RDS. Restricts ingress
strictly to port 5432 from the backend Security Group only.

---

## Repository Structure

    aws-terraform-task-manager-infra/
    |
    |-- modules/
    |   |-- core/
    |   |   |-- main.tf
    |   |   |-- outputs.tf
    |   |   └-- variables.tf
    |   |
    |   |-- vpc/
    |   |   |-- main.tf
    |   |   |-- outputs.tf
    |   |   └-- variables.tf
    |   |
    |   |-- ec2/
    |   |   |-- main.tf
    |   |   |-- outputs.tf
    |   |   └-- variables.tf
    |   |
    |   └-- rds/
    |       |-- main.tf
    |       |-- outputs.tf
    |       └-- variables.tf
    |
    └-- root/
        |-- main.tf
        |-- providers.tf
        |-- variables.tf
        |-- versions.tf
        └-- outputs.tf

---

## Module Breakdown

### 1. Core Module (modules/core/)

Acts as a centralized configuration orchestrator. Collects basic deployment
parameters like AWS region, availability zones, and project naming context
and exposes them to downstream modules.

### 2. VPC Module (modules/vpc/)

Establishes the foundational network topology. Provisions:
- Custom VPC
- Public and private subnets
- Internet Gateway
- Route tables
- Security groups

#### Security Groups

**Frontend Security Group** — allows inbound HTTP (80), HTTPS (443), SSH (22)

**Backend Security Group** — allows inbound port 5000 from frontend SG only

**Database Security Group** — allows inbound port 5432 from backend SG only

### 3. EC2 Module (modules/ec2/)

Deploys the compute layer including:
- Frontend EC2 instance
- Backend EC2 instance
- Ubuntu 22.04 AMI discovery
- SSH key integration

### 4. RDS Module (modules/rds/)

Deploys a managed PostgreSQL database with:
- Private subnet deployment
- DB subnet groups
- PostgreSQL engine provisioning
- Configurable database credentials

---

## Input Variables and Configuration

| Variable | Type | Description |
|----------|------|-------------|
| project_name | string | Project naming prefix |
| aws_region | string | AWS deployment region |
| azs | list(string) | Availability Zones |
| vpc_cidr | string | CIDR block for the VPC |
| public_subnet_cidrs | list(string) | Public subnet CIDRs |
| private_subnet_cidrs | list(string) | Private subnet CIDRs |
| ssh_key_name | string | Existing AWS SSH key pair |
| db_name | string | PostgreSQL database name |
| db_username | string | PostgreSQL administrator username |
| db_password | string | Sensitive database password |

---

## Outputs

| Output | Description |
|--------|-------------|
| project_context | Shared deployment metadata |
| vpc_id | VPC identifier |
| db_endpoint | PostgreSQL database endpoint |

---

## Deployment and Lifecycle Management

### Prerequisites
- Terraform CLI installed (>= 1.6.0)
- AWS CLI installed and configured with IAM credentials

### 1. Initialize Terraform working directory

    terraform init

![Terraform Init](screenshots/terraform-init.png)

### 2. Validate configuration syntax

    terraform validate

### 3. Generate and review execution plan

    terraform plan

![Terraform Plan](screenshots/terraform-plan.png)

### 4. Apply configuration to provision infrastructure

    terraform apply

![VPC Created](screenshots/vpc-created.png)

![VPC Resource Map](screenshots/vpc-resource-map.png)

![SSH into EC2](screenshots/ssh-ec2.png)

### 5. Safe automated teardown

    terraform destroy

![Terraform Destroy](screenshots/terraform-destroy.png)

---

## Design Assumptions and Best Practices

- **State Security:**
  Database password variables are marked with sensitive = true

- **Component Loose Coupling:**
  Subnet allocations are indexed programmatically

- **Clean Destruction Profiles:**
  Development settings skip final database snapshots for faster teardown

---

## Author

**Anthony Chidi**

*DevOps Engineer | Cloud Engineer | Infrastructure as Code | Terraform*
