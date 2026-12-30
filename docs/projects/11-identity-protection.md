# Project 11 — Identity Protection risk policies

**Status:** Complete  
**Result:** CA04 and CA05 were created in report-only mode, reviewed, and turned On. CA01–CA05 are all enforced. No risky sign-in was simulated.

## Objective

Use Microsoft Entra ID Protection risk signals in Conditional Access to step up authentication for risky sign-ins and force remediation for high-risk users.

## Prerequisites

- Microsoft Entra ID P2 licensing
- Projects 1 and 5 complete
- `LAB-IT-Users` group
- `LAB-CA-EmergencyAccess` exclusion group
- Existing CA01–CA03 policies understood before adding risk policies

## Objects created

| Policy | Condition | Grant | Final state |
|---|---|---|---|
| `CA04-SignInRisk-MediumPlus-RequireMFA` | Sign-in risk Medium or High | Require MFA | On |
| `CA05-UserRisk-High-RequirePasswordChange` | User risk High | Require MFA and require password change | On |

Both policies:

- Include `LAB-IT-Users`
- Exclude `LAB-CA-EmergencyAccess`
- Target all resources
- Were created in report-only mode first
- Were reviewed before being turned On

## Step-by-step build

### 1. Create CA04 in report-only mode

1. Open the Microsoft Entra admin center.
2. Go to **Protection > Conditional Access > Policies**.
3. Select **New policy**.
4. Name it `CA04-SignInRisk-MediumPlus-RequireMFA`.
5. Under Users:
   - Include `LAB-IT-Users`
   - Exclude `LAB-CA-EmergencyAccess`
6. Under Target resources, select All resources.
7. Under Conditions, configure sign-in risk to **Medium** and **High**.
8. Under Grant, select **Require multifactor authentication**.
9. Set Enable policy to **Report-only**.
10. Create the policy.

### 2. Create CA05 in report-only mode

1. Create another Conditional Access policy.
2. Name it `CA05-UserRisk-High-RequirePasswordChange`.
3. Under Users:
   - Include `LAB-IT-Users`
   - Exclude `LAB-CA-EmergencyAccess`
4. Under Target resources, select All resources.
5. Under Conditions, configure user risk to **High**.
6. Under Grant, select:
   - Require multifactor authentication
   - Require password change
7. Set Enable policy to **Report-only**.
8. Create the policy.

### 3. Review and enforce

1. Review both policies' users, exclusions, target resources, risk conditions, and grant controls.
2. Confirm the emergency-access group is excluded from both.
3. Turn CA04 **On**.
4. Turn CA05 **On**.
5. Open the Conditional Access policy list and confirm CA01–CA05 all show State **On**.

A What If evaluation for `Test User 01` at medium sign-in risk / high user risk was recorded in the portfolio summary as showing CA04/CA05 would apply. The detailed What If field values were not recorded in the project source note.

## Validation

- CA04 exists with Medium/High sign-in-risk condition and Require MFA grant.
- CA05 exists with High user-risk condition and Require MFA + password-change grant.
- Both exclude `LAB-CA-EmergencyAccess`.
- Conditional Access list shows CA01–CA05 all On.

## Honest limitation

No real risky sign-in or high-risk user event was simulated. This project validates policy configuration and enforcement state, not live Identity Protection risk detection or end-user remediation.

## Troubleshooting and lessons

- Risk policies should be layered carefully with existing MFA policies so the combined grant controls are understood.
- Emergency-access exclusion remains essential even for risk-based policies.
- Report-only creation provides a review point before enforcement, but without a risky sign-in it does not prove the risk signal path end to end.
- Future validation could use a Microsoft-supported risk simulation method in a lab tenant and record the sign-in log, risk detection, and remediation result. That was not done in this project.

## Cleanup / rollback notes

- Set CA04 or CA05 to Report-only or Off if the risk response causes unexpected lockout.
- Use the break-glass account if administrator access is affected.
- Do not remove the emergency-access exclusion while the policies are enforced.
- No rollback was performed.

## Evidence

Selected screenshots were cropped/redacted to remove tenant and device identifiers before inclusion.

![CA01 through CA05 all shown On, including CA04 sign-in-risk and CA05 user-risk policies.](../../evidence/11-ca01-ca05-all-on.png)

*CA01 through CA05 all shown On, including CA04 sign-in-risk and CA05 user-risk policies.*

![Conditional Access What If evaluation showing CA04 and CA05 among the policies that will apply. This validates policy logic; it does not simulate a real risky sign-in or compromised account.](../../evidence/11-what-if-ca04-ca05-apply.png)

*Conditional Access What If evaluation showing CA04 and CA05 among the policies that will apply. This validates policy logic; it does not simulate a real risky sign-in or compromised account.*
