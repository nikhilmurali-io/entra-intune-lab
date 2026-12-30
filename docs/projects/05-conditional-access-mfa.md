# Project 5 — Conditional Access and MFA

**Status:** Complete  
**Result:** CA01–CA03 were built in report-only mode, validated, then enforced after security defaults were disabled. MFA enforcement for the test user was confirmed in sign-in logs.

## Objective

Replace Microsoft security defaults with controlled Conditional Access policies that require MFA for lab users and administrators, block legacy authentication, and preserve a tested emergency-access path.

## Prerequisites

- Microsoft Entra ID P2 licensing
- `LAB-IT-Users` group and `Test User 01`
- Administrator access to the tenant
- MFA methods available for the administrator, test user, and break-glass account
- A private/incognito browser session for test sign-ins
- Time to validate report-only results before enforcement

## Objects created

| Object | Configuration |
|---|---|
| `LAB-CA-EmergencyAccess` | Security group for emergency-access exclusion |
| `LAB Break Glass` | Cloud-only Global Administrator; member of emergency group; MFA registered and sign-in tested |
| `CA01-Require-MFA-LAB-IT-Users` | Require MFA for `LAB-IT-Users` |
| `CA02-Require-MFA-Admins` | Require MFA for 14 administrator directory roles |
| `CA03-Block-Legacy-Authentication` | Block legacy authentication clients |

## Policy design

### CA01 — Require MFA for lab users

| Setting | Value |
|---|---|
| Include | `LAB-IT-Users` |
| Exclude | `LAB-CA-EmergencyAccess` |
| Target resources | All resources |
| Grant | Require multifactor authentication |
| Initial state | Report-only |
| Final state | On |

### CA02 — Require MFA for administrators

| Setting | Value |
|---|---|
| Include | 14 administrator directory roles |
| Exclude | `LAB-CA-EmergencyAccess` |
| Target resources | All resources |
| Grant | Require multifactor authentication |
| Initial state | Report-only |
| Final state | On |

The exact list of the 14 selected administrator roles was not recorded in the source notes.

### CA03 — Block legacy authentication

| Setting | Value |
|---|---|
| Include | All users |
| Exclude | `LAB-CA-EmergencyAccess` |
| Target resources | All resources |
| Client apps condition | Exchange ActiveSync clients and Other clients |
| Grant | Block access |
| Initial state | Report-only |
| Final state | On |

## Step-by-step build

### 1. Create emergency access first

1. Open the Microsoft Entra admin center.
2. Go to **Identity > Groups > All groups**.
3. Create security group `LAB-CA-EmergencyAccess`.
4. Go to **Identity > Users > All users**.
5. Create cloud-only user `LAB Break Glass`. Its sign-in name and password are intentionally omitted.
6. Assign the **Global Administrator** role.
7. Add the account to `LAB-CA-EmergencyAccess`.
8. Sign in as the break-glass account in a private browser session.
9. Register MFA during the test sign-in.
10. Confirm the account can reach the Entra admin center before any policy is enforced.

### 2. Create CA01 in report-only mode

1. Go to **Protection > Conditional Access > Policies**.
2. Select **New policy**.
3. Name it `CA01-Require-MFA-LAB-IT-Users`.
4. Under Users, include `LAB-IT-Users`.
5. Exclude `LAB-CA-EmergencyAccess`.
6. Under Target resources, select All resources.
7. Under Grant, select **Require multifactor authentication**.
8. Set **Enable policy** to **Report-only**.
9. Create the policy.

### 3. Validate CA01 with What If

1. Open Conditional Access **What If**.
2. Select `Test User 01`.
3. Evaluate sign-in to Office 365 Exchange Online from Windows/Browser.
4. Confirm CA01 applies and requires MFA.

The exact What If field values beyond user, application, platform, and client were not recorded.

### 4. Perform a real report-only sign-in

