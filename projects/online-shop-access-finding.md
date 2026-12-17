# Should the shop close its staff access finding?

**R1 · High priority · Open · 17 December 2026**

This is a written assessment of the [fictional shop records](online-shop-controls-review.md). The account examples below are invented to show how I would review a proposed fix. No live accounts were accessed or changed.

## Briefing for the shop manager

> Please hold the next group of staff accounts. Two of the five people handling orders can also change other people’s permissions. A mistake could give someone access to work they should never see. We have no evidence that anyone has done this. Please confirm the approved duties today and ask the portal owner to remove the extra rights before the next rollout. I would keep order handling available while the team checks the change.

## Technical finding for the portal owner

I compared the approved duties with the permissions export described in the review. All five accounts need to update orders. None should assign roles. Two have that ability. The review doesn’t identify whether they received it directly or through a group. Customer accounts, payment processing and the separate [MFA pilot](staff-mfa-pilot.md) are outside this review.

The [risk register](online-shop-risk-register.csv) rates R1 at **6 out of 9**. Misuse is possible (2) because the rights are already present. The impact could be serious (3) because one change could affect other accounts. The projected score of 3 assumes successful remediation. I would keep the current score until someone verifies the change.

1. **Portal owner, today.** Record the current grants, review role-change history and trace direct and inherited permissions. Escalate unexplained changes to the security lead for investigation.
2. **Portal owner, before expansion.** Remove the unnecessary grants at their source under an approved change. Check who else relies on a shared group before changing it.
3. **Independent reviewer, before sign-off.** In an authorised test environment, use five equivalent test accounts with fresh sessions and sample orders. Check that each person can update an order and cannot assign a role. Confirm the saved state after each check. A hidden menu alone is weak evidence.

## Would I accept this retest?

Suppose the team sends the following **simulated** results after a proposed change. This is a new example. The first review only established that two accounts had extra rights.

| Test account | Sample order update | Role change | My decision |
| --- | --- | --- | --- |
| A | Saved | Blocked | Pass |
| B | Saved | Blocked | Pass |
| C | Saved | Saved | Fail. Role assignment still works. |
| D | Blocked | Blocked | Fail. The change has stopped legitimate work. |
| E | Saved | No record | Incomplete. Request the missing check. |

**Only two of five accounts pass both checks.** C needs a review of effective permissions, D needs order access restored and E needs evidence. A missing record cannot be counted as a blocked action.

If operations wants to reopen access because the queue is growing, I would ask the shift lead to redistribute work to verified staff while the portal owner corrects the change. The manager and reviewer should agree the next check-in time and record who owns each action.

## Closure rule

I would require all five pairs of checks to pass after the final change. Keep a dated record of the approved roles, effective permissions, expected and actual results, reviewer and any exceptions. Keep customer details out of the record. If any check fails or lacks evidence, leave R1 open.

[Windows folder permissions exercise](windows-folder-permissions.md) · [Portfolio](../README.md)
