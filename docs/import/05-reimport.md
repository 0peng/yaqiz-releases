# Updating a scan and closing fixed findings

[Documentation](../README.md) › [Upload Data](README.md)

**Update scan** (called Reimport until 1.1.28) loads a newer report into an existing scan. Yaqiz matches the report's
findings to the scan's findings: it keeps what is still there, adds what is new, reopens what came back and closes
what was fixed. This page explains how to update a scan, how findings are matched, and the safeguards that keep a
wrong file from closing findings. To see what an update did, see [Scan history](06-import-history.md). For finding
statuses, see [Finding statuses and triage](../findings/02-statuses.md).

## Update a scan or upload a new one?

| You want | Use |
|---|---|
| One up-to-date picture of a scan that runs again and again | **Update scan**, into the same scan |
| A separate record of each scan, for example a yearly penetration test | **New scan**, a new scan each time |
| A new scan each time, but fixed findings closed | **New scan** with **Close old findings** |

With **New scan** and **Close old findings**, Yaqiz closes the findings of earlier uploads of the same scanner in the
assessment (or, with **Across the whole asset**, in every assessment of the asset) that the new report no longer
lists. **Update scan** works inside one scan and keeps one scan per report that runs again.

## Update a scan

1. Open the scan, for example from **Scope › Scans**, and click **Update scan**. Or, on
   **Upload scan**, choose **Update scan** under **2. Destination** and pick the **Scan**. The scan type is taken from
   the scan and cannot be changed.
2. Choose the file and the options. **Close old findings** is on by default. **Do not reopen** keeps findings that
   were closed closed, even when the report lists them again.
3. Click **Update scan**.

The **Scan updated** card shows the **Created**, **Closed**, **Reopened** and **Untouched** findings.

From a pipeline, `POST /api/v3/upload/update/` takes the scan's ID in `scan`, or the organization, asset and
assessment names (`organization_name`, `asset_name`, `assessment_name`). With names, Yaqiz updates the newest scan of
that scanner in the assessment (with that `scan_name`, if you send one), and creates the scan on the first run. By
default the first run closes nothing ([CI/CD pipelines](../automation/02-ci-cd.md)). *(Changed in 2.0.0)* Scripts
written for 1.x send the same to `POST /api/v2/reimport-scan/` with `test`, `test_title` and `scan_type`; they keep
working while the 1.x API is on. *(Changed in 1.1.29)* `upload_format` (`scan_type` on `/api/v2/`) may be any name of
the scan's scanner, the earlier names of 1.1.28 included ([Report formats](../tools/01-report-formats.md)): `Trivy Scan`
updates a **Trivy** scan. A report of another scanner is refused with "Scanner mismatch: the scan is from '…', the
report is for '…'." Until 1.1.28 another name of the same format was a different scan type and was refused with
"Test type mismatch".

## How findings are matched

Each scanner has an update rule: the fields that identify a finding, or the tool's own unique ID. The **Match rules**
card on the scan page shows it under **Update scan**. An administrator can change it under
**Settings › Risk & matching › Match rules** ([Duplicates and deduplication](../findings/03-duplicates.md)).

| A finding of the report… | Result |
|---|---|
| matches an open finding | Stays open (**Untouched**). |
| matches a fixed finding | Reopened (**Reopened**), or left closed with **Do not reopen**. |
| matches a False positive, Out of scope, Risk accepted or Duplicate finding | Left as it is (**Untouched**). |
| matches no finding | Created (**Created**), given an owner by its category *(new in 1.1.24)*, then checked for duplicates on the asset. |

A finding of the scan that the report no longer lists is closed as Fixed (**Closed**) when **Close old findings** is
on. *(new in 1.1.19)* A comment type marked **Mandatory** does not hold this back
([Change the status of one finding](../findings/02-statuses.md#change-the-status-of-one-finding)). Your triage
decisions survive scan updates: false positives, accepted risks and duplicates stay as you set them.

On a matched finding, Yaqiz also:

* refreshes the fix version, whether a fix is available, the file path, the line and the library version;
* adds locations that are new and marks locations no longer reported as fixed;
* sets **Confirmed** when you chose **Yes** or **No** for it (not on triaged findings).

A reopened finding gets the note "Reopened: the *scanner* scan reports it again." and keeps its original SLA due
date. *(new in 1.1.28)* It is routed again, as a new finding is: an owner who can no longer see it is removed first,
and a finding that was routed before, or has no owner, gets the owner of today's routes. An owner set by hand who can
still see it stays ([Vulnerability routing](../administration/10-vulnerability-routing.md#when-routing-runs)). A
closed finding gets the note "Fixed: the *scanner* scan no longer reports it."; its **Fixed on** date is the
**Scan date** when you set one. Closing and reopening update the finding's ticket when its tracker mapping closes
tickets ([Issue trackers](../connectors/03-issue-trackers.md)).

**Service.** When the upload names a **Service**, matching and closing stay within that service's findings, so the
scans of several applications on one asset do not close each other's findings.

## Safeguards

* **An empty report closes nothing unless it is recognisably empty.** If the report lists no findings and Yaqiz cannot
  recognise it as a valid empty report of the scanner (a wrong, broken or foreign file), nothing is closed. The
  result shows the warning "The report lists no findings and was not recognised as an empty … report, so no finding
  was closed."
* **A suspicious update is flagged.** When an update closed every open finding and matched none, its entry in the
  scan's upload history warns that the wrong report (scan type or scope) may have been uploaded
  ([Scan history](06-import-history.md#the-upload-history-of-a-scan)).
* **A missing server is not a fixed server.** With **Many assets**, each asset is closed against its own hosts only; a
  server that is not in the report keeps its findings
  ([One asset or many assets](02-one-or-many-assets.md#the-result)).

## Connectors update their scans on every sync

Each connector sync updates the scan of every mapped record. The first sync of a record creates the scan and closes
nothing; every later sync closes what the tool no longer reports and reopens what came back
([Scanner connectors](../connectors/02-scanner-connectors.md#what-a-sync-does)).

## Related

* [Scan history](06-import-history.md)
* [One asset or many assets](02-one-or-many-assets.md)
* [Excel, Word and CSV findings](03-spreadsheets-and-word.md#updating-the-scan-with-a-corrected-report)
* [Finding statuses and triage](../findings/02-statuses.md)
