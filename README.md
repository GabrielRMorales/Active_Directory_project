# Active Directory Homelab Project

## Project Overview

This project documents the implementation of a Windows Active Directory environment in a virtualized homelab setting. The lab simulates a small enterprise network with a Domain Controller, client workstations, automated user provisioning, and Group Policy management.

## Objectives

- Deploy Windows Server as an Active Directory Domain Controller
- Configure DNS and DHCP services for the internal network
- Create and manage domain users via PowerShell automation
- Join Windows 10 clients to the domain
- Implement Group Policy Objects (GPOs) for centralized management
- Demonstrate enterprise Windows network administration skills

## Lab Environment Specifications

### Host System
- **Operating System**: Windows 10 Pro
- **CPU**: Intel i7-10700KF (8 Cores, 16 Logical Processors)
- **RAM**: 32 GB DDR4
- **Storage**: 1TB NVMe SSD
- **Hypervisor**: Oracle VirtualBox 7.1.4

### Network Topology

The lab consists of two network segments:
1. **External Network (NAT)** - Internet access for Domain Controller
2. **Internal Network (intnet)** - Isolated corporate network for clients

```
Internet (NAT)
      |
Windows Server 2019 (Domain Controller)
      |
      |--- Adapter 1: NAT (10.0.2.15) - Internet access
      |--- Adapter 2: Internal Network (172.16.0.1/24) - Corporate network
                |
                |--- Windows 10 Client 1 (172.16.0.x via DHCP)
                |--- Windows 10 Client 2 (172.16.0.x via DHCP)
```

## Virtual Machines

### 1. Windows Server 2019 (Domain Controller)

**Purpose**: Active Directory Domain Controller with DNS and DHCP services

**Specifications**:
- RAM: 4 GB
- CPUs: 2
- Disk: 50 GB
- OS: Windows Server 2019 Standard Evaluation

**Network Adapters**:
- Adapter 1: NAT (Internet access)
- Adapter 2: Internal Network "intnet" (172.16.0.1/24)

**Roles Installed**:
- Active Directory Domain Services (AD DS)
- DNS Server
- DHCP Server
- Remote Access Service (RAS/NAT)

**Configuration**:
- Domain: mydomain.com
- Internal IP: 172.16.0.1/24
- DHCP Scope: 172.16.0.100-200
- DNS: Self (127.0.0.1)

### 2. Windows 10 Clients (x2)

**Purpose**: Domain-joined workstations for testing user accounts and GPOs

**Specifications** (each):
- RAM: 2-4 GB
- CPUs: 2
- Disk: 50 GB
- OS: Windows 10 Pro

**Network Adapters**:
- Adapter 1: Internal Network "intnet"

**Configuration**:
- IP: DHCP (172.16.0.100-200)
- DNS: 172.16.0.1 (Domain Controller)
- Domain: mydomain.com

## Implementation Steps

### Phase 1: Domain Controller Setup

**1. Create Windows Server VM**
- Download Windows Server 2019 Evaluation ISO
- Create VM: 4GB RAM, 2 CPUs, 50GB disk
- Configure two network adapters (NAT + Internal Network)
- Install Windows Server 2019

**2. Configure Network Adapters**
- Rename adapters for clarity:
  - Adapter 1 (NAT): "Internet"
  - Adapter 2 (Internal): "Internal"
- Configure Internal adapter:
  - IP: 172.16.0.1
  - Subnet: 255.255.255.0
  - DNS: 127.0.0.1

**3. Install Active Directory Domain Services**
- Server Manager → Add Roles and Features
- Select: Active Directory Domain Services
- Install and promote to Domain Controller
- Create new forest: mydomain.com
- Set Directory Services Restore Mode password
- Restart server

**4. Configure DNS**
- DNS automatically configured with AD DS
- Verify forward lookup zone created for mydomain.com
- Verify reverse lookup zone for 172.16.0.x network

**5. Install and Configure DHCP**
- Add DHCP Server role
- Create new scope:
  - Name: Internal Scope
  - Range: 172.16.0.100 - 172.16.0.200
  - Subnet: 255.255.255.0
  - Router (Default Gateway): 172.16.0.1
  - DNS Server: 172.16.0.1
  - Lease Duration: 8 days
- Authorize DHCP server in Active Directory

**6. Configure Remote Access Service (RAS/NAT)**
- Install Remote Access role
- Select Routing role service
- Configure NAT:
  - Public interface: Internet (NAT adapter)
  - Private interface: Internal (172.16.0.1)
- Enables internal clients to access internet through DC

### Phase 2: Automated User Creation

**1. Download User Creation Script**
- Create custom PowerShell script for bulk user creation

**2. Prepare User List**
- Create names.txt with user list (one name per line)
- Format: FirstName LastName

**3. Run PowerShell Script**
```powershell
# Run PowerShell as Administrator
Set-ExecutionPolicy Unrestricted
cd C:\path\to\script
.\CreateADUsers.ps1
```

**4. Script Actions**
- Creates users in Active Directory
- Sets default password (e.g., Password1)
- Adds users to appropriate OUs
- Enables accounts

