# Project 10 — Privileged Identity Management

**Status:** Complete  
**Result:** `Test User 01` was made permanently eligible for Intune Administrator, then activated the role just in time for one hour with MFA and justification.

## Objective

Replace standing Intune Administrator access with just-in-time eligible access requiring MFA and justification.

## Prerequisites

- Microsoft Entra ID P2 licensing
- `Test User 01`
- Administrator access to configure PIM
- MFA registered for the test user
- Private/incognito browser session for activation testing

## Design/settings

| Item | Value |
|---|---|
| Role | Intune Administrator |
| Assignment type | Eligible |
| Eligible assignment duration | Permanent |
| Membership | Direct |
| Maximum activation duration | 4 hours |
| Activation authentication | Azure MFA required |
| Justification | Required |
| Approval | Not required for the lab test |
| Test activation duration | 1 hour |

## Step-by-step build

### 1. Create the eligible assignment

1. Open the Microsoft Entra admin center.
2. Go to **Identity Governance > Privileged Identity Management**.
3. Open **Microsoft Entra roles**.
4. Open **Roles** and select **Intune Administrator**, or use **Assignments** to add an assignment for that role.
5. Add `Test User 01` as an eligible member.
6. Set the eligible assignment to permanent.
7. Save the assignment.

The exact click path used in the portal was not recorded beyond the PIM assignment result; the steps above reflect the recorded object and settings.

### 2. Configure activation settings

1. In PIM, open the Intune Administrator role settings.
2. Set maximum activation duration to 4 hours.
3. Require Azure MFA on activation.
4. Require justification on activation.
5. Leave approval not required for this lab test.
6. Save the settings.

### 3. Activate as the test user

1. Open a private/incognito browser session.
2. Sign in as `Test User 01`.
3. Open Microsoft Entra Privileged Identity Management.
4. Go to **My roles**.
5. Find Intune Administrator under eligible assignments.
6. Select **Activate**.
7. Complete Azure MFA.
8. Enter a justification.
9. Set activation duration to 1 hour.
10. Submit the activation.

The exact justification text was not recorded and is not needed for reproduction.

## Validation

- Eligible assignments showed:
  - Role: Intune Administrator
  - Membership: Direct
  - End time: Permanent
- Active assignments showed:
  - Role: Intune Administrator
  - State: Activated
  - End time: 2026-12-28 7:57:30 p.m. Toronto time

## Troubleshooting and lessons

- Eligible access is not the same as active access; the user must activate before receiving the role for the approved duration.
- MFA and justification create an auditable activation event.
- Approval was intentionally not required in the lab to keep the test simple. A production design would normally evaluate approval, notifications, ticket requirements, and shorter eligibility periods based on role sensitivity. That production recommendation is a design note, not a claim that it was implemented here.
- Screenshots containing tenant sign-in names/domain must be cropped or redacted before publishing.

## Cleanup / rollback notes

- Allow the one-hour activation to expire, or deactivate the role early in PIM.
- Remove the eligible assignment if the test user should no longer be able to activate Intune Administrator.
- Review role settings before reusing the pattern for more sensitive roles.
- No permanent active assignment was left as the intended design.

## Evidence

Selected screenshots were cropped/redacted to remove tenant and device identifiers before inclusion.

![Intune Administrator PIM role settings: four-hour maximum activation, Azure MFA required, and justification required.](../../evidence/10-pim-role-settings.png)

*Intune Administrator PIM role settings: four-hour maximum activation, Azure MFA required, and justification required.*

![Active PIM assignment showing Intune Administrator, Direct membership, Activated state, and activation end time. Tenant scope name is redacted.](../../evidence/10-pim-active-assignment.png)

*Active PIM assignment showing Intune Administrator, Direct membership, Activated state, and activation end time. Tenant scope name is redacted.*
