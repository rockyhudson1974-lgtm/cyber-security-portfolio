# KnowBe4’s remote hire incident

**Case discussed on 10 December 2026 · Public incident analysis**

A new starter has a genuine company laptop and a working account. What would make a security team pause their access on the first day?

## What KnowBe4 reported

On 15 July 2024, KnowBe4’s endpoint detection and response (EDR) software alerted its security operations centre (SOC) to unusual activity on a new employee’s computer. The company later attributed the incident to a North Korean IT worker using a false identity.

| Time in the company’s account | What happened | What I would record |
| --- | --- | --- |
| 9.55 pm | Alerts began on the new starter’s device. | Which device and account generated the alerts, and when they began. |
| During the investigation | The user suggested an issue with their router. The team found evidence of unauthorised software activity and lost contact with the user. | Keep the user’s explanation separate from the device evidence. Check whether the activity matches an approved setup task. |
| Around 10.20 pm | The SOC contained the device. | Record the action, who authorised it and how the team confirmed it took effect. |

The reported times put containment about **25 minutes after the first alert**. That measures the initial response. It tells us very little about how long the full investigation took.

## What limited the impact?

KnowBe4 said that new starters had restricted access and could not reach production systems. It reported no data loss or compromise. Those conclusions come from the company’s account. I had no access to its logs.

Two controls served different purposes. EDR brought the activity to the team’s attention. Restricted access limited what the account could reach while the team investigated. The alert described activity on a computer. Establishing who was behind it required further investigation.

## How I would hand this over

> **Example handover to the next analyst.** The device has been contained. Please confirm the account’s active sessions and permissions with the identity team, check application access records for the period in question and ask HR to verify the onboarding details through an independent channel. Record any gaps in the logs before drawing conclusions about data access.

For the [fictional shop’s MFA pilot](../projects/staff-mfa-pilot.md), I would ask **who confirmed the staff member needs this level of access** before enrolling them. Someone can successfully use two authentication factors and still have permissions they should never have received.

## Sources

- [KnowBe4’s incident account, published 23 July 2024](https://blog.knowbe4.com/how-a-north-korean-fake-it-worker-tried-to-infiltrate-us)
- [Microsoft Learn on endpoint detection and response](https://learn.microsoft.com/en-us/defender-endpoint/overview-endpoint-detection-response/) provides background on EDR. It does not identify the product used in this incident.

[Back to the portfolio](../README.md)
