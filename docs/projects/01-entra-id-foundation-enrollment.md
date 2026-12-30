# Project 1 — Entra ID foundation and automatic enrollment

**Status:** Complete  
**Result:** `LAB-WIN11-01` was Microsoft Entra joined, automatically enrolled in Intune, marked Corporate-owned, and reported Compliant.

## Objective

Create the identity, licensing, group-targeting, and automatic-enrollment foundation used by every later LAB-001 project.

## Prerequisites

- Personal Microsoft trial tenant with administrator access
- Office 365 E5 licence
- Microsoft Intune Plan 1 licence
- Microsoft Entra ID P2 licence/trial
- Generation 2 Hyper-V VM named `LAB-WIN11-01`
- Windows 11 Enterprise Evaluation installed
- Secure Boot enabled
- Local administrator account available for initial VM preparation
- Hyper-V checkpoint taken before Entra join

### Licensing lesson recorded during the build

Office 365 E5 did not by itself provide Microsoft Entra ID P1/P2 in this tenant. The tenant initially showed Entra Free, so a separate Entra ID P2 trial was activated and recurring billing was turned off.

## Objects created or configured

| Object | Configuration |
|---|---|
| Security group | `LAB-IT-Users` |
| Group type | Cloud security group |
| Membership type | Assigned |
| Test user | `Test User 01` |
| Test-user licences | Office 365 E5, Microsoft Intune, Microsoft Entra ID P2 |
| Automatic enrollment | MDM user scope: Some; selected group: `LAB-IT-Users` |
| Windows Information Protection scope | None |
| Device | `LAB-WIN11-01` |
| Device ownership | Corporate |

## Step-by-step build

### 1. Prepare the VM

1. Create or open the Generation 2 Hyper-V VM `LAB-WIN11-01`.
2. Confirm Secure Boot is enabled.
3. Sign in with the local administrator account.
4. Confirm the Windows device name is `LAB-WIN11-01`.
5. Run Windows Update until Windows reports that the device is up to date.
6. Create a Hyper-V checkpoint before joining the device to Entra ID.

### 2. Create the scoped security group

1. Open the Microsoft Entra admin center.
2. Go to **Identity > Groups > All groups**.
3. Select **New group**.
4. Choose **Security** as the group type.
5. Name the group `LAB-IT-Users`.
6. Set membership type to **Assigned**.
7. Create the group.

The purpose of the group is to scope enrollment and later policies to lab users only instead of the whole tenant.

### 3. Create and licence the test user

1. In the Microsoft Entra admin center or Microsoft 365 admin center, go to **Users > Active users**.
2. Select **Add a user**.
3. Create `Test User 01`. The sign-in name and password are intentionally not recorded in this runbook.
4. Assign:
   - Office 365 E5
   - Microsoft Intune
   - Microsoft Entra ID P2
5. Finish user creation.
6. Assign an Entra ID P2 licence to the lab administrator account as well; this was recorded as 1 of 25 P2 licences assigned at that stage.

### 4. Add the test user to the lab group

1. Go to **Identity > Groups > All groups**.
2. Open `LAB-IT-Users`.
3. Open **Members**.
4. Select **Add members**.
5. Add `Test User 01`.
6. Refresh the member list and confirm the user appears as a direct member.

One early group-overview screenshot still showed zero members because it was captured before the count refreshed; the member list was used to prove membership.

### 5. Configure automatic Intune enrollment

1. Open the Microsoft Intune admin center.
2. Go to **Devices > Enrollment**.
3. Open **Automatic enrollment** under Windows enrollment options.
4. Set **MDM user scope** to **Some**.
5. Select `LAB-IT-Users` as the included group.
6. Leave the default MDM enrollment URLs unchanged.
7. Set **Windows Information Protection (WIP) user scope** to **None**.
8. Save the configuration.

### 6. Entra join the VM

1. On `LAB-WIN11-01`, open **Settings**.
2. Go to **Accounts > Access work or school**.
3. Choose the option to join the device to Microsoft Entra ID. This is different from merely adding a work or school account.
4. Sign in as `Test User 01` when prompted.
5. Complete the join flow.
6. Sign out of the local account if required and sign in as `Test User 01`.

A first attempt that only added a work/school account did not Entra-join the device. That was recognised and corrected by using the Entra join flow.

### 7. Verify automatic enrollment and ownership

1. Allow time for enrollment and portal replication.
2. In the Intune admin center, go to **Devices > Windows**.
3. Open `LAB-WIN11-01`.
4. Confirm:
   - Managed by: Intune
   - Primary user: `Test User 01`
   - Compliance: Compliant
   - Last check-in is current
5. Change or confirm device ownership as **Corporate**. It initially showed Personal and was corrected.
6. In Microsoft Entra admin center, go to **Identity > Devices > All devices** and confirm there is a single enabled Windows record for `LAB-WIN11-01`.

## Validation checks

- [x] Test user exists and has E5, Intune, and Entra ID P2 licences.
- [x] Test user is a direct member of `LAB-IT-Users`.
- [x] Automatic enrollment MDM scope is Some and limited to `LAB-IT-Users`.
- [x] WIP user scope is None.
- [x] VM was Entra joined as the test user.
- [x] Device automatically enrolled in Intune.
- [x] Intune shows the device as Compliant and Intune-managed.
- [x] Ownership is Corporate.
- [x] Entra ID shows one device record, not duplicates.

## Troubleshooting actually taken

### Intune device-details 404

After enrollment, the device appeared in the Intune device list as Intune-managed and Compliant, but opening its details returned a Managed device 404 in both the original and a new browser session.

Actions taken:

1. Checked Entra ID **All devices** and confirmed only one `LAB-WIN11-01` record existed.
2. Did not delete the device or re-enroll it.
3. Waited several minutes and reopened the Intune device page.
4. The details page loaded correctly, consistent with portal/device-record replication delay.

### Compliance card error

The device overview initially showed a device-compliance error. This was later diagnosed in Project 2 as the absence of an assigned custom compliance policy, not an enrollment failure.

## Cleanup / rollback notes

- The pre-Entra-join Hyper-V checkpoint provides a VM rollback point.
- Do not delete the Entra or Intune device record merely because a portal details page temporarily returns 404; first check for a single device record and allow replication time.
- If rebuilding, remove the device from management using the supported retire/wipe/delete sequence for the scenario rather than deleting cloud records first. The exact rebuild sequence was not needed or recorded in this project.

## Evidence

Selected screenshots were cropped/redacted to remove tenant and device identifiers before inclusion.

![Automatic enrollment scoped to Some users with one group selected. The selected group is documented in the steps above; its name is not expanded in this cropped view.](../../evidence/01-automatic-enrollment-scope.png)

*Automatic enrollment scoped to Some users with one group selected. The selected group is documented in the steps above; its name is not expanded in this cropped view.*

![LAB-WIN11-01 enrolled in Intune and shown as Compliant and Corporate. Management name, sign-in name, and serial number are redacted.](../../evidence/01-device-corporate-compliant.png)

*LAB-WIN11-01 enrolled in Intune and shown as Compliant and Corporate. Management name, sign-in name, and serial number are redacted.*
