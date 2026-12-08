# Organizations and assets

[Documentation](../README.md) › [Model Your Assets](README.md)

An asset is something you scan and fix: an application, a service, a server, a laptop, a repository. Every asset
belongs to one organization, and every finding to one asset. This page explains that model, the organization and asset
lists, the asset page, the asset form with its cards, and how to change or export many assets at once. Parents and
children are covered in [Hierarchy and change plans](02-hierarchy-and-change-plans.md), access in
[Owners and members](04-owners-and-members.md), the fields that weigh findings in
[Business context](06-business-context.md), and asset types and endpoints in [Endpoints](08-endpoints.md).

## The data model

Yaqiz stores your security data in five levels. Take the Retail business unit, whose online shop is tested by an
external pentest team every quarter:

```
Retail                        organization  a business unit, team, portfolio or compliance scope
└─ Web shop                   asset         something you scan and fix: application, service, host…
   └─ Q4 penetration test     engagement    a time-boxed activity: a pentest, a review, a CI/CD pipeline
      └─ ZAP Scan             test          one scan import; a reimport of the next report updates it
         └─ 37 findings       findings      the individual issues the report contained
```

You do not need to build this tree before importing: an import can create a missing organization, asset and
engagement, and one report of many servers can create an asset per server
([One asset or many assets](../import/02-one-or-many-assets.md)).

## Organizations

**Inventory › Organizations** lists the organizations you can see with their asset count and open, Critical and High
findings. Filter with **Type**, **Critical** and **Key**, or search by name.

To create an organization you need the global permission `organization.add` (global **Maintainer** or **Owner**):

1. Click **New organization** and enter a **Name**, for example `Retail`.
2. Choose a **Type**: **Team**, **Business application**, **Compliance scope**, **Portfolio** or **Custom**.
3. Optionally switch on **Business critical** or **Key organization**, and add a **Description** and **Tags**.
4. Click **Create organization**.

The organization page shows its details, finding tiles and the tabs **Assets**, **Findings** and **Members**. **Add
asset** creates an asset in it and **Edit** changes it. The trash icon deletes the organization with all of its
assets, engagements, tests and findings. *(Changed in 1.1.21)* These three are shown only to people whose roles allow
them.

## The asset list

**Inventory › Assets › All** lists the assets you can see. Click a row to open the asset, or a count to open those
findings. The buttons at the top open **Hierarchy**, **Needs attention** and **New asset**.

| Column | Shows |
|---|---|
| **Asset** | Name, asset type (**Server**, **Endpoint** … *(new in 1.1.15)*), an **internet** mark and an **incomplete** mark when business context is missing |
| **Organization**, **Parent**, **Children** | Where the asset sits in the hierarchy |
| **Criticality**, **Grade** | Business criticality, and the grade **A** to **F** (— when not graded) |
| **Open**, **Critical**, **High** | Open findings |
| **Locations**, **Asset manager**, **Last scanned**, **Tags** | As named; **Never** when not scanned |
| **End of life** | A red or amber badge for an end-of-life server *(new in 1.1.13)* |

**Columns** shows more: **Operating system** *(new in 1.1.13)*, **Platform**, **Lifecycle**, **SLA** and **Created**,
*(new in 1.1.15)* **Type**, **Assigned user**, **Department**, **Last seen**, **Device model** and **Serial number**,
and *(new in 1.1.24)* **Server owner** and **Application owner**, such as "Server team (team)", with "from
srv01.example.com" when an application uses its server's role. Your choice is kept in this browser. Click a heading to
sort; rows without a value sort last in both orders.

**Add filter** offers filters in five groups:

