[← Back to project overview](../README.md)

# Phase 2: DC01 Base Configuration

**Goal:** Name the server, secure the admin account and set up the network adapters before installing any roles.

### 1. Server renamed to DC01

The server was renamed to DC01 and restarted. This is done before installing roles because renaming a domain controller later is difficult.

![Hostname DC01](P2-S07-hostname-dc01.png)

### 2. Administrator password required

A password was set on the local Administrator account. The `net user Administrator` output shows "Password required: Yes".

![Administrator password required](P2-S08-net-user-admin-password-required.png)

### 3. Adapter names and MAC addresses

The adapters are listed with their MAC addresses so each one can be matched to the correct VMware network.

![Adapter names and MAC addresses](P2-S09-adapters-names-mac.png)

### 4. VMnet8 MAC address in VM settings

The VM settings show the MAC address of the VMnet8 (NAT) adapter. It matches one adapter in Windows, which is renamed External.

![VM settings MAC VMnet8](P2-S09-vm-settings-mac-vmnet8.png)

### 5. VMnet1 MAC address in VM settings

The VM settings show the MAC address of the VMnet1 (host-only) adapter. It matches the other adapter, which is renamed Internal.

![VM settings MAC VMnet1](P2-S09-vm-settings-mac-vmnet1.png)

### 6. External adapter: DNS registration off

"Register this connection's addresses in DNS" is unticked on the External adapter. This keeps the External address out of the domain's DNS records.

![External register in DNS unticked](P2-S10-external-register-dns-unticked.png)

### 7. Internal adapter static IP

The Internal adapter uses 192.168.10.10/24 with no gateway and DNS set to 192.168.10.10. This is the lab network the clients will connect to.

![Internal IPv4 static](P2-S10-internal-ipv4-static.png)

### 8. Full IP configuration of DC01

`ipconfig /all` shows both adapters with their static addresses. It confirms the External and Internal settings are applied.

![ipconfig all on DC01](P2-S10-ipconfig-all-dc01.png)

### 9. Internet connectivity test

`ping 8.8.8.8` succeeds from DC01. This confirms the internet path works before any roles are added.

![Ping 8.8.8.8](P2-S11-gate-ping-8888.png)

### 10. DNS resolution test

`nslookup google.com 192.168.50.2` returns an answer. This confirms DNS resolution through the NAT gateway works.

![nslookup google.com](P2-S11-gate-nslookup-google.png)

### 11. Pre-roles snapshot

A "Pre-roles" snapshot of DC01 was taken. It is a restore point before installing AD DS, DNS and DHCP.

![Snapshot Manager pre-roles](P2-S12-snapshot-manager-pre-roles.png)

---

## Problems and Fixes

| Problem | Cause | Fix |
|---|---|---|
| The guide's External address (192.168.80.128) did not fit my network | The guide assumed VMnet8 was 192.168.80.0/24, but my real network is 192.168.50.0/24 | Set External to 192.168.50.128 with gateway and DNS 192.168.50.2 |
| Hard to tell which adapter was External and which was Internal | Windows gives both adapters similar default names | Matched each adapter to its VMware network by MAC address, then renamed them |
| `nslookup google.com` could fail before adding roles | The External DNS setting or the VMware network was wrong | Corrected the External settings and the VMware network before moving on |

Keep only the rows that really happened to you. The first two are confirmed from your notes. The third is a common issue, so delete it if you did not hit it.

**Result:** DC01 is named, secured and has working static IPs on both networks, ready for Phase 3.

[← Previous: Phase 1](../Phase-1-VMware-Setup/README.md) | [Next: Phase 3 →](../Phase-3-Core-Services/README.md)
