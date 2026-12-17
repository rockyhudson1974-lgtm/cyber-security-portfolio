# Who answers for an AI security decision?

**Level 3 ethics discussion · 17 December 2026**

I considered the case for and against three uses of AI. My starting question was who could notice a mistake and put it right in time. These are fictional scenarios and my judgements are about the decisions described.

## A. Monitoring every keystroke

**The case for monitoring.** A trusted account can be used to take sensitive information. An early warning could help an employer intervene before more data leaves the business.

**The objection.** Recording every keystroke can capture passwords and private messages from people unconnected to an incident. It also creates a new store of sensitive information. An employee reading thousands of records might type very little.

**My verdict — reject blanket recording.** I would start with unusual access to sensitive records and large exports. The employer should explain the purpose and lawful basis, assess privacy risks, tell staff what it collects and set limits on access and retention. I would ask what threat these narrower checks miss before considering anything more intrusive.

**Evidence I would request:** the assessment of less intrusive options, the staff notice and a sample alert with unnecessary personal information removed.

## B. Blocking a hospital doctor

**The case for blocking.** A genuine clinical account could have been compromised. A temporary block could protect many patients’ records while the hospital verifies the session.

**The objection.** A doctor covering another ward may be using an unfamiliar device. A lengthy lockout during urgent care could harm a patient. The job title alone cannot tell us whether this particular session was safe.

**My verdict — allow a short, reversible intervention only with a safe route back.** The hospital should own the decision. I would want rapid identity verification, an immediate route to a human reviewer and an approved, logged emergency access process. The doctor needs an explanation and a way to challenge the decision.

**Evidence I would request:** why the alert fired, who could intervene on a night shift, and how long a legitimate clinician had to wait. For a solely automated decision using personal data, I would check whether the effect was legally or similarly significant. That matters for the UK GDPR safeguards on human intervention and contesting the decision.

## C. Looking for software flaws without permission

**The case for the researcher.** Early reporting could prevent harm. Reviewing code that the researcher is entitled to read may identify a defect without touching a running service.

**The objection.** Good intentions cannot authorise access to someone else’s systems. AI can suggest actions beyond an agreed boundary. The researcher remains responsible for what they choose to do.

**My verdict — stop before any unauthorised testing.** I would check the owner’s published disclosure policy and ask for written scope if permission was unclear. I would report an observation privately, label uncertainty and avoid collecting other people’s data. Whether the Computer Misuse Act applies depends on the acts and intent involved. The words “used AI” alone cannot settle that question.

**Evidence I would request:** what the researcher actually accessed, the permissions in force at the time and how they reported the concern.

## What I would measure

A dashboard could count every block as a success. I would also ask how many were overturned, how long legitimate access took to restore and whether anyone was harmed while waiting. The [detection outcomes in my earlier notes](level-3-security-design-threats-and-controls.md) explain why an alert needs context.

### Reading behind these decisions

- [ICO guidance on monitoring workers](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/employment/monitoring-workers/data-protection-and-monitoring-workers/)
- [Data (Use and Access) Act 2025, section 80, including Articles 22A–22C](https://www.legislation.gov.uk/ukpga/2025/18/section/80)
- [Crown Prosecution Service guidance on the Computer Misuse Act](https://www.cps.gov.uk/prosecution-guidance/computer-misuse-act)

[Professional ethics scenarios](professional-ethics-decisions.md) · [Portfolio](../README.md)
