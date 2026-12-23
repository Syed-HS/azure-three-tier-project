# Security & NSG Specification

## 1. Security Principles
- **Default Deny:** Traffic is blocked unless explicitly allowed by NSG rules.
- **No Public DB Exposure:** `vm-appdb-01` (`10.0.2.4`) has no public IP address.
- **Key-Based SSH Only:** All VMs use SSH key authentication (`id_threetier.pub`).

## 2. NSG Rule Matrix

### Web Tier (`nsg-web` → `snet-public-web`)
| Priority | Name | Direction | Protocol | Source | Dest Port | Action |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 100 | `Allow-HTTP-Internet` | Inbound | TCP | `Internet` | `80` | Allow |
| 110 | `Allow-HTTPS-Internet` | Inbound | TCP | `Internet` | `443` | Allow |
| 120 | `Allow-AzureLB-Probe` | Inbound | TCP | `AzureLoadBalancer` | `80` | Allow |
| 130 | `Allow-SSH-Bastion` | Inbound | TCP | `10.0.3.0/26` | `22` | Allow |

### Private App/DB Tier (`nsg-db` → `snet-private-db`)
| Priority | Name | Direction | Protocol | Source | Dest Port | Action |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 100 | `Allow-DB-From-Web` | Inbound | TCP | `10.0.1.0/24` | `3306` | Allow |
| 110 | `Allow-SSH-From-Bastion` | Inbound | TCP | `10.0.3.0/26` | `22` | Allow |
| 120 | `Allow-SSH-From-WebJump` | Inbound | TCP | `10.0.1.0/24` | `22` | Allow |
| 4000 | `Deny-All-VNet-Inbound` | Inbound | Any | `VirtualNetwork` | `Any` | Deny |

## 3. Private Access Method
- Primary: Azure Portal → `vm-appdb-01` → **Connect → Bastion** using username `azureuser` and private key `id_threetier`.