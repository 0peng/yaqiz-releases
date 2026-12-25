# Filters and saved views

[Documentation](../README.md) › [Triage Findings](README.md)

Filters narrow a findings list to the findings you need: the open criticals of one organization, the findings past
their SLA, the end-of-life software a team owns. This page explains the filter bar of the findings lists, the filter
groups, what yes/no filters do, how to filter by age and aged findings, by end-of-life software and end-of-life
servers, by category and owner, by the controls that are in place *(new in 2.2.2)*, how to save a view under a name and
share it with a team *(new in 2.2.0)*, and how the page address keeps a view so you can bookmark it and send it to
somebody. Every filter key, with ready-made queries for dashboards, reports and scripts, is listed in
[Filter queries](../support/02-filter-queries.md). For the lists themselves, see
[Introduction to Findings](01-introduction.md).

## The filter bar

1. **Severity buttons.** Above the table, one button per severity shows how many findings of that severity match the
   other filters. Click one or more to show only those severities; click again to clear.
2. **Keyword search.** Finds text in the title, the library, the file path and the vulnerability IDs; a number also
   finds the finding with that id.
3. **Add filter.** Opens the filter groups. Pick a filter, enter or choose its value and click **Apply**.
4. **Chips.** Each active filter shows as a chip such as **Outside of SLA: true**. Click a chip to change its value,
   click its **×** to remove it, or click **Clear filters** to remove them all.
5. **Columns** shows or hides columns, **Export** downloads every matching finding (**Export as CSV**, **Export as
   XLSX** or **Export as JSON**, up to 50,000), and a click on a column heading sorts by it. *(Since 1.1.21)*
   **Export** is shown only to people with the permission "Export asset data" (Analyst and above), and not while Yaqiz
   is view only; the file holds the findings of the assets you may export. *(Changed in 2.0.0)* The files use the v3
   column names, for example `asset_name`, `organization_name`, `assessment_name`, `upload_format`, `sla_due_date`,
   `sla_days_left` and `remediation` (before: `asset`, `organization`, `engagement`, `scan_type`,
   `sla_expiration_date`, `sla_days_remaining` and `mitigation`). *(New in 2.2.2)* The last two columns,
   `control_effect` (`blocks`, `reduces` or empty) and `risk_without_control`, say when a control lowers the risk
   ([Controls](09-controls.md)).
