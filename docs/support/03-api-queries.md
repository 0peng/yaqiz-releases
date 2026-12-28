# 3. API queries

The REST API calls behind every function of Yaqiz, for administrators who script against Yaqiz and for the vendor's
support engineers. Written for **Yaqiz 2.2.6** and its API `/api/v3/`; what each release added or changed is marked
with its version, such as *(new in 1.1.24)* or *(1.1.21)*. Each call shows what it is for, the method and path, the
permission it needs, its main parameters, a `curl` command and a trimmed example answer. Every call on this page was run
against a 1.1.11 server, and the calls that 1.1.12 changed were run again against 1.1.12. The calls new or changed in
1.1.13 (marked *(new in 1.1.13)*) were checked against the 1.1.13 code; their example answers show the fields that code
returns. The calls new or changed in 1.1.14 (marked *(new in 1.1.14)*) were run against a 1.1.14 test installation
filled with fictional data (the servers srv01.example.com to srv06.example.com and the applications on srv01). The calls
new or changed in 1.1.15 (marked *(new in 1.1.15)*: asset types, endpoints, the software inventory and the Software
check) were run against a 1.1.15 test installation with fictional endpoints (laptop-017.example.com to
laptop-071.example.com and two desktops of Internal IT) and fictional software; ids differ from the earlier examples.
The calls new or changed in 1.1.16 (marked *(new in 1.1.16)*: endpoint uploads, the `kind` of change plans,
`assets_active` and the `source` of NVD feed files) were run against a 1.1.16 test installation with other fictional
endpoints (laptop-101.example.com, laptop-142.example.com to laptop-146.example.com, desktop-201.example.com and
desktop-202.example.com) and fictional CVEs (CVE-2099-1001 to CVE-2099-1007). The calls new or changed in 1.1.24 (marked
*(new in 1.1.24)*: vulnerability routing, the owner roles of assets, the owner team and end of life of findings) were
run against a 1.1.24 test installation with the fictional assets srv01.example.com, Payroll API, db01.example.com and
srv02.example.com, the groups Server team (id 1) and Database team (id 2) and the user app.owner (id 2). The other calls
and fields new or changed from 1.1.18 to 1.1.26 (the Insights menu, finding descriptions, the default SLA configuration
and risk model, widget tables and owner groupings, short menus, people accounts, view only and the Installation ID, the
Home period and Snapshot, a license that names no installation, a token for a script while view only, the Bundles
switch) were checked against the code of those versions; their example answers show the fields that code returns. The
calls new or changed in 1.1.28 (marked *(new in 1.1.28)* or *(changed in 1.1.28)*; they include the asset category and
the renaming, deleting and restoring of dashboards, which 1.1.28 is the first release to ship) were checked against the
1.1.28 code in the same way. What a script that worked with 1.1.26 must change is summed up in
[Upgrading to 1.1.28](../upgrade-notes.md#upgrading-to-1128). The example answers show the words of 1.1.29 (statuses,
scanner names, messages and addresses), checked against the 1.1.29 code. What 1.1.30 changed (marked *(1.1.30)*: the
asset grade A to F, the locations that deleting findings removes, the messages that name settings pages) was checked
against the 1.1.30 code. *(2.0.0)* Every call on this page was moved to `/api/v3/`, with its names, and checked against
the 2.0.0 code; the 1.x names that changed are listed in [Upgrading to 2.0.0](../upgrade-notes.md#upgrading-to-200).
What 2.0.2 to 2.2.3 added or changed (marked with its version, for example *(new in 2.2.0)*) was checked against the
code of 2.2.1, 2.2.2 and 2.2.3; the new calls that only read were also run against a 2.2.1 installation filled with
fictional data. What 2.2.5 added was checked against its code, and the new call was run against an installation filled
with fictional data.

**Words in 2.0.0.** *(2.0.0)* `/api/v3/` uses the words of the screens: its paths, field names, parameters and values
say assessment, scan, scanner, upload, bundle, write-up, custom format, risk model, confirmed and fixed. (From 1.1.29
to 1.1.30 the screens used these words and the API kept its own.) This page names a field by its API name and the
screen's name next to it where that helps:

| API name | On screen |
|---|---|
| `assessment`, `/assessments/` | assessment (**Scope › Assessments**) |
| `scan`, `/scans/` | scan (**Scope › Scans**) |
| `scanner`, `/scanners/`, `upload_format` | scanner (**Settings › Lists & fields › Scanners**) |
| `/upload/`, `/upload/update/`, `/scan-uploads/` | **Upload scan**, **Update scan**, upload history |
| `bundle`, `/bundles/` | bundle (**Findings › Bundles**) |
| `/write-ups/` | write-up (**Findings › Write-ups**) |
| `/custom-formats/` | custom format (**Intake › Custom formats**) |
| `risk_model`, `/risk-models/` | risk model |
| `note_type`, `/note-types/` | comment type |
| `active`, `confirmed`, `is_fixed`, `remediation` | open, confirmed, fixed, how to fix |
| `grade`, `grade_numeric` | grade (`A` to `F`, **Grade**), its score (0 to 100, shown when you point at the grade); *(1.1.30)* 1.1.29 showed the score as health |

Some values that the API answers read in the words of the screens since 1.1.29: `display_status` and the status
history (`Open`, `Fixed`, `In review`, `False positive` …), the scanner names (`"upload_format": "Trivy"`), the messages
of refusals and alerts, and the addresses in `url` and `link` fields (`/assessments/23`, `/scans/51`). A script that
compares these values must use the new ones. The scanner filters and the upload calls take the earlier scanner names
too. The sections below say where; the screens renamed in 1.1.29 are listed in
[Upgrading to 1.1.29](../upgrade-notes.md#upgrading-to-1129).

**The 1.x API for scripts (`/api/v2/`).** *(2.0.0)* `/api/v2/` is the API of Yaqiz 1.x, with the 1.x names, kept for
scripts written for 1.x. It is on for installations upgraded from 1.x and off for new installations: the switch is
**1.x API for scripts (/api/v2/)** under **Settings › System settings › API** (`legacy_api` in `GET /settings/`,
section 14). While it is off, every `/api/v2/` request with an API token, and `POST /api/v2/api-token-auth/`, answers
`410 Gone` with the code `legacy_api_off`; the web interface, `/api/v2/health/` and incoming webhooks
(`/api/v2/hooks/…`) always answer. **Settings › System status** shows how many script calls `/api/v2/` answered in the
last 30 days and who called last. Move each script to `/api/v3/` with the names of this page, then turn the switch off.
A 1.x name sent to `/api/v3/` answers 400 with the name to use, for example
`{"engagement_name": ["Not a v3 field: use assessment_name."]}`.

**Owners in 1.1.28.** *(changed in 1.1.28)* Giving someone a role on an asset or an organization (a member, also with
the **Owner** role) gives them **access**: they can see the asset and work on it. It no longer makes them the owner of
its vulnerabilities. A vulnerability is owned by its owner team and its assignee, nobody else. An asset has three owner
roles (`server_owner`, `database_owner`, `application_owner`, each a team or a person) and one `business_owner` (a
person who is accountable for the asset; it is never routed and never inherited). Each owner records where it came
from (`<owner>_source`: a default owner rule, a connector or by hand). The calls of this page that read, filter or
change owners say so where they are described; the concepts are in
[Owners and members of an asset](../assets/04-owners-and-members.md).

**Conventions.** Paths are relative to the base URL, `https://yaqiz.example.com/api/v3/`: `GET /findings/` means
`GET https://yaqiz.example.com/api/v3/findings/`. Every path ends with `/`. Calls marked **changes data** create,
change or delete something; try them on a test installation first, or take a backup (`./deploy/backup.sh`). The
example answers are trimmed to the useful fields, and the names in them (organizations, assets, people) are fictional.
Names in **bold** are the names on screen. The full, generated list of every endpoint and field is in the web
interface: the book icon in the top bar opens it (`/api/v3/docs/`; the schema itself is `GET /schema/`).

**The commands** use two shell variables and a certificate file, set up in section 1. Each code block is one command
that can be copied as it is. They need `curl`; add `| python3 -m json.tool` to a command to indent its JSON answer.

---

## 1. Before you start

### The base URL and your shell variables

Set the base URL once per shell. Use the address users type in the browser (`YQ_SITE_URL` in `.env`), followed by
`/api/v3`:

```bash
export YQ=https://yaqiz.example.com/api/v3
```

Then read your token (next sections) into `TOKEN` without leaving it in the shell history:

```bash
read -r -s -p "Yaqiz API token: " TOKEN; export TOKEN; echo
```

### Trust the server's certificate

With a certificate from a public or internal CA that your workstation already trusts, nothing is needed: leave out
`--cacert tls.crt` from the commands. With the self-signed certificate of an evaluation or internal installation
(`./deploy/install.sh --tls self-signed`), copy the certificate from the server, `deploy/certs/tls.crt` in the
installation folder (`/opt/yaqiz` by default), to the folder you run the commands in:

```bash
scp root@yaqiz.example.com:/opt/yaqiz/deploy/certs/tls.crt .
```

Every command on this page passes it with `--cacert tls.crt`. The host name in `$YQ` must be one the certificate was
made for (`openssl x509 -in tls.crt -noout -subject -ext subjectAltName` shows them). Do not switch the check off with
`-k` / `--insecure`: the token would be sent to whoever answers. Check the connection with the health check, which
needs no token:

`GET /health/` · no permission (no token needed)

```bash
curl -s --cacert tls.crt "$YQ/health/"
```

```json
{"status": "ok", "time": "2026-11-30T09:12:44.120391+00:00"}
```

### Health checks

*(new in 2.2.0)* Two more addresses tell a container platform, a load balancer or a monitoring system how the server is.
`/health/` stays as it is.

* `GET /liveness/` answers 200 while the program answers requests. It checks nothing else, so a short database outage
  does not restart the program.
* `GET /readiness/` answers 200 while the program can also reach the database and the job queue, and 503 with
  `"status": "error"` when it cannot; `checks` says which of the two failed.

`GET /liveness/` and `GET /readiness/` · no permission (no token needed)

```bash
curl -s --cacert tls.crt "$YQ/readiness/"
```

```json
{
  "status": "ok",
  "checks": {
    "database": {"status": "ok", "detail": "reachable"},
    "broker": {"status": "ok", "detail": "reachable"},
    "worker": {"status": "ok", "last_heartbeat": "2026-12-24T09:11:40.204518+00:00"}
  },
  "time": "2026-12-24T09:12:02.118204+00:00"
}
```

`broker` is the job queue. `worker` is information only: `ok`, `stale` (no recent sign of life) or `unknown`. A stopped
background worker does not make the answer 503; **Settings › System status** reports it. The Helm chart uses both
addresses.

### Get a token

Every call except the health checks and the sign-in calls needs a token, sent in the `Authorization` header as
`Token <token>`. A token carries all of its user's permissions: treat it like a password, and store it in your CI
system's secrets. Since 1.1.10 Yaqiz keeps only a fingerprint of each token, so a token is shown **once**, in the answer
that creates it, and can never be displayed again. Each account has at most one token: creating a new one replaces the
old one, which stops working at once.

There are three ways to get one:

| Who | Where | Expiry |
|---|---|---|
| You, for your own scripts | **Profile › API token** (also **API token** in the user menu): **Create token**, then copy it | 30, 90, 180 or 365 days, or never (you choose) |
| You, from a script | `POST /auth/token/` with your user name and password (below) | never |
| A service user (CI/CD) | **Settings › Users** › the service user › **Create token**, or `POST /users/{id}/api-token/` (section 13) | 30, 90, 180 or 365 days, or never |

On the server, `docker compose exec api python manage.py drf_create_token [-r] [--expires-in-days 90] <username>` does
the same (see [1. Server commands](01-server-commands.md)).

#### Create a token with your user name and password (**changes data**)

`POST /auth/token/` · any active account that may sign in with a password · no token needed

Every call creates a **new** token and the previous token of the account stops working, so a pipeline must not call it
on each run: create the token once and store it. Accounts that sign in through LDAP use their directory password. The
password is read from standard input here, so it does not appear in the shell history or the process list:

| Field | Meaning |
|---|---|
| `username`, `password` | the account's credentials |
| `code` | the current 6-digit authenticator code, required when the account uses two-step verification |

```bash
read -r -s -p "Password: " YQ_PASSWORD; echo
```

```bash
printf '%s' "$YQ_PASSWORD" | curl -s --cacert tls.crt "$YQ/auth/token/" --data-urlencode "username=alice" --data-urlencode "password@-"
```

```json
{"token": "3f9c1e0b0000000000000000000000example000"}
```

Refusals: 400 `Invalid credentials.`; 400 `This account uses MFA: send the current authenticator code as 'code'.`;
403 `MFA is required: sign in to the web UI once to enroll, then request a token with 'code'.` (two-step verification
is enforced and the account has not enrolled yet); 403 `Password sign-in is disabled.` (single sign-on only, see
**Settings › System settings**); 429 after too many failed attempts (see "Rate limits" below). Single sign-on accounts
(OIDC and, *(2.1.0)*, SAML) have no password: they create their token under **Profile › API token**. *(1.1.26)* While
Yaqiz is view only, without a valid license, the call answers 403 with the code `license_read_only` before the password
is checked, and the account's token is kept; it works again once a license is installed. Before 1.1.26 the call replaced
the token with a new one that nothing could use. *(2.0.0)* The 1.x address of this call, `POST /api/v2/api-token-auth/`,
answers `410 Gone` (`legacy_api_off`) while the 1.x API for scripts is off.

A token cannot create a token for its own account: `POST /auth/api-token/` (the **Create token** button) needs a
sign-in in the web interface and answers 403 to a token (`An API token cannot create a token for its own account …`).
*(2.0.0)* `/auth/api-token/` is a call of the web interface: it answers on `/api/v3/` but is not listed in
`/api/v3/docs/`.

#### Look at your token

What Yaqiz knows about your current token: never the token itself.

`GET /auth/api-token/` · any signed-in user

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/auth/api-token/"
```

```json
{
  "exists": true,
  "prefix": "3f9c1e0b",
  "created": "2026-11-30T09:14:02.551203Z",
  "last_used_at": "2026-11-30T09:20:11.004312Z",
  "expires_at": null,
  "expired": false
}
```

`prefix` is the token's first eight characters, as shown under **Profile › API token**; `last_used_at` is updated at
most once a minute.

#### Revoke your token (**changes data**)

Deletes the token the request is sent with: it stops working at once. Use it when a token may have leaked.

`DELETE /auth/api-token/` · any signed-in user

```bash
curl -s --cacert tls.crt -X DELETE -H "Authorization: Token $TOKEN" "$YQ/auth/api-token/" -o /dev/null -w "%{http_code}\n"
```

```text
204
```

To rotate a token: create the new one (**Replace token** under **Profile › API token**, or `POST /auth/token/`),
store it where the old one was used, then check that the old one answers 401.

*(changed in 2.0.3)* When people change their own password under **Profile**, their token is revoked too: a script that
uses it gets 401 `Invalid token.` until it has a new one. A password that an administrator sets for somebody does not
revoke that person's token; `DELETE /users/{id}/api-token/` does (section 13).

### The request format

* Send the token in every request: `-H "Authorization: Token $TOKEN"`. Requests with a token need no CSRF token or
  cookie.
* Bodies are JSON (`-H "Content-Type: application/json" -d '{…}'`), except uploads (reports, attachments,
  spreadsheets), which are `multipart/form-data` (`-F "file=@report.json" -F "field=value"`).
* `PATCH` changes only the fields you send; `PUT` replaces the object and needs every required field: use `PATCH`.
* Dates are `YYYY-MM-DD`, times ISO 8601 in UTC (`2026-11-30T09:14:02Z`). Yes/no values are `true` or `false`.
* Text search uses `q` (`search` also works) and sorting uses `o` (`ordering` also works); a `-` in front sorts in
  descending order: `?q=payment&o=-created`.
* Every value is checked: an unknown filter value, a malformed id or date is a 400 that names the parameter, never a
  filter that is silently dropped. Since 1.1.13 the lists also refuse a parameter they do not know (below).
* *(new in 2.2.0)* Every answer has an `X-Request-ID` header, the id of the request. Send your own with
  `-H "X-Request-ID: nightly-import-42"` (at most 64 letters, digits, `.`, `_` and `-`; other characters are left out)
  and the answer repeats it. When the server writes its logs as JSON (`YQ_LOG_FORMAT=json`), every log line of the
  request has the same id, so you can find what a call did.

### Paging

Lists are paged with `limit` and `offset`: 25 rows by default, at most 1,000 per request. The answer holds the total
`count` and the URLs of the `next` and `previous` pages (`null` at the ends):

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/assets/?limit=2&offset=0"
```

```json
{
  "count": 14,
  "next": "https://yaqiz.example.com/api/v3/assets/?limit=2&offset=2",
  "previous": null,
  "results": [
    {"id": 10, "name": "Analytics Warehouse", "organization": 3, "organization_name": "Data Platform"},
    {"id": 14, "name": "Build Infrastructure", "organization": 4, "organization_name": "Internal IT"}
  ]
}
```

Short configuration lists answer a plain JSON list without paging: roles, environments, SLA policies
(`/sla-policies/`), risk models (`/risk-models/`), optional features (`/feature-flags/`), dashboards, comment types
(`/note-types/`), notification rules, platforms, lifecycles, origins,
regulations, custom fields, duplicate groups (`/dedupe-pools/`), the end-of-support list, *(2.1.0)* SSO group mappings
(`/sso-group-mappings/`), the retests of a finding and *(2.2.0)* saved views (`/saved-views/`). A few computed lists are
not paged either and are capped: components (2,000 rows), root causes (1,000), an asset's components (1,000), the
findings export (50,000 findings).

### Errors

| Status | Meaning | Answer (examples) |
|---|---|---|
| 400 | A value is missing or not acceptable | `{"severity": ["Unknown value 'Severe'. Use one of: Critical, High, Medium, Low, Info."]}` (a field) or `{"detail": "…"}` (no field) |
| 401 | No token, or the token is not valid | `Authentication credentials were not provided.`, `Invalid token.` (wrong, replaced or revoked), `Token expired.`, `User inactive or deleted.` |
| 403 | Signed in, but not allowed | `{"detail": "You do not have permission to perform this action."}` or a message naming the permission; see below |
| 404 | Not found, **or** you may not see it | `{"detail": "Not found, or you do not have access to it."}` |
| 405 | The path does not take this method | `{"detail": "Method \"DELETE\" not allowed."}` |
| 410 | *(2.0.0)* A call that no longer exists | `{"detail": "…", "code": "legacy_api_off"}` (`/api/v2/` while the 1.x API for scripts is off), `POST /findings/{id}/accept-risk/` (section 6) |
| 429 | Too many requests or failed sign-ins, *(2.0.3)* or calls of an incoming webhook | `{"detail": "Request was throttled. Expected available in 42 seconds."}` |
| 503 | *(2.2.0)* `GET /readiness/` only: the database or the job queue cannot be reached | `{"status": "error", "checks": {…}, "time": "…"}` |

A refusal that names no field answers `{"detail": "…"}`, like every other error. In 1.1.11 and earlier some answered a
bare list (`["…"]`): status changes, deleting yourself, bulk edit and merge, and deleting a scanner, environment, SLA
configuration or role that is in use. *(2.0.0)* A 1.x name sent to `/api/v3/`, in a body or a query string, answers 400
with the v3 name to use: `{"engagement_name": ["Not a v3 field: use assessment_name."]}`, and for a 1.x value
`{"status_any": ["Not a v3 value: use confirmed instead of Verified."]}`.

Objects of other organizations answer 404 exactly like objects that do not exist, so a 404 for an id that exists
usually means the account lacks the view permission on its asset (check section 2). Three 403 answers carry a `code`:
`license_read_only` (the license expired, is missing, is for another installation, *(1.1.25)* names no installation or
cannot be verified: Yaqiz is view only, every request with an API token is refused and, *(1.1.26)*, so is
`POST /auth/token/`; see **Settings › License**), `read_only_mode` (a superuser switched on read-only mode for
maintenance in **Settings › System settings**) and `license_limit` (the license allows no more assets or users).

### Unknown query parameters

*(new in 1.1.13)* A list answers 400 to a query parameter that is neither one of its filter keys nor a parameter it
reads, and names it, instead of answering an unfiltered list:

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/findings/?severty=Critical"
```

```json
{"severty": ["Unknown filter. Use the filter keys of findings."]}
```

This covers the findings list, `/findings/counts/`, `/findings/export/`, `/vulnerability-explorer/` and `/components/`
(the finding keys), `/assets/`, `/assessments/` and `/scans/` ("Use the filter keys of assets.",
"… of assessments.", "… of scans."; before 1.1.29 "… of engagements." and "… of tests."), and *(new in 1.1.16)*
`/change-plans/` ("… of change plans."). Besides the filter keys, every one of them accepts `limit`, `offset`, `o`
(or `ordering`), `q` (or `search`), `format` (`json`; *(2.0.0)* `/api/v3/` answers JSON only, so the browsable API,
`api`, is not offered), and `page` and `page_size`, which are accepted and not used. The export also reads
`format_type` (or `export_format`). The keys of each list are in [2. Filter queries](02-filter-queries.md). Other
lists, such as `/locations/` or `/scan-uploads/`, do not refuse unknown parameters.

Scripts that worked with 1.1.12 can now get this 400. Typical causes:

* a misspelling or the wrong letter case: `severty=`, `Severity=`;
* parameter names of other products: `cve` (use `vulnerability_id`), `tag` (use `tags`), `test__engagement__product`
  (use `asset`), `prefetch`, `related_fields`;
* cache-busting parameters, such as `_=1700000000`;
* keys that only the web pages use in their addresses: `tab`, `view` and `bc`. The web interface strips them before it
  calls the API; a script that copies a page address must leave them out.

Correct or remove the parameter. Dashboards, reports, schedules and `POST /findings/bulk/` with `filters` have refused
unknown keys since 1.1.12.

### Rate limits

| Limit | Default | Setting in `.env` |
|---|---|---|
| Requests per account | 6,000 per minute | `YQ_API_RATE` |
| Sign-in calls (`/auth/login/`, `/auth/token/`, two-step codes) per client address | 20 per minute | `YQ_LOGIN_RATE` |
| Failed sign-ins before an account is locked for one client address | 10, locked for 15 minutes | `YQ_LOGIN_LOCKOUT_ATTEMPTS`, `YQ_LOGIN_LOCKOUT_SECONDS` |
| Failed sign-ins from all addresses before the account is locked for everyone (browsers that signed in before keep working) | 50 | `YQ_LOGIN_LOCKOUT_ACCOUNT_ATTEMPTS` |
| Test emails and, *(2.2.5)*, test messages (section 14), together | 10 per hour | |
| Calls of incoming webhooks (`/hooks/…`, section 12) per client address *(2.0.3)* | 120 per minute | `YQ_WEBHOOK_RATE` |

A throttled request answers 429 with a `Retry-After` header (seconds). A locked account answers 429 to sign-in calls
(`Too many failed sign-in attempts for this account from your address. Wait a few minutes and try again.`) until the
lock ends. *(2.0.3)* Wrong current passwords when people change their password, and wrong codes when they manage
two-step verification, count as failed sign-ins too. *(2.0.0)* **Unlock** on the user's page under **Settings › Users**,
or `POST /users/{id}/unlock/` (section 13), lifts it, for every address at once; on the server,
`docker compose exec api python manage.py unlock_account <username>` does the same. The current values are shown under
**Settings › System settings** (`sign_in_protection` in section 14).

---

## 2. Who am I and what may I do

### Your account and permissions

Who the token belongs to, the global permissions, the feature flags and the actions the web interface offers you.
Start here when a script gets 403 or 404.

`GET /auth/me/` · any signed-in user

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/auth/me/"
```

```json
{
  "user": {"id": 1, "username": "alice", "email": "alice@example.com", "is_superuser": true, "is_service_user": false,
           "global_role": null, "global_role_name": null, "groups": [], "mfa_enabled": false, "auth_source": "local"},
  "is_superuser": true,
  "global_permissions": ["asset.add", "asset.configure", "asset.delete", "asset.edit", "asset.export", "asset.view"],
  "feature_flags": {"connectors": true, "risk_acceptances_v2": true, "rules_engine": true},
  "any_permissions": {"finding.edit": true, "finding.triage": true, "upload.scan": true, "member.manage": true},
  "license": null,
  "version": "2.2.3"
}
```

`global_permissions` are the permissions held everywhere (through a global role, yours or a group's). Most people get
their access from memberships on organizations and assets instead: `any_permissions` says whether you hold a permission
on at least one asset. `auth_source` is `local`, `ldap`, `oidc` or, *(2.1.0)*, `saml`. `license` is `null` while the
license is valid. *(1.1.21)* `short_menu` is `true` when every role of the user has **Short menu**, and
`any_permissions` lists every data and special permission. *(2.0.0)* The permission codes are the v3 codes
(`upload.scan`, `assessment.view`, `scan.add`, `bundle.edit` …; `/api/v2/` keeps `import.scan`, `engagement.view` …).
`risk_acceptances_v2` (approval of accepted risks) is always `true`: every accepted risk goes to an approver, and
**Settings › Optional features** no longer lists it.

`permission_scopes` says where you hold `asset.add`, `asset.edit`, `asset.configure` and, *(new in 1.1.28)*,
`member.manage`: `null` when you hold it everywhere (a global role, or a superuser), otherwise the organizations and the
assets whose memberships give it. `member.manage` decides who may give access and choose the owners of an asset:

```json
"permission_scopes": {"asset.add": {"organizations": [2], "assets": []}, "asset.edit": {"organizations": [2], "assets": [15]},
                      "asset.configure": {"organizations": [], "assets": []}, "member.manage": {"organizations": [2], "assets": []}}
```

*(changed in 1.1.28)* The user details that records carry (`assignee_detail` of a finding, `user_detail` of a member,
`author_detail` of a note, `owner_detail` of a risk acceptance, the contacts of an asset, the `lead_detail` of an
assessment (its **Owner**) …) leave out `email` unless you hold `config.users` (Manage users) or the details are your
own. A script that read the email address of an assignee from a finding must read it with an account that manages users.

### Where an account's access comes from

The roles an account holds and where they come from: global role, organizations and assets, directly or through a
group (**Profile › Your permissions**, and the permission audit on a user's page).

`GET /users/{id}/permissions/` · your own account; for other accounts `config.users` (Manage users)

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/users/3/permissions/"
```

```json
{
  "global_role": null,
  "global_permissions": [],
  "is_superuser": false,
  "organizations": [
    {"id": 1, "name": "Payments Platform", "role": "Maintainer", "via_group": "AppSec Team"},
    {"id": 3, "name": "Data Platform", "role": "Maintainer", "via_group": "AppSec Team"}
  ],
  "assets": [],
  "visible_asset_count": 14
}
```

Your own id is `user.id` in `GET /auth/me/`. To find another account's id, see "List users" in section 13.

### The permission names

Every permission a role can hold, with the special and configuration permissions explained.

`GET /roles/catalog/` · any signed-in user

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/roles/catalog/"
```

```json
{
  "objects": ["organization", "asset", "assessment", "scan", "finding", "bundle", "risk_acceptance", "location", "note"],
  "actions": ["view", "add", "edit", "delete"],
  "object_labels": {"assessment": "Assessments", "scan": "Scans", "finding": "Findings", "bundle": "Bundles"},
  "special": {"upload.scan": "Upload scans and update scans", "finding.triage": "Change finding status (close, reopen, false positive, out of scope, remove risk acceptance, confirm, duplicates, reviews)"},
  "configuration": {"config.users": "Manage users", "config.audit": "View audit logs"}
}
```

Object permissions (`finding.view`, `asset.edit`, …) count where the role is held: on an organization (all its assets),
on one asset, or everywhere as a global role. Configuration permissions (`config.…`) only count in a global role.
Superusers hold everything. *(1.1.29)* `object_labels` gives the name each object has on screen (**Roles** lists the
permissions by it). *(2.0.0)* On `/api/v3/` the permission names use the v3 words: `assessment.view`, `scan.add`,
`bundle.edit`, `upload.scan`, `config.scanners` and `config.risk_models` (on `/api/v2/`: `engagement.view`, `test.add`,
`finding_group.edit`, `import.scan`, `config.test_types` and `config.engines`). Roles, users' permissions and
`GET /auth/me/` answer and take them so. *(2.2.2)* The permissions of `risk_acceptance` also hold for controls (section
7).

---

## 3. Organizations, assets and the hierarchy

### List organizations

The organizations you can see, with their asset and open finding counts (**Scope › Organizations**).

`GET /organizations/` · `organization.view` (lists only the organizations you can see)

| Parameter | Meaning |
|---|---|
| `q` | text in the name or description |
| `org_type` | `team`, `business_application`, `compliance_scope`, `portfolio` or `custom` |
| `is_critical`, `is_key` | `true` / `false` |
| `o` | `name`, `created`, `open_findings`, `asset_count` (prefix `-` for descending) |

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/organizations/?o=-open_findings"
```

```json
{
  "count": 4,
  "next": null,
  "previous": null,
  "results": [
    {"id": 1, "name": "Payments Platform", "org_type": "custom", "is_critical": false, "tags": [], "asset_count": 4,
     "total_findings": 254, "open_findings": 67, "remediated_findings": 178, "critical_findings": 17, "high_findings": 21},
    {"id": 2, "name": "Retail", "org_type": "custom", "is_critical": false, "tags": [], "asset_count": 5,
     "total_findings": 231, "open_findings": 64, "remediated_findings": 160, "critical_findings": 18, "high_findings": 23}
  ]
}
```

`GET /organizations/{id}/` returns one organization in the same form. Findings are counted over the assets you can see.
*(new in 2.1.0)* `total_findings` counts every finding, whatever its status, and `remediated_findings` the fixed ones
(not the false positives and those out of scope): **Total findings** and **Remediated** on the organization's page.
`critical_findings` and `high_findings` count open findings. *(new in 1.1.28)* It also has `user_permissions`:
`["member.manage"]` when you may give access on the organization and choose the owners of its assets, else `[]` (always
`[]` in the list, and while Yaqiz is view only).

### Create an organization (**changes data**)

`POST /organizations/` · `organization.add` held as a **global** permission (a global Maintainer or Owner role, or a
superuser); an organization role does not allow it

| Field | Meaning |
|---|---|
| `name` | required, unique |
| `description`, `org_type`, `is_critical`, `is_key`, `tags` | optional |

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/organizations/" -d '{"name": "Customer Support", "description": "Contact centre and ticketing systems", "org_type": "team"}'
```

```json
{"id": 5, "name": "Customer Support", "description": "Contact centre and ticketing systems", "org_type": "team",
 "is_critical": false, "is_key": false, "tags": [], "created": "2026-11-30T09:31:15.402118Z"}
```

### Change an organization (**changes data**)

`PATCH /organizations/{id}/` · `organization.edit` on the organization (Owner)

```bash
curl -s --cacert tls.crt -X PATCH -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/organizations/5/" -d '{"is_critical": true, "tags": ["customer-facing"]}'
```

```json
{"id": 5, "name": "Customer Support", "is_critical": true, "tags": ["customer-facing"]}
```

### Members of an organization

Who holds which role on an organization (the **Members** tab). A role on an organization covers all its assets.
*(changed in 1.1.28)* A role is access: the members do not own the vulnerabilities of the assets. Since 1.1.28 the
`user_detail` of a member has no `email` unless you manage users.

`GET /organizations/{id}/members/` · `organization.view`

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/organizations/2/members/"
```

```json
[
  {"id": 7, "organization": 2, "user": null, "user_detail": null, "group": 1, "group_name": "AppSec Team", "role": 3,
   "role_name": "Analyst"},
  {"id": 8, "organization": 2, "user": 3, "user_detail": {"id": 3, "username": "carol", "display_name": "Carol Diaz (carol)"},
   "group": null, "group_name": null, "role": 4, "role_name": "Maintainer"}
]
```

### Add a member to an organization (**changes data**)

`POST /organizations/{id}/members/` · `member.manage` on the organization (`member.manage_owner` to give an owner
role); you can only give a role whose permissions you hold there

| Field | Meaning |
|---|---|
| `user` or `group` | the id of one person or one group (section 13 lists them) |
| `role` | the role id: `GET /roles/` (built in: 1 Viewer, 2 Uploader, 3 Analyst, 4 Maintainer, 5 Owner) |

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/organizations/5/members/" -d '{"user": 2, "role": 4}'
```

```json
{"id": 9, "organization": 5, "user": 2, "user_detail": {"id": 2, "username": "bob"}, "group": null, "group_name": null,
 "role": 4, "role_name": "Maintainer"}
```

The role ids of your installation may differ: check them with `GET /roles/` (section 13).

### Remove a member from an organization (**changes data**)

`DELETE /organizations/{id}/members/{member id}/` · `member.manage` on the organization; the member id is the `id` of
the membership in the list above, not the user id

```bash
curl -s --cacert tls.crt -X DELETE -H "Authorization: Token $TOKEN" "$YQ/organizations/5/members/9/" -o /dev/null -w "%{http_code}\n"
```

```text
204
```

*(new in 1.1.28)* When the person or team loses access, Yaqiz checks the owners of the assets they can no longer see.
An open vulnerability they own there loses them as its assignee or owner team (with a note on it) and is routed again.
An owner role they hold that was set by hand or by a connector stays, shown as an owner problem, until someone chooses
another owner; one set by a default owner rule moves to the next rule that fits, or is cleared. Look first, then remove
with a handover if someone should take over.

#### What removing a member would change *(new in 1.1.28)*

The preview of **Remove member** (the dialog lists the owner roles and the vulnerabilities that move). It writes
nothing and counts only what you can see.

`GET /organizations/{id}/members/{member id}/impact/` · `member.manage` on the organization (404 for a membership of
another organization)

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/organizations/2/members/8/impact/"
```

```json
{
  "subject": {"kind": "person", "id": 3, "name": "carol"},
  "roles": [
    {"asset": {"id": 21, "name": "db01.example.com"}, "role": "database_owner", "role_label": "Database owner",
     "outcome": "stays", "to": null, "findings_go_to": {"kind": "team", "id": 2, "name": "Database team"},
     "findings_go_to_by_category": [{"category": "database", "label": "Database",
                                     "go_to": {"kind": "team", "id": 2, "name": "Database team"}}]}
  ],
  "hidden": 0,
  "roles_count": 1,
  "findings": 4,
  "assets": 1
}
```

| Field | Meaning |
|---|---|
| `roles` | at most 50 owner roles the subject holds on assets they would no longer see: `outcome` `stays` (set by hand or by a connector: it stays, as an owner problem), `moves` (a default owner rule gives it to `to`) or `cleared` (nobody holds it then) |
| `findings_go_to_by_category` | for each category routed to that role, the team vulnerability routing falls back to (**If nobody can take it**), `go_to` `null` when there is none; `findings_go_to` is that team when every category goes to the same one |
| `hidden`, `roles_count` | the roles not listed (more than 50) / all of them |
| `findings`, `assets` | the open vulnerabilities the subject owns that lose that owner / the assets concerned |

#### Remove a member and hand over (**changes data**) *(new in 1.1.28)*

Add `handover_user` (a person id) or `handover_group` (a team id) to the `DELETE`: the owner roles and the open
vulnerabilities the member loses go to that person or team instead. The answer is then 200 with the counts, not 204.

```bash
curl -s --cacert tls.crt -X DELETE -H "Authorization: Token $TOKEN" "$YQ/organizations/2/members/8/?handover_group=2"
```

```json
{"handed_over": 5, "not_handed_over": 0}
```

`"queued": true` is added when the work runs in the background; `GET /ownership/status/` (section 14) then shows it.
A role set by a default owner rule is never handed over: it follows its rule. The business owner is handed over only
to a person. The handover is checked before anything is written; a refusal is 400 and removes nothing:

| Answer | Why |
|---|---|
| `{"handover_user": ["Choose a person or a team to hand over to, not both."]}` | both keys were sent |
| `{"handover_user": ["Choose the person by their id."]}`, `{"handover_group": ["Choose the team by its id."]}` | not an id, or no such person or team |
| `{"handover_user": ["Choose someone other than the one losing access."]}` | the member themself |
| `{"handover_group": ["Database team cannot view 2 of these assets."]}` | give the team access first |

The same impact preview and the same handover parameters work for a member of an asset, a member of a group, a user
who is deactivated or deleted, and a group that is deleted (sections 3 and 13). How Yaqiz decides is described in
[When someone loses or gains access](../assets/04-owners-and-members.md#when-someone-loses-or-gains-access-new-in-1128).

### Delete an organization (**changes data**)

Deletes the organization **with all its assets, assessments, scans and findings**.

`DELETE /organizations/{id}/` · `organization.delete` on the organization (Owner)

```bash
curl -s --cacert tls.crt -X DELETE -H "Authorization: Token $TOKEN" "$YQ/organizations/5/" -o /dev/null -w "%{http_code}\n"
```

```text
204
```

### List assets

The assets you can see (**Scope › Assets › All**), with their open finding counts, grade and business context.
`grade` is the **Grade** (`A` to `F`) shown on screen; `grade_numeric` is its score (0 to 100), which the screen shows
when you point at the grade. An asset that is not graded yet (**Not graded**, shown as —) has an empty `grade` and
`grade_numeric` `null`.

`GET /assets/` · `asset.view`

| Parameter | Meaning |
|---|---|
| `organization` | organization ids, comma-separated |
| `q` / `name` | text in the name or description (*1.1.15:* also the assigned user and serial number) / in the name |
| `business_criticality` | `very high`, `high`, `medium`, `low`, `very low`, `none` (comma-separated); *(1.1.29)* also the names on screen: `Mission critical`, `High`, `Moderate`, `Low`, `Minimal`, `No business impact` |
| `internet_accessible`, `external_audience` | `true` / `false` (`external_audience` is **Used by customers**) |
| `has_open_findings` | `true`: assets with at least one open finding (the "Vulnerable assets" of Home) |
| `missing_priority_data` | `true`: business criticality, records held (`user_records`) or revenue missing (**Missing context**) |
| `not_scanned_past_days` / `last_scanned_past_days` | no scan upload for / a scan upload within that many days |
| `parent`, `has_parent` | child assets of these assets / assets with or without a parent |
| `tags`, `grade` | asset tags / grades (`A` to `F`, the **Grade** filter), comma-separated |
| `sla_policy`, `risk_model` | ids of the SLA configuration / the risk model |
| `end_of_life` | *(new in 1.1.13)* `true`: the operating system matches an enabled end-of-support entry whose date has passed; `false`: all other assets |
| `operating_system` / `operating_system_exact` | *(new in 1.1.13)* text the operating system contains / the whole text, any case |
| `end_of_support_entry` | *(new in 1.1.13)* ids of end-of-support entries (section 14): the assets matched to them |
| `end_of_support_after`, `end_of_support_before` | *(new in 1.1.13)* end-of-support date on or after / on or before a day (`YYYY-MM-DD`) |
| `end_of_support_next_days` | *(new in 1.1.13)* end of support still to come, within that many days (0 or more) |
| `on_end_of_life_server` | *(new in 1.1.14)* `true`: the end-of-life servers and the assets whose parent is one (the applications on them); `false`: all other assets |
| `asset_type` | *(new in 1.1.15)* `server`, `endpoint`, `application`, `network_device`, `cloud_resource`, `container`, `repository` or a custom type, comma-separated, any case; synonyms are read as stored (`workstation` finds the endpoints) |
| `assigned_user`, `department` / `department_exact` | *(new in 1.1.15)* text the assigned user or the department contains / the whole department, any case |
| `last_seen_past_days` / `not_seen_past_days` | *(new in 1.1.15)* last seen within that many days / not seen for that many days, or never |
| `open_findings_severity` | *(new in 1.1.15)* `Critical`, `High`, `Medium`, `Low`, `Info`: at least one open finding of those severities |
| `category` | *(new in 1.1.28)* `windows_os`, `unix_os`, `application`, `software`, `web`, `database`, `network`, `tls_config`, `other`, comma-separated: the asset category (the names of the finding categories) |
| `category_manual` | *(new in 1.1.28)* `true`: the category was set by hand; `false`: it is worked out from the asset type and operating system |
| `server_owner_group`, `server_owner_user`, `application_owner_group`, `application_owner_user` | *(1.1.24)* group ids / user ids or `me`: the assets on which they hold that owner role (an application without its own holder counts under its server's) |
| `database_owner_group`, `database_owner_user` | *(new in 1.1.28)* the same for the database owner |
| `has_server_owner`, `has_application_owner`, `has_database_owner` | `true` / `false`: someone holds the role, or nobody (*has_database_owner new in 1.1.28*) |
| `business_owner`, `has_business_owner` | *(new in 1.1.28)* user ids or `me` / `true` or `false`: the business owner (one person, never inherited) |
| `missing_owner` | *(new in 1.1.28)* `server_owner`, `database_owner`, `application_owner`, `business_owner`, comma-separated: the assets where that owner is expected and nobody who can serve the asset holds it, leaving out an owner set to **Nobody** on purpose (the owner checks of **Data quality**) |
| `owner_set_to_nobody` | *(new in 1.1.28)* the same owner names: the assets where that owner was set to **Nobody** by hand |
| `owner_without_access` | *(new in 1.1.28)* `true`: an owner or the business owner cannot see the asset (an owner problem); `false`: all other assets |
| `missing` | *(new in 1.1.28)* `asset_type`, `operating_system` (servers and endpoints only), `business_criticality`, comma-separated: the fact is missing |
| `possible_duplicate` | *(new in 1.1.28)* `true`: assets that may be the same as another asset you can see, each pair together; `false`: the others |
| `owned_by`, `owned_by_group` | *(new in 1.1.28)* user ids, `me` or `none` / group ids or `none`: the assets on which they hold an owner role they can serve, or own an open finding (as a Statistics page scoped by **Owner** or **Group** counts assets; never the business owner). `none`: the assets of the open findings nobody (no team) owns |
| `created_after` | *(new in 1.1.28)* a date and time (`2026-12-08T02:00:00Z`) or a day (`2026-12-08`): assets created then or later |
| `o` | `name`, `created`, `open_findings`, `critical_findings`, `grade_numeric`, `last_scanned`, `business_criticality`, `operating_system`, `end_of_support_date`, *(new in 1.1.15)* `asset_type`, `assigned_user`, `department`, `device_model`, `last_seen` (assets never seen come last in both orders), and *(new in 1.1.28)* `category` |

Any other parameter answers 400 (`{"severity": ["Unknown filter. Use the filter keys of assets."]}`): see "Unknown
query parameters" in section 1.

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/assets/?organization=2&internet_accessible=true&o=-critical_findings"
```

```json
{
  "count": 4,
  "next": null,
  "previous": null,
  "results": [
    {"id": 6, "name": "Web shop", "organization": 2, "organization_name": "Retail", "parent": null,
     "business_criticality": "high", "user_records": 120000, "revenue": "4500000.00", "external_audience": true,
     "internet_accessible": true, "grade": "F", "grade_numeric": 19, "open_findings": 18, "critical_findings": 3,
     "high_findings": 8, "children_count": 2, "last_scanned": "2026-11-22T13:10:12.300000Z", "tags": ["pci"],
     "missing_priority_fields": [], "operating_system": "", "end_of_life": false, "end_of_support_date": null,
     "end_of_life_state": "unknown"}
  ]
}
```

*(new in 1.1.13)* The end-of-life servers, longest unsupported first:

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/assets/?end_of_life=true&o=end_of_support_date"
```

```json
{
  "count": 3,
  "next": null,
  "previous": null,
  "results": [
    {"id": 21, "name": "srv01.example.com", "organization": 4, "organization_name": "Internal IT",
     "operating_system": "Microsoft Windows Server 2008 R2 Standard Service Pack 1", "operating_system_source": "scan",
     "end_of_life": true, "end_of_support_date": "2020-01-14", "end_of_support_entry": 4,
     "end_of_support_entry_name": "Windows Server 2008 R2", "end_of_life_state": "end_of_life", "open_findings": 12}
  ]
}
```

The servers whose end of support comes within 180 days (not yet end of life):
`GET /assets/?end_of_support_next_days=180&o=end_of_support_date`.

*(new in 1.1.14)* The end-of-life servers with the applications that run on them; an application carries
`parent_end_of_life` (`true` when its parent is end of life, `null` without a parent):

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/assets/?on_end_of_life_server=true&o=name"
```

```json
{"count": 6, "next": null, "previous": null, "results": [
  {"id": 17, "name": "HR Portal", "parent": 15, "asset_type": "application", "end_of_life": false, "parent_end_of_life": true},
  {"id": 15, "name": "srv01.example.com", "parent": null, "asset_type": "server", "end_of_life": true, "parent_end_of_life": null}
]}
```

### One asset

`GET /assets/{id}/` · `asset.view` on the asset

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/assets/6/"
```

```json
{"id": 6, "name": "Web shop", "organization": 2, "organization_name": "Retail", "asset_type": "service",
 "business_criticality": "high", "technical_contact": 3, "team_manager": 2, "asset_manager": 2,
 "sla_policy": 1, "sla_policy_name": "Default", "risk_model": 1,
 "risk_model_name": "Default", "regulations": [1, 3], "custom_fields": {}, "open_findings": 18,
 "operating_system": "", "operating_system_source": "", "operating_system_scanner": "", "operating_system_updated": null,
 "end_of_life": false, "end_of_support_date": null, "end_of_support_entry": null, "end_of_support_entry_name": null,
 "end_of_life_state": "unknown"}
```

*(new in 1.1.13)* The operating-system fields of every asset:

| Field | Meaning |
|---|---|
| `operating_system` | The operating system text (at most 255 characters): writable, see "Set an asset's operating system" below |
| `operating_system_source` | Read-only: `scan` (set by a scan upload), `manual` (set by hand, by **Bulk edit…** or the API: scans leave it alone), *(new in 1.1.23)* `upload` (set by a change plan or an endpoint upload; before 1.1.23 these set `manual`), `inventory` (set by an inventory connector such as ManageEngine Endpoint Central), or empty |
| `operating_system_scanner`, `operating_system_updated` | Read-only: the scanner that set it, and when it was last set |
| `end_of_life` | Read-only: `true` when it matches an enabled end-of-support entry whose date has passed |
| `end_of_support_date`, `end_of_support_entry`, `end_of_support_entry_name` | Read-only: the date, id and name of the matched entry, also when the date is still to come |
| `end_of_life_state` | Read-only: `end_of_life`, `supported` (an entry matches, its date is ahead), `not_matched` (no entry matches) or `unknown` (no operating system) |

### The category and the owners of an asset *(new in 1.1.28)*

Every asset answer has the asset's category and its four owners (the **Owners** card of the asset page):

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/assets/21/"
```

```json
{"id": 21, "name": "db01.example.com", "asset_type": "server", "operating_system": "Ubuntu 22.04.4 LTS",
 "category": "database", "category_label": "Database", "category_manual": true,
 "server_owner_group": 1, "server_owner_user": null,
 "server_owner": {"kind": "team", "id": 1, "name": "Server team", "inherited_from": null, "source": "rule",
                  "source_label": "Set by rule Linux servers", "rule": {"id": 2, "name": "Linux servers"},
                  "connector": null, "problem": null},
 "database_owner_group": null, "database_owner_user": 5,
 "database_owner": {"kind": "person", "id": 5, "name": "dba.lee", "inherited_from": null, "source": "manual",
                    "source_label": "Set by hand", "rule": null, "connector": null,
                    "problem": "dba.lee cannot see db01.example.com"},
 "application_owner_group": null, "application_owner_user": null, "application_owner": null,
 "business_owner": {"kind": "person", "id": 2, "name": "app.owner", "inherited_from": null, "source": "manual",
                    "source_label": "Set by hand", "rule": null, "connector": null, "problem": null},
 "server_owner_source": "rule", "database_owner_source": "manual", "application_owner_source": "",
 "business_owner_source": "manual",
 "user_permissions": ["asset.edit", "asset.configure", "asset.delete", "member.manage"],
 "possible_duplicates": [{"id": 24, "name": "DB01", "reason": "Same host name"}]}
```

| Field | Meaning |
|---|---|
| `category`, `category_label` | `windows_os`, `unix_os`, `application`, `software`, `web`, `database`, `network`, `tls_config` or `other`, and its name on screen (the names of the finding categories). Worked out from the asset type and the operating system unless it was set by hand |
| `category_manual` | Read-only: `true` when the category was set by hand (the asset form, **Bulk edit…**, a change plan or the API) |
| `server_owner`, `database_owner`, `application_owner` | Read-only: who holds the role that applies, a team or a person, or `null`. An application without its own holder shows its server's, with `inherited_from` naming the server |
| `<role>_group`, `<role>_user` | The team id or the person id the asset holds itself (write one of them; see below) |
| `business_owner` | The person accountable for the asset, in the same shape (read); a user id or `null` (write). Never inherited, never routed to |
| `source`, `source_label`, `rule`, `connector` | Where the owner came from: `rule` (a default owner rule: "Set by rule Linux servers", or "Set by a default owner rule" when the rule was deleted), `connector` (only the business owner: "From Endpoint Central"), `manual` ("Set by hand") or `""` |
| `<owner>_source` | The same source per owner, also when nobody holds it (`manual` with nobody: set to **Nobody** on purpose) |
| `problem` | Only in the answer of one asset: why the holder cannot serve as an owner ("dba.lee is inactive", "dba.lee cannot see db01.example.com"), else `null` |
| `owner_problem`, `owner_problems` | Only in the list: `true` and the owners concerned (`["database_owner"]`) when one of them cannot serve the asset |
| `user_permissions` | Only in the answer of one asset: which of `asset.edit`, `asset.configure`, `asset.delete` and `member.manage` you hold on it (`[]` while Yaqiz is view only) |
| `possible_duplicates` | Only in the answer of one asset: other assets you can see that may be the same one, with the reason |

An owner can serve an asset when they can see it and its vulnerabilities (`asset.view` and `finding.view` there) and,
for a person, the account is active. Who may be an owner, the order in which the owners apply and the **Owners** card
are described in [Owners and members](../assets/04-owners-and-members.md).

*(changed in 1.1.28)* `technical_contact`, `team_manager` and `asset_manager` are the **Contacts (information only)**
of the asset: they own nothing and receive no vulnerabilities.

### The figures of an asset

The tiles of the asset's **Overview** tab: open findings by severity and risk, past SLA, assessments (`assessments`),
child assets.

`GET /assets/{id}/summary/` · `asset.view` on the asset

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/assets/6/summary/"
```

```json
{
  "open_by_severity": {"critical": 3, "high": 8, "medium": 8, "low": 1, "info": 1},
  "open_by_risk": {"urgent": 3, "needs_action": 0, "medium": 17, "low": 1},
  "total": 61, "open": 21, "fixed": 38, "false_positives": 1, "risk_accepted": 1, "past_sla": 9,
  "known_exploited": 0,
  "assessments": {"open": 2, "closed": 0, "overdue": 0},
  "grade": "F",
  "children": [{"id": 8, "name": "Checkout API"}],
  "last_scanned": "2026-11-22T13:10:12.300000Z"
}
```

*(new in 1.1.14)* The answer also says where the asset is: `addresses` (its IP addresses and host names, and the URLs
the asset inventory declared, at most 200; `source` is `inventory` for those of a change plan or of the description
at the upgrade, *(1.1.30)* `manual` for those added by hand, empty for scans), and for an application its `identifiers`
and its `server`; a server lists its
`applications` with their identifiers and open findings (`open_findings` and `critical_high` are `null` where you may
not view findings):

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/assets/15/summary/"
```

```json
{
  "grade": "F", "open": 5, "children": [{"id": 17, "name": "HR Portal"}, {"id": 18, "name": "Intranet"}, {"id": 16, "name": "Payroll API"}],
  "addresses": [{"id": 386, "type": "host", "value": "192.0.2.20", "source": ""},
                {"id": 374, "type": "host", "value": "srv01.example.com", "source": "inventory"},
                {"id": 373, "type": "ip", "value": "192.0.2.20", "source": "inventory"}],
  "identifiers": [], "server": null,
  "applications": [
    {"id": 17, "name": "HR Portal", "identifiers": [{"kind": "host", "value": "hr.example.com"}], "open_findings": 2, "critical_high": 0},
    {"id": 18, "name": "Intranet", "identifiers": [{"kind": "url", "value": "https://192.0.2.20/intranet"}], "open_findings": 1, "critical_high": 0},
    {"id": 16, "name": "Payroll API", "identifiers": [{"kind": "port", "value": "8443"}], "open_findings": 2, "critical_high": 0}
  ]
}
```

On an application (`GET /assets/16/summary/`): `"identifiers": [{"kind": "port", "value": "8443"}]` and
`"server": {"id": 15, "name": "srv01.example.com", "end_of_life": true, "operating_system": "Windows Server 2012 R2 Standard"}`.

`GET /assets/{id}/priority-drivers/` shows how the asset's business context weighs in its findings' priority, and its
SLA days.

### Create an asset (**changes data**)

`POST /assets/` · `asset.add` in the organization (a role on the organization, or a global role); choosing an SLA
configuration or risk model other than the default also needs `asset.configure`

| Field | Meaning |
|---|---|
| `name`, `organization` | required; the name is unique within the organization |
| `parent` | id of the parent asset (same organization) |
| `description`, `tags` | free text, list of tags |
| `asset_type` | `server`, `endpoint`, `application`, `network_device`, `cloud_resource`, `container`, `repository`, or a custom type (at most 64 characters). *(changed in 1.1.15)* Common words are stored as the standard type: `Workstation` and `Laptop` become `endpoint`, `Host` and `VM` become `server` |
| `assigned_user`, `department`, `device_model`, `serial_number`, `last_seen` | *(new in 1.1.15)* the endpoint details: see "Endpoints and asset types" below |
| `business_criticality` | `very high`, `high`, `medium`, `low`, `very low` or `none` (on screen **Mission critical**, **High**, **Moderate**, **Low**, **Minimal**, **No business impact**) |
| `user_records`, `revenue` | number of records held (**Records held**), yearly revenue (a decimal) |
| `internet_accessible`, `external_audience` | `true` / `false` (`external_audience` is **Used by customers**) |
| `technical_contact`, `team_manager`, `asset_manager` | user ids: the **Contacts (information only)**, shown as **Technical contact**, **Team lead** and **Service manager** (*changed in 1.1.28*: they are not owners). *(2.0.3)* A person you may not look up is refused like an id that does not exist |
| `platform`, `lifecycle`, `origin` | ids from `GET /platforms/`, `/lifecycles/`, `/origins/` |
| `regulations` | ids from `GET /regulations/` (*1.1.16:* 40 built in, each with its `acronym`, `jurisdiction`, `description` and `reference`; the list is not paged) |
| `sla_policy`, `risk_model` | ids of the SLA configuration and the risk model (default when left out) |
| `operating_system` | *(new in 1.1.13)* the operating system, set by hand: scans do not change it |
| `category` | *(new in 1.1.28)* a category key, set by hand; left out (or `auto`), it is worked out from the type and operating system |
| `server_owner_group` / `_user`, `database_owner_group` / `_user`, `application_owner_group` / `_user`, `business_owner` | *(new in 1.1.28 for the database and business owners)* a team id or a person id per role, a person id for the business owner. Owners given here are set by hand and need `member.manage` in the organization (403 "Giving an owner role or the business owner needs the member.manage permission."); the team or person needs access to the organization |

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/assets/" -d '{"name": "Loyalty App", "organization": 2, "description": "Customer loyalty programme", "business_criticality": "high", "internet_accessible": true, "external_audience": true, "technical_contact": 3, "tags": ["pci"]}'
```

```json
{"id": 15, "name": "Loyalty App", "organization": 2, "organization_name": "Retail", "business_criticality": "high",
 "internet_accessible": true, "external_audience": true, "user_records": null, "revenue": null, "tags": ["pci"],
 "missing_priority_fields": ["user_records", "revenue"], "sla_policy_name": "Default"}
```

*(new in 1.1.28)* The owners you do not give are filled in by the default owner rules when the asset is created
(section 14, "Default owner rules"), before any vulnerability is routed to the asset.

### Set an asset's business context (**changes data**)

The business context (the **Business context** dialog of **Missing context**, or the asset form) sets the priority of
the asset's findings: business criticality, records held, revenue, internet access and **Used by customers**. Changing
it rescores the findings at once. Assets that lack any of the first three are listed under **Scope › Assets › Missing
context**.

`PATCH /assets/{id}/` · `asset.edit` on the asset; `sla_policy` and `risk_model` need `asset.configure`; moving to
another organization needs `asset.add` there

```bash
curl -s --cacert tls.crt -X PATCH -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/assets/15/" -d '{"user_records": 250000, "revenue": "1200000.00", "team_manager": 2}'
```

```json
{"id": 15, "name": "Loyalty App", "business_criticality": "high", "user_records": 250000, "revenue": "1200000.00",
 "team_manager": 2, "missing_priority_fields": []}
```

### Set an asset's operating system (**changes data**)

*(new in 1.1.13)* The **Operating system** of the asset form (**Classification** card). A value sent through the API
counts as set by hand: scans no longer change it. Yaqiz works out the end-of-life state at once and creates, closes or
reopens the asset's "Unsupported operating system" finding. An empty text clears the value, and the next scan that
states an operating system fills it in again. Sending the value the asset already has changes nothing, so a scanned
value stays a scanned value.

`PATCH /assets/{id}/` with `operating_system` · `asset.edit` on the asset

```bash
curl -s --cacert tls.crt -X PATCH -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/assets/22/" -d '{"operating_system": "CentOS Linux 7 (Core)"}'
```

```json
{"id": 22, "name": "srv02.example.com", "operating_system": "CentOS Linux 7 (Core)", "operating_system_source": "manual",
 "operating_system_scanner": "", "operating_system_updated": "2026-12-01T09:02:17.410522Z", "end_of_life": true,
 "end_of_support_date": "2024-06-30", "end_of_support_entry": 14, "end_of_support_entry_name": "CentOS 7",
 "end_of_life_state": "end_of_life"}
```

To let scans take over again, clear it:

```bash
curl -s --cacert tls.crt -X PATCH -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/assets/22/" -d '{"operating_system": ""}'
```

```json
{"id": 22, "operating_system": "", "operating_system_source": "", "end_of_life": false, "end_of_support_date": null,
 "end_of_life_state": "unknown"}
```

The end-of-life finding is then closed with a note ("Closed by the Yaqiz end-of-life check: the operating system of the
asset was cleared."). A text with control characters is refused ("Must not contain control characters."). Which entry
a text would match, without changing anything: `GET /end-of-support/match/?os=…` (section 14).

### Endpoints and asset types

*(new in 1.1.15)* Every asset has a type, and endpoints (workstations, laptops, desktops) have the details of
**Scope › Endpoints › All** ([Endpoints](../assets/08-endpoints.md)). They are fields of the asset: `GET`, `POST`
and `PATCH /assets/` read and write them with the asset permissions above.

| Field | Meaning |
|---|---|
| `asset_type` | The stored type: a standard type or a custom one. Common words are stored as the standard type (`host`, `server`, `vm`, `virtual machine` → `server`; `workstation`, `laptop`, `desktop`, `pc`, `endpoint` → `endpoint`; `router`, `switch`, `firewall` → `network_device`; `repo` → `repository`; `docker image` → `container`; `cloud` → `cloud_resource`; `Application` in any case → `application`). Other words are kept as sent |
| `asset_type_label` | Read-only: `Endpoint`, `Network device` …; a custom type as it is |
| `assigned_user` | The person using the device: a name or an e-mail address (at most 255 characters) |
| `department`, `device_model`, `serial_number` | Text, at most 128 characters each |
| `last_seen` | When a scan, an upload or a connector last reported the device (ISO date and time). Scan uploads and syncs only move it forward; set by hand or through the API it takes any time up to one day ahead. Empty (`null`) until something reports the asset |

The endpoints of Finance not seen for 30 days, longest first:

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/assets/?asset_type=endpoint&department_exact=Finance&not_seen_past_days=30&o=last_seen"
```

```json
{"count": 1, "next": null, "previous": null, "results": [
  {"id": 19, "name": "laptop-055.example.com", "organization": 4, "organization_name": "Internal IT",
   "asset_type": "endpoint", "asset_type_label": "Endpoint", "assigned_user": "jordan.diaz@example.com",
   "department": "Finance", "device_model": "Acme Book 13", "serial_number": "ACME-0055",
   "last_seen": "2026-10-12T09:30:00Z", "operating_system": "Windows 11 Pro", "end_of_life": false,
   "open_findings": 2, "critical_findings": 0, "high_findings": 2}
]}
```

`asset_type=Workstation` gives the same answer: the filter reads the word as it is stored. Create an endpoint
(**changes data**); `"Laptop"` is stored as `endpoint`:

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/assets/" -d '{"name": "laptop-088.example.com", "organization": 4, "asset_type": "Laptop", "assigned_user": "dana.wells@example.com", "department": "Finance", "device_model": "Acme Book 14", "serial_number": "ACME-0088", "operating_system": "Windows 11 Enterprise", "business_criticality": "medium"}'
```

```json
{"id": 34, "name": "laptop-088.example.com", "organization": 4, "asset_type": "endpoint", "asset_type_label": "Endpoint",
 "assigned_user": "dana.wells@example.com", "department": "Finance", "device_model": "Acme Book 14",
 "serial_number": "ACME-0088", "last_seen": null, "operating_system": "Windows 11 Enterprise", "end_of_life": false}
```

Set the last seen time by hand (**changes data**), for example after a manual check of the device:

```bash
curl -s --cacert tls.crt -X PATCH -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/assets/34/" -d '{"last_seen": "2026-12-02T08:30:00Z"}'
```

```json
{"id": 34, "asset_type": "endpoint", "last_seen": "2026-12-02T08:30:00Z", "department": "Finance"}
```

A time more than a day ahead is refused: `{"last_seen": ["Must not be in the future."]}`. A custom type is kept as
sent (`{"asset_type": "kiosk"}` answers `"asset_type": "kiosk", "asset_type_label": "kiosk"`). The findings of
endpoints: `GET /findings/?is_open=true&asset_type=endpoint` (section 6); their Statistics:
`GET /insights/executive/?asset_type=endpoint` (section 9); their vulnerabilities, with the endpoints affected:
`GET /vulnerability-explorer/?asset_type=endpoint&o=-assets_active` *(new in 1.1.16)* (section 7). *(new in 1.1.16)*
To add and change endpoints from a spreadsheet, see "Download the endpoints as a spreadsheet" and "An endpoint upload"
below.

### Assets that need attention

The assets whose business context is incomplete (**Scope › Assets › Missing context**).

`GET /assets/needs-attention/` · `asset.view` (paged)

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/assets/needs-attention/"
```

```json
{
  "count": 4,
  "next": null,
  "previous": null,
  "results": [
    {"id": 8, "name": "Checkout API", "organization": {"id": 2, "name": "Retail"}, "reasons": ["missing_priority_fields"],
     "missing_fields": ["user_records", "revenue"], "business_criticality": "high", "internet_accessible": true}
  ]
}
```

### Change many assets at once (**changes data**)

The bulk edit of **Scope › Assets › All**. All or nothing: if one asset is refused, none is changed. With
`"dry_run": true` it answers the changes it would make (the same review as a change plan) and writes nothing.

`POST /assets/bulk-update/` · `asset.edit` on every asset (`asset.configure` when only the SLA configuration or the
risk model changes)

| Field | Meaning |
|---|---|
| `ids` | asset ids, at most 1,000 |
| `changes` | any of `business_criticality`, `internet_accessible`, `external_audience`, `user_records`, `revenue`, `sla_policy`, `risk_model`, `organization`, `parent`, `lifecycle`, `platform`, `origin`, `operating_system` *(new in 1.1.13)*, `asset_type` and `department` *(new in 1.1.15)*, `server_owner_group`, `server_owner_user`, `application_owner_group` and `application_owner_user` *(new in 1.1.24)*, plus `tags_add` (a list) |
| `dry_run` | `true` to review first |

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/assets/bulk-update/" -d '{"ids": [7, 8], "changes": {"business_criticality": "very high", "tags_add": ["pci"]}, "dry_run": true}'
```

```json
{
  "changes": [
    {"op": 0, "asset_id": 7, "asset_name": "Storefront", "field": "business_criticality", "from": "high", "to": "very high"},
    {"op": 0, "asset_id": 7, "asset_name": "Storefront", "field": "tags", "from": [], "to": ["pci"]}
  ],
  "errors": [],
  "warnings": [],
  "summary": {"ops": 2, "errors": 0, "ops_with_changes": 2, "fields_changed": 4}
}
```

The same request without `"dry_run": true` writes the changes and answers `{"updated": 2}`:

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/assets/bulk-update/" -d '{"ids": [7, 8], "changes": {"business_criticality": "very high", "tags_add": ["pci"]}}'
```

```json
{"updated": 2}
```

*(new in 1.1.13)* **Bulk edit…** › **Operating system** › **Set to…** does the same for many servers: the value counts
as set by hand, and the end-of-life state and finding of each asset are worked out at once. `""` clears it on every
asset (**Clear**).

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/assets/bulk-update/" -d '{"ids": [21, 23, 24], "changes": {"operating_system": "Windows Server 2012 R2 Standard"}, "dry_run": true}'
```

```json
{
  "changes": [
    {"op": 0, "asset_id": 21, "asset_name": "srv01.example.com", "field": "operating_system",
     "from": "Microsoft Windows Server 2008 R2 Standard Service Pack 1", "to": "Windows Server 2012 R2 Standard"}
  ],
  "errors": [],
  "warnings": [],
  "summary": {"ops": 3, "errors": 0, "ops_with_changes": 3, "fields_changed": 3}
}
```

Without `"dry_run": true` it answers `{"updated": 3}`.

*(new in 1.1.15)* **Bulk edit…** › **Asset type** and **Department** mark many assets as endpoints and set their
department. The type is stored as for one asset: an asset that is already an endpoint shows no change for `"Laptop"`:

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/assets/bulk-update/" -d '{"ids": [21, 34], "changes": {"asset_type": "Laptop", "department": "Sales"}, "dry_run": true}'
```

```json
{
  "changes": [
    {"op": 1, "asset_id": 34, "asset_name": "laptop-088.example.com", "field": "department", "from": "Finance", "to": "Sales",
     "from_label": "Finance", "to_label": "Sales"}
  ],
  "errors": [],
  "warnings": [],
  "summary": {"ops": 2, "errors": 0, "ops_with_changes": 1, "ops_without_changes": 1, "fields_changed": 1}
}
```

*(new in 1.1.24)* **Bulk edit…** › **Server owner** and **Application owner** set the owner roles
([Owner roles of an asset](#owner-roles-of-an-asset-new-in-1124)); *(new in 1.1.28)* so do **Database owner** and
**Business owner** ([The category and the owners of an asset](#the-category-and-the-owners-of-an-asset-new-in-1128)). A
change of the owners only needs `member.manage` on every asset. The dry run shows the role and refuses a team or a
person without access:

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/assets/bulk-update/" -d '{"ids": [4], "changes": {"server_owner_group": 2}, "dry_run": true}'
```

```json
{
  "changes": [
    {"op": 0, "asset_id": 4, "asset_name": "srv02.example.com", "field": "server_owner", "from": null, "to": "group:2",
     "from_label": "—", "to_label": "Database team (team)"}
  ],
  "errors": [
    {"op": 0, "op_type": "set_fields", "code": "no_access",
     "message": "Database team has no access to srv02.example.com. Give them access first with Give access… on the asset list.",
     "field": "server_owner", "asset_id": 4, "asset_name": "srv02.example.com"}
  ],
  "summary": {"ops": 1, "errors": 1, "ops_with_changes": 1, "fields_changed": 1}
}
```

Without `"dry_run": true` the same request answers 400 and changes no asset: `{"server_owner_group": ["Nothing was
changed: Database team has no access to srv02.example.com. Give them access first with Give access… on the asset
list."]}`. Without `member.manage` on one of the assets: 403, "Nothing was changed: you may not change the owners of
…".

### Owner roles of an asset *(new in 1.1.24)*

The **Server owner** and the **Application owner** of an asset: who gets its vulnerabilities by category
([Vulnerability routing](#vulnerability-routing-new-in-1124)). `GET /assets/{id}/` answers each role as it applies,
with `inherited_from` naming the server when an application uses the server's role, and the four fields that set
the asset's own roles:

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/assets/2/"
```

```json
{"id": 2, "name": "Payroll API", "parent": 1, "parent_name": "srv01.example.com", "asset_type": "application",
 "server_owner_group": null, "server_owner_user": null, "application_owner_group": null, "application_owner_user": 2,
 "server_owner": {"kind": "team", "id": 1, "name": "Server team",
                  "inherited_from": {"id": 1, "name": "srv01.example.com"}},
 "application_owner": {"kind": "person", "id": 2, "name": "app.owner", "inherited_from": null}}
```

`PATCH /assets/{id}/` with `server_owner_group` or `server_owner_user` (and the same for `application_owner_`) ·
`member.manage` on the asset (**changes data**). Giving a team clears the person of the same role and the other way
round; `null` clears it, and both at once are refused ("Choose a team or a person, not both."). The team or the person
must have access to the asset; otherwise 400:

```bash
curl -s --cacert tls.crt -X PATCH -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/assets/4/" -d '{"server_owner_group": 2}'
```

```json
{"server_owner_group": ["Database team has no access to srv02.example.com. Give them access first with Give access… on the asset list."]}
```

Without `member.manage` the change answers 403: "Giving an owner role or the business owner needs the member.manage
permission." A role that changes routes the open vulnerabilities of the asset, and of the applications that use its
roles, again. The asset list takes the filters `has_server_owner`, `server_owner_group`, `server_owner_user` (user ids
or `me`) and the same for `application_owner`; a change plan takes the columns `server_owner` and `application_owner`
([Change plans](#bulk-changes-change-plans)). *(new in 1.1.28)* The database owner works the same way (`database_owner_group`,
`database_owner_user`), and the business owner is one person (`business_owner`): see
[The category and the owners of an asset](#the-category-and-the-owners-of-an-asset-new-in-1128).

### Members of an asset

People and groups with a role on this asset only (roles on its organization are listed there).

`GET /assets/{id}/members/` · `asset.view` on the asset

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/assets/6/members/"
```

```json
[
  {"id": 6, "asset": 6, "user": 5, "user_detail": {"id": 5, "username": "ci-pipeline"}, "group": null, "group_name": null,
   "role": 2, "role_name": "Uploader"}
]
```

### Add or remove a member of an asset (**changes data**)

`POST /assets/{id}/members/` with `user` or `group` and `role`, and `DELETE /assets/{id}/members/{member id}/`, exactly
as for organizations · `member.manage` on the asset (`member.manage_owner` for owner roles)

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/assets/15/members/" -d '{"group": 2, "role": 3}'
```

```json
{"id": 15, "asset": 15, "user": null, "user_detail": null, "group": 2, "group_name": "Platform Engineering", "role": 3,
 "role_name": "Analyst"}
```

```bash
curl -s --cacert tls.crt -X DELETE -H "Authorization: Token $TOKEN" "$YQ/assets/15/members/15/" -o /dev/null -w "%{http_code}\n"
```

```text
204
```

<a name="assign-an-owner-to-many-assets-changes-data"></a>

### Give access to many assets (**changes data**)

*(Changed in 1.1.28: formerly **Assign owner…**)* **Give access…** on **Scope › Assets › All**: gives one person or
one group a role on many assets, optionally with their child assets. The role gives access, not ownership: it does not
make them an owner of the assets or of their vulnerabilities. All or nothing: when you may not give the role on one of
the assets, nothing is written and the answer names the refused assets. Assets where the member already holds the role
are counted as `already`.

`POST /assets/bulk-members/` · `member.manage` on every asset (`member.manage_owner` for an owner role), and the role's
permissions there

| Field | Meaning |
|---|---|
| `ids` | asset ids, at most 1,000 (child assets included) |
| `user` or `group` | one person or one group |
| `role` | role id |
| `include_children` | `true` to include the child assets of each asset |

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/assets/bulk-members/" -d '{"ids": [6], "user": 3, "role": 5, "include_children": true}'
```

```json
{"assets": 3, "added": 3, "already": 0}
```

*(new in 1.1.28)* With `"remove": true` and no `role`, the same call takes away every role the person or group has on
those assets (**Remove access**). A removal with `"dry_run": true` only counts and changes nothing: `{"assets",
"removed", "findings_losing_owner"}`, the last being the open vulnerabilities that would lose their owner.

### The asset hierarchy

Organizations with their assets as a tree of parent and child assets (**Scope › Assets › Structure**).

`GET /assets/hierarchy/` · `asset.view` (only the assets you can see)

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/assets/hierarchy/"
```

```json
[
  {"id": 2, "name": "Retail", "assets": [
    {"id": 6, "name": "Web shop", "parent": null, "grade": "F", "grade_numeric": 19, "open_findings": 18, "critical_findings": 3,
     "children": [{"id": 7, "name": "Storefront", "parent": 6, "children": []}]}
  ]}
]
```

*(1.1.29)* Each asset of the tree also has `grade_numeric`, the score (0 to 100) of its **Grade**.

### Download the assets as a spreadsheet

The current state of the assets in the change-plan spreadsheet format: edit it and upload it as a change plan (below).
`?template=1` gives an empty template instead.

`GET /hierarchy/assets.csv/` · `asset.export` (only the assets you may export)

| Parameter | Meaning |
|---|---|
| `organization` | organization ids, comma-separated (default: all) |
| `template` | `1` for the empty template |

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/hierarchy/assets.csv/?organization=2" -o retail-assets.csv
```

```text
asset_id,asset_name,organization,parent_id,parent_name,asset_type,category,business_criticality,user_records,revenue,external_audience,internet_accessible,risk_model,sla_policy,lifecycle,operating_system,assigned_user,department,device_model,serial_number,last_seen,technical_contact,team_manager,asset_manager,owner,owner_group,server_owner,application_owner,database_owner,business_owner,ip_addresses,hostnames,ports,urls,tags_add,tags_remove,delete
15,srv01.example.com,Internal IT,,,server,Windows OS,high,,,false,false,Default,Default,,Windows Server 2012 R2 Standard,,,,,2026-12-02T20:14:31Z,,,,,,,,,,192.0.2.20,srv01; srv01.example.com,,,,,
17,laptop-042.example.com,Internal IT,,,endpoint,Windows OS,medium,,,false,false,Default,Default,,Windows 11 Enterprise,alex.morgan@example.com,Finance,Acme Book 14,ACME-0042,2026-12-01T16:40:00Z,,,,,,,,,,192.0.2.42,laptop-042.example.com,,,,,
```

*(new in 1.1.13)* The `operating_system` column follows `lifecycle`. A value in it is applied as set by hand, `null`
clears it, and an empty cell leaves it unchanged. *(new in 1.1.15)* `assigned_user`, `department`, `device_model`,
`serial_number` and `last_seen` follow `operating_system`; `asset_type` holds the stored type (`endpoint`, `server` …).
`last_seen` takes a date (`2026-12-01`) or a date and time (`2026-12-01T16:40:00Z`; without a time zone, the server's).
`?template=1` has an endpoint row (laptop-042.example.com). `category` (the asset category's name, *new in 1.1.28*)
follows `asset_type`, and the owner roles `server_owner`, `application_owner` *(1.1.24)*, `database_owner` and
`business_owner` *(new in 1.1.28)* follow `owner_group`
([Owner columns](../assets/02-hierarchy-and-change-plans.md#owner-columns)). *(2.0.0)* Through `/api/v3/` the
columns of the risk model and the SLA configuration are `risk_model` and `sla_policy` (`prioritization_engine` and
`sla_configuration` through `/api/v2/`); a change plan uploaded through `/api/v3/` takes either name, so a file
downloaded before keeps working.

### Download the endpoints as a spreadsheet

*(new in 1.1.16)* Your endpoints in the columns of an endpoint upload (**Scope › Endpoints › Uploads**, **Download
current endpoints**): edit the file and upload it as an endpoint upload (below). Uploaded again unchanged, it changes
nothing. `?template=1` gives the endpoint template instead (**Download template**).

`GET /hierarchy/endpoints.csv/` · `asset.export` (only the endpoints you may export)

| Parameter | Meaning |
|---|---|
| `organization` | organization ids, comma-separated (default: all) |
| `template` | `1` for the template with three example devices |

Another parameter answers 400: `{"orgs": ["Unknown parameter. Use template or organization."]}`.

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/hierarchy/endpoints.csv/?organization=4" -o internal-it-endpoints.csv
```

```text
asset_name,organization,operating_system,assigned_user,department,device_model,serial_number,last_seen,ip_addresses,hostnames,owner,owner_group,business_owner,business_criticality,tags_add,asset_type,delete
desktop-202.example.com,Internal IT,Windows 11 Pro,morgan.price@example.com,Support,Acme Tower 5,ACME-0202,2026-12-02T00:00:00Z,192.0.2.202,desktop-202.example.com,,,,low,,endpoint,
laptop-142.example.com,Internal IT,Windows 11 Enterprise,alex.morgan@example.com,Finance,Acme Book 14,ACME-0142,2026-11-28T08:15:00Z,192.0.2.142,laptop-142.example.com,,,,medium,laptop,endpoint,
```

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/hierarchy/endpoints.csv/?template=1" -o endpoints-template.csv
```

```text
asset_name,organization,operating_system,assigned_user,department,device_model,serial_number,last_seen,ip_addresses,hostnames,owner,owner_group,business_owner,business_criticality,tags_add,asset_type,delete
laptop-042.example.com,Retail Banking,Windows 11 Enterprise,alex.morgan@example.com,Finance,Acme Book 14,ACME-0042,2026-01-15T08:15:00Z,192.0.2.42,laptop-042.example.com; LAPTOP-042,,,,medium,laptop,endpoint,
desktop-017.example.com,Retail Banking,Windows 10 Pro,Sam Lee,Sales,Acme Tower 5,ACME-1017,2026-01-14,192.0.2.17,desktop-017.example.com,,,,low,,endpoint,
mac-007.example.com,Retail Banking,macOS 14 Sonoma,kim.ito@example.com,Marketing,Acme Air 13,ACME-7007,,198.51.100.7,,,,,medium,"laptop, remote",endpoint,
```

The columns are described in [Endpoints](../assets/08-endpoints.md#step-1-the-endpoints).

<a name="change-plans"></a>

### Bulk changes (change plans)

A change plan (a bulk change on screen: **Scope › Assets › Bulk changes**) collects hierarchy changes, shows every
effect before anything is written, and is applied in one step; an applied plan can be undone. Creating a plan writes
nothing.

<a name="list-change-plans"></a>

#### List bulk changes

`GET /change-plans/` · any signed-in user (the plans you may see) · filters `status` (`draft`, `applied`,
`discarded`, …), `source` (`api`, `ui`, `csv`), `q`, and *(new in 1.1.16)* `kind` (`assets` or `endpoints`). Since
1.1.16 another parameter answers 400: `{"kindd": ["Unknown filter. Use the filter keys of change plans."]}`, and
`?kind=device` answers `{"kind": ["Select a valid choice. device is not one of the available choices."]}`.

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/change-plans/?status=draft"
```

```json
{"count": 1, "next": null, "previous": null, "results": [
  {"id": 1, "name": "Group the payment services", "status": "draft", "source": "ui", "summary": {"ops": 3, "errors": 0},
   "created_by": {"id": 3, "username": "carol"}, "created_at": "2026-11-25T10:02:11.000000Z", "applied_at": null}
]}
```

*(new in 1.1.16)* Each plan has a `kind`: `endpoints` for an endpoint upload (**Scope › Endpoints › Uploads**),
`assets` for every other plan, also those made before 1.1.16. The endpoint uploads:

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/change-plans/?kind=endpoints"
```

```json
{"count": 3, "next": null, "previous": null, "results": [
  {"id": 6, "name": "Department changes", "status": "draft", "source": "csv", "kind": "endpoints",
   "summary": {"ops": 3, "errors": 0, "warnings": 1, "fields_changed": 3}, "created_by": {"id": 1, "username": "admin"},
   "created_at": "2026-12-03T04:13:59.596876Z", "applied_at": null},
  {"id": 5, "name": "New laptops, December", "status": "applied", "source": "csv", "kind": "endpoints",
   "summary": {"ops": 4, "errors": 0, "warnings": 0, "assets_created": 4, "fields_changed": 42},
   "created_by": {"id": 1, "username": "admin"}, "created_at": "2026-12-03T04:13:51.000346Z",
   "applied_at": "2026-12-03T04:13:55.476307Z"}
]}
```

<a name="create-a-change-plan-changes-data-creates-a-draft-only"></a>

#### Create a bulk change (**changes data**: creates a draft only)

`POST /change-plans/` · `asset.edit` on at least one asset (or `asset.configure`, or `asset.add` in an
organization); each operation is checked against your permissions

| Operation | Example |
|---|---|
| `set_parent` | `{"op": "set_parent", "asset": 7, "parent": 5}` (`"parent": null` removes the parent) |
| `set_organization` | `{"op": "set_organization", "asset": 12, "organization": {"match": {"name": "Retail"}}, "move_children": true}` |
| `set_fields` | `{"op": "set_fields", "asset": 7, "fields": {"business_criticality": "high", "tags_add": ["pci"]}}`; *(new in 1.1.13)* also `{"operating_system": "Ubuntu 18.04.6 LTS"}` (`null` clears it); *(new in 1.1.14)* also `ip_addresses`, `hostnames`, `ports`, `urls`, `owner`, `owner_group` and their `…_remove` forms (below); *(new in 1.1.15)* also `asset_type`, `assigned_user`, `department`, `device_model`, `serial_number`, `last_seen`; *(new in 1.1.24)* also `server_owner` and `application_owner`: a group name or a user name, `group:<name>` or `user:<name>` when a name is both, `{"group": <id>}` or `{"user": <id>}`, or `null` to clear |
| `create_asset` | `{"op": "create_asset", "name": "payments-api", "organization": "Payments Platform", "parent": null}` |
| `create_organization` | `{"op": "create_organization", "name": "Payments", "org_type": "team"}` |
| `delete_asset` | `{"op": "delete_asset", "asset": 41}` (with its assessments, scans and findings) |

An asset or organization is referred to by id, `{"id": 12}`, `{"match": {"name": "…"}}` or its plain name.

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/change-plans/" -d '{"name": "Move Storefront under Mobile Banking App", "ops": [{"op": "set_parent", "asset": 7, "parent": 5}]}'
```

```json
{
  "id": 2,
  "name": "Move Storefront under Mobile Banking App",
  "status": "draft",
  "source": "api",
  "summary": {"ops": 1, "errors": 0, "warnings": 0, "ops_not_allowed": 0, "parents_changed": 1},
  "diff": {
    "changes": [{"op": 0, "asset_id": 7, "asset_name": "Storefront", "field": "parent", "from": 6, "to": 5,
                 "from_label": "Web shop", "to_label": "Mobile Banking App"}],
    "errors": [],
    "warnings": []
  }
}
```

To create a plan from the spreadsheet downloaded above, upload it instead of the JSON operations (CSV or Excel; add
`-F "create_missing_assets=true"` or `-F "create_missing_organizations=true"` to create the rows Yaqiz does not know):

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" "$YQ/change-plans/" -F "file=@retail-assets.csv" -F "name=Retail clean-up"
```

```json
{"id": 3, "name": "Retail clean-up", "status": "draft", "source": "csv", "summary": {"ops": 0, "errors": 0}}
```

#### An endpoint upload (**changes data**: creates a draft only)

*(new in 1.1.16)* Send the endpoint spreadsheet (above) with `kind=endpoints`. The plan is then an endpoint upload: an
empty `asset_type` cell means endpoint, an asset of another type keeps its type (warning `other_type`), and another
type in the `asset_type` cell is an error
([Endpoints and other asset types](../assets/08-endpoints.md#endpoints-and-other-asset-types)). Without `kind`, or
with `kind=assets`, the file is read as an asset upload. Another value is refused:
`{"kind": ["\"device\" is not a valid choice."]}`.

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" "$YQ/change-plans/" -F "file=@departments.csv" -F "kind=endpoints" -F "name=Department changes"
```

Here the file moves two endpoints to the department Treasury, and one row names a server:

```json
{"id": 7, "name": "Department changes", "status": "draft", "source": "csv", "kind": "endpoints",
 "summary": {"ops": 3, "errors": 0, "warnings": 1, "fields_changed": 3},
 "diff": {
   "changes": [
     {"op": 0, "asset_id": 15, "asset_name": "laptop-101.example.com", "field": "department", "from_label": "Finance",
      "to_label": "Treasury"},
     {"op": 1, "asset_id": 17, "asset_name": "desktop-201.example.com", "field": "department", "from_label": "Finance",
      "to_label": "Treasury"},
     {"op": 2, "asset_id": 19, "asset_name": "srv-410.example.com", "field": "department", "from_label": "IT",
      "to_label": "IT Operations"}
   ],
   "errors": [],
   "warnings": [
     {"op": 2, "op_type": "set_fields", "code": "other_type", "field": "asset_type", "asset_id": 19,
      "asset_name": "srv-410.example.com", "value": "Server", "row": 4,
      "message": "'srv-410.example.com' is not an endpoint (asset type Server): it keeps that type, and the row's other cells change it. Write endpoint in its asset_type cell to make it an endpoint, or remove the row."}
   ]
 }}
```

The plan can be applied with its warnings: srv-410.example.com stays a server, in the department IT Operations. Apply,
undo and discard it as any plan (below). `-F "create_missing_assets=true"` creates the rows whose endpoint does not
exist yet, as **Create assets that don't exist yet** does on the page.

#### Addresses, owners and applications in a plan (**changes data**: creates a draft only)

*(new in 1.1.14)* `set_fields`, and the `fields` of `create_asset`, take the inventory values of a server and of the
applications on it. Each takes a list or a text with values separated by commas, semicolons or line breaks:

| Field | On a server or other asset | On an application (`asset_type` `application` with a parent) |
|---|---|---|
| `ip_addresses`, `hostnames`, `urls` | Its own addresses, host names and URLs (locations marked `inventory`) | Identifiers on its server; `hostnames` may carry a port (`hr.example.com:8443`) |
| `ports` | Refused (`invalid`) | Its ports, 1 to 65535 |
| `owner`, `owner_group` | User names, e-mail addresses or ids / group names or ids: the **Owner** role on the asset | The same |
| `<field>_remove` | Removes those values (undo uses it) | The same |

Values are added to what the asset has; nothing is replaced. The `diff` lists one change per asset and field with
`"list": true`, a `target` (`location`, `identifier` or `owner`) and the values before and after in `from_label` and
`to_label`. `diff.warnings` lists `shared_host`, `same_identifier` and `server_address` warnings with the `row` of a
spreadsheet, the `value` and the `other_assets`; the plan can still be applied. After applying, `result.inventory`
lists what was really written, which undo removes again.

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/change-plans/" -d '{"name": "Addresses of srv03", "ops": [{"op": "set_fields", "asset": 20, "fields": {"ip_addresses": ["198.51.100.22"], "hostnames": "srv03-mgmt.example.com", "owner": ["alice"]}}, {"op": "create_asset", "name": "Wiki", "organization": "Internal IT", "parent": 20, "fields": {"asset_type": "application", "urls": ["https://srv03.example.com/wiki"]}}]}'
```

```json
{
  "id": 4, "name": "Addresses of srv03", "status": "draft", "source": "api",
  "summary": {"ops": 2, "errors": 0, "warnings": 0, "assets_created": 1, "parents_changed": 1, "fields_changed": 5},
  "diff": {
    "changes": [
      {"op": 0, "asset_id": 20, "asset_name": "srv03.example.com", "field": "ip_addresses", "list": true, "target": "location",
       "from_label": "192.0.2.22", "to_label": "192.0.2.22, 198.51.100.22"},
      {"op": 0, "asset_id": 20, "asset_name": "srv03.example.com", "field": "owner", "list": true, "target": "owner",
       "from_label": "—", "to_label": "alice"},
      {"op": 1, "asset_id": "new:Wiki", "asset_name": "Wiki", "field": "urls", "list": true, "target": "identifier",
       "from_label": "—", "to_label": "https://srv03.example.com/wiki"}
    ],
    "errors": [], "warnings": []
  }
}
```

A warning as it appears in `diff.warnings`:

```json
{"op": 2, "row": 3, "code": "shared_host", "field": "ip_addresses", "asset_name": "srv04.example.com", "value": "192.0.2.21",
 "other_assets": ["srv02.example.com"],
 "message": "192.0.2.21 is also an IP address of srv02.example.com: scan uploads and connector syncs cannot tell which asset a finding of 192.0.2.21 belongs to and leave it out. Keep it on one asset only."}
```

To remove a value: `{"op": "set_fields", "asset": 15, "fields": {"hostnames_remove": "srv01"}}`. The spreadsheet
of **Download current state** (`GET /hierarchy/assets.csv/`) has the columns `owner`, `owner_group`, `ip_addresses`,
`hostnames`, `ports` and `urls`, filled in from the asset inventory.

#### Look at a plan

`GET /change-plans/{id}/` · the plans you may see · `GET /change-plans/{id}/export.csv/` gives its changes as CSV

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/change-plans/2/"
```

```json
{"id": 2, "status": "draft", "ops": [{"op": "set_parent", "asset": 7, "parent": 5}],
 "diff": {"changes": [{"asset_name": "Storefront", "field": "parent", "from_label": "Web shop", "to_label": "Mobile Banking App"}]},
 "result": {}}
```

#### Apply a plan (**changes data**)

Re-checks the plan with your permissions and writes all of it in one transaction. A plan whose assets changed since it
was created is refused as stale: rebuild it (`POST /change-plans/{id}/rebuild/`) and apply the new draft.

`POST /change-plans/{id}/apply/` · the permissions of every operation

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" "$YQ/change-plans/2/apply/"
```

```json
{"id": 2, "status": "applying", "applied_by": {"id": 1, "username": "alice"},
 "apply_started_at": "2026-11-30T09:40:01.904000Z", "applied_at": null, "result": {}}
```

The answer is 202: the `worker` service writes the plan. `GET /change-plans/{id}/` then shows `"status": "applied"`
with the counts in `result` (for example `{"assets_updated": 1, "applied": true}`), or the reason it failed.

#### Undo or discard a plan (**changes data**)

`POST /change-plans/{id}/undo/` creates a new draft that reverses an applied plan (apply it to undo);
`POST /change-plans/{id}/discard/` drops a draft. Same permissions as applying.

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" "$YQ/change-plans/2/undo/"
```

```json
{"id": 4, "name": "Undo: Move Storefront under Mobile Banking App", "status": "draft", "inverse_of": 2}
```

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" "$YQ/change-plans/4/discard/"
```

```json
{"id": 4, "status": "discarded"}
```

<a name="locations"></a>

### Footprint (locations)

Locations are the hosts, URLs, IP addresses, packages and files where findings were seen (**Scope › Footprint**).
A location can belong to several assets.

*(1.1.30)* Deleting findings (one finding, a bulk `delete`, or a scan or an assessment with its findings) also removes
the asset's link to each location those findings reported, when none of the asset's other findings reports it. The
locations that the asset inventory declared (a change plan) and those added by hand stay; the location itself stays
too, with the other assets it belongs to. Links that deletes before 1.1.30 left on assets are listed by
`docker compose exec api python manage.py prune_location_links` on the server, and removed only with `--apply`
([1. Server commands](01-server-commands.md)). A location added by hand before 1.1.30 looks the same as a leftover, so
check the list first.

#### List locations

`GET /locations/` · `location.view` · finding counts cover only the findings you can see

| Parameter | Meaning |
|---|---|
| `asset` | locations of one asset |
| `type` | `url`, `host`, `ip`, `domain`, `dependency`, `code`, `image`, `cloud_resource`, `cert` (comma-separated) |
| `q` | text in the value |
| `o` | `value`, `last_seen`, `active_findings`, `total_findings` |

*(new in 1.1.14)* With `asset`, each location also says `"inventory": true` when the asset inventory declared it for
that asset (a change plan, or an IP address of its description at the upgrade), and `false` when scans brought it or
someone added it by hand.

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/locations/?asset=12&type=ip,host&o=-active_findings"
```

```json
{"count": 2, "next": null, "previous": null, "results": [
  {"id": 141, "location_type": "ip", "value": "203.0.113.182", "tags": [], "first_seen": "2026-09-02T08:00:00Z",
   "last_seen": "2026-11-22T13:10:09.000000Z", "active_findings": 9, "total_findings": 12, "asset_count": 1}
]}
```

`GET /locations/{id}/assets/` lists the assets a location belongs to. To list the findings at a location, use the
findings filter `location` (section 6).

#### Add a location to an asset (**changes data**)

`POST /locations/` · `location.add` on the asset

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/locations/" -d '{"asset": 15, "location_type": "host", "value": "loyalty.retail.example.com"}'
```

```json
{"id": 373, "location_type": "host", "value": "loyalty.retail.example.com", "tags": [], "first_seen": "2026-11-30T09:44:10.000000Z"}
```

*(1.1.30)* Yaqiz records that the location was added by hand: deleting findings never removes it from the asset.

<a name="components"></a>

### Libraries (components)

The software components (packages and their versions) named by findings, with how many are open and on how many
assets (**Scope › Libraries**). Takes the findings filters of section 6, such as `organization` or `asset`; since
1.1.13 another parameter answers 400 (section 1, "Unknown query parameters").

`GET /components/` · `finding.view` · not paged (at most 2,000 rows)

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/components/?organization=2&is_open=true"
```

```json
[
  {"component_name": "pyyaml", "component_version": "5.3", "total": 4, "active": 4, "duplicates": 0, "assets": 4,
   "max_priority": 699.54}
]
```

`GET /assets/{id}/components/` gives the same for one asset (`asset.view`).

### Software inventory

*(new in 1.1.15)* The software your organizations run, the assets it is installed on, and the CVEs that NVD lists for
each version (**Scope › Software**; [Software inventory and CVE matching](../assets/07-software-inventory.md)).
Components (above) are what scanners report; software is what you upload or add.

Who may call what: a software item is visible to whoever sees its organization or an asset it is installed on, and only
the installations on assets you can see are shown. Adding, changing and deleting software, uploads and `check/` need
`asset.edit` (for the organization, or on every asset concerned); `export/` needs `asset.export`; the settings and NVD
feed files need `config.settings` to change (the settings are readable by every signed-in user). Every list refuses an
unknown query key: `{"severty": ["Unknown filter. Use the filter keys of software."]}`. The keys are in
[2. Filter queries](02-filter-queries.md#44-software-keys). *(2.0.0)* On `/api/v3/` the software lists keep `product`:
there it is the software's product name (as in its CPE name), not an asset.

| Call | What it does |
|---|---|
| `GET /software/` | The software list, with the filters of the page, `ordering`, `limit`, `offset` |
| `GET /software/{id}/` | One item, with its installations |
| `GET /software/{id}/vulnerabilities/` | The CVEs of one item |
| `GET /software/summary/` | The tiles of the list, for the same filters |
| `GET /software/export/`, `GET /software/template/` | The list as an upload spreadsheet (CSV), the template |
| `GET /software/cpe-suggestions/` | CPE names that NVD data knows for a vendor and product |
| `POST /software/`, `PATCH /software/{id}/`, `DELETE /software/{id}/` | Add, change, delete an item (**changes data**) |
| `POST /software/check/`, `GET /software/status/` | **Check now** (202), the state of the checks and of the NVD data |
| `GET /software/cves/`, `GET /software/cves/{cve_id}/` | **Scope › Software › Vulnerabilities**: every CVE that affects your software / one CVE with its software and assets |
| `GET /software/uploads/`, `POST /software/uploads/`, `GET /software/uploads/{id}/`, `POST …/apply/`, `…/discard/`, `…/undo/` | Uploads (**changes data**) |
| `GET`, `PUT /software/settings/` | **Settings › Risk & matching › Software check** |
| `GET`, `POST /software/nvd-files/` | NVD feed files (servers without internet access) |

#### List software

`GET /software/` · the software you can see · sorted by highest severity first (`ordering=-severity`)

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/software/?organization=4&has_cves=true&match_basis=name&limit=1"
```

```json
{"count": 3, "next": "https://yaqiz.example.com/api/v3/software/?has_cves=true&limit=1&match_basis=name&offset=1&organization=4", "previous": null,
 "results": [
  {"id": 5, "organization": {"id": 4, "name": "Internal IT"}, "vendor": "Apache Software Foundation", "product": "HTTP Server",
   "version": "2.4.57", "cpe": "", "label": "Apache Software Foundation HTTP Server 2.4.57", "source": "upload",
   "checked_at": "2026-12-02T19:56:51.177094Z", "match_basis": "name", "data_state": "known", "no_data_reason": "",
   "cve_count": 5, "possible_count": 0, "kev_count": 0,
   "severity_counts": {"critical": 1, "high": 3, "medium": 1, "low": 0, "none": 0},
   "highest_cvss": 9.8, "highest_severity": "Critical",
   "installations": [{"id": 12, "asset": {"id": 16, "name": "srv02.example.com"}, "matched_by": "Asset name", "value": "srv02.example.com"}],
   "installation_count": 1, "can_edit": true}
 ]}
```

`match_basis` is `cpe` (matched by the CPE name) or `name` (**By name**: confirm it). `data_state` is `known` (checked
against NVD data), `no_data` (NVD has no data on the product, or could not be asked: `no_data_reason` says why, and the
CVEs are unknown, not none) or empty (not checked yet). `possible_count` counts the CVEs that may affect an item whose
version is unknown. `GET /software/{id}/` answers the same fields for one item.

#### The CVEs of one item

`GET /software/{id}/vulnerabilities/` · as the item · filters `status`, `known_exploited`, `severity`, `q` · sorted
by CVSS, highest first

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/software/5/vulnerabilities/?limit=1"
```

```json
{"count": 5, "next": "…", "previous": null, "results": [
  {"cve_id": "CVE-2024-38476", "status": "affected", "basis": "name", "range_text": "before 2.4.60",
   "criteria": "cpe:2.3:a:apache:http_server:*:*:*:*:*:*:*:*", "known_exploited": false, "severity": "Critical",
   "cvss_score": 9.8, "published": "2024-07-01T00:00:00Z", "first_seen": "2026-12-02T19:56:51.177094Z",
   "url": "https://nvd.nist.gov/vuln/detail/CVE-2024-38476"}
]}
```

`range_text` is the affected versions as the page shows them (**Affected versions (NVD)**); `status` is `affected` or
`possible` (**May be affected (version unknown)**).

#### The tiles of the list

`GET /software/summary/` · the same filters as the list

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/software/summary/?organization=4"
```

```json
{"items": 8, "affected": 6, "kev": 3, "possible": 1, "no_data": 0, "by_name": 3, "highest_cvss": 9.8,
 "highest_severity": {"critical": 1, "high": 5, "medium": 0, "low": 0}, "cves": 15, "kev_cves": 3,
 "check": {"running": false, "started_at": null, "last_check_at": "2026-12-02T19:57:11.144254Z", "checked_on": null},
 "nvd": {"cves": 18, "criteria": 18, "files_loaded": 1, "online_lookups": true, "lookups_available": true, "blocked": false,
         "last_lookup_at": null, "last_error_at": null, "error": "", "message": ""},
 "can_write": true, "can_export": true}
```

#### Add, change or delete an item (**changes data**)

`POST /software/` · `asset.edit` for the organization, or on every asset in `asset_ids`

| Field | Meaning |
|---|---|
| `organization`, `vendor`, `product` | required |
| `version` | empty, or `latest`: the version is unknown (**May be affected**) |
| `cpe` | a CPE 2.3 name (`cpe:2.3:a:vendor:product:version:…`); empty: matched by name |
| `asset_ids` | the assets it is installed on (of the same organization) |
| `owner`, `owner_group`, `notes` | user id, group id, text. *(2.1.0)* A team you may not look up is refused like an id that does not exist, as a person is |

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/software/" -d '{"organization": 4, "vendor": "Mozilla", "product": "Thunderbird", "version": "115.5.0", "asset_ids": [20], "notes": "Mail client"}'
```

```json
{"id": 10, "organization": {"id": 4, "name": "Internal IT"}, "vendor": "Mozilla", "product": "Thunderbird",
 "version": "115.5.0", "cpe": "", "label": "Mozilla Thunderbird 115.5.0", "source": "manual", "match_basis": "name",
 "installations": [{"id": 19, "asset": {"id": 20, "name": "laptop-063.example.com"}, "matched_by": "Chosen", "value": ""}]}
```

The same vendor, product and version twice in one organization is refused: `{"version": ["This software (vendor,
product and version) is in Internal IT already."]}`. `PATCH /software/10/` with `{"version": "115.6.0"}` records an
upgrade (the item is checked again); `DELETE /software/10/` answers 204.

CPE names that the NVD data at hand knows for a product, to confirm a match **By name**:

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/software/cpe-suggestions/?vendor=Apache%20Software%20Foundation&product=HTTP%20Server&version=2.4.57"
```

```json
{"results": [{"cpe": "cpe:2.3:a:apache:http_server:2.4.57:*:*:*:*:*:*:*", "part": "a", "vendor": "apache",
              "product": "http_server", "criteria": 5, "exact": true}]}
```

#### Check now and the state of the checks

`POST /software/check/` · `asset.edit` somewhere · body: `items` (ids; default: every item you can see), `lookups`
(`false`: match with the NVD data at hand) · answers 202, the check runs in the `worker` service

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/software/check/" -d '{"items": [5], "lookups": false}'
```

```json
{"queued": 1,
 "check": {"running": false, "started_at": null, "last_check_at": "2026-12-02T20:48:15.957727Z", "checked_on": null},
 "nvd": {"cves": 18, "criteria": 18, "files_loaded": 1, "online_lookups": true, "lookups_available": true, "blocked": true,
         "last_error_at": "2026-12-02T20:48:09.590137Z", "error": "Proxy error (services.nvd.nist.gov)",
         "message": "NVD cannot be reached from this server (Proxy error (services.nvd.nist.gov)). Software without NVD data shows why instead of \"no CVEs\". Allow the address in Settings › System settings › Outbound connections, or load NVD feed files (Settings › Software check)."}}
```

`GET /software/status/` (any signed-in user) answers `check`, `nvd` and the `settings`. In `nvd`, `blocked: true` with
`error` means the last lookup could not reach NVD (this test server had no internet access); `message` is the text the
pages show. `cves` and `criteria` count the NVD data the server holds; `files_loaded` the files loaded through the web
interface or the API.

#### Every CVE that affects your software

`GET /software/cves/` · the software you can see · filters `status`, `known_exploited`, `severity`, `organization`,
`asset`, `software`, `q`

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/software/cves/?known_exploited=true&status=affected"
```

`GET /software/cves/{cve_id}/` answers one CVE with the software it affects and the assets of each:

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/software/cves/CVE-2023-38831/"
```

```json
{"cve_id": "CVE-2023-38831", "severity": "High", "cvss_score": 7.8, "known_exploited": true,
 "published": "2023-08-23T00:00:00Z", "url": "https://nvd.nist.gov/vuln/detail/CVE-2023-38831",
 "software": [{"id": 3, "label": "RARLAB WinRAR 6.22", "version": "6.22", "organization": {"id": 4, "name": "Internal IT"},
               "status": "affected", "basis": "name", "range_text": "before 6.23",
               "assets": [{"id": 22, "name": "desktop-108.example.com"}, {"id": 23, "name": "desktop-121.example.com"},
                          {"id": 17, "name": "laptop-042.example.com"}]}],
 "affected_assets": 3}
```

In the list, `items` counts the software items the CVE concerns, `affected_items` those it affects, and `assets` their
assets.

#### Upload a software list (**changes data**)

An upload is checked first and written only when applied, as a change plan. `POST /software/uploads/` (multipart:
`file`, a CSV or Excel file of at most 10 MB, and an optional `name`) answers 201 with a draft and its `preview`;
`POST /software/uploads/{id}/apply/` writes it; `…/discard/` drops a draft; `…/undo/` creates a draft that reverses an
applied upload (apply it to undo). The columns are those of `GET /software/template/`: `software_id`, `vendor`,
`product`, `version`, `cpe`, `organization`, `owner`, `owner_group`, `installed_on`, `notes`, `delete`.

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" "$YQ/software/uploads/" -F "file=@vpn-client.csv" -F "name=VPN client rollout"
```

```json
{"id": 3, "name": "VPN client rollout", "file_name": "vpn-client.csv", "source": "file", "status": "draft",
 "summary": {"rows": 1, "items_created": 1, "items_updated": 0, "items_deleted": 0, "installations_added": 2,
             "installations_removed": 0, "versions_changed": 0, "errors": 0, "warnings": 0, "unmatched_hosts": 0},
 "preview": {"changes": [{"index": 0, "kind": "create_item", "rows": [2],
                          "fields": [{"field": "product", "from": "", "to": "Acme VPN Client"}, {"field": "version", "from": "", "to": "5.1.2"}],
                          "install": [{"asset_id": 17, "asset": "laptop-042.example.com", "how": "Asset name", "value": "laptop-042.example.com"},
                                      {"asset_id": 19, "asset": "laptop-055.example.com", "how": "Asset name", "value": "laptop-055.example.com"}]}],
             "errors": [], "warnings": [], "unmatched_hosts": []}}
```

`unmatched_hosts` lists the `installed_on` values that match no asset you can see, or several; the software is not
installed on them. Apply it, then undo it:

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" "$YQ/software/uploads/3/apply/"
```

```json
{"id": 3, "status": "applied", "applied_by": {"id": 1, "username": "admin"}, "applied_at": "2026-12-02T20:48:09.576018Z",
 "result": {"created": [9], "updated": [], "deleted": [], "assets": [17, 19]}}
```

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" "$YQ/software/uploads/3/undo/"
```

```json
{"id": 4, "name": "Undo: VPN client rollout", "source": "undo", "status": "draft", "inverse_of": 3,
 "summary": {"items_deleted": 1}}
```

Applying an upload checks its software against NVD in the background. `GET /software/uploads/?status=draft` lists the
drafts; `GET /software/export/?organization=4` downloads the list in the same format (uploading it again unchanged
changes nothing):

```text
software_id,vendor,product,version,cpe,organization,owner,owner_group,installed_on,notes,delete
4,7-Zip,7-Zip,23.01,cpe:2.3:a:7-zip:7-zip:23.01:*:*:*:*:*:*:*,Internal IT,,,laptop-017.example.com; laptop-055.example.com,,
8,Acme,Payroll Client,4.2,,Internal IT,,,laptop-042.example.com; laptop-055.example.com,In-house client,
```

#### Software check settings (**changes data**)

`GET /software/settings/` · any signed-in user · `PUT` or `PATCH` · `config.settings`

```bash
curl -s --cacert tls.crt -X PUT -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/software/settings/" -d '{"create_findings": true}'
```

```json
{"create_findings": true, "online_lookups": true, "updated": "2026-12-02T20:50:33.103715Z", "can_edit": true,
 "check": {"running": false, "started_at": null, "last_check_at": "2026-12-02T20:48:25.854932Z", "checked_on": null},
 "nvd": {"cves": 18, "criteria": 18, "files_loaded": 2, "online_lookups": true, "lookups_available": true, "blocked": true}}
```

Only `create_findings` and `online_lookups` can be changed; another field is refused:
`{"online_lookup": ["Unknown field. Use: create_findings, online_lookups."]}`. Switching `create_findings` brings every
asset's findings in line in the background ([Software check](../administration/09-software-check.md)).

#### NVD feed files (**changes data**)

`POST /software/nvd-files/` · `config.settings` · multipart `file`: `nvdcve-2.0-YYYY.json` or `.json.gz`, up to the
upload limit (200 MB) · answers 202; the `worker` service loads it. `GET /software/nvd-files/` lists the last 50 loads.
Larger files: `import_nvd_files` on the server ([1. Server commands](01-server-commands.md), section 3).

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" "$YQ/software/nvd-files/" -F "file=@nvdcve-2.0-2025.json.gz"
```

```json
{"id": 2, "file_name": "nvdcve-2.0-2025.json.gz", "size": 748, "status": "queued", "cves": 0, "criteria": 0,
 "rejected": 0, "error": "", "created": "2026-12-02T20:48:31.321113Z", "finished": null, "created_by": "admin"}
```

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/software/nvd-files/"
```

```json
{"results": [{"id": 2, "file_name": "nvdcve-2.0-2025.json.gz", "status": "done", "cves": 1, "criteria": 0, "rejected": 0,
              "error": "", "finished": "2026-12-02T20:48:31.335409Z", "created_by": "admin"}],
 "nvd": {"cves": 18, "criteria": 18, "files_loaded": 2}}
```

`status` is `queued`, `running`, `done` or `failed` (**Queued**, **Loading**, **Loaded**, **Failed**); a file loaded
again counts 0 `criteria`, as here: only new or changed criteria are written. Another file is refused: `{"file":
["Upload an NVD JSON 2.0 feed file: nvdcve-2.0-YYYY.json or nvdcve-2.0-YYYY.json.gz."]}`.

*(new in 1.1.16)* Each row has `source`: `upload` for a file loaded through this call or the web page, `command` for a
file loaded with `import_nvd_files` on the server, whose `created_by` is empty (**By** **Command line** on the page).
`files_loaded` counts both:

```json
{"results": [{"id": 1, "file_name": "nvdcve-2.0-2099.json.gz", "size": 670, "status": "done", "cves": 2, "criteria": 2,
              "rejected": 0, "error": "", "created": "2026-12-03T04:14:46.681131Z",
              "finished": "2026-12-03T04:14:46.780163Z", "created_by": null, "source": "command"}],
 "nvd": {"cves": 2, "criteria": 2, "files_loaded": 1}}
```

A command load stopped with Ctrl+C has `"status": "failed"` and `"error": "The load was stopped before the end."`.

---

## 4. Assessments and scans

An assessment (`assessment`) is a period of testing on one asset: a penetration test, or a **Pipeline** assessment for
a build pipeline (`pipeline` in the API). Each upload creates a scan (`scan`) in an assessment. Scanners (`scanner`)
and the names reports are uploaded with (`upload_format`) name the tools.

### List assessments

`GET /assessments/` · `assessment.view` (**Scope › Assessments**)

| Parameter | Meaning |
|---|---|
| `asset`, `organization` | ids, comma-separated |
| `status` | `planned`, `in_progress`, `on_hold`, `done`, `cancelled`, shown as **Planned**, **In progress**, **On hold**, **Done** and **Cancelled** (*2.0.0*; `/api/v2/` keeps `Not Started`, `In Progress`, `On Hold`, `Completed`, `Cancelled`, which `/api/v3/` refuses). *(1.1.29)* The removed statuses find the one they became: `Scheduled` finds `planned`, `Blocked` and `Waiting for Resource` find `on_hold` |
| `assessment_type` | `manual` or `pipeline`, shown as **Manual** or **Pipeline** (*2.0.0*; `Interactive` and `CI/CD` on `/api/v2/`) |
| `active` | `true`: not done or cancelled |
| `overdue` | `true`: still running after its end date |
| `name`, `q`, `lead`, `tags`, `created_past_days` | name contains, text search, owner user ids (**Owner**), tags, created within n days |
| `o` | `name`, `target_start`, `target_end`, `created`, `status`, `open_findings` |

Since 1.1.13 another parameter answers 400 ("Unknown filter. Use the filter keys of assessments."; before 1.1.29
"… of engagements.").

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/assessments/?asset=6&active=true"
```

```json
{"count": 2, "next": null, "previous": null, "results": [
  {"id": 6, "name": "CI/CD Pipeline", "asset": 6, "asset_name": "Web shop", "organization": 2, "organization_name": "Retail",
   "assessment_type": "pipeline", "status": "in_progress", "target_start": "2026-06-01", "target_end": "2027-05-31",
   "lead": 2, "is_active": true, "scan_count": 4, "total_findings": 61, "open_findings": 18, "remediated_findings": 39,
   "critical_findings": 3}
]}
```

*(new in 2.1.0)* `total_findings` and `remediated_findings` count as they do for an organization (section 3): every
finding, and the fixed ones.

### Create an assessment (**changes data**)

`POST /assessments/` · `assessment.add` on the asset

| Field | Meaning |
|---|---|
| `asset`, `name` | required |
| `target_start`, `target_end` | the planned period (**Starts**, **Ends**), `YYYY-MM-DD` (default: today) |
| `assessment_type` | `manual` (default, **Manual**) or `pipeline` (**Pipeline**) |
| `status`, `lead`, `description`, `tags` | optional; `lead` is a user id (**Owner**), *(2.0.3)* of a person you may look up. `status` takes the five values above. *(2.0.0)* Only those: `Scheduled`, `Blocked` and `Waiting for Resource`, which `/api/v2/` still accepts and stores as `Not Started` and `On Hold`, are refused |
| `version`, `branch`, `commit`, `build`, `repository_url` | optional build details (**Branch**, **Commit**, **Repository URL** …) |
| `dedupe_within_assessment` | `true`: findings are only matched with findings of this assessment (**Match findings within this assessment only**) |

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/assessments/" -d '{"asset": 15, "name": "Q1 penetration test", "assessment_type": "manual", "status": "planned", "target_start": "2027-01-11", "target_end": "2027-01-22", "lead": 2}'
```

```json
{"id": 28, "name": "Q1 penetration test", "asset": 15, "asset_name": "Loyalty App", "assessment_type": "manual",
 "status": "planned", "target_start": "2027-01-11", "target_end": "2027-01-22", "lead": 2, "is_active": true}
```

### Change, finish or reopen an assessment (**changes data**)

`PATCH /assessments/{id}/` changes fields; `POST /assessments/{id}/close/` sets it to `done` (**Done**, the
**Finish assessment** button); `POST /assessments/{id}/reopen/` sets it back to `in_progress` (**In progress**) ·
`assessment.edit` on the asset

```bash
curl -s --cacert tls.crt -X PATCH -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/assessments/28/" -d '{"status": "in_progress", "target_end": "2027-01-29"}'
```

```json
{"id": 28, "status": "in_progress", "target_end": "2027-01-29"}
```

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" "$YQ/assessments/28/close/"
```

```json
{"id": 28, "status": "done", "closed_at": "2026-11-30T09:52:30.114000Z", "is_active": false}
```

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" "$YQ/assessments/28/reopen/"
```

```json
{"id": 28, "status": "in_progress", "closed_at": null, "is_active": true}
```

`DELETE /assessments/{id}/` (`assessment.delete`) deletes an assessment with its scans and findings. *(1.1.30)* The
asset also loses the locations that only those findings reported (section 3, "Locations").

### List scans

`GET /scans/` · `scan.view` (**Scope › Scans**)

| Parameter | Meaning |
|---|---|
| `assessment`, `asset`, `organization` | ids, comma-separated |
| `scanner` | scanner ids or names (`Trivy`; *1.1.29:* an earlier name such as `Trivy Scan` works too) |
| `category` | scanner category: `SAST`, `DAST`, `SCA`, `Container`, `Infrastructure`, `Secrets`, `Cloud`, `IaC`, `Mobile`, `API`, `Pentest`, `Other` |
| `title`, `q`, `tags`, `created_past_days` | title contains, text search, tags, created within n days |
| `o` | `created`, `title`, `upload_format`, `open_findings` |

Since 1.1.13 another parameter answers 400 ("Unknown filter. Use the filter keys of scans."; before 1.1.29
"… of tests.").

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/scans/?assessment=6"
```

```json
{"count": 4, "next": null, "previous": null, "results": [
  {"id": 20, "title": "SCA pipeline scan", "assessment": 6, "assessment_name": "CI/CD Pipeline", "asset": 6,
   "asset_name": "Web shop", "scanner": 75, "scanner_name": "Trivy", "category": "Container",
   "upload_format": "Trivy", "total_findings": 14, "open_findings": 7, "duplicate_findings": 0}
]}
```

### Create a scan by hand (**changes data**)

For findings entered by hand (section 6). Uploads create their scans themselves.

`POST /scans/` · `scan.add` on the asset

| Field | Meaning |
|---|---|
| `assessment`, `scanner` | required: the assessment id and a scanner id from `GET /scanners/` |
| `title`, `description`, `environment`, `lead`, `target_start`, `target_end`, `tags` | optional (`environment` is an id from `GET /environments/`) |

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/scans/" -d '{"assessment": 28, "scanner": 23, "title": "Manual web application test", "target_start": "2027-01-11T08:00:00Z", "target_end": "2027-01-22T17:00:00Z"}'
```

```json
{"id": 50, "title": "Manual web application test", "assessment": 28, "asset": 15, "asset_name": "Loyalty App",
 "scanner": 23, "scanner_name": "Generic findings file", "upload_format": "Generic findings file"}
```

### Uploads of a scan

The upload history of one scan: each upload and scan update with its counts (the **Upload history** tab of the scan
page).

`GET /scans/{id}/uploads/` · `scan.view`

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/scans/20/uploads/"
```

```json
[
  {"id": 52, "scan": 20, "upload_type": "update", "created": "2026-11-15T02:10:00Z", "created_by_name": "ci-pipeline",
   "file_name": "trivy.json", "created_count": 1, "closed_count": 2, "reactivated_count": 0, "untouched_count": 11,
   "status": "completed"}
]
```

### Scanners and scan types

A scanner (`scanner`) is a tool as Yaqiz counts it (the **Scanner** filter, the `scanner` key); `upload_format` is
the name a report is uploaded with. *(1.1.29)* Each parser has one scanner, and the scan type is the scanner's name:
`Trivy`, `ZAP`, `Generic findings file`, `SARIF (any tool)` … The names of 1.1.28 (`Trivy Scan`, `ZAP Scan`,
`Generic Findings Import` …) are its `aliases`: they still upload, and the filters find the scanner by them. Scanners
are managed under **Settings › Lists & fields › Scanners**. `static_tool` and `dynamic_tool` stay in the answer, but the
form no longer shows them *(1.1.29)*.

`GET /scanners/` · any signed-in user · filters `q`, `category`, `active`, `in_use=true` (used by scans you can see)

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/scanners/?in_use=true"
```

```json
{"count": 5, "next": null, "previous": null, "results": [
  {"id": 75, "name": "Trivy", "static_tool": true, "dynamic_tool": false, "active": true, "category": "Container",
   "parser_key": "trivy", "scan_count": 18}
]}
```

`GET /upload-formats/` lists the scanners a report can be uploaded with (143 parsers, plus the custom formats that are
turned on), with the file types each reads and, in `aliases`, the earlier names it also accepts · any signed-in user

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/upload-formats/"
```

```json
[
  {"name": "Trivy", "aliases": ["Trivy Scan"], "key": "trivy", "category": "Container", "file_types": [".json"],
   "description": "Aqua Trivy JSON output: OS/library vulnerabilities, IaC misconfigurations and secrets (image, fs, repo, config and k8s scans).",
   "static": true, "dynamic": false}
]
```

A custom format is listed by its scanner name, `<label> (custom format)` *(1.1.29; before,
`Universal Parser - <label>`)*.

`GET /environments/` lists the environments a scan or an upload can name (`Development`, `Production`, …).

### Custom formats

A custom format reads the report of a tool Yaqiz has no parser for: it says which column or key fills which finding
field (**Intake › Custom formats**). Once it is active, reports are uploaded with its `upload_format`.

`GET /custom-formats/` (filters `active`, `file_type`, `q`) · any signed-in user; `POST /custom-formats/`, `PATCH` and
`DELETE /custom-formats/{id}/` (**changes data**) · `config.parsers` (Manage custom formats)

| Field | Meaning |
|---|---|
| `label` | required, unique: the name of the format |
| `file_type` | required: `CSV`, `JSON`, `XML` or, *(new in 2.2.0)*, `XLSX` (Excel) |
| `items_path` | where the findings are in a JSON report (the key of the list, for example `report.issues`) or the element name of one finding in XML; empty for CSV and Excel, where every row is a finding |
| `mappings` | required: a list of `{"field": …, "path": …}`, each finding field once. `title`, `severity` and `description` must be mapped. `path` is a column or a key, or a list of them |
| `transform` in a mapping | *(new in 2.2.0)* changes the value while it is read: one operation or a list of up to 8, in order (below) |
| `severity_mapping`, `default_severity` | the report's severity words and what each becomes; the severity of findings without one (default `Info`) |
| `status_mapping` | *(new in 2.2.0)* the values of the mapped `status` field and what each becomes: `open`, `mitigated` (fixed) or `false_positive`. Write a value in lower case to match any letter case. Values that are not listed say nothing about the status |
| `active`, `static_tool`, `dynamic_tool` | optional |

`GET /custom-formats/fields/` lists the finding fields a mapping can fill. The operations of a `transform`:

| Operation | What it does |
|---|---|
| `"strip"`, `"lower"`, `"upper"`, `"title"` | removes spaces at both ends; changes the letter case |
| `{"replace": ["from", "to"]}` | replaces a text |
| `{"split": " ", "index": 0}` | cuts the value at the separator and keeps one part (0 is the first, -1 the last) |
| `{"regex": "CVE-\\d{4}-\\d+", "group": 0}` | keeps what the pattern finds, or one group of it; at most 200 characters |
| `{"date": "%Y-%m-%d"}` | writes a date in this form |

An Excel list whose State column holds New, Fixed or Rejected, and whose Host column has a remark after the name:

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/custom-formats/" -d '{"label": "Audit list", "file_type": "XLSX", "mappings": [{"field": "title", "path": "Observation", "transform": "strip"}, {"field": "severity", "path": "Rating"}, {"field": "description", "path": "Details"}, {"field": "status", "path": "State", "transform": "lower"}, {"field": "endpoints", "path": "Host", "transform": [{"split": " ", "index": 0}, "lower"]}], "severity_mapping": {"P1": "Critical", "P2": "High", "P3": "Medium"}, "status_mapping": {"new": "open", "fixed": "mitigated", "rejected": "false_positive"}}'
```

```json
{"id": 1, "label": "Audit list", "file_type": "XLSX", "active": true, "items_path": "",
 "severity_mapping": {"P1": "Critical", "P2": "High", "P3": "Medium"},
 "status_mapping": {"new": "open", "fixed": "mitigated", "rejected": "false_positive"},
 "default_severity": "Info", "upload_format": "Audit list (custom format)", "revision": 1}
```

A row "P2, New, PORTAL01.example.com (DMZ)" becomes an open High finding on `portal01.example.com`. Before you save a
format, `POST /custom-formats/preview/` (multipart: a sample `file` with `file_type`, `items_path`, `mappings`,
`severity_mapping`, `status_mapping` and `default_severity`, the objects as JSON text) answers the number of findings
it reads and the first 25; `POST /custom-formats/detect/` with a sample `file` lists the columns or keys it has. Both
need `config.parsers` and save nothing.

---

<a name="5-imports"></a>

## 5. Uploads

Uploads read a scanner report and create or update findings: deduplicated, enriched, scored and given an SLA due
date. The same options as **Intake › Upload scan**, whose **Automate from a pipeline** card shows the matching `curl`
command. `POST /upload/` is **Upload scan** (a new scan) and `POST /upload/update/` is **Update scan**. Uploads are
`multipart/form-data`; reports up to `YQ_MAX_UPLOAD_MB` (200 MB by default).

*(1.1.29)* `upload_format` takes the scanner's name (`Trivy`, `ZAP`, `Generic findings file` …), as
`GET /upload-formats/` lists it. The earlier names still work, in any letter case: `upload_format=Trivy Scan` uploads to
the scanner **Trivy**. The answers name the scanner the new way (`"upload_format": "Trivy"`). *(2.0.0)* A pipeline
written for 1.x (`/api/v2/import-scan/`, `/api/v2/reimport-scan/`, `scan_type`, `engagement_name`, `test` …) keeps
working only while the 1.x API for scripts is on: move it to the names below.

### The upload options

| Field | Meaning |
|---|---|
| `file`, `upload_format` | required: the report and its scanner, as `GET /upload-formats/` names it (or one of its `aliases`), in any letter case |
| `assessment` | the assessment id to upload into, **or** the names below |
| `organization_name`, `asset_name`, `assessment_name` | the destination by name, in any letter case: the exact name first, else the only one of that name (`web shop` is the asset **Web shop**) |
| `create_missing` | `true`: create the organization, asset and assessment when missing (needs `asset.add` / `assessment.add`) |
| `scan_name` | the scan's title (default: the scanner's name) |
| `scan_date` | `YYYY-MM-DD`: the date of new findings (default: each finding's date in the report, else today) |
| `minimum_severity` | `Info` (default), `Low`, `Medium`, `High` or `Critical`: lower ones are skipped |
| `active`, `confirmed` | force the status of new findings (open, confirmed) |
| `tags`, `tag_findings` | tags for the scan (comma-separated), also put on its findings when `true` |
| `environment`, `version`, `branch`, `commit`, `build`, `service`, `repository_url` | build details recorded on the scan |
| `close_missing` | `true`: close the findings of earlier uploads of this scanner in the assessment that the report no longer lists (default for scan updates) |
| `keep_closed` | `true`: a closed finding found again stays closed |
| `bundle_by` | `component_name`, `component_name+component_version`, `file_path` or `finding_title`: put findings in bundles; ignored while **Bundles** is off under **Settings › System settings** |
| `dedupe_within_assessment` | `true`: match only within the assessment |
| `push_to_tracker` | `true`: open tickets in the mapped issue tracker for the new findings |
| `dry_run` | *(new in 2.1.0)* `true`: answer what the upload would do and change nothing ("Preview an upload", below) |
| `background_upload` | `true` / `false`: run in the background worker; left out, **Background uploads from the API** in **Settings › System settings** (section **Uploads**) decides. Reports over 8 MB always run in the background (`YQ_SYNC_IMPORT_MB`) |

Other options are ignored, so scripts written for other tools' import APIs keep working. *(2.0.0)* A 1.x name is
refused with the v3 name to use (`{"scan_type": ["Not a v3 field: use upload_format."]}`), and so are `product_name`,
`product_type_name` and `push_to_jira`, which `/api/v2/` reads as `asset_name`, `organization_name` and
`push_to_tracker`.

### Upload a report (**changes data**)

Creates a new scan on every call (**Upload scan**). Use it for one-off reports; pipelines update their scan instead
(`/upload/update/`, below).

`POST /upload/` · `upload.scan` on the asset (Analyst and Uploader hold it)

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" "$YQ/upload/" -F "file=@trivy-report.json" -F "upload_format=Trivy" -F "organization_name=Retail" -F "asset_name=Web shop" -F "assessment_name=Container scans" -F "create_missing=true" -F "minimum_severity=Low"
```

```json
{
  "scan_id": 51,
  "scan": 51,
  "assessment_id": 29,
  "asset_id": 6,
  "organization_id": 2,
  "upload_format": "Trivy",
  "scan_upload_id": 230,
  "statistics": {
    "created": {"critical": 2, "high": 2, "medium": 1, "low": 0, "info": 0, "total": 5},
    "closed": {"critical": 0, "high": 0, "medium": 0, "low": 0, "info": 0, "total": 0},
    "reactivated": {"critical": 0, "high": 0, "medium": 0, "low": 0, "info": 0, "total": 0},
    "untouched": {"critical": 0, "high": 0, "medium": 0, "low": 0, "info": 0, "total": 0},
    "duplicates": 0
  },
  "dedupe_complete": true
}
```

Answers: 201 uploaded; 202 queued in the background (see "Background uploads" below); 400 a field problem, such as
an unknown `upload_format` (`Unknown scanner '…'.`; before 1.1.29 `Unknown scan type '…'.`) or a report the parser cannot
read (`{"file": ["…"], "detail": "Could not parse the report: …"}`); 403 not allowed; 404 the assessment, asset or
organization does not exist or you may not see it.

Names match in any letter case, so `asset_name=web SHOP` uploads to **Web shop** instead of creating a second asset. A
new organization, asset or assessment is created only when no name matches. Two refusals name the problem:

* several names that differ only in letter case, and none matches exactly: `{"asset_name": ["Several assets are named
  'web shop' in different letter cases: 'Web shop' (Retail), 'WEB SHOP' (Payments Platform). Use the exact name."],
  "detail": "…"}`;
* the asset belongs to another organization than `organization_name`: `{"organization_name": ["Asset 'Web shop'
  belongs to organization 'Retail', not 'Data Platform'. Use that organization or another asset name."], "detail":
  "…"}`.

### Preview an upload *(new in 2.1.0)*

What an upload or a scan update would do, without doing it (**Preview changes** on **Upload scan**). Send the same
request with `dry_run=true`: Yaqiz reads the report, matches its findings and answers the counts. Nothing is stored: no
scan, no finding, no upload in the history, and no alert, ticket or playbook run.

`POST /upload/` or `POST /upload/update/` with `dry_run=true` · `upload.scan` on the asset, as for the upload itself

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" "$YQ/upload/update/" -F "file=@trivy-report.json" -F "upload_format=Trivy" -F "scan=51" -F "dry_run=true"
```

```json
{
  "dry_run": true,
  "statistics": {
    "created": {"critical": 0, "high": 1, "medium": 0, "low": 0, "info": 0, "total": 1},
    "closed": {"critical": 0, "high": 0, "medium": 1, "low": 0, "info": 0, "total": 1},
    "reactivated": {"critical": 0, "high": 0, "medium": 0, "low": 0, "info": 0, "total": 0},
    "untouched": {"critical": 2, "high": 2, "medium": 0, "low": 0, "info": 0, "total": 4},
    "duplicates": 0
  },
  "asset_created": false
}
```

The answer is 200 and holds no ids. `asset_created` is `true` when the upload would create the asset
(`create_missing=true`), and `warnings` lists what the upload would warn about, if anything. The preview is answered at
once, whatever `background_upload` says, so the report may have at most 8 MB (`YQ_SYNC_IMPORT_MB`); a larger one answers
400: `{"file": ["A preview is only available for reports under 8 MB. Import the report to apply it instead."], …}`. A
script can stop here when `closed.total` is higher than it expects. The preview of a report for many assets is described
under "One report for many assets: check first".

### Update a scan (**changes data**)

Updates an existing scan (**Update scan**): new findings are added, findings the report no longer lists are closed as
fixed, fixed findings that come back are reopened. Give the `scan` id, or the names: then Yaqiz updates the newest
scan of that scanner in the assessment (with that `scan_name`, if given), or creates it on the first run. This is the
call for pipelines.

*(changed in 2.1.0)* The update follows the state the report itself gives a finding: one it marks as fixed, a false
positive or not open is closed (it counts under `closed`), or stays closed. Before, such a finding stayed open or was
reopened. A finding that is `Fixed` or `Inactive` in Yaqiz and that the report lists as open is reopened, unless
`keep_closed=true`; before 2.1.0 an `Inactive` one stayed inactive. Findings that are a false positive, out of scope, an
accepted risk or a duplicate in Yaqiz stay as they are.

`POST /upload/update/` · `upload.scan` on the asset

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" "$YQ/upload/update/" -F "file=@trivy-report.json" -F "upload_format=Trivy" -F "scan=51"
```

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" "$YQ/upload/update/" -F "file=@trivy-report.json" -F "upload_format=Trivy" -F "organization_name=Retail" -F "asset_name=Web shop" -F "assessment_name=Container scans" -F "create_missing=true" -F "commit=9f2c1ab"
```

```json
{"scan_id": 51, "assessment_id": 29, "asset_id": 6, "upload_format": "Trivy", "scan_upload_id": 232,
 "statistics": {"created": {"total": 0}, "closed": {"total": 0}, "reactivated": {"total": 0},
                "untouched": {"critical": 2, "high": 2, "medium": 1, "low": 0, "info": 0, "total": 5}, "duplicates": 0}}
```

### Background uploads

With `background_upload=true`, a report over 8 MB, or **Background uploads from the API** switched on, the upload is
queued: the answer is 202 and the upload runs in the `worker` service. *(new in 1.1.14)* A call with an API token
follows **Background uploads from the API** when it does not send `background_upload`; an upload started in the web
interface follows **Background uploads from the UI**.

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" "$YQ/upload/update/" -F "file=@trivy-report.json" -F "upload_format=Trivy" -F "scan=51" -F "background_upload=true"
```

```json
{"background_upload": true, "status": "queued", "task_id": "7c1d0e52-0000-4000-8000-00000000a1b2",
 "message": "The scan is processing in the background."}
```

The target and your permissions are checked before the 202, so a refused upload is refused by this request. There is
no API to look a `task_id` up. To follow the upload:

* the alert the uploading account receives when it ends: `Background scan upload finished: <scanner>` (for a scan
  update `Background scan update finished: <scanner>`), or `Background scan upload failed` (`Background scan update
  failed`) with the reason (bell icon; `GET /alerts/`). Before 1.1.29 they read `Background import finished: <scan
  type>` and `Background import failed`, and the message of the 202 read "The import is processing in the background.";
* the upload history: `GET /scan-uploads/?scan=51` shows the new upload once it has run;
* on the server, `docker compose logs --since 10m worker` (see [1. Server commands](01-server-commands.md), section 6).

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/alerts/?unread=true&limit=5"
```

```json
{"count": 3, "next": null, "previous": null, "results": [
  {"id": 1184, "title": "Background scan update finished: Trivy", "description": "0 new, 0 closed", "url": "/scans/51",
   "source": "system", "event": "scan_added", "created": "2026-11-30T10:02:51.752223Z", "read": false}
]}
```

### One report for many assets: check first (Many assets)

**Many assets** on **Upload scan**: one report that covers many servers (a Nessus, Qualys or OpenVAS export, or a
findings spreadsheet with a host column) is uploaded once, and each host's findings go to that host's own asset. Hosts
are matched to the assets you may upload to by IP address, host name, an IP address in the asset's description or
the short host name. *(new in 1.1.14)* The IP addresses and host names of the asset inventory count, and a finding on a
service of a server goes on to the application whose port, host name or URL path fits it. With `dry_run=true`, Yaqiz
answers which host goes to which asset and uploads nothing: always check first.

`POST /upload/split/` · `upload.scan` on each asset; `asset.add` in the organization of `unmatched_organization`

| Field | Meaning |
|---|---|
| `file`, `upload_format`, `assessment_name` | required: the assessment each asset's findings go to (created on assets that lack it) |
| `dry_run` | `true`: answer the matches and upload nothing |
| `organizations` | organization ids, comma-separated: match only assets of these organizations |
| `unmatched` | `skip` (default): leave out hosts that match no asset; `create`: create an asset for each, named after the host |
| `unmatched_organization` | with `unmatched=create`: the organization id of the new assets |
| `unmatched_asset_type` | *(new in 1.1.15)* with `unmatched=create`: `server` or `endpoint`, the type of the new assets. Left out, they get no type (the web page sends `server` unless you choose **Endpoints**) |
| other upload options | as for `/upload/` (`scan_date`, `minimum_severity`, `tags`, `close_missing`, …) |

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" "$YQ/upload/split/" -F "file=@quarterly-scan.csv" -F "upload_format=Generic findings file" -F "assessment_name=Quarterly infrastructure scan" -F "organizations=4" -F "dry_run=true"
```

```json
{
  "dry_run": true,
  "upload_format": "Generic findings file",
  "assessment_name": "Quarterly infrastructure scan",
  "totals": {"findings": 8, "assets": 3, "matched_findings": 6, "unmatched_findings": 2, "ambiguous_findings": 0,
             "refused_findings": 0, "new_assets": 0, "created": 0, "closed": 0, "duplicates": 0, "imported_assets": 0},
  "assets": [
    {"asset_id": 14, "asset": "Build Infrastructure", "organization": "Internal IT", "findings": 2,
     "severities": {"critical": 1, "high": 0, "medium": 1, "low": 0, "info": 0}, "hosts": ["192.0.2.202"],
     "matched_by": "Existing location", "assessment_exists": false, "new_asset": false}
  ],
  "unmatched": [{"host": "203.0.113.17", "findings": 1, "new_asset": null},
                {"host": "storefront.retail.example.com", "findings": 1, "new_asset": null}],
  "ambiguous": [],
  "refused": []
}
```

`matched_by` says how each asset was found: `IP address`, `Host name`, `Existing location` (a location the asset has
from earlier uploads), `IP address in description`, `Short host name`, `Asset column` or `New asset`; *(new in 1.1.14)*
also `IP address (asset inventory)`, `Host name (asset inventory)`, `Short host name (asset inventory)`,
`Host name of an application` and `IP address of an application`. `unmatched` hosts match no asset; `ambiguous` hosts
fit several assets (`candidates`) and are not uploaded; `refused` assets are ones you may not upload to.

*(new in 1.1.14)* An application's row has `server` (the server its findings were matched to) and a `matched_by` such
as `Application port 8443`, `Application host name hr.example.com` or `Application URL https://192.0.2.20/intranet`.
`warnings` lists what keeps findings from their asset: `shared_host` (an address or host name of several assets: its
findings are left out) and `same_identifier` (applications of one server with the same identifier: those findings stay
on the server), each with a `message` and the number of `findings`:

```json
{
  "assets": [
    {"asset_id": 16, "asset": "Payroll API", "organization": "Internal IT", "findings": 1, "hosts": ["192.0.2.20", "srv01.example.com"],
     "matched_by": "Application port 8443", "server": "srv01.example.com", "assessment_exists": false, "new_asset": false},
    {"asset_id": 15, "asset": "srv01.example.com", "organization": "Internal IT", "findings": 1, "hosts": ["192.0.2.20", "srv01.example.com"],
     "matched_by": "IP address (asset inventory)", "server": null, "assessment_exists": false, "new_asset": false}
  ],
  "warnings": [
    {"code": "same_identifier", "server": "srv01.example.com", "applications": ["Payroll API", "Timesheets"], "identifier": "port 8443", "findings": 2,
     "message": "Payroll API and Timesheets on srv01.example.com share the port 8443 and cannot be told apart: 2 findings stay on the server. Give each application its own port, host name or URL path."}
  ]
}
```

#### A check in the background

*(new in 1.1.14)* A report larger than `YQ_SYNC_IMPORT_MB` (8 MB by default), or a check sent with
`background_upload=true`, is checked by the `worker` service. `dry_run=true` then answers **202** with the address of
the check, also in the `Location` header:

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" "$YQ/upload/split/" -F "file=@quarterly-scan.csv" -F "upload_format=Generic findings file" -F "assessment_name=Quarterly infrastructure scan" -F "dry_run=true" -F "background_upload=true"
```

```json
{"dry_run": true, "background_check": true, "status": "queued", "check_id": 1,
 "check_url": "https://yaqiz.example.com/api/v3/upload/split/checks/1/",
 "message": "The matches are checked in the background. GET check_url until its status is done: its result is the preview."}
```

`GET /upload/split/checks/{id}/` · the person who started it (superusers: every check; others get 404)

Ask every few seconds until `status` is `done` or `failed` (`queued` and `running` before). Once done, `result` is the
preview, the same body as a check that answers 200; a failed check has the reason in `error`:

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/upload/split/checks/1/"
```

```json
{"id": 1, "status": "done", "upload_format": "Generic findings file", "file_name": "quarterly-scan.csv", "file_size": 998,
 "created": "2026-12-02T15:43:38.385259Z", "started": "2026-12-02T15:43:38.389723Z", "finished": "2026-12-02T15:43:38.411878Z",
 "error": "",
 "result": {"dry_run": true, "totals": {"findings": 7, "assets": 6, "matched_findings": 6, "unmatched_findings": 1},
            "assets": [{"asset": "HR Portal", "matched_by": "Application host name hr.example.com", "server": "srv01.example.com"}],
            "unmatched": [{"host": "192.0.2.30 (srv09.example.com)", "findings": 1}], "ambiguous": [], "refused": [], "warnings": []}}
```

`DELETE /upload/split/checks/{id}/` cancels and removes a check (204; a queued check is then not run); the web
page does so when you leave it. Checks older than a day are removed when a new one starts. Nothing is uploaded by a
check: send the same request without `dry_run` to upload. In 1.1.13, `dry_run=true` with a report larger than 8 MB
answered 400 `too_large_to_check`.

*(new in 1.1.15)* Hosts that match no asset created as endpoints: each asset row carries `asset_type`, and the new
asset is marked `new_asset` (the preview shows **New endpoint**):

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" "$YQ/upload/split/" -F "file=@endpoints-scan.csv" -F "upload_format=Generic findings file" -F "assessment_name=Endpoint scan" -F "organizations=4" -F "unmatched=create" -F "unmatched_organization=4" -F "unmatched_asset_type=endpoint" -F "dry_run=true"
```

```json
{
  "dry_run": true,
  "totals": {"findings": 2, "assets": 2, "matched_findings": 2, "unmatched_findings": 0, "new_assets": 1},
  "assets": [
    {"asset_id": 17, "asset": "laptop-042.example.com", "organization": "Internal IT", "findings": 1,
     "hosts": ["laptop-042.example.com"], "matched_by": "Host name", "new_asset": false, "server": null, "asset_type": "endpoint"},
    {"asset_id": null, "asset": "laptop-090.example.com", "organization": "Internal IT", "findings": 1,
     "hosts": ["laptop-090.example.com"], "matched_by": "New asset", "new_asset": true, "server": null, "asset_type": "endpoint"}
  ]
}
```

Another value is refused: `{"unmatched_asset_type": ["\"laptop\" is not a type for new assets. Use server or endpoint."]}`.
Every upload sets the **Last seen** of the assets it reports (section 3, "Endpoints and asset types").

### One report for many assets: upload (**changes data**)

The same request without `dry_run`. It answers 201 with each asset's scan and counts, or 202 when it was queued (more
than 300 assets, a report over 8 MB, or background uploads switched on): the alert `Upload finished: <scanner> on <n>
assets` tells when it is done (`Import finished: …` before 1.1.29).

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" "$YQ/upload/split/" -F "file=@quarterly-scan.csv" -F "upload_format=Generic findings file" -F "assessment_name=Quarterly infrastructure scan" -F "organizations=4"
```

```json
{
  "dry_run": false,
  "totals": {"findings": 8, "assets": 3, "matched_findings": 6, "unmatched_findings": 2, "created": 6, "closed": 0,
             "imported_assets": 3},
  "assets": [
    {"asset_id": 14, "asset": "Build Infrastructure", "organization": "Internal IT", "findings": 2,
     "matched_by": "Existing location", "scan_id": 52,
     "statistics": {"created": {"total": 2}, "closed": {"total": 0}}, "error": null}
  ],
  "unmatched": [{"host": "203.0.113.17", "findings": 1, "new_asset": null}]
}
```

### Name each finding's asset: the Asset column

When the report itself says which asset each finding belongs to (a penetration test spreadsheet, for example), add an
**Asset** column to a spreadsheet of the scanner **Generic findings file** (CSV, Excel or Word), or an `"asset"` field
to each finding of the JSON format. With **Many assets**, a finding goes to the asset of exactly that name, in any
letter case, whatever its hosts; a name that several assets share is ambiguous, and a name no asset has falls back to
the finding's hosts. An upload to one asset ignores the column.

```text
Title,Severity,Asset,Url,Description,Mitigation,UniqueIdFromTool
PT-01: Stored XSS in product reviews,High,Storefront,https://shop.retail.example.com/reviews,A review text is shown …,Encode review text on output …,PT-01
PT-03: Payment of another customer readable by id,Critical,Payments API,,GET /v2/payments/{id} returns …,Check that the payment belongs to the caller.,PT-03
```

The same findings in JSON:

```json
{"findings": [
  {"title": "PT-01: Stored XSS in product reviews", "severity": "High", "asset": "Storefront",
   "endpoints": ["https://shop.retail.example.com/reviews"], "unique_id_from_tool": "PT-01"},
  {"title": "PT-03: Payment of another customer readable by id", "severity": "Critical", "asset": "Payments API",
   "unique_id_from_tool": "PT-03"}
]}
```

Saved as `q4-pentest.json`, the JSON is checked like the spreadsheet:

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" "$YQ/upload/split/" -F "file=@q4-pentest.json" -F "upload_format=Generic findings file" -F "assessment_name=Q4 penetration test" -F "dry_run=true"
```

```json
{"dry_run": true, "totals": {"findings": 2, "assets": 2, "matched_findings": 2, "unmatched_findings": 0},
 "assets": [{"asset_id": 1, "asset": "Payments API", "organization": "Payments Platform", "findings": 1, "matched_by": "Asset column"},
            {"asset_id": 7, "asset": "Storefront", "organization": "Retail", "findings": 1, "matched_by": "Asset column"}]}
```

Here a row of the spreadsheet names `Partner Portal`, which no asset has, and has no host: `unmatched=create`
creates the asset in organization 2:

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" "$YQ/upload/split/" -F "file=@q4-pentest.csv" -F "upload_format=Generic findings file" -F "assessment_name=Q4 penetration test" -F "unmatched=create" -F "unmatched_organization=2"
```

```json
{
  "dry_run": false,
  "totals": {"findings": 6, "assets": 5, "matched_findings": 6, "unmatched_findings": 0, "new_assets": 1, "created": 6,
             "imported_assets": 5},
  "assets": [
    {"asset_id": 12, "asset": "Corporate VPN", "organization": "Internal IT", "findings": 1, "matched_by": "Asset column",
     "scan_id": 55, "error": null},
    {"asset_id": 16, "asset": "Partner Portal", "organization": "Retail", "findings": 1, "matched_by": "New asset",
     "new_asset": true, "scan_id": 58, "error": null}
  ],
  "unmatched": [],
  "ambiguous": []
}
```

An empty template of the spreadsheet format, with its instructions: `GET /upload-formats/generic-template/?kind=csv`
(also `xlsx` or `docx`).

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/upload-formats/generic-template/?kind=xlsx" -o yaqiz-findings-template.xlsx
```

### Generic findings file: host columns and scanner exports

*(new in 1.1.13)* A spreadsheet (CSV or Excel) of the scanner **Generic findings file** without a `Host` column takes
each row's host from these columns, so that **Many assets** matches the row to its asset:

| Columns (any letter case, spaces ignored) | Read as |
|---|---|
| `IP`, `IP Address`, `IP Addresses`, `IPv4`, `IPv4 Address`, `Host IP`, `Host IP Address` | The host's IP address, first |
| `DNS`, `DNS Name`, `Hostname`, `FQDN`, `NetBIOS`, `NetBIOS Name` | The names of the same host, after the IP address |

A cell may hold several values separated by commas or semicolons. A `Host` column still wins: when a row has a value
there, the columns above are not read. A `Url` of the same row is kept after the host.

```text
Title,Severity,IP,DNS,Description
Weak TLS cipher suites,High,192.0.2.20,srv01.example.com,The server accepts 3DES …
SMBv1 enabled,Critical,192.0.2.22,,SMB version 1 is enabled …
```

*(new in 2.1.0)* A `Status` column of the spreadsheet (CSV, Excel or Word) says whether a finding is open, in any letter
case. It counts for a row whose `Active`, `Mitigated` and `FalsePositive` columns are empty or missing:

| Status | The finding is |
|---|---|
| `Open`, `Active`, `New`, `To do`, `Fail`, `Failed`, `Vulnerable`, `Present`, `Reopen`, `Reopened` | open |
| `Closed`, `Fixed`, `Mitigated`, `Remediated`, `Resolved`, `Patched`, `Done`, `Pass`, `Passed`, `Not vulnerable`, `No longer present` | closed as fixed |
| `False positive`, `FP`, `Not exploitable`, `Not an issue` | closed as a false positive |

Other words, such as `In review`, are ignored. With the retest results of a penetration test in this column, one scan
update closes what was fixed and leaves the rest open.

An export of a tool that has its own scanner is refused, because read as generic findings it would lose its hosts
and its severity levels: a file with a `QID` column (Qualys), or with a `Plugin ID` column, or both `Plugin` and
`Plugin Name` (Tenable or Nessus). The answer, for `/upload/`, `/upload/update/` and `/upload/split/`, also
with `dry_run=true`:

```json
{"file": ["Could not parse the report: This looks like a Qualys export (it has a QID column). Upload it with the scanner 'Qualys VMDR': it reads each row's host and the tool's own severity levels, which 'Generic findings file' does not."],
 "detail": "…"}
```

A queued upload (202) reports the same reason in the alert that says it failed. Upload the file again with
`upload_format=Qualys VMDR` (or `Tenable (Nessus, Tenable.io, Tenable.sc)`; the names of 1.1.28, `Qualys Scan` and
`Tenable Scan`, work too). Before 1.1.29 the message said "Choose the scan type Qualys Scan: …". A spreadsheet of your
own that only keeps a Qualys or Tenable id for reference can rename the column, for example to `Qualys QID`.

### Upload history

Every upload and scan update with what it changed (the **Upload history** tab of each scan; **Scope › Scans** lists
the scans).

`GET /scan-uploads/` · `scan.view` · newest first · filters `scan`, `upload_type` (`upload` for an upload, `update`
for a scan update)

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/scan-uploads/?scan=51"
```

```json
{"count": 3, "next": null, "previous": null, "results": [
  {"id": 232, "scan": 51, "upload_type": "update", "created": "2026-11-30T10:01:14.721230Z", "created_by": 1,
   "created_by_name": "alice", "commit": "9f2c1ab", "file_name": "trivy-report.json", "created_count": 0,
   "closed_count": 0, "reactivated_count": 0, "untouched_count": 5, "duplicate_count": 0, "duration_ms": 35,
   "status": "completed", "error": "", "closed_all_open": false,
   "settings": {"minimum_severity": "Info", "close_old_findings": true, "tags": []}}
]}
```

`closed_all_open: true` flags a scan update that closed every open finding of the scan: usually an empty or wrong
report. `GET /scan-uploads/{id}/` returns one upload. `settings` holds the options as they were stored, with the 1.x
names (`close_old_findings` is `close_missing`). The findings an upload touched: `GET /findings/?scan_upload=232`. Add
`upload_action` (`created`, `closed`, `reactivated`, `untouched`) for what that upload did to them:
`GET /findings/?scan_upload=232&upload_action=closed` lists each finding once, as many as the upload's `closed_count`.

---

## 6. Findings

### List findings

The findings you can see (**Findings › All**), 25 per page by default. Combine any filters; a value list is
comma-separated (`severity=Critical,High`). The filters support uses most are below; every filter key, with the same
names in dashboards, report layouts and saved views, is in [2. Filter queries](02-filter-queries.md).

`GET /findings/` · `finding.view` (only findings of assets you can see)

| Parameter | Meaning |
|---|---|
| `is_open` | `true`: open findings (the `active` flag set, and not a duplicate, false positive, out of scope, risk accepted or fixed); `false`: all the others |
| `severity`, `risk` | `Critical`, `High`, `Medium`, `Low`, `Info` / `urgent`, `needs_action`, `medium`, `low` |
| `organization`, `asset` | ids; `include_child_assets=true` adds the child assets of `asset` |
| `assignee` | user ids, `me` or `none` (unassigned) |
| `owned_by`, `owned_by_group` | user ids or `me` / group ids, or `none`: the findings a person or a team owns (the **Owner** and **Group** filters). *(changed in 1.1.28)* Only the assignee and the owner team own a finding; the members of its asset do not |
| `outside_of_sla`, `needs_attention` | `true`: open and past the SLA due date, or fixed after it / open, and past-SLA Critical or High, or known exploited; *(changed in 2.2.2)* not when a control blocks the attack and the risk is `medium` or `low` |
| `has_control` | *(new in 2.2.2)* `true`: an approved control acts on the finding now; `false`: every other finding |
| `known_exploited`, `highly_exploitable` | `true`: in CISA KEV / EPSS 20 % or more, or in KEV |
| `status_any`, `status_all`, `status_none` | statuses, comma-separated: `Open`, `Confirmed`, `Fixed`, `In review`, `False positive`, `Risk accepted`, `Duplicate` …; *(1.1.29)* `Active` works too. *(2.0.0)* The 1.x words `Verified`, `Unverified`, `Mitigated`, `Under Review` and `Under Defect Review` are refused on `/api/v3/` with the word to use. Every value is in [2. Filter queries](02-filter-queries.md#triage) |
| `scanner`, `found_by` | scanner ids or names: the scanner of the finding's scan / any scanner that reported it (also scanners matched by deduplication); *(1.1.29)* an earlier name such as `Trivy Scan` works too |
| `vulnerability_id`, `vulnerability_id_exact` | CVE or other id contains / is exactly (comma-separated) |
| `component_name_exact`, `component_version_exact` | the component exactly, as **Libraries** and **Root causes** count them |
| `tags`, `any_tags` | tags of the finding / tags of the finding or of its asset (as the **Tags** filter of Statistics) |
| `category`, `end_of_life` | `windows_os`, `unix_os`, `application`, `web`, `database`, `network`, `tls_config`, `other` / `true`: about end-of-life software |
| `asset_end_of_life` | *(new in 1.1.14)* `true`: on an end-of-life server or an application on one, whatever the finding is about; `false`: every other finding |
| `asset_type` | *(new in 1.1.15)* the type of the finding's asset: `endpoint`, `server`, `application` … or a custom type, comma-separated, any case (`workstation` finds the endpoints) |
| `age_gte`, `age_lte`, `date_after`, `date_before` | the age in days, as the aging methodology counts it (section 14; by default from discovery to today, or to the closing date of a closed finding, *changed in 1.1.14*) / discovery date (`YYYY-MM-DD`) |
| `aged` | *(new in 1.1.14)* `true`: open (and, when the methodology includes them, risk-accepted) findings older than the **Aged after** days of their severity; `false`: every other finding |
| `q` | text in the title, component, file path or vulnerability id, or a finding id |
| `o` | `priority`, `severity`, `risk_score`, `epss_score`, `date`, `created`, `sla_due_date`, `asset_name`, `title`, `age` *(new in 1.1.14)*, … (`-` for descending). *(new in 2.1.0)* `worklist` is the order of **Findings › Fix first** (below) |

Since 1.1.13 a parameter that is neither a finding key nor a paging, order or format parameter answers 400:
`{"severty": ["Unknown filter. Use the filter keys of findings."]}` (section 1, "Unknown query parameters").
*(new in 1.1.15)* The `asset` object of each finding carries its `asset_type`:
`"asset": {"id": 20, "name": "laptop-063.example.com", "asset_type": "endpoint"}`.
*(new in 2.1.0)* `retest_state` is the state of the finding's last retest (`requested`, `passed`, `failed`, `cancelled`,
or empty when it never had one), and *(new in 2.2.0)* `score_factors` holds how its priority was reached (below).
Neither is a filter: a request with `retest_state=` answers 400.

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/findings/?organization=2&is_open=true&severity=Critical,High&outside_of_sla=true&o=-priority&limit=50"
```

```json
{
  "count": 31,
  "next": "https://yaqiz.example.com/api/v3/findings/?is_open=true&limit=50&o=-priority&offset=50&organization=2&outside_of_sla=true&severity=Critical%2CHigh",
  "previous": null,
  "results": [
    {
      "id": 275,
      "title": "CVE-2022-22965: Spring4Shell remote code execution",
      "severity": "Critical",
      "risk": "urgent",
      "risk_score": 81.0,
      "priority": 1230.73,
      "display_status": "Open",
      "date": "2026-08-09",
      "age": 113,
      "sla_due_date": "2026-08-16",
      "sla_days_left": -106,
      "vulnerability_ids": ["CVE-2022-22965"],
      "epss_score": 0.974,
      "known_exploited": true,
      "component_name": "spring-core",
      "component_version": "5.3.17",
      "asset": {"id": 6, "name": "Web shop"},
      "organization": {"id": 2, "name": "Retail"},
      "scan_info": {"id": 20, "title": "SCA pipeline scan", "upload_format": "Trivy", "scanner_name": "Trivy"},
      "assignee": 1,
      "found_by": ["Trivy"],
      "category": "application",
      "end_of_life": false
    }
  ]
}
```

The open findings assigned to you that need attention, as the tile **Needs attention** on Home counts them: known
exploited ones, and Critical and High past their SLA date (**Workspace › My tasks** goes only by the due date):

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/findings/?assignee=me&is_open=true&needs_attention=true"
```

*(new in 2.1.0, changed in 2.2.2)* What to fix first (**Findings › Fix first**): the open findings by risk level, from
Urgent to Low, and within a level those with the earliest SLA date first. `o=worklist` decides the whole order, so other
names in `o` have no effect next to it. Up to 2.2.1 the SLA date came before the risk; for the date alone use
`o=sla_due_date`:

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/findings/?is_open=true&o=worklist&owned_by_group=2&limit=20"
```

```json
{"count": 48, "next": "https://yaqiz.example.com/api/v3/findings/?is_open=true&limit=20&o=worklist&offset=20&owned_by_group=2",
 "previous": null, "results": [
  {"id": 57, "title": "CVE-2021-44228: Remote code execution in Apache Log4j (Log4Shell)", "severity": "Critical",
   "risk": "urgent", "risk_score": 88.6, "priority": 1080.96, "sla_due_date": "2026-07-24", "sla_days_left": -153,
   "retest_state": "", "reachability": "potentially_reachable"}
]}
```

*(new in 2.2.2)* The open findings with a control in place, as the Home tile **Reduced with controls** opens them:

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/findings/?is_open=true&has_control=true"
```

```json
{"count": 1, "next": null, "previous": null, "results": [
  {"id": 57, "title": "CVE-2021-44228: Remote code execution in Apache Log4j (Log4Shell)", "severity": "Critical",
   "risk": "medium", "risk_score": 27.01, "priority": 329.47, "control_effect": "blocks", "risk_without_control": "urgent",
   "display_status": "Open"}
]}
```

`control_effect` says what the approved controls of the asset do to an attack on the finding: `blocks`, `reduces` (they
make it harder) or empty when none acts. While one acts, `risk`, `risk_score` and `priority` are the lower values, and
`risk_without_control` is the level without it (`null` when none acts). Neither field is a filter. See "Controls" in
section 7.

`display_status` is the status shown on screen: `Open`, `Fixed`, `False positive`, `Out of scope`, `Risk accepted`,
`Duplicate`, `In review` or `Inactive`. *(1.1.29)* Before 1.1.29 it answered `Active`, `Mitigated`, `False Positive`,
`Out Of Scope`, `Risk Accepted` and `Under Review`: a script that compares it must use the new words. `confirmed` says
whether it was confirmed (**Confirmed**). `age` is the age in days by the aging methodology *(since 1.1.14)*.

*(new in 1.1.14)* Every open finding on the end-of-life servers and their applications, oldest first, and the aged
Critical findings:

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/findings/?is_open=true&asset_end_of_life=true&o=-age&limit=1"
```

```json
{"count": 19, "next": "https://yaqiz.example.com/api/v3/findings/?asset_end_of_life=true&is_open=true&limit=1&o=-age&offset=1",
 "previous": null, "results": [
  {"id": 665, "title": "Microsoft SQL Server out of support", "severity": "Critical", "date": "2025-11-02", "age": 395,
   "asset": {"id": 21, "name": "srv05.example.com"}}
]}
```

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/findings/counts/?aged=true&severity=Critical"
```

```json
{"total": 30, "by_severity": {"Critical": 30, "High": 0, "Medium": 0, "Low": 0, "Info": 0}}
```

### Count findings

The total and the count per severity for the same filters: quicker than paging through the list.

`GET /findings/counts/` · `finding.view`

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/findings/counts/?organization=2&is_open=true"
```

```json
{"total": 70, "by_severity": {"Critical": 20, "High": 24, "Medium": 19, "Low": 5, "Info": 2}}
```

### One finding

Everything on the finding page: description, how to fix (`remediation`), statuses, SLA, scores, locations count, tickets,
the reviewers, and `user_permissions` (what you may do with it). *(new in 2.2.2)* `controls` lists the controls that
concern it: approved, waiting for approval, and ended in the last 30 days. It is `null` when you may not see them
(`risk_acceptance.view`).

`GET /findings/{id}/` · `finding.view` on its asset

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/findings/275/"
```

```json
{
  "id": 275,
  "title": "CVE-2022-22965: Spring4Shell remote code execution",
  "severity": "Critical",
  "display_status": "Open",
  "description": "Spring Framework 5.3.0 to 5.3.17 allows remote code execution …",
  "remediation": "Upgrade spring-core to 5.3.18 or later.",
  "sla_due_date": "2026-08-16",
  "kev_date": "2022-04-04",
  "assignee_detail": {"id": 1, "username": "alice", "display_name": "Alice Moreau (alice)"},
  "reviewers": [],
  "tickets": [],
  "location_count": 1,
  "target_fix_date": null,
  "fixed_within_sla": null,
  "user_permissions": ["finding.view", "finding.edit", "finding.triage", "note.add"]
}
```

Also for one finding, all `GET` · `finding.view`:

| Path | What |
|---|---|
| `/findings/{id}/history/` | status changes (`status`), field changes (`changes`) and the uploads that touched it (`uploads`) |
| `/findings/{id}/locations/` | its locations with the finding's status at each |
| `/findings/{id}/notes/` and `/findings/{id}/files/` | notes and attachments (below) |
| `/findings/{id}/duplicates/`, `/findings/{id}/similar/` | its duplicates; findings with the same title, vulnerability id or CWE and file |
| `/findings/{id}/retests/` *(new in 2.1.0)* | its retests, newest first ("Retests", below). The finding itself has the last one in `retest` (`null` when there is none) |
| `/findings/{id}/explain/` *(new in 2.2.0)* | how its priority and risk were reached (below) |

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/findings/305/history/"
```

```json
{
  "status": [{"id": 1471, "timestamp": "2026-11-30T10:12:30.236284Z", "from_status": "Open", "to_status": "Fixed",
              "actor": 1, "actor_name": "alice", "source": "manual"}],
  "changes": [{"timestamp": "2026-11-30T10:11:02.118000Z", "actor": "alice", "action": "update",
               "changes": {"assignee": [null, 3]}}],
  "uploads": [{"id": 101, "action": "created", "created": "2026-09-14T02:10:00Z", "type": "upload"}]
}
```

*(1.1.29)* The status history uses the words of `display_status`; the upgrade to 1.1.29 rewrote the history of
earlier versions to them (`Active` became `Open`, `Mitigated` became `Fixed`, `Under Review` became `In review`).
*(2.0.0)* On `/api/v3/` the field names in `changes` are the v3 names (`target_fix_date`, `confirmed` …), and the
`source` of a status change and the `type` of an upload read `upload` or `update` (`import`, `reimport` on `/api/v2/`).

### How a finding's score was reached *(new in 2.2.0)*

Every factor of the finding's priority, worked out now with the risk model of its asset, and an SSVC decision next to
it. No screen shows this yet: use it when somebody asks why a finding ranks above another.

`GET /findings/{id}/explain/` · `finding.view` on its asset

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/findings/57/explain/"
```

```json
{
  "severity": "Critical", "severity_points": 240.0,
  "exploit": 1.3824, "exploit_input": 0.975,
  "endpoints": 0.0226, "n_locations": 1,
  "review_factor": 0.0,
  "external_audience": 0.35, "internet_accessible": 0.65,
  "reachability": "potentially_reachable", "reachability_factor": 0.1,
  "user_records": 10.8108, "revenue": 12.766,
  "criticality": "very high", "criticality_multiplier": 1.25,
  "base": 841.19,
  "priority_raw": 1080.96, "priority": 1080.96, "priority_max": 1220.0,
  "risk_score": 88.6, "risk": "urgent",
  "adjustment": "",
  "control": null,
  "ssvc": {"exploitation": "active", "exposure": "open", "impact": "high", "decision": "Act"}
}
```

| Field | Meaning |
|---|---|
| `severity_points` | the points of the severity, with the weight of the risk model |
| `exploit` | what the exploit data adds; `exploit_input` is the value it comes from: the EPSS score, or more when the finding is in CISA KEV or an exploit is known |
| `endpoints`, `review_factor`, `external_audience`, `internet_accessible`, `reachability_factor` | what the number of affected locations (`n_locations`), a running review, **Used by customers**, **Internet accessible** and the reachability add (an unreachable finding has a negative factor) |
| `base` | the severity points with these factors |
| `user_records`, `revenue` | the points for the asset's share of its organization's records and revenue |
| `criticality_multiplier` | the factor of the asset's business criticality (`criticality`), applied last |
| `priority_raw`, `priority`, `priority_max` | the result, the priority after the limits of the risk model, and the highest priority the risk model can give |
| `risk_score`, `risk` | the priority as a share of `priority_max` (0 to 100), and its band |
| `adjustment` | what changed the result: `actively_exploited_floor`, `reachable_floor`, `unreachable_ceiling` (limits of the risk model), `priority_override`, `risk_override` (set by hand), or empty |
| `control` *(new in 2.2.2)* | `null` when no control acts. Otherwise its `effect` (`blocks`, `reduces`), the `share` of the exploit data and the exposure that still counts (`0.0`, `0.5`), and in `without` the `priority`, `risk_score` and `risk` without it |
| `ssvc` | the SSVC decision, `Track`, `Track*`, `Attend` or `Act`, from the exploitation (`none`, `poc`, `active`), the exposure (`open` for an internet accessible asset, else `controlled`) and the impact (from the severity). It never changes the score. *(new in 2.2.2)* While a control acts, the exposure is `controlled`, and while it blocks the attack, the exploitation is `none` |

*(new in 2.2.2)* The same finding while a control blocks the attack: the exploit data and the exposure add nothing any
more, the severity and the business context stay.

```json
{
  "severity": "Critical", "severity_points": 240.0, "exploit": 0.0, "external_audience": 0.0, "internet_accessible": 0.0,
  "user_records": 10.8108, "revenue": 12.766, "criticality_multiplier": 1.25, "base": 240.0,
  "priority": 329.47, "risk_score": 27.01, "risk": "medium",
  "control": {"effect": "blocks", "share": 0.0, "without": {"priority": 1080.96, "risk_score": 88.6, "risk": "urgent"}},
  "ssvc": {"exploitation": "none", "exposure": "controlled", "impact": "high", "decision": "Track"}
}
```

The findings list and `GET /findings/{id}/` have the same factors in `score_factors`, as they were when the finding was
last scored: `{}` for a finding not scored since 2.2.0. **Recalculate** under **Settings › Risk & matching › Risk
models** fills them. `score_factors` holds `ssvc` only while `YQ_SSVC_MODE=true` is set on the server; `explain/` always
does.

### Assign a finding and change its fields (**changes data**)

`PATCH /findings/{id}/` · `finding.edit` on its asset; changing `active` or `confirmed` also needs `finding.triage`

| Field | Meaning |
|---|---|
| `assignee` | user id (`null` to unassign); the person must be able to see the finding. *(2.0.3)* Another person than you may look up is refused like an id that does not exist, and so is such a team in `owner_group` |
| `owner_group` | group id (`null` to clear); *(new in 1.1.24)* the team must be able to see the finding: otherwise 400, "The team Database team has no access to this finding. Give it access to the asset first." |
| `target_fix_date`, `target_fix_version` | the fix plan (**Planned fix date**, **Planned fix version**) |
| `severity`, `title`, `description`, `remediation`, `impact`, `references`, `cwe`, `cvssv3` | the finding's text and scores (`remediation` is **How to fix**) |
| `priority_override`, `risk_override` | set the priority or risk by hand |
| `reachability` | `reachable_runtime`, `reachable_static`, `potentially_reachable`, `unreachable` or `unknown`: whether the vulnerable code can be reached, a factor of the priority. *(2.2.0)* The upload that creates a finding fills it in |
| `vulnerability_ids` | the complete list of its CVE and other ids. *(changed in 2.2.2)* When the change brings the finding under an approved control, it lowers the risk: it then needs `risk_acceptance.approve` and a person who did not ask for this control, otherwise 400 |
| `category` | one of the categories above, or `auto` to go back to the automatic one |
| `end_of_life` *(new in 1.1.24)* | `yes` or `no` sets the end-of-life flag by hand (kept on later uploads); `auto` works it out from the title again |
| `tags` | the complete list of tags |

```bash
curl -s --cacert tls.crt -X PATCH -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/findings/305/" -d '{"assignee": 3, "target_fix_date": "2026-12-15"}'
```

```json
{"id": 305, "title": "SQL Injection", "assignee": 3, "assignee_detail": {"id": 3, "username": "carol"},
 "target_fix_date": "2026-12-15", "display_status": "Open"}
```

*(new in 1.1.24)* An assignee or an owner team set this way is set by hand: the finding's `owner_source` becomes
`manual`, and vulnerability routing never changes it. Clearing both makes it `""` again. A finding answers
`owner_source` (`routing`, `manual` or `""`), `owner_source_label` (the **Owner set** row, such as "Routed: Server
owner of srv01.example.com" or "Set by hand") and `end_of_life_manual`:

```bash
curl -s --cacert tls.crt -X PATCH -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/findings/7/" -d '{"end_of_life": "no"}'
```

```json
{"id": 7, "title": "OpenSSH Server Weak Key Exchange Algorithms Enabled", "end_of_life": false,
 "end_of_life_manual": true, "owner_group": null, "owner_source": "", "owner_source_label": null}
```

### Change a finding's status (**changes data**)

Each status action takes an optional `note` (added to the finding's notes) and answers the finding as
`GET /findings/{id}/` does. All need `finding.triage` on the finding's asset (Analyst and above). *(2.0.0)* The
actions are written with hyphens on `/api/v3/` (`false-positive/`, not `false_positive/`).

| Action (`POST /findings/{id}/…/`) | Body | Effect |
|---|---|---|
| `close/` | `note` | **Fixed** (`is_fixed`) |
| `reopen/` | `note` | **Open** again |
| `false-positive/` | `note` | **False positive** |
| `out-of-scope/` | `note` | **Out of scope** |
| `confirm/` | `{"confirmed": true}` or `false` | **Confirmed** (`confirmed`) or not |
| `remove-risk-acceptance/` | `note` | no longer **Risk accepted**: the finding leaves its risk acceptances; to accept a risk, see section 7 |
| `mark-duplicate/` | `{"original": <id>}` | **Duplicate** of another finding |
| `reset-duplicate/`, `set-original/` | none | no longer a duplicate / make this one the original |
| `request-review/` | `{"reviewers": [<user ids>], "note": "…"}` | **In review** by these people |
| `clear-review/` | `{"outcome": "confirmed"}` (or `false_positive`, `out_of_scope`, `fixed`, or none) | ends the review (`confirmed`: confirmed; `fixed`: fixed) |
| `request-retest/`, `submit-retest/`, `cancel-retest/` *(new in 2.1.0)* | see "Retests" below | asks for a retest, records its result, or cancels it |

*(2.0.0)* On `/api/v3/`, `verify/` is `confirm/` and `unaccept_risk/` is `remove-risk-acceptance/`. A risk is no
longer accepted directly: `POST /findings/{id}/accept-risk/` answers 410, "Risks are no longer accepted directly.
Submit a risk acceptance for the findings: they are risk accepted once an approver approves it." See section 7.

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/findings/305/close/" -d '{"note": "Fixed in release 2.4: queries use bind parameters."}'
```

```json
{"id": 305, "display_status": "Fixed", "active": false, "is_fixed": true,
 "fixed_at": "2026-11-30T10:12:30.214000Z", "fixed_by": 1, "fixed_within_sla": false}
```

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/findings/305/reopen/" -d '{"note": "Still reported by the scan of 30 November."}'
```

```json
{"id": 305, "display_status": "Open", "active": true, "is_fixed": false, "fixed_at": null}
```

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/findings/307/false-positive/" -d '{"note": "The form is protected by the SameSite cookie and a custom header."}'
```

```json
{"id": 307, "title": "Missing CSRF protection", "display_status": "False positive", "false_positive": true, "active": false}
```

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/findings/309/request-review/" -d '{"reviewers": [2], "note": "Please confirm whether this key is still in use."}'
```

```json
{"id": 309, "display_status": "In review", "in_review": true,
 "reviewers_detail": [{"id": 2, "username": "bob", "display_name": "Bob Okafor (bob)"}]}
```

A refused change answers 400 with the reason, for example
`{"detail": "Duplicates cannot be reopened; reset the duplicate status first."}`.
*(2.0.3)* A reviewer whom you may not look up is refused like one who does not exist:
`{"reviewers": "No reviewer with id 99."}`.

### Retests (**changes data**) *(new in 2.1.0)*

A second look at a fix before the finding is closed: somebody is asked to check it and records the result (**⋯ › Request
retest** and **Record retest result** on the finding page). While a retest waits, the finding stays open, with the mark
**Awaiting retest**.

`POST /findings/{id}/request-retest/`, `POST /findings/{id}/submit-retest/` and `POST /findings/{id}/cancel-retest/` ·
`finding.triage` on the finding's asset; each answers the finding

| Action | Body | Effect |
|---|---|---|
| `request-retest/` | `{"assigned_to": <user id>, "note": "…"}` (`assigned_to` is required) | asks this person to test the fix; they get the alert **Retest requested**. Only for an open finding. A retest that is still waiting is cancelled: a finding has at most one waiting |
| `submit-retest/` | `{"result": "pass"}` or `{"result": "fail"}`, optional `note` | `pass`: the finding is closed as fixed, as with `close/`. `fail`: it stays open and gets a note |
| `cancel-retest/` | optional `note` | cancels the waiting retest; the finding does not change |

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/findings/305/request-retest/" -d '{"assigned_to": 2, "note": "Release 2.4 is on the staging server. Please try the payload from the report again."}'
```

```json
{"id": 305, "display_status": "Open", "active": true, "retest_state": "requested",
 "retest": {"id": 11, "state": "requested", "result": "", "requested_by": 1, "requested_by_name": "alice",
            "assigned_to": 2, "assigned_to_name": "bob", "completed_by": null, "completed_by_name": null,
            "requested_at": "2026-12-14T09:20:11.402913Z", "completed_at": null,
            "note": "Release 2.4 is on the staging server. Please try the payload from the report again.",
            "result_note": "", "source": "manual"}}
```

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/findings/305/submit-retest/" -d '{"result": "pass", "note": "The payload is stored as text and no longer runs."}'
```

```json
{"id": 305, "display_status": "Fixed", "active": false, "is_fixed": true, "retest_state": "passed",
 "retest": {"id": 11, "state": "passed", "result": "pass", "completed_by": 2, "completed_by_name": "bob",
            "completed_at": "2026-12-15T13:41:55.870206Z", "result_note": "The payload is stored as text and no longer runs."}}
```

`GET /findings/{id}/retests/` (`finding.view`) lists every retest of the finding with the same fields, newest first. The
refusals (400): `Only an open finding can be sent for retest.`; `{"assigned_to": "carol cannot see this finding. Grant
them access to the asset first."}`; `{"assigned_to": "No user with id 99."}` (also a person you may not look up); `This
finding has no retest awaiting a result.`; `This finding has no retest to cancel.`

### Notes

#### Read and add notes (**changes data** for `POST`)

`GET /findings/{id}/notes/` · `note.view`; `POST /findings/{id}/notes/` · `note.add` on the asset. A `private` note is
readable by its author only. `@username` in a note alerts that person (if they can see the finding).

| Field | Meaning |
|---|---|
| `entry` | the text (Markdown) |
| `private` | `true` for a private note |
| `note_type` | a comment type: id from `GET /note-types/` |

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/findings/305/notes/" -d '{"entry": "Patch scheduled for the 2.4 release. @bob please confirm the date."}'
```

```json
{"id": 795, "finding": 305, "note_type": null, "entry": "Patch scheduled for the 2.4 release. @bob please confirm the date.",
 "author": 1, "author_detail": {"id": 1, "username": "alice"}, "private": false, "date": "2026-11-30T10:14:51.244434Z",
 "edited": false}
```

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/findings/305/notes/"
```

```json
[
  {"id": 795, "finding": 305, "entry": "Patch scheduled for the 2.4 release. @bob please confirm the date.",
   "author_detail": {"id": 1, "username": "alice"}, "private": false, "date": "2026-11-30T10:14:51.244434Z"}
]
```

#### Change or delete a note (**changes data**)

`PATCH /notes/{id}/` (`note.edit`) and `DELETE /notes/{id}/` (`note.delete`) on the asset of the note's finding.
Authors have no special right: the permission counts.

```bash
curl -s --cacert tls.crt -X PATCH -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/notes/795/" -d '{"entry": "Patch scheduled for the 2.4 release on 15 December."}'
```

```json
{"id": 795, "entry": "Patch scheduled for the 2.4 release on 15 December.", "edited": true, "edit_time": "2026-11-30T10:15:40.020000Z"}
```

### Attachments

#### Upload, list and download files (**changes data** for the upload)

`POST /findings/{id}/files/` (multipart: `file`, optional `title`) · `finding.edit`; `GET /findings/{id}/files/` ·
`finding.view`. Evidence and report formats only: `txt`, `log`, `md`, `pdf`, `png`, `jpg`, `jpeg`, `gif`, `json`, `xml`,
`csv`, `yml`, `yaml`, `sarif`, `nessus`, `html`, `xlsx`, `doc`, `docx`, `zip`.

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" "$YQ/findings/305/files/" -F "file=@evidence.txt" -F "title=Proxy log excerpt"
```

```json
{"id": 1, "title": "Proxy log excerpt", "file": "https://yaqiz.example.com/api/v3/files/1/download/",
 "finding": 305, "uploaded_by": 1, "uploaded_by_name": "alice", "created": "2026-11-30T10:16:51.338404Z"}
```

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/findings/305/files/"
```

```json
[{"id": 1, "title": "Proxy log excerpt", "file": "https://yaqiz.example.com/api/v3/files/1/download/", "finding": 305,
  "uploaded_by_name": "alice", "created": "2026-11-30T10:16:51.338404Z"}]
```

Download a file with its id, always as an attachment: the `file` link of the answers above. (In 1.1.11 and earlier,
`file` was a `/media/…` address that answers 404.)

`GET /files/{id}/download/` · `finding.view`

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/files/1/download/" -o evidence-copy.txt
```

#### Delete a file (**changes data**)

`DELETE /files/{id}/` · `finding.edit` on the asset

```bash
curl -s --cacert tls.crt -X DELETE -H "Authorization: Token $TOKEN" "$YQ/files/1/" -o /dev/null -w "%{http_code}\n"
```

```text
204
```

### Add a finding by hand (**changes data**)

`POST /findings/` · `finding.add` on the asset of the scan

| Field | Meaning |
|---|---|
| `scan`, `title`, `severity` | required; `scan` is a scan id (create one with `POST /scans/`, section 4) |
| `description` | required *(1.1.19)*: text (Markdown). Without it, or empty, the answer is 400 `{"description": ["Enter a description: say what the finding is and where it was found."]}`; a change cannot clear it either |
| `remediation`, `impact`, `references`, `reproduction_steps` | text (Markdown): **How to fix**, **Impact**, **References**, **How to reproduce** |
| `date` | discovery date (default today) |
| `cwe`, `cvssv3`, `vulnerability_ids` | CWE number, CVSS vector, list of CVE or other ids |
| `component_name`, `component_version`, `file_path`, `line` | where it is |
| `locations` | list of `{"type": "url", "value": "https://…"}` (types as for `GET /locations/`) |
| `assignee`, `tags`, `active`, `confirmed` | optional |

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/findings/" -d '{"scan": 50, "title": "Loyalty points can be transferred twice", "severity": "High", "description": "Two parallel transfer requests both succeed.", "remediation": "Lock the balance during a transfer.", "cwe": 362, "locations": [{"type": "url", "value": "https://loyalty.retail.example.com/api/transfer"}]}'
```

```json
{"id": 673, "title": "Loyalty points can be transferred twice", "severity": "High", "display_status": "Open",
 "asset": {"id": 15, "name": "Loyalty App"}, "scan_info": {"id": 50, "title": "Manual web application test"},
 "sla_due_date": "2026-12-30", "reporter": 1}
```

`DELETE /findings/{id}/` (`finding.delete`) deletes a finding; prefer closing it, which keeps its history. When the
finding is the original of duplicates, the oldest duplicate becomes the original, opens unless it is closed itself, and
gets the note "The original finding #673 was deleted: this finding is now the original." The same happens when a scan,
assessment or asset is deleted, so no duplicate is left without an original. *(1.1.30)* The asset also loses the
locations that only the deleted findings reported, here and with the bulk action `delete` (section 3, "Locations").

```bash
curl -s --cacert tls.crt -X DELETE -H "Authorization: Token $TOKEN" "$YQ/findings/673/" -o /dev/null -w "%{http_code}\n"
```

```text
204
```

### Bulk actions (**changes data**)

The actions of the bar that appears when findings are ticked on **Findings › All**: one request for many
findings, by `ids` (at most 5,000) or by `filters` (the list filters as an object). Findings you may not change
are skipped and listed with the reason. *(changed in 2.2.0)* A request with `filters` changes up to 50,000 findings
(5,000 before), as **Select all … matching** does on the page. When a filter finds more, the rest is not changed: split
the filter, for example by organization.

`POST /findings/bulk/` · per finding: `finding.edit`, plus `finding.triage` for status changes and reviews,
`finding.delete` for `delete`, `note.add` for a note without a status

| Field | Meaning |
|---|---|
| `ids` or `filters` | finding ids, or an object such as `{"asset": 6, "is_open": "true"}`; *(2.0.0)* with the filter keys of `/api/v3/` |
| `status` | `fixed`, `false_positive`, `out_of_scope`, `active` (open), `inactive`, `confirmed`, `unconfirmed`, `fix_in_review`; *(1.1.29)* `open` works too. *(2.0.0)* `risk_accepted` is refused (400, as `accept-risk/` above), and on `/api/v3/` so are the 1.x words `mitigated`, `verified`, `unverified` and `under_defect_review` |
| `note` | added to each finding (with a closing status, as the reason) |
| `assignee`, `owner_group`, `severity`, `category`, `mitigation_policy` | set on each finding (`null` clears `assignee` / `owner_group`). *(New in 1.1.24)* The owner team is checked like the assignee: closed findings and findings the team may not see are skipped. Both are set by hand (`owner_source` `manual`) |
| `end_of_life` *(new in 1.1.24)* | `yes`, `no` (set by hand) or `auto` |
| `tags`, `tags_mode` | a list of tags; `append` (default), `replace` or `remove` |
| `target_fix_date`, `target_fix_version` | the fix plan (**Planned fix date**, **Planned fix version**) |
| `risk_accept` | `remove`: the findings are no longer risk accepted (`unaccept` on `/api/v2/`). *(2.0.0)* `accept` is refused with 400: submit a risk acceptance (section 7) |
| `bundle` | a bundle id, `"new:<name>"` to create one, or `"remove"` (a bundle holds the findings of one scan). *(1.1.26)* While **Bundles** is off under **Settings › System settings**, the request answers 400 `{"bundle": "Bundles are turned off. …"}` (before 1.1.29 "Finding groups are turned off. …") and changes nothing, not even its other fields |
| `review` | `{"reviewers": [<user ids>], "note": "…"}` |
| `push_to_tracker` | `true`: open or update tickets in the mapped issue tracker |
| `delete` | `true` to delete the findings |

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/findings/bulk/" -d '{"ids": [264, 268, 270], "assignee": 3, "tags": ["sprint-48"], "target_fix_date": "2026-12-31"}'
```

```json
{"updated": 3, "skipped": []}
```

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/findings/bulk/" -d '{"filters": {"asset": 6, "severity": "Info", "is_open": "true"}, "status": "out_of_scope", "note": "Informational findings are out of scope by policy."}'
```

```json
{"updated": 1, "skipped": []}
```

*(new in 1.1.24)* **Assign…** with an owner team. The team Database team may see the SQL Server finding of db01 but
not the findings of srv01:

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/findings/bulk/" -d '{"ids": [1, 6], "owner_group": 2}'
```

```json
{"updated": 1, "skipped": [{"id": 1, "reason": "the team Database team has no access to this finding"}]}
```

The other reasons are "closed findings cannot be assigned", "the assignee has no access to this finding" and "closed
findings cannot be given an owner team".

A filter key that does not exist is refused (`{"filters": {"sevrity": ["Unknown filter."]}}`), so a typo never selects
every finding. `POST /findings/merge/` with `{"ids": [...], "keeper": <id>}` merges active findings of one asset into
one (`finding.edit` and `finding.triage`, plus `finding.delete` with `"merged_action": "delete"`). *(changed in 2.2.4)*
Other names than `ids`, `keeper`, `merged_action` and `append_description` are refused, and so is a `keeper` that is closed
or that you cannot see. *(changed in 2.2.2)*
When it brings findings under an approved control that did not cover all of them before, it also needs
`risk_acceptance.approve` and a person who did not ask for this control, otherwise 400.

### Export findings

The findings list as a file (**Export** › **Export as CSV**, **Export as XLSX** or **Export as JSON** on
**Findings › All**): the same filters as the list, at most 50,000 findings, with the columns id, title, severity,
risk, priority, status, asset (`asset_name`), organization (`organization_name`), assessment (`assessment_name`),
scanner (`upload_format`), dates, age, SLA (`sla_due_date`, `sla_days_left`), CWE, vulnerability ids, EPSS, KEV,
component, file, tags, assignee, description and how to fix (`remediation`). *(new in 2.2.2)* The last two columns are
`control_effect` (`blocks`, `reduces` or empty) and `risk_without_control` (the level, for example `Urgent`). *(2.0.0)*
`/api/v2/findings/export/` keeps the 1.x column names (`engagement`, `scan_type`, `mitigation` …).

`GET /findings/export/?format_type=csv` (or `xlsx`, `json`; `export_format` also works) · `finding.view` and
`asset.export` on the assets (Analyst and above); findings of assets you may not export are left out. Another parameter
than a finding key answers 400 (1.1.13)

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/findings/export/?format_type=csv&organization=2&is_open=true" -o retail-open-findings.csv
```

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/findings/export/?format_type=xlsx&organization=2&is_open=true" -o retail-open-findings.xlsx
```

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/findings/export/?format_type=json&severity=Critical&is_open=true"
```

```json
[
  {"id": 275, "title": "CVE-2022-22965: Spring4Shell remote code execution", "severity": "Critical", "risk": "Urgent",
   "priority": 1230.73, "display_status": "Open", "asset_name": "Web shop", "organization_name": "Retail",
   "assessment_name": "CI/CD Pipeline", "upload_format": "Trivy", "date": "2026-08-09", "age": 113,
   "sla_due_date": "2026-08-16", "sla_days_left": -106, "cwe": 94, "vulnerability_ids": "CVE-2022-22965",
   "epss_score": 0.974, "known_exploited": true, "component_name": "spring-core", "component_version": "5.3.17",
   "tags": "", "assignee": "alice"}
]
```

### Saved views *(new in 2.2.0)*

A saved view keeps the filters, the sort, the columns and the page size of a findings list under a name (**Views** above
the list; [Saved views](../findings/06-filters-and-views.md#saved-views)). It holds only these settings, never findings:
whoever opens it sees the findings they may see. You get your own views and those shared with one of your teams.

`GET /saved-views/` (`table=findings`; not paged) · any signed-in user; `POST /saved-views/`, `PATCH` and
`DELETE /saved-views/{id}/`, `POST /saved-views/{id}/clone/` (**changes data**) · any signed-in user. Only its owner
changes a view (403 "Only the owner can edit this view."). Its owner deletes it; so can a superuser who gets it, because
it is shared with one of their teams

| Field | Meaning |
|---|---|
| `table` | the list: `findings` for the lists under **Findings** (default); the findings tables of other pages have views of their own: `organization-findings`, `asset-findings`, `engagement-findings` (an assessment), `test-findings` (a scan) and `location-findings` |
| `name` | required, at most 200 characters, once per person and list: 400 `{"name": ["A view with this name already exists for this table."]}` |
| `data` | the settings, each optional: `filters` (an object with the filter keys of the list), `sort` (a list, `-` for descending), `columns` (a list), `widths` (pixels per column), `page_size` (1 to 1,000), `match_mode` (`and`, `or`), `view` (`table`, `grid`) |
| `shared_group` | a group id: its members see the view and can copy it. Only a team you belong to (superusers: any); `null` keeps the view to yourself |
| `is_default` | `true` marks your default view: it comes first in **Views**, and your earlier default loses the mark. The list does not open it by itself |

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/saved-views/" -d '{"table": "findings", "name": "Past SLA, Critical and High", "shared_group": 1, "data": {"filters": {"is_open": "true", "outside_of_sla": "true", "severity": "Critical,High"}, "sort": ["-priority"], "page_size": 50}}'
```

```json
{"id": 4, "table": "findings", "name": "Past SLA, Critical and High", "shared_group": 1, "shared_group_name": "AppSec Team",
 "is_default": false, "data": {"filters": {"is_open": "true", "outside_of_sla": "true", "severity": "Critical,High"},
 "sort": ["-priority"], "page_size": 50}, "created": "2026-12-24T10:12:05.114203Z", "updated": "2026-12-24T10:12:05.114211Z",
 "owner": "alice", "owner_id": 1, "can_edit": true}
```

`POST /saved-views/{id}/clone/`, with an optional `name`, copies a view for yourself, for example one that a colleague
shares (default: the name with "(copy)"). The copy is not shared.

---

<a name="7-risk-acceptances-bundles-write-ups-and-analysis"></a>

## 7. Accepted risks, bundles, write-ups and analysis

<a name="list-risk-acceptances"></a>

### List accepted risks

`GET /risk-acceptances/` · `risk_acceptance.view` (**Respond › Accepted risks**, and the **Accepted risks** tab of an asset)

| Parameter | Meaning |
|---|---|
| `asset`, `owner`, `finding` | the acceptances of an asset, requested by a user, covering a finding |
| `workflow_state` | `pending`, `active`, `rejected`, `expired`, `revoked` (comma-separated) |
| `expiring_within_days` | ending within that many days |
| `q`, `o` | text in the name, accepted by or decision; sort by `name`, `created`, `expiration_date` |

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/risk-acceptances/?workflow_state=active&expiring_within_days=90"
```

```json
{"count": 1, "next": null, "previous": null, "results": [
  {"id": 1, "name": "Weak cipher suites on the payment gateway", "asset": 2, "asset_name": "Payment Gateway",
   "accepted_findings_count": 2, "decision": "A", "accepted_by": "Payments CISO", "owner": 2, "workflow_state": "active",
   "expiration_date": "2027-01-31T00:00:00Z", "is_expired": false}
]}
```

<a name="request-a-risk-acceptance-changes-data"></a>

### Submit a risk acceptance (**changes data**)

Accepts the risk of findings of one asset until an end date. *(2.0.0)* Every request starts as **Pending approval**
(`pending`); its findings show **Risk accepted** once an approver approves it (below). Until 2.0.0 a request was
`active` at once unless the feature flag **Risk Acceptance Approvals** was on. The requester always owns the request.
When the asset does not allow risk acceptance (`full_risk_acceptance` false), the answer is 400 "Risk acceptance is
turned off for this asset."

`POST /risk-acceptances/` · `risk_acceptance.add` on the asset, and `finding.edit` for the findings

| Field | Meaning |
|---|---|
| `asset`, `name` | required |
| `accepted_findings` | finding ids of that asset |
| `expiration_date` | when it ends (ISO time, in the future); `reactivate_expired` (default `true`) reopens the findings then, `restart_sla_expired` gives them a new SLA period |
| `decision`, `recommendation` | `A` accept, `V` avoid, `M` reduce (**Reduce**; **Mitigate** before 1.1.29), `F` fix, `T` transfer |
| `decision_details`, `recommendation_details`, `accepted_by` | text; `accepted_by` names who accepted the risk |
| `assessment` | optional assessment of the asset |

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/risk-acceptances/" -d '{"asset": 6, "name": "jackson-databind until the 3.0 migration", "accepted_findings": [276], "expiration_date": "2027-03-31T00:00:00Z", "decision": "M", "decision_details": "Polymorphic typing is switched off; WAF rule in place.", "accepted_by": "Retail CISO"}'
```

```json
{"id": 3, "name": "jackson-databind until the 3.0 migration", "asset": 6, "asset_name": "Web shop",
 "accepted_findings": [276], "accepted_findings_count": 1, "decision": "M", "accepted_by": "Retail CISO", "owner": 1,
 "approver": null, "workflow_state": "pending", "expiration_date": "2027-03-31T00:00:00Z", "reactivate_expired": true,
 "restart_sla_expired": false, "is_expired": false, "needs_another_approver": true}
```

*(2.0.0)* `needs_another_approver` (read only) is `true` for the person who requested it while **Block self-approval**
is on: another approver must approve it, reinstate it or widen it (below).

<a name="the-findings-of-a-risk-acceptance-adding-and-removing-findings"></a>

### The findings of an accepted risk, adding and removing findings

`GET /risk-acceptances/{id}/findings/` · `risk_acceptance.view`; `POST …/add-findings/` with `{"findings": [ids]}`
and `POST …/remove-finding/` with `{"finding": id}` · `risk_acceptance.edit` and `finding.edit` (**changes data**).
Adding findings to an approved acceptance accepts them at once, so it needs an approver (`risk_acceptance.approve`),
and not the requester while self-approval is blocked. The examples continue with acceptance 3 once it is approved.

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/risk-acceptances/3/add-findings/" -d '{"findings": [270]}'
```

```json
{"id": 3, "accepted_findings": [270, 276], "accepted_findings_count": 2, "workflow_state": "active"}
```

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/risk-acceptances/3/remove-finding/" -d '{"finding": 270}'
```

```json
{"id": 3, "accepted_findings": [276], "accepted_findings_count": 1}
```

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/risk-acceptances/3/findings/"
```

```json
[{"id": 276, "title": "CVE-2020-36518: Deserialization of untrusted data in jackson-databind", "severity": "High",
  "display_status": "Risk accepted", "risk_accepted": true}]
```

### Approve or reject a request (**changes data**)

*(2.0.0)* Every request needs an approver (until 2.0.0 only with **Risk Acceptance Approvals** on). With **Block
self-approval** (**Settings › System settings › Accepted risks**, on by default), the requester cannot approve their
own request: 400 "You cannot approve an accepted risk you requested." *(Since 1.1.14 this applies to superusers too;
1.1.13 let them approve their own requests.)*

`POST /risk-acceptances/{id}/approve/` (optional `{"updated": "<the request's updated time>"}`: refused if the
request changed since you read it) and `POST /risk-acceptances/{id}/reject/` with `{"reason": "…"}` ·
`risk_acceptance.approve` on the asset (Maintainer and Owner)

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/risk-acceptances/4/approve/" -d '{}'
```

```json
{"id": 4, "workflow_state": "active", "approver": 1, "approver_detail": {"id": 1, "username": "alice"},
 "approved_at": "2026-11-30T10:31:02.551000Z"}
```

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/risk-acceptances/5/reject/" -d '{"reason": "Upgrade instead: a fixed version is available."}'
```

```json
{"id": 5, "workflow_state": "rejected", "approver": 1}
```

*(new in 2.0.2)* An approver can also decide the findings of a pending request one by one:
`POST /risk-acceptances/{id}/accept-finding/` with `{"finding": id}` and `POST /risk-acceptances/{id}/reject-finding/`
with `{"finding": id, "reason": "…"}` (`reason` is optional) · `risk_acceptance.approve` on the asset

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/risk-acceptances/6/accept-finding/" -d '{"finding": 281}'
```

```json
{"id": 6, "workflow_state": "pending", "accepted_findings": [281, 284, 290], "accepted_findings_count": 3, "approver": 1}
```

An accepted finding is **Risk accepted** at once, while the request is still pending. A rejected finding leaves the
request and stays open. `approve/` and `reject/` decide the findings that are left. Once every finding is decided, the
request is `active` when at least one was accepted, else `rejected`. Refusals (400): `Only a pending
request's findings can be decided one by one.`; `{"finding": "Finding #270 is not part of this request."}`; and, with
**Block self-approval** on, `You cannot accept findings of a request you raised.`

<a name="end-or-reinstate-a-risk-acceptance-changes-data"></a>

### End or reinstate an accepted risk (**changes data**)

`POST /risk-acceptances/{id}/expire/` (optional `{"reason": "…"}`) ends it now and reopens its findings;
`POST /risk-acceptances/{id}/reinstate/` (optional `{"expiration_date": "…"}`) starts an expired one again ·
`risk_acceptance.edit` (reinstating needs `risk_acceptance.approve`, and not the requester while self-approval is
blocked: 400 "You requested this accepted risk: reinstating an expired accepted risk needs another approver."). `DELETE /risk-acceptances/{id}/`
(`risk_acceptance.delete`) deletes it and reopens its findings.

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/risk-acceptances/3/expire/" -d '{"reason": "Migration finished early."}'
```

```json
{"id": 3, "workflow_state": "expired", "expiration_date_handled": "2026-11-30T10:33:12.004000Z", "is_expired": true}
```

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/risk-acceptances/3/reinstate/" -d '{"expiration_date": "2027-02-28T00:00:00Z"}'
```

```json
{"id": 3, "workflow_state": "active", "expiration_date": "2027-02-28T00:00:00Z", "expiration_date_handled": null}
```

### Controls *(new in 2.2.2)*

A control is a protective measure of an asset, such as a web application firewall (`/controls/`). What it acts against
is asked for and approved under `/control-uses/`, by one person or in steps *(new in 2.2.3)*. While an approved one acts, the findings it covers stay open with a
lower risk ([Controls](../findings/09-controls.md)). The permissions are those of accepted risks. In the examples, alice
asks and bob approves.

#### The controls of an asset (**changes data** for `POST`, `PATCH` and `DELETE`)

`GET /controls/` · `risk_acceptance.view` (the tab **Controls** of an asset); `POST /controls/` · `risk_acceptance.add`;
`PATCH /controls/{id}/` · `risk_acceptance.edit`; `DELETE /controls/{id}/` · `risk_acceptance.delete`

| Parameter or field | Meaning |
|---|---|
| `asset`, `enabled`, `q`, `o` | for the list: the controls of an asset; switched on (`true`) or off (`false`); text in the name or the description; sort by `name`, `created` or `id` |
| `asset`, `name` | required to add one. A name is used once on an asset. The asset cannot be changed later |
| `control_type` | `waf`, `ips`, `edr`, `segmentation`, `access`, `hardening` or `other` (default). It does not change the score |
| `description` | text |
| `enabled` | `false` switches the control off: nothing it was approved for counts any more, and the risks go back up. `true` switches it on again |
| `active_uses`, `pending_uses` | read only: how many approvals have not ended (also while the control is switched off), and how many requests wait |

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/controls/?asset=2"
```

```json
{"count": 1, "next": null, "previous": null, "results": [
  {"id": 2, "asset": 2, "asset_name": "Payment Gateway", "name": "WAF in front of Payment Gateway", "control_type": "waf",
   "control_type_label": "Web application firewall (WAF)", "description": "Managed by the network team.", "enabled": true,
   "active_uses": 1, "pending_uses": 0, "decided_uses": 1, "needs_another_approver": true,
   "user_permissions": ["risk_acceptance.add", "risk_acceptance.edit", "finding.edit"]}
]}
```

`active_uses` counts what it is approved for, `pending_uses` the requests that wait, and `decided_uses` everything
somebody confirmed, approved or rejected: with any, it cannot be deleted. `user_permissions` says what you may do with controls of
this asset. `needs_another_approver` is `true` when another person has to switch it on again: you asked for one of its
approvals or, *new in 2.2.3*, you are none of the approvers that the system settings name.

Switch it off, for example while the firewall is in maintenance:

```bash
curl -s --cacert tls.crt -X PATCH -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/controls/2/" -d '{"enabled": false}'
```

```json
{"id": 2, "name": "WAF in front of Payment Gateway", "enabled": false, "active_uses": 1, "pending_uses": 0}
```

When the control has approvals that still run, switching it on again and changing its name or type need
`risk_acceptance.approve` and a person who did not ask for one of them: 403 "You asked for the approval of this control,
so another approver has to make this change." *(New in 2.2.3)* When the system settings name the approvers, it has to be
one of them, or a superuser: 403 "The system settings name the people who approve controls, and one of them has to do
this." `DELETE` works while nothing was decided about the control; after that the answer is 400 "This control has been
decided on, and its approvals stay as a record. Switch it off instead."

#### What a control would change

`POST /control-uses/preview/` with `findings` (and, if you like, `control`, `applies_to` and `vulnerability_ids` as
below) · the permissions of a request. It changes nothing.

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/control-uses/preview/" -d '{"findings": [57]}'
```

```json
{
  "asset": 2, "asset_name": "Payment Gateway",
  "controls": [{"id": 2, "name": "WAF in front of Payment Gateway", "control_type": "waf", "enabled": true}],
  "findings": [57],
  "left_out": {"closed": 0, "elsewhere": 0, "assets": []},
  "vulnerability_ids": ["CVE-2021-44228"],
  "covered": [{"id": 57, "title": "CVE-2021-44228: Remote code execution in Apache Log4j (Log4Shell)",
               "severity": "Critical", "chosen": true,
               "risk_without": {"risk": "urgent", "risk_score": 88.6},
               "risk_reduces": {"risk": "needs_action", "risk_score": 57.8},
               "risk_blocks": {"risk": "medium", "risk_score": 27.01}, "no_effect_because": ""}],
  "covered_count": 1, "others_count": 0,
  "replaces": [],
  "min_valid_until": "2026-12-26", "default_valid_until": "2027-03-25", "max_valid_until": "2027-06-23"
}
```

| Field | Meaning |
|---|---|
| `controls` | the controls that the asset has |
| `findings`, `left_out` | which of your findings one request can name, and how many it cannot: `closed` ones, and those `elsewhere`, on other assets (`assets` names them) |
| `vulnerability_ids` | the ids to choose from |
| `covered` | the open findings with these vulnerabilities (at most 100; `covered_count` counts all), each with its risk without the control, with one that makes the attack harder and with one that blocks it. `chosen` is `true` for the findings you named. `no_effect_because` says why the risk would not change. `others_count`: how many findings that you did not name it would cover as well |
| `replaces` | the approvals of the same `control` that the new one would replace |
| `steps` | *(new in 2.2.3)* who will have to decide about the request, as in the `steps` of a request ([Approve in steps](#approve-in-steps-new-in-223)) |

#### Ask for the approval (**changes data**)

`POST /control-uses/` · `risk_acceptance.add` and `finding.edit` on the asset

| Field | Meaning |
|---|---|
| `findings` | required: ids of open findings of one asset, at most 500 |
| `control` or `new_control` | the id of a control of the asset, or a new one: `{"name": "…", "control_type": "waf", "description": "…"}` |
| `effect` | required: `blocks` (the attack is stopped) or `reduces` (it is harder) |
| `proof` | required: how you know that it works against this attack |
| `valid_until` | required: the last day (`YYYY-MM-DD`), after today and at most 180 days ahead |
| `applies_to` | `vulnerability` (default): these vulnerabilities on the asset, in later scans too; `finding`: only these findings |
| `vulnerability_ids` | only these of their ids; left out, all of them |

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/control-uses/" -d '{"findings": [57], "control": 2, "effect": "blocks", "proof": "The WAF rule for Log4j is in blocking mode. A test request was refused on 20 December.", "valid_until": "2027-03-25"}'
```

```json
{
  "id": 3, "control": 2, "control_detail": {"id": 2, "name": "WAF in front of Payment Gateway", "enabled": true},
  "asset": 2, "asset_name": "Payment Gateway",
  "applies_to": "vulnerability", "vulnerability_ids": ["CVE-2021-44228"], "also_known_as": [], "covers": "CVE-2021-44228",
  "effect": "blocks", "valid_until": "2027-03-25", "days_left": 90, "workflow_state": "pending", "in_force": false,
  "requested_by_detail": {"id": 1, "username": "alice"}, "approver_detail": null, "needs_another_approver": true,
  "updated": "2026-12-25T15:09:10.369537Z",
  "findings": [{"id": 57, "title": "CVE-2021-44228: Remote code execution in Apache Log4j (Log4Shell)",
                "severity": "Critical", "risk_without": {"risk": "urgent", "risk_score": 88.6},
                "risk_with": {"risk": "medium", "risk_score": 27.01}, "no_effect_because": ""}],
  "findings_count": 1, "levels_without": {"urgent": 1}, "levels_with": {"medium": 1},
  "asked_on": [{"id": 57, "title": "CVE-2021-44228: Remote code execution in Apache Log4j (Log4Shell)", "open": true}],
  "replaces": [], "waiting": null, "earlier": [], "files": []
}
```

`also_known_as` has the GHSA ids of the same vulnerabilities: a scanner may report only these.

The risk does not change yet. Refusals (400) name the field, for example:

* `{"findings": ["These findings belong to several assets. A control protects one asset: …"]}`
* `{"findings": ["Only open findings can get a control: #58 is not open."]}`
* `{"valid_until": ["A control can be approved for at most 180 days: choose 2027-06-23 or earlier."]}`
* `{"control": ["alice asked for this already on 2026-12-25, and it waits for approval."]}`
* `{"new_control": {"name": ["This asset already has a control with this name. Choose it in the list."]}}`

While the request waits, the person who asked can change it: `PATCH /control-uses/{id}/` with `effect`, `proof` or
`valid_until`. After the approval it cannot be changed: ask again, and the new approval replaces the earlier one. To
extend a control, do the same with a later `valid_until`.

A file as proof is added by the person who asked, while the request waits: `POST /control-uses/{id}/files/` (multipart:
`file`, optional `title`; the same types as the attachments of a finding). `GET` on the same address lists the files,
`GET /files/{id}/download/` downloads one, and `DELETE /files/{id}/` deletes one while the request waits.

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" "$YQ/control-uses/3/files/" -F "file=@waf-log.txt" -F "title=WAF log of the test"
```

#### Approve or reject a request (**changes data**)

`POST /control-uses/{id}/approve/` (optional `{"updated": "<the request's updated time>"}`: refused if the request
changed since you read it) and `POST /control-uses/{id}/reject/` with `{"reason": "…"}` · `risk_acceptance.approve` on
the asset (Maintainer and Owner)

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/control-uses/3/approve/" -d '{"updated": "2026-12-25T15:09:10.369537Z"}'
```

```json
{"id": 3, "workflow_state": "active", "in_force": true, "approver_detail": {"id": 2, "username": "bob"},
 "approved_at": "2026-12-25T15:12:41.428408Z", "valid_until": "2027-03-25", "levels_without": {"urgent": 1},
 "levels_with": {"medium": 1}}
```

The risk of the findings changes at once, also for `GET /findings/57/`. With **Block self-approval** (**Settings ›
System settings › Accepted risks**, on by default), the person who asked gets 400 "You cannot approve a control you
asked for.", superusers too. When the request changed in the meantime: 400 "This request changed after you opened it.
Review it again before you approve it."

<a name="approve-in-steps-new-in-223"></a>

#### Approve in steps *(new in 2.2.3)* (**changes data**)

The system settings can ask for more than one person ([Who approves
controls](../administration/07-system-settings.md#who-approves-controls-new-in-223)): first the owner of a finding that the
request covers, then one person of each approver. In the examples, carol owns the finding, bob is in AppSec, and omar is
the VAPT lead.

Fields marked *not in the list* come only when you read one request with `GET /control-uses/{id}/`.

| Field of a request | Meaning |
|---|---|
| `stage` | what it waits for: `confirm` (the owner), `approve`, or empty |
| `waits_for` | the names of the steps that are next, not of people: `Owner of the finding`, or the approvers as the system settings call them. Empty when one approval by anybody who may approve is enough |
| `approved_by` | the people who have approved it already |
| `steps` | *not in the list*: who confirmed and approved it (`person`, `decided_at`; `instead`: an administrator, in place of them), and who can do it now (`people` and `teams`, together at most three names, `more`: how many others; `nobody`: only an administrator can; `stuck`: nobody can) |
| `confirm_as` | *not in the list*: how you can confirm it now: `owner`, `all` (an administrator, instead of the owner) or empty |
| `approve_as` | *not in the list*: the steps you can approve now |
| `can_reject` | *not in the list*: whether you can reject it. The person who asked cannot: they withdraw it with `end/` |
| `why_not` | *not in the list*: why you cannot decide now, although you approve controls |
| `owner` | in `findings`, *not in the list*: who owns the finding: the person it is assigned to and its owner team; empty when nobody does |

The owner confirms it with `POST /control-uses/{id}/confirm/` (optional `updated`, as for an approval) ·
`risk_acceptance.view` on the asset, for an owner of a finding it covers. The owner who is asked can also refuse it with
`reject/`:

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" "$YQ/control-uses/3/confirm/"
```

```json
{"id": 3, "workflow_state": "pending", "stage": "approve", "waits_for": ["AppSec", "VAPT lead"], "approved_by": []}
```

An approval before that answers 400 "The owner of the finding has to confirm this control first." After it, bob approves
for AppSec, and the request still waits:

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/control-uses/3/approve/" -d '{}'
```

```json
{"id": 3, "workflow_state": "pending", "stage": "approve", "waits_for": ["VAPT lead"],
 "approved_by": [{"id": 2, "username": "bob"}]}
```

With the approval of omar, `workflow_state` becomes `active`. Without `step`, an approval counts for the approver you
belong to. An administrator (superuser) who belongs to none approves instead of all of them; to approve instead of one,
send its `step` from `approve_as`. An administrator who has approved for their own part has to send `step` to approve
instead of others too, so that a repeated call does not do that:

```json
{"approve_as": [{"step": "a1f0c2d4e5b6", "name": "AppSec", "instead": true},
                {"step": "7b9d3e1c0a24", "name": "VAPT lead", "instead": true}, {"step": "all", "name": "", "instead": true}]}
```

The two settings, for a superuser: `groups` and `users` are ids. Send all rows, because the list is replaced. Approvals
belong to the `id` of their row. Send the `id` back with the row, or leave it out: then the row with the same name keeps
its `id`. A row with a new name and no `id` is a new approver, and earlier approvals do not count for it.

```bash
curl -s --cacert tls.crt -X PATCH -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/settings/" -d '{"control_owner_confirms": true, "control_approvers": [{"name": "AppSec", "groups": [2], "users": []}, {"name": "VAPT lead", "groups": [], "users": [6]}]}'
```

#### End a control, or withdraw a request (**changes data**)

`POST /control-uses/{id}/end/` (optional `reason`, and `updated` as above: refused when somebody changed or approved the
request since you read it) · `risk_acceptance.edit`; the person who asked can withdraw a waiting request without it.
Nothing is deleted: `DELETE` answers 405, and the request stays as a record.

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/control-uses/3/end/" -d '{"reason": "The rule was removed."}'
```

```json
{"id": 3, "workflow_state": "revoked", "in_force": false, "close_reason": "The rule was removed.",
 "closed_at": "2027-01-12T08:30:10.648782Z"}
```

#### List the requests and approvals

`GET /control-uses/` · `risk_acceptance.view` (**Respond › Accepted risks**, tab **Controls**)

| Parameter | Meaning |
|---|---|
| `workflow_state` | `pending`, `active`, `rejected`, `expired`, `revoked` (comma-separated) |
| `asset`, `control` | the requests for the controls of an asset / for one control |
| `q`, `o` | text in the name of the control, the proof and the vulnerability ids; sort by `created`, `valid_until`, `id` |

What waits for approval, and what ends next:

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/control-uses/?workflow_state=pending"
```

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/control-uses/?workflow_state=active&o=valid_until&limit=10"
```

```json
{"count": 2, "next": null, "previous": null, "results": [
  {"id": 1, "control_detail": {"id": 1, "name": "WAF in front of Checkout API", "enabled": true}, "asset_name": "Checkout API",
   "covers": "CVE-2022-22965", "effect": "blocks", "valid_until": "2027-03-25", "days_left": 90,
   "workflow_state": "active", "in_force": true}
]}
```

`in_force` is `true` while it counts: approved, switched on, and its last day has not passed. `GET /control-uses/{id}/`
also answers the findings it covers with their risks (`findings_count` is `null` when you may not see findings of the
asset), the findings it was asked for on (`asked_on`), a request to extend it that waits for approval (`waiting`), what
else was decided about the same vulnerabilities (`earlier`), and the `files`.

<a name="finding-groups"></a>

### Bundles

Bundles of findings of one scan that are handled together, for example one ticket per bundle (**Findings ›
Bundles**; **Finding groups** before 1.1.29). *(2.0.0)* `/api/v3/` calls them bundles too (`/bundles/`, `bundle`);
`/api/v2/` calls them finding groups (`/finding-groups/`, `finding_group`). Findings join a bundle with the bulk action
`bundle` (section 6), or at upload with `bundle_by`.

*(1.1.26)* While **Bundles** is off under **Settings › System settings**, `POST /bundles/` and `PUT`, `PATCH`
and `DELETE /bundles/{id}/` answer 403 `{"detail": "Bundles are turned off. An administrator can turn them on
under Settings › System settings."}` (before 1.1.29 "Finding groups are turned off. …"), and the bulk action
`bundle` answers 400 with the same message. `GET` still lists and reads the bundles made before, and their
findings stay in them. An upload with `bundle_by` makes no bundle, as before 1.1.26.

`GET /bundles/` (filter `scan`, `q`) · `bundle.view`; `POST /bundles/` with `scan` and `name`
(**changes data**) · `bundle.add`

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/bundles/" -d '{"scan": 20, "name": "Outdated Java libraries"}'
```

```json
{"id": 1, "name": "Outdated Java libraries", "scan": 20, "scan_name": "Trivy", "asset_name": "Web shop",
 "creator": 1, "creator_name": "alice", "max_severity": null}
```

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/findings/bulk/" -d '{"ids": [266, 275], "bundle": 1}'
```

```json
{"updated": 2, "skipped": []}
```

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/bundles/?scan=20"
```

```json
{"count": 1, "next": null, "previous": null, "results": [
  {"id": 1, "name": "Outdated Java libraries", "scan": 20, "finding_count": 2, "open_count": 2, "max_severity": "Critical"}
]}
```

### Write-ups

Reusable texts for findings written by hand (**Findings › Write-ups**; *(2.0.0)* `/write-ups/` on `/api/v3/`,
finding templates on `/api/v2/`).

`GET /write-ups/` (`q`) · any signed-in user; `POST /write-ups/` (**changes data**) ·
`config.templates` (Manage write-ups and report layouts)

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/write-ups/" -d '{"title": "Race condition in a balance transfer", "severity": "High", "cwe": 362, "description": "Parallel requests can spend the same balance twice.", "remediation": "Serialize transfers per account."}'
```

```json
{"id": 3, "title": "Race condition in a balance transfer", "severity": "High", "cwe": 362, "cvssv3": "",
 "vulnerability_ids": [], "tags": [], "last_used": null}
```

### Vulnerability explorer

Findings grouped per vulnerability id (CVE, GHSA, …) with EPSS and CISA KEV data (**Respond › Vulnerability explorer**).
Takes the findings filters of section 6 to narrow the findings counted; `q` searches the id. Another parameter answers
400 (1.1.13).

`GET /vulnerability-explorer/` · `finding.view` · `o`: `findings_active` (default, descending), `findings_total`,
`assets_impacted`, *(new in 1.1.16)* `assets_active`, `epss_score`, `first_seen`, `last_seen`, `vuln_id`, `kev_date`

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/vulnerability-explorer/?known_exploited=true&o=-epss_score"
```

```json
{"count": 5, "next": null, "previous": null, "results": [
  {"id": 2, "vuln_id": "CVE-2021-44228", "type": "cve", "url": "https://nvd.nist.gov/vuln/detail/CVE-2021-44228",
   "severity": "Critical", "epss_score": 0.975, "epss_percentile": 0.999, "known_exploited": true,
   "ransomware_used": true, "kev_date": "2021-12-10", "findings_total": 5, "findings_active": 4, "assets_impacted": 5,
   "first_seen": "2026-06-02", "last_seen": "2026-11-22"}
]}
```

*(new in 1.1.16)* Each row also has `assets_active`, the assets with an open finding of the vulnerability (the column
**Assets affected**, and **Endpoints affected** on **Scope › Endpoints › Vulnerabilities**), next to
`assets_impacted` (the assets with any finding of it) and `assessments_impacted`. The vulnerabilities
spread across the most endpoints:

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/vulnerability-explorer/?asset_type=endpoint&o=-assets_active&limit=2"
```

```json
{"count": 7, "next": "https://yaqiz.example.com/api/v3/vulnerability-explorer/?asset_type=endpoint&limit=2&o=-assets_active&offset=2",
 "previous": null, "results": [
  {"id": 24, "vuln_id": "CVE-2099-1005", "type": "cve", "severity": "Critical", "known_exploited": null,
   "findings_total": 5, "findings_active": 5, "assets_impacted": 5, "assets_active": 5, "assessments_impacted": 5,
   "first_seen": "2026-12-03", "last_seen": "2026-12-03"},
  {"id": 25, "vuln_id": "CVE-2099-1006", "type": "cve", "severity": "Medium", "known_exploited": null,
   "findings_total": 4, "findings_active": 4, "assets_impacted": 4, "assets_active": 4, "assessments_impacted": 4,
   "first_seen": "2026-12-03", "last_seen": "2026-12-03"}
]}
```

`GET /enrichment/` shows when EPSS and KEV data were last loaded (`last_enriched`) and how many CVEs you can see are
known exploited.

### Root causes

Open findings correlated into root causes: one vulnerable component version (fixing it closes all its findings), or a
CVE without a component (**Respond › Root causes**). Each row has the findings-list `link` that shows exactly the findings
it counted.

`GET /root-causes/` · `finding.view` · `q` filters the keys · at most 1,000 rows, highest priority first

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/root-causes/?q=log4j"
```

```json
{"count": 1, "results": [
  {"key": "log4j-core@2.14.1", "type": "component", "fix": "2.17.1", "cves": 1, "findings": 5, "assets": 5,
   "organizations": 2, "priority": 1051, "risk": "urgent",
   "link": "/findings?component_name_exact=log4j-core&component_version_exact=2.14.1&is_open=true"}
]}
```

---

## 8. Advisories and feeds

### List advisories

New CVEs and vendor advisories from the feeds, with the open findings and assets each one affects among those you can
see (**Respond › Advisories**).

`GET /advisories/` · any signed-in user

| Parameter | Meaning |
|---|---|
| `affects` | `true`: advisories that affect open findings you can see |
| `exploited` | `true`: known exploited (CISA KEV) |
| `watchlist` | `true`: matching a watchlist term |
| `acknowledged` | `false`: not reviewed yet (the **Not reviewed** tab) |
| `severity` | `Critical`, `High`, `Medium`, `Low` or `unknown` |
| `source`, `kind` | feed ids / feed kinds (`kev`, `nvd`, `github`, `rss`) |
| `published_after`, `published_before` | dates |
| `q` | text in the title, summary, id or CVE |
| `o` | `-published` (default), `published`, `-cvss_score`, `-epss_score`, `-first_seen` |

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/advisories/?affects=true&acknowledged=false"
```

```json
{"count": 5, "next": null, "previous": null, "results": [
  {"id": 2, "source": {"id": 1, "name": "CISA KEV", "kind": "kev"}, "external_id": "CVE-2022-22965",
   "title": "Spring Framework JDK 9+ Remote Code Execution Vulnerability", "severity": "", "cve_ids": ["CVE-2022-22965"],
   "published": "2022-04-04T00:00:00Z", "known_exploited": true, "kev_date": "2022-04-04", "due_date": "2022-04-25",
   "epss_score": 0.974, "watch_matches": [], "affected": {"findings": 5, "assets": 5}, "acknowledged": false}
]}
```

`GET /advisories/{id}/` returns one advisory with its summary, references and products.

### The advisory tiles

`GET /advisories/summary/` · any signed-in user: the counts of the tiles (new, exploited and watchlist matches in the
last 7 days, affecting your findings, not reviewed)

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/advisories/summary/"
```

```json
{"total": 7, "new_7d": 0, "exploited_7d": 0, "watchlist_7d": 0, "affecting": 5, "unacknowledged": 7}
```

### Mark an advisory reviewed (**changes data**)

**Mark reviewed**: the advisory shows **Reviewed** for everyone. `{"acknowledged": false}` takes it back.

`POST /advisories/{id}/acknowledge/` · `config.settings` (Edit system settings), or a global role with `finding.edit`
(such as Analyst)

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/advisories/2/acknowledge/" -d '{"acknowledged": true}'
```

```json
{"id": 2, "external_id": "CVE-2022-22965", "acknowledged": true, "acknowledged_by": "alice",
 "acknowledged_at": "2026-11-30T10:40:21.008000Z"}
```

### The watchlist

Products and words that make an advisory interesting even without a matching finding (**Watchlist**). Read by
everyone; changed with `config.settings`.

`GET /advisory-watches/` · any signed-in user; `POST /advisory-watches/` with `term` and
`DELETE /advisory-watches/{id}/` (**changes data**) · `config.settings`; `GET /advisory-watches/suggest/` proposes terms
from your components and assets

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/advisory-watches/"
```

```json
{"count": 3, "next": null, "previous": null, "results": [
  {"id": 1, "term": "FortiOS", "enabled": true, "created_by_name": null, "created": "2026-11-28T10:03:11.296342Z", "matches_30d": 0}
]}
```

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/advisory-watches/" -d '{"term": "Spring Framework"}'
```

```json
{"id": 4, "term": "Spring Framework", "enabled": true, "created_by_name": "Alice Moreau (alice)", "matches_30d": 0}
```

```bash
curl -s --cacert tls.crt -X DELETE -H "Authorization: Token $TOKEN" "$YQ/advisory-watches/4/" -o /dev/null -w "%{http_code}\n"
```

```text
204
```

### Advisory feeds

The feeds Yaqiz polls every hour (**Settings › Risk & matching › Advisory feeds**): CISA KEV, NVD, the GitHub Advisory
Database and RSS feeds.

`GET /advisory-sources/` · `config.settings`; `PATCH /advisory-sources/{id}/` (for example `enabled`) and
`POST /advisory-sources/{id}/poll/` (**Poll now**) (**changes data**) · `config.settings`

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/advisory-sources/"
```

```json
{"count": 7, "next": null, "previous": null, "results": [
  {"id": 1, "name": "CISA KEV", "kind": "kev", "url": "https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json",
   "enabled": true, "builtin": true, "has_token": false, "last_polled_at": "2026-11-30T10:00:02.000000Z",
   "last_ok_at": "2026-11-30T10:00:02.000000Z", "last_error": "", "advisory_count": 4}
]}
```

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" "$YQ/advisory-sources/1/poll/"
```

```json
{"ok": true, "new": 2, "updated": 1, "error": ""}
```

A failed poll answers `"ok": false` with the reason in `error`, for example `Connection timed out (www.cisa.gov)`:
check **Settings › System settings › Outbound connections** and the server's proxy settings.

---

<a name="9-insights-and-home"></a>

## 9. Statistics and Home

<a name="insights-pages"></a>

### Statistics pages

The six pages of **Workspace › Statistics** (**Insights** before 2.0.0): `executive` (**Leadership**), `priority`
(**Risk**), `program` (**Coverage**), `remediation` (**Fix progress**), `aging` (**Aging**, *new in 1.1.14*) and `tool`
(**Sources**). *(1.1.29)* The pages have new names on screen; the API keeps the page keys and the path `/insights/`.
*(2.0.0)* On `/api/v3/` the counts, charts and tile keys use the v3 names (`confirmed`, `fixed`, `scans`, `scans_run`,
`assets_scanned`, `scans_by_scanner`, `fixed_sla_by_risk`), and every `link` the v3 filter keys. Each answers
the figures of its tiles, charts and tables; every tile and chart point has the findings-list `link` that shows exactly
what it counts. Everything is counted over the findings you can see.

`GET /insights/{page}/` · any signed-in user (`finding.view` decides what is counted)

The scope filters, the same on every page:

| Parameter | Meaning |
|---|---|
| `organization`, `asset` | ids, comma-separated |
| `owned_by`, `owned_by_group` | user ids or `me` / group ids (the **Owner** and **Group** filters) |
| `tags` | tags of the findings or of their assets |
| `scanner`, `scanner_category` | scanner names (`Trivy`; *1.1.29:* an earlier name such as `Trivy Scan` works too) / scanner categories (`SAST`, `Infrastructure`, …) |
| `category`, `end_of_life`, `age_gte`, `age_lte` | as in the findings list (section 6); the ages follow the aging methodology *(since 1.1.14)* |
| `asset_end_of_life` | *(new in 1.1.14)* `true`: **EOS / EOL › On end-of-life servers**: the findings, and the assets and scans counted, of the end-of-life servers and their applications |
| `asset_type` | *(new in 1.1.15)* **Asset type**: the findings, and the assets and scans counted, of assets of that type (`endpoint` for **Statistics › Endpoints**) |
| `date_after`, `date_before` | *(new in 1.1.13)* found on or after / on or before a day (`YYYY-MM-DD`): the days picked on the **Age** calendar. They decide which findings are counted; `date_range` still sets the period of the charts over time |
| `date_range` | the timeframe in days, 1 to 730 (default 90); or `start_date` and `end_date` (`YYYY-MM-DD`) |

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/insights/executive/?organization=2&date_range=30"
```

```json
{
  "window": {"start": "2026-10-31", "end": "2026-11-30", "days": 30},
  "summary": {"active": 70, "confirmed": 12, "critical": 20, "high": 24, "medium": 19, "low": 5, "info": 2,
              "risk_urgent": 20, "risk_needs_action": 1, "within_sla": 31, "outside_sla": 37, "sla_compliance": 45.6,
              "fixed": 47, "mttr": 37.6},
  "organizations": [{"id": 2, "name": "Retail", "active": 70, "critical": 20, "sla_compliance": 45.6, "mttr": 37.6}],
  "assets": [{"id": 8, "name": "Checkout API", "organization": "Retail", "grade": "F", "grade_numeric": 31, "active": 16,
              "critical": 6}]
}
```

*(1.1.29)* Each asset row also has `grade_numeric`, the score (0 to 100) of the asset's **Grade** (`grade`, `A` to
`F`).

*(new in 1.1.15)* The **Leadership** page (`executive`) for endpoints only:

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/insights/executive/?asset_type=endpoint&date_range=90"
```

```json
{
  "window": {"start": "2026-09-03", "end": "2026-12-02", "days": 90},
  "summary": {"active": 19, "critical": 0, "high": 13, "medium": 5, "low": 1, "info": 0, "within_sla": 19, "outside_sla": 0,
              "sla_compliance": 100.0, "fixed": 0, "mttr": null},
  "assets": [{"id": 22, "name": "desktop-108.example.com", "organization": "Internal IT", "grade": "F", "active": 5, "high": 3}]
}
```

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/insights/priority/?organization=2&owned_by=me"
```

```json
{
  "tiles": [{"key": "urgent", "label": "Total Urgent Risk Findings", "value": 9,
             "link": "/findings?organization=2&owned_by=me&risk=urgent&is_open=true"}],
  "charts": {"total_by_risk": {"labels": ["Urgent", "Needs action", "Medium", "Low"],
                               "series": [{"name": "Findings", "data": [9, 0, 21, 2]}]}},
  "window": {"start": "2026-09-01", "end": "2026-11-30", "days": 90}
}
```

The other pages, with the same filters:

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/insights/remediation/?organization=4&scanner_category=Infrastructure"
```

```json
{"tiles": [{"key": "open", "label": "Total Open Findings", "value": 4,
            "link": "/findings?organization=4&scanner_category=Infrastructure&is_open=true"}],
 "charts": {"open_over_time": {"labels": ["2026-11-24", "2026-11-30"], "series": [{"name": "Open", "data": [0, 4]},
                                {"name": "Past SLA", "data": [0, 0]}], "bucket": "week"},
            "past_sla_by_asset": []}}
```

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/insights/program/?date_range=180"
```

```json
{"tiles": [{"key": "fixed", "label": "Findings Fixed", "value": 450, "sub": "135 in most recent period"},
           {"key": "hours", "label": "Hours Saved", "value": 145.0}],
 "charts": {"findings_fixed": {"labels": ["2026-10-31", "2026-11-30"], "series": [{"name": "Fixed", "data": [83, 135]}],
                               "bucket": "month"}}}
```

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/insights/tool/?scanner=Trivy"
```

```json
{"tiles": [{"key": "tools", "label": "Number of Tools Used", "value": 1}, {"key": "fp", "label": "False Positive Findings", "value": 5}],
 "charts": {"severity_by_tool": {"labels": ["Trivy"], "series": [{"name": "Critical", "data": [21]}, {"name": "High", "data": [33]}]}},
 "tables": {"severity_by_tool_monthly": [{"month": "2026-11-01", "tool": "Trivy", "total": 42, "critical": 13, "high": 20}]}}
```

*(new in 1.1.14)* **Statistics › Aging**: the open findings (and the risk-accepted ones when the methodology includes
them) as of today, whatever `date_range` says. `methodology` is the aging methodology (section 14); the `matrix` has a
row per severity and a cell per age range, each with its findings `link`; `severities` holds the average and median
age, `aged` and `aged_pct` per severity; `oldest` the 10 oldest findings. Every link carries the page's filters.

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/insights/aging/?organization=4"
```

```json
{
  "methodology": {"age_start": "discovered", "include_risk_accepted": false, "age_ranges": [30, 60, 90, 180, 365],
                  "aged_after": {"Critical": 30, "High": 60, "Medium": 90, "Low": 180, "Info": null}, "population": {"is_open": "true"}},
  "tiles": [{"key": "open", "label": "Open findings", "value": 38, "link": "/findings?organization=4&is_open=true"},
            {"key": "aged", "label": "Aged findings", "value": 24, "sub": "63.2% past the aging threshold", "link": "/findings?organization=4&aged=true"},
            {"key": "average", "label": "Average age", "value": 111.7, "sub": "days"},
            {"key": "median", "label": "Median age", "value": 120.0, "sub": "days"}],
  "matrix": {"labels": ["0-30 days", "31-60 days", "61-90 days", "91-180 days", "181-365 days", "Over 365 days"],
             "rows": [{"severity": "Critical", "total": 8, "link": "/findings?organization=4&is_open=true&severity=Critical",
                       "cells": [{"value": 0, "link": "/findings?organization=4&is_open=true&severity=Critical&age_gte=0&age_lte=30"},
                                 {"value": 6, "link": "/findings?organization=4&is_open=true&severity=Critical&age_gte=91&age_lte=180"}]}]},
  "severities": [{"severity": "Critical", "open": 8, "average": 193.4, "median": 165.0, "aged_after": 30, "aged": 8, "aged_pct": 100.0,
                  "aged_link": "/findings?organization=4&aged=true&severity=Critical"}],
  "oldest": [{"id": 674, "title": "Outdated OpenSSL library", "severity": "Critical", "asset": "srv02.example.com", "asset_id": 19, "age": 316,
              "start": "2026-01-20", "status": "Open", "aged": true, "url": "/findings/674"}]
}
```

The **Leadership** chart `open_by_age` follows the methodology too, with a `links` list: the findings of each range.

An unknown page answers 400
(`Unknown Statistics page. Use one of: executive, priority, program, remediation, aging, tool.`).

<a name="the-insights-menu-new-in-1118"></a>

### The Statistics menu *(new in 1.1.18)*

The pages of **Workspace › Statistics** in their order. A built-in page (`kind` `builtin`) shows the figures of
`GET /insights/{page}/` with its `params`: **Endpoints** is `executive` with `asset_type=endpoint`. A page of widgets
(`kind` `widgets`) holds `widgets` and `layout` as a dashboard does; its widgets get their numbers from
`POST /widget-data/{kind}/` (section 10) with the page's filters in `scope`, an object of the scope filters above
without the timeframe (`{"organization": "2"}`). The list is not paged.

`GET /insights-pages/` · any signed-in user; `POST`, `PATCH` and `DELETE` on `/insights-pages/`,
`POST /insights-pages/{id}/restore/` and `POST /insights-pages/reorder/` · superusers only (403 "Only superusers can
add, change, move, remove or restore Statistics pages.")

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/insights-pages/"
```

```json
[
  {"id": 1, "builtin": "executive", "kind": "builtin", "page": "executive", "params": {}, "name": "Leadership",
   "default_name": "Leadership", "description": "", "position": 0, "removed": false, "layout": {}, "widgets": {},
   "visible_users": [], "visible_groups": [], "visible_to": {"users": [], "groups": []}, "can_edit": true},
  {"id": 8, "builtin": "", "kind": "widgets", "page": null, "params": {}, "name": "Board view",
   "default_name": null, "description": "For the board", "position": 7, "removed": false,
   "layout": {"w1": {"x": 0, "y": 0, "w": 3, "h": 2}}, "widgets": {"w1": {"id": "w1", "title": "Open criticals", "type": "stat", "query": {"model": "finding", "filters": {"is_open": "true", "severity": "Critical"}}, "options": {}}},
   "visible_users": [5], "visible_groups": [], "visible_to": {"users": [{"id": 5, "username": "carol", "display_name": "Carol Example (carol)"}], "groups": []},
   "can_edit": true}
]
```

| Call | What it does |
|---|---|
| `POST /insights-pages/` | Adds a page of widgets at the end of the menu: `name` (unique in the menu, in any letter case), `description` (up to 500 characters), `widgets`, `layout`. At most 50 pages, removed built-in pages included |
| `PATCH /insights-pages/{id}/` | Renames a page, changes its description, or the widgets of a page of widgets. The content of a built-in page cannot be changed |
| `DELETE /insights-pages/{id}/` | Deletes a page of widgets; removes a built-in page (`removed` becomes `true`, and an upgrade does not bring it back) |
| `POST /insights-pages/{id}/restore/` | Puts a removed built-in page back at the end of the menu |
| `POST /insights-pages/reorder/` | `{"order": [1, 2, 8, 3, 4, 5, 6, 7]}`: every page of the menu once, removed pages left out |

Superusers also get the removed built-in pages. *(1.1.21)* `visible_users` and `visible_groups` (ids, at most 500 each)
limit a page to chosen people and groups, the **Visible to** of **Page settings**; both empty means everyone. Only
superusers set and see them, and `visible_to` names them. Everyone else gets only the pages they may see, without
`visible_users` and `visible_groups` (`visible_to` is `null`); another page answers 404.

```bash
curl -s --cacert tls.crt -X PATCH -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/insights-pages/8/" -d '{"visible_users": [5], "visible_groups": [3]}'
```

Refusals (400): "The Statistics menu already has a page with this name.", "The Statistics menu holds at most 50
pages, removed built-in pages included. Delete a page first.", "The content of a built-in Statistics page cannot be
changed: rename, move or remove it, or add a page of widgets.", "Only a removed built-in page can be restored.", "The
Statistics menu already has a page named “…”. Rename that page first, then restore this one.", "Each page may be
listed once.", "List every page of the Statistics menu once (removed pages excluded)." *(1.1.21)* Without a valid license `can_edit` is
`false` and changes are refused (403 `license_read_only`). *(1.1.29)* The built-in pages are named **Leadership**,
**Risk**, **Coverage**, **Fix progress** and **Sources** (`default_name`); the upgrade renamed only the pages that
still had their 1.1.28 names (**Executive**, **Priority**, **Program**, **Remediation**, **Tool**).

### Home: the Command Center

The figures of **Workspace › Home**: the posture score and its parts, the findings brought in per scanner, the flow from
processed to actionable findings, the outcomes and the asset strip, for the last `window_days` days (1 to 3650, default
30). *(1.1.23)* `date_from` and `date_to` (`YYYY-MM-DD`, both given, the end not before the start, at most 3650 days
apart) count a calendar period instead, as **Custom** on Home does; a period wins over `window_days`. The answer also
holds `snapshot`, the **Snapshot** card: groups of numbers (`key`, `title`, `link` and `items`, each item with its
`label`, `value` and the `link` of the list that shows what it counted), limited to what you may see.

`GET /command-center/` · any signed-in user

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/command-center/?window_days=30"
```

```json
{
  "window_days": 30,
  "posture": {"score": 382, "band": "at_risk", "weakest": "burden",
              "components": [{"key": "burden", "label": "Open severity burden", "weight": 300, "points": 90}]},
  "sources": [{"name": "Trivy", "count": 42, "previous": 16, "link": "/findings?scanner=Trivy&created_past_days=30"}],
  "flow": {"processed": 145, "unique": 132, "actionable": 42, "matched_existing": 13},
  "outcomes": {"needs_attention": 72, "in_progress": 10, "resolved": 134, "accepted_risk": 3, "accepted_expiring_30d": 1,
               "findings_with_control": 1, "reduced_with_controls": 0},
  "strip": {"vulnerable_assets": 14, "never_scanned_assets": 0, "total_assets": 15, "active_findings": 182, "median_ttr_days": 16},
  "links": {"needs_attention": "/findings?is_open=true&needs_attention=true"}
}
```

*(new in 2.2.2)* `outcomes.findings_with_control` counts the open findings with a control in place (**Reduced with
controls** on Home). `outcomes.reduced_with_controls` still counts the active accepted risks with the decision
**Reduce**.

<a name="my-work"></a>

### My tasks

Your queue (**Workspace › My tasks**): overdue and soon-due findings assigned to you, reviews waiting for you, and what
waits on others.

`GET /my-work/` · any signed-in user

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/my-work/"
```

```json
{
  "counters": {"overdue": 36, "due_7_days": 1, "reviews_waiting": 3, "waiting_on_others": 0},
  "items": [{"kind": "finding", "id": 370, "title": "CVE-2020-14343: Arbitrary code execution in PyYAML full_load",
             "severity": "Critical", "asset": "Checkout API", "reason": "Assigned to me", "due": "2026-06-09",
             "section": "overdue", "url": "/findings/370"}],
  "waiting_on_others": [],
  "team_queue_count": 0
}
```

*(new in 2.2.2)* An item of the `kind` `control` is a control that waits for your approval (`reason` "Approval
requested", `next_step` `approve_control`) or, *new in 2.2.3*, for your confirmation as the owner of the finding
("Confirmation requested", `confirm_control`), or one that ends within 30 days ("Control ends", `renew_control`): you
asked for it, or you confirmed or approved it and may ask for it again. *(changed in 2.2.3)* What waits for your
decision, accepted risks too, has the
`section` `decide`; before, it was `no_due_date`. Its `url` is the page of the request:

```json
{"kind": "control", "id": 3, "title": "WAF in front of Payment Gateway: CVE-2021-44228", "severity": null,
 "asset": "Payment Gateway", "url": "/risk-acceptances/controls/3", "reason": "Approval requested", "due": null,
 "next_step": "approve_control", "section": "decide"}
```

### Search and the calendar

`GET /search/?q=<text>&limit=<1 to 50 per type>` is the search box of the top bar (findings, assets, assessments,
scans, organizations and vulnerabilities); `GET /calendar/?start_date=…&end_date=…` lists assessments and scans in a
period (**Workspace › Calendar**; `include_scans=false` leaves the scans out, `assessment_types=pipeline` keeps the
**Pipeline** assessments) · any signed-in user. *(2.0.0)* On `/api/v2/` these are `include_tests` and
`engagement_types` (`CI/CD`, *1.1.29:* also `Pipeline`)

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/search/?q=web%20shop&limit=5"
```

```json
{"query": "web shop", "results": [{"type": "asset", "id": 6, "title": "Web shop", "subtitle": "Retail", "url": "/assets/6"}]}
```

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/calendar/?start_date=2026-12-01&end_date=2027-01-31&include_scans=false"
```

```json
[{"type": "assessment", "id": 23, "title": "Threat Model Review", "start": "2026-12-02", "end": "2026-12-12",
  "status": "planned", "status_label": "Planned", "asset": "Marketing Site", "lead": "carol", "url": "/assessments/23"}]
```

*(1.1.29)* `status_label` gives the name on screen. *(2.0.0)* On `/api/v3/`, `type` is `assessment` or `scan` (in the
search answer too) and an assessment's `status` is its v3 value (`planned`, `in_progress`, `on_hold`, `done`,
`cancelled`); `/api/v2/` keeps `engagement`, `test` and the stored value (`Not Started` …). The addresses in `url` are
the new ones (`/assessments/…`, `/scans/…`), in the search answer too.

*(1.1.26)* The **Calendar** switch under **Settings › System settings** hides the calendar in the web interface only:
`GET /calendar/` still answers while the switch is off.

---

## 10. Dashboards and reports

### List dashboards

Your dashboards, the shared ones and the starter dashboards (**Workspace › Dashboards**), with their widgets.

`GET /dashboards/` · any signed-in user · not paged; `GET /dashboards/{id}/` returns one. *(changed in 2.2.4)* `owner` and
`owner_name` are `null` when you cannot look that person up

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/dashboards/"
```

```json
[
  {"id": 1, "uuid": "5d0c3c3e-8a9f-4c43-9a3e-0f1f2a3b4c5d", "name": "Default Dashboard", "owner": null, "owner_name": null,
   "is_shared": true, "is_default": false, "is_starter": true, "can_edit": true,
   "widgets": {"15bb67ad-7c8c-4397-ae64-8ea057def6c2": {"id": "15bb67ad-7c8c-4397-ae64-8ea057def6c2", "title": "Passing Assets",
               "type": "stat", "query": {"model": "asset", "filters": {"grade": "A,B,C"}}}},
   "layout": {"15bb67ad-7c8c-4397-ae64-8ea057def6c2": {"x": 0, "y": 0, "w": 3, "h": 2}}}
]
```

### Copy a dashboard (**changes data**)

Starter and shared dashboards are changed by copying them: the copy is yours. `PATCH /dashboards/{id}/` changes your
own (`name`, `widgets`, `layout`, `is_shared`, `is_default`); `DELETE /dashboards/{id}/` deletes it.

`POST /dashboards/{id}/clone/` with an optional `name` · any signed-in user

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/dashboards/2/clone/" -d '{"name": "Retail risk"}'
```

```json
{"id": 3, "name": "Retail risk", "owner": 1, "owner_name": "alice", "is_shared": false, "is_starter": false, "can_edit": true}
```

```bash
curl -s --cacert tls.crt -X PATCH -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/dashboards/3/" -d '{"is_shared": true}'
```

```json
{"id": 3, "name": "Retail risk", "is_shared": true}
```

### Widget data

What a dashboard widget shows, for any query: a count, a ranked table, a chart, the Command Center figures or the
posture score. The query is the widget's `query` object; its `filters` are the filter keys of its `model` (see
[2. Filter queries](02-filter-queries.md)). Another key is refused: `{"filters": ["Unknown filter: severty. Did you
mean severity?"]}`.

`POST /widget-data/{kind}/` · any signed-in user. `kind` is `count` (one number), `top_records` (a ranked table),
`command_center`, `posture`, or `aggregate` for the chart widget types (bar, line, pie, …) and the **Table** widget
(`pivot`, *new in 1.1.20*), which takes `group_by`
(`GET /widget-data/catalog/` lists the `endpoint` of each widget type).

| Field | Meaning |
|---|---|
| `model` | `finding` (default), `asset`, `assessment`, `scan`, `risk_acceptance`, `software` *(new in 1.1.23)*; *(2.0.0)* `engagement` and `test` on `/api/v2/` |
| `filters` | an object of filters |
| `metric` | for `top_records`: what to rank by, for assets `open_findings`, `grade_numeric`, `user_records`, `revenue`, `end_of_support_date` *(new in 1.1.13)*, `last_seen` *(new in 1.1.15)*; for findings `priority`, `epss_score`, `risk_score`, `cvssv3_score`; *(new in 1.1.23)* for software `cve_count`, `kev_count`, `highest_cvss`, `installations` |
| `aggregation` | *(new in 1.1.15)* `distinct_assets` for `count` and charts of findings: each asset counted once (**Count** › **Distinct assets**); refused for other models ("Counting distinct assets works for findings only."). *(new in 1.1.23)* `installations` and `distinct_cves` for software (**Count** › **Installations**, **Distinct CVEs**); refused for other models ("Counting installations or distinct CVEs works for software only."). Also `sum`, `avg`, `max`, `min` with a `metric` (for software `cve_count`, `kev_count`, `possible_count` or `highest_cvss`) |
| `limit`, `sort` | `top_records`: the number of rows (1 to 100, default 10) and `desc` (default) or `asc`; rows without a value come last. Charts: the number of groups (0 to 1,000; 0 or empty: all) |
| `group_by` | for charts: `severity`, `risk`, `organization`, `asset`, `scanner` (**Scanner** in the editor, **Tool** before 1.1.30), `category` (vulnerability category), `scanner_category` (**Scanner category**), `age_bucket` (**Age range**, *new in 1.1.14*), … (the catalog lists them); for assets also `operating_system`, `end_of_support_entry` (**Operating system version**) and `end_of_life` *(new in 1.1.13)*; *(new in 1.1.15)* for findings `asset_type`, `title`, `vulnerability_id`, for assets `department`; *(new in 1.1.23)* for software only `vendor`, `product`, `organization` and `severity` (**Worst severity**) |
| `group_by` (1.1.20) | *(new in 1.1.20)* for findings `owner_group` and `owner`: a finding counts under every group or person that owns it (the rules of the **Group** and **Owner** filters); the answer says `"overlap": true`. Not as `series_by`, and only with a count or `distinct_assets` |
| `totals` | *(new in 1.1.20)* `true` for charts: adds `totals`, counted on the records themselves (each once): `value` all of them, `series` one per series, `rows` one per group of a split chart. Anything but `true` or `false` is refused: "Must be true or false." |

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/widget-data/count/" -d '{"model": "finding", "filters": {"is_open": "true", "severity": "Critical", "organization": 2}}'
```

```json
{"value": 20}
```

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/widget-data/top_records/" -d '{"model": "asset", "filters": {"organization": 2}, "metric": "open_findings", "limit": 3}'
```

```json
{"rows": [
  {"id": 6, "name": "Web shop", "organization": "Retail", "grade": "F", "grade_numeric": 19, "value": 21, "url": "/assets/6"},
  {"id": 7, "name": "Storefront", "organization": "Retail", "grade": "F", "grade_numeric": 24, "value": 18, "url": "/assets/7"}
]}
```

*(1.1.29)* An asset row also has `grade_numeric`, the score of the **Grade** the widget shows (on hover); an assessment
row links to `/assessments/<id>`.

*(new in 1.1.13)* Asset rows also carry `operating_system`, `end_of_life` and `end_of_support_date`. A chart of
assets answers a `links` list next to its `labels`, one asset-list address per group, or `null` for a group the asset
list cannot select (the "None" group of `end_of_support_entry` or `operating_system`, and groupings such as
`platform`):

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/widget-data/aggregate/" -d '{"model": "asset", "group_by": "end_of_support_entry", "filters": {"end_of_life": "true"}, "limit": 15}'
```

```json
{"labels": ["Windows Server 2008 R2", "CentOS 7", "Windows Server 2012 R2"],
 "series": [{"name": "value", "data": [3.0, 1.0, 1.0]}],
 "links": ["/assets?end_of_life=true&end_of_support_entry=4", "/assets?end_of_life=true&end_of_support_entry=14",
           "/assets?end_of_life=true&end_of_support_entry=6"]}
```

*(new in 1.1.14)* Findings grouped by age range, in range order; each group links to its findings (within the
widget's own `age_gte` and `age_lte`). With `"series_by": "severity"` each range is split by severity:

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/widget-data/aggregate/" -d '{"model": "finding", "group_by": "age_bucket", "filters": {"is_open": "true", "organization": 4}}'
```

```json
{"labels": ["0-30 days", "31-60 days", "61-90 days", "91-180 days", "181-365 days"],
 "series": [{"name": "value", "data": [9.0, 2.0, 3.0, 21.0, 3.0]}],
 "links": ["/findings?is_open=true&organization=4&age_gte=0&age_lte=30", "/findings?is_open=true&organization=4&age_gte=31&age_lte=60",
           "/findings?is_open=true&organization=4&age_gte=61&age_lte=90", "/findings?is_open=true&organization=4&age_gte=91&age_lte=180",
           "/findings?is_open=true&organization=4&age_gte=181&age_lte=365"]}
```

*(new in 1.1.15)* The vulnerabilities spread across the most endpoints, as the starter dashboard **Endpoints** shows
them: each bar counts endpoints, not findings, and links to the findings with exactly that title:

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/widget-data/aggregate/" -d '{"model": "finding", "group_by": "title", "aggregation": "distinct_assets", "filters": {"is_open": "true", "asset_type": "endpoint"}, "limit": 3}'
```

```json
{"labels": ["Google Chrome < 120.0.6099.129 Multiple Vulnerabilities", "Missing Microsoft Office security update (November 2026)", "RARLAB WinRAR < 6.23 Code Execution"],
 "series": [{"name": "value", "data": [5.0, 3.0, 3.0]}],
 "links": ["/findings?is_open=true&asset_type=endpoint&title_exact=Google+Chrome+%3C+120.0.6099.129+Multiple+Vulnerabilities", "…", "…"]}
```

*(new in 1.1.20)* Open findings per owner group, a column per severity, with totals: what the **Table** widget
**Open findings by owner group** of the starter dashboard **Ownership** shows. A split chart of findings also answers
`cell_links`, the findings-list address of every cell: a list per series, an item per group. The two rows overlap
(AppSec Team owns all 199 open findings of the sample data), so `totals.value` counts each finding once:

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/widget-data/aggregate/" -d '{"model": "finding", "group_by": "owner_group", "series_by": "severity", "filters": {"is_open": "true"}, "totals": true}'
```

```json
{"labels": ["AppSec Team", "Platform Engineering"],
 "series": [{"name": "Critical", "data": [42, 4]}, {"name": "High", "data": [80, 23]}, {"name": "Medium", "data": [58, 16]},
            {"name": "Low", "data": [15, 2]}, {"name": "Info", "data": [4, 1]}],
 "links": ["/findings?is_open=true&owned_by_group=1", "/findings?is_open=true&owned_by_group=2"],
 "cell_links": [["/findings?is_open=true&owned_by_group=1&severity=Critical", "/findings?is_open=true&owned_by_group=2&severity=Critical"],
                ["…", "…"], ["…", "…"], ["…", "…"], ["…", "…"]],
 "overlap": true,
 "totals": {"value": 199, "series": [42, 80, 58, 15, 4], "rows": [199, 46]}}
```

`"group_by": "owner"` gives a row per person. A split by owner is refused with HTTP 400 `{"series_by": ["Owner can only
be the Group by field, not the split."]}`, and a sum or average by owner with `{"detail": "A chart by owner counts
findings or distinct assets."}`.

The endpoints not seen for the longest (`"sort": "asc"`; endpoints never seen come last), with their last seen day as
`value`:

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/widget-data/top_records/" -d '{"model": "asset", "filters": {"asset_type": "endpoint"}, "metric": "last_seen", "sort": "asc", "limit": 2}'
```

```json
{"rows": [
  {"id": 19, "name": "laptop-055.example.com", "organization": "Internal IT", "grade": "F", "value": "2026-10-12", "url": "/assets/19",
   "operating_system": "Windows 11 Pro", "end_of_life": false, "asset_type": "endpoint", "assigned_user": "jordan.diaz@example.com",
   "department": "Finance", "last_seen": "2026-10-12T09:30:00+00:00"},
  {"id": 23, "name": "desktop-121.example.com", "organization": "Internal IT", "grade": "F", "value": "2026-10-25", "url": "/assets/23",
   "operating_system": "Windows 10 Pro", "end_of_life": true, "end_of_support_date": "2025-10-14", "asset_type": "endpoint",
   "assigned_user": "riley.chen@example.com", "department": "Retail Operations", "last_seen": "2026-10-25T14:10:00+00:00"}
]}
```

The open findings on end-of-life servers, as the starter tile **Open findings on end-of-life servers** counts them:
`POST /widget-data/count/` with `{"model": "finding", "filters": {"is_open": "true", "asset_end_of_life": "true"}}`
answers `{"value": 19}`.

*(new in 1.1.23)* **Software.** A widget of the data model `software` counts software items, their installations
(`"aggregation": "installations"`) or the distinct CVEs that affect them (`"aggregation": "distinct_cves"`). It sees
what **Scope › Software** shows you. Its `filters` are the [software keys](02-filter-queries.md#44-software-keys).
A count tile of software also answers `link`, the list it counted: **Scope › Software** for items and
installations, **Scope › Software › Vulnerabilities** for CVEs. The CVEs that affect the software of one
organization:

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/widget-data/count/" -d '{"model": "software", "filters": {"organization": 4}, "aggregation": "distinct_cves"}'
```

```json
{"value": 15, "link": "/software/cves?status=affected&organization=4"}
```

The affected software of that organization by its worst severity. A chart of software answers `links` (each group's
software list) and, when it is not split, `rows`:

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/widget-data/aggregate/" -d '{"model": "software", "group_by": "severity", "filters": {"organization": 4, "has_cves": "true"}}'
```

```json
{"labels": ["Critical", "High"],
 "series": [{"name": "value", "data": [1.0, 5.0]}],
 "links": ["/software?organization=4&has_cves=true&severity=Critical", "/software?organization=4&has_cves=true&severity=High"],
 "rows": [{"key": "Critical", "label": "Critical", "value": 1.0}, {"key": "High", "label": "High", "value": 5.0}]}
```

Software without a scored CVE is the group **None or not scored**. Another grouping is refused with HTTP 400, for
example `{"group_by": ["Cannot group software by 'asset'. Use one of: vendor, product, organization, severity."]}`.

The software with the highest CVSS score; each row opens the software item:

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/widget-data/top_records/" -d '{"model": "software", "filters": {"organization": 4}, "metric": "highest_cvss", "limit": 1}'
```

```json
{"rows": [
  {"id": 5, "name": "Apache Software Foundation HTTP Server 2.4.57", "organization": "Internal IT", "severity": "Critical",
   "value": "9.8", "url": "/software/5"}
]}
```

The **Color** and **Large numbers** of a **Top records** widget are display options stored in the widget's `options`
(`"color": "red"`, `"large": true`); they are not part of the query.

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/widget-data/catalog/"
```

```json
{"models": ["finding", "asset", "assessment", "scan", "risk_acceptance", "software"],
 "group_fields": {"finding": ["severity", "risk", "asset", "organization", "assessment", "scanner", "category",
                              "scanner_category"]},
 "group_labels": {"finding": {"category": "Category", "scanner_category": "Scanner category"}},
 "filter_keys": {"assessment": ["active", "assessment_type", "asset", "created_past_days", "lead", "name", "organization",
                                "overdue", "status", "tags"]},
 "metrics": {"finding": ["cvssv3_score", "epss_score", "priority", "risk_score"]},
 "widget_types": [{"type": "stat", "label": "Count tile", "endpoint": "count"},
                  {"type": "table", "label": "Top records table", "endpoint": "top_records"}],
 "time_buckets": ["day", "week", "month"]}
```

<a name="report-templates"></a>

### Report layouts

Report layouts (templates in the API) define the blocks of a report (**Workspace › Reports › Layouts**). They are
shared with every user.

`GET /report-templates/` · any signed-in user; creating, changing and deleting layouts needs `config.templates` ·
`GET /report-templates/block-types/` lists the blocks, finding columns and formats. *(changed in 2.2.4)* `owner` and
`owner_name` are `null` when you cannot look that person up

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/report-templates/"
```

```json
{"count": 2, "next": null, "previous": null, "results": [
  {"id": 1, "name": "Executive vulnerability summary", "description": "Posture, trends and the top risks for management.",
   "blocks": [{"type": "cover"}, {"type": "metrics"}], "default_format": "html", "filters": {}, "include_private_notes": false,
   "owner": 1, "owner_name": "alice"}
]}
```

`default_format` is `html`, *(new in 2.1.0)* `pdf`, `csv`, `xlsx` or `json`.

*(new in 1.1.15)* A **Findings table** block takes the column `asset_type`; an **Assets table** block takes
`assigned_user`, `department`, `device_model`, `serial_number` and `last_seen`, and its `asset_type` column shows the
label (`Endpoint`). A **Chart** groups findings by `asset_type`, `title` and `vulnerability_id`, assets by
`department`, and runtime filters with `asset_type` narrow the asset blocks too ([2. Filter
queries](02-filter-queries.md#6-report-blocks)). For example, a block of the endpoints of Finance:
`{"type": "assets_table", "header": "Finance endpoints", "filters": {"asset_type": "endpoint", "department_exact": "Finance"}, "columns": ["name", "assigned_user", "device_model", "last_seen", "open"]}`.

`POST /report-templates/{id}/preview/` with optional `{"filters": {…}}` answers the report as HTML for your own data
(`{"html": "<html>…"}`) without making a file · any signed-in user

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/report-templates/1/preview/" -d '{"filters": {"organization": 2}}' -o preview.json
```

### Generate a report (**changes data**)

Makes a report file from a layout (or the quick report without one), for the findings you can see
(**Workspace › Reports › Created**, **Generate report**).
*(changed in 2.2.0)* The file is made in the background: this call answers at once with `"status": "queued"` and no
`file`. Ask for the report until it is `done`, then download it.

`POST /reports/` · `report.generate` anywhere (Analyst and above on an organization or asset)

| Field | Meaning |
|---|---|
| `template` | layout id; left out: the quick report |
| `file_format` | `html`, *(new in 2.1.0)* `pdf`, `csv`, `xlsx` or `json` |
| `filters` | findings filters (section 6), for example `{"organization": 2}`; they narrow every block. An unknown key is refused: `{"filters": ["Unknown filter: severty. Did you mean severity?"]}` |
| `title` | default: the layout's name |

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/reports/" -d '{"template": 1, "file_format": "pdf", "filters": {"organization": 2}, "title": "Retail: monthly summary"}'
```

```json
{"id": 1, "template": 1, "template_name": "Executive vulnerability summary", "title": "Retail: monthly summary",
 "file_format": "pdf", "filters": {"organization": 2}, "status": "queued", "file": null, "error": "", "requested_by": 1,
 "requested_by_name": "alice", "created": "2026-12-24T10:51:11.442500Z", "finished": null}
```

`GET /reports/{id}/` answers the same report with its `status` now: `queued`, `running`, `done` or `failed` (with the
reason in `error`). A script can wait like this, here for at most five minutes:

```bash
for i in $(seq 60); do curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/reports/1/" | grep -Eq '"status": ?"(done|failed)"' && break; sleep 5; done
```

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/reports/1/"
```

```json
{"id": 1, "title": "Retail: monthly summary", "file_format": "pdf", "status": "done",
 "file": "https://yaqiz.example.com/api/v3/reports/1/download/", "error": "", "finished": "2026-12-24T10:51:14.095013Z"}
```

The person who asked for the report also gets the alert **Report ready** (event `report_ready`). `GET /reports/` lists
your reports (all reports for superusers); `DELETE /reports/{id}/` deletes one. *(2.2.1)* Reports are kept until
somebody deletes them, unless the server administrator sets a limit (`YQ_REPORT_RETENTION_DAYS`,
`YQ_REPORT_RETENTION_MAX`); 2.2.0 deleted them after 90 days. The logo and the accent color of the reports are settings
(section 14).

### Download a report

`GET /reports/{id}/download/` · the person who requested it, or a superuser: the `file` link of the answer above

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/reports/1/download/" -o retail-monthly.pdf
```

*(2.2.0)* Before the report is `done`, the answer is 400 "The report has no file yet."

### Report schedules (**changes data**)

Reports generated and emailed on a schedule (**Workspace › Reports › Scheduled**). A schedule runs as its owner and
only while the owner holds `report.generate`.

`GET /report-schedules/` (your own; all for superusers), `POST /report-schedules/`, `PATCH` and `DELETE
/report-schedules/{id}/` · any signed-in user; *(1.1.19)* `POST` and `PATCH` need `report.generate`

| Field | Meaning |
|---|---|
| `template`, `name` | required |
| `interval_hours` | 1 to 8,784 (24 daily, 168 weekly) |
| `next_run` | the first run (ISO time) |
| `file_format`, `filters` | as for `POST /reports/` |
| `recipients` | email addresses, comma-separated (at most 50) |
| `enabled` | `true` / `false` |

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/report-schedules/" -d '{"template": 1, "name": "Retail weekly", "interval_hours": 168, "next_run": "2026-12-07T06:00:00Z", "file_format": "html", "filters": {"organization": 2}, "recipients": "alice@example.com, retail-leads@example.com", "enabled": true}'
```

```json
{"id": 1, "template": 1, "template_name": "Executive vulnerability summary", "name": "Retail weekly", "interval_hours": 168,
 "file_format": "html", "filters": {"organization": 2}, "recipients": "alice@example.com, retail-leads@example.com",
 "enabled": true, "owner": 1, "last_run": null, "next_run": "2026-12-07T06:00:00Z"}
```

```bash
curl -s --cacert tls.crt -X PATCH -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/report-schedules/1/" -d '{"enabled": false}'
```

```json
{"id": 1, "name": "Retail weekly", "enabled": false}
```

---

<a name="11-triage-engine-rules"></a>

## 11. Playbooks

Rules (playbooks) act on findings and assets automatically: a trigger (a new finding, a scan upload, a schedule, a
webhook, a manual run), conditions and actions (**Respond › Playbooks**). A rule is visible to its owner, to its owner group
(`visibility: group`) or to every rules administrator (`visibility: global`); only its owner or a superuser changes
or runs it. Rules are built in the editor: the API is mostly for reading what a rule did.

<a name="list-rules"></a>

### List playbooks

`GET /rules/` · `config.rules` (Manage playbooks) · filters `enabled`, `mode` (`dry_run`, `live`), `trigger_type`
(`finding`, `asset`, `upload` for **When a Scan Has Landed**, `schedule`, `webhook`, `manual`), `q`; `GET /rules/{id}/`
returns one with its graph. *(2.0.0)* On `/api/v3/` the steps and their settings use the v3 names too
(`trigger.upload` with `upload_formats`, `finding.set_target_fix_date`, `asset.set_sla_policy`, `asset.set_risk_model`,
`finding.confirmed` …); `/api/v2/` keeps `import`, `trigger.import` and the other 1.x names

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/rules/?enabled=true"
```

```json
{"count": 3, "next": null, "previous": null, "results": [
  {"id": 2, "uuid": "8c7d2f4e-3b1a-4f60-9e2d-5a4b3c2d1e0f", "name": "Auto-close informational findings", "enabled": true,
   "mode": "live", "trigger_type": "finding", "trigger_event": "created", "version": 1, "owner": 1, "owner_name": "alice",
   "visibility": "global", "node_count": 2, "can_edit": true,
   "last_run_detail": {"id": 19, "status": "success", "findings_changed": 0, "findings_unchanged": 0, "started": "2026-11-30T09:57:34.291590Z"},
   "graph": {"nodes": [{"id": "n1", "type": "trigger.finding", "config": {"on": "created", "scope": {"severity": "Info"}}}], "edges": []}}
]}
```

Secrets in a rule's steps (webhook URLs, bearer tokens) are masked in every answer.

<a name="run-a-rule-or-a-dry-run"></a>

### Run a playbook, or a dry run

A dry run (**Dry run**) records what the rule would change and sends nothing; a run (**Run now**) applies it at once to
**every** finding or asset in the rule's scope, not only new ones, and sends its messages. Both return the run.

`POST /rules/{id}/run/` with `{"dry_run": true}` (default `false`) · the rule's owner or a superuser (**changes data**
without `dry_run`)

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/rules/2/run/" -d '{"dry_run": true}'
```

```json
{
  "id": 30,
  "rule": 2,
  "rule_name": "Auto-close informational findings",
  "rule_version": 1,
  "trigger": "manual",
  "dry_run": true,
  "status": "success",
  "started": "2026-11-30T10:59:16.017821Z",
  "finished": "2026-11-30T10:59:16.034236Z",
  "items_considered": 9,
  "findings_changed": 9,
  "findings_unchanged": 0,
  "node_stats": {"n1": {"in": 0, "out": 9}, "n2": {"in": 9, "out": 9}},
  "changes": [{"id": 98, "kind": "finding", "node": "n2", "change": "status -> out of scope (dry run)"}],
  "error": ""
}
```

*(1.1.29)* A change names the status in the words of the findings list (`status -> fixed`, `status -> out of scope`);
before, it named the stored value (`status -> mitigated`, `status -> out_of_scope`).

<a name="switch-a-rule-on-or-off-or-to-dry-run-mode-changes-data"></a>

### Switch a playbook on or off, or to dry-run mode (**changes data**)

`PATCH /rules/{id}/` with `enabled` (`true` / `false`) or `mode` (`dry_run`: the rule runs on its trigger but only
records; `live`) · the rule's owner or a superuser

```bash
curl -s --cacert tls.crt -X PATCH -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/rules/2/" -d '{"mode": "dry_run"}'
```

```json
{"id": 2, "name": "Auto-close informational findings", "enabled": true, "mode": "dry_run", "version": 1}
```

`GET /rules/{id}/versions/` lists the saved versions of the graph, `POST /rules/{id}/restore/` with `{"version": n}`
restores one, `GET /rules/{id}/export/` gives the rule as a `yaqiz-playbook/v1` document (*2.0.0*; `yaqiz-rule/v1` on
`/api/v2/`) and `POST /rules/import/` creates a disabled rule from one, also from a `yaqiz-rule/v1` document of 1.x.
`GET /rules/templates/` lists the ready-made rules of **Templates**.

<a name="runs-and-their-results"></a>

### Run history

What each run did and why (**Respond › Playbooks › Run history**): trigger (*2.0.0:* `upload.completed` for a run
after an upload, `import.completed` on `/api/v2/`), counts, per-node counts, every change, and the
error of a failed run.

`GET /rule-runs/` · `config.rules` (runs of the rules you can see) · filters `rule`, `status` (`running`, `success`,
`error`, `skipped`), `dry_run`; `GET /rule-runs/{id}/` returns one with all its `changes`; *(changed in 2.2.4)* of a
playbook that somebody else owns, only the changes of findings and assets you may see

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/rule-runs/?rule=2&dry_run=true"
```

```json
{"count": 1, "next": null, "previous": null, "results": [
  {"id": 30, "rule": 2, "rule_name": "Auto-close informational findings", "trigger": "manual", "dry_run": true,
   "status": "success", "items_considered": 9, "findings_changed": 9, "findings_unchanged": 0, "error": ""}
]}
```

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/rule-runs/30/"
```

```json
{"id": 30, "rule": 2, "status": "success", "node_stats": {"n1": {"in": 0, "out": 9}, "n2": {"in": 9, "out": 9}},
 "changes": [{"id": 98, "kind": "finding", "node": "n2", "change": "status -> out of scope (dry run)"}]}
```

<a name="deliveries"></a>

### Outbox

The messages rules sent (Slack, Teams, email, webhook, alert, ticket), with their status (**Respond › Playbooks ›
Outbox**). Destinations are masked, and only the HTTP status of the answer is kept.

`GET /deliveries/` · `config.rules`; the deliveries of your own rules (all for superusers) · filters `run`, `channel`
(`slack`, `msteams`, `email`, `webhook`, `alert`, `ticket`), `status` (`pending`, `sent`, `failed`, `dry_run`)

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/deliveries/?status=failed&limit=5"
```

```json
{"count": 12, "next": "https://yaqiz.example.com/api/v3/deliveries/?limit=5&offset=5&status=failed", "previous": null, "results": [
  {"id": 75, "run": 12, "rule_name": "Critical internet-facing findings", "channel": "msteams",
   "destination": "https://example.12.environment.api.powerplatform.com/…", "status": "failed", "attempts": 1, "response_code": null,
   "response_body": "Connection timed out (example.12.environment.api.powerplatform.com)", "created": "2026-11-30T09:57:32.653835Z", "sent": null}
]}
```

`response_body` holds `HTTP <status>` when the destination answered, or why it could not be reached. *(changed in
2.2.5)* A message that was answered with a redirect is `failed`, because it never arrived; before, it was `sent`.

---

<a name="12-connectors-issue-trackers-webhooks-and-notifications"></a>

## 12. Connected tools, ticketing, webhooks and notifications

<a name="upstream-connectors"></a>

### Connected tools

Connectors pull findings from tools' APIs or collect report files (**Intake › Connected tools**). A connector **discovers**
records (the tool's projects, scans or targets), you **map** each record to an asset, and each **sync** updates the
scans of the mapped records.

#### List connectors

`GET /connectors/` · `config.connectors` (Manage connected tools and ticketing); `GET /connectors/{id}/` returns
one. Credentials are never returned (`has_credentials`).

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/connectors/"
```

```json
{"count": 1, "next": null, "previous": null, "results": [
  {"id": 1, "connector": "tenable-nessus", "connector_name": "Tenable Nessus", "name": "Nessus (data center)",
   "base_url": "https://nessus.example.com:8834", "has_credentials": true, "options": {}, "enabled": true,
   "schedule_minutes": 1440, "auto_map": false, "default_organization": 1, "default_organization_name": "Payments Platform",
   "minimum_severity": "Low", "state": "ok", "last_discover": "2026-11-22T10:28:01.561124Z",
   "last_sync": "2026-11-22T10:28:01.561132Z", "last_error": "", "record_count": 5, "mapped_count": 3}
]}
```

`state` is `never_run`, `ok`, `warning`, `error` (see `last_error`) or `disabled`.

#### Test the connection *(new in 1.1.23)*

Signs in to the tool and says what the connector would find, and writes nothing (**Test connection**).

`POST /connectors/{id}/test/` (the saved connector; with fields in the body, those instead of the saved ones) and
`POST /connectors/test/` (a connector that is not saved yet: the fields of "Add a connector" below) ·
`config.connectors`

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" "$YQ/connectors/1/test/"
```

```json
{"ok": true, "message": "Signed in. 3 records found. First 3: Office servers, DMZ weekly, Web tier.", "details": [], "warnings": []}
```

A failed test answers 200 too, with `"ok": false` and the reason in `message`.

#### Test a connector: discover (**changes data**: updates the records)

**Discover** signs in to the tool and lists its records. It answers the operation, with the request that failed in
`log`.

`POST /connectors/{id}/discover/` · `config.connectors`

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" "$YQ/connectors/1/discover/"
```

```json
{"id": 1, "config": 1, "kind": "discover", "status": "success", "started": "2026-11-30T11:02:57.033598Z",
 "finished": "2026-11-30T11:03:00.198551Z", "stats": {"discovered": 5, "new": 0}, "log": ""}
```

A failure answers 200 with `"status": "failed"` and the reason, for example
`"log": "GET https://nessus.example.com:8834/scans failed: ConnectionError"`: check the address, the credentials and
**Settings › System settings › Outbound connections**.

#### Sync now (**changes data**)

Updates the scan of every mapped record now (**Sync**), or only the records listed in `records`.

`POST /connectors/{id}/sync/` with optional `{"records": [<record ids>]}` · `config.connectors`

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/connectors/1/sync/" -d '{"records": [3]}'
```

```json
{"id": 2, "config": 1, "kind": "sync", "status": "success", "started": "2026-11-30T11:04:10.000000Z",
 "finished": "2026-11-30T11:04:31.000000Z", "stats": {"records": 1, "created": 2, "closed": 1, "reactivated": 0, "errors": 0},
 "log": ""}
```

`GET /connectors/{id}/operations/` lists the last 50 discover and sync operations (**Operations log**).

*(changed in 2.2.0)* With most connectors, a request to the tool that cannot connect, times out or gets HTTP 429, 502,
503 or 504 is sent up to three times before the operation fails, after a wait of a few seconds or as long as the tool
asks for (`Retry-After`, at most 30 seconds).

#### Records and mapping

`GET /connectors/{id}/records/` (filter `state`: `new`, `mapped`, `ignored`, `missing`) · `config.connectors`

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/connectors/1/records/?state=mapped"
```

```json
[
  {"id": 3, "config": 1, "external_id": "103", "name": "Corporate VPN appliances", "metadata": {}, "state": "mapped",
   "asset": 12, "asset_name": "Corporate VPN", "assessment": null, "last_synced": "2026-11-22T10:28:01.573445Z",
   "finding_count": 12}
]
```

Map a record to an asset with `{"asset": <id>}`, to a new asset in an organization with `{"organization": <id>}`, or
ignore it with `{"ignore": true}` (**changes data**):

`POST /connectors/{id}/records/{record id}/map/` · `config.connectors`, and `upload.scan` on the asset (`asset.add` for
a new asset)

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/connectors/1/records/4/map/" -d '{"asset": 14}'
```

```json
{"id": 4, "external_id": "104", "name": "Build servers", "state": "mapped", "asset": 14, "asset_name": "Build Infrastructure"}
```

#### Add a connector (**changes data**)

`POST /connectors/` · `config.connectors`. The fields of each connector type, and which of them are secrets
(`credentials`) or plain `options`, are listed by `GET /connectors/registry/`.

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/connectors/" -d '{"connector": "sonarqube", "name": "SonarQube (Retail)", "base_url": "https://sonar.example.com", "credentials": {"token": "<SonarQube user token>"}, "schedule_minutes": 1440, "default_organization": 2, "auto_map": false, "minimum_severity": "Low"}'
```

```json
{"id": 2, "connector": "sonarqube", "connector_name": "SonarQube", "name": "SonarQube (Retail)",
 "base_url": "https://sonar.example.com", "has_credentials": true, "enabled": true, "schedule_minutes": 1440,
 "auto_map": false, "default_organization": 2, "state": "never_run"}
```

`schedule_minutes` is 0 (manual only) or 30 to 43,200. Changing `base_url` later needs the credentials again.

#### The connector types and the tool catalog

`GET /connectors/registry/` lists the 56 connector types (49 API connectors and 7 report-file connectors) with their
fields; `GET /connectors/catalog/` is the tool catalog of **Intake › Connected tools**: every scanner Yaqiz reads, with its
API connectors and the report-file connectors that can bring its reports · `config.connectors`

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/connectors/registry/"
```

```json
[
  {"name": "sonarqube", "display_name": "SonarQube", "connector_type": "findings", "category": "Code and dependencies (SAST / SCA)",
   "description": "Open vulnerability issues from SonarQube / SonarCloud projects (security hotspots are not fetched).",
   "fields": [{"key": "base_url", "label": "Server URL", "type": "url", "required": true},
              {"key": "token", "label": "User token", "type": "password", "required": true, "secret": true}],
   "default_url": ""}
]
```

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/connectors/catalog/" -o tool-catalog.json
```

```json
{
  "groups": ["Vulnerability management", "Endpoint security"],
  "tools": [{"key": "dotnet_vulnerable", "name": ".NET vulnerable packages", "upload_format": ".NET vulnerable packages",
             "aliases": ["Dotnet Vulnerable Packages Scan"], "group": "Dependencies (SCA)", "file_types": [".json"],
             "api_connectors": [], "delivery_connectors": ["report-folder", "report-url", "report-s3"]}],
  "delivery": [{"connector": "report-folder", "label": "Shared folder"}, {"connector": "report-url", "label": "Web server (URL)"}],
  "connectors": [],
  "cards": []
}
```

*(1.1.29)* A tool's `name` and `upload_format` (`scan_type` on `/api/v2/`) are its scanner name, and `aliases` holds
its names of 1.1.28. The
**Report format** of a report-file connector (`report_format`) is stored as the scanner name; an earlier name sent
to the API is stored as the scanner it names.

<a name="downstream-issue-trackers"></a>

### Ticketing

Trackers (Jira, GitHub, GitLab, Azure DevOps, ServiceDesk Plus, ServiceNow, Linear, a generic webhook) and the
mappings that say which findings open tickets where (**Respond › Ticketing**).

#### List trackers and test the connection

`GET /issue-trackers/` · any signed-in user (URL, user name and options for `config.connectors` only);
`POST /issue-trackers/{id}/test/` (**Test connection**) · `config.connectors`

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/issue-trackers/"
```

```json
{"count": 1, "next": null, "previous": null, "results": [
  {"id": 1, "kind": "jira", "name": "Jira (engineering)", "url": "https://jira.example.com", "username": "yaqiz@example.com",
   "has_secret": true, "options": {"close_transition": "Done", "reopen_transition": "To Do"}, "enabled": true,
   "mapping_count": 2, "ticket_count": 0}
]}
```

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" "$YQ/issue-trackers/1/test/"
```

```json
{"ok": true, "status_code": 200, "message": "Signed in to Jira (HTTP 200 OK)."}
```

A failed test answers `"ok": false` with the reason in Yaqiz's words, for example
`Jira answered HTTP 401 Unauthorized…` or `Connection timed out (jira.example.com)`.

The `options` a tracker takes: Jira `close_transition`, `reopen_transition` and `priority_mapping`; GitHub
`close_state_reason` (`completed` or `not_planned`, the reason GitHub shows on issues Yaqiz closes, *new in 1.1.14*);
Azure DevOps `close_state` and `reopen_state`; ServiceDesk Plus `close_state`, `reopen_state`, `closure_code`,
`priority_mapping` and `data_centre`. ServiceNow, Linear and the generic webhook post JSON events and take none. Any
other option name answers 400 `{"options": ["Unknown options: table. Options: …"]}`: *(since 1.1.14)* also the
ServiceNow option `table`, which was never used. A tracker saved earlier with it keeps it.

*(2.0.0)* `payload_format` (**Payload format**) says which names the JSON events of ServiceNow, Linear and the generic
webhook use: `2.0` names a bundle `bundle`, `1.x` names it `finding_group`. New trackers send `2.0`; trackers of an
installation upgraded from 1.x keep `1.x` until someone switches them.

#### Mappings

Which organization or asset sends findings to which project, from which severity, manually or automatically.

`GET /issue-tracker-mappings/` · the mappings of assets and organizations you can see (all for `config.connectors`) ·
filters `instance`, `asset`, `organization`; `POST`, `PATCH` and `DELETE /issue-tracker-mappings/{id}/` ·
`config.connectors`

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/issue-tracker-mappings/?instance=1"
```

```json
{"count": 2, "next": null, "previous": null, "results": [
  {"id": 1, "instance": 1, "instance_name": "Jira (engineering)", "asset": null, "organization": 2,
   "organization_name": "Retail", "project_key": "SEC", "issue_type": "Bug", "labels": ["appsec"], "push_mode": "manual",
   "minimum_severity": "High", "push_notes": true, "close_on_fix": true, "group_by_bundle": false, "enabled": true}
]}
```

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/issue-tracker-mappings/" -d '{"instance": 1, "asset": 15, "project_key": "LOYAL", "issue_type": "Bug", "labels": ["appsec"], "push_mode": "auto_new", "minimum_severity": "High", "close_on_fix": true, "enabled": true}'
```

```json
{"id": 3, "instance": 1, "asset": 15, "asset_name": "Loyalty App", "organization": null, "project_key": "LOYAL",
 "push_mode": "auto_new", "minimum_severity": "High", "enabled": true}
```

`push_mode`: `manual` (only on request), `auto_new` (new findings), `auto_all` (all matching findings, including
existing ones). Map an asset or an organization, not both.

#### Tickets

The tickets Yaqiz opened, with their status in the tracker.

`GET /tickets/` · `finding.view` · filters `instance`, `finding`, `external_status`

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/tickets/?instance=1"
```

```json
{"count": 1, "next": null, "previous": null, "results": [
  {"id": 1, "instance": 1, "tracker": "Jira (engineering)", "finding": 275, "finding_title": "CVE-2022-22965: Spring4Shell remote code execution",
   "external_key": "SHOP-412", "external_url": "https://jira.example.com/browse/SHOP-412", "external_status": "open",
   "tracker_status": "To Do", "created": "2026-11-30T11:08:00.000000Z", "last_synced": "2026-11-30T11:30:00.000000Z", "sync_error": ""}
]}
```

#### Open a ticket for a finding (**changes data**)

`POST /findings/{id}/push-to-tracker/` · `finding.edit`; the finding's asset or organization needs a mapping. Many
findings: the bulk action `{"push_to_tracker": true}` (section 6).

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" "$YQ/findings/275/push-to-tracker/"
```

```json
{"key": "SHOP-412", "url": "https://jira.example.com/browse/SHOP-412"}
```

A refusal is a 400 with the reason, for example `{"detail": "Push failed: Connection timed out (jira.example.com)"}`.

<a name="notification-webhooks"></a>

### Outbound webhooks

JSON receivers for platform events such as scan uploads, SLA breaches and new advisories (**Settings › Notifications ›
Outbound webhooks**). The header value (for example an API key of the receiver) is write-only.

*(2.0.0)* `payload_format` (**Payload format**) says which event names a webhook receives, in the payload's `event`
and in the header `X-Yaqiz-Event`: `2.0` sends `assessment_added`, `scan_created`, `assessment_closed` and
`assessment_upcoming`; `1.x` sends `engagement_added`, `test_added`, `close_engagement` and `upcoming_engagement`.
The other events keep their names. New webhooks send `2.0`; the webhooks of an installation upgraded from 1.x keep
`1.x` until someone switches them, once the receiver understands the new names.

`GET`, `POST`, `PATCH`, `DELETE /notification-webhooks/` · `config.notifications` (Manage team alerts)

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/notification-webhooks/" -d '{"name": "SOC intake", "url": "https://soc.example.com/hooks/yaqiz", "header_name": "X-Api-Key", "header_value": "<receiver key>"}'
```

```json
{"id": 1, "name": "SOC intake", "url": "https://soc.example.com/hooks/yaqiz", "header_name": "X-Api-Key",
 "has_header_value": true, "status": "active", "first_error": null, "last_error": null, "note": "", "owner": 1,
 "payload_format": "2.0"}
```

`POST /notification-webhooks/{id}/test/` sends a test event; `POST /notification-webhooks/{id}/activate/` switches a
webhook on again after Yaqiz stopped it for repeated failures (`status` `tmp_inactive` or `inactive`):

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" "$YQ/notification-webhooks/1/test/"
```

```json
{"ok": true, "status_code": 200, "message": "Delivered: the receiver answered HTTP 200 OK."}
```

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" "$YQ/notification-webhooks/1/activate/"
```

```json
{"id": 1, "name": "SOC intake", "status": "active", "first_error": null}
```

### Slack and Microsoft Teams

The Slack and Teams addresses for platform events are system settings (**Settings › System settings**, section
**Notifications**). *(new in 2.2.5)* `POST /system-status/test-message/` sends a test message to them (section 14). Rules can
post to other addresses (section 11).

`PATCH /settings/` · `config.settings` or `config.notifications` (**changes data**)

| Field | Meaning |
|---|---|
| `slack_notifications`, `slack_webhook_url` | Slack incoming webhook |
| `teams_notifications`, `teams_url` | the address that Workflows in Teams makes for a channel *(changed in 2.2.5: [Microsoft Teams](../connectors/04-notifications.md#microsoft-teams-changed-in-225))* |
| `email_notifications`, `mail_notifications_to` | email recipients of team alerts, comma-separated |
| `webhook_notifications` | send events to the outbound webhooks above |

```bash
curl -s --cacert tls.crt -X PATCH -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/settings/" -d '{"slack_notifications": true, "slack_webhook_url": "https://hooks.slack.com/services/T000/B000/XXXXXXXX"}'
```

```json
{"slack_notifications": true, "slack_webhook_url": "https://hooks.slack.com/…", "teams_url": "https://example.12.environment.api.powerplatform.com/…"}
```

The addresses are secrets: answers show only their start. Send a value ending in `…` (or leave the field out) to keep
the stored one.

### Which events go where

The event routing: for each event, the channels (`alert`, `mail`, `slack`, `msteams`, `webhooks`). Personal routing
(**Settings › Notifications › My alerts**) is yours; `scope=system` is the routing for everyone (**Settings ›
Notifications › Team alerts**).

`GET /notification-rules/matrix/` (`?scope=system`) · any signed-in user (system routing: `config.notifications`);
`POST /notification-rules/save-matrix/` (**changes data**)

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/notification-rules/matrix/?scope=system"
```

```json
{"events": [{"key": "scan_added", "label": "Scan uploaded", "channels": ["alert", "slack"]},
            {"key": "sla_breach", "label": "SLA breached", "channels": ["alert", "mail"]}],
 "channels": ["alert", "mail", "slack", "msteams", "webhooks"]}
```

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/notification-rules/save-matrix/" -d '{"scope": "system", "events": [{"key": "advisory_exploited", "channels": ["alert", "mail", "slack"]}]}'
```

```json
{"saved": true}
```

Events: `asset_added`, `assessment_added`, `scan_created`, `scan_added`, `scan_added_empty`, `finding_added`,
`finding_closed`, `finding_reopened`, `sla_breach`, `sla_breach_upcoming`, `risk_acceptance_requested`,
`risk_acceptance_approved`, `risk_acceptance_expiration` (these three *since 2.2.2* also about controls),
`review_requested`, `retest_requested` *(new in 2.1.0)*, `user_mentioned`, `assessment_closed`, `assessment_upcoming`,
`connector_failed`, `rule_failed`, `report_ready`, `advisory_exploited`, `advisory_watchlist`,
`advisory_affects_findings`, `other`. *(1.1.29)* The labels name assessments and scans: `assessment_added` **Assessment
added**, `scan_created` **Scan added**, `scan_added` **Scan uploaded**, `scan_added_empty` **Scan uploaded with no
findings**, `assessment_closed` **Assessment finished** and `assessment_upcoming` **Upcoming assessment**. *(2.0.0)* On
`/api/v2/` four keys keep their 1.x names: `engagement_added`, `test_added`, `close_engagement` and
`upcoming_engagement` (as the `event` of `/alerts/`).

*(new in 2.2.2)* Controls have no events of their own. Their alerts come as `risk_acceptance_requested` ("Control
requested: …"), `risk_acceptance_approved` ("Control approved: …") and `risk_acceptance_expiration`
("Control ends soon: …", "Control ended: …", "Control switched off: …", "Check control: …"). "Control rejected: …" is a
`risk_acceptance_approved` alert too, but only the person who asked gets it, never a webhook. *(New in 2.2.3)* "Confirm
control: …" and "Approve control: …" are `risk_acceptance_requested` alerts for the people who can decide now, never a
webhook either. In the payload of an
outbound webhook, `control_use` (the id of the request) and `workflow_state` tell them from accepted risks; for a control
that was switched off, `control` is there instead
([Alerts about controls](../connectors/04-notifications.md#alerts-about-controls-new-in-222)).

### Your alerts

The alerts of the bell icon: upload results, mentions, reviews, reports, advisories.

`GET /alerts/` (`?unread=true`), `GET /alerts/unread-count/`, `POST /alerts/{id}/read/`, `POST /alerts/mark-all-read/`
· your own alerts only

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/alerts/unread-count/"
```

```json
{"count": 12}
```

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" "$YQ/alerts/mark-all-read/"
```

```json
{"updated": 12}
```

<a name="webhook-receivers-inbound"></a>

### Incoming webhooks

A receiver gives an outside system (a SOAR, a ticketing tool) a URL that starts a rule with a **Webhook** trigger
(**Respond › Playbooks › Incoming webhooks**). The token in the URL is shown once, when the receiver is created or the
token rotated.

`GET`, `POST`, `PATCH`, `DELETE /webhook-receivers/` and `POST /webhook-receivers/{id}/rotate-token/` · `config.rules`;
receivers of a rule only by its owner

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/webhook-receivers/" -d '{"name": "SOAR callbacks", "rule": null, "enabled": true}'
```

```json
{"id": 1, "name": "SOAR callbacks", "token": "EXAMPLE-receiver-token-q8Lm3Vx7Tn2Kp9Wd4Zs6", "token_revealed": true,
 "has_secret": false, "enabled": true, "rule": null, "last_received": null, "received_count": 0,
 "endpoint": "/api/v3/hooks/EXAMPLE-receiver-token-q8Lm3Vx7Tn2Kp9Wd4Zs6/"}
```

The outside system then posts JSON to the endpoint, with no API token (the URL is the credential; with a `secret`, it
also sends the header `X-Yaqiz-Secret`). Each item names a finding by `finding_id` (or what the rule's trigger
configures):

`POST /hooks/{receiver token}/` · no token needed

```bash
curl -s --cacert tls.crt -X POST -H "Content-Type: application/json" "$YQ/hooks/EXAMPLE-receiver-token-q8Lm3Vx7Tn2Kp9Wd4Zs6/" -d '{"items": [{"finding_id": 275}]}'
```

```json
{"accepted": true, "matched": 0}
```

`matched` is 0 when the receiver starts no rule (or a disabled one); with a rule, the answer also holds the `run` id.
*(2.0.0)* Addresses on `/api/v2/hooks/` keep working, also while the 1.x API is off.
*(new in 2.0.3)* The endpoint answers at most 120 calls a minute from one address, then 429 with a `Retry-After` header;
`YQ_WEBHOOK_RATE` in `.env` sets another rate (for example `300/min`). A system that sends many items puts them in one
call, at most 10,000.

---

## 13. Users, groups, roles and service users

### List users

The user directory. User administrators see every account with its e-mail, roles, groups and flags; everyone else
sees the people who share an organization with them, without those details (**Settings › Users**).

`GET /users/` · any signed-in user; filter `is_active`; the filters `is_superuser` and `is_service_user`, search by
e-mail and sorting by `last_login` or `date_joined` need `config.users` (Manage users) · `q` searches the user name and
names · `o`: `username`, `last_login`, `date_joined`

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/users/?is_active=true&o=username"
```

```json
{"count": 5, "next": null, "previous": null, "results": [
  {"id": 2, "username": "bob", "first_name": "Bob", "last_name": "Okafor", "email": "bob@example.com",
   "display_name": "Bob Okafor (bob)", "is_active": true, "is_superuser": false, "is_service_user": false,
   "global_role": null, "global_role_name": null, "groups": [{"id": 1, "name": "AppSec Team"}], "mfa_enabled": true,
   "auth_source": "local", "last_login": "2026-11-29T16:02:11.000000Z", "sign_in_lock": null}
]}
```

*(2.0.0)* `sign_in_lock` (user administrators only) is `null`, or the lock after failed sign-ins (**Locked** in
**Settings › Users**): `{"scope": "address", "attempts": 10, "at": "…", "until": "…"}` when one address may not sign in for a
while, `"scope": "account"` when only browsers that signed in to the account before may. `until` is the latest the lock
lasts. To lift it, see "Unlock a user's sign-in" below.

### Create a user or a service user (**changes data**)

A service user is an account for a pipeline or an integration: it cannot sign in to the web interface and works only
with its API token. New accounts join the default group of **Settings › System settings** (section **Users**) when you
may give what it grants.

`POST /users/` · `config.users`; only superusers create superusers, and you can only give a global role whose
permissions you hold

| Field | Meaning |
|---|---|
| `username` | required |
| `first_name`, `last_name`, `email`, `password` | required for people *(1.1.21)*, optional for service users; the answer is 400 naming each one missing. `email` receives the notifications and must not be used by another account (letter case does not count). The password policy applies |
| `title`, `phone_number`, `timezone` | optional |
| `is_service_user` | `true` for a service user |
| `global_role` | a role id, held everywhere (most people get roles on organizations or assets instead) |
| `is_active`, `is_superuser` | `true` / `false` |

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/users/" -d '{"username": "ci-retail", "first_name": "CI", "last_name": "Retail", "email": "ci-retail@example.com", "is_service_user": true}'
```

```json
{"id": 6, "username": "ci-retail", "first_name": "CI", "last_name": "Retail", "email": "ci-retail@example.com",
 "display_name": "CI Retail (ci-retail)", "is_active": true, "is_superuser": false, "is_service_user": true,
 "global_role": null, "groups": [], "mfa_enabled": false, "auth_source": "local"}
```

Then give it a role where it uploads scans, for example Uploader on the Retail assets (`POST /assets/bulk-members/`,
section 3, or `POST /organizations/2/members/`):

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/organizations/2/members/" -d '{"user": 6, "role": 2}'
```

```json
{"id": 10, "organization": 2, "user": 6, "user_detail": {"id": 6, "username": "ci-retail"}, "role": 2, "role_name": "Uploader"}
```

### API tokens of service users (**changes data**)

Service users cannot sign in, so a user administrator creates their token (**Settings › Users** › the user ›
**Create token**). The token is shown once, in this answer; a new token replaces the previous one at once.

`POST /users/{id}/api-token/` with `{"expires_in_days": 30 | 90 | 180 | 365 | null}` (`null` or left out: never
expires) · `config.users`, and you may only manage accounts whose permissions you hold yourself

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/users/6/api-token/" -d '{"expires_in_days": 365}'
```

```json
{"exists": true, "prefix": "5d2e8f1a", "created": "2026-11-30T11:20:07.391941Z", "last_used_at": null,
 "expires_at": "2027-11-30T11:20:07.391941Z", "expired": false, "token": "5d2e8f1a0000000000000000000000example001",
 "detail": "New API token for ci-retail. Copy it now: it is not shown again."}
```

The answer is 201 Created (200 in 1.1.11 and earlier). The older route `POST /users/{id}/service-token/` still answers
200.

`GET /users/{id}/api-token/` shows what is known about an account's token (never the token);
`DELETE /users/{id}/api-token/` revokes the token of a person or a service user, for example when someone leaves or a
token leaked. People create their own token: a token for a person is refused
(`Only service users get their token here.`). *(changed in 2.0.3)* Looking at a token, like revoking it, is for accounts
whose permissions you hold yourself; for another account only a superuser may look (403
`Only a superuser can view the API token of an account with permissions you do not hold.`).

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/users/6/api-token/"
```

```json
{"exists": true, "prefix": "5d2e8f1a", "created": "2026-11-30T11:20:07.391941Z", "last_used_at": "2026-11-30T11:24:51.000000Z",
 "expires_at": "2027-11-30T11:20:07.391941Z", "expired": false}
```

```bash
curl -s --cacert tls.crt -X DELETE -H "Authorization: Token $TOKEN" "$YQ/users/6/api-token/" -o /dev/null -w "%{http_code}\n"
```

```text
204
```

Every token created, replaced or revoked is in the audit log (`model_name=user`, section 14), with its prefix and
expiry; *(2.0.3)* also the one that a password change revoked (`"via": "password change"`).

### Change, deactivate or delete a user (**changes data**)

`PATCH /users/{id}/` (any field of "Create a user"; `{"is_active": false}` deactivates the account and its token stops
working) and `DELETE /users/{id}/` · `config.users`; you cannot deactivate or delete yourself, and only a superuser
changes an account that holds permissions you do not hold

```bash
curl -s --cacert tls.crt -X PATCH -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/users/4/" -d '{"is_active": false}'
```

```json
{"id": 4, "username": "dave", "is_active": false}
```

### Reset a user's two-step verification (**changes data**)

For someone who lost their authenticator: they enroll again at their next sign-in (**Reset MFA** on the user's page).
Confirm the person's identity first. For your own account use **Profile › Two-step verification**.

`POST /users/{id}/reset-mfa/` · `config.users` (only a superuser for accounts with permissions you do not hold)

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" "$YQ/users/2/reset-mfa/"
```

```json
{"detail": "MFA reset for bob."}
```

### Unlock a user's sign-in (**changes data**)

*(new in 2.0.0)* Lifts every sign-in lock of an account after failed attempts, for all addresses at once (**Unlock** on
the user's page, shown while `sign_in_lock` is set). It does the same as `manage.py unlock_account` on the server.
The audit log records it (`"sign_in_lock": "lifted"`).

`POST /users/{id}/unlock/` · `config.users`; for an account with permissions you do not hold, only a superuser (403
"Only a superuser can unlock an account with permissions you do not hold.")

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" "$YQ/users/2/unlock/"
```

```json
{"detail": "bob is unlocked and can sign in again."}
```

### Groups and their members

Groups give their members roles on organizations and assets, or a global role (**Settings › Groups**).

`GET /groups/` · any signed-in user: *(changed in 2.2.4)* the groups you can look up (your own, those that share an
organization with you, and those that see every organization); whoever manages groups, users, settings or members, or sees
every asset, gets all of them. The global role is shown for `config.groups` only. `GET /groups/{id}/` answers 404 for a group
you cannot look up; `POST /groups/`, `PATCH` and `DELETE /groups/{id}/` · `config.groups` (Manage groups)

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/groups/" -d '{"name": "Retail developers", "description": "Developers of the Retail web shop"}'
```

```json
{"id": 3, "name": "Retail developers", "description": "Developers of the Retail web shop", "global_role": null,
 "global_role_name": null, "created": "2026-11-30T11:26:00.000000Z", "member_count": 0}
```

`GET /groups/{id}/members/` (group members and `config.groups`), `POST /groups/{id}/members/` with `{"user": <id>}`
and `DELETE /groups/{id}/members/{member id}/` · `config.groups`, and only for groups that grant nothing you lack

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/groups/3/members/" -d '{"user": 2}'
```

```json
{"id": 4, "group": 3, "user": 2, "user_detail": {"id": 2, "username": "bob"}, "role": null, "role_name": null}
```

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/groups/3/members/"
```

```json
[{"id": 4, "group": 3, "user": 2, "user_detail": {"id": 2, "username": "bob"}, "role": null, "role_name": null}]
```

Then give the group a role on an organization or asset (`POST /organizations/{id}/members/` with `group`, section 3).

### SSO group mappings *(new in 2.1.0)*

Which group of an identity provider or directory gives which Yaqiz team and role (**Settings › SSO group mappings**). At
every sign-in through that provider, people join the teams mapped to their groups and leave the mapped teams whose group
the provider no longer reports. Teams that no mapping of this provider names stay as they are, and nobody leaves the
**Default group**
([SSO group mappings](../administration/02-sign-in.md#sso-group-mappings-new-in-210)).

`GET /sso-group-mappings/` (filter `source`; not paged) · any signed-in user *(changed in 2.2.4: the mappings of the groups
you can look up)*; `POST /sso-group-mappings/`, `PATCH` and
`DELETE /sso-group-mappings/{id}/` (**changes data**) · `config.groups` (Manage groups)

| Field | Meaning |
|---|---|
| `source` | required: `oidc`, `ldap` or `saml`, the way these people sign in |
| `idp_group` | required: the group as the provider sends it, in any letter case, at most 512 characters; for LDAP the full name (DN) of the group |
| `group` | required: the id of the Yaqiz team |
| `role` | the role id in the team; `null` or left out: membership only |

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/sso-group-mappings/" -d '{"source": "saml", "idp_group": "yaqiz-retail-developers", "group": 3}'
```

```json
{"id": 1, "source": "saml", "idp_group": "yaqiz-retail-developers", "group": 3, "group_name": "Retail developers",
 "role": null, "role_name": null, "created": "2026-12-24T11:26:40.118207Z"}
```

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/sso-group-mappings/?source=saml"
```

```json
[{"id": 1, "source": "saml", "idp_group": "yaqiz-retail-developers", "group": 3, "group_name": "Retail developers",
  "role": null, "role_name": null, "created": "2026-12-24T11:26:40.118207Z"}]
```

Each group of a provider can be mapped to several teams, but to the same team only once. A mapping that gives more than
you hold is refused (403): `You can only map to roles whose permissions you hold yourself.` or `This team grants
permissions you do not hold, so only a superuser can map to it.`

### Roles

The built-in roles (Viewer, Uploader, Analyst, Maintainer, Owner; *2.0.0:* Reader, API_Importer and Writer before)
and your own (**Settings › Roles**). *(2.0.0)* On `/api/v3/` the permission codes use the v3 names (`assessment.add`,
`upload.scan` …, section 2).

`GET /roles/` · any signed-in user (not paged); `POST /roles/{id}/clone/` with an optional `name`, `PATCH /roles/{id}/`
and `DELETE /roles/{id}/` · `config.roles` (Manage roles); configuration permissions and owner roles are set by
superusers only; built-in roles cannot be deleted. *(1.1.21)* `short_menu` (`true` / `false`) can be changed on custom
roles; built-in roles refuse a change, and a clone copies it

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/roles/"
```

```json
[
  {"id": 2, "name": "Uploader", "description": "View, plus upload and update scans (for CI/CD service users).",
   "is_system": true, "is_owner": false, "permissions": ["asset.view", "assessment.add", "assessment.edit", "upload.scan"],
   "config_permissions": [], "cloned_from": null, "user_count": 0}
]
```

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/roles/3/clone/" -d '{"name": "Analyst without delete"}'
```

```json
{"id": 7, "name": "Analyst without delete", "is_system": false, "is_owner": false, "cloned_from": 3,
 "permissions": ["assessment.add", "assessment.edit", "finding.add", "finding.edit", "finding.triage", "upload.scan"]}
```

---

## 14. Administration

### System status

The checks of **Settings › System status**: background jobs, database, disk, backups, stored credentials, email,
*(2.2.5)* Slack and Teams, TLS certificate, *(2.2.5)* certificates of your own authorities, license, vulnerability
feeds, owners and routing, sign-in, site address, *(2.0.0)* the 1.x API for scripts and clock. `?summary=1` gives only
the counts.

*(2.0.0)* The check `legacy_api` (**1.x API for scripts**) shows how much scripts still use `/api/v2/`: while it is on,
the calls of the last 30 days and who made the last one; while it is off, a warning when it refused calls.
*(2.2.1)* The check `sign_in` (**Sign-in**) also checks the SAML settings, for example that the provider's metadata can
be read. *(2.2.5)* The checks `chat` (**Slack and Microsoft Teams**) and `authorities` (**Your own certificate
authorities**) are there only when there is something to check. `chat` also has `chats`: which of the two have a stored
address and can be tested (`slack`, `teams`). The address itself is never shown.

`GET /system-status/` · superuser or `config.settings`

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/system-status/"
```

```json
{
  "status": "warning",
  "errors": 0,
  "warnings": 2,
  "checked_at": "2026-11-30T11:30:10.414467+00:00",
  "checks": [
    {"key": "backups", "label": "Backups", "status": "warning", "summary": "The nightly backup did not run. Last backup 2 days ago (2026-11-28 02:00).",
     "fix": "Check the timer: systemctl list-timers 'yaqiz-backup*'"},
    {"key": "feeds", "label": "Vulnerability feeds (EPSS, KEV)", "status": "ok", "summary": "EPSS updated 2 days ago; KEV updated 2 days ago.", "fix": ""}
  ]
}
```

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/system-status/?summary=1"
```

```json
{"status": "warning", "errors": 0, "warnings": 2, "checked_at": "2026-11-30T11:30:10.414467+00:00"}
```

The same checks on the server: `docker compose exec api python manage.py system_status [--json]`.

### Send a test email (**changes data**: sends an email)

`POST /system-status/test-email/` with `{"to": "address"}` (default: your own address) · superuser or
`config.settings` · at most 10 per hour

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/system-status/test-email/" -d '{"to": "alice@example.com"}'
```

```json
{"accepted": true, "configured": true, "to": "alice@example.com",
 "detail": "The mail server mail.example.com:587 (STARTTLS) accepted the test email for alice@example.com. Check that inbox (and its spam folder)."}
```

`"accepted": false` with status 502 carries the mail server's refusal; 409 means email is not configured
(`"configured": false`).

### Send a test message to Slack or Teams (**changes data**: sends a message)

*(new in 2.2.5)* `POST /system-status/test-message/` with `{"chat": "slack"}` or `{"chat": "teams"}` sends a message to
the address stored in the system settings · superuser or `config.settings` · at most 10 per hour, together with the test
emails

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/system-status/test-message/" -d '{"chat": "teams"}'
```

```json
{"accepted": true, "configured": true, "chat": "teams",
 "detail": "Accepted: the receiver answered HTTP 202 Accepted. It passes the message on by itself, so look there whether it arrived."}
```

`"accepted": false` with status 502 says why the message was not delivered, never what the receiver wrote. 409 means
that no address is stored (`"configured": false`).

### Audit log

Who changed what and when, sign-ins included (**Settings › Audit logs**).

`GET /audit-logs/` · `config.audit` (View audit logs) · newest first

| Parameter | Meaning |
|---|---|
| `model_name` | the kind of object: `finding`, `asset`, `user`, `settings`, … (`GET /audit-logs/model-names/` lists them; *since 2.2.2* also the controls of assets, and the requests and approvals for them). *(2.0.0)* On `/api/v3/` the kinds and the field names in `changes` use the v3 names (`assessment`, `scan`, `scanupload`, `bundle`, `settings` …); `/api/v2/` keeps `engagement`, `test`, `systemsettings` … |
| `action` | `create`, `update`, `delete`, `login`, `logout`, `action` (other actions, such as tokens and two-step verification) |
| `actor` | user id |
| `object_id` | the object's id |
| `change_plan` | the changes applied by one change plan |
| `q` | text in the object, the actor or the kind |

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/audit-logs/?model_name=user&action=action&limit=5"
```

```json
{"count": 20, "next": "https://yaqiz.example.com/api/v3/audit-logs/?action=action&limit=5&model_name=user&offset=5", "previous": null, "results": [
  {"id": 1559, "timestamp": "2026-11-30T11:20:07.400336Z", "actor": 1, "actor_name": "alice", "action": "action",
   "model_name": "user", "object_id": "6", "object_repr": "ci-retail",
   "changes": {"api_token": "created", "prefix": "5d2e8f1a", "expires_at": "2027-11-30T11:20:07.391941+00:00", "via": "administrator"},
   "remote_addr": "192.0.2.10"}
]}
```

Failed sign-ins: `?action=login&q=<username>` (`"changes": {"success": false}`).

### License

`GET /license/` · any signed-in user gets the state; superusers also get the details (customer, expiry, limits,
usage)

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/license/"
```

```json
{"enabled": true, "state": "valid", "read_only": false, "message": "Licensed to Example Corp until Dec 31, 2027.",
 "customer": "Example Corp", "license_id": "LIC-0001", "expires_at": "2027-12-31", "days_left": 396,
 "max_assets": 500, "max_users": 50, "usage": {"assets": 15, "users": 5}, "edition": "standard",
 "installation_id": "YQI-7KQ2-M9XD-4TPR-H3WF", "bound": true}
```

`state` is `valid`, `trial`, `expiring`, `grace`, `expired`, `unlicensed` or, *(2.0.4)*, `unverifiable` (Yaqiz cannot
check its license); `read_only: true` means Yaqiz is view only (403 `license_read_only`). *(1.1.21)* Superusers also get
`installation_id` (the ID licenses are issued for), `bound` (`true`: the license names this installation; *(1.1.25)*
always `true` for an accepted license, because a license that names no installation is refused: `state` is then
`unlicensed` and `invalid` says why) and, while the server clock is behind the latest date Yaqiz has seen,
`clock_behind` with `clock` and `judged_by`. *(2.0.4)* When the Installation ID is no longer the one recorded first, for
example after a move to a new database, superusers also get `installation_changed`: `{"from": "YQI-…", "to": "YQI-…"}`.

#### Install a license (**changes data**)

Replaces the current license at once (**Settings › License**). On the server, `./deploy/license.sh customer.lic` does
the same.

`POST /license/` with the file as `file` (or its text as `license`) · superusers only

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" "$YQ/license/" -F "file=@customer.lic"
```

```json
{"enabled": true, "state": "valid", "read_only": false, "customer": "Example Corp", "expires_at": "2027-12-31"}
```

A file that is not a license answers 400 (`This is not a Yaqiz license (the text is incomplete or damaged).`). A
license for another installation answers 400 too and says which installation it is for *(1.1.21)*. *(1.1.25)* So
does a license that names no installation: `This license is not issued for one installation, and a license works only
on the installation it names. Ask your vendor for a license for YQI-7KQ2-M9XD-4TPR-H3WF.`

### System settings (reading)

Every value of **Settings › System settings**: team name, notifications, deduplication, SLA and asset grading options,
risk acceptance defaults, sign-in protection and outbound connections. Secrets (Slack and Teams addresses) show only
their start.

`GET /settings/` · `config.settings` or `config.notifications`; changes: `PATCH /settings/` (section 12
shows one), with superuser-only fields (read-only mode, allowed outbound destinations, switching two-step verification
off). *(changed in 2.0.3)* Other settings can be made stricter by everyone with `config.settings` and relaxed only by a
superuser: turning `legacy_api` or `allow_local_login` on again, a lower `minimum_password_length`, and a higher
`session_idle_minutes` or `0` (403, for example "Only superusers can lower the minimum password length."). *(2.2.5)*
`minimum_password_length` is 15 on a new installation (before: 9); an installation that exists keeps its number. *(2.0.0)*
`/system-settings/` on `/api/v2/`.

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/settings/"
```

```json
{
  "installation_name": "",
  "mail_notifications_to": "secops@example.com, appsec@example.com",
  "slack_webhook_url": "https://hooks.slack.com/…",
  "login_banner": "Authorized use only. Activity on this system is logged.",
  "sign_in_protection": {"attempts_per_address": 10, "lockout_minutes": 15, "attempts_per_account": 50, "requests_per_minute": 20, "rate": "20/min"},
  "outbound_allow": [],
  "outbound_env_allow": [],
  "outbound_block_private": true,
  "dedupe": true,
  "sla_tracking": true,
  "sla_breach_alerts": true,
  "sla_escalation_days": [],
  "report_logo": "",
  "report_accent_color": "",
  "risk_acceptance_default_days": 180,
  "risk_acceptance_block_self_approval": true,
  "enforce_mfa": false,
  "background_upload_api": false,
  "legacy_api": true,
  "read_only_mode": false
}
```

*(2.0.0)* The fields have v3 names (`installation_name` was `team_name`, `dedupe` was `enable_deduplication`,
`sla_tracking` was `enable_finding_sla` …; the full list is in [Upgrading to 2.0.0](../upgrade-notes.md#upgrading-to-200)).
`legacy_api` is the switch **1.x API for scripts (/api/v2/)** (section **API**; `config.settings`): `true` lets
scripts use `/api/v2/`. The 1.x fields `false_positive_history`, `retroactive_false_positive_history` and
`enable_product_grade` are no longer in the API.

Three fields are new in 2.2.0:

* `sla_escalation_days`: the days before the SLA date on which Yaqiz alerts about an open finding, while
  `sla_breach_alerts` (**Notify on SLA breach**) is on. A list of up to 10 whole numbers from 0 to 3,650, each once; an
  empty list, the default, means 14, 7 and 1. One more alert follows when the date has passed. There is no field for it
  on the page: set it here.
* `report_logo`: the logo on the cover page of reports (**Report logo**, section **Banners**), an image as a `data:`
  address (`data:image/png;base64,…`; PNG, JPEG, GIF, WebP or SVG, at most 2,000,000 characters). Empty: no logo.
* `report_accent_color`: the color of the cover page and of the charts of reports (**Report accent colour**), as `#rgb`
  or `#rrggbb`. Empty: `#3564ff`.

An alert 30 days, 7 days and 1 day before the SLA date (**changes data**):

```bash
curl -s --cacert tls.crt -X PATCH -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/settings/" -d '{"sla_escalation_days": [30, 7, 1]}'
```

```json
{"sla_breach_alerts": true, "sla_escalation_days": [30, 7, 1]}
```

The **Software check** settings (**Settings › Risk & matching › Software check**) have their own address,
`/software/settings/`, and NVD feed files `/software/nvd-files/` *(new in 1.1.15)*: see "Software inventory" in
section 3.

### Outbound connections

Which internal addresses connectors, trackers, webhooks and feeds may reach (**Settings › System settings › Outbound
connections**). By default Yaqiz refuses private and internal addresses (`outbound_block_private`); `outbound_allow`
lists the hosts, IP addresses and networks a superuser allowed, `outbound_env_allow` those allowed in `.env`
(`YQ_OUTBOUND_ALLOW`). They are read with `GET /settings/` above.

`PATCH /settings/` with `outbound_allow` (the complete list) · superusers only (**changes data**)

```bash
curl -s --cacert tls.crt -X PATCH -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/settings/" -d '{"outbound_allow": ["jira.example.com", "198.51.100.0/24"]}'
```

```json
{"outbound_allow": ["jira.example.com", "198.51.100.0/24"], "outbound_env_allow": [], "outbound_block_private": true}
```

To check one address without sending anything, see [1. Server commands](01-server-commands.md), section 7
(`outbound.explain`).

### SLA configurations

The days to fix a finding, per severity or per risk, for the assets that use each configuration (**Settings › Risk &
matching › Service level agreements**).

`GET /sla-policies/` · any signed-in user (not paged); `PATCH /sla-policies/{id}/` · `config.sla` (Manage
SLA configurations) (**changes data**: the SLA due dates of the assets' findings are recalculated). *(2.0.0)*
`/sla-configurations/` on `/api/v2/`.

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/sla-policies/"
```

```json
[
  {"id": 1, "name": "Default", "is_default": true, "basis": "severity", "asset_count": 12, "critical_days": 7,
   "high_days": 30, "medium_days": 90, "low_days": 120, "enforce_critical": true, "enforce_high": true,
   "enforce_medium": true, "enforce_low": true, "start_policy": "detection_date", "cap_by_kev_due_date": false}
]
```

```bash
curl -s --cacert tls.crt -X PATCH -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/sla-policies/1/" -d '{"high_days": 21}'
```

```json
{"id": 1, "name": "Default", "high_days": 21, "asset_count": 12}
```

*(2.2.0)* The days before the due date on which Yaqiz sends an alert are a system setting, `sla_escalation_days`
("System settings", above).

`basis` is `severity` (the `…_days` fields) or `risk` (`urgent_days`, `needs_action_days`, `medium_risk_days`,
`low_risk_days`). `GET /risk-models/` lists the risk models that compute priority and risk (**Settings ›
Risk & matching › Risk models**; `config.risk_models` to change them, `config.engines` on `/api/v2/`).

*(1.1.19)* `"is_default": false` on the default configuration or risk model is refused (400): "The default SLA
configuration cannot be switched off: make another one the default instead." ("The default risk model …" for a risk
model; "The default prioritization engine …" before 1.1.29). Send `"is_default": true` to another one instead, as **Make
default** does.

### End-of-support list

*(new in 1.1.13)* The operating systems and the dates their vendors stop supporting them (**Settings › Risk &
matching › End of support (EOS/EOL)**). An asset whose operating system matches an enabled entry is end of life from
that date on and gets one "Unsupported operating system" finding. 31 entries are built in *(28 before 2.2.5)*.

| Call | Who may call it |
|---|---|
| `GET /end-of-support/`, `GET /end-of-support/{id}/` | Any signed-in user (not paged) |
| `GET /end-of-support/match/?os=…` | Any signed-in user; changes nothing |
| `POST /end-of-support/`, `PATCH /end-of-support/{id}/`, `DELETE /end-of-support/{id}/` | `config.settings` (Edit system settings) or a superuser (**changes data**) |

`q` searches the names and patterns. `asset_count` and `end_of_life_count` count only the assets the caller may view
(`asset.view`), so the list tells nobody how many servers other organizations have.

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/end-of-support/?q=windows%20server%202008"
```

```json
[
  {"id": 3, "name": "Windows Server 2008", "pattern": "…", "end_of_support": "2020-01-14",
   "reference_url": "https://learn.microsoft.com/lifecycle/products/windows-server-2008", "severity": "High",
   "enabled": true, "builtin": true, "builtin_end_of_support": "2020-01-14", "asset_count": 0, "end_of_life_count": 0},
  {"id": 4, "name": "Windows Server 2008 R2", "pattern": "…", "end_of_support": "2020-01-14",
   "reference_url": "https://learn.microsoft.com/lifecycle/products/windows-server-2008-r2", "severity": "High",
   "enabled": true, "builtin": true, "builtin_end_of_support": "2020-01-14", "asset_count": 3, "end_of_life_count": 3}
]
```

**Which entry a text matches**, as **Check an operating system** on the page (an entry of your own wins over a built-in
one, then the longest match). `entry` is `null` when no enabled entry matches:

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/end-of-support/match/?os=Microsoft%20Windows%20Server%202012%20R2%20Standard"
```

```json
{"os": "Microsoft Windows Server 2012 R2 Standard",
 "entry": {"id": 6, "name": "Windows Server 2012 R2", "end_of_support": "2023-10-10", "builtin": true},
 "end_of_life": true}
```

**Add an entry** for firmware or an appliance (**changes data**). `name`, `pattern` (a regular expression, not
case-sensitive, searched in the operating system) and `end_of_support` are required; `severity` is `Critical`, `High`
(default), `Medium` or `Low`; `reference_url` is an http or https address; `enabled` is `true` by default.

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/end-of-support/" -d '{"name": "ExampleNet Switch OS 2", "pattern": "examplenet[\\s_-]*switch[\\s_-]*os[\\s_-]*2(?![0-9])", "end_of_support": "2025-12-31", "severity": "Medium", "reference_url": "https://support.example.com/lifecycle"}'
```

```json
{"id": 29, "name": "ExampleNet Switch OS 2", "pattern": "examplenet[\\s_-]*switch[\\s_-]*os[\\s_-]*2(?![0-9])",
 "end_of_support": "2025-12-31", "reference_url": "https://support.example.com/lifecycle", "severity": "Medium",
 "enabled": true, "builtin": false, "builtin_end_of_support": null}
```

Refusals name the field: `{"pattern": ["The pattern matches empty text, so it would match every operating system."]}`,
`{"pattern": ["The pattern can take too long to match (nested repetition such as (a+)+); simplify it."]}`,
`{"pattern": ["Not a valid regular expression (…)."]}`, `{"end_of_support": ["Enter a date between 1990-01-01 and
2100-12-31."]}`, `{"reference_url": ["Enter an http or https address."]}`.

**Change, disable or delete an entry** (**changes data**). A built-in entry takes only `end_of_support`, `severity` and
`enabled`; another field answers 400 ("A built-in entry keeps its name, pattern and reference: change its date or
severity, disable it, or add an entry of your own (yours are matched first)."). Only your own entries can be deleted:
for a built-in one, `DELETE` answers 400 `{"detail": "A built-in entry cannot be deleted; disable it instead."}`.

```bash
curl -s --cacert tls.crt -X PATCH -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/end-of-support/7/" -d '{"enabled": false}'
```

```json
{"id": 7, "name": "Windows Server 2016", "end_of_support": "2027-01-12", "enabled": false, "builtin": true}
```

```bash
curl -s --cacert tls.crt -X DELETE -H "Authorization: Token $TOKEN" "$YQ/end-of-support/29/" -o /dev/null -w "%{http_code}\n"
```

```text
204
```

Every change recomputes the end-of-life state of the assets in the background, within moments: findings of assets
that are no longer end of life are closed with a note, and new end-of-life assets get their finding. Risk-accepted,
false positive and out-of-scope end-of-life findings are never changed. Each change is recorded in the audit log. On the
server, `manage.py recompute_end_of_life` does the same at once ([1. Server commands](01-server-commands.md),
section 3).

### Vulnerability aging methodology

*(new in 1.1.14)* How the age of a finding is counted (**Settings › Risk & matching › Vulnerability aging**): where age
starts, whether risk-accepted findings count in the aging views, the age ranges, and the days after which a finding of
each severity is aged. Every age, age filter, `age_bucket` grouping and Statistics age follows it.

`GET /aging/` · any signed-in user; `PUT` or `PATCH /aging/` · `config.settings` (**changes data**)

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/aging/"
```

```json
{
  "age_start": "discovered", "age_start_label": "Discovered date",
  "age_start_help": "The date the finding was discovered (by the scanner or the tester).",
  "closed_findings": "Closed findings (fixed, false positive, out of scope) stop aging on the day they were closed; every other finding ages until today.",
  "include_risk_accepted": false,
  "age_ranges": [30, 60, 90, 180, 365],
  "buckets": [{"label": "0-30 days", "gte": 0, "lte": 30}, {"label": "31-60 days", "gte": 31, "lte": 60},
              {"label": "61-90 days", "gte": 61, "lte": 90}, {"label": "91-180 days", "gte": 91, "lte": 180},
              {"label": "181-365 days", "gte": 181, "lte": 365}, {"label": "Over 365 days", "gte": 366, "lte": null}],
  "aged_after": {"Critical": 30, "High": 60, "Medium": 90, "Low": 180, "Info": null},
  "population": {"is_open": "true"},
  "age_start_options": [{"value": "discovered", "label": "Discovered date"}, {"value": "imported", "label": "First uploaded to Yaqiz"},
                        {"value": "published", "label": "Vulnerability published"}, {"value": "sla_start", "label": "SLA start date"}],
  "defaults": {"age_start": "discovered", "include_risk_accepted": false, "age_ranges": [30, 60, 90, 180, 365],
               "aged_after": {"Critical": 30, "High": 60, "Medium": 90, "Low": 180, "Info": null}},
  "updated": null, "can_edit": true
}
```

| Field to send | Values |
|---|---|
| `age_start` | `discovered` (default), `imported` (**First uploaded to Yaqiz**; **First imported into Yaqiz** before 1.1.29), `published` (vulnerability published, else discovered), `sla_start` (SLA start date, else discovered) |
| `include_risk_accepted` | `true` / `false` (default): count risk-accepted findings that are not closed otherwise in the aging views |
| `age_ranges` | 1 to 10 increasing whole numbers of days, each 1 to 3650 |
| `aged_after` | an object of severities and days (1 to 3650) or `null` for never; only the severities sent change |

`buckets` are the ranges as the findings filters take them (`age_gte`, `age_lte`); `population` is the findings of the
aging views as findings-list parameters (with risk-accepted findings included: `status_any=Open,Risk accepted` and
`status_none=Duplicate,False positive,Out of scope,Fixed`; before 1.1.29 in the earlier words). The read-only keys of
the answer may be sent back unchanged. A call changes only the fields it sends, and each change is in the audit log:

```bash
curl -s --cacert tls.crt -X PATCH -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/aging/" -d '{"aged_after": {"Critical": 15, "High": 30}, "include_risk_accepted": true}'
```

A wrong value answers 400 and names the field: `{"age_ranges": ["The ranges must increase: 60 follows 90."]}`,
`{"aged_after": {"Critcal": ["Unknown severity. Use: Critical, High, Medium, Low, Info."]}}`, or for an unknown field
`{"agestart": ["Unknown field. Use: age_start, include_risk_accepted, age_ranges, aged_after."]}`. Without
`config.settings`: 403.

### Vulnerability routing *(new in 1.1.24)*

Who owns a new vulnerability, by its category (**Settings › Risk & matching › Vulnerability routing**). Each category
goes to the asset's `server_owner`, *(1.1.28)* its `database_owner`, its `application_owner`, a `team`, or `none` (leave
as is) ([Vulnerability routing](../administration/10-vulnerability-routing.md)).

`GET /owner-routing/` · any signed-in user (the teams only with `config.settings`); `PUT` or `PATCH /owner-routing/` ·
`config.settings` (**changes data**)

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/owner-routing/"
```

```json
{
  "enabled": true,
  "routes": [
    {"category": "windows_os", "label": "Windows OS", "target": "server_owner", "group": null, "group_name": null,
     "team": null, "needs_team": false, "fallback": null, "fallback_name": null, "fallback_team": null,
     "needs_fallback": true},
    {"category": "database", "label": "Database", "target": "database_owner", "group": null, "group_name": null,
     "team": null, "needs_team": false, "fallback": null, "fallback_name": null,
     "fallback_team": {"id": 2, "name": "Database team"}, "needs_fallback": false},
    {"category": "network", "label": "Network / hardware", "target": "team", "group": 5, "group_name": "Network team",
     "team": {"id": 5, "name": "Network team"}, "needs_team": false, "fallback": null, "fallback_name": null,
     "fallback_team": null, "needs_fallback": false}
  ],
  "targets": [{"value": "server_owner", "label": "Server owner"}, {"value": "database_owner", "label": "Database owner"},
              {"value": "application_owner", "label": "Application owner"},
              {"value": "team", "label": "A team"}, {"value": "none", "label": "Nobody (leave as is)"}],
  "default_team_names": {"database": "Database team"},
  "updated": null, "can_edit": true
}
```

The answer has a route for each of the nine categories (trimmed here). `group` is the team chosen for a `team` route;
`team` is the team it goes to now: the chosen one, or for `database` the group called Database team while none is
chosen. `needs_team` is `true` for a `team` route that has neither, whose vulnerabilities are left as they are.
*(1.1.28)* `fallback` is the team that gets the vulnerabilities of a route to an owner when nobody can take them (**If
nobody can take it**); `fallback_team` is the one used now, the Database team included, and `needs_fallback` is `true`
when there is none.

Send `enabled` and the `routes` to change. The categories sent change; the others are kept. Teams are given by their id.
A `fallback` that is left out is kept; `null` clears it:

```bash
curl -s --cacert tls.crt -X PATCH -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/owner-routing/" -d '{"routes": [{"category": "database", "target": "database_owner", "fallback": 2}]}'
```

```json
{"enabled": true, "routes": [
  {"category": "database", "label": "Database", "target": "database_owner", "group": null, "group_name": null,
   "team": null, "needs_team": false, "fallback": 2, "fallback_name": "Database team",
   "fallback_team": {"id": 2, "name": "Database team"}, "needs_fallback": false}],
 "updated": "2026-12-08T08:12:13.962672Z", "can_edit": true}
```

A wrong value answers 400 and names the category:
`{"routes": {"databases": ["Unknown category. Use: windows_os, unix_os, application, software, web, database, network, tls_config, other."]}}`,
`{"routes": {"database": ["Unknown target. Use: server_owner, database_owner, application_owner, team, none."]}}`,
`{"routes": {"database": ["There is no group with id 99."]}}` or, for a team given by its name,
`{"routes": {"database": ["Choose the team by its id."]}}`. Without `config.settings`: 403, "Changing vulnerability
routing requires the config.settings permission." Every change is in the audit log.

Saving changes where new vulnerabilities go. To give the open vulnerabilities their owners, count first, then apply:

`GET /owner-routing/preview/` · `config.settings`

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/owner-routing/preview/"
```

```json
{"enabled": true, "count": 8, "new_owner": 6, "cleared": 2}
```

*(1.1.28)* `new_owner` get an owner or another one; `cleared` lose their routed owner, because nobody can take them.

`POST /owner-routing/apply/` · `config.settings` (**changes data**)

```bash
curl -s --cacert tls.crt -X POST -H "Authorization: Token $TOKEN" "$YQ/owner-routing/apply/"
```

```json
{"queued": true}
```

Apply routes the open vulnerabilities that were routed before or have no owner; it never changes an owner set by hand,
and it is recorded in the audit log. *(changed in 1.1.28)* It answers 202 and runs in the background. While routing is
off: 400, `{"enabled": ["Routing is off. Turn it on first."]}`. Its state and then its result:

`GET /ownership/status/` · any signed-in user

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/ownership/status/"
```

```json
{"running": null,
 "last": {"kind": "routing", "finished_at": "2026-12-08T08:14:02.118350+00:00", "result": {"updated": 6, "cleared": 2},
          "by": {"id": 1, "username": "alice", "display_name": "Alice Moreau (alice)"}},
 "pending_assets": 0}
```

`running` names the owner update that runs now (`kind`, `started_at`, `by`), or is `null`. One runs at a time, for the
whole installation.

<a name="feature-flags"></a>

### Optional features

The optional modules of **Settings › Optional features** (Footprint, Connected tools, Playbooks, Custom formats, …).
*(2.0.0)* **Accepted risk approvals** (`risk_acceptances_v2`) is no longer optional: it is always on, and the list leaves
it out. *(2.2.0)* **AI assistant**, which had no function, is gone.

`GET /feature-flags/` · any signed-in user (not paged); `PATCH /feature-flags/{id}/` with `enabled` · superusers only
(**changes data**)

```bash
curl -s --cacert tls.crt -H "Authorization: Token $TOKEN" "$YQ/feature-flags/"
```

```json
[
  {"id": 6, "key": "root_cause_correlation", "name": "Root cause correlation",
   "description": "Group findings by shared root cause (library/CVE).", "enabled": false, "beta": false}
]
```

```bash
curl -s --cacert tls.crt -X PATCH -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "$YQ/feature-flags/6/" -d '{"enabled": true}'
```

```json
{"id": 6, "key": "root_cause_correlation", "name": "Root cause correlation", "enabled": true, "beta": false}
```

### Functions without an API

* Two-step verification (enrolling, turning it off, new recovery codes): web interface only; with an API token,
  `POST /auth/mfa/` answers 403. An administrator can reset it for someone else (section 13).
* Creating your own token: web interface (**Profile › API token**) or `POST /auth/token/` (section 1), not with a token.
* Backups and restores: on the server only (`./deploy/backup.sh`, `./deploy/restore.sh`).
* Looking up a background job by its `task_id`: no API; see "Background uploads" in section 5.
