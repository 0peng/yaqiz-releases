# One asset or many assets

[Documentation](../README.md) › [Import Data](README.md)

A report goes either to one asset, or, with **Many assets**, to many assets at once: each server's findings land on
the asset of that server. This page explains both uploads on **Connect › Import › Add Findings**, how **Many assets**
matches hosts to assets, what **Check matches** shows, and when an import runs in the background. For what happens to
each finding during an import, see [Introduction to importing](01-introduction.md). To update an existing test, see
[Re-imports and closing fixed findings](05-reimport.md).

## Choose the destination

Under **2. Destination** on **Add Findings**, choose one of:

| Destination | What it does |
|---|---|
| **Import** | Creates a new test with the findings, in one engagement of one asset. |
| **Reimport** | Updates an existing test: closes what is gone, adds what is new ([Re-imports](05-reimport.md)). |
| **Many assets** | Sends each host's findings to its own asset, matched by IP address, host name or Asset column. |

![Add findings page with Generic Findings Import chosen and its template links, the destinations Import,
Reimport and Many assets, and the CI/CD command](../user-guide/images/03-add-findings.png)

## Import into one asset

1. Go to **Connect › Import › Add Findings**. You can also click **Import scan** on an asset or engagement page, which
   fills in the destination for you.
2. Under **1. Scan report**, open **Scan type** and type part of the tool's name or a file extension. The list is
   grouped by category and shows the file types of each format; a box below the picker describes the chosen one.
3. Drop the report onto the upload box, or click **Choose a file**. If the extension does not match the scan type, a
   warning says that the file may not parse.
4. Under **2. Destination**, keep **Import** and either:
   * click **Choose engagement** and pick the **Engagement**, or
   * click **By name** and type the **Organization**, **Asset** and **Engagement**. Keep **Create the organization,
     asset and engagement if they do not exist** checked to create what is missing; otherwise the import fails when
     one of them does not exist.
5. Optionally enter a **Test title**. It defaults to the scan type.
6. Under **3. Options**, set what you need (see the table), then click **Import scan**.

| Option | What it does |
|---|---|
| **Scan date** | Date found of the new findings. Defaults to the date in the report, or today. |
| **Minimum severity** | Findings below this severity are skipped. |
| **Active**, **Verified** | **Not specified** keeps what the report says; **Yes** or **No** overrides it. |
| **Tags** | Tags for the test. **Also tag findings** and **Also tag locations / endpoints** copy them. |
| **Close old findings** | Closes findings of earlier imports of this tool in the engagement that the report lacks. |
| **Across the whole asset** | With **Close old findings**: looks in every engagement of the asset. |
| **Build, grouping and environment** | **Group findings by**, **Environment**, **Service**, **Version**, and more. |

Under **Build, grouping and environment** you find **Group findings by** (creates finding groups), **Environment**
(Development by default), **Service** (when several applications share one asset; matching and closing then stay
within that service), **Version**, **Branch / tag**, **Commit hash** and **Build ID**.

The **Import complete** card shows the **Created**, **Closed**, **Reactivated** and **Untouched** findings by severity
and the number of duplicates. **View test**, **Created findings** and **Closed findings** open them. The **Automate
from CI/CD** card next to the form shows the same import as a `curl` command
([CI/CD pipelines](../automation/02-ci-cd.md)).

## Many assets

A vulnerability report often covers a whole network. With **Many assets** you upload it once, and every asset owner
sees exactly the findings of their servers.

1. On **Add Findings**, choose the **Scan type** and the file as for any import.
2. Under **2. Destination**, choose **Many assets**.
3. Enter the **Engagement** that the findings go to on each asset. It is created on each asset that does not have it.
4. Optionally add organizations under **Only these organizations**. Only their assets are matched. Leave it empty to
   match assets in every organization you may import into.
5. Under **Hosts that match no asset**, keep **Leave them out (listed in the preview)**, or choose **Create an asset
   for each one in organization** and pick the organization.
6. Set the options. **Close old findings** works asset by asset and is off by default here. **Across the whole
   asset**, **Group findings by** and **Service** are not offered, so the section is called **Build and environment**.
7. Click **Check matches**. The check imports nothing: a **Preview** shows which asset each host's findings would go to.
8. Review the preview, then click **Import to N assets**, for example **Import to 4 assets**.

Changing the file or an option clears the preview, so what you import is always what you checked.

