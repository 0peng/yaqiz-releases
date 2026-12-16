# SLAs and prioritization

[Documentation](../README.md) › [Administration](README.md)

Two settings decide what Yaqiz tells your teams to fix first and by when. An **SLA configuration** sets how many days a
finding may stay open; a **risk model** (called a prioritization engine before 1.1.29) turns severity, exploit data,
exposure and business context into a priority and a risk band. This page explains both, how to give an asset its own
configuration and risk model, and the fix guides that give teams standard advice on how to fix. How priority,
risk and SLA show on a finding is described in [Introduction to Findings](../findings/01-introduction.md); the business
context of assets in [Business context](../assets/06-business-context.md).

## Service level agreements

**Settings › Risk & matching › Service level agreements** lists the SLA configurations as cards: the days per severity
or risk band, when the clock starts, the options, and how many assets use each one. Changing them needs **Manage SLA
configurations** (`config.sla`).

Yaqiz ships six configurations:

| Configuration | Deadlines |
|---|---|
| **Default** | Critical 7, High 30, Medium 90, Low 120 days; used by assets without another one |
| **PCI DSS 6.3.3** | Critical and High within 30 days of the fix release |
| **FedRAMP Rev 5** | 30, 30, 90 and 180 days, capped by the CISA KEV due date |
| **FedRAMP VDR** | As FedRAMP Rev 5, shorter for exploitable or reachable vulnerabilities |
| **Risk based** | By risk band: Urgent 7, Needs action 30, Medium 90, Low 180 days |
| **No SLA Enforced** | No deadlines |

**Create or change a configuration**

1. Click **New SLA configuration**, or **Edit** on a card.
2. Enter a **Name** and choose the **Basis**: **severity** (the scanner's severity) or **risk** (the band of the
   risk model).
3. Set the days for each severity or band. A severity or band that is not enforced has no due date. Info findings have
   no SLA when the basis is severity.
4. Choose **SLA starts on**: **Detection date**, **Vulnerability publish date**, **Fix available date** or **Earliest
   known date**.
5. Switch on the options you need:
   * **Default configuration**: used by assets without an explicit SLA (also **⋯ › Make default** on a card);
   * **Restart on reactivation**: reopened findings get a fresh SLA window;
   * **Cap by KEV due date**: never later than the CISA KEV remediation due date;
   * **VDR tiering**: shorter windows for findings that are exploitable (**Exploitable when EPSS ≥**) and reachable
     (**Reachable when the asset is tagged**).
6. Click **Create** (or **Save changes**). Saving recomputes the due dates of the findings of every asset that uses
   the configuration.

The default configuration cannot be deleted. Deleting another one moves its assets to the default.

**Notifications.** Under **Settings › System settings**, section **SLA & grading**, **Finding SLAs** switches SLA due
dates on, and **Notify on SLA breach** sends the events **SLA breached** and **SLA breach approaching** (three days
before the due date) to the people and channels that subscribed to them.

## Risk models

**Settings › Risk & matching › Risk models** holds the weights that turn a finding into a priority. Changing them needs
**Manage risk models** (`config.risk_models`). Yaqiz ships **Default** (balanced) and **Exploit-driven** (exploitability
and internet exposure dominate; commercial impact left out).

* **Multipliers**, per factor: **Severity**, **Exploitability** (EPSS, KEV, exploit maturity), **Reachability**,
  **In review**, **Endpoints**, **Internet accessible**, **Used by customers**, **Business criticality**, **Records
  held** and **Revenue**. 1.0 is the default weight, 0 ignores the factor, up to 2 doubles it.
* **Risk bands**: the risk score thresholds (0 to 100) between **Low**, **Medium**, **Needs action** and **Urgent**. The
  risk score is 100 × priority ÷ the risk model's maximum priority.
* **Actively exploited floor**, **Reachable floor** and **Unreachable ceiling** bound the band: for example, every
  known exploited finding is at least **Needs action**.
* **Try it** scores a hypothetical finding (severity, business criticality, reachability, affected locations, known
  exploited, internet accessible, used by customers) with the saved risk model.

Click **Save**: saving rescores every finding of the risk model's assets. **Recalculate** rescores them again on
demand. **New risk model** creates another; the default risk model cannot be deleted, and deleting another one moves
its assets to the default.

![The Default risk model and its multipliers](../user-guide/images/07-prioritization-engine.png)

## Give an asset its own configuration or risk model

Each asset uses the default SLA configuration and risk model unless you choose others:

1. Open the asset and click **Edit**.
2. In the **Risk & SLA** card, choose the **SLA configuration** and the **Risk model**. **Mute SLA breach alerts**
   silences the SLA alerts of this asset.
3. Click **Save changes**.

This needs the permission to configure the asset (the Maintainer and Owner roles have it). *(Changed in 1.1.28)*
Someone who may configure the asset (`asset.configure`) but not edit it (`asset.edit`) also gets **Edit**: the form
then reads "You may change this asset's SLA configuration and risk model (asset.configure). Its other details require
asset.edit." and offers only those two (and the owners, with `member.manage`); **Mute SLA breach alerts** needs
`asset.edit`. A playbook can do the same for many assets with **Set SLA Configuration** and **Set Risk Model**
([Playbooks](../automation/01-triage-rules.md)). Business criticality, internet exposure, records held and revenue
are set on the asset; see [Business context](../assets/06-business-context.md).

End-of-life servers *(new in 1.1.13)* get their "Unsupported operating system" finding with the severity of their
end-of-support entry, High by default, and the SLA of their asset like any other finding. Change that severity in the
[End-of-support list](04-end-of-support-list.md).

## Fix guidance

**Settings › Risk & matching › Fix guidance** (called **Mitigation policies** before 2.0.0) holds your organization's
standard advice on how to fix, for example how to handle exposed services. Click **New fix guide**; each guide has a
**Title**, the **Guidance** text and can be the **Default guide**. The built-in guide is called **General fix guide**
*(changed in 2.0.0)*, unless you renamed it. A finding shows its guide on the **Fix guidance** tab; attach one with a
playbook's **Set Fix Guide** node. Changing fix guides needs **Edit system settings**.

## Related

* [Introduction to Findings](../findings/01-introduction.md)
* [Business context](../assets/06-business-context.md)
* [Accepted risks](../findings/04-risk-acceptances.md)
* [Statistics](../reports/02-insights.md): SLA performance over time
* [System settings](07-system-settings.md)
