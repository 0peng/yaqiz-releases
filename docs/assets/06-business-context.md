# Business context

[Documentation](../README.md) › [Model Your Assets](README.md)

The same vulnerability matters more on a payment gateway open to the internet than on an internal test server.
Yaqiz weighs every finding by the business context of its asset: how critical it is, how much data and revenue
depend on it, and who can reach it. This page explains these fields, the **Needs Attention** list of assets that
miss them, the **Priority drivers** card that shows their effect, and the asset grade. How priorities and SLA dates are
calculated is described in [SLAs and prioritization](../administration/03-slas-and-prioritization.md).

## The fields

They are in the **Business context** card of the asset form ([Organizations and assets](01-introduction.md)):

| Field | What to enter | Effect on priority |
|---|---|---|
| **Business criticality** | **Very High** down to **Very Low**, or **None** | Raises or lowers it |
| **User records** | The user records the asset stores or processes | Its share of the organization's total |
| **Annual revenue (USD)** | The revenue that depends on the asset | Its share of the organization's total |
| **Internet accessible** | On when it can be reached from the internet | Raises it when on |
| **External audience** | On when customers or partners use it | Raises it when on |
| **Regulations** | For example PCI DSS | None: recorded only |

The regulations to choose from are kept under **Settings › Data Model › Regulations**.

* Changing any of them rescores the asset's findings. For user records and revenue, the other assets of the
  organization are rescored too, because the shares change.
* To set them for many assets at once, use **Bulk edit…** (criticality and exposure) or a change plan (all of them)
  ([Hierarchy and change plans](02-hierarchy-and-change-plans.md)).
* The asset list filters by **Business criticality**, **Internet accessible**, **External audience** and **Missing
  priority data**.

## Needs Attention: assets with missing context

When **Business criticality**, **User records** or **Annual revenue (USD)** is not set, the asset's findings are
scored as if that field had no weight. The asset page then warns "Prioritization is using incomplete business
context" with a **Fill in now** link, and the asset list marks the row **incomplete**.

**Inventory › Assets › Needs Attention** (page **Assets needing attention**) lists every asset you can see that misses
one of the three fields, with a **Missing** column.

1. Click a row, or its **Fill in** button.
2. In the **Business context** dialog, fill in the fields marked **missing**, and check **Internet accessible** and
   **External audience**.
3. Click **Save**. Yaqiz rescores the asset's findings. The asset leaves the list once all three fields are set.

The **Needs attention** tile on Home is something else: it counts urgent findings
([Home and the Posture Score](../reports/01-home-and-posture.md)).

## Priority drivers

The **Priority drivers** card on the asset's **Overview** shows, for each field, its value and its **Effect on
priority**. The engine and its maximum priority are named at the top, and the SLA days per severity at the bottom.

| Factor | Effect shown |
|---|---|
| **Business criticality** | A factor, from × 0.75 (**Very Low**) to × 1.25 (**Very High**) |
| **User records** | The asset's share of the user records of its organization, in percent |
| **Revenue** | The asset's share of the revenue of its organization, in percent |
| **External audience** | **+35%** when on |
| **Internet accessible** | **+65%** when on |

**High** shows × 1.13, **Medium** and **None** × 1.00, **Low** × 0.88. A missing field shows **Missing**, and the
card offers **Complete business context**. How much each factor counts in the end also depends on the asset's
prioritization engine ([SLAs and prioritization](../administration/03-slas-and-prioritization.md)).

## Grades

Each asset has a grade from **A** to **F** that summarizes its open findings. It appears in the asset list, the
hierarchy, the asset page (**Posture**), Insights, dashboards and reports.

* The score starts at 100. The most severe open finding caps it: Critical at 40, High at 60, Medium at 80, Low at 95.
  Every further open finding takes off a few points (Critical more than Low), less and less as the backlog grows.
* Only open findings count: risk-accepted, false positive, out-of-scope, duplicate and closed findings do not.
* The letter follows the **Grade thresholds** under **Settings › System Settings › SLA & grading**: by default **A**
  from 90, **B** from 80, **C** from 70, **D** from 60, and **F** below. An administrator can also count only verified
  findings.
* **Not graded** (shown as —): an asset that has never been scanned has no grade. It is not shown as an A, and the
  grade filters do not match it. Since 1.1.12.

The grade changes after an import, when findings are triaged, and when the end-of-life check adds or closes a finding
*(new in 1.1.13)*.

## Related

* [SLAs and prioritization](../administration/03-slas-and-prioritization.md)
* [Organizations and assets](01-introduction.md)
* [Operating system and end of life](05-operating-system-and-end-of-life.md)
* [Insights](../reports/02-insights.md): the **Priority** page shows where risk concentrates.