6. **Views** *(new in 2.2.0)*, left of the keyword search, keeps the filters, the sort order, the columns and the page
   size under a name ([Saved views](#saved-views)).

The same filter bar is on the findings tables of asset, assessment and scan pages and, with fewer filters and without
**Views**, on the [Vulnerability explorer](07-vulnerability-explorer.md).

## The filter groups

* **Triage**: **Severity**, **Risk**, **Status**, **Open (actionable)**, **Not closed**, **Confirmed**, **Fixed
  (closed)**, **False positive**, **Out of scope**, **Risk accepted**, **In review**, **In progress (in review or
  ticketed)**, **Needs attention (open: past-SLA Critical/High or KEV, attack not blocked)** *(changed in 2.2.2)*,
  **Control in place** *(new in 2.2.2)*, **Category**, **End-of-life software (EOS/EOL)** (called **End of life
  (EOS/EOL)** before 1.1.14), **On end-of-life server (EOS/EOL)** *(new in 1.1.14)* and **Duplicate**. **Not closed**
  was called Active until 1.1.28.
* **SLA**: **Outside of SLA**, **SLA days remaining ≤**, **Has an SLA date**, **Fixed within SLA**, **SLA date on or
  after**, **SLA date on or before**.
* **Dates**: **Discovered in last N days**, **Created in last N days**, **Fixed in last N days**, **Discovered
  after**, **Discovered before**, **Created on or after**, **Created on or before**, **Fixed on or after**, **Fixed
  on or before**, **Status changed in last N days**, **Age at least (days)**, **Age at most (days)**,
  **Aged (past the aging threshold)** *(new in 1.1.14)*.
* **Details**: **Title contains**, **Vulnerability ID**, **Vulnerability ID (exact)**, **CWE**, **Library**, **Library
  (exact)**, **Library version contains**, **Library version (exact)**, **Has a library**, **Has a library version**
  (called Component … until 1.1.30), **File path contains**, **Location contains**, **Tags (any)**, **Tags on finding
  or asset**, **Without tags**.
* **Source**: **Scanner (of the scan)**, **Found by scanner (any)**, **Scanner category**, **Asset name contains**,
  **Organization contains**, **Service**, **Application security (applications and app-sec scanners)** *(new in
  1.1.23)*: findings on assets of type **Application**, or found by a SAST, SCA, DAST, API, Secrets, IaC, Container or
  Mobile scanner.
* **Exploitability**: **EPSS score ≥ (0-1)**, **EPSS percentile ≥ (0-1)**, **Known exploited (KEV)**, **Highly
  exploitable (EPSS ≥ 20% or KEV)**, **Used in ransomware**, **Priority ≥**, **Priority <**, **Reachability**, **Fix
  available**. For **Reachability**, which uploads fill in *(new in 2.2.0)*, type `reachable_runtime`,
  `reachable_static`, `potentially_reachable`, `unreachable` or `unknown`, or several of them separated by commas.
* **Asset context**: **Asset type (endpoint, server …)** *(new in 1.1.15)*, **Asset internet accessible**, **Asset
  criticality**, **Asset operating system (Windows, Unix/Linux …)** *(new in 1.1.23)*: the operating system family of
  the finding's asset, **Windows**, **Unix/Linux**, **Other** or **Unknown**. **Asset category (Windows OS, Database
  …)** *(new in 1.1.28)*: the category of the finding's asset.
* **People**: **Assignee (id or 'me')**, **Reviewer (id or 'me')**, **Has an owner**, **Owner cannot see it** and
  **Asset business owner (id or 'me')** *(new in 1.1.28)*, **Has ticket**, **Owner set** *(new in 1.1.24)*.
* **Context**: **Organization ID**, **Asset ID**, **Assessment ID**, **Scan ID**, **Location ID**, **Status at the
  location**, **Environment ID**, **Bundle ID**, **Owner team ID**, **Owned by user ID (or me, or none)**, **Owned by
  group ID (or none)**, **Upload ID** and **Upload action**.

The **Vulnerability ID (exact)** and **Library (exact)** filters match the whole value, so CVE-2021-1234 does not also
find CVE-2021-12345. **Scanner category** is chosen from a list and matches in any letter case.

## Yes/no filters

A yes/no filter, such as **Open (actionable)**, **Known exploited (KEV)** or **Duplicate**, offers **Yes** and **No**.
Its chip shows `true` or `false`.

* **Yes** keeps the findings that have the property.
* **No** keeps every other finding: the exact opposite. **Open (actionable)** set to **No** lists the findings that are
  not open (closed, risk accepted, duplicates and inactive findings); **Outside of SLA** set to **No** lists everything
  that is not outside its SLA.

Since Yaqiz 1.1.12, **No** always selects the opposite of **Yes**. In 1.1.11 and earlier, some yes/no filters ignored
**No** and showed every finding, so a bookmark or a script that used `is_open=false` shows different numbers now.

## Age and dates

* **Age at least (days)** and **Age at most (days)** keep findings by their **Age**, as the aging methodology counts
  it *(new in 1.1.14)* ([Vulnerability aging methodology](../administration/08-vulnerability-aging.md)). With the
  default settings, the age runs from the discovery date to today for an open finding, and to its closing date for a
  closed one. Together they give a range: `31` and `60` list the findings aged one to two months. Combine them with
  **Open (actionable)** to see how long open findings have been waiting. In 1.1.13 and earlier these filters counted
  every finding until today; the **Age** column already stopped at the closing date, and now the filters do too.
* **Aged (past the aging threshold)** *(new in 1.1.14)* set to **Yes** keeps the open findings older than the **Aged
  after (days)** of their severity: by default Critical after 30 days, High after 60, Medium after 90 and Low after
  180; Info findings never count as aged. When the methodology includes risk-accepted findings, aged risk-accepted
  findings count too. **No** keeps every other finding, closed ones included.
* The **Age** column shows the same age, and a click on its heading sorts the list by it *(new in 1.1.14; it sorted by
  discovery date before)*.
* **Discovered in last N days** and its siblings take a number; the buttons **7d**, **30d**, **90d**, **180d** and
  **365d** fill it in.
* The date filters take a day from a calendar. **Discovered after** and **Discovered before** include the day itself,
  like all `after` and `before` filters.

## End of life and category

*(Renamed in 1.1.14:)* the filter that 1.1.13 called **End of life (EOS/EOL)** is now **End-of-life software
(EOS/EOL)**; its key `end_of_life` and what it keeps are unchanged.

* **End-of-life software (EOS/EOL)** (`end_of_life`) set to **Yes** lists the findings about software past its end of
  life or end of support, recognized by their title (for example "EOL/Obsolete Operating System" or "Unsupported
  Version Detection").
  *(New in 1.1.13:)* it also lists the "Unsupported operating system" findings that Yaqiz creates for servers whose
  operating system is past its end of support, see
  [Operating system and end of life](../assets/05-operating-system-and-end-of-life.md).
* **Category** keeps one or more categories: **Windows OS**, **Unix / Linux OS**, **Application**, **Software** *(new
  in 1.1.24)*, **Web (servers, CMS, web apps)**, **Database**, **Network / hardware**, **TLS & configuration**,
  **Other**. The **Category** column shows an **EOL** mark on end-of-life findings. **Application** is your own code
  and the libraries it uses; **Software** is installed programs such as browsers, Java, Office and Adobe. Before
  1.1.24 installed programs were **Application**: add **Software** to a view that should still show them
  ([Categories](01-introduction.md#categories)).
* *(New in 1.1.24)* **End-of-life software (EOS/EOL)** and the EOL mark follow a value set by hand with **Edit › End
  of life (EOS/EOL)** or **Bulk edit (severity, category, EOL)…**: **Yes** set by hand counts, **No** set by hand does
  not.

For example, **End-of-life software (EOS/EOL)** = **Yes** with **Category** = **Windows OS** and **Open (actionable)**
= **Yes** lists the open end-of-life findings of your Windows servers.

* **On end-of-life server (EOS/EOL)** *(new in 1.1.14)* set to **Yes** keeps every finding of a server whose operating
  system is past its end of support, whatever the finding is about, and every finding of the applications running on
  such a server (assets whose parent is the server). A missing patch, an outdated Java runtime or a web application
  flaw on a Windows Server 2012 R2 host all count. **No** keeps every other finding. See
  [Findings on end-of-life servers](../assets/05-operating-system-and-end-of-life.md#findings-on-end-of-life-servers).

The two filters answer different questions: **End-of-life software** is "which findings say that a product is out of
support?", **On end-of-life server** is "what stays exposed on the servers that no longer get fixes?".

## Controls *(new in 2.2.2)*

**Control in place** (`has_control`) set to **Yes** keeps the findings on which a control acts now: it is approved and
switched on, and its last day has not passed ([Controls](09-controls.md)). **No** keeps every other finding. A closed
finding (fixed, false positive or out of scope) never counts as one with a control.

* With **Open (actionable)** = **Yes**, it is the list that **Reduced with controls** on Home opens.
* With **Known exploited (KEV)** = **Yes**, it lists the known exploited findings that depend on a control.
* **Risk**, **Priority ≥** and the order of the lists go by the risk with the control. The shield next to the risk marks
  these findings; point at it to read the risk without the control.

*(Changed in 2.2.2)* **Needs attention** leaves out a finding when a control blocks the attack and the risk that is left
is Medium or Low.

## Owners and people

* **Assignee (id or 'me')**: `me` for your own findings, a user id, or `none` for unassigned findings.
* **Reviewer (id or 'me')**: the findings whose review was requested from that person.
* **Owned by user ID (or me, or none)** and **Owned by group ID (or none)**: the findings a person or a group owns.
  *(Changed in 1.1.28)* Only the owner team and the assignee own a finding; the members of its asset or its
  organization never do. A person owns the findings assigned to them, and those whose owner team is one of their
  groups while nobody is assigned. A group owns the findings whose owner team it is, and those assigned to one of its
  members while no team owns them. `none` lists the findings no person (`owned_by`) or no group (`owned_by_group`)
  owns ([Owner and group](../assets/04-owners-and-members.md#owner-and-group-whose-work-is-it)). A number on a
  Statistics page filtered by owner opens the list with this filter set.
  *(New in 1.1.20)* So does a row of a table or chart grouped by **Owner group** or **Owner**, for example on the
  **Ownership** dashboard ([Dashboards](../reports/03-dashboards.md#the-ownership-dashboard)); *(new in 1.1.28)* the
  last row, **No group** or **No person**, opens the findings nobody owns.
* **Has an owner** *(new in 1.1.28)*: **No** keeps the findings with neither an owner team nor an assignee, which their
  page shows as **No owner**.
* **Owner cannot see it** *(new in 1.1.28)*: **Yes** keeps the findings whose owner team or assignee can no longer see
  them.
* **Asset business owner (id or 'me')** *(new in 1.1.28)*: the findings on assets whose business owner is that person.
  The business owner owns none of them: it is never part of **Owned by**.
* **Owner team ID**: the findings whose **Owner team** is that group, for example as set by a playbook or by routing.
* **Owner set** *(new in 1.1.24)*: how the finding got its owner. **Routed by category** (Yaqiz routed it by its
  category), **Set by hand** (on the finding page, with **Assign…** or by a playbook) or **Not set** (no owner team
  and no assignee) ([Vulnerability routing](../administration/10-vulnerability-routing.md)). For example, **Owner set**
  = **Not set** with **Open (actionable)** = **Yes** lists the open findings nobody owns yet.

User ids are the numbers in the address of a user's page (**Settings › Users**); group ids those of
**Settings › Groups**. See [Owners and members](../assets/04-owners-and-members.md).

## Saved views

*(New in 2.2.0)* **Views**, above every findings table, keeps a list the way you arranged it: the filters with the
keyword search, the sort order, the columns and the number of findings per page.

**Save a view**

1. Set the filters, the sort order, the columns and the page size.
2. Choose **Views › Save current view…** and enter a **Name**, for example `Open criticals`. Two of your views in the
   same table cannot have the same name.
3. To offer the view to your colleagues, choose a team you belong to under **Share with a team**. With **Keep private**
   only you see it.
4. Tick **Open this view first** to mark it as your default view, and click **Save**.

**Use a view.** Click **Views**, then the name of the view. Its filters, sort order, columns and page size replace those
of the list. Next to the name are:

| Button | What it does |
|---|---|
| Star (**Set as default**, **Unset default**) | Marks your default view with a yellow star and puts it first in the menu. For your own views only |
| Two sheets (**Clone**) | Makes a copy that belongs to you, for example `Open criticals (copy)` |
| Bin (**Delete**) | Deletes the view at once, for the team too. Shown on your own views only |

* **Shared views** carry a people icon and are offered to the members of the team. They can open and clone the view, but
  only you can delete it. A view holds no findings: everybody sees only what their own permissions allow.
* **The default view** does not open by itself in 2.2.2: a list opens with the filters of its menu entry. Click the view
  to use it.
* **To change a view,** delete it and save the list again under the same name. Scripts can change it through the API
  ([Saved views](../support/03-api-queries.md#saved-views-new-in-220)).
* **Each table has its own views.** The lists under **Findings** share theirs. The findings tables on the pages of
  organizations, assets, assessments, scans and locations each have others. On the **Findings** tab of an organization,
  asset or assessment, opening a view in 2.2.2 goes back to the first tab of the page, without the filters. Save such a
  view under **Findings › All** instead, with the filter **Organization ID**, **Asset ID** or **Assessment ID** (the
  number in the address of its page).

## Saved views: the page address

The page address keeps a view too, without a name. Filters, the keyword search, the sort order and the page are all in
it, for example:

`https://vm.example.com/findings?is_open=true&severity=Critical,High&outside_of_sla=true`

* **Bookmark** the page to keep a view, or **send the link** to a colleague. They see only the findings their own
  permissions allow.
* The sidebar entries **Open**, **Fixed** and **Risk accepted** are such links (`is_open=true`, `status_any=Fixed`,
  `status_any=Risk Accepted`). So is **Fix first** *(new in 2.1.0)*: `is_open=true` with the sort key `o=worklist`.
  *(Since 1.1.29)* `status_any` takes the new words (Open, Confirmed, Fixed, In review …) and still takes the earlier
  ones, such as `Mitigated`, so saved links keep working. A number on Home, Statistics or a dashboard opens a link with
  the filters of what it counted, each shown as a chip.
* *(Changed in 2.0.0)* The address uses the v3 filter names, for example `scan`, `assessment`, `confirmed`,
  `is_fixed`, `false_positive`, `scan_upload` and `upload_action` (1.x: `test`, `engagement`, `verified`,
  `is_mitigated`, `false_p`, `import_id` and `import_action`). A link with 1.x names, such as
  `/findings?test=12&verified=true` in an older bookmark or e-mail, still opens the same list: the address is changed
  to `/findings?scan=12&confirmed=true` when it opens. Sort keys change the same way (`o=-numerical_severity` becomes
  `o=-severity_rank`). This holds for the other lists too, such as assessments and scans.
* **Columns** are not in the address: your choice is remembered in your browser, and a [saved view](#saved-views) keeps
  it under its name *(new in 2.2.0)*.

**Unknown filters are refused** *(new in 1.1.13)*. When the address holds a filter key that the findings list does not
know, for example the misspelling `severty`, the list shows the message
"severty: Unknown filter. Use the filter keys of findings." instead of findings. In 1.1.12 and earlier such a key was
ignored and the list only looked filtered. Correct the key or remove it from the address, then update the bookmark.
The same check applies to the API: see [API overview](../automation/04-api.md).

*(Since 1.1.19)* A value that a filter cannot take is refused too, with the filter named as you see it, for example
"Discovered in last N days: Enter a whole number."

## Related

* [Filter queries](../support/02-filter-queries.md): every key, with ready-made queries
* [Introduction to Findings](01-introduction.md)
* [Controls](09-controls.md)
* [Statistics](../reports/02-insights.md)
* [Dashboards](../reports/03-dashboards.md)
* [Playbooks](../automation/01-triage-rules.md): playbook scopes use the same filters
