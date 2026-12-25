# 2. Filter queries

Every key that the **Filters (JSON)** boxes understand, what it does and which values it takes, with a cookbook of
ready-to-paste queries. The same keys filter the Findings page (in its address), dashboard widgets, report blocks,
report previews and schedules, and the API. Written for **Yaqiz 2.2.2**; what each release added is marked with its
version, such as *(new in 1.1.24)*. 1.1.16 adds no key; it adds the page **Scope › Endpoints › Vulnerabilities**
(marked *(new in 1.1.16)*). Later releases add the **Table** widget and the **Owner group** and **Owner**
groupings *(new in 1.1.20)*; the asset keys `not_asset_type`, `never_scanned`, `last_scanned_after`,
`last_scanned_before` and `os_family`, the finding keys `application_security` and `asset_os_family`, the widget data
model `software` and its keys, and the example filters under each **Filters (JSON)** box *(new in 1.1.23)*; the
category `software`, the finding key `owner_source` and the owner role keys of assets *(new in 1.1.24)*; the keys
marked *(new in 1.1.28)*; the finding key `has_control` *(new in 2.2.2)*. 1.1.17 to 1.1.19, 1.1.21, 1.1.22, 1.1.25,
1.1.26, 1.1.29 and 1.1.30 add no key, and neither do 2.0.1 to 2.2.1: 2.1.0 adds a sort, `worklist`
([Order and paging](#order-and-paging-findings-page-and-api)), and since 2.2.0 an upload fills in what the key
`reachability` reads ([Exploitability](#exploitability)). Every key and every example on this page was run against
1.1.12; the keys and queries new in 1.1.13 (marked *(new in 1.1.13)*) were checked against the 1.1.13 code, those new in
1.1.14 (marked *(new in 1.1.14)*) were run against a 1.1.14 test installation with fictional data, and those new in
1.1.15 (marked *(new in 1.1.15)*: asset types, endpoints, the software lists) against a 1.1.15 test installation with
fictional endpoints and software. Where the cookbook's newer queries were run is said at the start of
[7. Cookbook](#7-cookbook).

*(1.1.29)* The screens name things in Yaqiz's own words since 1.1.29: assessments (`engagement` in the keys), scans
(`test`), scanners (`test_type`), bundles (`finding_group`), and **Open**, **Confirmed** and **Fixed** findings. The
keys, the API names and the stored values keep their names, so every query on this page works as before. The status
keys also take the new status words, and the scanner keys the new scanner names (`Trivy`, `ZAP` …); the earlier words
and names still work ([what was renamed](../upgrade-notes.md#upgrading-to-1129)). *(1.1.30)* The asset **Grade** (A to
F, `grade`) has its name back: 1.1.29 showed it as a health score from 0 to 100 with score bands.

*(2.0.0)* The **Filters (JSON)** boxes, the Findings page and the other lists, **Statistics**, playbook scopes and the
API `/api/v3/` take the keys in Yaqiz's own words, the v3 names: `assessment` and `scan` instead of `engagement` and
`test`, `scanner` instead of `test_type`, `confirmed`, `is_fixed` and `fixed_past_days` instead of `verified`,
`is_mitigated` and `mitigated_past_days`, and so on. Filters saved with the earlier keys keep working, and links with
them open the same list. This page uses the v3 names; `/api/v2/` keeps the earlier ones. Every name that changed is in
[v3 names of the filter keys](#v3-names-of-the-filter-keys-200).

The examples use the fictional sample organizations **Payments Platform** (id 1), **Retail** (id 2), **Data Platform**
(id 3) and **Internal IT** (id 4), the host `vm.example.com`, and the people alice (user id 2) and bob (user id 3). Your
ids differ: see [Find an id](#find-an-id).

In this page:

1. [Where filter queries are used](#1-where-filter-queries-are-used)
2. [Finding filter keys](#2-finding-filter-keys)
3. [Statistics filters and their Findings keys](#3-statistics-filters-and-their-findings-keys)
4. [Asset, assessment and scan filter keys](#4-asset-assessment-and-scan-filter-keys)
5. [Dashboard widgets](#5-dashboard-widgets)
6. [Report blocks](#6-report-blocks)
7. [Cookbook](#7-cookbook)
8. [Troubleshooting](#8-troubleshooting)

---

## 1. Where filter queries are used

| Where | Box or place | Keys | Good to know |
|---|---|---|---|
| **Findings** (**Fix first** *(new in 2.1.0)*, **Open**, **Fixed**, **Risk accepted**, **All**), and the findings tables on asset, assessment and scan pages | The page address, and the chips of **Add filter** and **Keyword search** | [Finding keys](#2-finding-filter-keys) | `https://vm.example.com/findings?is_open=true&severity=Critical,High`. Bookmark it or send it: the receiver sees only what their own permissions allow. *(2.2.0)* **Views** saves the filters, the sort and the columns under a name, for you or for a team ([Filters and saved views](../findings/06-filters-and-views.md)). A key the page does not know shows "Unknown filter" instead of the list (since 1.1.13). *(2.0.0)* An address with 1.x keys is changed to the v3 names when it opens. |
| **Workspace › Dashboards**, **Customize**, **Add widget** or **Configure** | **Filters (JSON, same keys as the list pages)** | Finding, asset, assessment or scan keys, after the **Data model** | Clicking a count tile, or an element of a finding chart, opens the list with the same keys. |
| **Workspace › Reports › Layouts**, blocks **Metrics**, **Chart**, **Findings table** and **Finding details** | **Filters (JSON)** | Finding keys | **Metrics** always adds `"is_open": "true"`. |
| Same, block **Assets table**, and a **Chart** of assets *(new in 1.1.13)* | **Asset filters (JSON)** (**Filters (JSON)** of the chart) | [Asset keys](#41-asset-keys) | Of the runtime filters, only the [keys with an asset equivalent](#how-runtime-filters-combine-with-block-filters) reach these blocks. |
| A layout's **Preview** | **Runtime filters (JSON, optional)** | Finding keys | Shows what you may view, in the browser; no report file is kept. |
| **Workspace › Reports › Created**, **Generate report** | **Runtime filters (JSON)** | Finding keys | They narrow every block: the block's own filters and these both hold. |
| **Workspace › Reports › Scheduled**, **New schedule** | **Runtime filters (JSON)** | Finding keys | The report is generated as the schedule's owner: `me` means the owner. |
| **Scope › Assets › All**, **Scope › Assessments**, **Scope › Scans** | The page address and **Add filter** | [Asset, assessment and scan keys](#4-asset-assessment-and-scan-filter-keys) | `/assets?end_of_life=true` lists the end-of-life servers (1.1.13). A key the list does not know shows "Unknown filter" (since 1.1.13). |
| **Scope › Endpoints › All** *(new in 1.1.15)* | The page address and **Add filter** | [Asset keys](#41-asset-keys) | The asset list of the endpoints: `/assets/endpoints?not_seen_past_days=30` lists the endpoints not seen for 30 days. |
| **Scope › Endpoints › Vulnerabilities** *(new in 1.1.16)* | The page address and **Add filter** | Finding keys, as in the Vulnerability explorer | Always on endpoints (`asset_type` is fixed and not offered): `/assets/endpoints/vulnerabilities?known_exploited=true` lists the exploited vulnerabilities on endpoints. |
| **Scope › Software** (**All**, **Vulnerabilities**) *(new in 1.1.15)* | The page address and **Add filter** | [Software keys](#44-software-keys) | `/software?known_exploited=true`. No report block or playbook takes these keys; *(1.1.23)* the widget **Data model** `software` does. |
| **Respond › Playbooks › Playbooks**, a playbook's **Scope** (**Add filter** or **Raw JSON**) | The playbook's scope | Finding keys (asset keys for **Asset scope**) | `me` matches nobody in a playbook; enter a user id. See the [user guide, chapter 5](../user-guide/05-automation.md). |
| **Workspace › Statistics** | Its own filter bar (no JSON box) | [Statistics keys](#3-statistics-filters-and-their-findings-keys) | Every number opens the Findings page with the matching finding keys. |
| The API | Query string, or the `filters` object of a JSON body | All of the above | `/api/v3/`; `/api/v2/` takes the 1.x names. See [The API](#the-api) below. |

### v3 names of the filter keys (2.0.0)

*(2.0.0)* The keys have Yaqiz's own words, the names of `/api/v3/`. Every place on this page takes them: the **Filters
(JSON)** boxes of widgets and report blocks, the runtime filters of **Preview**, **Generate report** and schedules, the
addresses of the Findings page and the other lists, **Statistics**, playbook scopes and `/api/v3/`. Only `/api/v2/`
keeps the 1.x names, for scripts written for Yaqiz 1.x.

* **Filters saved before 2.0.0 keep working.** Widgets, report blocks, schedules and playbook scopes keep their keys and
  count the same. Their boxes show them with the v3 names, and saving them unchanged keeps them as they are.
* **Links keep working.** An address with 1.x keys, from an e-mail or a bookmark, opens the same list: the web app
  changes it to the v3 names when it opens, `/findings?test=12&verified=true` to `/findings?scan=12&confirmed=true`.
  It changes the status words, the assessment statuses and types and the sort (`o=-mitigated` to `o=-fixed_at`) too.
  `product` and `prod_type` are not changed: the page refuses them ("Not a v3 field: use asset." or "… use
  organization.").
* **A 1.x key typed now is unknown.** The editor says "Unknown filter: test_type. Use the filter keys of findings." and
  **Save widget** stays disabled; `/api/v3/` answers 400 `{"test_type": ["Not a v3 field: use scanner."]}`. A 1.x value
  is refused the same way: "Not a v3 value: use fixed instead of Mitigated." Use the v3 names below.

| Where | 1.x | v3 |
|---|---|---|
| Finding keys | `engagement`, `engagement_status`, `test`, `test_type`, `test_type_category`, `scan_type` | `assessment`, `assessment_status`, `scan`, `scanner`, `scanner_category`, `upload_format` |
| Finding keys | `verified`, `is_mitigated`, `false_p`, `duplicate`, `under_review`, `static_finding`, `dynamic_finding` | `confirmed`, `is_fixed`, `false_positive`, `is_duplicate`, `in_review`, `static_analysis`, `dynamic_analysis` |
| Finding keys | `mitigated_within_sla`, `mitigated_after`, `mitigated_before`, `mitigated_past_days` | `fixed_within_sla`, `fixed_after`, `fixed_before`, `fixed_past_days` |
| Finding keys | `sla_expiration_after`, `sla_expiration_before`, `sla_expiration_past_days` | `sla_due_after`, `sla_due_before`, `sla_due_past_days` |
| Finding keys | `sla_days_remaining_less_than_equal_to`, `sla_days_remaining_greater_than_equal_to` | `sla_days_left_max`, `sla_days_left_min` |
| Finding keys | `unique_id_from_tool`, `vuln_id_from_tool`, `finding_group`, `import_id`, `import_action` | `scanner_finding_id`, `scanner_rule_id`, `bundle`, `scan_upload`, `upload_action` |
| Asset keys | `sla_configuration`, `prioritization_engine` | `sla_policy`, `risk_model` |
| Assessment keys | `engagement_type` | `assessment_type` |
| Scan keys | `test_type`, `engagement` | `scanner`, `assessment` |
| Finding, asset, assessment and scan keys | `product`, `prod_type` | not accepted: `asset`, `organization` |
| Status words (`status_any`, `status_all`, `status_none`) | `Verified`, `Unverified`, `Mitigated`, `Under Review`, `Under Defect Review` (any case) | `Confirmed`, `Unconfirmed`, `Fixed`, `In review`, `Fix in review` |
| `location_status` | `mitigated` | `fixed` |
| Assessment status (`status`, `assessment_status`) | `Not Started`, `In Progress`, `On Hold`, `Completed`, `Cancelled` | `planned`, `in_progress`, `on_hold`, `done`, `cancelled` |
| Assessment type (`assessment_type`) | `Interactive`, `CI/CD` | `manual`, `pipeline` |
| Sort (`o`, `ordering`) | `mitigated`, `sla_expiration_date`, `asset__name`, `numerical_severity` | `fixed_at`, `sla_due_date`, `asset_name`, `severity_rank` |
| Widget **Data model** (`model`) | `engagement`, `test`; `product` | `assessment`, `scan`; `product` is not accepted: `asset` |
| Widget **Group by** and **Split series by** | `engagement`, `engagement_type`, `test_type`, `test_type_category`, `mitigated` | `assessment`, `assessment_type`, `scanner`, `scanner_category`, `fixed_at` |

The other keys keep their names, and so do the keys of the software lists: there `product` is the software's product
name. The Findings page and the API take 128 finding keys on `/api/v3/` (130 on `/api/v2/`, with `product` and
`prod_type`).

### Rules for the JSON

A filter query is one JSON object: each key is a filter, each value says what to keep. All keys must hold at the same
time (AND); the values of one key are alternatives (OR).

```json
{"is_open": "true", "severity": "Critical,High", "organization": "2"}
```

* **Write values as strings.** The Findings address only has text, so strings let you copy a query between a widget, a
  report and the address. In the JSON boxes, numbers (`2`), `true`/`false` and JSON lists (`["Critical", "High"]`) work
  too.
* **Lists are comma separated**: `"Critical,High"`. Spaces after the commas are ignored. In the address, a repeated key
  (`severity=Critical&severity=High`) also works.
* **Yes/no keys** take `"true"` or `"false"` (also `1`/`0`, `yes`/`no`, `on`/`off`, in any case). Anything else, such as
  `"flase"`, is refused.
* **Ids are whole numbers**, as strings: `"organization": "2"` or `"organization": "1,2"`. A name where an id belongs
  (`"organization": "Retail"`) is refused with "Enter a whole number."
* **Dates** are `YYYY-MM-DD`. The `_after` and `_before` keys include the day itself.
* **Day counts** (`_past_days`, `age_gte`, `sla_days_left_…`) are whole numbers from -36500 to 36500.
* **Choice values** (severity, risk, status, category, scanner category, criticality, reachability, …) are matched in
  any case: `"critical"` works. An unknown choice is refused. **Names** (scanner names, tags, grades) must be
  written exactly, in the same case; an unknown name matches nothing.
* **`me`** stands for the person who looks at the page: allowed in `assignee`, `reviewer`, `owned_by`, the people of
  owner roles (`server_owner_user` …, *1.1.24*) and business owners (`business_owner`, `asset_business_owner`,
  *1.1.28*). In a scheduled report it is the schedule's owner. **`none`** is allowed in `assignee` (no
  assignee) and, since 1.1.28, in `owned_by` and `owned_by_group` (no owner).
* **An empty value** (`""` or `null`) means "no filter" for that key.
* **Size limits** of a stored query (widget, report block, runtime filters): at most 100 keys, 500 values per list and
  2,000 characters per text.

### When a key or a value is wrong

| Mistake | Findings page and API | Dashboard widget | Report block and runtime filters |
|---|---|---|---|
| **Unknown key**, for example the typo `"severty"` | **Refused** (since 1.1.13): HTTP 400 that names the key, `{"severty": ["Unknown filter. Use the filter keys of findings."]}`. The Findings page shows "severty: Unknown filter. Use the filter keys of findings." instead of the list. | Refused: the editor says "Unknown filter: severty. Use the filter keys of findings." and **Save widget** stays disabled. A widget saved before 1.1.12 shows "Unknown filter: severty." instead of its number. | Refused: saving the layout says "Block 1: Unknown filter: severty."; **Preview**, **Generate report** and schedules say "Unknown filter: severty.". A block saved before 1.1.12 shows the message in its place; a schedule saved before 1.1.12 fails with it. |
| **Bad value of a known key**, for example `"severity": "Critcal"` | HTTP 400 that names the key: `severity: Unknown value 'Critcal'. Use one of: Critical, High, Medium, Low, Info.` | *(Changed in 1.1.19)* Refused when it is saved, with a message that names the widget by its title and the filter, for example `Widget “Open criticals”: query 'filters': severity: Unknown value 'Critcal'. …`. A widget saved before 1.1.19 shows the message in red instead of its number or chart. | *(Changed in 1.1.19)* A block with such a value is refused when the layout is saved ("Block 1: severity: Unknown value 'Critcal'. …"). **Preview** shows the message. A block saved before 1.1.19 makes a generated or scheduled report end **failed** with it; a **Chart** block prints "Chart unavailable: …" in the report. |
| **Not a JSON object**, for example `is_open=true` | — | The editor says "Filters must be a JSON object, e.g. {"is_open": "true"}" and **Save widget** stays disabled. | The editor says "Must be a JSON object, e.g. {"is_open": "true"}". |

Every place refuses a key it does not know: widgets, report blocks, runtime filters, schedules, a bulk change by
filters through the API (`POST /api/v3/findings/bulk/` with `filters`, which answers `Unknown filter.`) and, since
1.1.13, the list pages and their API. A key of another data model is unknown too: `{"severity": "Critical"}` on an
`asset` widget, an **Assets table** or `/api/v3/assets/` is refused. In 1.1.12 and earlier the Findings page and the
list API skipped an unknown key without a message, so a typo in an address widened the result.

*(new in 1.1.23)* The widget editor, report blocks, **Preview**, **Generate report**, schedules and playbook scopes say
what to use instead of an unknown key: "Unknown filter: severty. Did you mean severity?", or on an asset widget
"Unknown filter: asset_end_of_life. Did you mean end_of_life or on_end_of_life_server?", with buttons that rename the
key and keep its value. A key of another data model says so: "Unknown filter: outside_of_sla (a filter of findings).
Use the filter keys of assets." Under each of these fields, **Examples:** and the keys of the data model are buttons
that fill in the filters ([Dashboards](../reports/03-dashboards.md#examples-and-keys-new-in-1123)).

**Lists that refuse an unknown key** *(new in 1.1.13)*: the findings list (`/api/v3/findings/`), its counts
(`/findings/counts/`) and its export (`/findings/export/`), the Vulnerability explorer (`/vulnerability-explorer/`) and
**Libraries** (`/components/`), which take the finding keys, and the asset, assessment and scan lists (`/assets/`,
`/assessments/`, `/scans/`), which take their own keys. Besides its filter keys, a list accepts only these parameters:

| Parameter | Accepted by | What it does |
|---|---|---|
| `limit`, `offset` | Every list | Rows per page and the first row |
| `o` (or `ordering`) | Every list | The order; an unknown sort name in it is skipped, not refused |
| `page`, `page_size` | Every list | Accepted and not used: the lists page with `limit` and `offset` |
| `format` | Every list | The API's answer format: `json`, or `api` for the browsable API |
| `q` (or `search`) | Every list | **Keyword search**: a finding key and an asset key, also read by the assessment and scan lists |
| `format_type` (or `export_format`) | `/findings/export/` only | `csv` (default), `xlsx` or `json` |

Any other parameter answers 400 and names it, also a key in the wrong letter case (`Severity=`), the name a parameter
has in another product (`cve`, `tag`, `test__engagement__product`, `prefetch`, `related_fields`) and a cache-busting
parameter such as `_=1700000000`. The web interface keeps three page-only keys in its addresses and strips them before
it calls the API: `tab` (the open tab of a page), `view` (a view switch) and `bc` (the title of a findings list
opened from a link). So `/findings?is_open=true&bc=Past%20SLA` works on the page, but a script that copies such an
address into an API call must leave those three out.

`"false"` selects the opposite of `"true"` for every yes/no key: `{"is_open": "false"}` lists the findings that are not
open, `{"missing_priority_data": "false"}` the assets with complete priority data. In 1.1.11 and earlier, `is_open`,
`missing_priority_data` and `overdue` ignored `"false"` and selected everything.

### How runtime filters combine with block filters

Runtime filters (preview, **Generate report**, schedules) narrow every block: the block applies its own filters, then
the runtime filters on top, so both hold. A block never shows more than it would without them.

* **Different keys add up.** Block `{"is_open": "true"}` plus runtime `{"organization": "2"}` shows Retail's open
  findings.
* **The same key narrows too.** Block `{"severity": "Critical"}` with runtime `{"severity": "High"}` shows nothing:
  no finding is both. A runtime `{"is_open": "false"}` empties a block with `"is_open": "true"`.
* **Metrics** counts open findings only, whatever the runtime filters say.
* **Chart** (of findings), **Findings table** and **Finding details** take every runtime filter.
* **Assets table** and a **Chart** of assets take the runtime keys that have an asset equivalent: `organization`,
  `asset` (with `include_child_assets`), `asset_name`, `asset_tags` (the asset's own tags),
  `business_criticality`, `internet_accessible`, *(new in 1.1.14)* `asset_end_of_life` (the end-of-life servers and
  their applications, as the asset key `on_end_of_life_server`), *(new in 1.1.15)* `asset_type`, *(new in 1.1.23)*
  `asset_os_family` (as `os_family`) and *(new in 1.1.28)* `asset_category` (as `category`). The other runtime keys do
  not apply to them.

Who the report is for: **Preview** shows what you may view. A generated or scheduled report covers only the assets on
which its requester (for a schedule: its owner) holds the **Generate reports** permission.

### Find an id

The id is the number in the address of the object's page:

| Object | Where | Address | Filter |
|---|---|---|---|
| Organization | **Scope › Organizations**, open one | `/organizations/2` | `"organization": "2"` |
| Asset | **Scope › Assets › All**, open one | `/assets/6` | `"asset": "6"` |
| Assessment | **Scope › Assessments** | `/assessments/6` | `"assessment": "6"` |
| Scan | **Scope › Scans** | `/scans/40` | `"scan": "40"` |
| Location | **Scope › Footprint** | `/locations/351` | `"location": "351"` |
| Finding | Any findings list | `/findings/57` | `"id": "57"` |
| User | **Settings › Users** (user administrators), or `me` | `/settings/users/3` | `"assignee": "3"` |
| Group | **Settings › Groups** | `/settings/groups/1` | `"owned_by_group": "1"` |
| Bundle | **Findings › Bundles**: the bundle's link | `/findings?bundle=4` | `"bundle": "4"` |
| Upload | The result of a scan upload (**Created findings**, **Closed findings**) | `/findings?scan_upload=229&upload_action=created` | `"scan_upload": "229"` |
| Environment | `GET /api/v3/environments/` (the API) | — | `"environment": "8"` |
| End-of-support entry (1.1.13) | **Settings › Risk & matching › End of support (EOS/EOL)**: the entry's **Assets** count | `/assets?end_of_support_entry=4` | `"end_of_support_entry": "4"` (asset key) |
| Scanner | No id needed: use its name from **Settings › Lists & fields › Scanners** | — | `"scanner": "Trivy"` |

### The API

The keys are the same on `/api/v3/`; `/api/v2/` takes the 1.x names ([v3 names](#v3-names-of-the-filter-keys-200)).
With an API token (see [3. API queries](03-api-queries.md)):

```bash
curl -H "Authorization: Token $TOKEN" "https://vm.example.com/api/v3/findings/?is_open=true&severity=Critical,High&organization=2"
```

| Endpoint | Takes |
|---|---|
| `GET /api/v3/findings/` | Finding keys, `o` (order), `limit` (25 by default, at most 1,000 per page), `offset` |
| `GET /api/v3/findings/counts/` | Finding keys: the total and the count per severity |
| `GET /api/v3/findings/export/?format_type=csv` (or `xlsx`, `json`) | Finding keys: up to 50,000 findings |
| `GET /api/v3/vulnerability-explorer/`, `/components/` | Finding keys, `o`, `limit`, `offset` |
| `GET /api/v3/assets/`, `/assessments/`, `/scans/` | Asset, assessment and scan keys, `o`, `limit`, `offset` |
| `GET /api/v3/software/`, `/software/summary/`, `/software/export/`, `/software/cves/` *(new in 1.1.15)* | [Software keys](#44-software-keys) (the CVE list has its own, in the same section); the lists also `ordering`, `limit` and `offset` |
| `POST /api/v3/widget-data/count/` and `/widget-data/top_records/` | A widget query: `{"model": "finding", "filters": {…}, …}` |
| `GET /api/v3/widget-data/catalog/` | The data models, the **Group by** values per model and the endpoint of each widget type, charts included |
| `POST /api/v3/report-templates/{id}/preview/` | `{"filters": {…}}` (runtime filters); answers the report HTML |

Since 1.1.13 the `GET` lists answer 400 to a parameter that is neither one of their keys nor one of the parameters in
[When a key or a value is wrong](#when-a-key-or-a-value-is-wrong).

---

## 2. Finding filter keys

The boxes, the Findings page and `/api/v3/` take 128 finding keys (*1.1.14 adds `aged` and `asset_end_of_life`; later
releases the keys marked with their version*; `/api/v2/` takes 130, with `product` and `prod_type`). The tables follow
the groups of the **Add filter** menu of the Findings page; the label is what the chip shows. Keys marked *(no chip)*
work in the address, the JSON boxes and the API, but the **Add filter** menu does not offer them and no chip shows them.

### Triage

| Key | Label on screen | Values | Example |
|---|---|---|---|
| `severity` | **Severity** | `Critical`, `High`, `Medium`, `Low`, `Info`; a list keeps any of them | `{"severity": "Critical,High"}` |
| `not_severity` | *(no chip)* | Same values; leaves them out | `{"not_severity": "Info,Low"}` |
| `risk` | **Risk** | `urgent`, `needs_action`, `medium`, `low`, `unscored` (`Needs action` also works) | `{"risk": "urgent,needs_action"}` |
| `status_any` | **Status** | One or more statuses (below); keeps findings with **any** of them | `{"status_any": "Fixed,Risk accepted"}` |
| `status_all` | *(no chip)* | Same values; keeps findings with **all** of them | `{"status_all": "Open,Confirmed"}` |
| `status_none` | *(no chip)* | Same values; keeps findings with **none** of them | `{"status_none": "Duplicate,False positive"}` |
| `is_open` | **Open (actionable)** | `true`: active, and not fixed, false positive, out of scope, risk accepted or a duplicate. `false`: every other finding. | `{"is_open": "true"}` |
| `active` | **Not closed** | `true` / `false`: the active flag (see [Subtle differences](#subtle-differences)) | `{"active": "true"}` |
| `confirmed` | **Confirmed** | `true` / `false` | `{"confirmed": "true"}` |
| `is_fixed` | **Fixed (closed)** | `true` / `false` | `{"is_fixed": "true"}` |
| `false_positive` | **False positive** | `true` / `false` | `{"false_positive": "true"}` |
| `out_of_scope` | **Out of scope** | `true` / `false` | `{"out_of_scope": "false"}` |
| `risk_accepted` | **Risk accepted** | `true` / `false` | `{"risk_accepted": "true"}` |
| `in_review` | **In review** | `true` / `false` | `{"in_review": "true"}` |
| `in_progress` | **In progress (in review or ticketed)** | `true`: in review, or linked to a ticket; `false`: neither | `{"is_open": "true", "in_progress": "true"}` |
| `needs_attention` | **Needs attention (open: past-SLA Critical/High or KEV, attack not blocked)** *(changed in 2.2.2)* | `true`: open, and Critical or High with an SLA date in the past, or known exploited. *(2.2.2)* Not when a control blocks the attack and the risk is `medium` or `low` | `{"needs_attention": "true"}` |
| `has_control` | **Control in place** *(new in 2.2.2)* | `true`: an approved control acts on the finding now ([Controls](../findings/09-controls.md)). `false`: every other finding, closed ones included | `{"is_open": "true", "has_control": "true"}` |
| `category` | **Category** | `windows_os`, `unix_os`, `application`, `software` *(new in 1.1.24)*, `web`, `database`, `network`, `tls_config`, `other` (the keys, not the labels) | `{"category": "windows_os,unix_os"}` |
| `end_of_life` | **End-of-life software (EOS/EOL)** (**End of life (EOS/EOL)** in 1.1.13) | `true` / `false`: the finding is about software past its end of life or end of support | `{"end_of_life": "true"}` |
| `asset_end_of_life` | **On end-of-life server (EOS/EOL)** *(new in 1.1.14)* | `true`: the finding's asset is an end-of-life server, or its parent is (an application on an end-of-life server), whatever the finding is about. `false`: every other finding | `{"is_open": "true", "asset_end_of_life": "true"}` |
| `is_duplicate` | **Duplicate** | `true` / `false` | `{"is_duplicate": "false"}` |
| `static_analysis` | *(no chip)* | `true` / `false`: reported by static analysis | `{"static_analysis": "true"}` |
| `dynamic_analysis` | *(no chip)* | `true` / `false`: reported by dynamic testing | `{"dynamic_analysis": "true"}` |

**Status values** for `status_any`, `status_all` and `status_none` (any case; `False positive` and `false_positive` both
work):

| Value | Keeps findings that are |
|---|---|
| `Open` | Active, and not a duplicate, false positive, out of scope, risk accepted or fixed (as `is_open`) |
| `Inactive` / `Active` | Without the active flag (closed) / with it (not closed) |
| `Confirmed` / `Unconfirmed` | Confirmed / not confirmed |
| `Fixed` | Fixed, and not false positive or out of scope (the **Fixed** list) |
| `Closed` | Fixed, false positive or out of scope |
| `False positive`, `Out of scope`, `Risk accepted`, `Duplicate`, `In review`, `Fix in review` | In that state |

*(1.1.29)* These are the words the screens use since 1.1.29; the **Status** chip offers **Open**, **Confirmed**,
**Fixed**, **Closed**, **False positive**, **Out of scope**, **Risk accepted**, **Duplicate**, **In review** and
**Inactive**. The words of 1.1.28 still work, so saved widgets, report blocks, playbooks and bookmarks keep their
results: `Verified` and `Unverified` (now `Confirmed`, `Unconfirmed`), `Mitigated` (`Fixed`), `Under Review` (`In
review`) and `Under Defect Review` (`Fix in review`). A value that is neither is refused with a list of the new words.
`Active` reads the active flag only: for the open findings use `Open`. *(2.0.0)* Typed now, the words of 1.1.28 are
refused ("Not a v3 value: use fixed instead of Mitigated."); saved filters and links with them keep working, and
`/api/v3/` takes `confirmed`, `fixed` … as well as `Confirmed`, `Fixed` …

The **Category** labels are **Windows OS** (`windows_os`), **Unix / Linux OS** (`unix_os`), **Application**
(`application`), **Software** (`software`, *new in 1.1.24*), **Web (servers, CMS, web apps)** (`web`), **Database**
(`database`), **Network / hardware** (`network`), **TLS & configuration** (`tls_config`) and **Other** (`other`). A
label such as `"Windows OS"` is refused. Since 1.1.24 `application` is your own code and the libraries it uses, and
`software` is installed programs (browsers, Java, Office, Adobe …), which were `application` before: a filter that
should keep both reads `{"category": "application,software"}`
([Categories](../findings/01-introduction.md#categories)).

### SLA

| Key | Label on screen | Values | Example |
|---|---|---|---|
| `outside_of_sla` | **Outside of SLA** | `true`: open and the SLA date is past, or fixed after the SLA date. Risk-accepted, false positive, out-of-scope, duplicate and inactive findings never count, nor findings fixed in time. `false`: all others. | `{"is_open": "true", "outside_of_sla": "true"}` |
| `sla_days_left_max` | **SLA days remaining ≤** | Days. SLA date at most N days from today; **overdue findings included** | `{"sla_days_left_max": "7"}` |
| `sla_days_left_min` | *(no chip)* | Days. SLA date at least N days from today (`0`: not overdue) | `{"sla_days_left_min": "0"}` |
| `has_sla` | **Has an SLA date** | `true` / `false` | `{"has_sla": "false"}` |
| `fixed_within_sla` | **Fixed within SLA** | `true`: fixed on or before the SLA date; `false`: fixed after it. Only fixed findings with an SLA date match: open, false positive and out-of-scope findings match neither. | `{"fixed_within_sla": "true"}` |
| `sla_due_after` | **SLA date on or after** | `YYYY-MM-DD` | `{"sla_due_after": "2026-12-01"}` |
| `sla_due_before` | **SLA date on or before** | `YYYY-MM-DD` | `{"sla_due_before": "2026-12-31"}` |
| `sla_due_past_days` | *(no chip)* | Days. SLA date on or after today minus N days (future dates included) | `{"sla_due_past_days": "7"}` |

### Dates

"Discovered" is the finding's date (from the scan); "Created" is when Yaqiz stored it; "Status changed" is the last
status change.

| Key | Label on screen | Values | Example |
|---|---|---|---|
| `date_past_days` | **Discovered in last N days** | Days | `{"date_past_days": "30"}` |
| `created_past_days` | **Created in last N days** | Days | `{"created_past_days": "7"}` |
| `fixed_past_days` | **Fixed in last N days** | Days | `{"fixed_past_days": "30"}` |
| `last_status_update_past_days` | **Status changed in last N days** | Days | `{"last_status_update_past_days": "7"}` |
| `date_after` | **Discovered after** | `YYYY-MM-DD`, the day included | `{"date_after": "2026-11-01"}` |
| `date_before` | **Discovered before** | `YYYY-MM-DD`, the day included | `{"date_before": "2026-11-30"}` |
| `created_after` | **Created on or after** | `YYYY-MM-DD` | `{"created_after": "2026-11-01"}` |
| `created_before` | **Created on or before** | `YYYY-MM-DD` | `{"created_before": "2026-11-30"}` |
| `fixed_after` | **Fixed on or after** | `YYYY-MM-DD` | `{"fixed_after": "2026-11-01"}` |
| `fixed_before` | **Fixed on or before** | `YYYY-MM-DD` | `{"fixed_before": "2026-11-30"}` |
| `last_status_update_after` | *(no chip)* | `YYYY-MM-DD` | `{"last_status_update_after": "2026-11-01"}` |
| `last_status_update_before` | *(no chip)* | `YYYY-MM-DD` | `{"last_status_update_before": "2026-11-30"}` |
| `age_gte` | **Age at least (days)** | Age in days, at least N, as the aging methodology counts it (by default from the discovery date to today, or to the closing date of a closed finding) | `{"age_gte": "91"}` |
| `age_lte` | **Age at most (days)** | Age in days, at most N, the same way | `{"age_gte": "31", "age_lte": "60"}` |
| `aged` | **Aged (past the aging threshold)** *(new in 1.1.14)* | `true`: open findings (and risk-accepted ones when the methodology includes them) older than the **Aged after** days of their severity (by default Critical 30, High 60, Medium 90, Low 180, Info never). `false`: every other finding | `{"aged": "true", "severity": "Critical"}` |

### Details

| Key | Label on screen | Values | Example |
|---|---|---|---|
| `title` | **Title contains** | Text, any case | `{"title": "injection"}` |
| `title_exact` | *(no chip)* | The whole title, same case | `{"title_exact": "SQL Injection"}` |
| `description` | *(no chip)* | Text the description contains | `{"description": "end of support"}` |
| `vulnerability_id` | **Vulnerability ID** | Part of an id; a list keeps any | `{"vulnerability_id": "CVE-2021-4422"}` |
| `vulnerability_id_exact` | **Vulnerability ID (exact)** | Whole ids, any case; a list keeps any | `{"vulnerability_id_exact": "CVE-2021-44228,CVE-2022-22965"}` |
| `cwe` | **CWE** | Numbers; `CWE-89` also works; a list keeps any | `{"cwe": "89,79"}` |
| `component_name` | **Library** | Part of the library name | `{"component_name": "log4j"}` |
| `component_name_exact` | **Library (exact)** | The whole name, same case | `{"component_name_exact": "log4j-core"}` |
| `component_version` | **Library version contains** | Part of the version | `{"component_version": "2.14"}` |
| `component_version_exact` | **Library version (exact)** | The whole version | `{"component_version_exact": "2.14.1"}` |
| `has_component` | **Has a library** | `true` / `false` | `{"has_component": "true"}` |
| `has_component_version` | **Has a library version** | `true` / `false` | `{"has_component_version": "false"}` |
| `file_path` | **File path contains** | Text | `{"file_path": "pom.xml"}` |
| `location_value` | **Location contains** | Part of a location (host, URL, file, IP) | `{"location_value": "198.51.100"}` |
| `scanner_finding_id` | *(no chip)* | Part of the tool's finding ID | `{"scanner_finding_id": "a1b2"}` |
| `scanner_rule_id` | *(no chip)* | Part of the tool's vulnerability id | `{"scanner_rule_id": "SNYK-"}` |
| `tags` | **Tags (any)** | Tag names on the **finding**, exact; a list keeps any | `{"tags": "pci,pentest"}` |
| `any_tags` | **Tags on finding or asset** | Tag names on the finding **or its asset**; a list keeps any | `{"any_tags": "payments"}` |
| `not_tags` | **Without tags** | Leaves out findings with any of these tags | `{"not_tags": "accepted-noise"}` |
| `tag_contains` | *(no chip)* | One text that is part of a finding tag | `{"tag_contains": "pci"}` |
| `q` (or `search`) | **Keyword search** box | Text found in the title, library, file path, vulnerability ids or the tool's id; a number also finds that finding id | `{"q": "log4j"}` |

### Source

| Key | Label on screen | Values | Example |
|---|---|---|---|
| `scanner` | **Scanner (of the scan)** | Scanner names (exact) or scanner ids; a list keeps any. *(1.1.29)* A scanner's earlier name (`Trivy Scan`) also works | `{"scanner": "Trivy"}` |
| `found_by` | **Found by scanner (any)** | Scanner names or ids: any scanner that reported the finding | `{"found_by": "Gitleaks"}` |
| `scanner_category` | **Scanner category** | `SAST`, `DAST`, `SCA`, `Container`, `Infrastructure`, `Secrets`, `Cloud`, `IaC`, `Mobile`, `API`, `Pentest`, `Other`, in any case; another value is refused | `{"scanner_category": "SAST,DAST"}` |
| `asset_name` | **Asset name contains** | Text | `{"asset_name": "pay"}` |
| `organization_name` | **Organization contains** | Text | `{"organization_name": "retail"}` |
| `service` | **Service** | Part of the service name | `{"service": "https"}` |
| `application_security` *(new in 1.1.23)* | **Application security (applications and app-sec scanners)** | `true`: findings on assets of type `application`, or found by a scanner of the category SAST, SCA, DAST, API, Secrets, IaC, Container or Mobile. `false`: all others | `{"is_open": "true", "application_security": "true"}` |
| `upload_format` | *(no chip)* | The scan type stored on the scan, exact: since 1.1.29 the scanner name; an earlier name also works | `{"upload_format": "Trivy"}` |
| `assessment_status` | *(no chip)* | The status of the finding's assessment: `planned` (**Planned**), `in_progress` (**In progress**), `on_hold` (**On hold**), `done` (**Done**), `cancelled` (**Cancelled**); also the merged statuses `Scheduled` (as `planned`), `Blocked` and `Waiting for Resource` (as `on_hold`). *(2.0.0)* The 1.x values `Not Started`, `In Progress`, `On Hold` and `Completed` are refused; `/api/v2/` still takes them | `{"assessment_status": "in_progress"}` |

### Exploitability

| Key | Label on screen | Values | Example |
|---|---|---|---|
| `epss_score_gte` | **EPSS score ≥ (0-1)** | 0 to 1 (0.2 = 20%) | `{"epss_score_gte": "0.2"}` |
| `epss_score_lte`, `epss_score_lt` | *(no chip)* | 0 to 1: at most, below | `{"epss_score_lt": "0.01"}` |
| `epss_percentile_gte` | **EPSS percentile ≥ (0-1)** | 0 to 1 | `{"epss_percentile_gte": "0.9"}` |
| `epss_percentile_lte`, `epss_percentile_lt` | *(no chip)* | 0 to 1 | `{"epss_percentile_lt": "0.5"}` |
| `known_exploited` | **Known exploited (KEV)** | `true` / `false` | `{"known_exploited": "true"}` |
| `highly_exploitable` | **Highly exploitable (EPSS ≥ 20% or KEV)** | `true` / `false` | `{"highly_exploitable": "true"}` |
| `ransomware_used` | **Used in ransomware** | `true` / `false` | `{"ransomware_used": "true"}` |
| `priority_gte` | **Priority ≥** | A number, 0 or more (priorities have no upper limit) | `{"priority_gte": "400"}` |
| `priority_lt` | **Priority <** | A number | `{"priority_lt": "100"}` |
| `priority_lte` | *(no chip)* | A number | `{"priority_lte": "100"}` |
| `risk_score_gte`, `risk_score_lte`, `risk_score_lt` | *(no chip)* | 0 to 100 | `{"risk_score_gte": "70"}` |
| `cvssv3_score_gte`, `cvssv3_score_lte`, `cvssv3_score_lt` | *(no chip)* | 0 to 10 | `{"cvssv3_score_gte": "9"}` |
| `reachability` | **Reachability** | `reachable_runtime`, `reachable_static`, `potentially_reachable`, `unreachable`, `unknown` | `{"reachability": "reachable_runtime,reachable_static"}` |
| `fix_available` | **Fix available** | `true` / `false` | `{"fix_available": "true"}` |

A value outside the scale (`"epss_score_gte": "20"`) is refused with "Must be at most 1."

*(2.2.0)* **Where the reachability comes from.** The upload that creates a finding fills it in: from the scanner's
report (Snyk, Semgrep, govulncheck and Black Duck say it), else from a tag of the finding
(`reachability:reachable_static`, `reachable`, `unreachable` …), else `potentially_reachable` when the asset is
**Internet accessible**, else `unknown`. Before 2.2.0 an upload left it `unknown`, and the upgrade does not change the
findings you already have: they stay `unknown` until somebody sets it (**Edit › Reachability** on the finding).

### Asset context

| Key | Label on screen | Values | Example |
|---|---|---|---|
| `internet_accessible` | **Asset internet accessible** | `true` / `false` | `{"internet_accessible": "true"}` |
| `business_criticality` | **Asset criticality** | `very high`, `high`, `medium`, `low`, `very low`, `none`; *(1.1.29)* also the labels **Mission critical**, **High**, **Moderate**, **Low**, **Minimal** and **No business impact** | `{"business_criticality": "very high,high"}` |
| `asset_tags` | *(no chip)* | Tag names on the asset only, exact | `{"asset_tags": "customer"}` |
| `asset_type` *(new in 1.1.15)* | **Asset type (endpoint, server …)** | The type of the finding's asset: `server`, `endpoint`, `application`, `network_device`, `cloud_resource`, `container`, `repository`, or a custom type; any case; a list keeps any. Words are read as they are stored: `workstation`, `laptop` or `pc` find the endpoints, `host` or `vm` the servers | `{"asset_type": "endpoint"}` |
| `include_child_assets` | *(no chip)* | `true`: with `asset`, also the child assets | `{"asset": "6", "include_child_assets": "true"}` |
| `asset_os_family` *(new in 1.1.23)* | **Asset operating system (Windows, Unix/Linux …)** | The operating system family of the finding's asset: `windows`, `unix` (Unix/Linux), `other`, `unknown` ([families](#41-asset-keys)); a list keeps any | `{"asset_type": "server", "asset_os_family": "windows"}` |
| `asset_category` *(new in 1.1.28)* | **Asset category (Windows OS, Database …)** | The category of the finding's asset, in the category keys of findings (`windows_os`, `unix_os`, `application`, `software`, `web`, `database`, `network`, `tls_config`, `other`); a list keeps any. A finding keeps its own `category` | `{"is_open": "true", "asset_category": "database"}` |

### People

| Key | Label on screen | Values | Example |
|---|---|---|---|
| `assignee` | **Assignee (id or 'me')** | User ids, `me`, `none` (unassigned); a list keeps any | `{"assignee": "me,none"}` |
| `reviewer` | **Reviewer (id or 'me')** | User ids or `me` | `{"reviewer": "me"}` |
| `has_tickets` | **Has ticket** | `true` / `false`: linked to an issue-tracker ticket | `{"has_tickets": "true"}` |
| `has_notes` | *(no chip)* | `true` / `false` | `{"has_notes": "false"}` |
| `reporter` | *(no chip)* | User ids of the person (or API account) that created the finding | `{"reporter": "5"}` |
| `owner_source` *(new in 1.1.24)* | **Owner set** | `routing` (**Routed by category**), `manual` (**Set by hand**), `none` (**Not set**, called **No owner** before 1.1.28: no owner team and no assignee); a list keeps any | `{"is_open": "true", "owner_source": "none"}` |
| `has_owner` *(new in 1.1.28)* | **Has an owner** | `true`: an owner team or an assignee; `false`: neither (**No owner**) | `{"is_open": "true", "has_owner": "false"}` |
| `owner_without_access` *(new in 1.1.28)* | **Owner cannot see it** | `true`: the owner team or the assignee can no longer see the finding; `false`: every other finding | `{"is_open": "true", "owner_without_access": "true"}` |
| `asset_business_owner` *(new in 1.1.28)* | **Asset business owner (id or 'me')** | User ids or `me`: the business owner of the finding's asset (it owns none of its findings) | `{"is_open": "true", "asset_business_owner": "me"}` |

#### Owner set *(new in 1.1.24)*

`owner_source` says how a finding got its owner team or assignee. `routing`: Yaqiz routed it by its category
(**Settings › Risk & matching › Vulnerability routing**). `manual`: a person set it on the finding page or with bulk
**Assign…**, or a playbook set it with **Assign** or **Set Owner Team**; routing never changes these. `none`: the
finding has no owner team and no assignee. The upgrade to 1.1.24 marks the findings that already had an owner as
`manual`. The examples under **Filters (JSON)** offer "Routed by category", "Owner set by hand" and *(changed in
1.1.28)* "No owner — Critical and High", which uses `has_owner`.
A widget or a report block given `routing` as a key says "Unknown filter: routing. Did you mean owner_source?"
([Vulnerability routing](../administration/10-vulnerability-routing.md#how-a-vulnerability-got-its-owner)).

### Context

| Key | Label on screen | Values | Example |
|---|---|---|---|
| `organization` | **Organization ID** | Organization ids | `{"organization": "1,2"}` |
| `prod_type` | *(no chip)* | *(2.0.0)* Not accepted: "Not a v3 field: use organization." Only `/api/v2/` takes it, as the older name of `organization` | — |
| `asset` | **Asset ID** | Asset ids | `{"asset": "6"}` |
| `product` | *(no chip)* | *(2.0.0)* Not accepted: "Not a v3 field: use asset." Only `/api/v2/` takes it, as the older name of `asset` | — |
| `assessment` | **Assessment ID** | Assessment ids | `{"assessment": "6"}` |
| `scan` | **Scan ID** | Scan ids | `{"scan": "40"}` |
| `location` | **Location ID** | Location ids | `{"location": "351"}` |
| `location_status` | **Status at the location** | `active` (**Open**), `fixed` (**Fixed**; `mitigated` on `/api/v2/`), `false_positive`, `risk_accepted`, `out_of_scope`. With `location`: at that location only. | `{"location": "351", "location_status": "active"}` |
| `environment` | **Environment ID** | Environment ids (of the scan) | `{"environment": "8"}` |
| `bundle` | **Bundle ID** | Bundle ids | `{"bundle": "4"}` |
| `owner_group` | **Owner team ID** | Group ids: the finding's **Owner team** | `{"owner_group": "1"}` |
| `owned_by` | **Owned by user ID (or me, or none)** | User ids or `me`; *(new in 1.1.28)* `none`: no person owns it (see below) | `{"owned_by": "me"}` |
| `owned_by_group` | **Owned by group ID (or none)** | Group ids; *(new in 1.1.28)* `none`: no group owns it (see below) | `{"owned_by_group": "2"}` |
| `scan_upload` | **Upload ID** | Upload ids: one scan upload | `{"scan_upload": "229"}` |
| `upload_action` | **Upload action** | `created`, `closed`, `reactivated` (reopened), `untouched`. With `scan_upload`: what that upload did. Each finding is listed once. | `{"scan_upload": "229", "upload_action": "created"}` |
| `duplicate_of` | *(no chip)* | The id of the original finding: lists its duplicates | `{"duplicate_of": "14"}` |
| `id` | *(no chip)* | Finding ids | `{"id": "13,14,57"}` |

### Order and paging (Findings page and API)

| Key | Values |
|---|---|
| `o` (or `ordering`) | `priority`, `severity`, `date`, `created`, `fixed_at`, `title`, `risk_score`, `epss_score`, `cvssv3_score`, `sla_due_date`, `asset_name`, `component_name`, `category`, `age` *(new in 1.1.14: by the aging methodology)*, `id`, each with `-` in front for descending; several separated by commas. An unknown sort name is skipped (the key `o` itself is always accepted). The lists sort by `-priority` (highest first) by default. |
| `o=worklist` *(new in 2.1.0, changed in 2.2.2)* | The order of **Findings › Fix first**: open findings by risk level (Urgent, Needs action, Medium, Low, then those without a score), within a level the earliest SLA date first and findings without one last, then the highest risk score, priority, severity and the newest. Findings that are not open come last. Up to 2.2.1 the SLA date came before the risk; for the date alone use `o=sla_due_date`. It is the whole order: other names in `o` have no effect next to it. `-worklist` reverses it. For findings lists only, for example `/findings?is_open=true&o=worklist`. |
| `limit`, `offset` | Rows per page (25 by default, at most 1,000) and the first row. |

These keys do not filter: widgets, report blocks and bulk changes accept them and do not use them. Report tables always
sort by priority, highest first. The other parameters a list accepts are in
[When a key or a value is wrong](#when-a-key-or-a-value-is-wrong).

### Subtle differences

**Open, active and closed.** `"is_open": "true"` (**Open (actionable)**, the **Open** list) is the same as
`"status_any": "Open"`: active and not fixed, false positive, out of scope, risk accepted or a duplicate.
`"active": "true"` (**Not closed**) reads the active flag only; it usually gives the same count. `"is_open": "false"` is
the same as `{"status_none": "Open"}`: everything that is not open, risk-accepted findings and duplicates included (483
in the sample data). For closed findings only use `{"status_any": "Closed"}` (fixed, false positive or out of scope:
466) or `{"is_fixed": "true"}`.

**Scanner of the scan, found by and scan type.** `scanner` (**Scanner (of the scan)**) looks at the scanner of the scan
the finding was uploaded with, as Statistics, dashboards and Home count by scanner. `found_by` (**Found by scanner
(any)**) also keeps findings that another scanner reported later and that Yaqiz matched to the existing finding. In the
sample data, `{"is_open": "true", "scanner": "Gitleaks"}` gives 13 findings and `{"is_open": "true", "found_by":
"Gitleaks"}` gives 14. `scanner_category` is the category of the scan's scanner (**Infrastructure**, **SAST**, …), as on
**Settings › Lists & fields › Scanners**, in any case: `"infrastructure"` works.

**Four kinds of tags.** `tags` (**Tags (any)**) reads the finding's own tags; `asset_tags` the asset's tags only;
`any_tags` (**Tags on finding or asset**) either of them, as the **Tags** filter of Statistics. `not_tags` leaves out
findings carrying a tag, `tag_contains` matches part of a tag name (`pci` also finds `pci-scope`).

**Assignee, owner team and ownership.** `assignee` is the one person a finding is assigned to. `owner_group` (**Owner
team ID**) is the group set as the finding's **Owner team**. `owned_by` and `owned_by_group` are wider, as the **Owner**
and **Group** filters of Statistics. *(Changed in 1.1.28)* Only the owner team and the assignee own a finding: a person
owns the findings assigned to them, and those whose owner team is one of their groups while nobody is assigned. A group
owns the findings whose owner team it is, and those assigned to its members while no team owns them. Being a member of
an asset or its organization owns nothing: before 1.1.28 the members owned the findings without an owner, and before
1.1.24 every finding of their assets. `none` lists what no person (`owned_by=none`) or no group
(`owned_by_group=none`) owns; `has_owner=false` lists the findings with no owner team and no assignee
([Owner and group](../assets/04-owners-and-members.md#owner-and-group-whose-work-is-it)).

**Contains or exact.** `vulnerability_id` matches part of an id: `CVE-2021-4422` also finds `CVE-2021-44228`.
`vulnerability_id_exact` matches whole ids only. Likewise `component_name` (part, any case) and `component_name_exact`
(whole name: `log4j` does not find `log4j-core`).

**SLA.** `sla_days_left_max` includes overdue findings (their remaining days are below zero). For
"due soon but not yet overdue" add `"sla_days_left_min": "0"`. `needs_attention` counts open
findings only; *(2.2.2)* a finding whose attack a control blocks, and whose risk is Medium or Low, does not count.
`outside_of_sla` also keeps findings that were fixed late: add `"is_open": "true"` for the open backlog (101 in the
sample data, against 262 with the findings fixed late).

**Known exploited: yes, no and unknown.** `known_exploited` and `fix_available` have three states. `"false"` keeps the
findings checked and found not exploited (or without a fix); findings that were never checked (for example without a
CVE) match neither `"true"` nor `"false"`.

**Risk with a control.** *(2.2.2)* While a control is in place, `risk`, `risk_score_gte`, `risk_score_lte`,
`priority_gte` and `priority_lte` read the lower values that are left, and so do charts by **Risk**, sums and averages
of the score, and the order of the lists. `{"is_open": "true", "risk": "urgent"}` therefore leaves out a finding that is
Urgent only without its control: `has_control` finds it. There is no key for the effect of a control or for the risk
without it: both are in the answers of the API and in the export, as `control_effect` and `risk_without_control`.

**Category of the vulnerability or of the scanner.** `category` is what the vulnerability is about (Windows OS, Web, …),
both as a filter key and as the chart setting **Group by** **Category**. The category of the scanner (SAST, Container,
…) is the filter key `scanner_category` (chip **Scanner category**) and **Group by** **Scanner category** (**Tool category** before 1.1.30). In 1.1.11 and
earlier, **Group by** `category` grouped by the tool category. See [Group by values](#group-by-values).

**Discovered, created and age.** `date_*` use the discovery date reported by the scan; `created_*` the day Yaqiz stored
the finding. `age_*` and `aged` use the age of the aging methodology (**Settings › Risk & matching › Vulnerability
aging**, *new in 1.1.14*): with the defaults, the days from the discovery date to today, or to the closing date of a
closed finding; with another **Age starts at**, from the first upload, the publication date or the SLA start date.
`age_gte` 91 is "Older than 90 days" on Statistics. In 1.1.13 the age filters counted a closed finding until today, as
an open one; its **Age** column already stopped at the closing date.

**End-of-life software or end-of-life server.** `end_of_life` keeps the findings *about* end-of-life software (the
"Unsupported operating system" finding, a scanner's "Unsupported Version Detection"), on any asset. `asset_end_of_life`
*(new in 1.1.14)* keeps every finding *on* an end-of-life server or on an application whose server is end of life,
whatever it is about: a missing patch on a Windows Server 2012 R2 host counts there, not in `end_of_life`. In the 1.1.14
test installation, `{"is_open": "true", "asset_end_of_life": "true"}` gives 19 findings on three end-of-life servers
and their applications, `{"is_open": "true", "end_of_life": "true"}` gives 4.

---

## 3. Statistics filters and their Findings keys

**Workspace › Statistics** has a filter bar instead of a JSON box. Its parameters are kept in the page address, and each
number on the page opens the Findings page with the matching finding keys:

| Statistics filter | Statistics parameter | Findings key | Values |
|---|---|---|---|
| **Timeframe** | `date_range` (also `timeframe`; or `start_date` and `end_date`) | — (the page adds `date_after`/`date_before` or `fixed_after`/`fixed_before` to its links) | 1 to 730 days; the menu offers 7, 14, 30, 90, 180 and 365 (**Last 12 months**); 90 by default |
| **Organization** | `organization` | `organization` | Organization ids |
| **Asset** | `asset` | `asset` | Asset ids |
| **Owner** | `owned_by` | `owned_by` | User ids or `me` |
| **Group** | `owned_by_group` | `owned_by_group` | Group ids |
| **Category** | `category` | `category` | `windows_os`, `unix_os`, … |
| **EOS / EOL** | `asset_end_of_life` or `end_of_life` | the same | **On end-of-life servers** = `asset_end_of_life=true` *(new in 1.1.14)*; **End-of-life software** = `end_of_life=true`; **Without end-of-life software** = `end_of_life=false` (1.1.13: **Only end of life**, **Without end of life**). A choice sets one key and clears the other |
| **Age**, quick ranges | `age_gte`, `age_lte` | `age_gte`, `age_lte` | The age ranges of the aging methodology: by default **0–30 days** = 0 and 30, **31–60 days** = 31 and 60, …, **Over 365 days** = 366 and nothing; then **Older than 30 days** = 31 and nothing, **Older than 90 days** = 91 and nothing |
| **Age**, days picked on the calendar *(new in 1.1.14; 1.1.13: **Custom dates…**)* | `date_after`, `date_before` | `date_after`, `date_before` | `YYYY-MM-DD`, both days included; one day alone with **Apply** keeps that day. They replace a quick range, and the other way round |
| **Scanner** | `scanner` | `scanner` | Scanner names |
| **Scanner category** | `scanner_category` | `scanner_category` | Scanner categories |
| **Asset type** *(new in 1.1.15)* | `asset_type` | `asset_type` | **All asset types** (no parameter), **Servers** = `server`, **Endpoints** = `endpoint`, **Applications**, **Network devices**, **Cloud resources**, **Containers**, **Repositories**; a custom type in the address is offered too. **Statistics › Endpoints** in the menu opens `/insights/executive?asset_type=endpoint` |
| **Tags** | `tags` | **`any_tags`** (not `tags`) | Tag names, on the finding or its asset |

`date_range` and Statistics' `tags` mean something else, or nothing, on the Findings page: copy `any_tags` there, and
use `date_past_days` (or `date_after` and `date_before`) for a timeframe. **Custom dates…** decides which findings are
counted, by the date they were found; **Timeframe** still sets the period of the charts over time and of what was
closed. Example: `/insights/executive?date_after=2026-07-01&date_before=2026-09-30` counts the findings found in the
third quarter, and its numbers open `/findings?date_after=2026-07-01&date_before=2026-09-30&…`.

*(2.0.0)* **Scanner** and **Scanner category** are `scanner` and `scanner_category` in the address (1.x: `test_type` and
`test_type_category`; an address with those is changed when it opens), and the links to the Findings page use
`fixed_after` and `fixed_before` for what was closed.

*(new in 1.1.15)* **Asset type** scopes everything on the Statistics pages, **Scans run** and **Assets scanned**
included: `/insights/executive?asset_type=endpoint` counts the findings, scans and assets of endpoints only, and every
number opens `/findings?asset_type=endpoint&…`.

---

## 4. Asset, assessment and scan filter keys

Widgets whose **Data model** is **Assets**, **Assessments** or **Scans** (`asset`, `assessment` or `scan` in the API)
take these keys, and so do the **Assets table** block and a report **Chart** of assets (asset keys only), and the lists
**Scope › Assets › All**, **Scope › Endpoints** *(new in 1.1.15)*, **Scope › Assessments** and
**Scope › Scans**. A widget or an **Assets table** refuses a finding key ("Unknown filter:
severity."), and since 1.1.13 the lists and their API do too (400, "Unknown filter. Use the filter keys of assets.").
The rules of [the JSON](#rules-for-the-json) are the same.

### 4.1 Asset keys

| Key | Label on screen | Values | Example |
|---|---|---|---|
| `asset_type` *(new in 1.1.15)* | **Asset type** | `server`, `endpoint`, `application`, `network_device`, `cloud_resource`, `container`, `repository`, or a custom type; any case; a list keeps any. Words are read as they are stored: `workstation` finds the endpoints | `{"asset_type": "endpoint"}` |
| `organization` | **Organization** | Organization ids | `{"organization": "2"}` |
| `has_parent` | **Is a child asset** | `true` / `false` | `{"has_parent": "true"}` |
| `tags` | **Tags (any)** | Asset tag names, exact; a list keeps any | `{"tags": "payments,customer"}` |
| `grade` | **Grade** | `A`, `B`, `C`, `D`, `F` (capitals). An asset that has never been scanned has no grade (**Not graded**, shown as —) and matches none. *(1.1.30)* 1.1.29 called this chip **Health band**, with the bands **Green** to **Red**; the values were the same | `{"grade": "D,F"}` |
| `last_scanned_past_days` | **Scanned in last N days** | Days | `{"last_scanned_past_days": "90"}` |
| `not_scanned_past_days` | **Not scanned in last N days** | Days; never-scanned assets included | `{"not_scanned_past_days": "30"}` |
| `has_open_findings` | **Has open findings** | `true` / `false` (open as `is_open`) | `{"has_open_findings": "true"}` |
| `open_findings_severity` *(new in 1.1.15)* | **Has open findings of severity** | `Critical`, `High`, `Medium`, `Low`, `Info` (any case); a list keeps any: assets with at least one open finding of those severities | `{"open_findings_severity": "Critical,High"}` |
| `business_criticality` | **Business criticality** | `very high`, `high`, `medium`, `low`, `very low`, `none`; *(1.1.29)* also the labels **Mission critical** … **No business impact** | `{"business_criticality": "very high,high"}` |
| `internet_accessible` | **Internet accessible** | `true` / `false` | `{"internet_accessible": "true"}` |
| `external_audience` | **Used by customers** | `true` / `false` | `{"external_audience": "true"}` |
| `missing_priority_data` | **Missing priority data** | `true`: no criticality, user records or revenue. `false`: all three set. | `{"missing_priority_data": "true"}` |
| `name` | *(no chip)* | Part of the asset name | `{"name": "pay"}` |
| `parent` | *(no chip)* | Parent asset ids: lists the children | `{"parent": "6"}` |
| `sla_policy` | *(no chip)* | SLA policy ids (**Settings › Risk & matching › Service level agreements**) | `{"sla_policy": "1"}` |
| `risk_model` | *(no chip)* | Risk model ids | `{"risk_model": "1"}` |
| `q` (or `search`) | **Keyword search** box | Text in the name or description, and *(new in 1.1.15)* the assigned user or serial number | `{"q": "bank"}` |
| `end_of_life` | **End of life (EOS/EOL)** | `true`: the operating system matches an enabled end-of-support entry whose date has passed. `false`: every other asset (still supported, matching no entry, or without an operating system) | `{"end_of_life": "true"}` |
| `operating_system` | **Operating system** | Text the operating system contains, any case | `{"operating_system": "windows server 2012"}` |
| `operating_system_exact` | **Operating system (exactly)** | The whole operating system text, any case | `{"operating_system_exact": "CentOS Linux 7 (Core)"}` |
| `end_of_support_entry` | **End-of-support entry** | Ids of entries of the end-of-support list: the assets matched to them, supported or not; a list keeps any | `{"end_of_support_entry": "4,5"}` |
| `end_of_support_after` | *(no chip)* | `YYYY-MM-DD`: end-of-support date on or after the day | `{"end_of_support_after": "2027-01-01"}` |
| `end_of_support_before` | *(no chip)* | `YYYY-MM-DD`: end-of-support date on or before the day, past dates included | `{"end_of_support_before": "2027-06-30"}` |
| `end_of_support_next_days` | **End of support within N days** | Days, 0 or more: end of support still to come, within N days from today. Assets already end of life are not included | `{"end_of_support_next_days": "180"}` |
| `on_end_of_life_server` | **On an end-of-life server (the server or its applications)** *(new in 1.1.14)* | `true`: end-of-life servers and the assets whose parent is one. `false`: all others | `{"on_end_of_life_server": "true"}` |
| `department` *(new in 1.1.15)* | **Department contains** | Text the department contains, any case | `{"department": "fin"}` |
| `department_exact` *(new in 1.1.15)* | **Department (exactly)** | The whole department, any case (what a chart grouped by department opens) | `{"department_exact": "Finance"}` |
| `assigned_user` *(new in 1.1.15)* | **Assigned user contains (name or e-mail)** | Text the assigned user contains, any case | `{"assigned_user": "alex.morgan"}` |
| `last_seen_past_days` *(new in 1.1.15)* | **Seen in last N days** | Days: last seen within N days | `{"last_seen_past_days": "7"}` |
| `not_seen_past_days` *(new in 1.1.15)* | **Not seen in last N days (or never)** | Days: last seen more than N days ago, or never | `{"not_seen_past_days": "30"}` |
| `not_asset_type` *(new in 1.1.23)* | **Asset type is not** | The types to leave out, as for `asset_type`: keeps every other type, a custom type, and assets with no type | `{"not_asset_type": "server,endpoint,application"}` |
| `never_scanned` *(new in 1.1.23)* | **Never scanned** | `true`: no scan or upload has reached the asset. `false`: scanned at least once | `{"never_scanned": "true"}` |
| `last_scanned_after` *(new in 1.1.23)* | **Last scanned on or after** | `YYYY-MM-DD`: last scanned on that day or later | `{"last_scanned_after": "2026-10-01"}` |
| `last_scanned_before` *(new in 1.1.23)* | **Last scanned on or before** | `YYYY-MM-DD`: last scanned on that day or earlier | `{"last_scanned_before": "2026-10-31"}` |
| `has_server_owner` *(new in 1.1.24)* | **Has a server owner** | `true` / `false`: a team or a person holds the asset's **Server owner** role, its own or, for an application, its server's | `{"asset_type": "server", "has_server_owner": "false"}` |
| `server_owner_group` *(new in 1.1.24)* | **Server owner (team)** | Group ids: the server owner is one of these teams | `{"server_owner_group": "3"}` |
| `server_owner_user` *(new in 1.1.24)* | **Server owner (person)** | User ids or `me`: the server owner is one of these people (not their groups) | `{"server_owner_user": "me"}` |
| `has_application_owner` *(new in 1.1.24)* | **Has an application owner** | `true` / `false`, as `has_server_owner` for the **Application owner** role | `{"asset_type": "application", "has_application_owner": "false"}` |
| `application_owner_group` *(new in 1.1.24)* | **Application owner (team)** | Group ids | `{"application_owner_group": "3"}` |
| `application_owner_user` *(new in 1.1.24)* | **Application owner (person)** | User ids or `me` | `{"application_owner_user": "me"}` |
| `os_family` *(new in 1.1.23)* | **Operating system family** | `windows`, `unix` (**Unix/Linux**), `other`, `unknown`; a list keeps any. Read from the **Operating system** in any letter case: `windows` when it names Windows; `unix` for a Linux distribution (Ubuntu, Debian, Red Hat, CentOS, SUSE …), a Unix (AIX, Solaris, HP-UX), a BSD or macOS; `other` for any other operating system (VMware ESXi, Cisco IOS …); `unknown` when it is empty or says it is not known (`unknown`, `n/a`, `none`, `-`) | `{"asset_type": "server", "os_family": "unix"}` |
| `category` *(new in 1.1.28)* | **Category** | The asset's category, in the category keys of findings (`windows_os`, `unix_os`, `application`, `software`, `web`, `database`, `network`, `tls_config`, `other`); a list keeps any | `{"category": "database"}` |
| `category_manual` *(new in 1.1.28)* | **Category set by hand** | `true`: the category was set by hand; `false`: it is worked out from the asset type and operating system | `{"category_manual": "true"}` |
| `has_database_owner` *(new in 1.1.28)* | **Has a database owner** | `true` / `false`, as `has_server_owner` for the **Database owner** role | `{"category": "database", "has_database_owner": "false"}` |
| `database_owner_group` *(new in 1.1.28)* | **Database owner (team)** | Group ids | `{"database_owner_group": "2"}` |
| `database_owner_user` *(new in 1.1.28)* | **Database owner (person)** | User ids or `me` | `{"database_owner_user": "me"}` |
| `has_business_owner` *(new in 1.1.28)* | **Has a business owner** | `true` / `false`: the asset has a **Business owner** (one person, never taken from its server) | `{"has_business_owner": "false"}` |
| `business_owner` *(new in 1.1.28)* | **Business owner** | User ids or `me` | `{"business_owner": "me"}` |
| `owned_by` *(new in 1.1.28)* | **Owned by person (owner role or open vulnerability)** | User ids, `me` or `none`: the assets on which the person holds an owner role they can serve, or owns an open finding, as a Statistics page scoped by **Owner** counts assets (never the business owner). `none`: the assets of the open findings no person owns | `{"owned_by": "me"}` |
| `owned_by_group` *(new in 1.1.28)* | **Owned by team (owner role or open vulnerability)** | Group ids or `none`: the same for teams | `{"owned_by_group": "2"}` |
| `missing_owner` *(new in 1.1.28)* | **Missing owner** | `server_owner`, `database_owner`, `application_owner`, `business_owner`; a list keeps any: the assets where that owner is expected and nobody who can serve the asset holds it, leaving out an owner set to **Nobody** on purpose (the owner checks of **Data quality**) | `{"missing_owner": "server_owner"}` |
| `owner_set_to_nobody` *(new in 1.1.28)* | **Owner left empty on purpose** | The same owner names: the assets where that owner was set to **Nobody** by hand | `{"owner_set_to_nobody": "business_owner"}` |
| `owner_without_access` *(new in 1.1.28)* | **An owner cannot see it** | `true`: an owner or the business owner cannot see the asset; `false`: all other assets | `{"owner_without_access": "true"}` |
| `missing` *(new in 1.1.28)* | **Missing information** | `asset_type`, `operating_system` (servers and endpoints only), `business_criticality`; a list keeps any: the fact is missing | `{"missing": "operating_system"}` |
| `possible_duplicate` *(new in 1.1.28)* | **Possible duplicate** | `true`: assets that may be the same as another asset you can see, each pair together; `false`: the others | `{"possible_duplicate": "true"}` |
| `created_after` *(new in 1.1.28)* | **Added on or after (date or time)** | A day (`YYYY-MM-DD`) or a date and time (`2026-12-08T02:00:00Z`): assets added then or later | `{"created_after": "2026-12-01"}` |

*(new in 1.1.13)* The seven keys from `end_of_life` to `end_of_support_next_days` come from the asset's **Operating
system** and the end-of-support list (**Settings › Risk & matching › End of support (EOS/EOL)**). They work in the asset
list (**Add filter** › **Operating system**, and the address: `/assets?end_of_life=true`), in widgets whose **Data
model** is `asset`, in the **Asset filters (JSON)** of an **Assets table** block and in a report **Chart** of assets.
They are not finding keys: a finding widget refuses them. On findings, `end_of_life` is the finding's own flag (about
end-of-life software), not the state of its asset; the finding key for the state of its asset is `asset_end_of_life`
*(new in 1.1.14)*, and the asset key `on_end_of_life_server` is its asset equivalent (a runtime filter
`asset_end_of_life` narrows an **Assets table** with it). An asset without an operating system has no end-of-support
date and matches none of the date keys. The id of an entry is in the address of the asset list that the **Assets** count
of the end-of-support list opens (`/assets?end_of_support_entry=4`), or in `GET /api/v3/end-of-support/`.

*(new in 1.1.15)* `asset_type` and the five endpoint keys (`department`, `department_exact`, `assigned_user`,
`last_seen_past_days`, `not_seen_past_days`) and `open_findings_severity` work in the asset list (**Add filter** ›
**Endpoint**, **Ownership** and **Posture**), in **Scope › Endpoints › All**, in widgets whose **Data model** is
`asset`, in an **Assets table** and in a report **Chart** of assets. **Last seen** is set by every scan, upload and
connector that reports the asset; an asset never reported has none, and `not_seen_past_days` keeps it ("or never"),
while `last_seen_past_days` does not. Example: `/assets/endpoints?department_exact=Finance&not_seen_past_days=30`.

*(new in 1.1.24)* The six owner role keys work in the asset list (**Add filter** › **Ownership**), in widgets whose
**Data model** is `asset`, in an **Assets table** and in a report **Chart** of assets. An application without a role of
its own matches with its server's role. There is no key `server_owner`: the asset list refuses it with "Unknown filter.
Use the filter keys of assets.", and a widget says "Unknown filter: server_owner. Did you mean server_owner_group or
server_owner_user or has_server_owner?". The examples under **Filters (JSON)** offer "Servers without a server
owner", "Applications without an application owner" and "Where I am the server owner" ([Server owner and Application
owner](../assets/04-owners-and-members.md#server-owner-and-application-owner-new-in-1124)).

*(new in 1.1.28)* `category`, `category_manual` and the owner keys of the database owner, the business owner and
`owned_by` / `owned_by_group` are in **Add filter** › **Ownership**; `missing_owner`, `owner_set_to_nobody`,
`owner_without_access`, `missing` and `possible_duplicate` in **Add filter** › **Data quality**, and
**Scope › Assets › Data quality** opens the asset list with them ([Data quality
filters](../assets/09-data-quality.md#data-quality-filters)). They work in widgets whose **Data model** is `asset`, in
an **Assets table** and in a report **Chart** of assets too.

The Assets list sorts with `o`: `name`, `created`, `open_findings`, `critical_findings`, `grade_numeric`,
`last_scanned`, `business_criticality`, `operating_system`, `end_of_support_date`, `id`, and *(new in 1.1.15)*
`asset_type`, `assigned_user`, `department`, `device_model`, `last_seen`, *(new in 1.1.28)* `category` (with `-` for
descending). Assets never seen come last in both orders (`o=last_seen` and `o=-last_seen`), as assets without an
end-of-support date do.

### 4.2 Assessment keys

| Key | Label on screen | Values | Example |
|---|---|---|---|
| `status` | **Status** | `planned` (**Planned**), `in_progress` (**In progress**), `on_hold` (**On hold**), `done` (**Done**), `cancelled` (**Cancelled**), and the merged statuses `Scheduled` (as `planned`), `Blocked` and `Waiting for Resource` (as `on_hold`). *(2.0.0)* The 1.x values `Not Started`, `In Progress`, `On Hold` and `Completed` are refused; `/api/v2/` still takes them | `{"status": "in_progress,on_hold"}` |
| `assessment_type` | **Type** | `manual` (**Manual**), `pipeline` (**Pipeline**). *(2.0.0)* The 1.x values `Interactive` and `CI/CD` are refused | `{"assessment_type": "pipeline"}` |
| `active` | **Active** | `true`: not done or cancelled; `false`: done or cancelled | `{"active": "true"}` |
| `overdue` | **Overdue** | `true`: end date in the past and not done or cancelled. `false`: every other assessment. | `{"overdue": "true"}` |
| `organization` | **Organization** | Organization ids | `{"organization": "2"}` |
| `asset` | **Asset** | Asset ids | `{"asset": "6"}` |
| `name` | **Name contains** | Text | `{"name": "release"}` |
| `lead` | **Owner** | User ids (`me` is not accepted) | `{"lead": "3"}` |
| `tags` | **Tags (any)** | Assessment tag names | `{"tags": "q4"}` |
| `created_past_days` | **Created in last N days** | Days | `{"created_past_days": "30"}` |
| `q` (or `search`) | **Keyword search** box (lists only; a widget refuses it) | Text in the name, description or asset name | `{"q": "threat"}` |

### 4.3 Scan keys

| Key | Label on screen | Values | Example |
|---|---|---|---|
| `scanner` | **Scanner** | Scanner names or ids; *(1.1.29)* an earlier name (`Trivy Scan`) also works | `{"scanner": "Trivy"}` |
| `category` | **Scanner category** | Scanner categories: `SAST`, `DAST`, `SCA`, `Container`, `Infrastructure`, `Secrets`, `Cloud`, `IaC`, `Mobile`, `API`, `Pentest`, `Other` (any case) | `{"category": "SAST,DAST"}` |
| `title` | **Title contains** | Text | `{"title": "pipeline"}` |
| `created_past_days` | **Uploaded in last N days** | Days | `{"created_past_days": "30"}` |
| `organization` | **Organization** | Organization ids | `{"organization": "2"}` |
| `asset` | **Asset** | Asset ids | `{"asset": "6"}` |
| `assessment` | **Assessment** | Assessment ids | `{"assessment": "6"}` |
| `tags` | **Tags (any)** | Scan tag names | `{"tags": "nightly"}` |
| `q` (or `search`) | **Keyword search** box (lists only; a widget refuses it) | Text in the title, scan type, assessment or asset name | `{"q": "release"}` |

On scans, `category` is the scanner category; on findings the scanner category key is `scanner_category`. Both are
matched in any case.

### 4.4 Software keys

*(new in 1.1.15)* **Scope › Software › All** and `GET /api/v3/software/` (also `/software/summary/` and
`/software/export/`) take these keys ([Software inventory and CVE matching](../assets/07-software-inventory.md)). They
are not report or playbook keys. *(new in 1.1.23)* They are the keys of the widget **Data model** `software`
([Data models](#data-models)). An unknown key is refused with 400, "Unknown
filter. Use the filter keys of software.", and the rules of [the JSON](#rules-for-the-json) are the same.

| Key | Label on screen | Values | Example |
|---|---|---|---|
| `vendor` | **Vendor** | Text the vendor contains, any case | `vendor=google` |
| `product` | **Product** | Text the product contains, any case | `product=chrome` |
| `version` | **Version** | Text the version contains | `version=120.0` |
| `cpe` | *(no chip)* | Text the CPE name contains | `cpe=cpe:2.3:a:google` |
| `organization` | **Organization** | Organization ids | `organization=4` |
| `asset` | **Installed on asset** | Asset ids: software installed on them (only assets you may view count) | `asset=17` |
| `has_installations` | **Installed on an asset** | `true` / `false`: installed on at least one asset you may view | `has_installations=false` |
| `has_cves` | **Has CVEs** | `true` / `false`: at least one CVE affects the version | `has_cves=true` |
| `known_exploited` | **Known exploited (KEV)** | `true` / `false`: at least one affecting CVE is on the CISA KEV list | `known_exploited=true` |
| `severity` | **Highest severity** | `Critical`, `High`, `Medium`, `Low`, or `none` (**None or not scored**); a list keeps any | `severity=Critical,High` |
| `possibly_affected` | **May be affected (version unknown)** | `true` / `false`: CVEs that may affect it because the version is unknown | `possibly_affected=true` |
| `has_nvd_data` | **Checked against NVD data** | `true`: NVD knows the product. `false`: not checked yet, or no NVD data (the CVEs are unknown, not none) | `has_nvd_data=false` |
| `match_basis` | **Matched by** | `cpe` (**CPE**) or `name` (**Name (to confirm)**) | `match_basis=name` |
| `vendor_exact` *(new in 1.1.23)* | **Vendor (exactly)** | The whole vendor name, in any letter case and spacing (what a dashboard's **Vendor** group opens) | `vendor_exact=microsoft` |
| `product_exact` *(new in 1.1.23)* | **Product (exactly)** | The whole product name, in any letter case and spacing | `product_exact=chrome` |
| `has_version` *(new in 1.1.23)* | **Version known** | `true`: the version has a digit. `false`: empty, or a word such as "latest" | `has_version=false` |
| `source` | **Added by** | `upload` (**Upload**), `manual` (**Hand**) or *(new in 1.1.23)* `connector` (**Connector**: an Endpoint Central sync) | `source=manual` |
| `owner`, `owner_group` | *(no chip)* | User ids, group ids | `owner=2` |
| `id` | *(no chip)* | Software item ids | `id=1,5` |
| `q` (or `search`) | **Search vendor, product, version, CPE** box | Text in the vendor, product, version, CPE name or notes | `q=openssl` |

The list sorts with `ordering` (or `o`), one value: `-severity` (default: highest severity, then highest CVSS),
`severity`, `-highest_cvss`, `highest_cvss`, `-cve_count`, `cve_count`, `-kev_count`, `kev_count`, `vendor`, `product`,
`version`, `checked_at`, `created`, `id` (each also with `-`). Any other value is refused with "Unknown value …. Use one
of: …". Paging is `limit` and `offset`, as for the other lists.

The CVE lists have keys of their own:

| List | Keys |
|---|---|
| **Scope › Software › Vulnerabilities**, `GET /api/v3/software/cves/` | `status` (`affected` or `possible`, **May be affected (version unknown)**), `known_exploited`, `severity` (the CVE's severity: `Critical` … `Low`, `none` for not scored), `organization`, `asset`, `software` (software item ids), `q` (CVE id, description, vendor or product). Sorted with `ordering`: `-cvss_score` (default), `cvss_score`, `-published`, `published`, `cve_id`, `-cve_id`, `-known_exploited`, `-items`, `-assets` |
| A software item's CVEs, `GET /api/v3/software/{id}/vulnerabilities/` | `status`, `known_exploited`, `severity`, `q` |
| **Scope › Software › Uploads**, `GET /api/v3/software/uploads/` | `status` (`draft`, `applied`, `discarded`), `source` (`file` or `undo`) |

Example, the software with known exploited CVEs installed on a laptop:
`/software?known_exploited=true&asset=17`, or with the API
`GET /api/v3/software/?known_exploited=true&asset=17`.

---

## 5. Dashboard widgets

**Workspace › Dashboards** › **Customize** › **Add widget** (or a widget's menu › **Configure**) opens the widget
editor. A dashboard holds at most 100 widgets. Widgets cache their data for a minute: click **Refresh** (on the widget's
menu or the page) after a change.

### Widget types and their settings

| **Widget type** | Settings shown | Data it shows |
|---|---|---|
| **Count tile** | **Data model**, **Unit label**, **Color**, **Count** *(new in 1.1.15; findings only)*, **Filters (JSON, same keys as the list pages)** | One number; click it to open the list with the same filters |
| **Pie**, **Donut**, **Bar**, **Horizontal bar**, **Stacked bar**, **Line**, **Area**, **Radar** | **Data model**, **Group by**, **Split series by**, **Time bucket (for date groupings)**, **Limit**, **Count** *(new in 1.1.15; findings only)*, **Filters (JSON, …)** | One value per group (and per series); click an element of a finding chart to open its findings, or of an asset chart to open its assets (1.1.13) |
| **Table** *(new in 1.1.20)* | **Data model**, **Rows** (a **Group by** value), **Columns** (a **Split series by** value, or **— (one count column)**), **Time bucket** (date rows only), **Limit**, **Count** (findings only), **Filters (JSON, …)** | A table of counts with a **Total** column and an **All findings** row; click a cell or a row total to open its findings. Type `pivot` in the API |
| **Top records** | **Data model** (**Assets**, **Findings**, **Assessments** or *(new in 1.1.23)* **Software**), **Rank by**, **Order** (**Highest first**, **Lowest first**), **Limit**, **Color**, **Large numbers** *(new in 1.1.13)*, **Filters (JSON, …)** | A ranked table: **Limit** rows, 1 to 100 (10 by default) |
| **Text** | **Text** | Your text; no filters |

### Data models

| **Data model** | What is counted | Filter keys |
|---|---|---|
| **Findings** (`finding`) | Findings | [Finding keys](#2-finding-filter-keys) |
| **Assets** (`asset`) | Assets | [Asset keys](#41-asset-keys) |
| **Assessments** (`assessment`) | Assessments | [Assessment keys](#42-assessment-keys) |
| **Scans** (`scan`) | Scans | [Scan keys](#43-scan-keys) |
| **Software** (`software`) *(new in 1.1.23)* | Software items, their installations (**Count** **Installations**) or the CVEs that affect them (**Count** **Distinct CVEs**) | [Software keys](#44-software-keys) |

The editor shows the labels; the API uses the names in brackets (before 1.1.29 the editor showed the API names).
*(2.0.0)* `/api/v3/` names the models `assessment` and `scan`; a widget saved before keeps working, and `/api/v2/` still
uses `engagement` and `test`. Through the API, a widget query can also use `risk_acceptance` (risk acceptances, grouped
by `workflow_state`, `asset` or `created`; it takes no filters, and refuses any key), and through `/api/v2/` `product`
(the same as `asset`).

### Group by values

The editor lists the groups of the chosen **Data model** by their labels (**Category**, **Scanner category**, **Exploit
maturity**, …); the API takes the keys below. Pick **Group by** again after changing the **Data model**: otherwise the
widget shows "group_by: Cannot group asset by 'severity'. Use one of: …".

| Data model | **Group by** | Groups | A click opens |
|---|---|---|---|
| finding | `severity` | Critical to Info, in that order | `severity=…` |
| finding | `risk` | Urgent, Needs action, Medium, Low, Unscored, in that order | `risk=…` |
| finding | `status` | The one status a finding shows: Duplicate, False positive, Out of scope, Risk accepted, Fixed, In review, Open or Inactive (first that applies; before 1.1.29: False Positive, Out Of Scope, Risk Accepted, Mitigated, Under Review and Active) | The matching yes/no keys |
| finding | `scanner` (**Scanner**) | The scanner of the scan | `scanner=…` |
| finding | `category` (**Category**) | The vulnerability category: Windows OS, Unix / Linux OS, Application, Software *(new in 1.1.24)*, Web, Database, Network / hardware, TLS & configuration, Other | `category=…` |
| finding | `scanner_category` (**Scanner category**) | The category of the scan's scanner (SAST, Container, …) | `scanner_category=…` |
| finding | `asset` | Asset name | `asset=<id>` |
| finding | `organization` | Organization name | `organization=<id>` |
| finding | `assessment` (**Assessment**) | Assessment name (assessments with the same name share a bar; with **Split series by** too since 1.1.20) | `assessment=<ids>` |
| finding | `cwe` | CWE-… | `cwe=…` |
| finding | `component` (**Library**) | Library name ("None" for findings without one) | `component_name_exact=…` |
| finding | `assignee` | User name ("None" for unassigned) | `assignee=<id>` or `assignee=none` |
| finding | `reachability` | Reachability value | `reachability=…` |
| finding | `known_exploited` | Known exploited, Not in KEV, None (never checked) | `known_exploited=true` or `false` |
| finding | `environment` | Environment of the scan | `environment=<id>` |
| finding | `tags` | Finding tag (a finding with two tags counts in both) | `tags=…` |
| finding | `business_criticality` | The asset's criticality, by its label (**Mission critical** …) | `business_criticality=…` |
| finding | `date`, `created`, `fixed_at` (**Fixed on**) | Discovery date, creation time, the time it was fixed; use a **Time bucket** | `date_after`/`date_before` (or `created_…`, `fixed_…`) of the bucket |
| finding | `exploit_maturity` | Exploit maturity | — |
| finding | `age_bucket` (**Age range**) *(new in 1.1.14)* | The age ranges of the aging methodology, in range order (by default 0-30 days to Over 365 days); "Starts in the future" for findings whose age would start after today | `age_gte` and `age_lte` of the range, within the widget's own age filters |
| finding | `asset_type` (**Asset type**) *(new in 1.1.15)* | The type of the finding's asset: Server, Endpoint, Application …, a custom type as it is stored | `asset_type=…` |
| finding | `title` (**Title**) *(new in 1.1.15)* | The finding title, exactly | `title_exact=…` |
| finding | `vulnerability_id` (**Vulnerability ID (CVE)**) *(new in 1.1.15)* | Each CVE or other id of the findings (a finding with two ids counts in both); "None" for findings without one | `vulnerability_id_exact=…`; "None" has no link |
| finding | `owner_group` (**Owner group**) *(new in 1.1.20)* | Each group that owns the findings, as the **Group** filter of Statistics decides: *(changed in 1.1.28)* its **Owner team** findings, and those assigned to its members while no team owns them. A finding owned by two groups counts in both; "No group" for findings nobody owns, last | `owned_by_group=<id>`; *(changed in 1.1.28)* "No group" links with `owned_by_group=none`; no row links when the widget's filters already have `owned_by_group` |
| finding | `owner` (**Owner**) *(new in 1.1.20)* | Each person who owns the findings, as the **Owner** filter decides: *(changed in 1.1.28)* assigned to them, or owned by one of their groups while nobody is assigned; "No person" (called "No owner" before 1.1.28) last | `owned_by=<id>`; *(changed in 1.1.28)* "No person" links with `owned_by=none`; no row links when the widget's filters already have `owned_by` |
| finding | `asset_os_family` (**Operating system family**) *(new in 1.1.23)* | The operating system family of the finding's asset: Windows, Unix/Linux, Other, Unknown, in that order | `asset_os_family=…` |
| finding | `asset_category` (**Asset category**) *(new in 1.1.28)* | The category of the finding's asset: Windows OS, Application, Database … | `asset_category=…` |
| finding | `owner_source` (**Owner set**) *(new in 1.1.28)* | Routed by category, Set by hand, Not set; the **Group by** only, never the split | `owner_source=…` (`none` for Not set) |
| asset | `organization`, `business_criticality`, `grade` (**Grade**: A to F; assets without a grade: "Not graded") | As named | The asset list: `/assets?organization=<ids>`, `business_criticality=…`, `grade=…` (since 1.1.13) |
| asset | `asset_type` (**Asset type**) | Server, Endpoint, Application …, a custom type as it is stored | `/assets?asset_type=…` *(new in 1.1.15)* |
| asset | `department` (**Department**) *(new in 1.1.15)* | The department of each asset, exactly; "None" for assets without one | `/assets?department_exact=…`; "None" has no link |
| asset | `platform` (**Runs on**), `lifecycle` (**Stage**), `origin` (**Built by**), `created` | As named | — |
| asset | `operating_system` (**Operating system**) *(new in 1.1.13)* | The exact operating system text of each asset, so every spelling is its own group; "None" for assets without one | `/assets?operating_system_exact=…`; "None" has no link |
| asset | `end_of_support_entry` (**Operating system version**) *(new in 1.1.13)* | The matched entry of the end-of-support list, such as "Windows Server 2012 R2", so all spellings of one version make one group; "None" for assets that match no entry or have no operating system | `/assets?end_of_support_entry=<id>`; "None" has no link |
| asset | `end_of_life` (**End of life**) *(new in 1.1.13)* | End of life, Not end of life | `/assets?end_of_life=true` or `false` |
| asset | `os_family` (**Operating system family**) *(new in 1.1.23)* | Windows, Unix/Linux, Other, Unknown, in that order | `/assets?os_family=…` |
| asset | `category` (**Category**) *(new in 1.1.28)* | The asset's category: Windows OS, Application, Database … | `/assets?category=…` |
| asset | `server_owner`, `database_owner`, `application_owner`, `business_owner` (**Server owner** …, **Business owner**) *(new in 1.1.28)* | Each team ("*name* (team)") or person that holds the role (an application without its own holder counts under its server's) or is the business owner; "No server owner set" … last. The **Group by** only, never the split | `/assets?server_owner_group=<id>` (or `…_user=<id>`, `business_owner=<id>`); the last row `has_server_owner=false` … |
| assessment | `status` (by its label: **Planned** …), `assessment_type` (**Assessment type**: **Manual**, **Pipeline**), `asset`, `organization`, `created`, `target_start` (**Starts**) | As named | — |
| scan | `scanner`, `category` (**Scanner category**), `asset`, `environment`, `created` | As named | — |

"None" collects the findings (or assets) without a value. Groups are sorted by value, largest first, except severity,
risk, age range and operating system family (fixed order) and date groups (oldest first). A click on an asset chart
keeps the widget's filters, for example `/assets?end_of_life=true&organization=2`; it opens a link only without **Split
series by**.

*(new in 1.1.20)* `owner_group` and `owner` are the **Group by** only, never the **Split series by** ("series_by: Owner
can only be the Group by field, not the split."), and they count findings or distinct assets: a sum or average by
owner is refused with "A chart by owner counts findings or distinct assets." Because a finding can count under several
owners, the groups can add up to more than the findings; the answer says `"overlap": true`.

### Split series by, Time bucket and Limit

* **Split series by** splits each group by a second field: any **Group by** value of the same model except the dates,
  `owner_group`, `owner` and *(1.1.28)* `owner_source` and the owners of assets. Example: **Group by**
  `organization`, **Split series by** `severity`. Use a **Stacked bar** or a **Table** *(new in 1.1.20)* to show it.
* **Time bucket (for date groupings)**: **Default (day)**, `day`, `week` (weeks start on Monday) or `month`. It applies
  to `date`, `created`, `fixed_at` and `target_start`, which are always shown in date order, one bar per day by
  default.
* **Limit**: the number of groups shown, 0 to 1,000; empty or 0 shows all. It keeps the largest groups (date groupings:
  the earliest). With a split, it limits the groups (the bars), not the series.

### Rank by (Top records)

| **Data model** | **Rank by** | Value shown |
|---|---|---|
| **Assets** (`asset`) | **Grade score** (`numeric_grade`), **Open findings** (`open_findings`), **Records held** (`user_records`), **Revenue** (`revenue`), **End of support date** (`end_of_support_date`) *(new in 1.1.13)*, **Last seen** (`last_seen`) *(new in 1.1.15)* | The grade score (0 to 100), open findings, user records or revenue; an asset without a grade shows —. `end_of_support_date` shows the date, in red for an end-of-life asset (unless the widget has a **Color**); **Lowest first** puts the longest unsupported first, and assets without a date come last. `last_seen` shows the day the asset was last seen; **Lowest first** puts the endpoints not seen for the longest first, and assets never seen come last |
| **Findings** (`finding`) | **Priority** (`priority`), **Risk score** (`risk_score`), **EPSS score** (`epss_score`), **CVSS v3 score** (`cvssv3_score`) | The finding with its severity and risk |
| **Assessments** (`assessment`) | **open** (`open`) | The number of **open** findings |
| **Software** (`software`) *(new in 1.1.23)* | **CVEs** (`cve_count`), **Known exploited CVEs** (`kev_count`), **Highest CVSS** (`highest_cvss`), **Installations** (`installations`) | The number or score it is ranked by |

**Order** is **Highest first** or **Lowest first**; **Limit** sets the rows, 1 to 100 (10 by default). Records without a
value (a finding without an EPSS or CVSS score, an asset without a grade) come last in both orders. To leave them
out, add `"epss_score_gte": "0"` (or `"cvssv3_score_gte": "0"`). Asset rows also show the organization, the operating
system when known and *(1.1.29)* the grade (A to F, with its score when you point at it; the health score in 1.1.29).

*(new in 1.1.13)* **Color** and **Large numbers** make a ranked table read like the count tiles next to it. **Color**
takes the colors of count tiles: `critical`, `high`, `medium`, `low`, `green`, `red`, `amber` or `blue` (or
**Default**). **Large numbers** (**Show the values as big numbers**) shows the values in large type. Finding rows show
their risk band instead of a number, so the two options matter for asset and assessment rankings. They are display
options: the widget stores them in its `options` (`"color": "red"`, `"large": true`), not in its `query`, and they
change no number.

### Sums and averages

The editor counts. Widgets saved through the API can instead sum, average, or take the largest or smallest value of a
number: for findings `priority`, `risk_score`, `epss_score` or `cvssv3_score`; for assets `grade_numeric` (the grade
score), `user_records` or `revenue`. In the widget's `query`, set `"aggregation"` to `"sum"`, `"avg"`, `"max"` or
`"min"` and `"metric"` to the number, for example `"aggregation": "avg", "metric": "risk_score"`; the chart data comes
from `/api/v3/widget-data/aggregate/`.

*(new in 1.1.15)* **Count** › **Distinct assets** (`"aggregation": "distinct_assets"`, no `metric`) counts each asset
once instead of each finding: a chart grouped by `title` or `vulnerability_id` then shows on how many assets each
vulnerability is, and a **Count tile** counts the assets that have findings matching the filters. It works for the
`finding` data model only; another model is refused with "Counting distinct assets works for findings only." A click
still opens the findings. See [3. API queries](03-api-queries.md). In the sample data, the average risk score of
open findings per organization is Retail 42.21, Payments Platform 36.91, Internal IT 33.39, Data Platform 19.05.

### A widget as stored

The editor stores a widget like this (plus its id and display options); the API answers the same query. Saving a
dashboard with a typo in a filter key is refused with "Widget 'w1': query 'filters': Unknown filter: severty." (see
[When a key or a value is wrong](#when-a-key-or-a-value-is-wrong)). A **Top records** widget with its display options
is in [7.14](#714-end-of-life-servers).

```json
{
  "title": "Open Critical and High by organization",
  "type": "stacked_bar",
  "query": {
    "model": "finding",
    "group_by": "organization",
    "series_by": "severity",
    "filters": {"is_open": "true", "severity": "Critical,High"}
  }
}
```

*(new in 1.1.20)* A **Table** is stored with the type `pivot`; its **Rows** are the `group_by` and its **Columns** the
`series_by`, and `"totals": true` asks for the totals counted on the records (the editor sets it):

```json
{
  "title": "Open findings by owner group",
  "type": "pivot",
  "query": {
    "model": "finding",
    "group_by": "owner_group",
    "series_by": "severity",
    "filters": {"is_open": "true"},
    "totals": true
  }
}
```

---

## 6. Report blocks

**Workspace › Reports › Layouts** › **New layout** (or a layout's **Edit**) › **Add block**. A layout holds at most 100
blocks; they render top to bottom. HTML and *(new in 2.1.0)* PDF show every block; CSV, Excel and JSON contain the
tabular blocks only (**Metrics**, **Findings table**, **Finding details**, **Assets table**).

### Block types

| Block | API type | Settings | Filters |
|---|---|---|---|
| **Cover page** | `cover` | **Title** (empty: the report title), **Subtitle** | — |
| **Heading** | `heading` | **Text** | — |
| **Text** | `text` | **Text (Markdown)**: paragraphs, `#` sub-headings, `-` lists, code fences | — |
| **Metrics** | `metrics` | — | **Filters (JSON)**; open findings only |
| **Findings table** | `findings_table` | **Section header**, **Maximum rows** (1 to 5,000; 500 by default), **Columns** | **Filters (JSON)** |
| **Finding details** | `findings_detail` | **Section header**, **Maximum findings** (1 to 1,000; 100 by default), **Include public notes** | **Filters (JSON)** |
| **Assets table** | `assets_table` | **Section header**, **Columns** *(new in 1.1.13)* | **Asset filters (JSON)** |
| **Chart** | `chart` | **Section header**, **Chart of** (**Findings** or **Assets**, *new in 1.1.13*), **Group findings by** or **Group assets by**, **Time bucket**, **Maximum bars** (1 to 1,000) | **Filters (JSON)**: finding keys, or asset keys for a chart of assets |

New blocks start with useful filters: **Findings table** `{"is_open": "true"}`, **Finding details** `{"is_open": "true",
"severity": "Critical,High"}`, **Chart** `{"is_open": "true"}` grouped by severity. A filter key the block does not know
is flagged in the editor and refused when the layout is saved ("Block 1: Unknown filter: …").

### Metrics

Tiles counting open findings (the block's filters and `"is_open": "true"`, narrowed by the runtime filters):
**Critical**, **High**, **Medium**, **Low**, **Info**, **Past SLA** (open with an SLA date before today) and **Known
exploited**. In CSV, Excel and JSON the block is an "Open findings" table with the count per severity only. The block
has no header setting.

### Chart

A bar chart of findings or, *(new in 1.1.13)* with **Chart of** **Assets**, of assets. **Group findings by** offers:
**Severity**, **Risk**, **Asset**, **Organization**, **Assessment**, **Scanner**, **Category** (the vulnerability
category), **Scanner category**, **CWE**, **Library**, **Assignee**, **Reachability**, **Known exploited (KEV)**,
**Status**, **Date discovered**, **Created**, **Fixed on**, **Environment**, **Tags**, **Business criticality**,
**Exploit maturity**, **Age range** *(new in 1.1.14)*, and *(new in 1.1.15)* **Asset type**, **Title** and
**Vulnerability ID (CVE)**. They group as in [Group by values](#group-by-values). **Time
bucket** (**Default**, **Day**, **Week**, **Month**) appears for the dates; the bars are in date order, one per day by
default. *(Changed in 2.2.0)* With **Day**, **Week** or **Month** the chart is a line over time; every other chart has
bars, in the severity colors when it is grouped by severity. **Maximum bars**: 1 to 1,000, "empty = all groups". A chart
block has no series split.

**Group assets by** offers the asset groupings of [Group by values](#group-by-values): **Organization**, **Business
criticality**, **Grade**, **Operating system version** (`end_of_support_entry`), **Operating system**, **End of
life**, **Asset type**, **Department** *(new in 1.1.15)* and the others of the `asset` model. Its **Filters (JSON)**
take [asset keys](#41-asset-keys) and refuse finding keys; of the runtime filters, only those with an asset equivalent
apply. In the API the block's `query` names the model:

```json
{"type": "chart", "header": "End-of-life servers by operating system version", "query": {"model": "asset", "group_by": "end_of_support_entry", "filters": {"end_of_life": "true"}, "limit": 15}}
```

### Findings table columns

**Columns** shows every column as a chip; selected chips carry their position. With none selected the table uses the
default set; clicking a chip then starts from the default set. **Reset to default** clears the choice. The table is
sorted by priority, highest first.

| Column key (API) | Column label | Shows | Default set |
|---|---|---|---|
| `id` | ID | The finding id | 1st |
| `severity` | Severity | | 2nd |
| `risk` | Risk | Risk band | 3rd |
| `title` | Title | | 4th |
| `asset` | Asset | Asset name | 5th |
| `status` | Status | The status shown on the finding | 6th |
| `age` | Age (days) | The age by the aging methodology (by default days since discovery, until the closing date for a closed finding) | 7th |
| `sla` | SLA date | SLA due date | 8th |
| `vulnerability_ids` | Vulnerability IDs | CVE and other ids | 9th |
| `priority` | Priority | | — |
| `organization` | Organization | | — |
| `date` | Discovered | Discovery date | — |
| `cwe` | CWE | | — |
| `epss` | EPSS | EPSS score | — |
| `kev` | KEV | "yes" when known exploited | — |
| `component` | Library | Name and version | — |
| `location` | Location | File path and line | — |
| `tool` | Scanner *(Tool before 1.1.30)* | The scanner of the finding's scan | — |
| `assignee` | Assignee | User name | — |
| `asset_os` | Asset OS | The operating system of the finding's asset *(new in 1.1.13)* | — |
| `asset_type` | Asset type | The type of the finding's asset: Server, Endpoint …, a custom type as it is stored *(new in 1.1.15)* | — |

### Finding details

One section per finding: severity, title, asset, scanner, risk, priority and vulnerability ids, then **Description** and
**How to fix** (**Mitigation** before 1.1.29). **Include public notes** adds the finding's public notes, for readers
allowed to see notes on that asset. Sorted by priority, highest first.

### Assets table

By default the columns **Asset**, **Organization**, **Grade**, **Critical**, **High** and **Open** (open findings, as
`is_open`), sorted by name, at most 1,000 assets. *(new in 1.1.13)* **Columns** chooses others, as for the
**Findings table**:

| Column key (API) | Column label | Shows | Default set |
|---|---|---|---|
| `name` | Asset (in HTML and PDF; Name in the editor, CSV, Excel and JSON) | The asset name | 1st |
| `organization` | Organization | | 2nd |
| `grade` | Grade | The grade, A to F, colored in HTML and PDF; for an asset never scanned — in HTML and PDF and **Not graded** in CSV, Excel and JSON. *(1.1.30)* 1.1.29: **Health**, the score 0 to 100 | 3rd |
| `critical`, `high`, `open` | Critical, High, Open | Open findings | 4th to 6th |
| `operating_system` | Operating system | The asset's operating system | — |
| `end_of_life` | End of life | `yes` or `no` | — |
| `end_of_support_date` | End of support date | The date of the matched entry, also when it is still to come | — |
| `asset_type` | Type | The asset type: Server, Endpoint …, a custom type as it is stored (1.1.15; before: the type as typed) | — |
| `business_criticality` | Business criticality | **Mission critical** to **No business impact** | — |
| `assigned_user` | Assigned user | The person using the device *(new in 1.1.15)* | — |
| `department` | Department | *(new in 1.1.15)* | — |
| `device_model` | Device model | *(new in 1.1.15)* | — |
| `serial_number` | Serial number | *(new in 1.1.15)* | — |
| `last_seen` | Last seen | Date and time (`YYYY-MM-DD HH:MM`, in the server's time zone); empty when never seen *(new in 1.1.15)* | — |

It takes [asset keys](#41-asset-keys), for example `{"organization": "1", "grade": "F", "tags": "pci"}` or
`{"end_of_life": "true"}`, and refuses finding keys. Runtime filters narrow it through their keys with an asset
equivalent (`organization`, `asset`, `asset_name`, `asset_tags`, `business_criticality`, `internet_accessible`, and
*(new in 1.1.14)* `asset_end_of_life`, which keeps the end-of-life servers and their applications, *(new in 1.1.15)*
`asset_type`, *(new in 1.1.23)* `asset_os_family` and *(new in 1.1.28)* `asset_category`). In the API:
`{"type": "assets_table", "header": "End-of-life servers", "filters": {"end_of_life": "true"}, "columns": ["name",
"organization", "operating_system", "end_of_support_date", "open"]}`.

### Limits

| What | Limit |
|---|---|
| **Maximum rows** of a **Findings table** | 1 to 5,000. Default 500. A block saved before 1.1.12 with more shows 5,000. |
| **Maximum findings** of **Finding details** | 1 to 1,000. Default 100. A block saved before 1.1.12 with more shows 1,000. |
| **Assets table** | The first 1,000 assets |
| **Maximum bars** of a **Chart** | 1 to 1,000 |
| Blocks per layout | 100 |

The quick report (**Generate report** without a layout) has a cover, a **Summary** heading, **Metrics**, a chart "Open
findings by risk" and the table "Open findings" (`{"is_open": "true"}`, 500 rows).

---

## 7. Cookbook

Every query below was run on the sample data: the widgets through the widget data API, the report blocks through
**Preview**, and the Findings addresses through the findings list. "Sample result" shows what the fictional sample data
returned on 30 November 2026; your numbers differ. The queries of [7.14](#714-end-of-life-servers) are new in 1.1.13:
they were checked against the 1.1.13 code and have no sample result, as the sample assets have no operating system.
The queries new in 1.1.14 (in [7.14](#714-end-of-life-servers) and [7.15](#715-vulnerability-aging)) were run on a
1.1.14 test installation with fictional servers on 2 December 2026; their "Test result" is from there. The queries of
[7.16](#716-endpoints-and-asset-types) are new in 1.1.15 and were run on a 1.1.15 test installation with seven fictional
endpoints of Internal IT on 2 December 2026. The tables of [7.17](#717-tables-by-owner-group-and-owner) are new in 1.1.20
and were run on the sample data with 1.1.20 on 6 December 2026. The queries of
[7.18](#718-owners-routing-and-software) are new in 1.1.24 and were checked on a 1.1.24 test installation with fictional
assets. The queries of [7.19](#719-controls) are new in 2.2.2 and were run on the sample data of 2.2.2, which has one
control in place, on 25 December 2026.

Where a query says **Count tile**, it works unchanged as a chart (add a **Group by**), as a **Findings table** or
**Finding details** filter, as runtime filters, and in the Findings address shown with it. Replace the ids with yours.

### 7.1 Scope and SLA

**1. Open Critical and High findings per organization.** **Stacked bar**, **Data model** `finding`, **Group by**
`organization`, **Split series by** `severity`.

```json
{"is_open": "true", "severity": "Critical,High"}
```

Sample result: Retail 19 Critical and 22 High, Payments Platform 11 and 22, Internal IT 6 and 10, Data Platform 4 and
9. Findings address: `/findings?is_open=true&severity=Critical,High` (103 findings).

**2. One organization's open findings.** **Count tile**, or a **Findings table** block.

```json
{"is_open": "true", "organization": "2"}
```

Findings address: `/findings?is_open=true&organization=2`. Sample result: 65 (Retail).

**3. Open findings past their SLA date.** **Count tile**, color `red`.

```json
{"is_open": "true", "outside_of_sla": "true"}
```

Findings address: `/findings?is_open=true&outside_of_sla=true`. Sample result: 101.

**4. Open findings due in the next 7 days, not yet overdue.** **Count tile**, color `amber`.

```json
{"is_open": "true", "sla_days_left_max": "7", "sla_days_left_min": "0"}
```

Sample result: 2, as the starter tile **Approaching SLA Violation**. Without the second key the count includes the
overdue findings too (103).

**5. Needs attention: past-SLA Critical and High, or known exploited.** **Count tile**, as the Home tile of the same
name.

```json
{"is_open": "true", "needs_attention": "true"}
```

Findings address: `/findings?is_open=true&needs_attention=true`. Sample result: 72. `needs_attention` counts open
findings only, so `{"needs_attention": "true"}` alone gives the same. *(2.2.2)* A finding whose attack a control blocks,
and whose risk is Medium or Low, is not counted; `has_control` lists it ([7.19](#719-controls)).

### 7.2 Exploitability

**6. Known exploited (CISA KEV) open findings.** **Count tile**, or a **Findings table** with the columns ID, Severity,
Title, Asset, Vulnerability IDs, EPSS, KEV, SLA date.

```json
{"is_open": "true", "known_exploited": "true"}
```

Findings address: `/findings?is_open=true&known_exploited=true`. Sample result: 15.

**7. EPSS score of at least 20%.** **Count tile**.

```json
{"is_open": "true", "epss_score_gte": "0.2"}
```

Findings address: `/findings?is_open=true&epss_score_gte=0.2`. Sample result: 15.

**8. Highly exploitable: EPSS 20% or more, or known exploited.** **Count tile**, as the card **Highly Exploitable
Findings** of the **Fix progress** Statistics page.

```json
{"is_open": "true", "highly_exploitable": "true"}
```

Sample result: 15.

**9. Critical and High findings with a fix available.** **Findings table** with the column Library added.

```json
{"is_open": "true", "fix_available": "true", "severity": "Critical,High"}
```

Findings address: `/findings?is_open=true&fix_available=true&severity=Critical,High`. Sample result: 65.

**10. Vulnerabilities used in ransomware.** **Count tile**.

```json
{"is_open": "true", "ransomware_used": "true"}
```

Sample result: 7.

### 7.3 Asset context

**11. Open findings on internet-facing assets, top assets.** **Horizontal bar**, **Group by** `asset`, **Limit** 10.

```json
{"is_open": "true", "internet_accessible": "true"}
```

Sample result: Payment Gateway 22, Payments API 21, Web shop 19, Checkout API 16, Storefront 16, … (135 findings).

**12. Open findings on business-critical assets.** **Count tile**.

```json
{"is_open": "true", "business_criticality": "very high,high"}
```

Findings address: `/findings?is_open=true&business_criticality=very%20high,high`. Sample result: 145.

**13. Internet-facing assets that have open findings.** **Count tile** with **Data model** `asset`, or an **Assets
table** block (**Asset filters (JSON)**).

```json
{"internet_accessible": "true", "has_open_findings": "true"}
```

Assets address: `/assets?internet_accessible=true&has_open_findings=true`. Sample result: 8 assets.

### 7.4 Age, category and end of life

**14. Open findings older than 90 days.** **Count tile**; as **Age** **Older than 90 days** on Statistics. Since 1.1.14
the age follows the aging methodology; for the findings past the threshold of their severity, see query 72.

```json
{"is_open": "true", "age_gte": "91"}
```

Findings address: `/findings?is_open=true&age_gte=91`. Sample result: 88.

**15. Open findings aged 31 to 60 days.**

```json
{"is_open": "true", "age_gte": "31", "age_lte": "60"}
```

Sample result: 3.

**16. Open findings about end-of-life software.** **Count tile**, or a **Findings table** with the column Library.

```json
{"is_open": "true", "end_of_life": "true"}
```

Findings address: `/findings?is_open=true&end_of_life=true`. Sample result: 2. Since 1.1.13 this also counts the
"Unsupported operating system" finding of each end-of-life server; for the servers themselves, see
[7.14](#714-end-of-life-servers).

**17. Open findings of one category: Windows OS.** **Count tile**. Use `unix_os`, `application`, `software` *(new in
1.1.24)*, `web`, `database`, `network`, `tls_config` or `other` for the other categories, or a list
(`"windows_os,unix_os"`).

```json
{"is_open": "true", "category": "windows_os"}
```

Sample result: Windows OS 3, Web 39, Application 122. For one bar per category, use a chart with **Group by**
**Category** (`category`) and `{"is_open": "true"}`: Application 122, Web 39, Unix / Linux OS 8, Windows OS 3, TLS &
configuration 2. These sample results were counted before 1.1.24: since then installed programs (browsers, Java,
Office, Adobe …) count as **Software**, not **Application** (query [92](#718-owners-routing-and-software)).

### 7.5 People and ownership

**18. Open findings owned by a group.** **Count tile**; the same as **Group** on Statistics.

```json
{"is_open": "true", "owned_by_group": "2"}
```

Sample result: 29 (Platform Engineering).

**19. Open findings I own.** **Count tile** on your own dashboard (`me` is whoever views it).

```json
{"is_open": "true", "owned_by": "me"}
```

Findings address: `/findings?is_open=true&owned_by=me`. Sample result: 34 for the sample administrator.

**20. Open findings assigned to a person.** **Count tile**; use `"me"` for yourself.

```json
{"is_open": "true", "assignee": "3"}
```

Sample result: 6 (bob).

**21. Unassigned open findings.**

```json
{"is_open": "true", "assignee": "none"}
```

Findings address: `/findings?is_open=true&assignee=none`. Sample result: 128.

**22. Open findings of an owner team.** The **Owner team** set on the finding only (compare with 18).

```json
{"is_open": "true", "owner_group": "1"}
```

Sample result: 3.

The sample results of 18 and 19 were counted before 1.1.24. Since then a finding with an owner team or an assignee is
owned only by them, and since 1.1.28 the members of an asset or an organization own none of its findings, so
`owned_by` and `owned_by_group` can give less for members of an organization
([Subtle differences](#subtle-differences)).

### 7.6 Scanners

**23. Open findings from one scanner (the scan's scanner).**

```json
{"is_open": "true", "scanner": "Gitleaks"}
```

Findings address: `/findings?is_open=true&scanner=Gitleaks`. Sample result: 13. The name of 1.1.28,
`"Gitleaks Scan"`, gives the same.

**24. Open findings that a scanner reported at any time.**

```json
{"is_open": "true", "found_by": "Gitleaks"}
```

Sample result: 14 (one finding was uploaded with another scanner and also reported by this one).

**25. Open findings per scanner category.**

```json
{"is_open": "true", "scanner_category": "SAST,DAST"}
```

Sample result: 61.

**26. Open findings by scanner (chart).** **Horizontal bar**, **Group by** `scanner`, **Limit** 10; as the starter
widget **Open Findings by Tool**.

```json
{"is_open": "true"}
```

Sample result: Trivy 92, Semgrep 40, ZAP 21, Gitleaks 13, Tenable (Nessus, Tenable.io, Tenable.sc) 8.

### 7.7 Status over time

**27. Fixed in the last 30 days.** **Count tile**; as the starter tile **Closed in Last 7 Days** with 30.

```json
{"status_any": "Fixed", "fixed_past_days": "30"}
```

Findings address: `/findings?status_any=Fixed&fixed_past_days=30`. Sample result: 134.

**28. Fixed within SLA in the last 90 days.** Two **Count tiles**: within SLA and late.

```json
{"status_any": "Fixed", "fixed_past_days": "90", "fixed_within_sla": "true"}
```

```json
{"status_any": "Fixed", "fixed_past_days": "90", "fixed_within_sla": "false"}
```

Sample result: 189 within SLA, 114 late.

**29. Risk accepted.**

```json
{"status_any": "Risk accepted"}
```

Findings address: `/findings?status_any=Risk%20accepted`. Sample result: 4.

**30. False positives by scanner.** **Bar**, **Group by** `scanner`.

```json
{"false_positive": "true"}
```

Sample result: Trivy 10, Tenable (Nessus, Tenable.io, Tenable.sc) 1, ZAP 1.

**31. In review.**

```json
{"in_review": "true"}
```

Sample result: 10.

**32. In progress: in review or ticketed.** As the Home tile **In progress**.

```json
{"is_open": "true", "in_progress": "true"}
```

Sample result: 12. For ticketed findings only: `{"is_open": "true", "has_tickets": "true"}` (2).

**33. New this week.** Created in Yaqiz in the last 7 days; use `date_past_days` instead for "discovered by the scan in
the last 7 days".

```json
{"created_past_days": "7"}
```

Findings address: `/findings?created_past_days=7`. Sample result: 2.

### 7.8 Tags, CVEs and components

**34. Findings with a tag of their own.**

```json
{"is_open": "true", "tags": "pci"}
```

Sample result: 5.

**35. A tag on the finding or on its asset.** As the **Tags** filter of Statistics.

```json
{"is_open": "true", "any_tags": "payments"}
```

Findings address: `/findings?is_open=true&any_tags=payments`. Sample result: 53. With `asset_tags` instead of
`any_tags`, only the asset's tags count: `{"is_open": "true", "asset_tags": "customer"}` gave 33.

**36. One CVE exactly, open and closed.** **Pie**, **Group by** `status`.

```json
{"vulnerability_id_exact": "CVE-2021-44228"}
```

Sample result: Fixed 10, Open 5, Duplicate 2.

**37. Several CVEs, open, per asset.** **Horizontal bar**, **Group by** `asset`.

```json
{"is_open": "true", "vulnerability_id_exact": "CVE-2021-44228,CVE-2022-22965"}
```

Sample result: 11 findings on 6 assets.

**38. One component and version exactly.**

```json
{"is_open": "true", "component_name_exact": "log4j-core", "component_version_exact": "2.14.1"}
```

Findings address: `/findings?is_open=true&component_name_exact=log4j-core&component_version_exact=2.14.1`. Sample
result: 5.

### 7.9 Assets, assessments, scans and quality

**39. One asset.**

```json
{"is_open": "true", "asset": "6"}
```

Sample result: 19 (Web shop). With its child assets (Storefront, Checkout API): add `"include_child_assets": "true"`
(51).

**40. One assessment.**

```json
{"is_open": "true", "assessment": "6"}
```

Sample result: 19.

**41. One scan.**

```json
{"scan": "40"}
```

Sample result: 9.

**42. Findings discovered in the last 180 days, duplicates left out, per month.** **Stacked bar**, **Group by** `date`,
**Time bucket** `month`, **Split series by** `severity`; as the starter widget **Findings by Month (Last 6 Months)**.

```json
{"is_duplicate": "false", "date_past_days": "180"}
```

Sample result: 599 findings in 6 months.

**43. Confirmed open findings.**

```json
{"is_open": "true", "confirmed": "true"}
```

Sample result: 28.

### 7.10 Charts

| # | Question | Widget type | Settings | Filters | Sample result |
|---|---|---|---|---|---|
| 44 | Open findings by risk | **Donut** | **Group by** `risk` | `{"is_open": "true"}` | Urgent 33, Needs action 6, Medium 128, Low 7 |
| 45 | Open findings by severity | **Pie** | **Group by** `severity` | `{"is_open": "true"}` | Critical 40, High 63, Medium 53, Low 14, Info 4 |
| 46 | Top 10 assets by open findings | **Horizontal bar** | **Group by** `asset`, **Limit** 10 | `{"is_open": "true"}` | Payment Gateway 22, Payments API 21, Web shop 19, … |
| 47 | Open findings by organization | **Bar** | **Group by** `organization` | `{"is_open": "true"}` | Payments Platform 67, Retail 65, Internal IT 23, Data Platform 19 |
| 48 | Findings by month of discovery | **Bar** | **Group by** `date`, **Time bucket** `month` | `{"date_past_days": "180"}` | One bar per month, oldest first |
| 49 | Findings by status, last 90 days | **Pie** | **Group by** `status` | `{"date_past_days": "90"}` | Fixed 186, Open 79, Duplicate 13, In review 7, False positive 6, Risk accepted 2 |
| 50 | Open findings by assignee | **Horizontal bar** | **Group by** `assignee` | `{"is_open": "true"}` | None 128, admin 34, alice 6, bob 6 |
| 51 | Fixed per week | **Line** | **Group by** `fixed_at` (**Fixed on**), **Time bucket** `week` | `{"status_any": "Fixed", "fixed_past_days": "90"}` | One point per week |
| 52 | Open findings by scanner category | **Pie** | **Group by** `scanner_category` (**Scanner category**) | `{"is_open": "true"}` | Container 92, SAST 40, DAST 21, Secrets 13, Infrastructure 8 |

The same charts work as report **Chart** blocks (**Group findings by**, **Time bucket**, **Maximum bars**), without the
series split.

### 7.11 Top records and other data models

| # | Question | Settings | Filters | Sample result |
|---|---|---|---|---|
| 53 | Highest-priority open findings of one organization | **Top records**, `finding`, **Rank by** `priority`, **Highest first** | `{"is_open": "true", "organization": "2"}` | Spring4Shell on Web shop first |
| 54 | Open findings most likely to be exploited | **Top records**, `finding`, **Rank by** `epss_score`, **Highest first** | `{"is_open": "true", "epss_score_gte": "0"}` | Log4Shell findings first (0.975) |
| 55 | Worst-graded assets of one organization | **Top records**, `asset`, **Rank by** `numeric_grade`, **Lowest first** | `{"organization": "2"}` | Checkout API and Storefront (20) first |
| 56 | Assets with the most open findings | **Top records**, `asset`, **Rank by** `open_findings`, **Highest first** | `{}` | Payment Gateway 22, Payments API 21, … |
| 57 | Assessments with the most open findings | **Top records**, `assessment`, **Rank by** `open`, **Highest first** | `{"organization": "2"}` | CI/CD Pipeline on Web shop 19 |
| 58 | Failing assets (grade D or F) | **Count tile**, `asset` | `{"grade": "D,F"}` | 10, as the starter tile **Failing Assets** |
| 59 | Assets not scanned in 30 days | **Count tile**, `asset` | `{"not_scanned_past_days": "30"}` | 0 |
| 60 | Assets of one organization by grade | **Pie**, `asset`, **Group by** `grade` | `{"organization": "2"}` | F 4, A 1 |
| 61 | Overdue assessments | **Count tile**, `assessment` | `{"overdue": "true"}` | 0 |
| 62 | Running assessments by status | **Bar**, `assessment`, **Group by** `status` | `{"active": "true"}` | In progress 18, Planned 4 |
| 63 | Scans of the last 30 days by scanner | **Bar**, `scan`, **Group by** `scanner` | `{"created_past_days": "30"}` | Trivy 18, Gitleaks 11, … |

### 7.12 An executive monthly report

A report layout for management: one page of numbers, the trend, and the decisions to take. Generate it with **Format**
**PDF** *(new in 2.1.0)* or **HTML (printable)**, or schedule it every 720 hours (**Every 30 days**). For one
organization, add the runtime filters `{"organization": "2"}`: they narrow every block, the **Assets table** included.

| # | Block | Settings | Filters (JSON) |
|---|---|---|---|
| 1 | **Cover page** | **Title** "Monthly vulnerability summary" | — |
| 2 | **Heading** | "Summary" | — |
| 3 | **Metrics** | — | *(empty)* |
| 4 | **Chart** | "Open findings by risk", **Group findings by** risk | `{"is_open": "true"}` |
| 5 | **Chart** | "Open Critical and High findings by organization", **Group findings by** organization | `{"is_open": "true", "severity": "Critical,High"}` |
| 6 | **Chart** | "Findings discovered per month", **Group findings by** date, **Time bucket** **Month** | `{"date_past_days": "180", "is_duplicate": "false"}` |
| 7 | **Chart** | "Findings fixed per month", **Group findings by** fixed on, **Time bucket** **Month** | `{"status_any": "Fixed", "fixed_past_days": "180"}` |
| 8 | **Heading** | "What needs a decision" | — |
| 9 | **Findings table** | "Critical and High findings past SLA", **Maximum rows** 50, columns ID, Severity, Title, Organization, Asset, Age (days), SLA date, Assignee | `{"is_open": "true", "outside_of_sla": "true", "severity": "Critical,High"}` |
| 10 | **Findings table** | "Known exploited vulnerabilities", **Maximum rows** 50, columns ID, Severity, Title, Asset, Vulnerability IDs, EPSS, KEV, SLA date | `{"is_open": "true", "known_exploited": "true"}` |
| 11 | **Assets table** | "Assets graded D or F" | `{"grade": "D,F"}` |

The same blocks as the API's `blocks` list:

```json
[
  {"type": "cover", "title": "Monthly vulnerability summary", "subtitle": "Open findings, SLA and exploitability"},
  {"type": "heading", "text": "Summary"},
  {"type": "metrics", "filters": {}},
  {"type": "chart", "header": "Open findings by risk", "query": {"model": "finding", "group_by": "risk", "filters": {"is_open": "true"}}},
  {"type": "chart", "header": "Open Critical and High findings by organization", "query": {"model": "finding", "group_by": "organization", "filters": {"is_open": "true", "severity": "Critical,High"}}},
  {"type": "chart", "header": "Findings discovered per month", "query": {"model": "finding", "group_by": "date", "time_bucket": "month", "filters": {"date_past_days": "180", "is_duplicate": "false"}}},
  {"type": "chart", "header": "Findings fixed per month", "query": {"model": "finding", "group_by": "fixed_at", "time_bucket": "month", "filters": {"status_any": "Fixed", "fixed_past_days": "180"}}},
  {"type": "heading", "text": "What needs a decision"},
  {"type": "findings_table", "header": "Critical and High findings past SLA", "filters": {"is_open": "true", "outside_of_sla": "true", "severity": "Critical,High"}, "columns": ["id", "severity", "title", "organization", "asset", "age", "sla", "assignee"], "limit": 50},
  {"type": "findings_table", "header": "Known exploited vulnerabilities", "filters": {"is_open": "true", "known_exploited": "true"}, "columns": ["id", "severity", "title", "asset", "vulnerability_ids", "epss", "kev", "sla"], "limit": 50},
  {"type": "assets_table", "header": "Assets graded D or F", "filters": {"grade": "D,F"}}
]
```

Sample result (preview without runtime filters): **Metrics** Critical 40, High 63, Medium 53, Low 14, Info 4, Past SLA
101, Known exploited 15; the past-SLA table full at 50 rows; 15 known exploited findings; 10 assets graded D or F. With
the runtime filters `{"organization": "2"}`: Critical 19, High 22, 29 past-SLA Critical and High findings, 5
known exploited findings and Retail's 4 assets graded D or F.

### 7.13 An asset owner's weekly report

One layout for every asset owner: the blocks carry no asset, and each owner's schedule (**Run every (hours)** 168,
**Weekly**) sets the scope in its **Runtime filters (JSON)**:

```json
{"asset": "6", "include_child_assets": "true"}
```

or, for everything the schedule's owner owns (`me` is the owner in a schedule):

```json
{"owned_by": "me"}
```

| # | Block | Settings | Filters (JSON) |
|---|---|---|---|
| 1 | **Cover page** | **Title** "Weekly asset report" | — |
| 2 | **Metrics** | — | *(empty)* |
| 3 | **Findings table** | "Due in the next 7 days", columns ID, Severity, Title, Asset, SLA date, Assignee | `{"is_open": "true", "sla_days_left_max": "7", "sla_days_left_min": "0"}` |
| 4 | **Findings table** | "Past SLA", columns ID, Severity, Title, Asset, Age (days), SLA date, Assignee | `{"is_open": "true", "outside_of_sla": "true"}` |
| 5 | **Findings table** | "New this week", columns ID, Severity, Title, Asset, Scanner, Status | `{"created_past_days": "7"}` |
| 6 | **Findings table** | "Fixed this week", columns ID, Severity, Title, Asset | `{"status_any": "Fixed", "fixed_past_days": "7"}` |
| 7 | **Chart** | "Open findings by library", **Group findings by** library, **Maximum bars** 10 | `{"is_open": "true", "has_component": "true"}` |
| 8 | **Finding details** | "Critical and High findings to fix", **Maximum findings** 20 | `{"is_open": "true", "severity": "Critical,High"}` |

```json
[
  {"type": "cover", "title": "Weekly asset report", "subtitle": "Your assets: what is due, overdue, new and fixed"},
  {"type": "metrics", "filters": {}},
  {"type": "findings_table", "header": "Due in the next 7 days", "filters": {"is_open": "true", "sla_days_left_max": "7", "sla_days_left_min": "0"}, "columns": ["id", "severity", "title", "asset", "sla", "assignee"], "limit": 200},
  {"type": "findings_table", "header": "Past SLA", "filters": {"is_open": "true", "outside_of_sla": "true"}, "columns": ["id", "severity", "title", "asset", "age", "sla", "assignee"], "limit": 200},
  {"type": "findings_table", "header": "New this week", "filters": {"created_past_days": "7"}, "columns": ["id", "severity", "title", "asset", "tool", "status"], "limit": 200},
  {"type": "findings_table", "header": "Fixed this week", "filters": {"status_any": "Fixed", "fixed_past_days": "7"}, "columns": ["id", "severity", "title", "asset"], "limit": 200},
  {"type": "chart", "header": "Open findings by library", "query": {"model": "finding", "group_by": "component", "filters": {"is_open": "true", "has_component": "true"}, "limit": 10}},
  {"type": "findings_detail", "header": "Critical and High findings to fix", "filters": {"is_open": "true", "severity": "Critical,High"}, "limit": 20, "include_notes": false}
]
```

Sample result with `{"asset": "6", "include_child_assets": "true"}` (Web shop with Storefront and Checkout API):
**Metrics** Critical 15, High 19, Medium 15, Low 1, Info 1, Past SLA 29; 1 finding due in the next 7 days; 29 past SLA;
1 new this week; 20 detailed findings.

### 7.14 End-of-life servers

*(new in 1.1.13)* Servers whose operating system is past its vendor's end of support, as the starter dashboard **End of
life (EOS/EOL)** shows them. An asset is end of life when its **Operating system** matches an enabled entry of
**Settings › Risk & matching › End of support (EOS/EOL)** whose date has passed; it then gets one "Unsupported operating
system" finding. Nothing is flagged until assets have an operating system, from a scan or set with **Bulk edit…**
([Operating system and end of life](../assets/05-operating-system-and-end-of-life.md)). Queries 64, 65, 68, 69 and 71
use [asset keys](#41-asset-keys) (**Data model** `asset`, or an **Assets table** block).

**64. End-of-life servers.** **Count tile**, **Data model** `asset`, color `red`, as the starter tile **End-of-life
servers**; or an **Assets table** block with the columns Name, Organization, Operating system, End of support date and
Open.

```json
{"end_of_life": "true"}
```

Assets address: `/assets?end_of_life=true`. API: `GET /api/v3/assets/?end_of_life=true&o=end_of_support_date`. For
one organization, add `"organization": "4"`.

**65. Servers reaching end of support within 180 days.** **Count tile**, `asset`, color `amber`, as the starter tile
**Reaching end of support in 180 days**; or **Top records**, `asset`, **Rank by** `end_of_support_date`, **Lowest
first**.

```json
{"end_of_support_next_days": "180"}
```

Assets address: `/assets?end_of_support_next_days=180`: the servers with an amber badge in the asset list. Servers that
are already end of life are not counted. For "end of life now or within six months", use a date instead:
`{"end_of_support_before": "2027-05-31"}`.

**66. Open findings about end-of-life software.** **Count tile**, `finding`, color `high`, as the starter tile **Open
findings about end-of-life software** (called **Open findings on end-of-life software** in 1.1.13).

```json
{"is_open": "true", "end_of_life": "true"}
```

Findings address: `/findings?is_open=true&end_of_life=true`. It counts every open finding flagged **End of life
(EOS/EOL)**: the "Unsupported operating system" finding of each end-of-life server, and scanner findings about
end-of-life software, applications included. A server whose end of life a scanner also reports counts once: the
generated finding is a duplicate of the scanner's. Only the findings Yaqiz generated: add
`"scanner": "Yaqiz end-of-life check"`. The risk-accepted ones, for example servers covered by paid extended security
updates: `{"end_of_life": "true", "risk_accepted": "true"}`.

**67. All open findings on end-of-life servers.** *(new in 1.1.14)* **Count tile**, **Data model** `finding`, color
`critical`, as the starter tile **Open findings on end-of-life servers**. The finding key `asset_end_of_life` reads the
end-of-life state of the finding's asset, and of its parent for an application on a server, so a missing patch, an
outdated Java runtime or a web flaw of an application on a Windows Server 2012 R2 host all count.

```json
{"is_open": "true", "asset_end_of_life": "true"}
```

Findings address: `/findings?is_open=true&asset_end_of_life=true`. Test result: 19 (against 4 for query 66). As a
**Stacked bar** with **Group by** `asset`, **Split series by** `severity` and **Limit** 25, it is the starter chart
**Open findings per end-of-life server**; with **Group by** `severity` alone, their open findings by severity. On
Statistics: **EOS / EOL** › **On end-of-life servers**. In 1.1.13, without this key, the servers had to be tagged first
and filtered with `asset_tags`; such tags can be removed now.

**68. End-of-life servers by operating system version.** **Horizontal bar**, **Data model** `asset`, **Group by**
`end_of_support_entry` (**Operating system version**), **Limit** 15, as the starter widget **End-of-life servers by
operating system**.

```json
{"end_of_life": "true"}
```

"Windows Server 2012 R2 Standard" and "Windows Server 2012 R2 Datacenter" make one bar, **Windows Server 2012 R2**; a
bar opens `/assets?end_of_life=true&end_of_support_entry=<id>`. For one bar per spelling, **Group by**
`operating_system` (**Operating system**). With the filters `{}` the chart covers every server: the "None" bar collects
the servers that match no entry or have no operating system, and has no link. **Group by** `organization` gives the
starter widget **End-of-life servers by organization**. As a report **Chart** block: **Chart of** **Assets**, **Group
assets by** **Operating system version**, the same filters ([Chart](#chart)).

**69. End-of-life servers with the most open findings, in large red numbers.** **Top records**, **Data model** `asset`,
**Rank by** `open_findings`, **Highest first**, **Limit** 10, **Color** `red`, **Large numbers** ticked. The widget as
stored:

```json
{
  "title": "End-of-life servers with the most open findings",
  "type": "table",
  "query": {"model": "asset", "endpoint": "top_records", "metric": "open_findings", "sort": "desc", "limit": 10, "filters": {"end_of_life": "true"}},
  "options": {"color": "red", "large": true}
}
```

`open_findings` counts every open finding of each server, not only the end-of-life ones. For the longest unsupported
first, **Rank by** `end_of_support_date` and **Lowest first**, as the starter table **End-of-life servers (longest
unsupported first)**.

**70. A report of end-of-life servers.** A layout with two charts of assets, two **Assets tables** and two
**Findings tables**, as the API's `blocks` list. With the runtime filters `{"organization": "4"}` every block covers
Internal IT only.

```json
[
  {"type": "cover", "title": "End-of-life servers", "subtitle": "Operating systems past their end of support"},
  {"type": "chart", "header": "End-of-life servers by operating system version", "query": {"model": "asset", "group_by": "end_of_support_entry", "filters": {"end_of_life": "true"}, "limit": 15}},
  {"type": "chart", "header": "End-of-life servers by organization", "query": {"model": "asset", "group_by": "organization", "filters": {"end_of_life": "true"}}},
  {"type": "assets_table", "header": "End-of-life servers", "filters": {"end_of_life": "true"}, "columns": ["name", "organization", "operating_system", "end_of_support_date", "open"]},
  {"type": "assets_table", "header": "End of support in the next 180 days", "filters": {"end_of_support_next_days": "180"}, "columns": ["name", "organization", "operating_system", "end_of_support_date"]},
  {"type": "findings_table", "header": "Open end-of-life findings", "filters": {"is_open": "true", "end_of_life": "true"}, "columns": ["severity", "title", "asset", "asset_os", "sla"], "limit": 500},
  {"type": "findings_table", "header": "Every open finding on end-of-life servers", "filters": {"is_open": "true", "asset_end_of_life": "true"}, "columns": ["severity", "title", "asset", "age", "sla"], "limit": 500}
]
```

The last block *(new in 1.1.14)* lists every open finding of the end-of-life servers and their applications. Generated
with the runtime filters `{"asset_end_of_life": "true"}`, the whole report covers the end-of-life servers: the finding
blocks keep their findings, and the **Assets tables** and charts of assets keep the servers and their applications.

**71. End-of-life servers and the applications on them.** *(new in 1.1.14)* **Assets table** or asset widget, with the
asset key `on_end_of_life_server`:

```json
{"on_end_of_life_server": "true"}
```

Assets address: `/assets?on_end_of_life_server=true`. Test result: 6 assets (3 servers and the 3 applications of
srv01.example.com). An application shows `parent_end_of_life: true` in the API.

### 7.15 Vulnerability aging

*(new in 1.1.14)* The age of a finding, the age ranges and the aging thresholds follow **Settings › Risk & matching ›
Vulnerability aging** ([Vulnerability aging methodology](../administration/08-vulnerability-aging.md)). With the
defaults, age counts from the discovery date; the ranges are 0-30, 31-60, 61-90, 91-180, 181-365 and Over 365 days; a
finding is aged after 30 days (Critical), 60 (High), 90 (Medium) or 180 (Low), and Info never.

**72. Aged findings.** **Count tile**, color `red`, as the **Aged findings** tile of **Statistics › Aging**.

```json
{"aged": "true"}
```

Findings address: `/findings?aged=true`. Test result: 90 (Critical 30, High 36, Medium 24). `aged` already keeps open
findings only (and risk-accepted ones when the methodology includes them), so it needs no `is_open`. One tile per
severity: add `"severity": "Critical"`.

**73. Open findings by age range and severity.** **Stacked bar**, **Group by** `age_bucket` (**Age range**), **Split
series by** `severity`:

```json
{"is_open": "true"}
```

The bars are the age ranges of the methodology, in order; a bar opens its findings, for example
`/findings?is_open=true&age_gte=91&age_lte=180`. Without `"is_open": "true"`, closed findings count too, with their age
at closing. Test result for Internal IT (`"organization": "4"` added): 0-30 days 9, 31-60 days 2, 61-90 days 3, 91-180
days 21, 181-365 days 3. As a report **Chart** block: **Group findings by** **Age range**.

**74. Aged Critical and High findings, oldest first.** A **Findings table** with the column **Age (days)**, or the
Findings page sorted by age:

```json
{"aged": "true", "severity": "Critical,High"}
```

Findings address: `/findings?aged=true&severity=Critical,High&o=-age`. A report table is sorted by priority; the
Findings page and the API sort by age with `o=-age`.

**75. Aged findings on end-of-life servers.** **Count tile**: the backlog that has waited too long on servers that no
longer get fixes.

```json
{"aged": "true", "asset_end_of_life": "true"}
```

Findings address: `/findings?aged=true&asset_end_of_life=true`. On Statistics: **Statistics › Aging** with **EOS / EOL**
› **On end-of-life servers**.

**76. Open findings aged 31 to 60 days, as a Statistics quick range.** The same as query 15; with other age ranges set
by your administrator, use their bounds. A widget grouped by `age_bucket` with its own `age_gte` or `age_lte` keeps the
ranges within them: `{"is_open": "true", "age_gte": "91"}` with **Group by** `age_bucket` shows the ranges from 91
days on.

```json
{"is_open": "true", "age_gte": "31", "age_lte": "60"}
```

### 7.16 Endpoints and asset types

*(new in 1.1.15)* Endpoints are the assets with the type **Endpoint** (`asset_type` `endpoint`), with their assigned
user, department and last seen ([Endpoints](../assets/08-endpoints.md)). The starter dashboard **Endpoints** is built
from queries like these.

**77. Open findings on endpoints.** **Count tile**, as the tile **Open findings on endpoints**.

```json
{"is_open": "true", "asset_type": "endpoint"}
```

Findings address: `/findings?is_open=true&asset_type=endpoint`. Test result: 19 (High 13, Medium 5, Low 1). On
Statistics: **Statistics › Endpoints**, or any Statistics page with **Asset type** › **Endpoints**.

**78. Endpoints with open Critical or High findings.** **Count tile** with **Data model** `asset`, or **Scope ›
Endpoints** with **Has open findings of severity**:

```json
{"asset_type": "endpoint", "open_findings_severity": "Critical,High"}
```

Assets address: `/assets/endpoints?open_findings_severity=Critical,High`. Test result: 6 endpoints. The same number as a
finding widget: **Count** › **Distinct assets** with `{"is_open": "true", "asset_type": "endpoint", "severity":
"Critical,High"}`.

**79. The vulnerabilities spread across the most endpoints.** **Horizontal bar**, **Group by** `title` (**Title**),
**Count** › **Distinct assets**, **Limit** 10:

```json
{"is_open": "true", "asset_type": "endpoint"}
```

Each bar counts the endpoints that have the finding, not the findings. Test result: "Google Chrome < 120.0.6099.129
Multiple Vulnerabilities" 5, "Missing Microsoft Office security update (November 2026)" 3, "RARLAB WinRAR < 6.23 Code
Execution" 3, "7-Zip < 24.09 Mark-of-the-Web Bypass" 2, "SMB signing not required" 2. A bar opens
`/findings?is_open=true&asset_type=endpoint&title_exact=…`. By CVE: **Group by** `vulnerability_id` (**Vulnerability ID
(CVE)**): CVE-2023-7024 5, None 5 (findings without an id, no link), CVE-2023-38831 3, CVE-2025-0411 2.

**80. Endpoints not seen in 30 days.** **Count tile** with **Data model** `asset`, color `amber`:

```json
{"asset_type": "endpoint", "not_seen_past_days": "30"}
```

Assets address: `/assets/endpoints?not_seen_past_days=30`. Test result: 3 (two last seen in October, one never seen).
`not_seen_past_days` keeps the endpoints never seen; to leave them out, list them with `last_seen_past_days` instead.

**81. The endpoints not seen for the longest.** **Top records**, **Data model** `asset`, **Rank by** `last_seen`,
**Order** **Lowest first**, **Limit** 25:

```json
{"asset_type": "endpoint"}
```

Test result: laptop-055.example.com 2026-10-12, desktop-121.example.com 2026-10-25, desktop-108.example.com 2026-11-29,
…; laptop-071.example.com, never seen, comes last.

**82. Endpoints by department.** **Horizontal bar**, **Data model** `asset`, **Group by** `department`:

```json
{"asset_type": "endpoint"}
```

Test result: Finance 2, Sales 2, Engineering 1, Human Resources 1, Retail Operations 1. A bar opens
`/assets?asset_type=endpoint&department_exact=Finance`.

**83. Endpoints on an end-of-life operating system.** **Count tile** with **Data model** `asset`, color `red`:

```json
{"asset_type": "endpoint", "end_of_life": "true"}
```

Assets address: `/assets/endpoints?end_of_life=true`. Test result: 2 (Windows 10, past its end of support on
2025-10-14).

**84. Open findings by asset type.** **Bar**, **Group by** `asset_type`:

```json
{"is_open": "true"}
```

The bars are the standard types by their labels (Server, Endpoint, Application …) and custom types as stored. Test
result: Endpoint 19, Server 11, Application 3, and two custom types of the older sample data. As a report **Chart**
block: **Group findings by** **Asset type**.

**85. A report table of endpoints for their owners.** **Assets table**, **Asset filters (JSON)**:

```json
{"asset_type": "endpoint", "department_exact": "Finance"}
```

In the API: `{"type": "assets_table", "header": "Finance endpoints", "filters": {"asset_type": "endpoint",
"department_exact": "Finance"}, "columns": ["name", "assigned_user", "device_model", "last_seen", "critical", "high",
"open"]}`. A runtime filter `{"asset_type": "endpoint"}` narrows every block of a report to endpoints.

**86. Open findings from the software check.** **Count tile**; with **Create findings from software matches** on
(**Settings › Risk & matching › Software check**):

```json
{"is_open": "true", "scanner": "Yaqiz software check"}
```

Findings address: `/findings?is_open=true&scanner=Yaqiz%20software%20check`. Test result: 20 with the setting
switched on, and 0 once it was switched off again, which closes them. Add `"asset_type": "endpoint"` for those on
endpoints.

### 7.17 Tables by owner group and owner

*(new in 1.1.20)* **Table** widgets ([5. Dashboard widgets](#5-dashboard-widgets)): **Rows** is the **Group by**,
**Columns** the **Split series by**. The starter dashboard **Ownership** holds 87 to 89. A finding owned by several groups
(or people) counts in each of their rows; the **All findings** row counts it once. The sample results below were
counted before 1.1.24: since then a finding with an owner team or an assignee counts only in the rows of that team and
person, so a group that is a member of every organization no longer owns every finding.

**87. Open findings per owner group, by severity.** **Table**, **Rows** `owner_group`, **Columns** `severity`:

```json
{"is_open": "true"}
```

Sample result (Critical, High, Medium, Low, Info, Total): AppSec Team 42, 68, 53, 14, 4, 181; Platform Engineering 6,
10, 11, 1, 1, 29; All findings 181. AppSec Team is a member of every sample organization, so it owns every open finding.
The cell Platform Engineering × Critical opens `/findings?is_open=true&owned_by_group=2&severity=Critical`.

**88. Open findings per person, by severity.** **Table**, **Rows** `owner`, **Columns** `severity`, **Limit** 25, the same
filters. Sample result (Total): alice 181, bob 181, ci-bot 173; All findings 181.

**89. Open findings past their SLA per owner group.** **Table**, **Rows** `owner_group`, **Columns** `severity`:

```json
{"is_open": "true", "outside_of_sla": "true"}
```

Sample result (Critical, High, Medium, Low, Total): AppSec Team 33, 31, 24, 4, 92; Platform Engineering 6, 10, 6, 0, 22;
All findings 92.

**90. Assets with open Critical or High findings, per owner group.** **Table**, **Rows** `owner_group`, **Columns** —
(one count column), **Count** **Distinct assets**:

```json
{"is_open": "true", "severity": "Critical,High"}
```

Sample result: AppSec Team 16 assets, Platform Engineering 3. A click still opens the findings.

**91. Open findings per organization, by severity.** **Table**, **Rows** `organization`, **Columns** `severity`,
`{"is_open": "true"}`. Sample result (Total): Payments Platform 75, Customer Apps 64, Internal IT 23, Data Platform 19;
All findings 181. Here each finding has one organization, so the rows add up to the total.

### 7.18 Owners, routing and software

*(new in 1.1.24)* These queries were run on a 1.1.24 test installation with the fictional assets and eight open
findings of [Who owns which
vulnerability](../assets/04-owners-and-members.md#who-owns-which-vulnerability-an-example-new-in-1124), after
**Apply**. There, Server team has the group id 1, Database team the id 2, and app.owner the user id 2.

**92. Open findings about installed programs.** **Count tile**, or the example "Installed software (browsers, Java,
Office ...)" under **Filters (JSON)**:

```json
{"is_open": "true", "category": "software"}
```

Findings address: `/findings?is_open=true&category=software`. Test result: 2 (Google Chrome and Oracle Java SE on
srv01). For everything **Application** covered before 1.1.24, use `"category": "application,software"`.

**93. Open findings without an owner.** No owner team and no assignee: what routing has not given an owner yet, or
left without one.

```json
{"is_open": "true", "owner_source": "none"}
```

Findings address: `/findings?is_open=true&owner_source=none`. Test result: 1 (OpenSSH on srv02, whose roles are not
set). Use `routing` for the open findings that routing gave an owner (6), and `manual` for those whose owner a person
or a playbook set (1: Oracle Java SE, assigned by hand).

**94. Open findings routed to the Database team.** The **Owner team** came from routing:

```json
{"is_open": "true", "owner_source": "routing", "owner_group": "2"}
```

Test result: 1 (SQL Server on db01).

**95. Servers without a server owner.** **Data model** `asset`, or the asset list
(`/assets?asset_type=server&has_server_owner=false`), or the example of the same name:

```json
{"asset_type": "server", "has_server_owner": "false"}
```

Test result: 1 (srv02.example.com). Their new vulnerabilities get no owner until a server owner is set.

**96. Assets where I am the application owner.** **Data model** `asset`; `me` is whoever views it:

```json
{"application_owner_user": "me"}
```

Test result signed in as app.owner (or with `"2"`): 1 (Payroll API). An application that uses its server's role
matches the server's owner: `{"server_owner_group": "1"}` finds srv01.example.com, db01.example.com and Payroll API.

### 7.19 Controls

*(new in 2.2.2)* A control, such as a web application firewall, lowers the risk of a finding until an end date
([Controls](../findings/09-controls.md)). The results are from the fictional sample data, where one control is in place:
a firewall in front of Checkout API that blocks Spring4Shell.

**97. Open findings with a control in place.** **Count tile**, as the Home tile **Reduced with controls**.

```json
{"is_open": "true", "has_control": "true"}
```

Findings address: `/findings?is_open=true&has_control=true`. Sample result: 1.

**98. Known exploited findings that depend on a control.** Attackers use these vulnerabilities, so check from time to
time that the control still works. **Count tile**, or a **Findings table** with the columns ID, Risk, Title, Asset, SLA
date: its **Risk** column reads, for example, "Medium (Urgent without the control)".

```json
{"is_open": "true", "known_exploited": "true", "has_control": "true"}
```

Findings address: `/findings?is_open=true&known_exploited=true&has_control=true`. Sample result: 1.

**99. Urgent findings that no control protects.** What to fix first.

```json
{"is_open": "true", "risk": "urgent", "has_control": "false"}
```

Findings address: `/findings?is_open=true&risk=urgent&has_control=false`. Sample result: 11. Without `has_control`, the
result also holds the findings that are Urgent although a control is in place.

---

## 8. Troubleshooting

**A box says "Unknown filter: test_type. Use the filter keys of findings."** *(2.0.0)* A 1.x key typed in a
**Filters (JSON)** box, or sent to `/api/v3/` (400, "Not a v3 field: use scanner."). Use the v3 name ([v3
names](#v3-names-of-the-filter-keys-200)). A widget, block, schedule or playbook saved before 2.0.0 is not affected: its
box shows its keys with the v3 names, and it counts as before.

**A widget shows "group_by: Cannot group asset by 'severity'. Use one of: …"** (or "series_by: Cannot split …"). The
**Group by** or **Split series by** value does not exist for the widget's **Data model**, usually after the data model
was changed. Open **Configure**, pick **Group by** again from the list, **Save widget**, then **Save** the dashboard.
Saving a dashboard with such a widget is refused with "Widget '…': query 'group_by': Cannot group …". See [Group by
values](#group-by-values).

**A widget, a preview or a report shows "severity: Unknown value 'Critcal'. Use one of: …"** (or "Enter a whole
number.", "Must be true or false.", "Enter a valid date as YYYY-MM-DD."). The message names the key whose value is
wrong; fix the value in the **Filters (JSON)** box. In a report, a **Chart** block prints "Chart unavailable: …" with
the same message, and a generated report ends **failed**: check the runtime filters too. *(1.1.19)* Such a value can no
longer be saved in a widget or a report block; widgets and blocks saved before 1.1.19 can still show the message.

**A widget or a report block shows "Unknown filter: severty."** (a chart: "Chart unavailable: Unknown filter: …"). It
was saved before 1.1.12 with a key that its **Data model** does not know: a typo, or a finding key on an **Assets**,
**Assessments** or **Scans** widget or an **Assets table**. Earlier versions did not check the key, so the number
covered more than asked. Open **Configure** (a layout: **Edit**, then the block), correct or remove the key, save,
then **Save** the dashboard. A schedule whose runtime filters have such a key fails with the same message: edit its
**Runtime filters (JSON)**.

**The Findings page shows "severty: Unknown filter. Use the filter keys of findings."** (or a script gets HTTP 400
`{"severty": ["Unknown filter. Use the filter keys of findings."]}`). Since 1.1.13 the lists and their API refuse a key
they do not know; 1.1.12 and earlier answered an unfiltered list. The message names the key: correct its spelling or
letter case, or remove it. Keys of other products (`cve`, `tag`, `test__engagement__product`) have Yaqiz names
(`vulnerability_id`, `tags`, `asset`); cache-busting parameters (`_=…`) and the page-only keys `tab`, `view` and `bc`
must not be sent to the API. The accepted parameters are in
[When a key or a value is wrong](#when-a-key-or-a-value-is-wrong). The asset, assessment and scan lists say "Use the
filter keys of assets." (or assessments, scans; before 1.1.29 engagements, tests): a finding key such as `severity` is
unknown there.

**An asset chart's bar opens nothing.** Asset charts link only when grouped by **Organization**, **Business
criticality**, **Grade**, **Operating system**, **Operating system version**, **End of life**, *(new in 1.1.15)*
**Asset type** or **Department**, *(new in 1.1.23)* **Operating system family**, *(new in 1.1.28)* **Category** or an
owner of assets, and not with **Split series by**. The "None" group (no operating system, no matching end-of-support
entry, no department) has no link: the asset list cannot select it. Likewise the "None" bar of a finding chart grouped
by **Vulnerability ID (CVE)**.

**A widget shows "Counting distinct assets works for findings only."** *(1.1.15)* **Count** › **Distinct assets**
(`"aggregation": "distinct_assets"`) counts the assets of findings. Set the **Data model** back to `finding`, or choose
**Count** › **Findings**; an asset widget counts assets already.

**An asset type filter finds assets typed otherwise.** *(1.1.15)* `asset_type` reads the words as Yaqiz stores them:
`workstation`, `laptop`, `desktop` and `pc` are endpoints, `host`, `vm` and `virtual machine` servers, `router`,
`switch` and `firewall` network devices. `{"asset_type": "workstation"}` therefore finds every endpoint. Words whose
meaning is unclear (`service`, `app`, `mobile`, `network`) and custom types are matched as typed, in any case.

**A count differs from the Findings page.**

* **Metrics** counts open findings only: it adds `"is_open": "true"` to whatever its filters say. Compare it with
  `/findings?is_open=true&…`.
* Runtime filters narrow a block: its own filters and the runtime filters both hold, also for the same key ([section
  1](#how-runtime-filters-combine-with-block-filters)).
* A generated or scheduled report covers only the assets where its requester (a schedule: its owner) holds **Generate
  reports**; the Findings page shows everything you may view.
* `me` is the viewer on a dashboard and a preview, but the schedule's owner in a scheduled report.
* "SLA days remaining ≤ 7" includes overdue findings; `outside_of_sla` without `"is_open": "true"` includes findings
  fixed after their SLA date.
* Statistics' **Tags** is `any_tags` on the Findings page, and its **Timeframe** adds a date window.
* Widgets keep their data for a minute: click **Refresh**.

**A ranking ends with findings or assets without a value.** Records without a value (no EPSS or CVSS score, no grade)
come last in both orders. Add `"epss_score_gte": "0"` or `"cvssv3_score_gte": "0"` to leave unscored findings
out.

**Numbers changed after upgrading to 1.1.12.** These filters now select what they name:

* `"is_open": "false"` lists the findings that are not open (it selected every finding);
  `"missing_priority_data": "false"` and `"overdue": "false"` work the same way.
* `needs_attention` counts open findings only. `outside_of_sla` leaves out risk-accepted, false positive, out-of-scope,
  duplicate and inactive findings.
* A chart grouped by **Category** (`category`) shows vulnerability categories; choose **Scanner category** for SAST,
  Container, ….
* Runtime filters narrow every block, the **Assets table** included, and no longer replace a block's value.
* `scanner_category` matches any letter case (a lower-case value matched nothing).
* An asset never scanned is "Not graded" (it showed as A, 100; 1.1.29 called it **No health score**) and comes last
  in a ranking.
* `scan_upload` with `upload_action` lists each finding once.

**Numbers changed after upgrading to 1.1.13.** Open finding counts rise by one per end-of-life server once its operating
system is known: the "Unsupported operating system" finding, scanner **Yaqiz end-of-life check** (scanner category
**Infrastructure**), unless a scanner already reports the same end-of-life operating system. Count them with
`{"is_open": "true", "scanner": "Yaqiz end-of-life check"}`, or see them as their own bar in a chart with **Group by**
`scanner`. Right after the upgrade no asset has an operating system, so nothing is flagged until a scan reports one or
someone sets it (**Bulk edit…**).

**Numbers changed after upgrading to 1.1.14.** With the default aging settings, `age_gte` and `age_lte` count a
closed finding's age until its closing date, as its **Age** column always showed; 1.1.13 counted it until today.
Filters with `"is_open": "true"` give the same results as before; filters that also keep closed findings (for
example `{"age_gte": "91"}` alone) can count fewer findings. When your administrator changes **Settings › Risk &
matching › Vulnerability aging**, every age filter, `aged`, the `age_bucket` groups and the Statistics ages follow at
once. The starter tile **Open findings on end-of-life software** is called **Open findings about end-of-life software**
where the upgrade updated the starter dashboard; its filters are unchanged.

**Numbers changed after upgrading to 1.1.15.** The upgrade stores the asset types as standard types: an asset chart or
report grouped by **Asset type** shows one **Server** bar where it showed `host`, `Server` and `VM`, and one
**Endpoint** bar for `workstation`, `laptop` and `PC`; an **Assets table**'s **Type** column shows the labels.
Applications on servers are recognized as before. With **Create findings from software matches** switched on, open
finding counts rise by the software check's findings (scanner **Yaqiz software check**, scanner category
**Infrastructure**), unless a scanner already reports the same CVE on the same asset: count them with query 86. Nothing
changes while the setting is off, as it is after the upgrade.

**Numbers changed after upgrading to 1.1.24.**

* `owned_by` and `owned_by_group`, the **Owner** and **Group** filters of Statistics, the **Owner** and **Owner group**
  groupings and **My tasks** can count fewer findings for the members of an asset or an organization. A finding with an
  owner team or an assignee now belongs only to them; only a finding with neither belongs to the members of its asset
  ([Subtle differences](#subtle-differences)).
* `"category": "application"` counts fewer findings: installed programs moved to `software`. Add `software` to keep
  them: `{"category": "application,software"}`. A chart grouped by **Category** shows a **Software** bar.
* `end_of_life` follows a value set by hand: a finding set to **No** by hand leaves it, one set to **Yes** joins it.
* Vulnerability routing does not change counts by itself, but **Apply** gives open findings an owner team or an
  assignee, and so moves them between the rows of the owner tables.

**Charts after upgrading to 1.1.29.** The counts stay the same; the words change. A chart grouped by **Tool** (**Scanner** since 1.1.30) shows one
bar per scanner, under its new name (**Trivy**, **Tenable (Nessus, Tenable.io, Tenable.sc)** …), where a scanner with
several report formats had a bar per format. A chart grouped by **Status** shows **Open**, **Fixed**, **In review** …,
and assets group by **Score band** (**Grade** again since 1.1.30). Saved filters with the earlier words
(`"status_any": "Mitigated"`, `"test_type": "Trivy Scan"`) keep working; *(2.0.0)* their boxes show them with the v3
names.

**Numbers changed after upgrading to 2.1.0 or 2.2.0.**

* *(2.1.0)* A scan update closes the findings that the report itself marks as fixed, a false positive or not open. Open
  counts can go down, and `fixed_past_days` can count more. It also reopens **Inactive** findings that the report lists
  as open, so open counts can go up too.
* *(2.2.0)* New findings on internet accessible assets are `potentially_reachable` and get a slightly higher priority
  than the same findings got before: `priority_gte`, `risk_score_gte` and `risk` can keep more of them. New findings
  that a scanner or a tag calls `unreachable` get a lower one. A chart grouped by **Reachability** shows more than one
  bar.

**Numbers changed after upgrading to 2.2.2.** Nothing changes until the first control is approved. From then on:

* `risk`, `risk_score_gte` and `priority_gte` can keep fewer findings, and charts by **Risk** move them to a lower
  level, because the findings with a control in place count with the risk that is left.
* `needs_attention` leaves out the findings whose attack a control blocks, when their risk is Medium or Low.

The number of the Home tile **Reduced with controls** can change with the upgrade itself: it now counts the open
findings with a control in place, and before the accepted risks with the decision **Reduce**
([Home](../reports/01-home-and-posture.md#reduced-with-controls-changed-in-222)).

**A chart grouped by Age range shows "Starts in the future".** Some findings have a start date after today: a discovered
date in the future (a wrong scan date), or, with **Age starts at** set to another date, that date. Correct the
finding's date, or leave them: they are in no age range.

**Row limits.**

| Where | Limit |
|---|---|
| **Findings table** block | **Maximum rows**: 1 to 5,000 (default 500) |
| **Finding details** block | **Maximum findings**: 1 to 1,000 (default 100) |
| **Assets table** block | The first 1,000 assets |
| **Chart** block, chart widgets | 1,000 groups |
| **Top records** widget | **Limit**: 1 to 100 rows (default 10) |
| Bulk changes on the Findings page | At most 5,000 ticked findings per bulk action; *(changed in 2.2.0)* up to 50,000 with **Select all … matching**, and with a bulk change by filters through the API (before, the first 5,000) |
| **Export** on the Findings page | Up to 50,000 findings |
| Findings API | 1,000 rows per page (`limit`); page with `offset` |

A table that ends exactly at its limit is probably cut: raise **Maximum rows**, or narrow the filters.
