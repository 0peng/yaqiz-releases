# Insights

[Documentation](../README.md) › [Metrics & Reports](README.md)

**Overview › Insights** has five pages that answer standard questions about your vulnerability program: how the
posture is overall, where risk concentrates, how productive the program is, whether remediation keeps up, and what
each tool contributes. This page explains the pages, the filter bar they share, with **Age › Custom dates…** *(new
in 1.1.13)*, what the **EOS / EOL** filter counts, and how every number opens the findings behind it. For your own
choice of charts, use [Dashboards](03-dashboards.md).

## The pages

| Page | Question | What it shows |
|---|---|---|
| **Executive** | How is our posture overall? | Summary strip, findings over time, past SLA, MTTR, age, category |
| **Priority** | Where does risk concentrate? | Risk bands, priority, top assets, components and hosts |
| **Program** | Is the program productive? | Findings fixed, noise removed, tests performed, assets tested |
| **Remediation** | Are we keeping up? | Open backlog, **Velocity**, MTTR, risk accepted, past SLA |
| **Tool** | What does each tool contribute? | Severity, false positives and EPSS by tool, monthly counts |

* **Executive** also has the tables **Organizations** and **Assets** with open findings per severity, Urgent and Needs
  Action, **Past SLA**, **SLA %**, **Mitigated** and **MTTR (d)**.
* **Remediation** has the cards **Total Open Findings**, **Critical & High Open Findings**, **Mitigated** (closed in
  the timeframe), **Mitigated Within SLA**, **Highly Exploitable Findings** (EPSS 20% or more, or known exploited) and
  **Open Past SLA**.

![Executive Insights with the filter bar and the summary strip](../user-guide/images/06-insights-executive.png)

## The filter bar

All pages share the filter bar. Change the filters, then click **Apply**; **Clear** resets them. The filters stay in
place when you switch between the pages, and a banner below the bar repeats them.

| Filter | Keeps |
|---|---|
| **Timeframe** | Last 7, 14, 30, 90 or 180 days, or **Last 12 months** (90 days by default) |
| **Organization**, **Asset** | Findings of these |
| **Owner**, **Group** | The work of a person or a team ([Owners and members](../assets/04-owners-and-members.md)) |
| **Category** | What the vulnerability is about: **Windows OS**, **Unix / Linux OS**, **Database**, … |
| **EOS / EOL** | **Only end of life** or **Without end of life** findings (see below) |
| **Age** | Days since found, or **Custom dates…** ([below](#age-and-custom-dates)) |
| **Tool**, **Tool category** | Findings of these tools, or tool categories such as SAST or Infrastructure |
| **Tags** | Findings with these tags on the finding or on its asset |

**Tests performed** and **Assets tested** follow the **Organization**, **Asset**, **Owner**, **Group**, **Tool** and
**Tool category** filters only.

## Age and Custom dates

**Age** keeps findings by the days since they were found: **0–30 days**, **31–60 days**, **61–90 days**, **91–180
days**, **181–365 days**, **Over 365 days**, **Older than 30 days** or **Older than 90 days**.

*(new in 1.1.13)* **Custom dates…** keeps the findings found between two dates, for example those of one quarter:

1. In **Age**, choose **Custom dates…**. The fields **Found from** and **Found to** appear.
2. Pick the dates on the calendar. **Found to** cannot be later than today, nor earlier than **Found from**. Fill in
   one of them only for an open range.
3. Click **Apply**. The banner shows, for example, **Found: Jun 01, 2026 – Sep 30, 2026**.

![Insights with Age set to Custom dates, found from 1 June to 30 September](../images/insights-custom-dates.png)

* Both days are included. The dates are the date each finding was found, not the date it was imported again.
* Every number, chart and link of the page uses them. A link opens the findings list with `date_after` and
  `date_before`, shown as chips.
* **Timeframe** still applies: it sets the period of the charts over time and of what was closed. The found dates
  decide which findings are counted.
* **Custom dates…** replaces the age ranges: choosing an age range clears the dates, and the other way round.

## Every number opens what it counted

Click a card, a chart element (a bar, a point, a slice) or a table cell, and the findings list opens with the page's
filters plus the condition of what you clicked. With **Organization: Retail**, **Critical & High Open Findings**
opens the open Critical and High findings of Retail only, and their number matches the card. The findings list shows
each filter as a chip ([Filters and saved views](../findings/06-filters-and-views.md)).

On every chart, the menu (⋮) offers **View as table** and **Download CSV**; some charts let you switch the chart type.
Tables have a **CSV** button. **Export as PDF** opens your browser's print dialog with a print layout; choose to save
as PDF there.

## End-of-life findings and end-of-life servers

The **EOS / EOL** filter is about findings, not servers:

* **Only end of life** keeps the findings flagged **End of life (EOS/EOL)**: findings about software past its end of
  life, such as a scanner's "Unsupported Version Detection", and the "Unsupported operating system" finding that Yaqiz
  adds for each end-of-life server *(new in 1.1.13)*
  ([Operating system and end of life](../assets/05-operating-system-and-end-of-life.md)).
* It does not keep every finding on an end-of-life server. A missing patch on a Windows Server 2008 R2 host is not an
  end-of-life finding, so **Only end of life** leaves it out.

To count every finding on your end-of-life servers, tag the servers and filter by the tag:

1. On **Inventory › Assets › All**, choose **Add filter** › **End of life (EOS/EOL)** › **Yes**.
2. Tick all the assets, click **Bulk edit…**, enter a tag such as `end-of-life` under **Add tags**, and click
   **Apply**.
3. On Insights, enter `end-of-life` in **Tags** and click **Apply**. The Tags filter matches tags on the finding or
   on its asset.

The tag does not follow upgrades: remove it from a server that was upgraded. To see the servers themselves, open the
[End of life dashboard](04-end-of-life-dashboard.md).

The **Executive** page also charts **Open findings by category**, with the end-of-life findings stacked on top of each
category, and **Open findings by age**, by severity.

![Executive charts: open findings by category and by age](../user-guide/images/06-insights-categories.png)

## Related

* [Dashboards](03-dashboards.md) and [Reports and schedules](05-reports-and-schedules.md)
* [Filters and saved views](../findings/06-filters-and-views.md)
* [Filter queries](../support/02-filter-queries.md#3-insights-filters-and-their-findings-keys): the Insights
  parameters and their findings keys.
