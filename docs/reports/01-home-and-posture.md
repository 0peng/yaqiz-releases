# Home and the Posture Score

[Documentation](../README.md) › [Metrics & Reports](README.md)

**Workspace › Home**, the Command Center, is the first page after sign-in. It shows how findings flow from your
scanners to a fix, a Posture Score out of 1000, tiles that open the work behind each number and, *(new in 1.1.23)* a
**Snapshot** of the whole installation. This page explains the time window, the score and its five parts, the flow
card, the tiles and the Snapshot. For standard questions over a longer period,
use [Statistics](02-insights.md); to build your own view, use [Dashboards](03-dashboards.md).

![Home with the sidebar, the top bar and the Command Center](../user-guide/images/01-home.png)

## Time window

Choose the window at the top right: **7d**, **30d**, **90d** or **1y**. Your choice is kept in this browser. The
window applies to what happened in it: findings processed and resolved, assets scanned, top sources and the
**Automation health** part of the score. Counts of open findings show the state of today. Every number counts the
organizations and assets you may see, and every number and bar opens the findings or assets it counted.

*(new in 1.1.23)* For any other period, click **Custom** next to the buttons. A calendar opens:

1. Click the first day of the period, then the last day. Days in the future cannot be picked.
2. Click **Apply**. To look at a single day, pick it and click **Apply** at once.

The button then shows the dates of the period, and Home counts those days, both included. Your choice is kept in this
browser, like the buttons. **Clear** in the calendar starts the choice again; click **7d**, **30d**, **90d** or **1y**
to go back to a button.

Each number is compared with a period of the same length just before. The **Flow** card names both, for example "Last
30 days, compared with 8 Oct 2026 – 7 Nov 2026". With a custom period, the **Assets scanned** tile counts the assets
"last scanned in this period". Every number still opens exactly the findings or assets it counted.

## Posture Score

The **Posture Score** card shows a score out of 1000 and a band:

| Band | Score |
|---|---|
| **Strong** | 800 and above |
| **Needs attention** | 600 to 799 |
| **At risk** | Below 600 |

The score adds five parts:

| Part | Up to | What it measures |
|---|---|---|
| **Open severity burden** | 300 | Open findings weighted by severity, per scanned asset |
| **SLA posture** | 200 | The share of open findings with an SLA date that are not past it |
| **Coverage confidence** | 200 | The share of assets scanned in the last 90 days |
| **Exploit pressure** | 150 | Open known exploited findings and the EPSS scores of open findings |
| **Automation health** | 150 | How much triage is done by playbooks rather than by hand, in the window |

* A part marked *(neutral)* has no data of its own yet, and unknown does not count as good. A neutral **SLA posture**
  or **Exploit pressure** earns the same share of its points as **Coverage confidence**, and a neutral **Automation
  health** earns half of its points. Scanning one asset out of ten and finding nothing does not score better than
  scanning them all and finding issues.
* **No score yet**: as long as none of the assets you can see has been scanned, the card says this instead of a
  score, and offers **Upload scan** and **Connect a scanner**. Nothing found is not the same as secure.
* The tile **Weakest posture area** names the part whose improvement raises the score most.
* *(New in 2.2.2)* None of the five parts uses the risk of a finding, so a control does not change the score. Fixing the
  finding does.

## Flow

The **Flow** card follows the findings of the window:

* **Processed**: findings created in the window, by scan uploads, connectors or by hand, compared with the window
  before.
* **Unique after dedupe**: the processed findings that are not duplicates, and how many matched existing findings
  ([Duplicates](../findings/03-duplicates.md)).
* **Ready to work**: open findings rated Urgent or Needs action. *(Changed in 2.2.2)* A finding with a control in place
  counts with the lower risk that is left, here and in **Open by risk** ([Controls](../findings/09-controls.md)).
* **Resolved**: findings closed as fixed in the window, with the median days to fix and *(new in 1.1.23)* the change
  from the window before.

Below are **Top sources** (findings per scanner) and **Open by risk**.

## Tiles

