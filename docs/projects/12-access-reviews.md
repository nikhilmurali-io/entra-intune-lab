# Project 12 — Access Reviews

**Status:** In progress — not complete  
**Current result:** The monthly access review was created, but the reviewer decision and auto-apply validation are still pending.

## Objective

Create a recurring access review for `LAB-IT-Users` so group membership is periodically reviewed, results are auto-applied, and access is removed if reviewers do not respond.

## Prerequisites

- Microsoft Entra ID P2 / Identity Governance licensing available in the lab tenant
- `LAB-IT-Users` group with `Test User 01` as a member
- Administrator account available as reviewer
- Understanding that auto-apply and non-response removal can change group membership

## Object created

| Item | Value |
|---|---|
| Review name | `LAB-IT-Users Monthly Access Review` |
| Scope | All users in `LAB-IT-Users` |
| Reviewer | Lab administrator account |
| Review duration | 7 days |
| Recurrence | Monthly |
| Auto-apply results | Enabled |
| If reviewers do not respond | Remove access |
| Recorded status after creation | Not started |

The administrator sign-in name is intentionally omitted.

## Step-by-step build completed so far

1. Open the Microsoft Entra admin center.
2. Go to **Identity Governance > Access reviews**.
3. Select **New access review**.
4. Choose the review scope for group membership.
5. Select `LAB-IT-Users` and include all users in the group.
6. Name the review `LAB-IT-Users Monthly Access Review`.
7. Set the lab administrator account as reviewer.
8. Set review duration to 7 days.
9. Set recurrence to monthly.
10. Enable auto-apply results.
11. Configure the non-response outcome to remove access.
12. Review and create the access review.
13. Check the review status. It was still **Not started** when last recorded.

The exact portal field order and any additional settings not listed above were not recorded.

## Validation still required

To complete this project:

1. Refresh the access review until it moves from Not started to In progress.
2. Open the reviewer task for `Test User 01`.
3. Approve the test user.
4. Enter a justification explaining why continued lab-group membership is required.
5. Submit the decision.
6. Confirm the review result is recorded.
7. Confirm auto-apply behaviour does not remove the approved user.
8. Confirm `Test User 01` remains a member of `LAB-IT-Users`.
9. Record the review status, decision, justification category, and completion time without publishing sign-in names or object IDs.
10. Update this file and the README project index from In progress to Complete only after those checks pass.

## Troubleshooting / observations so far

- The review remained **Not started** immediately after creation. The next recorded step was to refresh/wait for it to become In progress rather than recreating it.
- No reviewer decision has been recorded yet.
- Auto-apply and remove-on-non-response have not yet been validated.

## Cleanup / rollback notes

- If the review removes the test user unexpectedly, re-add `Test User 01` to `LAB-IT-Users`, sync the device, and verify policy/app assignments return before continuing later projects.
- If the recurring review is no longer wanted, stop or delete the review series using Identity Governance controls and confirm group membership afterwards.
- Do not mark this project complete based only on review creation.

## Evidence

Selected screenshots were cropped/redacted to remove tenant and device identifiers before inclusion.

![LAB-IT-Users Monthly Access Review created for the LAB-IT-Users group. Status is Not started, so this image proves creation only; reviewer decision and result validation are still pending.](../../evidence/12-access-review-created-not-started.png)

*LAB-IT-Users Monthly Access Review created for the LAB-IT-Users group. Status is Not started, so this image proves creation only; reviewer decision and result validation are still pending.*
