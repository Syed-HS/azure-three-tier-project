Azure Three-Tier Network Architecture

A secure, load-balanced three-tier cloud infrastructure deployed in Microsoft Azure (centralindia, resource group rg-threetier-prod) by Syed-HS.

Overview

Public Web Tier (10.0.1.0/24): Standard Public Load Balancer (lb-web, 74.225.239.63) routing HTTP (port 80) traffic across two Ubuntu Nginx VMs (vm-web-01 and vm-web-02).

Private App/DB Tier (10.0.2.0/24): vm-appdb-01 (10.0.2.4) with no public IP, accessible on port 3306 only from the web subnet.

Management Tier (10.0.3.0/26): Azure Bastion (bas-threetier) for private browser-based SSH without exposing port 22.

Network Security: NSG rules (nsg-web and nsg-db) enforce strict tier isolation.

Tech Stack

Cloud: Microsoft Azure (VNet, Subnets, NSGs, Standard Load Balancer, Azure Bastion, Standard_D2s_v4 VMs)

OS & Server: Ubuntu 22.04 LTS, Nginx

Tools: PowerShell, Azure CLI (az), SSH, draw.io

Quick Start

Clone the repository:

git clone https://github.com/Syed-HS/azure-three-tier-project.git
cd azure-three-tier-project


Sign in & generate an SSH key:

az login
ssh-keygen -t rsa -b 4096 -f "$HOME\.ssh\id_threetier"


Deploy the infrastructure:

.\scripts\deploy.ps1


Verification

Load Balancing: 1..6 | ForEach-Object { curl.exe -s -H "Connection: close" http://74.225.239.63 } (alternates between vm-web-01 and vm-web-02).

Web → DB Allowed: nc -zv -w 3 10.0.2.4 3306 from vm-web-01 succeeds.

Public → DB Blocked: Test-NetConnection -ComputerName 10.0.2.4 -Port 3306 returns TcpTestSucceeded : False.

Documentation

ARCHITECTURE.md — Network topology and traffic flow

AUTH-SECURITY.md — NSG rules and access policy

SETUP.md — Prerequisites and provisioning notes

TESTING.md — Verification results

DEBUGGING.md — Troubleshooting guide

PLAN.md — Project checklist

scripts/deploy.ps1 — Deployment script

diagrams/three-tier-architecture.drawio — Architecture diagram

Stop VMs & Cleanup

# Stop (deallocate) all VMs
az vm deallocate -g rg-threetier-prod --name vm-web-01 --no-wait
az vm deallocate -g rg-threetier-prod --name vm-web-02 --no-wait
az vm deallocate -g rg-threetier-prod --name vm-appdb-01

# Delete the entire resource group to stop all billing (including Bastion)
az group delete --name rg-threetier-prod --yes --no-wait


Maintained by Syed-HS
