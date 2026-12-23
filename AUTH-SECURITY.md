# Security & NSG Rules

## nsg-web (snet-public-web)
- 100 Allow HTTP 80 from Internet
- 110 Allow HTTPS 443 from Internet
- 120 Allow TCP 80 from AzureLoadBalancer
- 130 Allow SSH 22 from 10.0.3.0/26 (Bastion)

## nsg-db (snet-private-db)
- 100 Allow TCP 3306 from 10.0.1.0/24 (Web Tier)
- 110 Allow SSH 22 from 10.0.3.0/26 (Bastion)
- 120 Allow SSH 22 from 10.0.1.0/24 (Web Jump)
- 4000 Deny All VirtualNetwork Inbound
