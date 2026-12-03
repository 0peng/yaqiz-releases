<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/logo/yaqiz-logo-dark.svg">
    <img alt="Yaqiz" src="docs/images/logo/yaqiz-logo-light.svg" width="320">
  </picture>
</h1>

<p align="center">
  <strong>On-premises vulnerability management: every scanner in one place, prioritized by real-world risk</strong>
</p>

<p align="center">
  <a href="https://github.com/0peng/yaqiz-releases/releases/latest"><strong>Download</strong></a> ·
  <a href="#quick-start"><strong>Quick start</strong></a> ·
  <a href="docs/installation.md">Installation</a> ·
  <a href="docs/README.md">Documentation</a> ·
  <a href="docs/user-guide/README.md">User guide</a> ·
  <a href="docs/support/README.md">Support guide</a> ·
  <a href="https://github.com/0peng/yaqiz-releases/releases">Releases</a>
</p>

<p align="center">
  <a href="https://github.com/0peng/yaqiz-releases/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/0peng/yaqiz-releases?label=latest%20release&color=2f6fe4"></a>
  <img alt="On-prem and air-gapped" src="https://img.shields.io/badge/deploy-on--prem%20%7C%20air--gapped-2f6fe4">
  <img alt="Linux x86_64 with Docker" src="https://img.shields.io/badge/runs%20on-Linux%20x86__64%20%2B%20Docker-2496ed?logo=docker&logoColor=white">
  <img alt="Sign-in" src="https://img.shields.io/badge/sign--in-MFA%20%7C%20LDAP%20%7C%20SSO-16a34a">
  <img alt="143 report formats" src="https://img.shields.io/badge/report%20formats-143-6b7280">
  <img alt="47 API connectors" src="https://img.shields.io/badge/API%20connectors-47-6b7280">
</p>

<p align="center">
  <img src="docs/images/command-center.png" alt="Yaqiz Command Center in light and dark mode: posture score, finding flow, top sources and open findings by risk" width="100%">
  <br><em>The Command Center in light and dark mode. All screenshots show fictional sample data.</em>
</p>

**Yaqiz** (يقظ, "vigilant") is a vulnerability management platform that runs entirely inside your own network. It
collects the findings of your scanners, penetration tests and cloud tools, merges the duplicates, ranks what is left by
how likely it is to be exploited and how much the affected system matters, and follows every issue until it is fixed.

Yaqiz installs on a single Linux server with Docker and needs no internet access: one download contains the whole
platform. Your data stays on your server; only the integrations you configure yourself, such as an issue tracker,
email or a chat tool, receive anything from it.

https://github.com/user-attachments/assets/41cd804f-3ccf-4b45-ba17-bddca1dea6b4

## Features

- **Collect from every tool.** 143 report formats, among them Tenable Nessus, Qualys, Rapid7, OpenVAS, Trivy, Grype,
  Snyk, Semgrep, SonarQube, Checkmarx, Fortify, Veracode, Burp, ZAP, Nuclei, Prowler, SARIF and CycloneDX, plus Excel,
  Word and CSV findings and a no-code parser for any CSV, JSON or XML. 47 API connectors pull findings from tools such
  as Qualys, Rapid7, Tenable, Microsoft Defender, CrowdStrike, Wiz and AWS Security Hub, and report files are collected
  from web servers, shared folders, S3 and CI pipelines. One upload can cover many servers, each finding going to its
  own asset.
- **One finding per issue.** The same issue reported twice, by one tool or several, becomes one finding. Re-imports
  close what was fixed and reopen what came back.
- **Prioritize by real-world risk.** A 0–100 risk score from severity, EPSS exploit probability, the CISA Known
  Exploited Vulnerabilities list, internet exposure and business criticality, so the urgent work rises to the top.
- **Watch new threats.** Advisories from CISA KEV, NVD, the GitHub Advisory Database and RSS feeds, matched against
  your findings, your assets and a watchlist of your products and vendors, with alerts in the app, by email, Slack,
  Teams or webhook.
