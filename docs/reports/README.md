# Metrics & Reports

[Documentation](../README.md)

Yaqiz shows the state of your vulnerability program in several places: the Command Center on Home with its Posture
Score, six Statistics pages that answer standard questions, dashboards you build from widgets, and reports that are
generated on demand or sent by email on a schedule. Every number counts only the organizations and assets you may see,
and almost every number opens the findings or assets it counted. Written for Yaqiz 2.2.5; what each release added is
marked with its version, such as *(new in 2.1.0)*. With 2.2.5, a chart that cannot be drawn says so in its own place, and
the rest of the dashboard stays *(changed in 2.2.5)*. 2.2.2 counts a finding with a control in place by its lower risk,
shows on Home how many there are, and writes both risks into reports *(new in 2.2.2)*. 2.2.1 keeps generated reports
until somebody deletes them, unless an administrator sets a limit *(changed in 2.2.1)*. 2.2.0 puts your logo and accent
color on reports, draws their charts as graphics, builds reports in the background and fills in the **Reachability** of
findings from scans *(new in 2.2.0)*. 2.1.0 adds **PDF** reports *(new in 2.1.0)*. 2.0.0 puts Home, Dashboards,
**Statistics** (was Insights), **Reports** and the Calendar under **Workspace**, calls report templates **report
layouts** (**Reports › Created**, **Layouts**, **Scheduled**), and names the risk band **Needs action** and the finding
grouping **Library** *(changed in 2.0.0)*. In 1.1.26, an administrator can turn the calendar off for everyone *(new in
1.1.26)*. 1.1.25 changes nothing in this section. In 1.1.24, a vulnerability with an owner team or an assignee counts
only for them in the **Owner** and **Group** filters and the owner groupings, installed programs are a **Category** of
their own, **Software**, and the filters (JSON) fields have keys and examples for the server owner and application owner
of assets and for how a vulnerability got its owner *(new in 1.1.24)*. 1.1.23 adds a calendar for the period of Home
(**Custom**) and the **Timeframe** of Insights, the **Snapshot** card on Home, the starter dashboards **Servers**,
**Software** and **Application vulnerabilities**, the widget data model `software`, the **Operating system family**
grouping, examples and keys under every filters (JSON) field, and an **End of life (EOS/EOL)** dashboard that counts
servers only *(new in 1.1.23)*. 1.1.22 changes nothing in this section; 1.1.21 lets superusers show an Insights page to
chosen people *(new in 1.1.21)*, and without a valid license no report, preview or export can be made *(changed in
1.1.21)*. 1.1.20 adds the **Table** widget, the **Owner group** and **Owner** groupings of findings, and the starter
dashboard **Ownership**: how many vulnerabilities are open under each group and each person, by severity *(new in
1.1.20)*. 1.1.19 refuses a widget or a report block whose filter value can never load, keeps the names of Insights pages
and report templates unique in any letter case, and lets only people who may generate reports schedule them *(changed in
1.1.19)*. In 1.1.18, superusers choose the pages of the Insights menu for everyone: pages of widgets added, pages
renamed, moved or removed *(new in 1.1.18)*. 1.1.17 lists the starter dashboards by their names, without **(template)**
after them *(new in 1.1.17)*; 1.1.16 changes nothing in this section, and what is new in 1.1.15 is marked *(new in
1.1.15)*. 1.1.15 adds the **Asset type** filter on every Insights page (**Insights › Endpoints** opens them for
endpoints), the starter dashboard **Endpoints**, the **Count** choice **Distinct assets**, the groupings **Asset type**,
**Title** and **Vulnerability ID (CVE)** for findings and **Department** for assets, **Top records** ranked by
`last_seen`, and the endpoint columns of report tables. 1.1.14 added vulnerability aging (the **Insights › Aging** page,
the **Age range** grouping and an **Age** calendar on Insights) and every finding on end-of-life servers (**EOS / EOL ›
On end-of-life servers** on Insights, and a tile and a chart on the end-of-life dashboard).

