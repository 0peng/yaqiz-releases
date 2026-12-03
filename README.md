<h1 align="center">Yaqiz — Vulnerability Management Platform</h1>

<p align="center">
  <strong>يقظ · "vigilant"</strong><br/>
  Bring every scanner into one place, remove the duplicate noise, prioritize by real-world risk and drive
  remediation to closure — entirely inside your own network.
</p>

<p align="center">
  <a href="https://github.com/0peng/yaqiz-releases/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/0peng/yaqiz-releases?label=latest%20release&color=2f6fe4&style=for-the-badge"></a>
  <img alt="On-prem and air-gapped" src="https://img.shields.io/badge/deploy-on--prem%20%7C%20air--gapped-2f6fe4?style=for-the-badge">
  <img alt="Linux x86_64 with Docker" src="https://img.shields.io/badge/runs%20on-Linux%20x86__64%20%2B%20Docker-2496ed?logo=docker&logoColor=white&style=for-the-badge">
  <img alt="Sign-in" src="https://img.shields.io/badge/sign--in-MFA%20%7C%20LDAP%20%7C%20SSO-16a34a?style=for-the-badge">
</p>

https://github.com/user-attachments/assets/41cd804f-3ccf-4b45-ba17-bddca1dea6b4

<p align="center">
  <img src="docs/images/command-center.png" alt="Yaqiz Command Center in light and dark mode: posture score, finding flow, top sources and open findings by risk" width="100%">
</p>

<p align="center">
  <a href="https://github.com/0peng/yaqiz-releases/releases/latest"><strong>⬇ Download the latest release</strong></a> ·
  <a href="#whats-new-in-1115"><strong>What's new</strong></a> ·
  <a href="#what-yaqiz-does"><strong>What it does</strong></a> ·
  <a href="#architecture"><strong>Architecture</strong></a> ·
  <a href="#install-step-by-step"><strong>Install</strong></a> ·
  <a href="docs/README.md"><strong>Documentation</strong></a> ·
  <a href="docs/user-guide/README.md"><strong>User guide</strong></a> ·
  <a href="docs/support/README.md"><strong>Support guide</strong></a> ·
  <a href="#upgrades-renewals-and-support"><strong>Upgrade</strong></a>
</p>

---

## What's new in 1.1.15