- **Track remediation.** SLAs by severity or risk, due dates and breach alerts, risk acceptances with expiry and
  approval, vulnerability aging, finding categories, end-of-life flags and the full history of every change.
- **Automate the routine.** A visual rule engine that updates findings, notifies Slack, Teams or email, and opens
  tickets in Jira, GitHub, GitLab, Azure DevOps or ManageEngine ServiceDesk Plus; a REST API for CI/CD pipelines.
- **Report with confidence.** A Command Center with a posture score, drag-and-drop dashboards, executive and program
  insights and scheduled reports (HTML, Excel, CSV, JSON). Every number opens exactly the findings it counted.
- **Know your assets.** Organizations, servers, endpoints, applications and network devices with owners, criticality,
  exposure and the regulations that apply, with those of the UAE, Saudi Arabia and Egypt built in. A software
  inventory shows which CVEs affect the exact versions you run; end-of-life operating systems are flagged; asset and
  endpoint inventories are uploaded from Excel or CSV with review and undo.
- **Control access.** Roles per organization and asset for users and groups, two-step verification, LDAP / Active
  Directory, single sign-on (Entra ID, Okta, Keycloak, ADFS, Google) and an audit log.

## Screenshots

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/finding-detail.png" alt="Finding detail for Log4Shell: known exploited, EPSS 97.5%, risk Urgent, SLA overdue, affected dependency and duplicate cluster">
      <br><em>A finding with its exploit probability, CISA KEV status, risk, SLA and the duplicates merged into it</em>
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/endpoints-vulnerabilities.png" alt="Inventory › Endpoints › Vulnerabilities: the CVEs found on endpoints, sorted by the number of endpoints affected">
      <br><em>The vulnerabilities of your endpoints, sorted by the number of endpoints affected</em>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/software-item-cves.png" alt="Software page of Apache HTTP Server 2.4.57 with its 5 affecting CVEs, highest CVSS 9.8">
      <br><em>A software version and the CVEs that affect it</em>
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/insights-aging.png" alt="Aging Insights: open and aged findings, average and median age, open findings by severity and age range, oldest open findings">
      <br><em>Vulnerability aging: how old the open backlog is, by severity</em>
    </td>
  </tr>
</table>

## Architecture

Yaqiz runs as six containers on one Linux server. Only the web container is reachable from your network; the database
and the job queue stay on the server's internal Docker network. Every outbound connection is optional.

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
| **scheduler** | Starts periodic jobs: scheduled connectors and rules, SLA checks, reports, threat-intelligence updates and advisory feeds |
| **PostgreSQL 19** | All application data, in a Docker volume on the server |
| **Valkey 9.2** | Job queue and shared cache |

## Quick start

You need a Linux x86_64 server (Ubuntu 22.04 / 24.04, RHEL / Rocky 9 or Debian 12) with 4 vCPU, 8 GB RAM, 50 GB disk
and Docker Engine 24+ with the Compose plugin, a DNS name, your TLS certificate and the license file from your vendor.

```bash
VERSION=1.1.16
curl -LO https://github.com/0peng/yaqiz-releases/releases/download/v$VERSION/yaqiz-$VERSION-onprem.tar.gz
curl -LO https://github.com/0peng/yaqiz-releases/releases/download/v$VERSION/yaqiz-$VERSION-onprem.tar.gz.sha256
sha256sum -c yaqiz-$VERSION-onprem.tar.gz.sha256
sudo mkdir -p /opt/yaqiz && sudo tar xzf yaqiz-$VERSION-onprem.tar.gz --strip-components=1 -C /opt/yaqiz
sudo cp fullchain.pem /opt/yaqiz/deploy/certs/tls.crt && sudo cp private.key /opt/yaqiz/deploy/certs/tls.key && sudo chmod 600 /opt/yaqiz/deploy/certs/tls.key
cd /opt/yaqiz && sudo ./deploy/install.sh --host vm.example.com --tls provided --offline yaqiz-$VERSION-images.tar.gz --license ~/your-company.lic
```

- The installer checks its options, generates random secrets, loads the images, starts the platform, installs the
  license and schedules the nightly backup.
