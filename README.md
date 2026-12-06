# Azure Multi-Region 3-Tier Landing Zone (India & USA)

[![Terraform](https://img.shields.io/badge/Terraform-1.9+-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)](https://www.terraform.io/)
[![Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=for-the-badge&logo=microsoft-azure&logoColor=white)](https://azure.microsoft.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE)

Enterprise-grade, modular Terraform Infrastructure-as-Code (IaC) implementing an **Active-Active Multi-Region Azure 3-Tier Architecture** across **India (Central India)** and **USA (East US)**, fronted by **Azure Front Door** and secured with **Application Gateway WAF**, **Azure Firewall**, **NSGs**, **Azure Bastion**, **Azure Key Vault**, and **Azure Policy**.

## Architecture Overview

```mermaid
graph TD
    Users[Global Users] --> AFD[Azure Front Door]
    AFD --> AGW_IN[App Gateway WAF - India]
    AFD --> AGW_US[App Gateway WAF - USA]

    subgraph India_VNet [India Virtual Network]
        FW_IN[Azure Firewall]
        VPN_IN[VPN Gateway]
        AGW_IN --> FE_IN[Frontend Subnet + NSG: 2x Frontend VMs]
        FE_IN --> ILB_IN[Internal Load Balancer]
        ILB_IN --> BE_IN[Backend Subnet + NSG: 2x Backend VMs]
        BE_IN --> DB_IN[Database Subnet + NSG: Database VM]
        BAS_IN[Bastion Subnet: Azure Bastion] -.-> BE_IN
        BAS_IN -.-> DB_IN
        KV_IN[Azure Key Vault]
        ST_IN[Storage Account]
    end

    subgraph USA_VNet [USA Virtual Network]
        FW_US[Azure Firewall]
        AGW_US --> FE_US[Frontend Subnet + NSG: 2x Frontend VMs]
        FE_US --> ILB_US[Internal Load Balancer]
        ILB_US --> BE_US[Backend Subnet + NSG: 2x Backend VMs]
        BE_US --> DB_US[Database Subnet + NSG: Database VM]
        BAS_US[Bastion Subnet: Azure Bastion] -.-> BE_US
        BAS_US -.-> DB_US
        KV_US[Azure Key Vault]
    end
```

## Repository Structure

```text
azure-multiregion-landing-zone/
├── modules/
│   ├── vnet/                 # VNet, 4-tier Subnets (Frontend, Backend, DB, Bastion) & NSGs
│   ├── firewall_waf/         # Azure Firewall, VPN Gateway & Application Gateway WAF
│   ├── compute_3tier/        # Frontend VMs, Internal Load Balancer, Backend VMs, Database VM
│   └── bastion_keyvault/     # Azure Bastion, Azure Key Vault & Storage Account
├── environments/
│   ├── dev/                  # Dev environment tfvars.example
│   ├── uat/                  # UAT environment tfvars.example
│   └── prod/                 # Prod Multi-Region (India + USA) configuration
├── .gitignore
├── LICENSE
└── README.md
```

## Quick Start

```bash
cd environments/prod
cp terraform.tfvars.example terraform.tfvars
terraform init
terraform plan -out=tfplan
terraform apply tfplan
```
