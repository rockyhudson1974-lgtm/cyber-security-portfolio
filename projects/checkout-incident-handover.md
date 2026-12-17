# Checkout is slowing down. Is this an attack?

**Fictional incident exercise · Security and network operations · 17 December 2026**

My first update would say **customers are having trouble checking out**. I would keep the cause open. In this exercise the figures are invented, and the shop has no confirmed attack.

## What the oncoming shift knows at 10.10 am

| Signal | Usual five minutes | 10.05–10.10 am |
| --- | ---: | ---: |
| Visits to the shop | 1,000 | 4,000 |
| Checkout attempts | 200 | 400 |
| Checkout timeouts | 2 | 60 |
| Timeout rate | 1% | 15% |

Visits rose fourfold, but checkout attempts only doubled. The timeout rate rose by **14 percentage points**. Counting the 60 timeouts as 60 lost sales would overstate what we know. A single customer might retry, and a payment might still complete.

A promotion started at 10 am. The new traffic could be genuine demand. A fault in the checkout service, a slow payment provider or a denial-of-service attack could also explain some of the symptoms.

## How I would divide the work

| Owner | Question for the next ten minutes | Evidence to bring back |
| --- | --- | --- |
| Network operations centre (NOC) | Where does the delay begin? | Network capacity, service response times and provider status against a normal period. |
| Security operations centre (SOC) | Does the activity fit previous promotions? | Anonymised request patterns, security alerts and evidence for or against automated traffic. |
| Application owner | Has checkout changed, and are orders being recorded? | Change history and a reconciliation of sample order and payment states. |
| Incident lead | What needs to change now? | One decision log, named owners and an update to support by 10.20 am. |

If the NOC wants to block traffic and the shop manager wants to keep the promotion running, I would ask both to agree what success looks like. Does checkout recover for genuine customers without a rise in rejected orders? The incident lead can then approve a limited, reversible change and name who will undo it if service worsens. If capacity is exhausted, contact the provider under the response plan.

## The same incident for two audiences

**Shift handover**

> Checkout recorded 60 timeouts in 400 attempts between 10.05 and 10.10. The promotion started at 10.00. Cause unconfirmed. NOC to check delays, SOC to compare traffic and the application owner to reconcile orders. Escalate any payment mismatch immediately. Next update at 10.20, even if the cause remains unknown.

**Customer support briefing**

> Some customers are seeing a delay at checkout. Please check the order status before advising anyone to try again. Use the support system for order references and flag possible duplicate payments to the incident lead. We will update you at 10.20.

## When would I stand the team down?

In this example I would agree a recovery threshold with the service owner. A possible starting point is two consecutive five-minute periods at or below the usual 1% timeout rate with enough attempts to make the comparison meaningful. I would also check that order and payment records agree, legitimate customers can still complete checkout and any temporary changes have an owner and expiry time.

The incident review should ask which signal would have given earlier warning. A visit count alone would have mistaken a successful promotion for an attack.

[Preparation for denial of service](https://www.ncsc.gov.uk/guidance/preparing-denial-service-dos-attacks) · [NOC and SOC responsibilities](https://www.ibm.com/think/topics/network-operations-center) · [Portfolio](../README.md)
