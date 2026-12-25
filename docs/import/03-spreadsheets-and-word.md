# Excel, Word and CSV findings

[Documentation](../README.md) › [Upload Data](README.md)

The scanner **Generic findings file** (called Generic Findings Import until 1.1.28) reads findings that do not come
from a supported scanner: penetration test reports, audit results, lists you keep yourself. It takes Excel (`.xlsx`),
Word (`.docx`), CSV and JSON files. This page covers the templates, the columns Yaqiz reads, the **Status** column that
says what is fixed *(new in 2.1.0)*, how rows name their host or asset, and the scanner exports that belong to another
scanner. To upload the file, see [One asset or many assets](02-one-or-many-assets.md). For a recurring format of your
own that you cannot change, see [Custom formats](04-universal-parser.md).

## Start from a template

1. Go to **Intake › Upload scan** and choose the scan type **Generic findings file**.
2. In the box that describes the scanner, click **Excel**, **Word** or **CSV** next to **Templates:**. The template
   has the headers and instructions only, so an untouched template brings in nothing.
3. Fill in one finding per row (or per table in Word) and upload the file.

The Excel template has a **Findings** sheet with a Severity drop-down and an **Instructions** sheet that explains
every column. The Word template contains both Word layouts (see below).

## Columns

**Title** and **Severity** are required; every other cell may stay empty. Rows without a title are skipped. Severity is
one of Critical, High, Medium, Low or Info; common words such as Moderate or Informational and scores from 0 to 10 are
understood too, and a value that is not understood becomes Info. Column names are not case sensitive, and spaces and
punctuation are ignored: "Component Name" works as well as "ComponentName". The column names did not change in 1.1.29
or 2.0.0, even where the finding page uses other words: **Mitigation** fills **How to fix**, **Active** and
**Verified** fill **Open** and **Confirmed**, **UniqueIdFromTool** fills **Tool's finding ID**, and **ComponentName**
fills **Library**.

