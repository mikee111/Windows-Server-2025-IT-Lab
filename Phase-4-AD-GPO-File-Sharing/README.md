[← Back to project overview](../README.md)
<br>

# Phase 4: Active Directory Structure, File Sharing, and Group Policy
<br>

**Goal:** Configure organizational units, security groups, domain users, department file shares, and Group Policy Objects (GPOs) in the `lab.local` domain.
<br>

### 1. Organizational Units (OUs)
<br>
Created organizational units to organize domain users by department. The OUs include HR, Sales, IT, Finance, and Marketing.

HR, Sales, and IT were based on the original lab guide, while Finance and Marketing were added to expand the Active Directory structure.
<br>

![Organizational Units](P4-S25-ous.png)
<br>

### 2. Security Groups
<br>
Created security groups for HR, Sales, IT, and Finance to manage department membership and resource access.

The groups include HR-Users, Sales-Users, IT-Users, and Finance-Users. These groups simplify permission management for department resources.
<br>

![Security Groups](P4-S26-security-groups.png)
<br>

### 3. Domain Password Policy
<br>
Configured the domain password policy through the Default Domain Policy.

The policy manages password requirements, including password complexity, for domain user accounts.
<br>

![Password Policy](P4-S27-password-policy.png)
<br>

### 4. Domain Users in Organizational Units
<br>
Created domain user accounts and placed them in their respective department organizational units.

This allows administrators to organize accounts and apply department-specific policies.
<br>

![Users in Organizational Units](P4-S28-users-in-ous.png)
<br>

### 5. Additional Domain User Accounts
<br>
Continued creating and organizing domain user accounts across the department OUs.

This helps maintain a structured Active Directory environment for centralized user management.
<br>

![Additional Domain Users](P4-S28-users-in-ous-b.png)
<br>

### 6. Department User Organization
<br>
Verified the organization of domain user accounts in their corresponding organizational units.

Proper OU placement helps ensure that department-specific Group Policy settings apply to the intended users.
<br>

![Department User Organization](P4-S28-users-in-ous-C.png)
<br>

### 7. User Group Membership
<br>
Added domain users to their corresponding department security groups.

Security group membership is used to manage access to department shared folders and other resources.
<br>

![User Group Membership](P4-S28-user-group-membership.png)
<br>

### 8. Department Shared Folders
<br>
Created shared folders for departments to provide centralized file storage and network access.

Each department has its own shared folder. A common wallpaper folder was also created for Group Policy configuration.
<br>

![Department Shared Folders](P4-S29-share-folders.png)
<br>

### 9. NTFS Permissions
<br>
Configured NTFS permissions for the department shared folders.

Permissions were assigned using department security groups to control access to files and folders.
<br>

![NTFS Permissions](P4-S29-ntfs-permissions.png)
<br>

### 10. Share Permissions
<br>
Configured share permissions to manage access to department folders over the network.

NTFS permissions were configured first, followed by share permissions to establish appropriate access control.
<br>

![Share Permissions](P4-S29-share-permissions.png)
<br>

### 11. Wallpaper Share Permissions
<br>
Configured permissions for the common wallpaper share.

Domain Users were given read access to the shared wallpaper location so the wallpaper file could be accessed through the network.
<br>

![Wallpaper Share Permissions](P4-S29-wallpaper-share-permissions.png)
<br>

### 12. Group Policy Objects (GPOs)
<br>
Created Group Policy Objects to manage department settings, network drive mapping, desktop wallpaper, and user restrictions.

The configured GPOs include:

- HR-DriveMap
- IT-DriveMap
- Sales-DriveMap
- Dept-Wallpaper
- Sales-BlockControlPanel
- Finance-Policy

These policies were linked to the appropriate organizational units.
<br>

![Group Policy Objects](P4-S30-gpo-list.png)
<br>

### 13. HR Drive Mapping GPO
<br>
Created the HR-DriveMap Group Policy Object using Group Policy Preferences.

The policy was configured to map the HR department's shared folder as a network drive and was linked to the HR organizational unit.
<br>

