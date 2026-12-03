# Installation

[Documentation](README.md) › Installation

How to install Yaqiz on your own server, upgrade it, run it day to day and renew its license. Yaqiz is installed on
**your own Linux server or VM, inside your network**; the whole installation takes about 15 minutes.

* [Before you start](#before-you-start)
* [Install, step by step](#install-step-by-step)
* [Upgrade](#upgrade)
* [Operations](#operations)
* [Licenses](#licenses)

## Before you start

### What you receive from your vendor

| | |
|---|---|
| 🔗 **The releases page** | Where you download the installation package: the newest version is always under [Releases › Latest](https://github.com/0peng/yaqiz-releases/releases/latest) |
| 🔑 **Your license file** | `your-company.lic`, sent to you separately. It names your organization, the expiry date and your limits |

### What you need

| Item | Requirement |
|---|---|
| Server | Linux **x86_64**: Ubuntu 22.04 / 24.04, RHEL / Rocky 9 or Debian 12 (a VM is fine) |
| Size | 4 vCPU, 8 GB RAM, 50 GB disk (more disk for several hundred thousand findings) |
| Software | **Docker Engine 24+** with the **Compose** plugin |
| Network | A DNS name for the server (e.g. `vm.example.com`); inbound TCP **443** and **80**. Internet access is **not** required (outbound HTTPS is only needed for the optional vulnerability and advisory feeds and for cloud tools) |
| Certificate | Your TLS certificate (full chain) and private key, or a self-signed one for a trial |
| Time | Server clock synchronized (NTP) |
| Access | `root` or `sudo` on the server |

To prepare the server with your IT team, use the pre-installation checklist in the package:
`docs/pre-installation-checklist.md`. It lists everything to have ready before the installation day.

## Install, step by step

### 1. Prepare the server

Install Docker with the Compose plugin. On Ubuntu or Debian with internet access:

```bash
curl -fsSL https://get.docker.com | sudo sh
```

On RHEL / Rocky follow the [Docker installation guide](https://docs.docker.com/engine/install/); on an air-gapped
server, install Docker from your internal package mirror. Then check it:

```bash
docker version && docker compose version
```

### 2. Download the release

Run all the following commands in the same terminal. Set the version you are installing (the newest one is shown on
the [Releases page](https://github.com/0peng/yaqiz-releases/releases/latest)):

```bash
VERSION=1.1.16
```

**Server with internet access** — download both files directly on the server:

```bash
curl -LO https://github.com/0peng/yaqiz-releases/releases/download/v$VERSION/yaqiz-$VERSION-onprem.tar.gz
```

```bash
curl -LO https://github.com/0peng/yaqiz-releases/releases/download/v$VERSION/yaqiz-$VERSION-onprem.tar.gz.sha256
```

**Air-gapped server** — download both files from the [Releases page](https://github.com/0peng/yaqiz-releases/releases/latest)
on a computer with internet access, then copy them to the server with your approved transfer method (USB drive, file
share, SCP).

Copy your license file to the server as well, for example to your home folder.

### 3. Verify and extract

```bash
sha256sum -c yaqiz-$VERSION-onprem.tar.gz.sha256
```

It must print `OK` (on macOS: `shasum -a 256 -c …`). Extract into the installation folder — keep this folder, upgrades
are done in the same place:

```bash
sudo mkdir -p /opt/yaqiz && sudo tar xzf yaqiz-$VERSION-onprem.tar.gz --strip-components=1 -C /opt/yaqiz
```

### 4. Add your TLS certificate

```bash
sudo cp fullchain.pem /opt/yaqiz/deploy/certs/tls.crt && sudo cp private.key /opt/yaqiz/deploy/certs/tls.key && sudo chmod 600 /opt/yaqiz/deploy/certs/tls.key
```

For a trial without a certificate, skip this step and use `--tls self-signed` below. If Yaqiz must trust an internal
CA (LDAPS, internal Jira or GitLab, a TLS-inspecting proxy), copy those CA certificates to
`/opt/yaqiz/deploy/ca/*.crt`.

### 5. Install with your license

```bash
cd /opt/yaqiz && sudo ./deploy/install.sh --host vm.example.com --tls provided --offline yaqiz-$VERSION-images.tar.gz --license ~/your-company.lic \
  --admin-email secops@example.com --smtp-host mail.example.com --smtp-user yaqiz --smtp-from yaqiz@example.com --smtp-test secops@example.com
```

The installer checks every option first, generates random secrets, loads the container images, starts the platform,
waits until it is healthy, installs the license, schedules the nightly backup, sends the test email and finally prints
the address, the administrator password and the **system status**: what is configured and what still needs attention.
It asks for the mail server's password (it is never typed on the command line). A first installation takes a few
minutes.

| Option | Meaning |
|---|---|
| `--host NAME` | The DNS name users open in the browser |
| `--tls provided` / `self-signed` | Use your certificate from step 4, or generate a self-signed one |
| `--https-port N` / `--http-port N` | Different ports (default 443 / 80) |
| `--offline FILE` | Load the container images from the package (no internet needed) |
| `--no-build` | Use the images already loaded: for running the installer again later to change options, as in [Operations](#operations) (the package contains no sources to build images from) |
| `--license FILE` | Install your license as part of the installation |
| `--admin-email ADDRESS` | Email address of the initial administrator |
| `--smtp-host NAME` with `--smtp-from`, `--smtp-user`, `--smtp-port`, `--smtp-security` | Your mail server, for notifications and the triage rules' emails |
| `--smtp-test ADDRESS` | Send a test email; the installation fails if your mail server refuses it |
| `--db-host NAME` with `--db-name`, `--db-user`, `--db-sslmode` | Your own PostgreSQL 14–19 server instead of the bundled database |
| `--time-zone NAME`, `--backup-time HH:MM`, `--backup-keep N` | Time zone (default: the server's), the time of the nightly backup (02:30) and how many backups to keep (14) |
| `--backup-dir PATH` with `--backup-target share`, `--backup-encrypt-to KEY`, `--backup-offsite USER@HOST:PATH` with `--backup-offsite-key FILE` | Write the backups to a mounted share, encrypt them, copy them to another server (see [Operations](#operations)) |

### 6. Sign in and start using Yaqiz

1. Open `https://vm.example.com` and sign in as **admin** with the printed password (also `YQ_ADMIN_PASSWORD` in
   `/opt/yaqiz/.env`).
2. **Profile › Change password**, then **Profile › Two-step verification**.
3. **Settings › License** shows who the installation is licensed to, the expiry date and the usage.
4. **Settings › System Status**: fix anything it lists, and send a test email.
5. Connect **LDAP / Active Directory** or **single sign-on**, and create users, groups and roles. To give a team a
   role on many assets at once, tick them on **Inventory › Assets › All** and click **Assign owner…**.
6. Bring in findings:
   - connect your tools under **Connect › Upstream**: the tool catalog lists all 143 tools, with 47 API connectors,
     from Qualys, Rapid7 and Tenable to Microsoft Defender, Wiz and AWS Security Hub, and report-file collection from
     a web server, a shared folder, S3 or your CI pipelines;
   - upload scanner reports under **Connect › Import › Add Findings**. For a report that covers many servers, or a
     findings spreadsheet with an **Asset** column, choose **Many assets**: each finding goes to its own asset;
   - or send results from CI/CD with an API token.
7. **Settings › Risk & Matching › Advisory Feeds**: add the products and vendors you run to the watchlist, then
   subscribe to the advisory alerts under **Settings › Notifications › Personal** (for Slack, Teams and webhooks:
   **Settings › Notifications › System**). The feeds need outbound HTTPS to `www.cisa.gov`, `services.nvd.nist.gov`,
   `api.github.com` and the RSS feeds you turn on.
8. Keep the nightly backups off the server: write them to a share, or copy them, encrypted, to another server (see
   [Operations](#operations)).

The complete guide — sizing, TLS, LDAP and single sign-on settings, private CAs, external PostgreSQL, backups and
troubleshooting — is **`docs/on-prem-installation.md`** inside the package. Every command for operating and
troubleshooting the server is in **`docs/cli-reference.md`**, also inside the package.

**Using Yaqiz day to day?** The **[user guide](user-guide/README.md)** walks through the application with
screenshots: signing in, organizing assets, importing scanner reports and Excel / Word findings, triaging findings,
advisories, automating with triage rules and tickets, dashboards and reports, and administration.

## Upgrade

Upgrades are done in the installation folder. Your settings, certificates, data, backups and license are kept, and
the upgrade takes a backup first.

1. **Read the release notes** of the new version on its release page and, if you skip versions, the
   [upgrade notes](upgrade-notes.md): they start with a table of what each version asks of you.
2. **Download and verify** the new version as in [steps 2 and 3](#2-download-the-release).
3. **Extract it over your installation folder and upgrade:**

   ```bash
   VERSION=1.1.16
   ```

   ```bash
   sudo tar xzf yaqiz-$VERSION-onprem.tar.gz --strip-components=1 -C /opt/yaqiz
   ```

   ```bash
   cd /opt/yaqiz && sudo ./deploy/upgrade.sh --offline yaqiz-$VERSION-images.tar.gz
   ```

4. **Reload** the browser tabs that were open during the upgrade, and check **Settings › System Status**.

Each release page also lists the exact commands for that version. Afterwards you can delete the previous
`yaqiz-<old version>-images.tar.gz` to free disk space. Coming from **1.1.7 or earlier**, the upgrade also moves the
bundled database to PostgreSQL 19: check the free disk space first (see
[Upgrading to 1.1.8](upgrade-notes.md#upgrading-to-118)). Going back to the previous version is described in
`docs/on-prem-installation.md`, section 7, in the package.

## Operations

Run these in `/opt/yaqiz`:

| Task | Command |
|---|---|
| Status, configuration check and recent errors | `sudo ./deploy/status.sh` (the same as **Settings › System Status**) |
| Every command for operating and troubleshooting | `sudo ./deploy/help.sh` (one topic: `sudo ./deploy/help.sh backup`, or `database`, `queue`, `tls`, …), explained in **`docs/cli-reference.md`** in the package and in the [support guide](support/01-server-commands.md). Every script answers `--help` without changing anything |
| Backup (database, files, settings, certificates), checked after writing | Nightly by default; now: `sudo ./deploy/backup.sh --keep 14` |
| Check the backup settings / check a backup | `sudo ./deploy/backup.sh --check` / `sudo ./deploy/backup.sh --verify` (add `--identity <key file>` to also read the content of an encrypted backup) |
| Encrypt the backups | `sudo ./deploy/backup.sh --new-key yaqiz-backup.key` creates a key pair (keep the key file off the server), then `sudo ./deploy/install.sh --host vm.example.com --no-build --backup-encrypt-to age1…` with the public key it prints (`--no-build`: use the images already loaded) |
| Backups on a share, or copied to another server | `sudo ./deploy/install.sh --host vm.example.com --no-build --backup-dir /mnt/backup/yaqiz --backup-target share`, or `… --backup-offsite user@host:/path --backup-offsite-key FILE` (only encrypted backups leave the server: encrypt them first) |
| Change or stop the nightly backup | `sudo ./deploy/schedule-backups.sh --time 01:00 --keep 30` / `--remove` |
| Restore a backup | `sudo ./deploy/restore.sh backups/<timestamp>` (an encrypted backup: `--identity <key file>`; on another server, copy `YQ_DATA_KEYS` into its `.env` first) |
| Remove the two-step verification of the only administrator (lost phone) | `sudo docker compose exec api python manage.py reset_mfa <username>` (other accounts: **Reset MFA** on the user's page) |
| License status / install a renewal | `sudo ./deploy/license.sh` / `sudo ./deploy/license.sh renewal.lic` (or **Settings › License**) |
| Support bundle for your vendor (passwords and secrets removed) | `sudo ./deploy/support-bundle.sh` |
| Logs | `sudo docker compose logs -f api worker` |

**Running `install.sh` again** to change an option keeps your data, certificate and every setting you do not give
again, except four: give the same `--host` as before, and `--tls`, `--http-port` and `--https-port` if you installed
with them; left out, they return to their defaults (a self-signed certificate if none is installed, ports 80 and 443).

**Maintenance windows.** **Settings › System Settings › General › Read-only mode** pauses all changes by users other
than superusers. Everyone can still sign in, view and export, and a banner explains why changes are paused.

## Licenses

Licenses are checked on your server, offline. Administrators are reminded 30 days before expiry; after expiry and a
grace period Yaqiz becomes read-only — nothing is ever deleted, everything stays visible and exportable, and installing
the renewed license restores full access immediately.

**A renewed license, or more users and assets:** your vendor sends you a new license file. Install it under
**Settings › License**, or on the server — it takes effect immediately, without a restart:

```bash
cd /opt/yaqiz && sudo ./deploy/license.sh ~/renewal.lic
```

See [License](administration/05-license.md) for what the license page shows and what the limits block.

## Related

* [Upgrade notes](upgrade-notes.md)
* [Server commands](support/01-server-commands.md)
* [Troubleshooting](support/05-troubleshooting.md)
* [System status and audit log](administration/06-system-status-and-audit.md)
