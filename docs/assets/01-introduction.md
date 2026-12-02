# Organizations and assets

[Documentation](../README.md) › [Model Your Assets](README.md)

An asset is something you scan and fix: an application, a service, a server, a repository. Every asset belongs to one
organization, and every finding to one asset. This page explains that model, the organization and asset lists, the
asset page, the asset form with its five cards, and how to change or export many assets at once. Parents and children
are covered in [Hierarchy and change plans](02-hierarchy-and-change-plans.md), access in
[Owners and members](04-owners-and-members.md), and the fields that weigh findings in
[Business context](06-business-context.md).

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
assets, engagements, tests and findings.

## The asset list

**Inventory › Assets › All** lists the assets you can see. Click a row to open the asset, or a count to open those
findings. The buttons at the top open **Hierarchy**, **Needs attention** and **New asset**.

| Column | Shows |
|---|---|
| **Asset** | Name, asset type, an **internet** mark and an **incomplete** mark when business context is missing |
| **Organization**, **Parent**, **Children** | Where the asset sits in the hierarchy |
| **Criticality**, **Grade** | Business criticality, and the grade **A** to **F** (— when not graded) |
| **Open**, **Critical**, **High** | Open findings |
| **Locations**, **Asset manager**, **Last scanned**, **Tags** | As named; **Never** when not scanned |
| **End of life** | A red or amber badge for an end-of-life server *(new in 1.1.13)* |

**Columns** shows more: **Operating system** *(new in 1.1.13)*, **Platform**, **Lifecycle**, **SLA** and **Created**.
Your choice is kept in this browser. Click a heading to sort.

**Add filter** offers filters in four groups:

* **Ownership**: **Organization**, **Is a child asset**, **Tags (any)**.
* **Posture**: **Grade**, **Scanned in last N days**, **Not scanned in last N days**, **Has open findings**.
* **Business context**: **Business criticality**, **Internet accessible**, **External audience**, **Missing priority
  data**.
