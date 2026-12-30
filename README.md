# LAB-001 — Microsoft Entra ID & Intune Cloud-Only Lab

A hands-on identity and endpoint-management lab built by **Nikhil Murali** in a personal Microsoft trial tenant and Hyper-V environment.

> **Honest scope:** This is documented lab work, not production experience. It demonstrates how I designed, built, validated, and troubleshot each control at lab scale.

## Portfolio links

- [LAB-001 portfolio page](https://nikhilmurali-io.github.io/labs/intune-entra.html)
- [LAB-002 Microsoft 365 portfolio page](https://nikhilmurali-io.github.io/labs/microsoft-365.html)
- [Portfolio home](https://nikhilmurali-io.github.io/)

## What this lab covers

The lab follows one Windows device through a cloud-only lifecycle:

```text
Identity and licensing
  -> scoped security group
  -> Microsoft Entra join
  -> automatic Intune enrollment
  -> compliance and configuration
  -> Windows Update management
  -> Win32 application deployment
  -> Conditional Access and MFA
  -> Windows Autopilot
  -> PowerShell automation
  -> Defender and BitLocker
  -> Windows LAPS
  -> Privileged Identity Management
  -> Identity Protection risk policies
  -> Access Reviews (in progress)
```

## Architecture

| Area | Lab design |
|---|---|
| Tenant | Personal Microsoft trial tenant |
| Licences used | Office 365 E5, Microsoft Intune Plan 1, Microsoft Entra ID P2 trial |
| Identity targeting | Cloud security group `LAB-IT-Users` with assigned membership |
| Test identity | `Test User 01` (display name only; sign-in name intentionally omitted) |
| Emergency access | `LAB-CA-EmergencyAccess` group containing a tested break-glass administrator |
| Initial device | `LAB-WIN11-01`, Generation 2 Hyper-V VM, Windows 11 Enterprise Evaluation |
| Autopilot device | `LAB-WIN11-AP01`, cloned VM registered for Autopilot |
| VM resources | 8 GB RAM, 4 virtual processors, 80 GB virtual disk, Secure Boot enabled |
| Management model | Microsoft Entra joined, Intune-managed, Corporate-owned |
| Assignment principle | Policies and applications target the lab group, not the whole tenant |
| Hybrid phase | Windows Server 2022 domain kept for a later phase; not part of the completed cloud-only projects |

## Project index

| # | Project | Status | Main validation |
|---:|---|---|---|
| 1 | [Entra ID foundation and automatic enrollment](docs/projects/01-entra-id-foundation-enrollment.md) | Complete | Device Entra joined, Intune-managed, Corporate, Compliant |
| 2 | [Compliance and configuration baselines](docs/projects/02-compliance-configuration-baselines.md) | Complete | Compliance 7/7; configuration 6/6 Succeeded |
| 3 | [Windows Update ring](docs/projects/03-windows-update-ring.md) | Complete | 19/19 settings Succeeded after reboot and sync |
| 4 | [Win32 application deployment — 7-Zip](docs/projects/04-win32-app-deployment-7zip.md) | Complete | Required install reported Installed |
| 5 | [Conditional Access and MFA](docs/projects/05-conditional-access-mfa.md) | Complete | Report-only tested, then CA01–CA03 enforced and MFA validated in sign-in logs |
| 6 | [Windows Autopilot](docs/projects/06-windows-autopilot.md) | Complete | OOBE provisioning, Corporate/Compliant, 7-Zip installed |
| 7 | [PowerShell platform-script remediation](docs/projects/07-powershell-remediation.md) | Complete | Print Spooler changed to Stopped/Disabled; Intune Succeeded |
| 8 | [BitLocker and Microsoft Defender Antivirus](docs/projects/08-bitlocker-defender.md) | Complete | Defender active; OS drive Encrypted; recovery key escrowed to Entra ID |
| 9 | [Windows LAPS](docs/projects/09-windows-laps.md) | Complete | Managed local administrator created; password escrowed and rotation recorded |
| 10 | [Privileged Identity Management](docs/projects/10-privileged-identity-management.md) | Complete | Eligible Intune Administrator activated just in time |
| 11 | [Identity Protection risk policies](docs/projects/11-identity-protection.md) | Complete | CA04 and CA05 created report-only, reviewed, then turned On |
| 12 | [Access Reviews](docs/projects/12-access-reviews.md) | In progress | Review created; reviewer decision and auto-apply validation pending |

## How to reproduce this lab

1. Use a tenant and devices you own or are explicitly authorised to administer.
2. Confirm licensing before starting. In this lab, Office 365 E5 alone did **not** provide Microsoft Entra ID P1/P2; a separate Entra ID P2 trial was required for the identity projects.
3. Create the scoped lab group and test user in Project 1 before creating policies.
4. Work through the projects in order. Later projects depend on the group, device, compliance state, emergency-access group, and application created earlier.
5. After each assignment, sync the device from **Settings > Accounts > Access work or school > Info > Sync** where applicable, then allow time for Intune reporting. Portal reports can lag behind the device result.
6. Validate in two places where possible: the admin portal and the device or sign-in experience itself.
7. Before enforcing Conditional Access, create and test emergency access, use report-only mode, and review What If and sign-in logs.
8. Before Autopilot or encryption changes, take a Hyper-V checkpoint and understand which VM copy owns the cloud device identity.
9. Record failures and the evidence used to diagnose them before changing settings. Several projects below were completed only after that step.

## Safety and redaction rules

This repository intentionally excludes:

- Tenant names and domains
- User principal names and administrator sign-in names
- Tenant, user, group, device, request, correlation, and session IDs
- Device serial numbers and product IDs
- Autopilot hardware hashes
- BitLocker recovery keys and recovery-key IDs
- Local administrator passwords
- Site keycodes, licence keys, passwords, IP addresses, and contact details

Screenshots are not copied into this draft. See [evidence/README.md](evidence/README.md) for the evidence and redaction process. Selected screenshots should be added only after individual review and approval.

## Skills demonstrated

Microsoft Entra ID users and groups, licence assignment, automatic MDM enrollment, Entra join, Intune compliance policies, Settings Catalog profiles, Windows Update rings, Win32 packaging and detection rules, Conditional Access, MFA, emergency-access design, Windows Autopilot, PowerShell platform scripts, Microsoft Defender Antivirus, BitLocker silent encryption and recovery-key escrow, Windows LAPS, Privileged Identity Management, Identity Protection, Access Reviews, Hyper-V lab design, and evidence-based troubleshooting.

## Current status and next steps

Projects 1–11 are complete. Project 12, Access Reviews, is created but not complete: the reviewer still needs to approve the test user with justification and confirm the result/auto-apply behaviour.

Planned after Project 12: Entitlement Management, Windows Hello for Business, Intune RBAC and scope tags, assignment filters, Firewall and Attack Surface Reduction, and later a hybrid Active Directory phase.
