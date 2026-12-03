# Yaqiz support guide

Commands and queries for running, checking and troubleshooting a Yaqiz installation, for administrators and for the
vendor's support engineers. Written for **Yaqiz 1.1.16**; what is new in this release is marked *(new in 1.1.16)*. Using
Yaqiz day to day is described in the [documentation](../README.md) and the [user guide](../user-guide/README.md);
installing and upgrading in [Installation](../installation.md) and in the installation guide in the release package
(`docs/on-prem-installation.md`).

| Page | What it holds | Where you use it |
|---|---|---|
| [1. Server commands](01-server-commands.md) | Every deployment script, management command and `docker compose` command: status, logs, restarts, backups and restores, license, accounts, the queue (also background match checks), TLS, configuration, end of life, the software check and NVD feed files (`check_software`, `import_nvd_files`, listed on the Software Check page since 1.1.16, `deploy/feeds/`), the 1.1.15 and 1.1.16 migrations | A shell on the Yaqiz server |
| [2. Filter queries](02-filter-queries.md) | Every key of the **Filters (JSON)** boxes, with a cookbook of ready-to-paste queries: dashboard widgets, report blocks (Metrics, Chart, Findings table, Assets table), report schedules, the Findings page, the asset list (end-of-life servers) and the API; findings on end-of-life servers (`asset_end_of_life`), aged findings (`aged`) and the **Age range** grouping (`age_bucket`); endpoints and asset types (`asset_type`, `department`, `not_seen_past_days`), the address of **Inventory › Endpoints › Vulnerabilities** (1.1.16), counting distinct assets, and the software inventory's keys | Dashboards, reports and the Findings page |
| [3. API queries](03-api-queries.md) | A ready-to-run API call for every function: organizations and assets (also operating systems, the end-of-support list, addresses and applications, endpoints and asset types, the endpoint spreadsheet `/hierarchy/endpoints.csv/` and endpoint uploads (`kind`) of 1.1.16), the software inventory (`/software/`, its CVEs, uploads, checks, settings and NVD feed files with their `source`), imports (also **Many assets** and its background checks, `/import-scan/split/checks/{id}/`), findings, bulk changes and exports, risk acceptances, advisories, Insights (also **Aging**), dashboards and reports, rules, connectors, users and roles, administration (also the aging methodology, `/aging/`) | Any computer that reaches Yaqiz, with an API token |
| [4. Database queries](04-database-queries.md) | Read-only SQL for support checks: what is in the database, assets never scanned, end-of-life servers, the addresses and applications of assets, assets per type and endpoints not seen, the software inventory and its CVEs, findings from the software check, software uploads, NVD data, lookups and feed files, open findings per organization and tool, aging, imports and background checks, who has which role, failed rules and syncs, expiring risk acceptances, the audit log | A shell on the Yaqiz server (or on the external database server) |
| [5. Troubleshooting](05-troubleshooting.md) | Symptom, check and fix: the site and signing in, certificates, people who see nothing, imports (also findings not routed to their application), numbers that look wrong (also end of life and aging), software with no NVD data or matched by name, endpoints and asset types (also endpoint uploads), regulations after the upgrade, connectors and email, scripts, upgrades | Start here when something is wrong |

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
