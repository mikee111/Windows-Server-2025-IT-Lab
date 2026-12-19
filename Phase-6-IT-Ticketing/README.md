[← Back to project overview](../README.md)

# Phase 6: Ticketing

**Goal:** Build an osTicket help desk on TICKET01 (Ubuntu Server) and use it to log, work and close simulated support tickets from the Windows 11 client.

Staff work in the agent panel (`/scp`) and users work in the client portal. Both are at `http://192.168.10.20`.

## What Was Built

| Part | Details |
|---|---|
| TICKET01 network | Fixed address 192.168.10.20/24, gateway 192.168.10.10, name server 192.168.10.10, search domain lab.local |
| Web stack | Apache, MariaDB and PHP with the modules osTicket needs |
| osTicket | Database and user created, web installer completed |
| Hardening | The `setup/` folder was removed and `include/ost-config.php` was made read-only (`chmod 0444`) |
| Configuration | Departments, service level plans, canned responses and help topics |
| Ticket routing | The account lockout help topic goes to the IT department and is auto-assigned to the lab Admin agent |

---

## Part A: TICKET01 Network

### 1. Network configuration file

TICKET01 gets its fixed address from a netplan file: 192.168.10.20/24, gateway 192.168.10.10, name server 192.168.10.10 and search domain lab.local.

![TICKET01 netplan configuration](P6-S38-netplan-config.png)

### 2. Address applied

After `sudo netplan apply`, `ip addr` shows 192.168.10.20 on the network adapter.

![TICKET01 IP address](P6-S38-ip-addr.png)

### 3. Internet and name resolution check

`ping 8.8.8.8` reaches the internet and `nslookup lab.local` answers with both domain controllers (192.168.10.10 and 192.168.10.11). `sudo apt update` reaches the Ubuntu servers through DC01's internet sharing.

![Ping, nslookup and apt update](P6-S38-gate-ping-apt.png)

![apt update, continued](P6-S38-gate-ping-apt-b.png)

### 4. TICKET01 record in DNS

An address record for TICKET01 was added in DNS on the domain controller, so the server can be reached by name.

![TICKET01 record in DNS](P6-S38-dns-a-record.png)

---

## Part B: Web Stack

### 5. Apache and MariaDB running

Apache (the web server) and MariaDB (the database) are installed and running.

![Apache and MariaDB running](P6-S39-services-running.png)

![Services running, continued](P6-S39-services-running-b.png)

### 6. Apache default page

The Apache default page opens in a browser, which confirms the web server answers on 192.168.10.20.

![Apache default page](P6-S39-apache-default-page.png)

---

## Part C: osTicket Installation

### 7. Database created

A database and a dedicated database user were created for osTicket.

![osTicket database created](P6-S40-database-created.png)

### 8. Hardening after setup

After the web installer finished, the `setup/` folder was deleted and `ost-config.php` was set to read-only (`-r--r--r--`). This stops anyone from re-running the installer or changing the configuration.

![Setup folder removed and configuration read-only](P6-S40-hardening.png)

### 9. Staff login page

The agent panel login page is available at `/scp`.

![Staff login page](P6-S40-staffosticket-login.png)

### 10. Admin dashboard

After signing in as the lab Admin agent, the osTicket dashboard opens.

![osTicket admin dashboard](P6-S40-osticket-admin-dashboard.png)

---

## Part D: Help Desk Configuration

### 11. Departments

Departments were created so tickets can be sent to the right team.

![Departments](P6-S41osticket-departments.png)

### 12. Service level plans

Service level plans set how quickly each type of ticket should be answered.

![Service level plans](P6-S41-sla.png)

### 13. Canned responses

Canned responses are saved replies for common problems, so agents answer faster and consistently.

![Canned responses](P6-S41-canned-responses.png)

---

## Snapshot

### 14. Ticketing ready

After the help desk was configured, a "Ticketing ready" snapshot was taken as a restore point.

