# Software inventory and CVE matching

[Documentation](../README.md) › [Model Your Assets](README.md)

*(new in 1.1.15)* A scanner tells you what it found on the hosts it scanned. The software inventory starts from the
other end: you upload the software your organizations run, with its version and the assets it is installed on, and
Yaqiz shows which CVEs affect exactly those versions, on which assets. This page explains the software list, how to
add software by hand or upload a whole list, how versions are matched to NVD's affected versions, the software page,
**Scope › Software › Vulnerabilities**, the **Software** tab of an asset, and the findings that the software check
can create. Where the NVD data comes from, and the settings, are in [Software check](../administration/09-software-check.md).

![Scope › Software: tiles for Software 8, Affected 6 with 15 distinct CVEs, Known exploited 3, Critical 1, High 5,
Medium 0, May be affected 1 and Highest CVSS 9.8, and the list with Apache Software Foundation HTTP Server 2.4.57 (5
CVEs, matched by name), Google Chrome 120.0.6099.109 (3 CVEs, 1 KEV, CPE) and six more](../images/software-list.png)

*(new in 1.1.23)* Software also comes in from a connector: **ManageEngine Endpoint Central**, with **Installed
software** ticked under **Bring in**, reads each mapped computer's installed software at every sync and adds it as an
upload would. A new item has the source **Connector**; an item of the same vendor, product and version that an upload
created is reused, not doubled. Installations that Endpoint Central no longer lists are removed (an empty list removes
nothing); installations from uploads or by hand are never touched ([Asset inventory
connectors](../connectors/02-scanner-connectors.md#asset-inventory-connectors-new-in-1123)). The **Software** dashboard
follows the inventory on one page ([Dashboards](../reports/03-dashboards.md#the-software-dashboard)).

## Who can see and change software

Software belongs to one organization and is installed on assets of that organization.

* **See** a software item: you can see its organization (a role on the organization or a global role with **View
  assets**), or an asset it is installed on. A member of single assets sees only the installations on those assets;
  software installed only on assets you cannot see does not exist for you.
* **Add, change or delete** software: **Edit assets** (`asset.edit`) for its organization, or on every asset it is
  installed on. Installing it on an asset, or removing it from one, needs **Edit assets** on that asset. Installations
  on assets you cannot see are kept when you save.
* **Export** needs **Export assets** (`asset.export`) somewhere. **Check now** needs **Edit assets** somewhere.
* The settings and NVD feed files need **Edit system settings** (`config.settings`).

## The software list

**Scope › Software › All** lists the software you can see, sorted by the highest severity of its CVEs.

* **Tiles**: **Software** (and how many have no NVD data), **Affected** (software with at least one CVE, and the
  number of distinct CVEs), **Known exploited** (software with a CVE in the CISA KEV catalogue), **Critical**, **High**
  and **Medium** (software by the highest severity of its CVEs), **May be affected** (version unknown) and **Highest
  CVSS** (with how many affected items are matched by name). The tiles count what the filters keep.
* **Add filter** offers three groups. **Software**: **Vendor**, **Product**, **Version**, **Added by** (**Upload**,
  **Hand** or, *new in 1.1.23*, **Connector**) and *(new in 1.1.23)* **Vendor (exactly)**, **Product (exactly)** and
  **Version known**. **Where**: **Organization**, **Installed on asset**, **Installed on an asset**.
  **Vulnerabilities**: **Has CVEs**, **Known exploited (KEV)**, **Highest severity** (**Critical**, **High**,
  **Medium**, **Low** or **None or not scored**), **May be affected (version unknown)**, **Checked against NVD data**
  and **Matched by** (**CPE** or **Name (to confirm)**). The search box finds a vendor, product, version or CPE name.
* **Columns**: **Software** (vendor and product, marked **CPE** when it has a CPE name), **Version** (**Unknown** when
  empty), **Organization**, **Installed on**, **CVEs**, **By severity** (C, H, M, L), **KEV**, **Highest CVSS** and
  **Matched by** (**CPE** in green, **By name** in amber). **Columns** adds **Owner** and **Checked**.
* Above the list, **Last checked** says when the last check ran (**Checking against NVD…** while one runs); a notice
  says why when NVD cannot be reached or online lookups are off ([below](#when-the-cves-are-unknown)).

The **CVEs** column counts the CVEs that affect the software's version:

| Shows | Means |
|---|---|
| A number, such as **5** | CVEs that NVD lists for this version |
| **+4?** after the number | CVEs of this product that may affect it: the version is unknown, so they are not counted |
| **0** | NVD has data for the product, and none of its CVEs affects this version |
| **Unknown** | Yaqiz has no NVD data for the product, so the list of CVEs is unknown, not empty: hover it for the reason |
| **Not checked yet** | The software has not been checked since it was added |

The buttons at the top: **Vulnerabilities** opens [every CVE of your software](#software-vulnerabilities), **Export**
downloads the filtered list in the upload format, **Check now** checks the software you can see again ("Checking 8
software items against NVD. The results appear in a few minutes."), **Upload CSV / Excel** starts an
[upload](#upload-a-software-list) and **Add software** opens the form. **Template** next to the filters downloads a
template with example rows.

## Add software by hand

1. Click **Add software** on the list, or on the **Software** tab of an asset.
2. Choose the **Organization** and enter the **Vendor** and **Product**, for example `Apache Software Foundation` and
   `HTTP Server`.
3. Enter the **Version** as the vendor writes it, for example `2.4.57`. Empty means unknown: the software is then
   listed as "may be affected".
4. Optionally enter a **CPE name**, such as `cpe:2.3:a:apache:http_server:2.4.57:*:*:*:*:*:*:*`. With it, NVD data is
   matched exactly; without it, by the vendor and product names. The field suggests CPE names from the NVD data Yaqiz
   holds.
5. Optionally choose an **Owner** or an **Owner group**, tick the assets under **Installed on** (assets of the same
   organization) and add **Notes**.
6. Save. The software is matched at once with the NVD data at hand, then checked against NVD in the background.

The same version of the same product in one organization is one software item: adding it again is refused. *(Changed in
2.1.0)* An **Owner group** must be a group you may see, as an **Owner** must be a person you may see; another one is
refused ([Who sees whom](../administration/01-users-groups-roles.md#who-sees-whom)).

## Upload a software list

**Scope › Software › Uploads** changes many software items from one CSV or Excel file. As with asset bulk changes,
nothing is written when you upload: Yaqiz first lists every change for review, and an applied upload can be undone.
*(new in 1.1.16)* The same upload is step 2 of **Scope › Endpoints › Uploads**, after the endpoints themselves
([Endpoint uploads](08-endpoints.md#scope--endpoints--uploads)).

1. **Download.** Click **Download current list** for the software you may export, one row per software and version
   with the assets it is installed on, or **Template** for example rows.
2. **Edit.** Fill in or change `vendor`, `product`, `version`, optionally `cpe`, the owner and `installed_on`. Write
   `yes` in `delete` to remove software.
3. **Review and apply.** Click **Upload CSV / Excel**, choose the **File** (CSV or `.xlsx`, first sheet, up to 10 MB
   and 10,000 rows), optionally enter a **Name**, and click **Review the upload**. Check the review, then click **Apply
   upload**.

The columns:

| Column | Takes |
|---|---|
| `software_id` | The id of existing software, as in a downloaded list. Empty for new software |
| `vendor`, `product` | Required for new software, for example `Microsoft` and `SQL Server 2019` |
| `version` | As the vendor writes it: `2.4.57`, `1.1.1w`, `8.0u391`. Empty or `latest` is an unknown version |
| `cpe` | Optional CPE 2.3 name. Without it, NVD is matched by name |
| `organization` | Organization name. May stay empty when the assets in `installed_on` are all in one organization |
| `owner`, `owner_group` | A user name or e-mail address; a group name |
| `installed_on` | Asset names, IP addresses or host names, separated by commas, semicolons or line breaks |
| `notes` | Free text |
| `delete` | `yes` deletes the software |

* **Format the version column as text in Excel**, or `2.40` becomes `2.4`.
* **Hosts are matched as Many assets uploads match them**: the asset name first, then an IP address, a host name, an
  IP address in an asset's description and the short host name, over the assets you can see
  ([How hosts are matched](../import/02-one-or-many-assets.md#how-hosts-are-matched)). A host that matches no asset, or
  several, is listed under **Hosts not matched**, and the software is not installed on it; the other hosts of the row
  still are.
* **Rows of the same software** (organization, vendor, product and version) make one item, and their assets add up.
  Software that exists already is updated, never added twice.
* **Rows without `software_id` add installations**: the software is installed on the assets named, and stays on the
  others. **A row with `software_id`** gives the complete list of assets you may export, as in a downloaded list, so a
  host you remove from the cell has the software removed.
* An empty cell changes nothing.

This file adds two products, one of them on a server named by its IP address:

```csv
software_id,vendor,product,version,cpe,organization,owner,owner_group,installed_on,notes,delete
,Apache Software Foundation,HTTP Server,2.4.57,,Retail,,,srv01.example.com; 192.0.2.21,Public web front end,
,7-Zip,7-Zip,23.01,cpe:2.3:a:7-zip:7-zip:23.01:*:*:*:*:*:*:*,Retail,,,"laptop-042.example.com, laptop-055.example.com",,
```

**The review** has the tiles **Rows**, **Software added**, **Software changed**, **Versions changed**, **Software
deleted**, **Installations added**, **Installations removed** and **Errors**, and the cards **Errors**, **Hosts not
matched**, **Software added**, **Software changed** (each changed field with its old and new value, and the assets added
and removed) and **Software deleted**. **Filter by software, asset or message** narrows the cards.

![Review of the upload Software list, December: 3 rows, 1 software added (7-Zip 24.09 on laptop-063.example.com), 2
changed (Google Chrome from 120.0.6099.109 to 120.0.6099.129, RARLAB WinRAR from 6.22 to 7.01 and removed from
desktop-121.example.com), and laptop-099.example.com under Hosts not matched](../images/software-upload-review.png)

* **Errors** name the row, the column and the value, for example an organization that does not exist or an asset of
  another organization. An upload with errors cannot be applied: fix the file and upload it again.
* **Hosts not matched** are warnings, for example "laptop-099.example.com matches no asset you can see: the software is
  not installed on it. Check the name, or add the asset first (Assets › Bulk changes)." The upload can still be
  applied.
* **Apply upload** checks every row again, as the person who applies it, and writes everything at once. When the
  software or the assets changed since the review, nothing is written and the new review is shown: check it and apply
  again.
* **Discard** abandons a draft. **Undo** on an applied upload creates a new upload that reverses it (software it added
  is deleted, fields and installations are restored, software it deleted is added again): review it and apply it.
* **Status** filters the list by **To review**, **Applied** and **Discarded**. You see the uploads you created or
  applied; superusers and global Owners see all.

### Record upgrades and removals

Download the current list, change the `version` of a row (with its `software_id`) to the new version, or remove the
hosts that no longer have the software from its `installed_on` cell, and upload the file. A downloaded list that you
upload unchanged changes nothing.

A row with a new version and no `software_id` adds new software next to the old version, which stays installed: use
it when both versions run side by side.

## How software is matched to CVEs

Yaqiz compares the version of each software item with the affected versions that NVD lists for each CVE: exact
versions, ranges ("from 2.4.17 and before 2.4.59") and "every version".

* **With a CPE name** the product is matched exactly: the CPE's vendor and product, and its version when it names one.
* **Without a CPE name** the vendor and product are turned into the CPE names NVD most likely uses (company suffixes
  such as Inc. or Foundation left out). The software is marked **By name**, and its page asks you to confirm the match
  ([below](#the-software-page)).
* **Versions are compared as vendors number them**: numbers as numbers (2.4.58 is before 2.4.59, and 2.4 equals
  2.4.0), letter releases after their number (1.1.1w is after 1.1.1t and before 1.1.2), update and patch suffixes
  (8.0u391 is before 8.0u401), long build numbers (10.0.19045.3803 is after 10.0.19045.3693), and pre-releases before
  the release (2.0-rc1 is before 2.0).
* **A final "v" is a letter like the others** *(fixed in 1.1.16)*: 1.1.1u is before 1.1.1v, and 1.1.1v before 1.1.1w
  and 1.1.2. Before 1.1.16 the "v" was left out, so OpenSSL 1.1.1v counted as 1.1.1: the CVEs fixed in 1.1.1v, such as
  CVE-2023-3817, were missed on 1.1.1a to 1.1.1u, and software at 1.1.1v was shown as affected by the CVEs fixed in
  1.1.1a to 1.1.1u. A "v" right before a number is still left out (Jetty's 9.4.51.v20230217 matches NVD's 9.4.51), and
  so is a "v" in front (v2.4.58).
* **An unknown version** (empty, `latest`, `unknown`, or without a digit): a CVE that affects a range or an exact
  version gives **May be affected (version unknown)**. Such CVEs are listed apart and are never counted as affecting
  the software or made into findings. A CVE that NVD lists for every version still counts.
* **KEV**: a CVE is flagged known exploited when NVD says so, when a CISA KEV advisory names it, or when
  auto-enrichment marked it.
* NVD's "running on" conditions (an application only affected on a given operating system) are not evaluated: such a
  CVE counts for the application wherever it runs.

### When software is checked

Software is matched after each applied upload, when its version or CPE name changes, when new NVD or KEV data arrives,
on **Check now**, and once a day. A check first matches with the NVD data at hand, then looks the products up in NVD
when online lookups are on, then matches again what changed. Server administrators run the same check with
`manage.py check_software` ([Server commands](../support/01-server-commands.md#3-management-commands-inside-the-api-container)).

### When the CVEs are unknown

A software item for which Yaqiz has no NVD data shows **Unknown** instead of **0**, with the reason, on the list and as
an amber **CVEs unknown** banner on its page:

| Reason | What to do |
|---|---|
| "NVD could not be reached to look up apache:http_server (…). The list of CVEs is unknown, not empty." | Allow NVD under **Settings › System settings › Outbound connections**, or load NVD feed files |
| "Online NVD lookups are switched off (Settings › Software check) and no NVD data names this product." | Load NVD feed files, switch lookups on, or set a CPE name |
| "There is no NVD feed (Settings › Advisory feeds) …" or "The NVD feed is switched off …" | Switch the NVD feed on, or load NVD feed files |
| "Not looked up in NVD yet: the next check does it." | Wait for the next check, or click **Check now** |
| "The vendor or product name is empty." | Fill them in |

Once NVD feed files have been loaded, or a lookup of the product succeeded, Yaqiz has data for the product and a
software item without CVEs shows **0**. See [Software check](../administration/09-software-check.md).

## The software page

Click a software item to open it. **Check now** checks this item, **Edit** opens the form and **Delete** deletes the
software and its installations; findings the software check made for it are closed.

![Software page of Apache Software Foundation HTTP Server 2.4.57: matched by name, with the button Use
cpe:2.3:a:apache:http_server:2.4.57; Vulnerabilities with 5 affecting CVEs and highest CVSS 9.8; Details; and the CVEs
tab with CVE-2024-38476 (Critical, before 2.4.60) and four more](../images/software-item-cves.png)

* **Matched by name**: the amber note asks you to check that the CVEs are about this software, and offers CPE names
  from NVD's data as buttons, such as **Use cpe:2.3:a:apache:http_server:2.4.57:…**. A click saves the CPE name ("CPE
  name saved: the software is matched by it now"), and the software is matched exactly from then on.
* **Vulnerabilities**: **Affecting CVEs**, **Known exploited**, **Highest CVSS**, **May be affected** and the CVEs **By
  severity**.
* **Details**: **Organization**, **CPE name** ("None: matched by name"), **Owner**, **Owner group**, **Added** (by whom,
  by upload or by hand), **Last checked** and **Notes**.
* The **CVEs** tab lists **CVE**, **Severity**, **CVSS**, **KEV**, **Affected versions (NVD)**, **Published**,
  **Description** and a link to NVD. Filter it by **Status** (**Affected** or **May be affected (version unknown)**),
  **Known exploited (KEV)** and **Severity**.
* The **Installed on** tab lists each **Asset** (opening its **Software** tab), **Found by** (how the upload matched it,
  such as **Asset name** or **IP address**), **As written** in the file, **Since**, and a link to the asset's findings.

## Software vulnerabilities

**Scope › Software › Vulnerabilities** lists every CVE that affects your software, with **CVE**, **Severity**,
**CVSS**, **KEV**, **Software**, **Assets** and **Published**. Filter by **Status**, **Known exploited (KEV)**,
**Severity**, **Organization** and **Asset**. A CVE opens its page: the description, **Published**, **Last changed in
NVD**, the CVSS vector, the KEV facts (**Known exploited (CISA KEV)**, **KEV due date**, **Required action**), the
**Affected software** with the assets each one is installed on, and the software that **may be affected**. **NVD**
opens the CVE at NVD, and **Findings with this CVE** opens the findings that scanners reported for it.

## The Software tab of an asset

The asset page has a **Software** tab: the software installed on the asset, with **CVEs**, **By severity**, **KEV**,
**Highest CVSS** and **Match**. Click a row to see its CVEs below the table. **CVEs on this asset** opens
**Software vulnerabilities** for this asset, and **Add software** adds software to it.

## Findings from software

The software inventory lists CVEs and changes nothing else. An administrator can make the matches findings, under
**Settings › Risk & matching › Software check › Create findings from software matches** (off by default). Each asset
then gets one finding per CVE that affects software installed on it, so SLAs, playbooks, tickets, Statistics and
reports count them:

* the title is "CVE-2024-38476 in Apache Software Foundation HTTP Server 2.4.57", the severity and CVSS come from NVD,
  and the software is the finding's component;
* the findings are in the assessment **Yaqiz software check** of the asset, scan **Installed software**, made by the
  scanner **Yaqiz software check**;
* a finding closes by itself when the software is upgraded to a version the CVE does not affect, or removed from the
  asset, and reopens if it is affected again;
* a risk-accepted, false positive or out-of-scope finding is never changed;
* when a scanner reports the same CVE on the same asset, the software check's finding is a duplicate of the scanner's,
  so nothing is counted twice;
* "may be affected (version unknown)" never makes a finding;
* *(new in 1.1.24)* like any new vulnerability, each finding gets an owner by its category. Installed programs such as
  browsers, Java and Office are in the category **Software**, which goes to the asset's server owner by default.
  *(Changed in 1.1.28)* When the server owner cannot see the asset and its vulnerabilities, the finding goes to the
  team chosen under **If nobody can take it** for the route, if that team can, and otherwise it has no owner
  ([Vulnerability routing](../administration/10-vulnerability-routing.md)). The **Owner** and **Owner group** of a
  software item do not own its findings.

The findings of an asset are brought up to date after every check, after its software changes and after every upload
into the asset. See [Software check](../administration/09-software-check.md#findings-from-software).

## From a script

Everything on these pages has an API under `/api/v3/software/`: the list with the same filters, `summary/`, `export/`,
`template/`, `check/`, the CVEs (`/software/cves/`) and uploads (`/software/uploads/`, with `apply/`, `discard/` and
`undo/`). An unknown query key is refused with a 400 naming it. See
[API queries](../support/03-api-queries.md#software-inventory) and
[Filter queries](../support/02-filter-queries.md#44-software-keys).

## Related

* [Software check](../administration/09-software-check.md): NVD data, online lookups, NVD feed files, findings
* [Endpoints](08-endpoints.md): the workstations and laptops the software runs on
* [One asset or many assets](../import/02-one-or-many-assets.md#how-hosts-are-matched): how hosts are matched
* [Structure and bulk changes](02-hierarchy-and-change-plans.md): add the assets first
* [Advisories](../findings/08-advisories.md): new CVEs and the watchlist
