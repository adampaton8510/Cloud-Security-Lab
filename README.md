# Cloud-Security-Lab
# Notes and lab documentation for SC-900 and home lab environment. 

This repository documents my hands on experience building an enterprise identity & access management environment ( my home lab ) on my PC through VM ware using an iso of windows server 2022 turning it from an active directory domain server to a domain controller then linking it to my Azure cloud tenant.    

# Architecture.

## Vm hardware configuration. 

- Memory 2 GB
- Processors 2
- Hard Disk (NVMe) 60 GB


## Network configuration.

### Subnet scheme.

 IPV4 Address

- 192.168.1.148

 IPV4 subnet mask 

- 255.255.255.0

 IPV4 DHCP server

- 192.168.1.1

 DNS server

- 127.0.0.1


### Operating system.

- Windows server 2022

- Active directory domain services

- Domain controller

    Active directory domain services was promoted to a domain controller & then linked to the Azure cloud tenant.

  ### Verification.

    Active directory Users & Computers was used to create a test user. Then viewed Entra ID admin center to confirm user cloud synchronization. 

### Conclusion.

  Windows server 2022 was used to create Active directory domain services then promoted to domain controller to manage users & accounts on the ADDS. Then connected domain controller to azure cloud tenant via cloud sync to complete set up, where the test user was verified in Azure Entra ID admin center under Users. 


