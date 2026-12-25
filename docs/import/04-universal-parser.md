# Custom formats

[Documentation](../README.md) › [Upload Data](README.md)

A custom format (called a Universal Parser until 1.1.28) teaches Yaqiz a CSV, JSON, XML or Excel *(new in 2.2.0)*
report format without code: you map the fields of a sample report once, and the custom format becomes a scanner of its
own. This page explains when to use one, how to create it, how the fields are mapped, how to read a status and change a
value while it is read *(new in 2.2.0)*, and what to watch when you change or remove a custom format. Formats that
Yaqiz reads out of the box are listed in [Report formats](../tools/01-report-formats.md); for findings you write
yourself, the [Generic findings file](03-spreadsheets-and-word.md) is simpler.

## When to use it

Use a custom format for an in-house or niche tool whose output you upload regularly and cannot change. Each custom
format becomes a scanner named "*label* (custom format)", which you choose on **Upload scan** or use in a pipeline, like
any other scanner. Report-file connectors do not offer custom formats: to bring in such files on a schedule, upload them
from a script ([CI/CD pipelines](../automation/02-ci-cd.md)).

*(New in 1.1.29)* Custom formats were named "Universal Parser - *label*" before. They are renamed on upgrade, and
uploads and pipelines that send the earlier name keep working. A **Label** can now be up to 184 characters long.

Creating and editing custom formats needs the permission "Manage custom formats" (`config.parsers`). Everyone who may
upload can use an active custom format.

