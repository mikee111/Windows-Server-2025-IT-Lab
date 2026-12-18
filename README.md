# Windows Server 2025 IT Lab

A virtualized Active Directory environment built in VMware Workstation: a Windows Server 2025 domain controller (lab.local) providing name resolution, automatic address assignment and a routed internet connection, Windows 11 domain clients, and an Ubuntu help desk server running osTicket.

## Network Diagram

![Network diagram showing the internet, DC01 and the private lab network](diagrams/network-diagram.png)

## Lab Layout

| Machine | Operating system | Role | Address |
|---|---|---|---|
| DC01 | Windows Server 2025 | Domain controller, name resolution, automatic address assignment, internet sharing | 192.168.10.10 (Internal), 192.168.50.128 (External) |
| DC02 | Windows Server 2025 | Second domain controller | 192.168.10.11 |
| TICKET01 | Ubuntu Server | osTicket help desk | 192.168.10.20 |
| Client1, Client2 | Windows 11 | Domain-joined clients | Automatic, 192.168.10.100 to 192.168.10.200 |

**Networks:** VMnet8 (internet-facing, 192.168.50.0/24) and VMnet1 (private lab network, 192.168.10.0/24).

## Tools and Technologies

Windows Server 2025, Windows 11, Ubuntu Server, VMware Workstation, Active Directory, name resolution (DNS), automatic address assignment (DHCP), internet sharing (Routing and Remote Access with network address translation), Group Policy, osTicket, PowerShell, Remote Desktop

## Phases

| Phase | What I built |
|---|---|
| [Phase 1: Host and Virtual Machine Foundation](Phase-1-VMware-Setup/README.md) | Virtual networks and virtual machines |
| [Phase 2: DC01 Base Configuration](Phase-2-Server-Configuration/README.md) | Server name, administrator password, fixed network addresses |
| Phase 3: Roles and Core Services | Active Directory Domain Services, name resolution, automatic address assignment, internet sharing |
| Phase 4: Active Directory Structure, Shares and Group Policy | Departments (HR, IT, Finance, Sales and others): organizational units, groups, users, file shares. Group Policy: password rules in the Default Domain Policy (domain level only), drive mapping linked to each department's organizational unit, wallpaper set with a network path, and Control Panel blocked for the Sales organizational unit (a user setting, so it follows the user's unit and not the computer's) |
| Phase 5: Clients | Windows 11 clients joined to the domain |
| Phase 6: Ticketing | osTicket help desk and simulated support tickets |
| Phase 7: Level Up | PowerShell automation, Remote Desktop, second domain controller |

---

## Phase 1: Host and Virtual Machine Foundation

**Goal:** Build the virtual networks and create every virtual machine before installing any server roles.

> The lab guide assumed the address range 192.168.80.0/24 for VMnet8. My actual internet-facing network uses 192.168.50.0/24, so I used that range throughout.

### 1. VMnet8 (internet-facing network) address range

VMnet8 uses the address range 192.168.50.0/24. This network gives DC01 its internet access.

![VMnet8 network address range](Phase-1-VMware-Setup/P1-S02-vmnet8-nat-subnet.png)

### 2. VMnet8 (internet-facing network) gateway

The gateway address is 192.168.50.2. DC01 uses it as its default route to the internet and as the server that answers outside name lookups.

![VMnet8 gateway address](Phase-1-VMware-Setup/P1-S02-vmnet8-nat-gateway.png)

### 3. VMnet1 (private lab network) with VMware's address assignment turned off

VMnet1 is the isolated lab network on 192.168.10.0/24. VMware's own automatic address assignment is turned off, so DC01 is the only server that hands out addresses.

![VMnet1 private network with automatic address assignment off](Phase-1-VMware-Setup/P1-S02-vmnet1-hostonly-dhcp-off.png)

### 4. DC01 hardware

DC01 has 4 GB of memory, 2 processor cores and two network adapters: one on VMnet8 (External) and one on VMnet1 (Internal). Two adapters let it route traffic between the lab and the internet.

![DC01 hardware settings](Phase-1-VMware-Setup/P1-S03-dc01-hardware.png)

### 5. TICKET01 hardware

TICKET01 is an Ubuntu Server virtual machine with 4 GB of memory on VMnet1. It reaches the internet through DC01 and hosts the osTicket help desk.

![TICKET01 hardware settings](Phase-1-VMware-Setup/P1-S04-ticket01-hardware.png)

### 6. Client hardware with a virtual security chip

The Windows 11 clients have 4 GB of memory each and sit on VMnet1. A virtual Trusted Platform Module (a security chip) is added because Windows 11 requires it.

![Client hardware with virtual security chip](Phase-1-VMware-Setup/P1-S05-client-hardware-vtpm.png)

### 7. Windows Server installation disc attached to DC01

The Windows Server 2025 installation disc image is attached to DC01's virtual DVD drive so the operating system can be installed.

![Installation disc attached to DC01](Phase-1-VMware-Setup/P1-S01-iso-attached-DC01.png)

### 8. Clean install snapshot

After installing the operating system, I took a "Clean install" snapshot of DC01. It is a safe restore point before any configuration changes.

![Snapshot Manager for DC01](Phase-1-VMware-Setup/P1-S06-snapshot-manager-dc01.png)

**Result:** Two virtual networks and four virtual machines are ready for Phase 2.

[Next: Phase 2 →](Phase-2-Server-Configuration/README.md)

---

## Problems and Fixes

| Problem | Fix |
|---|---|
| The Internal network showed "Public" instead of "DomainAuthenticated" after promotion | Restarted the Network Location Awareness service (`Restart-Service NlaSvc`) or rebooted |
| Automatic address assignment could not be authorized | Signed in as `LAB\Administrator`, then reopened the console |
| A stray External address record in the lab.local zone caused odd client failures | Deleted the record that pointed to 192.168.50.128 |
| The Internal network was missing under internet sharing | Added it with New Interface, then restarted the server |
| Windows 11 setup demanded internet and a Microsoft account | Pressed Shift+F10 and ran `OOBE\BYPASSNRO`, then used a local account |
| Simple passwords such as "1" were rejected | Used complex passwords that meet the password policy |
| The wallpaper did not appear at first | Signed out and back in, then ran `gpupdate /force` |

## Quick Test Commands

| Command | What it checks |
|---|---|
| `ipconfig /all` | The settings a client received automatically |
| `ping <address>` | Basic connection to a machine |
| `nslookup <name>` | Name resolution |
| `ping 8.8.8.8` | The internet path, without name resolution |

## Summary

- Built a virtualized Active Directory environment on Windows Server 2025 with routed internet sharing, name resolution, automatic address assignment, Group Policy and department file shares.
- Deployed the osTicket help desk and resolved simulated tickets covering lockouts, permissions and network issues.
- Automated user creation with PowerShell.
