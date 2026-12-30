# Evidence and redaction

This folder contains 27 selected, cropped/redacted screenshots for Projects 1–12. Raw originals are not included.

## Included evidence

### [Project 1 — Entra ID foundation and automatic enrollment](../docs/projects/01-entra-id-foundation-enrollment.md)

- [01-automatic-enrollment-scope.png](01-automatic-enrollment-scope.png) — Automatic enrollment scoped to Some users with one group selected. The selected group is documented in the steps above; its name is not expanded in this cropped view.
- [01-device-corporate-compliant.png](01-device-corporate-compliant.png) — LAB-WIN11-01 enrolled in Intune and shown as Compliant and Corporate. Management name, sign-in name, and serial number are redacted.

### [Project 2 — Compliance and configuration baselines](../docs/projects/02-compliance-configuration-baselines.md)

- [02-compliance-per-setting-compliant.png](02-compliance-per-setting-compliant.png) — WIN-Compliance-Baseline per-setting result: all seven settings shown Compliant.
- [02-configuration-per-setting-succeeded.png](02-configuration-per-setting-succeeded.png) — Configuration baseline per-setting result: all six settings shown Succeeded.

### [Project 3 — Windows Update ring](../docs/projects/03-windows-update-ring.md)

- [03-update-ring-review-assignment.png](03-update-ring-review-assignment.png) — WIN-Update-Ring-Baseline review page showing settings and assignment to LAB-IT-Users.
- [03-update-ring-per-setting-succeeded.png](03-update-ring-per-setting-succeeded.png) — Update-ring profile settings after reboot/sync: 19 of 19 records shown Succeeded.

### [Project 4 — Win32 application deployment with 7-Zip](../docs/projects/04-win32-app-deployment-7zip.md)

- [04-7zip-win32-review-create.png](04-7zip-win32-review-create.png) — 7-Zip Win32 app review page showing package, install/uninstall commands, requirements, detection rule, and Required assignment.
- [04-7zip-managed-apps-installed.png](04-7zip-managed-apps-installed.png) — Managed Apps validation showing 7-Zip 26.06 as Required install with Installation status Installed.

### [Project 5 — Conditional Access and MFA](../docs/projects/05-conditional-access-mfa.md)

- [05-conditional-access-policies-on.png](05-conditional-access-policies-on.png) — CA01, CA02, and CA03 shown in the On state after report-only validation.
- [05-ca01-mfa-success.png](05-ca01-mfa-success.png) — Sign-in Conditional Access result: CA01 MFA Success; CA02 and CA03 Not applied for this sign-in, as expected.

### [Project 6 — Windows Autopilot](../docs/projects/06-windows-autopilot.md)

- [06-autopilot-profile-assigned.png](06-autopilot-profile-assigned.png) — Autopilot device with group tag LAB-Autopilot and Profile status Assigned. Serial number is redacted; no hardware hash is shown.
- [06-autopilot-device-corporate-compliant.png](06-autopilot-device-corporate-compliant.png) — After Autopilot provisioning, LAB-WIN11-AP01 is Intune-managed, Corporate, and Compliant. Primary-user sign-in name is redacted.
- [06-autopilot-7zip-installed.png](06-autopilot-7zip-installed.png) — Post-Autopilot Managed Apps validation showing required 7-Zip Installed.

### [Project 7 — PowerShell platform-script remediation](../docs/projects/07-powershell-remediation.md)

- [07-spooler-before.png](07-spooler-before.png) — Before state: Print Spooler Running with Automatic start type.
- [07-spooler-after.png](07-spooler-after.png) — After state: Print Spooler Stopped with Disabled start type.
- [07-intune-script-succeeded.png](07-intune-script-succeeded.png) — Intune platform-script status: device Succeeded 1 / Error 0 and user Succeeded 1 / Error 0.

### [Project 8 — BitLocker and Microsoft Defender Antivirus](../docs/projects/08-bitlocker-defender.md)

- [08-defender-policy-succeeded.png](08-defender-policy-succeeded.png) — WIN-Defender-Antivirus-Baseline check-in status Succeeded 1 with zero Error, Conflict, Not applicable, and In Progress; assignment to LAB-IT-Users is visible.
- [08-encryption-report-encrypted.png](08-encryption-report-encrypted.png) — Final encryption report for LAB-WIN11-AP01: TPM 2.0, Encryption readiness Ready, and Encryption status Encrypted. Sign-in name is redacted.
- [08-device-compliant-corporate.png](08-device-compliant-corporate.png) — LAB-WIN11-AP01 shown Compliant and Corporate, with device configuration Succeeded 4, compliance Compliant 2, and managed app Installed 1. Management name, sign-in name, and serial number are redacted.

### [Project 9 — Windows LAPS](../docs/projects/09-windows-laps.md)

- [09-laps-per-setting-succeeded.png](09-laps-per-setting-succeeded.png) — Windows LAPS policy settings all shown Succeeded, including backup directory, password age/complexity/length, and post-authentication actions.
- [09-laps-escrow-rotation.png](09-laps-escrow-rotation.png) — LAPS escrow/rotation metadata showing last and next password rotation times. The password itself is not displayed.
- [09-labadmin-enabled.png](09-labadmin-enabled.png) — Local LabAdmin account shown Enabled and automatically managed. No password is shown.

### [Project 10 — Privileged Identity Management](../docs/projects/10-privileged-identity-management.md)

- [10-pim-role-settings.png](10-pim-role-settings.png) — Intune Administrator PIM role settings: four-hour maximum activation, Azure MFA required, and justification required.
- [10-pim-active-assignment.png](10-pim-active-assignment.png) — Active PIM assignment showing Intune Administrator, Direct membership, Activated state, and activation end time. Tenant scope name is redacted.

### [Project 11 — Identity Protection risk policies](../docs/projects/11-identity-protection.md)

- [11-ca01-ca05-all-on.png](11-ca01-ca05-all-on.png) — CA01 through CA05 all shown On, including CA04 sign-in-risk and CA05 user-risk policies.
- [11-what-if-ca04-ca05-apply.png](11-what-if-ca04-ca05-apply.png) — Conditional Access What If evaluation showing CA04 and CA05 among the policies that will apply. This validates policy logic; it does not simulate a real risky sign-in or compromised account.

### [Project 12 — Access Reviews](../docs/projects/12-access-reviews.md)

- [12-access-review-created-not-started.png](12-access-review-created-not-started.png) — LAB-IT-Users Monthly Access Review created for the LAB-IT-Users group. Status is Not started, so this image proves creation only; reviewer decision and result validation are still pending.

## Redaction rules

1. Tenant names/domains and sign-in names/UPNs are cropped or covered.
2. Tenant, object, device, request, correlation, session, and product IDs are removed.
3. Serial numbers, IP addresses, and contact details are removed.
4. No Autopilot hardware hash or CSV is included.
5. No BitLocker recovery key or recovery-key ID, LAPS password, site keycode, licence key, authorization data, or password is included.
6. Project 8 uses the final Encrypted report, not the earlier Not ready / Not encrypted state.
7. Project 12 evidence is labelled honestly as created / Not started; it does not claim a completed review.