| Column | What it holds |
|---|---|
| **Title**, **Severity** | The name of the finding and its severity (required). |
| **Description**, **Mitigation**, **Impact** | What was found, how to fix it, what an attacker can do. |
| **References** | Links, one per line. |
| **CVE**, **CweId**, **CVSSV3** | CVE identifiers (comma separated), the CWE number, a CVSS v3 vector. |
| **Url** | Affected URLs or hosts, comma separated. Each becomes a location. |
| **Asset** | With **Many assets**: the name of the asset the finding goes to. |
| **ComponentName**, **ComponentVersion** | The affected library or package and its version. |
| **FilePath**, **Line** | The affected source file and line. |
| **Date** | The date found, as YYYY-MM-DD. |
| **UniqueIdFromTool** | Your own stable ID of the finding. Scan updates can match on it. |
| **Tags** | Tags, comma separated. |
| **Active**, **Verified**, **FalsePositive**, **Mitigated** | true, yes, y, 1 or x. A mitigated row comes in fixed. |
| **Status** *(new in 2.1.0)* | The state in words, such as Open, Closed, Fixed or False positive ([below](#the-status-column-new-in-210)). |
| **VulnerabilityIds**, **VulnIdFromTool**, **Service** | More vulnerability IDs, the tool's rule ID, the service. |

Reports written by people use other words. When a standard column is missing, these are read in its place:

| Standard column | Also accepted |
|---|---|
| Title | Name, Finding, Finding Title, Vulnerability, Issue |
| Severity | Risk, Risk Level, Risk Rating, Rating |
| Mitigation | Recommendation, Recommendations, Remediation, Solution, Fix |
| Description | Details, Observation, Summary |
| Url | Affected Host(s), Affected URL(s), Affected Systems, Location, Endpoint, Host |
| CVE, CweId, References, CVSSV3 | CVEs; CWE; Reference; CVSS or CVSS Vector |

## The Status column *(new in 2.1.0)*

A retest report often lists the same findings again, with a column that says which of them are fixed. Yaqiz reads a
**Status** column in Excel, Word and CSV files, in any letter case:

| The cell says | The finding is |
|---|---|
| Closed, Fixed, Mitigated, Remediated, Resolved, Patched, Done, Pass, Passed, Not vulnerable or No longer present | **Fixed** |
| False positive, FP, Not exploitable or Not an issue | **False positive** |
| Open, Fail, Vulnerable, Present, New, Reopened, any other text, or nothing | **Open** |

* **Add the column yourself**: the templates do not have it. In a Word report with one table per finding, add a row with
  the label **Status**.
* **Active**, **Mitigated** and **FalsePositive** come first: **Status** counts only in a row where these three are
  empty or missing. A no or false under **Active** makes the finding **Inactive**.
* **One finding in several rows**, for example one row for each host: an update takes rows with the same **Title**,
  **CweId**, **Line**, **FilePath**, **Description** and **Service** for one finding, and the first of them decides. Put
  the rows that are still open first; otherwise one fixed host closes the finding for all of them.
* A report cannot accept a risk: submit a risk acceptance in Yaqiz ([Accepted
  risks](../findings/04-risk-acceptances.md)).

**To close findings with a retest report**, load it with **Update scan** into the scan that holds them, and look at
**Preview changes** first. The findings that the report calls fixed are closed ([When the report says what is
fixed](05-reimport.md#when-the-report-says-what-is-fixed-new-in-210)). Switch **Close old findings** off when the report
lists only the findings that were retested: while it is on, every open finding of the scan that the report does not list
is closed too. With **New scan**, a fixed row only comes in as a closed finding of the new scan, and the open finding of
the earlier scan stays open.

## Hosts and the Asset column

The hosts of a row decide where it goes with **Many assets**. Yaqiz reads them from:

* **Url**: URLs and hosts, comma separated.
* **Host**: read as well when the file also has a **Url** column. Its hosts come first among the finding's locations,
  so that **Many assets** sends the row to the asset of its host; the URLs follow.
* **IP and host name columns** *(new in 1.1.13)*: when the file has no **Host** column, the columns **IP**,
  **IP Address**, **IP Addresses**, **IPv4**, **IPv4 Address**, **Host IP**, **Host IP Address**, **Hostname**,
  **DNS**, **DNS Name**, **FQDN**, **NetBIOS** and **NetBIOS Name** are read as the row's host. The IP address comes
  first and the names of the same host follow, so a row with `192.0.2.10` and `srv01.example.com` is one host. A cell
  may hold several values separated by commas or semicolons. Asset inventories and scanner spreadsheets usually have
  such columns, so their rows now reach the right asset without editing the file.
* **Port** and **Protocol** *(new in 1.1.14)*: a **Port** column (1 to 65535) adds the row's service to its first host,
  for example `https://192.0.2.20:8443` for **IP** `192.0.2.20`, **Port** `8443` and **Protocol** `https`. **Protocol**
  takes `tcp`, `udp`, `http` or `https` and is `tcp` when empty. Nothing is added when the row's URL already names that
  host and port. With **Many assets**, the row then goes to the application on that port of the server
  ([Applications on a server](02-one-or-many-assets.md#applications-on-a-server)); without a port, a row stays on the
  server.

A report about systems that are not hosts (an application, a directory service, a group of accounts) can name each
finding's asset in an **Asset** column instead:

* The row goes to the asset of exactly that name, in any letter case, whatever the name looks like. It wins over the
  hosts of the row, which stay on the finding as locations.
* A name that no asset has falls back to the row's hosts. With neither, the row is listed under **No matching asset**
  as **Asset: *name***, or, with **Create an asset for each one in organization**, gets a new asset of that name.
* A name that several assets share is listed under **More than one possible asset**. Choose one organization under
  **Only these organizations** to make it unique.
* An upload to a single asset (**New scan** or **Update scan**) ignores the column.

![Preview of a Many assets upload of a penetration test spreadsheet into the assessment Q4 application pentest: 5
findings will go to 4 assets, all matched by Asset column, and Asset: Partner Portal under No matching
asset](../user-guide/images/03-many-assets-asset-column.png)

## Excel, Word and CSV

* **Excel**: Yaqiz uses the first sheet that has a Title and a Severity column. The header row may follow a few title
  or note rows.
* **Word**: use either one table with Title and Severity columns and one finding per row, or one two-column table per
  finding with the labels (Title, Severity, Description, Recommendation, Affected hosts …) in the first column and the
  values in the second.
* **CSV**: a header row with the column names, then one finding per row.
* **Old Office formats**: Excel 97-2003 (`.xls`) and Word 97-2003 (`.doc`) files are refused. Open the file, choose
  **File › Save As**, save it as Excel Workbook (`.xlsx`) or Word Document (`.docx`), and upload that file.

## JSON

Use an object with a `findings` list. Each finding needs `title` and `severity`; `endpoints` lists URLs or hosts, and
`asset` names the asset for **Many assets**:

```json
{"findings": [{"title": "Outdated TLS configuration", "severity": "Medium", "description": "TLS 1.0 is enabled.",
  "endpoints": ["https://vm.example.com"], "asset": "Storefront", "unique_id_from_tool": "PT-2026-007"}]}
```

Other keys follow the column names: `mitigation`, `impact`, `references`, `cwe`, `vulnerability_ids`, `cvssv3`,
`file_path`, `line`, `component_name`, `component_version`, `vuln_id_from_tool`, `tags`, `active`, `verified`,
`false_p`, `is_mitigated`, `date`. Like the column names, these keys did not change in 2.0.0. There is no key for a
status in words: `is_mitigated`, `false_p` and `active` say the state, and *(new in 2.1.0)* a scan update follows them.

## Scanner exports belong to their own scanner

*(new in 1.1.13)* A CSV or Excel export of a scanner that Yaqiz reads directly is refused as Generic findings file,
because it would lose its hosts and the scanner's severity levels:

| The file has | Recognised as | Choose instead |
|---|---|---|
| a **QID** column | a Qualys export | **Qualys VMDR** |
| a **Plugin ID** column (or **Plugin** and **Plugin Name**) | a Tenable or Nessus export | **Tenable (Nessus, Tenable.io, Tenable.sc)** |

The message names the scanner, for example: "This looks like a Qualys export (it has a QID column). Upload it with the
scanner 'Qualys VMDR': it reads each row's host and the tool's own severity levels, which 'Generic findings file' does
not." In 1.1.12 such a file was imported as generic findings. See [Report formats](../tools/01-report-formats.md) for
the files each scanner takes.

## Updating the scan with a corrected report

An update of the scan recognizes a Generic findings file finding by its **Title**, **CWE**, **Line**, **File path**
and **Description**. If you change those between two versions of the report, the finding counts as new and the old
one is closed. To keep findings stable while you edit their text, give each one a **UniqueIdFromTool** and ask an
administrator to match on it (**Tool's finding ID**) under **Settings › Risk & matching › Match rules**. The
**Match rules** card on the scan page shows the rule in use
([Updating a scan and closing fixed findings](05-reimport.md)). *(new in 2.1.0)* The same holds for a retest report: a
row whose text was changed closes nothing through its **Status**, because Yaqiz does not recognize the finding.

## Related

* [One asset or many assets](02-one-or-many-assets.md)
* [Custom formats](04-universal-parser.md)
* [Creating findings by hand](../findings/05-creating-findings.md)
* [Troubleshooting uploads](../support/05-troubleshooting.md#uploads)
