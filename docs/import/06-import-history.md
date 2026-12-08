# Import History

[Documentation](../README.md) › [Import Data](README.md)

Every upload, re-import, pipeline import and connector sync is recorded. This page explains the **Import History**
list, the test page with its import timeline, the counts of each import and exactly what each count opens. To change
how findings are matched on re-import, see [Re-imports and closing fixed findings](05-reimport.md). For tests and
engagements in general, see [Engagements and tests](../assets/03-engagements-and-tests.md).

## The Import History list

**Connect › Import › Import History** opens the **Tests** page, the same page as **Inventory › Tests**. It lists every
scan import and manual test, newest first.

| Column | What it shows |
|---|---|
| **Test** | The test title, or the scan type when the test has no title. Click it to open the test. |
| **Test type**, **Category** | The scan type and its category, for example Trivy Scan and Container. |
| **Asset**, **Engagement** | Where the test is. Both are links. |
| **Environment**, **Status** | The environment of the import, and the test's status, such as Processed. |
| **Total**, **Open**, **Duplicates** | All findings of the test, the open ones, the duplicates. Each opens them. |
| **Created** | When the test was created. |

**Version**, **Branch** and **Commit** can be added as columns. Filter the list by **Test type**, **Category**,
**Title contains**, **Created in last N days**, **Organization**, **Asset**, **Engagement** or **Tags (any)**, or type
in the search box. **Import scan** opens **Add Findings**; *(new in 1.1.21)* it is shown only to those who may
import.

*(new in 1.1.13)* The list's address and its API refuse a filter key they do not know, with a message that names it,
instead of showing every test. Correct or remove the key
([Filters and saved views](../findings/06-filters-and-views.md)).

## The test page

The test page shows the test's **Total findings**, **Open** findings, **Duplicates** and **Imports**, a **Details**
card (scan type, engagement, asset, environment, version, branch, commit, build, service, status, lead and dates) and
the **Matching policy** card with the rules for **Reimport**, **Same tool** and **Cross tool**. **Configure** opens the
matching configuration; *(new in 1.1.21)* it is shown only to those who may edit system settings.

* **Reimport** (header) opens **Add Findings** with this test chosen ([Re-imports](05-reimport.md)).
* **Import a new scan into engagement** (menu) opens **Add Findings** with the test's engagement chosen.
* **Delete test** (menu) deletes the test with its findings and its import history. This cannot be undone.

*(new in 1.1.21)* **Reimport** and **Import a new scan into engagement** are shown only to those who may import, and
**Delete test** only to those who may delete tests, such as Maintainers and Owners.

The **Findings** tab lists the test's findings; the **Import history** tab shows the timeline.

## The import timeline

The **Import history** tab lists every import into the test, newest first. Each entry shows:

* **Import** or **Reimport**, with a **Latest** badge on the newest entry;
* when it ran and who ran it: the user, or "system" for a connector sync;
* the file name (a connector sync shows `connector:` and the connector's name), the commit, version, branch, build, the
  scan date and how long the import took;
* the counts, each a link to exactly those findings;
* **Import options**: click it to see the options the import used, such as minimum severity, tags and close old
  findings.

![Test page of the test SCA pipeline scan with Trivy Scan: tiles for total, open and duplicate findings and imports,
the Details and Matching policy cards, and the Import history tab with re-imports from the user ci-pipeline, each
with its counts of created, closed, reactivated, untouched and duplicate
findings](../user-guide/images/03-import-history.png)

| Count | Opens the findings that this import… |
|---|---|
| **created** | created. |
| **closed** | closed because the report no longer listed them. |
| **reactivated** | reopened because they were in the report again. |
| **untouched** | matched and left as they were (still open, or triaged as false positive, risk accepted …). |
| **duplicates** | created and marked as duplicates of existing findings. |

Each link opens the findings list with the filters `import_id` and `import_action`, so a filter chip names the import.
The list shows each finding once and matches the number on the link. The counts are those of the import when it ran:
a finding closed later by hand still appears under **created** of the import that created it.

When a re-import closed every open finding of the test and matched none, the entry shows a warning: "This reimport
closed every previously open finding and matched none. Check that the right report (scan type, scope) was uploaded."
To undo such an import, re-import the right report: the findings it lists are reactivated.

## Background imports

A background import appears in the list when it has finished. Until then, **Add Findings** shows **Import queued**,
and the alert bell tells you when it is done or why it failed
([Run in background and the 8 MB limit](02-one-or-many-assets.md#run-in-background-and-the-8-mb-limit)). An import
that stays queued for long usually means that the background worker is not running
([Troubleshooting imports](../support/05-troubleshooting.md#imports)).

## Related

* [Re-imports and closing fixed findings](05-reimport.md)
* [Engagements and tests](../assets/03-engagements-and-tests.md)
* [Duplicates and deduplication](../findings/03-duplicates.md)
* [Database queries for imports](../support/04-database-queries.md#4-imports)
