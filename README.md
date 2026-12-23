# Project 3: Azure Three-Tier Architecture

Deployed in centralindia (rg-threetier-prod).
- Load Balancer: lb-web (74.225.239.63)
- Public Web Tier (10.0.1.0/24): vm-web-01 (10.0.1.4), vm-web-02 (10.0.1.5)
- Private DB Tier (10.0.2.0/24): vm-appdb-01 (10.0.2.4)
- Bastion (10.0.3.0/26): bas-threetier
