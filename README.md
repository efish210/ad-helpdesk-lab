# ad-helpdesk-lab
I built a small Active Directory environment and worked realistic help desk tickets end to end in Jira Service Management: onboarding, an account lockout, an access request, a Group Policy issue, and offboarding.

---

## Lab Environment
| Element | Details |
| --- | --- |
| Hypervisor | VirtualBox |
| Domain controller | `DC01`, Windows Server, domain `ethanlabs.local` |
| Client | `WS01`, Windows 10, domain-joined, RSAT AD tools |
| Ticketing | Jira Service Management, IT service management template, customer portal |
| Tier 1 account | `ethan.hd` a non-admin account with delegated rights only |

---

## Skills Demonstrated
- AD user lifecycle, create, unlock, reset, change group membership, move accounts, and disable
- Least Privilege, a Tier 1 account that can reset passwords, unlock accounts, and manage group membership only inside the lab OU
- Group Policy troubleshooting with `gpresult` and `net use`
- NTFS and share permissions managed through security groups
- Ticket handling, verifying identity and approvals, writing internal notes and customer replies, resolving with documented root causes

## Setup

```
ethanlabs.local
└── HelpdeskLab
    ├── Users
    │   ├── Sales
    │   └── Marketing
    ├── Groups
    └── Disabled Users
```

- Sales share `\\DC01\Sales`: only `Sales-Staff` (Modify) and Domain Admins (Full)
- Account lockout policy: 5 failed attempts, 15-minute lockout
- Tier 1 delegation: Helpdesk-Tier1 can reset passwords, read and write `lockoutTime` unlocks on HelpdeskLab\Users, and change membership of groups in HelpdeskLab\Groups.

---

## Tickets
 
| Ticket | Root cause | Worked as |
| --- | --- | --- |
| 1. New hire onboarding (Jordan Lee) | Planned request | Admin (Tier 2) |
| 2. Locked out and forgot password | Forgotten password, 5 bad attempts | Tier 1 |
| 3. Access denied to the Sales folder | Not in `Sales-Staff`; token only refreshes at sign-in | Tier 1 |
| 4. S: drive missing | Account created in the default `CN=Users` container, not an OU | Admin (Tier 2) |
| 5. Employee offboarding (Morgan Chen) | Planned departure | Admin |
 
---

### Ticket 1: New hire onboarding
Request: Sales Manager asked for an account and Sales drive access for the new hire Jordan Lee 

Fix: I created jlee in the Sales OU with a temp password and change password at next logon, then added the account to Sales-Staff. 

<img width="856" height="763" alt="1-gpresult-gpo-applied" src="https://github.com/user-attachments/assets/e76c380e-51e7-4f9c-ab1c-53ff21b04690" />
<img width="1038" height="216" alt="1-net-use-s-drive" src="https://github.com/user-attachments/assets/2123c237-6bde-4dc9-bbcd-1638d3216e0d" />


---

### Ticket 2: Locked out and forgot password
Request: Jordan unable to sign in, account was locked after forgotten password 

Diagnosis: `Get-ADUser` showed `LockedOut: True` and `badPwdCount: 5`, matched lockout policy 

Fix (Tier 1 `ethan.hd`): "Verifed user identity", then unlocked the account, set a new password, and required change at next sign in. Jordan signed in and set his own password. 

<img width="860" height="356" alt="2-locked-out-unlock-reset-tier1" src="https://github.com/user-attachments/assets/fb638525-9652-44f4-b420-1cc94c4cc65a" />

---

### Ticket 3: Access denied to the Sales shared folder 
Request: Morgan Chen (Marketing) needed access to the Sales folder and was getting Access Denied 

Diagnosis: The share only grants access to the `Sales-Staff`, and Morgan was only in `Marketing-Staff`. 

Fix: After the Sales Manager approved the request, I added Morgan to Sales-Staff. She gained access through the group, after signing out and signing in she had access to the folder. 

<img width="1127" height="603" alt="3-access-denied" src="https://github.com/user-attachments/assets/42ddc4f7-933b-4c7f-98e4-562778d005de" />
<img width="859" height="299" alt="3-tier1-adds-group" src="https://github.com/user-attachments/assets/7e908ead-424a-4531-88c2-5b0a3209eed2" />
<img width="1147" height="303" alt="3-groups-before-signout" src="https://github.com/user-attachments/assets/16884a06-b1f0-46e9-825a-fe7948b08480" />
<img width="1137" height="336" alt="3-groups-after-signout" src="https://github.com/user-attachments/assets/bd96469e-749a-4aa2-8bbb-acd9ae236aac" />

---

### Ticket 4: S: drive missing 
Request: Sam Rivera (Sales) had no S: drive, unlike the rest of the sales team. 

Diagnosis: `gpresult` showed the account in `CN=Users,DC=ethanlabs,DC=local` with no GPOs applied. The default container can't have GPOs linked to it, so the Sales drive GPO never applied. 

Fix (escalated to Tier 2): I moved the account to the Sales OU with `Move-ADObject`. The GPO applied and S: drive mapped after `gpupdate` and signing in again. 

Prevention: By creating accounts with explicit OU paths they wont end up in the default containers 

<img width="857" height="767" alt="4-before-default-users-container" src="https://github.com/user-attachments/assets/dbfd85e8-f2c6-41e2-8fdd-8a1076e7e18b" />
<img width="857" height="906" alt="4-after-sales-ou-s-drive" src="https://github.com/user-attachments/assets/7a8eb810-09d1-42f2-9a16-c0ea47e3b1e3" />

---

### Ticket 5: Employee offboarding
Request: Marketing manager said Morgan Chen's last day is today and to remove all access. 

Fix: I recorded Morgan's group memberships first, disabled the account, reset password to a random value, removed every group from the account except for the primary Domain Users, added the date and ticket number to the account description and moved it to `Disabled Users`. 


<img width="859" height="124" alt="5-groups-before-removal" src="https://github.com/user-attachments/assets/a2e3a09a-9917-404f-a600-69d773b8464f" />
<img width="846" height="621" alt="5-disabled-sign-in" src="https://github.com/user-attachments/assets/0f8bfd06-b613-4bc7-95e5-88c2a97edb51" />
<img width="860" height="328" alt="5-account-disabled-state" src="https://github.com/user-attachments/assets/c9eb6a55-8c2e-49fb-b22b-e365df0c00b2" />



---

## Ticket Queue

<img width="2232" height="413" alt="JiraServiceManagementQueue" src="https://github.com/user-attachments/assets/10efcbff-ea86-43a7-917d-dead22537e99" />

