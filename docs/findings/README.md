# Triage Findings

[Documentation](../README.md)

A finding is one vulnerability or weakness on one of your assets. The pages of this section explain how to read a
finding, how to move it to a decision (fixed, false positive, out of scope or accepted risk), how a control lowers its
risk until it is fixed *(new in 2.2.2)*, how Yaqiz handles duplicates, and how to find the findings that matter with
filters, the Vulnerability explorer and advisories. They are for analysts and asset owners. Written for Yaqiz 2.2.6,
with the names its menu and screens use since 2.0.0 ([what was renamed](../upgrade-notes.md#upgrading-to-200)); what
each release added is marked with its version, such as *(new in 1.1.24)*.

| Page | What it covers |
|---|---|
| [Introduction to Findings](01-introduction.md) | What a finding is, the parts of a finding page (comment types, editing and deleting notes and files, custom fields, *new in 1.1.19*; **Owner set** and end of life set by hand, *new in 1.1.24*; where the **Reachability** comes from, *new in 2.2.0*), the categories with **Software** *(new in 1.1.24)*, the findings lists with **Fix first** *(new in 2.1.0)*, the badge and the card of a control *(new in 2.2.2)* |
| [Finding statuses and triage](02-statuses.md) | Each status and how it is set, mandatory comment types *(new in 1.1.19)*, reviews, retests of a fix *(new in 2.1.0)*, bulk actions and the findings they skip *(1.1.19)*, all matching findings at once *(new in 2.2.0)*, **Add control…** *(new in 2.2.2)*, end of life in **Bulk edit** and the owner team in **Assign** *(new in 1.1.24)*, whom you can choose *(changed in 2.0.3)*, deleting and the locations it removes *(changed in 1.1.30)*, reopening and what scan updates change *(changed in 2.1.0)* |
| [Duplicates and deduplication](03-duplicates.md) | How duplicates are found, one asset per host from connectors *(new in 1.1.23)*, clusters, correcting duplicates |
| [Accepted risks](04-risk-acceptances.md) | **Submit risk acceptance…** and where it is offered, approvals for every risk acceptance and the end of quick acceptance *(changed in 2.0.0)*, expiry (**Expire now** on active ones only, *1.1.19*), **Reinstate**, playbooks that add findings to a risk acceptance |
| [Controls](09-controls.md) | *(New in 2.2.2)* A firewall, an IPS or another protective measure that blocks an attack or makes it harder: what it changes in the risk, how to ask for it, who decides and the approval in steps *(new in 2.2.3)*, how to extend, end and switch it off, the rules with examples, why it sometimes has no effect, and the calls for scripts |
| [Creating findings by hand](05-creating-findings.md) | The **New finding** form, its fields (**Start from a write-up** and custom fields, *new in 1.1.19*; a required description, *1.1.19*), write-ups |
| [Filters and saved views](06-filters-and-views.md) | Filter groups, asset type *(new in 1.1.15)*, **Application security** and **Asset operating system** *(new in 1.1.23)*, yes/no filters, age and aged findings, end-of-life servers, the **Software** category and **Owner set** *(new in 1.1.24)*, owners, **Export** *(1.1.21)* and its column names *(changed in 2.0.0)*, **Control in place** *(new in 2.2.2)*, **Views** to save a list and share it with a team *(new in 2.2.0)*, addresses with the v3 names *(changed in 2.0.0)* |
| [Vulnerability explorer](07-vulnerability-explorer.md) | Findings grouped by vulnerability, root cause and library; counts that open their findings and the endpoint vulnerabilities *(new in 1.1.16)*; what **Sync KEV/EPSS** reports *(1.1.19)* |
| [Advisories](08-advisories.md) | New CVEs and exploited vulnerabilities, the watchlist, affected findings, the advisories of the Home **Snapshot** *(new in 1.1.23)* |

New to triage? Read the introduction, then [Finding statuses and triage](02-statuses.md) and
[Filters and saved views](06-filters-and-views.md).

New in 2.2.3: a control can need more than one person. The owner of the finding confirms it, then the people your
administrator chose approve it, for example AppSec and the VAPT lead ([Approval in
steps](09-controls.md#approval-in-steps-new-in-223)). *(Changed in 2.2.6)* The page of the request says who decides, no
longer the dialog **Add control**.

New in 2.2.2: a finding can get a **control**, for example a web application firewall in front of its asset that blocks
the attack or makes it harder. When a second person has approved it, the finding stays open with a lower risk until an
end date ([Controls](09-controls.md)). The badge and the filter **Control in place** mark these findings, and reports
and tickets say why the risk is lower. **Fix first** has a new order: the risk level decides first, from Urgent to Low,
and the SLA date within a level ([The findings lists](01-introduction.md#the-findings-lists)).

New in 2.2.0: **Views** saves the filters, the sort order, the columns and the page size of a list under a name, for you
or for a team ([Saved views](06-filters-and-views.md#saved-views)). **Select all … matching** lets a bulk action change
every finding that the filters find, not only the page on the screen
([Select all matching findings](02-statuses.md#select-all-matching-findings)). Uploads fill in the **Reachability** of
new findings, which counts in their priority, and the API explains how a finding got its priority. SLA alerts go out 14,
7 and 1 days before the due date and once it has passed: to the owner team of the finding or, without one, to the people
who subscribed ([SLAs and prioritization](../administration/03-slas-and-prioritization.md)).

New in 2.1.0: **Findings › Fix first** lists the open findings in the order to fix them. *(Changed in 2.2.2)* The risk
level decides first, from Urgent to Low, and the SLA date within a level
([The findings lists](01-introduction.md#the-findings-lists)). **⋯ › Request retest** has a
colleague check a fix: a pass closes the finding, a fail leaves it open ([Retest a fix](02-statuses.md#retest-a-fix)).
**Update scan** follows the status in the report: an open finding that the report marks as fixed, a false positive or
inactive is closed, and an inactive finding that comes back is reopened ([Reopening](02-statuses.md#reopening)).

New in 2.0.3: the assignee, the owner team and the reviewers of a finding can only be people and teams you may look up
([Assign](02-statuses.md#assign-assignee-and-owner-team)).

New in 2.0.0: the menu has new sections. The findings lists are under **Findings** (**Open**, **Fixed**, **Risk
accepted**, **All**, **Bundles**, **Write-ups**); **Accepted risks**, the **Vulnerability explorer**, **Advisories**
and **Root causes** are under **Respond**; **Libraries** is under **Scope**. Every risk is accepted through
**Submit risk acceptance…** and an approver; quick acceptance is gone, and findings accepted quickly in 1.x stay risk
accepted ([Accepted risks](04-risk-acceptances.md#quick-acceptance)). On a finding page, Component is **Library**,
Locations is **Footprint** and Mitigation policy is **Fix guidance**; the risk band Needs Action is **Needs action**.
The page address uses the v3 filter names, and links with the 1.x names still open the same list
([Saved views](06-filters-and-views.md#saved-views-the-page-address)). **Export** uses new column names.

New in 1.1.30: the setting that switches deduplication on is called **Deduplicate findings** again, as before 1.1.29
([Duplicates](03-duplicates.md#for-administrators)). Deleting findings, one, several selected or with their scan or
assessment, also removes from the asset the locations that no other finding of the asset reports; locations from the
asset inventory and locations added by hand stay
([Finding statuses and triage](02-statuses.md#change-the-status-of-one-finding)).

New in 1.1.29: the pages use Yaqiz's own words. The statuses Active, Verified and Mitigated are now **Open**,
**Confirmed** and **Fixed**, a finding under review is **In review**, and one under defect review is **Fix in review**.
On a finding page, Mitigation is **How to fix** and Steps to Reproduce is **How to reproduce**; note types are
**comment types**. Finding groups are **Bundles**, finding templates are **write-ups**, and engagements and tests are
**assessments** and **scans**. Simple and full risk acceptances are **quick acceptances** and **acceptances with
approval**, and the decision Mitigate is **Reduce**. The filter Active is **Not closed**. Links with `status_any`
take the new words and still take the earlier ones ([Saved views](06-filters-and-views.md#saved-views-the-page-address)).
The API keeps its paths and field names, but a finding's `display_status` and status history use the new words
*(corrected in 1.1.30)* ([API overview](../automation/04-api.md#new-in-1129)).

New in 1.1.26: while an administrator has turned **Bundles** (then called Finding groups) off under **Settings › System
settings**, **Findings › Bundles** is not in the menu and a finding's page does not show its bundle; the
bundles are kept ([Introduction to Findings](01-introduction.md#the-findings-lists)).

New in 1.1.24: a new finding gets an owner by its category, the server owner or the application owner of its asset,
or a team, and **Owner set** on the finding page and in the filters says how it got it
([Introduction to Findings](01-introduction.md#the-parts-of-a-finding-page)). A finding with an owner team or an
assignee is owned by them only. **Bulk actions › Assign…** also sets the owner team, **Edit** and **Bulk edit
(severity, category, EOL)…** set end of life by hand, and installed programs have a category of their own, **Software**
([Categories](01-introduction.md#categories)).

New in 1.1.23: the **Snapshot** card on Home opens the findings and advisories it counts; the filters **Application
security (applications and app-sec scanners)** and **Asset operating system (Windows, Unix/Linux …)** are new
([Filters and saved views](06-filters-and-views.md#the-filter-groups)); connectors no longer create a second asset for
the same host, so its findings are compared with each other ([Duplicates](03-duplicates.md#how-deduplication-works)).

New in 1.1.21: buttons, menus and bulk selection for actions your roles do not allow are not shown, and the **New
finding** page names the permission it needs. Without a valid license, Yaqiz is view only: findings can be read but
not changed or exported.

New in 1.1.20: a row of a table or chart grouped by **Owner group** or **Owner**, for example on the **Ownership**
dashboard, opens that owner's findings ([Owners and people](06-filters-and-views.md#owners-and-people)).

New in 1.1.19: **New finding** requires a description and offers **Start from a write-up** and custom fields; notes can
be edited, deleted and given a comment type, and a **Mandatory** comment type is asked for before a finding is closed
([Change the status of one finding](02-statuses.md#change-the-status-of-one-finding)); files can be deleted; **Bulk
actions** list the findings they skipped, with the reason.

New in 1.1.16: every count in the **Vulnerability explorer** opens the findings it counts, and **Assets affected** can
be shown from **Columns**. **Scope › Endpoints › Vulnerabilities** is the same page for your endpoints, sorted by
the number of endpoints affected ([Endpoints](../assets/08-endpoints.md#scope--endpoints--vulnerabilities)).

New in 1.1.15: the filter **Asset type (endpoint, server …)** on **Findings** and in the **Vulnerability explorer**
keeps the findings of servers, endpoints or any other asset type, and the column **Asset type** shows it. When an
administrator switches on findings from software, the software inventory adds one finding per CVE that affects
software installed on an asset, found by **Yaqiz software check**
([Software inventory and CVE matching](../assets/07-software-inventory.md#findings-from-software)).

New in 1.1.14: the **Age** of a finding follows the aging methodology your administrator sets, the list sorts by age,
and the filters **Aged (past the aging threshold)** and **On end-of-life server (EOS/EOL)** are new; the filter about
end-of-life software is now called **End-of-life software (EOS/EOL)**. A superuser who requested a risk acceptance can
no longer approve it while **Block self-approval** is on.

## Related sections

* How findings get into Yaqiz: [Introduction to uploading](../import/01-introduction.md)
* The assets that findings belong to: [Organizations and assets](../assets/01-introduction.md)
* Servers past end of support: [Operating system and end of life](../assets/05-operating-system-and-end-of-life.md)
* Workstations and laptops: [Endpoints](../assets/08-endpoints.md)
* Playbooks that do the routine triage for you: [Automation & API](../automation/README.md)
* Who owns a new finding: [Vulnerability routing](../administration/10-vulnerability-routing.md)
* Deadlines and priorities: [SLAs and prioritization](../administration/03-slas-and-prioritization.md)
* Counting findings over time: [Statistics](../reports/02-insights.md), and how old they are:
  [Vulnerability aging](../reports/07-vulnerability-aging.md)
* Every filter key, for scripts and dashboards: [Filter queries](../support/02-filter-queries.md)
