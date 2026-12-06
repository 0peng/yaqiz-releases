# Scanner connectors

[Documentation](../README.md) › [Connectors](README.md)

Scanner connectors pull findings into Yaqiz on a schedule, from a tool's API or from the report files a tool writes.
This page covers **Connect › Upstream**: the tool catalog, adding an API connector, collecting report files from web
servers, shared folders, S3 buckets and CI systems, mapping records, schedules, and what each sync does, the first one
included. For how connectors work in general, see [Introduction to connectors](01-introduction.md). Every connector
and the settings it needs are listed in [API connectors](../tools/02-api-connectors.md).

## The Upstream page

**Connect › Upstream** has two parts:

* **Configured connectors**: your connectors with their **State**, **Records** (mapped of discovered), **Last
  discover**, **Last sync**, **Schedule** and an **Enabled** switch. A report-file connector shows the tool whose
  files it collects, for example "Trivy · Web server (URL)". The row menu offers **Discover records**, **Sync now**,
  **Edit** and **Delete**.
* **Tool catalog**: one card per tool whose reports Yaqiz imports: 143 tools, 47 API connectors and 7 ways to collect
  report files. Choose a group in the list, or type a tool's name, another name of its format, or a group into
  **Search tools or groups**. A card shows the file types, the API connectors of the tool and how many connectors are
  configured for it. It offers **Connect to the API** (cards marked **API**) and **Collect report files**.

![Tool catalog on the Upstream page: 143 tools, 47 API connectors and 7 ways to collect report files, with the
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
   default), each new record is mapped to the asset of the same name in that organization, or to a new asset there.
   You need the permission to add assets in that organization.
6. Click **Add connector**. The connector's page opens.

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
* **CI artifacts**: GitLab and Azure DevOps read the latest successful run, Jenkins the last successful or unstable
  build, GitHub the newest artifact that has not expired. Many scanners end with an error when they find something,
  which fails the job; let the scanner end without an error in the job that writes the report.
* **Report from URL**: enter the **Authorization header name** and **Header value** only if the web server needs a
  sign-in. The header is sent to that server only. A user name or password inside a URL is refused.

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

![Page of the Tenable Nessus connector Nessus (data center): the Status card, and the Records table with mapped, new
and ignored records and their buttons Sync, Remap, Map to asset and Create
asset](../user-guide/images/03-upstream-connector.png)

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
  Assistant and ManageEngine connectors keep such records, so the next sync closes their findings.
* Connectors of tools that report a host's operating system set it on the asset *(new in 1.1.13)*: Tenable Nessus
  and Security Center, Qualys VMDR, Rapid7 InsightVM, Greenbone / OpenVAS, Microsoft Defender for Endpoint and
  CrowdStrike Falcon Spotlight, and report files of those formats
  ([Operating system and end of life](../assets/05-operating-system-and-end-of-life.md)).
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

The **Status** card and the list show the connector's state: **Healthy**, **Warning** (some records failed or a file
was not imported), **Error** (discovery failed), **Never run** or **Disabled**. The **Operations log** keeps the last
50 discover and sync runs; click a run for its counts and log. When records fail, the **Connector failure**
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
