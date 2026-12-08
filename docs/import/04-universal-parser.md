# Universal Parser

[Documentation](../README.md) › [Import Data](README.md)

A Universal Parser teaches Yaqiz a CSV, JSON or XML report format without code: you map the fields of a sample report
once, and the parser becomes a scan type of its own. This page explains when to use one, how to create it, how the
fields are mapped and what to watch when you change or remove it. Formats that Yaqiz reads out of the box are listed in
[Report formats](../tools/01-report-formats.md); for findings you write yourself, the
[Generic Findings Import](03-spreadsheets-and-word.md) is simpler.

## When to use it

Use a Universal Parser for an in-house or niche tool whose output you import regularly and cannot change. Each parser
becomes a scan type named "Universal Parser - *label*", which you choose on **Add Findings**, use in a pipeline, or set
as the report format of a report-file connector, like any other scan type.

Creating and editing parsers needs the permission "Manage universal parsers" (`config.parsers`). Everyone who may
import can use an active parser.

*(new in 1.1.21)* **Universal Parser** is in the menu of those who may import or manage parsers. Without
`config.parsers`, the list says "You can view this configuration, but changing it requires `config.parsers`
permission." and offers no **New parser** and no row menu, and the editor, opened by its address, says "You need the
`config.parsers` permission to create or change universal parsers." **Import** and **Import a report with it** are
shown only to those who may import. While Yaqiz is view only for lack of a valid license, nobody can create or change
a parser ([View only](../administration/05-license.md#view-only)).

## Create a parser

1. Go to **Connect › Import › Universal Parser** and click **New parser**.
2. Step **Sample report**: enter a **Label**, for example `Inventory scanner CSV`. The page shows the scan type it
   gives: "Universal Parser - Inventory scanner CSV".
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
8. Step **Preview & save**: check the parsed findings, then click **Create parser**.
9. Click **Import a report with it** to open **Add Findings** with the new scan type chosen.

Where Yaqiz finds the findings, and how you name a field, depends on the file type:

* **CSV**: every row is a finding, so there is no items path. A field is a column name. *(new in 1.1.19)* Choosing a
  CSV sample, or the **File type** CSV, clears an **Items path** or **Item element** left from another sample.
* **JSON**: the findings are the list at the **Items path**, a dot path such as `results.findings` (empty for a list
  at the root). A field is a dot path such as `rule.id`; a number picks one element of a list.
* **XML**: every element named as the **Item element**, such as `ReportItem`, is a finding. A field is a child
  element, or `@name` for an attribute, nested with dots.

## Mapping tips

* **Several paths, one field**: **Description**, **Mitigation**, **Impact**, **References**, **Severity
  justification** and **Steps to reproduce** take more than one source path; the values are combined into sections.
* **Other fields** you can map: Date, CWE, CVSS v3 vector and score, CVSS v4 vector, Component name and version,
  File path, Line number, Active, Verified, False positive, EPSS score and percentile, Unique ID from tool, Vuln ID
  from tool, Tags, Endpoints / URLs, Vulnerability IDs, Fix version and Service.
* **Endpoints / URLs** become the finding's locations. Map them when you want to use **Many assets** with the parser.
* **Re-imports** recognise a finding of a Universal Parser by its title, severity and description. When the tool gives
  each finding a stable ID, map **Unique ID from tool** and ask an administrator to match on it under
  **Settings › Risk & Matching › Matching Configuration**.
* **Automatic** severity recognises common words (critical, high, moderate, warning, minor, informational …) and
  reads numbers as scores from 0 to 10, such as CVSS: 9 and above is Critical, 7 and above High, 4 and above Medium,
  above 0 Low and 0 Info. A value it does not know becomes Info, so map such values yourself. A 1–5 scale is read as
  such scores too, so its 5 becomes Medium: map the values of such a scale under **Severity values**. Since 1.1.14 the
  help under **Severity values** says so (it spoke of "1-5" before).

## Manage parsers

The **Universal parsers** page lists every parser with its **File type**, **Items path**, **Mapped fields**, **Kind**,
**Revision** and **Updated** date.

* **Active** shows or hides the parser on the import page. An inactive parser cannot be used for imports.
* **Import** opens **Add Findings** with the parser's scan type.
* **Edit mapping** (row menu) opens the same three steps. A sample is optional when you edit; upload one to see field
  examples and the preview. Each change of the mapping raises the **Revision**.
* **Renaming** a parser renames its scan type, also on the tests that used it. Update your CI jobs and connectors that
  name the old scan type.
* **Delete** (row menu) removes the parser and its scan type. A parser that tests already use cannot be deleted:
  deactivate it instead.

## Related

* [Excel, Word and CSV findings](03-spreadsheets-and-word.md)
* [One asset or many assets](02-one-or-many-assets.md)
* [Re-imports and closing fixed findings](05-reimport.md)
* [Report formats](../tools/01-report-formats.md)
