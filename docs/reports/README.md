# Metrics & Reports

[Documentation](../README.md)

Yaqiz shows the state of your vulnerability program in several places: the Command Center on Home with its Posture
Score, six Insights pages that answer standard questions, dashboards you build from widgets, and reports that are
generated on demand or sent by email on a schedule. Every number counts only the organizations and assets you may see,
and almost every number opens the findings or assets it counted. Written for Yaqiz 1.1.23, which adds a calendar for the
period of Home (**Custom**) and the **Timeframe** of Insights, the **Snapshot** card on Home, the starter dashboards
**Servers**, **Software** and **Application vulnerabilities**, the widget data model `software`, the **Operating system
family** grouping, examples and keys under every filters (JSON) field, and an **End of life (EOS/EOL)** dashboard that
counts servers only *(new in 1.1.23)*. 1.1.22 changes nothing in this section; 1.1.21 lets superusers show an Insights
page to chosen people *(new in 1.1.21)*. 1.1.20 adds the **Table** widget, the **Owner group** and **Owner** groupings
of findings, and the starter dashboard **Ownership**: how many vulnerabilities are open under each group and each
person, by severity *(new in 1.1.20)*. 1.1.19 changes nothing in this section. In 1.1.18, superusers choose the pages of
the Insights menu for everyone: pages of widgets added, pages renamed, moved or removed *(new in 1.1.18)*. 1.1.17 lists
the starter dashboards by their names, without **(template)** after them *(new in 1.1.17)*; 1.1.16 changes nothing in
this section, and what is new in 1.1.15 is marked *(new in 1.1.15)*. 1.1.15 adds the **Asset type** filter on every
Insights page (**Insights › Endpoints** opens them for endpoints), the starter dashboard **Endpoints**, the **Count**
choice **Distinct assets**, the groupings **Asset type**, **Title** and **Vulnerability ID (CVE)** for findings and
**Department** for assets, **Top records** ranked by `last_seen`, and the endpoint columns of report tables. 1.1.14
added vulnerability aging (the **Insights › Aging** page, the **Age range** grouping and an **Age** calendar on
Insights) and every finding on end-of-life servers (**EOS / EOL › On end-of-life servers** on Insights, and a tile and a
chart on the end-of-life dashboard).

| Page | What it covers |
|---|---|
| [Home and the Posture Score](01-home-and-posture.md) | The Command Center, its tiles and the Posture Score, the **Custom** period and the **Snapshot** *(new in 1.1.23)* |
| [Insights](02-insights.md) | The six Insights pages, their filters, the **Timeframe** calendar *(new in 1.1.23)*, **Asset type** and **Insights › Endpoints** *(new in 1.1.15)*, the **Age** calendar, **On end-of-life servers**, changing the menu and pages of widgets *(new in 1.1.18)* |
| [Dashboards](03-dashboards.md) | Widgets, data models, groupings, filters, **Top records**, starter dashboards, the **Endpoints** dashboard and **Distinct assets** *(new in 1.1.15)*, the **Table** widget, the **Owner group** and **Owner** groupings and the **Ownership** dashboard *(new in 1.1.20)*, the **Servers**, **Software** and **Application vulnerabilities** dashboards, the `software` data model and the filter examples *(new in 1.1.23)* |
| [End of life dashboard](04-end-of-life-dashboard.md) | The starter dashboard for EOS/EOL servers *(new in 1.1.13)* and their findings *(new in 1.1.14)*; servers only *(new in 1.1.23)* |
| [Reports and schedules](05-reports-and-schedules.md) | Templates, blocks, runtime filters, schedules, exports, endpoint columns *(new in 1.1.15)* |
| [Calendar](06-calendar.md) | Engagements and tests by month |
| [Vulnerability aging](07-vulnerability-aging.md) | *(New in 1.1.14)* **Insights › Aging**, age charts, the **Age** filter, **Age range** in dashboards and reports |

## Related sections

* [Model Your Assets](../assets/README.md): organizations, assets, business context, end-of-life servers and
  [endpoints](../assets/08-endpoints.md).
* [Triage Findings](../findings/06-filters-and-views.md): the findings list that every number opens.
* [Support guide](../support/02-filter-queries.md): every filter key with ready-made queries for widgets and reports.
* [Automation & API](../automation/04-api.md): the same data through the API.