| Tile | Counts |
|---|---|
| **Needs attention** | Open past-SLA Critical and High findings, and open known exploited findings. *(Changed in 2.2.2)* Without those whose attack a control blocks and whose risk is Medium or Low |
| **Open findings** | Open findings, by severity |
| **Vulnerable assets** | Assets with at least one open finding, and how many were never scanned |
| **In progress** | Open findings in review or with a ticket |
| **Assets scanned** | Assets scanned in the window |
| **Accepted risk** | Active accepted risks that accept the risk, and how many expire within 30 days |
| **Reduced with controls** *(changed in 2.2.2)* | Open findings with a control in place ([below](#reduced-with-controls-changed-in-222)) |
| **Weakest posture area** | The part of the Posture Score whose improvement raises the score most |

End-of-life findings *(new in 1.1.13)* count in these tiles like any other finding. To see end-of-life servers, open
the [End of life dashboard](04-end-of-life-dashboard.md).

### Reduced with controls *(changed in 2.2.2)*

The tile counts the open findings on which an approved control acts now, for example a web application firewall that
blocks the attack ([Controls](../findings/09-controls.md)). A click opens them. Up to 2.2.1, the tile counted the active
accepted risks with the decision **Reduce** (called Mitigate before 1.1.29). They have not changed, but their findings
are not open. While there are any, the small line below the number names them: "also 2 accepted risks with decision
Reduce". So the number can be smaller after the upgrade.

To keep such a finding open with a lower risk instead, choose **Unaccept risk** in its **⋯** menu, then **Add
control…**.

## Snapshot

*(new in 1.1.23)* The **Snapshot** card shows the whole installation at a glance: "Everything you can see, as it is
now. Every number opens the list behind it." It counts only what you may see, and each number is a link to the list of
exactly the records it counted. Only **Resolved in the period** follows the time window; the other numbers show the
state of today.

![The Snapshot card on Home, with six groups: Assets 33 (3 servers, 12 endpoints, 4 applications, 14 other assets,
1 end-of-life server, 3 end-of-life endpoints, 9 never scanned, 5 endpoints not seen for 30 days); Open findings 200
by severity, with 15 known exploited, 110 past SLA and 84 Critical or High with no owner; Software 1; Fix progress;
Connected tools 1, none in error; and Advisories, 5 affecting your findings](../images/home-snapshot.png)

| Group | Numbers |
|---|---|
| **Assets** | **Servers**, **Endpoints**, **Applications**, **Other assets** (any other type, or none), **End-of-life servers**, **End-of-life endpoints**, **Never scanned**, **Endpoints not seen for 30 days** |
| **Open findings** | Open findings by severity (Critical to Info), **Known exploited (KEV)**, **Past SLA**, **Critical / High, no owner** |
| **Software** | **Software items**, **Affected by CVEs**, **With known exploited CVEs**, **Installed on assets** (installations on how many assets), **CVEs affecting it** (opens **Software › Vulnerabilities**) |
| **Fix progress** | **Open tickets** in issue trackers, **Active accepted risks**, **Expiring within 30 days**, **Resolved in the period** |
| **Connected tools** | **Enabled** (of all connectors), **In error** (last run failed). Shown only to people who may see the connectors |
| **Advisories** | **Affecting your findings**, **Of those, not reviewed**, **Watchlist matches not reviewed** |

The title of a group opens its page. The links use filters that the lists now offer too:

* Assets: **Never scanned**, **Asset type is not** (for **Other assets**), and **Last scanned on or after** and **Last
  scanned on or before**.
* **Intake › Connected tools**: **In error** opens the enabled connectors whose last run failed. The list says which
  filter is on ("Showing enabled connectors in state "error".") and **Show all** removes it.

## When there is no data

While you can see no assets and no findings, Home shows a **Get started** card with **Upload scan** (if you may upload
scans), **Set up a connector** (if you manage connectors) and **Add an organization**. If you expected data, check that
you have a role on the organizations or assets ([Owners and members](../assets/04-owners-and-members.md)).

<a name="my-work"></a>

## My tasks

**Workspace › My tasks** (called **My work** before 2.0.0) is each person's to-do list: the findings assigned to them,
the reviews they were asked for, and the accepted risks and controls *(new in 2.2.2)* that need their decision. For team
leads, **Waiting on others** lists the reviews they requested, **My team's queue** counts the open findings owned by
their groups (**Open team queue**), and **Shortcuts** include **Urgent findings without an owner** ([Introduction to
Findings](../findings/01-introduction.md)). *(Changed in 1.1.28)* The team queue counts what the **Group** filter
counts: the findings whose owner team is one of the groups, and those assigned to their members while no team owns them.
Being a member of an asset no longer makes a group its owner ([Owner and
group](../assets/04-owners-and-members.md#owner-and-group-whose-work-is-it)). *(new in 1.1.28)* **Unclaimed team work**
lists the open findings your teams own that nobody has taken yet; **Take it** assigns one to you, and the team stays its
owner team ([My tasks](../user-guide/01-first-steps.md#my-tasks)). *(new in 2.1.0)* Retests are not listed here: when
you are asked for one, the alert bell says "Retest requested:" and the title of the finding, and the alert opens the
finding ([Retest a fix](../findings/02-statuses.md#retest-a-fix)). *(New in 2.2.2)* The tab **Controls** lists the
controls that wait for your approval (**Decide on control**) or, *new in 2.2.3*, for you to confirm as the owner of the
finding (**Confirm control**). It also lists those that end within 30 days (**Extend control**): you asked for them, or
you confirmed or approved them and may ask for them again.

## Related

* [Statistics](02-insights.md)
* [Dashboards](03-dashboards.md)
* [SLAs and prioritization](../administration/03-slas-and-prioritization.md): risk bands and SLA dates.
* [Business context](../assets/06-business-context.md): what raises a finding's priority.
* [Controls](../findings/09-controls.md): what lowers its risk until it is fixed.
