# SLAs and prioritization

[Documentation](../README.md) › [Administration](README.md)

Two settings decide what Yaqiz tells your teams to fix first and by when. An **SLA configuration** sets how many days a
finding may stay open; a **risk model** (called a prioritization engine before 1.1.29) turns severity, exploit data,
exposure and business context into a priority and a risk band. This page explains both, the alerts before and after an
SLA due date, how to see why a finding has its priority *(new in 2.2.0)*, what a control changes in the score *(new in
2.2.2)*, how to give an asset its own configuration and risk model, and the fix guides that give teams standard advice
on how to fix. How priority, risk and SLA show on a finding is described in
[Introduction to Findings](../findings/01-introduction.md); the business context of assets in
[Business context](../assets/06-business-context.md).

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
   no SLA when the basis is severity. *(New in 2.2.2)* A control never moves a due date: with the basis **risk**, the
   date follows the risk without the control ([Controls](../findings/09-controls.md)).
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
dates on, and **Notify on SLA breach** (off by default) switches the SLA alerts on.

### SLA alerts

*(Changed in 2.2.0)* While **Notify on SLA breach** is on, Yaqiz checks the open findings every hour and sends alerts in
steps: the event **SLA breach approaching** 14, 7 and 1 days before the due date, and the event **SLA breached** once
the due date has passed. Each step is announced once per finding, and when a check was missed, the next one makes up for
it. Until 2.1.0 there was one alert three days before the due date and one on the day after it.

Who gets an alert:

* **The finding has an owner team:** the members of the team who may see the finding. They get it in the app whether
  they subscribed or not, and by email when they ticked **Email** for the event.
* **It has none,** or the team has no active member: the people who subscribed to the event under **Settings ›
  Notifications › My alerts** and may see the finding.
* **In both cases:** the channels ticked for the event under **Team alerts** (Slack, Teams, email and webhooks). See
  [Notifications](../connectors/04-notifications.md).

One alert covers one asset and one owner team, for example "3 findings approaching SLA in srv01.example.com" or "3
findings breached SLA in srv01.example.com", with up to 20 of the findings in its text. Its link opens the open findings
of the asset that are overdue, or due up to the last due date in the alert.

What to expect:

* **A finding starts at the step it has reached.** A Critical finding with 7 days to fix is announced within the hour,
  one day before its due date, and when it is overdue.
* **The first check announces everything at once**: every open finding that is overdue or due within 14 days. That is
  the first check after you switch the alerts on, and the first one after the upgrade to 2.2.0 or later.
* **A later due date starts over.** When a finding gets a later due date, the steps it has left behind are announced
  again when it reaches them again.