The pages use the names the screens show since 1.1.29: the Statistics pages **Leadership**, **Risk**, **Coverage**,
**Fix progress** and **Sources** (before: Executive, Priority, Program, Remediation and Tool), assessments and scans,
and **Open** and **Fixed** findings ([what was renamed](../upgrade-notes.md#upgrading-to-1129)). *(Changed in 1.1.30)*
An asset shows its grade, **A** to **F**, again, as before 1.1.29: the **Grade** column of Insights and reports, the
**Grade** grouping, and the tables **Top 10 Graded Assets** and **Bottom 10 Graded Assets** of **Default Dashboard**
([Grades](../assets/06-business-context.md#grades)).

| Page | What it covers |
|---|---|
| [Home and the Posture Score](01-home-and-posture.md) | The Command Center, its tiles and the Posture Score, the **Custom** period and the **Snapshot** *(new in 1.1.23)*, **Reduced with controls** and **Needs attention** *(changed in 2.2.2)* |
| [Statistics](02-insights.md) | The six Statistics pages (called Insights before 2.0.0), their filters, the **Timeframe** calendar *(new in 1.1.23)*, **Asset type** and **Statistics › Endpoints** *(new in 1.1.15)*, the **Age** calendar, **On end-of-life servers**, the **Software** category and **Owner** and **Group** by a vulnerability's own owner *(new in 1.1.24)*, changing the menu and pages of widgets *(new in 1.1.18)*, page names unique in any letter case *(fixed in 1.1.19)*, pages for chosen people *(new in 1.1.21)*, view only *(changed in 1.1.21)* |
| [Dashboards](03-dashboards.md) | Widgets, data models, groupings, filters, **Top records**, starter dashboards, the **Endpoints** dashboard and **Distinct assets** *(new in 1.1.15)*, **Set as my default** on your own dashboards and a wrong filter value refused on **Save widget** *(changed in 1.1.19)*, the **Table** widget, the **Owner group** and **Owner** groupings and the **Ownership** dashboard *(new in 1.1.20)*, view only *(changed in 1.1.21)*, the **Servers**, **Software** and **Application vulnerabilities** dashboards, the `software` data model and the filter examples *(new in 1.1.23)*, the **Software** category, owners by a vulnerability's own owner, and the keys and examples for owner roles and how an owner was set *(new in 1.1.24)*, the **Reachability** grouping filled in from scans *(changed in 2.2.0)* |
| [End of life dashboard](04-end-of-life-dashboard.md) | The starter dashboard for EOS/EOL servers *(new in 1.1.13)* and their findings *(new in 1.1.14)*; servers only *(new in 1.1.23)*; the end-of-life flag set by hand *(new in 1.1.24)* |
| [Reports and schedules](05-reports-and-schedules.md) | Report layouts (called templates before 2.0.0), blocks, runtime filters, schedules, exports, **PDF** reports *(new in 2.1.0)*, [your logo and accent color](05-reports-and-schedules.md#logo-and-accent-color-new-in-220), charts drawn as graphics and reports built in the background *(new in 2.2.0)*, [how long reports are kept](05-reports-and-schedules.md#how-long-reports-are-kept-changed-in-221) *(changed in 2.2.1)*, the risk of findings with a control *(new in 2.2.2)*, endpoint columns *(new in 1.1.15)*, filter values and layout names checked on save, who may schedule and **Run every (hours)** up to a year *(changed in 1.1.19)*, the **Owner group** and **Owner** groupings *(new in 1.1.20)*, view only *(changed in 1.1.21)*, the filter examples, the **Operating system family** grouping and the runtime key `asset_os_family` *(new in 1.1.23)* |
| [Calendar](06-calendar.md) | Assessments and scans by month; the assessment types and the month in the address *(fixed in 1.1.19)*; the calendar turned off under **Settings › System settings** *(new in 1.1.26)* |
| [Vulnerability aging](07-vulnerability-aging.md) | *(New in 1.1.14)* **Statistics › Aging**, age charts, the **Age** filter, **Age range** in dashboards and reports |

## Related sections

* [Model Your Assets](../assets/README.md): organizations, assets, business context, end-of-life servers and
  [endpoints](../assets/08-endpoints.md).
* [Triage Findings](../findings/06-filters-and-views.md): the findings list that every number opens.
* [Support guide](../support/02-filter-queries.md): every filter key with ready-made queries for widgets and reports.
* [Automation & API](../automation/04-api.md): the same data through the API.
