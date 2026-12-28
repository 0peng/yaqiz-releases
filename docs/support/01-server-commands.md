# 1. Server commands

Every command that installs, operates, checks and troubleshoots a Yaqiz server, for administrators and for the vendor's
support engineers. A version of this page ships in every release package as `docs/cli-reference.md` (`less
docs/cli-reference.md` on the server), and `./deploy/help.sh` prints its short version (`./deploy/help.sh backup` shows
one topic). Written for **Yaqiz 2.2.6**; what each release added is marked with its version, such as *(1.1.25)*.
*(2.0.0)* **Unlock** on Settings › Users does what `unlock_account` does, the health check is also at
`/api/v3/health/`, and `status.sh` lists only real errors. *(2.2.0)* The log can be written as JSON or sent to a syslog
server (section 4), and two more addresses say whether Yaqiz runs (section 7). *(2.2.5)* `check-package.sh` checks the
signature of a downloaded package (section 2). The settings added since 2.0.2 are in section 9.

**First, go to the installation folder.** Every command below assumes it:

```bash
cd /opt/yaqiz
```

**Where to run them.** In the installation folder (`/opt/yaqiz` by default), as `root` (or with `sudo`): `.env` is
readable by root only, so `docker compose` and the scripts need root even for members of the `docker` group. Commands
that start with `docker compose` must be run in that folder: it holds `docker-compose.yml` and `.env`. Nothing on this
page needs internet access. Commands are written so that they can be copied as they are; the ones that combine commands
are in code blocks below the tables. Add `sudo` in front of each when you are not `root`.

**The services** (`docker compose ps` lists them):

| Service | What it is | Typical problem it explains |
|---|---|---|
| `web` | nginx: the web interface and the HTTPS endpoint (ports 80 / 443) | the site does not open, certificate warnings |
| `api` | the application (gunicorn); runs database migrations when it starts | errors on pages, sign-in, scan uploads |
| `worker` | background jobs (Celery): scan uploads, syncs, reports, emails, enrichment | uploads stay "queued", emails not sent |
| `beat` | the scheduler: nightly and hourly jobs, connector syncs, advisory feeds | nothing happens on a schedule |
| `postgres` | the bundled PostgreSQL 19 database (with an external database it still starts, empty, and the API waits for it) | the API cannot start |
| `redis` | the job queue (Valkey 9.2); holds no business data | jobs are not picked up |

**Rules of thumb.** Read-only commands (status, logs, checks) are always safe. Commands marked **changes data** are run
only with a fresh backup (`./deploy/backup.sh`). Never run `docker compose down -v` or `docker volume rm` on a running
installation: the volumes hold the database and the uploaded files.

---

## 1. Quick reference

| Task | Command |
|---|---|
| Everything at a glance: services, health, configuration checks, recent errors | `./deploy/status.sh` |
| The same checks as Settings › System status, as text or JSON | `docker compose exec api python manage.py system_status [--json]` |
| Check a downloaded package before you unpack it *(new in 2.2.5)* | `./deploy/check-package.sh /path/to/yaqiz-<version>-onprem.tar.gz` |
| Collect a support bundle for the vendor (secrets removed) | `./deploy/support-bundle.sh` |
| Which version runs | `cat VERSION` and `docker compose images` |
| Service list and health | `docker compose ps` |
| Recent errors of the application | the first command below the table |
| Follow a service's log | `docker compose logs -f --tail 200 api` |
| Restart one service | `docker compose restart worker` |
| Start everything (after a reboot, or after changing `.env`) | `docker compose up -d` |
| License status and Installation ID / install a renewed license | `./deploy/license.sh` (only the ID: `--id`) / `./deploy/license.sh customer.lic` |
| Back up now / check the newest backup | `./deploy/backup.sh` / `./deploy/backup.sh --verify` |
| Account locked after failed sign-ins | **Unlock** on Settings › Users › the user *(2.0.0)*, or `docker compose exec api python manage.py unlock_account <username>` |
| Forgotten password | `docker compose exec api python manage.py changepassword <username>` |
| Lost authenticator (MFA) | `docker compose exec api python manage.py reset_mfa <username>` |
| Send a test email | `docker compose exec api python manage.py system_status --test-email you@example.com` |
| Is the web address answering? | `curl -fsSk https://<host>/api/v3/health/` |
| Does the application reach its database and its queue? *(new in 2.2.0)* | `curl -sk https://<host>/api/v3/readiness/` |
| Upgrade with a release package | `./deploy/upgrade.sh --offline yaqiz-<version>-images.tar.gz` |
| Work out the end-of-life servers now (normally once a day) | `docker compose exec api python manage.py recompute_end_of_life` |
| Check the software inventory against NVD now (normally once a day) *(new in 1.1.15)* | `docker compose exec api python manage.py check_software` |
| Load NVD feed files on a server without internet access *(new in 1.1.15)* | `docker compose exec api python manage.py import_nvd_files /app/feeds/<file>` |
| List the host names and addresses still linked to assets after their scan was deleted *(new in 1.1.30)* | `docker compose exec api python manage.py prune_location_links` (`--apply` removes them) |

```bash
docker compose logs --since 30m api worker | grep -E 'ERROR|CRITICAL|Traceback|(Error|Exception): '
```

---

## 2. Deployment scripts (`./deploy/…`)

Every script prints its usage with `--help` and checks its options before it changes anything.

### `install.sh`: install or reconfigure

Installs Yaqiz on this host, or applies new options to an existing installation. Running it again keeps the data, the
secrets and every setting its options do not change, the site address, TLS mode and ports included: to set up email
later, `./deploy/install.sh --smtp-host mail.example.com --smtp-from yaqiz@example.com` is enough.

```
./deploy/install.sh --host vm.example.com [--tls self-signed|provided|none] [--http-port 80] [--https-port 443]
                    [--offline yaqiz-<version>-images.tar.gz | --no-build]
                    [--license customer.lic] [--admin-email you@example.com] [--time-zone Asia/Dubai]
```

Without `--offline` or `--no-build`, a git checkout builds the images and a release package runs the images it loaded
when it was installed (it has no sources to build from; when they are missing, the message names the `--offline`
archive). `--no-build` still uses images already loaded or pulled from `YQ_IMAGE_REGISTRY`.

