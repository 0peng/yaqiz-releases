# Installation

[Documentation](README.md) › Installation

How to install Yaqiz on your own server, license it, upgrade it, run it day to day and renew its license. Yaqiz is installed on
**your own Linux server or VM, inside your network**; the whole installation takes about 15 minutes.

* [Before you start](#before-you-start)
* [Install, step by step](#install-step-by-step)
* [Kubernetes](#kubernetes)
* [Upgrade](#upgrade)
* [Operations](#operations)
* [Licenses](#licenses)

## Before you start

### What you receive from your vendor

| | |
|---|---|
| 🔗 **The releases page** | Where you download the installation package: the newest version is always under [Releases › Latest](https://github.com/0peng/yaqiz-releases/releases/latest) |
| 🔑 **Your license file** | `your-company.lic`, issued for your installation once you send its **Installation ID** (step 6). It names your organization, the installation, the expiry date and your limits |

### What you need

| Item | Requirement |
|---|---|
| Server | Linux **x86_64** that its makers still correct, for example Ubuntu 24.04 or 26.04, Debian 13, RHEL or Rocky Linux 9 (a VM is fine) *(changed in 2.2.5)* |
| Size | 4 vCPU, 8 GB RAM, 50 GB disk (more disk for several hundred thousand findings) |
| Software | **Docker Engine 29** with the **Compose** plugin 2.17 or newer *(changed in 2.2.5)*, `bash`, `tar` and `openssl` |
| Browsers | Chrome or Edge 111, Firefox 128, Safari 16.4, or newer *(new in 2.2.5)* |
| Network | A DNS name for the server (e.g. `vm.example.com`); inbound TCP **443** and **80**. Internet access is **not** required (outbound HTTPS is only needed for the optional vulnerability and advisory feeds, for cloud tools, and for messages to Slack and Teams) |
| Certificate | Your TLS certificate (full chain) and private key, or a self-signed one for a trial |
| Time | Server clock synchronized (NTP) |
| Access | `root` or `sudo` on the server |

*(Changed in 2.2.5)* The versions of Linux and of the Docker Engine above still get corrections of weaknesses. What ran
with 2.2.4 still runs, but check yours:

* **Docker** corrects weaknesses only in version 29. Older ones from 24 on are not refused. A Docker that comes with
  your Linux system is fine as long as the makers of this system correct it.
* **Browsers** that worked with 2.2.4 still work. The versions above are the oldest ones that a later version of Yaqiz
  will work with. They are from 2023 and 2024: keep your browsers up to date.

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
VERSION=2.2.6
```

**Server with internet access** — download the three files directly on the server: the package, its checksum and,
*new in 2.2.5*, its signature:

```bash
curl -LO https://github.com/0peng/yaqiz-releases/releases/download/v$VERSION/yaqiz-$VERSION-onprem.tar.gz
```

```bash
curl -LO https://github.com/0peng/yaqiz-releases/releases/download/v$VERSION/yaqiz-$VERSION-onprem.tar.gz.sha256
```

```bash
curl -LO https://github.com/0peng/yaqiz-releases/releases/download/v$VERSION/yaqiz-$VERSION-onprem.tar.gz.sig
```

**Air-gapped server** — download the three files from the [Releases
page](https://github.com/0peng/yaqiz-releases/releases/latest) on a computer with internet access. If 2.2.5 or a newer
version is not installed yet, also get the public key there (step 3). Then copy them to the server with your approved
transfer method (USB drive, file share, SCP).

### 3. Verify and extract

The checksum shows that the download is complete:

```bash
sha256sum -c yaqiz-$VERSION-onprem.tar.gz.sha256
```

It must print `OK` (on a Mac: `shasum -a 256 -c …`).

*(New in 2.2.5)* The signature shows that your vendor made the package and that nobody changed it. Check it before you
unpack the package. How you do it depends on what is installed:

**First installation, or 2.2.4 or older is installed.** Get the public key
[yaqiz-release.pub](../yaqiz-release.pub) from this repository:

```bash
curl -LO https://raw.githubusercontent.com/0peng/yaqiz-releases/main/yaqiz-release.pub
```

The next command shows the checksum of this key. Compare it with the one on the [release
page](https://github.com/0peng/yaqiz-releases/releases/latest), and with the one that your vendor gives you in another
way, for example by e-mail or by phone. If you do not have it yet, ask your vendor for it before you go on:

```bash
sha256sum yaqiz-release.pub
```

Then check the package. The command must answer `Verified OK`:

```bash
openssl dgst -sha256 -verify yaqiz-release.pub -signature yaqiz-$VERSION-onprem.tar.gz.sig yaqiz-$VERSION-onprem.tar.gz
```

**2.2.5 or newer is installed.** This version has brought the public key along, with a script. The script must answer
`GOOD: …`:

```bash
/opt/yaqiz/deploy/check-package.sh yaqiz-$VERSION-onprem.tar.gz
```

If a check fails, do not unpack the package. Download the files again. If it fails again, tell your vendor.

When the package is good, extract it into the installation folder — keep this folder, upgrades are done in the same
place:

```bash
sudo mkdir -p /opt/yaqiz && sudo tar xzf yaqiz-$VERSION-onprem.tar.gz --strip-components=1 -C /opt/yaqiz
```

### 4. Add your TLS certificate

```bash
sudo cp fullchain.pem /opt/yaqiz/deploy/certs/tls.crt && sudo cp private.key /opt/yaqiz/deploy/certs/tls.key && sudo chmod 600 /opt/yaqiz/deploy/certs/tls.key
```

For a trial without a certificate, skip this step and use `--tls self-signed` below. If Yaqiz must trust an internal
CA (LDAPS, an internal identity provider, internal Jira or GitLab, a TLS-inspecting proxy), copy those CA certificates
to `/opt/yaqiz/deploy/ca/*.crt`: readable for everybody, as PEM or *(new in 2.2.5)* in the binary format of Windows (DER).
From spring 2027 on, Yaqiz checks them more strictly: what they need is in [Certificates of your own
authorities](support/05-troubleshooting.md#certificates-of-your-own-authorities-new-in-225).

### 5. Install

```bash
cd /opt/yaqiz && sudo ./deploy/install.sh --host vm.example.com --tls provided --offline yaqiz-$VERSION-images.tar.gz \
  --admin-email secops@example.com --smtp-host mail.example.com --smtp-user yaqiz --smtp-from yaqiz@example.com --smtp-test secops@example.com
```

The installer checks every option first, generates random secrets, loads the container images, starts the platform,
waits until it is healthy, schedules the nightly backup, sends the test email and finally prints the address, the
administrator password, the **Installation ID** and the **system status**: what is configured and what still needs
attention.
It asks for the mail server's password (it is never typed on the command line). A first installation takes a few
minutes.

| Option | Meaning |
|---|---|
| `--host NAME` | The DNS name users open in the browser |
| `--tls provided` / `self-signed` | Use your certificate from step 4, or generate a self-signed one |
| `--https-port N` / `--http-port N` | Different ports (default 443 / 80) |
| `--offline FILE` | Load the container images from the package (no internet needed) |
| `--no-build` | Use images already loaded or pulled from your own registry (`YQ_IMAGE_REGISTRY`). Not needed to run the installer of a release package again: it runs the images it loaded |
| `--license FILE` | Install a license in the same step: one issued for this installation's ID, for example when you install again over an existing installation |
| `--admin-email ADDRESS` | Email address of the initial administrator |
| `--smtp-host NAME` with `--smtp-from`, `--smtp-user`, `--smtp-port`, `--smtp-security` | Your mail server, for notifications and the playbooks' emails |
| `--smtp-test ADDRESS` | Send a test email; the installation fails if your mail server refuses it |
| `--db-host NAME` with `--db-name`, `--db-user`, `--db-ca`, `--db-sslmode` | Your own PostgreSQL 16–19 server instead of the bundled database (see [below](#your-own-postgresql-server)) |
| `--time-zone NAME`, `--backup-time HH:MM`, `--backup-keep N` | Time zone (default: the server's), the time of the nightly backup (02:30) and how many backups to keep (14) |
| `--backup-dir PATH` with `--backup-target share`, `--backup-encrypt-to KEY`, `--backup-offsite USER@HOST:PATH` with `--backup-offsite-key FILE` | Write the backups to a mounted share, encrypt them, copy them to another server (see [Operations](#operations)) |

#### Your own PostgreSQL server

Create an empty database and a user that owns it on your PostgreSQL 16 to 19 server, then install with `--db-host`,
`--db-name` and `--db-user`; the installer asks for the password and connects before it starts anything.

*(Changed in 2.2.5)* PostgreSQL 14 and 15 still work, but a version of Yaqiz planned for autumn 2027 needs PostgreSQL 16
or newer. PostgreSQL 14 has had no corrections of weaknesses since 12 November 2026, and version 15 gets them only until
11 November 2027. If you use one of them, **Settings › System status** and the installer say so. The bundled database is
not concerned.

*(Changed in 2.2.4)* A new database server must offer an encrypted connection. If it does not, the installer stops and
names the two ways out: switch TLS on at the server, or accept clear text on purpose with `--db-sslmode disable`. With
`--db-ca deploy/ca/db-ca.pem`, the certificate of the authority that signed the server's certificate, Yaqiz also checks
that it talks to your server. An existing installation keeps how it connects; **Settings › System status** shows what its
connection really does.

*(New in 1.1.28)* Yaqiz turns PostgreSQL's JIT compilation off for its own connections: on PostgreSQL 14 to
18, where JIT is on by default, compiling the ownership queries took far longer than running them. Nothing to do,
unless a connection pooler between Yaqiz and your server refuses startup options. Then set `YQ_DATABASE_JIT_OFF=false`
in `/opt/yaqiz/.env`, run `sudo docker compose up -d` in `/opt/yaqiz`, and turn JIT off for the Yaqiz database user on
your server instead (the user of `--db-user`, here `yaqiz`):

```sql
ALTER ROLE yaqiz SET jit = off;
```

TLS to your server, backups and moving an existing installation are described in `docs/on-prem-installation.md`,
section 8, in the package.

### 6. Sign in and start using Yaqiz

1. Open `https://vm.example.com` and sign in as **admin** with the printed password (also `YQ_ADMIN_PASSWORD` in
   `/opt/yaqiz/.env`).
2. The first sign-in asks you to set up two-step verification with an authenticator app: a new installation requires
   it for administrators. Then change the password under **Profile › Change password**.
3. **Settings › License**: copy the **Installation ID** and send it to your vendor. Until the license is installed,
   Yaqiz is [view only](administration/05-license.md#view-only): you can sign in, look around and set up your own
   profile, but nothing can be added or changed. Install the license file you receive on the same page (paste it or
   click **Choose file**), or on the server:

   ```bash
   cd /opt/yaqiz && sudo ./deploy/license.sh ~/your-company.lic
   ```

   Full access starts at once, without a restart. The page then shows who the installation is licensed to, the
   expiry date and the usage.
4. **Settings › System status**: fix anything it lists, and send a test email. *(New in 2.2.5)* For messages to Slack or
   Teams, first enter the address under **Settings › System settings**, section **Notifications**. Then send a test
   message here ([Send a test message](connectors/04-notifications.md#send-a-test-message-new-in-225)).
5. Connect **LDAP / Active Directory** or **single sign-on** (OpenID Connect or, *from 2.2.1 on*, SAML 2.0;
   [Sign-in](administration/02-sign-in.md)), and create users, groups and roles. *(New in 2.1.0)* The groups of your
   directory or identity provider can fill the groups of Yaqiz under **Settings › SSO group mappings**. To give a team
   access to many assets at once, tick them on **Scope › Assets › All** and click **Give access…** *(changed in
   1.1.28; before: **Assign owner…**)*. Access is not ownership: give your assets their server, database and
   application owners by rule under **Settings › Risk & matching › Default owners** *(new in 1.1.28)*, then check
   **Scope › Assets › Data quality** ([Owners and members](assets/04-owners-and-members.md),
   [Default owners](administration/11-default-owners.md)).
6. Bring in findings:
   - connect your tools under **Intake › Connected tools**: the tool catalog lists all 143 tools, with 49 API connectors,
     from Qualys, Rapid7 and Tenable to Microsoft Defender, Wiz and AWS Security Hub, and report-file collection from
     a web server, a shared folder, S3 or your CI pipelines;
   - upload scanner reports under **Intake › Upload scan**. For a report that covers many servers, or a
     findings spreadsheet with an **Asset** column, choose **Many assets**: each finding goes to its own asset;
   - or send results from CI/CD with an API token, through `/api/v3/` (a new installation has the 1.x API for
     scripts, `/api/v2/`, turned off).
7. **Settings › Risk & matching › Advisory feeds**: add the products and vendors you run to the watchlist, then
   subscribe to the advisory alerts under **Settings › Notifications › My alerts** (for Slack, Teams and webhooks:
   **Settings › Notifications › Team alerts**). The feeds need outbound HTTPS to `www.cisa.gov`, `services.nvd.nist.gov`,
   `api.github.com` and the RSS feeds you turn on.
8. Keep the nightly backups off the server: write them to a share, or copy them, encrypted, to another server (see
   [Operations](#operations)).

The complete guide — sizing, TLS, LDAP and single sign-on settings, private CAs, external PostgreSQL, backups and
troubleshooting — is **`docs/on-prem-installation.md`** inside the package. Every command for operating and
troubleshooting the server is in **`docs/cli-reference.md`**, also inside the package.

**Using Yaqiz day to day?** The **[user guide](user-guide/README.md)** walks through the application with
screenshots: signing in, organizing assets, uploading scanner reports and Excel / Word findings, triaging findings,
advisories, automating with playbooks and tickets, dashboards and reports, and administration.

## Kubernetes

Docker Compose on a single server is the default and is what most installations should use. For a **cluster** — when
you want horizontal scaling, self-healing or rolling upgrades across nodes — the package also ships a **Helm chart**
under `deploy/kubernetes/`. It runs the **same container images** as the single-server install and does not change the
application; the single-server install stays fully supported.

The chart deploys the API, worker, scheduler and web as cluster workloads, with the bundled PostgreSQL and Valkey as
StatefulSets (or your own managed datastores), a one-off migrate/bootstrap job, Services, an Ingress (TLS terminated
there), a media volume, a network policy that protects the database and the job queue, and optional autoscaling, pod
disruption budgets and a network policy for all pods. Two example value files are included:

- `deploy/kubernetes/yaqiz/values-saas.yaml` — managed PostgreSQL and Redis/Valkey, autoscaling and shared (RWX) media
  storage, for a multi-node or SaaS-style deployment.
- `deploy/kubernetes/yaqiz/values-airgapped.yaml` — in-cluster datastores and an internal image registry, for a
  cluster with no internet access.

*(Changed in 2.2.5)* You need:

- a Kubernetes version that its makers still correct ([list](https://kubernetes.io/releases/)); the chart accepts 1.23
  and newer;
- Helm 4, or Helm 3.14 or newer: the Helm project ends version 3 on 10 February 2027;
- an Ingress controller that still gets corrections. ingress-nginx of the Kubernetes project has had none since March
  2026: do not start with it. With another controller, set the largest size of an upload in the way it asks for, for
  example under `ingress.annotations`: the chart sets it only for ingress-nginx.

First push the four images `yaqiz/api`, `yaqiz/web`, `yaqiz/postgres` and `yaqiz/valkey` (loaded from the package's
images tarball) to a registry your cluster can reach. *(Changed in 2.2.4: before, only the first two.)* Then, in the
extracted package (`/opt/yaqiz`), with the name of your Ingress class, which `kubectl get ingressclass` shows:

```bash
helm install yaqiz deploy/kubernetes/yaqiz \
  --namespace yaqiz --create-namespace \
  --set image.registry=registry.example.com/yaqiz \
  --set siteUrl=https://vm.example.com \
  --set ingress.host=vm.example.com \
  --set ingress.className=your-ingress-class
```

Secrets (`YQ_SECRET_KEY`, `YQ_DATA_KEYS`, and the passwords of the database, the job queue and the administrator) are
generated on the first install and reused on every upgrade — they are never rotated. Read the generated administrator password with:

```bash
kubectl -n yaqiz get secret yaqiz -o jsonpath='{.data.YQ_ADMIN_PASSWORD}' | base64 -d; echo
```

Keep a copy of `YQ_DATA_KEYS` in your password vault: no backup of the database contains it.

*(New in 2.2.4)* If you keep your own Secret, add `YQ_QUEUE_PASSWORD` to it. If another program connects to the bundled
database, add it to `networkPolicy.dataStores.extraFrom`. Charts before 2.2.4 need a data key made by hand in
`secret.YQ_DATA_KEYS`.

Point the ingress host's DNS at your ingress controller and open `https://vm.example.com`. Licensing is the same as on
a single server: open **Settings › License**, copy the **Installation ID**, send it to your vendor and install the
license you receive (until then Yaqiz is view only).

*(Changed in 2.2.0)* A pod of the API gets requests only while it reaches the database and the queue. Once it has
started, it is restarted only when the application itself no longer answers: the chart asks the [readiness and liveness
addresses](administration/06-system-status-and-audit.md#addresses-for-a-monitoring-system-new-in-220). For [SAML single
sign-on](administration/02-sign-in.md#single-sign-on-saml-20) *(from 2.2.1 on)*, put the `YQ_SAML_*` settings under
`extraConfig` of your value file.

The full chart reference — building and pushing the images, the SaaS and air-gapped value files, scaling, upgrades and
how each piece maps to the Docker Compose install — is in **`deploy/kubernetes/README.md`** inside the package.

## Upgrade

Upgrades are done in the installation folder. Your settings, certificates, data, backups and license are kept, and
the upgrade takes a backup first.

1. **Read the release notes** of the new version on its release page and, if you skip versions, the
   [upgrade notes](upgrade-notes.md): they start with a table of what each version asks of you.
2. **Download** the new version with its `.sha256` and its `.sig` file as in [step 2](#2-download-the-release).
3. **Verify it, extract it over your installation folder and upgrade:**

   ```bash
   VERSION=2.2.6
   ```

   *(New in 2.2.5)* Check the package before you extract it, with its `.sig` file beside it. When 2.2.4 or older is
   installed, do this as in [step 3](#3-verify-and-extract), and leave out the next command. When 2.2.5 or newer is
   installed, its script checks the package:

   ```bash
   /opt/yaqiz/deploy/check-package.sh yaqiz-$VERSION-onprem.tar.gz
   ```

   ```bash
   sudo tar xzf yaqiz-$VERSION-onprem.tar.gz --strip-components=1 -C /opt/yaqiz
   ```

   ```bash
   cd /opt/yaqiz && sudo ./deploy/upgrade.sh --offline yaqiz-$VERSION-images.tar.gz
   ```

4. **Reload** the browser tabs that were open during the upgrade, and check **Settings › System status**.

*(New in 1.1.25)* Coming from 1.1.24 or earlier, the upgrade stops before changing anything when the installed license
names no installation (**Settings › License** shows **Issued for: Any installation**): install a license for this
installation first, give it with `--license your-company.lic`, or add `--license-later` (view only until the license
is installed). See [Upgrading to 1.1.25](upgrade-notes.md#upgrading-to-1125).

*(New in 1.1.28)* Upgrading to 1.1.28 changes who owns a vulnerability: only its owner team and its assignee, no
longer the members of its asset. The upgrade itself changes no owner, and its database changes take one to two minutes
per million vulnerabilities. Afterwards, give the teams that routing names access to their assets, set your assets'
owners, and read the routing preview before **Apply**: see [Upgrading to 1.1.28](upgrade-notes.md#upgrading-to-1128).

*(New in 2.0.0)* Upgrading to 2.0.0 gives the menu new sections and names, and renames the roles Reader, API_Importer
and Writer to **Viewer**, **Uploader** and **Analyst**. Scripts and pipelines keep working on `/api/v2/`, which the
upgrade leaves on: move them to `/api/v3/`, then turn **1.x API for scripts** off under **Settings › System settings ›
API**. Update anything that reads the findings **Export** files, and switch outbound webhooks to the **2.0** payload
format once their receivers are ready: see [Upgrading to 2.0.0](upgrade-notes.md#upgrading-to-200).

*(New in 2.0.2)* 2.0.1 and 2.0.2 are drop-in maintenance upgrades with no data or configuration changes. 2.0.2 adds
the server setting `YQ_API_DOCS` for the interactive API documentation page (see
[Server commands](support/01-server-commands.md)) and ships an optional Kubernetes install (see [Kubernetes](#kubernetes)):
read [Upgrading to 2.0.1](upgrade-notes.md#upgrading-to-201) and [Upgrading to 2.0.2](upgrade-notes.md#upgrading-to-202).

*(New in 2.2.5)* 2.0.3 to 2.2.6 are drop-in upgrades too: their database changes run by themselves, and the upgrade
needs no change of a setting. Upgrade straight to 2.2.6, not to 2.2.0, which deletes generated reports older than 90
days. If you use Kubernetes or your own image registry, push the images of the package first. Afterwards, **Settings ›
System status** names what has to change on your side, for example an old address of Microsoft Teams. Coming from 2.1.0
or earlier, expect SLA alerts soon after the upgrade if **Notify on SLA breach** is on. Coming from 2.0.2 or earlier,
also tell your users that changing their own password now ends their API token: see [Upgrading to
2.2.5](upgrade-notes.md#upgrading-to-225) and the sections below it. The upgrade does not add new settings to your
`.env`: to use one, such as SAML single sign-on, copy its lines from the new `.env.example`.

Each release page also lists the exact commands for that version. Afterwards you can delete the previous
`yaqiz-<old version>-images.tar.gz` to free disk space. Coming from **1.1.7 or earlier**, the upgrade also moves the
bundled database to PostgreSQL 19: check the free disk space first (see
[Upgrading to 1.1.8](upgrade-notes.md#upgrading-to-118)). Going back to the previous version is described in
`docs/on-prem-installation.md`, section 7, in the package. Before you go back from 2.2.6, 2.2.5, 2.2.4, 2.2.3 or 2.2.2,
read [Going back from 2.2.5](upgrade-notes.md#going-back-from-225) *(new in 2.2.5)*: 2.2.4 does not start when
`deploy/ca/` holds a file that it cannot read, for example a certificate in the binary format of Windows, and versions
before 2.2.3 do not know everything that the newer ones store.

## Operations

Run these in `/opt/yaqiz`:

| Task | Command |
|---|---|
| Status, configuration check and recent errors | `sudo ./deploy/status.sh` (the same as **Settings › System status**) |
| Every command for operating and troubleshooting | `sudo ./deploy/help.sh` (one topic: `sudo ./deploy/help.sh backup`, or `database`, `queue`, `tls`, …), explained in **`docs/cli-reference.md`** in the package and in the [support guide](support/01-server-commands.md). Every script answers `--help` without changing anything |
| Check a downloaded package before you unpack it *(new in 2.2.5)* | `./deploy/check-package.sh /path/to/yaqiz-<version>-onprem.tar.gz` ([Verify and extract](#3-verify-and-extract)) |
| Scan the parts of Yaqiz for known weaknesses *(new in 2.2.5)* | With your own scanner, for example Trivy: `trivy sbom sbom/api.cdx.json --vex sbom/yaqiz.openvex.json`. The file after `--vex` names the weaknesses that do not affect Yaqiz ([explanation](support/05-troubleshooting.md#a-scanner-names-weaknesses-in-the-images-of-yaqiz-new-in-225)) |
| Backup (database, files, settings, certificates), checked after writing | Nightly by default; now: `sudo ./deploy/backup.sh --keep 14` |
| Check the backup settings / check a backup | `sudo ./deploy/backup.sh --check` / `sudo ./deploy/backup.sh --verify` (add `--identity <key file>` to also read the content of an encrypted backup) |
| Encrypt the backups | `sudo ./deploy/backup.sh --new-key yaqiz-backup.key` creates a key pair (keep the key file off the server), then `sudo ./deploy/install.sh --host vm.example.com --backup-encrypt-to age1…` with the public key it prints |
| Backups on a share, or copied to another server | `sudo ./deploy/install.sh --host vm.example.com --backup-dir /mnt/backup/yaqiz --backup-target share`, or `… --backup-offsite user@host:/path --backup-offsite-key FILE` (only encrypted backups leave the server: encrypt them first) |
| Change or stop the nightly backup | `sudo ./deploy/schedule-backups.sh --time 01:00 --keep 30` / `--remove` |
| Restore a backup | `sudo ./deploy/restore.sh backups/<timestamp>` (an encrypted backup: `--identity <key file>`; on another server, copy `YQ_DATA_KEYS` into its `.env` first). The license comes with the backup |
| Remove the two-step verification of the only administrator (lost phone) | `sudo docker compose exec api python manage.py reset_mfa <username>` (other accounts: **Reset MFA** on the user's page) |
| License status and Installation ID / install a renewal | `sudo ./deploy/license.sh` (only the ID: `--id`) / `sudo ./deploy/license.sh renewal.lic` (or **Settings › License**) |
| Support bundle for your vendor (passwords and secrets removed) | `sudo ./deploy/support-bundle.sh` |
| Logs | `sudo docker compose logs -f api worker`; as JSON, or to a syslog server *(new in 2.2.0)*: [Server commands](support/01-server-commands.md#4-services-logs-and-resources-docker-compose) |
| Ask from a monitoring system whether Yaqiz runs *(new in 2.2.0)* | `https://vm.example.com/api/v3/readiness/` answers `200` while the application reaches its database and queue ([System status](administration/06-system-status-and-audit.md#addresses-for-a-monitoring-system-new-in-220)) |
| Delete old generated reports every day *(new in 2.2.0; off unless you set it since 2.2.1)* | `YQ_REPORT_RETENTION_DAYS=90` in `.env`, then `sudo docker compose up -d` ([How long reports are kept](reports/05-reports-and-schedules.md#how-long-reports-are-kept-changed-in-221)) |

**Running `install.sh` again** to change an option keeps your data, secrets, certificate and every setting you do not
give again, the site address (`--host`), `--tls` and the ports included: for example
`sudo ./deploy/install.sh --smtp-host mail.example.com --smtp-from yaqiz@example.com` only sets up email. In a release
package it runs the images it loaded, without `--offline` or `--no-build`.

**Maintenance windows.** **Settings › System settings › General › Read-only mode** pauses all changes by users other
than superusers. Everyone can still sign in, view and export, and a banner explains why changes are paused.

## Licenses

Licenses are checked on your server, offline. Each license is issued for **one installation**, named by its
**Installation ID** (like `YQI-7KQ2-M9XD-4TPR-H3WF`): under **Settings › License** (with a **Copy** button), in the
installer's summary, and on the server:

```bash
cd /opt/yaqiz && sudo ./deploy/license.sh --id
```

Without a valid license Yaqiz is **view only**: everyone can sign in and look at every page, but nothing can be added,
changed, exported or reported, API tokens are refused and scheduled jobs wait. Administrators are reminded 30 days
before expiry; after expiry and a grace period Yaqiz is view only again. Nothing is ever deleted, and installing the
renewed license restores full access immediately.

**A renewed license, or more users and assets:** send your vendor the Installation ID; they send you a new license
file. Install it under **Settings › License**, or on the server. It takes effect immediately, without a restart:

```bash
cd /opt/yaqiz && sudo ./deploy/license.sh ~/renewal.lic
```

**Moving to a new server:** restore a backup there (see [Operations](#operations)). The Installation ID is part of the
restored data, so the license keeps working; stop the old server. A new installation without your data gets a new ID
and needs its own license. A license for another installation is refused with *This license is for installation …*,
and *(new in 1.1.25)* a license that names no installation with *This license is not issued for one installation …*.

**The server clock:** turning the clock back does not bring an expired license back. If the clock was set too far
ahead by mistake, set it right, then run `sudo ./deploy/license.sh --reset-clock`, send the request it prints to your
vendor and apply the reset code they send back with `sudo ./deploy/license.sh --reset-clock reset.txt`.

See [License](administration/05-license.md) for what the license page shows, what view only allows and what the
limits block.

## Related

* [Upgrade notes](upgrade-notes.md)
* [Server commands](support/01-server-commands.md)
* [Troubleshooting](support/05-troubleshooting.md)
* [System status and audit logs](administration/06-system-status-and-audit.md)
