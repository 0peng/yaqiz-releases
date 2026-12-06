# Dashboards

[Documentation](../README.md) › [Metrics & Reports](README.md)

**Overview › Dashboards** shows dashboards built from widgets: count tiles, charts, tables and text. Yaqiz ships five
starter dashboards, and you can build your own. This page explains how to choose and copy a dashboard, the
**Endpoints** dashboard *(new in 1.1.15)*, the **Ownership** dashboard *(new in 1.1.20)*, how to add and configure
widgets, the data models and groupings, the **Owner group** and **Owner** groupings *(new in 1.1.20)*, **Count** with
**Distinct assets** *(new in 1.1.15)*, the **Filters (JSON)** box, the **Table** widget *(new in 1.1.20)*, the **Top
records** widget with **Color** and **Large numbers** *(new in 1.1.13)*, the **Age range** grouping *(new in 1.1.14)*,
and what a click on a widget opens.
The starter dashboard for end-of-life servers has its own page: [End of life dashboard](04-end-of-life-dashboard.md).

![The Default Dashboard with count tiles and charts](../user-guide/images/06-dashboard.png)

## Choose a dashboard

Pick a dashboard from the drop-down list in the page title. Your own dashboards come first; ★ marks your default.
The starter dashboards are listed by their names *(new in 1.1.17; before, each had **(template)** after its name)*:

