# Reports and schedules

[Documentation](../README.md) › [Metrics & Reports](README.md)

A report turns a report layout into a file: printable HTML, PDF *(new in 2.1.0)*, CSV, Excel or JSON. You generate it on
demand, or a schedule generates it at a fixed interval and emails it. This page explains how to generate a report, how
layouts are built from blocks (with the asset columns, asset charts and the **Asset OS** column of 1.1.13, the **Age
range** grouping and the findings on end-of-life servers of 1.1.14, the asset type and endpoint columns of 1.1.15, and
the examples under every filters field of 1.1.23), how to put your logo and accent color on reports *(new in 2.2.0)*,
how runtime filters narrow a report, how schedules work, how long reports are kept *(changed in 2.2.1)*, and the other
ways to export data. The keys of every filter box are listed
in [Filter queries](../support/02-filter-queries.md#6-report-blocks). *(Changed in 2.0.0)* Report templates are now
called report layouts.

**Workspace › Reports** has three pages: **Created**, **Layouts** and **Scheduled**. A report shows only data that
the person who generates it may view: the assets on which they hold the **Generate reports** permission.

## Generate a report

You need the **Generate reports** permission. The Analyst, Maintainer and Owner roles include it.

1. Open **Workspace › Reports › Created** and click **Generate report**.
2. Choose a **Layout**, or keep **None — default quick report**: a cover, open-finding metrics, a risk chart and
   the table of open findings.
3. Optionally change the **Title**. It defaults to the layout name.
4. Choose the **Format**: **HTML (printable)**, **PDF** *(new in 2.1.0)*, **CSV**, **Excel (XLSX)** or **JSON**.
5. Optionally enter **Runtime filters (JSON)**, for example `{"organization": "2", "severity": "Critical,High"}`
   ([below](#runtime-filters)).
6. Click **Generate**. *(Changed in 2.2.0)* Yaqiz builds the report in the background, so a large report no longer keeps
   you waiting: the dialog shows it as **Queued** or **Running**. Click **Done** to close the dialog.
7. When the alert bell says "Report ready:" and the title of your report, reload the **Created** page and click **Open**
   (HTML only) or **Download** on the row of the report.

The **Created** list keeps the reports you requested, with their layout, format, status and dates; use **Open** and
**Download** on a row, or **Delete** in its row menu, later. Reports stay in the list until somebody deletes them
([How long reports are kept](#how-long-reports-are-kept-changed-in-221)).

The status goes from **Queued** and **Running** to **Done**, or to **Failed** with the reason below it (a failed report
sends no alert). The list does not refresh by itself: reload the page to see the new status. When a report stays
**Queued**, an administrator should check **Background jobs** under **Settings › System status**
([System status](../administration/06-system-status-and-audit.md#system-status)).

![Generate report dialog](../user-guide/images/06-generate-report.png)

*(new in 2.1.0)* A **PDF** report looks like the HTML report, on A4 pages. A table with many columns gets narrow on
paper, so choose the columns your readers need ([Findings table columns](#findings-table-columns)). Before 2.1.0 the
format **HTML** was called **HTML (printable, use Print to PDF)**; you can still print an HTML report from the browser.

*(Changed in 2.2.0)* A script that generates a report through the API gets it back before it is built, with the `status`
`queued`. It has to ask for the report again until the `status` is `done` or `failed`
([API queries](../support/03-api-queries.md#generate-a-report-changes-data)).

## Report layouts

**Workspace › Reports › Layouts** lists the report layouts, which are shared with everyone. Anyone can **View** a
layout; with **Generate reports** you can click **Generate**. Creating and changing layouts needs the **Manage
write-ups and report layouts** (`config.templates`) permission. A new installation has no layouts.

1. Click **New layout**. Enter a **Name**, a **Default format** and a **Description**.
2. Under **Add block**, click the blocks you need. Reorder them with the arrows, duplicate or remove them.
3. Fill in the settings of each block (below).
4. Click **Preview** to render the report in the browser, optionally with **Runtime filters (JSON, optional)**.
5. Click **Save**.

| Block | Settings |
|---|---|
| **Cover page** | **Title** (empty: the report title), **Subtitle**; shows your logo *(new in 2.2.0)* ([below](#logo-and-accent-color-new-in-220)) |
| **Heading**, **Text** | **Text**; **Text (Markdown)** for paragraphs, `#` sub-headings, `-` lists and code fences |
| **Metrics** | **Filters (JSON)**: tiles of open findings per severity, past SLA and known exploited |
| **Findings table** | **Section header**, **Maximum rows** (1 to 5,000), **Columns**, **Filters (JSON)** |
| **Finding details** | **Section header**, **Maximum findings** (1 to 1,000), **Include public notes**, filters |
| **Assets table** | **Section header**, **Columns**, **Asset filters (JSON)** |
| **Chart** | **Section header**, **Chart of**, a grouping, **Time bucket**, **Maximum bars** (1 to 1,000), filters |

HTML and PDF reports show every block; CSV, Excel and JSON contain the tabular blocks only (**Metrics**, **Findings
table**, **Finding details**, **Assets table**). A layout holds at most 100 blocks. A filter key the block does not know
is flagged and refused when you save ("Block 1: Unknown filter: …").
*(Changed in 1.1.19)* So is a value the filter can never take, which would make every report of the layout fail: "Block
1: severity: Unknown value 'Bogus'. Use one of: Critical, High, Medium, Low, Info." Layouts saved earlier with such a
value can still be opened and changed. Two layouts cannot have the same name, nor names that differ only in letter
case *(since 1.1.19)*: "A report layout with this name already exists." Deleting a layout also deletes its
schedules; reports already generated are kept.

*(new in 1.1.23)* Every filters (JSON) field of a block, of **Preview**, of **Generate report** and of a schedule shows
**Examples:** under it, such as **Open Critical and High** or **Past SLA**: click one to fill it in. The keys the field
takes are listed as buttons ("Keys of findings: …"); click one to add it. A key that does not exist says what to use
instead ("Unknown filter: severty. Did you mean severity?"), with a button that renames it
([Filters (JSON)](03-dashboards.md#examples-and-keys-new-in-1123)).

![Report layout editor with blocks and the Add block panel](../user-guide/images/06-report-template.png)

### Findings table columns

**Columns** shows every column as a chip; selected chips carry their position. With none selected, the table uses the
default set: **ID**, **Severity**, **Risk**, **Title**, **Asset**, **Status**, **Age (days)**, **SLA date** and
**Vulnerability IDs**. **Age (days)** follows the aging methodology *(new in 1.1.14)*
([Vulnerability aging methodology](../administration/08-vulnerability-aging.md)). **Reset to default** clears the
choice. The other columns are **Priority**, **Organization**, **Discovered**, **CWE**, **EPSS**, **KEV**, **Library**,
**Location**, **Scanner** (**Tool** before 1.1.30), **Assignee**, **Asset OS** *(new in 1.1.13)*, the operating system
of the finding's asset, and **Asset type** *(new in 1.1.15)*, such as **Server** or **Endpoint**.

*(New in 2.2.2)* While a control lowers the risk of a finding, the column **Risk** and the finding details give both
levels, for example "Medium (Urgent without the control)". **Priority** is the lower value, and charts by risk count the
lower level. To list these findings, or to leave them out, use the filter `{"has_control": "true"}` or `"false"`
([Controls](../findings/09-controls.md)).

### Assets table columns

*(new in 1.1.13)* The **Assets table** has a **Columns** choice too. The default set is **Name**, **Organization**,
**Grade**, **Critical**, **High** and **Open** (open findings). You can add:

| Column | Shows |
|---|---|
| **Operating system** | The asset's operating system |
| **End of life** | `yes` or `no` |
| **End of support date** | The date of the matching end-of-support entry, also when it is still to come |
| **Type** | The asset type: **Server**, **Endpoint** … or a custom type *(the label, new in 1.1.15)* |
| **Business criticality** | **Mission critical** to **No business impact** |
| **Assigned user**, **Department**, **Device model**, **Serial number**, **Last seen** | *(new in 1.1.15)* The endpoint details ([Endpoints](../assets/08-endpoints.md#endpoint-details)) |

*(Changed in 1.1.30)* **Grade** is the asset's grade, **A** to **F**, colored in an HTML or PDF report; an asset not
graded yet (nothing scanned on it) shows — (**Not graded**). In 1.1.29 the column was **Health**, with the score from 0
to 100; a JSON report has the letter in `grade` again ([Grades](../assets/06-business-context.md#grades)). The table
lists up to 1,000 assets, by name. It takes asset keys in **Asset filters (JSON)**, for example
`{"organization": "1", "grade": "F", "tags": "pci"}` or, for end-of-life servers, `{"end_of_life": "true"}`. A finding
key is refused.

### Chart of findings or assets

*(new in 1.1.13)* **Chart of** chooses **Findings** or **Assets**. Findings are grouped with **Group findings by**
(**Severity**, **Risk**, **Category**, **Scanner**, **Asset**, **Organization**, and more), assets with **Group assets
by** (**Organization**, **Business criticality**, **Grade**, **Operating system version**, **Operating system**,
**End of life**, **Asset type**, **Department** *(new in 1.1.15)*, and more); findings also group by **Asset type**,
**Title** and **Vulnerability ID (CVE)** *(new in 1.1.15)*, by **Owner group** and **Owner** *(new in 1.1.20)*, and
findings and assets by **Operating system family** *(new in 1.1.23)*, as on dashboards
([Dashboards](03-dashboards.md#charts-group-by-series-and-limits)). **Operating system version** groups by the matched
end-of-support entry, so different spellings of one version make one bar; **Operating system** uses the exact text.
Date groupings add a **Time bucket**. A chart of assets takes **Asset filters (JSON)**. *(new in 1.1.14)* **Group findings by** **Age range** gives
one bar per age range of the aging methodology, in range order; use it with `{"is_open": "true"}` for the open
backlog ([Vulnerability aging](07-vulnerability-aging.md#dashboards-and-reports-age-range)).

*(Changed in 2.2.0)* HTML and PDF reports draw a chart as a graphic: one bar per group with its count, or, for a date
grouping with the **Time bucket** **Day**, **Week** or **Month**, a line over time (**Default (day)** draws one bar per
day). Bars named Critical, High, Medium, Low or Info have the colors of the severities; the other bars and the lines
take the [accent color](#logo-and-accent-color-new-in-220). Names longer than 28 characters are cut.

### Logo and accent color *(new in 2.2.0)*

Your logo and color can be on every report. They are set once for the whole installation, under **Settings › System
settings**, section **Banners**, which needs **Edit system settings** (`config.settings`):

* **Report logo**: a PNG, JPEG, GIF, WebP or SVG file of up to 1 MB. The **Cover page** block shows it above the title;
  a layout without a cover page shows no logo. **Remove** takes it away.
* **Report accent colour**: pick a color, or type its code, such as `#0f766e`. The line under the cover and the charts
  use it. **Reset**, or an empty field, goes back to the default blue (`#3564ff`).

Click **Save settings**. Both show in the HTML and PDF reports generated from then on, by hand or by a schedule, in the
quick report too, and in **Preview**. Reports generated earlier stay as they are. The **Report disclaimer** of the same
section is printed at the end of every HTML and PDF report, above "Generated by Yaqiz for *your team name* on …"
([System settings](../administration/07-system-settings.md)).

### Example: a report of end-of-life servers

1. Create a layout **End-of-life servers** and add a **Cover page** and a **Metrics** block with the filters
   `{"end_of_life": "true"}`.
2. Add a **Chart**: **Chart of** **Assets**, **Group assets by** **Organization**, filters `{"asset_type": "server",
   "end_of_life": "true"}`.
3. Add an **Assets table**: **Columns** **Name**, **Organization**, **Operating system**, **End of support date**,
   **Open**; filters `{"asset_type": "server", "end_of_life": "true"}`.
4. Add a **Findings table** with the filters `{"is_open": "true", "end_of_life": "true"}` and the columns **Severity**,
   **Title**, **Asset**, **Asset OS** and **SLA date**.
5. *(new in 1.1.14)* For every open finding on those servers and their applications, not only the end-of-life ones, add
   a **Chart** grouped by **Asset** with the filters `{"is_open": "true", "asset_end_of_life": "true", "asset_type":
   "server,application"}`, and a **Findings table** with the same filters.

`"asset_type"` keeps the servers, and their applications, as the [End of life
dashboard](04-end-of-life-dashboard.md#which-assets-count-as-servers-new-in-1123) does since 1.1.23. Without it, the
blocks also count end-of-life endpoints, such as Windows 10 PCs.

## Runtime filters

Runtime filters, given in **Preview**, **Generate report** or a schedule, use the finding keys of the Findings page.
They apply on top of each block's own filters, so both hold: they narrow a block and never widen it.

* Block `{"is_open": "true"}` plus runtime `{"organization": "2"}` shows Retail's open findings.
* The same key narrows too: block `{"severity": "Critical"}` with runtime `{"severity": "High"}` shows nothing.
* **Metrics** counts open findings only, whatever the runtime filters say.
* The **Assets table** and a **Chart** of assets take only the runtime keys with an asset equivalent: `organization`,
  `asset`, `asset_name`, `asset_tags`, `business_criticality`, `internet_accessible`, *(new in 1.1.14)*
  `asset_end_of_life`, which keeps the end-of-life servers and the applications on them, *(new in 1.1.15)*
  `asset_type`, for example `{"asset_type": "endpoint"}` for a report about endpoints, and *(new in 1.1.23)*
  `asset_os_family` (`windows`, `unix`, `other` or `unknown`), for example `{"asset_os_family": "unix"}` for the Unix
  and Linux assets. A report generated with the runtime filters `{"asset_end_of_life": "true"}` thus covers the
  end-of-life servers in every block.

## Schedules

**Workspace › Reports › Scheduled** creates a report from a layout at a fixed interval and emails it. *(Changed in
1.1.19)* Creating or changing a schedule needs **Generate reports**, as generating a report does. Without it, the page
has no **New schedule** and no **Edit**, and the **Enabled** switch cannot be changed; schedules you made earlier can
still be deleted.

1. Click **New schedule** and choose the **Layout**. **Name** is filled in for you.
2. Set **Run every (hours)**, from 1 to 8,784 (a year), or choose **Hourly**, **Daily**, **Weekly**, **Every 2 weeks**
   or **Every 30 days**. *(Fixed in 1.1.19)* A larger value is flagged: "At most 8,784 hours (a year)."
3. Choose the **Format**, for example **PDF** *(new in 2.1.0)*, and enter **Recipients**: up to 50 email addresses,
   separated by commas.
4. Optionally enter **Runtime filters (JSON)**, then click **Create schedule**.

Yaqiz checks for due schedules every 15 minutes. The report is generated as you: you need **Generate reports**, and
the report shows what you may view (`me` in a filter means you). It is attached to the email and listed under
**Created**. Without a mail server, recipients receive nothing; **Settings › System status** shows whether mail
works. The **Enabled** switch pauses a schedule; **Next run** shows when it runs again.

## How long reports are kept *(changed in 2.2.1)*

Reports, those of schedules included, stay under **Created** until somebody deletes them: the person who requested them,
or a superuser. 2.2.0 deleted reports older than 90 days on its own; since 2.2.1 nothing is deleted unless you set a
limit. Reports that 2.2.0 deleted do not come back with the upgrade: generate them again, or take the files from an
earlier backup.

If old reports should go, a server administrator sets one or both limits in `.env` and runs `docker compose up -d` in
the installation folder:

| Setting in `.env`, for example | Deletes |
|---|---|
| `YQ_REPORT_RETENTION_DAYS=90` | Reports older than 90 days |
| `YQ_REPORT_RETENTION_MAX=50` | All but the newest 50 reports of each user |

Once a day, Yaqiz then deletes the reports past a limit, with their files. `0`, the default of both settings, means no
limit. A limit you set before the upgrade to 2.2.1 stays as it is.

## Other ways to export

| Where | How | What you get |
|---|---|---|
| Findings lists | **Export** › **Export as CSV** (or **XLSX**, **JSON**) | Up to 50,000 findings matching the filters, with the columns `control_effect` and `risk_without_control` *(new in 2.2.2)* |
| **Scope › Assets › All** | **CSV (page)** | The assets on the page, with operating system and end of life |
| **Workspace › Statistics** | Chart menu › **Download CSV**; **CSV**; **Export as PDF** | A chart or a table; the page |
| **Workspace › Dashboards** | Widget menu › **Download CSV** | The data of one chart |

*(Changed in 1.1.21)* While Yaqiz is view only, for want of a valid license, no report is generated or previewed and
nothing is exported: those buttons are not shown, nor **Open** and **Download** for the reports generated earlier.
Schedules, and the clean-up of old reports if you set a limit, wait and start again on their own once a license is
installed ([View only](../administration/05-license.md#view-only)).

## Related

* [Dashboards](03-dashboards.md) and [Statistics](02-insights.md)
* [End of life dashboard](04-end-of-life-dashboard.md)
* [Filter queries](../support/02-filter-queries.md): every key, with a cookbook of report blocks.
* [Notifications](../connectors/04-notifications.md): the mail server that schedules use.
* [System settings](../administration/07-system-settings.md): the report logo, accent color and disclaimer.
