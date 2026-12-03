# Import Data

[Documentation](../README.md)

Findings come into Yaqiz from the reports of your scanners, from penetration test and audit spreadsheets, from formats
you teach Yaqiz yourself, from CI/CD pipelines and from connectors. This section explains how an import works, how one
report reaches one asset or many, how to bring in spreadsheets and Word reports, how a re-import keeps a test up to
date and closes what was fixed, and where to see what each import did. Written for Yaqiz 1.1.16, which changes
nothing in this section; what is new in 1.1.15 is marked *(new in 1.1.15)*. To add or change endpoints themselves from a
spreadsheet, see [Endpoint uploads](../assets/08-endpoints.md#inventory--endpoints--uploads) *(new in 1.1.16)*.

| Page | What it covers |
|---|---|
| [Introduction to importing](01-introduction.md) | Ways findings get in, where they land, what happens to them |
| [One asset or many assets](02-one-or-many-assets.md) | One asset, **Many assets**, new hosts as servers or endpoints *(new in 1.1.15)*, applications on a server, checks, background imports |
| [Excel, Word and CSV findings](03-spreadsheets-and-word.md) | Templates, columns, host, Port and Asset columns |
| [Universal Parser](04-universal-parser.md) | Teach Yaqiz a CSV, JSON or XML format without code |
| [Re-imports and closing fixed findings](05-reimport.md) | Matching, reopening and closing, and the safeguards |
| [Import History](06-import-history.md) | The list of tests, the import timeline, what each count opens |

New in 1.1.15: **Many assets** creates the hosts that match no asset as **Servers** or **Endpoints**; every import
sets the asset's **Last seen**, and brings the software check's findings of the asset up to date. The software
inventory has its own uploads, under **Inventory › Software › Uploads**
([Software inventory and CVE matching](../assets/07-software-inventory.md#upload-a-software-list)).

New in 1.1.14: **Many assets** imports and connector syncs send each finding to the application on a server whose
port, host name or URL path it was found on, and match servers by the IP addresses and host names of your asset
inventory; the preview warns about addresses that two assets share and applications that cannot be told apart;
**Check matches** works for reports of any size; **Background imports from the UI** switches **Run in background**
on; spreadsheets take a **Port** column.

New in 1.1.13: spreadsheets with IP, DNS, host name, FQDN or NetBIOS columns reach the right asset with **Many
assets**; Qualys and Tenable exports are no longer read as generic findings; scans set the operating system of the
servers they cover.

## Related sections

* [Connectors](../connectors/README.md): pull findings from tool APIs and report files on a schedule.
* [Supported Tools](../tools/README.md): every report format and API connector.
* [Automation & API](../automation/README.md): import from CI/CD pipelines with an API token.
* [Triage Findings](../findings/README.md): work through the findings once they are in.
* [Model Your Assets](../assets/README.md): organizations, assets, engagements and tests.
