# Creating findings by hand

[Documentation](../README.md) › [Triage Findings](README.md)

Not every finding comes from a scanner. A penetration tester, a code reviewer or an auditor can record a finding by
hand, with the same fields as an uploaded one. This page explains the **New finding** form, what each field does, and
how write-ups (called finding templates until 1.1.28) save typing. For many findings at once, for example a pentest
report in a spreadsheet, an upload is faster: see [Spreadsheets and Word
reports](../import/03-spreadsheets-and-word.md). To decide what happens to a finding afterwards, see [Finding statuses
and triage](02-statuses.md).

## Before you start

* **A scan to put the finding in.** Every finding belongs to a scan, and through it to an assessment and an asset. The
  **Scan** list of the form offers the scans you can see, shown as title (or scan type), asset and id. The web
  interface creates scans through uploads; to keep manual findings in a scan of their own, a script can create one
  with `POST /api/v3/scans/` (see [API queries](../support/03-api-queries.md)), or upload the first findings of the
  assessment from a spreadsheet.
* **The permission to add findings** on that asset. The Analyst, Maintainer and Owner roles have it. Without it, the
  **New Finding** button is not shown. *(Since 1.1.21)* If you open the form's address anyway, it says "You need the
  `finding.add` permission to create findings." instead of showing the form. While Yaqiz is view only, nobody can
  create findings ([License](../administration/05-license.md#view-only)).

## Add a finding

1. Open any list under **Findings** and click **New Finding**. The **New finding** form opens.
2. Fill in the **Details** card:
   * **Start from a write-up** *(new in 1.1.19)*: shown when write-ups exist. Choosing one fills the form from it
     ([Write-ups](#write-ups)); change anything before you create the finding.
   * **Scan** (required): where the finding goes.
   * **Title** (required): a short name, for example `Loyalty points can be transferred twice`.
   * **Severity** (required): Critical, High, Medium (the default), Low or Info.
   * **Date discovered**: today by default, and today when left empty; it cannot be in the future. The age, and
     usually the SLA clock, start from it.
   * **Description (markdown)** (required): what is wrong and how it was found. Markdown formatting is shown on the
     finding page. *(Since 1.1.19)* A finding without a description is refused, also through the API.
   * **How to fix**, **Impact**, **How to reproduce** and **References**: optional texts, shown in the tabs of the
     same names on the finding page.
3. Fill in what you know in the cards on the right:
   * **Classification**: **Vulnerability IDs (CVE, GHSA…)** (press Enter after each), **CWE** (a number such as `79`,
     or `CWE-79`), **CVSS v3 vector** (for example `CVSS:3.1/AV:N/AC:L/…`) and **Tags**.
   * **Location**: **File path** and **Line**, or **Library** and **Version**.
   * **Ownership**: the **Assignee**, who must be able to see the asset's findings and, *since 2.0.3*, be somebody you
     may look up ([Assign](02-statuses.md#assign-assignee-and-owner-team)).
   * **Custom fields** *(new in 1.1.19)*: the finding fields your administrator added under **Settings › Lists &
     fields › Custom fields**. A required one must be filled in: until it is, **Create finding** stays disabled and
     says which field is missing.
4. Click **Create finding**. The finding page opens.

## What Yaqiz does with it

* The finding starts **Open** and **Confirmed**, because a person recorded it. You are recorded as its **Reporter**,
  and its **Found by** is the scanner of its scan.
* Yaqiz works out its category, priority, risk and SLA due date, as for an uploaded finding. CVEs get EPSS and KEV data
  from the next enrichment. Its **Reachability** is **Unknown** until you set it under **Edit**: Yaqiz fills it in only
  for findings from uploads and connectors *(new in 2.2.0)*. When an approved control of the asset covers its
  vulnerabilities, the risk is lower from the start ([Controls](09-controls.md), *new in 2.2.2*).
* It is not compared with other findings. If it repeats a finding that already exists, mark it with **⋯ › Mark as
  duplicate of…** ([Duplicates and deduplication](03-duplicates.md)).
* Keep manual findings out of the scans of scanners. An update of a scan closes the open findings of that scan that
  the new report does not list, findings added by hand included.

To change any field later, click **Edit** on the finding page. **⋯ › Copy finding** creates a copy in the same scan,
which is a quick start for the same issue on another location.

## Write-ups

A write-up is reusable text for a finding that comes back in many scans: title, severity, CWE, CVSS v3 vector,
description, how to fix, impact, references, vulnerability IDs and tags.

**Use a write-up**

1. Open **Findings › Write-ups** and type in **Search write-ups**.
2. Click a write-up to read it. The **Last used** column shows when it was used.
3. On **New finding**, choose it under **Start from a write-up** *(new in 1.1.19)*. The form is filled from the
   write-up; add what is specific to this finding (the scan, the location, the steps to reproduce) and create it. The
   write-up's **Last used** is updated.

**Manage write-ups.** Creating, changing and deleting write-ups needs the permission "Manage write-ups and report
layouts" (`config.templates`). Others can read write-ups but not change them.

1. Click **New write-up**. Enter the **Title** (for example `Reflected cross-site scripting`), the **Severity**, the
   **CWE** and the **CVSS v3 vector**.
2. Fill in the **Description**, **How to fix**, **Impact** and **References** tabs (Markdown), the **Vulnerability
   IDs** and the **Tags**.
3. Click **Create write-up**.

Use a write-up's **⋯** menu to **Edit** or **Delete** it. Deleting a write-up does not change the findings written
from it.

## By API

`POST /api/v3/findings/` creates a finding with the same fields, plus `locations` (for example a URL). See
[API overview](../automation/04-api.md) and the ready-made call in [API queries](../support/03-api-queries.md).
*(Since 1.1.19)* `description` is required: a call without one answers 400 with "Enter a description: say what the
finding is and where it was found." Required custom fields are required in `custom_fields` too. `template`, the id of
the write-up the finding was started from, updates that write-up's **Last used**.

## Related

* [Introduction to Findings](01-introduction.md)
* [Spreadsheets and Word reports](../import/03-spreadsheets-and-word.md)
* [Assessments and scans](../assets/03-engagements-and-tests.md)
* [Users, groups and roles](../administration/01-users-groups-roles.md)