| Option group | Options |
|---|---|
| Email (SMTP) | `--smtp-host`, `--smtp-port 587`, `--smtp-security starttls`, `ssl` or `none`, `--smtp-user`, `--smtp-password-file FILE`, `--smtp-from`, `--smtp-test you@example.com` (sends a test email at the end; the install fails if it is refused) |
| External PostgreSQL (16-19; 14 and 15 for now, *2.2.5*) | `--db-host`, `--db-port 5432`, `--db-name yaqiz`, `--db-user yaqiz`, `--db-password-file FILE`, `--db-ca deploy/ca/db-ca.pem` *(2.2.4: the certificate of the authority that signed the server's; checks the server, `verify-full`)*, `--db-sslmode require` *(2.2.4: the default for a new server)*, `verify-ca`, `verify-full` or `disable`, `--db-move` (confirms moving an existing installation to another database server) |
| Nightly backups | `--backup-time 02:30`, `--backup-keep 14`, `--no-backup-schedule`, `--backup-dir /mnt/backup/yaqiz [--backup-target share]`, `--backup-encrypt-to age1…`, `--backup-offsite user@host:/path [--backup-offsite-key FILE]`; `none` removes a setting (`--backup-offsite none`) |
| After going back a version | `--use-database previous` or `--use-database current` (only when the script asks for it) |

Passwords come from a file, the `YQ_SMTP_PASSWORD` / `YQ_DB_PASSWORD` environment variables, or a prompt; never from
the command line (they would show in the shell history and the process list).

*(1.1.21)* At the end the script prints the Installation ID, for example `Installation ID: YQI-7KQ2-M9XD-4TPR-H3WF (your
vendor issues licenses for it; ./deploy/license.sh shows the license status)`. Your vendor issues the license for that
ID. A `--license` file must be issued for this installation; *(1.1.25)* one that names no installation is refused too.
When the license is not installed, the script ends with "Yaqiz is installed, but the license was not installed (see
the message above). …": Yaqiz runs, and you install the license afterwards with `./deploy/license.sh <file.lic>` or
under Settings › License (without a valid license Yaqiz is view only).

### `upgrade.sh`: upgrade to a new version

Gets the new images first (nothing running changes), takes a backup, lets background jobs finish, then switches over.

```
./deploy/upgrade.sh --offline yaqiz-<version>-images.tar.gz   # after extracting the new release over this folder
./deploy/upgrade.sh                                         # connected host, after `git pull` (or a package's images loaded)
./deploy/upgrade.sh --no-build [--version <version>]       # images already loaded, or from YQ_IMAGE_REGISTRY
```

Add `--license customer.lic` to install a new license in the same step (it must be issued for this installation's
ID), and `--use-database previous|current` only when the upgrade asks for it. *(1.1.25)* The upgrade stops before
changing anything when the installed license names no installation (on an upgrade from 1.1.24 or earlier), or when the
`--license` file is for another installation or none. `--license-later` upgrades anyway; Yaqiz is then view only until
a license for this installation is installed.

### `status.sh`: status at a glance

`./deploy/status.sh` shows the services, whether the web address answers, the configuration and health checks of
Settings › System status, whether a nightly backup is scheduled, and the errors of the last 30 minutes. Start here.
*(2.0.0)* Under "Errors in the last 30 minutes" it lists only real errors: lines logged at the ERROR or CRITICAL level,
Python tracebacks and the exception that ends them, or "none". Migration names such as `add_error_messages` no longer
show there. The web address is checked at `/api/v3/health/`.

### `check-package.sh`: who made this package?

```
./deploy/check-package.sh /path/to/yaqiz-<version>-onprem.tar.gz
```

