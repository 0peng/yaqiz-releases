# Yaqiz support guide

Commands and queries for running, checking and troubleshooting a Yaqiz installation, for administrators and for the
vendor's support engineers. Written for **Yaqiz 2.0.0**; what each release added is marked with its version, such as
*(new in 1.1.24)* or *(1.1.25)*. Screens are named as they are since 1.1.29 (assessments, scans, **Upload scan**,
**Open**, **Fixed** …; see [what was renamed](../upgrade-notes.md#upgrading-to-1129)); *(1.1.30)* the asset **Grade**
(A to F) and **Deduplicate findings** have their names back
([Upgrading to 1.1.30](../upgrade-notes.md#upgrading-to-1130)). *(2.0.0)* The menu has the sections **Workspace**,
**Findings**, **Respond**, **Scope**, **Intake** and **Settings**, with new names such as **Statistics**,
**Playbooks** and **Accepted risks** ([Upgrading to 2.0.0](../upgrade-notes.md#upgrading-to-200)). The API calls and
filter queries of this guide use `/api/v3/`, which has the app's names (`/api/v3/assessments/`, `/upload/`, `scanner`,
`confirmed` …); `/api/v2/` keeps the 1.x names (`/api/v2/engagements/`, `/import-scan/`, `test_type` …) while
**1.x API for scripts** is on. The server commands and the database tables keep their names (`inventory_engagement`
…), so the commands and queries of this guide work as before. A few stored values did change in 1.1.29: the names
of scanners, the merged assessment statuses and the status words of a finding's history
(see [4. Database queries](04-database-queries.md#conventions)), and some API answers use the new words, such as a
finding's `display_status` (see [3. API queries](03-api-queries.md)). Using Yaqiz day to day is described in the
[documentation](../README.md) and the [user guide](../user-guide/README.md); installing and upgrading in
[Installation](../installation.md) and in the installation guide in the release package
(`docs/on-prem-installation.md`).

| Page | What it holds | Where you use it |
|---|---|---|
| [1. Server commands](01-server-commands.md) | Every deployment script, management command and `docker compose` command: status, logs, restarts, backups and restores, license (the Installation ID and clock resets *(1.1.21)*, a license must name this installation *(1.1.25)*), the upgrade's license check (`--license`, `--license-later`, *1.1.25*), the start-up check of program files *(1.1.22)*, accounts, the queue (also background match checks), TLS, configuration, end of life, the software check and NVD feed files (`check_software`, `import_nvd_files`, listed on the **Software check** page since 1.1.16, `deploy/feeds/`), the migrations of 1.1.14 to 2.0.0, locations left on assets by deleted scans (`prune_location_links`, *1.1.30*), **Unlock** for locked accounts and the errors of `status.sh` *(2.0.0)* | A shell on the Yaqiz server |
| [2. Filter queries](02-filter-queries.md) | Every key of the **Filters (JSON)** boxes, with a cookbook of ready-to-paste queries: dashboard widgets, report blocks (Metrics, Chart, Findings table, Assets table), report schedules, the Findings page, the asset list (end-of-life servers) and the API; findings on end-of-life servers (`asset_end_of_life`), aged findings (`aged`) and the **Age range** grouping (`age_bucket`); endpoints and asset types (`asset_type`, `department`, `not_seen_past_days`), the address of **Scope › Endpoints › Vulnerabilities** (1.1.16), counting distinct assets, and the software inventory's keys; the **Table** widget and the **Owner group** and **Owner** groupings *(1.1.20)*; values refused when a widget or block is saved *(1.1.19)*; operating system families, never scanned assets, application security and the `software` data model *(1.1.23)*; the `software` category, `owner_source` and the owner role keys of assets *(1.1.24)*; the asset category, owner and data quality keys *(1.1.28)*; the asset **Grade** (`grade`, A to F) *(1.1.30)*; the v3 names of the keys (`scanner`, `assessment`, `scan`, `confirmed`, `fixed_past_days` …) and of the data models and groupings, and the filters saved with 1.x keys, which keep working *(2.0.0)* | Dashboards, reports and the Findings page |
| [3. API queries](03-api-queries.md) | A ready-to-run API call for every function: organizations and assets (also operating systems, the end-of-support list, addresses and applications, endpoints and asset types, the endpoint spreadsheet `/hierarchy/endpoints.csv/` and endpoint uploads (`kind`) of 1.1.16, the owner roles of assets *(1.1.24)*), the software inventory (`/software/`, its CVEs, uploads, checks, settings and NVD feed files with their `source`), scan uploads (also **Many assets** and its background checks, `/upload/split/checks/{id}/`), findings (a description is required, *1.1.19*; the owner team and end of life, *1.1.24*), bulk changes and exports, risk acceptances, advisories, Statistics (also **Aging**, the Statistics menu *(1.1.18)* and who sees its pages *(1.1.21)*), Home (the period and the **Snapshot**, *1.1.23*), dashboards (also **Table** widgets, *1.1.20*) and reports, playbooks, connectors, users and roles (people accounts and the short menu, *1.1.21*), administration (also the aging methodology, `/aging/`, the license and the Installation ID *(1.1.21)*, a license that names no installation *(1.1.25)*, vulnerability routing *(1.1.24)*), a token for a script while view only and the **Bundles** switch (**Finding groups** before 1.1.29) *(1.1.26)* | Any computer that reaches Yaqiz, with an API token |
| [4. Database queries](04-database-queries.md) | Read-only SQL for support checks: what is in the database and the migrations of each version (up to 2.0.0: the Statistics menu, short menus, the Installation ID, vulnerability routing, owner roles, the asset category and default owners), assets never scanned, end-of-life servers, the addresses and applications of assets (also locations added by hand and links no finding reports, *1.1.30*), assets per type and endpoints not seen, the software inventory and its CVEs, findings from the software check, software uploads, NVD data, lookups and feed files, open findings per organization and scanner, findings per category and end of life (also `software` and end of life set by hand, *1.1.24*), aging, scan uploads and background checks, who has which role, failed playbook runs and syncs, expiring accepted risks, the audit log | A shell on the Yaqiz server (or on the external database server) |
| [5. Troubleshooting](05-troubleshooting.md) | Symptom, check and fix: the site and signing in (also a protected file was modified, *1.1.22*), certificates, people who see nothing (also the permission a page needs, the short menu and Statistics pages for chosen people, *1.1.21*; the calendar and bundles turned off, *1.1.26*), vulnerability routing and owners *(1.1.24)*, scan uploads (also findings not routed to their application; host names of a deleted scan still on the asset, *1.1.30*), numbers that look wrong (also end of life and aging), software with no NVD data or matched by name (also damaged NVD feed files, *1.1.19*), endpoints and asset types (also endpoint uploads), regulations after the upgrade, connectors and email (also **Test connection** and records left **New**, *1.1.23*), scripts (also new findings without a description, *1.1.19*, people accounts, *1.1.21*, and tokens and bundles, *1.1.26*), locked accounts, the 1.x API turned off (`legacy_api_off`), v3 names, the removed quick acceptance, accepted risks pending approval and the webhook payload format *(2.0.0)*, upgrades, the license (another installation, *1.1.21*; a license that names no installation, *1.1.25*) | Start here when something is wrong |

## Before you start

* **Go to the installation folder** on the server: `cd /opt/yaqiz`. Run the commands as `root`, or with `sudo`.
* **Start with the overview**: `sudo ./deploy/status.sh` shows the services, the health checks and the recent errors.
* **Read-only first.** Status, logs, API `GET` calls and the database queries change nothing. Commands and calls marked
  **changes data** are run only with a fresh backup (`sudo ./deploy/backup.sh`). Never change data with SQL: use
  Yaqiz, its API or the management commands.
* **Never share secrets.** `.env`, API tokens, passwords, keys and backups stay on your side. For the vendor, collect a
  support bundle, which leaves them out: `sudo ./deploy/support-bundle.sh`.

## Asking the vendor for help

Send:

1. the file written by `sudo ./deploy/support-bundle.sh` (in the installation folder, under `support/`);
2. the version (`cat VERSION`);
3. what you did, what you expected, what happened and when, with a screenshot of the page and its message.

The examples in this guide use fictional names (`vm.example.com`, the organizations Retail and Payments Platform).