*(new in 1.1.21)* **Custom formats** is in the menu of those who may upload or manage custom formats. Without
`config.parsers`, the list says "You can view this configuration, but changing it requires `config.parsers`
permission." and offers no **New custom format** and no row menu, and the editor, opened by its address, says "You need
the `config.parsers` permission to create or change custom formats." **Upload** and **Upload a report with it** are
shown only to those who may upload. While Yaqiz is view only for lack of a valid license, nobody can create or change
a custom format ([View only](../administration/05-license.md#view-only)).

## Create a custom format

1. Go to **Intake › Custom formats** and click **New custom format**.
2. Step **Sample report**: enter a **Label**, for example `Inventory scanner CSV`. The page shows the scanner it
   gives: "Inventory scanner CSV (custom format)".
3. Upload a real report of the tool under **Sample report** (CSV, JSON, XML or, *(new in 2.2.0)*, Excel `.xlsx`, at most
   5 MB).
4. Check the **File type** and, for JSON, the **Items path** that holds the list of findings, or for XML the **Item
   element** of one finding (see the table below). Click **Detect fields**. **Detected structure** lists every field
   with its type and an example. When a JSON file holds several lists, Yaqiz asks which list holds the findings.
5. Optionally turn on **Static** or **Dynamic** (the kind of tool), and keep **Active** on. Click **Map fields**.
6. Step **Field mapping**: under **Finding fields**, choose the **Source path** for each field. **Title**,
   **Severity** and **Description** are required, *(new in 1.1.19)* through the API too. **Value in first item** shows
   what the sample holds. *(new in 2.2.0)* **+ transform…** under a source path changes the value while it is read
   ([below](#change-a-value-while-it-is-read-new-in-220)).
7. Under **Severity values**, map each value the tool uses to a Yaqiz severity, or keep **Automatic**. Set the
   **Default severity** for items without one. *(new in 2.2.0)* When you mapped **Status**, map its values too, under
   **Status values** ([below](#status-values-new-in-220)). Click **Preview**.
8. Step **Preview & save**: check the parsed findings, then click **Create custom format**.
9. Click **Upload a report with it** to open **Upload scan** with the new scanner chosen.

Where Yaqiz finds the findings, and how you name a field, depends on the file type:

* **CSV**: every row is a finding, so there is no items path. A field is a column name. *(new in 1.1.19)* Choosing a
  CSV sample, or the **File type** CSV, clears an **Items path** or **Item element** left from another sample.
* **JSON**: the findings are the list at the **Items path**, a dot path such as `results.findings` (empty for a list
  at the root). A field is a dot path such as `rule.id`; a number picks one element of a list.
* **XML**: every element named as the **Item element**, such as `ReportItem`, is a finding. A field is a child
  element, or `@name` for an attribute, nested with dots.
* **Excel** *(new in 2.2.0)*: the first sheet that holds something is read. Its first filled row holds the column names,
  so delete a title or notes above it; every row below is a finding, and there is no items path. A field is a column
  name. Save an old `.xls` file as Excel Workbook (`.xlsx`) first.

**Severity values** and **Status values** list the values of the whole sample, but of an Excel sample only those of the
first three findings. To map them all, upload the sheet saved as CSV first and map its values, then go back to **Sample
report** and upload the Excel file: what you mapped stays.

## Mapping tips

* **Several paths, one field**: **Description**, **How to fix**, **Impact**, **References**, **Why this severity** and
  **How to reproduce** take more than one source path; the values are combined into sections.
* **Other fields** you can map: Date, CWE, CVSS v3 vector and score, CVSS v4 vector, Library name and version,
  File path, Line number, Status *(new in 2.2.0)*, Open, Confirmed, False positive, EPSS score and percentile, Tool's
  finding ID, Tool's vulnerability ID, Tags, Endpoints / URLs, Vulnerability IDs, Fix version and Service.
* **Endpoints / URLs** become the finding's locations. Map them when you want to use **Many assets** with the custom
  format.
* **Scan updates** recognise a finding of a custom format by its title, severity and description. When the tool gives
  each finding a stable ID, map **Tool's finding ID** and ask an administrator to match on it under
  **Settings › Risk & matching › Match rules**.
* **Automatic** severity recognises common words (critical, high, moderate, warning, minor, informational …) and
  reads numbers as scores from 0 to 10, such as CVSS: 9 and above is Critical, 7 and above High, 4 and above Medium,
  above 0 Low and 0 Info. A value it does not know becomes Info, so map such values yourself. A 1–5 scale is read as
  such scores too, so its 5 becomes Medium: map the values of such a scale under **Severity values**. Since 1.1.14 the
  help under **Severity values** says so (it spoke of "1-5" before).

## Status values *(new in 2.2.0)*

Some tools keep fixed findings and false positives in their reports and say so in a field. Map it to the finding field
**Status**. The card **Status values** then lists the values the sample holds, and how often. Choose what each one means
in Yaqiz:

| Choice | The finding comes in as |
|---|---|
| **Leave default (open)**, **Open** | **Open** |
| **Mitigated / closed** | **Fixed** |
| **False positive** | **False positive** |

* A value that you did not map, or that the sample did not hold, comes in open: use a sample that holds every value.
  Letter case counts, but a value written in small letters stands for every letter case.
* Map either **Status**, or **Open** and **False positive** from the list of fields, not both. **Open** and **False
  positive** take `true`, `yes`, `y` and `1` for yes and any other text for no, so a field with words such as "Open" and
  "Closed" belongs to **Status**.
* **Risk accepted** and **Out of scope** cannot come from a report. Decide them in Yaqiz after the upload ([Finding
  statuses and triage](../findings/02-statuses.md)).
* With **Update scan**, the status also closes findings that Yaqiz holds already, and reopens fixed ones ([When the
  report says what is fixed](05-reimport.md#when-the-report-says-what-is-fixed-new-in-210)). When several rows of the
  report are one finding, the first of them decides.
* The preview of the last step does not show the state.

## Change a value while it is read *(new in 2.2.0)*

Reports do not always write a value the way you need it: "P1-Critical" instead of "Critical", or a CVE in the middle of
a sentence. Under the **Source path** of a mapped field, open **+ transform…**, choose a step, fill in its boxes and
click **Add**. The steps appear as numbered chips and run in that order; the **×** on a chip removes it.

| Step | What it does | Example |
|---|---|---|
| **lowercase**, **UPPERCASE**, **Title Case** | Changes the letter case. | `weak tls` becomes `WEAK TLS` |
| **trim spaces** | Removes the spaces before and after the value. | |
| **replace text** | Replaces every **from** with **to**. | from `_`, to a space: `weak_tls` becomes `weak tls` |
| **regex extract** | Keeps the first match of the regular expression in **pattern**, or its **group** with that number. | `CVE-\d{4}-\d+`: `See CVE-2026-1234.` becomes `CVE-2026-1234` |
| **split & pick** | Cuts the value at **sep** and keeps the part with the number **index**: 0 is the first part, -1 the last. | sep `-`, index `1`: `P1-Critical` becomes `Critical` |
| **reformat date** | Writes the date in the notation you enter. | `%Y-%m-%d`: `Nov 5, 2026` becomes `2026-11-05` |

* **Value in first item**, **Severity values** and **Status values** show the values as the report has them. The
  **Preview** of the last step shows the findings with your steps.
* **Severity** and **Status** are looked up in their lists after the steps. So with steps on **Severity**, leave its
  values on **Automatic**; put no steps on **Status**.
* A step that cannot be done, such as a date that cannot be read, leaves the value as it is. A regular expression
  without a match and a part that does not exist give an empty value.
* The field **Date** needs no step: it reads most notations. Both read `05/11/2026` with the month first, as May 11.
* A field takes at most 8 steps, and a pattern at most 200 characters. A pattern that repeats a group which itself
  repeats, such as `(a+)+`, is refused.

## Manage custom formats

The **Custom formats** page lists every custom format with its **File type**, **Items path**, **Mapped fields**,
**Kind**, **Revision** and **Updated** date.

* **Active** shows or hides the custom format on the upload page. An inactive custom format cannot be used for
  uploads.
* **Upload** opens **Upload scan** with the custom format's scanner.
* **Edit mapping** (row menu) opens the same three steps. A sample is optional when you edit; upload one to see field
  examples and the preview. Each change of the mapping raises the **Revision**. A custom format made before 2.2.0 works
  as before; map its **Status** here when the report has one *(new in 2.2.0)*.
* **Renaming** a custom format renames its scanner, also on the scans that used it. Update your pipelines that name the
  old scanner.
* **Delete** (row menu) removes the custom format and its scanner. A custom format that scans already use cannot be
  deleted: deactivate it instead.

## Related

* [Excel, Word and CSV findings](03-spreadsheets-and-word.md)
* [One asset or many assets](02-one-or-many-assets.md)
* [Updating a scan and closing fixed findings](05-reimport.md)
* [Report formats](../tools/01-report-formats.md)
