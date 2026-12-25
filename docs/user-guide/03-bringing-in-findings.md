# 3. Bringing in findings

Yaqiz collects findings from scanner reports you upload, from spreadsheets and Word reports, from tools it pulls from on
a schedule, and from your CI/CD pipelines. A report that covers many servers goes in with one upload, and each server's
findings land on its own asset; a penetration test or audit spreadsheet can name each finding's asset in an **Asset**
column. Every upload is deduplicated against what is already there and prioritized as it arrives, and an update of the
same scan closes what was fixed and adds what is new.

In this chapter:

* [Before you start](#before-you-start)
* [Upload a scan report](#upload-a-scan-report)
* [One upload for many assets](#one-upload-for-many-assets)
* [Name each finding's asset in an Asset column](#name-each-findings-asset-in-an-asset-column)
* [Supported scanners](#supported-scanners)
* [Generic findings file (CSV, Excel, Word, JSON)](#generic-findings-file-csv-excel-word-json)
* [Custom formats](#custom-formats)
* [Update a scan](#update-a-scan)
* [Scan history](#scan-history)
* [Connected tools](#connected-tools)
* [Set up the CISO Assistant connector](#set-up-the-ciso-assistant-connector)
* [Collect report files](#collect-report-files)
* [Removed connector types](#removed-connector-types)
* [Send results from CI/CD](#send-results-from-cicd)
* [Add a single finding by hand](#add-a-single-finding-by-hand)

## Before you start

Findings live in a hierarchy: **Organization › Asset › Assessment › Scan › Finding**, and each upload creates or
updates one *scan* ([chapter 2](02-inventory.md#the-data-model)). You need the permission "Upload scans and update
scans" on the asset (the roles Analyst, Maintainer, Owner and Uploader have it), plus the matching "add"
permissions to create a missing organization, asset or assessment during an upload. Ask your administrator if an
upload is refused ([who can see what](02-inventory.md#members-and-roles-who-can-see-what)). *(Changed in 1.1.21)*
Without the upload permission, **Intake › Upload scan** is not in your menu, and the page itself says
"You need the `upload.scan` permission to upload scan reports."

## Upload a scan report

1. Go to **Intake › Upload scan**. You can also click **Upload scan** on an asset or assessment page, which
   fills in the destination for you.
2. Under **1. Scan report**, open **Scan type** and type part of the tool name or file extension. The list is grouped
   by category and shows the file types each format expects; a box below the picker describes the chosen format.
3. Drop the report onto the upload box, or click **Choose a file**. If the extension does not match the scan type,
   a warning says the file "may not parse".
4. Under **2. Destination**, keep **New scan** selected ("Create a new scan with these findings"), then either:
   - **Choose an assessment** and pick an existing **Assessment**, or
   - **By name**: type the **Organization**, **Asset** and **Assessment**. Leave **Create the organization, asset and
     assessment if they do not exist** checked to create what is missing; otherwise the upload fails when any of them
     is missing. An assessment created this way has the type Pipeline and the status In progress.
5. Optionally enter a **Scan title** (it defaults to the scan type).
6. Under **3. Options**, adjust what you need (see the table below), then click **Upload scan**. *(new in 2.1.0)* To see
   first what the report would do, click **Preview changes** (see **Preview first** below).

For a report that covers many servers, choose **Many assets** under **2. Destination** instead; see
[One upload for many assets](#one-upload-for-many-assets).

![Upload scan page with Generic findings file chosen and its template links, the destinations New scan, Update scan and Many assets, and the pipeline command](images/03-add-findings.png)

| Option | What it does |
|---|---|
| **Scan date** | Discovery date of the new findings. Defaults to the date in the report, or today. |
| **Minimum severity** | Findings below this severity are skipped. |
| **Open**, **Confirmed** | **Not specified** keeps what the report says (by default new findings are open and not confirmed); **Yes** or **No** overrides it. A finding that the report calls fixed or a false positive stays closed all the same. |
| **Tags** | Tags for the scan. Tick **Also tag findings** or **Also tag locations / endpoints** to copy them. |
| **Close old findings** | Closes findings from earlier uploads of the same scanner in this assessment that are not in this report. **Across the whole asset** looks in every assessment of the asset. |
| **Build, bundles and environment** | Click to expand: **Bundle findings by** (creates [bundles](04-working-with-findings.md#bundles)), **Environment** (default Development), **Service** (when several applications share one asset; matching and closing then stay within that service), **Version**, **Branch**, **Commit**, **Build ID**. *(Changed in 1.1.26)* While **Bundles** is turned off under **Settings › System settings**, **Bundle findings by** is not offered and the section is called **Build and environment**. |

**Preview first** *(new in 2.1.0)*. **Preview changes**, above the upload button, shows what a report would do, for a
new scan and for a scan update. The card **Import preview** (**Update preview** for an update) counts the findings that
would be **Created**, **Closed**, **Reopened** and left **Untouched**; nothing is saved. It takes reports up to 8 MB. No
card appears when the report is larger, or when the upload itself would be refused, for example because the file is not
a report of the chosen scanner ([Preview changes](../import/02-one-or-many-assets.md#preview-changes-new-in-210)).

**The result.** An **Upload complete** card shows how many findings were **Created**, **Closed**, **Reopened** and
**Untouched**, by severity, how many were duplicates of existing findings, and any warnings. Use **View scan**,
**Created findings** or **Closed findings** to jump to them.

**Large files.** Turn on **Run in background** to queue the upload; reports larger than 8 MB always run in the
background. The page then shows **Upload queued**. Destination and permissions are checked first, so a refusal shows
right away; when the upload ends you get an in-app alert ("Background scan upload finished" or "Background scan upload
failed" with the reason). Upload size limits are set on the server; see the installation guide
(`docs/on-prem-installation.md` in the release package).

## One upload for many assets

A vulnerability report often covers many servers, for example a Qualys, Nessus or OpenVAS export of a whole network.
With **Many assets** you upload it once, and Yaqiz puts each server's findings on that server's own asset, so every
asset owner sees exactly their findings. Nothing is split by hand.

1. Go to **Intake › Upload scan** and choose the **Scan type** and the file, as for any upload.
2. Under **2. Destination**, choose **Many assets** ("Each host's findings go to its own asset, matched by IP address
   or host name, or by the Asset column of a findings spreadsheet").
3. Enter the **Assessment** that the findings go to on each asset. It is created on each asset that does not have it
   yet. Optionally enter a **Scan title**.
4. Optionally add organizations under **Only these organizations**: only their assets are matched. Leave it empty to
   match assets in every organization you can upload into.
5. Under **Hosts that match no asset**, keep **Leave them out (listed in the preview)**, or choose **Create an asset
   for each one in organization**, pick the organization and, since 1.1.15, whether the new assets are **Servers**
   (the default) or **Endpoints**.
6. Under **3. Options**, set what you need, as for any upload. **Close old findings** works asset by asset (see
   **Monthly uploads** below). **Across the whole asset**, **Bundle findings by** and **Service** are not offered here,
   so the section to expand is called **Build and environment**.
7. Click **Check matches**. The check uploads nothing: a **Preview** shows which asset each host's findings would go
   to.
8. Review the preview, then click **Upload to N assets**, for example **Upload to 4 assets**.

Changing the file or an option clears the preview, so what you upload is always what you checked.

**Which reports.** Any scan type works whose findings name the host they were found on: an IP address, a host name or
a URL. Typical are Qualys (XML or CSV), Tenable Nessus and OpenVAS exports, and a
[Generic findings file](#generic-findings-file-csv-excel-word-json) spreadsheet with a **Host** column (read
even when the spreadsheet also has a **Url** column). A spreadsheet can instead name each finding's asset in an
**Asset** column, whatever the asset is called; see
[Name each finding's asset in an Asset column](#name-each-findings-asset-in-an-asset-column). Yaqiz reads
the report host by host. One issue seen on several servers becomes one finding per server, with only that server's
details and locations; the same issue on several ports of one server stays one finding. A spreadsheet row that names
several hosts becomes one finding on each. Findings without a host are listed as **(no host in the report)** and are
not uploaded.

**How each host is matched.** The candidates are the assets you may upload into (in the chosen organizations), so the
preview never names an asset you cannot see. For each host, Yaqiz tries the strongest evidence first: its IP address,
then its full host name, then an IP address written in an asset's description, then its short host name. Case does
not matter. Since 1.1.14 the IP addresses and host names recorded on an asset with a bulk change count as evidence
too ([chapter 2](02-inventory.md#bulk-changes-from-a-spreadsheet)). The **Matched by** column of the
preview shows which evidence decided:

| Matched by | The host goes to the asset… |
|---|---|
| **IP address** | whose name is the host's IP address, or contains it (for example in brackets after a name) |
| **Existing location** | that already has the host among its locations from earlier uploads, by IP address, host name or short host name |
| **Host name** | whose name is the host's full host name, for example `storefront.example.com` |
| **IP address in description** | whose **Description** contains the host's IP address (asset inventories imported from a CMDB keep it there) |
| **Short host name** | whose name has the same first part as the host name, up to the first dot: the asset **Storefront** for the host `storefront.example.com` |
| **IP address (asset inventory)**, **Host name (asset inventory)**, **Short host name (asset inventory)** *(new in 1.1.14)* | that has the host's IP address or host name among the addresses and host names recorded with a bulk change (`ip_addresses`, `hostnames`) |
| **IP address of an application**, **Host name of an application** *(new in 1.1.14)* | that is the server of an application whose host name or URL names the host |
| **Asset column** | whose name is exactly the name in the row's **Asset** column (Generic findings file spreadsheets) |
| **New asset** | that the upload creates, because the host matched no asset and you chose **Create an asset for each one** |

Evidence that fits several assets, for example two assets with the same short name, decides nothing, and Yaqiz tries
the next kind. When the evidence of a host still points at more than one asset, the host is listed under **More than
one possible asset** and none of its findings is uploaded. So that your servers are found, record their IP addresses
and host names with a bulk change, name each server's asset after its host name or IP address, or write the IP
address in its **Description** ([chapter 2](02-inventory.md#assets)).

*(Changed in 1.1.30)* Deleting a scan, an assessment or findings also removes from the asset the locations that no
other finding of the asset reports (locations from a bulk change or added by hand stay). So once you delete a scan
uploaded into the wrong asset, its hosts no longer match that asset as **Existing location**
([chapter 2](02-inventory.md#footprint-and-libraries)).

**Applications on a server** *(new in 1.1.14)*. A server can have applications of its own: assets of type
`application` whose parent is the server, told apart by a port, a host name or a URL, recorded with a bulk change
([Addresses, owners and applications](../assets/02-hierarchy-and-change-plans.md#addresses-owners-and-applications)).
Once a host is matched to the server, each finding goes to the application whose port, host name or URL it was found
on; the preview shows it under **Matched by**, for example "Application port 8443" on the server's name. Findings
without a service, such as missing patches, the operating system and installed software, stay on the server. When an
address belongs to two assets, or two applications of one server cannot be told apart, the preview warns under
**Warnings**.

**The preview.** The first line sums up what will happen, for example "7 findings will go to 4 assets · 1 finding on 1
host matches no asset". The table lists each asset with its **Organization**, **Hosts**, **Findings** (with the count
per severity below), **Matched by** and **Assessment**: **New** when the asset does not have the assessment yet,
**Exists** when it does. A **New asset** badge marks the assets the upload will create. Below the table, the preview
lists what is left out:

* **No matching asset**: the hosts that match no asset, with their findings. To upload them, choose **Create an asset
  for each one** and check again.
* **More than one possible asset**: the hosts that match several assets, with the **Possible assets**. Choosing only
  some organizations can make the match unique.
* **Not allowed**: assets you may not upload into, with the **Reason**, for example "You are not allowed to create
  assessments in this asset."

![Preview of a Many assets upload of a Generic findings file report into the assessment Quarterly infrastructure scan: 7 findings will go to 4 assets, the servers fin-db-01, fin-legacy-01 and fin-web-01.example.com matched by Host name and Storefront by Short host name, all with a new assessment, and one host under No matching asset; buttons Download CSV, Change options and Upload to 4 assets](images/03-many-assets.png)

**Download CSV** saves the preview with every row; the page shows at most 500 rows per list. With more than 10
assets, **Filter assets or hosts** narrows the table. **Change options** takes you back to the form.

**The upload.** **Upload to N assets** uploads each asset's findings exactly like an upload to that asset: with the
same permissions, deduplication, SLAs, scoring, playbooks ([chapter 5](05-automation.md)), automatic issue-tracker
pushes and notifications. Each asset gets a new scan in the assessment. The **Upload complete** card shows **Assets**,
**Created**, **Closed** and **Duplicates**, and for each asset its counts and **View scan**; **Download CSV** saves
this result. If an asset fails, the card is titled **Upload finished with errors** and shows the error on that asset's
row; the other assets are uploaded all the same.

**Monthly uploads.** Upload each new report into the same assessment with **Close old findings** on (it is off by
default here). On each asset, Yaqiz then closes the findings of earlier uploads of this scanner in this assessment that
the new report no longer lists. A finding that the report lists as fixed counts as listed, so the earlier one stays
open: leave fixed findings out of the export. A server missing from the report keeps its findings: a vulnerability
report lists only hosts with findings, so a missing server does not prove that its findings were fixed.

**New assets for unmatched hosts.** With **Create an asset for each one in organization**, each host that matches no
asset gets a new asset in that organization, named after its host name, or its IP address when it has none. Since
1.1.15 the new assets are of the type you chose, **Server** or **Endpoint**. You need the permission to add assets in
that organization. The new assets have only a name: give a team a role on them with
**Give access…** ([chapter 2](02-inventory.md#give-access-to-many-assets)) and fill in their business context
(until then they are listed under **Scope › Assets › Missing context**, see
[chapter 2](02-inventory.md#business-context-and-missing-context)).

**Limits.**

* One upload goes into at most 2,000 assets. For a larger report, choose only some organizations, or split the
  report.
* A report larger than 8 MB is checked in the background (since 1.1.14): the card **Checking matches…** shows the
  wait, and the preview appears when it is ready. Leaving the page cancels the check. In 1.1.13 and earlier Yaqiz said
  the report was too large to check and offered **Import without checking**
  ([Checking a large report](../import/02-one-or-many-assets.md#checking-a-large-report)).
* These uploads run in the background: reports larger than 8 MB, uploads into more than 300 assets, and uploads with
  **Run in background** turned on. The page then shows **Upload queued**, and a notification ("Upload finished: … on N
  assets") gives the new and closed findings and the number of findings that were not uploaded.

**From a script.** `POST /api/v3/upload/split/` takes the usual upload fields
([Send results from CI/CD](#send-results-from-cicd)) plus `assessment_name` (the assessment), `organizations`
(organization IDs, comma separated), `unmatched` (`skip` or `create`), `unmatched_organization`,
`unmatched_asset_type` (`server` or `endpoint`, since 1.1.15) and `dry_run`. With `dry_run=true` it only checks the
matches. The **Automate from a pipeline** card on **Upload scan** shows the command for the options you chose.

## Supported scanners

Yaqiz reads 143 report formats out of the box. For the full list, open the **Scan type** picker on **Upload scan**:
the search box shows how many scan types exist, and each entry lists its file types and alternative names ("Also:
…"). Every scanner is also listed under **Settings › Lists & fields › Scanners**.

| Category | Tools |
|---|---|
| Infrastructure | Tenable Nessus, Tenable.io and Tenable.sc, Qualys VM/VMDR (XML or CSV), Rapid7 InsightVM / Nexpose, Microsoft Defender for Endpoint, CrowdStrike Falcon Spotlight, Greenbone/OpenVAS, ManageEngine Vulnerability Manager Plus / Endpoint Central, Wazuh, OpenSCAP, Lynis, Nmap, kube-bench |
| TLS | testssl.sh, SSLyze, SSL Labs |
| DAST and APIs | Burp Suite, ZAP, GitLab DAST and API fuzzing, Acunetix, Invicti / Netsparker / Acunetix 360, HCL AppScan, Fortify WebInspect, Rapid7 AppSpider, Qualys WAS, Nuclei, Nikto, Wapiti, WPScan, StackHawk |
| SAST | SARIF (any tool), Checkmarx, Checkmarx One, Fortify SCA (`.fpr`, `.fvdl`), Veracode, Semgrep, SonarQube/SonarCloud, GitHub code scanning (CodeQL), GitLab SAST, Snyk Code, Coverity (JSON), SpotBugs / Find Security Bugs, Bandit, Brakeman, gosec, ESLint, Horusec, njsscan, Bearer, Cppcheck, Kiuwan, Flawfinder, PMD, RuboCop, PHPStan, Psalm, ShellCheck, Staticcheck, Microsoft DevSkim, CodeChecker, Infer, Slither, VisualCodeGrepper, Code Climate / GitLab Code Quality, Checkstyle |
| SCA | Snyk, Black Duck, JFrog Xray, Sonatype Nexus IQ, Mend, OWASP Dependency-Check, Dependency-Track, CycloneDX (BOM or VEX), GitLab dependency scanning, npm audit, yarn audit, pip-audit, Safety, bundler-audit, cargo-audit, govulncheck, Composer audit, OSV-Scanner, Retire.js, GitHub Dependabot, Nancy, AuditJS, OSS Index DevAudit, mix_audit, `dotnet list package --vulnerable`, uv audit, bomber, Meterian, xeol (end-of-life packages), Scantist, Symfony security check, FOSSA |
| Container | Trivy, Trivy Operator, Grype, Anchore Engine/Enterprise, Aqua, Prisma Cloud Compute / Twistlock, Harbor, Sysdig, Clair, Docker Scout, GitLab container scanning |
| IaC | Checkov, KICS, tfsec, Terrascan, Kubescape, kubeaudit, Hadolint |
| Cloud | AWS Security Hub (ASFF), Amazon Inspector, Microsoft Defender for Cloud, Google Cloud Security Command Center, Prowler, ScoutSuite, Wiz |
| Secrets | Gitleaks, TruffleHog, detect-secrets, GitGuardian ggshield, Talisman, GitLab secret detection, GitHub secret scanning alerts, Nosey Parker, Kingfisher, secretlint, n0s1, tartufo, Whispers, Rusty Hog, 2ms, Microsoft CredScan (secrets are stored masked) |
| Mobile | MobSF and mobsfscan |
| Pentests and bug bounty | CISO Assistant, HackerOne, Bugcrowd |
| Other | Generic findings file |

Fortify `.fpr` and Black Duck report `.zip` files are uploaded as they are. *(Changed in 1.1.29)* Each scanner appears
once, under its product's name, for example **Tenable (Nessus, Tenable.io, Tenable.sc)**, **Trivy** or **SARIF (any
tool)**. The names it had before 1.1.29 (for example "Nessus Scan" or "Tenable Scan") still work in uploads, pipelines
and connectors. For a format that is not listed, use the Generic findings file or a custom format.

*(New in 2.2.0)* The reports of Snyk, Semgrep (Supply Chain), Black Duck and govulncheck can also say whether the
vulnerable code can be reached. Yaqiz then sets the **Reachability** of the new findings, which counts in their priority
([chapter 4](04-working-with-findings.md#severity-risk-priority-and-sla)).

*(New in 2.2.2)* When an approved control of the asset, such as a web application firewall, covers the vulnerabilities
of a new finding, the finding comes in with the lower risk ([chapter 4](04-working-with-findings.md#controls)).

New in Yaqiz 1.1.10: 45 formats, listed in the table above: GitLab's security reports (SAST, dependency scanning,
container scanning, DAST, API fuzzing, secret detection), code linters and analyzers, secret scanners, dependency
scanners and Trivy Operator reports. Every format can also be collected automatically
([Collect report files](#collect-report-files)).

New in Yaqiz 1.1.9:

* **CISO Assistant** reads the findings and vulnerabilities of CISO Assistant, the JSON that its API returns for
  `/api/findings/` or `/api/vulnerabilities/`. Only open items are uploaded. The CISO Assistant connector pulls the same
  data on a schedule ([Set up the CISO Assistant connector](#set-up-the-ciso-assistant-connector)).
* **Qualys VMDR** (named Qualys Scan before 1.1.29) also reads Qualys CSV exports joined with the CMDB: an **Asset**
  column with the host's IP address or name instead of the IP and DNS columns, a **Parent** column with the server's
  host name, and an **Application** column, which is shown with each host in the finding's description.

## Name each finding's asset in an Asset column

Penetration test and audit reports often cover systems that are not hosts: an application, a directory service, a
group of user accounts. Their findings have no IP address or host name that Yaqiz could match, or a URL that belongs
to another system. Name the asset in an **Asset** column instead, and the whole report goes in with one upload.

1. Download the **Excel**, **Word** or **CSV** template of **Generic findings file** (see
   [Generic findings file](#generic-findings-file-csv-excel-word-json)); it has the **Asset** column.
2. Fill in one finding per row, and in **Asset** the name of its asset exactly as in Yaqiz (**Scope › Assets**).
   Letter case does not matter, and the name may look like anything: "Payments API", "HR System", "Branch Wi-Fi".
   Rows of one asset may follow each other or be spread over the sheet.
3. Upload the file with **Many assets** as described in [One upload for many assets](#one-upload-for-many-assets),
   and click **Check matches**. The rows matched by their asset name show **Asset column** under **Matched by**.

![Preview of a Many assets upload of a penetration test spreadsheet into the assessment Q4 application pentest: 5 findings will go to 4 assets, Corporate VPN, HR System, Payments API and Storefront, all matched by Asset column with a new assessment, and Asset: Partner Portal under No matching asset](images/03-many-assets-asset-column.png)

How the Asset column decides:

* **It wins over the URL.** A row with an Asset name goes to that asset, even when its **Url** names a host of another
  asset. The URL stays on the finding as its location.
* **A name that no asset has** falls back to the row's hosts, so a column that holds something else (a CMDB number,
  an IP address) changes nothing. A row with neither a known asset nor a host is listed under **No matching asset**
  as **Asset: *name***; with **Create an asset for each one in organization**, the upload creates an asset of that
  name in the organization you choose.
* **A name that several assets share**, for example in two organizations or written in different letter case, is
  listed under **More than one possible asset**. Choose only one organization under **Only these organizations** to
  make it unique.
* **Only the assets you may upload into** are matched. A name of an asset you cannot see is treated as a name that no
  asset has, and the preview never names it.
* **An upload to a single asset** (**New scan** or **Update scan**) ignores the column: every finding goes to the asset
  you chose.

In a JSON report, give each finding an `"asset"` field the same way:

```json
{"findings": [{"title": "Default administrator password", "severity": "High", "asset": "HR System",
  "unique_id_from_tool": "PT-04"}]}
```

## Generic findings file (CSV, Excel, Word, JSON)

Use **Generic findings file** (named Generic Findings Import before 1.1.29) for findings that do not come from a
supported scanner, such as penetration test reports, audit results or your own lists.

1. On **Upload scan**, choose the scan type **Generic findings file**.
2. In the description box, click **Excel**, **Word** or **CSV** next to **Templates:** to download an empty template
   (headers and instructions only, so an untouched template uploads nothing).
3. Fill in one finding per row (or per table in Word), then upload the file as described above.

**Columns.** **Title** and **Severity** (Critical, High, Medium, Low or Info) are required; other cells may stay empty,
and rows without a title are skipped. Optional columns: **Description**, **Mitigation**, **Impact**, **References**,
**CVE** (comma separated), **CweId**, **CVSSV3** (vector), **Url** (URLs or hosts, comma separated; each becomes a
location), **Asset** (with **Many assets**, the name of the asset the finding goes to; see [Name each finding's asset in
an Asset column](#name-each-findings-asset-in-an-asset-column)), **ComponentName**, **ComponentVersion**, **FilePath**,
**Line**, **Date** (YYYY-MM-DD), **UniqueIdFromTool**, **Tags**, and also **Active**, **Verified**, **FalsePositive**,
**Mitigated** (true, yes, y, 1 or x), **VulnerabilityIds**, **VulnIdFromTool** and **Service**. The column names did not
change in 1.1.29: **Mitigation** fills the finding's **How to fix**, **UniqueIdFromTool** its **Tool's finding ID**,
**VulnIdFromTool** its **Tool's vulnerability ID**, and **Active**, **Verified** and **Mitigated** make it **Open**,
**Confirmed** or **Fixed**. *(new in 2.1.0)* A **Status** column says it in words: Closed, Fixed, Resolved or Passed
make the finding **Fixed**, False positive makes it a **False positive**, and any other text leaves it **Open**
([The Status column](../import/03-spreadsheets-and-word.md#the-status-column-new-in-210)). Names are not case sensitive
and spaces and punctuation are ignored ("Component Name" works). When a standard column is missing, these wordings are
accepted:

| Standard column | Also accepted |
|---|---|
| Title | Name, Finding, Finding Title, Vulnerability, Issue |
| Severity | Risk, Risk Level, Risk Rating, Rating |
| Mitigation | Recommendation(s), Remediation, Solution, Fix |
| Description | Details, Observation, Summary |
| Url | Affected host(s), Affected URL(s), Affected systems, Location, Endpoint, Host |
| CVE, CweId, References, CVSSV3 | CVEs; CWE; Reference; CVSS or CVSS Vector |

A **Host** column next to a **Url** column is read as well: its hosts come first among the finding's locations, so
that **Many assets** sends the row to the asset of its host, and the URLs follow.

**Excel.** Yaqiz uses the first sheet with a Title and a Severity column; the header row may follow a few title or
note rows. The Excel template has a **Findings** sheet (with a Severity drop-down) and an **Instructions** sheet.

**Word.** Use either one table with Title and Severity columns and one finding per row, or one two-column table per
finding with the labels (Title, Severity, Description, Recommendation, Affected hosts, …) in the first column and the
values in the second. The Word template contains both layouts.

**Old Office formats.** Excel 97-2003 (.xls) and Word 97-2003 (.doc) files are refused. Open the file, choose **File
› Save As**, save it as Excel Workbook (.xlsx) or Word Document (.docx), and upload that file.

**JSON.** Use an object with a `findings` list; each finding needs `title` and `severity`:

```json
{"findings": [{"title": "Outdated TLS configuration", "severity": "Medium", "description": "TLS 1.0 is enabled.",
  "endpoints": ["https://portal.example.com"], "unique_id_from_tool": "PT-2026-007"}]}
```

**Updating a scan with a corrected report.** By default a scan update recognizes a Generic findings file finding by
its Title, CWE, Line, File path and Description. If you change those between versions, the finding counts as new and
the old one is closed. The **Match rules** card on the scan page shows the rule in use; an administrator can change
it under **Settings › Risk & matching › Match rules** ([chapter 7](07-administration.md#risk--matching)),
for example to match on the tool's finding ID (the **UniqueIdFromTool** column). *(new in 2.1.0)* A retest report closes
the findings that its **Status** column calls fixed. When a finding has several rows, for example one for each host, the
first of them decides: put the rows that are still open first. Switch **Close old findings** off when the report lists
only some of the scan's findings: the others would be closed too.

## Custom formats

A custom format teaches Yaqiz any other CSV, JSON, XML or Excel *(new in 2.2.0)* format without code: you map the fields
of a sample report once, and the custom format becomes a scanner named "*label* (custom format)" (before 1.1.29:
"Universal Parser - *label*"). Use it for an in-house or niche tool whose output you upload regularly and cannot change;
if you can shape the file yourself, the Generic findings file is simpler. Creating and editing custom formats needs the
permission "Manage custom formats".

1. Go to **Intake › Custom formats** and click **New custom format**.
2. **Sample report**: enter a **Label**, upload a real report (at most 5 MB), check the **File type** and, for JSON
   or XML, the **Items path** or **Item element** that holds the findings. Click **Detect fields**.
3. **Field mapping**: choose the source for each finding field; **Title**, **Severity** and **Description** are
   required. Under **Severity values**, map the tool's values ("Automatic" recognizes words such as critical, high or
   moderate, and scores from 0 to 10) and set a **Default severity**. *(new in 2.2.0)* When the report says what is
   fixed, map that field to **Status** and choose under **Status values** what comes in as **Open**, **Mitigated /
   closed** or **False positive**; a value you do not map comes in open. **+ transform…** under a source changes a value
   while it is read, for example "P1-Critical" to "Critical". Of an Excel sample, only the values of the first three
   findings are listed ([Create a custom format](../import/04-universal-parser.md#create-a-custom-format) says how to
   map them all).
4. **Preview & save**: check the parsed findings, then click **Create custom format** and **Upload a report with it**.

On the **Custom formats** list, **Active** shows or hides a custom format on the Upload page. Renaming a custom format
renames its scanner (update your CI jobs); custom formats in use cannot be deleted, so deactivate them instead.

## Update a scan

Update the existing scan with a newer report to keep one up-to-date picture instead of a new scan per report.

1. Open the scan (for example from **Scope › Scans**) and click **Update scan**. Or, on **Upload scan**, choose
   **Update scan** under **2. Destination** and pick the **Scan**. The scan type is taken from the scan.
2. Choose the file and options. **Close old findings** is on by default; **Do not reopen** keeps fixed findings closed
   even if the report lists them again.
3. *(new in 2.1.0)* Click **Preview changes** to see how many findings the update would create, close and reopen.
4. Click **Update scan**.

Yaqiz matches each finding in the report against the findings of the scan, using the scanner's rule for scan updates
(shown on the scan page under **Match rules**):

| Finding in the new report… | Result |
|---|---|
| matches an open finding | Stays open (**Untouched**). Fix version, file path, line and library version are refreshed; new locations are added and locations no longer reported are marked fixed. |
| matches an open finding, and the report itself says that it is fixed, a false positive or not open *(new in 2.1.0)* | Closed as **Fixed**, **False positive** or **Inactive** (counted as **Closed**), also while **Close old findings** is off ([When the report says what is fixed](../import/05-reimport.md#when-the-report-says-what-is-fixed-new-in-210)). |
| matches a Fixed or, *(changed in 2.1.0)*, an Inactive finding | Reopened (counted as **Reopened**) with the note "Reopened: the … scan reports it again." With **Do not reopen**, it stays closed and gets a note instead. *(new in 2.1.0)* When the report says that it is not open, it stays closed too (**Untouched**). |
| matches a False positive, Out of scope, Risk accepted or Duplicate finding | Left as it is (**Untouched**): your triage decisions survive scan updates. |
| has no match | Created as a new finding, then checked for duplicates on the asset. |
| *(an open finding of the scan is missing from the report)* | Closed as Fixed with the note "Fixed: the … scan no longer reports it.", when **Close old findings** is on. |

If a report lists no findings and Yaqiz cannot recognize it as a valid empty report of that format, nothing is closed
and the result shows a warning.

## Scan history

*(Changed in 2.0.0)* **Scan history** is no longer a menu entry: the **Scan history** button on **Upload scan** opens
**Scope › Scans**, the same page. It lists every scan upload and manual scan with its scanner, asset, assessment, status
and finding counts, newest first. Filter it by **Scanner**, **Scanner category**, **Organization**, **Asset**,
**Assessment**, tags or upload date; click a row to open a scan.

On the scan page, the **Upload history** tab shows every upload and scan update: who ran it, when, the file name, build
details and the counts of **created**, **closed**, **reactivated** (reopened), **untouched** and **duplicates**. Each
count links to exactly those findings, and **Upload options** shows the options used. A warning appears when a scan
update closed every open finding and matched none, which usually means the wrong report was uploaded; *(new in 2.1.0)*
it appears too when a retest report calls every finding fixed, and then nothing is wrong. The page header also offers
**Update scan**, **Upload a new scan into the assessment** and **Delete scan**.

![Scan page showing the upload history timeline](images/03-import-history.png)

## Connected tools

Connectors pull findings from your tools on a schedule. An API connector signs in to the tool's API (the report-file
connectors download report files instead, see [Collect report files](#collect-report-files)), lists its targets (scans,
sites, hosts, projects …) as *records*, and pulls their open findings; findings the tool no longer reports are closed.
**Intake › Connected tools** (called **Connect › Upstream** before 2.0.0) is shown only when the optional feature
**Connected tools** is on (it is by default, under **Settings › Optional features**) and you have the permission
"Manage connected tools and ticketing".

The page lists your **Configured connectors** first, each with its **State** (**Healthy**, **Warning** when some
records failed, **Error**, **Never run** or **Disabled**), its mapped records, its last discovery and sync and its
**Schedule**. A report-file connector shows the tool whose files it collects, for example "Trivy · Web server (URL)".

Below, the **Tool catalog** lists every tool whose reports Yaqiz reads (143 tools), one card per tool, in
groups: Vulnerability management, Endpoint security, Asset inventory *(new in 1.1.23)*, Web application scanning
(DAST), Code (SAST), Dependencies (SCA), Code and dependencies (SAST / SCA), Secrets, Infrastructure as code, Cloud
and containers, Mobile, Pentests and bug bounty, and Platforms and report feeds.
Choose a group in the list, or type in **Search tools or groups** (a tool's name, another name of its format, or a
group). Each card shows the file types of the format and whether the tool is configured, and offers:

* **Connect to the API** (cards marked **API**): add the tool's API connector (Yaqiz has 49);
* **Collect report files**: add a report-file connector with the tool's report format already chosen.

![Tool catalog on the Connected tools page: 143 tools, 49 API connectors and 7 ways to collect report files, with the group Vulnerability management showing cards such as Qualys VMDR, OpenVAS (Greenbone) and Wazuh, each with Connect to the API and Collect report files](images/03-upstream-catalog.png)

| Group | Connector | What it pulls (one record per …) |
|---|---|---|
| Vulnerability management | ManageEngine Vulnerability Manager Plus | Open vulnerabilities of managed computers, also from Endpoint Central build 11.3.2430.01 or later (computer, or the whole server) |
| | Qualys VMDR | Open vulnerabilities of hosts, with Qualys KnowledgeBase details (host, or the whole subscription) |
| | Rapid7 InsightVM / Nexpose | Open vulnerabilities of each site of the Security Console, as an XML Export 2.0 report (site) |
| | Tenable Nessus | Latest results of each scan, from Nessus Professional / Manager or Tenable Vulnerability Management (scan) |
| | Tenable Security Center | Latest completed result of each scan, as a `.nessus` file (scan) |
| | Greenbone / OpenVAS | Results of the last finished report of each scan task, read from gvmd over the Greenbone Management Protocol (GMP, TLS) (task) |
| | Wazuh | Vulnerability states of each agent, from the Wazuh indexer (4.8 and later) or the server API (agent) |
| | Qualys SSL Labs | TLS assessments of your public host names (grade, protocols, cipher suites, TLS vulnerabilities, certificate issues), SSL Labs API v4 (host name) |
| Web application scanning (DAST) | Acunetix | Open vulnerabilities of each target: Acunetix Premium, Acunetix 360 on premises or Acunetix Online (target) |
| | Burp Suite DAST | Issues of the latest completed scan of each site, without false positives; formerly Burp Suite Enterprise Edition (site) |
| | Invicti Enterprise | Open issues of each website (website) |
| | Nuclei (ProjectDiscovery Cloud) | Open Nuclei results of each scan in ProjectDiscovery Cloud Platform, also of runs uploaded with `nuclei -dashboard` (scan) |
| | Qualys Web Application Scanning | Open vulnerabilities of each web application (web application) |
| | StackHawk | Findings of the latest HawkScan of each application environment; running or failed scans close nothing (application and environment) |
| | ZAP | Alerts of each site known to a running ZAP, without false positives (site) |
| Code and dependencies (SAST / SCA) | Checkmarx One | Open SAST, SCA and IaC (KICS) results of each project's latest completed scan (project) |
| | Dependency-Track | The project's open findings, under the same scanner as the tool's report files (project) |
| | Fortify Software Security Center | Open issues of each application version, without suppressed and "Not an Issue" ones (application version) |
| | GitHub Advanced Security | Open code scanning and Dependabot alerts of an organization's repositories, brought in as two scans (repository) |
| | GitLab vulnerabilities | Detected and confirmed vulnerabilities of the GitLab Ultimate vulnerability report, from GitLab's cloud service or a self-managed GitLab (project) |
| | Semgrep | The project's open findings, under the same scanner as the tool's report files (project) |
| | Snyk | The project's open findings, under the same scanner as the tool's report files (project) |
| | SonarQube | Open vulnerabilities of each SonarQube or SonarCloud project (project) |
| | Veracode | Static (SAST) and software composition (SCA) findings of each application's policy scan, optionally of its sandboxes (application, plus one per sandbox) |
| | Checkmarx SAST (CxSAST) | Results of the latest finished full scan of each project, Checkmarx's on-premises SAST (project) |
| | Kiuwan | Security defects of each application's last analysis, Kiuwan cloud or on premises (application) |
| | HCL AppScan | Static, dynamic and open-source issues of each application, AppScan on Cloud or AppScan 360° (application) |
| | Black Duck | Open vulnerabilities of the bill of materials of each project version (project version) |
| | Mend | Active security alerts (vulnerable open-source libraries) of each project or product (project, or product) |
| | JFrog Xray | Security violations of each Xray watch, for the repositories and builds it covers (watch) |
| | Sonatype Nexus IQ | Security issues of each application's latest policy evaluation, at the stage you choose (application) |
| Cloud and containers | Harbor | Vulnerability reports of the newest image, or a chosen tag, of each repository (repository) |
| | Wiz | Open vulnerability findings, open issues, or both (Wiz project, or the whole tenant) |
| | Prisma Cloud Compute | Vulnerabilities, and optionally compliance issues, of deployed images, registry images or hosts, SaaS or self-hosted (image repository, or host) |
| | Aqua Security | Vulnerabilities of the images Aqua scanned, Aqua Enterprise or SaaS (image, or repository for a chosen tag) |
| | Anchore Enterprise | Vulnerabilities of the newest analyzed image, or a chosen tag, of each repository (repository) |
| | Sysdig Secure | Vulnerability results of running workloads and hosts, registry images or pipeline scans (workload or host, or image repository) |
| | AWS Security Hub | Active findings of Security Hub and its integrated products (Amazon Inspector, GuardDuty, Macie …) for every account the access key sees (account and Region) |
| | Amazon Inspector | Active findings: package vulnerabilities of EC2 instances, ECR images and Lambda functions, network reachability and code vulnerabilities (account) |
| | Microsoft Defender for Cloud | Unhealthy security recommendations of the resources of each Azure subscription, with a Microsoft Entra ID application (subscription) |
| | Google Cloud Security Command Center | Active findings of every Security Command Center source, with a service-account key (organization, folder or project) |
| | Trivy Operator | Vulnerability, configuration audit and exposed secret reports of a Kubernetes cluster, from the Kubernetes API (namespace) |
| Endpoint security | CrowdStrike Falcon Spotlight | Open vulnerabilities of Falcon hosts (host, or all hosts) |
| | Microsoft Defender for Endpoint | Open software vulnerabilities of devices, from Defender Vulnerability Management (device, or the whole tenant) |
| Asset inventory *(new in 1.1.23)* | ManageEngine ServiceDesk Plus | Computers and servers of the asset inventory (CMDB) as assets, with user, department, model, serial number and addresses; no findings (asset) |
| | ManageEngine Endpoint Central | Managed computers as assets, with operating system, addresses and user, their installed software, and their open vulnerabilities (computer) |
| Platforms and report feeds | CISO Assistant | Open findings and vulnerabilities (CISO Assistant asset); see [Set up the CISO Assistant connector](#set-up-the-ciso-assistant-connector) |
| | Generic JSON Feed | Findings in the generic JSON format from any HTTP endpoint (one URL per record) |
| | Report-file connectors | Report files in any format Yaqiz reads, from a web server, a shared folder, an S3 bucket, GitLab CI, GitHub Actions, Azure DevOps or Jenkins; see [Collect report files](#collect-report-files) |
| Mobile | MobSF | Static analysis findings of the latest scan of each Android and iOS app (app) |

**Add a connector**

1. On **Intake › Connected tools**, find the tool in the **Tool catalog** and click **Connect to the API**.
2. Enter a unique **Name**. Synced findings land in the assessment "Connector - *name*" of each mapped asset.
3. Fill in the connection fields; many have a hint that says where to find the value in the tool. **Tenable
   Nessus**: **Server URL** (`https://<host>:8834`, or `https://cloud.tenable.com`), **API access key** and **API
   secret key** (in Nessus under Settings › My Account › API Keys), optionally **Only scans in folder** and **Only scans
   whose name contains**. **ManageEngine**: **Server URL**, an **API auth token** or a technician username and
   **Password** with the **Sign-in type**, and under **Records** one record per computer (each becomes an asset) or one
   for the whole server. Secrets are never shown again.
4. Set the **Sync schedule** (Manual only, Every hour, Every 6 hours, Every 12 hours, Daily or Weekly; Daily by
   default) and the **Minimum severity** (lower severities are skipped). Optionally choose a **Default organization**:
   with **Automatically map newly discovered records to assets** on (it is by default), each new record is then mapped
   to the asset of the same name in that organization, or to a new asset created there.
5. *(new in 1.1.23)* Click **Test connection**. Yaqiz signs in with these settings and says what the connector would
   find, for example "Signed in. 12 records found. First 5: …", or exactly what failed: the server cannot be reached,
   did not answer in time, has a certificate Yaqiz does not trust, refused the sign-in, is another product, or is an
   address the outbound rules block. Nothing is saved
   ([Test connection](../connectors/02-scanner-connectors.md#test-connection-new-in-1123)).
6. Click **Add connector**.

The connector's page also has **Test connection**, which tests the saved settings.

**Discover, map and sync**

1. On the connector page, click **Discover** to list the records the tool exposes.
2. In the **Records** table, click **Map to asset** (an existing asset), **Create asset** (an asset named after the
   record, in the organization you choose; *new in 1.1.23*, an existing asset of that name in any letter case is
   reused) or **Ignore** for each record. **Remap** points a mapped record at another
   asset; the findings it already brought in stay where they are. Filter the table with **All**, **New**, **Mapped**,
   **Ignored** and **Missing** (no longer found in the tool), or type in **Filter records**.
3. Click **Sync** at the top to sync every mapped record now, or **Sync** in a record's row for that record only.

*(new in 1.1.23)* A discovery no longer creates duplicate assets. It looks for an existing asset by name in any letter
case, then by serial number (asset inventory connectors), then by short host name (`pc-01` finds `PC-01.example.com`).
When more than one asset fits, the record stays **New** and the run's log says why: map it by hand. When the license
allows no more assets, the remaining records also stay **New** and the connector shows **Warning**; syncs carry on ([How
existing assets are found](../connectors/02-scanner-connectors.md#how-existing-assets-are-found-new-in-1123)).

The **Status** card shows the state and the schedule (for example **Healthy** and **Daily**), how many **Records**
there are and how many are **Mapped**, the connection settings, the default organization and when the connector last
discovered and synced. The **Operations log** keeps the last 50 discover and sync runs; click a run to see its counts
and log.

![Page of the Tenable Nessus connector Nessus (data center) with the buttons Test connection, Discover, Sync and Edit: the Status card, the Records table with mapped, new and ignored records and their buttons Sync, Remap, Map to asset and Create asset, and the Operations log](images/03-upstream-connector.png)

**What a sync does**

* Each sync brings a mapped record's findings into the assessment "Connector - *name*" of its asset. The record's
  first sync creates its scan and closes nothing. Every later sync updates that scan: findings the tool no longer
  reports are closed, and returning ones reopen (see [Update a scan](#update-a-scan)).
* Several records of one connector can be mapped to the same asset, for example the http and https addresses of one
  site. Each record has a scan of its own, so their syncs never close each other's findings. The first record keeps
  the scan named after the connector; the others get scans named "*connector name* - *record name*", and when two of
  them have the same name, the later one also gets its record number: "(record *number*)".
* Where the tool exports its own report (Rapid7, Tenable Security Center, Nessus, Harbor, Nuclei, ZAP, Invicti …), the
  connector reads that report with the same parser as a file upload, so a sync and an upload give the same findings.
* A record that the tool no longer lists gets the state **Missing in the tool** and is not synced; its findings stay as
  they are. The CISO Assistant and ManageEngine connectors keep their records instead, so the next sync closes the
  findings of a CISO Assistant asset that was deleted, or of a computer whose vulnerabilities are all fixed.
* *(new in 1.1.23)* The asset inventory connectors fill in the asset's details at every sync. ServiceDesk Plus brings
  in no findings: it sets the assigned user, department, model, serial number, IP and MAC addresses and last seen.
  Endpoint Central sets the operating system and addresses, fills in the user, serial number and model when they are
  empty, puts the installed software into **Scope › Software**, and brings in the open vulnerabilities
  ([Asset inventory connectors](../connectors/02-scanner-connectors.md#asset-inventory-connectors-new-in-1123)).
* Enabled connectors with a schedule are checked every 30 minutes and run discovery and sync when due. Failing records
  raise a "Connector … had N failing records" alert, and the connector's state turns to **Warning**.
* *(new in 2.2.0)* A short interruption no longer makes a record fail: when the tool does not answer or is busy for a
  moment, most connectors send the request up to three times ([What a sync
  does](../connectors/02-scanner-connectors.md#what-a-sync-does)).
* Keep **Verify TLS certificate** on; your administrator can make an internal CA trusted (see the installation guide).
  Cloud connectors (Qualys, Wiz, Microsoft Defender, CrowdStrike, Checkmarx One, ProjectDiscovery, GitLab's cloud
  service) need the Yaqiz server to reach the vendor's API over HTTPS.

## Set up the CISO Assistant connector

CISO Assistant is an open-source GRC platform (community or enterprise edition). Its connector pulls the open findings
(from pentests, audits, red-team exercises and other findings assessments: identified, confirmed, assigned or in
progress) and the open vulnerabilities (potential or exploitable) of each CISO Assistant asset.

1. In CISO Assistant, create a personal access token (your profile › Personal access tokens). The token sees what its
   user sees; create a new one when it expires.
2. On **Intake › Connected tools**, find **CISO Assistant** under **Platforms and report feeds** and click **Connect
   to the API**.
3. Enter a **Name**, the **Server URL** (the address of CISO Assistant's web interface; Yaqiz reads its API at
   `<server>/api`) and the **Personal access token**.
4. Optionally fill in:
   * **Only domain**: a CISO Assistant domain, by name or ID. Its sub-domains are included. Leave it empty for every
     domain the token can see.
   * **Pull**: **Findings and vulnerabilities** (the default), **Findings only** or **Vulnerabilities only**.
   * **Verify TLS certificate**: keep **Yes (recommended)**.
5. Set the schedule and the other settings as for any connector, then click **Add connector**.
6. Click **Discover**. Each CISO Assistant asset becomes a record, and the record **(no asset in CISO Assistant)**
   collects the findings and vulnerabilities that are linked to no asset. For each record, click **Map to asset** (an
   existing Yaqiz asset) or **Create asset**, then click **Sync**.

**Only domain.** The connector then reads only the findings and vulnerabilities of that domain and its sub-domains. An
item of the domain that is on an asset of another domain is kept: that asset is listed as a record too. A name that
several domains share is refused, and the message lists their IDs: enter the ID of the one you mean.

**Records.** A record is one CISO Assistant asset with the open findings and vulnerabilities on it. A finding is on
one asset; a vulnerability can be on several assets and then becomes a finding on each of their records.

**Matching across syncs.** Each item is matched by its CISO Assistant ID, so work done in CISO Assistant (status,
priority, dates, wording, controls) never creates a second Yaqiz finding, and Yaqiz keeps its own triage: notes,
assignee, accepted risk, false positive. Title, severity, description, CVEs, CWE and the recommendation are taken
when an item is first brought in, with a link back to it; the live status, dates and controls stay in CISO Assistant. An
undefined severity becomes Info, and the findings carry the tag `ciso-assistant`.

**Closing.** Items closed in CISO Assistant (mitigated, resolved, fixed, dismissed …) are closed in Yaqiz at the next
sync. So are the items of an asset that is deleted in CISO Assistant or leaves the domain: its record stays, and the
next sync finds nothing open for it.

**Upload instead.** The same JSON can be uploaded by hand: on **Upload scan**, choose the scan type **CISO Assistant**
and upload the answer of `/api/findings/` or `/api/vulnerabilities/`.

## Collect report files

Report-file connectors pull report files instead of calling an API. Use them for command-line scanners and for tools
without an API connector: Trivy, Gitleaks, Bandit, Checkov, Nmap and every other format Yaqiz reads. Each line of the
connector's list becomes a record (mapped to an asset like any other record), and each sync reads that record's
newest file again with the parser of the chosen **Report format**.

| Connector | Where the files are | One line of the list |
|---|---|---|
| **Report from URL** | a web server | a path on it, for example `/nuclei/latest.jsonl`, or a full `https://` address |
| **Shared folder** | `imports/` in the installation folder on the Yaqiz server | a file pattern, for example `trivy/*.json` or `nightly/**/openvas-*.xml` |
| **S3-compatible bucket** | AWS S3, MinIO, Ceph Object Gateway, Wasabi | a key prefix (`trivy/`) or the exact key of an object |
| **GitLab CI artifacts** | the latest successful pipeline of a branch or tag | `project \| branch \| job \| file` |
| **GitHub Actions artifacts** | the newest artifact of a name that has not expired | `owner/repository \| artifact \| file \| branch` |
| **Azure DevOps pipeline artifacts** | the latest successful run of a pipeline | `project \| pipeline ID \| artifact \| file \| branch` |
| **Jenkins** | the archived artifacts of the last successful build | `job path \| artifact path` |

1. On **Intake › Connected tools**, find the tool that writes the files in the **Tool catalog** and click **Collect
   report files**, then choose where the files are. The **Report format** is already set to that tool.
2. Enter a **Name**, the server address and sign-in the form asks for (none for the shared folder), and the list of
   files, one per line.
3. Set the schedule and the other settings, click **Add connector**, then **Discover**, map each record to an asset and
   click **Sync**.

Every sync after the first reads the file again into the record's scan, so findings that are no longer in the file
are closed, as a scan update would close them. **A file that lists no findings closes nothing** unless Yaqiz recognises
it as an empty report of the chosen format (a scan that found nothing). A wrong file, an empty JSON list or a sign-in
page instead of the report is not brought in: the operations log says why and the connector shows a warning. Files
larger than the upload limit are not brought in either.

Tips:

* **Report from URL**: only if the web server requires a sign-in, enter the **Authorization header name** (for example
  `Authorization` or `X-API-Key`) and the **Header value**. The header is sent to the web server only, never to a full
  address on another server. Do not put a user name or password into a URL: it is refused.
* **CI artifacts**: the connectors read the report of a job or run that succeeded. Many scanners end with an error when
  they find something (Gitleaks and Checkov by default, Trivy with `--exit-code 1`), which fails the job; let the
  scanner end without an error in the job that writes the report.
* **Servers on your internal network** (MinIO, GitLab, Jenkins, Azure DevOps Server, a report web server) must be
  allowed by a superuser under **Settings › System settings › Outbound connections**
  ([chapter 7](07-administration.md#outbound-connections)).

## Removed connector types

When a release removes a connector type, the upgrade switches existing connectors of that type off. The findings they
brought in stay in Yaqiz with their history.

* **Intake › Connected tools** still lists these connectors under their names, with the type marked
  **(removed in *version*)**, the state **Disabled** and the reason.
* Such a connector cannot be switched on again. **Discover**, **Sync**, **Edit** and mapping its records are not
  available; **Ignore** still works.
* Delete it when you no longer need it. Deleting removes the connector with its records and history; the assets and
  findings it brought in are kept.
* The upload API is not affected: scripts and pipelines keep sending reports to `/api/v3/upload/` and
  `/api/v3/upload/update/` ([Send results from CI/CD](#send-results-from-cicd)).

## Send results from CI/CD

Pipelines upload through the REST API with the same options as the **Upload scan** page. *(Changed in 2.0.0)* The
API is at `/api/v3/`, with the names the web app uses (`upload`, `assessment`, `scan` …); the release notes of 2.0.0
list every name that changed. Pipelines written for Yaqiz 1.x call `/api/v2/` (`import-scan`, `engagement`, `test` …):
they keep working while the **1.x API for scripts** is on, as it is after an upgrade from 1.x, and get `410 Gone`
(`legacy_api_off`) once an administrator turns it off; on a new installation it is off. *(Changed in 2.0.3)* Only a
superuser can turn it on ([chapter 7](07-administration.md#api)).

1. **Get a token.** For a pipeline, ask your administrator for a service user with the Uploader role: the
   administrator clicks **Create token** on that user's page and gives you the token. For your own scripts, choose
   **API token** in the user menu at the top right and click **Create token**
   ([chapter 1](01-first-steps.md#your-profile)); a script can also ask for one with `POST /api/v3/auth/token/`.
   A token is shown once, when it is created: Yaqiz keeps only a fingerprint and cannot show it again. A token carries
   all of its user's permissions, so treat it like a password; **Replace token** stops the old one at once. *(Changed in
   2.0.3)* Changing your own password stops your token too: create a new one.
2. **Store it** in your CI system as a secret, for example `YAQIZ_API_TOKEN`.
3. **Build the command.** On **Upload scan**, choose the scan type, destination and options; the **Automate from a
   pipeline** card shows the matching `curl` command to copy into your pipeline.

`POST /api/v3/upload/` creates a new scan on every call. `POST /api/v3/upload/update/` updates a scan: pass its
`scan` id, or names as below. With names, Yaqiz updates the newest scan of that scanner in the assessment named by
`assessment_name` (with that `scan_name`, if given) or creates it on the first run. Send the token as
`Authorization: Token …`:

```bash
curl --fail -X POST "https://vm.example.com/api/v3/upload/update/" \
  -H "Authorization: Token $YAQIZ_API_TOKEN" \
  -F "file=@trivy-report.json" \
  -F "upload_format=Trivy" \
  -F "organization_name=Retail" \
  -F "asset_name=Web shop" \
  -F "assessment_name=CI/CD Pipeline" \
  -F "create_missing=true" \
  -F "commit=$COMMIT_SHA"
```

`upload_format` takes the scanner names that `/api/v3/upload-formats/` lists, such as `Trivy`, `ZAP`,
`SARIF (any tool)` or `Generic findings file`; the names used before 1.1.29 (`Trivy Scan`, `ZAP Scan`, `Generic
Findings Import` …) still work and land on the same scanner. Other fields mirror the page: `assessment` (the
assessment's id), `scan_name` (the **Scan title**), `scan_date`, `minimum_severity`, `active` (**Open**), `confirmed`
(**Confirmed**), `tags`, `close_missing` (**Close old findings**), `keep_closed` (**Do not reopen**), `bundle_by`
(**Bundle findings by**), `service`, `version`, `branch` (**Branch**), `build` (**Build ID**), `environment`,
`background_upload`. Success returns HTTP 201 with the `scan_id` and the created, closed, reactivated (reopened) and
untouched counts; 202 means it was queued (reports over 8 MB, `background_upload=true`, or the field left out while
**Background uploads from the API** is on in the system settings). Refusals return 400 (a field problem; a 1.x name
such as `engagement_name` is refused with the v3 name to use), 403 (not allowed) or 404 (target not found). *(New in
1.1.21)* While Yaqiz has no valid license, every request with an API token answers 403 (`license_read_only`):
pipelines stop until a license is installed. *(Changed in 1.1.26)* So does a request for a token with a user name and
password, and the pipeline's stored token is kept. *(New in 2.1.0)* With `dry_run=true` both calls only preview: they
return 200 with the counts, and nothing is saved
([Preview an upload](../automation/02-ci-cd.md#preview-an-upload-new-in-210)). The book icon in the top bar opens the
full API reference (`/api/v3/docs/`).

For a report that covers many servers, `POST /api/v3/upload/split/` puts each server's findings on its own asset
([One upload for many assets](#one-upload-for-many-assets)). It returns 200 for a check (`dry_run=true`), 201 after
the upload and 202 when the upload was queued.

## Add a single finding by hand

For a finding from a manual review, open any list under **Findings** and click **New Finding** (you need permission to
add findings). Choose the **Scan** it belongs to, fill in **Title**, **Severity** and **Description (markdown)**,
optionally the classification, location and **Assignee**, and click **Create finding**. *(Changed in 2.0.3)* The
assignee must be somebody you may look up, usually a person of the organizations you have access to
([Assign](../findings/02-statuses.md#assign-assignee-and-owner-team)). Reusable texts are kept as
[write-ups](04-working-with-findings.md#write-ups): *(new in 1.1.19)* choose one under **Start from a write-up** to fill
the form from it. Required **Custom fields**, if your administrator added any, must be filled in too.

Next: [4. Working with findings](04-working-with-findings.md)
