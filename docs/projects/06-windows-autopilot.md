# Project 6 — Windows Autopilot

**Status:** Complete  
**Result:** A cloned VM was registered for Autopilot, reset to OOBE, provisioned through user-driven Entra join, and validated Corporate/Compliant with the Required 7-Zip app installed.

## Objective

Demonstrate user-driven, cloud-only Windows Autopilot provisioning: hardware-hash registration, group-tag targeting, dynamic device group, deployment-profile assignment, reset to OOBE, Entra join, automatic Intune enrollment, compliance evaluation, and Required Win32 app installation.

## Prerequisites

- Projects 1–5 complete
- Hyper-V host with enough storage/RAM for a VM clone
- Original `LAB-WIN11-01` VM
- Local administrator access to the clone
- Ability to collect the Autopilot hardware hash
- `LAB-IT-Users` policies and Required 7-Zip assignment already in place
- Understanding that the clone shares the original cloud device identity

## Objects created or configured

| Object | Configuration |
|---|---|
| Clone VM | `LAB-WIN11-AP01` |
| Autopilot group tag | `LAB-Autopilot` |
| Dynamic device group | `LAB-Autopilot-Devices` |
| Dynamic rule | `(device.devicePhysicalIDs -any (_ -eq "[OrderID]:LAB-Autopilot"))` |
| Deployment profile | `LAB Autopilot UserDriven` |
| Deployment mode | User-Driven |
| Join type | Microsoft Entra joined |
| User account type | Standard user |
| Pre-provisioned deployment | Not used |
| Device name template | `LAB-AP-%RAND:5%` |
| Checkpoint | `Before-Autopilot-Reset-2026-12-27` |

## Step-by-step build

### 1. Clone the VM safely

1. Export `LAB-WIN11-01` from Hyper-V.
2. Import it as a copy with a new Hyper-V ID.
3. Rename the clone `LAB-WIN11-AP01`.
4. Keep the original VM off while the clone runs.

Reason: the clone copied the original Entra/Intune device identity. Running both at the same time could cause identity and management conflicts, and only one Intune Windows device record appeared.

### 2. Collect and register the hardware hash

1. Start `LAB-WIN11-AP01`.
2. Sign in as the local administrator.
3. Use `Get-WindowsAutopilotInfo` to collect the hardware hash to `C:\HWID.csv`.
4. Keep the CSV/hash private.
5. Upload/register the device in Intune Windows Autopilot devices.
6. Verify the Virtual Machine appears in the Autopilot device list.

The exact command switches used to generate the CSV were not recorded. The hardware hash itself must never be published.

### 3. Set group tag and device name

1. Open the registered Autopilot device.
2. Set the group tag to `LAB-Autopilot`.
3. Set the device name to `LAB-WIN11-AP01`.
4. Save and wait for the record to update.

### 4. Create the dynamic device group

1. Open the Microsoft Entra admin center.
2. Go to **Identity > Groups > All groups**.
3. Create a security group named `LAB-Autopilot-Devices`.
4. Set membership type to **Dynamic Device**.
5. Add the rule:

```text
(device.devicePhysicalIDs -any (_ -eq "[OrderID]:LAB-Autopilot"))
```

6. Save the group.
7. Wait for dynamic processing and confirm one device is a member.

### 5. Create the Autopilot deployment profile

1. Open the Microsoft Intune admin center.
2. Go to **Devices > Enrollment**.
3. Open **Deployment profiles** under Windows Autopilot.
4. Create a profile named `LAB Autopilot UserDriven`.
5. Configure:
   - Deployment mode: User-Driven
   - Join to Microsoft Entra ID as: Microsoft Entra joined
   - Hide licence terms, privacy settings, and change-account options as configured in the lab
   - User account type: Standard user
   - Pre-provisioned deployment: No
   - Language: OS default
   - Keyboard: Automatic
   - Device name template: `LAB-AP-%RAND:5%`
6. Assign the profile to `LAB-Autopilot-Devices`.
7. Wait until the Autopilot device shows **Profile status: Assigned**.

### 6. Checkpoint and reset to OOBE

