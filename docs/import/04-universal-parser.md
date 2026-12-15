# Custom formats

[Documentation](../README.md) › [Upload Data](README.md)

A custom format (called a Universal Parser until 1.1.28) teaches Yaqiz a CSV, JSON or XML report format without code:
you map the fields of a sample report once, and the custom format becomes a scanner of its own. This page explains
when to use one, how to create it, how the fields are mapped and what to watch when you change or remove it. Formats
that Yaqiz reads out of the box are listed in [Report formats](../tools/01-report-formats.md); for findings you write
yourself, the [Generic findings file](03-spreadsheets-and-word.md) is simpler.

## When to use it

Use a custom format for an in-house or niche tool whose output you upload regularly and cannot change. Each custom
format becomes a scanner named "*label* (custom format)", which you choose on **Upload scan**, use in a pipeline, or
set as the report format of a report-file connector, like any other scanner.

*(New in 1.1.29)* Custom formats were named "Universal Parser - *label*" before. They are renamed on upgrade, and
uploads, pipelines and connectors that send the earlier name keep working. A **Label** can now be up to 184 characters
long.

Creating and editing custom formats needs the permission "Manage custom formats" (`config.parsers`). Everyone who may
upload can use an active custom format.

*(new in 1.1.21)* **Custom formats** is in the menu of those who may upload or manage custom formats. Without
`config.parsers`, the list says "You can view this configuration, but changing it requires `config.parsers`
permission." and offers no **New custom format** and no row menu, and the editor, opened by its address, says "You need
the `config.parsers` permission to create or change custom formats." **Upload** and **Upload a report with it** are
shown only to those who may upload. While Yaqiz is view only for lack of a valid license, nobody can create or change
a custom format ([View only](../administration/05-license.md#view-only)).

## Create a custom format

1. Go to **Connect › Upload › Custom formats** and click **New custom format**.
2. Step **Sample report**: enter a **Label**, for example `Inventory scanner CSV`. The page shows the scanner it
   gives: "Inventory scanner CSV (custom format)".
3. Upload a real report of the tool under **Sample report** (CSV, JSON or XML, at most 5 MB).
4. Check the **File type** and, for JSON, the **Items path** that holds the list of findings, or for XML the **Item
   element** of one finding (see the table below). Click **Detect fields**. **Detected structure** lists every field
   with its type and an example. When a JSON file holds several lists, Yaqiz asks which list holds the findings.
5. Optionally turn on **Static** or **Dynamic** (the kind of tool), and keep **Active** on. Click **Map fields**.
6. Step **Field mapping**: under **Finding fields**, choose the **Source path** for each field. **Title**,
   **Severity** and **Description** are required, *(new in 1.1.19)* through the API too. **Value in first item** shows
   what the sample holds.
7. Under **Severity values**, map each value the tool uses to a Yaqiz severity, or keep **Automatic**. Set the
   **Default severity** for items without one. Click **Preview**.
8. Step **Preview & save**: check the parsed findings, then click **Create custom format**.
9. Click **Upload a report with it** to open **Upload scan** with the new scanner chosen.

Where Yaqiz finds the findings, and how you name a field, depends on the file type:

* **CSV**: every row is a finding, so there is no items path. A field is a column name. *(new in 1.1.19)* Choosing a
  CSV sample, or the **File type** CSV, clears an **Items path** or **Item element** left from another sample.
* **JSON**: the findings are the list at the **Items path**, a dot path such as `results.findings` (empty for a list
  at the root). A field is a dot path such as `rule.id`; a number picks one element of a list.
* **XML**: every element named as the **Item element**, such as `ReportItem`, is a finding. A field is a child
  element, or `@name` for an attribute, nested with dots.

## Mapping tips

* **Several paths, one field**: **Description**, **How to fix**, **Impact**, **References**, **Why this severity** and
  **How to reproduce** take more than one source path; the values are combined into sections.
* **Other fields** you can map: Date, CWE, CVSS v3 vector and score, CVSS v4 vector, Component name and version,
  File path, Line number, Open, Confirmed, False positive, EPSS score and percentile, Tool's finding ID, Tool's
  vulnerability ID, Tags, Endpoints / URLs, Vulnerability IDs, Fix version and Service.
* **Endpoints / URLs** become the finding's locations. Map them when you want to use **Many assets** with the custom
  format.
* **Scan updates** recognise a finding of a custom format by its title, severity and description. When the tool gives
  each finding a stable ID, map **Tool's finding ID** and ask an administrator to match on it under
  **Settings › Risk & matching › Matching configuration**.
* **Automatic** severity recognises common words (critical, high, moderate, warning, minor, informational …) and
  reads numbers as scores from 0 to 10, such as CVSS: 9 and above is Critical, 7 and above High, 4 and above Medium,
  above 0 Low and 0 Info. A value it does not know becomes Info, so map such values yourself. A 1–5 scale is read as
  such scores too, so its 5 becomes Medium: map the values of such a scale under **Severity values**. Since 1.1.14 the
  help under **Severity values** says so (it spoke of "1-5" before).

## Manage custom formats

The **Custom formats** page lists every custom format with its **File type**, **Items path**, **Mapped fields**,
**Kind**, **Revision** and **Updated** date.

* **Active** shows or hides the custom format on the upload page. An inactive custom format cannot be used for
  uploads.
* **Upload** opens **Upload scan** with the custom format's scanner.
* **Edit mapping** (row menu) opens the same three steps. A sample is optional when you edit; upload one to see field
  examples and the preview. Each change of the mapping raises the **Revision**.
* **Renaming** a custom format renames its scanner, also on the scans that used it. Update your pipelines and
  connectors that name the old scanner.
* **Delete** (row menu) removes the custom format and its scanner. A custom format that scans already use cannot be
  deleted: deactivate it instead.

## Related

* [Excel, Word and CSV findings](03-spreadsheets-and-word.md)
* [One asset or many assets](02-one-or-many-assets.md)
* [Updating a scan and closing fixed findings](05-reimport.md)
* [Report formats](../tools/01-report-formats.md)
