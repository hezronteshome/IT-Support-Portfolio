# Active Directory & Windows Server Lab

## Overview

This project documents a hands-on Active Directory home lab built in Oracle VirtualBox using Windows Server 2025 and Windows 11 Enterprise.

The goal was to practice common entry-level IT support and junior systems administration tasks in a realistic Windows domain environment. I built the domain, created and managed users and organizational units, joined a workstation to the domain, configured Group Policy, deployed shared resources, troubleshot authentication and DNS issues, and used PowerShell remoting for remote support.

## Lab Environment

| System | Role | Configuration |
| --- | --- | --- |
| `SERVER-DC01` | Domain Controller / DNS | Windows Server 2025 |
| `WORKSTATION-01` | Domain-joined client | Windows 11 Enterprise |
| Domain | Active Directory forest/domain | `hglab.local` |
| Domain Controller IP | Internal lab network | `192.168.50.10` |
| Workstation IP | Internal lab network | `192.168.50.30` |
| Hypervisor | Virtual lab platform | Oracle VirtualBox |

The client workstation uses the domain controller as its DNS server so it can locate Active Directory services correctly.

## Active Directory Build

I installed Active Directory Domain Services, promoted `SERVER-DC01` to a domain controller, and created the `hglab.local` domain.

I then created an OU structure for employee departments and workstations:

```text
hglab.local
├── Employees
│   ├── FINANCE
│   ├── HR
│   ├── IT
│   └── SALES
└── Workstations
```

Selected setup evidence:

![Windows Server installed](Screenshots/02-windows-server-installed-server-manager.png)

![Domain controller static IP](Screenshots/07-domain-controller-static-ip.png)

![DNS configuration](Screenshots/08-domain-controller-dns-configuration.png)

![AD DS role installed](Screenshots/09-ad-ds-role-installed.png)

![Active Directory domain created](Screenshots/10-active-directory-domain-created.png)

![OU structure](Screenshots/11-active-directory-ou-structure.png)

## User Administration

I created domain users to simulate employees in different departments, including:

- Maya Johnson — `mjohnson` — Sales
- Jordan Lee — `jlee` — HR

I practiced new-hire onboarding, password resets, forced password changes, account lockout troubleshooting, account unlocking, disabling and re-enabling accounts, and verifying user authentication on a domain-joined workstation.

![New hire provisioning](Screenshots/12-ad-new-hire-provisioning.png)

![Password reset verification](Screenshots/13-ad-password-reset-verification.png)

![Account lockout detected](Screenshots/14-ad-account-lockout-detected.png)

![Account unlock verification](Screenshots/15-ad-account-unlock-verification.png)

## Domain Join & DNS

I configured `WORKSTATION-01` with a static IP address and pointed its DNS configuration to `SERVER-DC01`.

I verified connectivity and name resolution with commands including:

```powershell
ping 192.168.50.10
nslookup hglab.local
```

I then joined the workstation to `hglab.local` and verified domain authentication with `whoami`, `hostname`, and `systeminfo`.

## Group Policy

I created and tested multiple Group Policy Objects, including:

- Sales - Disable Control Panel
- Sales - Map S Drive
- Sales - Deploy Printer
- Workstations - Deploy 7-Zip

I verified policy application with:

```cmd
gpupdate /force
gpresult /r
```

I also tested GPO scope by moving users between OUs and confirming that Sales-specific policies appeared or disappeared as expected.

## Shared Folder & NTFS Permissions

I created a Sales department share:

```text
\\SERVER-DC01\Sales
```

I used the `GG-Sales` security group to control access and configured both SMB share permissions and NTFS permissions.

Testing confirmed that:

- Maya, a Sales user, could open and modify the Sales share.
- Jordan, an HR user, was denied access.

This also provided practice troubleshooting the difference between share-level permissions and NTFS permissions.

## Mapped Drive Deployment

I used Group Policy Preferences to automatically map the Sales share as:

```text
S: -> \\SERVER-DC01\Sales
```

