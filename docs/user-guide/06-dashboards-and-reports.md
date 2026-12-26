# 6. Dashboards and reports

Yaqiz gives you several views of your vulnerability program: the Command Center on the home page, dashboards that
you build from widgets, the Statistics pages, and a personal task list. When you need a document, Reports turns
layouts into HTML, PDF *(new in 2.1.0)*, CSV, Excel or JSON files, on demand or on a schedule. Every number you see is
limited to the organizations and assets that you may view.

In this chapter:

* [Home: the Command Center](#home-the-command-center)
* [Dashboards](#dashboards)
* [Statistics](#statistics)
* [My tasks](#my-tasks)
* [Reports](#reports)
* [Calendar](#calendar)
* [Exporting lists and charts](#exporting-lists-and-charts)

## Home: the Command Center

**Workspace › Home** shows how findings flow from your scanners to a fix; [chapter
1](01-first-steps.md#home-the-command-center) introduces the page. Choose the time window at the top right: **7d**,
**30d**, **90d** or **1y**, or *(new in 1.1.23)* **Custom** to pick any period on a calendar: click the first and the
last day, then **Apply**. Each number is compared with a period of the same length just before, and the **Flow** card
names both ([Time window](../reports/01-home-and-posture.md#time-window)). Every number and bar opens the findings or
assets it counted, over the same window: **Processed**, **Unique after dedupe**, **Resolved**, **Top sources**, **Needs
attention** (known exploited findings included), **In progress** (ticketed findings included), **Vulnerable assets** and
**Assets scanned** as much as the severity counts.

* **Posture Score**: a score out of 1000. The bands are **Strong** (800 and above), **Needs attention** (600 to 799) and
  **At risk** (below 600). The score adds five parts: **Open severity burden** (up to 300 points), **SLA posture**
  (200), **Coverage confidence** (200, assets scanned in the last 90 days), **Exploit pressure** (150, open known
  exploited findings and EPSS) and **Automation health** (150, how much triage is done by playbooks rather than by
  hand). A part marked *(neutral)* has no data of its own yet, and unknown does not count as good: a neutral **SLA
  posture** or **Exploit pressure** earns the same share of its points as **Coverage confidence**, and a neutral
  **Automation health** earns half of its points. Scanning one asset out of ten and finding nothing therefore does not
  score better than scanning them all and finding issues. Yaqiz 1.1.9 introduced this calculation, so scores changed
  with the upgrade.
* **No score yet**: the Posture Score card says this instead of showing a score as long as none of the assets you can
  see has been scanned, and offers **Upload scan** and **Connect a scanner**. **Weakest posture area** then says
  "scan your assets to get a score".
* **Flow**: **Processed** findings in the window, **Unique after dedupe**, **Ready to work** (open Urgent and Needs
  action findings) and **Resolved**, with the median days to fix. Below are **Top sources** (findings per scanner)
  and **Open by risk**.
* Tiles: **Needs attention** (open past-SLA Critical and High findings, or open known exploited ones; *since 2.2.2*
  without those whose attack a control blocks and whose risk is Medium or Low), **Open findings** by severity,
  **Vulnerable assets**, **In progress**, **Assets scanned**, **Accepted risk**, **Reduced with controls** (*changed in
  2.2.2*: the open findings with a [control](04-working-with-findings.md#controls) in place; before, the accepted risks
  with the decision **Reduce**) and **Weakest posture area**. The last tile names the part of the Posture Score whose
  improvement raises the score most.
* **Snapshot** *(new in 1.1.23)*: the whole installation at a glance, as it is now. **Assets** by type, end-of-life
  servers and endpoints, never scanned and not seen for 30 days; **Open findings** by severity, known exploited, past
  SLA and *(changed in 1.1.28)* **Critical / High, no owner** (no owner team and no assignee); **Software** and the
  CVEs that affect it; **Fix progress** (tickets, accepted risks, resolved in the period); **Connected tools**
  enabled and in error; and **Advisories**. Every number opens the list of exactly what it counted
  ([Snapshot](../reports/01-home-and-posture.md#snapshot)).

When Yaqiz holds no findings yet, a **Get started** card suggests ways to bring in data.

## Dashboards

**Workspace › Dashboards** shows one dashboard at a time. Pick another one from the drop-down list in the page title.
Yaqiz ships eight starter dashboards, **Default Dashboard**, **Risk & Exploitability**, **End of life (EOS/EOL)**,
**Endpoints**, **Ownership** (since 1.1.20) and, since 1.1.23, **Servers**, **Software** and **Application
vulnerabilities**, listed by their names (since 1.1.17 without *(template)* after them). **Default Dashboard** opens
first. Everyone sees them, but only superusers can change them. Dashboards that you create are yours: other users do
not see them.

*(new in 1.1.23)* Three more starters, each number opening the list of exactly what it counted
([Dashboards](../reports/03-dashboards.md#the-servers-dashboard)):

* **Servers**: Windows, Unix/Linux and unknown-OS servers, their open findings, end-of-life servers and support ending
  in the next 90 days, known exploited and past-SLA findings, and the most vulnerable Windows and Unix/Linux servers.
* **Software**: the software inventory, what CVEs affect, installations, the vendors and products with the most CVEs,
  and the findings of the software check.
* **Application vulnerabilities**: findings on applications and from application-security scanners (SAST, SCA, DAST,
  secrets …), by severity, scanner category, application and CWE.

The **End of life (EOS/EOL)** and **Servers** dashboards count only assets whose **Asset type** is **Server**
*(new in 1.1.23)*. Give your servers that type with **Bulk edit…**
([End of life dashboard](../reports/04-end-of-life-dashboard.md#which-assets-count-as-servers-new-in-1123)).

*(new in 1.1.20)* **Ownership** shows how many vulnerabilities are open under each group and each person, by severity:
your own open findings, *(changed in 1.1.28)* **No owner — Critical and High** (the open Critical and High findings
with no owner team and no assignee), those past their SLA, and tables with a row per owner group or owner and a column
per severity. The last row, **No group** or **No person**, counts what nobody owns and opens those findings. A finding
owned by two groups counts in both rows; the totals count it once. *(New in 1.1.28)* Below the tables, **Assets
without a server owner**, **Databases without a database owner** and **Applications without an application owner**
count the assets with no owner, or one who cannot see the asset (owners left empty on purpose do not count), and
**Open vulnerabilities with no owner** the open findings nobody owns
([The Ownership dashboard](../reports/03-dashboards.md#the-ownership-dashboard)).

To build your own dashboard:

1. Open a starter dashboard and click **Customize a copy**, or open the menu (⋮) and choose **New dashboard**, enter a
   **Name** and click **Create**.
2. Click **Customize** if the dashboard is not already in edit mode, then click **Add widget**.
3. Enter a **Title** and choose the **Widget type**: **Count tile**, **Table** *(new in 1.1.20)*, **Pie**, **Donut**,
   **Bar**, **Horizontal bar**, **Stacked bar**, **Line**, **Area**, **Radar**, **Top records** or **Text**. A **Table**
   has **Rows** and **Columns**, for example **Owner group** × **Severity**, with a **Total** column and an **All
   findings** row ([Table](../reports/03-dashboards.md#table)).
4. Choose the **Data model** (**Findings**, **Assets**, **Assessments**, **Scans** or, new in 1.1.23, **Software**). For
   charts, choose **Group by** and optionally **Split series by**, **Time bucket** (for date groupings) and **Limit**.
   For findings, **Category** groups by vulnerability category (Windows OS, Web, Application, Software, …), **Scanner
   category** by the category of the scanner (SAST, Infrastructure, …), and **Owner group** and **Owner** *(new in
   1.1.20)* by the groups and people that own the findings (*changed in 1.1.28*: only the owner team and the assignee
   own a finding), and **Owner set** *(new in 1.1.28)* by how they got their owner. *(new in 1.1.23)* Assets group by
   **Operating system family** (Windows, Unix/Linux, Other, Unknown), and findings by the family of their asset.
   *(new in 1.1.28)* Assets also group by **Server owner**, **Database owner**, **Application owner** and **Business
   owner**. Software groups by **Vendor**, **Product**, **Organization** or
   **Worst severity**, and its **Count** is **Software**, **Installations** or **Distinct CVEs**. For **Top records**,
   choose **Rank by**, **Order** and a **Limit** (1 to 100). For a **Count tile**, set a **Unit label** and **Color**.
5. In **Filters (JSON, same keys as the list pages)**, narrow the data, for example
   `{"is_open": "true", "severity": "Critical,High"}`. *(new in 1.1.23)* Under the box, click one of the **Examples**
   (such as **Open Critical and High** or **End-of-life servers**) to fill it in, or click the keys listed under it to
   add them. A key the data model does not filter by is flagged as you type and refused when you save, with what to use
   instead: "Unknown filter: severty. Did you mean severity?" Every key, with more than 60 ready-made queries for
   widgets and report blocks, is in the support guide: [Filter queries](../support/02-filter-queries.md).
6. Click **Save widget**. Drag widgets by their title and resize them from the corner, then click **Save**.

The widget menu (⋮) offers **Refresh** and **Download CSV**, and in edit mode **Configure** and **Remove**. Click a
count tile to open the findings list with the widget's own filters, or a bar or slice of a finding chart to open the
findings of that bar or slice (by severity, status, risk, category, scanner, assignee, tags, environment or date). The
dashboard menu also has **Duplicate** and, on your own dashboards only *(changed in 1.1.19)*, **Set as my default**
(marked ★ in the list) and **Delete**. A dashboard holds at most 100 widgets.

![The Default Dashboard with count tiles and charts](images/06-dashboard.png)

## Statistics

**Workspace › Statistics** has seven built-in pages that answer standard questions about your program (**Aging** is new
in 1.1.14 and **Endpoints** in 1.1.15); since 1.1.18 superusers can rename, move and remove them and add pages of their
own (see **Your own Statistics pages** below). *(Changed in 2.0.0)* Statistics was called Insights. All pages share a
filter bar: **Timeframe** (last 7, 14, 30, 90 or 180 days, or the last 12 months; 90 days by default; *new in 1.1.23*,
any range of days picked on a calendar, kept in the page's address so that a link or bookmark opens the same range),
**Organization**, **Asset**, **Asset type** (new in 1.1.15: **All asset types**, **Servers**, **Endpoints** …),
**Owner**, **Group**, **Category**, **EOS / EOL**, **Age**, **Scanner**, **Scanner category** and **Tags**. Click
**Apply** to use the filters and **Clear** to reset them. The filters stay in place when you switch between the pages.

* **Owner** and **Group** show the work of one person or one team. *(Changed in 1.1.28)* Only the owner team and the
  assignee own a finding. **Owner** keeps the findings assigned to the person, and those whose **Owner team** is one of
  their groups while nobody is assigned. **Group** keeps the findings whose **Owner team** is the group, and those
  assigned to one of its members while no team owns them. Being a member of an asset or its organization no longer
  counts, so the numbers of a person or a group can be lower than before 1.1.28, and findings with neither an owner
  team nor an assignee count for nobody ([chapter 2](02-inventory.md#give-access-to-many-assets)).
* **Category** is what the vulnerability is about: **Windows OS**, **Unix / Linux OS**, **Application**, **Software**
  *(new in 1.1.24)*, **Web (servers, CMS, web apps)**, **Database**, **Network / hardware**, **TLS & configuration** or
  **Other**. Yaqiz works it out for every finding from its title, its library, the scanner's own category, the
  host's operating system and the kind of scanner; where it is wrong, change it on the finding
  ([chapter 4](04-working-with-findings.md#categories-and-end-of-life-software)). Since 1.1.24 installed programs
  (browsers, Java, Office, Adobe …) are **Software**, so **Application** shows fewer findings than before.
* **EOS / EOL** shows **On end-of-life servers** (every finding on a server whose operating system is past its end
  of support, and on the applications running on it; new in 1.1.14), **End-of-life software** (the findings about
  software past its end of life or end of support) or the findings **Without end-of-life software**. In 1.1.13 and
  earlier the last two were called **Only end of life** and **Without end of life**.
* **Age** *(a calendar since 1.1.14)* offers quick ranges on the left and two months on the right: pick a quick range,
  or the first and last day the findings were found, then click **Apply**. The quick ranges follow the age ranges of
  **Settings › Risk & matching › Vulnerability aging** ([Vulnerability aging](../reports/07-vulnerability-aging.md)); by
  default they count the days since a finding was found: **0–30 days**, **31–60 days**, **61–90 days**, **91–180 days**,
  **181–365 days**, **Over 365 days**, **Older than 30 days** or **Older than 90 days**.

**Scans run** and **Assets scanned** follow the **Organization**, **Asset**, **Owner**, **Group**, **Scanner** and
**Scanner category** filters.

On every chart, the menu (⋮) offers **View as table** and **Download CSV**, and some charts let you switch the chart
type. Tables have a **CSV** button. **Export as PDF** opens your browser's print dialog with a print layout; choose to
save as PDF there.

**Every number opens what it counted.** Click a card, a chart element (a bar, a point, a slice) or a table cell, and the
findings list opens with the page's filters (organization, asset, owner, group, scanner, scanner category, tags,
category, end of life, age and timeframe) plus the condition of what you clicked. With **Organization: Retail**,
**Critical & High Open Findings** opens the open Critical and High findings of Retail only, and their number matches the
card. The findings list shows each filter as a chip
([chapter 4](04-working-with-findings.md#find-the-findings-you-need)).

* **Leadership** (called **Executive** before 1.1.29): *How is our posture overall?* A summary strip, open findings by
  severity over time, the status mix, past-SLA findings by organization and asset, mean time to remediate, average age
  by severity and risk, and open findings by category and by age. The **Organizations** and **Assets** tables show open
  findings per severity, Urgent and Needs action counts, **Past SLA**, **SLA %**, **Fixed** and **MTTR (d)** for each
  organization and asset.
* **Risk** (called **Priority** before 1.1.29): *Where does risk concentrate, and what do we fix first?* Open findings
  by risk band, the priority distribution, risk over time, average age by risk and **Fixed within SLA by risk**. The
  **Top assets**, **Top libraries** and **Top hosts** tables rank where the Urgent and Needs action findings are.
* **Coverage** (called **Program** before 1.1.29): *Is the program productive, and how much noise do we remove?*
  Findings fixed per period, noise by category, scans run, assets scanned, **Noise reduction & hours saved** from
  deduplication and false positives, and scans by scanner.
* **Fix progress** (called **Remediation** before 1.1.29): *Are we keeping up?* The cards **Total Open Findings**,
  **Critical & High Open Findings**, **Fixed** (the findings closed in the timeframe), **Fixed Within SLA** (the share
  of those closed before their SLA due date), **Highly Exploitable Findings** (EPSS 20% or more, or known exploited) and
  **Open Past SLA**; then the open backlog over time and the part of it past SLA, **Velocity** (opened versus closed per
  period), mean time to remediate, risk accepted over time, past-SLA findings by organization and asset, and average age
  by severity.
* **Aging** *(new in 1.1.14)*: *How old is the backlog?* The open findings by severity and age range (each cell
  opens its findings), the average and median age, the aged findings and their share per severity, and the 10 oldest
  open findings, as of today ([Vulnerability aging](../reports/07-vulnerability-aging.md)).
* **Sources** (called **Tool** before 1.1.29): *What does each scanner contribute?* Severity by scanner, false
  positives by scanner, EPSS by scanner, a **Scanners** table, and **Severity by scanner, monthly** with severity and
  risk counts per scanner and month.
* **Endpoints** *(new in 1.1.15)*: the **Leadership** page with **Asset type** set to **Endpoints**, for your laptops
  and desktops ([Statistics › Endpoints](../reports/02-insights.md#asset-type-and-statistics--endpoints)).

The built-in pages keep a name that a superuser gave them; only the names left as shipped changed in 1.1.29.

![Leadership statistics with the filter bar, the summary strip and the first charts](images/06-insights-executive.png)

![Fix progress statistics filtered by the organization Payments Platform: the cards Total Open Findings 69, Critical & High Open Findings 35, Fixed 114 closed in the timeframe, Fixed Within SLA 67.26% (76 of 113), Highly Exploitable Findings 6 and Open Past SLA 26, above the charts Open findings over time and Velocity](images/06-insights-remediation.png)

Two charts of the **Leadership** page show where the open findings are and how old they are:

* **Open findings by category**: one bar per category that has open findings, with the end-of-life findings
  (**Open, end of life (EOS/EOL)**) stacked on top, so you see who has to fix what.
* **Open findings by age**: the open findings by days since they were found, from **0-30 days** to **Over 365 days**,
  stacked by severity: the aging of the backlog. Since 1.1.14 the ranges and ages follow the aging methodology.

Click a bar to open those findings.

![Leadership statistics charts Average age by severity, Average age by risk, Open findings by category and Open findings by age](images/06-insights-categories.png)

**Your own Statistics pages** *(new in 1.1.18)*. Superusers set the Statistics menu for everyone with the **⋮** button
at the top right of any Statistics page. **Add page** adds a page of widgets, empty or with the widgets of a dashboard;
**Edit page** changes its widgets as on a dashboard, and the Statistics filters of the page narrow every widget. **Page
settings** (called **Rename page** before 1.1.21), **Manage pages** (move, rename, choose who sees a page, remove,
restore) and **Remove page** work on the built-in pages too, whose content stays as it is; a removed built-in page can
be restored. **Delete page** deletes a page that was added, with its widgets, for everyone; it cannot be undone. A page
of widgets has no **Timeframe**: each widget sets its own dates. Every change to the menu is recorded in the audit log.
Everyone else sees the pages the superusers chose. See
[Changing the Statistics menu](../reports/02-insights.md#changing-the-statistics-menu).

**A page for chosen people** *(new in 1.1.21)*. In **Add page** or **Page settings**, **Visible to** › **Only chosen
people and groups** puts the page only in the menu of the people and groups you tick, for example a board view for the
executives. Superusers see every page, and the page still shows each person only what they may see.

![Page settings with Visible to set to Only chosen people and groups](../images/insights-page-visible-to.png)

## My tasks

**Workspace › My tasks** collects the findings assigned to you, the reviews you were asked for, and the accepted risks
and controls *(new in 2.2.2)* that need your decision. [Chapter 1](01-first-steps.md#my-tasks) walks through the page.
For team leads, four parts matter most:

* **Waiting on others** (counter and section) lists the reviews that you requested and that are still open.
* **My team's queue** counts the open findings owned by your groups. Click **Open team queue** to see them in the
  findings list. *(Changed in 1.1.28)* It counts as the **Group** filter does: the owner team and the assignee only,
  never the members of an asset ([chapter 2](02-inventory.md#give-access-to-many-assets)).
* **Unclaimed team work** *(new in 1.1.28)* lists the open findings your teams own that nobody has taken. **Take it**
  assigns one to you, and your team stays its owner team.
* **Shortcuts** include **Urgent findings without an owner** (called **Unassigned urgent findings** before 1.1.28),
  the open Urgent findings that nobody owns yet.

*(New in 2.1.0)* Retests are not listed here: when you are asked for one, the alert bell says "Retest requested:" and
the title of the finding, and the alert opens the finding ([Retest a fix](../findings/02-statuses.md#retest-a-fix)).

## Reports

**Workspace › Reports** has three pages: **Created**, **Layouts** and **Scheduled**. *(Changed in 2.0.0)* They were
**Overview › Reporting › Generated**, **Templates** and **Schedules**, and report templates are now called layouts. A
report shows only data that the person who generates it may view.

### Generate a report

You need the **Generate reports** permission. The Analyst, Maintainer and Owner roles include it, on any organization or
asset.

1. Open **Workspace › Reports › Created** and click **Generate report**.
2. Choose a **Layout**, or keep **None — default quick report**. The quick report has a cover, open-finding metrics,
   a risk chart and the table of open findings.
3. Optionally change the **Title**. It defaults to the layout name.
4. Choose the **Format**: **HTML (printable)**, **PDF** *(new in 2.1.0)*, **CSV**, **Excel (XLSX)** or **JSON**.
5. Optionally enter **Runtime filters (JSON)**. They use the finding filter keys of the Findings page, for example
   `{"organization": "2", "severity": "Critical,High"}`, and apply on top of each block's own filters: both hold, so
   they narrow a block and never widen it. On an **Assets table**, only the organization, asset, asset name, asset
   tags, business criticality and internet-accessible keys apply. The category,
   end-of-life and age filters work here too, for example `{"category": "windows_os", "end_of_life": "true"}` for
   Windows findings about end-of-life software. *(new in 1.1.23)* Ready-made examples and the keys you can use are
   listed under the box; click one to use it.
6. Click **Generate**. *(Changed in 2.2.0)* Yaqiz builds the report in the background: the dialog shows it as
   **Queued** or **Running**, and you can go on working. Click **Done** to close the dialog.
7. When the alert bell says "Report ready:" and the title of your report, reload the **Created** page and click **Open**
   (HTML only) or **Download** on the row of the report.

The **Created** list shows the reports that you requested, with their layout, format, status (**Queued**, **Running**,
**Done** or **Failed**, with the reason) and dates. The list does not refresh by itself: reload the page to see the new
status. Use **Open** and **Download** again later, or **Delete** from the row menu. *(new in 1.1.19)* The footer of an
HTML or PDF report names your team, for example "Generated by Yaqiz for Product Security on …", when your administrator
set the **Team name**.

*(New in 2.2.2)* While a control lowers the risk of a finding, reports give both levels, for example "Medium (Urgent
without the control)", and charts by risk count the lower one.

![Generate report dialog](images/06-generate-report.png)

### Layouts

**Workspace › Reports › Layouts** (page **Report layouts**) lists the layouts, which are shared with everyone. Anyone
can **View** a layout, and with the **Generate reports** permission you can click **Generate**. Creating and changing
layouts needs the **Manage write-ups and report layouts** (`config.templates`) permission. A new installation has no
report layouts until someone creates one; the **Executive vulnerability summary** in the screenshot below is sample
data.

1. Click **New layout**. Enter a **Name**, a **Default format** and a **Description**.
2. Under **Add block**, click the blocks you need: **Cover page**, **Heading**, **Text**, **Metrics**, **Findings
   table**, **Finding details**, **Assets table** and **Chart**. Each block has its own settings, such as columns,
   maximum rows or filters. Reorder blocks with the arrows. A **Findings table** shows up to 5,000 rows, **Finding
   details** up to 1,000 findings and a **Chart** up to 1,000 bars; a filter key the block does not know is flagged and
   refused when you save.
3. Click **Preview** to render the report, optionally with runtime filters. Then click **Save**.

HTML and PDF reports show every block. CSV, Excel and JSON reports contain the tabular blocks only (**Metrics**,
**Findings table**, **Finding details**, **Assets table**). A layout holds at most 100 blocks. Deleting a layout also
deletes its schedules; reports already generated are kept.

**Your logo and color** *(new in 2.2.0)*. Under **Settings › System settings**, section **Banners**, an administrator
sets the **Report logo**, which the **Cover page** block shows above the title, and the **Report accent colour** of the
line under the cover and of the charts. Both apply to every HTML and PDF report generated from then on
([Logo and accent color](../reports/05-reports-and-schedules.md#logo-and-accent-color-new-in-220)). *(Changed in 2.2.0)*
Charts are drawn as graphics: bars, or a line over time for a date grouping with a **Time bucket**.

![Report layout editor with blocks and the Add block panel](images/06-report-template.png)

### Scheduled

**Workspace › Reports › Scheduled** (page **Scheduled reports**) creates a report from a layout at a fixed interval and
emails it.

1. Click **New schedule** and choose the **Layout**. **Name** is filled in for you. *(Changed in 1.1.19)* **New
   schedule** is offered only with the **Generate reports** permission; schedules you made earlier can still be
   deleted without it.
2. Set **Run every (hours)**, from one hour to a year (8,784 hours), or choose **Hourly**, **Daily**, **Weekly**,
   **Every 2 weeks** or **Every 30 days**.
3. Choose the **Format**, for example **PDF** *(new in 2.1.0)*, and enter **Recipients**: up to 50 email addresses,
   separated by commas, for example `ciso@example.com, appsec@example.com`.
4. Optionally enter **Runtime filters (JSON)**, then click **Create schedule**.

Yaqiz checks for due schedules every 15 minutes, so the first report arrives shortly after you create the schedule.
The report is generated as you: you need the **Generate reports** permission, and the report shows what you may view.
Each report is attached to the email and also listed under **Created** with the schedule name and date. If no mail
server is configured, recipients receive nothing; an administrator can check this under **Settings › System status**.
Use the **Enabled** switch to pause a schedule; **Next run** shows when it runs again.

### How long reports are kept

*(Changed in 2.2.1)* Reports stay under **Created** until you delete them. Only when a server administrator sets a
limit, an age in days or a number of reports for each user, does Yaqiz delete the older ones, once a day. 2.2.0 deleted
reports older than 90 days on its own ([How long reports are
kept](../reports/05-reports-and-schedules.md#how-long-reports-are-kept-changed-in-221)).

## Calendar

**Workspace › Calendar** shows assessment schedules and scans on the assets you can see, one month at a time.

* Move between months with the arrows, or click **Today** to return to the current month.
* Use the **Assessments** buttons (**Manual**, **Pipeline**) to choose assessment types, and **Show scans** to show or
  hide scans. Colors show the status (**Planned**, **In progress**, **On hold**, **Done**); the legend is below the
  calendar.
* Point at an entry to see its asset, status, dates and owner. Click a day number to list everything on that day, then
  click an entry to open it.
* *(new in 1.1.26)* An administrator can turn the calendar off with **Calendar** under **Settings › System settings**.
  It then leaves the menu and the search, and the page, opened from a bookmark or a link, says "The calendar is
  turned off".

## Exporting lists and charts

| Where | How | What you get |
|---|---|---|
| **Findings** (any list) | **Export** › **Export as CSV**, **Export as XLSX** or **Export as JSON** | All findings that match the current filters, up to 50,000. Only findings of assets that you may export (Analyst role and above) |
| **Scope › Assets › All** | **CSV (page)** | The assets on the current page |
| **Workspace › Statistics** | Chart menu › **Download CSV**; **CSV** on tables; **Export as PDF** | One chart or table; the whole page as PDF |
| **Workspace › Dashboards** | Widget menu › **Download CSV** | The data of one chart widget |
| **Workspace › Reports** | **Format** when you generate a report | PDF *(new in 2.1.0)*, printable HTML, CSV, Excel or JSON |

*(New in 1.1.21)* While Yaqiz has no valid license, it is view only: exports, generated reports and report previews are
refused and their buttons are not shown
([chapter 1](01-first-steps.md#what-you-can-see-permissions-and-optional-features)).

Next: [7. Administration](07-administration.md)