| Starter dashboard | Shows |
|---|---|
| **Default Dashboard** | Headline counts, findings by severity, risk, tool and month, best and worst graded assets |
| **Risk & Exploitability** | Urgent and Needs Action findings, known exploited, EPSS, top CWEs, categories |
| **End of life (EOS/EOL)** | End-of-life servers and their findings *(new in 1.1.13; every finding on them, new in 1.1.14)* |
| **Endpoints** | Vulnerabilities from the endpoint perspective *(new in 1.1.15)*: [below](#the-endpoints-dashboard) |
| **Ownership** | Open findings under each group and each person, by severity *(new in 1.1.20)*: [below](#the-ownership-dashboard) |

Everyone sees the starter dashboards. Only superusers can change them: they see **Customize**, everyone else sees
**Customize a copy**, which creates "*name* (my copy)" and opens it in edit mode. A missing starter dashboard is
created when Yaqiz starts; dashboards that you made are never changed by an upgrade. Dashboards that you create are
yours: other users do not see them.

The dashboard menu (⋮) offers **New dashboard**, **Duplicate**, **Set as my default** and **Delete** (your own
dashboards only). The round-arrow button refreshes every widget; widgets keep their data for a minute.

## The Endpoints dashboard

*(new in 1.1.15)* **Endpoints**: "Vulnerabilities from the endpoint perspective: the most vulnerable
endpoints, the most widespread vulnerabilities, endpoints not seen recently." It counts the assets of type
**Endpoint** ([Endpoints](../assets/08-endpoints.md)) and their open findings. The **Dashboard** button on **Inventory ›
Endpoints** opens it.

| Widget | Counts | A click opens |
|---|---|---|
| **Endpoints** | Endpoints | The endpoints |
| **Endpoints with open Critical/High findings** | Endpoints with at least one open Critical or High finding | Those endpoints |
| **Open findings on endpoints** | Open findings | The open findings on endpoints |
| **Endpoints not seen in 30 days** | Endpoints not reported for 30 days, or never | Those endpoints |
| **Endpoints on an end-of-life operating system** | Endpoints whose operating system is past its end of support | Those endpoints |
| **Open findings on endpoints by severity** (donut) | Open findings by severity | The findings of a severity |
| **Most vulnerable endpoints (top 10)** (stacked bar) | Open findings per endpoint, split by severity | The open findings of that endpoint |
| **Most widespread vulnerabilities across endpoints (endpoints affected)** | Per finding title, the endpoints that have it (**Count**: **Distinct assets**), top 10 | The findings with that title |
| **Endpoints by operating system**, **Endpoints by department** | Endpoints per operating system and per department, top 15 | The endpoints of that group |
| **Endpoints not seen in 30 days (longest first)** (top records) | Up to 25 endpoints, ranked by `last_seen`, oldest first | The endpoint |

![The Endpoints dashboard: tiles Endpoints 7, Endpoints with open Critical/High findings 6, Open findings on
endpoints 19, Endpoints not seen in 30 days 3 and Endpoints on an end-of-life operating system 2; the donut by
severity; the stacked bars of the most vulnerable endpoints; and the most widespread vulnerabilities across endpoints,
led by a Google Chrome vulnerability on 5 endpoints](../images/dashboard-endpoints.png)

The upgrade to 1.1.15 adds it, and like the other starters it is not changed by later upgrades: **Customize a copy** to
change it.

## The Ownership dashboard

*(new in 1.1.20)* **Ownership**: "Open findings under each group and each person, by severity: who owns what is
open." It answers how many vulnerabilities are open under each team and each person, with a row per group or person
and a column per severity. A group or person owns a finding as the **Group** and **Owner** filters of the Insights pages
decide ([Owner and group](../assets/04-owners-and-members.md#owner-and-group-whose-work-is-it)).

| Widget | Counts | A click opens |
|---|---|---|
| **My open findings** | Your own open findings (`owned_by` `me`: whoever looks at the dashboard) | Those findings |
| **My open Critical and High** | The same, Critical and High only | Those findings |
| **Unassigned Critical and High** | Open Critical and High findings nobody is assigned to | Those findings |
| **Open findings past their SLA** | Open findings past their SLA due date | Those findings |
| **Open findings by owner group** (table) | Open findings per group, a column per severity | The findings of a cell or a row |
| **Open findings by owner** (table) | Open findings per person, a column per severity, the 25 largest rows | The findings of a cell or a row |
| **Past their SLA by owner group**, **Past their SLA by owner** (tables) | Open findings past their SLA per group and per person, by severity | The findings of a cell or a row |
| **Open findings by age, per owner group** (table) | Open findings per group, a column per age range | The findings of a cell or a row |

![The Ownership dashboard: tiles My open findings 0, My open Critical and High 0, Unassigned Critical and High 101
and Open findings past their SLA 92; below them the table of open findings by owner group, with a column per severity
and a Total column: AppSec Team 42 Critical, 68 High, 53 Medium, 14 Low, 4 Info, 181 in total; Platform Engineering 29
in total; and the All findings row, 181](../images/dashboard-ownership.png)

* A finding owned by two groups counts in both rows, so the rows can add up to more than the **All findings** row. In
  the sample data, AppSec Team is a member of every organization and owns all 181 open findings, and Platform
  Engineering owns 29 of them: the rows add up to 210, the total is 181. The table says so under it.
* Open findings nobody owns are in a last row, **No group** or **No owner**. That row has no link: the findings list
  has no filter for "owned by nobody".
* Every user sees the dashboard with only the findings they may see, and **My open findings** counts the findings of
  whoever looks at it.

Like the other starters, it is added at the first start after the upgrade and is not changed by later upgrades:
**Customize a copy** to change it, for example to add `"organization": "2"` to the filters of every table.

## Build a dashboard

1. Open a dashboard and click **Customize a copy**, or choose **New dashboard** in the menu (⋮), enter a **Name** and
   click **Create**.
2. Click **Customize** if the dashboard is not in edit mode yet, then **Add widget**.
3. Enter a **Title**, choose the **Widget type** and the **Data model**, and fill in the settings of the type (below).
4. Narrow the data in **Filters (JSON, same keys as the list pages)** ([below](#filters-json)).
5. Click **Save widget**. Drag widgets by their title and resize them from the corner.
6. Click **Save**. **Cancel** drops the changes.

A dashboard holds at most 100 widgets. In edit mode, the widget menu (⋮) also offers **Configure** and **Remove**.

## Widget types

| **Widget type** | Settings | Shows |
|---|---|---|
| **Count tile** | **Unit label**, **Color** | One number |
| **Pie**, **Donut**, **Bar**, **Horizontal bar**, **Stacked bar**, **Line**, **Area**, **Radar** | Below | A chart |
| **Table** *(new in 1.1.20)* | **Rows**, **Columns**, **Limit**, **Count** | A table of counts with totals: [below](#table) |
| **Top records** | **Rank by**, **Order**, **Limit**, **Color**, **Large numbers** | A ranked table |
| **Text** | **Text** | Your own text; no data |

## Data models

The **Data model** decides what a widget counts and which filter keys it takes: `finding`, `asset`, `engagement` or
`test`. **Top records** ranks `asset`, `finding` or `engagement`.

## Charts: Group by, series and limits

**Group by** lists the groupings of the data model:

| Data model | **Group by** |
|---|---|
| `finding` | **Severity**, **Risk**, **Status**, **Tool**, **Category**, **Tool category**, **Asset**, … |
| `asset` | **Organization**, **Business criticality**, **Grade**, **Platform**, **Lifecycle**, **Origin**, … |
| `engagement` | **Status**, **Engagement type**, **Asset**, **Organization**, **Created**, **Target start** |
| `test` | **Tool**, **Tool category**, **Asset**, **Environment**, **Created** |

* Findings also group by **Organization**, **Engagement**, **CWE**, **Component**, **Assignee**, **Reachability**,
  **Known exploited (KEV)**, **Exploit maturity**, **Environment**, **Tags**, **Business criticality**, **Date
  discovered**, **Created** and **Mitigated**.
* **Category** groups findings by vulnerability category (Windows OS, Web, Application, …); **Tool category** groups
  them by the category of the tool (SAST, Infrastructure, …). Both since 1.1.12.
* **Age range** *(new in 1.1.14)* groups findings by the age ranges of the aging methodology, in range order (by
  default 0–30 days to Over 365 days). It covers the findings the filters select, so add `{"is_open": "true"}` for the
  open backlog. As **Split series by** it stacks another grouping by age range
  ([Vulnerability aging](07-vulnerability-aging.md#dashboards-and-reports-age-range)).
* *(new in 1.1.15)* Findings also group by **Asset type** (Server, Endpoint …), **Title** and **Vulnerability ID
  (CVE)**: with **Count** **Distinct assets**, **Title** answers "on how many endpoints is each vulnerability?".
* *(new in 1.1.20)* Findings also group by **Owner group** and **Owner**, with the rules of the **Group** and **Owner**
  filters of the Insights pages ([Owner and group](../assets/04-owners-and-members.md#owner-and-group-whose-work-is-it)):
  * a group owns the findings whose **Owner team** it is, those assigned to one of its members, and those on assets
    where it is a member, on the asset or on its organization;
  * a person owns the findings assigned to them and everything their groups own.

  A finding owned by two groups counts under both, so the groups can add up to more than the findings. Findings nobody
  owns form the last group, **No group** or **No owner**. These two can only be the **Group by** (the rows of a
  table), not the **Split series by**, and they count findings or distinct assets.
* Assets also group by **Asset type**, **Department** *(new in 1.1.15)* and **Created** and, *(new in 1.1.13)*, by:
  * **Operating system version**: the end-of-support entry the asset matches, such as "Windows Server 2012 R2". The
    spellings "Windows Server 2012 R2 Standard" and "Windows Server 2012 R2 Datacenter" make one group. Assets that
    match no entry, or have no operating system, form the group "None".
  * **Operating system**: the exact text written on the asset, so each spelling is its own group.
  * **End of life**: "End of life" and "Not end of life".
* **Split series by** splits each group by a second field, for example **Organization** split by **Severity** in a
  **Stacked bar**. *(Fixed in 1.1.20)* Groups that share a name, such as engagements named "Nov" on several assets, add
  up in a split chart too; before, it showed the counts of one of them.
* **Time bucket (for date groupings)**: **Default (day)**, **Day**, **Week** or **Month**. Date groupings are shown in
  date order.
* **Limit** keeps the largest groups (for dates, the earliest); empty shows every group.
* **Count** *(new in 1.1.15)*, for findings in a chart or a count tile: **Findings** (the default) or **Distinct
  assets**, "each asset once, e.g. on how many endpoints a vulnerability is". A tile with **Distinct assets** counts
  the assets that have findings matching the filters. Another data model with **Distinct assets** is refused:
  "Counting distinct assets works for findings only."

Pick **Group by** again after changing the **Data model**; a grouping of another model is refused.

## Filters (JSON)

The box takes the same keys as the list pages, as one JSON object. All keys must hold; the values of one key are
alternatives:

```json
{"is_open": "true", "severity": "Critical,High", "organization": "2"}
```

* The editor flags a key the data model does not filter by, and **Save widget** stays disabled: "Unknown filter:
  severty. Use the filter keys of findings." A widget saved earlier with such a key shows the message instead of its
  number (since 1.1.12).
* A wrong value of a known key, such as `"severity": "Critcal"`, is saved, and the widget shows the error in red.
* Asset widgets take asset keys such as `{"end_of_life": "true"}` or `{"operating_system": "windows"}` *(new in
  1.1.13)*, and `{"on_end_of_life_server": "true"}` for the end-of-life servers with their applications *(new in
  1.1.14)*.
* *(new in 1.1.14)* Finding widgets take `{"asset_end_of_life": "true"}` for every finding on end-of-life servers and
  their applications, and `{"aged": "true"}` for the findings past the aging threshold of their severity.
* *(new in 1.1.15)* Finding and asset widgets take `{"asset_type": "endpoint"}` (or `server`, `application` …; the
  common words such as `workstation` work too). Asset widgets also take `department`, `department_exact`,
  `assigned_user`, `not_seen_past_days`, `last_seen_past_days` and `open_findings_severity`, for example
  `{"asset_type": "endpoint", "not_seen_past_days": "30"}`.

Every key, with more than 60 ready-made queries, is in [Filter queries](../support/02-filter-queries.md).

## Table

*(new in 1.1.20)* A **Table** widget shows counts as a table: a row per group and a column per value of another field,
for example a row per owner group and a column per severity. In the widget editor:

1. Choose **Table** as the **Widget type**. A new Table starts as open findings (`{"is_open": "true"}`) with **Rows**
   **Owner group** and **Columns** **Severity**.
2. **Rows** takes any **Group by** of the data model: **Owner group**, **Owner**, **Organization**, **Asset**, **Tool**,
   **Age range** …
3. **Columns** takes any other grouping except the dates, **Owner group** and **Owner**. **— (one count column)** gives
   a single count per row.
4. **Limit**: the rows shown, largest first; empty shows every row. The totals always count every record.
5. **Count**: **Findings** or **Distinct assets**, as for charts.

The table has a **Total** column and an **All findings** row (**All assets** … for other data models). The totals count
each record once: a finding with two tags is one finding in the **Total** of its row, and a finding owned by two groups
is one finding in the **All findings** row. Cells are shaded by size, so the largest numbers stand out, and empty cells
show a grey 0. With many rows, the table scrolls under its header and totals.

A table of findings links its numbers to the findings list, with the widget's filters: a cell opens the findings of its
row and column, a row total those of its row, and the grand total (bottom right) all the findings of the widget. The
column totals of the bottom row do not link. A row has no link when the list cannot select
exactly it: the **No group** and **No owner** rows, or the rows of an owner grouping whose widget filters already name
an owner of that kind (`owned_by_group` for **Owner group**, `owned_by` for **Owner**). On an Insights page, the
page's filters narrow the table and its links.

**Download CSV** (in the widget menu ⋮) gives the same table, with the **Total** column and the totals row.

Other tables that answer common questions:

| Question | **Data model**, **Rows** × **Columns**, filters |
|---|---|
| Open findings per team, by severity | `finding`, **Owner group** × **Severity**, `{"is_open": "true"}` |
| Open findings per person, by severity | `finding`, **Owner** × **Severity**, `{"is_open": "true"}` |
| Overdue work per team | `finding`, **Owner group** × **Severity**, `{"is_open": "true", "outside_of_sla": "true"}` |
| Age of each team's backlog | `finding`, **Owner group** × **Age range**, `{"is_open": "true"}` |
| Assets with Critical or High findings per team | `finding`, **Owner group** × —, **Count** **Distinct assets**, `{"is_open": "true", "severity": "Critical,High"}` |
| Open findings per organization, by severity | `finding`, **Organization** × **Severity**, `{"is_open": "true"}` |
| Open findings per tool, by status | `finding`, **Tool** × **Status** |

## Top records

A **Top records** widget ranks records:

| **Data model** | **Rank by** |
|---|---|
| `asset` | `numeric_grade`, `open_findings`, `user_records`, `revenue`, `end_of_support_date` *(new in 1.1.13)*, `last_seen` *(new in 1.1.15)* |
| `finding` | `priority`, `risk_score`, `epss_score`, `cvssv3_score` |
| `engagement` | `open` (open findings) |

* **Order**: **Highest first** or **Lowest first**. Records without a value come last in both orders.
* **Limit**: the rows shown, 1 to 100 (10 by default).
* Asset rows show the organization and, when known, the operating system. Ranked by `end_of_support_date`, the value
  is the date, in red for an end-of-life asset. Ranked by `last_seen` *(new in 1.1.15)*, **Lowest first** puts the
  assets not seen for the longest first; assets never seen come last.

*(new in 1.1.13)* **Color** and **Large numbers** make a ranked table read like the count tiles next to it. **Color**
takes the colors of count tiles (`critical`, `high`, `medium`, `low`, `green`, `red`, `amber`, `blue`); **Large
numbers** (**Show the values as big numbers**) shows the values in large type. Finding rows show their risk band
instead of a value, so these two options matter for asset and engagement rankings.

![Two count tiles next to a Top records widget with large orange numbers](../images/dashboard-top-records-large.png)

## What a click opens

* A **count tile** of findings, assets or engagements opens the list with the widget's own filters.
* A bar, point or slice of a **finding** chart opens the findings of that group, with the widget's filters. A bar of
  an **Age range** chart opens the findings of that range *(new in 1.1.14)*. A bar of an **Asset type**, **Title** or
  **Vulnerability ID (CVE)** chart opens the findings of that asset type, with exactly that title, or with exactly that
  vulnerability ID *(new in 1.1.15)*.
* *(new in 1.1.13)* A bar or slice of an **asset** chart opens the matching assets when grouped by **Organization**,
  **End of life**, **Operating system version**, **Operating system**, **Business criticality**, **Grade**, and *(new in
  1.1.15)* **Asset type** or **Department**. Other asset groupings do not link.
* *(new in 1.1.20)* A cell of a **Table** of findings opens the findings of its row and column, a row total those of
  its row, and the grand total all the findings of the widget. A bar of an **Owner group** or **Owner** chart opens the
  findings that group or person owns (`owned_by_group=…` or `owned_by=…`).
* A row of **Top records** opens the asset, finding or engagement.

The widget menu (⋮) offers **Refresh**, and **Download CSV** for charts and tables.

## Related

* [End of life dashboard](04-end-of-life-dashboard.md)
* [Insights](02-insights.md)
* [Reports and schedules](05-reports-and-schedules.md): the same data in a document.
* [Filter queries](../support/02-filter-queries.md#5-dashboard-widgets): widget settings and keys in detail.
