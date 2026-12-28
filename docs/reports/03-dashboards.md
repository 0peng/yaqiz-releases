# Dashboards

[Documentation](../README.md) › [Metrics & Reports](README.md)

**Workspace › Dashboards** shows dashboards built from widgets: count tiles, charts, tables and text. Yaqiz ships eight
starter dashboards, and you can build your own. This page explains how to choose and copy a dashboard, the
**Endpoints** dashboard *(new in 1.1.15)*, the **Ownership** dashboard *(new in 1.1.20)*, the **Servers**, **Software**
and **Application vulnerabilities** dashboards *(new in 1.1.23)*, how to add and configure widgets, the data models and
groupings, the **Software** data model and the **Operating system family** grouping *(new in 1.1.23)*, the **Owner
group** and **Owner** groupings *(new in 1.1.20)*, **Count** with **Distinct assets** *(new in 1.1.15)*, the **Filters
(JSON)** box with its examples and keys *(new in 1.1.23)*, the **Table** widget *(new in 1.1.20)*, the **Top records**
widget with **Color** and **Large numbers** *(new in 1.1.13)*, the **Age range** grouping *(new in 1.1.14)*, and what a
click on a widget opens.
The starter dashboard for end-of-life servers has its own page: [End of life dashboard](04-end-of-life-dashboard.md).

![The Default Dashboard with count tiles and charts](../user-guide/images/06-dashboard.png)

## Choose a dashboard

Pick a dashboard from the drop-down list in the page title. Your own dashboards come first; ★ marks your default.
The starter dashboards are listed by their names *(new in 1.1.17; before, each had **(template)** after its name)*:

