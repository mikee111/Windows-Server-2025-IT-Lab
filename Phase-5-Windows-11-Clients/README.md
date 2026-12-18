[← Back to project overview](../README.md)

# Phase 5: Windows 11 Clients

**Goal:** Join the Windows 11 clients to the lab.local domain and confirm that they get their settings, drives, wallpaper and restrictions from the domain controller.

Client2 (Client2-PC) was used for all the screenshots. It is joined to lab.local, and its computer object is in the Sales organizational unit. Client1 was also joined to the domain, and a "Client1 joined" snapshot was taken.

## What Was Checked

| Check | Expected result |
|---|---|
| Network address | Client2 receives an address from 192.168.10.100 to 192.168.10.200, with gateway and name server 192.168.10.10 |
| Domain | Client2-PC is joined to lab.local, and its computer object is in the Sales organizational unit |
| Group Policy (signed in as a Sales user) | Policies applied, department drive mapped, wallpaper shown, Control Panel blocked |
| Group Policy (signed in as a non-Sales user) | Control Panel opens normally |
| Internet | Works from the client |

---

## Part A: Network Check

### 1. Address received from DC01

`ipconfig /all` shows that automatic address assignment is enabled. Client2 received an address in the 192.168.10.x range, and its gateway and name server are both 192.168.10.10 (DC01).

![Client2 ipconfig /all](P5-S33-gate-client-ipconfig.png)

### 2. Name resolution and internet path

`nslookup lab.local` resolves the domain, and `ping 8.8.8.8` reaches the internet. This confirms that name resolution and internet sharing through DC01 both work.

![nslookup lab.local and ping 8.8.8.8](P5-S33-gate-nslookup-ping.png)

---

## Part B: Domain Join

### 3. Client2 joined to lab.local

Client2 was joined to the lab.local domain from System, About, Domain or workgroup, then restarted.

![Client2 joined to lab.local](P5-S34-domain-join.png)

### 4. Computer in the Sales organizational unit

The Client2-PC computer object was moved into the Sales organizational unit, so Group Policy linked to that unit applies to it.

![Client2-PC in the Sales organizational unit](P5-S35-computers-in-ous.png)

---

## Part C: Group Policy Results

### 5. Policies applied

Signed in as a Sales domain user, `gpupdate /force` followed by `gpresult /r` lists the Group Policy objects that were applied to the user and the computer.

![gpresult showing applied policies](P5-S36-gpresult.png)

### 6. Department drive mapped

The department's shared folder appears as a mapped network drive, created by the drive mapping policy from Phase 4.

![Mapped network drive](P5-S36-mapped-drives.png)

### 7. Department wallpaper

The desktop wallpaper is loaded from the shared network path set in Group Policy. A sign-out and sign-in may be needed before it shows.

![Department wallpaper](P5-S36-wallpaper.png)

### 8. Control Panel blocked for Sales

When a Sales user tries to open the Control Panel, Windows blocks it. The policy is a user setting linked to the Sales organizational unit.

![Control Panel blocked for a Sales user](P5-S36-control-panel-blocked.png)

### 9. Control Panel allowed outside Sales

A user outside the Sales organizational unit can open the Control Panel normally. This proves the restriction applies to Sales only.

![Control Panel allowed for a non-Sales user](P5-S36-control-panel-allowed.png)

### 10. Internet works from the client

The client can browse the internet through DC01's internet sharing.

![Internet works from the client](P5-S36-internet-works.png)

---

## Snapshot

### 11. Domain complete

After the domain join and policy checks, a "Domain complete" snapshot was taken as a restore point.

![Snapshot Manager with the domain complete snapshot](P5-S37-snapshot-manager-domain-complete.png)

---

## Problems and Fixes

| Problem | Fix |
|---|---|
| Windows 11 setup demanded an internet connection and a Microsoft account | Made sure DC01 was running so internet sharing was available. If setup was still blocked, pressed Shift+F10, ran `OOBE\BYPASSNRO`, and used a local account |
| The client did not get a 192.168.10.x address | Checked that the client was on VMnet1, that VMware's own address assignment was off, and that DC01's address scope was active and authorized |
| The wallpaper did not appear right after signing in | Signed out and back in, then ran `gpupdate /force` |
| Drives and policies did not apply to the user | Confirmed the computer and user objects were in the correct organizational units, then ran `gpupdate /force` and checked `gpresult /r` |
| The Control Panel was blocked for everyone | Moved the policy link to the Sales organizational unit only. It is a user setting, so it follows the user's unit and not the computer's |

Keep only the rows that really happened to you, and delete the rest.

**Result:** Both Windows 11 clients are on the domain, and Client2 shows the network settings, drive, wallpaper and Control Panel restriction that Group Policy is meant to deliver.

[← Previous: Phase 4](../Phase-4-AD-GPO-File-Sharing/README.md) | [Next: Phase 6 →](../Phase-6-FOLDER-NAME/README.md)
