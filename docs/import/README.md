# Upload Data

[Documentation](../README.md)

Findings come into Yaqiz from the reports of your scanners, from penetration test and audit spreadsheets, from formats
you teach Yaqiz yourself, from CI/CD pipelines and from connectors. This section explains how an upload works, how one
report reaches one asset or many, how to bring in spreadsheets and Word reports, how **Update scan** keeps a scan up to
date and closes what was fixed, and where to see what each upload did. Written for Yaqiz 2.2.3, with the names its
menu and screens use since 2.0.0 ([what was renamed](../upgrade-notes.md#upgrading-to-200)); what each release added is
marked with its version, such as *(new in 1.1.24)*. To add or change endpoints themselves from a spreadsheet, see
[Endpoint uploads](../assets/08-endpoints.md#scope--endpoints--uploads) *(new in 1.1.16)*.

| Page | What it covers |
|---|---|
| [Introduction to uploading](01-introduction.md) | Ways findings get in, where they land, what happens to them, the controls that cover them *(new in 2.2.2)*, an owner by category *(new in 1.1.24)*, owners of new assets *(new in 1.1.28)*, permissions and size limits |
| [One asset or many assets](02-one-or-many-assets.md) | One asset, **Preview changes** *(new in 2.1.0)*, **Many assets**, new hosts as servers or endpoints *(new in 1.1.15)* and their owners *(new in 1.1.28)*, applications on a server, checks, background uploads |
| [Excel, Word and CSV findings](03-spreadsheets-and-word.md) | Templates, columns, the **Status** column *(new in 2.1.0)*, host, Port and Asset columns |
| [Custom formats](04-universal-parser.md) | Teach Yaqiz a CSV, JSON, XML or Excel *(new in 2.2.0)* format without code, status values and changing a value while it is read *(new in 2.2.0)*, and who may create and use custom formats |
| [Updating a scan and closing fixed findings](05-reimport.md) | Matching, reopening and closing, reports that say what is fixed *(new in 2.1.0)*, and the safeguards |
| [Scan history](06-import-history.md) | The list of scans (**Scope › Scans**), the upload history of a scan, what each count opens |

New in 2.2.2: when an approved control of the asset covers the vulnerabilities of a new finding, for example a web
application firewall that blocks the attack, the finding comes in with the lower risk
([What happens on upload](01-introduction.md#what-happens-on-upload)).

New in 2.2.0: **Custom formats** read Excel (`.xlsx`) reports, turn the values of a report's status column into open,
fixed or false positive, and can change a value while it is read, for example take "Critical" out of "P1-Critical"
([Custom formats](04-universal-parser.md)). New findings get their **Reachability** from the reports of Snyk, Semgrep,
Black Duck and govulncheck, or from a tag ([What happens on upload](01-introduction.md#what-happens-on-upload)). 2.2.1
changes nothing in this section.

New in 2.1.0: **Preview changes** on **Upload scan** shows what a report would create, close and reopen, and saves
nothing ([Preview changes](02-one-or-many-assets.md#preview-changes-new-in-210)). **Update scan** closes a finding that
the report itself marks as fixed, as a false positive or as not open, and reopens an **Inactive** finding that the
report lists as open ([When the report says what is
fixed](05-reimport.md#when-the-report-says-what-is-fixed-new-in-210)). A spreadsheet or Word report can say so in a
**Status** column ([The Status column](03-spreadsheets-and-word.md#the-status-column-new-in-210)).

New in 2.0.0: the upload pages are in the **Intake** section of the menu: **Intake › Upload scan** and **Intake ›
Custom formats**. Scan history is no longer in the menu: it was the same page as **Scope › Scans**, which **Scan
history** on the upload page still opens ([Scan history](06-import-history.md)). Scripts and pipelines use `/api/v3/`
with the names the app uses: `upload/`, `upload/update/` and `upload/split/`, with `upload_format`, `assessment`,
`assessment_name`, `scan` and `scan_name` (1.x: `import-scan/`, `reimport-scan/`, `scan_type`, `engagement`,
`engagement_name`, `test` and `test_title`); scripts written for `/api/v2/` keep working while the 1.x API is on
([One asset or many assets](02-one-or-many-assets.md#from-a-script), [Updating a scan](05-reimport.md)). On a scan's
page, the **Matching policy** card is called **Match rules**, and the upload page needs the permission `upload.scan`
(`import.scan` in 1.x). The role API_Importer is called **Uploader**.

New in 1.1.30: deleting a scan, an assessment or findings also removes from the asset the locations (host names, IP
addresses, URLs) that only those findings reported, so **Many assets** no longer matches a host to an asset through a
deleted scan ([How hosts are matched](02-one-or-many-assets.md#how-hosts-are-matched),
[The scan page](06-import-history.md#the-scan-page)).

New in 1.1.29: the pages use Yaqiz's own words. Connect › Import › Add Findings is **Connect › Upload › Upload scan**,
with the destinations **New scan**, **Update scan** and **Many assets**; Import History is **Scan history**, and
Universal Parser is **Custom formats**. Engagements are **assessments** and tests are **scans**; the options Active and
Verified are **Open** and **Confirmed**, and Group findings by is **Bundle findings by**. Each scanner has one name,
such as **Trivy** or **Generic findings file**; the earlier names still work in uploads, pipelines and connectors, and
an update of a scan may use any name of its scanner
([Report formats](../tools/01-report-formats.md), [Updating a scan](05-reimport.md)). Custom formats are named
"*label* (custom format)" ([Custom formats](04-universal-parser.md)). The browser addresses are `/upload`, `/scans`
and `/custom-formats`; the old ones open the new pages. The API does not change.

New in 1.1.28: an asset that an upload creates, by name or with **Many assets**, gets its owners from the default
owner rules before its findings are routed, and is announced with an **Asset added** notification
([Unmatched hosts and new assets](02-one-or-many-assets.md#unmatched-hosts-and-new-assets)). New findings go to the
asset's Server, **Database** or Application owner, or a team, only when that owner can see them; otherwise they have
**No owner** ([What happens on upload](01-introduction.md#what-happens-on-upload)). Findings of code and dependency
scanners (SAST, SCA, secrets, IaC and container tools) are filed as **Application**
([Categories](../findings/01-introduction.md#categories)). A scan update that reopens a finding routes it again
([How findings are matched](05-reimport.md#how-findings-are-matched)).

New in 1.1.26: while Finding groups (now **Bundles**) is turned off under **Settings › System settings**, the
upload page offers no Group findings by (now **Bundle findings by**), and its section is called **Build and
environment** ([One asset or many assets](02-one-or-many-assets.md#upload-to-one-asset)).

New in 1.1.24: vulnerability routing, on by default, gives every new finding of an upload, a scan update or a
connector sync an owner by its category, such as the asset's **Server owner** or **Application owner**
([Vulnerability routing](../administration/10-vulnerability-routing.md#when-routing-runs)). Installed programs, such as
browsers and Java runtimes, get the new category **Software** ([Categories](../findings/01-introduction.md#categories)).

New in 1.1.23: a scan no longer replaces an operating system that came from an upload or an inventory connector
([Operating system and end of life](../assets/05-operating-system-and-end-of-life.md#where-the-operating-system-comes-from)).

New in 1.1.21: you see only the upload pages and buttons you may use. The upload page and the buttons that upload or
update a scan need "Import and reimport scan reports" (since 1.1.29 "Upload scans and update scans"); opened without
it, the upload page names the permission, or says that Yaqiz is view only while no valid license is installed
([View only](../administration/05-license.md#view-only)). **Many assets** offers to create assets only to those who
may add them, and the custom format editor opens only for those who may manage custom formats.

New in 1.1.19: choosing a CSV sample in the custom format editor clears the **Items path** or **Item element**, and a
custom format created through the API needs the **Title**, **Severity** and **Description** mappings, as in the
editor.

New in 1.1.15: **Many assets** creates the hosts that match no asset as **Servers** or **Endpoints**; every upload
sets the asset's **Last seen**, and brings the software check's findings of the asset up to date. The software
inventory has its own uploads, under **Scope › Software › Uploads**
([Software inventory and CVE matching](../assets/07-software-inventory.md#upload-a-software-list)).

New in 1.1.14: **Many assets** uploads and connector syncs send each finding to the application on a server whose
port, host name or URL path it was found on, and match servers by the IP addresses and host names of your asset
inventory; the preview warns about addresses that two assets share and applications that cannot be told apart;
**Check matches** works for reports of any size; **Background uploads from the UI** switches **Run in background**
on; spreadsheets take a **Port** column.

New in 1.1.13: spreadsheets with IP, DNS, host name, FQDN or NetBIOS columns reach the right asset with **Many
assets**; Qualys and Tenable exports are no longer read as generic findings; scans set the operating system of the
servers they cover.

## Related sections

* [Connectors](../connectors/README.md): pull findings from tool APIs and report files on a schedule.
* [Supported Tools](../tools/README.md): every report format and API connector.
* [Automation & API](../automation/README.md): upload from CI/CD pipelines with an API token.
* [Triage Findings](../findings/README.md): work through the findings once they are in.
* [Model Your Assets](../assets/README.md): organizations, assets, assessments and scans.