![Snapshot Manager with the Ticketing ready snapshot](P6-S42-snapshot-manager-ticketing-ready.png)

---

## Part E: Simulated Support Tickets

Three tickets are documented in full. Each one records the problem, the cause, the fix and the result.

### Ticket 1: Account locked (closed)

**Problem:** A user entered a wrong password several times and was locked out. The help topic assigned the ticket to the lab Admin agent automatically.

**Cause:** The failed attempts passed the account lockout limit.

**Fix:** Unlocked the account in Active Directory Users and Computers (`Unlock-ADAccount`) and gave a temporary password that must be changed at the next sign-in.

**Result:** The user confirmed from the portal, and the ticket was closed. The agent and client views show different times because the two profiles use different time zones.

![Ticket 1, agent view](P6-S43-ticket-1-account-locked.png)

![Ticket 1, client view](P6-S43-ticket-1-account-locked-client.png)

### Ticket 2: Access denied on the Sales share

**Cause:** The user was not in the Sales-Users group, so the folder permission did not apply.

**Fix:** Added the user to Sales-Users in Active Directory Users and Computers. The user then signed out and back in.

**Result:** The agent replied from the agent panel, and the ticket was closed.

![Ticket 2, agent view](P6-S43-ticket-2-share-access-denied.png)

![Ticket 2, client view](P6-S43-ticket-2-share-access-denied-client.png)

### Ticket 3: Bad DNS on the client

**Problem:** Websites would not open although the network showed as connected.

**Cause:** The client's name server was set by hand to a wrong address.

**Fix:** Reset the name server to automatic (the address service supplies 192.168.10.10), ran `ipconfig /flushdns` and `ipconfig /renew`, then checked `nslookup lab.local` and `nslookup google.com`.

![Ticket 3, agent view](P6-S43-ticket-3-bad-dns.png)

![Ticket 3, client view](P6-S43-ticket-3-bad-dns-client.png)

### Ticket queue

The ticket list shows all the tickets and their status.

![Ticket queue](P6-S43-ticket-list.png)

---

## Problems and Fixes

| Problem | Cause | Fix |
|---|---|---|
| Client2 got 169.254.x.x, with no gateway or name server | Address assignment was authorized in Active Directory under 192.168.80.128 (the guide's example address), which matched none of DC01's real addresses, so it did not answer clients | Authorized it with the Internal address (`Add-DhcpServerInDC -IPAddress 192.168.10.10`), removed the old entry, restarted the service, then ran `ipconfig /release` and `/renew` |
| `apt update` showed "Temporary failure resolving security.ubuntu.com" | A short name lookup failure right after boot. Other servers resolved and the update finished | Waited a minute and ran `sudo apt update` again |
| The osTicket installer page still opened in the browser | The browser had cached the page. `ls` and `find` showed no `setup/` folder | Confirmed `setup/` was gone, then reloaded with Ctrl+F5 |
| `ost-config.php` stayed writable after install (`-rw-r--r--`) | The web installer leaves the file writable | Ran `chmod 0444` and confirmed `-r--r--r--` with `ls -l` |
| Client portal login showed "Access denied" | Forgotten portal password, and no outgoing email for a self-service reset | Reset the password from the agent panel (Users, Manage Account) |
| A new ticket arrived Unassigned and had no Post Reply tab | The help topic had no Auto-assign set | Set Auto-assign To: lab Admin in the help topic's new ticket options |
| Copying screenshots failed with "not enough space" | The C: drive was almost full | Freed space, copied again, and checked that every file opened |

**Result:** The osTicket help desk runs on TICKET01, is hardened, and was used to log, work and close simulated tickets covering a lockout, a permission problem and a bad name server setting.

[← Previous: Phase 5](../Phase-5-Windows-11-Clients/README.md) | [Next: Phase 7 →](../Phase-7-FOLDER-NAME/README.md)
