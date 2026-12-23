# Technical Architecture — Azure Three-Tier Network

## 1. Overview
A segmented, load-balanced three-tier architecture deployed in Microsoft Azure (`centralindia`) inside resource group `rg-threetier-prod`. It isolates the App/DB tier from direct internet exposure, load-balances HTTP traffic across two web VMs, and uses Azure Bastion for private SSH access.

## 2. Network Topology & IP Addressing
- **Region:** `centralindia`
- **Resource Group:** `rg-threetier-prod`
- **Virtual Network (VNet):** `vnet-threetier` (`10.0.0.0/16`)

| Subnet Name | CIDR Block | Resources | Public IP Exposure |
| :--- | :--- | :--- | :--- |
| `snet-public-web` | `10.0.1.0/24` | `vm-web-01` (`10.0.1.4`), `vm-web-02` (`10.0.1.5`) | Via Load Balancer `lb-web` (`74.225.239.63`) |
| `snet-private-db` | `10.0.2.0/24` | `vm-appdb-01` (`10.0.2.4`) | **None** (Private IP only) |
| `AzureBastionSubnet` | `10.0.3.0/26` | `bas-threetier` (`pip-bastion`) | Managed Bastion Public IP |

## 3. Core Components
- **Load Balancer (`lb-web`):** Standard Public Load Balancer (`74.225.239.63`), TCP/80 rule, HTTP health probe on `/` (5s interval, threshold 2).
- **Web Tier (`vm-web-01`, `vm-web-02`):** Two `Standard_D2s_v4` Ubuntu 22.04 VMs running Nginx.
- **Private App/DB Tier (`vm-appdb-01`):** One `Standard_D2s_v4` Ubuntu 22.04 VM listening on TCP/3306.
- **Access Tier (`bas-threetier`):** Managed Azure Bastion host for browser-based SSH without exposing port 22.

## 4. Traffic & Data Flow
1. **User → Web:** Internet Client → `74.225.239.63:80` (`lb-web`) → `vm-web-01` (`10.0.1.4`) or `vm-web-02` (`10.0.1.5`).
2. **Web → App/DB:** `10.0.1.x` → `10.0.2.4:3306` (allowed by `nsg-db`).
3. **Admin → VMs:** Browser → Azure Bastion (`10.0.3.x`, HTTPS/443) → SSH (`TCP/22`) to private VMs.
