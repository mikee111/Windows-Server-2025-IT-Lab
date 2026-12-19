[← Back to project overview](../README.md)

# Phase 1: Host and Virtual Machine Foundation

**Goal:** Build the virtual networks and create every VM before installing any roles.

> The lab guide assumed 192.168.80.0/24 for VMnet8. My actual NAT subnet is 192.168.50.0/24, so I used that range throughout.

### 1. VMnet8 (NAT) subnet

VMnet8 uses 192.168.50.0/24. This network gives DC01 its internet access.

![VMnet8 NAT subnet](P1-S02-vmnet8-nat-subnet.png)

### 2. VMnet8 (NAT) gateway

The NAT gateway is 192.168.50.2. DC01 uses it as its default gateway and DNS forwarder.

![VMnet8 NAT gateway](P1-S02-vmnet8-nat-gateway.png)

### 3. VMnet1 (host-only) with DHCP off

VMnet1 is the isolated lab network on 192.168.10.0/24. VMware's DHCP is off, so DC01 is the only DHCP server.

![VMnet1 host-only DHCP off](P1-S02-vmnet1-hostonly-dhcp-off.png)

### 4. DC01 hardware

DC01 has 4 GB RAM, 2 CPU cores and two network adapters: VMnet8 (External) and VMnet1 (Internal). The two adapters let it route between the lab and the internet.

![DC01 hardware](P1-S03-dc01-hardware.png)

### 5. TICKET01 hardware

TICKET01 is an Ubuntu Server VM with 4 GB RAM on VMnet1. It reaches the internet through DC01 and hosts the osTicket helpdesk.

![TICKET01 hardware](P1-S04-ticket01-hardware.png)

### 6. Client hardware with vTPM

The Windows 11 clients have 4 GB RAM each and sit on VMnet1. A virtual TPM is added because Windows 11 requires it.

![Client hardware with vTPM](P1-S05-client-hardware-vtpm.png)

### 7. Windows Server ISO attached to DC01

The Windows Server 2025 ISO is attached to DC01's virtual DVD drive to install the operating system.

![ISO attached to DC01](P1-S01-iso-attached-DC01.png)

### 8. Clean install snapshot

After installing the OS, I took a "Clean install" snapshot of DC01. It is a safe restore point before any configuration changes.

![Snapshot Manager DC01](P1-S06-snapshot-manager-dc01.png)

---

## Problems and Fixes

| Problem | Cause | Fix |
|---|---|---|
| The lab guide's addresses did not match my VMware network | The guide assumed VMnet8 was 192.168.80.0/24, but my actual NAT network is 192.168.50.0/24 | Checked the real range in the Virtual Network Editor and used 192.168.50.x for every address and for the DNS forwarder |
| Windows 11 setup could say the PC cannot run Windows 11 | The virtual machine had no virtual TPM | Added a virtual TPM, which needs VMware's encryption option |

Keep only the rows that really happened to you. The first row is confirmed from your notes. The second is a common issue, so delete it if you did not hit it.

**Result:** Two virtual networks and four virtual machines are ready for Phase 2.

[Next: Phase 2 →](../Phase-2-Server-Configuration/README.md)
**Result:** Two virtual networks and four VMs are ready for Phase 2.

[Next: Phase 2 →](../Phase-2-Server-Configuration/README.md)