* **Operating system** *(new in 1.1.13)*: **End of life (EOS/EOL)**, **On an end-of-life server (the server or its
  applications)** *(new in 1.1.14)*, **Operating system**, **End of support within N days**, **Operating system
  (exactly)**, **End-of-support entry**
  ([Operating system and end of life](05-operating-system-and-end-of-life.md#find-end-of-life-servers)).

The same keys work in the page address and in dashboard filters; see
[Filter queries](../support/02-filter-queries.md#41-asset-keys).

## The asset page

![Asset page of Web shop on the Overview tab](../user-guide/images/02-asset-detail.png)

The header shows the grade, the business criticality, the asset type, the operating system and its end-of-life badge
*(new in 1.1.13)*, the exposure marks and the tags. The red **End of life** badge opens all the open findings of the
asset *(new in 1.1.14)*; an application whose server is end of life shows a **Server end of life** badge that opens the
server. **Import scan** imports a report straight into this asset, and
**Edit** opens the form. The **…** menu offers **New engagement**, **New risk acceptance**, **Add child asset**,
**Copy asset ID** and **Delete asset**.

The tabs are **Overview**, **Findings**, **Engagements**, **Tests**, **Locations**, **Components**, **Members** and
**Risk Acceptances**. The **Overview** holds:

* tiles **Open**, **Past SLA**, **Known exploited**, **Mitigated** (closed as fixed), **Engagements** and **Tests**,
  each opening what it counts;
* charts of the open findings by severity and by risk;
* **Posture**: the grade and its score out of 100, or **Not graded** until the asset has been scanned;
* **Priority drivers**: how each business field changes the priority of the asset's findings
  ([Business context](06-business-context.md#priority-drivers));
* **Addresses and host names** *(new in 1.1.14)*: the asset's IP addresses and host names, and the URLs the asset
  inventory declared. Those from a change plan, or from its description at the upgrade to 1.1.14, are marked
  **Inventory**; those from scans have no mark. **All locations** opens the **Locations** tab, which marks them the same
  way;
* **Applications on this server** *(new in 1.1.14)*: the server's applications with the port, host name or URL that
  tells each one apart, and their open findings (with how many are Critical or High);
* on an application, the card **Application** instead *(new in 1.1.14)*: **Runs on** the server, a red note when the
  server is end of life, and **Told apart on its server by** its port, host name or URL;
* **Child assets**, **Description** and **Details**, among them **Operating system** and **End of life (EOS/EOL)**.

![The cards Addresses and host names, with 10.10.5.20 and srv01.example.com marked Inventory, and Applications on this
server, with HR Portal (hr.example.com), Intranet (https://10.10.5.20/intranet) and Payroll API (port
8443)](../images/asset-page-addresses-applications.png)

How addresses and applications are set, and what they do for imports, is in
[Addresses, owners and applications](02-hierarchy-and-change-plans.md#addresses-owners-and-applications).

Deleting an asset deletes its engagements, tests and findings. Its child assets are kept and become top-level.

## Add an asset

You need `asset.add` in the organization, through a role on it or a global role.

1. Click **New asset**, or **Add asset** on an organization page.
2. Fill in the cards of the form, described below. Only **Name** and **Organization** are required.
3. Click **Create asset**. Yaqiz opens the new asset.

The form has five cards:

* **General**: **Name**, **Organization**, **Parent asset**, **Asset type**, **Tags** and **Description**. **Parent
  asset** offers the assets of the same organization that you may edit. **Asset type** is free text; the field
  suggests `application`, `service`, `host`, `database`, `container` and more.
* **Business context**: **Business criticality**, **User records**, **Annual revenue (USD)**, **Internet
  accessible**, **External audience** and **Regulations**. The prioritization engine weighs the asset's findings with
  them ([Business context](06-business-context.md)).
* **Classification**: **Platform**, **Lifecycle** and **Origin**, from lists that administrators keep under
  **Settings › Data Model › Asset Attributes**, and the **Operating system** with the **End of life (EOS/EOL)** state
  it gives *(new in 1.1.13)* ([Operating system and end of life](05-operating-system-and-end-of-life.md)).
* **People**: **Technical contact**, **Team manager** and **Asset manager**. These name contacts; they give no access
  ([Owners and members](04-owners-and-members.md#asset-manager-and-assignee)).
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
   * **Business criticality** (or **Clear (not set)**), **Internet accessible**, **External audience**;
   * **Add tags**;
   * **Operating system**: **Set to…** a value, or **Clear** it *(new in 1.1.13)*.
4. Click **Apply**. A message says how many assets were updated.

At most 1,000 assets at once. Assets you may not edit are skipped, and a warning says how many. **Assign owner…**
next to it gives a person or a group a role on the ticked assets ([Owners and members](04-owners-and-members.md)),
and **Delete…** opens a change plan that lists what would be deleted before anything is
([Hierarchy and change plans](02-hierarchy-and-change-plans.md#delete-assets)).

## Export assets

**CSV (page)** downloads the rows on the current page of the list, with the columns `id`, `name`, `organization`,
`parent`, `business_criticality`, `grade`, `open_findings`, `critical_findings`, `high_findings`, `last_scanned`,
`tags`, `operating_system`, `end_of_life` and `end_of_support_date`. To export every asset you may export, use
**Download current state** on **Inventory › Assets › Change Plans**
([Hierarchy and change plans](02-hierarchy-and-change-plans.md#change-plans)). Since 1.1.14 that file also holds each
asset's owners, inventory addresses and host names, and the identifiers of each application.

## Related

* [Hierarchy and change plans](02-hierarchy-and-change-plans.md)
* [Owners and members](04-owners-and-members.md)
* [Operating system and end of life](05-operating-system-and-end-of-life.md)
* [Business context](06-business-context.md)
* [One asset or many assets](../import/02-one-or-many-assets.md): how an import finds the asset of each server.
