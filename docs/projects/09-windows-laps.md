# Project 9 — Windows LAPS

**Status:** Complete  
**Result:** `WIN-LAPS-Baseline` created/managed the local `LabAdmin` account, escrowed its password to Microsoft Entra ID, and recorded rotation times. The password itself was not shown or captured.

## Objective

Automatically manage a unique local administrator account on `LAB-WIN11-AP01`, rotate its password, and escrow it to Microsoft Entra ID for retrieval through Intune.

## Prerequisites

- `LAB-WIN11-AP01` Entra joined and Intune-managed
- `LAB-IT-Users` assignment group
- Microsoft Entra ID licensing that supports LAPS in the lab tenant
- Ability to reboot/sync the VM and inspect local users

## Objects/settings

| Item | Value |
|---|---|
| Entra LAPS | Enabled in Entra device settings |
| Intune policy | `WIN-LAPS-Baseline` |
| Policy location | Endpoint security > Account protection |
| Backup directory | Microsoft Entra ID only |
| Managed administrator account | `LabAdmin` |
| Password complexity | Large letters + small letters + numbers + special characters |
| Password length | 20 |
| Password age | 30 days |
| Post-authentication action | Reset password and log off managed account |
| Post-authentication delay | 24 hours |
| Automatic account management | Enabled |
| Account creation | New custom administrator account named `LabAdmin` |
| Random suffix | No |
| Assignment | `LAB-IT-Users` |

## Step-by-step build

### 1. Enable Entra LAPS

1. Open the Microsoft Entra admin center.
2. Go to **Identity > Devices > Device settings** (or the tenant's LAPS device-settings location).
3. Enable Microsoft Entra Local Administrator Password Solution.
4. Save the setting.

### 2. Create the Intune account-protection policy

1. Open the Microsoft Intune admin center.
2. Go to **Endpoint security > Account protection**.
3. Create a Windows LAPS policy.
4. Name it `WIN-LAPS-Baseline`.
5. Configure:
   - Backup directory: Microsoft Entra ID only
   - Administrator account name: `LabAdmin`
   - Password complexity: large + small + numbers + special characters
   - Password length: 20
   - Password age: 30 days
   - Post-authentication action: reset password and log off managed account
   - Delay: 24 hours
6. Assign the policy to `LAB-IT-Users`.
7. Review and create the policy.
8. Sync the device and wait for check-in.

### 3. Diagnose missing escrow

Initial result:

- Policy check-in succeeded.
- No password escrowed.

Investigation showed the old local `LabAdmin` account no longer existed after the Autopilot reset. The policy was trying to manage an account that was not present.

### 4. Enable automatic account management

1. Edit `WIN-LAPS-Baseline`.
2. Enable automatic account management.
3. Configure it to create/manage a new custom administrator account named `LabAdmin`.
4. Disable random suffix for the account name.
5. Save the policy.
6. Reboot and/or sync the device.
7. Wait for LAPS to create/enable the account and escrow the password.

## Validation

- Policy check-in: Succeeded 1, Error 0
- Per-setting status: all settings Succeeded
- Local user check: `LabAdmin` Enabled True and automatically managed
- Intune Local admin password page showed:
  - Last rotation: 2026-12-28 6:30:59 p.m.
  - Next rotation: 2027-01-27 6:30:59 p.m.
- Actual password was not shown, copied, or captured

## Troubleshooting and lessons

- A LAPS policy can report Succeeded while escrow still fails if the named local account does not exist.
- Autopilot reset removed the previous local administrator account, changing an assumption carried over from the original VM.
- Automatic account management is the cleaner lab design when the managed account must be created and maintained by policy.
- Validate account existence, policy status, escrow presence, and rotation metadata separately.

## Cleanup / rollback notes

- Removing the policy assignment stops future LAPS management but does not necessarily remove the local account or immediately change its password.
- Before rollback, ensure another known local or cloud administrator path exists.
- Disable or remove `LabAdmin` only after confirming the device can still be administered and recovered.
- No rollback was performed.

## Evidence

Selected screenshots were cropped/redacted to remove tenant and device identifiers before inclusion.

![Windows LAPS policy settings all shown Succeeded, including backup directory, password age/complexity/length, and post-authentication actions.](../../evidence/09-laps-per-setting-succeeded.png)

*Windows LAPS policy settings all shown Succeeded, including backup directory, password age/complexity/length, and post-authentication actions.*

![LAPS escrow/rotation metadata showing last and next password rotation times. The password itself is not displayed.](../../evidence/09-laps-escrow-rotation.png)

*LAPS escrow/rotation metadata showing last and next password rotation times. The password itself is not displayed.*

![Local LabAdmin account shown Enabled and automatically managed. No password is shown.](../../evidence/09-labadmin-enabled.png)

*Local LabAdmin account shown Enabled and automatically managed. No password is shown.*
