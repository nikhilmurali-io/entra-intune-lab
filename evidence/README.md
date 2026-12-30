# Evidence and redaction

No raw screenshots are included in this approval draft.

Selected evidence may be added later, after Nikhil approves the repository and each image has been individually reviewed. The portfolio already contains a curated, redacted evidence set for LAB-001.

## Evidence rules

Before adding any screenshot:

1. Confirm the image is not blank and actually proves the stated result.
2. Crop or redact tenant names/domains and all sign-in names.
3. Remove tenant, object, device, request, correlation, and session IDs.
4. Remove serial numbers, product IDs, IP addresses, and contact details.
5. Never add an Autopilot hardware hash or CSV.
6. Never add a BitLocker recovery key, recovery-key ID, local administrator password, site keycode, licence key, or password.
7. Check the full image edges, browser tabs, notifications, and file paths for identifiers.
8. Use a descriptive file name and add a caption explaining what the image proves and what it does not prove.

## Suggested evidence set

- Automatic-enrollment scope limited to `LAB-IT-Users`
- Enrolled device showing Corporate, Compliant, and Intune-managed
- Compliance report and per-setting compliance result
- Configuration profile per-setting result
- Update-ring per-setting result
- Managed Apps showing 7-Zip Installed
- Conditional Access policies On after report-only validation
- Autopilot device Corporate/Compliant after OOBE
- PowerShell script Succeeded result
- BitLocker policy/encryption status without any recovery key
- LAPS policy and escrow/rotation status without the password
- PIM eligible and activated assignment states
- Identity Protection policies On
- Access Reviews result after Project 12 is completed
