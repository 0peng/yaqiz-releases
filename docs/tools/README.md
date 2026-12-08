# Supported Tools

[Documentation](../README.md)

Yaqiz reads the reports of 143 tools and formats, from network and web scanners to code, dependency, secret, cloud and
container scanners, penetration tests and bug bounty programs. It pulls findings from 49 tool APIs, and it collects the
report files of every supported tool from web servers, shared folders, S3 buckets and CI systems. The pages of this
section list them all, with the file types and the settings each one needs. They are generated from the parser and
connector registries of Yaqiz 1.1.13; 1.1.14, 1.1.15 and 1.1.16 add no format and no connector, so the lists hold for
1.1.16 too. *(New in 1.1.23:)* **ManageEngine ServiceDesk Plus** and **ManageEngine Endpoint Central**, in the new group
**Asset inventory**, bring the API connectors to 49 ([Asset inventory](02-api-connectors.md#asset-inventory)). *(New in
1.1.15:)* Microsoft Defender for Endpoint and CrowdStrike Falcon Spotlight create their devices as endpoints or servers
and set when each device was last seen ([Endpoints](../assets/08-endpoints.md#how-endpoints-get-into-yaqiz)). The
findings of the software inventory carry the tool **Yaqiz software check**; it is not a report format and cannot be
imported. *(New in 1.1.14:)* Generic Findings Import spreadsheets take a **Port** column, and host-based connectors
route the findings of a server to the applications on it ([Applications on a
server](../import/02-one-or-many-assets.md#applications-on-a-server)).

| Page | What it covers |
|---|---|
| [Report formats](01-report-formats.md) | All 143 report formats by category, with their file types and other names |
| [API connectors](02-api-connectors.md) | The 49 API connectors and 7 report-file connectors, with their settings |

On **Connect › Upstream**, the **Tool catalog** shows the same tools as cards: search for a tool, then click **Connect
to the API** or **Collect report files** ([Scanner connectors](../connectors/02-scanner-connectors.md)). On
**Connect › Import › Add Findings**, the **Scan type** picker lists the same formats for an upload
([One asset or many assets](../import/02-one-or-many-assets.md)).

## Related sections

* [Import Data](../import/README.md): uploads, spreadsheets, Universal Parser, re-imports.
* [Connectors](../connectors/README.md): set up API connectors and report-file connectors.
* [Automation & API](../automation/README.md): send reports from CI/CD pipelines.
