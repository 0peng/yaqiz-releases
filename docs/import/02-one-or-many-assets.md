# One asset or many assets

[Documentation](../README.md) › [Upload Data](README.md)

A report goes either to one asset, or, with **Many assets**, to many assets at once: each server's findings land on
the asset of that server. This page explains both uploads on **Intake › Upload scan**, how **Preview changes** shows
what an upload would do *(new in 2.1.0)*, how **Many assets** matches hosts to assets, how findings reach the
applications on a server *(new in 1.1.14)*, what **Check matches** shows, and when an upload runs in the background. For
what happens to each finding during an upload, see [Introduction to uploading](01-introduction.md). To update an
existing scan, see [Updating a scan and closing fixed findings](05-reimport.md).

## Choose the destination

Under **2. Destination** on **Upload scan**, choose one of:

| Destination | What it does |
|---|---|
| **New scan** | Creates a new scan with the findings, in one assessment of one asset. |
| **Update scan** | Updates an existing scan: closes what is gone, adds what is new ([Updating a scan](05-reimport.md)). |
| **Many assets** | Sends each host's findings to its own asset, matched by IP address, host name or Asset column. |

![Upload scan page with Generic findings file chosen and its template links, the destinations New scan,
Update scan and Many assets, and the pipeline command](../user-guide/images/03-add-findings.png)

## Upload to one asset

1. Go to **Intake › Upload scan**. You can also click **Upload scan** on an asset or assessment page, which
   fills in the destination for you.
2. Under **1. Scan report**, open **Scan type** and type part of the tool's name or a file extension. The list is
   grouped by category and shows the file types of each scanner and, after **Also:**, the names it had until 1.1.28;
   a box below the picker describes the chosen one.
3. Drop the report onto the upload box, or click **Choose a file**. If the extension does not match the scanner, a
   warning says that the file may not parse.
4. Under **2. Destination**, keep **New scan** and either:
   * click **Choose an assessment** and pick the **Assessment**, or
   * click **By name** and type the **Organization**, **Asset** and **Assessment**. Keep **Create the organization,
     asset and assessment if they do not exist** checked to create what is missing; otherwise the upload fails when
     one of them does not exist.
