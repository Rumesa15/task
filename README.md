Multi-Region Azure Infrastructure Deployment using Terraform

Project Overview

This project demonstrates the deployment of multi-region cloud infrastructure on Microsoft Azure using Terraform.

The infrastructure is provisioned across two Azure regions — Southeast Asia and Central India — with separate resource groups, virtual networks, subnets, network security groups, public IP addresses, network interfaces, and Windows virtual machines.

The project uses Terraform’s for_each, map(object) variables, and dynamic blocks to create reusable and scalable infrastructure configurations.

Architecture

flowchart TD
    A[Terraform Configuration] --> B[Terraform for_each]
    B --> C[Azure Infrastructure]
    C --> D[Region 1 - Southeast Asia]
    C --> E[Region 2 - Central India]
    D --> F[Resource Group 1]
    F --> G[VNet 1]
    G --> H[Subnet 1]
    H --> I[NSG 1]
    I --> J[NIC 1]
    J --> K[Windows VM 1]
    E --> L[Resource Group 2]
    L --> M[VNet 2]
    M --> N[Subnet 2]
    N --> O[NSG 2]
    O --> P[NIC 2]
    P --> Q[Windows VM 2]
    G <--> R[Bidirectional VNet Peering]
    M <--> R

Infrastructure Workflow

1. Define infrastructure inputs using terraform.tfvars.
2. Declare reusable variable types using variables.tf.
3. Use Terraform for_each to provision multiple Azure resources.
4. Create two resource groups in different Azure regions.
5. Deploy virtual networks and subnets in both regions.
6. Configure public IP addresses and Network Security Groups.
7. Create network interfaces and associate them with NSGs.
8. Deploy two Windows Server 2019 virtual machines.
9. Configure bidirectional Virtual Network Peering between both VNets.

Technology Stack

* Microsoft Azure
* Terraform
* Azure Resource Groups
* Azure Virtual Networks (VNets)
* Subnets
* Network Security Groups (NSGs)
* Public IP Addresses
* Network Interfaces (NICs)
* Windows Virtual Machines
* Virtual Network Peering

Key Concepts Implemented

* Infrastructure as Code (IaC)
* Terraform for_each for resource creation
* Map and object-based variable structures
* Dynamic blocks for NSG security rules
* Resource dependencies and references
* Multi-region infrastructure deployment
* Bidirectional Virtual Network Peering

Project Highlights

* Deployed infrastructure across two Azure regions.
* Created two independent virtual networks and Windows VMs.
* Automated resource provisioning using Terraform.
* Used reusable variable-driven configurations.
* Established bidirectional VNet peering between regions.
* Implemented network security rules for HTTP and RDP.

Deployment Commands

Initialize Terraform:

terraform init

Validate configuration:

terraform validate

Preview infrastructure changes:

terraform plan

Deploy infrastructure:

terraform apply

Destroy resources when no longer required:

terraform destroy

Learning Outcome

This project strengthened my practical understanding of Terraform-based Azure infrastructure provisioning, reusable configurations, dynamic blocks, networking, and multi-region connectivity.

It demonstrates how Infrastructure as Code can simplify and automate cloud infrastructure deployment.

⸻

Note: This repository demonstrates infrastructure provisioning and network peering configuration. Actual end-to-end connectivity should be tested separately.
