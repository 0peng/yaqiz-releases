# Endpoints

[Documentation](../README.md) › [Model Your Assets](README.md)

*(new in 1.1.15)* Workstations, laptops and desktops are where people read mail, open attachments and run browsers, and
a vulnerability on them is followed differently from one on a server: who uses the device, which department, and
whether the device still reports at all. Since 1.1.15 every asset can have a standard **asset type**, and endpoints
have their own details, their own list, a **Statistics** view and a starter dashboard. *(new in 1.1.16)* **Endpoints**
is a group of its own in the menu, under **Scope** since 2.0.0, with three entries: **All** (the endpoint
list), **Vulnerabilities** (the vulnerabilities found on endpoints) and **Uploads** (your endpoints and the software on
them, from a spreadsheet). This page explains the asset types, the endpoint details and **Last seen**, the endpoints
list and page, the endpoint vulnerabilities, the endpoint uploads, how endpoints get into Yaqiz, and where endpoints can
be followed in Statistics, dashboards and the findings list.

![Scope › Endpoints: twelve endpoints with their assigned user, department, organization, grade, open, Critical
and High findings, last seen, end of life and operating system; Oct 12, Oct 19, Oct 25 and Oct 28, 2026 in amber (not
seen for more than 30 days), Never for laptop-071.example.com, and three Windows 10 machines marked End of life; buttons
Open findings, Vulnerabilities, Statistics, Dashboard, Uploads and New endpoint](../images/endpoints-list.png)

## Asset types

The **Asset type** of an asset says what it is. Seven types are standard:

