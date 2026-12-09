# API overview

[Documentation](../README.md) › [Automation & API](README.md)

Everything you do in the Yaqiz web interface can also be done through its REST API: list and filter findings, import
reports, change statuses, manage risk acceptances, read dashboards. This page explains the basics every script needs:
the base URL, authentication, the request format, paging, errors and the refusal of unknown filter keys. A ready-to-run
call for every function is in [API queries](../support/03-api-queries.md), and every filter key in
[Filter queries](../support/02-filter-queries.md). To get a token, see [API tokens](03-api-tokens.md).

## Base URL and reference

The API lives under `/api/v2/` of the address people use in the browser, for example
`https://vm.example.com/api/v2/`. Every path ends with `/`.

* The book icon in the top bar opens the generated reference of every endpoint and field (`/api/v2/docs/`); the schema
  itself is at `/api/v2/schema/`.
* `GET /api/v2/health/` answers without a token: use it to check that the server is reachable.

## Authentication

Send your token in every request:

```bash
curl -s -H "Authorization: Token $YAQIZ_API_TOKEN" "https://vm.example.com/api/v2/findings/?is_open=true&limit=5"
```

The token has the permissions of its user: a call sees only the organizations and assets that user may see. Calls with
a token need no cookie or CSRF token. Use the server's certificate check as for a browser; do not switch it off.

## The request format

* Bodies are JSON (`-H "Content-Type: application/json" -d '{…}'`), except uploads such as reports and attachments,
  which are `multipart/form-data` (`-F "file=@report.json"`).
* `PATCH` changes only the fields you send; prefer it to `PUT`.
* Dates are `YYYY-MM-DD`, times ISO 8601 in UTC. Yes/no values are `true` or `false`.
* Text search uses `q` and sorting uses `o`; a `-` in front sorts in descending order: `?q=payment&o=-created`.

## Paging

Lists are paged with `limit` and `offset`: 25 rows by default, at most 1,000 per request. The answer holds the total
`count`, the URLs of the `next` and `previous` pages (`null` at the ends) and the `results`:

```json
{"count": 96, "next": "https://vm.example.com/api/v2/findings/?limit=25&offset=25", "previous": null, "results": []}
```

Follow `next` until it is `null`. A few short configuration lists (roles, SLA configurations, feature flags, …) answer
a plain JSON list without paging, and the findings export (`GET /api/v2/findings/export/`) returns up to 50,000
findings in one file.

## Errors

| Status | Meaning |
|---|---|
| 400 | A value is missing or not acceptable; the answer names the field |
| 401 | No token, or the token is not valid: "Invalid token.", "Token expired." |
| 403 | Signed in, but not allowed; read-only mode answers 403 too, and without a valid license every request with an API token does *(1.1.21)*, as does `POST /api/v2/api-token-auth/` *(1.1.26)* |
| 404 | Not found, **or** you may not see it |
| 429 | Too many requests; wait the seconds in the `Retry-After` header |

The body of an error is JSON in one of two shapes:

* **No field**: `{"detail": "…"}`, for example `{"detail": "You do not have permission to perform this action."}`.
  Since Yaqiz 1.1.12 every such refusal uses this shape; some earlier answers were a bare list such as `["…"]`.
* **Field errors**: `{"field": ["…"]}`, one entry per field, for example
  `{"severity": ["Unknown value 'Severe'. Use one of: Critical, High, Medium, Low, Info."]}`.

Some refusals also carry a machine-readable `code`, for example `{"detail": "…", "code": "license_read_only"}`, for
scripts to test. Since 1.1.14 the web interface no longer shows it in its error messages.

A script should print the body of every 4xx answer: it says what to correct.

## Unknown filter keys are refused

*(New in 1.1.13.)* A list call that receives a query parameter it does not know answers **400** and names it, instead of
an unfiltered list:

```bash
curl -s -H "Authorization: Token $YAQIZ_API_TOKEN" "https://vm.example.com/api/v2/findings/?severty=Critical"
```

