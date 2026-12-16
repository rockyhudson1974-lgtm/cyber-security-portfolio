# Should the shop expand staff access?

**Fictional controls review · 16 December 2026**

**I would pause the rollout.** In this example, two of five staff accounts can change access permissions even though their jobs only involve handling orders. Requiring a second sign-in factor would still leave both people with unnecessary privileges.

This is a worked example based on the [shop threat model](../Online_Shop_STRIDE_Threat_Model.png) and [staff MFA pilot](staff-mfa-pilot.md). All records below are invented. The review covers five staff accounts, five managed laptops and the administration portal. It excludes customer accounts and payment processing. This is a desk exercise. No live systems were tested and the shop has not been assessed for certification.

## What the evidence supports

I used the [NCSC’s five Cyber Essentials controls](https://www.ncsc.gov.uk/cyberessentials/overview) to organise the questions. A **gap** means the sample evidence shows a problem. **Unknown** means I would need more evidence. **Supported** applies only to the specific check shown.

| Control | Fictional evidence | Judgement and follow-up |
| --- | --- | --- |
| User access control | The approved role list gives all five staff order-handling duties only. The portal export shows two also have permission to manage roles. | **Gap.** The portal owner should remove the two extra grants and compare all five accounts with the approved list again. |
| Security update management | The inventory lists five laptops. The update report shows four current devices and no entry for the fifth. | **Unknown.** IT should check the missing device and reconcile its status with the inventory. It could be missing from the report or missing updates. |
| Firewalls | The policy requires a firewall on each laptop. There is no device report. | **Unknown.** Ask IT for current enforcement status on all five laptops, including when used away from the office. |
| Secure configuration | The approved build excludes an old support utility. One laptop still has it installed. | **Gap.** Confirm the business need with IT. Remove the utility if unnecessary and check the next software inventory. |
| Malware protection | All five devices have a recent health record showing active, up-to-date protection. | **Supported** for coverage at that point in time. An alert-handling exercise would answer a separate question about response. |

## How I would check the access fix

1. The shop manager approves the permissions an order handler needs.
2. The portal owner removes the extra grants. A second reviewer checks direct and inherited permissions for all five accounts.
3. In an authorised test environment, confirm staff can update a sample order and cannot change another person’s role. Record both outcomes for each account.
4. Keep the issue open if any user can still manage roles, if a legitimate order task fails or if evidence is missing. Repeat the affected checks after corrections.

**Why check both outcomes?** Removing every permission would block role changes, but it would also stop the team doing its job. The shop needs evidence that the right work can still go ahead.

## Risk register

The [illustrative risk register](online-shop-risk-register.csv) ranks four follow-up decisions. It includes a separate risk about customer details entering a public AI tool. That risk comes from the [CPD reflection](../study-notes/continuing-professional-development.md), outside the five-control review.

Likelihood and impact each use a 1–3 scale. Likelihood runs from unlikely to possible to likely. An impact of 1 means minor disruption, 2 requires team intervention and 3 means a serious loss of control over accounts or customer information. Multiply the two values for a relative priority. A score of 1–2 is low, 3–4 medium and 6–9 high.

The ratings are assumptions for discussion. The projected scores assume the actions work, including removal of the unneeded utility in R4. No risk has been closed. For example, the missing laptop report warrants investigation even though it cannot establish that the laptop is vulnerable.

[Back to the portfolio](../README.md)
