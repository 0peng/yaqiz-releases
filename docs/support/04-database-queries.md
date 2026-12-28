# 4. Database queries

Read-only SQL queries that check every function of Yaqiz 2.2.6 directly in its PostgreSQL database, for
administrators and for the vendor's support engineers. Use them when a page in Yaqiz does not show what you expect, or
to answer a question faster than clicking through the pages. Every query was run on a PostgreSQL database built from
the 1.1.11 migrations (PostgreSQL 16) and filled with example data; 1.1.12 changes no table, so they apply unchanged.
1.1.13 adds the end-of-support list and the operating system of assets (sections 1.4, 2.8 to 2.11 and 3.10): those
queries were written from the 1.1.13 migrations and models, and use the same SQL. 1.1.14 adds the addresses and
applications of assets, the aging methodology and background match checks (sections 1.4, 2.7, 2.12 to 2.14, 3.5,
3.10, 3.11 and 4.5): those queries were written from the 1.1.14 migrations and models, and their logic was checked on
a 1.1.14 test database with fictional data. 1.1.15 adds endpoints, the standard asset types, the software inventory
and the NVD data it is checked against (sections 1.3, 1.4, 2.15 to 2.21, 3.12, 4.6 and 10.3 to 10.5): those queries
were run on a 1.1.15 test database (PostgreSQL 16) with fictional data. 1.1.16 adds two columns, `kind` on
`inventory_changeplan` (endpoint uploads) and `source` on `advisories_nvdfileimport` (sections 1.4 and 10.5): those
changes were written from the 1.1.16 migrations and models. 1.1.17 to 1.1.28 add the tables and columns listed in
section 1.4 (the Insights menu, short menus, the Installation ID, MAC addresses, vulnerability routing, the owner roles
of assets, the `software` category, end of life set by hand, the asset category and the default owner rules); those
changes, and section 3.9, were written from the migrations and models of those versions. 2.1.0 and 2.2.0 add retests,
SSO group mappings, saved views, the score breakdown and the steps of the SLA alerts (sections 1.3, 1.4, 3.13 to 3.15,
5.7 and 5.8); those queries, and section 6.3, were run on a 2.2.1 database (PostgreSQL 16) with fictional data. Written
for **Yaqiz 2.2.6**; what each release added is marked with its version, such as *(1.1.24)*. The queries use only SQL
that PostgreSQL 14 to 19 support.

*(1.1.29)* 1.1.29 gives the screens Yaqiz's own words (assessments, scans, scanners, **Open**, **Fixed** …) and keeps
every table and column name. It rewrites a few stored values: the scanner names, the assessment statuses and the
status words of a finding's history ([Conventions](#conventions), section 1.4). The text below uses the new words.

