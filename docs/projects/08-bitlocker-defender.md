# Project 8 — BitLocker and Microsoft Defender Antivirus

**Status:** Complete  
**Result:** Defender Antivirus was validated active with real-time protection and current signatures. After troubleshooting, the OS drive reached **Encrypted** and the recovery key was escrowed to Microsoft Entra ID. The device remained Compliant/Corporate.

## Objective

Deploy endpoint-security baselines for Microsoft Defender Antivirus and BitLocker through Intune, validate policy delivery, troubleshoot silent-encryption prerequisites, and confirm encryption plus recovery-key escrow without publishing the key.

## Prerequisites

- `LAB-WIN11-AP01` enrolled, Corporate, and Compliant
- `LAB-IT-Users` assignment group
- Hyper-V Secure Boot enabled with the Microsoft Windows template
- Virtual TPM enabled
- TPM 2.0 visible and working in the guest
- Hyper-V checkpoint before encryption changes
- Ability to inspect Event Viewer and local Defender/BitLocker state

## Objects created

| Object | Intune location | Assignment |
|---|---|---|
| `WIN-Defender-Antivirus-Baseline` | Endpoint security > Antivirus | `LAB-IT-Users` |
| `WIN-BitLocker-Baseline` | Endpoint security > Disk encryption | `LAB-IT-Users` |

## Part A — Defender Antivirus baseline

### Design/settings recorded

- Archive protection allowed/enabled
- Behaviour monitoring allowed/enabled
- Cloud protection allowed/enabled
- Email scanning allowed/enabled
- Download scanning allowed/enabled
- Real-time protection allowed/enabled
- Script scanning allowed/enabled
- On-access protection allowed/enabled
- Cloud block level: High
- Network Protection: Enabled
- Potentially unwanted application protection: Block
- Safe sample submission: Enabled

Some individual portal labels/values were summarised in the source notes rather than recorded field-by-field; the list above is the recorded design.

### Step-by-step build

1. Open the Microsoft Intune admin center.
2. Go to **Endpoint security > Antivirus**.
3. Create a Windows antivirus policy.
4. Name it `WIN-Defender-Antivirus-Baseline`.
5. Configure the protections listed above.
6. Assign the policy to `LAB-IT-Users`.
7. Review and create the policy.
8. Sync the device.
9. Wait for check-in and policy reporting.

### Validation

- Local `Get-MpComputerStatus` showed:
  - `AntivirusEnabled`: True
  - `RealTimeProtectionEnabled`: True
  - Signatures current
- Intune policy reporting showed Succeeded 1, Error 0.
- Device configuration and per-setting status showed the Defender policy as Succeeded.

## Part B — BitLocker baseline

### Design/settings

| Setting | Value |
|---|---|
| Require device encryption | Enabled |
| Warning for other disk encryption | Disabled, for silent enablement |
| Standard-user encryption | Enabled |
| Recovery-password rotation for Entra ID-joined devices | Enabled/configured |
| OS-drive encryption method | XTS-AES 256-bit |
| OS-drive encryption type | Full encryption enforced |
| TPM startup | Allowed |
| Startup PIN/key options | Do not allow, for silent enablement |
| Recovery password | 48-digit required |
| Recovery key | 256-bit required |
| Store recovery information before enabling BitLocker | Required |

### Step-by-step build

1. Confirm Secure Boot and virtual TPM are enabled in Hyper-V.
2. Start the VM and confirm Device Manager shows Trusted Platform Module 2.0 working properly.
3. Take a Hyper-V checkpoint before applying encryption policy changes.
4. Open the Microsoft Intune admin center.
5. Go to **Endpoint security > Disk encryption**.
6. Create a Windows BitLocker policy.
7. Name it `WIN-BitLocker-Baseline`.
8. Configure the settings in the table above.
9. Assign the policy to `LAB-IT-Users`.
10. Review and create the policy.
11. Sync the device.
12. Wait for policy delivery, encryption initiation, and recovery-key escrow.
13. Validate policy reporting, local encryption state, TPM/readiness state, device compliance/ownership, and Entra recovery-key escrow presence. Do not copy or publish the recovery key.

