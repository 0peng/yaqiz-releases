# Model Your Assets

[Documentation](../README.md)

Every finding in Yaqiz belongs to an asset, and every asset to an organization. How you model them decides who sees
which findings, who owns them, how each finding is prioritized and how the numbers add up on dashboards and reports.
This section explains organizations and assets with their category *(new in 1.1.28)*, the asset structure and bulk
changes, the IP addresses, host names, owners and applications of a server that an asset upload brings *(new in
1.1.14)*, assessments and scans, the members who can see an asset and the owners who are responsible for it: the
server owner and the application owner, who get its vulnerabilities by category *(new in 1.1.24)*, the database owner
and the business owner *(new in 1.1.28)*, then business context, the operating system of a server with its
end-of-life state *(new in 1.1.13)*, the software inventory with its CVEs, asset types and endpoints *(new in 1.1.15)*,
with their own uploads and vulnerabilities *(new in 1.1.16)*, also brought in from your asset inventory without
duplicate assets *(new in 1.1.23)*, and the data quality checks of the inventory and its owners *(new in 1.1.28)*.
Written for Yaqiz 2.2.6, with the names its menu and screens use since 2.0.0 ([what was
renamed](../upgrade-notes.md#upgrading-to-200)); 1.1.28 also brings the changes of 1.1.27. What each release added is
marked with its version, such as *(new in 2.1.0)*. Buttons and bulk actions follow your permissions, and without a
valid license Yaqiz is view only *(changed in 1.1.21)*.

| Page | What it covers |
|---|---|
| [Organizations and assets](01-introduction.md) | The data model, lists, the organization page with **Total findings** and **Remediated** *(new in 2.1.0)*, the asset page (addresses and applications *(new in 1.1.14)*), the form with asset types *(new in 1.1.15)*, bulk edit, CSV, buttons and bulk actions that follow your permissions *(changed in 1.1.21)*, **Allow risk acceptance** and **Submit risk acceptance** *(changed in 2.0.0)*, the filters **Asset type is not**, **Never scanned**, **Last scanned on or after**, **Last scanned on or before** and **Operating system family** *(new in 1.1.23)*, the server owner and application owner columns, filters and fields *(new in 1.1.24)*; [the asset category](01-introduction.md#the-asset-category-new-in-1128), the **Owners** card, the database owner and business owner columns and filters, **Owned by person** and **Owned by team**, the **Data quality** filters, **Added on or after (date or time)**, **Give access…** (formerly **Assign owner…**) and the **ownership problems** button *(new in 1.1.28)*; the tab **Controls** *(new in 2.2.2)* |
| [Structure and bulk changes](02-hierarchy-and-change-plans.md) | Parent and child assets, bulk changes from a spreadsheet, [addresses, owners and applications](02-hierarchy-and-change-plans.md#addresses-owners-and-applications) *(new in 1.1.14)*, endpoint columns *(new in 1.1.15)*, endpoint uploads marked *(new in 1.1.16)*, the operating system **From an upload** *(changed in 1.1.23)*, [owner columns](02-hierarchy-and-change-plans.md#owner-columns) `server_owner` and `application_owner` *(new in 1.1.24)*, `database_owner`, `business_owner` and `category`, `access` and `access_group`, and the warning on `asset_owner` *(new in 1.1.28)*, the columns `risk_model` and `sla_policy` *(changed in 2.0.0)* |
| [Assessments and scans](03-engagements-and-tests.md) | Assessments for a pentest or a pipeline, and their scans, **Total findings** and **Remediated** on the assessment page and **Preview changes** before a scan is updated *(new in 2.1.0)*, the end-of-life check assessment *(new in 1.1.13)*, **New assessment** only for those who may create assessments *(changed in 1.1.21)*, the **Calendar** button while the calendar is turned off *(changed in 1.1.26)* |
| [Owners and members](04-owners-and-members.md) | Who sees what, groups that follow your identity provider *(new in 2.1.0)*, roles **Viewer**, **Uploader** and **Analyst** *(renamed in 2.0.0)*, members who can see an asset but do not own it *(changed in 1.1.28)*, removing a member with a handover *(new in 1.1.28)*, [Give access…](04-owners-and-members.md#give-access-a-role-on-many-assets-at-once) and **Remove access** *(changed in 1.1.28, formerly **Assign owner…**)*, [the four owners of an asset](04-owners-and-members.md#the-four-owners-of-an-asset): server owner and application owner *(new in 1.1.24)*, database owner and business owner, who can be an owner, where an owner came from, the **Owners** card, setting owners by hand, in bulk, by rule or by connector, and what happens when someone loses or gains access *(new in 1.1.28)*; [an example](04-owners-and-members.md#who-owns-which-vulnerability-an-example-new-in-1124) *(new in 1.1.24)*, whose work a finding is *(changed in 1.1.28)*, contacts, owners and assignees, the **Members** tab without **Add member** for those who may not manage members *(changed in 1.1.21)* |
| [Operating system and end of life](05-operating-system-and-end-of-life.md) | EOS/EOL servers *(new in 1.1.13)*, also with Debian 11, Amazon Linux 2 and Oracle Linux 7 *(new in 2.2.5)*, all the findings on them *(new in 1.1.14)*, the operating system from inventory connectors and uploads, which value wins, and the **Operating system family** filter *(new in 1.1.23)*, the owner of the end-of-life finding by category and the end-of-life flag set by hand *(new in 1.1.24)* |
| [Business context](06-business-context.md) | Criticality, exposure and what it means for the reachability of new findings *(new in 2.2.0)*, what protects an asset *(new in 2.2.2)*, **Missing context**, priority drivers, [grades](06-business-context.md#grades), [regulations](06-business-context.md#regulations) by country *(new in 1.1.16)* |
| [Software inventory and CVE matching](07-software-inventory.md) | *(New in 1.1.15)* Upload your software, CVEs by exact version (versions ending in "v" *(fixed in 1.1.16)*), **Software** tab, findings from software; installed software from ManageEngine Endpoint Central and the filters **Vendor (exactly)**, **Product (exactly)** and **Version known** *(new in 1.1.23)*; the owner of each finding by category *(new in 1.1.24)* |
| [Endpoints](08-endpoints.md) | *(New in 1.1.15)* Asset types, **Scope › Endpoints › All**, assigned user, department, last seen; [Vulnerabilities](08-endpoints.md#scope--endpoints--vulnerabilities) and [Uploads](08-endpoints.md#scope--endpoints--uploads) *(new in 1.1.16)*; endpoints from ManageEngine ServiceDesk Plus and Endpoint Central, the **MAC address**, and connectors that reuse existing assets *(new in 1.1.23)* |
| [Data quality](09-data-quality.md) | *(New in 1.1.28)* **Scope › Assets › Data quality**: assets without an owner, owners who cannot see their assets or vulnerabilities, vulnerabilities without an owner, [possible duplicates](09-data-quality.md#possible-duplicates) and missing facts; the fixes **Apply default owner rules**, **Give them an owner** and **Check owners**; the **ownership problems** button, the **Data quality** filters and the API |

New in 2.2.5: servers with Debian 11, Amazon Linux 2 or Oracle Linux 7 are end of life, and get an end-of-life finding
within a day after the upgrade ([End-of-support list](../administration/04-end-of-support-list.md#built-in-entries)).

New in 2.2.2: the asset page has the tab **Controls** for what protects the asset, such as a web application firewall or
network segmentation. After a second person has approved what a control does to an attack, the findings it covers have a
lower risk until an end date ([Controls](../findings/09-controls.md)).

New in 2.2.0: when a scan does not say whether vulnerable code can be reached, a new finding on an internet-accessible
asset starts as potentially reachable, which raises its priority a little ([Business
context](06-business-context.md#the-fields)). The members of a finding's owner team get the alerts about its SLA
([SLA alerts](../administration/03-slas-and-prioritization.md#sla-alerts)).

New in 2.1.0: the pages of an organization and of an assessment show **Total findings** and **Remediated** next to the
open findings, so you see how much of what was found has been fixed ([Organizations](01-introduction.md#organizations),
[The assessment page](03-engagements-and-tests.md#the-assessment-page)). **Preview changes** shows what a newer report
would change before you update a scan ([Scans](03-engagements-and-tests.md#scans)). The groups of your identity provider
can decide who is in which group in Yaqiz ([Who sees what](04-owners-and-members.md#who-sees-what)).

New in 2.0.0: the menu has new sections and names. Assets are under **Scope › Assets**, with **Structure** (was
Hierarchy), **Bulk changes** (was Change plans) and **Missing context** (was Needs attention), and the asset page has
the tabs **Footprint** (was Locations) and **Libraries** (was Components). The roles Reader, API_Importer and Writer are
**Viewer**, **Uploader** and **Analyst** ([Owners and members](04-owners-and-members.md#roles)). Every accepted risk
goes to an approver: an asset has **Allow risk acceptance** and no quick acceptance, and the asset page offers
**Submit risk acceptance** ([The asset page](01-introduction.md#the-asset-page)). The API examples use `/api/v3/`, with the names
of the app ([Upgrade notes](../upgrade-notes.md#upgrading-to-200)).

New in 1.1.30: an asset shows its grade from **A** to **F** again, with its score from 0 to 100 when you point at it,
as before 1.1.29 ([Grades](06-business-context.md#grades)). Deleting findings, also with their scan or assessment,
removes the locations on the asset's **Footprint** tab that no other finding of the asset reports; locations from the
asset inventory and those added by hand stay ([The asset page](01-introduction.md#the-asset-page)).

New in 1.1.29: the pages use Yaqiz's own words. Engagements are now **assessments** and tests are **scans**, and the
business context reads **Records held**, **Used by customers**, **Runs on**, **Stage** and **Built by**. The contacts
are the **Team lead** and the **Service manager**, and prioritization engines are **risk models**. Menus and page
titles are in sentence case, such as **Inventory › Assets › Needs attention**. The API keeps its names, such as
`engagement`, `test` and `grade`.

New in 1.1.28: every asset has four owners, and a vulnerability is owned by its owner team and its assignee, never by
the members of its asset ([Owners and members](04-owners-and-members.md)). Default owner rules give assets their owners
([Default owners](../administration/11-default-owners.md)), and **Scope › Assets › Data quality** lists what is
missing ([Data quality](09-data-quality.md)). Assets have a category with the names of the finding categories
([The asset category](01-introduction.md#the-asset-category-new-in-1128)).

New in 1.1.16: **Inventory › Endpoints** is a menu group with **All**, **Vulnerabilities** and **Uploads**. An endpoint
upload adds and changes your endpoints from one spreadsheet and then the software on them, in two steps
([Endpoints](08-endpoints.md#scope--endpoints--uploads)). Yaqiz has 40 built-in regulations, among them those of
the UAE, Saudi Arabia and Egypt, and the asset form groups them by country
([Business context](06-business-context.md#regulations)).

## Related sections

* [Upload Data](../import/01-introduction.md): bring findings into your assets, also one report for many servers.
* [Triage Findings](../findings/01-introduction.md): work through the findings of an asset.
* [Metrics & Reports](../reports/README.md): dashboards and reports by organization, asset, asset type and operating
  system.
* [Administration](../administration/01-users-groups-roles.md): users, groups and roles, SLAs, the end-of-support list,
  the [Software check](../administration/09-software-check.md), [Vulnerability
  routing](../administration/10-vulnerability-routing.md) and *(new in 1.1.28)* [Default
  owners](../administration/11-default-owners.md).
