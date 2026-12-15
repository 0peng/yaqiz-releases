# Supported Tools

[Documentation](../README.md)

Yaqiz reads the reports of 143 tools and formats, from network and web scanners to code, dependency, secret, cloud and
container scanners, penetration tests and bug bounty programs. It pulls findings or, *(new in 1.1.23)*, assets from 49
tool APIs, and it collects the report files of every supported tool from web servers, shared folders, S3 buckets and
CI systems. The pages of this section list them all, with the file types and the settings each one needs. Written for
Yaqiz 1.1.28, which also contains the changes of 1.1.27; what each release added is marked with its version, such as
*(new in 1.1.23)*. The lists are generated from the parser and connector registries of Yaqiz 1.1.13. Up to 1.1.28, no
release adds a report format, and only 1.1.23 adds connectors, so the lists hold for 1.1.28 too. *(New in 1.1.28:)*
**ManageEngine Endpoint Central** has the option **Owner from Endpoint Central**, which can make each computer's owner
the asset's business owner ([ManageEngine Endpoint Central](02-api-connectors.md#manageengine-endpoint-central)); the
findings of the SAST, SCA, Secrets, IaC and Container formats are filed in the category **Application**, even when
they name a product ([Categories](01-report-formats.md#categories)). *(New in 1.1.23:)*
**ManageEngine ServiceDesk Plus** and **ManageEngine Endpoint Central**, in the new group **Asset inventory**, bring
the API connectors to 49 ([Asset inventory](02-api-connectors.md#asset-inventory)). *(New in 1.1.19:)* a **Shared
folder** connector refuses a file pattern outside the imports folder when you save it
([Shared folder](02-api-connectors.md#shared-folder)). *(New in 1.1.15:)* Microsoft Defender for Endpoint and
CrowdStrike Falcon Spotlight create their devices as endpoints or servers and set when each device was last seen
([Endpoints](../assets/08-endpoints.md#how-endpoints-get-into-yaqiz)). The findings of the software inventory carry
the tool **Yaqiz software check**; it is not a report format and cannot be imported. *(New in 1.1.14:)* Generic
Findings Import spreadsheets take a **Port** column, and host-based connectors route the findings of a server to the
applications on it ([Applications on a server](../import/02-one-or-many-assets.md#applications-on-a-server)).

| Page | What it covers |
|---|---|
| [Report formats](01-report-formats.md) | All 143 report formats by category, with their file types and other names |
| [API connectors](02-api-connectors.md) | The 49 API connectors, two of them for the asset inventory *(new in 1.1.23)*, and 7 report-file connectors, with their settings |

On **Connect › Upstream**, the **Tool catalog** shows the same tools as cards: search for a tool, then click **Connect
to the API** or **Collect report files** ([Scanner connectors](../connectors/02-scanner-connectors.md)). On
**Connect › Import › Add Findings**, the **Scan type** picker lists the same formats for an upload
([One asset or many assets](../import/02-one-or-many-assets.md)).

## Related sections

* [Import Data](../import/README.md): uploads, spreadsheets, Universal Parser, re-imports.
* [Connectors](../connectors/README.md): set up API connectors and report-file connectors.
* [Automation & API](../automation/README.md): send reports from CI/CD pipelines.
