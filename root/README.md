# AWS Terraform Task Manager Infrastructure

This repository contains the **Infrastructure as Code (IaC)** for a three-tier Task Management application. It uses a **modular Terraform architecture** to deploy a secure and scalable environment on AWS.

## 🏗️ Architecture Overview

The infrastructure is designed with a three-tier security model to ensure isolation and protection of data:

* **Networking (VPC):** A custom VPC with public and private subnets spanning multiple Availability Zones. Includes an Internet Gateway and Route Tables.
* **Compute (EC2):**
    * **Frontend:** A public-facing EC2 instance running the React-based UI (Ports 80/443).
    * **Backend:** A private EC2 instance running the API (Port 5000), accessible only from the Frontend Security Group.
* **Database (RDS):** A private PostgreSQL instance, accessible only from the Backend Security Group on Port 5432.

## 📁 Project Structure

The project is organized into reusable modules to follow DevOps best practices:

```text
.
├── modules/
│   ├── vpc/      # VPC, Subnets, IGW, and Security Groups
│   ├── ec2/      # Frontend and Backend instance definitions
│   └── rds/      # PostgreSQL database and subnet groups
└── root/
    ├── main.tf       # Root module calling all sub-modules
    ├── providers.tf  # AWS provider and version constraints
    ├── variables.tf  # Global input variables
    └── outputs.tf    # Infrastructure endpoints and public IPs

    🚀 Deployment Instructions
Prerequisites
AWS CLI configured with IAM credentials.

Terraform (v1.0+) installed on your local machine.

Execution Steps
Initialize the working directory:

Bash
terraform init
Verify the execution plan:

Bash
terraform plan
Deploy the infrastructure:

Bash
terraform apply
Maintained by: Anthony Chidi
Project: DevOps Infrastructure Migration