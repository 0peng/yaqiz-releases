# Scan history

[Documentation](../README.md) › [Upload Data](README.md)

Every upload, scan update, pipeline upload and connector sync is recorded. This page explains the **Scan history**
(called Import History until 1.1.28), the scan page with its upload history, the counts of each upload and exactly
what each count opens. To change how findings are matched when a scan is updated, see
[Updating a scan and closing fixed findings](05-reimport.md). For scans and assessments in general, see
[Assessments and scans](../assets/03-engagements-and-tests.md).

## The Scan history list

**Scope › Scans** opens the **Scans** page. It lists every scan upload and manual scan, newest first. *(Changed in
2.0.0)* **Scan history** is no longer in the menu: it was the same page. **Scan history** on **Upload scan** still opens
it. *(new in 2.1.0)* **Preview changes** uploads nothing, so a preview leaves no entry here or on the scan page
([Preview changes](02-one-or-many-assets.md#preview-changes-new-in-210)).

| Column | What it shows |
|---|---|
| **Scan** | The scan title, or the scan type when the scan has no title. Click it to open the scan. |
| **Scanner**, **Category** | The scanner and its category, for example Trivy and Container. |
| **Asset**, **Assessment** | Where the scan is. Both are links. |
| **Environment**, **Status** | The environment of the upload, and the scan's status, such as Processed. |
| **Total**, **Open**, **Duplicates** | All findings of the scan, the open ones, the duplicates. Each opens them. |
| **Created** | When the scan was created. |

**Version**, **Branch** and **Commit** can be added as columns. Filter the list by **Scanner**, **Scanner category**,
**Title contains**, **Uploaded in last N days**, **Organization**, **Asset**, **Assessment** or **Tags (any)**, or
type in the search box. **Upload scan** opens the upload page; *(new in 1.1.21)* it is shown only to those who may
upload.

*(new in 1.1.13)* The list's address and its API refuse a filter key they do not know, with a message that names it,
instead of showing every scan. Correct or remove the key
([Filters and saved views](../findings/06-filters-and-views.md)).

## The scan page

The scan page shows the scan's **Total findings**, **Open** findings, **Duplicates** and **Uploads**, a **Details**
card (scan type, scanner, assessment, asset, environment, version, branch, commit, build ID, service, status, owner
and dates) and the **Match rules** card (called Matching policy until 1.1.30) with the rules for **Update scan**,
**Same scanner** and **Across scanners**. **Configure** opens **Settings › Risk & matching › Match rules**; *(new in
1.1.21)* it is shown only to those who may edit system settings.

* **Update scan** (header) opens **Upload scan** with this scan chosen ([Updating a scan](05-reimport.md)).
* **Upload a new scan into the assessment** (menu) opens **Upload scan** with the scan's assessment chosen.
* **Delete scan** (menu) deletes the scan with its findings and its upload history. This cannot be undone.
  *(Changed in 1.1.30)* It also removes the locations on the asset's **Footprint** tab that only those findings
  reported; locations from the asset inventory and those added by hand stay
  ([The asset page](../assets/01-introduction.md#the-asset-page)).

*(new in 1.1.21)* **Update scan** and **Upload a new scan into the assessment** are shown only to those who may
upload, and **Delete scan** only to those who may delete scans, such as Maintainers and Owners.

The **Findings** tab lists the scan's findings; the **Upload history** tab shows the timeline.

## The upload history of a scan

The **Upload history** tab lists every upload into the scan, newest first. Each entry shows:

* **Upload** or **Update**, with a **Latest** badge on the newest entry;
* when it ran and who ran it: the user, or "system" for a connector sync;
* the file name (a connector sync shows `connector:` and the connector's name), the commit, version, branch, build, the
  scan date and how long the upload took;
* the counts, each a link to exactly those findings;
* **Upload options**: click it to see the options the upload used, such as minimum severity, tags and close old
  findings.

![Scan page of the scan SCA pipeline scan with Trivy: tiles for total, open and duplicate findings and uploads, the
Details and Match rules cards, and the Upload history tab with updates from the user ci-bot, each with its
counts of created, closed, reactivated, untouched and duplicate findings](../user-guide/images/03-import-history.png)

| Count | Opens the findings that this upload… |
|---|---|
| **created** | created. |
| **closed** | closed because the report no longer listed them or, *(new in 2.1.0)*, because it says that they are fixed, false positives or not open. |
| **reactivated** | reopened because they were in the report again. |
| **untouched** | matched and left as they were (still open, closed already, or triaged as false positive, risk accepted …). |
| **duplicates** | created and marked as duplicates of existing findings. |

The counts keep their words of 1.1.28: **reactivated** counts the findings that the upload result calls
**Reopened**. Each link opens the findings list with the filters `scan_upload` and `upload_action` (`import_id` and
`import_action` until 1.1.30), so a filter chip names the upload. The list shows each finding once and matches the
number on the link. The counts are those of the upload when it ran: a finding closed later by hand still appears under
**created** of the upload that created it.

When an update closed every open finding of the scan and matched none, the entry shows a warning: "This update closed
every previously open finding and matched none. Check that the right report (scan type, scope) was uploaded." To undo
such an update, update the scan again with the right report: the findings it lists are reopened. *(new in 2.1.0)* The
warning also appears when a retest report calls every open finding fixed, although it did match them; then nothing is
wrong ([When the report says what is fixed](05-reimport.md#when-the-report-says-what-is-fixed-new-in-210)).

## Background uploads

A background upload appears in the list when it has finished. Until then, **Upload scan** shows **Upload queued**,
and the alert bell tells you when it is done or why it failed
([Run in background and the 8 MB limit](02-one-or-many-assets.md#run-in-background-and-the-8-mb-limit)). An upload
that stays queued for long usually means that the background worker is not running
([Troubleshooting uploads](../support/05-troubleshooting.md#uploads)).

## Related

* [Updating a scan and closing fixed findings](05-reimport.md)
* [Assessments and scans](../assets/03-engagements-and-tests.md)
* [Duplicates and deduplication](../findings/03-duplicates.md)
* [Database queries for uploads](../support/04-database-queries.md#4-uploads)
