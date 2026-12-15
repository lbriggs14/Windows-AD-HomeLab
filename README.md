# Windows Active Directory Home Lab

Hands-on labs that build and run a small Windows domain from scratch. I work through the everyday tasks of IT support and systems administration: building a domain controller, joining clients, managing users and Group Policy, and troubleshooting when things break.

Each lab builds on the one before it and includes the steps I took, screenshots, and a log of the problems I hit and how I solved them.

## About Me

I'm a U.S. Air Force veteran (Staff Sergeant, 6 years). I've supervised people and run whole sections of work. Now I'm moving into IT, starting with Help Desk and systems support roles. I'm currently enrolled in the RapidAscent cybersecurity program.

- LinkedIn: [linkedin.com/in/logan-r-briggs](https://www.linkedin.com/in/logan-r-briggs)
- Location: Phoenix, AZ

## Lab Environment
| Component | Details |
|---|---|
| Hypervisor | VMware Workstation Pro |
| Domain Controller | Windows Server (TODO: version), AD DS + DNS |
| Client | Windows 11 (TODO: edition) |
| Network | TODO: e.g. host-only / NAT, subnet, DC static IP |
| Domain name | TODO: e.g. `lab.local` |

## Labs
| # | Lab | Skills | Status |
|---|---|---|---|
| 01 | [Domain Controller + Windows 11 Client](labs/lab-01-domain-controller/README.md) | AD DS, DNS, static IP, domain join, OUs, users | In progress |
| 02 | Group Policy (planned) | GPOs, password policy, mapped drives, desktop restrictions | Planned |
| 03 | File Shares & Permissions (planned) | NTFS vs. share permissions, security groups | Planned |
| 04 | Help Desk Scenarios (planned) | Locked accounts, password resets, DNS/join failures | Planned |

## PowerShell Scripts

Scripts I wrote to automate common admin tasks. See [scripts/README.md](scripts/README.md).

| Script | What it does |
|---|---|
| [New-BulkADUsers.ps1](scripts/New-BulkADUsers.ps1) | Creates AD users in bulk from a CSV |
| [Unlock-ResetADUser.ps1](scripts/Unlock-ResetADUser.ps1) | Checks a user's account status, unlocks it, and optionally resets the password |
| [Get-InactiveADUsers.ps1](scripts/Get-InactiveADUsers.ps1) | Reports on accounts that haven't logged on in X days |

## Skills Demonstrated

- Active Directory Domain Services (AD DS): users, groups, Organizational Units (OUs)
- DNS (Domain Name System) as it relates to AD
- Windows Server administration
- Domain joining and client troubleshooting
- PowerShell automation
- Technical documentation
