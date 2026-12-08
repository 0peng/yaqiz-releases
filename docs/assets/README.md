# Model Your Assets

[Documentation](../README.md)

Every finding in Yaqiz belongs to an asset, and every asset to an organization. How you model them decides who sees
which findings, how each finding is prioritized and how the numbers add up on dashboards and reports. This section
explains organizations and assets, the asset hierarchy and bulk changes, the IP addresses, host names, owners and
applications of a server that an asset upload brings *(new in 1.1.14)*, engagements and tests, owners and members,
business context, the operating system of a server with its end-of-life state *(new in 1.1.13)*, the software
inventory with its CVEs, and asset types and endpoints *(new in 1.1.15)*, with their own uploads and vulnerabilities
*(new in 1.1.16)*. Written for Yaqiz 1.1.16; what is new in this release is marked *(new in 1.1.16)*.

| Page | What it covers |
|---|---|
| [Organizations and assets](01-introduction.md) | The data model, lists, the asset page (addresses and applications *(new in 1.1.14)*), the form with asset types *(new in 1.1.15)*, bulk edit, CSV, the server owner and application owner columns, filters and fields *(new in 1.1.24)* |
| [Hierarchy and change plans](02-hierarchy-and-change-plans.md) | Parent and child assets, changes from a spreadsheet, [addresses, owners and applications](02-hierarchy-and-change-plans.md#addresses-owners-and-applications) *(new in 1.1.14)*, endpoint columns *(new in 1.1.15)*, endpoint uploads marked *(new in 1.1.16)*, [server owner and application owner columns](02-hierarchy-and-change-plans.md#server-owner-and-application-owner-columns-new-in-1124) *(new in 1.1.24)* |
| [Engagements and tests](03-engagements-and-tests.md) | Engagements for a pentest or a pipeline, and their tests |
| [Owners and members](04-owners-and-members.md) | Who sees what, roles, **Assign owner…**, [server owner and application owner](04-owners-and-members.md#server-owner-and-application-owner-new-in-1124) with [an example](04-owners-and-members.md#who-owns-which-vulnerability-an-example-new-in-1124) *(new in 1.1.24)*, whose work a finding is, asset manager and assignee |
| [Operating system and end of life](05-operating-system-and-end-of-life.md) | EOS/EOL servers *(new in 1.1.13)*, all the findings on them *(new in 1.1.14)* |
| [Business context](06-business-context.md) | Criticality, exposure, **Needs Attention**, priority drivers, grades, [regulations](06-business-context.md#regulations) by country *(new in 1.1.16)* |
| [Software inventory and CVE matching](07-software-inventory.md) | *(New in 1.1.15)* Upload your software, CVEs by exact version (versions ending in "v" *(fixed in 1.1.16)*), **Software** tab, findings from software |
| [Endpoints](08-endpoints.md) | *(New in 1.1.15)* Asset types, **Inventory › Endpoints › All**, assigned user, department, last seen; [Vulnerabilities](08-endpoints.md#inventory--endpoints--vulnerabilities) and [Uploads](08-endpoints.md#inventory--endpoints--uploads) *(new in 1.1.16)* |

New in 1.1.16: **Inventory › Endpoints** is a menu group with **All**, **Vulnerabilities** and **Uploads**. An endpoint
upload adds and changes your endpoints from one spreadsheet and then the software on them, in two steps
([Endpoints](08-endpoints.md#inventory--endpoints--uploads)). Yaqiz has 40 built-in regulations, among them those of
the UAE, Saudi Arabia and Egypt, and the asset form groups them by country
([Business context](06-business-context.md#regulations)).

## Related sections

* [Import Data](../import/01-introduction.md): bring findings into your assets, also one report for many servers.
* [Triage Findings](../findings/01-introduction.md): work through the findings of an asset.
* [Metrics & Reports](../reports/README.md): dashboards and reports by organization, asset, asset type and operating
  system.
* [Administration](../administration/01-users-groups-roles.md): users, groups and roles, SLAs, the end-of-support list,
  the [Software Check](../administration/09-software-check.md).