*(1.1.30)* 1.1.30 keeps every table and column name and gives the asset grade (A to F) its name back. A location's
link to an asset can now have the `source` `manual` ([Conventions](#conventions), sections 1.4 and 2.12).

*(2.0.0)* 2.0.0 renames no table or column and stores neither the new menu names (**Statistics**, **Playbooks**,
**Accepted risks**, **Bulk changes** …) nor the names of `/api/v3/`; the text below uses them. It adds the columns of
the 1.x API switch and of the webhooks' payload format, renames the built-in roles Reader, API_Importer and Writer to
Viewer, Uploader and Analyst, and ends quick acceptance ([Conventions](#conventions), sections 1.4, 9.3 and 9.4).

*(2.1.0 and 2.2.0)* Both add tables and columns and rename none, so every query for an earlier version still works
(section 1.4). 2.0.1 to 2.0.4 and 2.2.1 change nothing in the database. *(2.2.2)* 2.2.2 adds tables and columns for the
controls and renames none, so every query for an earlier version still works. *(2.2.3)* 2.2.3 adds a table and columns
for the approval in steps and renames none, so the same is true for it. 2.2.4 to 2.2.6 change no table and no column;
2.2.5 adds three rows to the end-of-support list (section 2.8).

**The rule.** These queries only read. Changes are made in the web interface, the API or the management commands
([1. Server commands](01-server-commands.md), section 3), never with `UPDATE`, `DELETE`, `INSERT` or any other SQL
that writes. Yaqiz keeps history, notes, audit entries, scores and tickets in step with every change it makes itself;
a change made with SQL skips all of that and leaves the data inconsistent.

**Where to run them.** On the Yaqiz server, in the installation folder (`/opt/yaqiz` by default), as `root` (or with
`sudo`), like the [server commands](01-server-commands.md). Nothing here needs internet access.

In this reference:

* [Connect in read-only mode](#connect-in-read-only-mode)
* [Conventions](#conventions)
* [1. Database](#1-database)
* [2. Organizations and assets](#2-organizations-and-assets)
* [3. Findings](#3-findings)
* [4. Uploads](#4-uploads)
* [5. Users and access](#5-users-and-access)
* [6. Automation](#6-automation)
* [7. Connectors](#7-connectors)
* [8. Notifications and email](#8-notifications-and-email)
* [9. Accepted risks](#9-accepted-risks)
* [10. Advisories](#10-advisories)
* [11. Audit log](#11-audit-log)
* [What is not in the database](#what-is-not-in-the-database)

---

## Connect in read-only mode

Open `psql` exactly as in section 5 of [1. Server commands](01-server-commands.md), with one addition: `PGOPTIONS` makes
every transaction of the session read-only, so a mistyped query cannot change anything.

| Task | Command |
|---|---|
| Open `psql`, read-only (bundled database) | `docker compose exec -e PGOPTIONS='-c default_transaction_read_only=on' postgres psql -U yaqiz -d yaqiz` |
| Run a file of queries, read-only | `docker compose exec -T -e PGOPTIONS='-c default_transaction_read_only=on' postgres psql -U yaqiz -d yaqiz < checks.sql` |
| External database (on the database server, or another machine with `psql` that may connect) | `PGOPTIONS='-c default_transaction_read_only=on' psql "host=db.example.com port=5432 dbname=yaqiz user=yaqiz sslmode=require"` |
| Already in `psql` without the option | `SET default_transaction_read_only = on;` (the rest of the session), or `BEGIN READ ONLY;` … `ROLLBACK;` around the queries |
| Leave `psql` | `\q` |

The database user and name are `YQ_DATABASE_USER` and `YQ_DATABASE_NAME` in `.env` (default `yaqiz`). With an
external database, use the host, port and `YQ_DATABASE_SSLMODE` from `.env` (with `verify-ca` or `verify-full`, add
`sslrootcert=` and the path of the server's CA file); `psql` asks for the password (`YQ_DATABASE_PASSWORD`). Keep the
password out of the command line and out of support tickets.

Check that the session is read-only before you run anything else:

```sql
SHOW transaction_read_only;
```

The answer must be `on`. Any statement that would change data then fails, for example with
`ERROR:  cannot execute UPDATE in a read-only transaction`, and nothing is changed. Read-only mode protects against
mistakes; it is not a permission. The `yaqiz` database user may write, so never switch the mode off.

**Readable output.** `\x auto` shows wide rows one field per line; `\pset pager off` prints long results without
paging. Long texts (errors, descriptions) are cut to 200 characters in the queries below.

---

## Conventions

**Open findings.** Yaqiz counts a finding as open when it is active and none of duplicate, false positive, out of
scope, risk accepted or fixed (`is_mitigated`; the `is_open` filter of the findings list, **Findings › Open**, and
the counts on Home and Statistics). Every query below that says "open" uses exactly this condition:

```text
f.active AND NOT f.duplicate AND NOT f.false_p AND NOT f.out_of_scope AND NOT f.risk_accepted AND NOT f.is_mitigated
```

A false positive or out-of-scope finding also has `is_mitigated` set and a `mitigated` date. "Fixed" in Yaqiz (the
**Fixed** list and the Statistics pages; **Mitigated** before 1.1.29) therefore means `is_mitigated` and not false
positive and not out of scope.

**Today.** Yaqiz works out "today" (age, SLA, "past SLA") in its own time zone, `YQ_TIME_ZONE` in `.env` (default
`UTC`). The queries use the database session's time zone: `SHOW TimeZone;` shows it. If it differs, run
`SET TIME ZONE 'Asia/Dubai';` (with the value of `YQ_TIME_ZONE`) first; this is allowed in read-only mode.

**Names.** Table and column names are those of the database, which are not always the words on screen: an asset is
`inventory_asset`, an assessment `inventory_engagement`, a scan `inventory_test`, a scanner `inventory_testtype`, an
upload (a scan's upload history) `inventory_testimport`, a bundle `findings_findinggroup`, a "Global role"
`core_user.global_role_id`. An asset's grade is `grade` (`A` to `F`) and its score `grade_numeric` (0 to 100; 1.1.29
showed it as the health score). The column names keep the earlier words (`engagement_id`, `test_id`, `is_mitigated`,
`verified`); 1.1.29, 1.1.30 and 2.0.0 rename none of them. *(2.0.0)* `/api/v3/` names them as the screens do
(`assessment_id`, `scan_id`, `is_fixed`, `confirmed` …); `/api/v2/` and the database keep the earlier names.

**Stored values that changed in 1.1.29.** The upgrade rewrites these values, so a query that compares them with a
fixed text needs the new one:

* The scanners: one row of `inventory_testtype` per scanner, named as the screens name it (`Trivy`, `ZAP`,
  `Tenable (Nessus, Tenable.io, Tenable.sc)`, `Generic findings file` …); the rows of its other names were merged into
  it, and the `scan_type` of its scans holds the new name. A custom format is named `<name> (custom format)`.
* The status of an assessment (`inventory_engagement.status`): `Scheduled` became `Not Started`, `Blocked` and
  `Waiting for Resource` became `On Hold`. The five stored values (`Not Started`, `In Progress`, `On Hold`,
  `Completed`, `Cancelled`) show as **Planned**, **In progress**, **On hold**, **Done** and **Cancelled**.
* The status history of findings (`from_status` and `to_status` of `findings_findingstatushistory`): `Open`, `Fixed`,
  `In review`, `False positive`, `Out of scope` and `Risk accepted`, where 1.1.28 wrote `Active`, `Mitigated`,
  `Under Review`, `False Positive`, `Out Of Scope` and `Risk Accepted`.
* The titles of new in-app alerts about background uploads (section 4.4).

Choice values such as the business criticality (`very high` … `none`), the assessment type (`Interactive`, `CI/CD`) and
the import type (`import`, `reimport`) are stored as before; only their labels changed.

**A stored value added in 1.1.30.** The `source` of `inventory_locationassetreference` (how a location came to an
asset) can also be `manual`: a location added to the asset through the API (`POST /api/v3/locations/`; in 1.1.30
`/api/v2/locations/`) since 1.1.30. `inventory` is a location from the asset inventory, and empty is a location a
finding reported (and, before 1.1.30, also one added through the API). Deleting findings removes only empty-source
links that no remaining finding of the asset reports (section 2.12).

**Stored values that changed in 2.0.0.** The database keeps the values that `/api/v3/` gives other names (the
assessment statuses and types and the import types above, the audit log's `model_name`, the permission codes of roles,
the steps of playbooks): they are as `/api/v2/` shows them. The upgrade rewrites these values:

* The built-in roles (`core_role` with `is_system` true): `Reader`, `API_Importer` and `Writer` are now `Viewer`,
  `Uploader` and `Analyst`; `Maintainer` and `Owner` keep their names. A custom role that already had one of the new
  names is now `<name> (custom)` (for example `Viewer (custom)`), and the audit log records it. Memberships point at
  the role's `id`, so they do not change.
* The names of the optional features (`name` of `core_featureflag`; the `key` stays): `Playbooks` (`rules_engine`),
  `Footprint` (`locations`), `Connected tools` (`connectors`), `Fix campaigns` (`remediation_center`), `Duplicate
  groups` (`dedupe_pools`), and `Root cause correlation`, `Custom fields` and `AI assistant` in sentence case, unless
  someone had renamed one. `risk_acceptances_v2` (`Accepted risk approvals`) is always on and no longer listed: every
  risk acceptance is approved.
* The built-in fix guide (`title` of `findings_mitigationpolicy`): `General fix guide`, where it was still
  `General Mitigation Policy` with its shipped text.
* The tile `Needs Action` of the starter dashboard **Risk & Exploitability** is `Needs action`, unless it was changed.
  The risk band keeps its stored value `needs_action` (`risk` and `risk_override` of `findings_finding`); only its label
  is now **Needs action**.

After a return to 1.1.x without the backup of the upgrade, 1.x adds `Reader`, `API_Importer`, `Writer` and `General
Mitigation Policy` again; the next start of 2.0.0 merges them into the 2.0 rows.

**Stored values added in 2.1.0 and 2.2.0.** No stored value is rewritten; these are new:

* *(2.1.0)* `auth_source` of `core_user`: `saml`, an account that signs in through SAML (section 5.1).
* *(2.1.0)* `retest_state` of `findings_finding`: `requested`, `passed`, `failed`, `cancelled`, or empty for a finding
  never sent for retest (section 3.13).
* *(2.1.0)* `event` of `integrations_notificationrule`: `retest_requested`.
* *(2.2.0)* `file_type` of `ingest_universalparserconfig` (the custom formats): `XLSX`.
* *(2.2.0)* `reachability` of `findings_finding` is no longer `unknown` for every finding of an upload (section 3.14).
* *(2.2.0)* The optional feature `ai_assistant` is no longer in `core_featureflag`.

**Secrets.** No query below reads password hashes, token digests, two-step verification secrets or recovery codes,
or the encrypted credentials of connectors, issue trackers, webhooks, playbooks and advisory feeds. Do not add those
columns to a query, and do not paste query results that contain personal data into public places.

---

## 1. Database

### 1.1 Version and size

Purpose: which PostgreSQL runs, and how big the Yaqiz database is.

```sql
SELECT version() AS postgresql,
       current_database() AS database,
       pg_size_pretty(pg_database_size(current_database())) AS size;
```

The bundled database is PostgreSQL 19. An external server runs PostgreSQL 16 to 19. *(2.2.5)* Versions 14 and 15 still
work, but a version of Yaqiz planned for autumn 2027 needs PostgreSQL 16 or newer.

### 1.2 Largest tables

Purpose: where the space goes (tables with their indexes), with the estimated number of rows.

```sql
SELECT relname AS table_name,
       pg_size_pretty(pg_total_relation_size(relid)) AS total_size,
       pg_size_pretty(pg_relation_size(relid)) AS data_size,
       n_live_tup AS estimated_rows
FROM pg_catalog.pg_stat_user_tables
ORDER BY pg_total_relation_size(relid) DESC
LIMIT 15;
```

On most installations the findings (`findings_finding`), their status history, notes, locations, upload history
(`inventory_testimport`, `inventory_testimportfindingaction`), in-app alerts (`core_alert`) and the audit log
(`core_auditlog`) are the largest. `estimated_rows` comes from the statistics and can lag behind; 1.3 counts exactly.

### 1.3 Row counts of the main tables

Purpose: how much data each function holds, counted exactly.

```sql
SELECT 'organizations' AS what, count(*) AS row_count FROM inventory_organization
UNION ALL SELECT 'assets', count(*) FROM inventory_asset
UNION ALL SELECT 'assets with an operating system', count(*) FROM inventory_asset WHERE operating_system <> ''
UNION ALL SELECT 'end-of-life assets', count(*) FROM inventory_asset WHERE end_of_life
UNION ALL SELECT 'endpoints', count(*) FROM inventory_asset WHERE asset_type = 'endpoint'
UNION ALL SELECT 'end-of-support entries', count(*) FROM inventory_endofsupportentry
UNION ALL SELECT 'assessments', count(*) FROM inventory_engagement
UNION ALL SELECT 'scans', count(*) FROM inventory_test
UNION ALL SELECT 'uploads and updates', count(*) FROM inventory_testimport
UNION ALL SELECT 'findings (all)', count(*) FROM findings_finding
UNION ALL SELECT 'findings (open)', count(*) FROM findings_finding f
    WHERE f.active AND NOT f.duplicate AND NOT f.false_p AND NOT f.out_of_scope
      AND NOT f.risk_accepted AND NOT f.is_mitigated
UNION ALL SELECT 'locations', count(*) FROM inventory_location
UNION ALL SELECT 'addresses from the asset inventory', count(*) FROM inventory_locationassetreference WHERE source = 'inventory'
UNION ALL SELECT 'application identifiers', count(*) FROM inventory_applicationidentifier
UNION ALL SELECT 'vulnerability ids (CVE ...)', count(*) FROM findings_vulnerability
UNION ALL SELECT 'software items', count(*) FROM software_softwareitem
UNION ALL SELECT 'software installations', count(*) FROM software_softwareinstallation
UNION ALL SELECT 'software CVE matches', count(*) FROM software_softwarematch
UNION ALL SELECT 'accepted risks', count(*) FROM findings_riskacceptance
UNION ALL SELECT 'retests', count(*) FROM findings_findingretest
UNION ALL SELECT 'users', count(*) FROM core_user
UNION ALL SELECT 'groups', count(*) FROM core_usergroup
UNION ALL SELECT 'SSO group mappings', count(*) FROM core_ssogroupmapping
UNION ALL SELECT 'saved views', count(*) FROM core_savedview
UNION ALL SELECT 'playbooks', count(*) FROM automation_rule
UNION ALL SELECT 'connected tools', count(*) FROM ingest_connectorconfig
UNION ALL SELECT 'issue trackers', count(*) FROM integrations_issuetrackerinstance
UNION ALL SELECT 'tracker tickets', count(*) FROM integrations_ticketlink
UNION ALL SELECT 'advisories', count(*) FROM advisories_advisory
UNION ALL SELECT 'CVEs with NVD version data', count(*) FROM advisories_nvdcve
UNION ALL SELECT 'NVD affected-version criteria', count(*) FROM advisories_nvdcpematch
UNION ALL SELECT 'generated reports', count(*) FROM insights_generatedreport
UNION ALL SELECT 'in-app alerts', count(*) FROM core_alert
UNION ALL SELECT 'audit log entries', count(*) FROM core_auditlog;
```

Compare `assets` and active users with the license (`./deploy/license.sh`). The difference between all and open
findings is the closed history, which Yaqiz keeps. *(1.1.15)* `CVEs with NVD version data` and
`NVD affected-version criteria` are the first two counts of the card **Checks against NVD** (**Settings › Risk &
matching › Software check**); both are `0` until the NVD feed has refreshed, a lookup has run or an NVD feed file is
loaded. On a version before 2.2.0, leave out the line `saved views`, and before 2.1.0 also `retests` and
`SSO group mappings`: those tables do not exist there.

### 1.4 Applied migrations (the schema version)

Purpose: the newest applied database migration of each part of Yaqiz, which shows the schema level.

```sql
SELECT app,
       count(*) AS applied_migrations,
       max(name) AS latest_migration,
       max(applied) AS applied_at
FROM django_migrations
GROUP BY app
ORDER BY app;
```

On 2.2.0 and 2.2.1 the Yaqiz parts show these latest migrations. On 2.2.2, `findings` shows the migration `0021`
instead, on 2.2.3 to 2.2.6 `core` shows `0027_control_approvers` and `findings` `0022_control_decisions`, and the others
are the same:

| `app` | `latest_migration` |
|---|---|
| `advisories` | `0004_nvd_file_import_source` |
| `automation` | `0003_encrypt_rule_and_receiver_secrets` |
| `core` | `0026_saved_view_and_sla_escalation` |
| `findings` | `0020_finding_sla_notified_stage` |
| `ingest` | `0007_universalparserconfig_status_mapping_and_more` |
| `insights` | `0015_needs_action_title` |
| `integrations` | `0008_retest_requested_event` |
| `inventory` | `0020_no_quick_acceptance` |
| `software` | `0002_softwareitem_source_connector` |

1.1.17, 1.1.20, 1.1.22, 1.1.25, 1.1.26, 2.0.1 to 2.0.4, 2.2.1 and 2.2.4 to 2.2.6 add none: 1.1.25 and 1.1.26 show the
same as 1.1.24, 2.0.1 to 2.0.4 the same as 2.0.0, 2.2.1 the same as 2.2.0, and 2.2.4 to 2.2.6 the same as 2.2.3.

*(2.2.2)* 2.2.2 added one, `findings` `0021`: the controls of assets, their requests and approvals, and what they do to
a finding ([Controls](../findings/09-controls.md)). It renames nothing and rewrites no row. To check controls, use
**Respond › Accepted risks**, tab **Controls**, or the API ([3. API queries](03-api-queries.md#controls-new-in-222)).

*(2.2.0)* 2.2.0 added six and renames no table or column. `core 0024_remove_ai_assistant_flag` (the optional feature
**AI assistant**, which had no function, is removed from `core_featureflag`), `core 0025_report_branding` (the columns
`report_logo` and `report_accent_color` of `core_systemsettings`), `core 0026_saved_view_and_sla_escalation` (the table
`core_savedview`, section 5.8, and the column `sla_escalation_days` of `core_systemsettings`, section 3.15),
`findings 0019_finding_score_factors` (the column `score_factors` of `findings_finding`: how the priority was reached,
section 3.14), `findings 0020_finding_sla_notified_stage` (the column `sla_notified_stage` of `findings_finding`: the
last SLA alert sent, section 3.15) and `ingest 0007_universalparserconfig_status_mapping_and_more` (the column
`status_mapping` of `ingest_universalparserconfig`, and `XLSX` as its `file_type`). On 2.1.0 the latest were
`core 0023_alter_user_auth_source`, `findings 0018_findingretest_one_active_retest_per_finding` and
`ingest 0006_scanner_names`; the others as on 2.2.0.

*(2.1.0)* 2.1.0 added five and renames no table or column. `core 0022_ssogroupmapping` (the table
`core_ssogroupmapping`, section 5.7), `core 0023_alter_user_auth_source` (the value `saml` of the `auth_source` of
`core_user`), `findings 0017_finding_retest` (the table `findings_findingretest` and the column `retest_state` of
`findings_finding`, section 3.13), `findings 0018_findingretest_one_active_retest_per_finding` (a finding has at most
one retest that waits for a result) and `integrations 0008_retest_requested_event` (the notification event **Retest
requested**). On 2.0.0 to 2.0.4 the latest were `core 0021_role_names_and_unused_settings`,
`findings 0016_needs_action_label` and `integrations 0007_payload_format`; the others as on 2.1.0.

*(2.0.0)* 2.0.0 added seven and renames no table or column. `core 0020_legacy_api` (the column `legacy_api` of
`core_systemsettings`: the switch **1.x API for scripts (/api/v2/)** under **Settings › System settings › API**, true
on an installation upgraded from 1.x and false on a new one), `core 0021_role_names_and_unused_settings` (the built-in
roles Viewer, Uploader and Analyst and the names of the optional features, see [Conventions](#conventions)), `findings
0016_needs_action_label` and `inventory 0019_needs_action_label` (the label **Needs action** of the risk band; no row
changes), `insights 0015_needs_action_title` (the tile **Needs action** of the starter dashboard **Risk &
Exploitability**), `integrations 0007_payload_format` (the column `payload_format` of
`integrations_notificationwebhook` and `integrations_issuetrackerinstance`, `1.x` or `2.0`: `1.x` for the rows that
existed before the upgrade, `2.0` for new ones; sections 7.3 and 8.2) and `inventory 0020_no_quick_acceptance`
(`enable_simple_risk_acceptance` of `inventory_asset` is false on every asset; section 9.4). The columns
`false_positive_history`, `retroactive_false_positive_history` and `enable_product_grade` of `core_systemsettings` and
`enable_simple_risk_acceptance` of `inventory_asset` stay, so that 1.1.x still starts after going back, but 2.0.0 does
not use them, show them or offer them in the API. On 1.1.30 the latest were `core 0019_own_names`, `findings
0015_risk_decision_words`, `insights 0014_software_starter_text`, `integrations 0006_own_names` and `inventory
0018_location_link_manual`; the others as on 2.0.0.

*(1.1.30)* 1.1.30 adds no table or column. Its migrations `insights 0013_grade_titles` (the two asset tables of the
starter dashboard get back the titles **Top 10 Graded Assets** and **Bottom 10 Graded Assets**, where they are still as
1.1.29 named them), `insights 0014_software_starter_text` (the description of the starter dashboard **Software**
writes "Settings › Software check" for "Settings › Software Check", unless it was changed) and
`inventory 0018_location_link_manual` (the value `manual` of the `source` of `inventory_locationassetreference`, for a
location added to an asset through the API; no data changes) are the latest of their parts on 1.1.30. On 1.1.29 the latest were
`insights 0012_own_names` and `inventory 0017_own_names`; the others as on 1.1.30.

*(1.1.29)* 1.1.29 adds no table or column. Its migrations `findings 0014_own_names` (the status history in the new
words), `ingest 0006_scanner_names` (one scanner per parser, and the scans, findings and saved filters of the merged
names moved to it), `inventory 0017_own_names` (the merged assessment statuses, and the assets of the platform
"web service" moved to "API or web service"), `core 0019_own_names`, `findings 0015_risk_decision_words`,
`insights 0012_own_names` and `integrations 0006_own_names` (labels and texts) are the latest of their parts on 1.1.29.
On 1.1.28 the latest were `core 0018_ownership_checked_on`, `findings 0013_reclassify_code_scanner_findings`, `ingest
0005_connectorrecord_owner_problem`, `insights 0011_ownership_starter_no_owner`, `integrations
0005_alter_notificationrule_event` and `inventory 0016_ownership_pending_since`; the others as on 1.1.29.

*(1.1.28)* 1.1.28 added eleven; three of them (`insights 0009`, `insights 0010` and `inventory 0014`) were made for
1.1.27, which was not released on its own. `core 0018_ownership_checked_on` (on `core_operationsstate` the columns
`ownership_checked_on`, the day of the last daily ownership check, and `ownership_generation`), `findings
0011_owner_routing_database_owner` (each route in `findings_ownerrouting` gets a fallback team; a stored database route
to a team becomes the database owner, with that team as its fallback), `findings 0012_owner_source_without_owner`
(`owner_source` is empty exactly when a finding has no owner team and no assignee), `findings
0013_reclassify_code_scanner_findings` (the open findings of code and package scanners whose category was worked out
automatically are classified again; a category set by hand is kept), `ingest 0005_connectorrecord_owner_problem` (the
column `owner_problem` of `ingest_connectorrecord`: why the owner a connector names could not be given to its asset),
`insights 0009_dashboard_starter_key` (the column `starter_key` of `insights_dashboardlayout`, which names each starter
dashboard, so that it can be renamed), `insights 0010_dashboard_removed` (the column `removed` of
`insights_dashboardlayout`: a starter dashboard deleted for everyone), `insights 0011_ownership_starter_no_owner` (the
starter dashboard **Ownership** gets four counts of assets and vulnerabilities without an owner, and its count of
unassigned urgent findings counts those with no owner, unless it was changed), `inventory 0014_asset_category` (on
`inventory_asset` the columns `category` and `category_manual`), `inventory 0015_owner_roles_v2` (the table
`inventory_ownerrule`, which holds the **Default owners** rules, with `inventory_ownerrule_organizations`; on
`inventory_asset` the columns `database_owner_group_id`, `database_owner_user_id`, `business_owner_id`,
`business_owner_connector_id` and `ownership_pending`, and for each of the four owners `…_source` (`rule`, `connector`,
`manual`, or empty when not set) and `…_rule_id`; the server and application owners held before become `manual`) and
`inventory 0016_ownership_pending_since` (the column `ownership_pending_since` of `inventory_asset`: since when an asset
waits for its owners and routing). On 1.1.24 to 1.1.26 the latest were `core 0017_installation_id`, `findings
0010_reclassify_software`, `ingest 0004_import_check`, `insights 0008_servers_software_applications_starters` and
`inventory 0013_asset_owner_roles`; the others as on 1.1.28.

*(1.1.24)* 1.1.24 added four: `findings 0008_owner_routing` (the table `findings_ownerrouting`, which holds the routes of
**Vulnerability routing**; on `findings_finding` the columns `owner_source`, `routing` for an owner given by routing,
`manual` for one set by hand and empty for no owner, and `end_of_life_manual`, true when end of life was set by hand;
the category `software`), `findings 0009_owner_source_manual` (findings that already had an assignee or an owner team
get `owner_source` `manual`), `findings 0010_reclassify_software` (findings of installed programs move from
`application` to `software`, unless their category was set by hand) and `inventory 0013_asset_owner_roles` (on
`inventory_asset` the columns `server_owner_group_id`, `server_owner_user_id`, `application_owner_group_id` and
`application_owner_user_id`: each role is held by a team or a person, never both). On 1.1.23 the latest were `findings
0007_aging_methodology` and `inventory 0012_asset_mac_addresses_os_sources`; the others as on 1.1.24.

*(1.1.23)* 1.1.23 added four: `insights 0007_end_of_life_widgets_servers_only` (the widgets of the starter dashboard
**End of life (EOS/EOL)** count servers, where a widget is still as shipped), `insights
0008_servers_software_applications_starters` (the starter dashboards **Servers**, **Software** and **Application
vulnerabilities**), `inventory 0012_asset_mac_addresses_os_sources` (the column `mac_addresses` of `inventory_asset`,
and the values `upload` and `inventory` of `operating_system_source`, for an operating system from an upload or an
inventory connector; uploads made before keep `manual`) and `software 0002_softwareitem_source_connector` (the value
`connector` of the `source` of `software_softwareitem`). On 1.1.21 and 1.1.22 the latest were `insights
0006_insights_page_visibility`, `inventory 0011_changeplan_kind` and `software 0001_initial`; the others as on 1.1.23.

*(1.1.21)* 1.1.21 added four: `core 0015_role_short_menu` (the column `short_menu` of `core_role`), `core
0016_license_seen_on` and `core 0017_installation_id` (on `core_operationsstate` the columns `license_seen_on`, the
latest date seen for license dates, `installation_id` and `license_clock`, the clock reset requests and codes) and
`insights 0006_insights_page_visibility` (the tables `insights_insightspage_visible_users` and
`insights_insightspage_visible_groups`: who sees a page; none for everyone). On 1.1.19 and 1.1.20 the latest were
`core 0014_landing_path_home` and `insights 0005_insights_pages`; the others as on 1.1.21.

*(1.1.19)* 1.1.19 added `core 0014_landing_path_home` (the landing page `/dashboard` of the system settings becomes `/`,
Home). On 1.1.18 the latest in `core` was `0013_end_of_life_checked_on`; the others as on 1.1.19.

*(1.1.18)* 1.1.18 added `insights 0005_insights_pages` (the table `insights_insightspage`: the Insights menu, filled
with the seven built-in pages). On 1.1.16 and 1.1.17 the latest in `insights` was `0004_endpoints_starter_dashboard`;
the others as on 1.1.18.

1.1.16 added two: `inventory 0011_changeplan_kind` (the column `kind` of `inventory_changeplan`: `endpoints` for an
endpoint upload, `assets` for every other plan and every plan made before) and `advisories 0004_nvd_file_import_source`
(the column `source` of `advisories_nvdfileimport`: `command` for a file loaded with `import_nvd_files`, `upload` for
every other load and every load recorded before). On 1.1.15 the latest were `advisories 0003_nvd_cpe_ranges` and
`inventory 0010_normalize_asset_types`, the others as above.

1.1.15 added five, one of them in the new part `software`: `inventory 0009_endpoints` (on `inventory_asset` the columns
`assigned_user`, `department`, `device_model`, `serial_number` and `last_seen`), `inventory 0010_normalize_asset_types`
(the asset types that are a common word for a standard type are stored as that type; it cannot be undone),
`advisories 0003_nvd_cpe_ranges` (the tables `advisories_nvdcve`, `advisories_nvdcpematch`, `advisories_nvdlookup` and
`advisories_nvdfileimport`: the affected versions NVD lists for each CVE, the online lookups and the NVD feed files),
`software 0001_initial` (the tables `software_softwareitem`, `software_softwareinstallation`, `software_softwarematch`,
`software_softwareupload` and `software_softwaresettings`) and `insights 0004_endpoints_starter_dashboard` (the starter
dashboard **Endpoints**, on installations that already have the starter dashboards). On 1.1.14 the latest were
`advisories 0002_seed_sources`, `insights 0003_end_of_life_servers_starter_widgets` and `inventory
0008_description_ips_to_locations`, the others as above, without `software`.

1.1.14 added five: `inventory 0007_application_identifiers` (the table `inventory_applicationidentifier`, and the column
`source` of `inventory_locationassetreference`: `inventory` for an address from the asset inventory, empty for scans
and by hand), `inventory 0008_description_ips_to_locations` (the IP addresses of asset descriptions, as addresses of
their asset), `findings 0007_aging_methodology` (the table `findings_agingmethodology`), `ingest 0004_import_check` (the
table `ingest_importcheck`) and `insights 0003_end_of_life_servers_starter_widgets` (the new widgets of the starter
end-of-life dashboard). On 1.1.13 the latest were `findings 0006_promote_duplicates_of_deleted_originals`, `ingest
0003_disable_removed_connectors`, `insights 0002_approaching_sla_starter_tile` and `inventory 0006_seed_end_of_support`.

1.1.13 added three: `inventory 0005_operating_system_end_of_support` (the table `inventory_endofsupportentry`, and on
`inventory_asset` the columns `operating_system`, `operating_system_source`, `operating_system_scan_type`,
`operating_system_updated`, `end_of_life`, `end_of_support_date` and `end_of_support_entry_id`), `inventory
0006_seed_end_of_support` (the 28 built-in entries) and `core 0013_end_of_life_checked_on` (the column
`end_of_life_checked_on` of `core_operationsstate`: the day of the last daily end-of-life check). On 1.1.12 the latest
were `core 0012_enforce_mfa_admins` and `inventory 0004_value_ranges_and_unique_memberships`, the others as above.

The other rows (`admin`, `auth`, `authtoken`, `contenttypes`, `sessions`) belong to the framework. A lower number than
in the table means that the `api` service has not finished migrating: check `docker compose logs api` and `docker
compose exec api python manage.py showmigrations --plan` ([1. Server commands](01-server-commands.md), section 3). The
`api` service applies the migrations when it starts.

---

## 2. Organizations and assets

### 2.1 Assets per organization

Purpose: how many assets each organization has, with their open findings (**Scope › Organizations**).

```sql
SELECT o.name AS organization,
       count(DISTINCT a.id) AS assets,
       count(f.id) FILTER (WHERE f.active AND NOT f.duplicate AND NOT f.false_p AND NOT f.out_of_scope
                                 AND NOT f.risk_accepted AND NOT f.is_mitigated) AS open_findings
FROM inventory_organization o
LEFT JOIN inventory_asset a ON a.organization_id = o.id
LEFT JOIN findings_finding f ON f.asset_id = a.id
GROUP BY o.name
ORDER BY o.name;
```

An organization with `0` assets is empty; it still appears in lists and can be deleted in Yaqiz.

### 2.2 Assets never scanned

Purpose: assets that have no scan and no finding: nothing was ever uploaded to them.

```sql
SELECT o.name AS organization,
       a.name AS asset,
       a.created::date AS created,
       a.last_scanned,
       (SELECT count(*) FROM inventory_engagement e WHERE e.asset_id = a.id) AS engagements
FROM inventory_asset a
JOIN inventory_organization o ON o.id = a.organization_id
WHERE NOT EXISTS (SELECT 1 FROM inventory_engagement e
                  JOIN inventory_test t ON t.engagement_id = e.id
                  WHERE e.asset_id = a.id)
  AND NOT EXISTS (SELECT 1 FROM findings_finding f WHERE f.asset_id = a.id)
ORDER BY o.name, a.name;
```

Such an asset was created by hand, by a CSV of assets or by a connector mapping, and no scan has reached it yet. An
asset can also have been scanned long ago: the **Not scanned in last N days** filter of **Scope › Assets › All**
uses `last_scanned`, which every upload sets. The same check for 30 days:

```sql
SELECT o.name AS organization, a.name AS asset, a.last_scanned
FROM inventory_asset a
JOIN inventory_organization o ON o.id = a.organization_id
WHERE a.last_scanned IS NULL OR a.last_scanned < now() - interval '30 days'
ORDER BY a.last_scanned NULLS FIRST, o.name, a.name;
```

### 2.3 Assets without any member

Purpose: assets that no user or group is a member of, neither on the asset nor on its organization.

```sql
SELECT o.name AS organization, a.name AS asset
FROM inventory_asset a
JOIN inventory_organization o ON o.id = a.organization_id
WHERE NOT EXISTS (SELECT 1 FROM inventory_assetmember am WHERE am.asset_id = a.id)
  AND NOT EXISTS (SELECT 1 FROM inventory_organizationmember om WHERE om.organization_id = a.organization_id)
ORDER BY o.name, a.name;
```

Only superusers and users with a **Global role** see these assets, and notifications about them reach nobody else.
Add members on the asset's or the organization's **Members** tab.

A member can also be a deactivated user, a service user or an empty group. This variant lists every asset with the
number of active people (not service users) that reach it through a membership, and keeps those with none:

```sql
WITH reach AS (
    SELECT am.asset_id, am.user_id
    FROM inventory_assetmember am WHERE am.user_id IS NOT NULL
    UNION
    SELECT am.asset_id, gm.user_id
    FROM inventory_assetmember am JOIN core_usergroupmember gm ON gm.group_id = am.group_id
    UNION
    SELECT a.id, om.user_id
    FROM inventory_asset a JOIN inventory_organizationmember om ON om.organization_id = a.organization_id
    WHERE om.user_id IS NOT NULL
    UNION
    SELECT a.id, gm.user_id
    FROM inventory_asset a
    JOIN inventory_organizationmember om ON om.organization_id = a.organization_id
    JOIN core_usergroupmember gm ON gm.group_id = om.group_id
)
SELECT o.name AS organization,
       a.name AS asset,
       count(u.id) AS member_accounts,
       count(u.id) FILTER (WHERE u.is_active AND NOT u.is_service_user) AS active_people
FROM inventory_asset a
JOIN inventory_organization o ON o.id = a.organization_id
LEFT JOIN reach r ON r.asset_id = a.id
LEFT JOIN core_user u ON u.id = r.user_id
GROUP BY o.name, a.name
HAVING count(u.id) FILTER (WHERE u.is_active AND NOT u.is_service_user) = 0
ORDER BY o.name, a.name;
```

### 2.4 Assets with incomplete business context

Purpose: the assets of **Scope › Assets › Missing context**: business criticality, records held (`user_records`) or
revenue not set.

```sql
SELECT o.name AS organization,
       a.name AS asset,
       concat_ws(', ',
                 CASE WHEN a.business_criticality IS NULL THEN 'business criticality' END,
                 CASE WHEN a.user_records IS NULL THEN 'user records' END,
                 CASE WHEN a.revenue IS NULL THEN 'revenue' END) AS missing,
       a.internet_accessible,
       a.external_audience
FROM inventory_asset a
JOIN inventory_organization o ON o.id = a.organization_id
WHERE a.business_criticality IS NULL OR a.user_records IS NULL OR a.revenue IS NULL
ORDER BY o.name, a.name;
```

The asset page of each warns "The risk model is using incomplete business context", and the missing fields carry no
weight in the risk score of its findings. `0` is a value: only empty fields count as missing. **Internet accessible**
and **Used by customers** (`external_audience`) are yes/no and never missing; they are shown because they are set in the
same **Business context** dialog.

With the example data, three child assets have no business context yet:

```text
   organization    |       asset       |        missing        | internet_accessible | external_audience
-------------------+-------------------+-----------------------+---------------------+-------------------
 Payments Platform | Gateway Tokenizer | user records, revenue | t                   | t
 Retail            | Checkout API      | user records, revenue | t                   | t
 Retail            | Storefront        | user records, revenue | t                   | t
(3 rows)
```

### 2.5 Asset names that differ only in letter case

Purpose: assets whose names are the same apart from upper and lower case, such as `Web shop` and `web shop`.

```sql
SELECT lower(a.name) AS name_in_any_case,
       count(*) AS assets,
       string_agg(a.name || ' (id ' || a.id || ', ' || o.name || ')', '; ' ORDER BY a.id) AS spellings
FROM inventory_asset a
JOIN inventory_organization o ON o.id = a.organization_id
GROUP BY lower(a.name)
HAVING count(*) > 1
ORDER BY 1;
```

Asset names are unique only with the exact spelling. An upload that names its asset (API `asset_name` with
`auto_create_context`) creates a second asset when the case differs. A **Many assets** upload matches asset names
(the **Asset** column of a findings spreadsheet) in any case, so such a name is ambiguous there and its findings are
not uploaded. Rename one of the assets in Yaqiz so that the names differ. Organization names behave the same way:

```sql
SELECT lower(name) AS name_in_any_case,
       count(*) AS organizations,
       string_agg(name || ' (id ' || id || ')', '; ' ORDER BY id) AS spellings
FROM inventory_organization
GROUP BY lower(name)
HAVING count(*) > 1
ORDER BY 1;
```

### 2.6 Service manager of each asset

Purpose: the **People** of each asset: **Service manager** (`asset_manager_id`), **Team lead** (`team_manager_id`) and
**Technical contact** (*1.1.29*: before, **Asset manager** and **Team manager**).

```sql
SELECT o.name AS organization,
       a.name AS asset,
       am.username AS asset_manager,
       tm.username AS team_manager,
       tc.username AS technical_contact,
       CASE WHEN am.id IS NOT NULL AND NOT am.is_active THEN 'asset manager is deactivated' END AS note
FROM inventory_asset a
JOIN inventory_organization o ON o.id = a.organization_id
LEFT JOIN core_user am ON am.id = a.asset_manager_id
LEFT JOIN core_user tm ON tm.id = a.team_manager_id
LEFT JOIN core_user tc ON tc.id = a.technical_contact_id
ORDER BY o.name, a.name;
```

An empty `asset_manager` means no service manager is set; the asset lists and the Statistics "past SLA by asset" table
show the asset without a manager. Deleting a user empties these fields; deactivating keeps them (see `note`).

### 2.7 IP addresses written in asset descriptions

Purpose: the IPv4 addresses that a **Many assets** upload finds in the **Description** of assets to match hosts.

```sql
SELECT ip.address,
       count(*) AS assets,
       string_agg(o.name || ' / ' || a.name, '; ' ORDER BY o.name, a.name) AS where_written
FROM inventory_asset a
JOIN inventory_organization o ON o.id = a.organization_id
CROSS JOIN LATERAL (
    SELECT DISTINCT m[1] AS address
    FROM regexp_matches(a.description, '(?<![0-9.])(?:[0-9]{1,3}\.){3}[0-9]{1,3}(?![0-9.])', 'g') AS m
) ip
WHERE ip.address ~ '^((25[0-5]|2[0-4][0-9]|1[0-9][0-9]|[1-9]?[0-9])\.){3}(25[0-5]|2[0-4][0-9]|1[0-9][0-9]|[1-9]?[0-9])$'
GROUP BY ip.address
ORDER BY assets DESC, ip.address;
```

Each row is an address and the assets whose description holds it. An address written on more than one asset
(`assets` above 1) matches none of them: the hosts with that address are reported as ambiguous and their findings are
not uploaded. Keep each address on one asset only. A name or host location of the asset is stronger evidence than the
description.

*(1.1.14)* The upgrade made each address that only one asset's description holds an IP address of that asset (source
`inventory`, section 2.12), unless it was already an IP address of another asset; the rows above with `assets` 1
should therefore also be in 2.12. Addresses written on several assets were left in the descriptions only.

### 2.8 End-of-support entries and the daily check

Purpose: *(new in 1.1.13)* the end-of-support list (**Settings › Risk & matching › End of support (EOS/EOL)**), with
the assets each entry matches.

```sql
SELECT e.id,
       e.name,
       e.end_of_support,
       e.severity,
       e.enabled,
       e.builtin,
       CASE WHEN e.builtin AND e.end_of_support <> e.builtin_end_of_support
            THEN e.builtin_end_of_support END AS shipped_date,
       count(a.id) AS assets,
       count(a.id) FILTER (WHERE a.end_of_life) AS end_of_life_assets,
       left(e.pattern, 80) AS pattern
FROM inventory_endofsupportentry e
LEFT JOIN inventory_asset a ON a.end_of_support_entry_id = e.id
GROUP BY e.id
ORDER BY e.builtin, e.name;
```

The table `inventory_endofsupportentry` holds one row per entry: `name`, `pattern` (a regular expression, searched in
the operating system in any letter case), `end_of_support`, the finding `severity`, `enabled`, `builtin`, and for
built-in entries `builtin_key` and `builtin_end_of_support` (the date as shipped; `shipped_date` shows it when someone
changed the date). There are 31 built-in rows *(28 before 2.2.5)*, and on a new installation no asset is matched. Unlike
the page, the counts here cover every asset, not only those you may view.

The asset stores the result of the matching (migration `inventory 0005`): `operating_system` (empty: none),
`operating_system_source` (`scan`, `manual` or empty), `operating_system_scan_type`, `operating_system_updated`,
`end_of_support_entry_id` (the matched entry, also when its date is still to come), `end_of_support_date` and
`end_of_life`. Yaqiz works them out when the operating system or the list changes, after every upload to the asset,
and once a day. The day of the last daily run:

```sql
SELECT end_of_life_checked_on FROM core_operationsstate;
```

An empty value, or a day before yesterday, means the daily job has not run: check the `beat` and `worker` services
([1. Server commands](01-server-commands.md), section 6), or run `manage.py recompute_end_of_life` (section 3 there).

### 2.9 End-of-life servers per organization and operating system

Purpose: *(new in 1.1.13)* the servers that are end of life today, per organization and operating system version (the
starter dashboard **End of life (EOS/EOL)**), with the ways their operating system is written.

```sql
SELECT o.name AS organization,
       e.name AS operating_system_version,
       e.end_of_support,
       count(*) AS end_of_life_servers,
       string_agg(DISTINCT a.operating_system, '; ') AS written_as
FROM inventory_asset a
JOIN inventory_organization o ON o.id = a.organization_id
LEFT JOIN inventory_endofsupportentry e ON e.id = a.end_of_support_entry_id
WHERE a.end_of_life
GROUP BY o.name, e.name, e.end_of_support
ORDER BY o.name, e.end_of_support, e.name;
```

The servers one by one, longest unsupported first, with those whose end of support comes in the next 180 days (the
amber badge of the asset list):

```sql
SELECT o.name AS organization,
       a.name AS asset,
       a.operating_system,
       e.name AS end_of_support_entry,
       a.end_of_support_date,
       CASE WHEN a.end_of_life THEN current_date - a.end_of_support_date END AS days_unsupported,
       a.end_of_life,
       a.operating_system_source AS set_by
FROM inventory_asset a
JOIN inventory_organization o ON o.id = a.organization_id
LEFT JOIN inventory_endofsupportentry e ON e.id = a.end_of_support_entry_id
WHERE a.end_of_life
   OR (a.end_of_support_date > current_date AND a.end_of_support_date <= current_date + 180)
ORDER BY a.end_of_support_date, o.name, a.name;
```

The numbers must match `/assets?end_of_life=true` and `/assets?end_of_support_next_days=180` for a user who sees
everything. `end_of_life` is stored: an asset that matched an entry whose date passed today becomes end of life at the
next recomputation (at the latest the next daily run).

### 2.10 Servers whose operating system matches no entry

Purpose: *(new in 1.1.13)* assets with an operating system that no enabled entry of the end-of-support list matches
("Not matched" on the asset page). Most are supported systems, such as Windows Server 2019; the others need an entry
of their own (network firmware, appliances) or a more precise operating system.

```sql
SELECT a.operating_system,
       count(*) AS assets,
       string_agg(o.name || ' / ' || a.name, '; ' ORDER BY o.name, a.name) AS where_written
FROM inventory_asset a
JOIN inventory_organization o ON o.id = a.organization_id
WHERE a.operating_system <> ''
  AND a.end_of_support_entry_id IS NULL
GROUP BY a.operating_system
ORDER BY assets DESC, a.operating_system;
```

To test what a text would match, use **Check an operating system** on the page, or
`docker compose exec api python manage.py recompute_end_of_life --check "<text>"`. Do not test patterns with SQL
(`~*`): Yaqiz matches them with Python's regular expressions, which differ from PostgreSQL's.

### 2.11 Servers without an operating system

Purpose: *(new in 1.1.13)* assets whose operating system is empty, so their end-of-life state is unknown ("Unknown (no
operating system)").

```sql
SELECT o.name AS organization,
       a.name AS asset,
       a.asset_type,
       a.last_scanned
FROM inventory_asset a
JOIN inventory_organization o ON o.id = a.organization_id
WHERE a.operating_system = ''
ORDER BY o.name, a.name;
```

Applications, services and components have no operating system and belong in this list too: read `asset_type` and the
names. For a server, upload a scan that reports its operating system (Nessus and Tenable, Qualys, Rapid7 InsightVM,
OpenVAS / Greenbone, Microsoft Defender for Endpoint, CrowdStrike Spotlight), or set it with **Scope › Assets ›
Bulk edit…**. A scan that names only the family (`Windows`, `Linux`) sets nothing. Count per organization:

```sql
SELECT o.name AS organization,
       count(*) FILTER (WHERE a.operating_system = '') AS without_operating_system,
       count(*) FILTER (WHERE a.operating_system <> '') AS with_operating_system
FROM inventory_asset a
JOIN inventory_organization o ON o.id = a.organization_id
GROUP BY o.name
ORDER BY o.name;
```

### 2.12 Addresses and host names of each asset

Purpose: *(new in 1.1.14)* the IP addresses and host names of each asset, and the URLs the asset inventory declared, as
the asset page's **Addresses and host names** card shows them, with where each came from.

```sql
SELECT o.name AS organization,
       a.name AS asset,
       l.location_type AS type,
       l.value,
       CASE r.source WHEN 'inventory' THEN 'asset inventory' WHEN 'manual' THEN 'by hand'
                     ELSE 'a finding (or by hand before 1.1.30)' END AS source
FROM inventory_locationassetreference r
JOIN inventory_location l ON l.id = r.location_id
JOIN inventory_asset a ON a.id = r.asset_id
JOIN inventory_organization o ON o.id = a.organization_id
WHERE l.location_type IN ('ip', 'host', 'domain')
   OR (l.location_type = 'url' AND r.source = 'inventory')
ORDER BY o.name, a.name, l.location_type, l.value;
```

`asset inventory` rows come from the `ip_addresses`, `hostnames` and `urls` columns of bulk changes, or from an IP
address of the asset's description at the upgrade to 1.1.14. *(1.1.30)* `by hand` rows were added to the asset by hand
since 1.1.30 ([Add a location to an asset](03-api-queries.md#add-a-location-to-an-asset-changes-data)); one added by
hand before 1.1.30 shows as `a finding`. Scanners often write an IP address as a `host` location; both kinds match. To
check one server, add `AND a.name = 'srv01.example.com'` to the `WHERE` clause (in brackets with the conditions
above).

*(new in 1.1.30)* The links that no finding of the asset reports any more: before 1.1.30, deleting a scan or an
assessment left them behind. These are the links that `manage.py prune_location_links` lists
([1. Server commands](01-server-commands.md), section 3):

```sql
SELECT o.name AS organization,
       a.name AS asset,
       l.location_type AS type,
       l.value
FROM inventory_locationassetreference r
JOIN inventory_location l ON l.id = r.location_id
JOIN inventory_asset a ON a.id = r.asset_id
JOIN inventory_organization o ON o.id = a.organization_id
WHERE r.source = ''
  AND NOT EXISTS (SELECT 1 FROM findings_locationfindingreference fr
                  JOIN findings_finding f ON f.id = fr.finding_id
                  WHERE fr.location_id = r.location_id AND f.asset_id = r.asset_id)
ORDER BY o.name, a.name, l.location_type, l.value;
```

Since 1.1.30, deleting findings, scans and assessments removes these links, so new ones do not appear. A location added
by hand before 1.1.30 is in this list too: it cannot be told apart from a leftover.

### 2.13 Addresses and host names of more than one asset

Purpose: *(new in 1.1.14)* the IP addresses and host names that several assets have. **Many assets** uploads and
connector syncs cannot tell which of them a finding of such a host belongs to; the bulk change review and the upload
preview warn about them.

```sql
SELECT l.location_type AS type,
       l.value,
       count(DISTINCT r.asset_id) AS assets,
       string_agg(DISTINCT a.name, '; ') AS asset_names
FROM inventory_locationassetreference r
JOIN inventory_location l ON l.id = r.location_id
JOIN inventory_asset a ON a.id = r.asset_id
WHERE l.location_type IN ('ip', 'host')
  AND NOT (a.parent_id IS NOT NULL
           AND EXISTS (SELECT 1 FROM inventory_applicationidentifier ai WHERE ai.asset_id = a.id))
GROUP BY l.location_type, l.value
HAVING count(DISTINCT r.asset_id) > 1
ORDER BY assets DESC, l.value;
```

Applications are left out: they are reached through their server, so the host locations their findings carry do not
count. An empty result is what you want. For each row, keep the address on one asset: undo the bulk change that added
it, or remove it with a new one (`…_remove` fields in the API). Asset names that are an IP address or a host name
count as well; this query does not list them.

### 2.14 Applications on servers and how they are told apart

Purpose: *(new in 1.1.14)* every application with its server and its identifiers (port, host name or URL), as the
server's **Applications on this server** card lists them.

```sql
SELECT o.name AS organization,
       srv.name AS server,
       srv.end_of_life AS server_end_of_life,
       a.name AS application,
       ai.kind,
       ai.value
FROM inventory_applicationidentifier ai
JOIN inventory_asset a ON a.id = ai.asset_id
LEFT JOIN inventory_asset srv ON srv.id = a.parent_id
JOIN inventory_organization o ON o.id = a.organization_id
ORDER BY o.name, srv.name, a.name, ai.kind, ai.value;
```

A row whose `server` is empty is an application without a parent: uploads cannot route to it. Set its parent with a
bulk change (`parent_name`). Applications of one server with the same identifier cannot be told apart, and the
findings there stay on the server:

```sql
SELECT srv.name AS server,
       ai.kind,
       ai.value,
       string_agg(a.name, '; ' ORDER BY a.name) AS applications
FROM inventory_applicationidentifier ai
JOIN inventory_asset a ON a.id = ai.asset_id
JOIN inventory_asset srv ON srv.id = a.parent_id
GROUP BY srv.name, ai.kind, ai.value
HAVING count(DISTINCT a.id) > 1
ORDER BY srv.name, ai.kind, ai.value;
```

This compares the identifiers as written. Yaqiz also counts as the same a URL on the server's own address without a
path and the port of that URL; the bulk change review shows those too.

### 2.15 Assets per type

Purpose: *(new in 1.1.15)* how many assets each asset type has, and which types are not one of the standard types
(**Scope › Assets**, filter **Asset type**).

```sql
SELECT CASE WHEN a.asset_type = '' THEN '(no type)' ELSE a.asset_type END AS asset_type,
       a.asset_type IN ('server', 'endpoint', 'application', 'network_device', 'cloud_resource', 'container',
                        'repository') AS standard_type,
       count(*) AS assets
FROM inventory_asset a
GROUP BY a.asset_type
ORDER BY assets DESC, a.asset_type;
```

The standard types are stored in lowercase, as in the query; the pages show them as **Server**, **Endpoint**,
**Network device** and so on. The upgrade to 1.1.15 stored the common words for a standard type as that type
(`Workstation`, `laptop` and `PC` became `endpoint`, `host` and `VM` became `server`, `router` and `firewall` became
`network_device`), and Yaqiz does the same with every new value. A row with `standard_type` false is a custom type
(for example `service` or `component`), kept as written because its meaning is not clear; filters and charts treat it
like any other type. To give those assets a standard type, edit them or use a bulk change (`asset_type`).

### 2.16 Endpoints not seen in the last 30 days

Purpose: *(new in 1.1.15)* the endpoints that no upload or connector has reported for 30 days, or ever: the assets of
the filter **Not seen in last N days (or never)** (`not_seen_past_days=30`), and of the tile **Endpoints not seen in 30
days** of the starter dashboard **Endpoints**.

```sql
SELECT o.name AS organization,
       a.name AS endpoint,
       a.assigned_user,
       a.department,
       a.last_seen,
       current_date - a.last_seen::date AS days_since_seen
FROM inventory_asset a
JOIN inventory_organization o ON o.id = a.organization_id
WHERE a.asset_type = 'endpoint'
  AND (a.last_seen IS NULL OR a.last_seen < now() - interval '30 days')
ORDER BY a.last_seen NULLS LAST, o.name, a.name;
```

The longest unseen come first and the endpoints never seen last, as on the dashboard's table **Endpoints not seen in
30 days (longest first)**. An empty `last_seen` (**Never** on the pages) means that no upload or connector has
reported the endpoint and nobody has set the date. Every upload to an asset moves `last_seen` forward, and Microsoft
Defender for Endpoint and CrowdStrike Falcon Spotlight give the time they last saw the device. Yaqiz never removes an
endpoint that stops reporting: decide whether it was retired, and delete it or keep it.

### 2.17 Endpoints per department

Purpose: *(new in 1.1.15)* the endpoints of each department with their end-of-life count and open findings (the chart
**Endpoints by department** of the starter dashboard **Endpoints**, with the findings added).

```sql
SELECT CASE WHEN a.department = '' THEN '(no department)' ELSE a.department END AS department,
       count(DISTINCT a.id) AS endpoints,
       count(DISTINCT a.id) FILTER (WHERE a.end_of_life) AS end_of_life,
       count(f.id) FILTER (WHERE f.active AND NOT f.duplicate AND NOT f.false_p AND NOT f.out_of_scope
                                 AND NOT f.risk_accepted AND NOT f.is_mitigated) AS open_findings,
       count(f.id) FILTER (WHERE f.active AND NOT f.duplicate AND NOT f.false_p AND NOT f.out_of_scope
                                 AND NOT f.risk_accepted AND NOT f.is_mitigated
                                 AND f.severity IN ('Critical', 'High')) AS open_critical_high
FROM inventory_asset a
LEFT JOIN findings_finding f ON f.asset_id = a.id
WHERE a.asset_type = 'endpoint'
GROUP BY a.department
ORDER BY open_findings DESC, department;
```

Departments are grouped exactly as written: `Finance` and `finance` are two rows here and two bars on the chart. The
filter **Department (exactly)** (`department_exact`) ignores the letter case. Make the spelling the same in the source
of the endpoints, or with a bulk change (`department`).

### 2.18 Software per organization

Purpose: *(new in 1.1.15)* how much software each organization has in **Scope › Software**, and how much of it NVD
lists as affected.

```sql
SELECT o.name AS organization,
       count(*) AS software_items,
       count(*) FILTER (WHERE EXISTS (SELECT 1 FROM software_softwareinstallation i
                                      WHERE i.item_id = s.id)) AS installed,
       count(*) FILTER (WHERE s.cve_count > 0) AS affected,
       count(*) FILTER (WHERE s.kev_count > 0) AS known_exploited,
       count(*) FILTER (WHERE s.possible_count > 0) AS may_be_affected,
       count(*) FILTER (WHERE s.data_state = 'no_data') AS no_nvd_data,
       count(*) FILTER (WHERE s.data_state = '') AS not_checked_yet
FROM software_softwareitem s
JOIN inventory_organization o ON o.id = s.organization_id
GROUP BY o.name
ORDER BY o.name;
```

A software item is one product in one version of one organization; `installed` counts those installed on at least
one asset (the others are, for example, a list of licences). The other columns are the tiles of the software list:
`affected` has at least one CVE whose affected versions include its version, `known_exploited` at least one of them in
the KEV catalogue, `may_be_affected` a CVE of its product while its version is unknown. The counts on the item
(`cve_count`, `kev_count`, `possible_count`) are those of the last check: `not_checked_yet` waits for the next one.
These are the counts of a user who sees everything.

### 2.19 Software with CVEs, and the assets it is installed on

Purpose: *(new in 1.1.15)* the affected software, known exploited first, with the assets it is installed on (the list
**Scope › Software › All**, filter **Has CVEs**).

```sql
SELECT o.name AS organization,
       s.vendor,
       s.product,
       s.version,
       s.match_basis,
       s.cve_count AS cves,
       s.kev_count AS known_exploited,
       s.highest_severity,
       s.highest_cvss,
       count(i.id) AS assets,
       string_agg(a.name, ', ' ORDER BY a.name) AS asset_names
FROM software_softwareitem s
JOIN inventory_organization o ON o.id = s.organization_id
LEFT JOIN software_softwareinstallation i ON i.item_id = s.id
LEFT JOIN inventory_asset a ON a.id = i.asset_id
WHERE s.cve_count > 0
GROUP BY o.name, s.id
ORDER BY s.kev_count DESC, s.severity_rank DESC, s.highest_cvss DESC NULLS LAST, s.product;
```

The known exploited CVEs, one row per asset and CVE, which is what to fix first:

```sql
SELECT a.name AS asset,
       s.product,
       s.version,
       c.cve_id,
       c.severity,
       c.cvss_score,
       m.basis
FROM software_softwarematch m
JOIN advisories_nvdcve c ON c.id = m.cve_id
JOIN software_softwareitem s ON s.id = m.item_id
JOIN software_softwareinstallation i ON i.item_id = s.id
JOIN inventory_asset a ON a.id = i.asset_id
WHERE m.status = 'affected' AND m.known_exploited
ORDER BY a.name, c.cvss_score DESC NULLS LAST, c.cve_id;
```

`match_basis` and `basis` are `cpe` (the item has a CPE name) or `name` (matched by vendor and product name:
**By name**, to confirm; see 2.21). With **Create findings from software matches** on, each row of the second query
is also a finding (3.12).

### 2.20 Software without NVD data

Purpose: *(new in 1.1.15)* the software whose CVEs Yaqiz does not know, with the reason the item's page gives, and
the software not checked yet (the filter **Checked against NVD data** set to **No**).

```sql
SELECT o.name AS organization,
       s.vendor,
       s.product,
       s.version,
       s.cpe,
       CASE s.data_state WHEN '' THEN 'not checked yet' ELSE 'no NVD data' END AS state,
       s.checked_at,
       left(s.no_data_reason, 200) AS reason
FROM software_softwareitem s
JOIN inventory_organization o ON o.id = s.organization_id
WHERE s.data_state IN ('', 'no_data')
ORDER BY o.name, s.vendor, s.product, s.version;
```

`no NVD data` means that the list of CVEs is unknown, not empty: NVD could not be reached for the lookup, lookups are
switched off, or the NVD feed is missing or switched off; `reason` says which. Software that NVD knows and that has no
CVE is not listed. When most rows give the same reason, see
[5. Troubleshooting](05-troubleshooting.md#software-shows-no-nvd-data-instead-of-its-cves).

### 2.21 Software matched by name

Purpose: *(new in 1.1.15)* the software matched **By name**, with the NVD products its CVEs come from: check these
before you switch on findings from software (filter **Matched by** › **Name (to confirm)**).

```sql
SELECT o.name AS organization,
       s.vendor,
       s.product,
       s.version,
       count(m.id) FILTER (WHERE m.status = 'affected') AS affected_cves,
       count(m.id) FILTER (WHERE m.status = 'possible') AS possible_cves,
       string_agg(DISTINCT m.criteria, ', ') AS nvd_criteria
FROM software_softwareitem s
JOIN inventory_organization o ON o.id = s.organization_id
JOIN software_softwarematch m ON m.item_id = s.id AND m.basis = 'name'
GROUP BY o.name, s.id
ORDER BY affected_cves DESC, s.product;
```

`nvd_criteria` names the NVD products as CPE names (`cpe:2.3:a:rarlab:winrar:…`). When one is not the item's product,
the match is wrong: set the item's CPE name (the item's page offers CPE names from the NVD data as buttons, and the
form's **CPE name** field suggests them), and the software is matched by CPE from then on. A row with only
`possible_cves` is an item whose version Yaqiz cannot compare (for example `latest`): give it the installed version.

---

## 3. Findings

All queries in this section count open findings as defined in [Conventions](#conventions), unless they say otherwise.

### 3.1 Open findings by severity, per organization and per asset

Purpose: the open findings of each organization, by severity (the tiles of the organization page).

```sql
SELECT o.name AS organization,
       count(*) FILTER (WHERE f.severity = 'Critical') AS critical,
       count(*) FILTER (WHERE f.severity = 'High') AS high,
       count(*) FILTER (WHERE f.severity = 'Medium') AS medium,
       count(*) FILTER (WHERE f.severity = 'Low') AS low,
       count(*) FILTER (WHERE f.severity = 'Info') AS info,
       count(*) AS open_total
FROM findings_finding f
JOIN inventory_asset a ON a.id = f.asset_id
JOIN inventory_organization o ON o.id = a.organization_id
WHERE f.active AND NOT f.duplicate AND NOT f.false_p AND NOT f.out_of_scope
  AND NOT f.risk_accepted AND NOT f.is_mitigated
GROUP BY o.name
ORDER BY o.name;
```

With the example data of this reference the result looks like this:

```text
   organization    | critical | high | medium | low | info | open_total
-------------------+----------+------+--------+-----+------+------------
 Data Platform     |        4 |    9 |      6 |   0 |    0 |         19
 Internal IT       |        6 |    8 |      8 |   0 |    0 |         22
 Payments Platform |       11 |   22 |     22 |  10 |    2 |         67
 Retail            |       19 |   22 |     18 |   5 |    2 |         66
(4 rows)
```

The same per asset, with its grade and grade score:

```sql
SELECT o.name AS organization,
       a.name AS asset,
       a.grade,
       a.grade_numeric AS grade_score,
       count(*) FILTER (WHERE f.severity = 'Critical') AS critical,
       count(*) FILTER (WHERE f.severity = 'High') AS high,
       count(*) FILTER (WHERE f.severity = 'Medium') AS medium,
       count(*) FILTER (WHERE f.severity = 'Low') AS low,
       count(*) FILTER (WHERE f.severity = 'Info') AS info,
       count(f.id) AS open_total
FROM inventory_asset a
JOIN inventory_organization o ON o.id = a.organization_id
LEFT JOIN findings_finding f
       ON f.asset_id = a.id
      AND f.active AND NOT f.duplicate AND NOT f.false_p AND NOT f.out_of_scope
      AND NOT f.risk_accepted AND NOT f.is_mitigated
GROUP BY o.name, a.name, a.grade_numeric, a.grade
ORDER BY o.name, a.name;
```

These numbers must match **Findings › Open** filtered by organization or asset, for a user who sees
everything (a superuser). A user who sees fewer assets sees smaller numbers. An asset with `0` open findings is listed
too. `grade` (**A** to **F**) and its `grade_score` (`grade_numeric`, 0 to 100, shown when you point at the grade) are
recalculated after uploads and by the hourly job; they are empty for an asset that has never been scanned, which Yaqiz
shows as **Not graded** (—). *(1.1.30)* 1.1.29 showed the score as a health score, with score bands; 1.1.30 shows
the grade A to F again.

### 3.2 Findings per scanner

Purpose: open and all findings per scanner, that is the scanner (test type) of the scan the finding belongs to.

```sql
SELECT tt.name AS tool,
       tt.category AS tool_category,
       count(*) FILTER (WHERE f.active AND NOT f.duplicate AND NOT f.false_p AND NOT f.out_of_scope
                              AND NOT f.risk_accepted AND NOT f.is_mitigated) AS open_findings,
       count(*) FILTER (WHERE f.active AND NOT f.duplicate AND NOT f.false_p AND NOT f.out_of_scope
                              AND NOT f.risk_accepted AND NOT f.is_mitigated
                              AND f.severity IN ('Critical', 'High')) AS open_critical_high,
       count(*) FILTER (WHERE f.duplicate) AS duplicates,
       count(*) AS all_findings,
       count(DISTINCT f.asset_id) AS assets
FROM findings_finding f
JOIN inventory_test t ON t.id = f.test_id
JOIN inventory_testtype tt ON tt.id = t.test_type_id
GROUP BY tt.name, tt.category
ORDER BY open_findings DESC, tt.name;
```

The scanner is the one chosen at upload, or a connector's (`Trivy`, `Tenable (Nessus, Tenable.io, Tenable.sc)`,
`Generic findings file` …; *1.1.29*: before, `Trivy Scan`, `Nessus Scan`, `Generic Findings Import`, and one row per
report format). Many duplicates for one scanner usually mean that the same reports reach Yaqiz twice, for example by
upload and by a connector.

### 3.3 Open findings past their SLA

Purpose: open findings whose SLA date has passed, per asset with its manager (the **Past SLA** tiles and the Statistics
table "past SLA by asset").

```sql
SELECT o.name AS organization,
       a.name AS asset,
       u.username AS asset_manager,
       count(*) AS past_sla,
       count(*) FILTER (WHERE f.severity IN ('Critical', 'High')) AS past_sla_critical_high,
       max(current_date - f.sla_expiration_date) AS most_days_over
FROM findings_finding f
JOIN inventory_asset a ON a.id = f.asset_id
JOIN inventory_organization o ON o.id = a.organization_id
LEFT JOIN core_user u ON u.id = a.asset_manager_id
WHERE f.active AND NOT f.duplicate AND NOT f.false_p AND NOT f.out_of_scope
  AND NOT f.risk_accepted AND NOT f.is_mitigated
  AND f.sla_expiration_date < current_date
GROUP BY o.name, a.name, u.username
ORDER BY past_sla DESC, o.name, a.name;
```

The findings themselves, most overdue first:

```sql
SELECT f.id,
       a.name AS asset,
       f.severity,
       left(f.title, 80) AS title,
       f.sla_expiration_date,
       current_date - f.sla_expiration_date AS days_over,
       au.username AS assignee
FROM findings_finding f
JOIN inventory_asset a ON a.id = f.asset_id
LEFT JOIN core_user au ON au.id = f.assignee_id
WHERE f.active AND NOT f.duplicate AND NOT f.false_p AND NOT f.out_of_scope
  AND NOT f.risk_accepted AND NOT f.is_mitigated
  AND f.sla_expiration_date < current_date
ORDER BY days_over DESC, f.id
LIMIT 50;
```

A finding is past its SLA from the day after its SLA date. Open findings without an SLA date (an SLA configuration
that does not enforce that severity) never count. `f.id` is the number in the finding's address (`/findings/<id>`).

### 3.4 Known exploited and open

Purpose: open findings whose vulnerability is in the CISA KEV catalog (**Known exploited**).

```sql
SELECT f.id,
       o.name AS organization,
       a.name AS asset,
       f.severity,
       f.risk,
       left(f.title, 70) AS title,
       (SELECT string_agg(v.vuln_id, ', ' ORDER BY v.vuln_id)
          FROM findings_finding_vulnerabilities fv
          JOIN findings_vulnerability v ON v.id = fv.vulnerability_id
         WHERE fv.finding_id = f.id) AS vulnerability_ids,
       f.kev_due_date,
       f.ransomware_used,
       round(f.epss_score::numeric, 3) AS epss
FROM findings_finding f
JOIN inventory_asset a ON a.id = f.asset_id
JOIN inventory_organization o ON o.id = a.organization_id
WHERE f.known_exploited
  AND f.active AND NOT f.duplicate AND NOT f.false_p AND NOT f.out_of_scope
  AND NOT f.risk_accepted AND NOT f.is_mitigated
ORDER BY f.kev_due_date NULLS LAST, o.name, a.name, f.id;
```

`known_exploited` is copied onto each finding from its CVE when the CISA KEV feed is loaded (daily, or with
`manage.py enrich`). If this list is empty while you expect entries, check `kev` in
`SELECT feeds FROM core_operationsstate;` (time and result of the last EPSS and KEV refresh) and
**Settings › System status**.

### 3.5 Aging of open findings

Purpose: open findings per age bucket and severity (the Statistics "open by age" chart). The age is counted from the
finding's date (when it was found). *(1.1.14)* This is the default aging methodology (section 3.11) with the default age
ranges; with other settings, Yaqiz counts by those, and the **Aging** page of Statistics shows the result.

```sql
SELECT CASE
         WHEN current_date - f.date <= 30 THEN '0-30 days'
         WHEN current_date - f.date <= 60 THEN '31-60 days'
         WHEN current_date - f.date <= 90 THEN '61-90 days'
         WHEN current_date - f.date <= 180 THEN '91-180 days'
         WHEN current_date - f.date <= 365 THEN '181-365 days'
         ELSE 'Over 365 days'
       END AS age,
       count(*) FILTER (WHERE f.severity = 'Critical') AS critical,
       count(*) FILTER (WHERE f.severity = 'High') AS high,
       count(*) FILTER (WHERE f.severity = 'Medium') AS medium,
       count(*) FILTER (WHERE f.severity = 'Low') AS low,
       count(*) FILTER (WHERE f.severity = 'Info') AS info,
       count(*) AS open_total
FROM findings_finding f
WHERE f.active AND NOT f.duplicate AND NOT f.false_p AND NOT f.out_of_scope
  AND NOT f.risk_accepted AND NOT f.is_mitigated
GROUP BY 1
ORDER BY min(current_date - f.date);
```

Buckets without findings are not listed. A large "Over 365 days" bucket is old backlog, or findings whose date was
taken from an old scan report.

*(new in 1.1.14)* The open findings past the default aging threshold of their severity (the **Aged findings** of
**Statistics › Aging** and the findings filter `aged=true`; Info findings never age):

```sql
SELECT f.severity,
       count(*) AS open_findings,
       count(*) FILTER (WHERE current_date - f.date > CASE f.severity WHEN 'Critical' THEN 30 WHEN 'High' THEN 60
                                                                      WHEN 'Medium' THEN 90 WHEN 'Low' THEN 180 END) AS aged
FROM findings_finding f
WHERE f.active AND NOT f.duplicate AND NOT f.false_p AND NOT f.out_of_scope
  AND NOT f.risk_accepted AND NOT f.is_mitigated
GROUP BY f.severity
ORDER BY min(f.numerical_severity);
```

With other **Aged after** days (section 3.11), put those in the `CASE`.

### 3.6 Duplicates

Purpose: findings marked as duplicates, grouped by the original they duplicate (**Duplicate cluster** on a finding).

```sql
SELECT orig.id AS original_id,
       oa.name AS original_asset,
       left(orig.title, 70) AS title,
       CASE WHEN orig.active AND NOT orig.duplicate AND NOT orig.false_p AND NOT orig.out_of_scope
                 AND NOT orig.risk_accepted AND NOT orig.is_mitigated
            THEN 'open' ELSE 'closed' END AS original_status,
       count(d.id) AS duplicates,
       string_agg(DISTINCT da.name, ', ') AS duplicate_assets
FROM findings_finding d
JOIN findings_finding orig ON orig.id = d.duplicate_finding_id
JOIN inventory_asset oa ON oa.id = orig.asset_id
JOIN inventory_asset da ON da.id = d.asset_id
WHERE d.duplicate
GROUP BY orig.id, oa.name, orig.title, original_status
ORDER BY duplicates DESC, orig.id;
```

And the overall picture, with duplicates whose original no longer exists:

```sql
SELECT count(*) FILTER (WHERE duplicate) AS duplicates,
       count(*) FILTER (WHERE duplicate AND duplicate_finding_id IS NULL) AS duplicates_without_original,
       count(*) FILTER (WHERE NOT duplicate AND duplicate_finding_id IS NOT NULL) AS pointer_without_flag
FROM findings_finding;
```

Duplicates are never open. When an original is deleted (alone, or with its scan, assessment or asset), the oldest of
its duplicates becomes the original, with the note "The original finding #… was deleted: this finding is now the
original", and the others become its duplicates. The last two columns should be `0`. The upgrade to 1.1.12 repaired
the duplicates that earlier versions left without an original; each new original got a note "… (repaired by the upgrade
to 1.1.12)". With **Prune old duplicates** on (**Settings › System settings**, **Deduplication**), the hourly job
deletes the duplicates of an original beyond **Keep at most**.

### 3.7 Fixed in the last 30 days

Purpose: findings fixed in the last 30 days, per organization and asset, and how many were fixed within their SLA.

```sql
SELECT o.name AS organization,
       a.name AS asset,
       count(*) AS mitigated,
       count(*) FILTER (WHERE f.mitigated_within_sla) AS within_sla,
       count(*) FILTER (WHERE f.mitigated_within_sla = false) AS after_sla,
       max(f.mitigated) AS last_mitigated
FROM findings_finding f
JOIN inventory_asset a ON a.id = f.asset_id
JOIN inventory_organization o ON o.id = a.organization_id
WHERE f.is_mitigated AND NOT f.false_p AND NOT f.out_of_scope
  AND f.mitigated >= now() - interval '30 days'
GROUP BY o.name, a.name
ORDER BY mitigated DESC, o.name, a.name;
```

False positives and out-of-scope findings are left out, as on the **Fixed** list and in Statistics. Findings closed by a
scan update ("closed" in the upload history) and by hand are both counted. `mitigated_within_sla` is `true` when the
finding was fixed on or before its SLA date; it is empty for findings without an SLA date and for false positives and
out-of-scope findings. Yaqiz recomputes it when the SLA date changes; the upgrade to 1.1.12 recomputed it for existing
findings.

### 3.8 Open findings without an assignee

Purpose: how many open findings have nobody assigned, per asset, and how many of them are Critical or High.

```sql
SELECT o.name AS organization,
       a.name AS asset,
       count(*) AS open_unassigned,
       count(*) FILTER (WHERE f.severity IN ('Critical', 'High')) AS critical_high,
       count(*) FILTER (WHERE f.risk = 'urgent') AS urgent_risk,
       count(*) FILTER (WHERE f.owner_group_id IS NOT NULL) AS with_owner_team
FROM findings_finding f
JOIN inventory_asset a ON a.id = f.asset_id
JOIN inventory_organization o ON o.id = a.organization_id
WHERE f.assignee_id IS NULL
  AND f.active AND NOT f.duplicate AND NOT f.false_p AND NOT f.out_of_scope
  AND NOT f.risk_accepted AND NOT f.is_mitigated
GROUP BY o.name, a.name
ORDER BY critical_high DESC, open_unassigned DESC, o.name, a.name;
```

`with_owner_team` counts unassigned findings that still have an **Owner team** (a group). Accepting a risk removes the
assignee, so risk-accepted findings would show up here if they counted as open; they do not.

### 3.9 Findings per category and end of life

Purpose: what the findings are about (**Category**) and how many concern end-of-life software (**End of life
(EOS/EOL)**).

```sql
SELECT f.category,
       f.end_of_life,
       count(*) FILTER (WHERE f.active AND NOT f.duplicate AND NOT f.false_p AND NOT f.out_of_scope
                              AND NOT f.risk_accepted AND NOT f.is_mitigated) AS open_findings,
       count(*) AS all_findings,
       count(*) FILTER (WHERE f.category_manual) AS category_set_by_hand
FROM findings_finding f
GROUP BY f.category, f.end_of_life
ORDER BY f.category, f.end_of_life;
```

The categories are `windows_os`, `unix_os`, `application`, `web`, `database`, `network`, `tls_config` and `other`
(**Windows OS**, **Unix / Linux OS**, **Application**, **Web (servers, CMS, web apps)**, **Database**,
**Network / hardware**, **TLS & configuration**, **Other**), and since 1.1.24 `software` (**Software**: installed
programs, which were `application` before). Yaqiz works the category out from the title, library, description and
scanner on every save, unless it was set by hand (`category_set_by_hand`). Up to 1.1.23 `end_of_life` is always worked
out from the title; since 1.1.24 it can be set by hand too, and the column `end_of_life_manual` is then true.

### 3.10 Open findings on end-of-life servers

Purpose: *(new in 1.1.13; applications added in 1.1.14)* every open finding on the servers that are end of life, and on
the applications running on them, per asset: what the server still exposes besides its unsupported operating system.
These are the findings of the findings filter `asset_end_of_life=true` and of **Statistics › EOS / EOL › On
end-of-life servers**.

```sql
SELECT o.name AS organization,
       a.name AS asset,
       p.name AS runs_on,
       coalesce(nullif(a.operating_system, ''), p.operating_system) AS operating_system,
       coalesce(a.end_of_support_date, p.end_of_support_date) AS end_of_support_date,
       count(*) FILTER (WHERE f.severity = 'Critical') AS critical,
       count(*) FILTER (WHERE f.severity = 'High') AS high,
       count(*) AS open_findings,
       count(*) FILTER (WHERE f.end_of_life) AS about_end_of_life
FROM inventory_asset a
JOIN inventory_organization o ON o.id = a.organization_id
LEFT JOIN inventory_asset p ON p.id = a.parent_id
JOIN findings_finding f ON f.asset_id = a.id
WHERE (a.end_of_life OR p.end_of_life)
  AND f.active AND NOT f.duplicate AND NOT f.false_p AND NOT f.out_of_scope
  AND NOT f.risk_accepted AND NOT f.is_mitigated
GROUP BY a.id, o.name, p.name, p.operating_system, p.end_of_support_date
ORDER BY open_findings DESC, o.name, a.name;
```

`runs_on` names the end-of-life server of an application (empty for the server itself). `about_end_of_life` counts the
findings flagged **End of life (EOS/EOL)** (`f.end_of_life`): the "Unsupported operating system" finding and scanner
findings about end-of-life software, which the findings filter `end_of_life` keeps. The sum of `open_findings` is the
count of the starter tile **Open findings on end-of-life servers**.

The "Unsupported operating system" finding of each server and its state. Yaqiz creates it under the scanner
`Yaqiz end-of-life check`, in an assessment of that name, with `unique_id_from_tool` `eos:<entry>`:

```sql
SELECT o.name AS organization,
       a.name AS asset,
       a.end_of_life AS asset_end_of_life,
       f.id AS finding,
       left(f.title, 80) AS title,
       f.severity,
       CASE WHEN f.duplicate THEN 'duplicate of #' || f.duplicate_finding_id
            WHEN f.risk_accepted THEN 'risk accepted'
            WHEN f.false_p THEN 'false positive'
            WHEN f.out_of_scope THEN 'out of scope'
            WHEN f.is_mitigated THEN 'closed'
            WHEN f.active THEN 'open'
            ELSE 'inactive' END AS state
FROM findings_finding f
JOIN inventory_test t ON t.id = f.test_id
JOIN inventory_testtype tt ON tt.id = t.test_type_id
JOIN inventory_asset a ON a.id = f.asset_id
JOIN inventory_organization o ON o.id = a.organization_id
WHERE tt.name = 'Yaqiz end-of-life check'
ORDER BY o.name, a.name, f.id;
```

An end-of-life server normally has one `open` row, or a `duplicate of #…` row when a scanner reports the same
end-of-life operating system (the scanner's finding then counts), or `risk accepted` (for example for paid extended
security updates). A `closed` row for the entry the server still matches is reopened by the next recomputation (a
server upgraded to another end-of-life version gets a new row instead). An `open` row on a server that is no longer end
of life is closed by it: if that does not happen, see
[5. Troubleshooting](05-troubleshooting.md#numbers-that-look-wrong).

### 3.11 The aging methodology

Purpose: *(new in 1.1.14)* how Yaqiz counts the age of findings (**Settings › Risk & matching › Vulnerability aging**).

```sql
SELECT age_start,
       include_risk_accepted,
       age_ranges,
       aged_after_critical, aged_after_high, aged_after_medium, aged_after_low, aged_after_info,
       updated
FROM findings_agingmethodology;
```

No row means that nobody has saved the settings yet: the defaults apply (`discovered`, risk-accepted findings not
included, ranges `[30, 60, 90, 180, 365]`, aged after 30, 60, 90 and 180 days, Info never). `age_start` is `discovered`
(the finding's `date`), `imported` (**First uploaded to Yaqiz**: the day of `created`), `published` (`publish_date`,
else `date`) or `sla_start` (`sla_start_date`, else `date`). An empty `aged_after_…` means never. Who changed it, and
when, is in the audit log (section 11, `model_name` `agingmethodology`).

### 3.12 Findings from the software check

Purpose: *(new in 1.1.15)* the findings that the software inventory made, with their state. They exist only while,
or after, **Create findings from software matches** was on (**Settings › Risk & matching › Software check**). Yaqiz
creates them under the scanner `Yaqiz software check`, in an assessment of that name and the scan **Installed
software**, with `unique_id_from_tool` `sw:<CVE>` and the software as the library:

```sql
SELECT o.name AS organization,
       a.name AS asset,
       f.id AS finding,
       f.vuln_id_from_tool AS cve,
       f.component_name AS software,
       f.component_version AS version,
       f.severity,
       CASE WHEN f.duplicate THEN 'duplicate of #' || f.duplicate_finding_id
            WHEN f.risk_accepted THEN 'risk accepted'
            WHEN f.false_p THEN 'false positive'
            WHEN f.out_of_scope THEN 'out of scope'
            WHEN f.is_mitigated THEN 'closed'
            WHEN f.active THEN 'open'
            ELSE 'inactive' END AS state,
       f.mitigated
FROM findings_finding f
JOIN inventory_test t ON t.id = f.test_id
JOIN inventory_testtype tt ON tt.id = t.test_type_id
JOIN inventory_asset a ON a.id = f.asset_id
JOIN inventory_organization o ON o.id = a.organization_id
WHERE tt.name = 'Yaqiz software check'
ORDER BY o.name, a.name, f.vuln_id_from_tool;
```

Per state, as totals:

```sql
SELECT CASE WHEN f.duplicate THEN 'duplicate'
            WHEN f.risk_accepted THEN 'risk accepted'
            WHEN f.false_p OR f.out_of_scope THEN 'false positive or out of scope'
            WHEN f.is_mitigated THEN 'closed'
            WHEN f.active THEN 'open'
            ELSE 'inactive' END AS state,
       count(*) AS findings,
       count(DISTINCT f.asset_id) AS assets
FROM findings_finding f
JOIN inventory_test t ON t.id = f.test_id
JOIN inventory_testtype tt ON tt.id = t.test_type_id
WHERE tt.name = 'Yaqiz software check'
GROUP BY 1
ORDER BY 1;
```

With the setting on, an asset has one `open` finding per CVE that affects software installed on it, or a
`duplicate of #…` row when a scanner reports the same CVE on the same asset (the
scanner's finding then counts). `closed` findings were closed by the check: the software was upgraded or removed, NVD
no longer lists the CVE for that version, or the setting was switched off; the note on the finding says which. A
risk-accepted, false positive or out-of-scope finding is never changed by the check. An `open` row whose software is
no longer affected is closed at the asset's next check: **Check now** on the software page, or
`manage.py check_software` ([1. Server commands](01-server-commands.md), section 3).

### 3.13 Retests

Purpose: *(new in 2.1.0)* the findings that wait for a retest, who should do it and since when (**Awaiting retest** on
the finding page).

```sql
SELECT r.id,
       a.name AS asset,
       f.id AS finding,
       left(f.title, 70) AS title,
       f.severity,
       tu.username AS tester,
       ru.username AS requested_by,
       r.requested_at,
       current_date - r.requested_at::date AS days_waiting
FROM findings_findingretest r
JOIN findings_finding f ON f.id = r.finding_id
JOIN inventory_asset a ON a.id = f.asset_id
LEFT JOIN core_user tu ON tu.id = r.assigned_to_id
LEFT JOIN core_user ru ON ru.id = r.requested_by_id
WHERE r.state = 'requested'
ORDER BY r.requested_at;
```

All retests, by outcome:

```sql
SELECT r.state,
       count(*) AS retests,
       count(DISTINCT r.finding_id) AS findings,
       max(coalesce(r.completed_at, r.requested_at)) AS latest
FROM findings_findingretest r
GROUP BY r.state
ORDER BY r.state;
```

`state` is `requested` (waiting), `passed`, `failed` or `cancelled`. A finding has at most one waiting retest: a new
request cancels the one before. A passed retest closed the finding as fixed; a failed one left it open. An empty
`tester` means that the person's account was deleted: request the retest again. `retest_state` of `findings_finding`
holds the state of the finding's last retest.

### 3.14 Reachability and the score breakdown

Purpose: *(new in 2.2.0)* how many findings have a known reachability, which raises or lowers their priority, and how
many have not been scored since the upgrade.

```sql
SELECT f.reachability,
       count(*) FILTER (WHERE f.active AND NOT f.duplicate AND NOT f.false_p AND NOT f.out_of_scope
                              AND NOT f.risk_accepted AND NOT f.is_mitigated) AS open_findings,
       count(*) AS all_findings,
       count(*) FILTER (WHERE f.score_factors = '{}') AS without_breakdown
FROM findings_finding f
GROUP BY f.reachability
ORDER BY f.reachability;
```

How the priority of one finding was reached (here the finding 57):

```sql
SELECT f.id,
       left(f.title, 70) AS title,
       f.priority,
       f.risk_score,
       f.risk,
       f.reachability,
       jsonb_pretty(f.score_factors) AS score_factors
FROM findings_finding f
WHERE f.id = 57;
```

`reachability` is `reachable_runtime`, `reachable_static`, `potentially_reachable`, `unreachable` or `unknown`. Since
2.2.0 the upload that creates a finding fills it in; before, uploads left `unknown`. `score_factors` is the breakdown of
the last scoring, with the fields of `GET /api/v3/findings/{id}/explain/`
([API queries](03-api-queries.md#how-a-findings-score-was-reached-new-in-220)). It is `{}` for a finding not scored
since 2.2.0: **Recalculate** under **Settings › Risk & matching › Risk models** fills it. *(new in 2.2.2)* While a
control is in place, `priority`, `risk_score` and `risk` are the lower values, and `control` in the breakdown holds the
values without it ([Controls](../findings/09-controls.md)); otherwise it is `null`.

### 3.15 SLA alerts

Purpose: *(changed in 2.2.0)* whether SLA alerts are sent, on which days, and which step the open findings have reached.

```sql
SELECT enable_notify_sla_breach AS notify_on_sla_breach,
       sla_escalation_days
FROM core_systemsettings;
```

```sql
SELECT f.sla_notified_stage,
       count(*) AS open_findings,
       count(*) FILTER (WHERE f.sla_expiration_date < current_date) AS past_sla,
       min(f.sla_expiration_date) AS earliest_sla_date,
       max(f.sla_expiration_date) AS latest_sla_date
FROM findings_finding f
WHERE f.active AND NOT f.duplicate AND NOT f.false_p AND NOT f.out_of_scope
  AND NOT f.risk_accepted AND NOT f.is_mitigated
  AND f.sla_expiration_date IS NOT NULL
GROUP BY f.sla_notified_stage
ORDER BY f.sla_notified_stage;
```

`notify_on_sla_breach` is **Notify on SLA breach** (**Settings › System settings › SLA & grading**). An empty
`sla_escalation_days` means 14, 7 and 1 days before the SLA date. `sla_notified_stage` is the last alert sent for a
finding: `0` none, then one number per step (with 14, 7 and 1: `1` is 14 days, `2` is 7 days, `3` is 1 day) and one
more, here `4`, when the SLA date has passed. While the setting has never been on, every row is `0`. When it is on and
findings past their SLA stay at `0`, the hourly check does not run: see **Settings › System status**, **Background
jobs**.

---

<a name="4-imports"></a>

## 4. Uploads

Every scan upload, scan update, upload through the API and connector sync that completes is recorded in the upload
history (`inventory_testimport`; the **Upload history** tab of a scan's page). An upload that fails is
rolled back completely and leaves no row: look for it in the logs
(see [What is not in the database](#what-is-not-in-the-database)).

### 4.1 Last upload per scanner and asset

Purpose: when each scanner last delivered results for each asset, and what that upload changed.

```sql
SELECT * FROM (
SELECT DISTINCT ON (a.id, tt.id)
       o.name AS organization,
       a.name AS asset,
       tt.name AS tool,
       ti.created AS last_import,
       ti.import_type,
       u.username AS imported_by,
       ti.created_count AS created,
       ti.closed_count AS closed,
       ti.reactivated_count AS reactivated,
       ti.untouched_count AS untouched
FROM inventory_testimport ti
JOIN inventory_test t ON t.id = ti.test_id
JOIN inventory_testtype tt ON tt.id = t.test_type_id
JOIN inventory_engagement e ON e.id = t.engagement_id
JOIN inventory_asset a ON a.id = e.asset_id
JOIN inventory_organization o ON o.id = a.organization_id
LEFT JOIN core_user u ON u.id = ti.created_by_id
ORDER BY a.id, tt.id, ti.created DESC
) last_imports
ORDER BY organization, asset, tool;
```

A scanner that stopped reporting for an asset shows an old `last_import`. `imported_by` is the account that uploaded,
the service user of a pipeline, or the user who ran a connector sync by hand; it is empty for scheduled syncs.

### 4.2 Uploads in the last 7 days

Purpose: every scan upload and scan update of the last 7 days with what it created and closed. `import_type` is
`import` for an upload and `reimport` for an update (**Update scan**).

```sql
SELECT ti.created,
       ti.import_type,
       a.name AS asset,
       tt.name AS tool,
       e.name AS engagement,
       ti.file_name,
       u.username AS imported_by,
       ti.created_count AS created,
       ti.closed_count AS closed,
       ti.reactivated_count AS reactivated,
       ti.untouched_count AS untouched,
       ti.duplicate_count AS duplicates,
       round(ti.duration_ms / 1000.0, 1) AS seconds
FROM inventory_testimport ti
JOIN inventory_test t ON t.id = ti.test_id
JOIN inventory_testtype tt ON tt.id = t.test_type_id
JOIN inventory_engagement e ON e.id = t.engagement_id
JOIN inventory_asset a ON a.id = e.asset_id
LEFT JOIN core_user u ON u.id = ti.created_by_id
WHERE ti.created >= now() - interval '7 days'
ORDER BY ti.created DESC;
```

Per day, as totals:

```sql
SELECT ti.created::date AS day,
       count(*) AS imports,
       count(*) FILTER (WHERE ti.import_type = 'reimport') AS reimports,
       sum(ti.created_count) AS created,
       sum(ti.closed_count) AS closed,
       sum(ti.reactivated_count) AS reactivated
FROM inventory_testimport ti
WHERE ti.created >= now() - interval '7 days'
GROUP BY 1
ORDER BY 1 DESC;
```

`created` counts new findings, including those then marked as duplicates (`duplicates`). A scan update that closes many
findings at once usually received a partial report: the findings come back (`reactivated`) at the next complete
report. The details per finding are in `inventory_testimportfindingaction` (`action` = `created`, `closed`,
`reactivated`, `untouched`).

### 4.3 Scans with no findings

Purpose: scans that never had a finding: empty reports, or reports that the parser could not read.

```sql
SELECT o.name AS organization,
       a.name AS asset,
       e.name AS engagement,
       t.id AS test_id,
       tt.name AS tool,
       t.created,
       (SELECT count(*) FROM inventory_testimport ti WHERE ti.test_id = t.id) AS imports
FROM inventory_test t
JOIN inventory_testtype tt ON tt.id = t.test_type_id
JOIN inventory_engagement e ON e.id = t.engagement_id
JOIN inventory_asset a ON a.id = e.asset_id
JOIN inventory_organization o ON o.id = a.organization_id
WHERE NOT EXISTS (SELECT 1 FROM findings_finding f WHERE f.test_id = t.id)
ORDER BY t.created DESC;
```

A clean scan is a good result. Repeated empty scans from a scanner that normally finds something point to a wrong
**Scan type** or a report in another format. A scan whose findings were all fixed still has its (closed) findings and
is not listed.

### 4.4 Background uploads

Background upload jobs are not stored in the database: a queued or running job lives in the queue (Valkey) and the
worker; see section 6 of [1. Server commands](01-server-commands.md) (`celery -A yaqiz inspect active`, `llen celery`).
When a background upload finishes or fails, Yaqiz sends an in-app alert to the person who started it, which is stored:

Purpose: the outcome of background uploads of the last 7 days, from those alerts.

```sql
SELECT al.created,
       u.username AS requested_by,
       al.title,
       left(al.description, 200) AS details,
       al.read
FROM core_alert al
JOIN core_user u ON u.id = al.user_id
WHERE (al.title LIKE 'Background scan %' OR al.title LIKE 'Upload finished:%'
       OR al.title LIKE 'Background import%' OR al.title LIKE 'Import finished:%')
  AND al.created >= now() - interval '7 days'
ORDER BY al.created DESC;
```

"Background scan upload failed" and "Background scan update failed" alerts carry the reason in `details`. A completed
background upload also appears in 4.2. *(1.1.29)* The titles were "Background import finished", "Background import
failed" and "Import finished:" before 1.1.29; the query finds both, as older alerts keep their titles. An upload that is
queued but never produces an alert is still in the queue, or was lost when the worker restarted:
`docker compose logs --since 2h worker`.

### 4.5 Background checks of matches

Purpose: *(new in 1.1.14)* the **Check matches** of **Many assets** reports that the worker checks in the background
(reports larger than `YQ_SYNC_IMPORT_MB`), and their state.

```sql
SELECT c.id,
       c.status,
       u.username AS started_by,
       c.scan_type,
       c.file_name,
       c.file_size,
       c.created,
       c.started,
       c.finished,
       left(c.error, 200) AS error
FROM ingest_importcheck c
JOIN core_user u ON u.id = c.user_id
ORDER BY c.created DESC
LIMIT 20;
```

`status` is `queued`, `running`, `done` or `failed`. A check stays `queued` while the worker has not taken it (section 6
of [1. Server commands](01-server-commands.md)). The web page removes a check once it has shown its preview, or when the
person leaves the page, so few rows remain; rows older than a day are removed when a new check starts. The preview
itself is in the column `result` (JSON): leave it out of the query, it can be large.

### 4.6 Software uploads

Purpose: *(new in 1.1.15)* the software lists uploaded on **Scope › Software › Uploads**, their review and what
applying them changed. They are not scan uploads and are not in 4.1 or 4.2.

```sql
SELECT up.id,
       up.name,
       up.file_name,
       up.source,
       up.status,
       cu.username AS uploaded_by,
       up.created_at,
       au.username AS applied_by,
       up.applied_at,
       up.inverse_of_id AS undoes_upload,
       up.summary->>'rows' AS rows,
       up.summary->>'items_created' AS created,
       up.summary->>'items_updated' AS updated,
       up.summary->>'items_deleted' AS deleted,
       up.summary->>'unmatched_hosts' AS unmatched_hosts,
       up.summary->>'errors' AS errors
FROM software_softwareupload up
LEFT JOIN core_user cu ON cu.id = up.created_by_id
LEFT JOIN core_user au ON au.id = up.applied_by_id
ORDER BY up.created_at DESC
LIMIT 20;
```

`status` is `draft` (reviewed, not applied yet), `applied` or `discarded`; `source` is `file`, or `undo` for the undo of
the upload in `undoes_upload`. A draft changes nothing until someone applies it. `unmatched_hosts` counts the values of
`installed_on` that match no asset the uploader can see, or several assets: those installations were not added. The rows
of the file and the review are in the columns `rows` and `preview` (JSON): leave them out of the query, they can be
large.

---

## 5. Users and access

### 5.1 Users, last sign-in and status

Purpose: every account with its type, sign-in source, **Global role**, two-step verification and last sign-in
(**Settings › Users**).

```sql
SELECT u.username,
       u.is_active AS active,
       u.is_superuser AS superuser,
       u.is_service_user AS service_user,
       u.auth_source AS sign_in,
       r.name AS global_role,
       u.mfa_enabled AS two_step,
       u.last_login,
       current_date - u.last_login::date AS days_since_sign_in,
       u.date_joined::date AS created
FROM core_user u
LEFT JOIN core_role r ON r.id = u.global_role_id
ORDER BY u.is_active DESC, u.is_superuser DESC, u.username;
```

`last_login` is the last successful sign-in to the web interface; API tokens do not change it (see 5.6). `sign_in` is
`local` (password), `ldap`, or `oidc` or *(2.1.0)* `saml` (single sign-on). Deactivated users (`active` false) cannot
sign in, their tokens stop working, and they keep their history. The summary:

```sql
SELECT count(*) FILTER (WHERE is_active) AS active,
       count(*) FILTER (WHERE NOT is_active) AS deactivated,
       count(*) FILTER (WHERE is_active AND is_superuser) AS active_superusers,
       count(*) FILTER (WHERE is_active AND is_service_user) AS active_service_users,
       count(*) FILTER (WHERE is_active AND NOT is_service_user AND last_login IS NULL) AS never_signed_in,
       count(*) FILTER (WHERE is_active AND NOT is_service_user
                        AND last_login < now() - interval '90 days') AS not_signed_in_90_days
FROM core_user;
```

Service users are not counted against the license's user limit.

### 5.2 Two-step verification

Purpose: who has two-step verification on, and who would have to set it up under the current settings.

```sql
SELECT enforce_mfa AS required_for_everyone,
       enforce_mfa_admins AS required_for_administrators,
       allow_local_login AS password_sign_in_allowed
FROM core_systemsettings;
```

```sql
SELECT u.username,
       u.auth_source AS sign_in,
       u.is_superuser AS superuser,
       r.name AS global_role,
       u.mfa_enabled AS two_step
FROM core_user u
LEFT JOIN core_role r ON r.id = u.global_role_id
WHERE u.is_active AND NOT u.is_service_user
ORDER BY u.mfa_enabled, u.is_superuser DESC, u.username;
```

The first query shows **Require two-step verification**, **Require two-step verification for administrators** and
**Allow password sign-in** of **Settings › System settings**. Single sign-on users (`oidc`, `saml`) use their identity
provider's verification and service users need none. Administrators are superusers and users whose global role (their
own or a group's) manages users, roles or system settings. Someone who lost the authenticator is helped with
**Reset MFA** or `manage.py reset_mfa <username>`.

### 5.3 Group members

Purpose: the members of each group with their **Role in group** and the group's **Global role**
(**Settings › Groups**).

```sql
SELECT g.name AS group_name,
       gr.name AS group_global_role,
       u.username,
       u.is_active AS active,
       mr.name AS role_in_group
FROM core_usergroup g
LEFT JOIN core_role gr ON gr.id = g.global_role_id
LEFT JOIN core_usergroupmember gm ON gm.group_id = g.id
LEFT JOIN core_user u ON u.id = gm.user_id
LEFT JOIN core_role mr ON mr.id = gm.role_id
ORDER BY g.name, u.username;
```

A group without members shows one row with an empty `username`. The **Role in group** only says who manages the group
(Owner); what members may do on organizations and assets comes from the group's memberships (5.4) and global role.

### 5.4 Who has which role on which organization and asset

Purpose: every membership, for users and groups, on organizations and assets.

```sql
SELECT 'organization' AS scope,
       o.name AS organization,
       '' AS asset,
       CASE WHEN m.user_id IS NOT NULL THEN 'user' ELSE 'group' END AS member_type,
       coalesce(u.username, g.name) AS member,
       r.name AS role
FROM inventory_organizationmember m
JOIN inventory_organization o ON o.id = m.organization_id
JOIN core_role r ON r.id = m.role_id
LEFT JOIN core_user u ON u.id = m.user_id
LEFT JOIN core_usergroup g ON g.id = m.group_id
UNION ALL
SELECT 'asset',
       o.name,
       a.name,
       CASE WHEN m.user_id IS NOT NULL THEN 'user' ELSE 'group' END,
       coalesce(u.username, g.name),
       r.name
FROM inventory_assetmember m
JOIN inventory_asset a ON a.id = m.asset_id
JOIN inventory_organization o ON o.id = a.organization_id
JOIN core_role r ON r.id = m.role_id
LEFT JOIN core_user u ON u.id = m.user_id
LEFT JOIN core_usergroup g ON g.id = m.group_id
ORDER BY 2, 3, 1, 4, 5;
```

A user's permissions on an asset are the union of their superuser status, their global role and their groups' global
roles, the roles on the asset's organization and the roles on the asset itself, directly or through a group. The
user's page in Yaqiz shows the result as **Effective permissions**. For one person, add
`WHERE coalesce(u.username, g.name) = 'maria.lopez'` to both halves, and check their groups in 5.3. The roles
themselves and their permissions are listed with `SELECT name, is_system, permissions FROM core_role ORDER BY id;`.
*(2.0.0)* The built-in roles (`is_system` true) are `Viewer`, `Uploader`, `Analyst`, `Maintainer` and `Owner`
(`Reader`, `API_Importer` and `Writer` before 2.0.0). `permissions` holds the codes as 1.x named them
(`engagement.view`, `import.scan` …); `/api/v3/` shows them as `assessment.view`, `upload.scan` ….

### 5.5 Users with no membership at all

Purpose: accounts that are in no group and have no role on any organization or asset.

```sql
SELECT u.username,
       u.is_active AS active,
       u.is_superuser AS superuser,
       u.is_service_user AS service_user,
       r.name AS global_role,
       u.last_login
FROM core_user u
LEFT JOIN core_role r ON r.id = u.global_role_id
WHERE NOT EXISTS (SELECT 1 FROM core_usergroupmember gm WHERE gm.user_id = u.id)
  AND NOT EXISTS (SELECT 1 FROM inventory_organizationmember om WHERE om.user_id = u.id)
  AND NOT EXISTS (SELECT 1 FROM inventory_assetmember am WHERE am.user_id = u.id)
ORDER BY u.is_active DESC, u.username;
```

A superuser or a user with a global role still sees data. Anyone else here signs in to an empty Yaqiz: typically a
new LDAP or single sign-on user whom nobody has given access yet (see **Default group** in **Settings › System
settings**).

### 5.6 API tokens

Purpose: which accounts have an API token, whether it expires, and when it was last used. Token values cannot be
read: only a digest is stored, and this query does not read it.

```sql
SELECT u.username,
       u.is_active AS active,
       u.is_service_user AS service_user,
       t.created,
       t.expires_at,
       CASE WHEN t.expires_at IS NULL THEN 'never expires'
            WHEN t.expires_at <= now() THEN 'expired'
            ELSE 'valid' END AS expiry,
       t.last_used_at,
       current_date - t.last_used_at::date AS days_since_use
FROM core_apitoken t
JOIN core_user u ON u.id = t.user_id
ORDER BY u.username;
```

Each account has at most one token. `last_used_at` is updated at most once a minute and is empty for a token never
used. A pipeline that gets "Invalid token." uses a token that was replaced or revoked; "Token expired." an expired one
([1. Server commands](01-server-commands.md), section 10). *(2.0.3)* People who change their own password lose their
token too: it leaves this list until they create a new one. Tokens of deactivated users do not work.

*(2.0.0)* Whether scripts may still use these tokens on the 1.x API (`/api/v2/`): the switch **1.x API for scripts
(/api/v2/)** of **Settings › System settings › API**.

```sql
SELECT legacy_api AS api_v2_for_scripts FROM core_systemsettings;
```

While it is `false`, a script that calls `/api/v2/` with its token, or asks `/api/v2/api-token-auth/` for one, gets
`410 Gone` with the code `legacy_api_off`; `/api/v3/`, the web app, `/api/v2/health/` and incoming webhooks are not
affected. How many script calls `/api/v2/` answered or refused is not in the database (see
[What is not in the database](#what-is-not-in-the-database)).

The old token table of Yaqiz before 1.1.10 must be empty after the upgrade; this counts its rows without reading them:

```sql
SELECT count(*) AS old_tokens FROM authtoken_token;
```

### 5.7 SSO group mappings

Purpose: *(new in 2.1.0)* which group of an identity provider or directory gives which team and role (**Settings › SSO
group mappings**), and how many accounts of that provider are in the team now.

```sql
SELECT m.source,
       m.idp_group,
       g.name AS team,
       r.name AS role_in_team,
       m.created,
       (SELECT count(*) FROM core_usergroupmember gm
        JOIN core_user u ON u.id = gm.user_id
        WHERE gm.group_id = m.group_id AND u.auth_source = m.source) AS members_from_source
FROM core_ssogroupmapping m
JOIN core_usergroup g ON g.id = m.group_id
LEFT JOIN core_role r ON r.id = m.role_id
ORDER BY m.source, m.idp_group, g.name;
```

`source` is `oidc`, `ldap` or `saml`. An empty `role_in_team` is a membership without a role. The mappings are applied
at each sign-in, so `members_from_source` counts only people who have signed in since the mapping was made (and those
added by hand). It stays `0` after people have signed in when `idp_group` is not what the provider sends: letter case
does not matter, everything else does, and for LDAP it is the full name (DN) of the group.

### 5.8 Saved views

Purpose: *(new in 2.2.0)* the views people saved for the findings list (**Views** above the list), and with whom they
are shared.

```sql
SELECT u.username AS owner,
       v."table" AS list,
       v.name,
       v.is_default,
       g.name AS shared_with,
       v.data->'filters' AS filters,
       v.data->'sort' AS sort,
       v.updated
FROM core_savedview v
JOIN core_user u ON u.id = v.user_id
LEFT JOIN core_usergroup g ON g.id = v.shared_group_id
ORDER BY u.username, v."table", v.name;
```

A view holds only the settings of the list, never findings. `list` is `findings` for the lists under **Findings**; the
findings tables of other pages have their own, such as `asset-findings`. An empty `shared_with` means that only its
owner sees it.
`table` is a reserved word in SQL: write it in double quotes, as above.

---

## 6. Automation

### 6.1 Playbooks

Purpose: each playbook of **Respond › Playbooks** with owner, state, last run and the result of its latest run.

```sql
SELECT r.name AS playbook,
       r.enabled,
       r.mode,
       r.trigger_type,
       r.trigger_event,
       r.schedule_minutes,
       ou.username AS owner,
       ou.is_active AS owner_active,
       og.name AS owner_group,
       r.visibility,
       r.last_run,
       r.next_run,
       lr.status AS latest_run_status,
       lr.started AS latest_run_started,
       (SELECT count(*) FROM automation_rulerun x
         WHERE x.rule_id = r.id AND x.status = 'error'
           AND x.started >= now() - interval '7 days') AS errors_7_days
FROM automation_rule r
LEFT JOIN core_user ou ON ou.id = r.owner_id
LEFT JOIN core_usergroup og ON og.id = r.owner_group_id
LEFT JOIN LATERAL (SELECT x.status, x.started FROM automation_rulerun x
                   WHERE x.rule_id = r.id ORDER BY x.started DESC LIMIT 1) lr ON true
ORDER BY r.name;
```

`mode` is `live` or `dry_run` (**Dry run** only records what would happen). A playbook acts with its owner's
permissions: with no owner or a deactivated owner its runs are `skipped`. `next_run` is set for scheduled playbooks
only. Playbooks started by events (`trigger_type` `finding`, `import` ...) run when the event happens. The playbook's
steps are not shown: they can hold encrypted secrets. *(2.0.0)* The database keeps the 1.x names of triggers and steps:
`/api/v3/` names the trigger type `import` `upload` and the run trigger `import.completed` `upload.completed`.

### 6.2 Failed playbook runs in the last 7 days

Purpose: runs that ended with an error, were skipped or never finished (**Respond › Playbooks › Run history**).

```sql
SELECT x.started,
       r.name AS playbook,
       x.status,
       x.trigger,
       x.dry_run,
       x.items_considered,
       x.findings_changed,
       left(x.error, 200) AS error
FROM automation_rulerun x
JOIN automation_rule r ON r.id = x.rule_id
WHERE x.started >= now() - interval '7 days'
  AND (x.status IN ('error', 'skipped')
       OR (x.status = 'running' AND x.started < now() - interval '1 hour'))
ORDER BY x.started DESC;
```

`error` is the reason; for `error` runs the playbook's owner received a **Playbook run failed** alert, and `skipped`
runs had no active owner. A run still `running` an hour after it started was interrupted, for example by a worker
restart. A run with status `success` can also have text in `error`: those are the warnings that Yaqiz shows as
**Finished with warnings**.

### 6.3 Generated reports

Purpose: the latest reports, with their state and the reason of a failure (**Workspace › Reports › Created**).

```sql
SELECT r.id,
       left(r.title, 60) AS title,
       r.file_format,
       r.status,
       u.username AS requested_by,
       r.created,
       r.finished,
       left(r.error, 200) AS error
FROM insights_generatedreport r
LEFT JOIN core_user u ON u.id = r.requested_by_id
ORDER BY r.created DESC
LIMIT 20;
```

How many reports each person has, and how old the oldest is:

```sql
SELECT u.username AS requested_by,
       count(*) AS reports,
       count(*) FILTER (WHERE r.status IN ('queued', 'running')) AS waiting,
       count(*) FILTER (WHERE r.status = 'failed') AS failed,
       min(r.created)::date AS oldest
FROM insights_generatedreport r
LEFT JOIN core_user u ON u.id = r.requested_by_id
GROUP BY u.username
ORDER BY reports DESC;
```

*(Changed in 2.2.0)* Reports are made in the background: `queued`, then `running`, then `done` or `failed`. A report
that stays `queued` waits for a background worker that does not run (**Settings › System status**, **Background jobs**).
*(2.2.1)* Reports stay until somebody deletes them, unless a limit is set in `.env` (`YQ_REPORT_RETENTION_DAYS`,
`YQ_REPORT_RETENTION_MAX`); the limits are not in the database. 2.2.0 deleted reports older than 90 days, their rows
included.

---

## 7. Connectors

### 7.1 Connected tools: last sync, status and error

Purpose: each connector of **Intake › Connected tools** with its state, last discover and sync, and its last error.

```sql
SELECT c.name,
       c.connector AS connector_type,
       c.enabled,
       c.schedule_minutes,
       c.state,
       c.last_discover,
       c.last_sync,
       left(c.last_error, 200) AS last_error,
       op.kind AS last_operation,
       op.status AS last_operation_status,
       op.started AS last_operation_started
FROM ingest_connectorconfig c
LEFT JOIN LATERAL (SELECT o.kind, o.status, o.started FROM ingest_connectoroperation o
                   WHERE o.config_id = c.id ORDER BY o.started DESC LIMIT 1) op ON true
ORDER BY c.name;
```

`state` is `ok` (**Healthy**), `warning`, `error`, `never_run` or `disabled`. `schedule_minutes` `0` means manual
only; otherwise the scheduler syncs when that many minutes have passed since `last_sync`. The **Operations log**
shows the latest runs from `ingest_connectoroperation`, with their counts. The connector's credentials are encrypted
and are never read here.

### 7.2 Records per connector

Purpose: what each connector discovered (projects, targets, repositories) and how much of it is mapped to assets.

```sql
SELECT c.name AS connector,
       count(rec.id) AS records,
       count(*) FILTER (WHERE rec.state = 'mapped') AS mapped,
       count(*) FILTER (WHERE rec.state = 'new') AS new,
       count(*) FILTER (WHERE rec.state = 'ignored') AS ignored,
       count(*) FILTER (WHERE rec.state = 'missing') AS missing_upstream,
       coalesce(sum(rec.finding_count), 0) AS findings_last_sync,
       max(rec.last_synced) AS last_record_sync
FROM ingest_connectorconfig c
LEFT JOIN ingest_connectorrecord rec ON rec.config_id = c.id
GROUP BY c.name
ORDER BY c.name;
```

Only `mapped` records are synced. `new` records wait for someone to map or ignore them (or are mapped at discovery
when **Auto-map new records** is on and a default organization is set); `missing` ones were not found upstream at
the last discover. `findings_last_sync` adds up the number of findings each record delivered at its last sync.

### 7.3 Issue-tracker mappings

Purpose: which organization or asset sends findings to which tracker project (**Respond › Ticketing › Mappings**).

```sql
SELECT i.name AS tracker,
       i.kind,
       i.enabled AS tracker_enabled,
       i.payload_format,
       coalesce('asset: ' || a.name, 'organization: ' || o.name) AS mapped_to,
       m.project_key,
       m.issue_type,
       m.push_mode,
       m.minimum_severity,
       m.close_on_mitigation,
       m.enabled AS mapping_enabled
FROM integrations_issuetrackermapping m
JOIN integrations_issuetrackerinstance i ON i.id = m.instance_id
LEFT JOIN inventory_asset a ON a.id = m.asset_id
LEFT JOIN inventory_organization o ON o.id = m.organization_id
ORDER BY i.name, mapped_to;
```

A mapping on an asset applies before one on its organization. `push_mode` `manual` creates tickets only on request
(or from a playbook); `auto_new` and `auto_all` push automatically. The tracker's token is encrypted and never read
here. *(2.0.0)* `payload_format` counts for the trackers that send JSON events (`kind` `webhook`, `servicenow` and
`linear`; the web app shows it as **Payload format** of a **Generic webhook**): `2.0` names a bundle `bundle`, `1.x`
`finding_group`. Trackers that existed before the upgrade have `1.x`, new ones `2.0`.

### 7.4 Tickets and sync errors

Purpose: how many tickets each tracker holds, and which tickets failed their last update or status read-back
(**Respond › Ticketing › Tickets**, **Sync error**).

```sql
SELECT i.name AS tracker,
       count(tl.id) AS tickets,
       count(*) FILTER (WHERE tl.external_status = 'open') AS open_in_tracker,
       count(*) FILTER (WHERE tl.external_status = 'closed') AS closed_in_tracker,
       count(*) FILTER (WHERE tl.sync_error <> '') AS with_sync_error,
       max(tl.last_synced) AS last_synced
FROM integrations_issuetrackerinstance i
LEFT JOIN integrations_ticketlink tl ON tl.instance_id = i.id
GROUP BY i.name
ORDER BY i.name;
```

The tickets with an error:

```sql
SELECT i.name AS tracker,
       tl.external_key,
       tl.finding_id,
       a.name AS asset,
       tl.external_status,
       tl.tracker_status,
       tl.last_synced,
       left(tl.sync_error, 200) AS sync_error
FROM integrations_ticketlink tl
JOIN integrations_issuetrackerinstance i ON i.id = tl.instance_id
LEFT JOIN findings_finding f ON f.id = tl.finding_id
LEFT JOIN inventory_asset a ON a.id = f.asset_id
WHERE tl.sync_error <> ''
ORDER BY tl.last_synced DESC NULLS LAST;
```

Tickets of a bundle have an empty `finding_id`. Every 30 minutes Yaqiz reads the status of the tickets back;
the error clears at the next successful update or read-back. Errors that name only the host, such as
"Connection timed out (jira.example.com)", are network problems: see **Settings › System settings › Outbound
connections** and section 7 of [1. Server commands](01-server-commands.md).

---

## 8. Notifications and email

Email notifications (**My alerts** and **Team alerts**) are handed to the mail server and are not stored, and neither
are Slack and Teams messages of notifications. What is stored: the messages that playbooks send (**Outbox**), the
state of notification webhooks, and in-app alerts. *(2.2.5)* How the last message to Slack and to Teams ended is kept in
the cache for 30 days, for the check **Slack and Microsoft Teams** of **Settings › System status**.

### 8.1 Pending or failed playbook messages

Purpose: messages from playbooks (email, Slack, Teams, webhook, ticket, alert) of the last 7 days that were not sent
(**Respond › Playbooks › Outbox**).

```sql
SELECT d.created,
       r.name AS playbook,
       d.channel,
       d.destination,
       d.status,
       d.attempts,
       d.response_code,
       left(d.response_body, 200) AS reason
FROM automation_delivery d
LEFT JOIN automation_rulerun x ON x.id = d.run_id
LEFT JOIN automation_rule r ON r.id = x.rule_id
WHERE d.status IN ('pending', 'failed')
  AND d.created >= now() - interval '7 days'
ORDER BY d.created DESC;
```

For URL destinations `destination` holds only the host, because the URL is a credential. The newest failed email
of a playbook is what **Settings › System status** reports under **Email** once email is set up. A reason such as
"Email is not configured" means that `YQ_EMAIL_BACKEND` still points to the console: set up the mail server with
`./deploy/install.sh --smtp-host` (installation guide, section 2). Messages with status `dry_run` were never meant
to be sent.

### 8.2 Notification webhooks

Purpose: the state of the webhooks of **Settings › Notifications › Outbound webhooks**.

```sql
SELECT name,
       status,
       payload_format,
       first_error,
       last_error,
       left(note, 200) AS note
FROM integrations_notificationwebhook
ORDER BY name;
```

`status` is `active`, `tmp_inactive` (the receiver answered with a server error or not at all; Yaqiz keeps sending)
or `inactive` (failing for more than a day: Yaqiz stops sending to it). `note` holds the last error. The URL and the
header value are not read: they are credentials. *(2.0.0)* `payload_format` (**Payload format**) is `2.0`, which sends
the event names of 2.0 (`assessment_added`, `scan_created`, `assessment_closed`, `assessment_upcoming`), or `1.x`,
which sends those of 1.x (`engagement_added`, `test_added`, `close_engagement`, `upcoming_engagement`). Webhooks that
existed before the upgrade have `1.x`, new ones `2.0`; switch one to `2.0` once its receiver knows the new names.

### 8.3 In-app alerts

Purpose: how many alerts each user received in the last 7 days and how many are unread (the bell menu).

```sql
SELECT u.username,
       count(*) AS alerts_7_days,
       count(*) FILTER (WHERE NOT al.read) AS unread,
       max(al.created) AS newest
FROM core_alert al
JOIN core_user u ON u.id = al.user_id
WHERE al.created >= now() - interval '7 days'
GROUP BY u.username
ORDER BY alerts_7_days DESC;
```

Someone who says they get no notifications and has no rows here has not chosen the event in
**Settings › Notifications › My alerts**, or cannot see the asset concerned.

---

## 9. Accepted risks

The table `findings_riskacceptance` holds the accepted risks of **Respond › Accepted risks**, and
`findings_riskacceptance_accepted_findings` their findings. *(2.0.0)* Every risk acceptance is submitted for approval
(`workflow_state` `pending`, section 9.3); its findings are risk accepted once an approver approves it (`active`).

### 9.1 Expiring in the next 30 days

Purpose: active accepted risks that end within 30 days (**Respond › Accepted risks**; **Accepted risk expiring** in
**Workspace › My tasks** of their owner and approver).

```sql
SELECT ra.id,
       ra.name,
       a.name AS asset,
       ow.username AS owner,
       ra.accepted_by,
       ra.expiration_date,
       ra.expiration_date::date - current_date AS days_left,
       ra.expiration_date_warned AS warned,
       (SELECT count(*) FROM findings_riskacceptance_accepted_findings af
         JOIN findings_finding f ON f.id = af.finding_id
        WHERE af.riskacceptance_id = ra.id AND f.risk_accepted) AS findings_accepted,
       ra.reactivate_expired
FROM findings_riskacceptance ra
JOIN inventory_asset a ON a.id = ra.asset_id
LEFT JOIN core_user ow ON ow.id = ra.owner_id
WHERE ra.workflow_state = 'active'
  AND ra.expiration_date > now()
  AND ra.expiration_date <= now() + interval '30 days'
ORDER BY ra.expiration_date;
```

A number of days before the end (**Notify before expiration** in **Settings › System settings**), Yaqiz sends the
**Accepted risk expiring/expired** notification to the users who follow that event and can see the asset;
`warned` is when it did. On expiry the findings are reopened when `reactivate_expired` is true.

### 9.2 Expired but still applied

Purpose: accepted risks past their end whose findings are still risk accepted.

```sql
SELECT ra.id,
       ra.name,
       a.name AS asset,
       ra.workflow_state,
       ra.expiration_date,
       ra.expiration_date_handled,
       ra.reactivate_expired,
       count(f.id) AS findings_still_accepted,
       CASE WHEN ra.workflow_state = 'active'
            THEN 'not processed yet: is the hourly job running?'
            ELSE 'kept by choice: findings are not reactivated on expiry' END AS why
FROM findings_riskacceptance ra
JOIN inventory_asset a ON a.id = ra.asset_id
JOIN findings_riskacceptance_accepted_findings af ON af.riskacceptance_id = ra.id
JOIN findings_finding f ON f.id = af.finding_id AND f.risk_accepted
WHERE ra.expiration_date <= now()
  AND ra.workflow_state IN ('active', 'expired')
GROUP BY ra.id, ra.name, a.name, ra.workflow_state, ra.expiration_date, ra.expiration_date_handled,
         ra.reactivate_expired
ORDER BY ra.expiration_date;
```

The hourly maintenance job expires due accepted risks. An `active` row here more than an hour after its end means the
scheduler or the worker is not running: `docker compose ps beat worker` and [1. Server commands](01-server-commands.md),
section 6. An `expired` row keeps its findings accepted because **Reactivate findings on expiry** was off (the accepted
risk's page shows "keep findings accepted" under **On expiry**): reopen them in Yaqiz if that was not intended.

### 9.3 Waiting for approval

Purpose: *(new in 2.0.0)* the risk acceptances submitted with **Submit risk acceptance…** that no approver has
approved or rejected yet (**Pending approval** on **Respond › Accepted risks**; **Approval requested** in
**Workspace › My tasks** of the approvers).

```sql
SELECT ra.id,
       ra.name,
       a.name AS asset,
       ow.username AS requested_by,
       ra.created,
       current_date - ra.created::date AS days_waiting,
       (SELECT count(*) FROM findings_riskacceptance_accepted_findings af
        WHERE af.riskacceptance_id = ra.id) AS findings
FROM findings_riskacceptance ra
JOIN inventory_asset a ON a.id = ra.asset_id
LEFT JOIN core_user ow ON ow.id = ra.owner_id
WHERE ra.workflow_state = 'pending'
ORDER BY ra.created;
```

The findings of a pending request are not risk accepted yet, except those an approver has already accepted one by one
*(new in 2.0.2)*; rejected ones have left the request, so `findings` counts the accepted ones and those still to decide.
Approvers are the people with the permission **Approve or reject accepted risks and controls** on the asset (for example a
Maintainer). While **Block self-approval** is on (the default; `risk_acceptance_block_self_approval` of
`core_systemsettings`), `requested_by` cannot approve the request, superusers included. Approving sets `approver_id` and
`approved_at` and makes it `active`; rejecting makes it `rejected`. *(2.0.2)* The first finding accepted one by one sets
them too, while the request is still `pending`; rejecting the rest then makes it `active`. An `active` accepted risk
with an empty `approver_id` was accepted before 2.0.0, while approval was optional (or its approver's account was
deleted since).

### 9.4 Findings accepted without a risk acceptance

Purpose: *(new in 2.0.0)* risk-accepted findings that no accepted risk lists: they were accepted with quick acceptance
(**Accept risk (quick)**, bulk edit or a playbook) before the upgrade to 2.0.0.

```sql
SELECT f.id,
       o.name AS organization,
       a.name AS asset,
       f.severity,
       left(f.title, 70) AS title,
       h.timestamp AS accepted_at,
       u.username AS accepted_by,
       h.source
FROM findings_finding f
JOIN inventory_asset a ON a.id = f.asset_id
JOIN inventory_organization o ON o.id = a.organization_id
LEFT JOIN LATERAL (SELECT x.timestamp, x.actor_id, x.source FROM findings_findingstatushistory x
                   WHERE x.finding_id = f.id AND x.to_status = 'Risk accepted'
                   ORDER BY x.timestamp DESC LIMIT 1) h ON true
LEFT JOIN core_user u ON u.id = h.actor_id
WHERE f.risk_accepted
  AND NOT EXISTS (SELECT 1 FROM findings_riskacceptance_accepted_findings af WHERE af.finding_id = f.id)
ORDER BY o.name, a.name, f.id;
```

2.0.0 accepts a risk only through an approved risk acceptance, so no new rows appear here; the upgrade left these
findings risk accepted, with no approver and no expiry date. `source` is `manual` (the finding's page or the API),
`bulk` (bulk edit) or `rule` (a playbook); `accepted_at` is empty when no status change was recorded. To put one
through approval, use **Unaccept risk** on it and submit a risk acceptance. The asset switch of quick acceptance
(`enable_simple_risk_acceptance` of `inventory_asset`) is false on every asset since the upgrade and no longer used;
the asset setting **Allow risk acceptance** is `enable_full_risk_acceptance`.

---

## 10. Advisories

### 10.1 Feeds: last fetch and error

Purpose: each feed of **Settings › Risk & matching › Advisory feeds** with its last poll, last success and error.

```sql
SELECT s.name,
       s.kind,
       s.builtin,
       s.enabled,
       s.last_polled_at,
       s.last_ok_at,
       s.last_error,
       (SELECT count(*) FROM advisories_advisory a WHERE a.source_id = s.id) AS advisories,
       (SELECT max(a.first_seen) FROM advisories_advisory a WHERE a.source_id = s.id) AS newest_advisory_seen
FROM advisories_advisorysource s
ORDER BY s.id;
```

Enabled feeds are polled every hour. `last_polled_at` much older than an hour means the scheduler is not running;
`last_polled_at` newer than `last_ok_at` means the latest polls failed, and `last_error` says why (often an
unreachable address: **Outbound connections**). The feed's token is encrypted and not read here. The EPSS and KEV data
used for prioritization are a separate refresh: `SELECT feeds FROM core_operationsstate;`.

### 10.2 Advisories matching open findings

Purpose: advisories with a CVE that is a vulnerability of an open finding (**Respond › Advisories**, "affects N
findings").

```sql
SELECT s.name AS feed,
       adv.external_id,
       left(adv.title, 70) AS title,
       adv.severity,
       adv.known_exploited,
       count(DISTINCT f.id) AS open_findings,
       count(DISTINCT f.asset_id) AS assets,
       string_agg(DISTINCT a.name, ', ') AS asset_names
FROM advisories_advisory adv
JOIN advisories_advisorysource s ON s.id = adv.source_id
JOIN advisories_advisorycve c ON c.advisory_id = adv.id
JOIN findings_vulnerability v ON v.vuln_id = c.cve_id AND v.id_type = 'cve'
JOIN findings_finding_vulnerabilities fv ON fv.vulnerability_id = v.id
JOIN findings_finding f ON f.id = fv.finding_id
JOIN inventory_asset a ON a.id = f.asset_id
WHERE f.active AND NOT f.duplicate AND NOT f.false_p AND NOT f.out_of_scope
  AND NOT f.risk_accepted AND NOT f.is_mitigated
GROUP BY s.name, adv.external_id, adv.title, adv.severity, adv.known_exploited
ORDER BY adv.known_exploited DESC, open_findings DESC, adv.external_id;
```

This is the count of a user who sees everything; in Yaqiz each user sees the count of the findings they may view. The
same CVE can appear once per feed (KEV, NVD, GitHub). An advisory without a match here concerns no open finding.

### 10.3 NVD data: affected versions per source

Purpose: *(new in 1.1.15)* the CVEs whose affected versions Yaqiz holds for the software inventory, and where they came
from (the card **Checks against NVD** of **Settings › Risk & matching › Software check**).

```sql
SELECT c.source,
       count(*) AS cves,
       count(*) FILTER (WHERE c.known_exploited) AS known_exploited,
       (SELECT count(*) FROM advisories_nvdcpematch cm
        JOIN advisories_nvdcve c2 ON c2.id = cm.cve_id
        WHERE c2.source = c.source) AS criteria,
       max(c.updated) AS last_updated
FROM advisories_nvdcve c
GROUP BY c.source
ORDER BY c.source;
```

`source` is `feed` (the NVD advisory feed), `lookup` (an online lookup) or `file` (an NVD feed file); a CVE counts once,
under the source that last changed its data. No row at all means that Yaqiz has no NVD data yet: every software item
then shows **Unknown** (2.20). The affected versions of one CVE, as Yaqiz compares them with the versions of your
software:

```sql
SELECT c.cve_id,
       c.source,
       c.severity,
       c.cvss_score,
       c.known_exploited,
       cm.part,
       cm.vendor,
       cm.product,
       cm.version,
       cm.version_start_including,
       cm.version_start_excluding,
       cm.version_end_including,
       cm.version_end_excluding,
       cm.vulnerable
FROM advisories_nvdcve c
JOIN advisories_nvdcpematch cm ON cm.cve_id = c.id
WHERE c.cve_id = 'CVE-2023-38831'
ORDER BY cm.vendor, cm.product;
```

An empty `version` with a `version_end_excluding` of `6.23` reads "every version before 6.23". A CVE that NVD lists
for your product without your version is not in `software_softwarematch` for that item: the version is outside every
range.

### 10.4 Online NVD lookups that failed

Purpose: *(new in 1.1.15)* the products whose online lookup in NVD failed, and whether NVD can be reached at all.

```sql
SELECT l.vendor,
       l.product,
       l.checked_at,
       l.last_ok_at,
       left(l.error, 200) AS error
FROM advisories_nvdlookup l
WHERE NOT l.ok
ORDER BY l.checked_at DESC;
```

All lookups as totals:

```sql
SELECT count(*) AS products,
       count(*) FILTER (WHERE l.ok) AS looked_up,
       count(*) FILTER (WHERE NOT l.ok) AS failed,
       max(l.checked_at) FILTER (WHERE l.ok) AS last_successful_lookup,
       max(l.checked_at) FILTER (WHERE NOT l.ok) AS last_failed_lookup
FROM advisories_nvdlookup l;
```

`vendor` and `product` are the names NVD uses in its CPE names (`apache` and `http_server`). A failed lookup is tried
again after an hour, a successful one after 7 days. When `last_failed_lookup` is newer than `last_successful_lookup`,
or that is empty, the pages say "NVD cannot be reached from this server": the error is usually the outbound proxy or
the firewall ([5. Troubleshooting](05-troubleshooting.md#software-shows-no-nvd-data-instead-of-its-cves)). No row at
all means that no lookup has run: lookups are switched off, the NVD feed is missing or switched off, or no software
has been added yet.

### 10.5 NVD feed files and the software checks

Purpose: *(new in 1.1.15)* the NVD feed files loaded on **Settings › Risk & matching › Software check**, and the state
of the software checks.

```sql
SELECT fi.id,
       fi.file_name,
       pg_size_pretty(fi.size) AS size,
       fi.status,
       fi.cves,
       fi.criteria,
       fi.rejected,
       fi.source,
       u.username AS loaded_by,
       fi.created,
       fi.finished,
       left(fi.error, 200) AS error
FROM advisories_nvdfileimport fi
LEFT JOIN core_user u ON u.id = fi.created_by_id
ORDER BY fi.created DESC;
```

`status` is `queued`, `running`, `done` or `failed` (with the reason in `error`). `criteria` counts only the new or
changed affected-version criteria, so loading the same file again shows `0`. A file stays `queued` while the worker has
not taken it ([1. Server commands](01-server-commands.md), section 6). *(1.1.16)* `source` is `upload` for a file loaded
on the page or through the API, and `command` for a file loaded with `manage.py import_nvd_files`, whose `loaded_by` is
empty. A command load stopped with Ctrl+C is `failed`, with the error "The load was stopped before the end." Files
loaded with the command before 1.1.16 are not listed here (the query on 1.1.15 has no `source`: leave that line out);
their CVEs are in 10.3 under `file`.

The settings and the last check:

```sql
SELECT create_findings,
       online_lookups,
       checked_on AS last_daily_check,
       last_check_at,
       check_started_at,
       last_check
FROM software_softwaresettings;
```

No row means that the settings have not been opened and no check has run yet: the defaults apply (findings off,
lookups on). A `check_started_at` less than 3 hours old means that a check is running (**Checking against NVD…**); an
older one is from a check that was stopped, and the next check starts normally. `last_check` (JSON) holds what the last
check did: the `items` checked, the `affected` ones and, under `lookups`, the products `looked_up`, `failed` and
`skipped`, and `blocked` when NVD could not be reached. A `last_daily_check` older than yesterday means that the
scheduler (`beat`) is not running.

---

## 11. Audit log

**Settings › Audit logs** shows the same entries. They cannot be changed in Yaqiz.

### 11.1 Latest changes

Purpose: the 50 newest changes, with who made them, from where, and which fields changed.

```sql
SELECT l.timestamp,
       l.actor_name AS actor,
       l.action,
       l.model_name AS object_type,
       l.object_id,
       left(l.object_repr, 80) AS object,
       (SELECT string_agg(k, ', ' ORDER BY k) FROM jsonb_object_keys(l.changes) AS k) AS changed_fields,
       l.remote_addr
FROM core_auditlog l
WHERE l.action IN ('create', 'update', 'delete', 'action')
ORDER BY l.timestamp DESC
LIMIT 50;
```

`action` is `create`, `update`, `delete` or `action` (a named action such as a two-step verification reset, a token
replacement or a sign-in lock). `system` is a change made without a signed-in user: a background job, a scheduled
connector sync or a playbook (playbooks act with their owner's permissions, but their changes are recorded as
`system`). An empty `actor` belongs to an entry about a sign-in that did not succeed, such as a sign-in lock.
`_context` among the fields names the bulk change that made the change (`change_plan`). To see the values of one
entry, select `changes` for its `id`: secret values are recorded only as a short fingerprint. Add
`AND l.model_name = 'asset'` (or `finding`, `user`, `systemsettings`, `endofsupportentry` for the end-of-support list,
`agingmethodology` for the aging methodology *(1.1.14)*, `softwareitem`, `softwareinstallation` and `softwaresettings`
for the software inventory *(1.1.15)* ...) to follow one type of object. *(2.0.0)* `model_name` and the field names in
`changes` are stored as 1.x named them (`engagement`, `test`, `systemsettings` …); **Settings › Audit logs** and
`/api/v3/` show them with the 2.0 names (`assessment`, `scan`, `settings` …).

### 11.2 Failed sign-ins in the last 24 hours

Purpose: refused sign-ins (wrong password, unknown user or five wrong verification codes), per account and address.

```sql
SELECT l.object_repr AS user_name_entered,
       l.remote_addr,
       count(*) AS failures,
       count(*) FILTER (WHERE l.changes->>'reason' = 'mfa') AS wrong_codes,
       min(l.timestamp) AS first_failure,
       max(l.timestamp) AS last_failure,
       EXISTS (SELECT 1 FROM core_user u WHERE lower(u.username) = lower(l.object_repr)) AS account_exists
FROM core_auditlog l
WHERE l.action = 'login'
  AND l.changes->>'success' = 'false'
  AND l.timestamp >= now() - interval '24 hours'
GROUP BY l.object_repr, l.remote_addr
ORDER BY failures DESC, last_failure DESC;
```

Many failures for an account from one address are usually a forgotten password; failures for names that do not exist
(`account_exists` false), or from many addresses, are password guessing. `remote_addr` is the client's address as
the bundled nginx passed it on. Failed requests for an API token with a password (`POST /api/v3/auth/token/`, or
`/api/v2/api-token-auth/` of the 1.x API) are not recorded here, but they count toward the locks.

### 11.3 Sign-in locks in the last 24 hours

Purpose: accounts that were locked after too many failed attempts.

```sql
SELECT l.timestamp,
       l.object_repr AS lock,
       l.changes->>'lockout' AS locked_for,
       l.changes->>'attempts' AS attempts,
       l.remote_addr
FROM core_auditlog l
WHERE l.action = 'action'
  AND l.model_name = 'user'
  AND l.changes ? 'lockout'
  AND l.timestamp >= now() - interval '24 hours'
ORDER BY l.timestamp DESC;
```

`locked_for` is `address` (one address locked out of the account for `YQ_LOGIN_LOCKOUT_SECONDS`, 15 minutes by
default) or `account` (the account refuses sign-in from browsers that never signed in to it; superusers get an
alert). Whether a lock is still in force is not in the database: the counters are kept in the cache (the `redis`
service) and run out on their own. *(2.0.0)* **Settings › Users** marks an account that is locked now **Locked**.
Lift every lock at once with **Unlock** on the user's page, or on the server with
`docker compose exec api python manage.py unlock_account <username>`. The audit log records both (`action` `action`,
`model_name` `user`): **Unlock** with `changes` `{"sign_in_lock": "lifted"}`, the command as "Sign-in locks lifted
for … (unlock_account)".

---

## What is not in the database

| Question | Where to look |
|---|---|
| Is a background upload queued or running? | `docker compose exec worker celery -A yaqiz inspect active`, `docker compose exec redis valkey-cli llen celery` ([1. Server commands](01-server-commands.md), section 6) |
| Why did a scan upload, or an upload through the API, fail? | The error shown to the user or returned by the API; `docker compose logs --since 1h api worker \| grep -i -e error -e traceback` |
| Was a notification email sent? | `docker compose logs --since 1h worker api`; with `YQ_EMAIL_BACKEND` set to the console backend, emails are only printed there. Test with `manage.py system_status --test-email you@example.com` |
| *(2.2.5)* Did the last team alert to Slack or Teams arrive? | Not stored: how it ended is in the cache for 30 days. **Settings › System status**, **Slack and Microsoft Teams**, says when the last message was refused |
| Is an account locked right now? | Not stored: the counters are in the cache. **Settings › Users** marks it **Locked**; **Unlock** on the user's page, or `manage.py unlock_account <username>`, lifts the locks |
| Do scripts still use the 1.x API (`/api/v2/`)? | Not stored: the calls are counted in the cache. **Settings › System status**, **1.x API for scripts**: the script calls `/api/v2/` answered or refused in the last 30 days and the last caller. The switch itself is `legacy_api` of `core_systemsettings` (5.6) |
| Who is signed in? | Sessions are not meant to be read; use the audit log's `login` and `logout` entries (11.1 with `l.action IN ('login', 'logout')`) |
| License, backups, disk, TLS | `./deploy/status.sh`, `./deploy/license.sh`, **Settings › System status** |
| Report files, attachments, uploaded reports | The `media` volume (`/app/media` in the `api` and `worker` containers); the database holds only their names |
| *(2.2.1)* Are old generated reports deleted, and after how long? | `YQ_REPORT_RETENTION_DAYS` and `YQ_REPORT_RETENTION_MAX` in `.env`; without them (or with `0`) nothing is deleted. The reports there are: 6.3 |
| *(2.1.0)* How is SAML, OpenID Connect or LDAP sign-in set up? | The `YQ_SAML_*`, `YQ_OIDC_*` and `YQ_LDAP_*` settings in `.env`; **Settings › System status**, **Sign-in**, says what is wrong with them. Only the group mappings are in the database (5.7) |
| Which end-of-support entry would an operating system text match? | **Check an operating system** on **Settings › Risk & matching › End of support (EOS/EOL)**, or `manage.py recompute_end_of_life --check "<text>"`: the patterns are Python regular expressions, not PostgreSQL ones |
