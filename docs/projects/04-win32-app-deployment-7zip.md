# Project 4 — Win32 application deployment with 7-Zip

**Status:** Complete  
**Result:** 7-Zip 26.06 was packaged as a Win32 app, assigned as Required to `LAB-IT-Users`, and reported Installed on the lab device.

## Objective

Package and deploy a Win32 application through Intune with silent install/uninstall commands, requirements, a detection rule, Required assignment, and validated installation reporting.

## Prerequisites

- Projects 1–3 complete
- 7-Zip 26.06 64-bit installer available
- Microsoft Win32 Content Prep Tool (`IntuneWinAppUtil.exe`)
- Source and output folders on the host PC
- `LAB-WIN11-01` enrolled and checking in
- `LAB-IT-Users` group available

## Application design

| Item | Value |
|---|---|
| Application | 7-Zip 26.06 |
| Architecture | 64-bit |
| Publisher | Igor Pavlov |
| Installer | `7z2606-x64.exe` |
| Source folder used | `C:\LAB1\IntuneApps\7zip\Source` |
| Packaged file | `7z2606-x64.intunewin` |
| Install command | `7z2606-x64.exe /S` |
| Uninstall command | `"C:\Program Files\7-Zip\Uninstall.exe" /S` |
| Install behaviour | System |
| Allow available uninstall | Yes |
| Return codes | Default |
| Requirements | 64-bit architecture; minimum Windows 10 1607 |
| Detection rule | File exists: `C:\Program Files\7-Zip\7zFM.exe` |
| Associated with a 32-bit app on 64-bit clients | No |
| Assignment | Required to `LAB-IT-Users` |

## Step-by-step build

### 1. Prepare the source folder

1. Create a source folder for the application.
2. Place only the required installer content in the source folder. In this lab the installer was `7z2606-x64.exe`.
3. Create a separate output folder for the packaged `.intunewin` file.

### 2. Package the application

Run the Microsoft Win32 Content Prep Tool with:

- `-c` pointing to the Source folder
- `-s` pointing to `7z2606-x64.exe`
- `-o` pointing to the Output folder

The tool produced the encrypted `7z2606-x64.intunewin` package.

The exact full command line, including the local output path, was not recorded in the source notes; the tool parameters above were recorded.

### 3. Create the Win32 app in Intune

1. Open the Microsoft Intune admin center.
2. Go to **Apps > Windows**.
3. Select **Add**.
4. Choose app type **Windows app (Win32)**.
5. Upload `7z2606-x64.intunewin`.
6. Enter the application information:
   - Name: 7-Zip 26.06
   - Publisher: Igor Pavlov
   - Architecture/version details as shown by the package and installer
7. On the program step, enter:
   - Install command: `7z2606-x64.exe /S`
   - Uninstall command: `"C:\Program Files\7-Zip\Uninstall.exe" /S`
   - Install behaviour: System
   - Allow available uninstall: Yes
   - Default return codes
8. On requirements, configure:
   - Operating system architecture: 64-bit
   - Minimum operating system: Windows 10 1607
9. On detection rules, choose manually configured detection rules.
10. Add a File rule:
    - Path: `C:\Program Files\7-Zip`
    - File: `7zFM.exe`
    - Detection method: File or folder exists
    - Associated with a 32-bit app on 64-bit clients: **No**
11. Assign the app as **Required** to `LAB-IT-Users`.
12. Review and create the app.

### 4. Sync and wait

1. Sync the VM from **Settings > Accounts > Access work or school > Info > Sync**.
2. Wait for the Microsoft Intune Management Extension to receive the Required assignment.
3. Check Managed Apps reporting. It initially showed:
   - Resolved intent: Required install
   - Status: Waiting for install status
4. Wait for the Intune Management Extension toast: “7-Zip was installed successfully.”
5. Refresh Managed Apps.

## Validation

- Managed Apps showed 7-Zip 26.06, Required install, **Installed**.
- Device overview showed `LAB-WIN11-01` as Compliant/Corporate/Intune-managed.
- Device configuration showed Succeeded 2.
- Device compliance showed Compliant 2.
- Managed apps showed Installed 1.
- The same Required app later installed during Autopilot provisioning in Project 6.

## Troubleshooting and lessons

### Detection-rule architecture toggle

For this 64-bit package, **Associated with a 32-bit app on 64-bit clients** must be **No**. Setting it to Yes would redirect the file check toward `Program Files (x86)` and could falsely report installation failure even when 7-Zip installed correctly in `C:\Program Files\7-Zip`.

### Installer switches differ by installer type

Recorded examples from the lab notes:

- NSIS: `/S`
- MSI: `/qn`
- Inno Setup: `/VERYSILENT`

Always confirm the silent switch for the specific installer before packaging.

### Intune Management Extension logs

If a Win32 deployment stalls, check the Microsoft Intune Management Extension service and logs under:

```text
C:\ProgramData\Microsoft\IntuneManagementExtension\Logs\IntuneManagementExtension.log
```

## Cleanup / rollback notes

- The uninstall command was configured and available uninstall was allowed.
- An Intune-driven uninstall test was deferred; 7-Zip was left installed because it was also used to validate Autopilot.
- To roll back, change the assignment to Uninstall for the lab group or remove the Required assignment and use the configured uninstall path, then sync and verify Managed Apps and the local file system.

## Evidence

Selected screenshots were cropped/redacted to remove tenant and device identifiers before inclusion.

![7-Zip Win32 app review page showing package, install/uninstall commands, requirements, detection rule, and Required assignment.](../../evidence/04-7zip-win32-review-create.png)

*7-Zip Win32 app review page showing package, install/uninstall commands, requirements, detection rule, and Required assignment.*

![Managed Apps validation showing 7-Zip 26.06 as Required install with Installation status Installed.](../../evidence/04-7zip-managed-apps-installed.png)

*Managed Apps validation showing 7-Zip 26.06 as Required install with Installation status Installed.*