Upload the software your organizations run and see which CVEs affect the exact versions you have, on which assets.
Endpoints become an asset type of their own, with their own list, Insights view and starter dashboard, so
vulnerabilities can be followed from the endpoint perspective. The full list is in the
[1.1.15 release notes](https://github.com/0peng/yaqiz-releases/releases/tag/v1.1.15).

- **Software inventory and CVE matching**:
  - **Inventory → Software → Uploads** takes a CSV or Excel list, one row per software and version: `vendor`,
    `product`, `version`, optionally a `cpe` name, the `organization` and `installed_on` (asset names, IP addresses or
    host names, several per cell). Hosts are matched to assets as **Many assets** imports match them, nothing is
    written until you apply the upload, and an applied upload can be undone. A downloaded list uploads again
    unchanged: edit its versions or `installed_on` cells to record upgrades and removals.
  - Each version is checked against the affected versions NVD lists for each CVE, exact versions and ranges, compared
    as vendors number them (2.4.58, 1.1.1w, 10.0.19045.3803, 8.0u391, 2.0-rc1). With a CPE name the product is matched
    exactly; without one, by vendor and product names, marked **By name** to confirm. Software with an unknown version
    is **May be affected (version unknown)**, and CVEs on the CISA Known Exploited Vulnerabilities list are flagged
    **KEV**.
  - The software list, each software's page with its CVEs and assets, **Inventory → Software → Vulnerabilities** and
    the new **Software** tab of the asset page show the results. See
    [Software inventory and CVE matching](docs/assets/07-software-inventory.md).
  - **Settings → Risk & Matching → Software Check**: the NVD data comes from the NVD feed and a weekly lookup of
    each product in the NVD API; servers without internet access load NVD feed files instead. **Create findings from
    software matches** (off by default) gives each asset one finding per CVE that affects its software, closed when
    the software is upgraded or removed and never counted twice with a scanner's finding. See
    [Software Check](docs/administration/09-software-check.md).
- **Endpoints**:
  - Every asset can be a **Server**, **Endpoint**, **Application**, **Network device**, **Cloud resource**,
    **Container** or **Repository**, or keep a custom type. Endpoints have an assigned user, a department, a device
    model, a serial number and a **Last seen** date, which every scan, import and connector that reports the device
    sets, and asset uploads take them as columns (`assigned_user`, `department`, `device_model`, `serial_number`,
    `last_seen`).
  - **Inventory → Endpoints** lists every endpoint with its user, department, last seen, operating system, end of life
    and open findings, with filters such as **Not seen in last N days (or never)**; the endpoint page warns when it has
    not been seen for 30 days.
  - **Insights → Asset type** scopes every Insights page, and **Insights → Endpoints** opens them for endpoints. The
    Findings page, the Vulnerability Explorer, dashboard widgets and reports filter by **Asset type** (`asset_type`),
    and the starter dashboard **Endpoints** shows the most vulnerable endpoints, the vulnerabilities spread across the
    most endpoints and the endpoints not seen for the longest.
  - Microsoft Defender for Endpoint and CrowdStrike Falcon Spotlight create devices as endpoints or servers, and
    **Import → Many assets** creates hosts that match no asset as **Servers** or **Endpoints**. See
    [Endpoints](docs/assets/08-endpoints.md).
- **Dashboards and reports**: findings group by asset type, title and vulnerability ID, and assets by department;
  **Distinct assets** counts each asset once; tables rank assets by last seen; reports have the asset type and the
  endpoint details as columns.

<p align="center">
  <img src="docs/images/software-list.png" alt="Inventory → Software: eight software items with the CVEs that affect their versions, counted by severity and KEV, the highest CVSS and how each was matched, by CPE or by name, on servers and laptops of the organization Internal IT" width="85%">
</p>

### New in 1.1.14

Coming from 1.1.13 or earlier, you also get the changes of 1.1.14
([release notes](https://github.com/0peng/yaqiz-releases/releases/tag/v1.1.14)): an asset upload carries each server's
IP addresses, host names, owners and applications, so the first scan matches every server by its IP address and scans
and connectors send each finding to the server or to the application on it
([Addresses, owners and applications](docs/assets/02-hierarchy-and-change-plans.md#addresses-owners-and-applications));
**Insights → EOS / EOL → On end-of-life servers** and the findings filter **On end-of-life server (EOS/EOL)** cover
every finding on end-of-life servers; **Settings → Risk & Matching → Vulnerability Aging** sets how the age of a
vulnerability is counted, with a new **Insights → Aging** page
([Vulnerability aging](docs/reports/07-vulnerability-aging.md)); and **Check matches** works for reports of any size.

This builds on **1.1.13** (end-of-life servers recognised by their operating system, with an "Unsupported operating
system" finding and the starter dashboard **End of life (EOS/EOL)**; the list pages and the API refuse a misspelled
filter), **1.1.12** (filters do what they say: "No" selects the opposite of "Yes", **Needs attention** and **Outside of
SLA** count what they name, **Group by Category** groups by vulnerability category, dashboards, reports and schedules
refuse a misspelled filter key), **1.1.11** (every number opens exactly the findings it counted; one upload for a
penetration test with an Asset column), **1.1.10** (a security release: outbound connections reach internal addresses
only when allowed, API tokens shown once and able to expire, two-step verification required for administrators, 143
report formats and 54 connectors), **1.1.9** (one upload for many assets, matched by host; **No score yet** until the
first scan; the CISO Assistant connector; commands for operating and troubleshooting), **1.1.8** (advisories, backups
that are verified, encrypted and copied off the server, **Assign owner…**, finding categories and EOS/EOL, connectors
for Qualys, Rapid7, Tenable Security Center, Burp Suite DAST, Acunetix, Invicti, ZAP, Nuclei, Microsoft Defender for
Endpoint, CrowdStrike, Checkmarx One, Fortify, Wiz, Harbor and GitLab, sign-out after inactivity, PostgreSQL 19 and
Valkey 9.2), **1.1.7** (signing out clears the screen in every tab, change plans delete assets, Qualys CSV), **1.1.6**
(51 more scanner formats, working connectors, issue-tracker mappings that do what they say), **1.1.5** (security fixes
from an independent assessment, Settings → System Status, email, backups and external PostgreSQL set up by the
installer, encrypted stored credentials, Excel and Word findings import) and **1.1.4** and **1.1.3** (hardening; no demo
data or demo accounts in release packages).

> [!IMPORTANT]
> **Upgrading from an earlier version?**
>
> - **1.1.15** needs no configuration change. The upgrade applies its database changes by itself: the software
>   inventory (empty) and NVD's affected-version data, the endpoint fields, normalized asset types and the starter
>   **Endpoints** dashboard. Then:
>   - asset types are stored as standard types: host, server, VM and virtual machine become `server`; workstation,
>     laptop, desktop, PC and endpoint become `endpoint`; router, switch and firewall become `network_device`; repo
>     becomes `repository`, docker image `container`, cloud `cloud_resource`, and `Application` in any letter case
>     `application`. Words whose meaning is unclear (service, app, mobile, network …) and custom types stay as they
>     are, and applications on servers are recognized as before. The original spelling is not kept. The API and
>     uploads store these words the same way: `asset_type=Workstation` reads back `endpoint`;
>   - the software inventory starts empty. The check after your first software upload looks the products up in NVD,
>     so the server must reach `services.nvd.nist.gov` over HTTPS. Servers without internet access load NVD feed files
>     instead: copy them into `deploy/feeds/` in the installation folder, run
>     `docker compose exec api python manage.py import_nvd_files /app/feeds/<file>` and switch **Look products up in
>     NVD** off (see [Software Check](docs/administration/09-software-check.md#servers-without-internet-access));
>   - findings from software stay off until an administrator switches on **Create findings from software matches**
>     (**Settings → Risk & Matching → Software Check**), so open finding counts do not change by themselves;
>   - **Many assets** imports from the web interface create hosts that match no asset as Servers unless you choose
>     Endpoints; through the API they stay without a type unless `unmatched_asset_type` is sent;
>   - every import sets the **Last seen** of the assets it reports, and endpoints show none until their next scan,
>     import or sync;
>   - asset exports have five more columns after `operating_system`.
> - **1.1.14** needs no configuration change. The upgrade applies its database changes by itself: application
>   identifiers and inventory addresses on assets, the IP addresses written in asset descriptions, the aging
>   methodology with its defaults, background match checks, and the two new widgets of the starter **End of life
>   (EOS/EOL)** dashboard where it was not changed. Then:
>   - every IP address written in an asset's description becomes an IP address of that asset, so imports match the
>     server by it at once; an address found in the descriptions of several assets, or already an address of another
>     asset, is left as it was. The log of the api service says how many addresses it moved;
>   - the age filters (`age_gte`, `age_lte`) count a closed finding's age until its closing date, as its **Age** column
>     always showed; open findings give the same results as before. With the default aging settings, every other age,
>     range and chart counts as in 1.1.13;
>   - a superuser who requested a risk acceptance can no longer approve it while **Block self-approval** is on;
>   - scripts that send `dry_run=true` to `/api/v2/import-scan/split/` with a report larger than the synchronous limit
>     (`YQ_SYNC_IMPORT_MB`, 8 MB) get 202 with a check address to poll instead of 400 `too_large_to_check`;
>   - with **Background imports from the UI** on (**Settings → System Settings → Imports**), imports started on **Add
>     findings** start with **Run in background** switched on;
>   - creating a ServiceNow tracker with the option `table` is refused (the option was never used).
> - **1.1.13** needs no configuration change. The upgrade adds the operating-system and end-of-life fields to assets
>   and fills the end-of-support list with its 28 built-in entries. After the upgrade no asset has an operating system
>   yet, so nothing is flagged: import a scan of your servers, or set the operating system of the servers you know with
>   **Inventory → Assets → Bulk edit…**. Then:
>   - open finding counts rise by one per end-of-life server (unless a scanner already reports it), under the tool
>     "Yaqiz end-of-life check";
>   - scripts that send a query parameter a list does not know get a 400 naming it instead of an unfiltered list:
>     correct or remove the parameter;
>   - Generic Findings Import refuses Qualys and Tenable exports: choose their own scan type.
> - **1.1.12** needs no configuration change. The upgrade makes three database changes by itself: it recomputes
>   **Mitigated within SLA**, makes the oldest of each group of duplicates left without an original the new original
>   (with a note on it), and updates the starter **Approaching SLA Violation** tile where it was not changed. Some
>   numbers change because filters now do what they say:
>   - Saved filters, dashboard widgets and scripts that use `is_open=false` or `outside_of_sla=true` select what they
>     name, so their counts can change.
>   - Dashboard charts grouped by **Category** show vulnerability categories. To keep tool categories, choose **Tool
>     category**.
>   - A widget, report block or schedule with a misspelled filter key shows "Unknown filter: …" instead of numbers
>     until the key is corrected.
>   - Scripts: errors without a field answer `{"detail": "..."}` instead of a list, and
>     `POST /api/v2/users/{id}/api_token/` answers 201 instead of 200.
> - **1.1.11** needs no configuration change and no database change. Three things count differently:
>   - The findings filter **Tool** (`test_type`) now means the tool of the finding's test, as Insights, dashboards and
>     Home count. **Found by** (`found_by`) still means any tool that reported the finding. Saved filters and
>     dashboard widgets that use `test_type` can show fewer findings than before: those that only another tool
>     reported.
>   - An asset's **Mitigated** tile counts the findings closed as fixed only, no longer false positives or
>     out-of-scope findings.
>   - A connector record's finding number is the number in its last report.
> - **1.1.10**:
>   - **Internal destinations need an entry**: the upgrade allows the internal servers your integrations already use
>     (*Allowed the internal destinations of existing integrations* in the audit log). Review the list under
>     **Settings → System Settings → Outbound connections**; internal servers you add later need an entry first.
>   - **API tokens can no longer be displayed**. Existing tokens keep working, and scripts that send
>     `Authorization: Token …` need no change. A script that read its token from `GET /api/v2/auth/api-token/` must
>     store it instead; `POST /api/v2/api-token-auth/` returns a new token on every call and the previous one stops
>     working, so pipelines that run in parallel under one account should store one token as a secret.
>   - **Require two-step verification for administrators** is added switched off: switch it on when your
>     administrators are ready, then check **Settings → System Status**.
>   - **Triage rules**: if a run lists findings left unchanged, give the rule's owner the permission named there.
>   - **Going back to 1.1.9**: API tokens do not work there (create new ones in 1.1.9).
> - **1.1.9** needs no configuration change; posture scores change.
> - Browser tabs left open during an upgrade keep the previous version of the app until they are reloaded: reload
>   Yaqiz after upgrading (sessions are kept).
> - Upgrading from **1.1.7 or earlier** (the changes of 1.1.8):
>   - **The bundled database moves from PostgreSQL 16 to PostgreSQL 19**, automatically and once: Yaqiz stops, the
>     data is copied in one transaction and the row count of every table is compared before the new version starts.
>     If anything fails, nothing is lost and the previous version starts again. The move needs the size of the
>     database plus 1 GB free where Docker keeps its data (`df -h /var/lib/docker` shows it) and makes the upgrade a
>     few minutes longer. An external PostgreSQL server (`--db-host`) is not changed.
>   - **The PostgreSQL 16 data is kept unchanged** in its volume, for going back to your previous version. Once the
>     new version runs well, remove it with the command the upgrade prints (`docker volume rm yaqiz_pgdata`). Going
>     back is described in `docs/on-prem-installation.md`, section 7.
>   - The job queue runs on **Valkey 9.2**, on a new volume: running jobs finish before the switch, and the upgrade
>     prints how to remove the old queue volume.
>   - **Backups made by 1.1.8 and later restore only into 1.1.8 and later**, not into 1.1.7 or earlier.
>   - **People are signed out after 30 minutes without activity**; a minute before, a **Still there?** dialog offers
>     **Stay signed in**. Change the time, or turn it off with 0, under **Settings → System Settings → Users → Sign
>     out after inactivity**. API tokens (scripts, CI/CD) are not affected.
>   - **Advisories** need the server to reach `www.cisa.gov`, `services.nvd.nist.gov`, `api.github.com` and the RSS
>     feeds you turn on or add, over HTTPS. Without that, the **Advisories** page stays empty and each feed shows its
>     last error.
> - Upgrading from **1.1.2 or earlier**: installations made with the former `--demo` option had demo accounts
>   (alice, bob, carol, ci-bot) that shared one published password; the upgrade switches their passwords off, and
>   the `--demo` option and `YQ_SEED_DEMO` no longer exist. Very old HTTPS clients without modern ciphers can no
>   longer connect (every current browser is supported).
> - Upgrading from **1.1.5 or earlier**: **issue-tracker mappings set to an automatic push mode** start creating tickets after the upgrade (with
>   *all matching findings*: within 30 minutes, at most 200 per mapping and run). Switch a mapping to **Manual**
>   first if that is not wanted yet. Jira tickets are closed with the transition named in the tracker's options
>   (`close_transition`, default "Done"); a workflow without it shows a **Sync error** on the ticket.
> - Upgrading from **1.1.4 or earlier**:
>   - **Keep a copy of `YQ_DATA_KEYS`** from `/opt/yaqiz/.env` in your password vault. The upgrade adds this key,
>     which encrypts stored credentials. Backups do not contain it, and restoring on another server needs it.
>   - **Single sign-on with an email domain allow-list**: the identity provider must send `email_verified`.
>     Microsoft Entra ID does not: add it as an optional claim, or set `YQ_OIDC_REQUIRE_EMAIL_VERIFIED=false` (see
>     the 1.1.5 release notes).
>   - After the upgrade, open **Settings → System Status**. If it reports no backup schedule, run
>     `sudo ./deploy/schedule-backups.sh` (an upgrade does not change how backups are scheduled).
> - An external database configured with a `docker-compose.override.yml`: move its settings to `.env`, so that
>   backups dump that server (see the 1.1.5 release notes).
> - Upgrading from **1.1.3 or earlier**: a scan import larger than 8 MB returns a background job that finishes
>   shortly after, rather than a synchronous response.
> - **The full list** is in the [1.1.15](https://github.com/0peng/yaqiz-releases/releases/tag/v1.1.15),
>   [1.1.14](https://github.com/0peng/yaqiz-releases/releases/tag/v1.1.14),
>   [1.1.13](https://github.com/0peng/yaqiz-releases/releases/tag/v1.1.13),
>   [1.1.12](https://github.com/0peng/yaqiz-releases/releases/tag/v1.1.12),
>   [1.1.11](https://github.com/0peng/yaqiz-releases/releases/tag/v1.1.11),
>   [1.1.10](https://github.com/0peng/yaqiz-releases/releases/tag/v1.1.10),
>   [1.1.9](https://github.com/0peng/yaqiz-releases/releases/tag/v1.1.9) and
>   [1.1.8](https://github.com/0peng/yaqiz-releases/releases/tag/v1.1.8) release notes. Coming from an older version,
>   also read the [1.1.7](https://github.com/0peng/yaqiz-releases/releases/tag/v1.1.7),
>   [1.1.6](https://github.com/0peng/yaqiz-releases/releases/tag/v1.1.6),
>   [1.1.5](https://github.com/0peng/yaqiz-releases/releases/tag/v1.1.5),
>   [1.1.4](https://github.com/0peng/yaqiz-releases/releases/tag/v1.1.4) and
>   [1.1.3](https://github.com/0peng/yaqiz-releases/releases/tag/v1.1.3) release notes.
>
> To upgrade, follow [Upgrades](#upgrades-renewals-and-support). Your data and license are kept.

---

## What Yaqiz does

Security teams run many scanners, and each one reports the same problems in its own format. Yaqiz collects all of
those findings, recognizes the duplicates, ranks what is left by how likely it is to be exploited and how much the
affected system matters, and follows every issue until it is fixed — with SLAs, tickets, automation and reports for
engineers and executives alike.

Everything runs on **your** server, and your data stays in your network: the vulnerability and advisory feeds receive
none of it. Only what you configure yourself, such as an issue tracker, Slack, Teams, email or a cloud tool, receives
data from Yaqiz. The server does not need internet access at all: one download contains the whole platform.

| | |
|---|---|
| 🔌 **Collect** | 143 report formats (Tenable Nessus, Qualys, Rapid7, OpenVAS, Trivy, Grype, Snyk, Semgrep, SonarQube, Checkmarx, Fortify, Veracode, ZAP, Burp, Nuclei, Checkov, Prowler, AWS Security Hub, GitLab security reports, CycloneDX, SARIF, CISO Assistant, …), Excel / Word / CSV findings and a no-code parser for any CSV / JSON / XML; one upload for a report that covers many servers or a penetration test report that names each finding's asset, each finding going to its own asset; report files collected automatically from a web server, a shared folder, S3, GitLab CI, GitHub Actions, Azure DevOps or Jenkins; 47 API connectors, from Qualys, Rapid7, Tenable, Greenbone and Wazuh to Burp Suite DAST, Veracode, Checkmarx, Black Duck, Snyk, Wiz, Prisma Cloud, AWS Security Hub, Microsoft Defender and Google Cloud SCC; a tool catalog that shows how each tool reaches Yaqiz; and a REST API for CI/CD pipelines |
| 🧹 **Deduplicate** | The same issue reported twice, by one tool or several, becomes one finding; re-imports close what was fixed and reopen what came back |
| 🎯 **Prioritize** | A 0–100 risk score and risk bands from severity, **EPSS** exploit probability, the **CISA Known Exploited Vulnerabilities** list, internet exposure and business criticality — so the urgent work rises to the top |
| 🚨 **Watch** | The **Advisories** page: new CVEs and zero-days from CISA KEV, NVD, the GitHub Advisory Database and RSS feeds, with the open findings and assets each one affects, a watchlist of your products and vendors, and alerts in the app, by e-mail, Slack, Teams or webhook |
| ⏱ **Track** | SLAs by severity or risk, due dates, breach alerts, risk acceptances with expiry and approval, full history of every change; a category for every finding (Windows OS, Unix / Linux OS, application, web, database, network …) and a flag for end-of-life software (EOS/EOL) |
| ⚙️ **Automate** | A visual rule engine: when a finding or import matches your conditions, change it, notify Slack / Teams / e-mail, or open a ticket in Jira, GitHub, GitLab, Azure DevOps or ManageEngine ServiceDesk Plus |
| 📊 **Report** | Command Center with a posture score, drag-and-drop dashboards, executive and program insights filtered by owner, group, category, end of life, age and asset type, with a view for endpoints, vulnerability aging counted the way you set it, where every number opens exactly the findings it counted, a CVE explorer and scheduled reports (HTML, Excel, CSV, JSON) |
| 🗂 **Organize** | Organizations and assets (servers, endpoints, applications, network devices …) with owners, criticality and exposure; endpoints with their assigned user, department and last seen; a software inventory that shows which CVEs affect the exact versions you run, and on which assets; give a person or group a role on many assets at once; import and reorganize your asset inventory from Excel or CSV with review and undo, with the IP addresses, host names and owners of each server and the applications running on it |
| 🔐 **Control access** | Roles per organization and asset for users and groups, two-step verification, LDAP / Active Directory and single sign-on (Entra ID, Okta, Keycloak, ADFS, Google), audit log |

<p align="center">
  <img src="docs/images/finding-detail.png" alt="Finding detail for Log4Shell: known exploited, EPSS 97.5%, risk Urgent, SLA overdue, affected dependency and duplicate cluster" width="100%">
  <br/><sub><b>One finding, everything you need to decide:</b> exploit probability, CISA KEV status, risk and SLA, the affected
  component, and the duplicates from other scanners merged into it. The screenshots come from a test installation
  filled with fictional sample data. A new installation starts empty: no organizations, assets or findings, and no
  users other than your administrator.</sub>
</p>

---

## Architecture

Yaqiz runs as six containers on a single Linux server with Docker. Only the web container is reachable from your
network; the database and the job queue stay on the server's internal Docker network. Every outbound connection is
optional: the public vulnerability and advisory feeds are fetched when the server can reach them, and everything else
goes only where you configure it.

```mermaid
flowchart LR
  subgraph clients["Your network"]
    U["Users<br/>(web browser)"]
    CI["CI/CD pipelines<br/>(API token)"]
  end

  subgraph host["Yaqiz server (Linux + Docker)"]
    W["web<br/>nginx · TLS on 443<br/>serves the app"]
    A["api<br/>REST API · sign-in"]
    WK["worker<br/>imports · rules ·<br/>notifications · reports"]
    B["scheduler<br/>periodic jobs"]
    PG[("PostgreSQL 19<br/>your data")]
    Q[("Valkey 9.2<br/>job queue")]
  end

  subgraph opt["Optional connections"]
    IDP["LDAP / Active Directory<br/>single sign-on"]
    SC["Scanner and tool APIs<br/>(Qualys, Tenable, CISO Assistant, …)"]
    TK["Ticketing<br/>Jira · GitHub · GitLab ·<br/>Azure DevOps · ServiceDesk Plus"]
    MSG["E-mail · Slack · Teams<br/>webhooks"]
    FEED["Vulnerability and advisory feeds<br/>EPSS · CISA KEV · NVD ·<br/>GitHub · RSS"]
  end

  U -->|HTTPS| W
  CI -->|"HTTPS /api/v2"| W
  W --> A
  A --> PG
  A --> Q
  B --> Q
  Q --> WK
  WK --> PG
  A -.-> IDP
  WK -.-> SC
  WK -.-> TK
  WK -.-> MSG
  WK -.-> FEED
```

| Component | Role |
|---|---|
| **web** | Serves the application, terminates TLS (HTTPS on 443, redirect from 80) and adds browser security headers |
| **api** | REST API, sign-in (local accounts with MFA, LDAP, single sign-on) and permissions; applies database updates automatically on upgrade |
| **worker** | Background work: imports, connector syncs, advisory feeds, automation rules, notifications, tickets and reports |
| **scheduler** | Starts periodic jobs: scheduled connectors and rules, SLA checks, reports, threat-intelligence updates, advisory feeds every hour |
| **PostgreSQL 19** | All application data, in a Docker volume on the server |
| **Valkey 9.2** | Job queue and shared cache |

**Security by design:** TLS with HSTS and a strict Content Security Policy · two-step verification, account lockout,
sign-out after inactivity and single sign-on · sign-in protected against cross-site request forgery · every query
filtered by the user's roles · secrets never shown again after saving and masked in the audit log · outbound requests
checked against internal and cloud-metadata addresses · containers run unprivileged, and the database and queue are
never published · random secrets generated at install time in a root-only file · backups checked after writing and,
if you choose, encrypted.

---

## Install, step by step

Yaqiz is installed on **your own Linux server or VM, inside your network**. The whole installation takes about
15 minutes.

### What you receive from your vendor

| | |
|---|---|
| 🔗 **This page** | Where you download the installation package: the newest version is always under [Releases → Latest](https://github.com/0peng/yaqiz-releases/releases/latest) |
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
VERSION=1.1.15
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
2. **Profile → Change password**, then **Profile → Two-step verification**.
3. **Settings → License** shows who the installation is licensed to, the expiry date and the usage.
4. **Settings → System Status**: fix anything it lists, and send a test email.
5. Connect **LDAP / Active Directory** or **single sign-on**, and create users, groups and roles. To give a team a
   role on many assets at once, tick them on **Inventory → Assets → All** and click **Assign owner…**.
6. Bring in findings: connect your tools under **Connect → Upstream** (the tool catalog lists all 143 tools: 47 API
   connectors, from Qualys, Rapid7 and Tenable to Microsoft Defender, Wiz and AWS Security Hub, and report-file
   collection from a web server, a shared folder, S3 or your CI pipelines), upload scanner reports under **Connect → Import → Add Findings** (for
   a report that covers many servers, or a findings spreadsheet with an **Asset** column, choose **Many assets**: each
   finding goes to its own asset), or send
   results from CI/CD with an API token.
7. **Settings → Risk & Matching → Advisory Feeds**: add the products and vendors you run to the watchlist, then
   subscribe to the advisory alerts under **Settings → Notifications → Personal** (for Slack, Teams and webhooks:
   **Settings → Notifications → System**). The feeds need outbound HTTPS (see the upgrade notes above).
8. Keep the nightly backups off the server: write them to a share, or copy them, encrypted, to another server (see
   [Operations](#operations)).

The complete guide — sizing, TLS, LDAP and single sign-on settings, private CAs, external PostgreSQL, backups and
troubleshooting — is **`docs/on-prem-installation.md`** inside the package. Every command for operating and
troubleshooting the server is in **`docs/cli-reference.md`**, also inside the package.

**Using Yaqiz day to day?** The **[user guide](docs/user-guide/README.md)** walks through the application with
screenshots: signing in, organizing assets, importing scanner reports and Excel / Word findings, triaging findings,
advisories, automating with triage rules and tickets, dashboards and reports, and administration.

---

## Upgrades, renewals and support

**A new version.** Set the new version, download and verify it as in steps 2 and 3, then extract it **over your
installation folder** and upgrade. Your settings, certificates, data and backups are kept, and the upgrade takes a
backup first. Read the release notes on the release page first: they list the changes you may notice.

```bash
VERSION=1.1.15
```

```bash
sudo tar xzf yaqiz-$VERSION-onprem.tar.gz --strip-components=1 -C /opt/yaqiz
```

```bash
cd /opt/yaqiz && sudo ./deploy/upgrade.sh --offline yaqiz-$VERSION-images.tar.gz
```

Each release page also lists the exact commands for that version. Afterwards you can delete the previous
`yaqiz-<old version>-images.tar.gz` to free disk space. Coming from **1.1.7 or earlier**, the upgrade also moves the
bundled database to PostgreSQL 19: check the free disk space first (see the upgrade notes under
[What's new](#whats-new-in-1115)).

**A renewed license or more users and assets.** Your vendor sends you a new license file. Install it under
**Settings → License**, or on the server — it takes effect immediately, without a restart:

```bash
cd /opt/yaqiz && sudo ./deploy/license.sh ~/renewal.lic
```

**Support.** The [support guide](docs/support/README.md) holds the server commands, the filter queries of dashboards and
reports, the API calls, read-only database queries and a troubleshooting guide. To ask your vendor for help, create a
support bundle (versions, status and logs; passwords and secrets are removed) and send the file it prints:

```bash
cd /opt/yaqiz && sudo ./deploy/support-bundle.sh
```

---

## Operations

Run these in `/opt/yaqiz`:

| Task | Command |
|---|---|
| Status, configuration check and recent errors | `sudo ./deploy/status.sh` (the same as **Settings → System Status**) |
| Every command for operating and troubleshooting | `sudo ./deploy/help.sh` (one topic: `sudo ./deploy/help.sh backup`, or `database`, `queue`, `tls`, …), explained in **`docs/cli-reference.md`** in the package and in the [support guide](docs/support/01-server-commands.md). Every script answers `--help` without changing anything |
| Backup (database, files, settings, certificates), checked after writing | Nightly by default; now: `sudo ./deploy/backup.sh --keep 14` |
| Check the backup settings / check a backup | `sudo ./deploy/backup.sh --check` / `sudo ./deploy/backup.sh --verify` (add `--identity <key file>` to also read the content of an encrypted backup) |
| Encrypt the backups | `sudo ./deploy/backup.sh --new-key yaqiz-backup.key` creates a key pair (keep the key file off the server), then `sudo ./deploy/install.sh --host vm.example.com --no-build --backup-encrypt-to age1…` with the public key it prints (`--no-build`: use the images already loaded) |
| Backups on a share, or copied to another server | `sudo ./deploy/install.sh --host vm.example.com --no-build --backup-dir /mnt/backup/yaqiz --backup-target share`, or `… --backup-offsite user@host:/path --backup-offsite-key FILE` (only encrypted backups leave the server: encrypt them first) |
| Change or stop the nightly backup | `sudo ./deploy/schedule-backups.sh --time 01:00 --keep 30` / `--remove` |
| Restore a backup | `sudo ./deploy/restore.sh backups/<timestamp>` (an encrypted backup: `--identity <key file>`; on another server, copy `YQ_DATA_KEYS` into its `.env` first) |
| Remove the two-step verification of the only administrator (lost phone) | `sudo docker compose exec api python manage.py reset_mfa <username>` (other accounts: **Reset MFA** on the user's page) |
| License status / install a renewal | `sudo ./deploy/license.sh` / `sudo ./deploy/license.sh renewal.lic` (or **Settings → License**) |
| Support bundle for your vendor (passwords and secrets removed) | `sudo ./deploy/support-bundle.sh` |
| Logs | `sudo docker compose logs -f api worker` |

**Running `install.sh` again** to change an option keeps your data, certificate and every setting you do not give
again, except four: give the same `--host` as before, and `--tls`, `--http-port` and `--https-port` if you installed
with them; left out, they return to their defaults (a self-signed certificate if none is installed, ports 80 and 443).

**Maintenance windows.** **Settings → System Settings → General → Read-only mode** pauses all changes by users other
than superusers. Everyone can still sign in, view and export, and a banner explains why changes are paused.

**Licensing.** Licenses are checked on your server, offline. Administrators are reminded 30 days before expiry; after
expiry and a grace period Yaqiz becomes read-only — nothing is ever deleted, everything stays visible and exportable,
and installing the renewed license restores full access immediately.

---

## About this repository

This repository only publishes Yaqiz release packages. Download them from
[Releases](https://github.com/0peng/yaqiz-releases/releases). The **Source code (zip / tar.gz)** files that GitHub adds
to every release contain only this README and its images, not the platform.

For licenses, renewals and support, contact your vendor.
