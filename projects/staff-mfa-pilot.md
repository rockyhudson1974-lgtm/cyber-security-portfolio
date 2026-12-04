# Staff MFA pilot for a fictional online shop

**Status: fictional Level 3 portfolio exercise.** This page describes a proposed control and how I would test it. No accounts were created, no systems were changed and no tests were run.

## Risk and scope

This follows on from the [online-shop STRIDE threat model](../Online_Shop_STRIDE_Threat_Model.png). A stolen staff password could let someone impersonate a staff member, view customer details or change orders. I would pilot multi-factor authentication (MFA) on five fictional staff accounts with access to the shop’s admin portal. Customer accounts, checkout and the payment gateway are outside the scope of this exercise.

## How I would apply the control

I would ask the IT owner to confirm who needs admin-portal access, set up a pilot group and agree a recovery process with the help desk before enforcing MFA. Staff would receive short enrolment instructions and a named support contact. Once they had enrolled, I would apply the sign-in policy to the pilot group only and check that existing sessions did not mask whether the policy was working.

## Checks and evidence

| Check | What would count as a pass | Evidence to collect | Owner | Status |
| --- | --- | --- | --- | --- |
| Enrolment | All five pilot accounts have an approved second factor registered. | Pilot-group list and enrolment report, with identifiers removed before sharing. | IT administrator | Not run |
| Enforcement | On a fresh sign-in, a correct password without the second factor does not grant access. Sign-in with both factors succeeds. Verify this for all five pilot accounts. | Policy scope and a test log recording expected and actual results. | IT administrator | Not run |
| Lost device | The help desk verifies the staff member’s identity, revokes the old factor and confirms that the replacement works. | Recovery ticket recording the steps taken, without personal details or recovery codes. | Help desk lead | Not run |
| Exceptions | Any failed check has an owner, a target date and a retest recorded before it is closed. | Action tracker and sign-off record. | Security lead | Not run |

## Rollout decision

I would recommend expanding the pilot only once the first three checks pass, any blockers have been fixed and retested, and the IT owner signs off. For example, if one account could still sign in with a password alone, I would hold the rollout, ask the IT administrator to check policy coverage and retest that account. This is an example decision, not a finding.

The key distinction for me is that **enrolment shows someone has set up MFA; a sign-in test shows whether the system actually requires it**.

Reference: [NCSC guidance on securing important online accounts](https://www.ncsc.gov.uk/collection/small-organisations-guide-to-cyber-security/secure-your-important-online-accounts).
