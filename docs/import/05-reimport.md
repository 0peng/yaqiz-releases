# Re-imports and closing fixed findings

[Documentation](../README.md) › [Import Data](README.md)

A re-import loads a newer report of the same scan into an existing test. Yaqiz matches the report's findings to the
test's findings: it keeps what is still there, adds what is new, reopens what came back and closes what was fixed.
This page explains how to re-import, how findings are matched, and the safeguards that keep a wrong file from closing
findings. To see what a re-import did, see [Import History](06-import-history.md). For finding statuses, see
[Finding statuses and triage](../findings/02-statuses.md).

## Re-import or a new import?

| You want | Use |
|---|---|
| One up-to-date picture of a scan that runs again and again | **Reimport** into the same test |
| A separate record of each scan, for example a yearly penetration test | **Import**, a new test each time |
| A new test each time, but fixed findings closed | **Import** with **Close old findings** |

With **Import** and **Close old findings**, Yaqiz closes the findings of earlier imports of the same tool in the
engagement (or, with **Across the whole asset**, in every engagement of the asset) that the new report no longer
lists. **Reimport** works inside one test and keeps one test per scan.

## Re-import a report

1. Open the test, for example from **Connect › Import › Import History**, and click **Reimport**. Or, on
   **Add Findings**, choose **Reimport** under **2. Destination** and pick the **Test**. The scan type is taken from
   the test and cannot be changed.
2. Choose the file and the options. **Close old findings** is on by default. **Do not reactivate** keeps findings
   that were closed closed, even when the report lists them again.
3. Click **Reimport scan**.

The **Reimport complete** card shows the **Created**, **Closed**, **Reactivated** and **Untouched** findings.

From a pipeline, `POST /api/v2/reimport-scan/` takes the test's ID in `test`, or the organization, asset and engagement
names. With names, Yaqiz re-imports into the newest test of that scan type in the engagement (with that `test_title`,
if you send one), and creates the test on the first run. By default the first run closes nothing
([CI/CD pipelines](../automation/02-ci-cd.md)). Send the scan type that the test has: another name of the same format
is a different scan type and is refused with "Test type mismatch".

## How findings are matched

Each scan type has a re-import rule: the fields that identify a finding, or the tool's own unique ID. The
**Matching policy** card on the test page shows it under **Reimport**. An administrator can change it under
**Settings › Risk & Matching › Matching Configuration** ([Duplicates and deduplication](../findings/03-duplicates.md)).

| A finding of the report… | Result |
|---|---|
| matches an open finding | Stays open (**Untouched**). |
| matches a mitigated finding | Reopened (**Reactivated**), or left closed with **Do not reactivate**. |
| matches a False Positive, Out Of Scope, Risk Accepted or Duplicate finding | Left as it is (**Untouched**). |
| matches no finding | Created (**Created**), given an owner by its category *(new in 1.1.24)*, then checked for duplicates on the asset. |

A finding of the test that the report no longer lists is closed as Mitigated (**Closed**) when **Close old findings**
is on. *(new in 1.1.19)* A note type marked **Mandatory** does not hold this back
([Change the status of one finding](../findings/02-statuses.md#change-the-status-of-one-finding)). Your triage decisions
survive re-imports: false positives, risk acceptances and duplicates stay as you set them.

On a matched finding, Yaqiz also:

* refreshes the fix version, whether a fix is available, the file path, the line and the component version;
* adds locations that are new and marks locations no longer reported as mitigated;
* sets **Verified** when you chose **Yes** or **No** for it (not on triaged findings).

A reopened finding gets the note "Re-activated by *scan type* re-upload." and keeps its original SLA due date.
*(new in 1.1.28)* It is routed again, as a new finding is: an owner who can no longer see it is removed first, and a
finding that was routed before, or has no owner, gets the owner of today's routes. An owner set by hand who can still
see it stays ([Vulnerability routing](../administration/10-vulnerability-routing.md#when-routing-runs)). A closed
finding gets the note "Mitigated by *scan type* re-upload."; its mitigation date is the **Scan date** when you set
one. Closing and reopening update the finding's ticket when its tracker mapping closes tickets
([Issue trackers](../connectors/03-issue-trackers.md)).

**Service.** When the import names a **Service**, matching and closing stay within that service's findings, so the
scans of several applications on one asset do not close each other's findings.

## Safeguards

* **An empty report closes nothing unless it is recognisably empty.** If the report lists no findings and Yaqiz cannot
  recognise it as a valid empty report of the scan type (a wrong, broken or foreign file), nothing is closed. The
  result shows the warning "The report lists no findings and was not recognised as an empty … report, so no finding
  was closed."
* **A suspicious re-import is flagged.** When a re-import closed every open finding and matched none, its entry in the
  import history warns that the wrong report (scan type or scope) may have been uploaded
  ([Import History](06-import-history.md#the-import-timeline)).
* **A missing server is not a fixed server.** With **Many assets**, each asset is closed against its own hosts only; a
  server that is not in the report keeps its findings
  ([One asset or many assets](02-one-or-many-assets.md#the-result)).

## Connectors re-import on every sync

Each connector sync re-imports every mapped record into its own test. The first sync of a record creates the test and
closes nothing; every later sync closes what the tool no longer reports and reopens what came back
([Scanner connectors](../connectors/02-scanner-connectors.md#what-a-sync-does)).

## Related

* [Import History](06-import-history.md)
* [One asset or many assets](02-one-or-many-assets.md)
* [Excel, Word and CSV findings](03-spreadsheets-and-word.md#re-importing-a-corrected-report)
* [Finding statuses and triage](../findings/02-statuses.md)