1. Create Hyper-V checkpoint `Before-Autopilot-Reset-2026-12-27`.
2. Reset the clone using **Remove everything**.
3. Choose **Local reinstall**.
4. Allow the device to restart into Windows OOBE.

### 7. Complete OOBE sign-in

1. At the work/school sign-in screen, sign in as `Test User 01`.
2. Complete MFA if prompted by Conditional Access.
3. Wait for Entra join, automatic Intune enrollment, policy application, compliance evaluation, and Required app installation.
4. If Hyper-V Enhanced Session blocks the standard-user sign-in, switch to a basic Hyper-V session and sign in there.

Enhanced Session uses Remote Desktop rights; the Autopilot-created standard user did not have those rights. Basic session allowed sign-in.

## Validation

- Autopilot device showed:
  - Group tag: `LAB-Autopilot`
  - Profile status: Assigned
  - Assigned profile: `LAB Autopilot UserDriven`
  - Enrollment state: Enrolled
  - Last contacted: 2026-12-27 6:03 p.m.
- Intune device `LAB-WIN11-AP01` showed:
  - Managed by Intune
  - Corporate
  - Compliant
  - Primary user: `Test User 01`
  - Last check-in: 2026-12-27 6:45 p.m.
- `WIN-Compliance-Baseline` showed all seven settings Compliant after sync/reporting caught up.
- Managed Apps showed 7-Zip 26.06, Required install, Installed.
- Standard-user account type was proved by the UAC administrator-credential prompt and the Enhanced Session Remote Desktop restriction.

## Troubleshooting actually taken

### Shared cloud identity

The clone shared the original Entra/Intune identity. The original VM was kept off while the clone ran, and the clone/checkpoints were retained rather than deleting either copy casually.

### Device name template

The device name remained `LAB-WIN11-AP01` rather than becoming `LAB-AP-%RAND:5%`, likely because a device name had been set directly on the Autopilot record.

### Reporting lag

The Autopilot deployment-status report showed no result during validation. Evidence was taken from the Autopilot device record, last-contacted time, Intune device state, compliance result, and Managed Apps status while reporting lagged.

### Initial compliance errors

Compliance initially showed Code Integrity/Secure Boot SyncML 404 and Defender settings not compliant. Local Defender status showed antivirus and real-time protection enabled with current signatures. After sync, compliance became 7/7 Compliant.

### Default compliance policy

The Default Device Compliance Policy still showed `65001` / Not applicable for “Has a compliance policy assigned,” while the custom baseline and device badge were Compliant. This was recorded as a reporting/policy-state observation rather than treated as device noncompliance.

### Device configuration overview

The device configuration overview showed no device configuration policies. Configuration and update policies were user-group targeted, so policy-level reports are the better evidence for those settings.

## Cleanup / rollback notes

- Keep the original VM off while the Autopilot clone is in use.
- Keep the pre-reset checkpoint until the Autopilot result is no longer needed.
- Do not delete the Autopilot record, Entra device, or Intune device without first deciding which VM copy will own the cloud identity going forward.
- A full Autopilot deregistration/retire sequence was not performed or recorded.

## Evidence

Selected screenshots were cropped/redacted to remove tenant and device identifiers before inclusion.

![Autopilot device with group tag LAB-Autopilot and Profile status Assigned. Serial number is redacted; no hardware hash is shown.](../../evidence/06-autopilot-profile-assigned.png)

*Autopilot device with group tag LAB-Autopilot and Profile status Assigned. Serial number is redacted; no hardware hash is shown.*

![After Autopilot provisioning, LAB-WIN11-AP01 is Intune-managed, Corporate, and Compliant. Primary-user sign-in name is redacted.](../../evidence/06-autopilot-device-corporate-compliant.png)

*After Autopilot provisioning, LAB-WIN11-AP01 is Intune-managed, Corporate, and Compliant. Primary-user sign-in name is redacted.*

![Post-Autopilot Managed Apps validation showing required 7-Zip Installed.](../../evidence/06-autopilot-7zip-installed.png)

*Post-Autopilot Managed Apps validation showing required 7-Zip Installed.*
