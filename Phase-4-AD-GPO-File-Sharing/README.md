# Phase 4: Active Directory Structure, File Sharing, and Group Policy

**Goal:** Configure Active Directory organizational units (OUs), security groups, domain user accounts, department file shares, and Group Policy Objects (GPOs) in the `lab.local` domain.

<br>

### 1. Organizational Units (OUs)

Created organizational units to organize domain users by department.

The following OUs were created:
- HR
- Sales
- IT
- Finance
- Marketing

HR, Sales, and IT were based on the original lab guide. Finance and Marketing were added to expand the Active Directory structure.

These OUs allow user accounts to be organized and department-specific policies to be applied.

<br>

![Organizational units](P4-S25-ous.png)

<br>

### 2. Security Groups

Created security groups to manage department membership and access to shared resources.

The following security groups were created:
- HR-Users
- Sales-Users
- IT-Users
- Finance-Users

Users were assigned to their respective department security groups to simplify permission management.

<br>

P4-S26-security-groups.png.png

<br>

### 3. Domain Password Policy

Configured the password policy through the Default Domain Policy.

The policy manages password requirements for domain user accounts, including password complexity.

This ensures that users follow the configured password requirements when creating or changing their passwords.

<br>

P4-S27-password-policy.png.png

<br>

### 4. Domain Users and Group Membership

Created domain user accounts and organized them into their respective organizational units.

Users were also assigned to their corresponding department security groups to manage access to shared resources.

The screenshots below show the user accounts in different organizational units and their security group membership.

<br>

P4-S28-users-in-ous.png.png

<br>

P4-S28-users-in-ous-b.png.png

<br>

P4-S28-users-in-ous-C.png.png

<br>

P4-S28-user-group-membership.png.png

<br>

### 5. Department File Sharing

Created department shared folders to provide centralized file storage and access.

Configured the following:
- Department shared folders
- NTFS permissions
- Share permissions
- Common wallpaper share

NTFS permissions were configured using department security groups to control folder access.

Share permissions were configured after setting the NTFS permissions.

A common wallpaper share was also configured with read access for Domain Users.

<br>

**Department Shared Folders**

Created shared folders for departments to store and access files over the network.

P4-S29-share-folders.png.png

<br>

**NTFS Permissions**

Configured NTFS permissions based on department security groups to control access to folders and files.

P4-S29-ntfs-permissions.png.png

<br>

**Share Permissions**

Configured share permissions to control access to department folders over the network.

P4-S29-share-permissions.png.png

<br>

**Wallpaper Share Permissions**

Configured read permissions for Domain Users so they can access the shared wallpaper.

P4-S29-wallpaper-share-permissions.png.png

<br>

### 6. Group Policy Objects (GPOs)

Created Group Policy Objects to manage department settings, drive mapping, wallpaper configuration, and user restrictions.

The following GPOs were configured:
- HR-DriveMap
- IT-DriveMap
- Sales-DriveMap
- Dept-Wallpaper
- Sales-BlockControlPanel
- Finance-Policy

The GPOs were linked to the appropriate organizational units based on their purpose.

<br>

P4-S30-gpo-list.png.png

<br>

### 7. Department Drive Mapping

Configured Group Policy Preferences to automatically map department shared folders for domain users.

The following drive mapping GPOs were created:
- HR-DriveMap
- IT-DriveMap
- Sales-DriveMap

Each GPO was linked to its corresponding department OU.

This configuration allows users to access their department shared folders through mapped network drives.

<br>

**HR Drive Mapping**

Configured the HR-DriveMap GPO for users in the HR department.

P4-S30-gpo-drive-mapping-hr.png.png

<br>

P4-S30-gpo-drive-mapping-hr-b.png.png

<br>

**IT Drive Mapping**

Configured the IT-DriveMap GPO for users in the IT department.

P4-S30-gpo-drive-mapping-it.png.png

<br>

P4-S30-gpo-drive-mapping-it-b.png.png

<br>

### 8. Wallpaper Group Policy

Created the Dept-Wallpaper GPO to configure a shared desktop wallpaper for domain users.

The policy uses a UNC path to access the wallpaper stored in the shared folder.

Domain Users were given read access to the wallpaper location.

<br>

P4-S30-gpo-wallpaper.png.png

<br>

### 9. Sales Control Panel Restriction

Created the Sales-BlockControlPanel GPO and linked it to the Sales organizational unit.

Configured the following policy setting:

**Prohibit access to Control Panel and PC settings**

This restriction is configured under User Configuration, so it applies to users located in the OU where the GPO is linked.

<br>

P4-S30-gpo-block-control-panel.png.png

<br>

### 10. Finance Group Policy

Created the Finance-Policy GPO and linked it to the Finance organizational unit.

Configured the policy to prohibit access to Control Panel and PC settings.

Because this is a User Configuration policy, it applies to users located in the Finance OU.

<br>

P4-S30-gpo-finance-policy.png.png

<br>

### 11. VMware Snapshot

Created a VMware snapshot named **"AD structure done"** after completing the Active Directory configuration.

The snapshot was taken after configuring:
- Organizational units
- Security groups
- Domain user accounts
- Department shared folders
- NTFS permissions
- Share permissions
- Group Policy Objects

This snapshot provides a restore point before proceeding with Windows 11 client configuration and testing.

<br>

P4-S31-snapshot-manager-ad-structure.png.png

<br>

### Problems and Fixes

| Problem | Cause | Fix |
|---|---|---|
| Finance OU was created with a misspelled name ("Finace") | Typographical error during OU creation | Renamed the OU to "Finance" using Active Directory Users and Computers before linking the Finance-Policy GPO. |
| Simple passwords were rejected when creating domain user accounts | The domain password policy required password complexity | Used passwords that met the configured domain password requirements. |
| Group Policy did not apply immediately on the client | The policy had not refreshed, and user settings required a new sign-in | Ran `gpupdate /force`, signed out and back in, and checked the applied policies using `gpresult /r`. |
| Control Panel restriction did not apply to the test user | The user account was not located in the organizational unit linked to the restriction GPO | Moved the user account to the correct Sales or Finance OU and tested the policy again. |

<br>

### Result

Successfully configured the Active Directory organizational structure, department security groups, domain user accounts, department file shares, NTFS and share permissions, and Group Policy Objects.

Configured department drive mapping, a shared wallpaper policy, and Control Panel restrictions for Sales and Finance users.

Created a VMware snapshot named **"AD structure done"** after completing the configuration.

The lab environment is now prepared for Phase 5, where Windows 11 clients will join the domain and Group Policy settings will be tested.

<br>

../Phase-3-Core-Services/README.md | ../Phase-5-Windows-11-Clients/README.md

<br>

../README.md
