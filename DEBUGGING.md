# Debugging Guide

Flow: Identify -> Isolate -> Fix -> Verify

- Check backend pool: az network lb address-pool show -g rg-threetier-prod --lb-name lb-web -n be-web -o table
- Check Bastion: az network bastion show -g rg-threetier-prod -n bas-threetier --query provisioningState -o tsv
- Check VM usage: az vm list-usage --location centralindia -o table
