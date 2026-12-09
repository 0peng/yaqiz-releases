# Creating findings by hand

[Documentation](../README.md) › [Triage Findings](README.md)

Not every finding comes from a scanner. A penetration tester, a code reviewer or an auditor can record a finding by
hand, with the same fields as an imported one. This page explains the **New Finding** form, what each field does, and
how finding templates save typing. For many findings at once, for example a pentest report in a spreadsheet, an import
is faster: see [Spreadsheets and Word reports](../import/03-spreadsheets-and-word.md). To decide what happens to a
finding afterwards, see [Finding statuses and triage](02-statuses.md).

## Before you start

* **A test to put the finding in.** Every finding belongs to a test, and through it to an engagement and an asset. The
  **Test** list of the form offers the tests you can see, shown as title (or scan type), asset and id. The web
  interface creates tests through imports; to keep manual findings in a test of their own, a script can create one
  with `POST /api/v2/tests/` (see [API queries](../support/03-api-queries.md)), or import the first findings of the
  engagement from a spreadsheet.
* **The permission to add findings** on that asset. The Writer, Maintainer and Owner roles have it. Without it, the
  **New Finding** button is not shown. *(Since 1.1.21)* If you open the form's address anyway, it says "You need the
  `finding.add` permission to create findings." instead of showing the form. While Yaqiz is view only, nobody can
  create findings ([License](../administration/05-license.md#view-only)).

## Add a finding

1. Open any list under **Inventory › Findings** and click **New Finding**.
2. Fill in the **Details** card:
   * **Start from template** *(new in 1.1.19)*: shown when finding templates exist. Choosing one fills the form from
     it ([Finding templates](#finding-templates)); change anything before you create the finding.
   * **Test** (required): where the finding goes.
   * **Title** (required): a short name, for example `Loyalty points can be transferred twice`.
   * **Severity** (required): Critical, High, Medium (the default), Low or Info.
   * **Date discovered**: today by default, and today when left empty; it cannot be in the future. The age, and
     usually the SLA clock, start from it.
   * **Description (markdown)** (required): what is wrong and how it was found. Markdown formatting is shown on the
     finding page. *(Since 1.1.19)* A finding without a description is refused, also through the API.
   * **Mitigation**, **Impact**, **Steps to reproduce** and **References**: optional texts, shown in the tabs of the
     same names on the finding page.
3. Fill in what you know in the cards on the right:
   * **Classification**: **Vulnerability IDs (CVE, GHSA…)** (press Enter after each), **CWE** (a number such as `79`,
     or `CWE-79`), **CVSS v3 vector** (for example `CVSS:3.1/AV:N/AC:L/…`) and **Tags**.
   * **Location**: **File path** and **Line**, or **Component** and **Version**.
   * **Ownership**: the **Assignee**.
   * **Custom fields** *(new in 1.1.19)*: the finding fields your administrator added under **Settings › Data Model ›
     Custom Fields**. A required one must be filled in: until it is, **Create finding** stays disabled and says which
     field is missing.
4. Click **Create finding**. The finding page opens.

## What Yaqiz does with it

* The finding starts **Active** and **Verified**, because a person recorded it. You are recorded as its **Reporter**,
  and its **Found by** is the tool of its test.
* Yaqiz works out its category, priority, risk and SLA due date, as for an imported finding. CVEs get EPSS and KEV data
  from the next enrichment.
* It is not compared with other findings. If it repeats a finding that already exists, mark it with **⋯ › Mark as
  duplicate of…** ([Duplicates and deduplication](03-duplicates.md)).
* Keep manual findings out of the tests of scanners. A re-import into a test closes the open findings of that test
  that the new report does not list, findings added by hand included.

To change any field later, click **Edit** on the finding page. **⋯ › Copy finding** creates a copy in the same test,
which is a quick start for the same issue on another location.

## Finding templates

A finding template is a reusable write-up for a finding that comes back in many tests: title, severity, CWE, CVSS v3
vector, description, mitigation, impact, references, vulnerability IDs and tags.

**Use a template**

1. Open **Inventory › Findings › Templates** and type in **Search templates**.
2. Click a template to read it. The **Last used** column shows when it was used.
3. On **New Finding**, choose it under **Start from template** *(new in 1.1.19)*. The form is filled from the
   template; add what is specific to this finding (the test, the location, the steps to reproduce) and create it. The
   template's **Last used** is updated.

**Manage templates.** Creating, changing and deleting templates needs the permission "Manage finding and report
templates" (`config.templates`). Others can read templates but not change them.

1. Click **New template**. Enter the **Title** (for example `Reflected cross-site scripting`), the **Severity**, the
   **CWE** and the **CVSS v3 vector**.
2. Fill in the **Description**, **Mitigation**, **Impact** and **References** tabs (Markdown), the **Vulnerability IDs**
   and the **Tags**.
3. Click **Create template**.

Use a template's **⋯** menu to **Edit** or **Delete** it. Deleting a template does not change the findings written
from it.

## By API

`POST /api/v2/findings/` creates a finding with the same fields, plus `locations` (for example a URL). See
[API overview](../automation/04-api.md) and the ready-made call in [API queries](../support/03-api-queries.md).
*(Since 1.1.19)* `description` is required: a call without one answers 400 with "Enter a description: say what the
finding is and where it was found." Required custom fields are required in `custom_fields` too. `template`, the id of
the finding template the finding was started from, updates that template's **Last used**.

## Related

* [Introduction to Findings](01-introduction.md)
* [Spreadsheets and Word reports](../import/03-spreadsheets-and-word.md)
* [Engagements and tests](../assets/03-engagements-and-tests.md)
* [Users, groups and roles](../administration/01-users-groups-roles.md)
