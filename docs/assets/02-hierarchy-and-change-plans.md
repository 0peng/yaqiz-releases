# Structure and bulk changes

[Documentation](../README.md) › [Model Your Assets](README.md)

Assets can have child assets: the servers of a platform, the services of an application. This page shows how to set a
parent, how to read the asset structure, and how bulk changes create, move, change and delete many assets at once from a
CSV or Excel file, with a review before anything is written. A bulk change also records the IP addresses, host names and
members of each server and the applications running on it *(new in 1.1.14)*, so that uploads find them, and the owners
and the category of each asset *(changed in 1.1.28)*. Endpoints have an upload of their own *(new in 1.1.16)*, described
in [Endpoints](08-endpoints.md#scope--endpoints--uploads). Single assets are added and edited as described in
[Organizations and assets](01-introduction.md).

## Parent and child assets

An asset can have a **parent asset** in the same organization, for example **Checkout API** under **Web shop**, or
the servers srv01.example.com and srv02.example.com under **HR System**.

* A parent and its child always belong to the same organization. Moving a parent to another organization moves its
  children along.
* Set the parent in the asset form (**Parent asset**, which needs `asset.edit` on the parent), with **Add child
  asset** in the **…** menu of the parent, or with a bulk change.
* A role on an asset does not reach its child assets; a role on the organization reaches all of them
  ([Owners and members](04-owners-and-members.md)). *(Changed in 1.1.28)* **Give access…** on the asset list, formerly
  **Assign owner…**, can include the child assets with **Also their child assets**.
* An application without an owner of its own uses its server's **Server owner**, **Database owner** or **Application
  owner** *(new in 1.1.24)*. The **Business owner** is not passed on *(new in 1.1.28)*.
* Deleting a parent keeps its children; they become top-level.

<a name="the-hierarchy-tree"></a>

## The asset structure

**Scope › Assets › Structure** *(was **Hierarchy** before 2.0.0)*, titled **Asset structure**, shows each organization,
its top-level assets and their child assets, with **Grade**, **Open** and **Critical** per row. An organization row adds
up all of its assets, and a parent row shows how many open findings its children have, for example **2 children · +32
open below**. Type in **Find an asset** to filter the tree, and use **Expand all** and **Collapse all**.

![Asset structure: Customer Apps with Web Portal and its child assets](../user-guide/images/02-asset-hierarchy.png)

<a name="change-plans"></a>

## Bulk changes

**Scope › Assets › Bulk changes** *(was **Change plans** before 2.0.0)* changes many assets from one spreadsheet.
Nothing is written when you upload: Yaqiz first shows every effect for review, and an applied bulk change can be
undone. You can create bulk changes if you may edit, configure or add assets somewhere, or create organizations; each
row is still checked against your permissions on its own asset. The list shows the bulk changes you created or applied
(superusers and global Owners see all). *(Changed in 1.1.21)* Without such a permission, **Import CSV / Excel** is not
shown and the page says "You need the `asset.edit`, `asset.configure` or `asset.add` permission to create bulk changes.
Bulk changes you created or ran are listed below."

*(new in 1.1.16)* **Adding endpoints?** Use **Scope › Endpoints › Uploads**, which has a template made for
endpoints ([Endpoint uploads](08-endpoints.md#scope--endpoints--uploads)); the page says so above its steps.
Endpoint uploads are bulk changes too: this list shows them with the badge **Endpoint upload** next to their source,
and opens them on **Scope › Endpoints › Uploads**. An asset upload can still create and change endpoints, with
`asset_type` `endpoint`, as below.

### Prepare the file

1. Click **Download current state** for one row per asset you may export (needs `asset.export`), or **Empty
   template** to start from scratch. The template has four example rows: a service, a server with its addresses, an
   application on that server *(new in 1.1.14)*, and an endpoint, laptop-042.example.com, with its user, department,
   device and last seen *(new in 1.1.15)*.
2. Edit the file in Excel and keep only the rows you change. Each row needs `asset_id` or `asset_name`; the other
   columns are optional.

The columns are `asset_id`, `asset_name`, `organization`, `parent_id`, `parent_name`, `asset_type`, `category`
*(new in 1.1.28)*, `business_criticality`, `user_records`, `revenue`, `external_audience`, `internet_accessible`,
`risk_model`, `sla_policy`, `lifecycle`, `operating_system` *(new in 1.1.13)*, `assigned_user`,
`department`, `device_model`, `serial_number`, `last_seen` *(new in 1.1.15)*, `technical_contact`, `team_manager`,
`asset_manager`, `owner`, `owner_group` *(new in 1.1.14, see [below](#addresses-owners-and-applications))*,
`server_owner`, `application_owner` *(new in 1.1.24)*, `database_owner`, `business_owner` *(new in 1.1.28, see
[below](#owner-columns))*, `ip_addresses`, `hostnames`, `ports`, `urls` *(new in 1.1.14)*, `tags_add`, `tags_remove`
and `delete`. The columns keep the names of the API: `user_records` is **Records held**, `external_audience` **Used
by customers**, `risk_model` the **Risk model**, `sla_policy` the **SLA configuration**, `lifecycle` the **Stage**,
`team_manager` the **Team lead** and `asset_manager` the **Service manager**. *(Changed in 2.0.0)* `risk_model` and
`sla_policy` were `prioritization_engine` and `sla_configuration`; a file with the old names is still read.

* An empty cell changes nothing; `null` clears a value. `null` in `parent_id` or `parent_name` makes the asset
  top-level.
* Contacts (`technical_contact`, `team_manager`, `asset_manager`) are usernames, risk models (`risk_model`) and SLA
  configurations (`sla_policy`) are names, tags are comma-separated, and yes/no columns take `true` or `false`. Contacts
  give no access and own no vulnerabilities.
* `business_criticality` takes `very high`, `high`, `medium`, `low`, `very low` or `none`, or the name on screen in any
  letter case: **Mission critical**, **High**, **Moderate**, **Low**, **Minimal** or **No business impact**.
* *(Changed in 1.1.28)* A column named `asset_owner` still sets the **Service manager** (`asset_manager`), and the
  review warns "asset_owner will mean business_owner in a later release; rename the column to asset_manager or
  business_owner." A column named `accountable_owner` sets the business owner ([Owner columns](#owner-columns)).
* Changing `organization` moves the asset and its children. A row without `asset_id` whose `asset_name` does not exist
  yet, with an `organization`, becomes a new asset.
* `operating_system` sets the operating system, so scans no longer change it; `null` clears it and lets scans fill it
  in again. *(Changed in 1.1.23)* The value is **From an upload**, no longer set by hand: an inventory connector may
  replace it ([Where the operating system comes
  from](05-operating-system-and-end-of-life.md#where-the-operating-system-comes-from)). The end-of-life state is worked
  out when the bulk change runs ([Operating system and end of life](05-operating-system-and-end-of-life.md)).
* `asset_type` *(new in 1.1.15)* takes `server`, `endpoint`, `application`, `network_device`, `cloud_resource`,
  `container`, `repository` or a custom type. Common words are stored as the standard type: `Workstation` becomes
  `endpoint`, `host` becomes `server` ([Endpoints](08-endpoints.md#asset-types)).
* `category` *(new in 1.1.28)* takes a category by its name or key, such as `Windows OS`, `windows_os`, `Database` or
  `TLS & configuration`, and sets it by hand: it stays when the type or the operating system changes. `auto` (or
  `null`) works it out again from the asset type and the operating system. A cell with the category the asset already
  has changes nothing. Any other value is an error that lists the categories
  ([The asset category](01-introduction.md#the-asset-category-new-in-1128)).
* The endpoint columns *(new in 1.1.15)*: `assigned_user` (a name or an e-mail address), `department`, `device_model`,
  `serial_number`, and `last_seen` as a date (`2026-11-30`) or a date and time (`2026-11-30T08:15:00Z`; without a time
  zone, the server's), not in the future. Scans, uploads and connectors move **Last seen** forward afterwards
  ([Endpoints](08-endpoints.md#last-seen)).
* `yes` in `delete` deletes the asset with its assessments, scans and findings; its other cells are ignored and its
  child assets become top-level. Deleting needs `asset.delete` on the asset; of the built-in roles, only **Owner** has
  it.

This file moves the existing asset 42 under **Web shop**, creates **Mobile app** in **Retail**, records the
operating system of a server, and creates in **Retail** an endpoint used in the Finance department *(new in
1.1.15)*:

```csv
asset_id,asset_name,organization,parent_name,asset_type,business_criticality,internet_accessible,operating_system,assigned_user,department,tags_add
42,,,Web shop,,,,,,,
,Mobile app,Retail,,,high,true,,,,"pci,tier1"
,srv02.example.com,,,,,,Windows Server 2012 R2 Standard,,,
,laptop-042.example.com,Retail,,endpoint,medium,,Windows 11 Enterprise,alex.morgan@example.com,Finance,
```

### Import, review and run

1. Click **Import CSV / Excel** and choose the **File**: CSV or `.xlsx` (first sheet), up to 10 MB and 10,000 rows.
   Optionally enter a **Bulk change name**.
2. Leave **Create assets that don't exist yet** on. Switch on **Create organizations that don't exist yet** only if
   unknown organization names should become new organizations. Click **Create bulk change for review**.
3. Review the bulk change. The tiles count **Operations**, **With changes**, **Assets created**, **Assets moved**,
   **Parents changed**, **Fields changed**, **Organizations created**, **Assets deleted** and **Errors**; the cards list
   each change. Watch **Parent links removed** (a parent and its child must stay in one organization) and
   **Recalculation** (findings that will be rescored). **Export as CSV** downloads the review.
4. If there are **Errors**, fix the file and import it again: a bulk change with errors cannot run.
5. Click **Run bulk change** and confirm (**Run bulk change and delete** when it deletes assets). The status changes
   to **Applying**, then **Applied**.

![Draft bulk change under review, with summary tiles and change cards](../user-guide/images/02-change-plan-review.png)

### Addresses, owners and applications

*(new in 1.1.14)* A CMDB or asset inventory knows where each server is and who works on it. Six columns bring that
into Yaqiz, so that the first scan finds each server by its IP address and the right people can see its findings. Who
owns the asset and its vulnerabilities is set with the [owner columns](#owner-columns) *(changed in 1.1.28)*:

| Column | Takes | On a server (or any other asset) | On an application |
|---|---|---|---|
| `ip_addresses` | IP addresses | Its IP addresses | An address of its own (not its server's) |
| `hostnames` | DNS, FQDN or NetBIOS names | Its host names | A virtual host, optionally with a port: `hr.example.com`, `hr.example.com:8443` |
| `ports` | Port numbers, 1 to 65535 | Refused: a port identifies an application | Its ports on the server: `8443` |
| `urls` | `http` or `https` URLs | Its URLs | A URL or the start of one: `https://192.0.2.20/intranet` |
| `owner` | User names or e-mail addresses of active users | Access with the **Owner** role on the asset | The same |
| `owner_group` | Group names | Access with the **Owner** role on the asset, for the group | The same |

* **Several values per cell**, separated by commas, semicolons or line breaks: `192.0.2.20; 198.51.100.20`. A cell holds
  at most 100 values, and at most 20 members. Host names are stored in lower case. A group name that contains a comma
  is read as one name when a group of that whole name exists.
* **Values are added, never replaced.** What the asset already has stays, whether a scan, a person or an earlier bulk
  change added it. An empty cell changes nothing. To remove a value, undo the bulk change that added it, or use the API
  (fields ending in `_remove`, see [API queries](../support/03-api-queries.md)).
* **Addresses are stored when the bulk change runs.** They become the asset's locations, marked **Inventory** on the
  asset page and its **Footprint** tab, and **Many assets** uploads and connector syncs match the server by them: "IP
  address (asset inventory)" ([How hosts are matched](../import/02-one-or-many-assets.md#how-hosts-are-matched)).
  *(New in 1.1.30)* Deleting findings, scans or assessments never removes them; it removes only the locations that the
  deleted findings alone reported ([The asset page](01-introduction.md#the-asset-page)).
* *(Changed in 1.1.28)* **`owner` and `owner_group` give access only.** The people and groups become members of the
  asset with the built-in **Owner** role, exactly as **Give access…** on the asset list gives it: they can see the
  asset and its findings, and manage it. They do not own the asset's vulnerabilities; the owner columns decide that
  ([Owners and members](04-owners-and-members.md)). Members the asset already has, with any role, stay. Giving the
  Owner role needs the permission to manage the asset's members and owners, otherwise the row is an error: "You may
  not give or take the role Owner on 'srv02.example.com': that needs the permission to manage its owners." An unknown
  user or group is an error that names the row: "User 'jdoe' was not found (give the user name or e-mail address of an
  active user)."
* Other names are accepted for the columns: `ip_address` and `ips` for `ip_addresses`; `hostname`, `host_names` and
  `dns_names` for `hostnames`; `port`, `url`, `owners` and `owner_groups`; *(new in 1.1.28)* `access` for `owner` and
  `access_group` for `owner_group`.

**Applications on a server.** A row whose `asset_type` is `application` and that has a parent (`parent_name` or
`parent_id`, or a parent the asset already has) is an application on that server. Its `ports`, `hostnames`,
`ip_addresses` and `urls` are not addresses of its own but the identifiers that tell it apart on the server:
**Many assets** uploads and connector syncs send each finding of the server to the application whose port, host name
or URL path it was found on, and keep the other findings on the server
([Applications on a server](../import/02-one-or-many-assets.md#applications-on-a-server)). The server's own addresses
go on the server's row. An application needs no address: it is found through its server.

This file records a server with its addresses and members, and three applications on it, each told apart
differently:

```csv
asset_name,organization,parent_name,asset_type,operating_system,owner,owner_group,ip_addresses,hostnames,ports,urls
srv01.example.com,Internal IT,,server,Windows Server 2012 R2 Standard,bob,Platform Engineering,192.0.2.20,"srv01.example.com; SRV01",,
Payroll API,Internal IT,srv01.example.com,application,,alice,,,,8443,
HR Portal,Internal IT,srv01.example.com,application,,,,,hr.example.com,,
Intranet,Internal IT,srv01.example.com,application,,,,,,,https://192.0.2.20/intranet
```

**The review** lists one change per asset and column, with what the asset has before and after the bulk change, so
values already there stay visible. Values that would keep findings from their asset are listed under **Warnings**. The
bulk change can still run; fix the file if you can:

| Warning | Means | Fix |
|---|---|---|
| "192.0.2.21 is also an IP address of srv02.example.com: scan uploads and connector syncs cannot tell which asset a finding of 192.0.2.21 belongs to and leave it out. Keep it on one asset only." | Two assets would have the same address or host name (as an address, a name, or the host name of an application) | Keep the address on one asset only |
| "Payroll API and Timesheets on 'srv01.example.com' are both identified by port 8443: findings there cannot be told apart and stay on the server. Give each application its own port, host name or URL path." | Two applications of one server have the same identifier | Give each its own port, host name or URL path |
| "… is an address or name of the server '…': the application is found through its server, so it is not kept for the application. Identify the application by ports, host names or URLs." | An application was given its server's own address or name | Use a port, a virtual host or a URL path instead |

Several applications on one IP address with their own ports, host names or paths are expected and get no warning. A
server host name with a port (`srv01.example.com:8443` on a server row), a port on a row that is not an application,
and a value that is not an address, name, port or URL are errors that point at the row.

![Warnings of a bulk change under review: 192.0.2.41 is also an IP address of fin-web-01.example.com, and Payroll and
Treasury Dashboard on fin-web-01.example.com are both identified by port 8443](../images/change-plan-warnings.png)

**Undo** removes exactly the addresses, identifiers and members the bulk change added, and nothing that was there
before. *(New in 1.1.28)* When the access a bulk change removes, such as the undo of one that gave it, leaves open
vulnerabilities with an owner who can no longer see them, the review says so before you run it: "The access this bulk
change removes leaves 3 open vulnerabilities with an owner who can no longer see them: they lose their owner and are
routed again. Undo gives the access back, not these owners."

**Download current state** writes each asset's members with the Owner role on the asset (`owner` and `owner_group`),
the addresses and host names from the asset inventory, and each application's identifiers, so the file can be uploaded
again unchanged: such an upload is an empty bulk change. Addresses that only scans reported are not in the file.

**After upgrading to 1.1.14.** Asset inventories imported earlier often kept a server's address in its
**Description** ("IP address: 192.0.2.20"). The upgrade made every IPv4 address in a description an address of that
asset, marked **Inventory**, so uploads match the server by it at once. Left as they were, and still matched through
the description: an address written in the descriptions of several assets, an address that is already an IP address
of another asset, and addresses that are no host's (loopback, multicast, reserved such as `255.255.255.0`).

<a name="server-owner-and-application-owner-columns-new-in-1124"></a>

### Owner columns

*(New in 1.1.24, changed in 1.1.28)* Four columns set the owners of the asset
([Owners and members](04-owners-and-members.md)):

| Column | Sets | Takes |
|---|---|---|
| `server_owner` *(new in 1.1.24)* | The **Server owner** | One team or one person |
| `database_owner` *(new in 1.1.28)* | The **Database owner** | One team or one person |
| `application_owner` *(new in 1.1.24)* | The **Application owner** | One team or one person |
| `business_owner` *(new in 1.1.28)* | The **Business owner**, accountable for the asset's risk | One person |

The server, database and application owner get the asset's vulnerabilities by category
([Vulnerability routing](../administration/10-vulnerability-routing.md)); the business owner never gets
vulnerabilities.

* `server_owner`, `database_owner` and `application_owner` take one group name or one user name. A name is looked up
  as a group and as a user, in any letter case. When a name is both, write `group:` or `user:` in front: `group:Database
  team`, `user:alex.morgan`. Otherwise the row is an error: "'dba' is both a group name and a user name: write group:dba
  or user:dba."
* `business_owner` takes one user name; `user:` in front is accepted too. A group is an error: "Give a user name, or
  null to clear."
* *(Changed in 1.1.28)* An e-mail address finds the person only if you may manage users; for anyone else it is
  treated as an unknown name.
* *(New in 1.1.28)* **An owner a bulk change writes is set by hand**: default owner rules no longer change it
  ([Default owners](../administration/11-default-owners.md)). A cell with the owner the asset already has, as **Download
  current state** writes it, changes nothing, so the owner keeps where it came from.
* `null` clears the owner on purpose *(changed in 1.1.28)*: it stays empty, set by hand, and default owner rules leave
  it so. On an owner that is already empty, the review shows the change as "Nobody (set by hand)". An application
  with no server, database or application owner of its own still uses its server's.
* The team or the person must be able to see the asset and its vulnerabilities. *(Changed in 1.1.28)* Otherwise the
  row is an error: "Database team has no access to srv02.example.com. Give them access first with Give access… on the
  asset list." The `owner` and `owner_group` columns of the same row can give that access in the same bulk change.
* Changing an owner needs the permission to manage the asset's members: "You may not change the server owner of
  'srv02.example.com': that needs the permission to manage its members."
* An unknown name is an error: "No group or active user named 'nobody' was found." In `business_owner`: "No active
  user named 'nobody' was found."

The review shows each change as, for example, "Database team (team)" or "alex.morgan (person)". When the bulk change
runs, the open vulnerabilities of the changed assets are routed again ([Vulnerability
routing](../administration/10-vulnerability-routing.md#when-routing-runs)). *(New in 1.1.28)* When a bulk change changes
the organization, asset type, operating system, category, tags or parent of an asset, or creates it, the default owner
rules choose its owners first, for the owners not set by hand. **Download current state** writes the owners set on each
asset itself, not those an application takes from its server, and the business owner as a user name, so the file
uploaded again unchanged is an empty bulk change. **Undo** puts the earlier owners back, each with where it came from:
an owner a default owner rule or a connector had set is theirs again, not set by hand *(changed in 1.1.28)*.

This file makes the team Server team the server owner of srv01, the Database team its database owner and alex.morgan
its business owner, and the person alex.morgan the application owner of Payroll API, after giving the teams and
alex.morgan access with the Owner role:

```csv
asset_name,owner,owner_group,server_owner,database_owner,application_owner,business_owner
srv01.example.com,alex.morgan,Server team; Database team,Server team,Database team,,alex.morgan
Payroll API,alex.morgan,,,,alex.morgan,
```

<a name="undo-stale-and-failed-plans"></a>

### Undo, stale and failed bulk changes

* **Undo** on an applied bulk change creates a draft that reverses every change and deletes the assets it created, with
  everything recorded under them since. Addresses, identifiers and members that the bulk change added are removed *(new
  in 1.1.14)*, and the owners it changed are put back *(new in 1.1.24)*, *(changed in 1.1.28)* each with where it came
  from: set by hand, by a default owner rule or by a connector. Removing members the bulk change gave the Owner role can
  leave open vulnerabilities with an owner who can no longer see them; the review of the undo says how many. Review it
  and run it. Organizations the bulk change created are kept, and assets deleted in the meantime are left out. Deleted
  assets cannot be restored, not even by Undo.
* **Stale** means the asset structure changed after your review, for example findings were uploaded into an asset the
  bulk change deletes, so it did not run. Click **Re-run dry run** to review the current state in a new bulk change.
* **Discard** abandons a draft; **Review again** rebuilds a **Failed** bulk change.

## Delete assets

* One asset: on the asset page, **…** › **Delete asset**, and confirm.
* Several assets: tick them on **Scope › Assets › All** and click **Delete…** (needs `asset.delete`: of the built-in
  roles only **Owner**, and superusers). It creates a bulk change and opens it: "Review what would be deleted, then run
  the bulk change." It shows, for each asset, how many assessments, scans and findings go with it and which child
  assets become top-level. Nothing is deleted until you click **Run bulk change and delete**.

## Related

* [Organizations and assets](01-introduction.md)
* [Owners and members](04-owners-and-members.md): give a team a role on a platform and its servers.
* [Operating system and end of life](05-operating-system-and-end-of-life.md)
* [Filter queries](../support/02-filter-queries.md): the asset keys, also `has_parent` and `parent`.
