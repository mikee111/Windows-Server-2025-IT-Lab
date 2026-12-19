[← Back to project overview](../README.md)

# Phase 7: Level Up

**Goal:** Extend the lab with automation, remote access and redundancy: a PowerShell script that creates users in bulk, Remote Desktop to a client, and a second domain controller (DC02) so the domain keeps working if DC01 is down.

## What Was Built

| Part | Details |
|---|---|
| Bulk user creation | A PowerShell script reads a CSV file and creates 12 users (4 each in HR, Sales and IT) in one run |
| Remote Desktop | Enabled on Client2, with a domain user added to the Remote Desktop Users group |
| Second domain controller | DC02 at 192.168.10.11, running Active Directory Domain Services, name resolution (DNS) and the Global Catalog |
| Redundancy | DC02 was added to DHCP option 006, so clients receive both name servers |

---

## Part A: Bulk User Creation with PowerShell

The script `C:\Scripts\New-LabUsers.ps1` reads `C:\Scripts\users.csv` and creates one account per row. The CSV columns are FirstName, LastName, SamAccountName, Department and Password. For each row, the script:

- Skips the account with a warning if it already exists, so the script can be run again safely
- Builds the name, the sign-in name (`sam@lab.local`) and the department from the CSV
- Creates the user in the matching department organizational unit, sets the password and enables the account
- Adds the user to the matching `<Department>-Users` group
- Shows a green "Created" line, or a warning with the error message

### 1. Scripts folder

The `C:\Scripts` folder holds the script and the CSV file.

![Scripts folder](P7-S44-scripts-folder.png)

### 2. CSV file

The CSV lists the users to create. The Password column is left out of this screenshot.

![CSV file with the user list](../Phase-6-IT-Ticketing/P6-S44-csv-file.png)

### 3. PowerShell script

`New-LabUsers.ps1` uses `try` and `catch` so one failed row does not stop the rest.

![New-LabUsers.ps1](P7-S44-script.png)

### 4. Users created

The run created 12 users in one pass. Every account shows the same creation time, within one second.

![Users created by the script](P7-S44-users-created.png)

### 5. Users in the HR organizational unit

![HR organizational unit](P7-S44-users-in-ous-Hr.png)

### 6. Users in the Sales organizational unit

![Sales organizational unit](P7-S44-users-in-ous-Sales.png)

### 7. Users in the IT organizational unit

![IT organizational unit](P7-S44-users-in-ous-IT.png)

### 8. Group membership

The IT-Users group contains the four IT users from the CSV, which shows the script also set group membership.

![IT-Users group membership](P7-S44-group-membership.png)

**Note on passwords:** the CSV holds the lab password in plain text, so it is not uploaded to this repository. A real script would ask for the password with `Read-Host -AsSecureString` instead.

---

## Part B: Remote Desktop

Remote Desktop was enabled on Client2, and a domain user was added to the Remote Desktop Users group. From DC01, `mstsc` connected to `Client2-PC.lab.local` with that domain account.

### 9. Remote Desktop enabled on Client2

![Remote Desktop enabled](P7-S45-rdp-enabled.png)

### 10. Remote Desktop Users group

![Remote Desktop Users group](P7-S45-rdp-users.png)

### 11. Client2 address

`ipconfig` shows Client2's address, which is used to reach it.

![Client2 network settings](P7-S45-rdp-ipconfig.png)

### 12. Connecting from DC01

The Remote Desktop Connection window on DC01 points at Client2-PC.

![Remote Desktop connection](P7-S45-rdp-connect.png)

### 13. Remote session open

The session opens on Client2 with the domain user signed in.

![Remote Desktop session](P7-S45-rdp-session-user.png)

---

## Part C: Second Domain Controller (DC02)

DC02 is an additional domain controller for lab.local. Its fixed address is 192.168.10.11, outside the DHCP range, with gateway 192.168.10.10 and name servers set to itself and DC01. Replication between the two controllers shows 0 failures.

### 14. DC02 network settings

![DC02 IP configuration](P7-S46-dc02-ip.png)

### 15. DC02 joined to the domain

![DC02 joined to lab.local](P7-S46-dc02-joined.png)

### 16. Both domain controllers listed

![Both domain controllers](P7-S46-dc-list.png)

### 17. Health check with dcdiag

![dcdiag on DC02](P7-S46-dc02-dcdiag.png)

### 18. Replication check

`repadmin /replsummary` shows replication between DC01 and DC02 with 0 failures.

![Replication summary](P7-S46-dc02-repl.png)

### 19. DC02 records in DNS

![DC02 records in DNS](P7-S46-dc02-dns.png)

### 20. DHCP option 006 with both servers

DC02 was added next to DC01, so clients receive both name servers.

![DHCP option 006 with both domain controllers](P7-S46-dhcp-option006.png)

---

## Snapshot

### 21. Phase 7 complete

After Phase 7 was verified, a snapshot was taken of every virtual machine as a restore point.

![Snapshot Manager after Phase 7](P7-S47-snapshots-domain-complete.png)

---

## Problems and Fixes

| Problem | Cause | Fix |
|---|---|---|
| The bulk-user CSV stored the lab password in plain text | The script reads the password from a CSV column for convenience | Kept `users.csv` out of the repository, showed the CSV without the Password column, and noted that a real script should use `Read-Host -AsSecureString` |
| Opening the CSV and script in Notepad failed with "filename, directory name, or volume label syntax is incorrect" | The placeholder text with angle brackets was typed literally in the `notepad` command | Used the exact path, `notepad C:\Scripts\users.csv`, or printed the file with `Get-Content` |

**Result:** Users are created in bulk with one script, Client2 can be managed remotely, and the domain keeps working with two domain controllers.

[← Previous: Phase 6](../Phase-6-IT-Ticketing/README.md)