*(New in 2.2.5)* Checks the signature of a package with the public key of the installed version,
`deploy/yaqiz-release.pub`. Download the package and the file with the same name and `.sig` from the same page, put them
into one folder, and run this before you unpack the package. It changes nothing, and it needs `openssl`. It answers
`GOOD: …` when your vendor made the package and nobody changed it, otherwise `NOT GOOD: …` with the reason: do not
unpack the package then. To check 2.2.5 itself, or a first installation, see [Verify and
extract](../installation.md#3-verify-and-extract). Versions up to 2.2.4 have no signature.

### `support-bundle.sh`: diagnostics for the vendor

```
./deploy/support-bundle.sh [--since 24h] [--no-logs]
```

Writes `support/yaqiz-support-<time>.tar.gz` (in the installation folder) with versions, service status, health, recent
logs, the non-sensitive settings and application diagnostics. Passwords, tokens, API keys, session cookies and
credentials in URLs are removed; database contents, uploaded files, certificates and backups are never included. Send
this file when asking for support.

### `backup.sh`: back up, verify, encrypt

```
./deploy/backup.sh [--keep 14]                                  write a backup now
./deploy/backup.sh --verify [<backup>] [--identity key.txt]     check a backup (default: the newest)
./deploy/backup.sh --check                                      check the backup settings, write nothing
./deploy/backup.sh --new-key key.txt                            create an encryption key (keep it off this server)
./deploy/backup.sh --decrypt <file>.age --identity key.txt > <file>   open one encrypted file
```

Exit status: `0` done, `1` failed (no backup was written), `3` written but not copied off-site. Settings in `.env`:
`YQ_BACKUP_DIR`, `YQ_BACKUP_TARGET=share`, `YQ_BACKUP_KEEP`, `YQ_BACKUP_ENCRYPT_TO`, `YQ_BACKUP_OFFSITE`,
`YQ_BACKUP_OFFSITE_SSH_KEY`.

### `restore.sh`: restore a backup (**changes data**)

```
./deploy/restore.sh backups/<time> [--identity key.txt] [--no-safety-backup]
./deploy/restore.sh <time>                                      a backup in YQ_BACKUP_DIR, by name
```

The database and uploaded files are **replaced**. The backup is checked completely first; the current data is saved to
`<backup folder>/pre-restore-<time>` (`backups/`, or the folder in `YQ_BACKUP_DIR`) unless `--no-safety-backup` is
given. `.env` and certificates are not restored (`env.backup` and `certs.tar.gz` in the backup hold them).

### `schedule-backups.sh`: the nightly backup schedule

```
./deploy/schedule-backups.sh [--time 02:30] [--keep 14]
./deploy/schedule-backups.sh --remove
```

Uses a systemd timer named `yaqiz-backup` (for `/opt/yaqiz`), or `/etc/cron.d` without systemd. See section 8.

### `license.sh`: license status and renewal

```
./deploy/license.sh                         show the current status and this installation's ID
./deploy/license.sh customer.lic            install (replaces the current license immediately)
./deploy/license.sh --id                    show only this installation's ID
./deploy/license.sh --reset-clock           make a clock reset request for your vendor (audit-logged)
./deploy/license.sh --reset-clock reset.txt apply the reset code your vendor sent (audit-logged)
```

*(New in 1.1.21)* A license is issued for one installation: its **Installation ID** (`YQI-…`, also under Settings ›
License). A license for another installation is refused, and *(1.1.25)* so is a license that names no installation.
License dates are judged by the latest date Yaqiz has seen
and by its newest records, so turning the clock back does not revive an expired license. After a clock was set too far
ahead by mistake, set it right and run `--reset-clock`: it prints a request to send to your vendor, who answers with a
reset code (a file) that works once, on this installation, within 7 days.

### `gen-self-signed-cert.sh`: a self-signed certificate (**changes the certificate**)

`./deploy/gen-self-signed-cert.sh vm.example.com` writes `deploy/certs/tls.crt` and `tls.key` (valid 825 days), for
evaluation or internal use. Restart `web` afterwards: `docker compose restart web`.

### `load-offline-bundle.sh`: load images

`./deploy/load-offline-bundle.sh yaqiz-<version>-images.tar.gz` loads the images of a release package into Docker
(`install.sh --offline` and `upgrade.sh --offline` do this themselves).

### `help.sh`: this reference on the server

`./deploy/help.sh` prints the command summary; `./deploy/help.sh <topic>` (for example `backup`, `logs`, `database`,
`queue`, `sign-in`, `tls`) shows one topic.

### `build-offline-bundle.sh`: build a release package (vendor build machine only)

`./deploy/build-offline-bundle.sh <version>` builds the images and the package `dist/yaqiz-<version>-onprem.tar.gz`.
Not used on customer servers.

---

## 3. Management commands (inside the `api` container)

Run as `docker compose exec api python manage.py <command> [options]`. `--help` after a command shows its options.

| Command | What it does | Changes data |
|---|---|---|
| `system_status [--json] [--strict] [--test-email ADDRESS] [--wait-background SECONDS]` | The checks of Settings › System status: configuration, database, queue, background jobs, email, backups, license, disk, *(2.2.5)* Slack and Teams, certificates of your own authorities. It only counts the playbooks and connectors with a problem; the page names them. `--strict`: exit 1 when a check reports an error. `--test-email`: also send a test email (exit 2 if the mail server refuses it). | no |
| `install_license [<file> or -] [--status] [--installation-id] [--reset-clock [CODE]]` | Install a license file (`-` reads standard input), show the status, show this installation's ID *(1.1.21)*, or *(1.1.21)* (after a clock set too far ahead) make a clock reset request / apply the vendor's reset code (a file, the code, or `-`). `./deploy/license.sh` wraps it. | license and clock reset |
| `unlock_account <username>` | Lift every sign-in lock on an account after failed attempts, for all addresses at once. *(2.0.0)* **Unlock** on Settings › Users › the user does the same. Recorded in the audit log. | yes (locks) |
| `reset_mfa <username>` | Remove an account's two-step verification (authenticator and recovery codes), e.g. for the only administrator after losing the phone. Confirm the person's identity first. Recorded in the audit log. Other users: Settings › Users › the user › **Reset MFA**. | yes |
| `changepassword <username>` | Set a new password for an account (asks for it twice). | yes |
| `createsuperuser` | Create an extra administrator account, e.g. when the only one was deleted. | yes |
| `drf_create_token [-r] [--expires-in-days 30\|90\|180\|365] <username>` | Create an API token for an account and print it once, e.g. for a service user that uploads scans from a build pipeline. Only a digest of the token is stored (1.1.10), so it cannot be printed again: for an account that has a token, `-r` replaces it (the old one stops working at once). `--expires-in-days`: the token expires (default: never). Treat the token like a password. | yes (token) |
| `rotate_data_key` | Re-encrypt every stored credential (connector credentials, issue-tracker tokens, webhook secrets and headers, Slack/Teams URLs, secrets in playbook steps, advisory feed tokens, two-step verification secrets) with the first key in `YQ_DATA_KEYS`. In this order: put the new key first in `YQ_DATA_KEYS` (keep the old one after a comma), run `docker compose up -d` (a running container keeps the keys it started with), run `rotate_data_key`, check Settings › System status › Stored credentials, then remove the old key and run `docker compose up -d` again. Removing the old key before the containers know the new one makes the credentials unreadable. | yes |
| `enrich [--epss-file /app/feeds/<file>] [--kev-file /app/feeds/<file>]` | Refresh EPSS and CISA KEV data now: downloads the feeds, or loads them from files on air-gapped servers. Copy the files into `deploy/feeds/` on the host: inside the container that folder is `/app/feeds/` (e.g. `--epss-file /app/feeds/epss_scores-current.csv.gz`). | yes (intelligence) |
| `bootstrap` | Re-create the reference data (built-in roles, SLA configurations, risk models, environments, scanners, built-in end-of-support entries, built-in regulations, optional features) if missing. Idempotent; install and upgrade run it. *(1.1.16)* It also fills the empty jurisdiction, description and reference of the built-in regulations; it renames and deletes no regulation. *(2.0.0)* It renames the built-in fix guide **General Mitigation Policy** to **General fix guide** where nobody changed it, and after going back to 1.1.x and upgrading again it merges the roles Reader, API_Importer and Writer that 1.1.x added again into Viewer, Uploader and Analyst (recorded in the audit log). | adds missing rows (and fills empty regulation fields; 2.0.0: the fix guide's name and the merged roles) |
| `recompute_end_of_life [--asset ID] [--check "OS text"]` | Recompute now which assets run an operating system past its end of support (Settings › Risk & matching › End of support (EOS/EOL)) and create, close or reopen their "Unsupported operating system" findings, as the daily job does (it runs once a day, checked every hour by the `beat` service). Use it after restoring a backup, or when an asset's end-of-life badge looks wrong. `--asset` (repeatable): only those assets. `--check`: only print which entry an operating system text matches (e.g. `--check "Windows Server 2012 R2 Standard"`), nothing is changed. Idempotent: running it twice changes nothing more; risk-accepted findings are never touched. | yes (asset state, findings) |
| `prune_location_links [--asset ID] [--apply]` *(new in 1.1.30)* | List the locations (host names, IP addresses, URLs …) still linked to an asset although no finding of the asset reports them any more. Before 1.1.30, deleting a scan or an assessment left these links behind; since 1.1.30 deleting findings, scans and assessments removes them. Links from the asset inventory and links added through the API since 1.1.30 are never listed. A location added through the API before 1.1.30 looks the same as a leftover: check the list before you remove anything. Without `--apply` nothing is changed; `--apply` removes the links listed (the locations themselves stay, with their other links). `--asset` (repeatable): only those assets. | only with `--apply` (links between assets and locations) |
| `check_software [--item ID] [--no-lookups] [--force-lookups]` *(new in 1.1.15)* | Check the software inventory (Scope › Software) against NVD now, as the daily job does (it runs once a day, checked every hour by the `beat` service): look the products up in NVD, match every version against the affected versions and the CISA KEV list, and create, close or reopen the software check's findings when **Create findings from software matches** is on (Settings › Risk & matching › Software check). `--item` (repeatable): only those software items. `--no-lookups`: match with the NVD data at hand, without asking NVD (servers without internet access). `--force-lookups`: ask NVD again about every product, even those looked up this week (at most 200 products per run, 6 seconds apart without an NVD API key). Idempotent; risk-accepted findings are never touched. | yes (matches, findings) |
| `import_nvd_files <file> [<file> …]` *(new in 1.1.15)* | Load NVD JSON 2.0 feed files (`nvdcve-2.0-YYYY.json` or `.json.gz`, from the NVD data feeds page) on servers that cannot reach NVD, so the software inventory knows which versions each CVE affects. Copy the files into `deploy/feeds/` on the host: inside the container that folder is `/app/feeds/` (e.g. `import_nvd_files /app/feeds/nvdcve-2.0-2024.json.gz /app/feeds/nvdcve-2.0-2025.json.gz`). Files too large to upload in Settings › Risk & matching › Software check (200 MB) go this way. The software is checked again afterwards. *(1.1.16)* Each file is listed in Settings › Risk & matching › Software check › NVD feed files with **By** **Command line**, as an upload is. | yes (NVD data) |
| `showmigrations --plan` | The database schema migrations and whether each is applied (`[X]`). The `api` service applies them when it starts. | no |
| `check --deploy` | Django's production configuration checks. | no |
| `purge_demo [--dry-run] [--yes] [--include-audit]` | Remove the demo organizations, users and data of an evaluation installation. | yes |
| `record_backup …` | Internal: called by `backup.sh` to record a finished backup for Settings › System status. | status only |

For `postgres` and `redis` maintenance use the commands in sections 5 and 6, not `manage.py shell`.

**2.0.0 to 2.2.6** add no management command. 2.0.1 to 2.0.4, 2.2.1 and 2.2.4 to 2.2.6 bring no migration either; the
migrations of 2.0.0, 2.1.0, 2.2.0, 2.2.2 and 2.2.3 are listed below. **1.1.30** adds one management command,
`prune_location_links` (above); its migrations add no table or column (below). **1.1.17 to 1.1.29** add no management
command. *(1.1.21)* `install_license` gained `--installation-id` and `--reset-clock`, which `./deploy/license.sh --id`
and `--reset-clock` run (section 2). 1.1.17, 1.1.20, 1.1.22, 1.1.25 and 1.1.26 change nothing in the database, and
1.1.27 was not released on its own: its migrations come with 1.1.28. The database changes of the others are migrations
that the `api` service applies when it starts after the upgrade;
`docker compose exec api python manage.py showmigrations core findings ingest insights integrations inventory software`
lists them:

* **2.2.3**: `core` 0027 (who confirms and approves controls: two settings) and `findings` 0022 (who has confirmed and
  approved a request). Both are quick.
* **2.2.2**: `findings` 0021 (the [controls](../findings/09-controls.md) of assets, and what they do to the risk of a
  finding). It changes no data that is there already, and it is quick in a large database too.
* **2.2.0**: `core` 0024 to 0026 (the optional feature **AI assistant**, which had no effect, is removed; the **Report
  logo** and the **Report accent colour**; the saved views of the findings list and the days of the SLA alerts);
  `findings` 0019 and 0020 (the factors of a finding's score, and which SLA alert a finding already had); `ingest` 0007
  (the values of a status column, and Excel files, in custom formats).
* **2.1.0**: `core` 0022 and 0023 (the SSO group mappings, and accounts that sign in with SAML); `findings` 0017 and
  0018 (the retests of findings); `integrations` 0008 (the event **Retest requested**).
* **2.0.0**: `core` 0020_legacy_api (the switch **1.x API for scripts (/api/v2/)**, on for an installation upgraded
  from 1.x, off for a new one) and 0021_role_names_and_unused_settings (the built-in roles Reader, API_Importer and
  Writer become Viewer, Uploader and Analyst, a custom role that already has one of these names becomes
  `<name> (custom)`, recorded in the audit log; the optional features get the menu's names where they still have
  the 1.x names; the three unused settings are only left out of the page and the API, their columns stay);
  `findings` 0016_needs_action_label and `inventory` 0019_needs_action_label (the risk band **Needs action**);
  `insights` 0015_needs_action_title (the starter tile **Needs action**); `integrations` 0007_payload_format (the
  **Payload format** of outbound webhooks and ticketing: 1.x for those that exist, 2.0 for new ones); `inventory`
  0020_no_quick_acceptance (quick acceptance is turned off on every asset). The columns added are
  `legacy_api` (system settings) and `payload_format` (outbound webhooks and ticketing).
* **1.1.30**: `insights` 0013_grade_titles (the two asset tables of the starter dashboard get back the titles **Top 10
  Graded Assets** and **Bottom 10 Graded Assets**, where they are still as 1.1.29 named them) and
  0014_software_starter_text (the description of the starter dashboard **Software** names the setting as the menu
  does, where it is still as shipped); `inventory` 0018_location_link_manual (a location's link to an asset can be
  marked as added by hand). None adds a table or a column or changes other data.
* **1.1.29**: `core` 0019_own_names (the feature flags described in the new words); `findings` 0014_own_names (the
  status history in the new words) and 0015_risk_decision_words (the new descriptions of the risk decisions); `ingest`
  0006_scanner_names (one scanner per parser: the scans, findings and saved filters of the merged names move to it);
  `insights` 0012_own_names (the new names of the built-in Insights pages and of starter widgets, where they are still
  as shipped); `integrations` 0006_own_names (the labels of the notification events); `inventory` 0017_own_names (the
  merged assessment statuses, the assets of the platform "web service" moved to "API or web service", and the new
  labels of the built-in options). None adds a table or a column.
* **1.1.28**, with the changes of 1.1.27: `core` 0018_ownership_checked_on (the day of the last nightly ownership
  check); `findings` 0011_owner_routing_database_owner (a **Database** route to a team becomes **Database owner**,
  with that team as its fallback team), 0012_owner_source_without_owner (findings with neither an owner team nor an
  assignee are marked **Not set**, so that routing can reach them) and 0013_reclassify_code_scanner_findings (the open
  findings of code and dependency scanners whose category was worked out automatically are classified again); `ingest`
  0005_connectorrecord_owner_problem (why a connector record's owner could not be applied); `insights`
  0009_dashboard_starter_key and 0010_dashboard_removed (1.1.27: renaming, deleting and restoring the built-in
  dashboards) and 0011_ownership_starter_no_owner (the new numbers of the **Ownership** dashboard); `inventory`
  0014_asset_category (1.1.27: the category of every asset), 0015_owner_roles_v2 (the **Database owner**, the
  **Business owner**, where each owner came from and the default owner rules; the owners held before are recorded as
  set by hand) and 0016_ownership_pending_since (since when an asset waits for its owners and routing, for the check
  **Owners and routing**). The findings are updated in batches; see
  [Upgrade notes](../upgrade-notes.md#upgrading-to-1128) for how long it takes.
* **1.1.24**: `findings` 0008_owner_routing (the routes of **Vulnerability routing**, and how each finding got its
  owner), 0009_owner_source_manual (findings that already had an assignee or an owner team count as set by hand) and
  0010_reclassify_software (installed programs move from the category **Application** to **Software**, unless the
  category was set by hand); `inventory` 0013_asset_owner_roles (the **Server owner** and **Application owner** of
  assets).
* **1.1.23**: `insights` 0007_end_of_life_widgets_servers_only (the widgets of the starter dashboard **End of life
  (EOS/EOL)** count servers, where a widget is still as shipped) and 0008_servers_software_applications_starters (the
  starter dashboards **Servers**, **Software** and **Application vulnerabilities**); `inventory`
  0012_asset_mac_addresses_os_sources (the MAC addresses of assets, and operating systems from an upload or an
  inventory connector); `software` 0002_softwareitem_source_connector (software added by a connector).
* **1.1.21**: `core` 0015_role_short_menu (**Short menu** of roles), 0016_license_seen_on (the latest date seen, by
  which license dates are judged) and 0017_installation_id (the Installation ID, and the clock reset requests and
  codes); `insights` 0006_insights_page_visibility (**Visible to** of Insights pages).
* **1.1.19**: `core` 0014_landing_path_home (the landing page `/dashboard`, which was not a page, becomes Home, `/`;
  another landing page is kept).
* **1.1.18**: `insights` 0005_insights_pages (the Insights menu, filled with the built-in pages).

**Leftover location links (1.1.30).** `prune_location_links` lists one line per link, for example
`srv01.example.com (#21): IP address 192.0.2.15`, and ends with `2 links on 1 assets have no finding. Nothing changed:
run again with --apply to remove them.`; with nothing to remove it answers `No links without findings.` Check the list
first: a location added to an asset through the API before 1.1.30 is listed too. Then run it with `--apply`, with `--asset` for
the assets whose links should all go; it answers `Removed 2 links on 1 assets.` An unknown asset id stops the command
before it changes anything (`No asset with id 99.`):

```bash
docker compose exec api python manage.py prune_location_links
```

```bash
docker compose exec api python manage.py prune_location_links --asset 21 --apply
```

**1.1.16** adds no management command. Its two database changes are migrations that the `api` service applies when it
starts after the upgrade: `docker compose exec api python manage.py showmigrations inventory advisories` lists them
(`inventory` 0011_changeplan_kind, which records whether a change plan is an endpoint upload, and `advisories`
0004_nvd_file_import_source, which records whether an NVD feed file was uploaded or loaded with the command). The new
regulations are added by `bootstrap` when the `api` service starts: nothing is renamed or deleted
([Business context](../assets/06-business-context.md#after-upgrading-to-1116)).

**1.1.15** adds two management commands, `check_software` and `import_nvd_files` (below). Its database changes (the
software inventory, NVD's affected-version data, the endpoint fields, normalized asset types, the starter **Endpoints**
dashboard) are migrations that the `api` service applies when it starts after the upgrade:
`docker compose exec api python manage.py showmigrations inventory advisories software insights` lists them
(`inventory` 0009 and 0010, `advisories` 0003, `software` 0001, `insights` 0004). `inventory` 0010 stores the asset
types as standard types (host, VM, laptop, workstation … become `server` or `endpoint`); it writes no log line, and
it cannot be undone: the original spelling is not kept. The software check's settings are changed in the web interface
(**Settings › Risk & matching › Software check**) or the API, not on the server.

**Software check (1.1.15).** `check_software` answers with what it did, for example `8 items checked; 6 affected.`,
with `12 products looked up in NVD, 0 failed` when it asked NVD and, when findings from software are on, the findings
`created`, `closed`, `reopened`, `marked duplicate` and `kept (risk accepted, false positive or out of scope)`. When
NVD cannot be reached it adds `NVD lookups stopped: <reason>`; when there is no NVD feed, or it is switched off, it
says so (for example `The NVD feed is switched off (Settings › Advisory feeds), so Yaqiz does not look products up in
NVD.`). A check already running stops the command (`A software check is running already; try again when it is
done.`), and an unknown id stops it before it changes anything (`No software item with id 99.`):

```bash
docker compose exec api python manage.py check_software --no-lookups
```

```bash
docker compose exec api python manage.py check_software --item 12 --force-lookups
```

On a server without internet access, copy NVD's yearly feed files into `deploy/feeds/` in the installation folder
(the `api` container reads that folder as `/app/feeds/`, read-only), then load them:

```bash
ls -lh deploy/feeds/
```

```bash
docker compose exec api python manage.py import_nvd_files /app/feeds/nvdcve-2.0-2024.json.gz /app/feeds/nvdcve-2.0-2025.json.gz
```

Each file answers with a line such as `nvdcve-2.0-2025.json.gz: 14820 CVEs with 61237 affected-version criteria.`
(`, 12 rejected CVEs removed` when the file marks CVEs as rejected). A file that is not there answers
`/app/feeds/<file>: no such file.`, and the command ends with `1 of 2 files could not be loaded.` (exit status 1); the
other files are loaded. Loading the same file again counts 0 criteria: only new or changed criteria are written.

*(1.1.16)* Each file loaded with the command is listed on **Settings › Risk & matching › Software check** under **NVD
feed files**, with its status, CVE and criteria counts and time, and **By** shows **Command line**; a loaded file counts
in **NVD feed files loaded**. A file that cannot be read is listed as **Failed** with the reason the command prints,
for example `nvdcve-2.0-2025.json.gz: The file is damaged: it could not be unpacked (gzip).` A load stopped with Ctrl+C
is listed as **Failed** with "The load was stopped before the end." A file that is not there is not listed. Loads made
with the command before 1.1.16 left no record and are not listed; their data is in use. See
[Software check](../administration/09-software-check.md#servers-without-internet-access).

**1.1.14** adds no management command. Its database changes (application identifiers and inventory addresses on assets,
the IP addresses of asset descriptions, the aging methodology, background match checks, the new widgets of the starter
end-of-life dashboard) are migrations that the `api` service applies when it starts after the upgrade:
`docker compose exec api python manage.py showmigrations inventory findings ingest insights` lists them
(`inventory` 0007 and 0008, `findings` 0007, `ingest` 0004, `insights` 0003). The migration that turns IP addresses of
asset descriptions into IP addresses of their asset prints what it did in the log of the `api` service:

```bash
docker compose logs api | grep "IP addresses in asset descriptions"
```

It answers, for example, `IP addresses in asset descriptions: 42 became IP locations of 40 assets; 3 left to description
matching (in the descriptions of several assets); 1 skipped (already an IP location of another asset); 0 already IP
locations of their asset.` No line means that no description held an IP address. The vulnerability aging settings are
changed in the web interface (**Settings › Risk & matching › Vulnerability aging**) or the API, not on the server.

**End of life (1.1.13).** `recompute_end_of_life` answers with what it did, for example
`8 assets checked; 5 end-of-life; 5 findings created.`; a second run changes nothing more. It also restores missing
built-in entries of the end-of-support list. `--check` answers `Windows Server 2012 R2: end of support 2023-10-10
(built-in)` or `No enabled end-of-support entry matches.`; it reads the enabled entries and changes nothing:

```bash
docker compose exec api python manage.py recompute_end_of_life --check "Microsoft Windows Server 2012 R2 Standard"
```

```bash
docker compose exec api python manage.py recompute_end_of_life --asset 21 --asset 22
```

An unknown asset id stops the command before it changes anything (`No asset with id 99.`). Why a server is not
flagged, or why its finding did not close, is in [5. Troubleshooting](05-troubleshooting.md#numbers-that-look-wrong).

---

## 4. Services, logs and resources (`docker compose`)

| Task | Command |
|---|---|
| Services, their state and health | `docker compose ps` |
| Logs of one service (last hour) | `docker compose logs --since 1h api` |
| Follow logs live (Ctrl+C stops) | `docker compose logs -f --tail 100 worker` |
| Only errors, all application services | the first command below the table |
| Web server access and errors | `docker compose logs --since 1h web` |
| Restart one service | `docker compose restart api` (also `web`, `worker`, `beat`) |
| Start all services / apply a changed `.env` | `docker compose up -d` |
| Stop all services (data is kept) | `docker compose stop` |
| CPU and memory per container | `docker stats --no-stream` |
| Disk space used by Docker | `docker system df` and `df -h /var/lib/docker` |
| Image versions in use | `docker compose images` |
| Open a shell in the application container | `docker compose exec api sh` |
| Why a SAML sign-in did not complete *(new in 2.2.1)* | the second command below the table |

```bash
docker compose logs --since 24h api worker beat | grep -E 'ERROR|CRITICAL|Traceback|(Error|Exception): '
```

```bash
docker compose logs --since 10m api | grep SAML
```

The application writes its logs to standard output: `docker compose logs` is the log. Set `YQ_LOG_LEVEL=DEBUG` in
`.env` and run `docker compose up -d` for more detail; set it back to `INFO` afterwards.

**Logs for a log platform** *(new in 2.2.0)*. Two settings in `.env`, applied with `docker compose up -d`, change how
the `api` service writes its log. Without them, it stays plain text:

| Setting | What it does |
|---|---|
| `YQ_LOG_FORMAT=json` | Writes one JSON object per line, with `timestamp` (UTC), `level`, `logger`, `message` and `request_id`, and with `exception` when there is one |
| `YQ_LOG_SYSLOG=siem.example.com:514` | Also sends these lines to a syslog server, over UDP (port 514 when you name none): as JSON when `YQ_LOG_FORMAT=json` is set, otherwise as plain text. They are not encrypted on the way and can hold user names, so use it only inside a network you trust |

* They cover what the application itself logs in the `api` service. The line for each web request in the same log, and
  the logs of the other services, `worker` and `beat` included, keep their format and are not sent to the syslog server:
  collect them from Docker, as before.
* `request_id` is the same in every line of one request, and the answer to the request has it in the header
  `X-Request-ID`. A script or a proxy that sends this header sets the id itself.
* `./deploy/status.sh` and the first command above find the errors in both formats.

---

## 5. Database (bundled PostgreSQL)

Read-only checks; with an external database, run the same SQL with `psql` on that server.

| Task | Command |
|---|---|
| Is the database accepting connections? | `docker compose exec postgres pg_isready -U yaqiz -d yaqiz` |
| Version | `docker compose exec postgres psql -U yaqiz -d yaqiz -c "select version();"` |
| Database size | `docker compose exec postgres psql -U yaqiz -d yaqiz -c "select pg_size_pretty(pg_database_size('yaqiz'));"` |
| Largest tables | `docker compose exec postgres psql -U yaqiz -d yaqiz -c "select relname, pg_size_pretty(pg_total_relation_size(relid)) from pg_catalog.pg_statio_user_tables order by pg_total_relation_size(relid) desc limit 10;"` |
| Open connections by state | `docker compose exec postgres psql -U yaqiz -d yaqiz -c "select state, count(*) from pg_stat_activity group by state;"` |
| Long-running queries | `docker compose exec postgres psql -U yaqiz -d yaqiz -c "select pid, now() - query_start as running, left(query, 80) from pg_stat_activity where state = 'active' order by running desc;"` |

The database user and name are `YQ_DATABASE_USER` and `YQ_DATABASE_NAME` in `.env` (default `yaqiz`). Do not change
data with SQL: use Yaqiz, or ask the vendor.

---

## 6. Background jobs and the queue

| Task | Command |
|---|---|
| Is the queue (Valkey) up? | `docker compose exec redis valkey-cli ping` (answers `PONG`) |
| Jobs waiting in the queue | `docker compose exec redis valkey-cli llen celery` |
| Is the worker alive? | `docker compose exec worker celery -A yaqiz inspect ping` |
| Jobs running now | `docker compose exec worker celery -A yaqiz inspect active` |
| Jobs reserved by the worker | `docker compose exec worker celery -A yaqiz inspect reserved` |
| Worker statistics | `docker compose exec worker celery -A yaqiz inspect stats` |
| Scheduler log (scheduled syncs, feeds, nightly jobs) | `docker compose logs --since 2h beat` |

A growing `llen celery` with a live worker means the worker is busy (large uploads); with no answer to `inspect ping`,
restart it: `docker compose restart worker`. Background scan uploads and connector syncs are listed in the application
too: Scope › Scans and Intake › Connected tools. *(2.2.0)* The worker also generates the reports: Workspace › Reports ›
Created shows whether one is queued, running, done or failed.

*(1.1.14)* The worker also runs **Check matches** of **Many assets** reports larger than `YQ_SYNC_IMPORT_MB`: while it
is busy, the page shows **Checking matches…** and, after a minute in the queue, points to **Settings › System status**.
A failed check is logged as `Background check of matches <id> failed`:

```bash
docker compose logs --since 1h worker | grep -i "check of matches"
```

---

## 7. Web address, TLS and connectivity

| Task | Command |
|---|---|
| Does the web address answer? | `curl -fsSk https://<host>/api/v3/health/` |
| Does the application reach its database and its queue? *(new in 2.2.0)* | `curl -sk https://<host>/api/v3/readiness/` (HTTP 200, or 503 with the check that failed) |
| Does the application run, whatever its database does? *(new in 2.2.0)* | `curl -sk https://<host>/api/v3/liveness/` |
| Certificate in use: names and validity | `openssl x509 -in deploy/certs/tls.crt -noout -subject -issuer -dates` |
| Certificate the browser receives | the first command below the table |
| Ports listening on the host | `ss -ltnp '( sport = :80 or sport = :443 )'` |
| The address Yaqiz expects (sign-in and links) | `grep -e '^YQ_SITE_URL=' -e '^YQ_ALLOWED_HOSTS=' .env` |
| Can the server reach a connector or ticketing tool? | `curl -sv https://<tool-host>/ -o /dev/null` on the host |
| Can the server read the metadata of the SAML identity provider? *(new in 2.2.1)* | `curl -sS -o /dev/null -w '%{http_code}\n' "<YQ_SAML_IDP_METADATA_URL>"` on the host: it must print `200` (Yaqiz does not follow a redirect) |
| Can the server reach NVD (software check lookups, 1.1.15)? | `curl -sv https://services.nvd.nist.gov/ -o /dev/null` on the host, then the last row of this table with `https://services.nvd.nist.gov/` |
| Is the mail server's port open? | `timeout 5 bash -c '</dev/tcp/<smtp-host>/587' && echo open` on the host (587, 465 or 25, as in `YQ_EMAIL_PORT`) |
| Does Yaqiz's mail reach the server? | `docker compose exec api python manage.py system_status --test-email you@example.com` (shows the mail server's answer) |
| Destinations Yaqiz blocks or allows on purpose | **Settings › System settings › Outbound connections** (internal destinations a superuser allowed); `grep '^YQ_OUTBOUND' .env` (`YQ_OUTBOUND_ALLOW`, `YQ_OUTBOUND_BLOCK_PRIVATE`) |
| Report files the Shared folder connector sees | `docker compose exec api ls -la /app/imports/` (on the host: `ls -la imports/`; the files must be readable by group 1001) |
| May Yaqiz connect to an address, and if not, why? | `docker compose exec -T api python manage.py shell -c "from apps.core import outbound; print(outbound.explain('https://<tool-host>/'))"` (checks only: nothing is sent) |

```bash
openssl s_client -connect <host>:443 -servername <host> </dev/null 2>/dev/null | openssl x509 -noout -subject -dates
```

A certificate from an internal CA, for a connector's server or an identity provider, goes in `deploy/ca/` as a `.crt`
file, then `docker compose restart api worker beat` (the containers read `deploy/ca/` when they start;
`docker compose up -d` alone does not restart them). *(2.2.5)* The file can be PEM or the binary format of Windows (DER).
Settings › System status names a file that Yaqiz cannot read, one that is not in use yet, and a certificate that a later
version will refuse ([Certificates of your own
authorities](05-troubleshooting.md#certificates-of-your-own-authorities-new-in-225)).

---

## 8. Backups on the host

| Task | Command |
|---|---|
| Next and last run of the nightly backup | `systemctl list-timers 'yaqiz-backup*'` |
| Log of the nightly backups | `journalctl -u yaqiz-backup.service --since "7 days ago"` |
| Backups on disk | `ls -lh backups/` (or the folder in `YQ_BACKUP_DIR`) |
| Check the settings / the newest backup | `./deploy/backup.sh --check` / `./deploy/backup.sh --verify` |
| Time zone of the schedule | `timedatectl` (`sudo timedatectl set-timezone Asia/Dubai`, then `sudo systemctl restart yaqiz-backup.timer`) |

Without systemd the schedule is in `/etc/cron.d/yaqiz-backup`.

---

## 9. Configuration (`.env`)

| Task | Command |
|---|---|
| Show the settings without secrets | `grep -v -e PASSWORD -e SECRET -e KEY -e TOKEN .env` |
| One setting | `grep '^YQ_SITE_URL=' .env` |
| Apply a changed setting | edit `.env`, then `docker compose up -d` (recreates the services whose settings changed) |
| Size up to which **Check matches** and direct uploads work while the browser waits (default 8 MB) | `YQ_SYNC_IMPORT_MB`, see below |
| What the interactive API documentation page serves *(new in 2.0.2)* | `YQ_API_DOCS`, see below |
| SAML single sign-on *(from 2.2.1 on)* | `YQ_SAML_*` ([Sign-in](../administration/02-sign-in.md#single-sign-on-saml-20)) |
| The OpenID Connect claim with a person's groups, for the SSO group mappings *(new in 2.1.0)* | `YQ_OIDC_GROUPS_CLAIM` (default `groups`; [SSO group mappings](../administration/02-sign-in.md#sso-group-mappings-new-in-210)) |
| Delete old generated reports *(new in 2.2.0)* | `YQ_REPORT_RETENTION_DAYS`, `YQ_REPORT_RETENTION_MAX`, see below |
| Logs as JSON, or to a syslog server *(new in 2.2.0)* | `YQ_LOG_FORMAT`, `YQ_LOG_SYSLOG`, section 4 |
| Calls of incoming webhooks that one address may make *(new in 2.0.3)* | `YQ_WEBHOOK_RATE` (default `120/min`); further calls get HTTP 429 |
| An SSVC decision with the score of each finding *(new in 2.2.0)* | `YQ_SSVC_MODE`, see below |

An upgrade does not add new settings to your `.env`: add the lines you need. `.env.example` in the installation folder
describes most of them.

**`YQ_SYNC_IMPORT_MB`** is the size of a report, in MB, up to which **Check matches** (**Many assets**) checks it and a
scan upload, in the browser or through the API, runs while the browser or the script waits (default `8`). A larger
report is uploaded in the background, and since 1.1.14 **Check matches** checks it in the background too (1.1.13 said
it "is too large to check matches here"). `.env` does not contain the setting until you add it. To raise it to 16 MB,
remove any earlier line, add the new one, and recreate the services:

```bash
sed -i '/^YQ_SYNC_IMPORT_MB=/d' .env
```

```bash
echo 'YQ_SYNC_IMPORT_MB=16' | tee -a .env
```

```bash
docker compose up -d
```

`docker compose exec api python -c "import os; print(os.environ.get('YQ_SYNC_IMPORT_MB', '8 (default)'))"` shows the
value the `api` service uses. A larger value keeps a web worker busy for longer with each such request: raise it in
small steps. Reports up to `YQ_MAX_UPLOAD_MB` (200 MB by default) are accepted either way.

**`YQ_API_DOCS`** *(new in 2.0.2)* chooses what the interactive API documentation at `/api/v3/docs/` serves: `swagger`
(the default) — Swagger UI with *Try it out*, which calls the live API as the person who is signed in; `redoc` — a
read-only reference with no *Execute* button; or `off` — no documentation or schema page, just a short notice. It
changes only the documentation page; the API and the web app are unaffected, and only people who are signed in can open
the page, in every case. Add it to `.env` the same way as `YQ_SYNC_IMPORT_MB` above (for example
`YQ_API_DOCS=redoc`) and run `docker compose up -d`.

**`YQ_REPORT_RETENTION_DAYS`** and **`YQ_REPORT_RETENTION_MAX`** *(new in 2.2.0, changed in 2.2.1)* delete generated
reports once a day: those older than so many days, and all but the newest so many of each user. `0`, the default of
both, is no limit: reports stay until somebody deletes them. On 2.2.0 the default was 90 days. A deleted report does not
come back; generate it again. For example, `YQ_REPORT_RETENTION_DAYS=365` keeps reports for a year.

**`YQ_SSVC_MODE`** *(new in 2.2.0)*: with `true`, the score factors that Yaqiz keeps with a finding (`score_factors` in
the API) also hold an SSVC decision, `Track`, `Track*`, `Attend` or `Act`, from the next time the finding is scored.
`GET /api/v3/findings/{id}/explain/` answers the decision whatever is set. Priority, risk and the pages of the web app
do not change ([SSVC decision](../administration/03-slas-and-prioritization.md#ssvc-decision)).

`.env` holds the secret key, the database password and the data keys: never send it; the support bundle contains the
safe settings. The settings are described in the installation guide (`docs/on-prem-installation.md` in the package),
section 9.

---

## 10. Common problems

| Symptom | Commands |
|---|---|
| The site does not open | `docker compose ps`; `docker compose logs --since 30m web api`; section 7 |
| "Bad Request (400)" when opening by IP or another name | add the name to `YQ_ALLOWED_HOSTS` in `.env`, then `docker compose up -d` |
| Sign-in loops or CSRF errors | `YQ_SITE_URL` must be exactly the address users type (scheme, host, port) |
| "Too many failed sign-in attempts" | **Unlock** on Settings › Users › the user *(2.0.0)*, or `docker compose exec api python manage.py unlock_account <username>` |
| Lost authenticator app | `docker compose exec api python manage.py reset_mfa <username>` |
| A SAML sign-in does not complete *(2.2.1)* | `docker compose logs --since 10m api`: the line with `SAML` says why; `docker compose exec api python manage.py system_status` names a setting that is wrong ([5. Troubleshooting](05-troubleshooting.md#saml-sign-in-does-not-complete)) |
| A script or pipeline gets 401 "Invalid token." or "Token expired." | the token was replaced, revoked or has expired, or *(2.0.3)* its owner changed their password (tokens are shown once and cannot be displayed again): create a new one under Profile › API token or on the service user's page, or `docker compose exec api python manage.py drf_create_token -r <username>`, and store it in the CI system |
| Scan uploads, or reports *(2.2.0)*, stay "queued" | section 6; `docker compose restart worker` |
| Generated reports older than 90 days are gone *(2.2.0)* | 2.2.0 deleted them: upgrade to 2.2.1 or later, or set `YQ_REPORT_RETENTION_DAYS=0` and run `docker compose up -d`; then generate the reports again |
| **Check matches** stays on **Checking matches…** (1.1.14: reports over `YQ_SYNC_IMPORT_MB` are checked by the worker) | section 6: `docker compose exec worker celery -A yaqiz inspect ping`, `docker compose restart worker`; or raise `YQ_SYNC_IMPORT_MB` (section 9) to check larger reports while the browser waits |
| **Check matches** says the report "is too large to check matches here" (1.1.13 and earlier) | **Import without checking**, or raise `YQ_SYNC_IMPORT_MB` (section 9); 1.1.14 checks such reports in the background |
| A server's end-of-life badge looks wrong | `docker compose exec api python manage.py recompute_end_of_life --check "<operating system>"`, then `recompute_end_of_life --asset <id>` (section 3) |
| A host name or address from a deleted scan still shows on the asset *(1.1.30)* | `docker compose exec api python manage.py prune_location_links --asset <id>` lists the links no finding reports (left by deletes before 1.1.30); check the list, then run it again with `--apply` (section 3) |
| Software shows no CVEs, or "NVD cannot be reached from this server" *(1.1.15)* | the server must reach `services.nvd.nist.gov` (section 7, Settings › System settings › Outbound connections); without internet access: `import_nvd_files` with the files in `deploy/feeds/`, then `check_software --no-lookups` (section 3) |
| An NVD feed file is too large to upload in Settings › Risk & matching › Software check *(1.1.15)* | copy it into `deploy/feeds/` and run `docker compose exec api python manage.py import_nvd_files /app/feeds/<file>` (section 3) |
| Scheduled syncs or feeds do not run | `docker compose ps beat`; `docker compose logs --since 2h beat` |
| Emails do not arrive | `docker compose exec api python manage.py system_status --test-email you@example.com` |
| Messages to Slack or Teams do not arrive *(2.2.5)* | Settings › System status: the check **Slack and Microsoft Teams**, then **Send a test message** ([5. Troubleshooting](05-troubleshooting.md#connectors-tickets-email-and-advisories)) |
| Disk full | `df -h`; `docker system df`; `du -sh backups/`; lower the retention: `./deploy/schedule-backups.sh --keep 7` |
| "View only" banner, or "No license is installed" / "license was not accepted" | `./deploy/license.sh` shows the status and the Installation ID; send the ID to your vendor and install the license with `./deploy/license.sh customer.lic` |
| `upgrade.sh` stops with "The installed license names no installation" or "… is for installation …, and this installation is …" *(1.1.25)* | nothing was changed: `./deploy/license.sh --id` shows the ID to send to your vendor; install the license you receive with `./deploy/license.sh new.lic`, or run the upgrade again with `--license new.lic`; `--license-later` upgrades anyway (view only until the license is installed) (section 2) |
| A service keeps restarting, and its log says "Yaqiz will not start: a protected file has been modified, so the license check cannot be trusted." *(1.1.22)* | `docker compose logs --since 10m api` lists the files; do not edit files inside the images: reinstall Yaqiz from your vendor's package (an upgrade over the same folder keeps the data). Contact your vendor if you did not change anything |
| "License verification is unavailable: …" | Yaqiz is view only because it cannot check any license: reinstall it from your vendor's package (an upgrade over the same folder keeps the data), and contact your vendor if the message stays |
| After any fix | `./deploy/status.sh` |

More symptoms, with the checks and fixes step by step, are in [5. Troubleshooting](05-troubleshooting.md). When the
cause is not clear, send `./deploy/support-bundle.sh`'s file to the vendor.

---

## 11. Exit status

| Command | 0 | 1 | Other |
|---|---|---|---|
| `backup.sh` | backup written (and copied) | failed, nothing written | 3: written, off-site copy failed |
| `check-package.sh` *(2.2.5)* | the package is good | it is not, or it cannot be checked; the message says why | |
| `system_status --strict` | no errors | a check reports an error | 2: the test email was refused (`--test-email`) |
| `check_software`, `import_nvd_files` *(1.1.15)* | done | a software item could not be checked, a check was already running, or a file could not be loaded (the last line says which) | |
| `install.sh`, `upgrade.sh`, `restore.sh` | done | stopped; the message says why. Options, settings and the backup to restore are checked before anything changes. A failure after an upgrade switched over leaves the new version in place (go back as in the installation guide, Upgrades, or restore the backup taken before it); a failed restore leaves the safety backup in `<backup folder>/pre-restore-<time>`. Then `./deploy/status.sh` and `docker compose logs` | |