**5. Verify User Creation**
- Active Directory Users and Computers
- Check _USERS OU or custom OU
- Verify user accounts created successfully

### Phase 3: Windows 10 Client Deployment

**1. Create Windows 10 VMs**
- Download Windows 10 Pro ISO
- Create 2 VMs: 2-4GB RAM each, 2 CPUs, 50GB disk
- Set Adapter 1 to Internal Network "intnet"

**2. Install Windows 10**
- Boot from ISO
- Select Windows 10 Pro
- Create local user (temporary)
- Complete installation

**3. Verify Network Configuration**
- Settings → Network → Check IP address
- Should receive IP from DHCP (172.16.0.100-200)
- Gateway: 172.16.0.1
- DNS: 172.16.0.1

**4. Join Domain**
- Settings → System → About → Rename this PC (advanced)
- Click "Change"
- Select "Domain" and enter: mydomain.com
- Enter Domain Admin credentials
- Restart

**5. Verify Domain Join**
- Login with domain account: mydomain\username
- Command Prompt: `whoami` should show mydomain\username

### Phase 4: Group Policy Management

**1. Access Group Policy Management**
- Server Manager → Tools → Group Policy Management
- Or: gpmc.msc

**2. Create Organizational Units (OUs)**
- Right-click domain → New → Organizational Unit
- Create OUs for logical grouping:
  - Departments (IT, HR, Finance, etc.)
  - Workstations
  - Servers

**3. Create and Link GPOs**

**Example GPO 1: Desktop Wallpaper**
- Create new GPO: "Corporate Wallpaper"
- Edit → User Configuration → Policies → Administrative Templates → Desktop → Desktop
- Configure: Desktop Wallpaper
- Set wallpaper path and style
- Link to appropriate OU

**Example GPO 2: Password Policy**
- Edit Default Domain Policy
- Computer Configuration → Policies → Windows Settings → Security Settings → Account Policies
- Configure:
  - Password must meet complexity requirements: Enabled
  - Minimum password length: 8 characters
  - Maximum password age: 90 days

**Example GPO 3: Software Restrictions**
- Create new GPO: "Block Executables"
- Computer Configuration → Policies → Windows Settings → Security Settings → Software Restriction Policies
- Configure path rules to block specific applications

**4. Force GPO Update**
On client machines:
```cmd
gpupdate /force
```

**5. Verify GPO Application**
```cmd
gpresult /r
```

Shows applied GPOs and their settings

## Testing and Validation

### User Account Testing
1. Login to Windows 10 client with multiple domain accounts
2. Verify profile creation
3. Test password changes
4. Verify access to network resources

### DHCP Functionality
1. Release and renew IP on client: `ipconfig /release` then `ipconfig /renew`
2. Verify new IP from DHCP scope
3. Check DHCP lease in Server Manager

### DNS Resolution
1. Test domain name resolution: `nslookup mydomain.com`
2. Test internet connectivity: `ping google.com`
3. Verify DNS queries in DNS Manager

### Group Policy Enforcement
1. Login with different user accounts
2. Verify GPO settings applied (wallpaper, restrictions, etc.)
3. Check Event Viewer for GPO application logs

## Key Learnings

1. **Dual Network Adapters**: DC requires NAT for internet access and Internal Network for client connectivity
2. **RAS/NAT Configuration**: Essential for providing internet access to internal clients through the DC
3. **PowerShell Automation**: Bulk user creation significantly faster than manual creation
4. **DHCP Scope Planning**: Proper IP range allocation prevents conflicts
5. **GPO Hierarchy**: Understanding OU structure critical for effective policy deployment
6. **DNS Integration**: AD DS automatically configures DNS for domain functionality

## Troubleshooting Notes

**Issue 1: Clients Cannot Join Domain**
- **Solution**: Verify DNS settings point to DC (172.16.0.1), not external DNS

**Issue 2: No Internet Access on Clients**
- **Solution**: Verify RAS/NAT configured with correct interfaces (Internet as public, Internal as private)

**Issue 3: DHCP Not Assigning IPs**
- **Solution**: Ensure DHCP server is authorized in Active Directory

**Issue 4: GPO Not Applying**
- **Solution**: Run `gpupdate /force` on client and verify GPO linked to correct OU

**Issue 5: PowerShell Script Execution Blocked**
- **Solution**: Set execution policy: `Set-ExecutionPolicy Unrestricted` (run as Administrator)

## Skills Demonstrated

- Windows Server administration
- Active Directory management and configuration
- DNS and DHCP service deployment
- Network Address Translation (NAT) configuration
- PowerShell scripting and automation
- Group Policy creation and management
- Domain client deployment and management
- Windows networking and troubleshooting

## References

- Microsoft Active Directory Documentation: https://docs.microsoft.com/en-us/windows-server/identity/ad-ds/
- PowerShell AD Module Documentation: https://docs.microsoft.com/en-us/powershell/module/activedirectory/

---

**Author**: Gabriel Morales  
**Date**: December 2024
**Project Status**: Complete