* **Ownership**: **Asset type** *(new in 1.1.15)*, **Asset type is not** *(new in 1.1.23)*, **Organization**, **Is a
  child asset**, **Tags (any)**. **Asset type** accepts the common words too: `workstation` finds the endpoints
  ([Endpoints](08-endpoints.md#asset-types)).
  *(New in 1.1.24)* **Has a server owner**, **Server owner (team)**, **Server owner (person)** (with **Me**), **Has an
  application owner**, **Application owner (team)** and **Application owner (person)**. They match the role an
  application takes from its server ([Server owner and Application
  owner](04-owners-and-members.md#server-owner-and-application-owner-new-in-1124)).
* **Posture**: **Grade**, **Scanned in last N days**, **Not scanned in last N days**, *(new in 1.1.23)* **Never
  scanned**, **Last scanned on or after** and **Last scanned on or before** (a day), **Has open findings**, **Has open
  findings of severity** *(new in 1.1.15)*.
* **Business context**: **Business criticality**, **Internet accessible**, **External audience**, **Missing priority
  data**.
* **Operating system** *(new in 1.1.13)*: **End of life (EOS/EOL)**, **On an end-of-life server (the server or its
  applications)** *(new in 1.1.14)*, **Operating system**, **End of support within N days**, **Operating system
  (exactly)**, **Operating system family** (**Windows**, **Unix/Linux**, **Other** or **Unknown**) *(new in 1.1.23)*,
  **End-of-support entry**
  ([Operating system and end of life](05-operating-system-and-end-of-life.md#find-end-of-life-servers)).
* **Endpoint** *(new in 1.1.15)*: **Department contains**, **Department (exactly)**, **Assigned user contains (name or
  e-mail)**, **Not seen in last N days (or never)**, **Seen in last N days**.

**Inventory › Endpoints › All** *(new in 1.1.15; a menu group of its own since 1.1.16)* is the same list for the
assets of type **Endpoint**, with the endpoint columns and filters first
([Endpoints](08-endpoints.md#inventory--endpoints--all)). The search box also finds an asset by its assigned user or
serial number.

The same keys work in the page address and in dashboard filters; see
[Filter queries](../support/02-filter-queries.md#41-asset-keys). *(Fixed in 1.1.19)* A value that a filter refuses is
reported with the filter's name as you see it, not its key, for example "Scanned in last N days: Enter a whole number."

## The asset page

![Asset page of Web shop on the Overview tab](../user-guide/images/02-asset-detail.png)

The header shows the grade, the business criticality, the asset type, the operating system and its end-of-life badge
*(new in 1.1.13)*, the assigned user and the department of an endpoint *(new in 1.1.15)*, the exposure marks and the
tags. The red **End of life** badge opens all the open findings of the
asset *(new in 1.1.14)*; an application whose server is end of life shows a **Server end of life** badge that opens the
server. **Import scan** imports a report straight into this asset, and
**Edit** opens the form. The **…** menu offers **New engagement**, **New risk acceptance**, **Add child asset**,
**Copy asset ID** and **Delete asset**. *(Changed in 1.1.21)* Each of them except **Copy asset ID** is shown only to
people whose roles allow it.

The tabs are **Overview**, **Findings**, **Engagements**, **Tests**, **Locations**, **Components**, **Software**
*(new in 1.1.15)*, **Members** and **Risk Acceptances**. **Software** lists the software installed on the asset with its
CVEs ([Software inventory and CVE matching](07-software-inventory.md#the-software-tab-of-an-asset)). The **Overview**
holds:

* tiles **Open**, **Past SLA**, **Known exploited**, **Mitigated** (closed as fixed), **Engagements** and **Tests**,
  each opening what it counts;
* charts of the open findings by severity and by risk;
* **Posture**: the grade and its score out of 100, or **Not graded** until the asset has been scanned;
* **Priority drivers**: how each business field changes the priority of the asset's findings
  ([Business context](06-business-context.md#priority-drivers));
* on an endpoint, the card **Endpoint** *(new in 1.1.15)*: the assigned user, department, device model, serial number
  and **Last seen**, a warning when no scan, import or connector has reported it for over 30 days, and its open findings
  by severity ([Endpoints](08-endpoints.md#the-endpoint-page));
* **Addresses and host names** *(new in 1.1.14)*: the asset's IP addresses and host names, and the URLs the asset
  inventory declared. Those from a change plan, or from its description at the upgrade to 1.1.14, are marked
  **Inventory**; those from scans have no mark. **All locations** opens the **Locations** tab, which marks them the same
  way;
* **Applications on this server** *(new in 1.1.14)*: the server's applications with the port, host name or URL that
  tells each one apart, and their open findings (with how many are Critical or High);
* on an application, the card **Application** instead *(new in 1.1.14)*: **Runs on** the server, a red note when the
  server is end of life, and **Told apart on its server by** its port, host name or URL;
* **Child assets**, **Description** and **Details**, among them **Operating system**, **End of life (EOS/EOL)** and,
  *(new in 1.1.24)* when set, **Server owner** and **Application owner**.

![The cards Addresses and host names, with 192.0.2.20 and srv01.example.com marked Inventory, and Applications on this
server, with HR Portal (hr.example.com), Intranet (https://192.0.2.20/intranet) and Payroll API (port
8443)](../images/asset-page-addresses-applications.png)

How addresses and applications are set, and what they do for imports, is in
[Addresses, owners and applications](02-hierarchy-and-change-plans.md#addresses-owners-and-applications).

Deleting an asset deletes its engagements, tests and findings. Its child assets are kept and become top-level.

## Add an asset

You need `asset.add` in the organization, through a role on it or a global role. *(Changed in 1.1.21)* Without it
anywhere, **New asset** is not shown, and the address of the form says "You need the `asset.add` permission to create
assets." instead of showing the form.

1. Click **New asset**, or **Add asset** on an organization page, or **New endpoint** on **Inventory › Endpoints ›
   All** *(new in 1.1.15)*.
2. Fill in the cards of the form, described below. Only **Name** and **Organization** are required.
3. Click **Create asset**. Yaqiz opens the new asset.

When your license limits the number of assets and the limit is reached, a new asset is refused, for example: "Your
license allows 500 assets and 500 are in use. Remove unused assets or ask your vendor for a larger license."
([Limits](../administration/05-license.md#limits)).

The form has six cards, and a seventh for endpoints:

* **General**: **Name**, **Organization**, **Parent asset**, **Asset type**, **Tags** and **Description**. **Parent
  asset** offers the assets of the same organization that you may edit. **Asset type** *(new in 1.1.15)* offers **Not
  set**, **Server**, **Endpoint**, **Application**, **Network device**, **Cloud resource**, **Container**,
  **Repository** and **Other (custom)…**, which opens a text field for a type of your own. A common word such as
  `workstation` or `host` is stored as the standard type ([Endpoints](08-endpoints.md#asset-types)). For an
  **Application**, choose its server as the **Parent asset**.
* **Business context**: **Business criticality**, **User records**, **Annual revenue (USD)**, **Internet
  accessible**, **External audience** and **Regulations**, grouped by country *(new in 1.1.16)*. The prioritization
  engine weighs the asset's findings with them ([Business context](06-business-context.md)); the regulations are
  recorded only ([Regulations](06-business-context.md#regulations)).
* **Endpoint** *(new in 1.1.15)*, "The device and the person using it": **Assigned user**, **Department**, **Device
  model**, **Serial number** and **Last seen**. Shown when **Asset type** is **Endpoint**, or when one of these fields
  is filled in ([Endpoints](08-endpoints.md#endpoint-details)).
* **Classification**: **Platform**, **Lifecycle** and **Origin**, from lists that administrators keep under
  **Settings › Data Model › Asset Attributes**, and the **Operating system** with the **End of life (EOS/EOL)** state
  it gives *(new in 1.1.13)* ([Operating system and end of life](05-operating-system-and-end-of-life.md)).
* **People**: **Technical contact**, **Team manager** and **Asset manager**. These name contacts; they give no access
  ([Owners and members](04-owners-and-members.md#asset-manager-and-assignee)).
* **Owners** *(new in 1.1.24)*, "Who owns this asset's vulnerabilities, by category (Settings › Vulnerability
  routing)": the **Server owner** and the **Application owner**, each **Nobody**, **A team** or **A person**. Only a
  team or a person with access to the asset can hold a role, and changing them needs `member.manage`; without it the
  card shows the roles read-only ([Server owner and Application
  owner](04-owners-and-members.md#server-owner-and-application-owner-new-in-1124)).
* **Risk & SLA**: **SLA configuration** and **Prioritization engine** (empty means the default; choosing another
  needs `asset.configure`), and the switches **Allow simple risk acceptance**, **Allow full risk acceptance** and
  **Disable SLA breach notifications**.

## Edit or move an asset

Click **Edit** on the asset page, change the fields and click **Save changes**. Changing business context rescores the
asset's findings. If you hold only `asset.configure`, an amber note says so and only the SLA configuration and the
prioritization engine can be changed.

To move an asset to another organization, change its **Organization**. Its child assets move along, so you need
`asset.add` in the target organization and `asset.edit` on every child.

## Change many assets at once

1. On **Inventory › Assets › All**, tick the assets. Filter the list first if that helps.
2. Click **Bulk edit…**. The dialog is titled with the number of assets, for example **Bulk edit 5 assets**.
3. Set what should change. Fields left on **Unchanged** stay as they are:
   * **Asset type** (or **Clear (not set)**), for example to mark the selected assets as endpoints *(new in 1.1.15)*;
   * **Department**: **Set to…** a value, or **Clear** it *(new in 1.1.15)*;
   * **Business criticality** (or **Clear (not set)**), **Internet accessible**, **External audience**;
   * **Add tags**;
   * **Operating system**: **Set to…** a value, or **Clear** it *(new in 1.1.13)*;
   * *(new in 1.1.24)* **Server owner** and **Application owner**: **A team**, **A person** or **Nobody**. These two are
     shown when you may manage members ([Server owner and Application
     owner](04-owners-and-members.md#server-owner-and-application-owner-new-in-1124)).
4. Click **Apply**. A message says how many assets were updated.

![The Bulk edit 1 assets dialog: Server owner A team, Server team; Application owner Unchanged; the note that only a
team or a person with access to the asset can hold a role, and that nothing is changed if one of the selected assets is
refused; then Asset type, Department, Business criticality, Internet accessible, External audience, Add tags and
Operating system, all Unchanged](../images/assets-bulk-edit-owners.png)

At most 1,000 assets at once. Assets you may not edit are skipped, and a warning says how many. *(New in 1.1.24)* The
owner roles are all or nothing: if one of the selected assets is refused, nothing is changed, and the message names
the assets, for example "Nothing was changed: Database team has no access to srv02.example.com. Give them access first
with Assign owner…" or "Nothing was changed: you may not change the owner roles of srv02.example.com.". Changing only
the roles needs `member.manage` on the assets, not the right to edit them.

**Assign owner…** next to it gives a person or a group a role on the ticked assets
([Owners and members](04-owners-and-members.md)), and **Delete…** opens a change plan that lists what would be deleted
before anything is ([Hierarchy and change plans](02-hierarchy-and-change-plans.md#delete-assets)).

*(Changed in 1.1.21)* The list offers only the bulk actions your roles allow: **Bulk edit…** needs `asset.edit`, or
`member.manage` for the owner roles alone; **Assign owner…** needs `member.manage`; **Delete…** needs `asset.delete`.
Without any of them, the list has no tick boxes.

## Export assets

**CSV (page)** downloads the rows on the current page of the list, with the columns `id`, `name`, `organization`,
`parent`, `business_criticality`, `grade`, `open_findings`, `critical_findings`, `high_findings`, `last_scanned`,
`tags`, `operating_system`, `end_of_life` and `end_of_support_date`, then *(new in 1.1.15)* `asset_type`,
`assigned_user`, `department`, `device_model`, `serial_number` and `last_seen`, and *(new in 1.1.24)* `server_owner`
and `application_owner`. On **Inventory › Endpoints › All** the file is named `endpoints.csv`. To export every asset
you may export, use **Download current state** on **Inventory › Assets › Change Plans**
([Hierarchy and change plans](02-hierarchy-and-change-plans.md#change-plans)). Since 1.1.14 that file also holds each
asset's owners, inventory addresses and host names, and the identifiers of each application; since 1.1.15 also the
endpoint columns. *(new in 1.1.16)* **Download current endpoints** on **Inventory › Endpoints › Uploads** exports every
endpoint you may export in the columns of the endpoint upload
([Endpoint uploads](08-endpoints.md#inventory--endpoints--uploads)).

*(Changed in 1.1.21)* **CSV (page)** is shown only with `asset.export`. While Yaqiz is view only, for want of a valid
license, nobody can export or change assets, and the buttons for it are not shown
([View only](../administration/05-license.md#view-only)).

## Related

* [Hierarchy and change plans](02-hierarchy-and-change-plans.md)
* [Owners and members](04-owners-and-members.md)
* [Operating system and end of life](05-operating-system-and-end-of-life.md)
* [Business context](06-business-context.md)
* [Software inventory and CVE matching](07-software-inventory.md) and [Endpoints](08-endpoints.md)
* [One asset or many assets](../import/02-one-or-many-assets.md): how an import finds the asset of each server.