I verified that Sales users received the drive while HR users did not.

I also simulated a missing mapped-drive ticket, verified the GPO with `gpresult`, refreshed policy, and restored the drive.

## Printer Deployment

I created a shared test printer named:

```text
Sales-Office-Printer
```

I deployed the printer to Sales users with Group Policy and verified the result with:

```powershell
Get-Printer
```

I also confirmed that the printer did not appear for HR users.

## DNS Troubleshooting

I intentionally changed the workstation DNS server to `8.8.8.8` to simulate a DNS misconfiguration.

The workstation could still reach the domain controller by IP address, but domain-name resolution failed.

I diagnosed and repaired the issue using:

```cmd
ipconfig /all
ping 192.168.50.10
nslookup hglab.local
ipconfig /flushdns
```

I restored the correct DNS server:

```text
192.168.50.10
```

and confirmed domain resolution worked again.

## Account Lockout & Event Viewer

I configured a domain account lockout threshold of five invalid sign-in attempts and intentionally locked a test user account.

I then:

- Unlocked the user in Active Directory
- Verified successful login afterward
- Investigated the incident in Event Viewer
- Identified Security Event ID `4740`

This simulated a common help-desk account lockout ticket.

## PowerShell Remoting

I enabled PowerShell remoting on `WORKSTATION-01`:

```powershell
Enable-PSRemoting -Force
```

From `SERVER-DC01`, I tested WinRM and created a remote PowerShell session:

```powershell
Test-WSMan WORKSTATION-01
Enter-PSSession -ComputerName WORKSTATION-01
```

Inside the remote session, I checked the workstation hostname, authenticated user, services, hardware information, disk space, and running processes.

## Remote Service Troubleshooting

I simulated a service failure by remotely stopping the Print Spooler service:

```powershell
Stop-Service Spooler
Get-Service Spooler
```

I then restored it remotely:

```powershell
Start-Service Spooler
Get-Service Spooler
```

This demonstrated remote diagnosis and recovery without directly interacting with the user's workstation.

## Software Deployment with Group Policy

For the final lab task, I deployed 7-Zip using a computer-based Group Policy and an MSI package stored on a shared network path.

The deployment initially failed because the package was referenced with a local server path:

```text
C:\Software\7Zip\7z2606-x64.msi
```

I diagnosed the issue and corrected the package source to a UNC path:

```text
\\SERVER-DC01\Software\7z2606-x64.msi
```

After correcting share/NTFS permissions and refreshing Group Policy, the software installed successfully on `WORKSTATION-01`.

## Help Desk Documentation

I also documented simulated support incidents in the `Documentation` folder:

- [AD-001 - New Employee Onboarding](Documentation/AD-001-New-Employee-Onboarding.rtf)
- [AD-002 - Forgotten Employee Password](Documentation/AD-002-Forgotten-Employee-Password.rtf)
- [AD-003 - Employee Account Lockout](Documentation/AD-003-Employee-Account-Lockout.rtx.rtf)

## Skills Demonstrated

- Active Directory Domain Services
- Windows Server 2025
- Windows 11 Enterprise
- DNS and TCP/IP troubleshooting
- Domain joins
- Active Directory Users and Computers
- Organizational Units
- User provisioning and account administration
- Password resets and account lockouts
- Security groups
- Group Policy Management
- Group Policy troubleshooting
- SMB file sharing
- NTFS permissions
- Mapped network drives
- Shared printer deployment
- Event Viewer
- PowerShell
- WinRM / PowerShell remoting
- Remote service troubleshooting
- MSI software deployment
- Oracle VirtualBox networking

## Key Takeaway

This lab went beyond initial Active Directory setup. I intentionally created and fixed realistic support problems involving authentication, permissions, DNS, Group Policy, mapped drives, printers, services, and software deployment.

The project gave me practical experience troubleshooting how Windows clients, DNS, Active Directory, Group Policy, permissions, and remote administration work together in a domain environment.