* **No alerts** come for risk-accepted findings and duplicates, nor for an asset with **Mute SLA breach alerts**
  ([below](#give-an-asset-its-own-configuration-or-risk-model)). Steps that a finding reaches while its asset is muted
  are not announced later. Until 2.1.0, muting left the alert before the due date on.

**Other steps.** The settings page does not show the steps. An administrator with **Edit system settings**
(`config.settings`) changes them through the API: at most ten different numbers of days before the due date, each from 0
to 3650. An empty list (`[]`) means 14, 7 and 1. After you add a step, the next check announces every finding that is
overdue or has reached the new step, also one that was announced before.

```bash
curl -s -X PATCH -H "Authorization: Token $YAQIZ_API_TOKEN" -H "Content-Type: application/json" \
  -d '{"sla_escalation_days": [30, 14, 7, 1]}' "https://vm.example.com/api/v3/settings/"
```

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
  known exploited finding is at least **Needs action**, unless a control blocks the attack
  ([below](#controls-new-in-222)).
* **Try it** scores a hypothetical finding (severity, EPSS score, business criticality, reachability, affected
  locations, known exploited, internet accessible, used by customers) with the saved risk model.

Click **Save**: saving rescores every finding of the risk model's assets. **Recalculate** rescores them again on
demand. **New risk model** creates another; the default risk model cannot be deleted, and deleting another one moves
its assets to the default.

![The Default risk model and its multipliers](../user-guide/images/07-prioritization-engine.png)

### Reachability

*(New in 2.2.0)* Yaqiz records for each finding that an upload or a connector creates whether its vulnerable code can be
reached. Before, the reachability of an uploaded finding stayed **Unknown** until somebody set it. The first of these
that says something decides:

1. **The report file** of a scanner that analyzes reachability: Snyk Open Source and Container, Semgrep (Supply Chain),
   Black Duck and govulncheck. The connectors of these tools do not deliver it.
2. **A tag of the finding,** from the report or from the upload option **Also tag findings**: `reachable`,
   `unreachable`, or `reachability:` followed by `runtime`, `static`, `potentially-reachable` or `unreachable`. The tag
   that the asset's SLA configuration names under **Reachable when the asset is tagged** (`internet-reachable` unless
   you changed it) counts as `reachable`.
3. **The asset:** a finding on an **Internet accessible** asset is **Potentially reachable**. Any other is **Unknown**.

| Reachability | Effect on the severity points, with the weight 1.0 |
|---|---|
| **Reachable (runtime)** | **+30%** |
| **Reachable (static)**, also for the tag `reachable` | **+20%** |
| **Potentially reachable** | **+10%** |
| **Unknown** | None |
| **Unreachable** | **−40%** |

With it, the **Reachable floor** and the **Unreachable ceiling** of a risk model take effect on uploaded findings. As
shipped, **Exploit-driven** puts a finding that is reachable (runtime or static) at least in **Medium**.

Findings that were there before the upgrade keep their reachability, and scan updates do not change it. A new finding on
an internet-accessible asset can therefore get a slightly higher priority than the same finding of an earlier upload.
**Edit › Reachability** on the finding page sets it by hand.

### Controls *(new in 2.2.2)*

A control is a protective measure of an asset, for example a web application firewall, that blocks an attack on a
finding or makes it harder. When a second person has approved it, it lowers the score of the finding until its end date.
It changes how easy the attack is, not how bad it would be:

| Part of the score | **Makes the attack harder** | **Blocks the attack** |
|---|---|---|
| **Exploitability** (EPSS, KEV, exploit maturity) | Half | 0 |
| **Internet accessible**, **Used by customers**, **Endpoints** | Half | 0 |
| **Reachability**, when it raises the score | Half | 0 |
| **Reachability**, when it lowers the score (**Unreachable**) | Does not change | Does not change |
| **Severity**, **In review**, **Business criticality**, **Records held**, **Revenue** | Do not change | Do not change |
| **Actively exploited floor**, **Reachable floor** | Still hold | Do not hold |

An example with the **Default** risk model: Log4Shell on **Payment Gateway**, which is internet accessible, used by
customers and mission critical, has the risk score 88.6 (**Urgent**). With a control that makes the attack harder it is
57.8 (**Needs action**), with one that blocks the attack 27.0 (**Medium**). A **Priority override** or **Risk override**
on the finding wins: then no control counts.

There is nothing to set up here: controls work with every risk model. How to ask for one, who approves it and which
findings it covers is in [Controls](../findings/09-controls.md).

### Why a finding has its priority

*(New in 2.2.0)* The API explains the priority of a finding, factor by factor, as the risk model works it out now.
Everybody who can see the finding may ask. The web app does not show the explanation.

```bash
curl -s -H "Authorization: Token $YAQIZ_API_TOKEN" "https://vm.example.com/api/v3/findings/57/explain/"
```

| Field | What it says |
|---|---|
| `severity_points` | The points of the severity: Critical 240, High 180, Medium 120, Low 60, Info 12, times the **Severity** weight |
| `exploit`, `internet_accessible`, `external_audience`, `reachability_factor`, `endpoints`, `review_factor` | What exploit data, an internet-accessible asset, use by customers, the reachability, the number of open locations and an open review add, as a share of these points: `0.65` adds 65% |
| `base` | The severity points with these shares added |
| `user_records`, `revenue` | Points for the asset's share of the records held and the revenue of its organization |
| `criticality_multiplier` | The factor of the asset's business criticality, for example `1.25` |
| `priority_raw` | The result: `criticality_multiplier` × (`base` + `user_records` + `revenue`) |
| `control` *(new in 2.2.2)* | While a control is in place: its `effect` (`blocks` or `reduces`), the `share` of exploitation and exposure that still counts (0 or 0.5), and the `priority`, `risk_score` and `risk` `without` it. `null` when no control acts |
| `adjustment` | What changed the result afterwards: a floor or ceiling of the risk model (`actively_exploited_floor`, `reachable_floor`, `unreachable_ceiling`) or a value set by hand (`priority_override`, `risk_override`). Empty when nothing did |
| `priority`, `priority_max` | The priority of the finding, and the highest one the risk model can give |
| `risk_score`, `risk` | The risk score, 100 × `priority` ÷ `priority_max`, and its band |
| `ssvc` | The SSVC decision ([below](#ssvc-decision)) |

The findings list of the API (`GET /api/v3/findings/`) has the same fields for each finding under `score_factors`, as
they were when the finding was last scored. For a finding from before 2.2.0 they are empty until then. A sample answer
is in [API queries](../support/03-api-queries.md#how-a-findings-score-was-reached-new-in-220).

### SSVC decision

*(New in 2.2.0)* Next to the score, the API gives an SSVC decision (Stakeholder-Specific Vulnerability Categorization),
worked out with a simplified form of CISA's decision tree. It is a second view for triage: the priority, the risk and
the SLA do not follow it. From the least to the most urgent, the decisions are Track, Track*, Attend and Act:

| Exploitation | Exposure | Low impact | Medium impact | High impact |
|---|---|---|---|---|
| None | Controlled | Track | Track | Track |
| None | Open | Track | Track | Track* |
| Proof of concept | Controlled | Track | Track | Track* |
| Proof of concept | Open | Track | Track* | Attend |
| Active | Controlled | Track* | Attend | Attend |
| Active | Open | Attend | Act | Act |

* **Exploitation** is active when the finding is known exploited (CISA KEV) or its **Exploit maturity** is active. It is
  proof of concept when an exploit has been published (maturity proof of concept or weaponized) or the EPSS score is at
  least 0.1. *(New in 2.2.2)* While a control blocks the attack, it is none.
* **Exposure** is open when the asset is **Internet accessible**, otherwise controlled. *(New in 2.2.2)* While a control
  is in place, it is controlled.
* **Impact** follows the severity: high for Critical and High, medium for Medium, low for Low and Info.

`explain/` always contains the decision. To have it for every finding of the API's list as well, in `score_factors`, the
server administrator sets `YQ_SSVC_MODE=true` in `.env` (off by default) and runs `docker compose up -d`. A finding gets
it when it is next scored: click **Recalculate** on your risk models to have it for all. The web app does not show the
decision.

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
* [Controls](../findings/09-controls.md)
* [Statistics](../reports/02-insights.md): SLA performance over time
* [System settings](07-system-settings.md)