1. Sign in as `Test User 01` in a private browser session.
2. Complete the single-factor sign-in.
3. Open Entra sign-in logs.
4. Find the test sign-in.
5. Open the **Report only** tab.
6. Confirm:
   - Policy: `CA01-Require-MFA-LAB-IT-Users`
   - Grant control: Mfa
   - Result: `Report-only: User action required`

The report-only test was performed at 12:09 p.m. EST and appeared in logs at 17:09Z.

### 5. Create CA02 and CA03 in report-only mode

1. Create `CA02-Require-MFA-Admins` using the design table above.
2. Create `CA03-Block-Legacy-Authentication` using the design table above.
3. Exclude `LAB-CA-EmergencyAccess` from both.
4. Leave both in Report-only until MFA registration and exclusions are verified.

### 6. Verify MFA registration

Check authentication-method registration for each account:

- Lab administrator: Capable, Microsoft Authenticator
- `Test User 01`: Capable, Windows Hello for Business and Microsoft Authenticator
- Break-glass account: initially Not Capable, then Capable after MFA registration during its test sign-in

Do not disable security defaults or enforce the policies until the required accounts are MFA-capable and emergency access has been tested.

### 7. Disable security defaults and enforce

1. Confirm CA01–CA03 exist in report-only mode.
2. Confirm the emergency group exclusion is present on every policy.
3. Disable Microsoft security defaults.
4. Immediately turn CA01, CA02, and CA03 **On**.
5. When enabling CA02, check the exclusion prompt carefully. The portal defaulted toward excluding the current administrator account; this was changed to proceed so the normal administrator remains covered by MFA and only the emergency group is excluded.
6. Verify CA02 exclusion shows 0 users, 1 group, and 0 roles.

### 8. Validation — enforced MFA

1. Sign in as `Test User 01` in a private browser session.
2. Complete the MFA prompt.
3. Open the sign-in log for the successful sign-in.
4. Confirm:
   - Application: OfficeHome
   - Status: Success
   - Conditional access: Success
   - Authentication requirement: Multifactor authentication
   - Additional detail: MFA requirement satisfied by claim in the token
5. Open the Conditional Access tab and confirm:
   - CA01: Mfa — Success
   - CA02: Not applied, expected because the test user is not an administrator
   - CA03: Not applied, expected because the browser used modern authentication

The enforced test sign-in was at approximately 1:00 p.m. EST; the log timestamp was 18:00:24Z.

## Troubleshooting and lessons

- Security defaults and enforced Conditional Access cannot be the active protection model at the same time. The safe sequence was report-only policies first, emergency access tested, security defaults disabled, then CA01–CA03 turned On immediately.
- Sign-in logs displayed UTC. Local EST test times therefore appeared five hours later in the log timestamps.
- The sign-in list initially showed Conditional access as Not applied for the report-only test. The evaluation result was in the **Report only** tab.
- An Interrupted sign-in entry during the enforced test was part of the remain-signed-in flow, not an MFA failure.
- The CA02 enablement prompt could have excluded the normal administrator. Exclusions must be reviewed before enforcement; only the emergency group should be excluded.

## Cleanup / rollback notes

- If enforcement causes lockout risk, sign in with the tested break-glass account, set the faulty policy to Report-only or Off, review exclusions and MFA registration, then re-test in report-only mode.
- Do not delete the emergency-access group or break-glass account while Conditional Access policies depend on that exclusion.
- If returning to security defaults, first disable the Conditional Access policies that conflict with that model, then re-enable security defaults and validate sign-in. This rollback was not performed.

## Evidence

Selected screenshots were cropped/redacted to remove tenant and device identifiers before inclusion.

![CA01, CA02, and CA03 shown in the On state after report-only validation.](../../evidence/05-conditional-access-policies-on.png)

*CA01, CA02, and CA03 shown in the On state after report-only validation.*

![Sign-in Conditional Access result: CA01 MFA Success; CA02 and CA03 Not applied for this sign-in, as expected.](../../evidence/05-ca01-mfa-success.png)

*Sign-in Conditional Access result: CA01 MFA Success; CA02 and CA03 Not applied for this sign-in, as expected.*
