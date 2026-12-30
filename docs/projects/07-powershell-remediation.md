# Project 7 — PowerShell platform-script remediation

**Status:** Complete  
**Result:** An Intune PowerShell platform script stopped and disabled the Print Spooler service. Intune reported Device Succeeded 1 / Error 0 and User Succeeded 1 / Error 0.

## Objective

Use Intune PowerShell automation to detect and fix an unwanted Windows service state on a lab device.

## Business problem used for the lab

Print Spooler is not needed on every endpoint. On devices that do not print, leaving it running increases attack surface. An endpoint administrator should be able to detect the service state and remediate it automatically.

## Prerequisites

- `LAB-WIN11-AP01` enrolled and checking in
- `LAB-IT-Users` assignment group
- PowerShell script prepared and reviewed
- Standard-user device where service changes require SYSTEM context
- Print Spooler initially Running and Automatic for before/after validation

## Licensing finding

The first plan was an Intune Remediations script package with separate detection and remediation scripts. The tenant blocked creation because Remediations require Windows licence verification.

Microsoft-supported licences recorded in the lab notes include Windows Enterprise E3/E5, Microsoft 365 F3/E3/E5, Windows Education A3/A5, Microsoft 365 A3/A5, or Windows Virtual Desktop Access E3/E5.

This lab had Office 365 E5, Intune Plan 1, and Entra ID P2, while the VM used Windows 11 Enterprise Evaluation. Office 365 E5 is not Microsoft 365 E5. The licence attestation was not enabled because the tenant did not own the listed Windows licence.

## Implemented solution

| Item | Value |
|---|---|
| Script file | `Fix-PrintSpooler.ps1` |
| Intune script name | `WIN-Fix-PrintSpooler` |
| Delivery method | Intune platform PowerShell script |
| Assignment | `LAB-IT-Users` |
| Run using logged-on credentials | No — runs as SYSTEM |
| Enforce script signature check | No |
| Run script in 64-bit PowerShell host | Yes |

Separate `Detect-PrintSpooler.ps1` and `Remediate-PrintSpooler.ps1` scripts were also prepared for the Remediations design, but the deployed and validated solution was the combined platform script. This project is therefore described honestly as a platform script, not as an Intune Remediations package.

## Script logic

The combined script:

1. Checks whether the Print Spooler service exists.
2. Checks whether it is already Stopped and Disabled.
3. If it is running or not disabled:
   - Stops the service.
   - Sets startup type to Disabled.
4. If it is already Stopped and Disabled, exits successfully with no change.

The exact script source is not reproduced in this approval draft because the source notes summarised the logic rather than recording the full file. Add the script to the repository only after reviewing it for tenant-specific values.

## Step-by-step build

### 1. Record the before state

On `LAB-WIN11-AP01`, check the Print Spooler service state and startup type.

Recorded before state:

```text
Spooler Running Automatic
```

### 2. Attempt the Remediations design

1. Open the Microsoft Intune admin center.
2. Go to **Devices > Scripts and remediations**.
3. Attempt to create a Remediations script package.
4. Observe that creation is blocked by the Windows licence-verification requirement.
5. Review the licence prerequisites.
6. Do not attest to a Windows licence the tenant does not own.
7. Change the design to a platform PowerShell script.

### 3. Create the platform script

1. In Intune, go to **Devices > Scripts and remediations**.
2. Open **Platform scripts**.
3. Select **Add > Windows 10 and later**.
4. Name the script `WIN-Fix-PrintSpooler`.
5. Upload `Fix-PrintSpooler.ps1`.
6. Configure:
   - Run this script using the logged-on credentials: **No**
   - Enforce script signature check: **No**
   - Run script in 64-bit PowerShell host: **Yes**
7. Assign the script to `LAB-IT-Users`.
8. Review and create it.

### 4. Sync and execute

1. Sync the device from **Settings > Accounts > Access work or school > Info > Sync**.
2. Wait for the Intune Management Extension to receive and run the script.
3. Check the service state locally.
4. Refresh Intune script reporting.

## Validation

After sync and script execution:

```text
Spooler Stopped Disabled
```

Intune reporting initially showed Device status 0 and User status 0 because reporting lagged behind the device result. Later the script overview showed:

- Device status: Succeeded 1, Error 0
- User status: Succeeded 1, Error 0
- Assigned: Yes
- Groups assigned: 1

## Troubleshooting and lessons

- Remediations script packages have a Windows licence-verification prerequisite.
- Platform PowerShell scripts can prove endpoint automation when Remediations licensing is unavailable, but they must be labelled accurately.
- Intune reporting can lag behind the actual device result; validate on the device and in the portal.
- Running as SYSTEM is required for service changes when the signed-in user is a Standard user.
- A combined detect-and-fix platform script is less granular than separate Remediations detection/remediation reporting.

## Cleanup / rollback notes

- Removing the script assignment does not automatically re-enable Print Spooler.
- To roll back the device state, set the service startup type back to Automatic and start it, either manually as an administrator or through a separate approved script/policy.
- No rollback was performed because the hardened state was the intended lab result.

## Evidence

Selected screenshots were cropped/redacted to remove tenant and device identifiers before inclusion.

![Before state: Print Spooler Running with Automatic start type.](../../evidence/07-spooler-before.png)

*Before state: Print Spooler Running with Automatic start type.*

![After state: Print Spooler Stopped with Disabled start type.](../../evidence/07-spooler-after.png)

*After state: Print Spooler Stopped with Disabled start type.*

![Intune platform-script status: device Succeeded 1 / Error 0 and user Succeeded 1 / Error 0.](../../evidence/07-intune-script-succeeded.png)

*Intune platform-script status: device Succeeded 1 / Error 0 and user Succeeded 1 / Error 0.*
