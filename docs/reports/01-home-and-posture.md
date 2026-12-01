# Home and the Posture Score

[Documentation](../README.md) › [Metrics & Reports](README.md)

**Overview › Home**, the Command Center, is the first page after sign-in. It shows how findings flow from your tools
to remediation, a Posture Score out of 1000, and tiles that open the work behind each number. This page explains the
time window, the score and its five parts, the flow card and the tiles. For standard questions over a longer period,
use [Insights](02-insights.md); to build your own view, use [Dashboards](03-dashboards.md).

![Home with the sidebar, the top bar and the Command Center](../user-guide/images/01-home.png)

## Time window

Choose the window at the top right: **7d**, **30d**, **90d** or **1y**. Your choice is kept in this browser. The
window applies to what happened in it: findings processed and resolved, assets scanned, top sources and the
**Automation health** part of the score. Counts of open findings show the state of today. Every number counts the
organizations and assets you may see, and every number and bar opens the findings or assets it counted.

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
| **Automation health** | 150 | How much triage is done by rules rather than by hand, in the window |

* A part marked *(neutral)* has no data of its own yet, and unknown does not count as good. A neutral **SLA posture**
  or **Exploit pressure** earns the same share of its points as **Coverage confidence**, and a neutral **Automation
  health** earns half of its points. Scanning one asset out of ten and finding nothing does not score better than
  scanning them all and finding issues.
* **No score yet**: as long as none of the assets you can see has been scanned, the card says this instead of a
  score, and offers **Import findings** and **Connect a scanner**. Nothing found is not the same as secure.
* The tile **Weakest posture area** names the part whose improvement raises the score most.

## Flow

The **Flow** card follows the findings of the window:

* **Processed**: findings created in the window, by imports, connectors or by hand, compared with the window
  before.
* **Unique after dedupe**: the processed findings that are not duplicates, and how many matched existing findings
  ([Duplicates](../findings/03-duplicates.md)).
* **Ready to work**: open findings rated Urgent or Needs Action.
* **Resolved**: findings closed as fixed in the window, with the median days to remediate.

Below are **Top sources** (findings per tool) and **Open by risk**.

## Tiles

| Tile | Counts |
|---|---|
| **Needs attention** | Open past-SLA Critical and High findings, and open known exploited findings |
| **Active findings** | Open findings, by severity |
| **Vulnerable assets** | Assets with at least one open finding, and how many were never scanned |
| **In progress** | Open findings under review or with a ticket |
| **Assets scanned** | Assets scanned in the window |
| **Accepted risk** | Active risk acceptances that accept the risk, and how many expire within 30 days |
| **Mitigated with controls** | Active risk acceptances with the decision Mitigate |
| **Weakest posture area** | The part of the Posture Score whose improvement raises the score most |

End-of-life findings *(new in 1.1.13)* count in these tiles like any other finding. To see end-of-life servers, open
the [End of life dashboard](04-end-of-life-dashboard.md).

## When there is no data

While you can see no assets and no findings, Home shows a **Get started** card with **Add findings** (if you may import
scans), **Set up a connector** (if you manage connectors) and **Add an organization**. If you expected data, check that
you have a role on the organizations or assets ([Owners and members](../assets/04-owners-and-members.md)).

## My Work

**Overview › My Work** is each person's to-do list: the findings assigned to them, the reviews they were asked for and
the risk acceptances that need their decision. For team leads, **Waiting on others** lists the reviews they requested,
**My team's queue** counts the open findings owned by their groups (**Open team queue**), and **Shortcuts** include
**Unassigned urgent findings** ([Introduction to Findings](../findings/01-introduction.md)).

## Related

* [Insights](02-insights.md)
* [Dashboards](03-dashboards.md)
* [SLAs and prioritization](../administration/03-slas-and-prioritization.md): risk bands and SLA dates.
* [Business context](../assets/06-business-context.md): what raises a finding's priority.
