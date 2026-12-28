# 4. Working with findings

This chapter shows how to find the findings that matter, read what Yaqiz knows about each one, and move them to a
decision: fixed, false positive, out of scope or accepted risk. *(New in 2.2.2)* It shows how a control lowers the risk
of a finding until it is fixed. It also covers the views that group findings by vulnerability and by root cause, so you
can fix one thing and close many findings, and the **Advisories** page, which tells you about new CVEs and exploited
vulnerabilities and which of your findings they affect.

In this chapter:

* [Find the findings you need](#find-the-findings-you-need)
* [Read a finding](#read-a-finding)
* [Severity, risk, priority and SLA](#severity-risk-priority-and-sla)
* [Categories and end-of-life software](#categories-and-end-of-life-software)
* [Change a finding's status](#change-a-findings-status)
* [Assign findings and request reviews](#assign-findings-and-request-reviews)
* [Retest a fix](#retest-a-fix) *(new in 2.1.0)*
* [Bulk actions](#bulk-actions)
* [Accepted risks](#accepted-risks)
* [Controls](#controls) *(new in 2.2.2)*
* [Bundles](#bundles)
* [Write-ups](#write-ups)
* [Vulnerability explorer](#vulnerability-explorer)
* [Advisories](#advisories)
* [Root causes](#root-causes)

## Find the findings you need

**Findings** offers five lists: **Fix first** *(new in 2.1.0)*, **Open**, **Fixed**, **Risk accepted** and **All**.
*Open* means actionable: open, and not fixed, a false positive, out of scope, risk accepted or a duplicate. The findings
tables on asset, assessment and scan pages work the same way.

*(New in 2.1.0)* **Fix first** is the list to start with: it holds the open findings in the order to fix them. *(Changed
in 2.2.2)* The risk decides first: **Urgent**, then **Needs action**, **Medium** and **Low**. Within each of these levels
the finding with the earliest SLA due date is on top, so the longest overdue comes first. Work the list from top to
bottom, and use filters as in the other lists.

1. The other lists are sorted by priority, highest first. Click a column heading to sort by it instead.
2. Click a severity button above the table (each shows its count) to show only that severity; click again to clear.
3. Type in **Keyword search**, or click **Add filter** and pick a filter. Filters are grouped (Triage, SLA, Dates,
   Details, Source, Exploitability, Asset context, People, Context). Applied filters appear as chips: click one to
   change it, click its × to remove it, or click **Clear filters**.
4. Use **Columns** to show or hide columns. Your choice is remembered in your browser.
5. *(New in 2.2.0)* Use **Views** to save the filters, the sort order, the columns and the page size under a name (see
   **Saved views** below).
6. Click **Export** and choose **Export as CSV**, **Export as XLSX** or **Export as JSON** to download every finding
   that matches the current filters.

Useful filters: **Outside of SLA**, **SLA days remaining ≤**, **Known exploited (KEV)**, **EPSS score ≥ (0-1)**,
**Risk**, **Fix available**, **Asset internet accessible**, **Assignee (id or 'me')**, **Duplicate** and *(new in
2.2.2)* **Control in place**.

To filter by what a finding is about, how old it is and who owns it:

* **Category** (group Triage): one or more categories, such as **Windows OS** or **Web (servers, CMS, web apps)**.
* **End-of-life software (EOS/EOL)** (group Triage; called **End of life (EOS/EOL)** before 1.1.14): **Yes** for only
  the findings about software past its end of life or end of support, **No** for all others. Both are explained in
  [Categories and end-of-life software](#categories-and-end-of-life-software).
* **On end-of-life server (EOS/EOL)** (group Triage, new in 1.1.14): every finding on a server whose operating system
  is past its end of support, and on the applications running on it, whatever the finding is about
  ([Findings on end-of-life servers](../assets/05-operating-system-and-end-of-life.md#findings-on-end-of-life-servers)).
* **Age at least (days)** and **Age at most (days)** (group Dates): the age of a finding in days. Together they give a
  range, for example 31 and 60 for the findings that are one to two months old. Since 1.1.14 the age is counted as
  **Settings › Risk & matching › Vulnerability aging** says: by default from the discovery date to today, or to the
  closing date of a closed finding.
* **Aged (past the aging threshold)** (group Dates, new in 1.1.14): the findings older than the days your
  administrator allows for their severity, by default 30 for Critical, 60 for High, 90 for Medium and 180 for Low.
* **Owned by user ID (or me, or none)** and **Owned by group ID (or none)** (group Context): the findings a person or a
  group owns. Enter `me` for your own findings, the ID of a user or group, or `none` for the findings no person or no
  group owns. You rarely need to type them: a number on a Statistics page filtered by **Owner** or **Group** opens the
  findings list with this filter set ([chapter 6](06-dashboards-and-reports.md#statistics)). *(Changed in 1.1.28)* Only
  the owner team and the assignee own a finding; the members of its asset or its organization never do. A person owns
  the findings assigned to them, and those whose owner team is one of their groups while nobody is assigned. A group
  owns the findings whose owner team it is, and those assigned to one of its members while no team owns them
  ([chapter 2](02-inventory.md#members-and-roles-who-can-see-what)).
* **Has an owner** and **Owner cannot see it** (group People, new in 1.1.28): **Has an owner** = **No** keeps the
  findings with neither an owner team nor an assignee. **Owner cannot see it** = **Yes** keeps those whose owner team
  or assignee can no longer see them.
* **Asset business owner (id or 'me')** (group People, new in 1.1.28): the findings on assets whose business owner is
  that person. The business owner owns none of these findings; it is a filter of its own, never part of **Owned by**.
* **Owner set** (group People, new in 1.1.24): how the finding got its owner. **Routed by category** (Yaqiz gave it
  the owner by its category), **Set by hand** (on the finding page, with **Assign…** or by a playbook) or **Not
  set** (no owner team and no assignee; **No owner** before 1.1.28). **Owner set** = **Not set** with **Open
  (actionable)** = **Yes** lists the open findings nobody owns yet.
* **Asset type (endpoint, server …)** (group Asset context, since 1.1.15): the findings on assets of the types you
  choose. *(new in 1.1.23)* **Asset operating system (Windows, Unix/Linux …)** (group Asset context): the findings on
  assets of an operating-system family, **Windows**, **Unix/Linux**, **Other** or **Unknown**. **Application security
  (applications and app-sec scanners)** (group Source, new in 1.1.23): the findings on applications or from
  application-security scanners (SAST, SCA, DAST, API, secrets, IaC, container and mobile scanners).

**Opened from a number.** A number or a chart element on Home, a dashboard, a Statistics page, an asset, location,
library, vulnerability or advisory page opens this list with exactly the findings it counted: the page's own filters
(for example the organization chosen on Statistics) plus the condition of the number. *(Changed in 2.2.0)* The link in
an SLA alert opens the asset's open findings that are overdue, or due up to the last due date in the alert. Each filter
shows as a chip, so you see what the list is filtered by, and removing a chip widens the list. Filters that such links
set, and that you can also add yourself:

* **Tags on finding or asset** (group Details): findings that carry one of the tags themselves or whose asset carries
  it, as Statistics counts them. **Tags (any)** looks at the finding's own tags only.
* **Scanner (of the scan)** and **Scanner category** (group Source): the scanner of the scan the finding was uploaded
  with, and that scanner's category (for example Infrastructure or SAST, chosen from a list), as Statistics, dashboards
  and Home count. **Found by scanner (any)** keeps the findings that a scanner reported at any time, also when it was
  another scanner's scan.
* **Needs attention (open: past-SLA Critical/High or KEV, attack not blocked)** *(changed in 2.2.2)*, **Control in
  place** *(new in 2.2.2)* and **In progress (in review or ticketed)** (group Triage), **Fixed within SLA** (group SLA)
  and **Highly exploitable (EPSS ≥ 20% or KEV)** (group Exploitability): the findings behind the Home and Statistics
  tiles of the same names; for **Control in place**, that is the Home tile **Reduced with controls**.
* **Status at the location** (group Context): the findings whose status at a location is, for example, **Open** or
  **Fixed**; together with **Location ID**, at that location only.
* **Vulnerability ID (exact)**, **Library (exact)** and **Library version (exact)** (group Details): an exact match,
  so CVE-2021-1234 does not also find CVE-2021-12345, and the library "portal" does not find "portal-2".

**Saved views.** *(New in 2.2.0)* To keep a list, click **Views › Save current view…**, enter a **Name** and click
**Save**. **Share with a team** offers the view to a team you belong to. Click **Views** and the name to open it. In the
menu, the star marks your default view, which then comes first, the two sheets make a copy (**Clone**), and the bin
deletes the view. A view that a colleague shared can be opened and cloned, not changed. A view holds no findings:
everybody sees only what their own permissions allow
([Filters and saved views](../findings/06-filters-and-views.md#saved-views)).

Filters, sorting and paging are also kept in the page address, so you can bookmark the page or send the link to a
colleague. **Workspace › My tasks** has ready-made shortcuts such as "My open findings" and "Urgent findings without an
owner".

The default columns are **Severity**, **Risk**, **Finding** (title plus library or file), **Vulnerability IDs**,
**Asset**, **Status**, **Category** (with an **EOL** mark on end-of-life findings), **Age**, **SLA**, **EPSS**, **Found
by** and **Tags**. You can add **Priority**, **Asset type** (since 1.1.15), **Organization**, **KEV**, **CWE**,
**Assignee**, **Assessment**, **Tool's finding ID**, **Discovered** and **Created**. The **Category** column came with
Yaqiz 1.1.8: if you opened the findings list in this browser before the upgrade, the browser keeps your earlier columns,
so tick **Category** under **Columns** to show it. *(New in 2.2.2)* A small green shield next to the **Risk** says that
a [control](#controls) lowers it.

![Open findings list with severity counts, the filters Open (actionable) and Outside of SLA, two selected rows and the Category column](images/04-findings-list.png)

## Read a finding

Click a finding's title to open it. The breadcrumb shows where it lives (**Organization › Asset › Assessment ›
Scan**), and the header shows its severity, status and badges such as **Confirmed**, **Known exploited** and *(new in
2.2.2)* **Control in place**. A banner tells you when the finding is a duplicate (with a link to the original) or in
review, and *(new in 2.1.0)* when it waits for a retest or failed the last one ([below](#retest-a-fix)).

- **Tabs**: **Description**, **How to fix**, **Fix guidance** (your organization's standard guidance),
  **Impact**, **References**, **How to reproduce** (with **Why this severity**), **Notes**, **Files**, **History**, and
  **Request / Response** when the scanner recorded HTTP traffic.
- **Details** card: **Status**, **Severity**, **Risk** (with a bar), **Priority**, **Age**, **Category** (marked
  **set by hand** when someone chose it), **End of life (EOS/EOL)** (also marked **set by hand** since 1.1.24),
  **SLA** and **SLA due date**, **Location** (file and line), **Library**, **Fix**, **Date discovered**, **Found
  by**, **Reporter**, **Assignee**, **Owner team** and **Owner set** *(new in 1.1.24)* (or **Owner**: **No owner**, with
  the reason, when nobody owns it), **Planned fix date**, **Planned fix version**, **Fix effort**, **CWE**, **Vulnerability IDs**, **CVSS v3**, **EPSS score / percentile**, **Known exploited**, **Service**,
  **Bundle**, and after closing **Fixed on**, **Fixed by** and **Within SLA**.
- **Custom fields** *(new in 1.1.19)*: the values of the custom fields your administrator added for findings, shown
  when one is set. **Edit** changes them; a required one must be filled in.
- **Threat Intelligence**: the EPSS probability of exploitation in the next 30 days and its percentile, whether the
  CVE is listed in CISA KEV (with the federal due date), exploit maturity and
  [reachability](#severity-risk-priority-and-sla).
- **Controls** *(new in 2.2.2)*: what protects the asset from an attack on this finding, until when, who approved it,
  and the risk without and with it ([below](#controls)).
- **Footprint**: every affected URL, host, file or library with its status (for example Open or Fixed).
- **Duplicate & Similar Findings**: **Duplicate cluster** lists the original and all its duplicates; **Similar
  findings** lists findings with the same title, a shared vulnerability ID, or the same CWE and file path.
- **Notes**: type a note and click **Add note**. Mention a colleague to notify them: *(changed in 2.0.1)* type **@**
  and Yaqiz suggests the people you can mention and inserts the one you pick (service accounts are not suggested). Tick
  **Private** to keep the note to yourself. Notes you enter when closing a finding appear here too. *(New in 1.1.19)* Choose a
  **Comment type** if your administrator set some up; the pencil and bin next to a note edit and delete it.
- **Files**: attach evidence (up to 50 MB; common document, image, report and archive types) and click **Upload**.
  *(New in 1.1.19)* The bin next to a file deletes it.
- **History**: **Status changes** (from, to, when, who, and the source, such as `import` for an upload, `reimport`
  for a scan update, `bulk` or, since 2.1.0, `retest`), **Field changes** and **Uploads**.

![Finding detail page with details, threat intelligence and footprint](images/04-finding-detail.png)

## Severity, risk, priority and SLA

**Severity** (Critical, High, Medium, Low, Info) is what the scanner reported; you can change it with **Edit**.
**Priority** and **Risk** are what Yaqiz sorts by. At a high level:

- **Priority** is a number that starts from the severity and grows with exploit evidence (EPSS score, a CISA KEV
  listing, exploit maturity), exposure (number of open locations, whether the asset is internet accessible or used by
  customers), reachability, an open review, and the asset's business context (criticality and its share of the
  organization's records held and revenue). The weights come from the risk model assigned to the asset. Priority uses
  the severity, not the CVSS score; **CVSS v3** is shown for reference.
- **Risk** expresses the priority as a 0-100 risk score and puts it into one of four bands: **Urgent**, **Needs
  action**, **Medium** or **Low**. A risk model can raise actively exploited findings to at least a given band and cap
  unreachable ones.
- **Reachability** *(new in 2.2.0)* says whether the vulnerable code can be reached. Yaqiz fills it in for each new
  finding of an upload or a connector: from the report file (Snyk, Semgrep, Black Duck and govulncheck can say it) or
  from a tag such as `reachable`. Otherwise a finding on an internet-accessible asset is **Potentially reachable**, and
  any other **Unknown**. Reachable findings get a higher priority, unreachable ones a lower one. **Edit ›
  Reachability** sets it by hand.
- **Priority override** and **Risk override** (in **Edit**) replace the computed values for one finding.
- **Controls** *(new in 2.2.2)* lower the risk until an end date, after a second person has approved them. The line
  under **Risk** then says, for example, "Urgent without the control" ([below](#controls)).
- **Why this priority?** *(new in 2.2.0)* The API says what each factor added:
  [Why a finding has its priority](../administration/03-slas-and-prioritization.md#why-a-finding-has-its-priority).
- **EPSS and KEV** data is attached to findings with CVE identifiers when they are uploaded, if Yaqiz already knows
  the CVE, and otherwise by the daily enrichment run. When CISA adds a CVE to its KEV catalog, the findings that carry
  it are marked as known exploited within the hour, without waiting for the daily run, when the **CISA KEV** advisory
  feed ([Advisories](#advisories)) and the **CISA KEV lookup** of **Auto-enrichment** are both on
  ([chapter 7](07-administration.md#advisory-feeds)).

**SLA.** The SLA configuration of the asset (the default one unless your administrator chose another) sets how many
days a finding may stay open, by severity or by risk band. The clock normally starts on the discovery date; a
configuration can also cap the due date at the CISA KEV due date. Info findings have no SLA when the deadline depends
on severity. The **SLA** column counts the days left: amber within 7 days, "Due today", and a negative number in red
once the finding is overdue. Use the **Outside of SLA** filter to list overdue findings, or work through **Fix first**.
*(Changed in 2.2.0)* If an administrator turned on SLA alerts, one goes out 14, 7 and 1 days before the due date and one
when it has passed: to the members of the owner team or, when the finding has none, to the people who subscribed
([SLA alerts](../administration/03-slas-and-prioritization.md#sla-alerts)). When a finding is closed, **Within SLA**
records whether it was closed in time. Configuring SLAs and risk models is covered in
[chapter 7](07-administration.md#risk--matching).

## Categories and end-of-life software

Every finding has a **category** that says what the vulnerability is about, and so which kind of team usually fixes
it: **Windows OS**, **Unix / Linux OS**, **Application**, **Software** *(new in 1.1.24)*, **Web (servers, CMS, web
apps)**, **Database**, **Network / hardware**, **TLS & configuration** or **Other**. Yaqiz works it out for each
finding from its title, its library, the scanner's own category (for example the Qualys "Category"), the host's
operating system and the kind of tool that found it. Findings that existed before Yaqiz 1.1.8 were categorized during
the upgrade.

*(New in 1.1.24)* **Application** is your own code and the libraries it uses (Log4j, Spring, npm …); **Software** is
installed programs such as browsers, Java, .NET, Office, Adobe and archivers. For **Application** the kind of tool
wins: a finding of a code or container scan stays **Application**. The upgrade moved the existing findings about
installed programs from **Application** to **Software**; a category chosen by hand was kept. The category also
decides who owns a new finding: the server owner, the application owner or a team of its asset
([Vulnerability routing](../administration/10-vulnerability-routing.md)).

Findings about software past its end of life or end of support are flagged as end of life (EOS/EOL). Yaqiz recognizes
them by their title, for example Qualys "EOL/Obsolete …", "Unsupported Version Detection" or "End of Life / End of
Support". *(Changed in 1.1.24)* Where the title misleads, set the flag by hand: **Edit › End of life (EOS/EOL)** or
**Bulk edit (severity, category, EOL)…**, with **Yes**, **No** or **Automatic** (worked out from the title again). Yes
or No set by hand stays on later uploads and is marked **set by hand**; the filter, the **EOL** mark and the
dashboards follow it.

You find both in the **Category** column of the findings lists (with an **EOL** mark; click the heading to sort by
category), on the finding's **Details** card and in the filters **Category** and **End-of-life software (EOS/EOL)**
([above](#find-the-findings-you-need)). The Statistics pages filter by **Category** and **EOS / EOL**, and
**Workspace › Statistics › Leadership** charts the open findings by category
([chapter 6](06-dashboards-and-reports.md#statistics)).

**Change a category.** Where the automatic choice is wrong, choose the category by hand:

* One finding: click **Edit**, choose the **Category** and click **Save**.
* Many findings: tick them in a findings list, choose **Bulk actions › Bulk edit (severity, category, EOL)…** (called
  **Edit severity / plan…** before 1.1.24), pick the **Category** and click **Apply**.

A category chosen by hand is kept when later uploads update the finding, and the **Details** card marks it **set by
hand**. To let Yaqiz work the category out again, choose **Automatic**. In the **Edit** dialog this option shows the
current automatic category, for example **Automatic (Application)**, or reads **Automatic (recalculated)** when the
category was chosen by hand.

## Change a finding's status

Status changes need the permission "Change finding status" (the Analyst, Maintainer and Owner roles have it). Buttons
you may not use are not shown. Open the finding and use the header buttons or the **⋯** (More actions) menu:

| Action | Where | Result |
|---|---|---|
| **Close** | Header, open findings | **Fixed**. A note is required. |
| **Reopen** | Header, closed findings | **Open**. A risk-accepted finding leaves its accepted risk (you confirm first). |
| **Mark confirmed** / **Mark not confirmed** | ⋯ menu | Adds or removes the **Confirmed** badge. Duplicates and false positives cannot be confirmed. |
| **False positive** | ⋯ menu | **False positive**. A note is required. |
| **Out of scope** | ⋯ menu | **Out of scope**. A note is required. |
| **Submit risk acceptance…** | ⋯ menu, open findings | Opens a risk acceptance for this finding. It is **Risk accepted** once someone else approves it ([below](#accepted-risks)). |
| **Add control…** *(new in 2.2.2)* | ⋯ menu, open findings | Stays **Open**. Its risk goes down once someone else approves the control ([below](#controls)). |
| **Unaccept risk** | ⋯ menu, risk-accepted findings | **Open** again; the finding leaves its accepted risk. |
| **Mark as duplicate of…** | ⋯ menu | **Duplicate** of the **Original finding ID** you enter. |
| **Reset duplicate status** / **Set as original** | ⋯ menu, duplicates | Makes the finding independent again, or makes it the original of its cluster. |
| **Request retest** *(new in 2.1.0)* | ⋯ menu, open findings | Stays **Open**; the result **Pass** makes it **Fixed** ([below](#retest-a-fix)). |

The ⋯ menu also offers **Request review**, **Push to issue tracker** (see [chapter 5](05-automation.md#ticketing)),
**Copy finding** and **Delete**. Use **Edit** to change the finding's text, severity, CWE, CVSS v3 vector, library,
**Category**, **End of life (EOS/EOL)** *(new in 1.1.24)*, tags, **Planned fix date**, **Fix effort** and *(new in
1.1.19)* the **Custom fields**.

*(New in 1.1.19)* If your administrator made a comment type **Mandatory**, closing a finding, marking it a false
positive or putting it out of scope needs a note of that type first: add it on the **Notes** tab, choosing the
**Comment type**. Otherwise Yaqiz refuses with, for example, "Add a Remediation evidence note before closing this
finding." The same holds for a retest that passed. Uploads, scan updates and connectors close findings without it.

A finding shows one status at a time: **Open**, **Inactive**, **In review**, **Fixed**, **Risk accepted**, **Out of
scope**, **False positive** or **Duplicate**. Duplicates cannot be reopened; reset the duplicate status first. Scan
updates respect your decisions: they reopen fixed findings that reappear but never touch false positives,
out-of-scope, risk-accepted or duplicate findings ([Update a scan](03-bringing-in-findings.md#update-a-scan)).
*(Changed in 2.1.0)* They also reopen inactive findings that reappear, and they close an open finding that the report
itself marks as fixed, a false positive or inactive.

## Assign findings and request reviews

1. Open the finding, click **Edit**, choose the **Assignee** or the **Owner team** and click **Save**. Leave the
   field empty to unassign. To assign many findings at once, use **Bulk actions › Assign…** (dialog **Assign
   findings**): **Assignee** **Unchanged**, **Assign to…** or **Unassign**, and *(new in 1.1.24)* **Owner team**
   **Unchanged**, **Set team…** or **Remove team**.
2. Only open findings can be assigned, and the assignee and the owner team must be able to see the finding. Findings
   that fail are skipped with the reason, for example "the team Database team has no access to this finding". *(Since
   2.0.3)* You can choose only people and teams you may look up, usually those of the organizations you have access to
   ([Assign](../findings/02-statuses.md#assign-assignee-and-owner-team)); this holds for reviewers and testers too.
   Accepting the risk of a finding removes its assignee.
3. Assignees find their work under **Workspace › My tasks**, together with reviews they were asked for, and accepted
   risks and controls *(new in 2.2.2)* waiting for their decision. **My team's queue** there counts the open findings of
   your groups, and *(new in 1.1.28)* **Unclaimed team work** lists those nobody has taken yet, with **Take it**
   ([chapter 1](01-first-steps.md#my-tasks)).

*(New in 1.1.24, changed in 1.1.28)* New findings get their owner by their category, from the server owner, database
owner or application owner of their asset, or a team ([chapter 2](02-inventory.md#the-owners-of-an-asset) and
[Vulnerability routing](../administration/10-vulnerability-routing.md)). When nobody who can see a finding holds that
owner, it goes to the team of **If nobody can take it**, or gets no owner. An owner you set here, with **Assign…** or
through a playbook is set by hand, and routing never changes it. *(Changed in 1.1.28)* An owner team or assignee
that can no longer see the finding is removed from it, with a note on the finding, and the finding is routed again.
The **Owner set** line on the **Details** card tells which it is.

To get a second opinion, choose **⋯ › Request review**, pick the **Reviewers** (they must be able to see the finding),
write a **Note** and click **Request review**. The finding becomes **In review** and the reviewers get an alert. A
reviewer then chooses **⋯ › Clear review**, picks the **Resulting status** (**Keep open**, **Confirmed**, **False
positive**, **Out of scope** or **Fixed**), adds a **Note** and clicks **Clear review**.

## Retest a fix

*(New in 2.1.0)* Before a finding is closed as fixed, you can have somebody check the fix. The finding keeps who checked
it, when, and with what result.

1. On the open finding, choose **⋯ › Request retest**, pick the **Tester** (they must be able to see the finding), write
   a **Note** if you like and click **Request retest**. The finding stays open, shows "Awaiting retest", and the tester
   gets an alert. **My tasks** does not list retests.
2. The tester checks the fix, chooses **⋯ › Record retest result** and picks the **Result**:
   - **Pass — the fix is confirmed, close the finding**: the finding becomes **Fixed**. A **Note** is required. *(New in
     2.2.2)* When a control is in place, test without it: a test that the control stopped does not show that the finding
     is fixed.
   - **Fail — the issue is still present**: the finding stays open and shows "Retest failed", with the tester and the
     **Note**. Request another retest when the next fix is in place.
3. Click **Record result**.

**⋯ › Cancel retest** takes a request back. All of this needs the permission "Change finding status": a tester without
it can check the fix, but somebody else has to record the result. The details are in
[Retest a fix](../findings/02-statuses.md#retest-a-fix).

## Bulk actions

1. In any findings list, tick the findings (the box in the header row selects the whole page). The toolbar shows how
   many are selected; one bulk action handles at most 5,000 ticked findings. *(New in 2.2.0)* When the whole page is
   ticked and the filters find more, click **Select all 175 matching** (with your number) to take every finding they
   find, up to 50,000. The list needs at least one filter for this.
2. Click **Bulk actions** and choose:
   - **Change status…**: **Fixed (close)**, **False positive**, **Out of scope**, **Confirmed**, **Not confirmed**,
     **Open (reopen)**, **Inactive** or **Fix in review**, with an optional **Note** kept when closing.
   - **Bulk edit (severity, category, EOL)…** (called **Edit severity / plan…** before 1.1.24): **Severity**,
     **Category** (one of the categories, or **Automatic**), **End of life (EOS/EOL)** *(new in 1.1.24)*: **Yes**,
     **No** or **Automatic**, **Planned fix date**, **Planned fix version**.
   - **Tags…**: **Add**, **Remove** or **Replace all** tags.
   - **Assign…**, **Request review…**, **Unaccept risk**, **Submit risk acceptance…** (opens one risk acceptance for
     the selected findings of one asset, so it is not offered after **Select all … matching**; see
     [Accepted risks](#accepted-risks)), **Add control…** *(new in 2.2.2; the same, for at most 500 findings; see
     [Controls](#controls))*, **Push to issue tracker** or **Delete…**.
3. Confirm the dialog (**Apply** for most actions). If some findings could not be changed, a dialog lists them with
   the reason, for example "closed findings cannot be assigned" or that you may not change that finding's asset.

*(Changed in 1.1.21)* Check boxes appear only if you may edit or delete findings, and the menu shows only the actions
you may use: **Change status…**, **Request review…** and **Unaccept risk** need "Change finding status" as well,
**Submit risk acceptance…** and **Add control…** the permission to add accepted risks, **Delete…** the permission to
delete findings.

*(Changed in 1.1.30)* Deleting findings, with **Delete…** here or **Delete** in a finding's ⋯ menu, also removes from
their asset the locations that no other finding of the asset reports; locations from a bulk change or added by hand
stay ([Footprint and Libraries](02-inventory.md#footprint-and-libraries)).

## Accepted risks

An accepted risk is a formal, documented decision about the risk of one or more findings of an asset, with an owner
and an expiry date. *(Changed in 2.0.0)* It is the only way to accept a risk: you submit a risk acceptance, and its
findings become **Risk accepted** once someone else approves it. **Accept risk (quick)** is gone. **Respond › Accepted
risks** lists them with their **State**, **Decision**, number of findings, **Owner** and **Expires** date; filter by
**State**, **Expiring within N days**, **Asset** or **Owner**. *(Changed in 2.0.2)* By default the list shows the live
states — **Pending approval**, **Active** and **Expired**; rejected and revoked requests appear when you select them
under **State**.

**Submit one**

1. Click **Submit risk acceptance** (or, on a finding, **⋯ › Submit risk acceptance…**; for many findings, **Bulk
   actions › Submit risk acceptance…**; on an asset, **⋯ › Submit risk acceptance**).
2. Enter a **Name** and choose the **Asset**. The asset must allow risk acceptance (**Allow risk acceptance**; it does
   by default). Selected findings of other assets, and findings that are not open, are left out.
3. Choose the **Recommendation** and the **Decision**: **Accept**, **Avoid**, **Reduce**, **Fix** or **Transfer**.
   Explain them under **Recommendation details** and **Decision details** (compensating controls, justification,
   ticket references).
4. Enter **Accepted by** (name or role, for example CISO). You become the **Owner** of the accepted risk.
5. Check the **Expiration date** (proposed 90 days ahead; leave it empty for no expiry) and the toggles **Reactivate
   findings on expiry** and **Restart SLA on expiry**.
6. Under **Accepted findings**, tick the open findings of the asset this decision covers (at most 5,000), then click
   **Submit for approval**. The request is **Pending approval**; its findings stay open until it is approved.

**Approval.** An approver, someone with the permission "Approve or reject accepted risks and controls" (the Maintainer and Owner
roles have it), opens the request, for example from **Workspace › My tasks**. *(Changed in 2.0.2)* They decide each
finding on its own — **Accept** it (it becomes **Risk accepted** straight away) or **Reject** it (it goes back to open,
with an optional reason) — or use **Approve remaining** and **Reject remaining** to decide the rest at once. The
request resolves on its own once every finding has been decided: **Active** if any was accepted, **Rejected** if none;
a line tracks progress, for example *3 accepted · 2 to review*. A finding already in another accepted risk is left out.
**Block self-approval** under **Settings › System settings › Accepted risks** is on by default: then you cannot accept
your own request's findings, superusers included, and the page says "Awaiting approval. You requested it, so another
approver approves it."

**Expiry.** An alert is sent some days before the expiration date (10 by default). On the date, the accepted risk
becomes **Expired** and, if **Reactivate findings on expiry** is on, its findings are open again and their SLA clock
resumes (or starts again from that day, with **Restart SLA on expiry**). On the accepted risk's page you can also
**Expire now** an active one, **Edit** it, use **⋯ › Add findings…**, remove a finding with its trash icon, or
**Delete** it (its findings stop being risk accepted). An approver other than the requester can **Reinstate** an expired
one with a **New expiration date** and add findings to an active one.

![Submit risk acceptance dialog with findings selected](images/04-risk-acceptance-new.png)

## Controls

*(New in 2.2.2)* A control is something that protects an asset and stops an attack or makes it harder, for example a web
application firewall, an IPS or network segmentation. It does not fix the finding. When you add it and a second person
approves it, the finding stays **Open** with a lower risk until an end date, and **Fix first** and the other lists go by
this risk. Use a control when something stands in the way of the attack until the fix is there. Use an
[accepted risk](#accepted-risks) when you decide not to fix the finding for now.

**Ask for a control**

1. On the open finding, choose **⋯ › Add control…**. For several findings of one asset, tick them in a list and choose
   **Bulk actions › Add control…**.
2. Under **Control**, choose a control of the asset, or **New control…** and enter its name and **Type**.
3. Under **Applies to**, choose whether it covers this CVE on this asset, later scans too, or only this finding.
4. Choose what it does: **Blocks the attack** or **Makes the attack harder**. Log4Shell on an internet-accessible,
   mission critical payment gateway is **Urgent** without a control, **Needs action** when the attack is harder, and
   **Medium** when it is blocked.
5. Under **Proof**, write how you know that it works, and add a log or a screenshot with **Add file**. Check the last
   day under **Valid until** (90 days are suggested, 180 are the maximum).
6. The dialog shows the risk after the approval. It does not show who decides *(changed in 2.2.6)*, and you do not
   choose anybody: the request goes by itself to the people who confirm and approve it, and its page shows who they are.
   Only when nobody can decide about it, a message above the buttons says so, and what you can do about it. Click
   **Ask for approval**.

   ![The dialog Add control: CVE-2021-44228 on Payment Gateway, filled in, with the line Risk after approval: Urgent (88.6) becomes Medium (27.0)](../images/controls-dialog.png)

**Approval.** People with the permission **Approve or reject accepted risks and controls** find the request under
**Workspace › My tasks** and under **Respond › Accepted risks**, tab **Controls**. They read the proof and click
**Approve** or **Reject**. While **Block self-approval** is on, you cannot approve what you asked for. The risk goes down
with the approval, not before, and a note on the finding says so.

**Approval in steps** *(new in 2.2.3)*. Your administrator can ask for more than one person. First the owner of the finding
opens the request and clicks **Confirm**: the control is really there. Then one person of each approver clicks
**Approve**, for example one of AppSec and the VAPT lead. The card **Approval** on the page of the request shows who has
decided and who is asked now. The risk goes down with the last approval ([Approval in
steps](../findings/09-controls.md#approval-in-steps-new-in-223)).

**End.** After the last day, the risk goes back up by itself; an alert comes before that. **Extend…** on the page of the
control asks for a new approval, **End now** ends it at once, and **⋯ › Switch control off…** stops everything the
control was approved for, for example while the firewall is in maintenance.

**When the risk does not go down**, the card **Controls** on the finding says why, for example "CVE-2017-5638 is not
covered.": a finding with several vulnerabilities keeps its risk until all of them are covered. A risk set by hand or by
a playbook stays as it is.

The severity, the status and the SLA date never change with a control. All rules, with examples, are in
[Controls](../findings/09-controls.md).

## Bundles

A bundle holds related findings of one scan, for example every vulnerability fixed by upgrading one library, so
they can be triaged and ticketed together. Bundles are created when a scan is uploaded with **Bundle findings by**
(**Library name**, **Library name + version**, **File path** or **Finding title**; see [Upload a scan
report](03-bringing-in-findings.md#upload-a-scan-report)), provided the **Bundles** system setting is on (it is by
default). Duplicates are not bundled.

1. Open **Findings › Bundles** to see each bundle's **Max severity**, **Scan**, **Asset**, **Findings** and
   **Open** counts.
2. Click a bundle to open the findings list filtered to it, then use filters and **Bulk actions** as usual.

A finding's bundle is shown as **Bundle** on its detail page.

*(Changed in 1.1.26)* When an administrator turns **Bundles** off under **Settings › System settings**,
**Findings › Bundles** leaves the menu and the search, and the page itself, opened from a bookmark or a
link, says "Bundles are turned off". Uploads offer no **Bundle findings by**, a finding's page does not show its
bundle, and no bundle can be made, renamed or deleted. The bundles made before are kept with their findings, and an
issue tracker set to **One ticket per bundle** keeps using the bundle's ticket. Turning the setting on brings
everything back at once.

## Write-ups

Write-ups are reusable texts for manual findings from penetration tests and reviews: title, severity, CWE, CVSS v3
vector, description, how to fix, impact, references, vulnerability IDs and tags.

1. Open **Findings › Write-ups** and use **Search write-ups** to find one.
2. Click a write-up to read it. To use it, choose it under **Start from a write-up** on the **New Finding** form
   ([chapter 3](03-bringing-in-findings.md#add-a-single-finding-by-hand)) *(new in 1.1.19)*: the form is filled from
   the write-up and you change what is specific to this finding.
3. To add or change write-ups, you need the permission "Manage write-ups and report layouts": click **New
   write-up**, or use a write-up's menu to **Edit** or **Delete** it. Deleting a write-up does not affect findings.

## Vulnerability explorer

**Respond › Vulnerability explorer** groups findings by CVE or advisory, with EPSS and CISA KEV intelligence. Use it to
answer "where are we exposed to this vulnerability?" and to spot the exploited ones first. The page header shows when
threat intelligence was last synced and how many CVEs are known exploited. It starts from your findings; to hear about
new vulnerabilities as they are published, use [Advisories](#advisories).

1. Search by **CVE / advisory ID**, or filter, for example by **Known exploited (KEV)**, **Used in ransomware**, **EPSS
   score ≥ (0-1)**, **Fix available**, **Asset criticality** or **Asset internet accessible**.
2. Read the row: **Max severity**, **EPSS** (bar and score), **Exploitation** (**KEV** and **Ransomware** badges with
   the date added), the number of **Open** and **Total** findings, **Assets** and **Assessments** affected, and when
   it was **First seen** and **Last seen**. Rows are sorted by open findings; click a heading to re-sort.
3. Click a row to list all its findings, or the **Open** count to list only the open ones. Since 1.1.16 every count
   opens the findings it counts, and **Columns** can add **Assets affected**, the assets with an open finding of the
   vulnerability.

Since 1.1.16 the vulnerabilities of your endpoints have their own page, **Scope › Endpoints › Vulnerabilities**,
sorted by the number of endpoints affected
([Endpoints › Vulnerabilities](../assets/08-endpoints.md#inventory--endpoints--vulnerabilities)).

Superusers also see **Sync KEV/EPSS**, which downloads the latest CISA KEV catalog and EPSS scores and applies them.

![Vulnerability explorer filtered to known exploited vulnerabilities](images/04-vulnerability-explorer.png)

## Advisories

**Respond › Advisories** tells you about vulnerabilities as they are published, before a scan finds them on your assets.
An advisory is one such notice: a new CVE, a vulnerability exploited in the wild (often the first sign of a zero-day)
or a vendor's security advisory. Yaqiz polls the advisory feeds every hour: by default **CISA KEV** (the catalog of
known exploited vulnerabilities), **NVD** (every new CVE) and the **GitHub Advisory Database**, plus the RSS feeds your
administrator turned on or added, for example a vendor's security advisories. An administrator chooses the feeds and
keeps the watchlist of the products and vendors you run under **Settings › Risk & matching › Advisory feeds**
([chapter 7](07-administration.md#advisory-feeds)); with the permission "Edit system settings",
**Feeds and watchlist** on this page takes you there.

Advisories are public information, so everyone sees the same list. What differs from one person to the next is which
of their findings an advisory affects.

![Advisories page with its summary tiles and tabs, listing seven advisories: CISA KEV entries for FortiOS and Cisco IOS XE that match the watchlist, and advisories that affect findings](images/04-advisories.png)

1. Read the tiles: **New this week** (with the total below), **Exploited this week** (added to CISA KEV), **Watchlist
   matches this week**, **Affecting your findings** (the advisories with a CVE of an open finding you can see) and
   **Not reviewed**. Click a tile to open the matching tab.
2. Choose a tab:
   * **All**: every advisory, newest first.
   * **Exploited (KEV)**: vulnerabilities known to be exploited, that is the CISA KEV entries and the advisories of the
     other feeds for a CVE in the KEV catalog.
   * **Matches watchlist**: advisories that name a watchlist term, for example `FortiOS` or `Cisco IOS XE`, as a whole
     word in their title, summary or products. The **Watchlist** column shows the terms.
   * **Affects my findings**: advisories with a CVE that an open finding you can see carries.
   * **Not reviewed**: advisories that nobody has marked as reviewed yet.
3. Search with **Search title, summary, CVE**, or click **Add filter** for **Severity**, **Source type**, **Published
   from** and **Published to**. Click the **Published**, **CVSS** or **EPSS** heading to sort.
4. Read a row: the **ID** (a link to the advisory's web page), the **Title** with the products it names, **Severity**,
   **CVSS**, **EPSS**, **Exploited** (a **KEV** badge), **Watchlist**, **Affects**, the **Source** feed and
   **Reviewed**. CISA KEV entries have no severity or CVSS score of their own: their severity shows **Unknown**.

Click a row to open the advisory in a panel on the right: its summary, **Source**, **Published**, **First seen**,
**CVSS** with the vector, **EPSS**, **CWE** and **Known exploited**; for a CISA KEV entry also the **KEV date**, the
**Required action** and its **Due date**; then its **CVEs**, **Products** and **References**. **Open advisory** opens
its web page, like the link on the **ID**.

**From an advisory to your findings.** Yaqiz compares the CVEs of each advisory with the vulnerability IDs of the open
findings you may see. When some match, **Affects** shows how many, for example **6 findings on 6 assets**, and the
panel repeats it: "Affects 6 findings on 6 assets that you can see." Click the count, or **Open findings**, to list
these findings: the findings list opens with the filters **Vulnerability ID** and **Open (actionable)** set. From there
you assign, ticket, close or accept them as usual. Each CVE under **CVEs** opens the open findings with that CVE alone.
The counts include only the findings you may see, so a colleague in another team may see other numbers for the same
advisory.

**Review.** When you have checked an advisory, for example found that you do not run the product, click **Mark
reviewed** in its row or panel. It then shows **Reviewed** for everyone, with who reviewed it and when, and leaves the
**Not reviewed** tab; click **Reviewed** to take it back. Marking needs the permission "Edit system settings" or a
global role that may edit findings, such as Analyst; others see **Reviewed** or **Not reviewed** only.

**Alerts.** To hear about new advisories without opening the page, subscribe to **New exploited vulnerability (CISA
KEV)**, **New advisory matching the watchlist** or **New advisory affecting your findings** under **Settings ›
Notifications › My alerts** ([chapter 1](01-first-steps.md#the-layout)). An alert about your findings comes only when
you can see at least one affected finding, and counts only the findings you can see. A feed's first successful poll
fills the list without alerts.

If the page says **No advisories yet**, no feed has delivered any advisories so far. The feeds are polled every hour,
and the server must be able to reach them; ask your administrator to check them
([chapter 7](07-administration.md#advisory-feeds)).

## Root causes

**Respond › Root causes** correlates open findings into the vulnerable library versions and CVEs behind them: fix one
root cause, close many findings. The menu entry appears only when the optional feature **Root cause correlation** is
on (it is by default, under **Settings › Optional features**).

1. Read the tiles: **Root causes**, **Findings covered**, **Fix available** (root causes with a known upgrade) and
   **Urgent**.
2. Narrow the table with **Search library or CVE** and the **All** / **Libraries** / **CVEs** switch. Each row shows
   the **Risk**, the **Fix** ("upgrade to …" when known), **Open findings**, **CVEs**, **Assets**, **Organizations** and
   **Max priority**.
3. Sort by **Open findings** or **Max priority** to plan the upgrades that remove the most risk, then click a row to
   open its findings and assign or ticket them.

Next: [5. Automation and integrations](05-automation.md)
