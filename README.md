# IT Simplera Solution – System Administration Internship

**Intern:** Youness Angar  
**Program:** System Administration & IT Infrastructure Services  
**Internship Batch:** Batch 02  
**Training Organization:** IT Simplera Solution  
**Team Lead:** Tahir Zaman  

## Overview

This repository documents my practical learning journey during the IT Simplera Solution System Administration & IT Infrastructure Services Internship.

It contains five weeks of hands-on tasks focused on building, configuring, securing, and administering a Windows-based enterprise IT infrastructure.

The exercises follow a progressive learning approach, starting with virtualization and Windows client administration and moving toward Windows Server, Active Directory, and core domain infrastructure services.

## Technologies & Tools

- **Virtualization:** VMware Workstation
- **Operating Systems:** Windows 10, Windows Server 2019
- **Identity Management:** Active Directory Domain Services (AD DS)
- **Networking Services:** DNS, DHCP, NTP
- **Security:** Windows Defender Firewall, Local Security Policy, BitLocker
- **Remote Administration:** Remote Desktop Protocol (RDP)
- **File Services:** SMB
- **Centralized Administration:** Group Policy Objects (GPO)
- **Command-Line Tools:** DiskPart, PowerShell, CMD, ipconfig, ping, nslookup, dcdiag

## Weekly Practical Tasks

### Week 01 – Foundations: Building the Enterprise Virtual Lab

**Focus:** Virtualization, virtual machine deployment, and disk management.

Activities:
- Installed and configured VMware Workstation.
- Created a Windows 10 virtual machine.
- Configured virtual CPU, RAM, disk, and NAT networking.
- Managed virtual disk partitions using DiskPart.
- Installed Windows and verified the resulting system configuration.

**Key technologies:** VMware Workstation, Windows 10, DiskPart, MBR/GPT.

### Week 02 – Enterprise Client Administration, Firewall & Remote Access

**Focus:** Windows endpoint administration and security.

Activities:
- Created and managed local user accounts and groups.
- Configured password and account lockout policies.
- Deployed a second Windows 10 client.
- Verified connectivity between virtual machines.
- Configured RDP with Network Level Authentication.
- Created and tested custom Windows Defender Firewall rules.
- Reviewed security events and verified essential services.

**Key technologies:** Windows 10, Local Security Policy, RDP, Windows Defender Firewall, Event Viewer.

### Week 03 – Windows Server 2019 Provisioning & Initial Server Administration

**Focus:** Windows Server deployment and initial configuration.

Activities:
- Installed Windows Server 2019 Desktop Experience.
- Configured the server hostname and initial settings.
- Reviewed Server Manager and administrative tools.
- Configured Remote Desktop and update settings.
- Explored BitLocker Drive Encryption.
- Practiced system diagnostics and Event Viewer analysis.

**Key technologies:** Windows Server 2019, Server Manager, BitLocker, RDP, PowerShell, Event Viewer.

### Week 04 – Enterprise Identity Infrastructure with Active Directory Domain Services

**Focus:** Centralized identity and domain administration.

Activities:
- Installed the Active Directory Domain Services role.
- Promoted the server to a Domain Controller.
- Created a new forest and domain.
- Explored Active Directory management consoles.
- Created and managed Organizational Units, users, and security groups.
- Joined a Windows 10 client to the domain.
- Verified domain authentication and directory functionality.

**Key technologies:** AD DS, Active Directory Users and Computers, DNS, Kerberos, Domain Controller.

### Week 05 – Core Network & Domain Infrastructure Services

**Focus:** Deploying and managing essential enterprise domain services.

Activities:
- Verified network configuration and time synchronization.
- Configured DNS forward and reverse lookup zones.
- Created DNS records, including A, PTR, and CNAME records.
- Installed and authorized the DHCP Server role.
- Configured DHCP scopes and client address assignment.
- Configured Windows File Services and SMB shared storage.
- Created and deployed Group Policy Objects.
- Explored centralized workstation administration.

**Key technologies:** DNS, DHCP, NTP, SMB, Group Policy Management, Windows Server 2019.

## Repository Structure

```text
ITSimplera-System-Administration-Internship/
│
├── README.md
│
├── Week-01-Virtual-Lab/
│   ├── Report/
│   ├── Screenshots/
│   └── Notes/
│
├── Week-02-Client-Administration-Firewall-RDP/
│   ├── Report/
│   ├── Screenshots/
│   └── Notes/
│
├── Week-03-Windows-Server-2019/
│   ├── Report/
│   ├── Screenshots/
│   └── Notes/
│
├── Week-04-Active-Directory/
│   ├── Report/
│   ├── Screenshots/
│   └── Notes/
│
└── Week-05-DNS-DHCP-File-Services-GPO-NTP/
    ├── Report/
    ├── Screenshots/
    └── Notes/
```

## Learning Outcomes

Through these practical exercises, I have developed and strengthened skills in:

- Deploying and managing virtual machines.
- Installing and administering Windows client and server operating systems.
- Managing local users, groups, and security policies.
- Configuring endpoint firewalls and remote access.
- Deploying and managing Active Directory infrastructure.
- Administering DNS and DHCP services.
- Configuring shared storage and access permissions.
- Implementing Group Policy for centralized administration.
- Performing basic system and network troubleshooting.

## Acknowledgements

I would like to thank **IT Simplera Solution** and **Tahir Zaman** for providing this practical learning opportunity, guidance, and structured weekly assignments.

This repository represents my progress throughout the internship and serves as a technical reference for the configurations and concepts explored in the lab.

---

**Note:** This repository is intended for educational and documentation purposes. Lab configurations, screenshots, and reports should reflect the actual virtual environment and practical work.