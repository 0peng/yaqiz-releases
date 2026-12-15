# Import Data

[Documentation](../README.md)

Findings come into Yaqiz from the reports of your scanners, from penetration test and audit spreadsheets, from formats
you teach Yaqiz yourself, from CI/CD pipelines and from connectors. This section explains how an import works, how one
report reaches one asset or many, how to bring in spreadsheets and Word reports, how a re-import keeps a test up to
date and closes what was fixed, and where to see what each import did. Written for Yaqiz 1.1.28, which also contains
the changes of 1.1.27; what each release added is marked with its version, such as *(new in 1.1.24)*. To add or change
endpoints themselves from a spreadsheet, see [Endpoint uploads](../assets/08-endpoints.md#inventory--endpoints--uploads)
*(new in 1.1.16)*.

| Page | What it covers |
|---|---|
| [Introduction to importing](01-introduction.md) | Ways findings get in, where they land, what happens to them, an owner by category *(new in 1.1.24)*, owners of new assets *(new in 1.1.28)*, permissions and size limits |
| [One asset or many assets](02-one-or-many-assets.md) | One asset, **Many assets**, new hosts as servers or endpoints *(new in 1.1.15)* and their owners *(new in 1.1.28)*, applications on a server, checks, background imports |
| [Excel, Word and CSV findings](03-spreadsheets-and-word.md) | Templates, columns, host, Port and Asset columns |
| [Universal Parser](04-universal-parser.md) | Teach Yaqiz a CSV, JSON or XML format without code, and who may create and use parsers |
| [Re-imports and closing fixed findings](05-reimport.md) | Matching, reopening and closing, and the safeguards |
| [Import History](06-import-history.md) | The list of tests, the import timeline, what each count opens |

New in 1.1.28: an asset that an import creates, by name or with **Many assets**, gets its owners from the default
owner rules before its findings are routed, and is announced with an **Asset added** notification
([Unmatched hosts and new assets](02-one-or-many-assets.md#unmatched-hosts-and-new-assets)). New findings go to the
asset's Server, **Database** or Application owner, or a team, only when that owner can see them; otherwise they have
**No owner** ([What happens on import](01-introduction.md#what-happens-on-import)). Findings of code and dependency
scanners (SAST, SCA, secrets, IaC and container tools) are filed as **Application**
([Categories](../findings/01-introduction.md#categories)). A re-import that reactivates a finding routes it again
([How findings are matched](05-reimport.md#how-findings-are-matched)).

New in 1.1.26: while **Finding groups** is turned off under **Settings › System Settings**, **Add Findings** offers no
**Group findings by**, and its section is called **Build and environment**
([One asset or many assets](02-one-or-many-assets.md#import-into-one-asset)).

New in 1.1.24: vulnerability routing, on by default, gives every new finding of an import, a re-import or a connector
sync an owner by its category, such as the asset's **Server owner** or **Application owner**
([Vulnerability routing](../administration/10-vulnerability-routing.md#when-routing-runs)). Installed programs, such as
browsers and Java runtimes, get the new category **Software** ([Categories](../findings/01-introduction.md#categories)).

New in 1.1.23: a scan no longer replaces an operating system that came from an upload or an inventory connector
([Operating system and end of life](../assets/05-operating-system-and-end-of-life.md#where-the-operating-system-comes-from)).

New in 1.1.21: you see only the import pages and buttons you may use. **Add Findings**, **Import scan** and
**Reimport** need "Import and reimport scan reports"; opened without it, **Add Findings** names the permission, or says
that Yaqiz is view only while no valid license is installed ([View only](../administration/05-license.md#view-only)).
**Many assets** offers to create assets only to those who may add them, and the **Universal Parser** editor opens only
for those who may manage parsers.

New in 1.1.19: choosing a CSV sample in the **Universal Parser** clears the **Items path** or **Item element**, and a
parser created through the API needs the **Title**, **Severity** and **Description** mappings, as in the editor.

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