![HR Drive Mapping GPO](P4-S30-gpo-drive-mapping-hr.png)
<br>

### 14. HR Drive Mapping Configuration
<br>
Configured the HR drive mapping settings using the network path of the department shared folder.

This allows HR users to access their department files through a mapped network drive.
<br>

![HR Drive Mapping Configuration](P4-S30-gpo-drive-mapping-hr-b.png)
<br>

### 15. IT Drive Mapping GPO
<br>
Created the IT-DriveMap Group Policy Object using Group Policy Preferences.

The policy was configured to map the IT department's shared folder and was linked to the IT organizational unit.
<br>

![IT Drive Mapping GPO](P4-S30-gpo-drive-mapping-it.png)
<br>

### 16. IT Drive Mapping Configuration
<br>
Configured the IT drive mapping settings using the network path of the IT shared folder.

This provides IT users with access to their department resources through a mapped network drive.
<br>

![IT Drive Mapping Configuration](P4-S30-gpo-drive-mapping-it-b.png)
<br>

### 17. Wallpaper Group Policy
<br>
Created the Dept-Wallpaper GPO to configure a shared desktop wallpaper for domain users.

The policy uses a UNC path to access the wallpaper file stored in the shared folder.

Domain Users were given read access to the wallpaper location.
<br>

![Wallpaper Group Policy](P4-S30-gpo-wallpaper.png)
<br>

### 18. Sales Control Panel Restriction
<br>
Created the Sales-BlockControlPanel GPO and linked it to the Sales organizational unit.

Enabled the following policy setting:

**Prohibit access to Control Panel and PC settings**

This restriction is configured under User Configuration, meaning it applies according to the user's OU rather than the computer's OU.
<br>

![Sales Control Panel Restriction](P4-S30-gpo-block-control-panel.png)
<br>

### 19. Finance Group Policy
<br>
Created the Finance-Policy GPO and linked it to the Finance organizational unit.

Configured the policy to prohibit access to Control Panel and PC settings.

Because this is a User Configuration setting, the restriction applies to users located in the Finance OU.
<br>

![Finance Group Policy](P4-S30-gpo-finance-policy.png)
<br>

### 20. VMware Snapshot: AD Structure Done
<br>
Created a VMware snapshot named **"AD structure done"** after completing the Active Directory configuration.

The snapshot was taken after configuring organizational units, security groups, domain users, department file shares, NTFS and share permissions, and Group Policy Objects.

This provides a restore point before proceeding with Windows 11 domain client configuration and testing.
<br>

![VMware Snapshot AD Structure Done](P4-S31-snapshot-manager-ad-structure.png)
<br>

### Problems and Fixes
<br>

| Problem | Cause | Fix |
|---|---|---|
| Finance OU was created with a misspelled name ("Finace") | Typographical error during OU creation | Renamed the OU to "Finance" using Active Directory Users and Computers before linking the Finance-Policy GPO. |
| Simple passwords were rejected when creating domain user accounts | The domain password policy required password complexity | Used passwords that met the configured domain password requirements. |
| Group Policy did not apply immediately on the client | The policy had not refreshed, and user settings required a new sign-in | Ran `gpupdate /force`, signed out and back in, and verified the applied policies using `gpresult /r`. |
| Control Panel restriction did not apply to the test user | The user account was not located in the organizational unit linked to the restriction GPO | Moved the user account to the correct Sales or Finance OU and tested the policy again. |

<br>

### Result
<br>
Successfully configured the Active Directory organizational structure, security groups, domain user accounts, department file shares, NTFS and share permissions, and Group Policy Objects.

Configured department drive mapping, a shared wallpaper policy, and Control Panel restrictions for Sales and Finance users.

A VMware snapshot named **"AD structure done"** was created after completing the configuration.

**Phase 4 is complete.** The lab environment is ready for Phase 5, where Windows 11 clients will join the `lab.local` domain and Group Policy settings will be tested.
<br>

[← Previous: Phase 3](../Phase-3-Core-Services/README.md) | [Next: Phase 5 →](../Phase-5-Windows-11-Clients/README.md)

<br>

[← Back to project overview](../README.md)
