# Should the shop switch off encryption to make monitoring easier?

**Control evaluation · Level 2 foundations and Level 3 framework study · 17 December 2026**

**I would keep the connection encrypted.** Suppose the shop wants to know whether staff are exporting customer records without approval. Removing encryption could expose every order in transit. A record of the export inside the application could answer the question more directly.

## What encryption changes

In a typical HTTPS connection, the browser uses public-key cryptography and a certificate to check the server’s identity. The handshake establishes shared secrets. Both sides derive symmetric keys that protect the data they exchange.

| Approach | What it contributes | What still needs attention |
| --- | --- | --- |
| Symmetric encryption | Efficient protection of large amounts of data with secret keys. | Both sides need a secure way to establish and protect those keys. |
| Asymmetric cryptography | A public and private key pair can support authentication and secure key establishment. | The public key must belong to the intended party. Protecting the private key remains essential. |

A network firewall can restrict connections between systems. A host firewall can restrict connections on an individual device, including when a laptop leaves the office. A network sensor without the session keys can still see traffic patterns, but generally cannot read the contents of an encrypted export. An allowed connection alone cannot establish that an export was approved.

## Applying the NCSC’s 10 Steps to Cyber Security

I used selected parts of the framework to decide what to check. This is a fictional review of the shop, with no measurements from a live network.

| Area | Question for the shop | Evidence I would ask for |
| --- | --- | --- |
| Asset management | Where do exported records go? | A data flow covering the portal, staff devices and storage. |
| Identity and access management | Which roles need bulk export? | Approved duties compared with effective permissions. |
| Data security | What protects the file after it arrives? | Managed storage, restricted access and a retention rule. Check whether a smaller or masked export would do. |
| Logging and monitoring | Was an unusual export approved? | Time, account, result, volume and approval reference. Keep customer contents out of the alert. |
| Incident management | Who decides whether to intervene? | A named reviewer, escalation criteria and a tested way to restore legitimate access. |

**What the framework adds.** It connects technical choices to people and evidence. It prompts me to check the destination of the export as well as the connection carrying it.

**Where judgement is still needed.** The framework cannot supply the shop’s normal export volume. A monthly reconciliation may look unusual on any other day. I would compare similar periods and ask the finance owner about scheduled work before turning an alert into an automatic block.

## When would I defer a control?

I would defer blanket decryption of staff traffic in this scenario. It would expose additional content to the inspection service and create another place where sensitive information needs protection. First, I would combine application events, endpoint alerts and a review of unusual transfers.

| Decision record | Proposed entry |
| --- | --- |
| Residual risk | A permitted user could still make several small exports that escape a volume alert. |
| Owner | The shop manager would decide whether to accept this risk after a security review. No approval is assumed. |
| Evidence to check | Use invented orders to check whether repeated small exports show up in the review and whether an approved monthly run is recognisable. |
| Review trigger | Review after 30 days, sooner if an export goes unexplained or the available logs prove incomplete. |

## Where I would look for help

- The [UK NCSC](https://www.ncsc.gov.uk/collection/10-steps) provides defensive guidance. The [UK Cyber Security Council](https://www.ukcybersecuritycouncil.org.uk/) sets professional and ethical standards.
- If a supplier announces a product flaw, I would check the affected versions and whether it appears in [CISA’s catalogue of known exploited vulnerabilities](https://github.com/cisagov/kev-data). An entry adds urgency. It does not establish that the shop uses that version.
- [INTERPOL](https://www.interpol.int/en/Crimes/Cybercrime) supports police cooperation across borders. For a suspected crime I would follow the organisation’s incident reporting process.

[How TLS works](https://www.cloudflare.com/learning/ssl/transport-layer-security-tls/) · [NIST on firewalls](https://csrc.nist.gov/pubs/sp/800/41/r1/final) · [Shop controls review](../projects/online-shop-controls-review.md) · [Portfolio](../README.md)
