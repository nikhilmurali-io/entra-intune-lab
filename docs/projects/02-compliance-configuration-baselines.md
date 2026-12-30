# Project 2 — Compliance and configuration baselines

**Status:** Complete  
**Result:** `WIN-Compliance-Baseline` reported 1 compliant / 0 noncompliant with 7/7 settings compliant. `WIN-Config-Baseline` reported 6/6 settings Succeeded.

## Objective

Create a Windows compliance baseline and a Settings Catalog configuration baseline, assign both to `LAB-IT-Users`, and validate them from Intune reporting and the device check-in.

## Prerequisites

- Project 1 complete
- `LAB-WIN11-01` Entra joined and Intune-managed
- `Test User 01` in `LAB-IT-Users`
- Secure Boot enabled
- Microsoft Defender Antivirus present on the VM

## Objects created

| Object | Type | Assignment |
|---|---|---|
| `WIN-Compliance-Baseline` | Windows compliance policy | `LAB-IT-Users` |
| `WIN-Config-Baseline` | Windows Settings Catalog configuration profile | `LAB-IT-Users` |

## Part A — Compliance baseline

### Design/settings

| Setting | Value |
|---|---|
| Require Secure Boot | Enabled/required |
| Require code integrity | Enabled/required |
| Minimum OS version | `10.0.22631` |
| Firewall | Required |
| Microsoft Defender Antimalware | Required |
| Defender security intelligence | Must be up to date |
| Real-time protection | Required |
| Action for noncompliance | Mark device noncompliant immediately |
| BitLocker/encryption | Deferred to Project 8 |
| Defender for Endpoint machine risk | Not configured; no Defender for Endpoint licensing in the lab |
| TPM/password compliance settings | Not configured in this baseline |

### Step-by-step build

1. Open the Microsoft Intune admin center.
2. Go to **Devices > Compliance**.
3. Select **Create policy**.
4. Choose platform **Windows 10 and later**.
5. Name the policy `WIN-Compliance-Baseline`.
6. Configure the settings in the table above.
7. On the actions step, set the noncompliance action to mark the device noncompliant immediately.
8. On assignments, include `LAB-IT-Users`.
9. Review the policy and create it.
10. On the VM, open **Settings > Accounts > Access work or school > Info** and select **Sync**.
11. Wait for the device to check in and for compliance reporting to refresh.

### Validation

1. Open `WIN-Compliance-Baseline` in Intune.
2. Open **Monitor / View report**.
3. Confirm:
   - Compliant: 1
   - Noncompliant: 0
   - Others: 0
   - Total: 1
4. Open the device compliance page for `LAB-WIN11-01`.
5. Confirm both the built-in Default Device Compliance Policy and `WIN-Compliance-Baseline` show Compliant.
6. Open the per-setting report and confirm all seven settings are Compliant:
   - Firewall
   - Code integrity
   - Microsoft Defender Antimalware
   - Minimum OS version
   - Real-time protection
   - Secure Boot
   - Security intelligence up to date

### Troubleshooting actually taken

Before the custom policy existed, the Default Device Compliance Policy showed Error `65001` for “Has a compliance policy assigned.” “Is active” and “Enrolled user exists” were compliant.

Diagnosis and fix:

1. Interpreted `65001` in context as no custom compliance policy assigned yet.
2. Created and assigned `WIN-Compliance-Baseline`.
3. Synced the VM.
4. Waited through the initial zero-device reporting period.
5. Confirmed the report changed to 1 compliant / 0 noncompliant.

## Part B — Configuration baseline

### Design/settings

Profile type: **Windows 10 and later > Settings Catalog**

| Setting | Value |
|---|---|
| Device Password Enabled | Enabled |
| Max Inactivity Time Device Lock | 10 minutes |
| Allow Cortana | Block |
| Configure Do Not Track (Microsoft Edge) | Enabled |
| Configure Microsoft Defender SmartScreen (Microsoft Edge) | Enabled |
| Allow Telemetry | Basic |

Assignment review showed 0 devices and 1 user because the profile was assigned to the user group.

### Step-by-step build

1. Open the Microsoft Intune admin center.
2. Go to **Devices > Configuration**.
3. Select **Create > New policy**.
4. Choose platform **Windows 10 and later**.
5. Choose profile type **Settings Catalog**.
6. Name the profile `WIN-Config-Baseline`.
7. Add the six settings and values in the table above.
8. Assign the profile to `LAB-IT-Users`.
9. Review and create the profile.
10. Sync the VM from **Settings > Accounts > Access work or school > Info > Sync**.
11. Wait for check-in and reporting.

### Validation

- VM sync succeeded.
- Device last check-in updated.
- Device overview showed Device configuration Total 1 / Succeeded 1.
- Device compliance showed Total 2 / Compliant 2.
- Profile state showed Succeeded.
- Per-setting report showed all six configuration settings Succeeded.

### Troubleshooting actually taken

The profile-level status stayed at zero for several minutes after a successful VM sync.

Actions taken:

1. Checked the VM sync result instead of changing the profile.
2. Checked device last check-in.
3. Checked device-level configuration status, which confirmed success first.
4. Waited for profile reporting to catch up.

Lesson: treat all-zero profile reporting as possible lag until device check-in and device-level status have been checked.

## Cleanup / rollback notes

- To roll back the configuration baseline, remove the `LAB-IT-Users` assignment or delete the profile, then sync the device and verify the settings revert where Windows supports reversal.
- To roll back compliance, remove the assignment; expect the default-policy `65001` condition to return if no other custom compliance policy is assigned.
- No rollback was performed in the lab because later projects depend on these baselines.

## Evidence

Selected screenshots were cropped/redacted to remove tenant and device identifiers before inclusion.

![WIN-Compliance-Baseline per-setting result: all seven settings shown Compliant.](../../evidence/02-compliance-per-setting-compliant.png)

*WIN-Compliance-Baseline per-setting result: all seven settings shown Compliant.*

![Configuration baseline per-setting result: all six settings shown Succeeded.](../../evidence/02-configuration-per-setting-succeeded.png)

*Configuration baseline per-setting result: all six settings shown Succeeded.*