| Type | Stored as | For |
|---|---|---|
| **Server** | `server` | A physical or virtual server |
| **Endpoint** | `endpoint` | A device people work on: a workstation, laptop or desktop |
| **Application** | `application` | An application on a server, with the server as its parent asset ([Applications on a server](02-hierarchy-and-change-plans.md#addresses-owners-and-applications)) |
| **Network device** | `network_device` | A router, switch, firewall, load balancer or access point |
| **Cloud resource** | `cloud_resource` | A resource of a cloud account |
| **Container** | `container` | A container or a container image |
| **Repository** | `repository` | A source code repository |

An asset can also keep a **custom type** of your own, such as `service` or `component`, or no type at all. Custom types
work as before: they are shown, filtered and exported as typed.

**Common words become the standard type.** When an asset type is saved, from the form, bulk edit, a bulk change, an
upload or the API, a common word for a standard type is stored as that type. Letter case, spaces, `-` and `_` do not
matter:

| Typed | Stored as |
|---|---|
| host, VM, virtual machine, virtual server, physical server, bare metal server (and plurals such as servers, hosts) | `server` |
| workstation, laptop, desktop, PC, notebook, end user device, thin client, mobile device | `endpoint` |
| router, switch, firewall, load balancer, access point, network appliance | `network_device` |
| cloud, cloud asset | `cloud_resource` |
| container image, docker image, docker container | `container` |
| repo, git repository, code repository | `repository` |
| Application, APPLICATION (any letter case) | `application` |

Words that can mean more than one thing stay as typed: service, app, web, mobile, network, image, instance, client,
cloud account. No word other than `application` itself becomes **Application**, so findings are routed to applications
on servers exactly as in 1.1.14.

Where the type is set:

* The asset form: **General › Asset type** offers **Not set**, the seven types and **Other (custom)…**, which opens a
  text field for your own type ("e.g. service, component").
* **Bulk edit…** on the asset list or the endpoints list: **Asset type** ("For example, mark the selected assets as
  endpoints"), or **Clear (not set)**.
* An asset upload (bulk change): the column `asset_type`
  ([Structure and bulk changes](02-hierarchy-and-change-plans.md#addresses-owners-and-applications)).
* An endpoint upload *(new in 1.1.16)*: an empty `asset_type` means endpoint
  ([below](#endpoints-and-other-asset-types)).
* **Upload scan › Many assets**: new assets for hosts that match no asset are created as **Servers** or **Endpoints**
  ([below](#how-endpoints-get-into-yaqiz)).
* Microsoft Defender for Endpoint and CrowdStrike Falcon Spotlight connectors: each device's type, when the asset has
  none ([below](#how-endpoints-get-into-yaqiz)).

On **Scope › Assets › All** the type is shown under the asset name, the filter **Asset type** (group **Ownership**)
keeps assets of one or more types, and **Columns** adds a **Type** column.

*(New in 1.1.28)* The asset type and the operating system decide the asset category, unless the category was set by
hand: an **Endpoint** or a **Server** with Windows 11 is **Windows OS**, one with Ubuntu or macOS is **Unix / Linux
OS**, a **Network device** is **Network / hardware**. A custom type that names a kind of asset decides on its own:
`Database server` is **Database**, `Printer` is **Network / hardware**
([The asset category](01-introduction.md#the-asset-category-new-in-1128)).

## Endpoint details

An endpoint carries what an endpoint inventory knows about the device:

| Field | What it holds | Upload column |
|---|---|---|
| **Assigned user** | The person using the device: a name or an e-mail address, not necessarily a Yaqiz user | `assigned_user` |
| **Department** | The department of that person, for example `Finance` | `department` |
| **Device model** | For example `Acme Book 14` | `device_model` |
| **Serial number** | For example `ACME-0042` | `serial_number` |
| **Last seen** | When a scan, an upload or a connector last reported the device ([below](#last-seen)) | `last_seen` |
| **MAC address** *(new in 1.1.23)* | The MAC addresses an asset inventory connector reports; shown in the **Endpoint** card of the asset page when known, and not editable | — |

The asset form shows these fields in its card **Endpoint** ("The device and the person using it") when **Asset type**
is **Endpoint**, or when one of them is filled in on an asset of another type. **Last seen** counts too, so the form of a
server that an upload has reported shows the card as well. The assigned user is only a name: it gives no access to the
endpoint or its findings, and does not make the person its owner. *(New in 1.1.28)* The person accountable for an
endpoint is its **Business owner**, set in the **Owners** card of the form, in an endpoint upload (`business_owner`)
or by ManageEngine Endpoint Central ([Owners and members](04-owners-and-members.md)).

## Last seen

**Last seen** tells you whether an endpoint still reports. Yaqiz sets it by itself:

* **Every upload** into the asset (**New scan**, **Update scan**, **Many assets**, a connector sync) sets it to the
  scan date of the report (midnight, in the server's time zone) when that date is before today, and otherwise to the
  time of the upload.
* **Microsoft Defender for Endpoint** and **CrowdStrike Falcon Spotlight** give the time the tool itself last saw the
  device, which is usually more precise. So do *(new in 1.1.23)* **ManageEngine ServiceDesk Plus** and **ManageEngine
  Endpoint Central**.
* It **only moves forward**: an older report, or a tool that saw the device before another one did, leaves the later
  time. A time in the future counts as now.

You can also set it by hand in the asset form or in an asset upload (a date such as `2026-11-30`, or a date and time
such as `2026-11-30T08:15:00Z`). A date more than a day in the future is refused ("Must not be in the future."). Every
asset has a **Last seen**, servers too; the endpoint views show it.

An endpoint not reported for **more than 30 days** is shown in amber, in the list and on its page, because its findings
may be out of date. **Never** means no scan, upload or connector has reported it yet.

<a name="inventory--endpoints--all"></a>

## Scope › Endpoints › All

**Scope › Endpoints › All** (`/assets/endpoints`) lists the assets of type **Endpoint** that you can see:
"Workstations, laptops and desktops: who uses them, when they were last seen, and their open findings." The same list,
scoped to endpoints, as **Scope › Assets › All**, with the endpoint columns and filters first. In 1.1.15 this list
was the menu entry **Inventory › Endpoints**; its address has not changed.

The buttons at the top:

* **Open findings**: the open findings on endpoints (`/findings?is_open=true&asset_type=endpoint`).
* **Vulnerabilities** *(new in 1.1.16)*: **Scope › Endpoints › Vulnerabilities**
  ([below](#scope--endpoints--vulnerabilities)).
* **Statistics**: **Leadership statistics** for endpoints only ([below](#endpoints-in-statistics-dashboards-and-findings)).
* **Dashboard**: the built-in dashboard **Endpoints**. *(Changed in 1.1.28)* The button opens it also after a
  superuser renamed it; its tooltip names it, for example "Open the dashboard “Endpoints”". While a superuser has
  deleted that dashboard, the button is not shown
  ([The Endpoints dashboard](../reports/03-dashboards.md#the-endpoints-dashboard)).
* **Uploads** *(new in 1.1.16)*: **Scope › Endpoints › Uploads** ([below](#scope--endpoints--uploads)).
* **New endpoint**: the asset form titled **New endpoint**, with **Asset type** set to **Endpoint** and the card
  **Endpoint** open.

*(Changed in 1.1.21)* **Uploads** is shown only to people who may create bulk changes, and **New endpoint** only to
those who may add assets (`asset.add`).

| Column | Shows |
|---|---|
| **Asset** | The endpoint's name, with the **internet** and **incomplete** marks |
| **Assigned user**, **Department** | Who uses the device |
| **Organization**, **Criticality**, **Grade** | As on the asset list |
| **Open**, **Critical**, **High** | Open findings; a number opens them |
| **Business owner** *(new in 1.1.28)* | The person accountable for the endpoint, with a warning icon when they cannot see it or are inactive |
| **Last seen** | The date; amber after 30 days, **Never** when not reported |
| **Tags**, **End of life** | As on the asset list |
| **Operating system** | The endpoint's operating system |

**Columns** adds **Category** *(new in 1.1.28)*, **Parent**, **Children**, **Footprint**, **Server owner**, **Database
owner** *(new in 1.1.28)*, **Application owner**, **Service manager**, **Last scanned**, **Type**, **Device model**,
**Serial number**, **Runs on**, **Stage**, **SLA** and **Created**, and can hide any column (the image above hides
**Criticality** and **Tags**). *(Changed in 1.1.28)* If you used the list before, your choice of columns stays, and
**Business owner** is added to it. Click a heading to sort; endpoints never seen sort last, in both orders. The search
box finds an endpoint by its name or description, its assigned user or its serial number ("Search endpoints, users or
serial numbers").

**Add filter** shows the **Endpoint** group first, then **Operating system**, then the others:

| Filter | Keeps |
|---|---|
| **Department contains** | Endpoints whose department contains the text |
| **Department (exactly)** | Endpoints of exactly that department (the department on an endpoint's page links here) |
| **Assigned user contains (name or e-mail)** | Endpoints whose assigned user contains the text |
| **Not seen in last N days (or never)** | Endpoints not reported for N days, and those never reported |
| **Seen in last N days** | Endpoints reported in the last N days |
| **Has open findings of severity** (group **Posture**) | Endpoints with at least one open finding of the chosen severities |
| **End of life (EOS/EOL)**, **Operating system** … | As on the asset list ([Operating system and end of life](05-operating-system-and-end-of-life.md)) |

The same filters work on **Scope › Assets › All**, and `/assets?asset_type=endpoint` shows the endpoint columns
too. **CSV (page)** downloads the rows of the page as `endpoints.csv`, with `asset_type`, `category` *(new in
1.1.28)*, `assigned_user`, `department`, `device_model`, `serial_number` and `last_seen` after the usual columns, then
the owners `server_owner`, `application_owner`, `database_owner` and `business_owner`
([Export assets](01-introduction.md#export-assets)). **Bulk edit…** sets the **Asset type** or the **Department** of
the ticked endpoints (**Set to…** or **Clear**), with the other bulk fields, among them *(new in 1.1.28)* the
**Business owner** and the **Category** ([Change many assets at once](01-introduction.md#change-many-assets-at-once)).

## The endpoint page

The page of an endpoint is the asset page ([Organizations and assets](01-introduction.md#the-asset-page)), with:

* a breadcrumb that starts with **Endpoints**, and in the header the type, the assigned user and the department. In
  the sidebar, the page of an endpoint and its form are under **Endpoints › All** *(new in 1.1.16)*;
* the card **Endpoint** on the **Overview**: **Assigned user**, **Department** (a click lists the endpoints of that
  department), **Device model**, **Serial number** and **Last seen** with how many days ago, then the open findings by
  severity, each opening those findings. **Edit** opens the form;
* a warning in the card when the endpoint is stale: "Not reported by a scan, upload or connector for over 30 days: its
  findings may be out of date.", or "No scan, upload or connector has reported this endpoint yet.";
* the tab **Software**: the software installed on it, with its CVEs
  ([Software inventory and CVE matching](07-software-inventory.md#the-software-tab-of-an-asset)).

![The card Endpoint of laptop-055.example.com: assigned user bob@example.com, department Retail Operations, device model
Latitude 5440, no serial number, last seen Oct 12, 2026, 10:20 AM (63 days ago) in amber, the warning Not reported by a
scan, upload or connector for over 30 days, and the open findings by severity, High 2](../images/asset-page-endpoint.png)

An asset of another type shows the card **Endpoint** too when its assigned user, department, device model or serial
number is filled in.

<a name="inventory--endpoints--vulnerabilities"></a>

## Scope › Endpoints › Vulnerabilities

*(new in 1.1.16)* **Scope › Endpoints › Vulnerabilities** (`/assets/endpoints/vulnerabilities`, page **Endpoint
vulnerabilities**) is the [Vulnerability explorer](../findings/07-vulnerability-explorer.md) locked to the findings on
endpoints: "The vulnerabilities found on your endpoints, grouped by CVE / advisory, with the endpoints affected."

![Scope › Endpoints › Vulnerabilities: eleven CVEs found on endpoints, sorted by Endpoints affected: CVE-2023-38831,
CVE-2023-4863 and CVE-2024-21412, High, on 3 endpoints; CVE-2024-0519 and CVE-2024-11477, High, and CVE-2024-38213 and
CVE-2024-38217, Medium, on 2; and four on 1, among them CVE-2024-38063 and CVE-2024-4671, Critical; the column Type is
hidden](../images/endpoints-vulnerabilities.png)

* **Endpoints affected** counts the endpoints with an open finding of the vulnerability. The rows are sorted by it,
  most first; click another heading to sort by it.
* The other columns are those of the Vulnerability explorer: **Vulnerability**, **Type**, **Max severity**, **EPSS**,
  **Exploitation** (**KEV**, **Ransomware**), **Open findings**, **All findings**, **First seen** and **Last seen**.
  **Columns** adds **EPSS percentile**, **Endpoints (all findings)** (the endpoints with any finding of it, closed ones
  too) and **Assessments**, and hides any column (the image above hides **Type**).
* **Every number opens the findings it counts**, on endpoints only: **Endpoints affected** and **Open findings** open
  the open findings of the vulnerability, **All findings** all of them. A click on the row opens all its findings.
* **Add filter** offers the filters of the Vulnerability explorer except **Asset type**: the page, its filters, its
  sorting and its links always keep to endpoints. When nothing matches, the page says "No vulnerability found on the
  endpoints you can see."

Use it to find the vulnerabilities spread across the most devices, for example the browser or office version to roll
out first. The same numbers for all assets are on **Respond › Vulnerability explorer**, where **Columns** offers
**Assets affected** *(new in 1.1.16)*.

<a name="inventory--endpoints--uploads"></a>

## Scope › Endpoints › Uploads

*(new in 1.1.16)* **Scope › Endpoints › Uploads** (page **Endpoint uploads**) adds and updates your endpoints, then
the software installed on them, from CSV or Excel: "Every change is reviewed before anything is written, and applied
uploads can be undone." The page has two steps, each with its recent uploads below it.

![Scope › Endpoints › Uploads: step 1 Endpoints with the buttons Download template, Download current endpoints and
Upload CSV / Excel, the columns, and the recent endpoint upload Department changes (draft, 4 fields changed, 1
warning); step 2 Software on your endpoints with the same buttons and the software upload Endpoint software, December
(to review, 1 host not matched)](../images/endpoints-uploads.png)

### Step 1: the endpoints

"Upload your endpoints first: one row per device, with the person using it, the department, the device and when it
was last seen." An endpoint upload is a bulk change made for endpoints.

1. Click **Download template** for the endpoint template, with three example devices (laptop-042.example.com,
   desktop-017.example.com and mac-007.example.com), or **Download current endpoints** for every endpoint you may export
   (needs `asset.export`), in the same format. Uploaded again unchanged, that file changes nothing.
2. Fill in the file, one row per endpoint. Keep only the rows you change.
3. Click **Upload CSV / Excel**. In **Upload endpoints from CSV or Excel**, choose the **File** (CSV or `.xlsx`, first
   sheet, up to 10 MB and 10,000 rows) and, optionally, a **Name** (the file name by default). **Create assets that
   don't exist yet** is on: rows with an `asset_name` that is not found and an `organization` become new endpoints.
   Switch on **Create organizations that don't exist yet** only if unknown organization names should become new
   organizations. Click **Review the upload**.
4. The review is a bulk change review, marked **Endpoint upload**: its tiles, every change, the warnings and the errors
   ([Import, review and run](02-hierarchy-and-change-plans.md#import-review-and-run)). Nothing is written yet. Click
   **Run bulk change** and confirm. **Undo** on an applied upload reverses it.

The columns, in the order of the template:

| Column | Takes |
|---|---|
| `asset_name` | The device, for example `laptop-042.example.com`: the endpoint is found by its name |
| `organization` | The organization of a new endpoint. A new endpoint without one is an error: "An organization is required." |
| `operating_system` | For example `Windows 11 Enterprise` |
| `assigned_user` | The person using the device: a name or an e-mail address |
| `department`, `device_model`, `serial_number` | For example `Finance`, `Acme Book 14`, `ACME-0042` |
| `last_seen` | A date (`2026-11-30`, read as midnight) or a date and time in ISO 8601 (`2026-11-30T08:15:00Z`) |
| `ip_addresses`, `hostnames` | Several values, separated by commas or semicolons. They are added to what the endpoint has, so scans find it |
| `owner`, `owner_group` | User names or e-mail addresses, and group names. *(Changed in 1.1.28)* They give access only: they get the **Owner** role on the endpoint, and do not own its vulnerabilities. Also accepted as `access` and `access_group` |
| `business_owner` *(new in 1.1.28)* | One person accountable for the endpoint, who can see it: a user name (an e-mail address only if you may manage users), set by hand; `null` clears it ([Owner columns](02-hierarchy-and-change-plans.md#owner-columns)) |
| `business_criticality` | very high (**Mission critical**), high, medium (**Moderate**), low, very low (**Minimal**) or none (**No business impact**) |
| `tags_add` | Tags to add, comma-separated |
| `asset_type` | `endpoint`, or empty ([below](#endpoints-and-other-asset-types)) |
| `delete` | `yes` deletes the endpoint, with its assessments, scans and findings |

An empty cell changes nothing; `null` clears a value. The other columns of an asset upload, such as `asset_id`, are read
as in a bulk change ([Structure and bulk changes](02-hierarchy-and-change-plans.md#prepare-the-file)).

### Endpoints and other asset types

An endpoint upload only makes endpoints, and never turns another asset into an endpoint without you seeing it:

* **An empty `asset_type` means endpoint**: a new asset becomes an endpoint, and so does an existing asset without a
  type.
* **An asset of another type keeps its type.** The other cells of its row still change it, and the review warns:
  "'srv-410.example.com' is not an endpoint (asset type Server): it keeps that type, and the row's other cells change
  it. Write endpoint in its asset_type cell to make it an endpoint, or remove the row."
* **`endpoint` in its `asset_type` cell makes it an endpoint.** The review lists the change and warns: "… changes its
  asset type from Server to Endpoint (its asset_type cell says endpoint). Remove the row if it is not an endpoint."
* **Another type in the `asset_type` cell is an error**: "'server' is not an endpoint: an endpoint upload takes
  endpoints only (asset_type endpoint, or empty). Add other assets in Scope › Assets › Bulk changes."
* **Deleting an asset that is not an endpoint is an error**: "… an endpoint upload deletes endpoints only. Delete it in
  Scope › Assets."

An upload with warnings can run; one with errors cannot. Fix the file and upload it again.

### Step 2: the software on your endpoints

"Then upload the software installed on them: one row per software and version, with `installed_on` naming the
endpoints (their names, IP addresses or host names)." This is the same upload as **Scope › Software › Uploads**,
with the same buttons (**Download template**, **Download current list**, **Upload CSV / Excel**) and the same review,
which lists every host it could not match to an endpoint. The CVEs of the software show in **Scope › Software ›
Vulnerabilities** and on the **Software** tab of each endpoint
([Upload a software list](07-software-inventory.md#upload-a-software-list)). Upload the endpoints first, so that
`installed_on` finds them.

### Recent uploads

Each step lists its recent uploads, newest first; click one to open its review.

* Endpoint uploads: **Upload**, **Status**, **Source** (**Spreadsheet**, **Undo** or **Re-run**), **Created**,
  **Endpoints added**, **Fields changed**, **Deleted**, **Warnings** and **Errors**.
* Software uploads: **Name**, **Status**, **Source**, **Created**, **Software added / changed / deleted**, **Hosts not
  matched** and **Errors**.

Endpoint uploads are bulk changes: **Scope › Assets › Bulk changes** lists them too, marked **Endpoint upload**, and
opens them on this page. That page also says "Adding endpoints? Use Scope › Endpoints › Uploads, with a template made
for endpoints." Creating an endpoint upload needs the same permissions as a bulk change; the software
upload needs `asset.edit`, as on **Software › Uploads**.

## How endpoints get into Yaqiz

* **By hand**: **Scope › Endpoints › All › New endpoint**, or any asset form with **Asset type** **Endpoint**.
* **From a spreadsheet** *(new in 1.1.16)*: **Scope › Endpoints › Uploads**, with a template made for endpoints
  ([above](#scope--endpoints--uploads)).
* **From an asset upload**: **Scope › Assets › Bulk changes** with `asset_type` `endpoint` and the columns
  `assigned_user`, `department`, `device_model`, `serial_number` and `last_seen`, together with other assets. The
  template has an endpoint row (laptop-042.example.com, alex.morgan@example.com, Finance)
  ([Structure and bulk changes](02-hierarchy-and-change-plans.md#bulk-changes)).
* **From one report of many hosts**: **Upload scan › Many assets** with **Create an asset for each one in organization …
  as Endpoints** creates the hosts that match no asset as endpoints; the preview marks them **New endpoint**
  ([One asset or many assets](../import/02-one-or-many-assets.md#unmatched-hosts-and-new-assets)).
* **From an endpoint security tool**: Microsoft Defender for Endpoint and CrowdStrike Falcon Spotlight create each
  device as an endpoint or a server and give its last seen time
  ([Scanner connectors](../connectors/02-scanner-connectors.md#what-a-sync-does)).
* **From your asset inventory** *(new in 1.1.23)*: **ManageEngine ServiceDesk Plus** brings in computers as endpoints
  and servers and virtual machines as servers, with the assigned user, department, model, serial number (or asset
  tag), IP and MAC addresses and last seen. **ManageEngine Endpoint Central** brings in the computers it manages, with
  their operating system, addresses, user, installed software and open vulnerabilities
  ([Asset inventory connectors](../connectors/02-scanner-connectors.md#asset-inventory-connectors-new-in-1123)).
  *(New in 1.1.28)* With **Owner from Endpoint Central** set to **Business owner**, the computer's owner in Endpoint
  Central becomes the endpoint's **Business owner**
  ([Owner from Endpoint Central](../connectors/02-scanner-connectors.md#owner-from-endpoint-central-new-in-1128)).

The two connectors decide the type from what the tool says about the device:

| The tool reports | Type |
|---|---|
| A device type or category Workstation, Desktop, Laptop, Mobile, Tablet, Smartphone or Phone | **Endpoint** |
| A device type containing Server, or Domain Controller | **Server** |
| Otherwise a platform: Windows 10 or 11 (also 7, 8, XP, Vista), macOS, iOS, iPadOS, Android, ChromeOS | **Endpoint** |
| Otherwise a platform containing Server (Windows Server 2019 …), or a Linux distribution | **Server** |
| Nothing of the above | Not set |

The type is filled in only when the asset has none: a type set by hand, or by anything else, is never changed. Devices
mapped before 1.1.15 get their type at their next sync.

*(new in 1.1.23)* A connector does not create a second asset for a device Yaqiz already has. Before it creates one, it
looks in the organization it creates assets in for the asset of that name in any letter case, then, for asset
inventory connectors, for the asset with that serial number, then for the asset with that short host name: `pc-01`
finds `PC-01.example.com`. When more than one asset fits, the record stays **New** for you to map. When your license
allows no more assets, the records left stay **New**, the connector shows **Warning**, and syncs of mapped records
carry on ([How existing assets are found](../connectors/02-scanner-connectors.md#how-existing-assets-are-found-new-in-1123),
[When the license's asset limit is reached](../connectors/02-scanner-connectors.md#when-the-licenses-asset-limit-is-reached-new-in-1123)).

To mark existing assets as endpoints, filter **Scope › Assets › All** (for example by **Operating system**
`Windows 11`), tick them and use **Bulk edit… › Asset type › Endpoint**.

<a name="endpoints-in-insights-dashboards-and-findings"></a>

## Endpoints in Statistics, dashboards and findings

* **Statistics**: the filter **Asset type** (**All asset types**, **Servers**, **Endpoints**, **Applications** …)
  scopes every number, chart, table and link of every Statistics page; the banner then says "Asset type:
  **Endpoints**". **Statistics › Endpoints** in the sidebar opens **Leadership statistics** for endpoints
  ([Statistics](../reports/02-insights.md)).
* **The built-in dashboard Endpoints**: endpoints, endpoints with open Critical/High findings, open findings on
  endpoints, endpoints not seen in 30 days, endpoints on an end-of-life operating system, open findings on endpoints by
  severity, the 10 most vulnerable endpoints, the most widespread vulnerabilities across endpoints, endpoints by
  operating system and by department, and the endpoints not seen for the longest. Every number opens what it counts
  ([The Endpoints dashboard](../reports/03-dashboards.md#the-endpoints-dashboard)). *(New in 1.1.28)* A superuser can
  rename it and delete it, and bring it back with **Restore built-in dashboards…**
  ([Choose a dashboard](../reports/03-dashboards.md#choose-a-dashboard)).
* **Findings**: the filter **Asset type (endpoint, server …)** in the group **Asset context**, on **Findings** and in
  the **Vulnerability explorer**, and the column **Asset type** (**Columns**)
  ([Filters and saved views](../findings/06-filters-and-views.md#the-filter-groups)).
* **Dashboard widgets and report blocks** filter by **Asset type**, group findings by asset type and assets by
  department, and count **Distinct assets** ([Dashboards](../reports/03-dashboards.md)).

## From a script

The asset API has the fields `asset_type`, `assigned_user`, `department`, `device_model`, `serial_number` and
`last_seen`, and the filters `asset_type`, `assigned_user`, `department`, `department_exact`, `last_seen_past_days`,
`not_seen_past_days` and `open_findings_severity`. The endpoints of Finance not seen in 30 days:

```bash
curl -s -H "Authorization: Token $TOKEN" "https://vm.example.com/api/v3/assets/?asset_type=endpoint&department_exact=Finance&not_seen_past_days=30"
```

`asset_type=workstation` finds the endpoints too: the filter reads the words as they are stored. More examples are in
the support guide ([Endpoints and asset types](../support/03-api-queries.md#endpoints-and-asset-types)).

*(new in 1.1.16)* The endpoint upload has its own calls:

* `GET /api/v3/hierarchy/endpoints.csv/` downloads your endpoints in the columns of the endpoint template
  (**Download current endpoints**); `?template=1` gives the template, and `?organization=` (organization ids) limits
  the export.
* An endpoint upload is a bulk change of `kind` `endpoints`: send the file to `POST /api/v3/change-plans/` with
  `kind=endpoints`, then apply it as any other. `GET /api/v3/change-plans/?kind=endpoints` lists the endpoint uploads.
  *(Changed in 2.0.0)* On the 1.x API for scripts the path is `/api/v2/hierarchy/plans/`.
* **Endpoints affected** is `assets_active` in
  `GET /api/v3/vulnerability-explorer/?asset_type=endpoint&o=-assets_active`.

```bash
curl -s -H "Authorization: Token $TOKEN" "https://vm.example.com/api/v3/change-plans/" -F "file=@laptops.csv" -F "kind=endpoints" -F "name=New laptops, December" -F "create_missing_assets=true"
```

See [Change plans](../support/03-api-queries.md#bulk-changes-change-plans) in the support guide.

## After upgrading to 1.1.16

* **Inventory › Endpoints** is now a menu group. The endpoint list is **Inventory › Endpoints › All**, at the same
  address (`/assets/endpoints`), so bookmarks keep working.
* The change plans made before the upgrade are asset uploads (`kind` `assets`); only uploads made on **Inventory ›
  Endpoints › Uploads** are endpoint uploads.

## After upgrading to 1.1.15

* **Asset types are normalized.** The upgrade stores the common words of the table [above](#asset-types) as the
  standard type: an asset typed `Workstation` reads `endpoint`, one typed `host` reads `server`. Unclear words and
  custom types stay as they are. The original spelling is not kept. A chart that groups assets by **Asset type**
  therefore shows `host` and `server` assets as one group.
* Assets typed with an endpoint word (workstation, laptop, desktop …) become endpoints; nothing else does. Mark other
  assets with **Bulk edit…** or an asset upload, or let the next Defender for Endpoint or CrowdStrike sync type their
  devices.
* **Last seen** is empty until the next upload or sync reports the asset: right after the upgrade, every endpoint shows
  **Never**.
* The starter dashboard **Endpoints** is added.

## Related

* [Organizations and assets](01-introduction.md)
* [Structure and bulk changes](02-hierarchy-and-change-plans.md): the review of an upload, and asset uploads
* [Software inventory and CVE matching](07-software-inventory.md)
* [Vulnerability explorer](../findings/07-vulnerability-explorer.md)
* [Operating system and end of life](05-operating-system-and-end-of-life.md)
* [Statistics](../reports/02-insights.md) and [Dashboards](../reports/03-dashboards.md)
* [Filter queries](../support/02-filter-queries.md#41-asset-keys): every asset filter key.
