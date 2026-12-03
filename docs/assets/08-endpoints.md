# Endpoints

[Documentation](../README.md) › [Model Your Assets](README.md)

*(new in 1.1.15)* Workstations, laptops and desktops are where people read mail, open attachments and run browsers, and
a vulnerability on them is followed differently from one on a server: who uses the device, which department, and
whether the device still reports at all. Since 1.1.15 every asset can have a standard **asset type**, and endpoints
have their own details, their own list (**Inventory › Endpoints**), an **Insights** view and a starter dashboard. This
page explains the asset types, the endpoint details and **Last seen**, the endpoints list and page, how endpoints get
into Yaqiz, and where endpoints can be followed in Insights, dashboards and the findings list.

![Inventory › Endpoints: seven endpoints with their assigned user, department, organization, grade, open, Critical and
High findings, last seen, end of life and operating system; Oct 25 and Oct 12, 2026 in amber (not seen for more than 30
days), Never for laptop-071.example.com, and two Windows 10 desktops marked End of life; buttons Open findings,
Insights, Dashboard and New endpoint](../images/endpoints-list.png)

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

**Common words become the standard type.** When an asset type is saved, from the form, bulk edit, a change plan, an
import or the API, a common word for a standard type is stored as that type. Letter case, spaces, `-` and `_` do not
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
* An asset upload (change plan): the column `asset_type`
  ([Hierarchy and change plans](02-hierarchy-and-change-plans.md#addresses-owners-and-applications)).
* **Import › Many assets**: new assets for hosts that match no asset are created as **Servers** or **Endpoints**
  ([below](#how-endpoints-get-into-yaqiz)).
* Microsoft Defender for Endpoint and CrowdStrike Falcon Spotlight connectors: each device's type, when the asset has
  none ([below](#how-endpoints-get-into-yaqiz)).

On **Inventory › Assets › All** the type is shown under the asset name, the filter **Asset type** (group **Ownership**)
keeps assets of one or more types, and **Columns** adds a **Type** column.

## Endpoint details

An endpoint carries what an endpoint inventory knows about the device:

| Field | What it holds | Upload column |
|---|---|---|
| **Assigned user** | The person using the device: a name or an e-mail address, not necessarily a Yaqiz user | `assigned_user` |
| **Department** | The department of that person, for example `Finance` | `department` |
| **Device model** | For example `Acme Book 14` | `device_model` |
| **Serial number** | For example `ACME-0042` | `serial_number` |
| **Last seen** | When a scan, an import or a connector last reported the device ([below](#last-seen)) | `last_seen` |

The asset form shows these fields in its card **Endpoint** ("The device and the person using it") when **Asset type**
is **Endpoint**, or when one of them is filled in on an asset of another type. **Last seen** counts too, so the form of a
server that an import has reported shows the card as well. The assigned user is only a name: it gives no access to the
endpoint or its findings ([Owners and members](04-owners-and-members.md)).

## Last seen

**Last seen** tells you whether an endpoint still reports. Yaqiz sets it by itself:

* **Every import** into the asset (**Import**, **Reimport**, **Many assets**, a connector sync) sets it to the scan
  date of the report (midnight, in the server's time zone) when that date is before today, and otherwise to the time
  of the import.
* **Microsoft Defender for Endpoint** and **CrowdStrike Falcon Spotlight** give the time the tool itself last saw the
  device, which is usually more precise.
* It **only moves forward**: an older report, or a tool that saw the device before another one did, leaves the later
  time. A time in the future counts as now.

You can also set it by hand in the asset form or in an asset upload (a date such as `2026-11-30`, or a date and time
such as `2026-11-30T08:15:00Z`). A date more than a day in the future is refused ("Must not be in the future."). Every
asset has a **Last seen**, servers too; the endpoint views show it.

An endpoint not reported for **more than 30 days** is shown in amber, in the list and on its page, because its findings
may be out of date. **Never** means no scan, import or connector has reported it yet.

## Inventory › Endpoints

**Inventory › Endpoints** (`/assets/endpoints`) lists the assets of type **Endpoint** that you can see: "Workstations,
laptops and desktops: who uses them, when they were last seen, and their open findings." The same list, scoped to
endpoints, as **Inventory › Assets › All**, with the endpoint columns and filters first.

The buttons at the top:

* **Open findings**: the open findings on endpoints (`/findings?is_open=true&asset_type=endpoint`).
* **Insights**: **Executive Insights** for endpoints only ([below](#endpoints-in-insights-dashboards-and-findings)).
* **Dashboard**: the starter dashboard **Endpoints**.
* **New endpoint**: the asset form titled **New endpoint**, with **Asset type** set to **Endpoint** and the card
  **Endpoint** open.

| Column | Shows |
|---|---|
| **Asset** | The endpoint's name, with the **internet** and **incomplete** marks |
| **Assigned user**, **Department** | Who uses the device |
| **Organization**, **Criticality**, **Grade** | As on the asset list |
| **Open**, **Critical**, **High** | Open findings; a number opens them |
| **Last seen** | The date; amber after 30 days, **Never** when not reported |
| **Tags**, **End of life** | As on the asset list |
| **Operating system** | The endpoint's operating system |

**Columns** adds **Type**, **Device model**, **Serial number**, **Platform**, **Lifecycle**, **SLA** and **Created**,
and can hide any column (the image above hides **Criticality** and **Tags**). Click a heading to sort; endpoints never
seen sort last, in both orders. The search box finds an endpoint by its name or description, its assigned user or its
serial number ("Search endpoints, users or serial numbers").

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

The same filters work on **Inventory › Assets › All**, and `/assets?asset_type=endpoint` shows the endpoint columns
too. **CSV (page)** downloads the rows of the page as `endpoints.csv`, with `asset_type`, `assigned_user`,
`department`, `device_model`, `serial_number` and `last_seen` after the usual columns. **Bulk edit…** sets the
**Asset type** or the **Department** of the ticked endpoints (**Set to…** or **Clear**), with the other bulk fields
([Change many assets at once](01-introduction.md#change-many-assets-at-once)).

## The endpoint page

The page of an endpoint is the asset page ([Organizations and assets](01-introduction.md#the-asset-page)), with:

* a breadcrumb that starts with **Endpoints**, and in the header the type, the assigned user and the department;
* the card **Endpoint** on the **Overview**: **Assigned user**, **Department** (a click lists the endpoints of that
  department), **Device model**, **Serial number** and **Last seen** with how many days ago, then the open findings by
  severity, each opening those findings. **Edit** opens the form;
* a warning in the card when the endpoint is stale: "Not reported by a scan, import or connector for over 30 days: its
  findings may be out of date.", or "No scan, import or connector has reported this endpoint yet.";
* the tab **Software**: the software installed on it, with its CVEs
  ([Software inventory and CVE matching](07-software-inventory.md#the-software-tab-of-an-asset)).

![The card Endpoint of laptop-055.example.com: assigned user jordan.diaz@example.com, department Finance, device model
Acme Book 13, serial number ACME-0055, last seen Oct 12, 2026, 09:30 AM (51 days ago) in amber, the warning Not
reported by a scan, import or connector for over 30 days, and the open findings by severity, High 2](../images/asset-page-endpoint.png)

An asset of another type shows the card **Endpoint** too when its assigned user, department, device model or serial
number is filled in.

## How endpoints get into Yaqiz

* **By hand**: **Inventory › Endpoints › New endpoint**, or any asset form with **Asset type** **Endpoint**.
* **From a spreadsheet**: an asset upload (**Inventory › Assets › Change Plans**) with `asset_type` `endpoint` and the
  columns `assigned_user`, `department`, `device_model`, `serial_number` and `last_seen`. The template has an
  endpoint row (laptop-042.example.com, alex.morgan@example.com, Finance)
  ([Hierarchy and change plans](02-hierarchy-and-change-plans.md#change-plans)).
* **From one report of many hosts**: **Import › Many assets** with **Create an asset for each one in organization …
  as Endpoints** creates the hosts that match no asset as endpoints; the preview marks them **New endpoint**
  ([One asset or many assets](../import/02-one-or-many-assets.md#unmatched-hosts-and-new-assets)).
* **From an endpoint security tool**: Microsoft Defender for Endpoint and CrowdStrike Falcon Spotlight create each
  device as an endpoint or a server and give its last seen time
  ([Scanner connectors](../connectors/02-scanner-connectors.md#what-a-sync-does)).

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

To mark existing assets as endpoints, filter **Inventory › Assets › All** (for example by **Operating system**
`Windows 11`), tick them and use **Bulk edit… › Asset type › Endpoint**.

## Endpoints in Insights, dashboards and findings

* **Insights**: the filter **Asset type** (**All asset types**, **Servers**, **Endpoints**, **Applications** …) scopes
  every number, chart, table and link of every Insights page; the banner then says "Asset type: **Endpoints**".
  **Insights › Endpoints** in the sidebar opens **Executive Insights** for endpoints
  ([Insights](../reports/02-insights.md)).
* **The starter dashboard Endpoints**: endpoints, endpoints with open Critical/High findings, open findings on
  endpoints, endpoints not seen in 30 days, endpoints on an end-of-life operating system, open findings on endpoints by
  severity, the 10 most vulnerable endpoints, the most widespread vulnerabilities across endpoints, endpoints by
  operating system and by department, and the endpoints not seen for the longest. Every number opens what it counts
  ([Dashboards](../reports/03-dashboards.md#choose-a-dashboard)).
* **Findings**: the filter **Asset type (endpoint, server …)** in the group **Asset context**, on **Findings** and in
  the **Vulnerability Explorer**, and the column **Asset type** (**Columns**)
  ([Filters and saved views](../findings/06-filters-and-views.md#the-filter-groups)).
* **Dashboard widgets and report blocks** filter by **Asset type**, group findings by asset type and assets by
  department, and count **Distinct assets** ([Dashboards](../reports/03-dashboards.md)).

## From a script

The asset API has the fields `asset_type`, `assigned_user`, `department`, `device_model`, `serial_number` and
`last_seen`, and the filters `asset_type`, `assigned_user`, `department`, `department_exact`, `last_seen_past_days`,
`not_seen_past_days` and `open_findings_severity`. The endpoints of Finance not seen in 30 days:

```bash
curl -s -H "Authorization: Token $TOKEN" "https://vm.example.com/api/v2/assets/?asset_type=endpoint&department_exact=Finance&not_seen_past_days=30"
```

`asset_type=workstation` finds the endpoints too: the filter reads the words as they are stored. More examples are in
the support guide ([Endpoints and asset types](../support/03-api-queries.md#endpoints-and-asset-types)).

## After upgrading to 1.1.15

* **Asset types are normalized.** The upgrade stores the common words of the table [above](#asset-types) as the
  standard type: an asset typed `Workstation` reads `endpoint`, one typed `host` reads `server`. Unclear words and
  custom types stay as they are. The original spelling is not kept. A chart that groups assets by **Asset type**
  therefore shows `host` and `server` assets as one group.
* Assets typed with an endpoint word (workstation, laptop, desktop …) become endpoints; nothing else does. Mark other
  assets with **Bulk edit…** or an asset upload, or let the next Defender for Endpoint or CrowdStrike sync type their
  devices.
* **Last seen** is empty until the next import or sync reports the asset: right after the upgrade, every endpoint shows
  **Never**.
* The starter dashboard **Endpoints** is added.

## Related

* [Organizations and assets](01-introduction.md)
* [Software inventory and CVE matching](07-software-inventory.md)
* [Operating system and end of life](05-operating-system-and-end-of-life.md)
* [Insights](../reports/02-insights.md) and [Dashboards](../reports/03-dashboards.md)
* [Filter queries](../support/02-filter-queries.md#41-asset-keys): every asset filter key.
