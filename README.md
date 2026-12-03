<h1 align="center">
  <img src="docs/images/logo/yaqiz-mark.svg" alt="" width="44" height="44" align="top"> Yaqiz
</h1>

<p align="center">
  <strong>يقظ · "vigilant"</strong>
</p>

<h3 align="center">Not another scanner. What comes after the scan.</h3>

<p align="center">
  <strong>Every scanner in one view · ranked by real-world risk · driven to closure · on your servers, nowhere else</strong>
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
  <a href="https://github.com/0peng/yaqiz-releases/releases/latest"><img alt="Latest release" height="34" src="https://img.shields.io/github/v/release/0peng/yaqiz-releases?style=for-the-badge&label=latest%20release&color=2f6fe4"></a>
  <img alt="On-prem and air-gapped" height="34" src="https://img.shields.io/badge/deploy-on--prem%20%7C%20air--gapped-2f6fe4?style=for-the-badge">
  <img alt="Linux x86_64 with Docker" height="34" src="https://img.shields.io/badge/runs%20on-Linux%20x86__64%20%2B%20Docker-2496ed?style=for-the-badge&logo=docker&logoColor=white">
  <br>
  <img alt="143 report formats" height="34" src="https://img.shields.io/badge/report%20formats-143-2f6fe4?style=for-the-badge">
  <img alt="47 API connectors" height="34" src="https://img.shields.io/badge/API%20connectors-47-2f6fe4?style=for-the-badge">
  <img alt="Sign-in with MFA, LDAP and SSO" height="34" src="https://img.shields.io/badge/sign--in-MFA%20%7C%20LDAP%20%7C%20SSO-16a34a?style=for-the-badge">
</p>

<p align="center">
  <img src="docs/images/command-center.png" alt="Yaqiz Command Center in light and dark mode: posture score, finding flow, top sources and open findings by risk" width="100%">
  <br><em>The Command Center in light and dark mode. All screenshots show fictional sample data.</em>
</p>

**Yaqiz** (يقظ, *"vigilant"*) is the risk-based vulnerability management platform for security teams that are drowning in
scanner output and cannot send their security data to the cloud. It turns the results of **143 report formats** and
**47 tool APIs** into one source of truth: duplicates collapse into a single finding, every finding is ranked by how
likely it is to be exploited and how much the affected system matters, and every fix is driven to closure with SLAs,
tickets, automation and reporting from the engineer to the board.

Yaqiz runs entirely on your own servers, fully air-gapped if you need it: no cloud service, no call-home, one download
for the whole platform. Your findings, assets and reports stay inside your network and reach only the integrations
you connect yourself. Built by a vulnerability management practitioner with more than fourteen years in the field, for
the teams who live this problem every week.

https://github.com/user-attachments/assets/41cd804f-3ccf-4b45-ba17-bddca1dea6b4

## Features

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>🔌 Unify every tool</h3>
      143 report formats and 47 API connectors: Tenable, Qualys, Rapid7, OpenVAS, Burp, ZAP, Nuclei, Snyk, Trivy,
      SonarQube, Checkmarx, Fortify, Wiz, Microsoft Defender, CrowdStrike, AWS Security Hub and more. Excel, Word and
      CSV findings, and a no-code parser for anything else.
    </td>
    <td width="33%" valign="top">
      <h3>🧹 One finding per issue</h3>
      The same vulnerability reported by one tool or ten becomes a single finding. Re-imports close what was fixed and
      reopen what came back, so the backlog shows what is really open.
    </td>
    <td width="33%" valign="top">
      <h3>🎯 Prioritize by real risk</h3>
      A 0–100 risk score from severity, EPSS exploit probability, the CISA Known Exploited Vulnerabilities catalog,
      internet exposure and business criticality. Fix first what attackers will use first.
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <h3>🚨 Catch new threats early</h3>
      New CVEs and zero-days from CISA KEV, NVD, the GitHub Advisory Database and RSS feeds, matched against your
      findings, assets and product watchlist, with alerts in the app, by email, Slack, Teams or webhook.
    </td>
    <td width="33%" valign="top">
      <h3>📦 Know your software</h3>
      Upload what you run and see which CVEs affect the exact versions installed, and on which assets, online or with
      offline NVD feed files. End-of-life operating systems are flagged automatically.
    </td>
    <td width="33%" valign="top">
      <h3>🖥️ Servers and endpoints</h3>
      Servers, endpoints, applications, network devices, cloud resources, containers and repositories with owners,
      criticality and exposure. Inventories upload from Excel or CSV, reviewed before anything changes, with undo.
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <h3>⏱️ Track to closure</h3>
      SLAs by severity or risk, due dates and breach alerts, risk acceptances with expiry and approval, vulnerability
      aging and the full history of every change to every finding.
    </td>
    <td width="33%" valign="top">
      <h3>⚙️ Automate the routine</h3>
      A visual rule engine that updates findings, notifies Slack, Teams or email, and opens tickets in Jira, GitHub,
      GitLab, Azure DevOps or ManageEngine ServiceDesk Plus. A REST API for your CI/CD pipelines.
    </td>
    <td width="33%" valign="top">
      <h3>📊 Report at every level</h3>
      A Command Center with a posture score, drag-and-drop dashboards, executive insights and scheduled reports in
      HTML, Excel, CSV and JSON. Every number opens exactly the findings it counted.
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <h3>🏛️ Regional compliance built in</h3>
      40 built-in regulations, among them the cybersecurity and data protection rules of the UAE, Saudi Arabia and
      Egypt: NCA ECC, SAMA, PDPL, ADHICS, DESC and more, assigned to the assets they govern.
    </td>
    <td width="33%" valign="top">
      <h3>🔐 Enterprise access control</h3>
      Many organizations in one installation, with roles per organization and asset, two-step verification,
      LDAP / Active Directory, single sign-on (Entra ID, Okta, Keycloak, ADFS, Google) and a full audit log.
    </td>
    <td width="33%" valign="top">
      <h3>🛡️ On your servers, nowhere else</h3>
      One Linux server, air-gapped if you need it. TLS with HSTS, encrypted secrets, unprivileged containers, and
      nightly backups that are verified and can be encrypted and copied off the server.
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

To report a security issue, contact us.

## License

Yaqiz is commercial software. Each installation runs with a license file from your vendor that names your organization,
the expiry date and the number of users and assets. The license is checked on your server, offline. After expiry and a
grace period Yaqiz becomes read-only: nothing is deleted, and installing the renewed license restores full access at
once. See [License](docs/administration/05-license.md).

This repository publishes the Yaqiz release packages and their documentation. It does not contain the platform's
source code.
