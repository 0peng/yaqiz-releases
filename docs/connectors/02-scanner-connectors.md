# Scanner connectors

[Documentation](../README.md) › [Connectors](README.md)

Scanner connectors pull findings into Yaqiz on a schedule, from a tool's API or from the report files a tool writes.
This page covers **Intake › Connected tools** (called **Connect › Upstream** before 2.0.0): the tool catalog, adding an
API connector, testing the connection *(new in 1.1.23)*, collecting report files from web servers, shared folders, S3
buckets and CI systems, the asset inventory connectors for ManageEngine *(new in 1.1.23)* and the business owner from
Endpoint Central *(new in 1.1.28)*, mapping records and how existing assets are found, schedules, what each sync does,
the first one included, what happens when a tool is busy for a moment *(new in 2.2.0)*, and what a run's summary says.
For how connectors work in general, see [Introduction to connectors](01-introduction.md). Every connector and the
settings it needs are listed in [API connectors](../tools/02-api-connectors.md).

## The Connected tools page

**Intake › Connected tools** ("Pull findings and assets straight from your tools' APIs instead of uploading files.") has
two parts:

* **Configured connectors**: your connectors with their **State**, **Records** (mapped of discovered), **Last
  discover**, **Last sync**, **Schedule** and an **Enabled** switch. A report-file connector shows the tool whose
  files it collects, for example "Trivy · Web server (URL)". The row menu offers **Discover records**, **Sync now**,
  **Edit** and **Delete**.
