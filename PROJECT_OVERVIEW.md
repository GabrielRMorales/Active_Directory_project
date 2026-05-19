# Active Directory Homelab

## Project Overview
Virtualized Windows enterprise environment simulating a small corporate network with centralized identity management, automated user provisioning, and policy enforcement.
**Host:**: Windows 10 Pro · Intel i7-10700KF · 32GB RAM · VirtualBox 7.1.4

## Architecture
```
Internet (NAT)
      |
Windows Server 2019 — Domain Controller
      |--- NAT adapter (internet access + RAS/NAT)
      |--- Internal Network 172.16.0.1/24
            |
            |--- Windows 10 Client 1 (172.16.0.x)
            |--- Windows 10 Client 2 (172.16.0.x)
```

## What Was Built

### Domain Controller (Windows Server 2019)

- Deployed Active Directory Domain Services for mydomain.com
- Configured integrated DNS with forward and reverse lookup zones
- Set up DHCP scope (172.16.0.100–200) with AD authorization
- Configured RAS/NAT to provide internet access to internal clients

### Automated User Provisioning

- Wrote PowerShell script to bulk-create AD users from a names list
- Automated OU assignment, password configuration, and account enablement
- Reduced user creation time compared to manual ADUC management

### Domain Clients (Windows 10 x2)

- Joined both workstations to mydomain.com
- Verified DHCP lease assignment and DNS resolution through the DC
- Tested domain login with provisioned user accounts

### Group Policy Objects

- Enforced corporate desktop wallpaper via User Configuration GPO
- Configured domain-wide password policy (complexity, length, expiry)
- Implemented software restriction policies to block unauthorized executables
- Verified GPO application with gpresult /r and gpupdate /force

---

## Skills Demonstrated

- Windows Server administration and AD DS deployment
- DNS and DHCP configuration in an enterprise context
- PowerShell automation for identity management
- Group Policy design and enforcement
- RAS/NAT configuration for internal network routing
-  Domain client deployment and troubleshooting

---

Key Troubleshooting Scenarios

- Resolved domain join failures by correcting client DNS to point to DC
- Fixed DHCP assignment issues by authorizing server in Active Directory
- Debugged GPO application failures using gpresult and Event Viewer
- Corrected RAS/NAT interface assignments to restore client internet access

---

**Status:** Complete · December 2024
