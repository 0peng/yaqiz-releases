# Statistics

[Documentation](../README.md) › [Metrics & Reports](README.md)

**Workspace › Statistics** has six pages that answer standard questions about your vulnerability program: how the
posture is overall, where risk concentrates, how productive the program is, whether fixes keep up, how old the backlog
is *(new in 1.1.14)*, and what each scanner contributes. This page explains the pages, the filter bar they share, with
the **Timeframe** calendar *(new in 1.1.23)*, the **Asset type** filter *(new in 1.1.15)* and the **Age** calendar *(new
in 1.1.14)*, what the **EOS / EOL** filter counts, also **On end-of-life servers** *(new in 1.1.14)*, and how every
number opens the findings behind it. Superusers choose the pages of the menu for everyone: they add pages of widgets,
rename and move pages, and remove the ones you do not use *(new in 1.1.18, [below](#changing-the-statistics-menu))*, and
can show a page to chosen people only *(new in 1.1.21, [below](#who-sees-a-page))*. For your own choice of charts, use
[Dashboards](03-dashboards.md). *(Changed in 2.0.0)* Insights is now called **Statistics**; the pages and their
addresses stay the same.

## The pages

| Page | Question | What it shows |
|---|---|---|
| **Leadership** | How is our posture overall? | Summary strip, findings over time, past SLA, MTTR, age, category |
| **Risk** | Where does risk concentrate? | Risk bands, priority, top assets, libraries and hosts |
| **Coverage** | Is the program productive? | Findings fixed, noise removed, scans run, assets scanned |
| **Fix progress** | Are we keeping up? | Open backlog, **Velocity**, MTTR, risk accepted, past SLA |
| **Aging** *(new in 1.1.14)* | How old is the backlog? | Open findings by severity and age range, average and median age, aged findings, the oldest findings |
| **Sources** | What does each scanner contribute? | Severity, false positives and EPSS by scanner, monthly counts |

* **Leadership** also has the tables **Organizations** and **Assets** with **Open** findings per severity, **Urgent**
  and **Needs action**, **Past SLA**, **SLA %**, **Fixed** and **MTTR (d)**; the **Assets** table also shows each
  asset's **Grade** ([Grades](../assets/06-business-context.md#grades)).
* **Fix progress** has the cards **Total Open Findings**, **Critical & High Open Findings**, **Fixed** (closed in the
  timeframe), **Fixed Within SLA**, **Highly Exploitable Findings** (EPSS 20% or more, or known exploited) and **Open
  Past SLA**.
* Before 1.1.29 these pages were called **Executive**, **Priority**, **Program**, **Remediation** and **Tool**
  ([Built-in pages](#built-in-pages)); **Aging** and **Endpoints** keep their names.
* **Aging** is described in [Vulnerability aging](07-vulnerability-aging.md#statistics--aging).
* *(New in 2.2.2)* **Urgent**, **Needs action** and every chart by risk go by the risk with the controls that are in
  place. The severity, the SLA dates and the numbers of open findings do not change with a control
  ([Controls](../findings/09-controls.md)).

![Leadership statistics with the filter bar and the summary strip](../user-guide/images/06-insights-executive.png)

## The filter bar

All pages share the filter bar. Change the filters, then click **Apply**; **Clear** resets them. The filters stay in
place when you switch between the pages, and a banner below the bar repeats them.

| Filter | Keeps |
|---|---|
| **Timeframe** | Last 7, 14, 30, 90 or 180 days, or **Last 12 months** (90 days by default), or *(new in 1.1.23)* any days picked on a calendar ([below](#timeframe)) |
| **Organization**, **Asset** | Findings of these |
| **Asset type** *(new in 1.1.15)* | **All asset types**, or the findings of **Servers**, **Endpoints**, **Applications**, **Network devices**, **Cloud resources**, **Containers** or **Repositories** ([below](#asset-type-and-statistics--endpoints)) |
| **Owner**, **Group** | The work of a person or a team ([Owners and members](../assets/04-owners-and-members.md)). *(Changed in 1.1.28)* A finding counts only for its owner team and its assignee; a team also counts the findings assigned to its members while no team owns them. A finding with neither counts for nobody: being a member of its asset is not enough ([Owner and group](../assets/04-owners-and-members.md#owner-and-group-whose-work-is-it)) |
| **Category** | What the vulnerability is about: **Windows OS**, **Unix / Linux OS**, **Application**, **Software** *(new in 1.1.24)*, **Database**, … ([Categories](../findings/01-introduction.md#categories)) |
| **EOS / EOL** | **All findings**, **On end-of-life servers** *(new in 1.1.14)*, **End-of-life software** or **Without end-of-life software** ([below](#end-of-life-findings-and-end-of-life-servers)) |
| **Age** | A quick range of ages, or the days the findings were found, on a calendar ([below](#age)) |
| **Scanner**, **Scanner category** | Findings of these scanners, or scanner categories such as SAST or Infrastructure |
| **Tags** | Findings with these tags on the finding or on its asset |

**Scans run** and **Assets scanned** follow the **Organization**, **Asset**, **Owner**, **Group**, **Scanner** and
**Scanner category** filters only, and **EOS / EOL › On end-of-life servers** *(new in 1.1.14)* and **Asset type**
*(new in 1.1.15)*.

## Timeframe

*(new in 1.1.23)* **Timeframe** opens a calendar. On the left are the quick ranges: **Last 7 days**, **Last 14 days**,
**Last 30 days**, **Last 90 days**, **Last 180 days** and **Last 12 months**. On the right, the calendar to pick any
range of days, for example one quarter:

1. Click **Timeframe**. Click a quick range, or pick the first and then the last day on the calendar; one day and
   **Apply** keeps that day only. Days after today cannot be picked.
2. Click **Apply**: the page updates at once. **Clear** in the calendar goes back to the last 90 days.

* A picked range is a **Custom range**, both days included. The banner says so, for example "Custom range: **1 Jul
  2026 – 30 Sep 2026**".
* The range is kept in the address of the page, so a link or a bookmark opens the same range. The links out of every
  page keep it too: a number opens the findings of exactly those days.
* Counts for a range that ends before today stop at its last day.
* Links and bookmarks made before 1.1.23, with a quick range, still work.
* **Clear** next to **Apply** in the filter bar resets every filter, and the timeframe goes back to the last 90 days.
* Pages of widgets have no **Timeframe**: each widget sets its own dates ([below](#pages-of-widgets)).

<a name="asset-type-and-insights--endpoints"></a>

## Asset type and Statistics › Endpoints

*(new in 1.1.15)* **Asset type** scopes every number, chart, table and link of every Statistics page to the findings of
one asset type: **All asset types**, **Servers**, **Endpoints**, **Applications**, **Network devices**, **Cloud
resources**, **Containers** or **Repositories** ([Endpoints](../assets/08-endpoints.md#asset-types)). The banner then
says, for example, "Asset type: **Endpoints**", and every link opens the findings list with `asset_type`. The filter
stays when you switch between the pages.

**Statistics › Endpoints** in the sidebar opens **Leadership statistics** with **Asset type** **Endpoints**, so the
vulnerabilities of workstations and laptops can be followed on their own: their open findings, SLA compliance,
remediation and age. The **Statistics** button on **Scope › Endpoints › All** does the same.

![Statistics › Endpoints, Leadership statistics with Asset type Endpoints: the filter bar, the banner Last 90 days ·
Asset type: Endpoints, and the cards Open findings 26 (Critical 2,
High 18, Medium 5, Low 1), Risk bands, SLA compliance 73.1% (19 within SLA, 7 outside) and Fix progress with Scans run
13 and Assets scanned 11](../images/insights-asset-type.png)

## Age

*(new in 1.1.14)* **Age** opens a calendar. On the left are quick ranges: the age ranges of your aging methodology (by
default **0–30 days**, **31–60 days**, **61–90 days**, **91–180 days**, **181–365 days** and **Over 365 days**), then
**Older than 30 days**, **Older than 90 days** and **Any age**. On the right, two months to pick the days the findings
were found, for example those of one quarter:

1. Click **Age**. Click a quick range, or pick the first and then the last day on the calendar; one day and **Apply**
   keeps the findings found on that day. Days after today cannot be picked.
2. The line at the bottom repeats the choice, for example **2 Nov 2026 – 20 Nov 2026**.
3. Click **Apply**: the page updates at once. **Clear** goes back to **Any age**; Escape closes the calendar unchanged.

![The Age filter open: quick ranges on the left, the calendars of November and December 2026 with 2 to 20 November
picked, and the buttons Clear and Apply](../images/insights-age-calendar.png)

* A quick range keeps findings by their age, as **Settings › Risk & matching › Vulnerability aging** counts it
  ([Vulnerability aging methodology](../administration/08-vulnerability-aging.md)). When your administrator changes
  the age ranges, the quick ranges follow.
* Picked days are the dates the findings were found, both days included. A link then opens the findings list with
  `date_after` and `date_before`, shown as chips. **Timeframe** still sets the period of the charts over time and of
  what was closed; the found dates decide which findings are counted.
* A quick range clears picked days, and picked days clear a quick range.
* In 1.1.13 **Age** was a list with **Custom dates…**, which showed the fields **Found from** and **Found to**; an
  address bookmarked then opens the same filter now.

## Every number opens what it counted

Click a card, a chart element (a bar, a point, a slice) or a table cell, and the findings list opens with the page's
filters plus the condition of what you clicked. With **Organization: Retail**, **Critical & High Open Findings**
opens the open Critical and High findings of Retail only, and their number matches the card. The findings list shows
each filter as a chip ([Filters and saved views](../findings/06-filters-and-views.md)).

On every chart, the menu (⋮) offers **View as table** and **Download CSV**; some charts let you switch the chart type.
Tables have a **CSV** button. **Export as PDF** opens your browser's print dialog with a print layout; choose to save
as PDF there.

*(Changed in 1.1.21)* While Yaqiz is view only, for want of a valid license, the **CSV** and **Export as PDF** buttons
are not shown, **Download CSV** is refused, and superusers get no ⋮ button to change the menu
([View only](../administration/05-license.md#view-only)).

## End-of-life findings and end-of-life servers

**EOS / EOL** offers four choices:

| Choice | Keeps | Findings key |
|---|---|---|
| **All findings** | Every finding | — |
| **On end-of-life servers** *(new in 1.1.14)* | Every finding on a server whose operating system is past its end of support, and on the applications running on it, whatever the finding is about | `asset_end_of_life=true` |
| **End-of-life software** | The findings about software past its end of life or end of support, on any asset | `end_of_life=true` |
| **Without end-of-life software** | Every other finding | `end_of_life=false` |

* **On end-of-life servers** answers "what stays exposed on the servers that no longer get security fixes?": a missing
  patch, an outdated Java runtime or a web application flaw on a Windows Server 2012 R2 host all count, and so do the
  findings of the applications whose server it is
  ([Findings on end-of-life servers](../assets/05-operating-system-and-end-of-life.md#findings-on-end-of-life-servers)).
  Every number, chart and table of the page covers them, and the **Organizations** and **Assets** tables, **Scans
  run** and **Assets scanned** cover the end-of-life servers and their applications. The banner says **EOS /
  EOL: on end-of-life servers**.
* **End-of-life software** (called **Only end of life** in 1.1.13) keeps the findings flagged **End of life
  (EOS/EOL)**: findings about software past its end of life, such as a scanner's "Unsupported Version Detection", and
  the "Unsupported operating system" finding that Yaqiz adds for each end-of-life server
  ([Operating system and end of life](../assets/05-operating-system-and-end-of-life.md)). A missing patch on an
  end-of-life server is not such a finding.
* Addresses saved with `end_of_life` keep working. In 1.1.13, counting every finding on end-of-life servers needed a tag
  on the servers; the tag is no longer needed. To see the servers themselves, open the
  [End of life dashboard](04-end-of-life-dashboard.md).

The **Leadership** page also charts **Open findings by category**, with the end-of-life findings stacked on top of each
category, and **Open findings by age**: one bar per age range of the aging methodology, stacked by severity *(the
ranges follow the methodology since 1.1.14)*. A bar opens the findings of its range
([Vulnerability aging](07-vulnerability-aging.md#open-findings-by-age-and-average-age)).

![Leadership charts: open findings by category and by age](../user-guide/images/06-insights-categories.png)

<a name="changing-the-insights-menu"></a>

## Changing the Statistics menu

*(new in 1.1.18)* The superusers set the Statistics menu for everyone: the sidebar under **Statistics**, the tabs above
the filter bar and the search (Ctrl K) show the same pages in the same order, except pages shown to chosen people only
([Who sees a page](#who-sees-a-page)). Superusers change it from the **⋮** button at the top right of any Statistics
page: **Add page**, **Page settings** (it was **Rename page** before 1.1.21), **Manage pages** and **Remove page** (or
**Delete page** on a page you added). Everyone else sees the menu the superusers set, without the ⋮ button, and every
page shows only the organizations and assets they may see.

**Manage pages** lists the menu in its order:

* under each name, the kind of page and who sees it: **Everyone**, or for example **2 people and 1 group** with a lock
  *(new in 1.1.21)*;
* the arrows move a page up or down;
* the pencil renames a page;
* the lock opens the page's settings: its name, description and who sees it *(new in 1.1.21)*;
* the bin removes a built-in page or deletes a page you added, after you confirm;
* **Removed built-in pages** lists the built-in pages taken out of the menu, each with **Restore**, which puts the page
  back at the end of the menu;
* **Add page** adds a page of widgets.

![Manage Statistics pages: the seven built-in pages, each shown to Everyone, and Board view, a page of widgets shown
to 1 person; each with arrows, a pencil, a lock and a bin](../images/insights-manage-pages.png)

*(Fixed in 1.1.19)* No two pages of the menu can have the same name, whatever the letter case: "The Statistics menu
already has a page with this name." A description takes up to 500 characters.

### Who sees a page

*(new in 1.1.21)* **Add page** and **Page settings** have **Visible to**:

* **Everyone**: the page is in everyone's menu;
* **Only chosen people and groups**: the page is in the menu of the people you tick and of the members of the groups
  you tick. Search by name to find them. Others do not see it in their menu, and its address tells them it is not in
  their menu.

![Page settings of Board view: Name, Description, and Visible to set to Only chosen people and groups, with one person
ticked](../images/insights-page-visible-to.png)

Superusers see every page. What a page shows still follows each person's permissions: choosing someone shows them the
page, not findings they may not see. Together with a role's [Short menu](../administration/01-users-groups-roles.md#short-menu-new-in-1121),
this gives executives a simple menu with the pages meant for them.

### Built-in pages

**Leadership**, **Risk**, **Coverage**, **Fix progress**, **Aging**, **Sources** and **Endpoints** keep their content.
A superuser can rename them, give them a description of your own (shown under the title instead of the built-in one;
empty keeps it), move them and remove them. A removed page is kept for **Restore**, and an upgrade does not bring it
back. *(Fixed in 1.1.19)* When another page of the menu has its name by then, **Restore** asks you to rename that page
first: "The Statistics menu already has a page named “Aging”. Rename that page first, then restore this one." Someone
who opens the address of a removed page, from a bookmark for example, sees that it was removed from Statistics.

*(Renamed in 1.1.29)* **Leadership**, **Risk**, **Coverage**, **Fix progress** and **Sources** were called
**Executive**, **Priority**, **Program**, **Remediation** and **Tool** before 1.1.29. The upgrade renames a built-in
page only while it still has its old name: a name a superuser gave it is kept. The addresses of the pages stay the same
(`/insights/executive`, `/insights/priority`, `/insights/program`, `/insights/remediation` and `/insights/tool`), so
bookmarks keep working.

### Pages of widgets

**Add page** asks for a name, a description and what to start with: **An empty page**, or the widgets of one of your
dashboards. The page is added at the end of the menu and opens; an empty page opens ready for its first widget.

A page of widgets works like a [dashboard](03-dashboards.md): **Edit page** adds widgets from the same catalog, and
lets you move, resize and configure them; **Save** keeps the changes for everyone, **Cancel** drops them. The Statistics
filters of the page (**Organization**, **Asset**, **Asset type**, **Owner**, **Group**, **Category**, **EOS / EOL**,
**Age**, **Scanner**, **Scanner category** and **Tags**) narrow every widget, and every number and chart opens what it
counts with those filters. A widget sets its own dates, so these pages have no **Timeframe**. **Export as PDF** prints
the page.

![The page of widgets Endpoint health filtered by the organization Payments Platform: Endpoints 5, Endpoints with open
Critical/High findings 5, Open findings on endpoints 7, Endpoints not seen in 30 days 2, Endpoints on an end-of-life
operating system 1, and the charts Open findings on endpoints by severity and Most vulnerable endpoints
(top 10)](../images/insights-widget-page.png)

**Delete page** deletes a page you added and its widgets for everyone. It cannot be undone; the dashboard it started
from is not changed.

Every change to the menu is recorded in **Settings › Audit logs** (object type *insightspage*). The menu holds at most
50 pages, removed built-in pages included.

## Related

* [Vulnerability aging](07-vulnerability-aging.md)
* [Endpoints](../assets/08-endpoints.md): asset types, **Scope › Endpoints** (**All**, **Vulnerabilities**,
  **Uploads**) and the **Endpoints** dashboard
* [Dashboards](03-dashboards.md) and [Reports and schedules](05-reports-and-schedules.md)
* [Filters and saved views](../findings/06-filters-and-views.md)
* [Filter queries](../support/02-filter-queries.md#3-statistics-filters-and-their-findings-keys): the Statistics
  parameters and their findings keys.