```json
{"severty": ["Unknown filter. Use the filter keys of findings."]}
```

In 1.1.12 and earlier, such a key was ignored and the call returned every finding, as if it were filtered. The check
covers the findings list, its counts (`/findings/counts/`) and its export, the Vulnerability Explorer, Components, and
the lists of assets, engagements and tests. Accepted besides the filter keys: `limit`, `offset`, `o` (or `ordering`),
`format`, and on the export `format_type`.

Scripts that worked before can now get a 400. Typical causes:

* a misspelling or the wrong letter case: `severty=`, `Severity=`;
* parameter names from other tools, for example `cve` or `tag` (use `vulnerability_id` and `tags`);
* cache-busting parameters such as `_=1700000000`;
* keys that only the web page uses: `tab`, `view`, `bc`.

Correct or remove the parameter. The keys of each list are in [Filter queries](../support/02-filter-queries.md);
dashboards, reports and schedules have refused unknown keys since 1.1.12. The lists of the software inventory
*(new in 1.1.15)* refuse them too, for example `{"severty": ["Unknown filter. Use the filter keys of software."]}`, and
so does the list of change plans *(new in 1.1.16)*: `{"kindd": ["Unknown filter. Use the filter keys of change
plans."]}`.

## New in 1.1.26

* **Tokens from a script**: while Yaqiz is view only, `POST /api/v2/api-token-auth/` answers 403 with the code
  `license_read_only`, like `POST /api/v2/auth/api-token/` since 1.1.21. It is refused before the password is checked,
  and the user's token is kept; before, the call replaced it with a token that nothing could use
  ([Tokens from a script](03-api-tokens.md#tokens-from-a-script)).
* **Finding groups**: while **Finding groups** is off under **Settings › System Settings**,
  `POST /api/v2/finding-groups/` and `PUT`, `PATCH` and `DELETE /api/v2/finding-groups/{id}/` answer 403: "Finding
  groups are turned off. An administrator can turn them on under Settings › System Settings." `GET` still lists and
  reads the groups. `POST /api/v2/findings/bulk/` with a `finding_group` (a group's id, `new:<name>` or `remove`)
  answers 400 with the same message under `finding_group` and changes nothing, not even the other fields of the
  request ([Finding groups](../support/03-api-queries.md#finding-groups)).

## New in 1.1.25

* **License**: `PUT /api/v2/license/` refuses a license that names no installation with 400: "This license is not
  issued for one installation, and a license works only on the installation it names. Ask your vendor for a license
  for YQI-7KQ2-M9XD-4TPR-H3WF." While such a license is still installed, Yaqiz is view only, so every request with an
  API token answers 403 with the code `license_read_only`
  ([One license, one installation](../administration/05-license.md#one-license-one-installation-new-in-1121)).

## New in 1.1.24

* **Owners of an asset**: an asset has `server_owner` and `application_owner`, set with `server_owner_group`,
  `server_owner_user`, `application_owner_group` and `application_owner_user`. The asset filters `has_server_owner`,
  `has_application_owner`, `server_owner_group`, `server_owner_user`, `application_owner_group` and
  `application_owner_user` find them
  ([Owner roles of an asset](../support/03-api-queries.md#owner-roles-of-an-asset-new-in-1124)).
* **Vulnerability routing**: `GET` and `PUT /api/v2/owner-routing/`, `GET /api/v2/owner-routing/preview/` and
  `POST /api/v2/owner-routing/apply/`
  ([Vulnerability routing](../support/03-api-queries.md#vulnerability-routing-new-in-1124)).
* **Findings**: each finding has `owner_source` (`routing`, `manual`, or empty when nobody owns it) and
  `owner_source_label`; the filter `owner_source` takes `routing`, `manual` or `none`. `end_of_life` takes `yes`, `no`
  or `auto` in a `PATCH` and in a bulk change, and a bulk change also takes `owner_group`
  ([Bulk actions](../support/03-api-queries.md#bulk-actions-changes-data)). The category `software` is new: scripts
  that select `"category": "application"` no longer get installed programs.

## New in 1.1.23

* **Home**: `GET /api/v2/command-center/` also takes a calendar period, `date_from` and `date_to` (`YYYY-MM-DD`),
  instead of `window_days`, and its answer has a `snapshot`, the numbers of the **Snapshot** card
  ([Home: the Command Center](../support/03-api-queries.md#home-the-command-center)).
* **Filter keys**: for findings `application_security` and `asset_os_family`; for assets `os_family`, `never_scanned`,
  `not_asset_type`, `last_scanned_after` and `last_scanned_before`; for software `vendor_exact`, `product_exact` and
  `has_version` ([Filter queries](../support/02-filter-queries.md)).
* **Widget data**: the model `software`, and the groupings `os_family` (assets) and `asset_os_family` (findings). An
  unknown key in the filters of a widget, a report block or a schedule names the key to use instead, for example
  "Unknown filter: severty. Did you mean severity?"
* **Upstream connectors**: `POST /api/v2/connectors/test/` tests the settings of a new connector and
  `POST /api/v2/connectors/{id}/test/` those of a saved one, without saving or importing anything
  ([Test connection](../connectors/02-scanner-connectors.md#test-connection-new-in-1123)).

## New in 1.1.21

* **View only without a valid license**: every request with `Authorization: Token …` answers 403 with the code
  `license_read_only`, except under `/api/v2/auth/` and `/api/v2/license/`. `POST /api/v2/auth/api-token/` (a new
  token), the exports and downloads, `POST /api/v2/reports/` and report-template previews answer the same, also in a
  signed-in browser. Flags such as `can_edit` and a finding's `user_permissions` are false or empty
  ([License](../administration/05-license.md#view-only)).
* **Your account**: `GET /api/v2/auth/me/` has `short_menu`, and `any_permissions` lists every data and special
  permission. Roles have `short_menu`; built-in roles refuse a change
  ([Your account and permissions](../support/03-api-queries.md#your-account-and-permissions)).
* **Users**: `POST /api/v2/users/` needs `first_name`, `last_name`, `email` and `password` for a person (the 400 names
  each one missing), and the `email` must not be used by another account. Service users still need only a `username`.
  A request that a non-superuser may never make answers 403 before the fields are checked
  ([Create a user or a service user](../support/03-api-queries.md#create-a-user-or-a-service-user-changes-data)).
* **Insights pages**: `visible_users` and `visible_groups` (ids, at most 500 each; empty for everyone). Only
  superusers set and see them, and they also get `visible_to`, with names. Others get only the pages they may see; any
  other page answers 404.
* **License**: for superusers, `GET /api/v2/license/` adds `installation_id`, `bound` and, when the server clock is
  behind the latest date seen, `clock_behind`. `PUT /api/v2/license/` with a license for another installation answers
  400 and says which installation it is for ([License](../support/03-api-queries.md#license)).

## New in 1.1.20

* **Widget data**: `POST /api/v2/widget-data/aggregate/` groups findings by `owner_group` and `owner` (as `group_by`
  only), and such an answer says `"overlap": true`: a finding owned by two groups counts in both rows. `"totals": true`
  adds `totals` (`value`, `series`, and `rows` for a split chart), which count each record once. A split chart of
  findings answers `cell_links`, the findings-list link of each cell. The **Table** widget is the widget type `pivot`
  ([Widget data](../support/03-api-queries.md#widget-data)).

## New in 1.1.19

* **Findings**: `POST /api/v2/findings/` needs a `description`, and a `PATCH` cannot clear it: "Enter a description:
  say what the finding is and where it was found." `template`, the id of a finding template, updates that template's
  last used date. Required custom fields are required in `custom_fields`
  ([Add a finding by hand](../support/03-api-queries.md#add-a-finding-by-hand-changes-data)).
* **Bulk changes**: `POST /api/v2/findings/bulk/` answers `updated` and `skipped`, each skipped finding with its
  `reason`; a finding that was not changed is never counted as updated. A request that changes nothing is refused:
  "Choose at least one change."
* **Universal parsers**: a parser needs the `title`, `severity` and `description` mappings, as the wizard does.
* **Text values**: a NUL character in a JSON value is refused with "Must not contain control characters." instead of
  a server error.

## New in 1.1.18

* **Insights pages**: `/api/v2/insights-pages/` is the Insights menu, in its order. Everyone reads it; superusers add
  pages (`POST`), rename them or change their widgets (`PATCH`), and delete or remove them (`DELETE`).
  `POST /api/v2/insights-pages/{id}/restore/` restores a removed built-in page, and
  `POST /api/v2/insights-pages/reorder/` sets the order
  ([Changing the Insights menu](../reports/02-insights.md#changing-the-insights-menu)).

## New in 1.1.16

* **Endpoints as a spreadsheet**: `GET /api/v2/hierarchy/endpoints.csv/` downloads your endpoints in the columns of an
  endpoint upload; `?template=1` gives the empty template with example rows, and `?organization=` (organization ids)
  limits the export ([Endpoints](../assets/08-endpoints.md#from-a-script)).
* **Change plans**: each plan has a `kind`, `assets` or `endpoints`. Send `kind=endpoints` with the file to
  `POST /api/v2/hierarchy/plans/` for an endpoint upload, and filter the list with `?kind=endpoints`. The list refuses
  unknown query keys (400), as the other lists do.
* **Vulnerability Explorer**: each row has `assets_active`, the assets with an active finding of the vulnerability, and
  the list sorts by it with `o=-assets_active`.
* **NVD feed files**: each row of `/api/v2/software/nvd-files/` has `source`, `upload` or `command`; `created_by` is
  empty for the files loaded with `import_nvd_files`
  ([Software Check](../administration/09-software-check.md#from-a-script)).

Examples of each call are in [API queries](../support/03-api-queries.md).

## New in 1.1.15

* **Software inventory**: `/api/v2/software/` (with `vulnerabilities/`, `summary/`, `export/`, `template/`,
  `cpe-suggestions/`, `check/` and `status/`), `/api/v2/software/cves/`, `/api/v2/software/uploads/` (with `apply/`,
  `discard/` and `undo/`), `/api/v2/software/settings/` and `/api/v2/software/nvd-files/`. Reads follow the asset
  permissions, changes need `asset.edit`, and the settings and NVD files need `config.settings`
  ([Software inventory and CVE matching](../assets/07-software-inventory.md#from-a-script)).
* **Assets**: the fields `asset_type`, `assigned_user`, `department`, `device_model`, `serial_number` and `last_seen`,
  and the filters `asset_type`, `assigned_user`, `department`, `department_exact`, `last_seen_past_days`,
  `not_seen_past_days` and `open_findings_severity` ([Endpoints](../assets/08-endpoints.md#from-a-script)).
  `asset_type=Workstation` is stored and read back as `endpoint`; `OPTIONS /api/v2/assets/` lists the standard types.
* **Findings**: the filter `asset_type`, and `asset_type` in the `asset` object of each finding.
* **Many assets imports**: `unmatched_asset_type` (`server` or `endpoint`) with `unmatched=create`.

Examples of each call are in [API queries](../support/03-api-queries.md#software-inventory).

## Limits

An account may send 6,000 requests per minute by default; sign-in calls are limited to 20 per minute per address. A
bulk change handles at most 5,000 findings. The server administrator sets the rates in `.env` (`YQ_API_RATE`,
`YQ_LOGIN_RATE`); see [Server commands](../support/01-server-commands.md).

## Related

* [API tokens](03-api-tokens.md)
* [CI/CD pipelines](02-ci-cd.md)
* [API queries](../support/03-api-queries.md): a call for every function
* [Filter queries](../support/02-filter-queries.md): every filter key
* [Troubleshooting](../support/05-troubleshooting.md)
