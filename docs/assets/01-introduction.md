# Organizations and assets

[Documentation](../README.md) › [Model Your Assets](README.md)

An asset is something you scan and fix: an application, a service, a server, a laptop, a repository. Every asset
belongs to one organization, and every finding to one asset. This page explains that model, the organization and asset
lists, the asset page, the asset form with its cards, the asset category, and how to change or export many assets at
once. Parents and children are covered in [Structure and bulk changes](02-hierarchy-and-change-plans.md), the owners
and the members of an asset in [Owners and members](04-owners-and-members.md), the fields that weigh findings in
[Business context](06-business-context.md), asset types and endpoints in [Endpoints](08-endpoints.md), and missing
owners and possible duplicates in [Data quality](09-data-quality.md).

## The data model

Yaqiz stores your security data in five levels. Take the Retail business unit, whose online shop is tested by an
external pentest team every quarter:

```
Retail                        organization  a business unit, team, portfolio or compliance scope
└─ Web shop                   asset         something you scan and fix: application, service, host…
   └─ Q4 penetration test     assessment    a time-boxed activity: a pentest, a review, a CI/CD pipeline
      └─ ZAP                  scan          one uploaded report; Update scan with the next report updates it
         └─ 37 findings       findings      the individual issues the report contained
```

You do not need to build this tree before uploading: an upload can create a missing organization, asset and
assessment, and one report of many servers can create an asset per server
([One asset or many assets](../import/02-one-or-many-assets.md)).

## Organizations

**Scope › Organizations** lists the organizations you can see with their asset count and open, Critical and High
findings. Filter with **Type**, **Critical** and **Key**, or search by name.

To create an organization you need the global permission `organization.add` (global **Maintainer** or **Owner**):

1. Click **New organization** and enter a **Name**, for example `Retail`.
2. Choose a **Type**: **Team**, **Business application**, **Compliance scope**, **Portfolio** or **Custom**.
3. Optionally switch on **Business critical** or **Key organization**, and add a **Description** and **Tags**.
4. Click **Create organization**.

The organization page shows its details, finding tiles and the tabs **Assets**, **Findings** and **Members**. **Add
asset** creates an asset in it and **Edit** changes it. The trash icon deletes the organization with all of its
assets, assessments, scans and findings. *(Changed in 1.1.21)* These three are shown only to people whose roles allow
them.

The tiles count **Assets**, **Open findings** and the open **Critical** and **High** findings. *(New in 2.1.0)* **Total
findings** counts every finding, whatever its status, and **Remediated** the findings closed as fixed (not false
positives or out-of-scope findings), so you see how much of what was found has been fixed. Click a tile to open what it
counts.

*(Changed in 1.1.28)* The **Assets** tab shows the **Server owner**, **Application owner** and **Business
owner** of each asset; **Columns** adds the **Database owner** and the **Service manager**. The members of an
organization can see it and its assets; they are not their owners ([Owners and members](04-owners-and-members.md)).

## The asset list

**Scope › Assets › All** lists the assets you can see. Click a row to open the asset, or a count to open those
findings. The buttons at the top open **Structure** and **Missing context** *(renamed in 2.0.0)*, and **New asset**.
*(New in 1.1.28)* While there are ownership problems, an amber button such as **3 ownership problems** opens **Scope ›
Assets › Data quality**: owners missing or unable to see their assets, and vulnerabilities without an owner
([Data quality](09-data-quality.md)).