5. Optionally enter a **Scan title**. It defaults to the scan type.
6. Under **3. Options**, set what you need (see the table), then click **Upload scan**. *(new in 2.1.0)* To see first
   what the upload would do, click **Preview changes** ([below](#preview-changes-new-in-210)).

| Option | What it does |
|---|---|
| **Scan date** | Date found of the new findings. Defaults to the date in the report, or today. |
| **Minimum severity** | Findings below this severity are skipped. |
| **Open**, **Confirmed** | **Not specified** keeps what the report says; **Yes** or **No** overrides it. A finding that the report calls fixed or a false positive stays closed all the same. |
| **Tags** | Tags for the scan. **Also tag findings** and **Also tag locations / endpoints** copy them. |
| **Close old findings** | Closes findings of earlier uploads of the same scanner in the assessment that the report lacks. |
| **Across the whole asset** | With **Close old findings**: looks in every assessment of the asset. |
| **Build, bundles and environment** | **Bundle findings by**, **Environment**, **Service**, **Version**, and more. |

Under **Build, bundles and environment** you find **Bundle findings by** (creates bundles), **Environment**
(Development by default), **Service** (when several applications share one asset; matching and closing then stay
within that service), **Version**, **Branch**, **Commit** and **Build ID**. *(Changed in 1.1.26)* While **Bundles** is
turned off under **Settings › System settings**, **Bundle findings by** is not offered and the section is called
**Build and environment**.

The **Upload complete** card shows the **Created**, **Closed**, **Reopened** and **Untouched** findings by severity
and the number of duplicates. **View scan**, **Created findings** and **Closed findings** open them. The **Automate
from a pipeline** card next to the form shows the same upload as a `curl` command
([CI/CD pipelines](../automation/02-ci-cd.md)).

### Preview changes *(new in 2.1.0)*

**Preview changes**, above the upload button, shows what a report would do before you upload it, for a **New scan** and
for an **Update scan**. Use it with a scanner you upload for the first time, and before an update that may close many
findings.

1. Choose the report, the destination and the options as for an upload.
2. Click **Preview changes**. Yaqiz runs the upload and takes all of it back, so nothing is saved: no finding, scan or
   asset, no entry in the scan history, no notification, playbook or ticket.
3. Read the card **Import preview** (**Update preview** for an update). It says "Nothing was imported." and shows, by
   severity, how many findings the upload would have **Created**, **Closed**, **Reopened** and left **Untouched**, how
   many of the new ones are duplicates, and its warnings.
4. Click **Upload scan** or **Update scan** to upload the report. If you change the file or an option instead, preview
   again: the card does not follow by itself.

* **The same permissions** as for the upload are needed, also for an organization, asset or assessment that the upload
  would create.
* **Reports up to 8 MB.** The preview runs while you wait, even with **Run in background** on, so it takes reports up to
  the [8 MB limit](#run-in-background-and-the-8-mb-limit).
* **No card appears** when the report is larger, or when the upload itself would be refused: the file is not a report of
  the chosen scanner, for example, or you may not upload there. The card of an earlier preview then stays on the page,
  so click **Dismiss** on it before you preview another file.
* **Many assets** has a check of its own, **Check matches** ([below](#many-assets)). It shows which asset each host's
  findings would go to, not how many of them are new.

## Many assets

A vulnerability report often covers a whole network. With **Many assets** you upload it once, and each server's
findings land on that server's own asset, where they go to its owners and are seen by those who may see that asset.

1. On **Upload scan**, choose the **Scan type** and the file as for any upload.
2. Under **2. Destination**, choose **Many assets**.
3. Enter the **Assessment** that the findings go to on each asset. It is created on each asset that does not have it.
4. Optionally add organizations under **Only these organizations**. Only their assets are matched. Leave it empty to
   match assets in every organization you may upload into.
5. Under **Hosts that match no asset**, keep **Leave them out (listed in the preview)**, or choose **Create an asset
   for each one in organization**, pick the organization and, *(new in 1.1.15)*, whether the new assets are
   **Servers** (the default) or **Endpoints**.
6. Set the options. **Close old findings** works asset by asset and is off by default here. **Across the whole
   asset**, **Bundle findings by** and **Service** are not offered, so the section is called **Build and environment**.
7. Click **Check matches**. The check uploads nothing: a **Preview** shows which asset each host's findings would go to.
8. Review the preview, then click **Upload to N assets**, for example **Upload to 4 assets**.

Changing the file or an option clears the preview, so what you upload is always what you checked.

**Which reports.** Any scanner whose findings name their host: an IP address, a host name or a URL. Typical are
Qualys, Tenable Nessus and OpenVAS exports, and spreadsheets with a host column
([Excel, Word and CSV findings](03-spreadsheets-and-word.md#hosts-and-the-asset-column)). One issue seen on several
servers becomes one finding per server, with only that server's locations. Findings without a host are listed as
**(no host in the report)** and are not uploaded.

### How hosts are matched

The candidates are the assets you may upload into, in the chosen organizations, so the preview never names an asset
you cannot see. Yaqiz tries the strongest evidence first: the IP address, then the full host name, then an IP address
in an asset's description, then the short host name. Letter case does not matter. **Matched by** in the preview says
which evidence decided:

| Matched by | The host goes to the asset… |
|---|---|
| **IP address** | whose name is the host's IP address or contains it, e.g. "Payroll (192.0.2.74)" |
| **IP address (asset inventory)** | that has the address from the asset inventory: the `ip_addresses` column of a bulk change, or an address the upgrade to 1.1.14 took from its description *(new in 1.1.14)* |
| **Existing location** | that already has the host among its locations from earlier uploads |
| **Host name** | whose name is the host's full host name, e.g. `srv01.example.com` |
| **Host name (asset inventory)** | that has the host name from the `hostnames` column of a bulk change *(new in 1.1.14)* |
| **Host name of an application**, **IP address of an application** | the server of an application that has this host name or address of its own, e.g. `hr.example.com` *(new in 1.1.14)* |
| **IP address in description** | whose **Description** contains the host's IP address |
| **Short host name** | whose name is the first part of the host name: **srv01** for `srv01.example.com` |
| **Short host name (asset inventory)** | that has a host name from the asset inventory with that first part *(new in 1.1.14)* |
| **Asset column** | named as the row's **Asset** column, in any letter case (spreadsheets and JSON) |
| **New asset** | that the upload creates, with **Create an asset for each one** |

Evidence that fits several assets, such as two assets with the same short name, decides nothing, and Yaqiz tries the
next kind. A host whose evidence still points at more than one asset is not uploaded. So that your servers are found,
give each server its IP addresses and host names with the `ip_addresses` and `hostnames` columns of a bulk change *(new
in 1.1.14)*
([Addresses, owners and applications](../assets/02-hierarchy-and-change-plans.md#addresses-owners-and-applications)), or
name its asset after its host name or IP address. An IP address written in an asset's **Description** still matches, at
the third level. An application is never matched by its own name, addresses or locations: it is reached through its
server, as below.

*(Changed in 1.1.30)* An asset keeps a location of its findings only while one of its findings still reports it:
deleting a scan, an assessment or findings also removes the hosts that only they reported, so a host of a deleted scan
no longer matches by **Existing location**. Locations that deletes before 1.1.30 left on assets still match until they
are removed with the command `prune_location_links` ([Upgrading to 1.1.30](../upgrade-notes.md#upgrading-to-1130)).

### Applications on a server

*(new in 1.1.14)* One server often runs several applications, each with its own owners: a payroll API on port 8443, an
HR portal on the virtual host `hr.example.com`, an intranet under `https://192.0.2.20/intranet`. In Yaqiz, each is an
asset of type `application` whose parent is the server, told apart by a port, a host name or a URL path (its
identifiers, set with a bulk change:
[Addresses, owners and applications](../assets/02-hierarchy-and-change-plans.md#addresses-owners-and-applications)).
Once a host is matched to a server, each of its findings goes on to the application it was found on:

1. **Only findings on a service move.** A finding with a URL location names a service: network scanners (Nessus and
   Tenable, Qualys, Rapid7, OpenVAS) write `https://192.0.2.20:8443` for a finding on a port, web scanners the page's
   URL, and a spreadsheet its **Url** or **Port** column. A finding without one stays on the server: missing patches,
   the operating system and installed software belong to the server.
2. **An identifier fits** when its port is the finding's port (80 for `http`, 443 for `https` when the URL has none),
   its host name is the finding's host, and its URL path is the start of the finding's path, at a `/`, in any letter
   case. A URL identifier written on one of the server's own addresses or names fits all of them: an application at
   `https://192.0.2.20/intranet` also gets a finding on `https://srv01.example.com/intranet/docs`.
3. **The most specific fit wins**: the longest URL path, then a host name over none, then a port over none. A finding
   that no identifier fits stays on the server.
4. **A tie stays on the server.** When two applications fit a finding equally well, for example both have port 8443,
   the finding stays on the server and the preview warns.

One issue seen on two ports of two applications becomes one finding on each. An application never takes its
operating system from the server's host. Only applications you may upload into are considered; the findings of
another application stay on the server. An upload into one asset (**New scan** or **Update scan**) still goes to the
asset you choose.

The **Matched by** column of the preview says where each finding goes, and **on** names the server:

| Matched by | The findings went to the application… |
|---|---|
| **Application port 8443** on srv01.example.com | whose port is 8443 |
| **Application host name hr.example.com** on srv01.example.com | whose host name is `hr.example.com` |
| **Application URL https://192.0.2.20/intranet** on srv01.example.com | whose URL path starts the finding's URL |

![Preview of a Many assets upload into the assessment Quarterly infrastructure scan: 6 findings will go to 6 assets,
three of them applications of fin-web-01.example.com matched by Application URL https://192.0.2.41/portal, Application
port 8443 and Application host name treasury.example.com, three servers matched by IP address (asset inventory), and one
host under No matching asset](../images/import-many-assets-applications.png)

Connector syncs route the findings of a server to its applications the same way
([Scanner connectors](../connectors/02-scanner-connectors.md#what-a-sync-does)).

### The preview

The first line sums up the check, for example "7 findings will go to 4 assets · 1 finding on 1 host matches no asset".
The table lists each asset with its **Organization**, **Hosts**, **Findings** (with the count per severity),
**Matched by** and **Assessment**: **New** when the asset does not have the assessment yet, **Exists** when it does. A
**New server** or **New endpoint** badge *(new in 1.1.15)* marks the assets the upload will create (**New asset** when
they get no type). Below the table, the preview lists what is left out:

* **No matching asset**: hosts that match no asset. To upload them, choose **Create an asset for each one** and check
  again.
* **More than one possible asset**: hosts that match several assets, with the **Possible assets**. Choosing only some
  organizations can make the match unique.
* **Not allowed**: assets you may not upload into, with the **Reason**.
* **Warnings** *(new in 1.1.14)*: what keeps findings from their asset, each with its fix:
  * "192.0.2.21 belongs to 2 assets (srv02.example.com, srv04.example.com): its 3 findings cannot be routed and are
    left out. Keep the address or host name on one asset only."
  * "Payroll API and Timesheets on srv01.example.com share the port 8443 and cannot be told apart: 2 findings stay on
    the server. Give each application its own port, host name or URL path."

  Several applications on one IP address with their own ports, host names or paths are expected and get no warning.

![Preview of a Many assets upload into the assessment Quarterly infrastructure scan: 7 findings will go to 4
assets, three matched by Host name and one by Short host name, and one host under No matching
asset](../user-guide/images/03-many-assets.png)

**Download CSV** saves the preview with every row; the page shows at most 500 rows per list. With more than 10 assets,
**Filter assets or hosts** narrows the table. **Change options** takes you back to the form.

### Unmatched hosts and new assets

With **Create an asset for each one in organization**, each host that matches no asset gets a new asset in that
organization, named after its host name, or its IP address when it has none. *(new in 1.1.15)* The choice after **as**
gives the new assets the type **Server** or **Endpoint**: a report of workstations, such as an endpoint scan, creates
endpoints that appear on **Scope › Endpoints › All** ([Endpoints](../assets/08-endpoints.md)). You need the
permission to add assets in that organization. *(new in 1.1.21)* The organization list offers only such
organizations, and without that permission anywhere, **Create an asset for each one in organization** is not offered.
The new assets start with a name, the type you chose and, when the report states one, the operating system.

*(new in 1.1.28)* Before their findings are routed, the default owner rules give the new assets the owners they match,
for example "Linux servers → Linux team" ([Default owners](../administration/11-default-owners.md)). Check the owners
no rule gave, and add business context next ([Owners and members](../assets/04-owners-and-members.md),
[Business context](../assets/06-business-context.md)). While an asset has no **Server owner**, **Database owner** or
**Application owner**, the findings whose category goes to that role get no owner, unless the route names a usable
**If nobody can take it** team; once you set the role, the open findings of its categories get it
([When routing runs](../administration/10-vulnerability-routing.md#when-routing-runs)). **Scope › Assets › Data
quality** lists the assets without an owner ([Data quality](../assets/09-data-quality.md)).

*(new in 1.1.28)* The upload announces the new assets with the **Asset added** notification: one for each asset when it
creates up to 10, one per organization when it creates more
([Asset added](../connectors/04-notifications.md#asset-added-new-in-1128)).

**Last seen** *(new in 1.1.15)*. Every upload, to one asset or to many, sets the **Last seen** of each asset it reaches
to the report's scan date, or to the time of the upload when the scan date is today or not given. It never moves back,
so uploading an old report leaves a later date ([Endpoints](../assets/08-endpoints.md#last-seen)).

### The result

**Upload to N assets** uploads each asset's findings exactly like an upload to that asset, with the same permissions,
deduplication, SLAs, owners by category *(new in 1.1.24)*, playbooks and notifications. Each asset gets a new scan in the
assessment. The **Upload complete** card shows **Assets**, **Created**, **Closed** and **Duplicates**, and for each
asset its counts and **View scan**; **Download CSV** saves the result. If an asset fails, the card is titled
**Upload finished with errors** and shows the error on that asset's row; the other assets are uploaded all the same.

**Monthly uploads.** Upload each new report into the same assessment with **Close old findings** on. On each asset,
Yaqiz then closes the findings of earlier uploads of this scanner in this assessment that the new report no longer
lists. A finding that the report lists as fixed counts as listed, so the earlier one stays open: leave fixed findings
out of the export ([When the report says what is fixed](05-reimport.md#when-the-report-says-what-is-fixed-new-in-210)).
A server missing from the report keeps its findings: a missing server does not prove that its findings were fixed.

## Run in background and the 8 MB limit

Turn on **Run in background** next to the upload button to queue an upload. Yaqiz first checks the destination and
your permissions, so a refusal shows at once; then the page shows **Upload queued**. When the upload ends, an in-app
alert tells you: "Background scan upload finished: …" or "Background scan upload failed" with the reason (for an
update, "Background scan update …"), or, for **Many assets**, "Upload finished: … on N assets" with the new and closed
findings and how many were not added.

*(new in 1.1.14)* **Run in background** starts switched on when an administrator has switched on **Background uploads
from the UI** (**Settings › System settings**, section **Uploads**). You can still switch it off for one upload. In
1.1.13 and earlier that setting had no effect on the upload page.

Some uploads always run in the background:

* every report larger than 8 MB;
* **Many assets** uploads into more than 300 assets.

### Checking a large report

*(new in 1.1.14)* **Check matches** works for a report of any size. A **Many assets** report larger than 8 MB is checked
by the background worker instead of while you wait:

1. Click **Check matches**. The card **Checking matches…** shows the file, its size and the time it has waited. It
   says whether the check is still queued or the worker is matching the hosts; a large report takes a few minutes.
2. The **Preview** appears in its place when the check is done, exactly as for a smaller report. Review it and click
   **Upload to N assets**; that upload runs in the background.
3. **Cancel** stops the check. Leaving the page, changing the file or changing an option cancels it too, and nothing is
   uploaded.

If the check fails, the card **The check failed** shows the reason; **Check again** starts a new check. When the check
stays queued for more than a minute, the card points administrators to **Settings › System status** (the background
worker may not be running). The server keeps a check for at most a day. In 1.1.13 such a report could not be checked:
the page offered **Import without checking** instead.

One upload can go to at most 2,000 assets: for a larger report, choose only some organizations, or split the report.

The 8 MB limit protects the web server: a check, a preview *(new in 2.1.0)* and a direct upload run while the browser
waits. The server administrator can change it with `YQ_SYNC_IMPORT_MB` in the `.env` file of the installation (in MB),
then run `docker compose up -d`. A larger value lets larger reports be checked and previewed while you wait, but each
such request keeps a web worker busy for longer.

## From a script

The same uploads work through the REST API: `POST /api/v3/upload/` for one asset and
`POST /api/v3/upload/split/` for many assets, where `dry_run=true` only checks the matches. A check of a report
larger than 8 MB, or one sent with `background_upload=true`, answers **202** with a `check_url`
(`/api/v3/upload/split/checks/{id}/`) to ask until its `status` is `done` *(new in 1.1.14)*. With
`unmatched=create`, `unmatched_asset_type=server` or `endpoint` gives the new assets their type *(new in 1.1.15)*;
without it, assets created through the API have no type. *(new in 2.1.0)* With `upload/` and `upload/update/`,
`dry_run=true` answers what **Preview changes** shows
([Preview an upload](../automation/02-ci-cd.md#preview-an-upload-new-in-210)). *(Changed in 2.0.0)* Scripts written for
1.x call `/api/v2/import-scan/` and `/api/v2/import-scan/split/` with `background_import`; they keep working while the
1.x API is on. See [CI/CD pipelines](../automation/02-ci-cd.md) and the
[API queries](../support/03-api-queries.md#5-uploads) of the support guide.

## Related

* [Excel, Word and CSV findings](03-spreadsheets-and-word.md)
* [Updating a scan and closing fixed findings](05-reimport.md)
* [Scan history](06-import-history.md)
* [Troubleshooting uploads](../support/05-troubleshooting.md#uploads)
