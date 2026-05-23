# AWS Modular Infrastructure via Terraform (IaC)

A production-grade, modular Infrastructure as Code (IaC) repository built with Terraform to provision a highly secure, 3-tier architecture on Amazon Web Services (AWS).

This infrastructure is engineered specifically to host the Team Task Manager ecosystem, dynamically orchestrating the networking, security compliance, compute instances, and database layers required by the React frontend and Flask API.

---

## Table of Contents

- [Overview](#overview)
- [Architecture & Security Design](#architecture--security-design)
- [Repository Structure](#repository-structure)
- [Module Breakdown](#module-breakdown)
- [Input Variables & Configuration](#input-variables--configuration)
- [Outputs](#outputs)
- [Deployment & Lifecycle Management](#deployment--lifecycle-management)
- [Design Assumptions & Best Practices](#design-assumptions--best-practices)

---

## Overview

This repository automates the lifecycle of cloud resources on AWS using Terraform.

By utilizing a highly decoupled, modular pattern, it eliminates hardcoded values and enables repeatable, predictable environments.

It manages everything from the base networking topology down to isolated database layers with tight firewall controls.

### Key Capabilities

- **Infrastructure as Code (IaC):**  
  100% automated provisioning and state visualization using HashiCorp Configuration Language (HCL).

- **Modular Multi-Tier Layout:**  
  Strict separation of concerns across infrastructure components (VPC, EC2, RDS, Core Context).

- **Secure Networking Isolation:**  
  Private subnets isolate core application logic and data persistence layers from the public internet.

- **Deterministic Resource Lifecycles:**  
  Optimized for clean infrastructure teardowns (`terraform destroy`) to eliminate configuration drift and avoid unnecessary cloud spend.

---

## Architecture & Security Design

The infrastructure implements a strict **3-Tier Network Isolation Architecture**:

1. **Web / Presentation Tier (Public Subnets):**  
   Hosts the React frontend EC2 instance, allowing ingress from the internet over HTTP (80), HTTPS (443), and administrative SSH (22).

2. **Application / Logic Tier (Private Subnets):**  
   Hosts the Flask API backend EC2 instance. It is completely shielded from direct internet ingress and only accepts incoming traffic on port `5000` originating explicitly from the frontend Security Group.

3. **Database / Storage Tier (Isolated Private Subnets):**  
   Hosts a managed PostgreSQL instance via Amazon RDS. It restricts ingress strictly to port `5432`, accepting connections only from the backend application tier’s Security Group.

---

## Repository Structure

The project uses a standard root-and-module layout to keep configuration clean and reusable:

```text
aws-terraform-task-manager-infra/
│
├── modules/
│   ├── core/
│   │   ├── main.tf
│   │   ├── outputs.tf
│   │   └── variables.tf
│   │
│   ├── vpc/
│   │   ├── main.tf
│   │   ├── outputs.tf
│   │   └── variables.tf
│   │
│   ├── ec2/
│   │   ├── main.tf
│   │   ├── outputs.tf
│   │   └── variables.tf
│   │
│   └── rds/
│       ├── main.tf
│       ├── outputs.tf
│       └── variables.tf
│
└── root/
    ├── main.tf
    ├── providers.tf
    ├── variables.tf
    ├── versions.tf
    └── outputs.tf
```

---

## Module Breakdown

### 1. Core Module (`modules/core/`)

Acts as a centralized configuration orchestrator.

It collects basic deployment parameters like:

- AWS region
- Availability zones
- Project naming context

and exposes them to downstream modules.

---

### 2. VPC Module (`modules/vpc/`)

Establishes the foundational network topology.

It provisions:

- Custom VPC
- Public subnets
- Private subnets
- Internet Gateway
- Route tables
- Security groups

### Security Groups

#### Frontend Security Group

Allows inbound:

- HTTP (80)
- HTTPS (443)
- SSH (22)

#### Backend Security Group

Allows inbound:

- Port `5000`
- Only from frontend security group

#### Database Security Group

Allows inbound:

- PostgreSQL `5432`
- Only from backend security group

---

### 3. EC2 Module (`modules/ec2/`)

Deploys the compute layer.

Includes:

- Frontend EC2 instance
- Backend EC2 instance
- Ubuntu 22.04 AMI discovery
- SSH key integration

---

### 4. RDS Module (`modules/rds/`)

Deploys a managed PostgreSQL database platform.

Features include:

- Private subnet deployment
- DB subnet groups
- PostgreSQL engine provisioning
- Configurable database credentials

---

## Input Variables & Configuration

Top-level project parameters can be customized inside `root/variables.tf` or injected via `terraform.tfvars`.

| Variable | Type | Description |
|---|---|---|
| `project_name` | string | Project naming prefix |
| `aws_region` | string | AWS deployment region |
| `azs` | list(string) | Availability Zones |
| `vpc_cidr` | string | CIDR block for the VPC |
| `public_subnet_cidrs` | list(string) | Public subnet CIDRs |
| `private_subnet_cidrs` | list(string) | Private subnet CIDRs |
| `ssh_key_name` | string | Existing AWS SSH key pair |
| `db_name` | string | PostgreSQL database name |
| `db_username` | string | PostgreSQL administrator username |
| `db_password` | string | Sensitive database password |

---

## Outputs

Upon successful resource creation, the root module exposes critical connection points and deployment metadata.

| Output | Description |
|---|---|
| `project_context` | Shared deployment metadata |
| `vpc_id` | VPC identifier |
| `db_endpoint` | PostgreSQL database endpoint |

---

## Deployment & Lifecycle Management

### Prerequisites

- Terraform CLI installed (`>= 1.6.0`)
- AWS CLI installed and configured with appropriate IAM deployment credentials

---

### Execution Lifecycle Steps

### 1. Initialize Terraform working directory

(Downloads providers and provisions modules)

```bash
terraform init
```

---

### 2. Validate configuration syntax and logic consistency

```bash
terraform validate
```

---

### 3. Generate and review execution plan

```bash
terraform plan
```

---

### 4. Apply configuration changes to provision infrastructure

```bash
terraform apply
```

---

### 5. Safe automated teardown

```bash
terraform destroy
```

---

## Design Assumptions & Best Practices

- **State Security:**  
  Database password variables are marked with `sensitive = true`

- **Component Loose Coupling:**  
  Subnet allocations are indexed programmatically

- **Clean Destruction Profiles:**  
  Development settings skip final database snapshots for faster teardown

---

# Author

Anthony Chidi

DevOps / Cloud Infrastructure Engineering Project
