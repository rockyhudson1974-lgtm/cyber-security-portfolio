# Level 3 Cyber Security Practices: Security Design, Threats and Controls

**Coursework dates:** 29 November–4 December 2026  
**Status:** Study notes and learning exercises. The examples below are educational; I have not carried out a real-world security assessment or incident response.

## Threat actors and motivations

The lessons compared authorised security professionals with people who act without permission. Ethical security work depends on clear authorisation, an agreed scope, and responsible handling of findings. Examples of unauthorised actors discussed included former employees, black-hat attackers, script kiddies, and hacktivists.

Motivations can vary. Criminal activity may be driven by financial gain, while other attacks may be motivated by political aims, terrorism, espionage, disruption, reputation, recognition, or thrill-seeking. Defensive teams need to consider both the likely actor and their objective when assessing risk.

## Security by design

Security by design means considering security throughout the design and development of a system, rather than leaving it until the end. The lesson explored understanding likely risks, making compromise more difficult, detecting suspicious activity, and limiting the impact if a control fails.

This approach can help reduce weaknesses before a system is deployed and make security part of normal operation. It also requires planning, resources, and ongoing review as systems and threats change. If security is overlooked during design, weaknesses can become more expensive to fix and may expose data or disrupt services.

## Sector risks and impact

Coursework considered why sectors such as healthcare, finance, government, energy and utilities, education, retail, manufacturing, transport, and small businesses may be attractive or vulnerable targets. The risks depend on the systems, data, and services involved.

For example, an attack on a healthcare organisation could affect access to records, appointments, or diagnostics. Attacks on financial or retail services may expose personal or payment information, while disruption to utilities or transport could affect essential services. These are examples for study, not assessments of specific organisations.

## Incident response planning

An incident response plan helps an organisation prepare for and coordinate its response to a cyber security incident. The stages studied were:

1. **Preparation** — assign responsibilities, establish reporting and escalation routes, and prepare response procedures.
2. **Identification** — assess reports and determine whether an incident has occurred.
3. **Containment** — limit the incident's spread and immediate impact.
4. **Eradication** — remove the cause, such as malicious software or an exploited weakness.
5. **Recovery** — restore systems and services safely and monitor them.
6. **Lessons learned** — document what happened and improve the plan and controls.

Plans should be communicated, tested, and reviewed so that people know what to do under pressure.

## Implementing and classifying controls

The lessons covered how controls are selected, configured, communicated, tested, monitored, and reviewed. Examples included:

- **Administrative controls:** policies, procedures, staff awareness, and phishing training.
- **Technical controls:** multi-factor authentication, email filtering, endpoint protection, security updates, backups, and least-privilege access.
- **Physical controls:** restricting access to equipment and securing areas such as server rooms.

A Windows learning exercise used built-in tools and settings to explore system information, services, scheduled tasks, shared folders, account controls, network configuration, and resource monitoring. This was a guided familiarisation exercise; I am not publishing system-specific values or claiming to have performed a security audit.

## IDS, IPS, and detection outcomes

An intrusion detection system (IDS) monitors activity and raises alerts about possible threats. An intrusion prevention system (IPS) can detect activity and take an automatic action, such as blocking it, depending on how it is configured.

The lessons also introduced detection outcomes:

- **True positive:** a real threat is correctly identified.
- **True negative:** normal activity is correctly recognised as normal.
- **False positive:** normal activity is incorrectly flagged as a threat.
- **False negative:** a real threat is missed.

These outcomes matter because excessive false alerts can make it harder to focus on genuine risks, while missed threats can leave an organisation exposed.

## Reflection

These lessons connected risk assessment with practical defensive planning. Security by design can reduce weaknesses early, controls can lower the likelihood or impact of attacks, and an incident response plan helps people act in a coordinated way. Clear scope, authorised activity, accurate records, and regular review are important throughout.
