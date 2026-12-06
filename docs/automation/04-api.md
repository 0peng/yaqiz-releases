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
| 403 | Signed in, but not allowed; read-only mode answers 403 too, and without a valid license every request with an API token does *(1.1.21)* |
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
