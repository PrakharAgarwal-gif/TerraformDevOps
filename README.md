# Terraform AWS Web Infrastructure (`TerraformDevOps`)

Modular Infrastructure-as-Code (IaC) configuration written in **Terraform (HCL)** to provision a multi-subnet AWS VPC, an Application Load Balancer, security groups, and two Nginx EC2 web instances.

---

## Overview

This repository demonstrates how to structure AWS cloud infrastructure using reusable **Terraform modules** (`vpc`, `alb`, `ec2`) rather than a single monolithic configuration file.

---

## Problem Statement

Manually clicking through the AWS Console to configure VPCs, subnets, route tables, security groups, load balancers, and EC2 instances is error-prone and hard to repeat across environments. Using modular Terraform allows the entire network and compute topology to be version-controlled, previewed with `terraform plan`, and created or destroyed consistently.

---

## Features

- **Modular VPC (`modules/vpc`):** Provisions an AWS VPC (`10.5.0.0/16` default), Internet Gateway, 2 public subnets (`ap-south-1a`, `ap-south-1b`), and 2 private subnets.
- **Application Load Balancer (`modules/alb`):** Provisions an ALB, HTTP listener on port `80`, target group with `/` health check, and ALB security group.
- **Compute Layer (`modules/ec2`):** Provisions 2 EC2 instances in private subnets, restricts EC2 security group ingress (ports `80` and `22`) to traffic originating from the ALB security group, bootstraps Nginx via `user_data`, and registers both instances with the ALB target group.
- **Outputs:** Exports `alb_dns_name`, `vpc_id`, `PublicSubnetIDs`, and `PrivateSubnetIDs`.

---

## Technology Stack

- **IaC Tool:** Terraform (HCL)
- **Cloud Provider:** Amazon Web Services (AWS) — VPC, Subnets, Internet Gateway, ALB, Security Groups, EC2

---

## Architecture

```text
Internet
   │  HTTP (Port 80)
   ▼
Application Load Balancer (Public Subnets: ap-south-1a, ap-south-1b)
   │  Security Group Rule -> Target Group (HTTP :80)
   ▼
2x EC2 Nginx Instances (Private Subnets: ap-south-1a, ap-south-1b)
```

---

## Project Structure

```text
TerraformDevOps/
├── .gitignore              # Excludes .terraform/ and lock files
├── provider.tf             # AWS provider configuration
├── main.tf                 # Root module wiring MyVPC, MyALB, and MyEC2
├── variables.tf            # Input variable declarations
├── terraform.tfvars        # Sample variable values (ap-south-1, t3.micro)
├── outputs.tf              # ALB DNS, VPC ID, and subnet ID outputs
└── modules/
    ├── vpc/                # VPC, Internet Gateway, public & private subnets
    ├── alb/                # ALB, Target Group, Listener, ALB Security Group
    └── ec2/                # EC2 instances, Nginx user_data, EC2 Security Group
```

---

## Prerequisites

- **Terraform** v1.x installed ([developer.hashicorp.com/terraform](https://developer.hashicorp.com/terraform))
- **AWS CLI** configured with valid credentials (`aws configure`) and permissions for VPC, ELB, and EC2

---

## Installation & Usage (Windows / Linux)

1. **Clone the repository:**
   ```bash
   git clone https://github.com/PrakharAgarwal-gif/TerraformDevOps.git
   cd TerraformDevOps
   ```

2. **Initialize Terraform modules and AWS provider:**
   ```bash
   terraform init
   ```

3. **Validate configuration and preview changes:**
   ```bash
   terraform validate
   terraform plan
   ```

4. **Apply infrastructure (only when ready to provision billable AWS resources):**
   ```bash
   terraform apply
   ```

5. **Clean up resources after testing to avoid AWS charges:**
   ```bash
   terraform destroy
   ```

---

## Configuration

Variables are configured in `terraform.tfvars`:
- `region`: `"ap-south-1"`
- `vpc_cidr`: `"10.5.0.0/16"`
- `public_subnets`: `["10.5.1.0/24", "10.5.2.0/24"]`
- `private_subnets`: `["10.5.3.0/24", "10.5.4.0/24"]`
- `ami`: Amazon Linux / region-specific AMI ID (verify AMI validity in `ap-south-1` before running `apply`)
- `instance_type`: `"t3.micro"`

---

## Testing

Syntax and configuration verification commands:
```bash
terraform fmt -check
terraform validate
```

---

## Future Improvements

- Add public route table and NAT Gateway configuration in `modules/vpc` for full outbound internet routing from private subnets (required for `yum install -y nginx` in private subnets)
- Restrict or remove SSH port `22` ingress in favor of AWS Systems Manager Session Manager
- Configure remote Terraform state backend (S3 + state locking)
- Consolidate older duplicate Terraform repositories (`TerraForm`, `terraform-test`, `terraform-devOps`)

---

## Author

**Prakhar Agarwal**  
B.Tech Computer Science Engineering (DevOps Specialisation) — Bennett University

---

## Connect

- **GitHub:** [github.com/PrakharAgarwal-gif](https://github.com/PrakharAgarwal-gif)
- **LinkedIn:** [linkedin.com/in/prakhar-agarwal-86b130203](https://www.linkedin.com/in/prakhar-agarwal-86b130203/)
