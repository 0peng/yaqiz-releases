# 2. Inventory

Every finding in Yaqiz belongs to an asset, and every asset to an organization. This chapter explains that model with
a running example, then shows how to create and maintain organizations and assets, reorganize them in bulk with
bulk changes, how memberships and roles decide who sees which part of the inventory, how to give a team a role on
many assets at once, and *(new in 1.1.24, changed in 1.1.28)* who owns an asset and receives its vulnerabilities.

In this chapter:

* [The data model](#the-data-model)
* [Organizations](#organizations)
* [Assets](#assets)
* [Business context and Missing context](#business-context-and-missing-context)
* [The asset structure](#the-asset-structure)
* [Bulk changes from a spreadsheet](#bulk-changes-from-a-spreadsheet)
* [Assessments](#assessments)
* [Scans](#scans)
* [Footprint and Libraries](#footprint-and-libraries)
* [Members and roles: who can see what](#members-and-roles-who-can-see-what)
* [Give access to many assets](#give-access-to-many-assets) *(changed in 1.1.28)*
* [The owners of an asset](#the-owners-of-an-asset) *(new in 1.1.24, changed in 1.1.28)*

## The data model

Yaqiz stores your security data in five levels. Take the retail business unit of a company that runs an online shop
and has it tested by an external pentest team every quarter:

```
Retail                        organization  a business unit, team, portfolio or compliance scope
└─ Web shop                   asset         something you scan and fix: application, service, host…
   └─ Q4 penetration test     assessment    a time-boxed activity: a pentest, a review, a CI/CD pipeline
      └─ ZAP                  scan          one scan upload; Update scan with the next report refreshes it
         └─ 37 findings       findings      the individual issues the report contained
```

* Each **asset** belongs to exactly one organization and can have a **parent asset** in the same organization, for
  example **Checkout API** under **Web shop**. Its business context (criticality, exposure, revenue) drives how its
  findings are prioritized.
* An **assessment** belongs to one asset (its name is unique there) and has dates, a status and a type.
* A **scan** belongs to one assessment; a **finding** belongs to a scan, and through it to the asset.

You need not build this tree before uploading: the upload page can create a missing organization, asset and
assessment on the fly, and an upload of one report that covers many servers can create an asset for each server that
has none yet ([chapter 3](03-bringing-in-findings.md#one-upload-for-many-assets)). A role granted on an organization
applies to all of its assets; a role granted on an asset applies to its assessments, scans and findings, but not to
its child assets.

## Organizations

**Scope › Organizations** lists the organizations you can see with their asset count and open, Critical and High
findings. Filter with **Type**, **Critical** and **Key**, or search by name.

To create an organization you need the global permission `organization.add` (global **Maintainer** or **Owner**);
otherwise the button is hidden.

1. Click **New organization**, enter a **Name** (`Retail`) and choose a **Type**: **Team**, **Business application**,
   **Compliance scope**, **Portfolio** or **Custom**.
2. Optionally switch on **Business critical** or **Key organization**, and add a **Description** and **Tags** (type a
   tag and press Enter).
3. Click **Create organization**. Yaqiz opens the new organization.

The organization page shows its **Details**, finding tiles and the tabs **Assets**, **Findings** and **Members**.
**Add asset** creates an asset in it, **Edit** changes it, and the trash icon deletes it together with all of its
assets, assessments, scans and findings. *(New in 2.1.0)* Next to **Open findings**, **Critical** and **High**, the
tiles **Total findings** (every finding, whatever its status) and **Remediated** (closed as fixed) show how much of what
was found has been fixed. Click a tile to open the findings it counts.

## Assets

**Scope › Assets › All** lists your assets with organization, parent, criticality, grade (**A** to **F**, from
open findings weighted by severity; point at it to see the score out of 100; **—** for an asset that is not graded
yet), finding counts, owners and last scan date. **Add filter** offers, among others, **Organization**, **Business
criticality**, **Grade**, **Internet accessible**, **Not scanned in last N days** and **Missing priority data**;
*(new in 1.1.23)* also **Never scanned**, **Asset type is not**, **Last scanned on or after** and **Last scanned on or
before**, which the **Snapshot** on Home links to. **CSV (page)** downloads the rows on the current page (if you may
export assets); *(changed in 1.1.30)* its `grade` column holds the grade (A to F) again, in place of the `health`
column of 1.1.29.

Since 1.1.15, **Scope › Endpoints** shows the same list for laptops and desktops, with the person who uses each
device, their department and when it was last seen ([Endpoints](../assets/08-endpoints.md)), and **Scope ›
Software** lists the software your organizations run, the assets it is installed on and the CVEs that NVD lists for
its version ([Software inventory and CVE matching](../assets/07-software-inventory.md)).

Since 1.1.16, **Scope › Endpoints** is a menu group, with three pages:

* **All**: the endpoint list, at the same address as before.
* **Vulnerabilities**: the Vulnerability explorer for endpoints only, sorted by **Endpoints affected**; every number
  opens the findings it counts
  ([Endpoints › Vulnerabilities](../assets/08-endpoints.md#inventory--endpoints--vulnerabilities)).
* **Uploads**: adds and updates your endpoints from CSV or Excel, in two steps. Step 1 is the endpoints, with their
  own template and **Download current endpoints**; an empty `asset_type` means endpoint, and an asset of another type
  keeps its type, with a warning in the review. Step 2 is the software installed on them, the same upload as
  **Software › Uploads** ([Endpoints › Uploads](../assets/08-endpoints.md#inventory--endpoints--uploads)).

To create an asset you need `asset.add` in its organization, through a role on that organization or a global role:

1. Click **New asset** (or **Add asset** on an organization page).
2. Under **General**, enter a **Name** (`Web shop`), choose the **Organization** (`Retail`) and, optionally, a
   **Parent asset** of the same organization, an **Asset type**, **Tags** and a **Description**. Since 1.1.15 the
   asset type is one of **Server**, **Endpoint**, **Application**, **Network device**, **Cloud resource**,
   **Container** and **Repository**, or **Other (custom)…** for a type of your own; a common word such as `host` or
   `laptop` is stored as the matching type ([Asset types](../assets/08-endpoints.md#asset-types)). An **Endpoint**
   also has an **Assigned user**, **Department**, **Device model**, **Serial number** and **Last seen**.
3. Under **Business context**, set **Business criticality** (**Mission critical** to **No business impact**),
   **Records held**, **Annual revenue (USD)**, **Internet accessible**, **Used by customers** and any **Regulations**
   (for example PCI DSS).
   Since 1.1.16 the regulations are grouped by country, the UAE, Saudi Arabia and Egypt have their own, and pointing
   at a regulation shows its name and jurisdiction ([Regulations](../assets/06-business-context.md#regulations)).
4. Under **Classification**, choose **Runs on**, **Stage** and **Built by**. Administrators maintain these lists under
   **Settings › Lists & fields › Asset attributes**. Since 1.1.13 this section also holds the **Operating system**, for
   example `Microsoft Windows Server 2019 Standard`, and shows whether it is at its **End of life (EOS/EOL)**, worked
   out from the end-of-support list
   ([Operating system and end of life](../assets/05-operating-system-and-end-of-life.md)).
5. Under **Contacts (information only)** *(changed in 1.1.28, formerly **People**)*, pick the **Technical contact**,
   **Team lead** and **Service manager**.
6. *(New in 1.1.24, changed in 1.1.28)* Under **Owners**, choose the **Server owner**, **Database owner** and
   **Application owner** (**Nobody**, **A team** or **A person**) and the **Business owner** (a person). An owner you
   leave empty on a new asset is "Chosen by the default owner rules unless you choose one". Only a team or a person who
   can see the asset can be an owner, and choosing one needs `member.manage`
   ([The owners of an asset](#the-owners-of-an-asset)).
7. Under **Risk & SLA**, choose the **SLA configuration** and **Risk model** (empty means the default; choosing
   others needs `asset.configure`), and set **Allow risk acceptance** and **Mute SLA breach alerts**.
   *(Changed in 2.0.0)* **Allow risk acceptance** was called **Allow acceptance with approval**; **Allow quick
   acceptance** is gone, because every accepted risk is approved.
8. Click **Create asset**.

![Asset page of Web Portal on the Overview tab](images/02-asset-detail.png)

The asset page has the tabs **Overview**, **Findings**, **Assessments**, **Scans**, **Footprint**, **Libraries**,
**Software** (since 1.1.15: the software installed on the asset and its CVEs), **Members**, **Accepted risks** and
**Controls** (since 2.2.2: what protects the asset from attacks, such as a web application firewall;
[chapter 4](04-working-with-findings.md#controls)). Since 1.1.14 the **Overview** of a server also shows its **Addresses
and host names** and the **Applications on this server** with their open findings; an application shows the server it
**Runs on**. The **Overview** shows tiles (**Open**, **Past SLA**, **Known exploited**, **Fixed**, **Assessments**,
**Scans**; each tile opens the findings or items it counts, and **Fixed** counts the findings closed as fixed, not false
positives or out-of-scope findings), the grade and its score out of 100 under **Posture** (**Not graded** until the
asset has been scanned), the **Priority drivers** (how each business field changes the priority of the asset's
findings), **Child assets** and all **Details**. At the top, **Upload scan** uploads a report straight into this asset
and **Edit** opens the form. The **…** menu offers **New assessment**, **Submit risk acceptance…**, **Add child asset**,
**Copy asset ID** and **Delete asset**. Deleting an asset deletes its assessments, scans and findings; its child assets
are kept and become top-level.

To change many assets at once, tick them in the list, click **Bulk edit…**, set **Business criticality**, **Internet
accessible**, **Used by customers** or **Add tags**, since 1.1.13 the **Operating system** and since 1.1.15 the **Asset
type** and **Department**, and click **Apply** (up to 1,000 assets; assets you may not edit are skipped). An operating
system set here counts as set by hand: scans no longer change it. *(New in 1.1.24, changed in 1.1.28)* The same
dialog sets the **Server owner**, **Database owner**, **Application owner** and **Business owner** of the ticked assets:
**A team** (not for the business owner), **A person**, **Nobody** or **Use the default**. If one asset is refused, for
example because the team has no access to it, nothing is changed and the message names the asset. **Give access…**
*(changed in 1.1.28, formerly **Assign owner…**)*, next to it, gives one person or one group a role on the ticked
assets: access, not ownership (see [Give access to many assets](#give-access-to-many-assets)). To move an asset to
another organization, change its **Organization** in the edit form; its child assets move along, so you need
`asset.add` in the target organization and `asset.edit` on every child.

**Servers in one report.** A vulnerability report that covers many servers can be uploaded at once
(**Intake › Upload scan**, choose **Many assets**), and Yaqiz puts each server's findings on that server's
own asset ([chapter 3](03-bringing-in-findings.md#one-upload-for-many-assets) gives the details). It recognizes the
asset when its **Name** contains the server's IP address or is the server's host name, in full or short (the asset
**Storefront** for the host `storefront.example.com`), when the asset has the server among its locations from
earlier scans, or when the server's IP address is written in its **Description**. Since 1.1.14 it also uses the IP
addresses and host names recorded on the asset with a bulk change (columns `ip_addresses` and `hostnames`, below), and
sends a finding found on a port, host name or URL of an application on the server to that application. So record the
IP addresses and host names of your servers with a bulk change, name the asset of a server after its host name or IP
address, or note the IP address in its **Description**.

## Business context and Missing context

The risk model weighs every finding by the business context of its asset. When **Business criticality**, **Records
held** or **Revenue** is not set, the asset page warns "The risk model is using incomplete business context" and its
findings are scored as if that field had no weight.

**Scope › Assets › Missing context** (called **Needs attention** before 2.0.0) lists every asset you can see that misses
one of these three fields:

1. Click a row, or its **Fill in** button.
2. In the **Business context** dialog, fill in the fields marked **missing**, and check **Internet accessible** and
   **Used by customers**.
3. Click **Save**. Yaqiz rescores the asset's findings; the asset leaves the list once all three fields are set.

(The **Needs attention** tile on Home is different: it counts open findings that cannot wait, Critical and High past
their SLA date and known exploited ones.)

## The asset structure

**Scope › Assets › Structure** (called **Hierarchy** before 2.0.0) shows a tree: each organization, its top-level
assets and their child assets, with **Grade**, **Open** and **Critical** per row. An organization row adds up all of
its assets, and a parent row shows how many open findings its children have (for example **2 children · +32 open
below**). Type in **Find an asset** to filter the tree, and use **Expand all** and **Collapse all**.

![Asset structure tree with four organizations expanded, Customer Apps showing Web Portal with its child assets Web Portal - BFF and Web Portal - Frontend, and a Grade column](images/02-asset-hierarchy.png)

A parent and its child always belong to the same organization. Set a parent in the asset form (**Parent asset**,
which needs `asset.edit` on the parent) or with a bulk change.

## Bulk changes from a spreadsheet

**Scope › Assets › Bulk changes** (called **Change plans** before 2.0.0) creates, moves, updates and deletes many
assets at once from a CSV or Excel file. Nothing is written when you upload: Yaqiz first shows every effect for review,
and an applied bulk change can be undone. You can create bulk changes if you may edit, configure or add assets
somewhere, or create organizations; every row is still checked against your permissions on its own asset. The list
shows the bulk changes you created or applied (superusers and global Owners see all of them). Since 1.1.16 the list
also shows the endpoint uploads, marked **Endpoint upload**, and the page points to **Scope › Endpoints › Uploads**,
which has a template made for endpoints.

1. Click **Download current state** to get one row per asset you may export (needs `asset.export`), or **Empty
   template** to start from scratch.
2. Edit the file in Excel. Keep only the rows you change. The columns are `asset_id`, `asset_name`, `organization`,
   `parent_id`, `parent_name`, `asset_type`, `business_criticality`, `user_records`, `revenue`, `external_audience`,
   `internet_accessible`, `risk_model`, `sla_policy`, `lifecycle`, `technical_contact`, `team_manager`,
   `asset_manager`, `tags_add`, `tags_remove` and `delete`; since 1.1.13 also `operating_system`,
   since 1.1.14 `owner`, `owner_group`, `ip_addresses`, `hostnames`, `ports` and `urls`, which give access with the
   **Owner** role (access, not ownership; *changed in 1.1.28*) and record the addresses of a server and the
   applications on it
   ([Addresses, owners and applications](../assets/02-hierarchy-and-change-plans.md#addresses-owners-and-applications)),
   and since 1.1.15 `assigned_user`, `department`, `device_model`, `serial_number` and `last_seen`, the details of an
   endpoint ([Endpoints](../assets/08-endpoints.md#endpoint-details)). *(New in 1.1.24, changed in 1.1.28)*
   `server_owner`, `database_owner` and `application_owner` set those owners (a group name or a user name, with
   `group:` or `user:` in front when a name is both), `business_owner` sets the business owner (a user name), and
   `null` clears one on purpose ([Owner columns](../assets/02-hierarchy-and-change-plans.md#owner-columns)). Each
   row needs `asset_id` or `asset_name`; other columns are optional. The column names did not change in 1.1.29:
   `user_records` is **Records held**, `external_audience` **Used by customers**, `lifecycle` the **Stage**,
   `team_manager` the **Team lead** and `asset_manager` the **Service manager**. *(Changed in 2.0.0)* `risk_model`
   (the **Risk model**) and `sla_policy` (the **SLA configuration**) were called `prioritization_engine` and
   `sla_configuration`; a file with the old names is still accepted.
   * An empty cell changes nothing; `null` clears a value (`null` in `parent_id` or `parent_name` makes the asset
     top-level).
   * Contacts are usernames, risk models (`risk_model`) and SLA configurations (`sla_policy`) are names, tags are
     comma-separated, yes/no columns take `true` or `false`.
   * Changing `organization` moves the asset and its children. A row without `asset_id` whose `asset_name` does not
     exist yet, with an `organization`, becomes a new asset (when **Create assets that don't exist yet** is on).
   * `yes` in `delete` deletes the row's asset with its assessments, scans and findings (the row's other cells are
     ignored; its child assets become top-level). Leave it empty, or write `no`, to keep the asset. Deleting needs
     the Owner role on the asset.
3. Click **Import CSV / Excel**, choose the **File** (CSV or `.xlsx`, first sheet, up to 10 MB and 10,000 rows) and,
   optionally, a **Bulk change name**. Leave **Create assets that don't exist yet** on; switch on **Create
   organizations that don't exist yet** only if unknown organization names should become new organizations. Click
   **Create bulk change for review**.
4. Review the bulk change. The tiles count **Operations**, **With changes**, **Assets created**, **Assets moved**,
   **Parents changed**, **Fields changed**, **Organizations created**, **Assets deleted** (when the bulk change deletes)
   and **Errors**; the cards below list each change. **Assets deleted** shows, for each asset, how many assessments,
   scans and findings go with it and which child assets become top-level; a red banner repeats the totals. Watch
   **Parent links removed** (a parent and child must stay in one organization) and **Recalculation** (findings that will
   be rescored). **Export as CSV** downloads the review.
5. If there are **Errors**, fix the file and import it again: a bulk change with errors cannot run. Otherwise click
   **Run bulk change** and confirm (**Run bulk change and delete** when it deletes assets). The status changes to
   **Applying** and then **Applied**. Deleted assets cannot be restored, not even by Undo.

For example, this file moves the existing asset 42 under **Web shop** and creates a new asset in **Retail**:

```csv
asset_id,asset_name,organization,parent_name,business_criticality,internet_accessible,tags_add
42,,,Web shop,,,
,Mobile app,Retail,,high,true,"pci,tier1"
```

![Draft bulk change under review with summary tiles and the Assets created, Parents changed and Fields changed cards](images/02-change-plan-review.png)

* **Stale** means the asset structure changed after your review (for example, findings were uploaded into an asset
  the bulk change deletes), so the bulk change did not run. Click **Re-run dry run** to review the current state in a
  new bulk change. **Discard** abandons a draft; **Review again** rebuilds a **Failed** bulk change.
* **Undo** on an applied bulk change creates a draft that reverses every change and deletes the assets the bulk change
  created, with everything recorded under them since; review it and run it. Organizations the bulk change created are
  kept, and assets deleted in the meantime are left out.
* To delete assets without a spreadsheet, tick them on **Scope › Assets › All** and click **Delete…**: a bulk change
  opens for review.

## Assessments

An assessment groups the scans run against one asset during one activity. **Scope › Assessments › Active** shows
assessments whose status is not **Done** or **Cancelled**; **Scope › Assessments › All** shows every one. On the
page, the buttons **Active**, **Overdue** (active, past the end date) and **All** switch between these views, and
**Calendar** shows assessments on a calendar. *(Changed in 1.1.26)* While the calendar is turned off under
**Settings › System settings**, the button opens a page that says "The calendar is turned off".

1. Click **New assessment** (or use **New assessment** on an asset's **Assessments** tab or **…** menu).
2. Choose the **Asset** (`Web shop`) and enter a **Name** (`Q4 penetration test`).
3. Choose the **Type**: **Manual** for manual work such as a pentest, **Pipeline** for a CI/CD pipeline.
4. Set **Status** (**Planned**, **In progress**, **On hold**, **Done** or **Cancelled**), **Starts** and **Ends**
   (default: today and two weeks later), and optionally **Owner**, **Version**, **Description**, the **Build & source**
   fields (**Branch**, **Build ID**, **Commit**, **Repository URL**) and **Tags**.
5. Leave **Match findings within this assessment only** off unless findings must not be matched against the rest of
   the asset, and click **Create assessment**.

The assessment page shows tiles, **Details** and the tabs **Scans** and **Findings**. *(New in 2.1.0)* **Total
findings** and **Remediated** are among the tiles, as on the organization page. **Upload scan** uploads a report into
this assessment. **Finish** sets the status to **Done** without changing its findings; **Reopen** sets it to **In
progress**. The **…** menu offers **Open in scan list** and **Delete assessment** (with its scans and findings).

## Scans

A scan is the result of one scan upload. **Scope › Scans** (also opened by **Scan history** on the **Upload scan** page;
*changed in 2.0.0*: no longer a menu entry of its own) lists every scan with its scanner, category, asset, assessment,
environment and finding counts. Filter by **Scanner**, **Scanner category**, **Organization**, **Asset** or
**Assessment**; **Upload scan** opens the upload page.

The scan page shows **Total findings**, **Open**, **Duplicates** and **Uploads**, the **Details**, the **Match
rules** used for deduplication, and the tabs **Findings** and **Upload history** (what each upload created, closed
and reopened). **Update scan** loads a newer report into the same scan; *(new in 2.1.0)* **Preview changes** on that
page first shows how many findings it would create, close, reopen or leave untouched, and saves nothing. The **…** menu
offers **Upload a new scan into the assessment** and **Delete scan**. [Chapter 3](03-bringing-in-findings.md) explains
uploads and scan updates.

## Footprint and Libraries

**Scope › Footprint** (called **Locations** before 2.0.0; shown if the optional feature **Footprint** is on under
**Settings › Optional features**, as it is by default) lists where findings live: URLs, hosts, IP addresses, domains,
dependencies, source code, container images, cloud resources and certificates. Several assets can share a location.
Narrow the list with the type tabs; open a location to see the **Assets** that reference it and its findings. Each asset
also has a **Footprint** tab.

*(Changed in 1.1.30)* Deleting findings (one, several selected, or with their scan or assessment) also removes from the
asset the locations that none of its other findings report. Locations from a bulk change and locations you added to
the asset yourself stay, and merging findings is unchanged. Locations that deletes before 1.1.30 left on assets stay
until a server administrator lists them with `docker compose exec api python manage.py prune_location_links` and
removes them by running it again with `--apply` (add `--asset <id>` for one asset; see
[Command-line help](07-administration.md#command-line-help)). Check the list first: a location added by hand before
1.1.30 looks the same as a leftover.

**Scope › Libraries** (called **Components** before 2.0.0) lists the third-party packages that software composition
(SCA) and container scans reported, across all assets you can see, with **Open** and **Total** findings, **Assets**
and **Max priority** per name and version. Type in **Filter by name or version**, switch on **Only with active
findings**, and click a library to open its findings. Each asset also has a **Libraries** tab.

## Members and roles: who can see what

Yaqiz keeps teams apart. You see an organization, asset, assessment, scan or finding only when one of these gives you
a role on it:

* a **global role** on your user or one of your groups: applies everywhere;
* a membership on the **organization**, for you or one of your groups: applies to all of its assets, also new ones;
* a membership on the **asset**, for you or one of your groups: applies to that asset only (its organization becomes
  visible, read-only).

What you may do depends on the role. The built-in roles are:

* **Viewer**: view everything in scope.
* **Uploader**: view, plus upload and update scans (for CI/CD service users).
* **Analyst**: view, upload scans, triage and edit findings, assessments and scans.
* **Maintainer**: Analyst, plus edit assets, delete objects and manage members.
* **Owner**: full control of the asset, including deleting it and choosing its owners. Membership is access, not
  ownership.

As global roles, Maintainer and Owner can also create organizations. Administrators can define more roles under
**Settings › Roles**. *(Changed in 2.0.0)* **Viewer**, **Uploader** and **Analyst** were called **Reader**,
**API_Importer** and **Writer**; what they allow did not change. To give a colleague or a team access:

1. Open the organization (or asset) and click the **Members** tab.
2. Click **Add member**, choose **User** or **Group**, select who, and pick a **Role**.
3. Click **Add member**. Remove a member with the trash icon in its row.

![Members tab of the Customer Apps organization with the Add member dialog open](images/02-organization-members.png)

Managing members needs `member.manage` there (Maintainer or Owner). You can only grant or remove a role whose
permissions you hold there, and *(changed in 1.1.28)* a role marked **Owner access role**, such as **Owner**, also
needs `member.manage_owner`, which the **Owner** role has. A member can see the asset; a member is not its owner
([The owners of an asset](#the-owners-of-an-asset)). Your global permissions are listed under
**Profile › Your permissions**; administrators manage groups and global roles under **Settings › Groups** and
**Settings › Users**. *(New in 2.1.0)* With single sign-on or LDAP, they can let the groups of your identity provider
decide who is in which group (**Settings › SSO group mappings**): your groups are then brought up to date each time you
sign in ([SSO group mappings](../administration/02-sign-in.md#sso-group-mappings-new-in-210)).

To give a person or a group a role on many assets at once, use **Give access…** (next section) instead of the
**Members** tab of each asset.

<a name="assign-an-owner-to-many-assets"></a>

## Give access to many assets

*(Changed in 1.1.28: formerly **Assign owner…**)* A team that looks after a platform needs a role on the platform's
asset and on the assets of all its servers. Instead of adding the team on one **Members** tab after another, give one
person or one group a role on many assets at once. This gives access, not ownership: to make someone responsible, make
them an owner of the assets ([The owners of an asset](#the-owners-of-an-asset)).

1. Open **Scope › Assets › All** and tick the assets. Filter the list first if that helps, for example by
   **Organization**.
2. Click **Give access…** above the list. A dialog opens, titled with the number of assets you ticked, for example
   **Give 3 assets access**.
3. Keep **Give access** selected. Choose **A group (team)** or **A person**, then pick the **Group** or the
   **Person**.
4. Choose the **Role on the assets**: what they may do there. **Viewer** views, **Analyst** also triages and edits
   findings, **Maintainer** also edits the assets and manages members. The list also offers the other roles, among
   them **Owner** and the roles your administrator created.
5. Tick **Also their child assets (for example the servers of a platform)** to give the same role on every asset below
   the ticked ones, at every level (the child assets you can see).
6. Click **Give access**. A message tells you on how many assets the role was added and how many already had it.

![Assets list with three assets ticked and the Give 3 assets access dialog, giving the group Platform Engineering the role Maintainer, child assets included](images/02-assign-owner.png)

What happens:

* The person or group becomes a member of each asset, exactly as if you had added them on the asset's **Members** tab:
  they see its findings and may do there what the role allows. Each new membership is recorded in the audit log.
* Assets where they already have this role stay as they are. A different role they already hold on an asset is kept
  and the new one is added next to it, so giving access never takes access away. *(New in 1.1.28)* To take roles away
  from many assets at once, choose **Remove access** in the same dialog: it first counts the open vulnerabilities
  that would lose an owner who could no longer see them
  ([Remove access](../assets/04-owners-and-members.md#remove-access-new-in-1128)).
* It is all or nothing. You need `member.manage` (Maintainer or Owner) on every asset, child assets included, and you
  can only give a role whose permissions you hold there; a role marked **Owner access role**, such as **Owner**, also
  needs `member.manage_owner`. If one asset fails this check, nothing is changed and the message names the asset:
  "Nothing was changed: you may not give the role … on …".
* At most 1,000 assets at once, child assets included.
* **Give access…** is shown to everyone who may manage members of an organization or an asset (for example its
  **Maintainer** or **Owner**), through a global role or a membership. Every ticked asset is still checked, as above.

*(Changed in 1.1.28)* Memberships decide who may see findings, not who owns them. A member of an asset or of its
organization owns none of its findings. A finding is owned only by its **Owner team** and its **Assignee**:

* a person owns the findings assigned to them, and the findings whose owner team is one of their groups while nobody
  is assigned;
* a group owns the findings whose owner team it is, and the findings assigned to one of its members while no team owns
  them;
* a finding with neither has **No owner**.

The **Owner** and **Group** filters of the Statistics pages ([chapter 6](06-dashboards-and-reports.md#statistics)) and
the **Owned by user ID (or me, or none)** and **Owned by group ID (or none)** filters of the findings list
([chapter 4](04-working-with-findings.md#find-the-findings-you-need)) count this way. A team's work shows up there once
findings are routed or assigned to it
([Owner and group](../assets/04-owners-and-members.md#owner-and-group-whose-work-is-it)).

<a name="server-owner-and-application-owner"></a>

## The owners of an asset

*(New in 1.1.24, changed in 1.1.28)* Access says who may see an asset. Its four owners say who is responsible for it:

* the **Server owner** gets the operating system, the hardware, the network, TLS and the installed software (Windows OS,
  Unix / Linux OS, Software, Network / hardware, TLS & configuration, Other);
* the **Database owner** *(new in 1.1.28)* gets the database software (Database);
* the **Application owner** gets your own code and its libraries, and the web (Application, Web);
* the **Business owner** *(new in 1.1.28)* is one person accountable for the asset's risk. Vulnerabilities are never
  routed to the business owner.

The server, database and application owner are each one team or one person. Which category goes to which owner is the
default of **Settings › Risk & matching › Vulnerability routing**, which an administrator can change
([Vulnerability routing](../administration/10-vulnerability-routing.md)). A team becomes the finding's **Owner team**,
a person its **Assignee**. An application on a server uses the server's owners unless it has its own; the business
owner is never taken from the server.

An owner gets a vulnerability only when they can see it. When nobody can take it, because nobody holds that owner or
the holder cannot see the asset, it goes to the team chosen under **If nobody can take it** for its category, if that
team can see it. For **Database** without such a team, the team called **Database team** takes it. Otherwise the
vulnerability gets no owner, and **Scope › Assets › Data quality** lists it
([Data quality](../assets/09-data-quality.md)).

To set them up:

1. Give the team or the person access first: **Give access…** (above), or the asset's **Members** tab. An owner who
   cannot see the asset is refused: "Database team has no access to srv02.example.com. Give them access first with
   Give access… on the asset list."
2. Set the owners: **Edit** › **Owners** on one asset, **Bulk edit…** on many, or the `server_owner`,
   `database_owner`, `application_owner` and `business_owner` columns of a bulk change. Choosing owners needs
   `member.manage` on the asset.
3. *(New in 1.1.28)* Or let rules choose them: under **Settings › Risk & matching › Default owners**, an
   administrator sets rules such as "Linux servers → Linux team". Rules fill only the owners that nobody set by hand
   ([Default owners](../administration/11-default-owners.md)).

*(New in 1.1.28)* When a change of the server, database or application owner moves open vulnerabilities, the asset
form first asks in the dialog **Save the owners**, for example "4 vulnerabilities move to a new owner, 1 loses its
owner, 2 set by hand keep their owner." Click **Save changes** to go ahead. **Bulk edit…** asks the same in a second
step. Then the open vulnerabilities of the asset that have no owner, or were routed before, go to the new owner. An
owner that someone set by hand, on the finding or with a playbook, is never changed.

Where each owner came from, what happens when an owner loses access, and the **Owners** card of the asset page are
described in [The four owners of an asset](../assets/04-owners-and-members.md#the-four-owners-of-an-asset). A worked
example with srv01.example.com, its application Payroll API and db01.example.com is in [Who owns which
vulnerability](../assets/04-owners-and-members.md#who-owns-which-vulnerability-an-example-new-in-1124).

![The Owners section of the asset form of Payroll: Server owner Same as the server, Platform Engineering (team), the
server owner of fin-web-01.example.com; Database owner Nobody; Application owner A person, Dana Ruiz (dana); Business
owner Nobody](../images/asset-owner-roles.png)

Next: [3. Bringing in findings](03-bringing-in-findings.md)