| Starter dashboard | Shows |
|---|---|
| **Default Dashboard** | Headline counts, findings by severity, risk, tool and month, best and worst graded assets |
| **Risk & Exploitability** | Urgent and Needs action findings, known exploited, EPSS, top CWEs, categories |
| **End of life (EOS/EOL)** | End-of-life servers and their findings *(new in 1.1.13; every finding on them, new in 1.1.14)* |
| **Endpoints** | Vulnerabilities from the endpoint perspective *(new in 1.1.15)*: [below](#the-endpoints-dashboard) |
| **Ownership** | Open findings under each group and each person, by severity *(new in 1.1.20)*: [below](#the-ownership-dashboard) |
| **Servers** | Windows and Unix/Linux servers, their open findings, end of life and end of support, the most vulnerable servers *(new in 1.1.23)*: [below](#the-servers-dashboard) |
| **Software** | The software inventory: what CVEs affect, the vendors and products with the most CVEs, the findings of the software check *(new in 1.1.23)*: [below](#the-software-dashboard) |
| **Application vulnerabilities** | Findings on applications and from application-security tools *(new in 1.1.23)*: [below](#the-application-vulnerabilities-dashboard) |

*(new in 1.1.23)* **Default Dashboard** opens first; the other starter dashboards follow by name. Everyone sees the
starter dashboards. Only superusers can change them: they see **Customize**, everyone else sees **Customize a copy**,
which creates "*name* (my copy)" and opens it in edit mode. A missing starter dashboard is created when Yaqiz starts;
dashboards that you made are never changed by an upgrade. Dashboards that you create are yours: other users do not see
them.

*(1.1.29)* The upgrade gives the widgets of **Default Dashboard** and **Risk & Exploitability** the new words where a
widget's title is still as shipped: **Active Engagements** became **Active Assessments**, **Active Critical Findings**
(and High, Medium, Low) became **Open Critical Findings** …, **Top 10 Graded Assets** and **Bottom 10 Graded Assets**
became **Healthiest 10 Assets** and **Least Healthy 10 Assets**, and **Mitigated per Week** became **Fixed per Week**.
A widget a superuser renamed, and your copies, keep their titles. *(1.1.30)* The upgrade gives the two asset tables of
**Default Dashboard** their earlier titles back, **Top 10 Graded Assets** and **Bottom 10 Graded Assets**, where their
titles are still as 1.1.29 shipped them.

The dashboard menu (⋮) offers **New dashboard** and **Duplicate** and, on your own dashboards only, **Set as my
default** *(only there since 1.1.19)* and **Delete**. The round-arrow button refreshes every widget; widgets keep their
data for a minute.

*(Changed in 1.1.21)* While Yaqiz is view only, for want of a valid license, **Customize**, **Customize a copy** and
the menu (⋮) are not shown, and widgets offer no **Download CSV**
([View only](../administration/05-license.md#view-only)).

## The Endpoints dashboard

*(new in 1.1.15)* **Endpoints**: "Vulnerabilities from the endpoint perspective: the most vulnerable
endpoints, the most widespread vulnerabilities, endpoints not seen recently." It counts the assets of type
**Endpoint** ([Endpoints](../assets/08-endpoints.md)) and their open findings. The **Dashboard** button on **Scope ›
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

*(new in 1.1.20)* **Ownership**: "Open findings under each group and each person, by severity: who owns what is open."
It answers how many vulnerabilities are open under each team and each person, with a row per group or person and a
column per severity. A group or person owns a finding as the **Group** and **Owner** filters of the Statistics pages
decide ([Owner and group](../assets/04-owners-and-members.md#owner-and-group-whose-work-is-it)). *(Changed in 1.1.28)* A
finding is in the rows of its owner team and its assignee only; a group also counts the findings assigned to its members
while no team owns them. Being a member of the asset is not enough: a finding with neither owner is in the last row.
Vulnerability routing gives new findings their owner team or assignee by category
([Vulnerability routing](../administration/10-vulnerability-routing.md)).

| Widget | Counts | A click opens |
|---|---|---|
| **My open findings** | Your own open findings (`owned_by` `me`: whoever looks at the dashboard) | Those findings |
| **My open Critical and High** | The same, Critical and High only | Those findings |
| **No owner — Critical and High** | Open Critical and High findings with no owner team and no assignee (`has_owner` `false`) | Those findings |
| **Open findings past their SLA** | Open findings past their SLA due date | Those findings |
| **Open findings by owner group** (table) | Open findings per group, a column per severity | The findings of a cell or a row |
| **Open findings by owner** (table) | Open findings per person, a column per severity, the 25 largest rows | The findings of a cell or a row |
| **Past their SLA by owner group**, **Past their SLA by owner** (tables) | Open findings past their SLA per group and per person, by severity | The findings of a cell or a row |
| **Open findings by age, per owner group** (table) | Open findings per group, a column per age range | The findings of a cell or a row |
| **Assets without a server owner**, **Databases without a database owner**, **Applications without an application owner** *(new in 1.1.28)* | Assets where that owner is expected and nobody who can serve the asset holds it: "No owner, or one who cannot see the asset" (`missing_owner`) | Those assets |
| **Open vulnerabilities with no owner** *(new in 1.1.28)* | Open findings with no owner team and no assignee (`has_owner` `false`) | Those findings |

![The Ownership dashboard: tiles My open findings 33, My open Critical and High 33, No owner — Critical and High 84
and Open findings past their SLA 108; below them the table of open findings by owner group, with a column per severity
and a Total column: AppSec Team 12 in total, Cloud Team 6, Platform Engineering 6, No group 188 (41 Critical, 76
High, 54 Medium, 14 Low, 3 Info); and the All findings row, 200](../images/dashboard-ownership.png)

* A finding owned by two groups counts in both rows, so the rows can add up to more than the **All findings** row.
  *(Changed in 1.1.28)* This happens when no team owns a finding and its assignee is a member of two groups. The table
  says so under it. A group does not own the findings that have another owner team, or an assignee outside the group
  while no team owns them.
* Open findings nobody owns are in a last row: **No group** in a table by owner group, **No person** in a table by
  owner. *(Changed in 1.1.28)* That row opens its findings (`owned_by_group=none`, `owned_by=none`).
* Every user sees the dashboard with only the findings they may see, and **My open findings** counts the findings of
  whoever looks at it.

Like the other starters, it is added at the first start after the upgrade and is not changed by later upgrades:
**Customize a copy** to change it, for example to add `"organization": "2"` to the filters of every table.

## The Servers dashboard

*(new in 1.1.23)* **Servers**: "Windows and Unix/Linux servers: their open findings, end of life and end of support,
and the most vulnerable servers." Every widget counts assets whose **Asset type** is **Server**, or the findings on
them (`"asset_type": "server"`). A server whose type is empty is not counted: give it the type with **Bulk edit…**
([End of life dashboard](04-end-of-life-dashboard.md#which-assets-count-as-servers-new-in-1123)).

![The Servers dashboard: tiles Windows servers 3, Unix/Linux servers 4, Servers with an unknown operating system 1,
Open findings on servers 45, End-of-life servers 3, Support ends in the next 90 days 1, Known exploited (KEV) on
servers 4 and Past their SLA on servers 29; the donut of open findings on servers by severity; the open findings by
operating system family, Windows and Unix/Linux, split by severity; and the most vulnerable Windows and Unix/Linux
servers](../images/dashboard-servers.png)

| Widget | Counts | A click opens |
|---|---|---|
| **Windows servers**, **Unix/Linux servers**, **Servers with an unknown operating system** | Servers by operating system family ([below](#charts-group-by-series-and-limits)) | Those servers |
| **Open findings on servers** | Open findings on servers | Those findings |
| **End-of-life servers** | Servers whose operating system is past its end of support | Those servers |
| **Support ends in the next 90 days** | Servers whose end of support is still to come, within 90 days | Those servers |
| **Known exploited (KEV) on servers**, **Past their SLA on servers** | Open findings on servers that are known exploited, or past their SLA due date | Those findings |
| **Open findings on servers by severity** (donut) | Open findings by severity | The findings of a severity |
| **Open findings by operating system family** (stacked bar) | Open findings per family (Windows, Unix/Linux, Other, Unknown), split by severity | The findings of a family and severity |
| **Most vulnerable Windows servers (top 10)**, **Most vulnerable Unix/Linux servers (top 10)** (stacked bars) | Open findings per server, split by severity | The open findings of that server |
| **Servers by operating system** | Servers per operating system, as written on the asset, top 15 | The servers of that operating system |
| **Past their SLA by operating system family** (stacked bar) | Open findings past their SLA per family, split by severity | Those findings |
| **Known exploited vulnerabilities on servers (servers affected)** | Per known exploited vulnerability, the servers that have it (**Count**: **Distinct assets**), top 10 | The findings with that title |
| **End-of-life servers (longest unsupported first)** (top records) | Up to 25 end-of-life servers, oldest end of support first | The server |
| **Servers whose support ends in the next 90 days** (top records) | Up to 25 servers, the soonest end of support first | The server |

## The Software dashboard

*(new in 1.1.23)* **Software**: "The software your organizations run: what CVEs affect, the vendors and products with
the most CVEs, and the findings of the software check." Its widgets use the **Software** data model
([below](#data-models)) and show only the software that the **Software** pages show you
([Software inventory](../assets/07-software-inventory.md)).

| Widget | Counts | A click opens |
|---|---|---|
| **Software** | Software items in the inventory | The Software list |
| **Affected by CVEs** | Software items that at least one CVE affects | Those items |
| **Known exploited (KEV)** | Software items affected by a known exploited CVE | Those items |
| **May be affected (version unknown)** | Software items whose version is not known, so a CVE may affect them | Those items |
| **Installations**, **Installations of affected software** | On how many assets the software, or the affected software, is installed | The installed software items |
| **CVEs affecting your software** | Each CVE that affects your software, once | **Software › Vulnerabilities** |
| **Open findings from the software check** | Open findings that the software check created | Those findings |
| **Affected software by worst severity** (donut) | Affected software items by the worst severity of their CVEs | The items of that severity |
| **Affected software by organization** (stacked bar) | Affected software items per organization, split by severity | The items of that organization |
| **Vendors with the most CVEs**, **Products with the most CVEs** | Distinct CVEs per vendor and per product, top 10 | The software of that vendor or product |
| **Most vulnerable software (most CVEs)** (top records) | The 10 software items with the most CVEs | The software item |
| **Most installed affected software** (top records) | The 10 affected software items installed on the most assets | The software item |
| **Software check findings by severity** (donut), **Assets with the most software check findings (top 10)** (stacked bar) | Open findings of the software check, by severity and per asset | Those findings |

The software check creates findings only when **Create findings from software matches** is on under **Settings › Risk
& matching › Software check** ([Software check](../administration/09-software-check.md)). Until then, the widgets of
software check findings stay at 0.

## The Application vulnerabilities dashboard

*(new in 1.1.23)* **Application vulnerabilities**: "Findings on applications and from application-security tools
(code, dependencies, web, secrets, infrastructure as code, containers): by tool category, severity and application."
A finding counts as an application finding when it is on an asset of type **Application**, or when it comes from an
application-security tool: SAST, SCA, DAST, API, Secrets, IaC, Container or Mobile (`"application_security": "true"`).

| Widget | Counts | A click opens |
|---|---|---|
| **Open application findings** | Open application findings | Those findings |
| **Critical and High**, **Known exploited (KEV)**, **Past their SLA**, **Fix available** | Open application findings that are Critical or High, known exploited, past their SLA due date, or have a fix | Those findings |
| **Secrets found**, **Vulnerable dependencies (SCA)** | Open application findings from Secrets tools and from SCA tools | Those findings |
| **Open findings by severity**, **Open findings by vulnerability category** (donuts) | Open application findings by severity and by vulnerability category | The findings of that group |
| **Open findings by tool category** (stacked bar) | Open application findings per tool category (SAST, SCA, DAST …), split by severity | The findings of that category |
| **Most vulnerable applications (top 10)** (stacked bar) | Open application findings per asset, split by severity | The findings of that asset |
| **Top CWEs**, **Open findings by tool** | Open application findings per CWE and per tool, top 10 | The findings of that CWE or tool |
| **Most widespread vulnerabilities (applications affected)** | Per finding title, the assets that have it (**Count**: **Distinct assets**), top 10 | The findings with that title |
| **Highest priority application findings** (top records) | The 10 open application findings with the highest priority | The finding |

Like the other starters, these three are added at the first start after the upgrade and are not changed by later
upgrades: **Customize a copy** to change one.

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

The **Data model** decides what a widget counts and which filter keys it takes: **Findings**, **Assets**,
**Assessments**, **Scans** or *(new in 1.1.23)* **Software**. **Top records** ranks **Assets**, **Findings**,
**Assessments** or **Software**. A widget stores the model by its API name: `finding`, `asset`, `assessment`, `scan` or
`software` ([A widget as stored](../support/02-filter-queries.md#a-widget-as-stored)). *(Changed in 2.0.0)* `/api/v2/`
calls the assessment and scan models `engagement` and `test`, the names the list showed before 1.1.29.

*(new in 1.1.23)* **Software** counts the items of the software inventory. Its widgets show only the software that the
**Software** pages show the viewer. On a Statistics page, the page's organization narrows them, and its asset filters
narrow them to the software installed on those assets.

## Charts: Group by, series and limits

**Group by** lists the groupings of the data model:

| Data model | **Group by** |
|---|---|
| **Findings** | **Severity**, **Risk**, **Status**, **Scanner**, **Category**, **Scanner category**, **Asset**, … |
| **Assets** | **Organization**, **Business criticality**, **Grade**, **Runs on**, **Stage**, **Built by**, … |
| **Assessments** | **Status**, **Assessment type**, **Asset**, **Organization**, **Created**, **Starts** |
| **Scans** | **Scanner**, **Scanner category**, **Asset**, **Environment**, **Created** |
| **Software** *(new in 1.1.23)* | **Vendor**, **Product**, **Organization**, **Worst severity** |

* Findings also group by **Organization**, **Assessment**, **CWE**, **Library**, **Assignee**, **Reachability**,
  **Known exploited (KEV)**, **Exploit maturity**, **Environment**, **Tags**, **Business criticality**, **Date
  discovered**, **Created** and **Fixed on**.
* *(1.1.29)* The groups show the new words: a finding's **Status** is **Open**, **Fixed**, **In review**, **Risk
  accepted** …; **Business criticality** runs from **Mission critical** to **No business impact**; an assessment's
  **Status** is **Planned**, **In progress**, **On hold**, **Done** or **Cancelled**, and its type **Manual** or
  **Pipeline**. *(Changed in 1.1.30)* **Grade** groups assets by their grade, **A** to **F** (1.1.29 called it **Score
  band**); assets not graded yet form the group **Not graded** ([Grades](../assets/06-business-context.md#grades)).
* **Category** groups findings by vulnerability category (Windows OS, Web, Application, …); **Scanner category** groups
  them by the category of the scanner (SAST, Infrastructure, …). Both since 1.1.12. *(New in 1.1.24)* Installed
  programs form the group **Software**, and **Application** keeps your own code and its libraries.
* **Reachability** groups findings by whether the vulnerable code can be reached: `reachable_runtime`,
  `reachable_static`, `potentially_reachable`, `unreachable` or `unknown`. *(Changed in 2.2.0)* It is filled in when a
  scan creates a finding, from the reports of scanners that know it, such as Snyk, Semgrep, Black Duck and govulncheck.
  When nothing says it, a new finding on an internet-accessible asset starts as `potentially_reachable`. Findings from
  before the upgrade keep the value they had
  ([Reachability](../administration/03-slas-and-prioritization.md#reachability)).
* **Age range** *(new in 1.1.14)* groups findings by the age ranges of the aging methodology, in range order (by
  default 0–30 days to Over 365 days). It covers the findings the filters select, so add `{"is_open": "true"}` for the
  open backlog. As **Split series by** it stacks another grouping by age range
  ([Vulnerability aging](07-vulnerability-aging.md#dashboards-and-reports-age-range)).
* *(new in 1.1.15)* Findings also group by **Asset type** (Server, Endpoint …), **Title** and **Vulnerability ID
  (CVE)**: with **Count** **Distinct assets**, **Title** answers "on how many endpoints is each vulnerability?".
* *(new in 1.1.20)* Findings also group by **Owner group** and **Owner**, with the rules of the **Group** and **Owner**
  filters of the Statistics pages
  ([Owner and group](../assets/04-owners-and-members.md#owner-and-group-whose-work-is-it)):
  * *(changed in 1.1.28)* a group owns the findings whose **Owner team** it is, and those assigned to one of its
    members while no team owns them;
  * a person owns the findings assigned to them, and those whose **Owner team** is one of their groups while nobody is
    assigned.

  Being a member of an asset or its organization owns nothing (before 1.1.28 it did, for findings without an owner). A
  finding owned by two groups counts under both, so the groups can add up to more than the findings. Findings nobody
  owns form the last group, **No group** or **No person**. These two can only be the **Group by** (the rows of a
  table), not the **Split series by**, and they count findings or distinct assets.
* Assets also group by **Asset type**, **Department** *(new in 1.1.15)* and **Created** and, *(new in 1.1.13)*, by:
  * **Operating system version**: the end-of-support entry the asset matches, such as "Windows Server 2012 R2". The
    spellings "Windows Server 2012 R2 Standard" and "Windows Server 2012 R2 Datacenter" make one group. Assets that
    match no entry, or have no operating system, form the group "None".
  * **Operating system**: the exact text written on the asset, so each spelling is its own group.
  * **End of life**: "End of life" and "Not end of life".
* *(new in 1.1.23)* Assets group by **Operating system family**, and findings by the **Operating system family** of
  their asset. The groups are **Windows**, **Unix/Linux**, **Other** and **Unknown**, in that order:
  * **Windows**: the operating system names Windows;
  * **Unix/Linux**: a Linux distribution (Ubuntu, Debian, Red Hat, CentOS, SUSE …), a Unix (AIX, Solaris, HP-UX), a
    BSD or macOS;
  * **Other**: any other operating system, such as VMware ESXi or Cisco IOS;
  * **Unknown**: no operating system, or one written as "unknown", "n/a" or "-".
* *(new in 1.1.23)* Software groups by **Vendor** and **Product** (spellings of the same vendor or product make one
  group, named after the most frequent spelling), **Organization** and **Worst severity**: the worst severity of the
  CVEs that affect the item, or **None or not scored**.
* **Split series by** splits each group by a second field, for example **Organization** split by **Severity** in a
  **Stacked bar**. *(Fixed in 1.1.20)* Groups that share a name, such as assessments named "Nov" on several assets, add
  up in a split chart too; before, it showed the counts of one of them.
* **Time bucket (for date groupings)**: **Default (day)**, **Day**, **Week** or **Month**. Date groupings are shown in
  date order.
* **Limit** keeps the largest groups (for dates, the earliest); empty shows every group.
* **Count** *(new in 1.1.15)*, for findings in a chart or a count tile: **Findings** (the default) or **Distinct
  assets**, "each asset once, e.g. on how many endpoints a vulnerability is". A tile with **Distinct assets** counts
  the assets that have findings matching the filters. Another data model with **Distinct assets** is refused:
  "Counting distinct assets works for findings only."
* **Count** *(new in 1.1.23)*, for software: **Software** (the default), **Installations** or **Distinct CVEs**.
  "Installations: on how many assets the software is installed. Distinct CVEs: each CVE that affects the software
  once." Another data model with these counts is refused: "Counting installations or distinct CVEs works for software
  only."

Pick **Group by** again after changing the **Data model**; a grouping of another model is refused.

## Filters (JSON)

The box takes the same keys as the list pages, as one JSON object. All keys must hold; the values of one key are
alternatives:

```json
{"is_open": "true", "severity": "Critical,High", "organization": "2"}
```

* The editor flags a key the data model does not filter by, and **Save widget** stays disabled: "Unknown filter:
  severty. Did you mean severity?" *(the suggestion is new in 1.1.23)*. A widget saved earlier with such a key shows
  the message instead of its number (since 1.1.12).
* *(Changed in 1.1.19)* A wrong value of a known key, such as `"severity": "Critcal"`, is refused when you click
  **Save widget**, with the message under the box: "severity: Unknown value 'Critcal'. Use one of: Critical, High,
  Medium, Low, Info." Before, it was saved and the widget showed the error in red; widgets saved that way still do,
  and their dashboards can still be opened and changed.
* Asset widgets take asset keys such as `{"end_of_life": "true"}` or `{"operating_system": "windows"}` *(new in
  1.1.13)*, and `{"on_end_of_life_server": "true"}` for the end-of-life servers with their applications *(new in
  1.1.14)*.
* *(new in 1.1.14)* Finding widgets take `{"asset_end_of_life": "true"}` for every finding on end-of-life servers and
  their applications, and `{"aged": "true"}` for the findings past the aging threshold of their severity.
* *(new in 1.1.15)* Finding and asset widgets take `{"asset_type": "endpoint"}` (or `server`, `application` …; the
  common words such as `workstation` work too). Asset widgets also take `department`, `department_exact`,
  `assigned_user`, `not_seen_past_days`, `last_seen_past_days` and `open_findings_severity`, for example
  `{"asset_type": "endpoint", "not_seen_past_days": "30"}`.
* *(new in 1.1.23)* Asset widgets take `os_family` (`windows`, `unix`, `other`, `unknown`), `never_scanned`,
  `not_asset_type`, `last_scanned_after` and `last_scanned_before`. Finding widgets take `asset_os_family` and
  `application_security`. Software widgets take the keys of the Software list, such as `has_cves`,
  `known_exploited`, `possibly_affected`, `vendor_exact`, `product_exact` and `has_version`.
* *(new in 1.1.24)* Asset widgets take `has_server_owner`, `has_application_owner`, `server_owner_group`,
  `server_owner_user`, `application_owner_group` and `application_owner_user`, which match the role an application
  takes from its server; `"me"` means whoever looks at the widget, as in `{"server_owner_user": "me"}`
  ([Server owner and Application owner](../assets/04-owners-and-members.md#server-owner-and-application-owner-new-in-1124)).
  Finding widgets take `owner_source` (`routing`, `manual` or `none`: how the owner was set) and `{"category":
  "software"}` for installed programs.
* *(new in 2.2.2)* Finding widgets take `{"has_control": "true"}` for the findings with a control in place and `"false"`
  for those without one. **Risk**, **Risk score** and **Priority** count with the control
  ([Controls](../findings/09-controls.md)).

### Examples and keys *(new in 1.1.23)*

Under the box, the editor helps you build the filters:

* **Examples:** ready-made filters for the data model, such as **Servers**, **End-of-life servers**, **Windows
  servers** or **Never scanned** for assets, and **Open Critical and High**, **Known exploited (CISA KEV)** or
  **Application security (SAST, SCA, DAST ...)** for findings. Click one and it replaces the filters. The first six
  are shown; **More (n)** shows the rest and **Fewer** hides them again. *(new in 1.1.24)* Findings also have
  **Installed software (browsers, Java, Office ...)**, **End-of-life software (EOS/EOL)**, **Routed by category**,
  **Owner set by hand** and **Without an owner**; assets have **Servers without a server owner**, **Applications
  without an application owner** and **Where I am the server owner**.
* **Keys of assets:** (or of findings, software …): the keys the box accepts, as buttons. Click one to add it to the
  filters, with the cursor on its value. **All n keys** shows every key. The keys are greyed out while the JSON is
  not valid ("fix the JSON to add one").
* A key you added without a value is named under the box: "No value yet: end_of_life. A filter without a value is
  not applied."
* A key that does not exist says what to use instead, with buttons that rename it and keep its value. On an asset
  widget, for example: "Unknown filter: asset_end_of_life. Did you mean end_of_life or on_end_of_life_server?", or
  "Unknown filter: is_open. Did you mean has_open_findings or open_findings_severity?". A key of another kind of record
  says so: "Unknown filter: outside_of_sla (a filter of findings). Use the filter keys of assets."

![The Filters (JSON) box of an asset widget with the filter asset_end_of_life: the message Unknown filter:
asset_end_of_life. Did you mean end_of_life or on_end_of_life_server?, the buttons that replace the key, the examples
Servers, End-of-life servers, Windows servers, Unix/Linux servers, Database assets and Network / hardware with More (16),
and the keys of assets with All 58 keys](../images/widget-filter-examples.png)

The same examples and keys appear under every **Filters (JSON)** box: in report layout blocks, the report preview,
**Generate report**, report schedules and playbook scopes.

Every key, with more than 60 ready-made queries, is in [Filter queries](../support/02-filter-queries.md).

## Table

*(new in 1.1.20)* A **Table** widget shows counts as a table: a row per group and a column per value of another field,
for example a row per owner group and a column per severity. In the widget editor:

1. Choose **Table** as the **Widget type**. A new Table starts as open findings (`{"is_open": "true"}`) with **Rows**
   **Owner group** and **Columns** **Severity**.
2. **Rows** takes any **Group by** of the data model: **Owner group**, **Owner**, **Organization**, **Asset**, **Scanner**,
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
exactly it: the rows of an owner grouping whose widget filters already name an owner of that kind (`owned_by_group`
for **Owner group**, `owned_by` for **Owner**). *(Changed in 1.1.28)* The **No group** and **No person** rows link to
the findings no team or no person owns (`owned_by_group=none`, `owned_by=none`). On a Statistics page, the page's
filters narrow the table and its links.

**Download CSV** (in the widget menu ⋮) gives the same table, with the **Total** column and the totals row.

Other tables that answer common questions:

| Question | **Data model**, **Rows** × **Columns**, filters |
|---|---|
| Open findings per team, by severity | **Findings**, **Owner group** × **Severity**, `{"is_open": "true"}` |
| Open findings per person, by severity | **Findings**, **Owner** × **Severity**, `{"is_open": "true"}` |
| Overdue work per team | **Findings**, **Owner group** × **Severity**, `{"is_open": "true", "outside_of_sla": "true"}` |
| Age of each team's backlog | **Findings**, **Owner group** × **Age range**, `{"is_open": "true"}` |
| Assets with Critical or High findings per team | **Findings**, **Owner group** × —, **Count** **Distinct assets**, `{"is_open": "true", "severity": "Critical,High"}` |
| Open findings per organization, by severity | **Findings**, **Organization** × **Severity**, `{"is_open": "true"}` |
| Open findings per scanner, by status | **Findings**, **Scanner** × **Status** |

## Top records

A **Top records** widget ranks records:

| **Data model** | **Rank by** |
|---|---|
| **Assets** | **Grade score**, **Open findings**, **Records held**, **Revenue**, **End of support date** *(new in 1.1.13)*, **Last seen** *(new in 1.1.15)* |
| **Findings** | **Priority**, **Risk score**, **EPSS score**, **CVSS v3 score** |
| **Assessments** | **open** (open findings) |
| **Software** *(new in 1.1.23)* | **CVEs**, **Known exploited CVEs**, **Highest CVSS**, **Installations** |

* Since 1.1.29 **Rank by** shows these names; a widget stores the keys `numeric_grade`, `open_findings`, `user_records`,
  `revenue`, `end_of_support_date`, `last_seen`, `priority`, `risk_score`, `epss_score`, `cvssv3_score`, `open`,
  `cve_count`, `kev_count`, `highest_cvss` and `installations`
  ([Rank by](../support/02-filter-queries.md#rank-by-top-records)).
* *(Fixed in 1.1.19)* Choosing **Top records** as the **Widget type** starts with **Data model** **Assets**, **Rank by**
  **Grade score**, **Lowest first** and **Limit** 10, and empties the filters of a widget of another data model, so the
  widget can be saved.
* **Order**: **Highest first** or **Lowest first**. Records without a value come last in both orders.
* **Limit**: the rows shown, 1 to 100 (10 by default).
* Asset rows show the organization, the operating system when known, and the asset's grade (— while it has none;
  point at it to see the score). Ranked by **End of support date**, the value is the date, in red for an end-of-life
  asset. Ranked by **Last seen** *(new in 1.1.15)*, **Lowest first** puts the assets not seen for the longest first;
  assets never seen come last.

*(new in 1.1.13)* **Color** and **Large numbers** make a ranked table read like the count tiles next to it. **Color**
takes the colors of count tiles (`critical`, `high`, `medium`, `low`, `green`, `red`, `amber`, `blue`); **Large
numbers** (**Show the values as big numbers**) shows the values in large type. Finding rows show their risk band
instead of a value, so these two options matter for asset and assessment rankings.

![Two count tiles next to a Top records widget with large orange numbers](../images/dashboard-top-records-large.png)

## What a click opens

* A **count tile** of findings, assets or assessments opens the list with the widget's own filters.
* A bar, point or slice of a **finding** chart opens the findings of that group, with the widget's filters. A bar of
  an **Age range** chart opens the findings of that range *(new in 1.1.14)*. A bar of an **Asset type**, **Title** or
  **Vulnerability ID (CVE)** chart opens the findings of that asset type, with exactly that title, or with exactly that
  vulnerability ID *(new in 1.1.15)*.
* *(new in 1.1.13)* A bar or slice of an **asset** chart opens the matching assets when grouped by **Organization**,
  **End of life**, **Operating system version**, **Operating system**, **Business criticality**, **Grade**, and
  *(new in 1.1.15)* **Asset type** or **Department**. Other asset groupings do not link.
* *(new in 1.1.20)* A cell of a **Table** of findings opens the findings of its row and column, a row total those of
  its row, and the grand total all the findings of the widget. A bar of an **Owner group** or **Owner** chart opens the
  findings that group or person owns (`owned_by_group=…` or `owned_by=…`).
* *(new in 1.1.23)* A bar of an **Operating system family** chart opens the assets of that family (`os_family=…`), or
  the findings on them (`asset_os_family=…`).
* *(new in 1.1.23)* A count tile or chart of **software** opens what it counted: the Software list for software, the
  installed software items for **Installations**, and **Software › Vulnerabilities** for **Distinct CVEs**. A bar of
  **Vendor** or **Product** opens the software of exactly that vendor or product.
* A row of **Top records** opens the asset, finding, assessment or *(new in 1.1.23)* software item.

The widget menu (⋮) offers **Refresh**, and **Download CSV** for charts and tables.

*(Changed in 2.2.5)* When one chart cannot be drawn, it says "This chart could not be displayed" in its own place, and
the rest of the dashboard stays. In 1.1.0 to 2.2.4, the name of a tag could take a whole dashboard away.

## Related

* [End of life dashboard](04-end-of-life-dashboard.md)
* [Statistics](02-insights.md)
* [Reports and schedules](05-reports-and-schedules.md): the same data in a document.
* [Filter queries](../support/02-filter-queries.md#5-dashboard-widgets): widget settings and keys in detail.