- It prints the address, the administrator password and the system status. Sign in at `https://vm.example.com` as
  **admin**.
- For an air-gapped server, copy the two downloaded files to it first. For a trial without a certificate, use
  `--tls self-signed`.

Email, LDAP and single sign-on, an external database, backups and the first steps after signing in are covered in the
[installation guide](docs/installation.md).

## Documentation

- [Installation](docs/installation.md): requirements, step-by-step installation, upgrades, operations and licenses
- [User guide](docs/user-guide/README.md): a walkthrough in seven chapters with screenshots, from the first sign-in to
  reports
- [Documentation](docs/README.md): every feature by topic (importing, findings, assets, reports, connectors,
  automation, administration)
- [Supported tools](docs/tools/README.md): every report format and API connector, with the files and settings each one
  needs
- [REST API](docs/automation/04-api.md) and [API tokens](docs/automation/03-api-tokens.md)
- [Support guide](docs/support/README.md): server commands, filter queries, API and database queries, troubleshooting
- [Upgrade notes](docs/upgrade-notes.md): what changes in each version when you upgrade, and what to do
- [Release notes](https://github.com/0peng/yaqiz-releases/releases): what is new in each version, on its release page
- In the release package: the pre-installation checklist (`docs/pre-installation-checklist.md`), the complete
  installation guide (`docs/on-prem-installation.md`) and the command reference (`docs/cli-reference.md`)

## Supported installation options

- **Single server with the bundled database** (default): PostgreSQL 19 and Valkey 9.2 run in containers next to Yaqiz.
- **External PostgreSQL**: your own PostgreSQL 14–19 server (`--db-host`).
- **Air-gapped**: the release package contains every container image, so the server needs no internet access.
- **Connected**: with outbound HTTPS, Yaqiz also fetches EPSS, CISA KEV, NVD and advisory feeds and reaches cloud tools.

## Upgrading

Extract the new release over your installation folder and run the upgrade. Your settings, certificates, data, backups
and license are kept, and the upgrade takes a backup first.

```bash
VERSION=1.1.16
sudo tar xzf yaqiz-$VERSION-onprem.tar.gz --strip-components=1 -C /opt/yaqiz
cd /opt/yaqiz && sudo ./deploy/upgrade.sh --offline yaqiz-$VERSION-images.tar.gz
```

Read the release notes of the new version first. If you skip versions, the [upgrade notes](docs/upgrade-notes.md) list
what each one asks of you. The full procedure is in [Installation › Upgrade](docs/installation.md#upgrade).

## Support

- **Status:** `sudo ./deploy/status.sh` in `/opt/yaqiz`, or **Settings › System Status**, shows the services, the
  configuration checks and the recent errors.
- **Troubleshooting:** the [troubleshooting guide](docs/support/05-troubleshooting.md) lists symptoms with the check
  and the fix.
- **Help from your vendor:** create a support bundle (versions, status and logs; passwords and secrets are removed) and
  send the file it prints:

  ```bash
  cd /opt/yaqiz && sudo ./deploy/support-bundle.sh
  ```

## Security

Yaqiz is built to run inside sensitive networks:

- TLS with HSTS and a strict Content Security Policy.
- Two-step verification, account lockout, sign-out after inactivity and single sign-on.
- Every query filtered by the user's roles.
- Secrets never shown again after saving, encrypted at rest and masked in the audit log.
- Outbound requests checked against internal and cloud-metadata addresses.
- Unprivileged containers, with the database and the queue never published.
- Random secrets generated at installation in a root-only file.
- Backups checked after writing and, if you choose, encrypted.

To report a security issue, contact your vendor.

## License

Yaqiz is commercial software. Each installation runs with a license file from your vendor that names your organization,
the expiry date and the number of users and assets. The license is checked on your server, offline. After expiry and a
grace period Yaqiz becomes read-only: nothing is deleted, and installing the renewed license restores full access at
once. See [License](docs/administration/05-license.md).

This repository publishes the Yaqiz release packages and their documentation. It does not contain the platform's
source code.
