# Scanner connectors

[Documentation](../README.md) › [Connectors](README.md)

Scanner connectors pull findings into Yaqiz on a schedule, from a tool's API or from the report files a tool writes.
This page covers **Connect › Upstream**: the tool catalog, adding an API connector, testing the connection *(new in
1.1.23)*, collecting report files from web servers, shared folders, S3 buckets and CI systems, the asset inventory
connectors for ManageEngine *(new in 1.1.23)*, mapping records and how existing assets are found, schedules, and what
each sync does, the first one included. For how connectors work in general, see [Introduction to
connectors](01-introduction.md). Every connector and the settings it needs are listed in [API
connectors](../tools/02-api-connectors.md).

## The Upstream page

**Connect › Upstream** ("Pull findings and assets straight from your tools' APIs instead of uploading files.") has two
parts:

* **Configured connectors**: your connectors with their **State**, **Records** (mapped of discovered), **Last
  discover**, **Last sync**, **Schedule** and an **Enabled** switch. A report-file connector shows the tool whose
  files it collects, for example "Trivy · Web server (URL)". The row menu offers **Discover records**, **Sync now**,
  **Edit** and **Delete**.
* **Tool catalog**: one card per tool whose reports Yaqiz imports: 143 tools, 49 API connectors and 7 ways to collect
  report files. Choose a group in the list, or type a tool's name, another name of its format, or a group into
  **Search tools or groups**. A card shows the file types, the API connectors of the tool and how many connectors are
  configured for it. It offers **Connect to the API** (cards marked **API**) and **Collect report files**.
  *(new in 1.1.23)* The group **Asset inventory** holds the cards **ManageEngine ServiceDesk Plus** and **ManageEngine
  Endpoint Central** ([below](#asset-inventory-connectors-new-in-1123)).

*(new in 1.1.23)* The **Upstream connectors** numbers of the Home **Snapshot** open this list narrowed to the enabled
connectors, or to those whose last run failed. The list then says so, for example "Showing enabled connectors in state
"error".", and **Show all** shows every connector again.

*(new in 1.1.21)* While Yaqiz is view only for lack of a valid license, the page says "Yaqiz is view only until a valid
license is installed: you can view this configuration, but nobody can change it. An administrator installs one under
Settings › License." The **Enabled** switches are greyed out, and the row menus, the buttons of the catalog cards and
the buttons of the connector's page are not shown ([View only](../administration/05-license.md#view-only)).

![Tool catalog on the Upstream page: 143 tools, 49 API connectors and 7 ways to collect report files, with the
group Vulnerability management showing cards such as Qualys VMDR, OpenVAS / Greenbone and Wazuh, each with Connect to
the API and Collect report files](../user-guide/images/03-upstream-catalog.png)

## Add an API connector

1. On **Connect › Upstream**, find the tool in the **Tool catalog** and click **Connect to the API**. When Yaqiz has
   more than one connector for the tool, choose the product you use.
2. Enter a unique **Name**, for example `Nessus (data center)`. Synced findings land in the engagement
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

Every upstream connector has a **Test connection** button:

* at the bottom of the add and edit form: "Sign in with these settings and show what the connector would find.
  Nothing is saved." In the edit form, secrets you leave empty are taken from the saved connector, unless you changed
  the server address to another server.
* at the top of the connector's page: "Sign in with the saved settings and show what the connector would find.
  Nothing is changed."

The test signs in and lists what the connector would find. It imports nothing, creates no records and no assets, and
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
| Could not connect to *host*: check the server URL and port, that the server is running, and that no firewall or proxy stops Yaqiz from reaching it. | Nothing answered at that address |
| *host* did not answer within 60 seconds: check the server URL and port, and that Yaqiz can reach it. | The server is too slow, or a firewall drops the traffic |
| The TLS certificate of *host* is not trusted. Put the CA certificate into deploy/ca/ (recommended), or turn off certificate verification for this connector. | The server's certificate is signed by a CA that Yaqiz does not know ([Certificates](../support/05-troubleshooting.md#certificates)) |
| Sign-in refused: *host* answered HTTP 401 Unauthorized. Check the credentials and that the account may use the API. | Wrong credentials (401), or the account may not use the API (403 Forbidden) |
| *host* answered 404 Not Found for *path*: check the server URL, and that it is the product this connector is for (another product, or an older version, has no such API). | The address points to another product, or to a version without this API |
| Yaqiz did not connect: Requests to 192.0.2.15 are not allowed: it is an internal address. A superuser can allow it under Settings › System Settings › Outbound connections. | The outbound rules block the address ([Outbound connections](../administration/07-system-settings.md#outbound-connections)) |

More causes and fixes are in
[Troubleshooting](../support/05-troubleshooting.md#connectors-tickets-email-and-advisories).

## Collect report files

Report-file connectors fetch the files that a scanner or a pipeline writes, and read them with the parser of the
chosen **Report format**, any of the formats Yaqiz imports ([Report formats](../tools/01-report-formats.md)). Use them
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

Each sync imports the newest file of each line again. Findings no longer in the file are closed, as a re-upload would
close them, but a file that lists no findings closes nothing unless Yaqiz recognises it as an empty report of its
format. A wrong file, a sign-in page instead of the report, or a file larger than the upload limit is not imported:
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

ServiceDesk Plus was only in **Connect › Downstream**, for tickets. Its asset inventory (CMDB) now comes in through
Upstream, on premises or in the cloud. Tickets still go through Downstream: the card says "Tickets for findings in
ServiceDesk Plus are set up in Downstream." with a link, **Open Downstream**.

* **Bring in** chooses what becomes an asset: **Computers: workstations, laptops, desktops and tablets (as
  endpoints)** and **Servers and virtual machines (as servers)**. Other assets, such as monitors and printers, are
  skipped unless you name their product types in **Also bring in these product types**.
* **Skip assets in these states** (by default `Disposed, Retired`): a computer that moves to one of these states
  becomes a **Missing** record, and its Yaqiz asset is kept.
* **Organization for servers**: new server assets go to this organization; empty means the default organization.
  With automatic mapping on, you need the permission to add assets there too.
* It imports no findings, so its form has no **Minimum severity** and its **Records** table no **Findings** column.
  Each sync fills in the asset's assigned user, department, model, serial number (or asset tag), IP and MAC addresses,
  and when the asset was last seen. The values from ServiceDesk Plus replace those in Yaqiz; the asset type is set
  only when the asset has none.

Test connection counts what would come in, for example "Signed in. 9 assets in ServiceDesk Plus: 4 computers, 2 servers
to bring in; 2 of other types (monitors, printers ...) and 1 disposed or in another skipped state skipped. First 5: …".
"No asset would be brought in: check Bring in and the skipped states." means your choices leave nothing to bring in.

### ManageEngine Endpoint Central

Endpoint Central has its own card (search also finds it as Desktop Central or UEM). It signs in like ManageEngine
Vulnerability Manager Plus. **Bring in** has three choices, all ticked by default:

* **Computer details: operating system, addresses, user, last contact**: the operating system, IP and MAC addresses,
  the user, serial number and model. The user, serial number and model are filled in only when the asset has none.
* **Installed software (Inventory › Software)**: the computer's software goes into the software inventory of the
  asset's organization, with the source **Connector**. Software that Endpoint Central no longer lists is removed from
  the asset at the next sync; an empty list removes nothing
  ([Software inventory](../assets/07-software-inventory.md)).
* **Open vulnerabilities as findings (Vulnerability Manager Plus add-on, build 11.3.2430.01 or later)**: imported as
  ManageEngine Vulnerability Manager Plus findings.

Test connection counts the computers, for example "Signed in. 120 computers in Endpoint Central: 104 workstations and
other computers, 16 servers. First 5: …", and says whether the installed software and the vulnerabilities can be
read.

### What these connectors change on an asset

* The **Endpoint** card of the asset page shows the **MAC address** an inventory connector reports. It cannot be edited.
* **The operating system.** A value set by hand always wins. An inventory connector replaces an operating system that
  came from a scan or an upload; a scan does not overwrite one from an upload or an inventory connector ([Operating
  system and end of life](../assets/05-operating-system-and-end-of-life.md#where-the-operating-system-comes-from)).
* **Last seen** only moves forward.

## Discover, map and sync

1. On the connector's page, click **Discover** to list the records the tool exposes.
2. In the **Records** table, for each record click **Map to asset** (an existing asset), **Create asset** (an asset
   named after the record, in the organization you choose) or **Ignore**. **Remap** points a mapped record at another
   asset; the findings it already imported stay where they are.
3. Click **Sync** at the top to import every mapped record now, or **Sync** in a record's row for that record only.

**Automatic mapping of hosts** *(new in 1.1.14)*. When the connector maps new records automatically and a record is one
host (Qualys VMDR, CrowdStrike, Microsoft Defender for Endpoint and other host-based connectors), Yaqiz first looks for
an asset of the record's name in the connector's default organization, as before. When there is none, it matches the
record by the IP addresses the tool states for the host (not its external or NAT addresses), then by its host name, as
**Many assets** matches hosts: an address of the asset inventory or of earlier imports, an asset named after the
address, or an address in an asset's description, over the assets in any organization that the person who runs the
discovery may import into (in a scheduled run, the connector's creator)
([How hosts are matched](../import/02-one-or-many-assets.md#how-hosts-are-matched)). Only one asset found this way
counts; otherwise the record is mapped by name, or to a new asset, as before. Give your servers their addresses with a
change plan first, and new host records land on them
([Addresses, owners and applications](../assets/02-hierarchy-and-change-plans.md#addresses-owners-and-applications)).

Filter the records with **All**, **New**, **Mapped**, **Ignored** and **Missing**, or type in **Filter records**. The
**Findings** column shows how many findings the last report of the record had; **open** next to it opens the record's
open findings in Yaqiz.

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

* Each mapped record is re-imported into its own test in the engagement "Connector - *name*" of its asset. The first
  record mapped to an asset keeps the test named after the connector; another record on the same asset gets a test
  named "*connector* - *record*".
* **The first sync of a record** creates its test and closes nothing. Findings that Yaqiz already holds from uploads
  are not touched; duplicates between them are found as for any import.
* **Every later sync** closes the findings that the tool no longer reports and reopens those that came back
  ([Re-imports and closing fixed findings](../import/05-reimport.md)).
* Where the tool exports its own report (Rapid7, Tenable, Harbor, Nuclei, ZAP, Invicti …), the connector reads that
  report with the same parser as a file upload, so a sync and an upload give the same findings.
* A record that the tool no longer lists becomes **Missing upstream** and is not synced; its findings stay. The CISO
  Assistant and ManageEngine Vulnerability Manager Plus connectors keep such records, so the next sync closes their
  findings.
* Connectors of tools that report a host's operating system set it on the asset *(new in 1.1.13)*: Tenable Nessus
  and Security Center, Qualys VMDR, Rapid7 InsightVM, Greenbone / OpenVAS, Microsoft Defender for Endpoint and
  CrowdStrike Falcon Spotlight, and report files of those formats
  ([Operating system and end of life](../assets/05-operating-system-and-end-of-life.md)). Like an uploaded scan, they
  never replace a value set by hand, nor *(new in 1.1.23)* one from an upload or an inventory connector
  ([Where the operating system comes from](../assets/05-operating-system-and-end-of-life.md#where-the-operating-system-comes-from)).
* *(new in 1.1.24)* New findings get an owner by their category, as in any import, such as the asset's **Server
  owner** or **Application owner**
  ([Vulnerability routing](../administration/10-vulnerability-routing.md#when-routing-runs)).
* **Endpoints and servers** *(new in 1.1.15)*: Microsoft Defender for Endpoint and CrowdStrike Falcon Spotlight say
  what kind of device each record is. **Create asset** and automatic mapping create it as an **Endpoint**
  (workstations, laptops, desktops, macOS, mobile devices) or a **Server** (Windows Server, Linux, CrowdStrike's Server
  and Domain Controller), and a sync fills in the type of a mapped asset that has none. A type already set, by hand or
  otherwise, is never changed; devices mapped before 1.1.15 get their type at their next sync. The same connectors set
  the asset's **Last seen** to the time the tool last saw the device; every other connector sets it to the time of the
  sync ([Endpoints](../assets/08-endpoints.md#how-endpoints-get-into-yaqiz)).
* **Applications on a server** *(new in 1.1.14)*: when a record is mapped to a server that has applications, each
  finding goes on to the application whose port, host name or URL path it was found on, into the engagement
  "Connector - *name*" on that application, with a test named like the server's. Findings without a service (missing
  patches, the operating system, installed software) stay on the server. An application that got findings from an
  earlier sync and none this time is re-imported empty, which closes them. When two applications cannot be told apart,
  the findings stay on the server and the operations log says so ("Payroll API and Timesheets share the port 8443 and
  cannot be told apart: …"), with the connector in **Warning**
  ([Applications on a server](../import/02-one-or-many-assets.md#applications-on-a-server)).
* Each sync appears in the test's import history as a re-import by "system"
  ([Import History](../import/06-import-history.md)).

## State and failures

The **Status** card and the list show the connector's state: **Healthy**, **Warning** (some records failed, a file was
not imported or, *(new in 1.1.23)* the license's asset limit left records unmapped), **Error** (discovery failed),
**Never run** or **Disabled**. The **Operations log** keeps the last 50 discover and sync runs; click a run for its
counts and log. *(new in 1.1.23)* A discovery that left records **New** says how many: "· 3 left to map by hand (see the
log)" or "· 12 not created: asset limit reached (see the log)". When records fail, the **Connector failure**
notification "Connector … had N failing records" goes to those who subscribed to it
([Notifications](04-notifications.md)).

To stop a connector, turn off **Enabled**. **Delete** removes the connector with its records and history; the assets
and findings it imported are kept. A connector of a type that Yaqiz no longer offers stays in the list as
**Disabled**, with the reason; its findings stay until you delete them.

## Related

* [API connectors](../tools/02-api-connectors.md)
* [Introduction to connectors](01-introduction.md)
* [Import History](../import/06-import-history.md)
* [Troubleshooting connectors](../support/05-troubleshooting.md#connectors-tickets-email-and-advisories)
