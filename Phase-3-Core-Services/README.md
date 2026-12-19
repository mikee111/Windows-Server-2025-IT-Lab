[← Back to project overview](../README.md)

# Phase 3: Roles and Core Services

**Goal:** Install and configure AD DS, DNS, DHCP and Routing (NAT) on DC01, so it works as the domain controller and the router for the lab network.

### 1. Roles installed

AD DS and DNS Server were installed first, then DHCP and Remote Access with Routing. The roles are installed in this order because DHCP can only be authorized once the server is a domain controller.

![Roles installed](P3-S12-roles-installed.png)

### 2. Forest lab.local created

DC01 was promoted to a domain controller with a new forest named `lab.local`. A DSRM password was set and the server was restarted.

![Forest lab.local](P3-S13-forest-lab-local.png)

### 3. Gate check: dcdiag

`dcdiag` was run after the restart to verify the health of the domain controller. The output is shown in three parts.

![dcdiag output, part 1](P3-S14-gate-dcdiag.png)

![dcdiag output, part 2](P3-S14-gate-dcdiag-b.png)

![dcdiag output, part 3](P3-S14-gate-dcdiag-c.png)

### 4. Gate check: core services running

The five core services (NTDS, DNS, Netlogon, DHCPServer and RemoteAccess) show as Running.

![Core services running](P3-S14-gate-services.png)

### 5. Gate check: network profile

The Internal network profile shows `DomainAuthenticated`, which confirms DC01 recognizes the domain on the lab network.

![Network profile DomainAuthenticated](P3-S14-gate-net-profile.png)

### 6. Gate check: nslookup lab.local

`nslookup lab.local` is answered by DC01, which confirms the domain's DNS works.

![nslookup lab.local](P3-S14-gate-nslookup-lab-local.png)

### 7. DNS forwarders

The forwarders are set to 8.8.8.8 and 192.168.50.2 (the NAT gateway). This lets DC01 resolve internet names for the whole lab.

![DNS forwarders](P3-S15-dns-forwarders.png)

### 8. DNS interfaces

The DNS server listens only on 192.168.10.10 (the Internal adapter), so it does not answer on the internet-facing side.

![DNS interfaces](P3-S15-dns-interfaces.png)

### 9. DNS zone records

The `lab.local` zone has no stray record for the External address (192.168.50.128). A stray record like that can cause odd failures on clients.

![DNS zone records](P3-S15-dns-zone-records.png)

### 10. DHCP server authorized

DHCP was authorized in Active Directory. This works only because DC01 is now a domain controller. The server shows a green check.

![DHCP authorized](P3-S17-dhcp-authorized.png)

### 11. DHCP bindings

DHCP is bound to the Internal adapter only, so it does not hand out addresses on the External network.

![DHCP bindings](P3-S18-dhcp-bindings.png)

### 12. DHCP scope

The scope covers 192.168.10.100 to 192.168.10.200 with a /24 mask and is activated.

![DHCP scope](P3-S19-dhcp-scope.png)

### 13. DHCP scope options

The scope options give clients the router (003) and DNS server (006) as 192.168.10.10 and the DNS domain (015) as `lab.local`.

![DHCP scope options](P3-S19-dhcp-scope-options.png)

### 14. RRAS NAT interfaces

In Routing and Remote Access, External is set as Public with NAT enabled and Internal is set as Private. This gives the lab network internet access through DC01.

![RRAS NAT interfaces](P3-S21-rras-nat-interfaces.png)

### 15. Core services done snapshot

A "Core services done" snapshot of DC01 was taken after all services were verified. It is a restore point before building the AD structure.

![Snapshot Manager core services](P3-S24-snapshot-manager-core-services.png)

---

## Problems and Fixes

| Problem | Cause | Fix |
|---|---|---|
| The guide's DNS forwarder (192.168.80.2) did not fit my network | The guide assumed VMnet8 was 192.168.80.0/24, but my real network is 192.168.50.0/24 | Set the forwarders to 192.168.50.2 and 8.8.8.8 |
| Client2 got 169.254.x.x, with no gateway or name server (found later, in Phase 6) | DHCP was authorized in Active Directory under 192.168.80.128, the guide's example address, which matched none of DC01's real addresses, so DHCP did not answer clients | Authorized it with the Internal address (`Add-DhcpServerInDC -IPAddress 192.168.10.10`), removed the old entry, restarted the DHCP service, then ran `ipconfig /release` and `/renew` |
| The Internal network showed "Public" instead of "DomainAuthenticated" | The network location service started before the domain was ready | Ran `Restart-Service NlaSvc`, or rebooted |
| DHCP authorization failed | The wrong account was used | Signed in as `LAB\Administrator`, then closed and reopened the DHCP console |
| A stray External record appeared in the lab.local zone | DC01 registered its External address in DNS | Deleted the record that pointed to 192.168.50.128 |
| The Internal network was missing under NAT | The interface list had not refreshed | Added it with New Interface, then restarted DC01 |

Keep only the rows that really happened to you. The first two are confirmed from your notes. The other four are common issues at these steps, so delete any you did not hit.

**Result:** DC01 is now the domain controller, DNS and DHCP server, and NAT router for lab.local, ready for Phase 4.

[← Previous: Phase 2](../Phase-2-Server-Configuration/README.md) | [Next: Phase 4 →](../Phase-4-AD-GPO-File-Sharing/README.md)
