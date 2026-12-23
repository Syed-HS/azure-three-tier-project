# Testing & Verification

- T1 Load Balancer: PASSED (alternated vm-web-01 and vm-web-02)
- T2 Web -> DB (10.0.2.4:3306): PASSED (connection succeeded)
- T3 Public -> DB (10.0.2.4:3306): PASSED (TcpTestSucceeded: False)
- T4 Azure Bastion: PASSED (Succeeded)
- T5 VMs Stopped: PASSED (all 3 VM deallocated)
