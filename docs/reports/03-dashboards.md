# Dashboards

[Documentation](../README.md) › [Metrics & Reports](README.md)

**Overview › Dashboards** shows dashboards built from widgets: count tiles, charts, ranked tables and text. Yaqiz
ships three starter dashboards, and you can build your own. This page explains how to choose and copy a dashboard,
how to add and configure widgets, the data models and groupings, the **Filters (JSON)** box, the **Top records**
widget with **Color** and **Large numbers** *(new in 1.1.13)*, the **Age range** grouping *(new in 1.1.14)*, and what
a click on a widget opens. The starter
dashboard for end-of-life servers has its own page: [End of life dashboard](04-end-of-life-dashboard.md).

![The Default Dashboard with count tiles and charts](../user-guide/images/06-dashboard.png)

## Choose a dashboard

Pick a dashboard from the drop-down list in the page title. Your own dashboards come first; ★ marks your default.
Starter dashboards are marked **(template)**:

| Starter dashboard | Shows |
|---|---|
| **Default Dashboard** | Headline counts, findings by severity, risk, tool and month, best and worst graded assets |
| **Risk & Exploitability** | Urgent and Needs Action findings, known exploited, EPSS, top CWEs, categories |
| **End of life (EOS/EOL)** | End-of-life servers and their findings *(new in 1.1.13; every finding on them, new in 1.1.14)* |

Everyone sees the starter dashboards. Only superusers can change them: they see **Customize**, everyone else sees
**Customize a copy**, which creates "*name* (my copy)" and opens it in edit mode. A missing starter dashboard is
created when Yaqiz starts; dashboards that you made are never changed by an upgrade. Dashboards that you create are
yours: other users do not see them.

The dashboard menu (⋮) offers **New dashboard**, **Duplicate**, **Set as my default** and **Delete** (your own
dashboards only). The round-arrow button refreshes every widget; widgets keep their data for a minute.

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
* Assets also group by **Asset type** and **Created** and, *(new in 1.1.13)*, by:
  * **Operating system version**: the end-of-support entry the asset matches, such as "Windows Server 2012 R2". The
    spellings "Windows Server 2012 R2 Standard" and "Windows Server 2012 R2 Datacenter" make one group. Assets that
    match no entry, or have no operating system, form the group "None".
  * **Operating system**: the exact text written on the asset, so each spelling is its own group.
  * **End of life**: "End of life" and "Not end of life".
* **Split series by** splits each group by a second field, for example **Organization** split by **Severity** in a
  **Stacked bar**.
* **Time bucket (for date groupings)**: **Default (day)**, **Day**, **Week** or **Month**. Date groupings are shown in
  date order.
* **Limit** keeps the largest groups (for dates, the earliest); empty shows every group.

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

Every key, with more than 60 ready-made queries, is in [Filter queries](../support/02-filter-queries.md).

## Top records

A **Top records** widget ranks records:

| **Data model** | **Rank by** |
|---|---|
| `asset` | `numeric_grade`, `open_findings`, `user_records`, `revenue`, `end_of_support_date` *(new in 1.1.13)* |
| `finding` | `priority`, `risk_score`, `epss_score`, `cvssv3_score` |
| `engagement` | `open` (open findings) |

* **Order**: **Highest first** or **Lowest first**. Records without a value come last in both orders.
* **Limit**: the rows shown, 1 to 100 (10 by default).
* Asset rows show the organization and, when known, the operating system. Ranked by `end_of_support_date`, the value
  is the date, in red for an end-of-life asset.

*(new in 1.1.13)* **Color** and **Large numbers** make a ranked table read like the count tiles next to it. **Color**
takes the colors of count tiles (`critical`, `high`, `medium`, `low`, `green`, `red`, `amber`, `blue`); **Large
numbers** (**Show the values as big numbers**) shows the values in large type. Finding rows show their risk band
instead of a value, so these two options matter for asset and engagement rankings.

![Two count tiles next to a Top records widget with large orange numbers](../images/dashboard-top-records-large.png)

## What a click opens

* A **count tile** of findings, assets or engagements opens the list with the widget's own filters.
* A bar, point or slice of a **finding** chart opens the findings of that group, with the widget's filters. A bar of
  an **Age range** chart opens the findings of that range *(new in 1.1.14)*.
* *(new in 1.1.13)* A bar or slice of an **asset** chart opens the matching assets when grouped by **Organization**,
  **End of life**, **Operating system version**, **Operating system**, **Business criticality** or **Grade**. Other
  asset groupings do not link.
* A row of **Top records** opens the asset, finding or engagement.

The widget menu (⋮) offers **Refresh**, and **Download CSV** for charts.

## Related

* [End of life dashboard](04-end-of-life-dashboard.md)
* [Insights](02-insights.md)
* [Reports and schedules](05-reports-and-schedules.md): the same data in a document.
* [Filter queries](../support/02-filter-queries.md#5-dashboard-widgets): widget settings and keys in detail.
