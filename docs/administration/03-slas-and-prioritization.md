# SLAs and prioritization

[Documentation](../README.md) › [Administration](README.md)

Two settings decide what Yaqiz tells your teams to fix first and by when. An **SLA configuration** sets how many days a
finding may stay open; a **prioritization engine** turns severity, exploit data, exposure and business context into a
priority and a risk band. This page explains both, how to give an asset its own configuration and engine, and the
mitigation policies that give teams standard remediation advice. How priority, risk and SLA show on a finding is
described in [Introduction to Findings](../findings/01-introduction.md); the business context of assets in
[Business context](../assets/06-business-context.md).

## Service Level Agreements

**Settings › Risk & Matching › Service Level Agreements** lists the SLA configurations as cards: the days per severity
or risk band, when the clock starts, the options, and how many assets use each one. Changing them needs **Manage SLA
configurations** (`config.sla`).

Yaqiz ships six configurations:

| Configuration | Deadlines |
|---|---|
| **Default** | Critical 7, High 30, Medium 90, Low 120 days; used by assets without another one |
| **PCI DSS 6.3.3** | Critical and High within 30 days of the fix release |
| **FedRAMP Rev 5** | 30, 30, 90 and 180 days, capped by the CISA KEV due date |
| **FedRAMP VDR** | As FedRAMP Rev 5, shorter for exploitable or reachable vulnerabilities |
| **Risk based** | By risk band: Urgent 7, Needs Action 30, Medium 90, Low 180 days |
| **No SLA Enforced** | No deadlines |

**Create or change a configuration**

1. Click **New SLA configuration**, or **Edit** on a card.
2. Enter a **Name** and choose the **Basis**: **severity** (the tool's severity) or **risk** (the band of the
   prioritization engine).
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

**Notifications.** Under **Settings › System Settings**, section **SLA & grading**, **Finding SLAs** switches SLA due
dates on, and **Notify on SLA breach** sends the events **SLA breached** and **SLA breach approaching** (three days
before the due date) to the people and channels that subscribed to them.

## Prioritization engines

**Settings › Risk & Matching › Prioritization Engines** holds the weights that turn a finding into a priority. Changing
them needs **Manage prioritization engines** (`config.engines`). Yaqiz ships **Default** (balanced) and
**Exploit-driven** (exploitability and internet exposure dominate; commercial impact left out).

* **Multipliers**, per factor: **Severity**, **Exploitability** (EPSS, KEV, exploit maturity), **Reachability**,
  **Under review**, **Endpoints**, **Internet accessible**, **External audience**, **Business criticality**, **User
  records** and **Revenue**. 1.0 is the default weight, 0 ignores the factor, up to 2 doubles it.
* **Risk bands**: the risk score thresholds (0 to 100) between **Low**, **Medium**, **Needs Action** and **Urgent**. The
  risk score is 100 × priority ÷ the engine's maximum priority.
* **Actively exploited floor**, **Reachable floor** and **Unreachable ceiling** bound the band: for example, every
  known exploited finding is at least **Needs Action**.
* **Try it** scores a hypothetical finding (severity, business criticality, reachability, affected locations, known
  exploited, internet accessible, external audience) with the saved engine.

Click **Save**: saving rescores every finding of the engine's assets. **Recalculate** rescores them again on demand.
**New engine** creates another; the default engine cannot be deleted, and deleting another one moves its assets to the
default.

![The Default prioritization engine and its multipliers](../user-guide/images/07-prioritization-engine.png)

## Give an asset its own configuration or engine

Each asset uses the default SLA configuration and engine unless you choose others:

1. Open the asset and click **Edit**.
2. In the **Risk & SLA** card, choose the **SLA configuration** and the **Prioritization engine**. **Disable SLA breach
   notifications** silences the SLA alerts of this asset.
3. Click **Save changes**.

This needs the permission to configure the asset (the Maintainer and Owner roles have it). *(Changed in 1.1.28)*
Someone who may configure the asset (`asset.configure`) but not edit it (`asset.edit`) also gets **Edit**: the form
then reads "You may change this asset's SLA configuration and prioritization engine (asset.configure). Its other details
require asset.edit." and offers only those two (and the owners, with `member.manage`); **Disable SLA breach
notifications** needs `asset.edit`. A triage rule can do the same for many assets with **Set SLA Configuration** and
**Set Prioritization Engine** ([Triage rules](../automation/01-triage-rules.md)). Business criticality, internet
exposure, user records and revenue are set on the asset; see [Business context](../assets/06-business-context.md).

End-of-life servers *(new in 1.1.13)* get their "Unsupported operating system" finding with the severity of their
end-of-support entry, High by default, and the SLA of their asset like any other finding. Change that severity in the
[End-of-support list](04-end-of-support-list.md).

## Mitigation policies

**Settings › Risk & Matching › Mitigation Policies** holds your organization's standard remediation guidance, for
example how to handle exposed services. Each policy has a **Title**, the **Policy** text and can be the **Default
policy**. A finding shows its policy on the **Mitigation Policy** tab; attach one with a rule's **Set Mitigation
Policy** node. Changing policies needs **Edit system settings**.

## Related

* [Introduction to Findings](../findings/01-introduction.md)
* [Business context](../assets/06-business-context.md)
* [Risk acceptances](../findings/04-risk-acceptances.md)
* [Insights](../reports/02-insights.md): SLA performance over time
* [System settings](07-system-settings.md)
