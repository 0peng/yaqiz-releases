# API overview

[Documentation](../README.md) › [Automation & API](README.md)

Everything you do in the Yaqiz web interface can also be done through its REST API: list and filter findings, upload
reports, change statuses, manage accepted risks and controls, read dashboards. This page explains the basics every
script needs: the base URL, authentication, the request format, paging, errors and the refusal of unknown filter keys,
and what each release up to 2.2.6 changed, such as the API with Yaqiz's own names under `/api/v3/` *(new in 2.0.0)*. A
ready-to-run call for every function is in [API queries](../support/03-api-queries.md), and every filter key in
[Filter queries](../support/02-filter-queries.md). To get a token, see [API tokens](03-api-tokens.md).

## Base URL and reference

The API lives under `/api/v3/` of the address people use in the browser, for example
`https://vm.example.com/api/v3/`. Every path ends with `/`. *(new in 2.0.0)* Scripts written for Yaqiz 1.x call
`/api/v2/`, the 1.x API for scripts, with the 1.x names; it answers them only while its switch is on
([The 1.x API for scripts](03-api-tokens.md#the-1x-api-for-scripts)).

* The book icon in the top bar opens the generated reference of every endpoint and field (`/api/v3/docs/`); the schema
  itself is at `/api/v3/schema/`.
* `GET /api/v3/health/` answers without a token: use it to check that the server is reachable. `/api/v2/health/`
  answers too, also while the 1.x API for scripts is off.
  *(new in 2.2.0)* Two more addresses answer without a token, for a container platform or a load balancer:
  `/api/v3/liveness/` while the program runs, and `/api/v3/readiness/` while it can also reach the database and the job
  queue (otherwise 503, with the check that failed); see [Health checks](../support/03-api-queries.md#health-checks).

## Authentication

Send your token in every request:

```bash
curl -s -H "Authorization: Token $YAQIZ_API_TOKEN" "https://vm.example.com/api/v3/findings/?is_open=true&limit=5"
```

The token has the permissions of its user: a call sees only the organizations and assets that user may see. Calls with
a token need no cookie or CSRF token. Use the server's certificate check as for a browser; do not switch it off.

## The request format

* Bodies are JSON (`-H "Content-Type: application/json" -d '{…}'`), except uploads such as reports and attachments,
  which are `multipart/form-data` (`-F "file=@report.json"`).
* `PATCH` changes only the fields you send; prefer it to `PUT`.
* Dates are `YYYY-MM-DD`, times ISO 8601 in UTC. Yes/no values are `true` or `false`.
* Text search uses `q` and sorting uses `o`; a `-` in front sorts in descending order: `?q=payment&o=-created`.
* *(new in 2.2.0)* Every answer has an `X-Request-ID` header. A script may send its own (at most 64 letters, digits,
  `.`, `_` and `-`) and gets it back. The logs carry it when the server writes them as JSON (`YQ_LOG_FORMAT=json`), so
  quote it when you ask why a call failed.

## Paging

Lists are paged with `limit` and `offset`: 25 rows by default, at most 1,000 per request. The answer holds the total
`count`, the URLs of the `next` and `previous` pages (`null` at the ends) and the `results`:

```json
{"count": 96, "next": "https://vm.example.com/api/v3/findings/?limit=25&offset=25", "previous": null, "results": []}
```

Follow `next` until it is `null`. A few short configuration lists (roles, SLA policies, optional features, *(new in
2.1.0)* SSO group mappings, *(new in 2.2.0)* saved views, …) answer a plain JSON list without paging, and the findings
export (`GET /api/v3/findings/export/`) returns up to 50,000 findings in one file. *(new in 1.1.28)* The default owner
rules (`GET /api/v3/owner-rules/`) are not paged either: the answer is `{"results": […], "can_edit": …}`, every rule in
its order.

## Errors

| Status | Meaning |
|---|---|
| 400 | A value is missing or not acceptable; the answer names the field. *(new in 2.0.0)* So does a 1.x name sent to `/api/v3/`: `{"scan_type": ["Not a v3 field: use upload_format."]}` |
| 401 | No token, or the token is not valid: "Invalid token.", "Token expired." |
| 403 | Signed in, but not allowed; read-only mode answers 403 too, and without a valid license every request with an API token does *(1.1.21)*, as does `POST /api/v3/auth/token/` *(1.1.26)* |
| 404 | Not found, **or** you may not see it |
| 410 | *(new in 2.0.0)* A call to `/api/v2/` with an API token while the 1.x API for scripts is off (code `legacy_api_off`), or a call that 2.0.0 removed, such as `POST /api/v3/findings/{id}/accept-risk/` |
| 429 | Too many requests; wait the seconds in the `Retry-After` header. *(new in 2.0.3)* Incoming webhooks answer it too |
| 503 | *(new in 2.2.0)* `/api/v3/readiness/` only: the database or the job queue cannot be reached |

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
curl -s -H "Authorization: Token $YAQIZ_API_TOKEN" "https://vm.example.com/api/v3/findings/?severty=Critical"
```

```json
{"severty": ["Unknown filter. Use the filter keys of findings."]}
```

In 1.1.12 and earlier, such a key was ignored and the call returned every finding, as if it were filtered. The check
covers the findings list, its counts (`/findings/counts/`) and its export, the Vulnerability explorer, Libraries
(`/components/`), and the lists of assets, assessments (`/assessments/`) and scans (`/scans/`). Accepted besides the
filter keys: `limit`, `offset`, `o` (or `ordering`), `format`, and on the export `format_type`.

Scripts that worked before can now get a 400. Typical causes:

* a misspelling or the wrong letter case: `severty=`, `Severity=`;
* parameter names from other tools, for example `cve` or `tag` (use `vulnerability_id` and `tags`);
* cache-busting parameters such as `_=1700000000`;
* keys that only the web page uses: `tab`, `view`, `bc`.

Correct or remove the parameter. The keys of each list are in [Filter queries](../support/02-filter-queries.md);
dashboards, reports and schedules have refused unknown keys since 1.1.12. The lists of the software inventory
*(new in 1.1.15)* refuse them too, for example `{"severty": ["Unknown filter. Use the filter keys of software."]}`, and
so does the list of bulk changes (`/change-plans/`) *(new in 1.1.16)*: `{"kindd": ["Unknown filter. Use the filter
keys of bulk changes."]}`.

## New in 2.2.6

The API itself does not change in 2.2.6, so scripts and integrations need no changes. What the upgrade changes on the
screens is in [Upgrading to 2.2.6](../upgrade-notes.md#upgrading-to-226).

## New in 2.2.5

Scripts work as before. What is new:

* **Test message**: `POST /api/v3/system-status/test-message/` with `{"chat": "slack"}` or `{"chat": "teams"}` sends a
  test message to the stored address and answers whether it was accepted ([API
  queries](../support/03-api-queries.md#send-a-test-message-to-slack-or-teams-changes-data-sends-a-message)). It needs
  `config.settings`.
* **System status**: `GET /api/v3/system-status/` has the checks `chat` (**Slack and Microsoft Teams**) and
  `authorities` (**Your own certificate authorities**), each only when there is something to check. `chat` also has
  `chats`: which of the two have a stored address and can be tested (`slack`, `teams`). The address itself is never shown.
* **Outbox**: in `/api/v3/deliveries/`, a message that was answered with a redirect has the `status` `failed`. Before,
  it was `sent`.
* **Settings**: `minimum_password_length` is 15 on a new installation. Before, it was 9; an installation that exists
  keeps its number. A script that creates people needs passwords of this length.
* **`/api/v2/`** changes in the same way.

What the upgrade changes on the screens is in [Upgrading to 2.2.5](../upgrade-notes.md#upgrading-to-225).

## New in 2.2.4

Most scripts work as before. These answers change:

* **Groups**: `GET /api/v3/groups/` lists the groups that you can look up: your own, those that share an organization with
  you, and those that see every organization. Who manages groups, users, settings or members, or sees every asset, gets all of
  them. Another group gives 404, like one that does not exist.
* **Who made it**: `owner` and `owner_name` of a shared dashboard, view, report layout or playbook are `null` when you cannot
  look that person up. Lists of shared records can be sorted by the name of their maker only by people who may look everybody
  up.
* **Runs of playbooks**: `GET /api/v3/rule-runs/{id}/` of a playbook that belongs to somebody else has only the changes of
  findings and assets that you may see.
* **List filters** with the ID of a record that does not exist give an empty list. Before, they gave error 400.
* **Merging findings**: `POST /api/v3/findings/merge/` refuses names that it does not know, and a finding to keep that is
  closed or that you cannot see. Before, it kept another finding without saying so. If you use this call, check that the
  name is `keeper`.
* **JSON only**: the API answers with JSON, and with the file for a download. A script that accepts only `text/html` gets
  error 406. The [reference](#base-url-and-reference) at `/api/v3/docs/` stays.
* **`/api/v2/`** changes in the same way.

What the upgrade changes on the screens is in [Upgrading to 2.2.4](../upgrade-notes.md#upgrading-to-224).

## New in 2.2.3

Most of this matters only after a superuser has asked for more than one approval of controls ([Who approves
controls](../administration/07-system-settings.md#who-approves-controls-new-in-223)). Three changes are for everybody:
the section `decide` of **My tasks**, `needs_another_approver` of an approved request, and that only superusers can
switch off `risk_acceptance_block_self_approval`. Examples of the calls are in [API
queries](../support/03-api-queries.md#approve-in-steps-new-in-223).

* **Confirm**: `POST /api/v3/control-uses/{id}/confirm/` confirms a control as the owner of a finding it covers.
* **Approve**: `POST /api/v3/control-uses/{id}/approve/` takes `step`, the approver you approve for. The answer keeps the
  `workflow_state` `pending` while other approvals are missing. A script that takes the first approval for the last one
  has to look at `workflow_state`.
* **Requests**: the new fields `stage` (`confirm`, `approve` or empty), `waits_for` (the names of the steps that are
  next, not of people) and `approved_by`. A single request also has `steps`, `confirm_as`, `approve_as`, `can_reject`
  and `why_not`, and its findings have `owner`. The preview has `steps`. `needs_another_approver` of an approved request
  now says whether another person has to switch the control on again.
* **Settings**: `control_owner_confirms` and `control_approvers`, a list of `{"name", "groups", "users"}`, with
  `control_approvers_problems` to read. Only superusers can change the approvers, and only they can switch off
  `control_owner_confirms` and `risk_acceptance_block_self_approval` (403 for others).
* **My tasks** (`/api/v3/my-work/`): controls and accepted risks that wait for your decision are in the new section `decide`,
  first in the list, and no longer in `no_due_date`. This is also true without the new settings. The new `next_step` is
  `confirm_control`.
* **Service users** cannot ask for, confirm or approve a control while the settings say who decides (400).
* **Webhooks** get the request and the last approval, but not the steps between them.
* **`/api/v2/`** has the same calls and fields.

What the upgrade changes on the screens is in [Upgrading to 2.2.3](../upgrade-notes.md#upgrading-to-223).

## New in 2.2.2

Two changes can concern scripts that you have already: the order of `o=worklist`, and a finding's `risk`, which can be
lower while a control is in place. The rest is new. Examples of the calls are in
[API queries](../support/03-api-queries.md#controls-new-in-222).

* **Fix first**: `o=worklist`, the order of **Findings › Fix first**, now puts the risk level first: Urgent, Needs
  action, Medium and Low, and within a level the earliest SLA date. Up to 2.2.1 the SLA date came before the risk. If a
  script needs the order by SLA date alone, use `o=sla_due_date` (on `/api/v2/`: `o=sla_expiration_date`).
* **Controls**: `/api/v3/controls/` lists, adds, changes and deletes the protective measures of assets, such as a web
  application firewall, and switches them off and on. `/api/v3/control-uses/` holds what they act against: `POST` asks
  for the approval, `preview/` shows before what it would change, and `{id}/approve/`, `{id}/reject/`, `{id}/end/` and
  `{id}/files/` do the rest ([Controls](../findings/09-controls.md#from-a-script)). Nothing changes until somebody asks
  for a control and somebody else approves it.
* **Findings**: `control_effect` (`blocks`, `reduces` or empty) says what the approved controls do to an attack. While
  one acts, `risk`, `risk_score` and `priority` are the lower values, and `risk_without_control` is the level without it
  (`null` when none acts). One finding also has `controls`, the list of them (`null` for an account that may not see
  accepted risks). `has_control=true` or `false` filters by it.
* **How a score was reached**: `explain/` and `score_factors` have `control`, with the values without it.
* **Vulnerability ids**: a `PATCH` of `vulnerability_ids` that brings a finding under an approved control lowers its
  risk. It needs `risk_acceptance.approve` and a person who did not ask for this control; otherwise it answers 400.
* **Findings export**: two more columns at the end, `control_effect` and `risk_without_control`.
* **Home** (`/api/v3/command-center/`): `outcomes` has `findings_with_control`, the open findings with a control in
  place. `needs_attention`, here and as a filter, leaves out a finding whose attack is blocked and whose risk is medium
  or low. **My tasks** (`/api/v3/my-work/`): items of the `kind` `control`.
* **Webhooks** about controls use the events of accepted risks, with `control_use` and `workflow_state` in the payload
  ([Notifications](../connectors/04-notifications.md#alerts-about-controls-new-in-222)).
* **`/api/v2/`** has the same calls and fields.

What the upgrade changes on the screens is in [Upgrading to 2.2.2](../upgrade-notes.md#upgrading-to-222).

## New in 2.2.1

The API itself does not change in 2.2.1, so scripts and integrations need no changes. The files of generated reports
(`/api/v3/reports/`) stay until somebody deletes them, unless the server administrator sets a limit; 2.2.0 deleted them
after 90 days ([Upgrading to 2.2.1](../upgrade-notes.md#upgrading-to-221)).

## New in 2.2.0

One change needs a script update: reports are made in the background. Look at scripts that change findings by
`filters` too, because one call now reaches more findings. The rest is new. Examples of the calls are in
[API queries](../support/03-api-queries.md).

* **Reports are made in the background.** `POST /api/v3/reports/` answers 201 at once with `"status": "queued"` and no
  `file`. **A script that downloads the report right after this call must now wait**: ask `GET /api/v3/reports/{id}/`
  until its `status` is `done` (or `failed`), then download the file
  ([Generate a report](../support/03-api-queries.md#generate-a-report-changes-data)).
* **Bulk changes by filter**: `POST /api/v3/findings/bulk/` with `filters` changes up to 50,000 findings (the first
  5,000 before). `ids` still takes at most 5,000.
* **How a score was reached**: `GET /api/v3/findings/{id}/explain/` answers every factor of a finding's priority and
  risk, and an SSVC decision (`Track`, `Track*`, `Attend` or `Act`). Each finding of the list has the same factors, as
  they were when it was last scored, in `score_factors`. With `YQ_SSVC_MODE=true` on the server, `score_factors` holds
  the SSVC decision too.
* **Reachability**: `reachability` of a new finding is filled in at the upload, from the scanner's report, from a tag,
  or as `potentially_reachable` on an internet accessible asset; before, it stayed `unknown`
  ([Filter queries](../support/02-filter-queries.md#exploitability)).
* **Saved views**: `/api/v3/saved-views/` lists, saves, changes and deletes the views of a list (its filters, sort,
  columns and page size), yours and those shared with one of your teams; `POST /api/v3/saved-views/{id}/clone/` copies
  one.
* **Custom formats** (`/api/v3/custom-formats/`): `file_type` also takes `XLSX`; `status_mapping` turns the values of a
  mapped `status` field into `open`, `mitigated` or `false_positive`; and a mapping can have a `transform`, which
  changes a value while it is read ([Custom formats](../support/03-api-queries.md#custom-formats)).
* **Settings** (`/api/v3/settings/`): `report_logo` and `report_accent_color` for reports, and `sla_escalation_days`,
  the days before the SLA date on which an alert is sent (default 14, 7 and 1).
* **Health checks** without a token: `/api/v3/liveness/` and `/api/v3/readiness/`. **Request ids**: the header
  `X-Request-ID` (above).
* **Optional features**: `ai_assistant` is gone from `/api/v3/feature-flags/`; it had no function.

## New in 2.1.0

* **Preview an upload**: `dry_run=true` with `POST /api/v3/upload/` and `/api/v3/upload/update/` answers 200 with the
  `statistics` the upload would have, and changes nothing. The report may have at most 8 MB
  ([Preview an upload](../support/03-api-queries.md#preview-an-upload-new-in-210)).
* **A scan update follows the state in the report**: a finding that the report itself marks as fixed, a false positive
  or not open is closed. Before, it stayed open or was reopened, so a pipeline can now report more findings under
  `closed`. An `Inactive` finding that the report lists as open is reopened, as a fixed one is (`reactivated`), unless
  `keep_closed=true`; before, it stayed inactive.
* **Retests**: `POST …/findings/{id}/request-retest/`, `submit-retest/` and `cancel-retest/`, and
  `GET …/findings/{id}/retests/`. Each finding has `retest_state` (`requested`, `passed`, `failed`, `cancelled` or
  empty), and one finding the whole `retest`.
* **Fix first**: `o=worklist` sorts the findings list by what to fix first: past the SLA date, then due within 14 days,
  then the rest, each by risk. *(Changed in 2.2.2: the risk level comes first, [New in 2.2.2](#new-in-222).)*
* **PDF**: the `file_format` of reports and report schedules, and the `default_format` of layouts, also take `pdf`.
* **SSO group mappings**: `/api/v3/sso-group-mappings/` lists and changes which group of an identity provider or
  directory gives which team and role; changes need `config.groups`.
* **Counts**: organizations and assessments have `total_findings` and `remediated_findings` next to `open_findings`.
* **Software**: the `owner_group` of a software item accepts only teams the account may look up, as findings do since
  2.0.3. Another id answers 400, like an id that does not exist.
* **Users**: `auth_source` can be `saml`. **Notifications**: the event `retest_requested` is new.

## New in 2.0.4

* **License**: the `state` of `GET /api/v3/license/` can be `unverifiable`: Yaqiz cannot check its license,
  for example because the installation is damaged. As with every license that is not valid, requests with an API token
  answer 403 with the code `license_read_only`. For superusers, the answer has
  `installation_changed` (`from`, `to`) when the Installation ID is no longer the one recorded first.

## New in 2.0.3

2.0.3 is a security release. A script may notice:

* **A changed password ends the token**: when people change their own password, their API token is revoked, and
  requests with it answer 401 "Invalid token." ([API tokens](03-api-tokens.md#revoke-a-token)).
* **People and teams**: `assignee`, `owner_group`, `reviewers`, `lead` and the contacts of an asset accept only the
  people and teams the account may look up. Another id answers 400, like an id that does not exist.
* **Settings**: only a superuser can turn `legacy_api` or `allow_local_login` on again, lower
  `minimum_password_length`, or raise `session_idle_minutes` (or set it to `0`); another administrator gets 403.
* **Token details**: `GET /api/v3/users/{id}/api-token/` answers 403 for an account with permissions you do not hold.
* **Incoming webhooks** (`/api/v3/hooks/…`) take at most 120 calls a minute from one address (`YQ_WEBHOOK_RATE`), then
  answer 429.

## New in 2.0.0

2.0.0 gives scripts an API with the names the app uses, under `/api/v3/`. `/api/v2/`, the 1.x API for scripts, keeps
the 1.x names, so scripts written for 1.x keep working while its switch is on. Your API tokens work on both. To move a
script, change it with the tables of **Moving scripts to /api/v3/** in the
[2.0.0 release notes](https://github.com/0peng/yaqiz-releases/releases/tag/v2.0.0)
([Upgrading to 2.0.0](../upgrade-notes.md#upgrading-to-200)).

* **Paths**: `assessments/` and `scans/` instead of `engagements/` and `tests/`; `upload/`, `upload/update/` and
  `upload/split/` instead of `import-scan/`, `reimport-scan/` and `import-scan/split/`; `auth/token/` instead of
  `api-token-auth/`; and `settings/`, `sla-policies/`, `risk-models/`, `bundles/`, `write-ups/`, `custom-formats/`,
  `scanners/`, `upload-formats/` and `change-plans/` (bulk changes). Actions use `-` instead of `_`, for example
  `assets/bulk-update/`. The other paths keep their names under `/api/v3/`.
* **Fields and filters**: `upload_format` instead of `scan_type`, `assessment` and `assessment_name` instead of
  `engagement` and `engagement_name`, `scan` and `scan_name` instead of `test` and `test_title`, `confirmed` and
  `is_fixed` instead of `verified` and `is_mitigated`, `create_missing` instead of `auto_create_context`, `bundle`
  instead of `finding_group`, and so on ([CI/CD pipelines](02-ci-cd.md#fields)). A 1.x name sent to `/api/v3/`
  answers 400 and names the v3 name.
* **Values**: assessment types `manual` and `pipeline` (were `Interactive` and `CI/CD`), assessment statuses
  `planned`, `in_progress`, `on_hold`, `done` and `cancelled`, the finding statuses `confirmed` and `fixed` (were
  `verified` and `mitigated`), and the permission `upload.scan` (was `import.scan`).
* **The 1.x API for scripts**: on after an upgrade from 1.x, off on a new installation (**Settings › System settings ›
  API**, **1.x API for scripts (/api/v2/)**). While it is off, a request to `/api/v2/` with an API token, and
  `POST /api/v2/api-token-auth/`, answer `410 Gone` with the code `legacy_api_off`. `/api/v2/health/` and incoming
  webhooks (`/api/v2/hooks/…`, also at `/api/v3/hooks/…`) always answer
  ([The 1.x API for scripts](03-api-tokens.md#the-1x-api-for-scripts)).
* **Accepted risks**: `POST …/findings/{id}/accept-risk/` answers 410, and a bulk change with `"risk_accept":
  "accept"` or the status `risk_accepted` is refused. Submit a risk acceptance with `POST /api/v3/risk-acceptances/`
  instead: it is created pending approval. Assets no longer have `simple_risk_acceptance`.
* **Findings export**: the CSV, JSON and Excel files of `GET /api/v3/findings/export/` use the columns `asset_name`,
  `organization_name`, `assessment_name`, `upload_format`, `sla_due_date`, `sla_days_left` and `remediation`;
  `GET /api/v2/findings/export/` keeps the 1.x columns.
* **Playbooks** (`/api/v3/rules/`): the node types and settings use the v3 names, for example the trigger
  `trigger.upload` and the run trigger `upload.completed` (were `trigger.import` and `import.completed`). An export is
  in the format `yaqiz-playbook/v1`; an import also takes `yaqiz-rule/v1` ([Playbooks](01-triage-rules.md)).
* **Webhooks**: outbound webhooks and generic-webhook issue trackers have `payload_format`, `2.0` or `1.x`. The 2.0
  format names the events `assessment_added`, `scan_created`, `assessment_closed` and `assessment_upcoming` (were
  `engagement_added`, `test_added`, `close_engagement` and `upcoming_engagement`)
  ([Notifications](../connectors/04-notifications.md#payload-format-new-in-200)).
* **Roles**: the built-in roles Reader, API_Importer and Writer are **Viewer**, **Uploader** and **Analyst**. A script
  that looks up a role by its name must use the new name, on `/api/v2/` too.
* **Other answers**: on `/api/v3/`, the audit log, finding history, the Statistics and Home counts, saved filters and
  custom Statistics widgets use the v3 names too; `/api/v2/` shows them as before.

The sections below name the `/api/v2/` paths and fields of their release. On `/api/v3/`, use the v3 names.

## New in 2.0.2

The calls that scripts use do not change in 2.0.2, so scripts and integrations need no changes. What a script or an
administrator may notice:

* **The API documentation page is configurable.** A new server setting, `YQ_API_DOCS`, chooses what `/api/v3/docs/`
  serves: `swagger` (the default) — Swagger UI with *Try it out*, which calls the live API as you; `redoc` — a
  read-only reference with no *Execute* button; or `off` — no documentation or schema page, just a short notice. It
  changes only the documentation page; the API and the web app are unaffected, and only people who are signed in can open
  the page, in every case. The administrator sets it in `.env` (`YQ_API_DOCS`); see
  [Server commands](../support/01-server-commands.md).
* **Accepted risks**: an approver can now accept or reject the findings of a pending risk acceptance one by one, also
  through the API: `POST /api/v3/risk-acceptances/{id}/accept-finding/` and `…/reject-finding/`. The queue hides
  rejected and revoked requests by default; the API still returns every state of a
  risk acceptance ([Accepted risks](../findings/04-risk-acceptances.md)).

## New in 2.0.1

The API itself does not change in 2.0.1, so scripts and integrations need no changes. Its built-in documentation is
clearer:

* **The documentation page opens again.** In 2.0.0 the built-in reference at `/api/v3/docs/` showed a blank page,
  because the page's content security policy blocked the script it loaded; it now loads that script from the server and
  opens under the same policy. Only people who are signed in can open it.
* **A clearer reference.** Each operation has a short summary (for example *Upload a scan report*, *Get the signed-in
  user*); operations that need explaining have a description that names the real request fields and the permission they
  need; and they are grouped under the same menu names the web app uses (Findings, Scope, Respond, …), each with a
  short description, in menu order. Internal and 1.x wording has been removed throughout.

## New in 1.1.30

The API does not change in 1.1.30: its paths, its field names and the values a script sends stay as they were. What a
script may notice:

* **Asset grade**: `grade` (A to F) and `grade_numeric` (the score from 0 to 100) are unchanged. The JSON of a
  report has the letter in `grade` again, not the score, as before 1.1.29.
* **Deleting findings**: deleting a scan (`DELETE /api/v2/tests/{id}/`), an assessment
  (`DELETE /api/v2/engagements/{id}/`), a finding (`DELETE /api/v2/findings/{id}/`) or several findings with
  `POST /api/v2/findings/bulk/` also removes the asset's links to the locations that no remaining finding of the asset
  reports. Links from the asset inventory, and locations added to an asset by hand (`POST /api/v2/locations/` with an
  `asset`), stay. The links that deletes before 1.1.30 left behind are listed by
  `docker compose exec api python manage.py prune_location_links`, and removed only with `--apply`
  ([Server commands](../support/01-server-commands.md)).

## New in 1.1.29

The API keeps its paths, its field names and the values a script sends in 1.1.29, so scripts, pipelines and connectors
keep working. The pages use the new words, such as assessment for `engagement`, scan for `test` and scanner for
`scan_type` ([Upgrading to 1.1.29](../upgrade-notes.md#upgrading-to-1129)). *(Corrected in 1.1.30)* Some values the
API sends back use the new words too; check scripts that compare them. What a script may notice:

* **Scanners**: each scanner has one name, such as `Trivy` or `Generic findings file`: answers carry it
  (`"scan_type": "Trivy"`), and `GET /api/v2/scan-types/` lists the new names. Uploads that send an earlier name,
  such as `scan_type=Trivy Scan`, still work ([CI/CD pipelines](02-ci-cd.md)).
* **Finding statuses**: a finding's `display_status` and its status history use the new words (`Open`, `Fixed`,
  `In review` …). `status_any` takes the new words, also `Confirmed`, and still takes the earlier ones.
* **Assessment statuses**: the statuses `Scheduled`, `Blocked` and `Waiting for Resource` are merged. The API still
  accepts them and stores `Not Started` (**Planned**) or `On Hold` (**On hold**).
* **Custom formats** (`/api/v2/universal-parsers/`): the scanner of a custom format is named "*name* (custom
  format)" instead of "Universal Parser - *name*". Uploads that send the earlier name keep working.

## New in 1.1.28

1.1.28 also brings the API changes of 1.1.27, which was not released on its own; they are marked as new in 1.1.28
too. What to do around the upgrade is in [Upgrading to 1.1.28](../upgrade-notes.md#upgrading-to-1128), and examples of
the calls in [API queries](../support/03-api-queries.md).

### Changes that need a script update

* **Ownership is only the owner team and the assignee.** Members of an asset or an organization no longer own its
  vulnerabilities. `owned_by=<user id>` matches the findings assigned to that person, and those owned by one of the
  person's teams while nobody is assigned; `owned_by_group=<team id>` matches the findings whose owner team it is, and
  those assigned to one of its members while no team owns them. The findings list, its counts and export, widget data
  (also grouped by `owner` or `owner_group`), Insights pages, report schedules, triage-rule scopes and My work
  (`team_queue_count`) count the same way. **A script that filters by owner or group gets fewer findings than
  before** ([Owners and members](../assets/04-owners-and-members.md)).
* **Routing runs in the background.** `POST /api/v2/owner-routing/apply/` answers **202** `{"queued": true}` instead
  of 200 `{"updated": …}`; read the result with `GET /api/v2/ownership/status/` (below). While routing is off it
  answers 400: `{"enabled": ["Routing is off. Turn it on first."]}`.
* **Home**: the `snapshot` item `unassigned` of `GET /api/v2/command-center/` is now `no_owner`, "Critical / High, no
  owner": open Critical and High findings with neither an owner team nor an assignee (its `link` uses
  `has_owner=false`). A finding with an owner team and nobody assigned is no longer counted there.
* **Handover answers 200.** Deleting a member, a user or a team with `?handover_user=<id>` or `?handover_group=<id>`
  answers 200 `{"handed_over": …, "not_handed_over": …}` instead of 204. Without a handover it still answers 204.
* **E-mail addresses**: the user details nested in other answers (assignees, members, note authors, risk acceptance
  owners and approvers, assessment owners in `lead`) leave out the `email` key unless the reader manages users or is
  that user. Read it with a default.
* **Routes to a role need an owner who can see the finding.** A route to the server, database or application owner
  gives a finding only to an owner who can see its asset; otherwise to the route's `fallback` team (for `database`
  without one, the team called **Database team**), if that team can see it, or to nobody. The finding then has no
  owner, and its `owner_source_label` says why, for example "No owner: nobody can take Database on Billing DB".
  Until 1.1.26 it kept the owner it had. The **Database** route to a team becomes a route to `database_owner` during
  the upgrade, with that team as its `fallback`
  ([Vulnerability routing](../administration/10-vulnerability-routing.md)).
* **Code and dependency scanner findings**: findings of SAST, SCA, secrets, IaC, code, dependency and container tools
  get the `category` `application`, even when they name a database, a web server or a network product. A script that
  selects `"category": "database"` no longer gets an SCA finding about a database driver. Operating-system advisories
  keep their category, and DAST findings stay `web`.
* **Owner objects of an asset** have more keys than in 1.1.24 (below): read them by name. A write of an owner role or
  the business owner without the `member.manage` permission answers 403 "Giving an owner role or the business owner
  needs the member.manage permission."

### New fields, filters and calls

* **Asset category**: each asset has `category`, `category_label` and `category_manual`. The keys are `windows_os`,
  `unix_os`, `application`, `software`, `web`, `database`, `network`, `tls_config` and `other`.
  `POST /api/v2/assets/`, `PATCH /api/v2/assets/{id}/` and `POST /api/v2/assets/bulk_update/` (in `changes`) take
  `category`: a key sets it by hand, `auto` works it out again from the asset type and the operating system. Sending
  the category the asset already has changes nothing. The asset list filters with `?category=database,web` and
  `?category_manual=true` and sorts with `o=category`; the findings list filters with `?asset_category=database`
  ([The asset category](../assets/01-introduction.md#the-asset-category-new-in-1128)).
* **Owners of an asset**: `server_owner`, `database_owner`, `application_owner` and `business_owner`, each `null` or
  `{kind, id, name, inherited_from, source, source_label, rule, connector, problem}`. `source` is `manual`, `rule` or
  `connector`, and `source_label` says it in words, for example "Set by rule Windows servers" or "Set by hand".
  `problem` (filled in the answer for one asset) says why the owner cannot serve, for example "Server team cannot see
  Payment Gateway". Writes: `database_owner_group` and `database_owner_user` as for the other roles, `business_owner`
  (a user id; it reads back as the object), `<owner>_source` (only `"manual"`, which keeps the current owner as set by
  hand) and `reset_owners` (a list of owners given back to the default owner rules). An owner who cannot see the asset
  is refused: "… has no access to …. Give them access first with Give access… on the asset list." `null` for a role
  makes it Nobody, set by hand. The list adds `owner_problem` and `owner_problems`; one asset adds `user_permissions`
  and `possible_duplicates` ([Owners and members](../assets/04-owners-and-members.md)).
* **Bulk owner changes**: `POST /api/v2/assets/bulk_update/` takes the same owner fields for up to 1,000 assets; a
  refusal changes nothing ("Nothing was changed: …"). `POST /api/v2/assets/owner-preview/` with `{"ids": […],
  "changes": {…}}` counts what the change would do to open vulnerabilities (`findings_new_owner`, `findings_cleared`,
  `findings_kept_manual`) and writes nothing. `POST /api/v2/assets/bulk_members/` takes `"remove": true` to remove
  access and `"dry_run": true` to count first (`assets`, `removed`, `findings_losing_owner`).
* **Asset filters**: `database_owner_group`, `database_owner_user`, `has_database_owner`, `business_owner`,
  `has_business_owner`, `owned_by`, `owned_by_group`, `missing_owner` (`server_owner`, `database_owner`,
  `application_owner`, `business_owner`), `owner_without_access`, `owner_set_to_nobody`, `missing` (`asset_type`,
  `operating_system`, `business_criticality`), `possible_duplicate` and `created_after` (a day or a date and time).
* **Finding filters**: `has_owner`, `owner_without_access`, `asset_business_owner`, and `none` for `owned_by` and
  `owned_by_group` (what no person, or no team, owns).
* **Default owner rules**: `/api/v2/owner-rules/` lists, creates, changes and deletes them (settings permission; a
  change also needs `member.manage` given globally). Each change queues their apply over every asset.
  `POST /api/v2/owner-rules/reorder/` takes `{"ids": […]}`, every rule once, and `POST /api/v2/owner-rules/preview/`
  counts what a draft, a deletion, an order or a switch would change (`assets`, `owners_changed`,
  `findings_affected`) before it is saved ([Default owners](../administration/11-default-owners.md)).
* **Vulnerability routing**: a route is `{"target", "group", "fallback"}`; `target` also takes `database_owner`.
  `fallback`, a team id, is the **If nobody can take it** team of a route to a role; `null` clears it, and leaving it
  out keeps it. `GET /api/v2/owner-routing/` adds `fallback`, `fallback_name`, `fallback_team` and `needs_fallback` to
  each route, and the preview adds `new_owner` and `cleared`.
* **Background owner updates**: `GET /api/v2/ownership/status/` answers `{"running", "last", "pending_assets"}`.
  `running` is `{kind, started_at, by}` or `null`; `last` is `{kind, finished_at, result, by}`, where `result` of a
  routing run is `{"updated", "cleared"}`. Poll it until `running` is `null`:

```bash
  curl -s -X POST -H "Authorization: Token $YAQIZ_API_TOKEN" "https://vm.example.com/api/v2/owner-routing/apply/"
  curl -s -H "Authorization: Token $YAQIZ_API_TOKEN" "https://vm.example.com/api/v2/ownership/status/"
```

* **Data quality**: `GET /api/v2/data-quality/` lists every check with its `count`, the list it opens and its
  `fixes`; `GET /api/v2/data-quality/summary/` answers `{"issues": …}`; `POST /api/v2/data-quality/fix/` with
  `{"check": "findings_without_owner", "fix": "routing"}` answers 202 and runs in the background (settings
  permission; the fix `rules` also needs `member.manage` given globally)
  ([Data quality](../assets/09-data-quality.md)).
* **What an access change does to owners**, read only: `GET …/impact/` on
  `/api/v2/assets/{id}/members/{member_id}/`, `/api/v2/organizations/{id}/members/{member_id}/` and
  `/api/v2/groups/{id}/members/{member_id}/`, and `/api/v2/users/{id}/impact/?action=deactivate|delete|role`,
  `/api/v2/groups/{id}/impact/?action=delete|role` and `/api/v2/roles/{id}/impact/?permissions=…`. Deactivating a
  user (`PATCH` with `"is_active": false`) and changing a global role take `handover_user` or `handover_group` in the
  body. A handover to both, or to the one losing access, is refused before anything changes.
* **Findings**: `POST /api/v2/findings/bulk/` takes `"only_unassigned": true`, which skips the findings someone is
  assigned to (reason "already taken"). My work (`GET /api/v2/my-work/`) adds `team_items` (up to 100) and
  `team_unclaimed_count`: what your teams own and nobody has taken yet.
* **Widget data**: findings group by `owner_source` and `asset_category`; assets by `category`, and by
  `server_owner`, `database_owner`, `application_owner` and `business_owner` (as `group_by` only, with a last row
  "No … set"). A count tile takes a `description` of up to 200 characters.
* **Permissions**: `GET /api/v2/organizations/{id}/` adds `user_permissions`, and `GET /api/v2/auth/me/` lists
  `member.manage` in `permission_scopes`.
* **Connectors**: the ManageEngine Endpoint Central option `owner_field_use` (`""` for information only, or
  `business_owner`; setting it needs `member.manage` given globally). Connector records have `owner_problem`, and
  `GET /api/v2/connectors/{id}/records/` takes `owner_problem=true`. Run statistics add `assets_created`,
  `assets_created_without_owner`, `records_unmapped` and `owner_values_not_applied`.
* **Dashboards**: `PATCH /api/v2/dashboards/{id}/` with `name` and `description` renames a dashboard, and a renamed
  built-in dashboard keeps its name. `DELETE` deletes your own dashboard for good; superusers can also delete a
  built-in one, for everyone. `GET /api/v2/dashboards/removed/` lists the deleted built-in dashboards and
  `POST /api/v2/dashboards/{id}/restore/` brings one back (superusers). Each dashboard has `starter_key`: `default`,
  `risk`, `end_of_life`, `endpoints`, `ownership`, `servers`, `software` or `applications` for a built-in one, empty
  for the others ([Dashboards](../reports/03-dashboards.md)).

## New in 1.1.26

* **Tokens from a script**: while Yaqiz is view only, `POST /api/v2/api-token-auth/` answers 403 with the code
  `license_read_only`, like `POST /api/v2/auth/api-token/` since 1.1.21. It is refused before the password is checked,
  and the user's token is kept; before, the call replaced it with a token that nothing could use
  ([Tokens from a script](03-api-tokens.md#tokens-from-a-script)).
* **Bundles** (`/api/v2/finding-groups/`): while **Bundles** (called **Finding groups** before 1.1.29) is off under
  **Settings › System settings**, `POST /api/v2/finding-groups/` and `PUT`, `PATCH` and
  `DELETE /api/v2/finding-groups/{id}/` answer 403: "Bundles are turned off. An administrator can turn them on under
  Settings › System settings." (in 1.1.26 to 1.1.28 it began "Finding groups are turned off."). `GET` still lists and
  reads the bundles. `POST /api/v2/findings/bulk/` with a `finding_group` (a bundle's id, `new:<name>` or `remove`)
  answers 400 with the same message under `finding_group` and changes nothing, not even the other fields of the
  request ([Bundles](../support/03-api-queries.md#finding-groups)).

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
  `application_owner_user` find them. 1.1.28 adds the database owner and the business owner (above)
  ([API queries](../support/03-api-queries.md)).
* **Vulnerability routing**: `GET` and `PUT /api/v2/owner-routing/`, `GET /api/v2/owner-routing/preview/` and
  `POST /api/v2/owner-routing/apply/` (which answers 202 and runs in the background since 1.1.28)
  ([API queries](../support/03-api-queries.md)).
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
* **Upstream connectors** (now **Connected tools**): `POST /api/v2/connectors/test/` tests the settings of a new
  connector and `POST /api/v2/connectors/{id}/test/` those of a saved one, without saving or importing anything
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
  only), and such an answer says `"overlap": true`: a finding owned by two groups counts in both rows. *(changed in
  1.1.28)* Only the owner team and the assignee own a finding ([New in 1.1.28](#new-in-1128)). `"totals": true`
  adds `totals` (`value`, `series`, and `rows` for a split chart), which count each record once. A split chart of
  findings answers `cell_links`, the findings-list link of each cell. The **Table** widget is the widget type `pivot`
  ([Widget data](../support/03-api-queries.md#widget-data)).

## New in 1.1.19

* **Findings**: `POST /api/v2/findings/` needs a `description`, and a `PATCH` cannot clear it: "Enter a description:
  say what the finding is and where it was found." `template`, the id of a write-up, updates that write-up's
  last used date. Required custom fields are required in `custom_fields`
  ([Add a finding by hand](../support/03-api-queries.md#add-a-finding-by-hand-changes-data)).
* **Bulk changes**: `POST /api/v2/findings/bulk/` answers `updated` and `skipped`, each skipped finding with its
  `reason`; a finding that was not changed is never counted as updated. A request that changes nothing is refused:
  "Choose at least one change."
* **Custom formats** (`/api/v2/universal-parsers/`): a custom format needs the `title`, `severity` and
  `description` mappings, as the wizard does.
* **Text values**: a NUL character in a JSON value is refused with "Must not contain control characters." instead of
  a server error.

## New in 1.1.18

* **Insights pages**: `/api/v2/insights-pages/` is the Insights menu (now **Statistics**), in its order. Everyone reads
  it; superusers add pages (`POST`), rename them or change their widgets (`PATCH`), and delete or remove them
  (`DELETE`). `POST /api/v2/insights-pages/{id}/restore/` restores a removed built-in page, and
  `POST /api/v2/insights-pages/reorder/` sets the order
  ([Changing the Statistics menu](../reports/02-insights.md#changing-the-statistics-menu)).

## New in 1.1.16

* **Endpoints as a spreadsheet**: `GET /api/v2/hierarchy/endpoints.csv/` downloads your endpoints in the columns of an
  endpoint upload; `?template=1` gives the empty template with example rows, and `?organization=` (organization ids)
  limits the export ([Endpoints](../assets/08-endpoints.md#from-a-script)).
* **Change plans**: each plan has a `kind`, `assets` or `endpoints`. Send `kind=endpoints` with the file to
  `POST /api/v2/hierarchy/plans/` for an endpoint upload, and filter the list with `?kind=endpoints`. The list refuses
  unknown query keys (400), as the other lists do.
* **Vulnerability explorer**: each row has `assets_active`, the assets with an open finding of the vulnerability, and
  the list sorts by it with `o=-assets_active`.
* **NVD feed files**: each row of `/api/v2/software/nvd-files/` has `source`, `upload` or `command`; `created_by` is
  empty for the files loaded with `import_nvd_files`
  ([Software check](../administration/09-software-check.md#from-a-script)).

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
* **Many assets uploads**: `unmatched_asset_type` (`server` or `endpoint`) with `unmatched=create`.

Examples of each call are in [API queries](../support/03-api-queries.md#software-inventory).

## Limits

An account may send 6,000 requests per minute by default; sign-in calls are limited to 20 per minute per address, and
*(new in 2.0.3)* calls to incoming webhooks to 120 per minute per address. A bulk change handles at most 5,000 findings
by `ids` and *(changed in 2.2.0)* up to 50,000 by `filters`, and an asset bulk change or owner preview at most 1,000
assets. The preview of an upload *(new in 2.1.0)* takes a report of at most 8 MB. The server administrator sets the
rates in `.env` (`YQ_API_RATE`, `YQ_LOGIN_RATE`, `YQ_WEBHOOK_RATE`); see
[Server commands](../support/01-server-commands.md).

## Related

* [API tokens](03-api-tokens.md)
* [CI/CD pipelines](02-ci-cd.md)
* [API queries](../support/03-api-queries.md): a call for every function
* [Filter queries](../support/02-filter-queries.md): every filter key
* [Troubleshooting](../support/05-troubleshooting.md)
