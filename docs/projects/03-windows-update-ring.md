# Project 3 — Windows Update ring

**Status:** Complete  
**Result:** `WIN-Update-Ring-Baseline` ultimately reported 19/19 settings Succeeded.

## Objective

Control Windows Update timing, deferrals, active hours, deadlines, and restart behaviour through Intune instead of leaving the device on unmanaged defaults.

## Prerequisites

- Projects 1–2 complete
- `LAB-WIN11-01` Intune-managed and compliant
- `LAB-IT-Users` group available for assignment

## Object created

| Object | Assignment |
|---|---|
| `WIN-Update-Ring-Baseline` | `LAB-IT-Users` |

## Design/settings

| Setting | Value |
|---|---|
| Microsoft product updates | Allow |
| Windows drivers | Allow |
| Quality update deferral period | 7 days |
| Feature update deferral period | 30 days |
| Upgrade Windows 10 devices to latest Windows 11 release | No |
| Feature update uninstall period | 10 days |
| Pre-release builds | Not configured / General Availability channel |
| Automatic update behaviour | Auto install at maintenance time |
| Active hours start | 8 AM |
| Active hours end | 5 PM |
| Option to pause Windows updates | Disable |
| Option to check for Windows updates | Enable |
| Notification level | Default |
| Deadline settings | Allow |
| Feature update deadline | 7 days |
| Quality update deadline | 7 days |
| Grace period | 2 days |
| Auto reboot before deadline | No |

## Step-by-step build

1. Open the Microsoft Intune admin center.
2. Go to **Devices > Windows updates**.
3. Open **Update rings for Windows 10 and later**.
4. Select **Create profile**.
5. Name the profile `WIN-Update-Ring-Baseline`.
6. Configure every setting in the table above.
7. Assign the profile to `LAB-IT-Users`.
8. Review and create the profile.
9. Sync the VM from **Settings > Accounts > Access work or school > Info > Sync**.
10. Wait for device check-in and per-setting reporting.

## Validation

1. Open the device configuration list for `LAB-WIN11-01`.
2. Confirm `WIN-Config-Baseline` and `WIN-Update-Ring-Baseline` both show Succeeded.
3. Open the update-ring per-setting report.
4. Confirm all 19 settings show Succeeded after troubleshooting.

## Troubleshooting actually taken

The first per-setting report showed 15/19 Succeeded. These four deadline-related settings showed Error `-2016281111`:

- Feature update deadline
- Quality update deadline
- Grace period
- Auto reboot before deadline

Actions taken:

1. Recorded the exact four failing settings and error code.
2. Rebooted the VM.
3. Performed another Intune sync.
4. Refreshed the per-setting report.
5. Confirmed 19/19 settings Succeeded.

No policy value change was needed.

## Cleanup / rollback notes

- Remove the group assignment or delete the update ring to return update behaviour to other applicable policies or Windows defaults.
- Sync and reboot the device after rollback if deadline/restart settings need to clear.
- No rollback was performed; the ring remained part of the lab baseline.

## Evidence

Selected screenshots were cropped/redacted to remove tenant and device identifiers before inclusion.

![WIN-Update-Ring-Baseline review page showing settings and assignment to LAB-IT-Users.](../../evidence/03-update-ring-review-assignment.png)

*WIN-Update-Ring-Baseline review page showing settings and assignment to LAB-IT-Users.*

![Update-ring profile settings after reboot/sync: 19 of 19 records shown Succeeded.](../../evidence/03-update-ring-per-setting-succeeded.png)

*Update-ring profile settings after reboot/sync: 19 of 19 records shown Succeeded.*
