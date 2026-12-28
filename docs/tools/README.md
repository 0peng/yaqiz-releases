# Supported Tools

[Documentation](../README.md)

Yaqiz reads the reports of 143 tools and formats, from network and web scanners to code, dependency, secret, cloud and
container scanners, penetration tests and bug bounty programs. It pulls findings or, *(new in 1.1.23)*, assets from 49
tool APIs, and it collects the report files of every supported tool from web servers, shared folders, S3 buckets and CI
systems. The pages of this section list them all, with the file types and the settings each one needs. Written for Yaqiz
2.2.6, with the menu and API names of 2.0.0 ([what was renamed](../upgrade-notes.md#upgrading-to-200)) and the names its
screens use since 1.1.29 ([Upgrading to 1.1.29](../upgrade-notes.md#upgrading-to-1129)); what each release added is
marked with its version, such as *(new in 1.1.23)*. The lists are generated from the parser and connector registries of
Yaqiz 1.1.13. Up to 2.2.6, no release adds a report format, and only 1.1.23 adds connectors, so the lists hold for 2.2.6
too. *(New in 2.2.5:)* **Qualys VMDR** can be read with version 6.0 of the Qualys interface. Change Qualys connectors with
version 2.0 now, and those with 5.0 before August 2027 ([Qualys VMDR](02-api-connectors.md#qualys-vmdr)). *(New in
2.2.0:)* reports of Snyk, Semgrep, Black Duck and govulncheck fill in the **Reachability** of new findings ([Report
formats](01-report-formats.md#how-to-use-this-list)); custom formats read Excel files ([Custom
formats](../import/04-universal-parser.md)); and most connectors try again when a tool is busy for a moment ([What a
sync does](../connectors/02-scanner-connectors.md#what-a-sync-does)). *(New in 2.1.0:)* a scan update closes the
findings that the report itself calls fixed, and a Generic findings file can say so in a **Status** column ([Updating a
scan](../import/05-reimport.md#when-the-report-says-what-is-fixed-new-in-210)). *(New in 2.0.0:)* the connectors are on
**Intake › Connected tools** (1.x: **Connect › Upstream**) and uploads on **Intake › Upload scan**; scripts and
pipelines on `/api/v3/` name the scanner with `upload_format` (`scan_type` on `/api/v2/`, the 1.x API for scripts), and
`/api/v3/upload-formats/` lists the scanners. *(New in 1.1.29:)* each tool is one scanner with one name, such as
**Trivy**, **ZAP**, **Tenable (Nessus, Tenable.io, Tenable.sc)** or **Generic findings file**, in the **Scan type**
picker and on the scans. The names that 1.1.28 used still work in uploads, pipelines and connectors:
`upload_format=Trivy Scan` lands on **Trivy** ([Report formats](01-report-formats.md#how-to-use-this-list)). *(New in
1.1.28:)* **ManageEngine Endpoint Central** has the option **Owner from Endpoint Central**, which can make each
computer's owner the asset's business owner ([ManageEngine Endpoint
Central](02-api-connectors.md#manageengine-endpoint-central)); the findings of the SAST, SCA, Secrets, IaC and Container
scanners are filed in the category **Application**, even when they name a product
([Categories](01-report-formats.md#categories)). *(New in 1.1.23:)* **ManageEngine ServiceDesk Plus** and **ManageEngine
Endpoint Central**, in the new group **Asset inventory**, bring the API connectors to 49 ([Asset
inventory](02-api-connectors.md#asset-inventory)). *(New in 1.1.19:)* a **Shared folder** connector refuses a file
pattern outside the imports folder when you save it ([Shared folder](02-api-connectors.md#shared-folder)). *(New in
1.1.15:)* Microsoft Defender for Endpoint and CrowdStrike Falcon Spotlight create their devices as endpoints or servers
and set when each device was last seen ([Endpoints](../assets/08-endpoints.md#how-endpoints-get-into-yaqiz)). The
findings of the software inventory carry the tool **Yaqiz software check**; it is not a report format and cannot be
uploaded. *(New in 1.1.14:)* Generic findings file spreadsheets take a **Port** column, and host-based connectors route
the findings of a server to the applications on it ([Applications on a
server](../import/02-one-or-many-assets.md#applications-on-a-server)).

| Page | What it covers |
|---|---|
| [Report formats](01-report-formats.md) | All 143 scanners by category, with their file types and earlier names |
| [API connectors](02-api-connectors.md) | The 49 API connectors, two of them for the asset inventory *(new in 1.1.23)*, and 7 report-file connectors, with their settings |

On **Intake › Connected tools**, the **Tool catalog** shows the same tools as cards: search for a tool, then click
**Connect to the API** or **Collect report files** ([Scanner connectors](../connectors/02-scanner-connectors.md)). On
**Intake › Upload scan**, the **Scan type** picker lists the same scanners for an upload
([One asset or many assets](../import/02-one-or-many-assets.md)).

## Related sections

* [Upload Data](../import/README.md): uploads, spreadsheets, custom formats, scan updates.
* [Connectors](../connectors/README.md): set up API connectors and report-file connectors.
* [Automation & API](../automation/README.md): send reports from CI/CD pipelines.
