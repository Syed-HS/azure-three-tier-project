# Setup Guide

## Prerequisites
- Azure subscription, Azure CLI (az), PowerShell, SSH, draw.io

## Commands
1. az login
2. ssh-keygen -t rsa -b 4096 -f $HOME\.ssh\id_threetier
3. .\scripts\deploy.ps1

## Notes
- Used Standard_D2s_v4 because Standard_B1s was unavailable in centralindia.
- Test LB with: curl.exe -s -H 'Connection: close' http://74.225.239.63
