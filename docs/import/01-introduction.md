# Introduction to uploading

[Documentation](../README.md) › [Upload Data](README.md)

An upload brings the findings of a scan report into Yaqiz. This page lists the ways findings get in, where they land in
the inventory, and what Yaqiz does with every finding on the way: deduplication, enrichment, priority, SLA and owner
*(new in 1.1.24)*. To upload your first report, see [One asset or many assets](02-one-or-many-assets.md). To pull
findings from a tool on a schedule, see [Introduction to connectors](../connectors/01-introduction.md).

## Ways findings get in

| Way in | Use it for | See |
|---|---|---|
| **Upload scan** | One report for one asset | [One asset or many](02-one-or-many-assets.md) |
| **Many assets** | One report of many servers | [Many assets](02-one-or-many-assets.md#many-assets) |
| **Generic findings file** | Pentests and audits in Excel, Word, CSV | [Spreadsheets](03-spreadsheets-and-word.md) |
| **Custom formats** | An in-house CSV, JSON, XML or Excel *(new in 2.2.0)* format | [Custom formats](04-universal-parser.md) |
| **Update scan** | A newer report of the same scan, to close what was fixed | [Updating a scan](05-reimport.md) |
| Connectors | Tool APIs and report files | [Scanner connectors](../connectors/02-scanner-connectors.md) |
| CI/CD | Pipelines that send a report after each build | [CI/CD pipelines](../automation/02-ci-cd.md) |
| **New Finding** | One finding from a review | [Creating findings by hand](../findings/05-creating-findings.md) |

Every scanner whose reports Yaqiz reads is listed in [Report formats](../tools/01-report-formats.md). All the ways in
use the same upload, so a finding is treated the same whether it was uploaded on the page, pulled by a connector or sent
by a pipeline.

## Where findings land

Findings live in a hierarchy: **Organization › Asset › Assessment › Scan › Finding**. Each upload creates a new scan
or updates an existing one. A scan holds the findings of one scanner's report and keeps the history of every upload
into it ([Assessments and scans](../assets/03-engagements-and-tests.md)).

* **Into an assessment you choose**: a new scan in that assessment.
* **By name**, with **Create the organization, asset and assessment if they do not exist** checked: Yaqiz creates
  what is missing, then a new scan. A new assessment has the type Pipeline and the status In progress. *(new in
  1.1.28)* A new asset gets its owners from the default owner rules before its findings are routed
  ([Default owners](../administration/11-default-owners.md)).
* **From Upload scan on an asset page**: the asset's assessment "CI/CD Pipeline", unless you type another name.
* **With Many assets**: on each matched asset, the assessment you name (created where it is missing) and a new scan.
  A finding found on an application of a server, told apart by its port, host name or URL path, goes to that
  application *(new in 1.1.14)* ([Applications on a server](02-one-or-many-assets.md#applications-on-a-server)).
* **With Update scan**: no new scan. The findings of the chosen scan are updated.
* **From a connector**: the assessment "Connector - *name*" on each mapped asset, and one scan per record. A server's
  findings go on to its applications the same way *(new in 1.1.14)*.

A scan is called after its scanner unless you enter a **Scan title**. Names of organizations, assets and assessments
match in any letter case: "web shop" finds the asset "Web Shop".

## What happens on upload

Yaqiz reads the report as a report of the chosen scanner and then, for every finding:

1. **Filters**: findings below the **Minimum severity** are skipped.
2. **Creates the finding** with its locations (URLs, hosts, files, packages). New locations are added to the asset. A
   finding that the report itself marks as fixed or as a false positive comes in closed; a spreadsheet says so in its
   **Status** column *(new in 2.1.0)*, a custom format with its **Status values** *(new in 2.2.0)*.
3. **Sets the SLA** due date from the asset's SLA configuration, and the **priority**, **risk** and **risk score**
   from its risk model and business context
   ([SLAs and prioritization](../administration/03-slas-and-prioritization.md)).
   * *(new in 2.2.0)* The finding's **Reachability**, a factor of the risk model, is filled in from the report when the
     scanner says whether the vulnerable code can be reached (Snyk, Semgrep Supply Chain, Black Duck, govulncheck), else
     from a tag such as `reachable`, `unreachable` or `reachability:runtime`. A finding without either counts as
     potentially reachable on an asset marked **Internet accessible**, and stays unknown on every other
     ([Reachability](../administration/03-slas-and-prioritization.md#reachability)). Before 2.2.0 an upload left it
     unknown. A scan update does not change it on the findings that are there already.
   * *(new in 2.2.2)* When an approved control of the asset covers all vulnerabilities of the finding, the finding gets
     the lower risk at once, before playbooks run and tickets are opened ([Controls](../findings/09-controls.md)).
4. **Gives it an owner** by its category *(new in 1.1.24)*, as **Settings › Risk & matching › Vulnerability routing**
   says. By default, **Application** and **Web** findings go to the asset's **Application owner**, *(changed in
   1.1.28)* **Database** findings to its **Database owner** (while nobody can take them, to the team called **Database
   team**), and the other categories, **Software** included, to its **Server owner**
   ([Vulnerability routing](../administration/10-vulnerability-routing.md#when-routing-runs),
   [Categories](../findings/01-introduction.md#categories)). A playbook that sets an owner runs after the upload and
   wins.
   * *(changed in 1.1.28)* An owner or a team gets the finding only when it can see it. When nobody can take it and the
     route has no usable **If nobody can take it** team, the finding has **No owner**.
   * *(new in 1.1.28)* The asset's owners are settled first: the default owner rules give their owners to an asset the
     upload creates, and to an asset whose operating system the report changes
     ([Default owners](../administration/11-default-owners.md)).
   * *(new in 1.1.28)* Findings of code and dependency scanners, the scanners of the categories SAST, SCA, Secrets,
     IaC and Container ([Report formats](../tools/01-report-formats.md#categories)), are **Application** findings even
     when they name a product: "redis-py" or "sqlite-jdbc" in a dependency scan is a library of your application, not
     a database server. Operating-system advisories stay **Windows OS** or **Unix / Linux OS**.
5. **Enriches** it: when Yaqiz already knows a CVE of the finding, its EPSS score and whether it is known to be
   exploited (CISA KEV) are added at once. The daily enrichment updates them later.
6. **Checks for duplicates** against the findings of the same asset that are not fixed: those of the same scanner and,
   where the match rules allow it, those of other scanners. A duplicate is linked to its original and does
   not count as open work ([Duplicates and deduplication](../findings/03-duplicates.md)).
7. **Closes old findings** when you asked for it: the findings of earlier uploads that the report no longer lists
   ([Updating a scan and closing fixed findings](05-reimport.md)).

After the upload, Yaqiz also:

* bundles findings when you chose **Bundle findings by**, unless **Bundles** is turned off under
  **Settings › System settings**;
* sets the asset's **operating system** when the report states one for its host *(new in 1.1.13)*. Nessus and
  Tenable, Qualys, Rapid7 InsightVM, OpenVAS / Greenbone, Microsoft Defender for Endpoint and CrowdStrike Spotlight
  reports do. A value set by hand is never replaced, nor *(new in 1.1.23)* one from an upload or an inventory connector
  ([Operating system and end of life](../assets/05-operating-system-and-end-of-life.md#where-the-operating-system-comes-from)).
  *(new in 1.1.28)* The asset's category follows a new operating system, unless it was chosen by hand;
* works out the asset's end-of-life state again *(new in 1.1.13)*, its grade and its **Last scanned** date;
* starts the playbooks that react to new findings or finished uploads
  ([Playbooks](../automation/01-triage-rules.md));
* sends the **Scan uploaded** notification and, *(new in 1.1.28)* for the assets the upload created, **Asset added**
  ([Notifications](../connectors/04-notifications.md#asset-added-new-in-1128));
* pushes new findings to an issue tracker when a mapping pushes automatically
  ([Issue trackers](../connectors/03-issue-trackers.md)).

The result of an upload shows how many findings were **Created**, **Closed**, **Reopened** and **Untouched**, by
severity, and how many were duplicates of existing findings. *(new in 2.1.0)* **Preview changes** shows the same numbers
before you upload, and saves nothing ([Preview changes](02-one-or-many-assets.md#preview-changes-new-in-210)).

## Permissions

To upload you need the permission "Upload scans and update scans" on the asset. The roles Analyst, Maintainer, Owner
and Uploader have it. To create a missing organization, asset or assessment during an upload, you also need the
matching "add" permission. A refused upload says what is missing
([Users, groups and roles](../administration/01-users-groups-roles.md)).

*(new in 1.1.21)* If you hold the permission nowhere, **Intake › Upload scan** is not in your menu, and the page,
opened by its address, says "You need the `upload.scan` permission to upload scan reports." (*changed in 2.0.0*:
`import.scan` before). The **Upload scan** and **Update scan** buttons are shown only to those who may upload.

Without a valid license Yaqiz is view only ([View only](../administration/05-license.md#view-only)): nobody can upload,
through the pages or the API, administrators included. *(new in 1.1.21)* **Upload scan** then says "Yaqiz is view only
until a valid license is installed, so nobody can upload scan reports."

## Size limits

* The largest report the server accepts is set by the administrator with `YQ_MAX_UPLOAD_MB` (200 MB by default). The
  same limit applies to the files that connectors download.
* Reports larger than 8 MB are always uploaded in the background, so that one large upload cannot hold up the web
  server, and **Many assets** checks their matches in the background *(new in 1.1.14)*. The administrator can change
  this limit with `YQ_SYNC_IMPORT_MB`
  ([Run in background and the 8 MB limit](02-one-or-many-assets.md#run-in-background-and-the-8-mb-limit)).
  *(new in 2.1.0)* **Preview changes** works for reports up to this limit.

## Related

* [One asset or many assets](02-one-or-many-assets.md)
* [Excel, Word and CSV findings](03-spreadsheets-and-word.md)
* [Scan history](06-import-history.md)
* [Introduction to connectors](../connectors/01-introduction.md)
* [Report formats](../tools/01-report-formats.md)