| Column | Shows |
|---|---|
| **Asset** | Name, asset type (**Server**, **Endpoint** … *(new in 1.1.15)*), an **internet** mark and an **incomplete** mark when business context is missing |
| **Organization**, **Parent**, **Children** | Where the asset sits in the structure |
| **Category** *(new in 1.1.28)* | The [asset category](#the-asset-category-new-in-1128), such as **Windows OS** or **Database**; the tooltip says whether it was set by hand or worked out |
| **Criticality**, **Grade** | Business criticality, and the grade **A** to **F**; point at it to see the score, such as "Grade B, score 84/100" (— when not graded) |
| **Open**, **Critical**, **High** | Open findings |
| **Footprint** | How many locations the asset has; the number opens its **Footprint** tab |
| **Server owner**, **Application owner** *(new in 1.1.24, shown by default since 1.1.28)*, **Business owner** *(new in 1.1.28)* | Who owns the asset, such as "Server team (team)", with "from srv01.example.com" when an application uses its server's owner. A warning icon marks an owner who cannot see the asset or its vulnerabilities, or is inactive |
| **Last scanned**, **Tags** | As named; **Never** when not scanned |
| **End of life** | A red or amber badge for an end-of-life server *(new in 1.1.13)* |

**Columns** shows more: **Operating system** *(new in 1.1.13)*, **Runs on**, **Stage**, **SLA** and **Created**,
*(new in 1.1.15)* **Type**, **Assigned user**, **Department**, **Last seen**, **Device model** and **Serial number**,
*(new in 1.1.28)* **Database owner**, and *(changed in 1.1.28)* **Service manager**, which is a contact and no longer
shown by default. Your choice is kept in this browser. *(Changed in 1.1.28)* If you used the list before, your choice
stays as it was, and the owner columns shown by default are added to it; add **Category** with **Columns**. Click a
heading to sort; rows without a value sort last in both orders.

The warning icon next to an owner reads, for example, "The Application owner cannot see this asset or its
vulnerabilities, or is inactive. Open the asset to see why." The **Owners** card of the asset says why
([Owners and members](04-owners-and-members.md)).

**Add filter** offers filters in six groups:

* **Ownership**: **Asset type** *(new in 1.1.15)*, **Asset type is not** *(new in 1.1.23)*, **Organization**, **Is a
  child asset**, **Tags (any)**. **Asset type** accepts the common words too: `workstation` finds the endpoints
  ([Endpoints](08-endpoints.md#asset-types)).
  *(New in 1.1.28)* **Category** and **Category set by hand** ([The asset category](#the-asset-category-new-in-1128)).
  *(New in 1.1.24)* **Has a server owner**, **Server owner (team)**, **Server owner (person)** (with **Me**), **Has an
  application owner**, **Application owner (team)** and **Application owner (person)**, and *(new in 1.1.28)* **Has a
  database owner**, **Database owner (team)**, **Database owner (person)**, **Has a business owner** and **Business
  owner** (with **Me**). The server, database and application owner filters also match the owner an application takes
  from its server. *(New in 1.1.28)* **Owned by person (owner role or open vulnerability)** and **Owned by team (owner
  role or open vulnerability)** find the assets on which the person or team holds a server, database or application
  owner role, or owns an open vulnerability; their choices **No person (an open vulnerability nobody owns)** and **No
  team (an open vulnerability no team owns)** find the assets with such a vulnerability
  ([Owners and members](04-owners-and-members.md)).
* **Data quality** *(new in 1.1.28)*: **Missing owner** and **Owner left empty on purpose** (each for one of the four
  owners), **An owner cannot see it**, **Possible duplicate** and **Missing information** (**Asset type**, or
  **Operating system (servers and endpoints)**).
  **Scope › Assets › Data quality** opens the list with them ([Data quality](09-data-quality.md)).
* **Posture**: **Grade** (**A**, **B**, **C**, **D** or **F**, see [Grades](06-business-context.md#grades)),
  **Scanned in last N days**, **Not scanned in last N days**, *(new in 1.1.23)* **Never scanned**, *(new in 1.1.28)*
  **Added on or after (date or time)**, *(new in 1.1.23)* **Last scanned on or after** and **Last scanned on or
  before** (a day), **Has open findings**, **Has open findings of severity** *(new in 1.1.15)*.
  **Added on or after (date or time)** takes a day such as `2026-12-01`, or a moment such as `2026-12-01T08:30:00Z`;
  the link of a notification such as "12 assets added to Retail" uses it.
* **Business context**: **Business criticality**, **Internet accessible**, **Used by customers**, **Missing priority
  data**.
* **Operating system** *(new in 1.1.13)*: **End of life (EOS/EOL)**, **On an end-of-life server (the server or its
  applications)** *(new in 1.1.14)*, **Operating system**, **End of support within N days**, **Operating system
  (exactly)**, **Operating system family** (**Windows**, **Unix/Linux**, **Other** or **Unknown**) *(new in 1.1.23)*,
  **End-of-support entry**
  ([Operating system and end of life](05-operating-system-and-end-of-life.md#find-end-of-life-servers)).
* **Endpoint** *(new in 1.1.15)*: **Department contains**, **Department (exactly)**, **Assigned user contains (name or
  e-mail)**, **Not seen in last N days (or never)**, **Seen in last N days**.

**Scope › Endpoints › All** *(new in 1.1.15; a menu group of its own since 1.1.16)* is the same list for the
assets of type **Endpoint**, with the endpoint columns and filters first
([Endpoints](08-endpoints.md#scope--endpoints--all)). The search box also finds an asset by its assigned user or
serial number.

The same keys work in the page address and in dashboard filters; see
[Filter queries](../support/02-filter-queries.md#41-asset-keys). *(Fixed in 1.1.19)* A value that a filter refuses is
reported with the filter's name as you see it, not its key, for example "Scanned in last N days: Enter a whole number."

## The asset page

![Asset page of Web Portal on the Overview tab](../user-guide/images/02-asset-detail.png)

The header shows the grade, the business criticality, the asset type, *(new in 1.1.28)* the asset category, the
operating system and its end-of-life badge *(new in 1.1.13)*, the assigned user and the department of an endpoint
*(new in 1.1.15)*, the exposure marks and the tags. The category opens the list of the assets of the same category.
The red **End of life** badge opens all the open findings of the asset *(new in 1.1.14)*; an application whose server
is end of life shows a **Server end of life** badge that opens the server. **Upload scan** uploads a report straight
into this asset, and **Edit** opens the form. The **…** menu offers **New assessment**, **Submit risk acceptance…**
*(changed in 2.0.0)*, **Add child asset**, **Copy asset ID** and **Delete asset**. *(Changed in 1.1.21)* Each of them
except **Copy asset ID** is shown only to people whose roles allow it. *(Changed in 1.1.28)* **Edit** is shown to
those who may edit the asset, change its SLA configuration and risk model, or choose its owners (`asset.edit`,
`asset.configure` or `member.manage` on the asset). **Delete asset** needs `asset.delete` on the asset.

*(New in 1.1.28)* When another asset of the same organization has the same name, host name, IP address, serial number
or MAC address, an amber note says "Possible duplicate of" that asset, with the reason, and **All possible
duplicates** opens the list of them ([Data quality](09-data-quality.md)).

The tabs are **Overview**, **Findings**, **Assessments**, **Scans**, **Footprint**, **Libraries**, **Software**
*(new in 1.1.15)*, **Members**, **Accepted risks** *(renamed in 2.0.0)* and **Controls** *(new in 2.2.2)*. **Submit risk
acceptance…**, on the tab and in the **…** menu, opens the form for findings of this asset; it goes to an approver
([Accepted risks](../findings/04-risk-acceptances.md)). **Controls** lists what protects this asset from attacks, such
as a web application firewall in front of it, with the switch **Switched on**, and below **What they act against**.
**Add control** adds one, and **Use against findings…** in its **⋯** menu asks for the approval that lowers the risk of
the findings it protects ([Controls](../findings/09-controls.md)). **Software** lists the software installed on the
asset with its CVEs ([Software inventory and CVE matching](07-software-inventory.md#the-software-tab-of-an-asset)).
**Members** lists who can see the asset; *(changed in 1.1.28)* members are not its owners. *(New in 2.2.0)* On the
**Findings** tab, **Views** keeps the filters, the sort order, the columns and the page size under a name
([Filters and saved views](../findings/06-filters-and-views.md)). The **Overview** holds:

* tiles **Open**, **Past SLA**, **Known exploited**, **Fixed** (closed as fixed), **Assessments** and **Scans**,
  each opening what it counts;
* charts of the open findings by severity and by risk;
* **Posture**: the grade and its score out of 100, such as **B** and **84 / 100**, or **Not graded** until the asset
  has been scanned ([Grades](06-business-context.md#grades));
* **Owners** *(new in 1.1.28)*: the **Server owner**, **Database owner**, **Application owner** and **Business
  owner**, each with where it came from (**Set by hand**, **Set by rule** and the rule's name, **From** and the
  connector's name, or **Not set**), and a warning for an owner who cannot see the asset or its vulnerabilities, or is
  inactive. "Vulnerabilities go to the
  server, database or application owner by category (Settings › Vulnerability routing), never to the business owner."
  **Edit** opens the form for those who may manage the asset's members
  ([Owners and members](04-owners-and-members.md));
* **Priority drivers**: how each business field changes the priority of the asset's findings
  ([Business context](06-business-context.md#priority-drivers));
* on an endpoint, the card **Endpoint** *(new in 1.1.15)*: the assigned user, department, device model, serial number
  and **Last seen**, a warning when no scan, upload or connector has reported it for over 30 days, and its open findings
  by severity ([Endpoints](08-endpoints.md#the-endpoint-page));
* **Addresses and host names** *(new in 1.1.14)*: the asset's IP addresses and host names, and the URLs the asset
  inventory declared. Those from a bulk change, or from its description at the upgrade to 1.1.14, are marked
  **Inventory**; those from scans have no mark. **Open footprint** opens the **Footprint** tab, which marks them the
  same way;
* **Applications on this server** *(new in 1.1.14)*: the server's applications with the port, host name or URL that
  tells each one apart, and their open findings (with how many are Critical or High);
* on an application, the card **Application** instead *(new in 1.1.14)*: **Runs on** the server, a red note when the
  server is end of life, and **Told apart on its server by** its port, host name or URL;
* **Child assets**, **Description** and **Details**, among them **Category** *(new in 1.1.28)*, with "Set by hand" or
  "Worked out from the asset type and operating system", **Operating system**, **End of life (EOS/EOL)** and the
  contacts **Technical contact**, **Team lead** and **Service manager**. *(Changed in 1.1.28)* The owners are on the
  **Owners** card, no longer under **Details**.

![The cards Addresses and host names, with 192.0.2.41 and fin-web-01.example.com marked Inventory, and Applications on
this server, with Finance Portal (https://192.0.2.41/portal), Payroll (port 8443) and Treasury Dashboard
(treasury.example.com)](../images/asset-page-addresses-applications.png)

How addresses and applications are set, and what they do for uploads, is in
[Addresses, owners and applications](02-hierarchy-and-change-plans.md#addresses-owners-and-applications).

The **Footprint** tab lists the host names, IP addresses, URLs and other locations that the asset's findings report,
those the asset inventory declared, and those added to the asset by hand through the API
([Add a location to an asset](../support/03-api-queries.md#add-a-location-to-an-asset-changes-data)). *(Changed in
1.1.30)* When findings are deleted, one, several selected, or with their scan or assessment, the asset keeps a location
only while another of its findings still reports it. Locations from the asset inventory (bulk changes) and locations
added by hand always stay. Merging findings is unchanged: the finding you keep takes over the locations of those merged
into it. Locations that deletes before 1.1.30 left on an asset stay until you list and remove them with the command
`prune_location_links` ([Server commands](../support/01-server-commands.md)).

Deleting an asset deletes its assessments, scans and findings. Its child assets are kept and become top-level.

## The asset category *(new in 1.1.28)*

Every asset has a category, with the same names as the categories of vulnerabilities: **Windows OS**, **Unix / Linux
OS**, **Application**, **Software**, **Web (servers, CMS, web apps)**, **Database**, **Network / hardware**, **TLS &
configuration** and **Other**. It lets you filter, group and report on assets the way you do on vulnerabilities.

Yaqiz works the category out from the asset type and the operating system:

| The asset | Category |
|---|---|
| Asset type **Application**, **Repository** or **Container** | **Application** |
| Asset type **Network device** | **Network / hardware** |
| A type of your own that names a database, such as `Database`, `SQL Server` or `PostgreSQL` | **Database** |
| A type of your own that names a web asset, such as `Website`, `Web server` or `WordPress` | **Web (servers, CMS, web apps)** |
| A type of your own that names hardware, such as `Printer`, `Storage`, `Appliance` or `Cisco ASA` | **Network / hardware** |
| A type of your own such as `Software`, `Package` or `Middleware` | **Software** |
| A type of your own such as `App`, `API`, `Service` or `SaaS` | **Application** |
| Any other asset (**Server**, **Endpoint**, **Cloud resource**, no type …) with a Windows operating system | **Windows OS** |
| … with a Unix, Linux, BSD or macOS operating system | **Unix / Linux OS** |
| … with a network operating system such as Cisco IOS, FortiOS, Junos or PAN-OS | **Network / hardware** |
| … with another operating system, or none | **Other** |

A type of your own is checked in the order of the table, so `Web application` is **Web** and `Database server` is
**Database**. **TLS & configuration** is never worked out: you choose it by hand.

The category is worked out again whenever the asset type or the operating system changes: in the asset form, with
**Bulk edit…**, in a bulk change, through the API, and when a scan, an upload or an inventory connector reports
another operating system
([Operating system and end of life](05-operating-system-and-end-of-life.md#where-the-operating-system-comes-from)).

To choose it yourself, pick a category under **Category** in the **General** card of the asset form, in **Bulk
edit…**, or in the `category` column of a bulk change
([Prepare the file](02-hierarchy-and-change-plans.md#prepare-the-file)). A chosen category is set by hand: it stays
when the type or the operating system changes. **Automatic (from the asset type and operating system)** in the form
and the bulk edit, or `auto` in a bulk change, works it out again and keeps doing so. Choosing the category the asset
already has changes nothing, so an automatic category stays automatic.

The category shows in the asset page's header and **Details**, in the **Category** column of the list, in the filters
**Category** and **Category set by hand**, and in the `category` column of **CSV (page)** and of **Download current
state**. On the findings list, the filter **Asset category (Windows OS, Database …)** finds the vulnerabilities of the
assets of a category.

The asset category never changes the category of a vulnerability. A vulnerability keeps the category of what it is
about, worked out from the vulnerability itself, and goes to its owner by that category
([Vulnerability routing](../administration/10-vulnerability-routing.md)). Default owner rules can choose an asset's
owners by the asset category ([Default owners](../administration/11-default-owners.md)).

## Add an asset

You need `asset.add` in the organization, through a role on it or a global role. *(Changed in 1.1.21)* Without it
anywhere, **New asset** is not shown, and the address of the form says "You need the `asset.add` permission to create
assets." instead of showing the form.

1. Click **New asset**, or **Add asset** on an organization page, or **New endpoint** on **Scope › Endpoints › All**
   *(new in 1.1.15)*.
2. Fill in the cards of the form, described below. Only **Name** and **Organization** are required.
3. Click **Create asset**. Yaqiz opens the new asset.

When your license limits the number of assets and the limit is reached, a new asset is refused, for example: "Your
license allows 500 assets and 500 are in use. Remove unused assets or ask your vendor for a larger license."
([Limits](../administration/05-license.md#limits)).

The form has six cards, and a seventh for endpoints:

* **General**: **Name**, **Organization**, **Parent asset**, **Asset type**, **Category** *(new in 1.1.28)*, **Tags**
  and **Description**. **Parent asset** offers the assets of the same organization that you may edit. **Asset type**
  *(new in 1.1.15)* offers **Not set**, **Server**, **Endpoint**, **Application**, **Network device**, **Cloud
  resource**, **Container**, **Repository** and **Other (custom)…**, which opens a text field for a type of your own.
  A common word such as `workstation` or `host` is stored as the standard type
  ([Endpoints](08-endpoints.md#asset-types)). For an **Application**, choose its server as the **Parent asset**.
  **Category** offers **Automatic**, with the category worked out today in brackets, and the nine categories
  ([The asset category](#the-asset-category-new-in-1128)).
* **Business context**: **Business criticality**, **Records held**, **Annual revenue (USD)**, **Internet
  accessible**, **Used by customers** and **Regulations**, grouped by country *(new in 1.1.16)*. The risk model
  weighs the asset's findings with them ([Business context](06-business-context.md)); the regulations are
  recorded only ([Regulations](06-business-context.md#regulations)).
* **Endpoint** *(new in 1.1.15)*, "The device and the person using it": **Assigned user**, **Department**, **Device
  model**, **Serial number** and **Last seen**. Shown when **Asset type** is **Endpoint**, or when one of these fields
  is filled in ([Endpoints](08-endpoints.md#endpoint-details)).
* **Classification**: **Runs on**, **Stage** and **Built by**, from lists that administrators keep under
  **Settings › Lists & fields › Asset attributes**, and the **Operating system** with the **End of life (EOS/EOL)**
  state it gives *(new in 1.1.13)* ([Operating system and end of life](05-operating-system-and-end-of-life.md)).
* **Contacts (information only)** *(renamed from **People** in 1.1.28)*, "Who to contact about this asset; they are
  not its owners": **Technical contact**, **Team lead** and **Service manager**. They give no access and own no
  vulnerabilities ([Owners and members](04-owners-and-members.md)).
* **Owners** *(new in 1.1.24, changed in 1.1.28)*, "Who owns this asset's vulnerabilities (by category: Settings ›
  Vulnerability routing) and who is accountable for its risk": the **Server owner**, **Database owner** and
  **Application owner**, each **Nobody**, **A team** or **A person**, and the **Business owner**, one person.
  Vulnerabilities are never routed to the business owner. Under each owner the form says where it came from, for
  example "Chosen by the default owner rules unless you choose one" on a new asset, or "Managed by" a connector. An
  owner you choose is set by hand: default owner rules no longer change it. **Use the default** gives an owner set by
  hand back to the default owner rules, and **Keep (set by hand)** keeps the owner a rule or a connector chose as if
  you had chosen it; **Undo** takes either back. Only a team or a person who can see the asset and its
  vulnerabilities can be an owner, and choosing owners needs `member.manage`; without it the card shows the owners
  read-only ([Owners and members](04-owners-and-members.md),
  [Default owners](../administration/11-default-owners.md)).
* **Risk & SLA**: **SLA configuration** and **Risk model** (empty means the default; choosing another needs
  `asset.configure`), and the switches **Allow risk acceptance** and **Mute SLA breach alerts**, which *(changed in
  2.2.0)* also silences the alerts that come before the due date ([SLA
  alerts](../administration/03-slas-and-prioritization.md#sla-alerts)). *(Changed in 2.0.0)*
  **Allow risk acceptance** was **Allow acceptance with approval**, and **Allow quick acceptance** is gone: every
  accepted risk goes to an approver ([Accepted risks](../findings/04-risk-acceptances.md)).

## Edit or move an asset

Click **Edit** on the asset page, change the fields and click **Save changes**. Changing business context rescores the
asset's findings. *(Changed in 1.1.28)* Without `asset.edit`, an amber note says what you may still change, for
example "You may change this asset's SLA configuration and risk model (asset.configure) and its owners
(member.manage). Its other details require asset.edit."

*(New in 1.1.28)* When you change the server, database or application owner, Yaqiz first checks what that does to
the asset's open vulnerabilities. When it touches any of them, the dialog **Save the owners** says, for example, "4
vulnerabilities move to a new owner, 1 loses its owner, 2 set by hand keep their owner." Click **Save changes** to
save, or **Cancel** to go back to the form.

To move an asset to another organization, change its **Organization**. Its child assets move along, so you need
`asset.add` in the target organization and `asset.edit` on every child. *(New in 1.1.28)* The form warns "Owners who
cannot see the new organization lose its vulnerabilities".

## Change many assets at once

1. On **Scope › Assets › All**, tick the assets. Filter the list first if that helps.
2. Click **Bulk edit…**. The dialog is titled with the number of assets, for example **Bulk edit 5 assets**.
3. Set what should change. Fields left on **Unchanged** stay as they are:
   * *(new in 1.1.24, changed in 1.1.28)* **Server owner**, **Database owner**, **Application owner** and **Business
     owner**: **A team** (not for the business owner), **A person**, **Nobody** or **Use the default**. **Nobody** is
     set by hand: default owner rules leave it empty, and an application on a server keeps using the server's owner.
     **Use the default** clears the owner and gives it back to the default owner rules. The owners are shown when you
     may manage members ([Owners and members](04-owners-and-members.md));
   * **Asset type** (or **Clear (not set)**), for example to mark the selected assets as endpoints *(new in 1.1.15)*;
   * **Department**: **Set to…** a value, or **Clear** it *(new in 1.1.15)*;
   * **Category** *(new in 1.1.28)*: one of the nine categories, set by hand, or **Automatic (from the asset type and
     operating system)** ([The asset category](#the-asset-category-new-in-1128));
   * **Business criticality** (or **Clear (not set)**), **Internet accessible**, **Used by customers**;
   * **Add tags**;
   * **Operating system**: **Set to…** a value, or **Clear** it *(new in 1.1.13)*.
4. Click **Apply**. *(New in 1.1.28)* When the owners you change touch open vulnerabilities, a second step says how
   many, for example "12 vulnerabilities move to a new owner, 0 lose their owner, 3 set by hand keep their owner.",
   and asks "Apply the changes to the 5 selected assets?". Click **Apply** again, or **Back**. A message says how many
   assets were updated.

![The Bulk edit 1 assets dialog: Server owner A team, Platform Engineering; Database owner, Application owner and
Business owner Unchanged; the note that only a team or a person who can see the asset can be an owner, and that nothing
is changed if one of the selected assets is refused; then Asset type, Department, Category, Business criticality,
Internet accessible, Used by customers, Add tags and Operating system, all Unchanged](../images/assets-bulk-edit-owners.png)

At most 1,000 assets at once. Assets you may not edit are skipped, and a warning says how many. *(New in 1.1.24)* The
owners are all or nothing: if one of the selected assets is refused, nothing is changed, and the message names the
assets, for example "Nothing was changed: Database team has no access to srv02.example.com. Give them access first
with Give access… on the asset list.", "Nothing was changed: you may not change the owners of srv02.example.com." or
"Nothing was changed: alice is inactive." *(changed in 1.1.28)*. Changing only the owners needs `member.manage` on
the assets, not the right to edit them.

*(Changed in 1.1.28)* **Give access…** next to it, formerly **Assign owner…**, gives one person or one group a role on
the ticked assets, or removes theirs. Members can see the assets; they do not own them or their vulnerabilities
([Owners and members](04-owners-and-members.md)). **Delete…** creates a bulk change that lists what would be deleted;
nothing is deleted until you review it and click **Run bulk change and delete**
([Structure and bulk changes](02-hierarchy-and-change-plans.md#delete-assets)).

*(Changed in 1.1.21)* The list offers only the bulk actions your roles allow: **Bulk edit…** needs `asset.edit`, or
`member.manage` for the owners alone; **Give access…** needs `member.manage`; **Delete…** needs `asset.delete`,
which among the built-in roles only **Owner** has (and superusers). Without any of them, the list has no tick boxes.

## Export assets

**CSV (page)** downloads the rows on the current page of the list, with the columns `id`, `name`, `organization`,
`parent`, `business_criticality`, `grade` (**A** to **F**; *(changed in 1.1.30)* 1.1.29 had a `health` column with
the score instead), `open_findings`, `critical_findings`, `high_findings`, `last_scanned`, `tags`, `operating_system`,
`end_of_life` and `end_of_support_date`, then *(new in 1.1.15)* `asset_type`, *(new in 1.1.28)* `category`, *(new in
1.1.15)* `assigned_user`, `department`, `device_model`, `serial_number` and `last_seen`, *(new in 1.1.24)*
`server_owner` and `application_owner`, and *(new in 1.1.28)* `database_owner` and `business_owner`.
On **Scope › Endpoints › All** the file is named `endpoints.csv`. To export every asset you may export, use
**Download current state** on **Scope › Assets › Bulk changes**
([Structure and bulk changes](02-hierarchy-and-change-plans.md#bulk-changes)). Since 1.1.14 that file also holds each
asset's members with the **Owner** role, inventory addresses and host names, and the identifiers of each application;
since 1.1.15 also the endpoint columns; since 1.1.24 the server owner and the application owner; since 1.1.28 also the
category, the database owner and the business owner. *(new in 1.1.16)*
**Download current endpoints** on **Scope › Endpoints › Uploads** exports every endpoint you may export in the
columns of the endpoint upload ([Endpoint uploads](08-endpoints.md#scope--endpoints--uploads)).

*(Changed in 1.1.21)* **CSV (page)** is shown only with `asset.export`. While Yaqiz is view only, for want of a valid
license, nobody can export or change assets, and the buttons for it are not shown
([View only](../administration/05-license.md#view-only)).

## Related

* [Structure and bulk changes](02-hierarchy-and-change-plans.md)
* [Owners and members](04-owners-and-members.md)
* [Operating system and end of life](05-operating-system-and-end-of-life.md)
* [Business context](06-business-context.md)
* [Controls](../findings/09-controls.md): what protects an asset, and the lower risk of its findings *(new in 2.2.2)*
* [Software inventory and CVE matching](07-software-inventory.md) and [Endpoints](08-endpoints.md)
* [Data quality](09-data-quality.md): missing owners, owners who cannot see their assets, possible duplicates.
* [Default owners](../administration/11-default-owners.md) and
  [Vulnerability routing](../administration/10-vulnerability-routing.md): who owns an asset and its vulnerabilities.
* [One asset or many assets](../import/02-one-or-many-assets.md): how an upload finds the asset of each server.
* [Upgrade notes](../upgrade-notes.md#upgrading-to-1128): what changes for your assets and owners at the upgrade to
  1.1.28, [which names change in 1.1.29](../upgrade-notes.md#upgrading-to-1129) and [in
  2.0.0](../upgrade-notes.md#upgrading-to-200).