* **Tool catalog**: one card per tool whose reports Yaqiz reads: 143 tools, 49 API connectors and 7 ways to collect
  report files. Choose a group in the list, or type a tool's name, another name of its format, or a group into
  **Search tools or groups**. A card shows the file types, the API connectors of the tool and how many connectors are
  configured for it. It offers **Connect to the API** (cards marked **API**) and **Collect report files**.
  *(new in 1.1.23)* The group **Asset inventory** holds the cards **ManageEngine ServiceDesk Plus** and **ManageEngine
  Endpoint Central** ([below](#asset-inventory-connectors-new-in-1123)).

*(new in 1.1.23)* The **Connected tools** numbers of the Home **Snapshot** open this list narrowed to the enabled
connectors, or to those whose last run failed. The list then says so, for example "Showing enabled connectors in state
"error".", and **Show all** shows every connector again.

*(new in 1.1.21)* While Yaqiz is view only for lack of a valid license, the page says "Yaqiz is view only until a valid
license is installed: you can view this configuration, but nobody can change it. An administrator installs one under
Settings › License." The **Enabled** switches are greyed out, and the row menus, the buttons of the catalog cards and
the buttons of the connector's page are not shown ([View only](../administration/05-license.md#view-only)).

![Tool catalog on the Connected tools page: 143 tools, 49 API connectors and 7 ways to collect report files, with the
group Vulnerability management showing cards such as Qualys VMDR, OpenVAS (Greenbone) and Wazuh, each with Connect to
the API and Collect report files](../user-guide/images/03-upstream-catalog.png)

## Add an API connector

1. On **Intake › Connected tools**, find the tool in the **Tool catalog** and click **Connect to the API**. When Yaqiz
   has more than one connector for the tool, choose the product you use.
2. Enter a unique **Name**, for example `Nessus (data center)`. Synced findings land in the assessment
   "Connector - *name*" of each mapped asset.
3. Fill in the connection fields: the server address, the credentials and the options of the tool. Many fields have a
   hint that says where to find the value in the tool.
4. Choose the **Sync schedule** and the **Minimum severity**: lower severities are skipped.
5. Optionally choose a **Default organization**. With **Automatically map newly discovered records to assets** on (the
   default), each new record is mapped to an existing asset of that organization, or to a new asset there
   ([How existing assets are found](#how-existing-assets-are-found-new-in-1123)). You need the permission to add
   assets in that organization.
6. *(new in 1.1.23)* Click **Test connection** at the bottom of the form. Yaqiz signs in with these settings and shows
   what the connector would find, or what failed ([below](#test-connection-new-in-1123)). Nothing is saved. The button
   stays greyed out until the required fields are filled in.
7. Click **Add connector**. The connector's page opens.

## Test connection *(new in 1.1.23)*

Every connector has a **Test connection** button:

* at the bottom of the add and edit form: "Sign in with these settings and show what the connector would find.
  Nothing is saved." In the edit form, secrets you leave empty are taken from the saved connector, unless you changed
  the server address to another server.
* at the top of the connector's page: "Sign in with the saved settings and show what the connector would find.
  Nothing is changed."

The test signs in and lists what the connector would find. It brings in nothing, creates no records and no assets, and
never shows what the server answered. The result appears in a box: green when it worked, amber when it worked with a
warning, red when it failed.

![The Add ManageEngine ServiceDesk Plus form after Test connection: the Bring in choices, Skip assets in these states
Disposed, Retired, Verify TLS certificate Yes (recommended), and a green box: Signed in. 9 assets in ServiceDesk Plus:
4 computers, 2 servers to bring in; 2 of other types (monitors, printers ...) and 1 disposed or in another skipped
state skipped. First 5: pc-0101.example.local, pc-0102.example.local, pc-0103.example.local, lt-0202.example.local,
fs02.example.local.](../images/connector-test-connection.png)

| The box says | What it means |
|---|---|
| Signed in. 12 records found. First 5: … | The connector works and would discover these records |
| Signed in to *host*: the API answered. | The sign-in worked; this connector does not count its records in a test |
| Signed in to *host*. Host list 6.0 and KnowledgeBase 4.0 answered. *(new in 2.2.5)* | A Qualys connector: the sign-in worked, and these versions answered. The box is amber when Qualys has named an end for the version that you chose |
| Could not connect to *host*: check the server URL and port, that the server is running, and that no firewall or proxy stops Yaqiz from reaching it. | Nothing answered at that address |
| *host* did not answer within 60 seconds: check the server URL and port, and that Yaqiz can reach it. | The server is too slow, or a firewall drops the traffic. *(changed in 2.2.0)* Most connectors try three times first, so this answer can take about three minutes |
| The TLS certificate of *host* is not trusted. Put the CA certificate into deploy/ca/ (recommended), or turn off certificate verification for this connector. | The server's certificate is signed by a CA that Yaqiz does not know ([Certificates](../support/05-troubleshooting.md#certificates)) |
| Sign-in refused: *host* answered HTTP 401 Unauthorized. Check the credentials and that the account may use the API. | Wrong credentials (401), or the account may not use the API (403 Forbidden) |
| *host* answered 404 Not Found for *path*: check the server URL, and that it is the product this connector is for (another product, or an older version, has no such API). | The address points to another product, or to a version without this API |
| *host* does not offer version 6.0 of the Qualys host list (HTTP 404 Not Found). Choose another version in this connector, or check the API server URL. *(new in 2.2.5)* | Your Qualys platform is older than this version, or Qualys has ended it ([Qualys VMDR](../tools/02-api-connectors.md#qualys-vmdr)) |
| Yaqiz did not connect: Requests to 192.0.2.15 are not allowed: it is an internal address. A superuser can allow it under Settings › System settings › Outbound connections. | The outbound rules block the address ([Outbound connections](../administration/07-system-settings.md#outbound-connections)) |

More causes and fixes are in
[Troubleshooting](../support/05-troubleshooting.md#connectors-tickets-email-and-advisories).

## Collect report files

Report-file connectors fetch the files that a scanner or a pipeline writes, and read them with the parser of the
chosen **Report format**, any of the formats Yaqiz reads ([Report formats](../tools/01-report-formats.md)). Use them
for command-line scanners such as Trivy, Gitleaks, Bandit or Checkov, and for every tool without an API connector.

| Choose | Where the files are | One line of the list |
|---|---|---|
| **Web server (URL)** | a web server | a path on the server (`/nuclei/latest.jsonl`) or a full address |
| **Shared folder** | `imports/` on the Yaqiz server | a file pattern, e.g. `trivy/*.json` |
| **S3 bucket** | AWS S3, MinIO, Ceph, Wasabi | a key prefix (`trivy/`) or the exact key of an object |
| **GitLab CI artifacts** | a GitLab pipeline | `project \| branch \| job \| file` |
| **GitHub Actions artifacts** | a GitHub Actions artifact | `owner/repository \| artifact \| file \| branch` |
| **Azure Pipelines artifacts** | an Azure DevOps run | `project \| pipeline ID \| artifact \| file \| branch` |
| **Jenkins build artifacts** | a Jenkins build | `job path \| artifact path` |

The connector's page names them Report from URL, Shared folder, S3-compatible bucket, GitLab CI artifacts, GitHub
Actions artifacts, Azure DevOps pipeline artifacts and Jenkins.

1. In the **Tool catalog**, find the tool that writes the files and click **Collect report files**.
2. Choose where the files are. The **Report format** is already set to that tool.
3. Enter a **Name**, the server address and sign-in the form asks for (none for the shared folder), and the list of
   files, one per line. Each line becomes a record; a connector takes at most 500 lines.
4. Set the schedule and the other settings, then click **Add connector**.

Each sync reads the newest file of each line again. Findings no longer in the file are closed, as a scan update would
close them, but a file that lists no findings closes nothing unless Yaqiz recognises it as an empty report of its
format. A wrong file, a sign-in page instead of the report, or a file larger than the upload limit is not read:
the operations log says why. Details per method are in [API connectors](../tools/02-api-connectors.md#report-files).

Tips:

* **Shared folder**: the folder is `imports/` in the installation folder of the server. Write a file under a hidden
  name and rename it when it is complete: a file changed in the last 10 seconds waits for the next sync.
  *(new in 1.1.19)* A file pattern that is absolute or contains `..` is refused when you save the connector, not only
  when it runs, for example "File pattern 2 is not relative: write it relative to the imports folder, e.g.
  `trivy/*.json`."
* **CI artifacts**: GitLab and Azure DevOps read the latest successful run, Jenkins the last successful or unstable
  build, GitHub the newest artifact that has not expired. Many scanners end with an error when they find something,
  which fails the job; let the scanner end without an error in the job that writes the report.
* **Report from URL**: enter the **Authorization header name** and **Header value** only if the web server needs a
  sign-in. The header is sent to that server only. A user name or password inside a URL is refused.

## Asset inventory connectors *(new in 1.1.23)*

The asset inventory connectors bring your computers and servers into Yaqiz as assets, with their user, model, serial
number and addresses. They are in the group **Asset inventory** of the tool catalog. Their settings are listed in
[API connectors](../tools/02-api-connectors.md#asset-inventory).

Their field names were built from ManageEngine's API documentation and not yet checked against a live server. Click
**Test connection** before you save, and tell your vendor if a field stays empty after a sync.

### ManageEngine ServiceDesk Plus

ServiceDesk Plus was only in **Connect › Downstream** (now **Respond › Ticketing**), for tickets. Its asset inventory
(CMDB) now comes in through **Connected tools**, on premises or in the cloud. Tickets still go through **Ticketing**:
the card says "Tickets for findings in ServiceDesk Plus are set up in Ticketing." with a link, **Open Ticketing**.

* **Bring in** chooses what becomes an asset: **Computers: workstations, laptops, desktops and tablets (as
  endpoints)** and **Servers and virtual machines (as servers)**. Other assets, such as monitors and printers, are
  skipped unless you name their product types in **Also bring in these product types**.
* **Skip assets in these states** (by default `Disposed, Retired`): a computer that moves to one of these states
  becomes a **Missing in the tool** record, and its Yaqiz asset is kept.
* **Organization for servers**: new server assets go to this organization; empty means the default organization.
  With automatic mapping on, you need the permission to add assets there too.
* It brings in no findings, so its form has no **Minimum severity** and its **Records** table no **Findings** column.
  Each sync fills in the asset's assigned user, department, model, serial number (or asset tag), IP and MAC addresses,
  and when the asset was last seen. The values from ServiceDesk Plus replace those in Yaqiz; the asset type is set
  only when the asset has none.
* The assigned user is information only: it makes nobody an owner of the asset. *(new in 1.1.28)* Unlike Endpoint
  Central, ServiceDesk Plus has no option to set the business owner in 1.1.28: its user fields name the person who uses
  the device, not the person accountable for it. Set the business owner with default owner rules, **Bulk edit…** or a
  bulk change instead ([Owners and members](../assets/04-owners-and-members.md)).

Test connection counts what would come in, for example "Signed in. 9 assets in ServiceDesk Plus: 4 computers, 2 servers
to bring in; 2 of other types (monitors, printers ...) and 1 disposed or in another skipped state skipped. First 5: …".
"No asset would be brought in: check Bring in and the skipped states." means your choices leave nothing to bring in.

### ManageEngine Endpoint Central

Endpoint Central has its own card (search also finds it as Desktop Central or UEM). It signs in like ManageEngine
Vulnerability Manager Plus. **Bring in** has three choices, all ticked by default:

* **Computer details: operating system, addresses, user, last contact**: the operating system, IP and MAC addresses,
  the user, serial number and model. The user, serial number and model are filled in only when the asset has none.
* **Installed software (Scope › Software)**: the computer's software goes into the software inventory of the
  asset's organization, with the source **Connector**. Software that Endpoint Central no longer lists is removed from
  the asset at the next sync; an empty list removes nothing
  ([Software inventory](../assets/07-software-inventory.md)).
* **Open vulnerabilities as findings (Vulnerability Manager Plus add-on, build 11.3.2430.01 or later)**: brought in as
  ManageEngine Vulnerability Manager Plus findings.

Test connection counts the computers, for example "Signed in. 120 computers in Endpoint Central: 104 workstations and
other computers, 16 servers. First 5: …", and says whether the installed software and the vulnerabilities can be
read.

### Owner from Endpoint Central *(new in 1.1.28)*

The Endpoint Central form has the option **Owner from Endpoint Central**:

* **Information only (Assigned user)**, the default and the behaviour before 1.1.28: the computer's user only fills in
  the asset's **Assigned user** (when it has none), which is for information and makes nobody an owner.
* **Business owner**: the computer's owner in Endpoint Central, its e-mail address or user name, becomes the asset's
  **Business owner**, the person accountable for the asset's risk
  ([Owners and members](../assets/04-owners-and-members.md)). The user logged on to the computer is never used.
  Vulnerabilities are never routed to the business owner.

Choosing **Business owner** needs `member.manage` through a global role (**Maintainer** or **Owner**), because the
connector then chooses owners of assets. Without it, saving the connector says "Owner from Endpoint Central sets
business owners: that needs the member.manage permission." Switching back to **Information only (Assigned user)**, or
changing other settings, needs only the connectors permission.

With **Business owner**, each sync gives every mapped record's asset the computer's owner when all of these hold:

1. The value matches one active Yaqiz account: its e-mail address, its user name, or its user name after a `DOMAIN\`
   prefix, in any letter case. A value that two accounts share matches neither.
2. That account can see the asset and its vulnerabilities.
3. The person who created the connector is active and may choose the owners of that asset (`member.manage` on it).
4. The asset's business owner is empty, was set by a default owner rule, or was set by this connector.

A business owner set by hand is kept, without a warning: to overrule the connector for one computer, set its business
owner by hand. A business owner that another connector set is kept too. The asset's **Owners** card shows a value from
the connector as **From** and the connector's name, and the asset form says "Managed by *connector*; change it there or
set it by hand".

For example, Endpoint Central names `alice@example.com` as the owner of pc-0101. Alice's Yaqiz account has that e-mail
address and she may see pc-0101, so the next sync makes her its business owner. If she could not see pc-0101, the
asset would keep its business owner and the record would say why.

A value that cannot be applied leaves the asset's business owner as it is. The **Records** table then has an **Owner**
column that says why, and the filter **Owner problems** lists those records. **Assets › Data quality** counts them
under **Owners a connector could not give** and links here ([Data quality](../assets/09-data-quality.md)).

| The Owner column says | What to do |
|---|---|
| No active Yaqiz account matches the owner value | Correct the owner in Endpoint Central, or create the person's Yaqiz account with that e-mail address or user name. |
| The matching Yaqiz account cannot see *asset* | Give the person access to the asset, for example with **Give access…** on **Assets › All** ([Owners and members](../assets/04-owners-and-members.md)). |
| The connector's creator may not set owners of *asset* | The person who created the connector is inactive, or may not choose the owners of that asset. |
| Business owner comes from *connector* | Another connector set the business owner and keeps it. |

The connector gives its values back when the option is set to **Information only (Assigned user)**, when a record is
ignored or mapped to another asset (for the asset it left), when the computer's owner is empty in Endpoint Central, and
when the connector is deleted. The business owner it set is then cleared, and the default owner rules fill it like any
empty owner ([Default owners](../administration/11-default-owners.md)). The audit log records the business owners each
sync set and those the connector gave back.

Through the API the option is `owner_field_use`: `""` for information only, or `business_owner`. Records have
`owner_problem`, and `GET /api/v3/connectors/{id}/records/?owner_problem=true` lists those with a problem.

### What these connectors change on an asset

* The **Endpoint** card of the asset page shows the **MAC address** an inventory connector reports. It cannot be edited.
* **The operating system.** A value set by hand always wins. An inventory connector replaces an operating system that
  came from a scan or an upload; a scan does not overwrite one from an upload or an inventory connector ([Operating
  system and end of life](../assets/05-operating-system-and-end-of-life.md#where-the-operating-system-comes-from)).
* **Last seen** only moves forward.
* **The category** *(new in 1.1.28)*: when the connector changes the asset type or the operating system, the asset's
  category is worked out again, unless it was chosen by hand.
* **The owners** *(new in 1.1.28)*: when the type, the operating system or the category changes, the default owner
  rules give the asset the owners they match before the record's new findings are routed. Rules never change an owner
  set by hand or by a connector ([Default owners](../administration/11-default-owners.md)). Only Endpoint Central's
  **Business owner** option sets an owner itself ([above](#owner-from-endpoint-central-new-in-1128)).

## Discover, map and sync

1. On the connector's page, click **Discover** to list the records the tool exposes.
2. In the **Records** table, for each record click **Map to asset** (an existing asset), **Create asset** (an asset
   named after the record, in the organization you choose) or **Ignore**. **Remap** points a mapped record at another
   asset; the findings it already brought in stay where they are. *(new in 1.1.28)* An asset you create with **Create
   asset** gets its owners from the default owner rules, but no **Asset added** notification: only the assets a
   discovery creates are announced ([Notifications](04-notifications.md#asset-added-new-in-1128)).
3. Click **Sync** at the top to sync every mapped record now, or **Sync** in a record's row for that record only.

**Automatic mapping of hosts** *(new in 1.1.14)*. When the connector maps new records automatically and a record is one
host (Qualys VMDR, CrowdStrike, Microsoft Defender for Endpoint and other host-based connectors), Yaqiz first looks for
an asset of the record's name in the connector's default organization, as before. When there is none, it matches the
record by the IP addresses the tool states for the host (not its external or NAT addresses), then by its host name, as
**Many assets** matches hosts: an address of the asset inventory or of earlier uploads, an asset named after the
address, or an address in an asset's description, over the assets in any organization that the person who runs the
discovery may upload into (in a scheduled run, the connector's creator)
([How hosts are matched](../import/02-one-or-many-assets.md#how-hosts-are-matched)). Only one asset found this way
counts; otherwise the record is mapped by name, or to a new asset, as before. Give your servers their addresses with a
bulk change first, and new host records land on them
([Addresses, owners and applications](../assets/02-hierarchy-and-change-plans.md#addresses-owners-and-applications)).

Filter the records with **All**, **New**, **Mapped**, **Ignored** and **Missing**, or type in **Filter records**. The
**Findings** column shows how many findings the last report of the record had; **open** next to it opens the record's
open findings in Yaqiz. *(new in 1.1.28)* When the connector gives business owners, or a record has an owner problem,
the table also has the **Owner** column and the filter **Owner problems**
([Owner from Endpoint Central](#owner-from-endpoint-central-new-in-1128)). **Assets › Data quality** links to the
records left **New** (**Connector records left to map**) and to those with owner problems
([Data quality](../assets/09-data-quality.md)).

![Page of the Tenable Nessus connector Nessus (data center) with the buttons Test connection, Discover, Sync and Edit:
the Status card, the Records table with mapped, new and ignored records and their buttons Sync, Remap, Map to asset
and Create asset, and the Operations log](../user-guide/images/03-upstream-connector.png)

### How existing assets are found *(new in 1.1.23)*

Before a discovery creates an asset for a new record, it looks for an existing one in the target organization (the
default organization, or **Organization for servers** for the servers of an inventory connector). The first rule that
finds exactly one asset wins:

1. The asset with exactly the record's name.
2. The asset with the record's name in another letter case: `PC-01` and `pc-01` are one asset.
3. For asset inventory connectors, the asset with the serial number the record states. Placeholders such as "To be
   filled by O.E.M." and values shorter than 4 characters are ignored.
4. For connectors whose records are computers (vulnerability management, endpoint security, asset inventory), the
   short host name: `pc-01` finds `PC-01.example.local`, and the other way round. Two full names of different domains,
   such as `pc-01.example.com` and `pc-01.example.local`, are different computers.

Then come the address matching of hosts *(new in 1.1.14, above)* and, if nothing was found, a new asset.

When a rule finds more than one asset, the record stays **New** for you to map by hand, and the run's log says why:
"2 records stay New because more than one asset fits: map them by hand.", then for example "2 assets have its short
host name pc-004 (…)". Records that are already mapped keep their asset.

Creating an asset, automatically or with **Create asset**, never makes a second asset whose name differs only in
letter case. The **Create asset** dialog says so: "An asset named … is created in the organization below (an existing
asset of that name, in any letter case, is reused)." An asset of that name in another organization is refused, as an
exact name always was: "An asset named '…' already exists in organization '…'. Map the record to it explicitly or
rename it."

### When the license's asset limit is reached *(new in 1.1.23)*

A discovery stops creating assets when your license allows no more. Records that fit existing assets are still mapped;
the others stay **New**. The discovery itself succeeds, the connector turns to **Warning**, and its page says: "Your
license allows 500 assets and 500 are in use. Remove unused assets or ask your vendor for a larger license. 12 records
were not turned into assets and stay New: map them to existing assets, or raise the asset limit and discover again."
The **Operations log** adds "· 12 not created: asset limit reached (see the log)" to the run. Syncs of mapped records
carry on ([License](../administration/05-license.md)).

## Schedules

The **Sync schedule** is **Manual only**, **Every hour**, **Every 6 hours**, **Every 12 hours**, **Daily** (the
default) or **Weekly**. Yaqiz checks every 30 minutes which enabled connectors are due. A scheduled run discovers the
records first, maps new ones automatically when the connector does so, then syncs every mapped record. Automatic
mapping in a scheduled run maps only what the connector's creator could map by hand; other records stay **New**.
Scheduled syncs pause while Yaqiz is view only for lack of a valid license ([License](../administration/05-license.md)).

## What a sync does

* Each mapped record updates its own scan in the assessment "Connector - *name*" of its asset. The first record
  mapped to an asset keeps the scan named after the connector; another record on the same asset gets a scan named
  "*connector* - *record*".
* **The first sync of a record** creates its scan and closes nothing. Findings that Yaqiz already holds from uploads
  are not touched; duplicates between them are found as for any upload.
* **Every later sync** closes the findings that the tool no longer reports and reopens those that came back
  ([Updating a scan and closing fixed findings](../import/05-reimport.md)).
* Where the tool exports its own report (Rapid7, Tenable, Harbor, Nuclei, ZAP, Invicti …), the connector reads that
  report with the same parser as a file upload, so a sync and an upload give the same findings.
* *(new in 2.1.0)* When a collected report says itself that a finding is fixed, a false positive or not open, the sync
  closes it that way ([When the report says what is
  fixed](../import/05-reimport.md#when-the-report-says-what-is-fixed-new-in-210)).
* A record that the tool no longer lists becomes **Missing in the tool** and is not synced; its findings stay. The CISO
  Assistant and ManageEngine Vulnerability Manager Plus connectors keep such records, so the next sync closes their
  findings.
* **Short interruptions** *(new in 2.2.0)*: when a request gets no answer (a timeout, a connection that fails or breaks
  off) or the answer HTTP 429, 502, 503 or 504, most connectors send it again after 1 second and, if need be, once more
  after another 3 seconds. When the tool says how long to wait (`Retry-After` with a 429 or 503), Yaqiz waits that long,
  but at most 30 seconds, and 40 seconds for one request in all. Refused credentials, an untrusted certificate and a
  blocked address are not tried again. If the last try fails too, the record fails: its findings stay as they are, and
  the next sync tries again. Some connectors keep pauses of their own for a busy tool, such as those for AWS, Google
  Cloud, Microsoft Defender for Cloud, Invicti, Prisma Cloud Compute, Aqua and Veracode. The connectors for S3 buckets
  and CI artifacts send each request once.
* Connectors of tools that report a host's operating system set it on the asset *(new in 1.1.13)*: Tenable Nessus and
  Security Center, Qualys VMDR, Rapid7 InsightVM, Greenbone / OpenVAS, Microsoft Defender for Endpoint and CrowdStrike
  Falcon Spotlight, and report files of those formats
  ([Operating system and end of life](../assets/05-operating-system-and-end-of-life.md)). Like an uploaded scan, they
  never replace a value set by hand, nor *(new in 1.1.23)* one from an upload or an inventory connector
  ([Where the operating system comes from](../assets/05-operating-system-and-end-of-life.md#where-the-operating-system-comes-from)).
* *(new in 1.1.24)* New findings get an owner by their category, as in any upload, such as the asset's **Server
  owner** or **Application owner**
  ([Vulnerability routing](../administration/10-vulnerability-routing.md#when-routing-runs)). *(changed in 1.1.28)* By
  default **Database** findings go to the **Database owner**. An owner gets a finding only when it can see it; when
  nobody can take it, the finding has **No owner**. Before the findings of a record are routed, the default owner rules
  give its asset the owners they match: a new asset, and an asset whose type or operating system the sync changed.
* *(new in 1.1.28)* Findings of code and dependency scanners, the formats of the categories SAST, SCA, Secrets, IaC and
  Container in [Report formats](../tools/01-report-formats.md#categories) (Checkmarx One, Snyk, Semgrep, Black Duck,
  Harbor …), are **Application** findings, even when they name a product such as a database driver. By default they go
  to the **Application owner** ([Categories](../findings/01-introduction.md#categories)).
* **Endpoints and servers** *(new in 1.1.15)*: Microsoft Defender for Endpoint and CrowdStrike Falcon Spotlight say
  what kind of device each record is. **Create asset** and automatic mapping create it as an **Endpoint**
  (workstations, laptops, desktops, macOS, mobile devices) or a **Server** (Windows Server, Linux, CrowdStrike's Server
  and Domain Controller), and a sync fills in the type of a mapped asset that has none. A type already set, by hand or
  otherwise, is never changed; devices mapped before 1.1.15 get their type at their next sync. The same connectors set
  the asset's **Last seen** to the time the tool last saw the device; every other connector sets it to the time of the
  sync ([Endpoints](../assets/08-endpoints.md#how-endpoints-get-into-yaqiz)).
* **Applications on a server** *(new in 1.1.14)*: when a record is mapped to a server that has applications, each
  finding goes on to the application whose port, host name or URL path it was found on, into the assessment "Connector -
  *name*" on that application, with a scan named like the server's. Findings without a service (missing patches, the
  operating system, installed software) stay on the server. An application that got findings from an earlier sync and
  none this time gets an empty scan update, which closes them. When two applications cannot be told apart, the findings
  stay on the server and the operations log says so ("Payroll API and Timesheets share the port 8443 and cannot be told
  apart: …"), with the connector in **Warning** ([Applications on a
  server](../import/02-one-or-many-assets.md#applications-on-a-server)).
* Each sync appears in the scan's **Upload history** as an **Update** by "system"
  ([Scan history](../import/06-import-history.md)).

## State and failures

The **Status** card and the list show the connector's state: **Healthy**, **Warning** (some records failed, a file was
not read or, *(new in 1.1.23)* the license's asset limit left records unmapped), **Error** (discovery failed),
**Never run** or **Disabled**. The **Operations log** keeps the last 50 discover and sync runs; click a run for its
counts and log. When records fail, the **Connector failure** notification "Connector … had N failing records" goes to
those who subscribed to it ([Notifications](04-notifications.md)).

*(changed in 1.1.28)* The summary of a run, in the **Operations log** and in the message after **Discover** or
**Sync** ("Discovery finished", "Sync finished"), says what the run did for assets and owners:

* A discovery, for example "24 records found, 6 new · 1 fit more than one asset (see the log) · 5 assets created (2
  without an owner) · 1 record left to map". **without an owner**: no default owner rule gave the new asset any of its
  four owners, so set them yourself ([Owners and members](../assets/04-owners-and-members.md)). **left to map**: the
  records still **New**, whatever the reason. *(new in 1.1.23)* When the license is full: "· 12 not created: asset
  limit reached (see the log)".
* A sync, for example "24 records synced · 1 record left to map · 3 owner values not applied (see Owner problems) · 12
  findings created · 4 closed · 0 reactivated". **owner values not applied** appears for a connector that gives
  business owners and counts the records with an owner problem. **findings created** read "created" until 1.1.26. An
  asset inventory connector also says how many assets it updated and, for Endpoint Central, how many software
  installations it read.

Through the API, the run statistics are `assets_created`, `assets_created_without_owner`, `records_unmapped` and
`owner_values_not_applied`; `created` stays the number of findings created.

To stop a connector, turn off **Enabled**. **Delete** removes the connector with its records and history; the assets
and findings it brought in are kept. A connector of a type that Yaqiz no longer offers stays in the list as
**Disabled**, with the reason; its findings stay until you delete them.

## Related

* [API connectors](../tools/02-api-connectors.md)
* [Introduction to connectors](01-introduction.md)
* [Scan history](../import/06-import-history.md)
* [Troubleshooting connectors](../support/05-troubleshooting.md#connectors-tickets-email-and-advisories)