**Which reports.** Any scan type whose findings name their host: an IP address, a host name or a URL. Typical are
Qualys, Tenable Nessus and OpenVAS exports, and spreadsheets with a host column
([Excel, Word and CSV findings](03-spreadsheets-and-word.md#hosts-and-the-asset-column)). One issue seen on several
servers becomes one finding per server, with only that server's locations. Findings without a host are listed as
**(no host in the report)** and are not imported.

### How hosts are matched

The candidates are the assets you may import into, in the chosen organizations, so the preview never names an asset
you cannot see. Yaqiz tries the strongest evidence first: the IP address, then the full host name, then an IP address
in an asset's description, then the short host name. Letter case does not matter. **Matched by** in the preview says
which evidence decided:

| Matched by | The host goes to the asset… |
|---|---|
| **IP address** | whose name is the host's IP address or contains it, e.g. "Payroll (192.0.2.74)" |
| **Existing location** | that already has the host among its locations from earlier imports |
| **Host name** | whose name is the host's full host name, e.g. `srv01.example.com` |
| **IP address in description** | whose **Description** contains the host's IP address |
| **Short host name** | whose name is the first part of the host name: **srv01** for `srv01.example.com` |
| **Asset column** | named as the row's **Asset** column, in any letter case (spreadsheets and JSON) |
| **New asset** | that the import creates, with **Create an asset for each one** |

Evidence that fits several assets, such as two assets with the same short name, decides nothing, and Yaqiz tries the
next kind. A host whose evidence still points at more than one asset is not imported. So that your servers are found,
name each server's asset after its host name or IP address, or write the IP address into its **Description**
([Business context](../assets/06-business-context.md)).

### The preview

The first line sums up the check, for example "7 findings will go to 4 assets · 1 finding on 1 host matches no asset".
The table lists each asset with its **Organization**, **Hosts**, **Findings** (with the count per severity),
**Matched by** and **Engagement**: **New** when the asset does not have the engagement yet, **Exists** when it does. A
**New asset** badge marks the assets the import will create. Below the table, the preview lists what is left out:

* **No matching asset**: hosts that match no asset. To import them, choose **Create an asset for each one** and check
  again.
* **More than one possible asset**: hosts that match several assets, with the **Possible assets**. Choosing only some
  organizations can make the match unique.
* **Not allowed**: assets you may not import into, with the **Reason**.

![Preview of a Many assets import into the engagement Quarterly infrastructure scan: 7 findings will go to 4
assets, three matched by Existing location and one by Short host name, and one host under No matching
asset](../user-guide/images/03-many-assets.png)

**Download CSV** saves the preview with every row; the page shows at most 500 rows per list. With more than 10 assets,
**Filter assets or hosts** narrows the table. **Change options** takes you back to the form.

### Unmatched hosts and new assets

With **Create an asset for each one in organization**, each host that matches no asset gets a new asset in that
organization, named after its host name, or its IP address when it has none. You need the permission to add assets in
that organization. The new assets have only a name: give them owners and business context next
([Owners and members](../assets/04-owners-and-members.md), [Business context](../assets/06-business-context.md)).

### The result

**Import to N assets** imports each asset's findings exactly like an upload to that asset, with the same permissions,
deduplication, SLAs, rules and notifications. Each asset gets a new test in the engagement. The **Import complete** card
shows **Assets imported**, **Created**, **Closed** and **Duplicates**, and for each asset its counts and **View test**;
**Download CSV** saves the result. If an asset fails, the card is titled **Import finished with errors** and shows
the error on that asset's row; the other assets are imported all the same.

**Monthly uploads.** Import each new report into the same engagement with **Close old findings** on. On each asset,
Yaqiz then closes the findings of earlier imports of this tool in this engagement that the new report no longer lists.
A server missing from the report keeps its findings: a missing server does not prove that its findings were fixed.

## Run in background and the 8 MB limit

Turn on **Run in background** next to the import button to queue an import. Yaqiz first checks the destination and your
permissions, so a refusal shows at once; then the page shows **Import queued**. When the import ends, an in-app alert
tells you: "Background import finished" or "Background import failed" with the reason, or, for **Many assets**, "Import
finished: … on N assets" with the new and closed findings and how many were not imported.

Some imports always run in the background:

* every report larger than 8 MB;
* **Many assets** imports into more than 300 assets.

A **Many assets** report larger than 8 MB is too large to check first. Yaqiz says so and offers **Import without
checking**, which imports it in the background; the notification then lists the result. One upload can import into at
most 2,000 assets: for a larger report, choose only some organizations, or split the report.

The 8 MB limit protects the web server: a check and a direct import run while the browser waits. The server
administrator can change it with `YQ_SYNC_IMPORT_MB` in the `.env` file of the installation (in MB), then run
`docker compose up -d`. A larger value lets larger reports be checked first, but each such request keeps a web worker
busy for longer.

## From a script

The same uploads work through the REST API: `POST /api/v2/import-scan/` for one asset and
`POST /api/v2/import-scan/split/` for many assets, where `dry_run=true` only checks the matches. See
[CI/CD pipelines](../automation/02-ci-cd.md) and the [API queries](../support/03-api-queries.md#5-imports) of the
support guide.

## Related

* [Excel, Word and CSV findings](03-spreadsheets-and-word.md)
* [Re-imports and closing fixed findings](05-reimport.md)
* [Import History](06-import-history.md)
* [Troubleshooting imports](../support/05-troubleshooting.md#imports)
