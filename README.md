# Windows Server 2025 IT Lab

A virtualized Active Directory environment built in VMware Workstation: a Windows Server 2025 domain controller (lab.local) with DNS, DHCP and a routed NAT topology (RRAS), Windows 11 domain clients, and an Ubuntu osTicket helpdesk.

---

## Phase 1: Host and VM Foundation

**Goal:** Build the virtual networks and create every VM before installing any roles.

> The lab guide assumed 192.168.80.0/24 for VMnet8. My actual NAT subnet is 192.168.50.0/24, so I used that range throughout.

### 1. VMnet8 (NAT) subnet

VMnet8 uses 192.168.50.0/24. This network gives DC01 its internet access.

![VMnet8 NAT subnet](Phase-1-VMware-Setup/P1-S02-vmnet8-nat-subnet.png)

### 2. VMnet8 (NAT) gateway

The NAT gateway is 192.168.50.2. DC01 uses it as its default gateway and DNS forwarder.

![VMnet8 NAT gateway](Phase-1-VMware-Setup/P1-S02-vmnet8-nat-gateway.png)

### 3. VMnet1 (host-only) with DHCP off

VMnet1 is the isolated lab network on 192.168.10.0/24. VMware's DHCP is off, so DC01 is the only DHCP server.

![VMnet1 host-only DHCP off](Phase-1-VMware-Setup/P1-S02-vmnet1-hostonly-dhcp-off.png)

### 4. DC01 hardware

DC01 has 4 GB RAM, 2 CPU cores and two network adapters: VMnet8 (External) and VMnet1 (Internal). The two adapters let it route between the lab and the internet.

![DC01 hardware](Phase-1-VMware-Setup/P1-S03-dc01-hardware.png)

### 5. TICKET01 hardware

TICKET01 is an Ubuntu Server VM with 4 GB RAM on VMnet1. It reaches the internet through DC01 and hosts the osTicket helpdesk.

![TICKET01 hardware](Phase-1-VMware-Setup/P1-S04-ticket01-hardware.png)

### 6. Client hardware with vTPM

The Windows 11 clients have 4 GB RAM each and sit on VMnet1. A virtual TPM is added because Windows 11 requires it.

![Client hardware with vTPM](Phase-1-VMware-Setup/P1-S05-client-hardware-vtpm.png)

### 7. Windows Server ISO attached to DC01

The Windows Server 2025 ISO is attached to DC01's virtual DVD drive to install the operating system.

![ISO attached to DC01](Phase-1-VMware-Setup/P1-S01-iso-attached-DC01.png)

### 8. Clean install snapshot

After installing the OS, I took a "Clean install" snapshot of DC01. It is a safe restore point before any configuration changes.

![Snapshot Manager DC01](Phase-1-VMware-Setup/P1-S06-snapshot-manager-dc01.png)

**Result:** Two virtual networks and four VMs are ready for Phase 2.










## Phase 2: DC01 Base Configuration

**Goal:** Name the server, secure the admin account and set up the network adapters before installing any roles.

### 1. Server renamed to DC01

The server was renamed to DC01 and restarted. This is done before installing roles because renaming a domain controller later is difficult.

![Hostname DC01](Phase-2-Server-Configuration/P2-S07-hostname-dc01.png)

### 2. Administrator password required

A password was set on the local Administrator account. The `net user Administrator` output shows "Password required: Yes".

![Administrator password required](Phase-2-Server-Configuration/P2-S08-net-user-admin-password-required.png)

### 3. Adapter names and MAC addresses

The adapters are listed with their MAC addresses so each one can be matched to the correct VMware network.

![Adapter names and MAC addresses](Phase-2-Server-Configuration/P2-S09-adapters-names-mac.png)

### 4. VMnet8 MAC address in VM settings

The VM settings show the MAC address of the VMnet8 (NAT) adapter. It matches one adapter in Windows, which is renamed External.

![VM settings MAC VMnet8](Phase-2-Server-Configuration/P2-S09-vm-settings-mac-vmnet8.png)

### 5. VMnet1 MAC address in VM settings

The VM settings show the MAC address of the VMnet1 (host-only) adapter. It matches the other adapter, which is renamed Internal.

![VM settings MAC VMnet1](Phase-2-Server-Configuration/P2-S09-vm-settings-mac-vmnet1.png)

### 6. External adapter: DNS registration off

"Register this connection's addresses in DNS" is unticked on the External adapter. This keeps the External address out of the domain's DNS records.

![External register in DNS unticked](Phase-2-Server-Configuration/P2-S10-external-register-dns-unticked.png)

### 7. Internal adapter static IP

The Internal adapter uses 192.168.10.10/24 with no gateway and DNS set to 192.168.10.10. This is the lab network the clients will connect to.

![Internal IPv4 static](Phase-2-Server-Configuration/P2-S10-internal-ipv4-static.png)

### 8. Full IP configuration of DC01

`ipconfig /all` shows both adapters with their static addresses. It confirms the External and Internal settings are applied.

![ipconfig all on DC01](Phase-2-Server-Configuration/P2-S10-ipconfig-all-dc01.png)

### 9. Internet connectivity test

`ping 8.8.8.8` succeeds from DC01. This confirms the internet path works before any roles are added.

![Ping 8.8.8.8](Phase-2-Server-Configuration/P2-S11-gate-ping-8888.png)

### 10. DNS resolution test

`nslookup google.com 192.168.50.2` returns an answer. This confirms DNS resolution through the NAT gateway works.

![nslookup google.com](Phase-2-Server-Configuration/P2-S11-gate-nslookup-google.png)

### 11. Pre-roles snapshot

A "Pre-roles" snapshot of DC01 was taken. It is a restore point before installing AD DS, DNS and DHCP.

![Snapshot Manager pre-roles](Phase-2-Server-Configuration/P2-S12-snapshot-manager-pre-roles.png)

**Result:** DC01 is named, secured and has working static IPs on both networks, ready for Phase 3.