## Initial validation and troubleshooting actually taken

### Policy delivered but encryption did not start

Initial results:

- Intune BitLocker policy reporting: Succeeded 1, Error 0
- Device configuration/per-setting status: Succeeded
- Intune encryption report: TPM Unknown, Not ready, Not encrypted
- No recovery key escrowed

This proved policy delivery, but not completed encryption.

### Registry checks

Registry validation confirmed:

- `RequireDeviceEncryption = 1`
- `AllowWarningForOtherDiskEncryption = 0`
- `AllowStandardUserEncryption` had to be corrected to `1`

The standard-user encryption value was initially wrong because the related policy setting had been left at the disabled/default state. It was changed to Enabled.

### Event Viewer diagnosis

BitLocker-API Event `853` reported that silent encryption failed because bootable CD/DVD media was detected.

Actions taken:

1. Checked the Hyper-V DVD drive media setting.
2. Confirmed media was already set to None.
3. Rebooted and rechecked; the error persisted.
4. Checked firmware/boot-order considerations.
5. Removed the virtual DVD device from `LAB-WIN11-AP01`.
6. During that hardware change, the controller/hard drive was briefly removed as well; the newest checkpoint disk was reattached and boot was restored.
7. Restarted/synced the device and allowed silent encryption to retry.

Removing the virtual DVD device resolved the bootable-media detection.

## Final validation

- Secure Boot enabled
- TPM 2.0 present and working
- Encryption readiness: Ready
- Encryption status: **Encrypted**
- Recovery key escrowed to Microsoft Entra ID
- Device remained Compliant and Corporate
- Recovery key value was not published or recorded in this runbook

## Lessons

- A BitLocker policy reporting Succeeded does not by itself prove the drive is encrypted or that a recovery key escrowed.
- Silent encryption depends on TPM, Secure Boot, standard-user encryption settings, startup authentication choices, recovery-information requirements, and removable/bootable-media detection.
- Event Viewer provided the decisive evidence when portal reporting only showed Not ready / Not encrypted.
- In a VM, virtual hardware such as a DVD device can affect a security control that would behave differently on physical hardware.

## Cleanup / rollback notes

- Do not remove the BitLocker policy or decrypt the drive without first confirming recovery-key escrow and understanding the compliance impact.
- To roll back in a lab, suspend or decrypt BitLocker through supported Windows/Intune methods, remove the policy assignment, sync, and verify encryption state. This rollback was not performed.
- Keep the pre-encryption checkpoint until the encrypted state and recovery path are understood; checkpoint handling for an encrypted VM should be planned carefully.

## Evidence

Selected screenshots were cropped/redacted to remove tenant and device identifiers before inclusion.

![WIN-Defender-Antivirus-Baseline check-in status Succeeded 1 with zero Error, Conflict, Not applicable, and In Progress; assignment to LAB-IT-Users is visible.](../../evidence/08-defender-policy-succeeded.png)

*WIN-Defender-Antivirus-Baseline check-in status Succeeded 1 with zero Error, Conflict, Not applicable, and In Progress; assignment to LAB-IT-Users is visible.*

![Final encryption report for LAB-WIN11-AP01: TPM 2.0, Encryption readiness Ready, and Encryption status Encrypted. Sign-in name is redacted.](../../evidence/08-encryption-report-encrypted.png)

*Final encryption report for LAB-WIN11-AP01: TPM 2.0, Encryption readiness Ready, and Encryption status Encrypted. Sign-in name is redacted.*

![LAB-WIN11-AP01 shown Compliant and Corporate, with device configuration Succeeded 4, compliance Compliant 2, and managed app Installed 1. Management name, sign-in name, and serial number are redacted.](../../evidence/08-device-compliant-corporate.png)

*LAB-WIN11-AP01 shown Compliant and Corporate, with device configuration Succeeded 4, compliance Compliant 2, and managed app Installed 1. Management name, sign-in name, and serial number are redacted.*
