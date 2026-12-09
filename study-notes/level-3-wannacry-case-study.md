# Case Study: WannaCry Ransomware

**Coursework date:** 9 December 2026  
**Status:** Case study for the NCFE Level 3 Certificate in Cyber Security Practices. This is research and written analysis, not hands-on malware analysis or a live security test.

## Overview

WannaCry was a ransomware outbreak that began on 12 May 2017. Ransomware encrypts files or otherwise blocks access and demands payment to restore access. WannaCry also spread automatically between vulnerable Windows computers on networks, so a single infection could lead to wider disruption.

The attack exploited a known Windows vulnerability. Security updates were available before the outbreak, but some affected computers were unpatched or running unsupported Windows versions. WannaCry disrupted organisations in many countries and had a serious effect on NHS services in England.

## How the incident unfolded

- The malware reached vulnerable Windows devices and encrypted files, displaying a ransom demand in Bitcoin.
- Its worm-like spreading behaviour allowed it to move between vulnerable computers on connected networks.
- A security researcher registered a domain used by the malware as a kill switch. This helped stop further spread of the original outbreak, but did not repair already infected systems or remove the underlying vulnerabilities.
- The event showed how quickly an unpatched weakness can become a major operational incident when devices are connected and response plans are not well rehearsed.

## Impact

The UK Government's health and social care cyber security strategy describes more than 200,000 computers affected in over 100 countries. The National Audit Office reported that at least 81 of 236 NHS trusts in England were affected, along with 603 primary-care and other NHS organisations, including 595 GP practices. NHS England estimated about 19,494 cancelled appointments, and five hospitals had to divert some patients from A&E. These figures describe different measures of impact and service disruption.

The incident affected the availability of clinical and administrative systems. It demonstrated that cyber incidents can affect patient care, staff workload, and public services even when the attack is not specifically targeting that sector.

## Actors, intent, and ethical conduct

The lesson compared the harmful actions of malware authors with defensive work during an incident. Marcus Hutchins was credited with registering the kill-switch domain that helped slow WannaCry. Separately, he pleaded guilty in 2019 to creating and distributing the Kronos banking Trojan and UPAS Kit malware.

This case is a useful reminder to assess actions and evidence in context rather than describing a person as permanently “good” or “bad.” For security work, relevant questions include: Was the action authorised? What was its intent? What did it do? Who could be harmed? Did it reduce or increase risk? Ethical security work requires permission, clear scope, and responsible handling of findings.

## Defensive lessons

- Keep an accurate inventory of devices and software, including end-of-support systems.
- Apply security updates promptly and verify that critical patches have reached all relevant devices.
- Replace or isolate unsupported operating systems when they cannot be safely maintained.
- Restrict unnecessary network exposure and use segmentation to limit how far an infection can spread.
- Maintain backups that are separated from everyday systems and test recovery procedures.
- Prepare incident-response and business-continuity plans, including communication methods that remain available if email or internal systems fail.
- Rehearse response plans and assign clear responsibilities across technical teams and service leaders.

## Reflection

WannaCry connected vulnerability management, patching, network security, incident response, and service continuity. The main lesson I took from the case is that routine security work—knowing what assets exist, maintaining supported systems, applying updates, and practicing recovery—can greatly reduce the impact of a widespread threat.

## Sources

- [National Audit Office: Investigation — WannaCry cyber attack and the NHS](https://www.nao.org.uk/reports/investigation-wannacry-cyber-attack-and-the-nhs/)
- [UK Government: A cyber resilient health and adult social care system in England](https://www.gov.uk/government/publications/cyber-security-strategy-for-health-and-social-care-2023-to-2030/a-cyber-resilient-health-and-adult-social-care-system-in-england-cyber-security-strategy-to-2030)
- [U.S. Department of Justice: Marcus Hutchins pleaded guilty to creating and distributing Kronos and UPAS Kit malware](https://www.justice.gov/usao-edwi/pr/marcus-hutchins-pleads-guilty-creating-and-distributing-kronos-banking-trojan-and-upas)
