# Azure IaC Automation with Terraform & Ansible

## Project Overview

This project demonstrates Infrastructure as Code (IaC) and Configuration Management by deploying a secure Azure environment using **Terraform** and configuring Linux virtual machines with **Ansible**.

The environment follows a multi-tier architecture similar to an AWS deployment and demonstrates cloud networking, security, automation, and Infrastructure as Code best practices.

---

# Architecture

```
                    Internet
                        |
                Azure Public IP
                        |
                  Web Linux VM
                 (10.0.1.10)
                        |
                 Azure Virtual Network
          ---------------------------------
          |               |               |
      Web Subnet      App Subnet     Mgmt Subnet
      10.0.1.0/24     10.0.2.0/24    10.0.3.0/24
          |               |
      Web NSG         App NSG
          |               |
      Web Server -----> Application Server
```

---

# Technologies Used

- Microsoft Azure
- Terraform
- Ansible
- Azure Resource Manager (ARM)
- Azure Virtual Network
- Azure Network Security Groups
- Azure Route Tables
- Ubuntu Linux
- SSH
- Git
- GitHub

---

# Project Structure

```
azure/
│
├── main.tf
├── providers.tf
├── variables.tf
├── terraform.tfvars
├── outputs.tf
│
├── modules/
│   ├── vnet/
│   │      main.tf
│   │      variables.tf
│   │      outputs.tf
│   │
│   └── vm/
│          main.tf
│          variables.tf
│          outputs.tf
│
└── ansible/
       inventory.ini
       ansible.cfg
       playbook.yml
```

---

# Infrastructure Created

Terraform deploys:

- Resource Group
- Virtual Network
- Web Subnet
- App Subnet
- Management Subnet
- Route Table
- Web Network Security Group
- Application Network Security Group
- Management Network Security Group
- Public IP
- Network Interfaces
- Two Ubuntu Linux Virtual Machines

---

# Network Layout

## Web Tier

- Public IP
- SSH allowed only from Admin IP
- HTTP allowed from Internet
- HTTPS allowed from Internet

Private IP

```
10.0.1.10
```

---

## Application Tier

No Public IP

Private IP

```
10.0.2.10
```

Security Rules

- SSH only from Management Network
- Application traffic only from Web subnet
- No Internet access

---

## Management Tier

Reserved for:

- Bastion Host
- Jump Box
- Azure Bastion (future enhancement)

---

# Security

Implemented security controls include:

- Least Privilege
- Network Segmentation
- Network Security Groups
- Static Private IP Addresses
- Restricted SSH Access
- Public access only to Web Tier

---

# Terraform Modules

## VNet Module

Creates

- VNet
- Subnets
- Route Tables
- NSGs
- Outputs

Outputs

- Web Subnet ID
- App Subnet ID
- Management Subnet ID
- Web NSG ID
- App NSG ID
- Management NSG ID

---

## VM Module

Creates

- Public IP (optional)
- Network Interface
- NSG Association
- Ubuntu Linux VM

Supports

- Static IP
- SSH Key Authentication
- Public IP (optional)

---

# Terraform Outputs

After deployment Terraform returns

```
Web VM Public IP

Web VM Private IP

Application VM Private IP
```

Example

```
web_vm_public_ip = 20.x.x.x

web_vm_private_ip = 10.0.1.10

app_vm_private_ip = 10.0.2.10
```

---

# Deploying the Environment

Initialize Terraform

```
terraform init
```

Format code

```
terraform fmt -recursive
```

Validate configuration

```
terraform validate
```

Review deployment

```
terraform plan
```

Deploy

```
terraform apply
```

Destroy resources

```
terraform destroy
```

---

# SSH Access

SSH to Web VM

```
ssh -i ~/.ssh/id_rsa azureuser@<Public-IP>
```

SSH to Application VM from Web VM

```
ssh azureuser@10.0.2.10
```

---

# Ansible Configuration

Inventory

```
[web]
web1 ansible_host=<Public-IP>

[app]
app1 ansible_host=10.0.2.10
```

Ping hosts

```
ansible all -i inventory.ini -m ping
```

Run playbook

```
ansible-playbook -i inventory.ini playbook.yml
```

---

# Example Playbook Tasks

The Ansible playbook demonstrates:

- Install Updates
- Configure SSH
- Configure sysctl
- Configure firewall
- Enable services
- Verify connectivity

---

# Future Improvements

- Azure Bastion
- Load Balancer
- Azure Application Gateway
- VM Scale Sets
- Azure Key Vault
- Azure Monitor
- Log Analytics
- Azure Backup
- Availability Zones
- CI/CD with GitHub Actions
- Terraform Remote State
- Azure Storage Backend

---

# Learning Objectives

This project demonstrates:

- Infrastructure as Code
- Modular Terraform Design
- Azure Networking
- Linux Administration
- Network Security
- SSH Authentication
- Configuration Management
- Cloud Automation
- Ansible Automation
- Cloud Engineering Best Practices

---

# Author

**Cordice Loyde Saunders**

Cloud & Infrastructure Engineer

- AWS Solutions Architect Associate
- Microsoft Azure Administrator
- Terraform
- Ansible
- Azure
- AWS
- Linux
- Networking

LinkedIn

https://linkedin.com/in/cordice-saunders-3rd

Portfolio

https://cls3rdcloudresumechallenge.com

---

# License

This project is intended for educational, portfolio, and demonstration purposes.
