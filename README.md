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
  <a href="docs/installation.md#kubernetes">Kubernetes</a> ·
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
  <img alt="49 API connectors" height="34" src="https://img.shields.io/badge/API%20connectors-49-2f6fe4?style=for-the-badge">
  <img alt="Sign-in with MFA, LDAP and SSO" height="34" src="https://img.shields.io/badge/sign--in-MFA%20%7C%20LDAP%20%7C%20SSO-16a34a?style=for-the-badge">
</p>

<p align="center">
  <img src="docs/images/command-center.png" alt="Yaqiz Command Center in light and dark mode: posture score, finding flow, top sources and open findings by risk" width="100%">
  <br><em>The Command Center in light and dark mode. All screenshots show fictional sample data.</em>
</p>

**Yaqiz** (يقظ, *"vigilant"*) is the risk-based vulnerability platform for security teams that are drowning in
scanner output and cannot send their security data to the cloud. It turns the results of **143 report formats** and
**49 tool APIs** into one source of truth: duplicates collapse into a single finding, every finding is ranked by how
likely it is to be exploited and how much the affected system matters, and every fix is driven to closure with SLAs,
tickets, automation and reporting from the engineer to the board.

Yaqiz runs entirely on your own servers, fully air-gapped if you need it: no cloud service, no call-home, one download
for the whole platform. Your findings, assets and reports stay inside your network and reach only the integrations
you connect yourself. Built by vulnerability management leaders with more than fourteen years in the field, for
the teams who live this problem every week.

https://github.com/user-attachments/assets/41cd804f-3ccf-4b45-ba17-bddca1dea6b4

## Features

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>🔌 Unify every tool</h3>
      143 report formats and 49 API connectors: Tenable, Qualys, Rapid7, OpenVAS, Burp, ZAP, Nuclei, Snyk, Trivy,
      SonarQube, Checkmarx, Fortify, Wiz, Microsoft Defender, CrowdStrike, AWS Security Hub and more. Excel, Word and
      CSV findings, and custom formats for anything else, with no code.
    </td>
    <td width="33%" valign="top">
      <h3>🧹 One finding per issue</h3>
      The same vulnerability reported by one tool or ten becomes a single finding. Updating a scan closes what was fixed
      and reopens what came back, so the backlog shows what is really open.
    </td>
    <td width="33%" valign="top">
      <h3>🎯 Prioritize by real risk</h3>
      A 0–100 risk score from severity, EPSS exploit probability, the CISA Known Exploited Vulnerabilities catalog,
      internet exposure and business criticality. An approved control, such as a web application firewall, lowers it
      until an end date. Fix first what attackers will use first.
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
      Servers, endpoints, applications, network devices, cloud resources, containers and repositories, each with a
      category, criticality, exposure and four owners: server, database, application and business owner, filled by
      default owner rules. Every vulnerability goes by its category to an owner who can see it, and a Data quality page
      shows what is missing. Inventories upload from Excel or CSV, reviewed before anything changes, with undo.
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <h3>⏱️ Track to closure</h3>
      SLAs by severity or risk, due dates and breach alerts, accepted risks that an approver signs off and that expire,
      vulnerability aging and the full history of every change to every finding.
    </td>
    <td width="33%" valign="top">
      <h3>⚙️ Automate the routine</h3>
      Visual playbooks that update findings, notify Slack, Teams or email, and open tickets in Jira, GitHub, GitLab,
      Azure DevOps or ManageEngine ServiceDesk Plus. A REST API for your CI/CD pipelines.
    </td>
    <td width="33%" valign="top">
      <h3>📊 Report at every level</h3>
      A Command Center with a posture score, drag-and-drop dashboards you can rename, delete and restore, an Ownership
      dashboard that counts what has no owner, leadership statistics and scheduled reports in PDF, HTML, Excel, CSV and JSON.
      Every number opens exactly the findings it counted.
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <h3>🏛️ Regional regulations built in</h3>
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
      One Linux server, air-gapped if you need it. TLS with HSTS, encrypted secrets, containers with few rights, and
      nightly backups that are verified and can be encrypted and copied off the server.
    </td>
  </tr>
</table>

## Integrates with

143 report formats and 49 API connectors bring in findings from the tools below, and tickets, notifications, pipelines
and sign-in connect Yaqiz to the rest of your stack. Hover over a logo to see the tools behind it.

<table>
  <tr>
    <td width="20%"><b>Scanners and endpoints</b></td>
    <td>
      <a href="docs/tools/02-api-connectors.md#tenable-nessus"><img src="docs/images/integrations/tenable.svg" width="48" height="48" alt="Tenable Nessus, Tenable Security Center, Terrascan" title="Tenable Nessus, Tenable Security Center, Terrascan"></a>
      <a href="docs/tools/02-api-connectors.md#qualys-vmdr"><img src="docs/images/integrations/qualys.svg" width="48" height="48" alt="Qualys VMDR, Qualys WAS, Qualys SSL Labs" title="Qualys VMDR, Qualys WAS, Qualys SSL Labs"></a>
      <a href="docs/tools/02-api-connectors.md#rapid7-insightvm--nexpose"><img src="docs/images/integrations/rapid7.svg" width="48" height="48" alt="Rapid7 InsightVM / Nexpose, AppSpider" title="Rapid7 InsightVM / Nexpose, AppSpider"></a>
      <a href="docs/tools/02-api-connectors.md#greenbone--openvas"><img src="docs/images/integrations/greenbone.svg" width="48" height="48" alt="Greenbone / OpenVAS" title="Greenbone / OpenVAS"></a>
      <a href="docs/tools/02-api-connectors.md#manageengine-vulnerability-manager-plus"><img src="docs/images/integrations/manageengine.svg" width="48" height="48" alt="ManageEngine Vulnerability Manager Plus, Endpoint Central, ServiceDesk Plus" title="ManageEngine Vulnerability Manager Plus, Endpoint Central, ServiceDesk Plus"></a>
      <a href="docs/tools/02-api-connectors.md#crowdstrike-falcon-spotlight"><img src="docs/images/integrations/crowdstrike.svg" width="48" height="48" alt="CrowdStrike Falcon Spotlight" title="CrowdStrike Falcon Spotlight"></a>
      <a href="docs/tools/02-api-connectors.md#microsoft-defender-for-endpoint"><img src="docs/images/integrations/microsoft.svg" width="48" height="48" alt="Microsoft Defender for Endpoint, DevSkim, CredScan; Active Directory, Entra ID and ADFS sign-in" title="Microsoft Defender for Endpoint, DevSkim, CredScan; Active Directory, Entra ID and ADFS sign-in"></a>
      <a href="docs/tools/02-api-connectors.md#wazuh"><img src="docs/images/integrations/wazuh.svg" width="48" height="48" alt="Wazuh" title="Wazuh"></a>
      <a href="docs/tools/01-report-formats.md#format-nmap-scan"><img src="docs/images/integrations/nmap.svg" width="48" height="48" alt="Nmap" title="Nmap"></a>
      <a href="docs/tools/01-report-formats.md#format-openscap-vulnerability-scan"><img src="docs/images/integrations/openscap.svg" width="48" height="48" alt="OpenSCAP" title="OpenSCAP"></a>
      <a href="docs/tools/01-report-formats.md#format-lynis-scan"><img src="docs/images/integrations/lynis.svg" width="48" height="48" alt="Lynis (CISOfy)" title="Lynis (CISOfy)"></a>
      <a href="docs/tools/01-report-formats.md#format-testssl-scan"><img src="docs/images/integrations/testssl.svg" width="48" height="48" alt="testssl.sh" title="testssl.sh"></a>
      <a href="docs/tools/01-report-formats.md#format-sslyze-scan-json"><img src="docs/images/integrations/sslyze.svg" width="48" height="48" alt="SSLyze" title="SSLyze"></a>
    </td>
  </tr>
  <tr>
    <td width="20%"><b>Web apps and APIs</b></td>
    <td>
      <a href="docs/tools/02-api-connectors.md#burp-suite-dast"><img src="docs/images/integrations/burpsuite.svg" width="48" height="48" alt="Burp Suite DAST, Burp Scanner" title="Burp Suite DAST, Burp Scanner"></a>
      <a href="docs/tools/02-api-connectors.md#zap"><img src="docs/images/integrations/zap.svg" width="48" height="48" alt="ZAP" title="ZAP"></a>
      <a href="docs/tools/02-api-connectors.md#invicti-enterprise"><img src="docs/images/integrations/invicti.svg" width="48" height="48" alt="Invicti, Acunetix" title="Invicti, Acunetix"></a>
      <a href="docs/tools/02-api-connectors.md#hcl-appscan-on-cloud--appscan-360"><img src="docs/images/integrations/hcl-appscan.svg" width="48" height="48" alt="HCL AppScan" title="HCL AppScan"></a>
      <a href="docs/tools/02-api-connectors.md#nuclei-projectdiscovery-cloud"><img src="docs/images/integrations/nuclei.svg" width="48" height="48" alt="Nuclei (ProjectDiscovery)" title="Nuclei (ProjectDiscovery)"></a>
      <a href="docs/tools/02-api-connectors.md#stackhawk"><img src="docs/images/integrations/stackhawk.svg" width="48" height="48" alt="StackHawk HawkScan" title="StackHawk HawkScan"></a>
      <a href="docs/tools/01-report-formats.md#format-nikto-scan"><img src="docs/images/integrations/nikto.svg" width="48" height="48" alt="Nikto" title="Nikto"></a>
      <a href="docs/tools/01-report-formats.md#format-wapiti-scan"><img src="docs/images/integrations/wapiti.svg" width="48" height="48" alt="Wapiti" title="Wapiti"></a>
      <a href="docs/tools/01-report-formats.md#format-wpscan"><img src="docs/images/integrations/wpscan.svg" width="48" height="48" alt="WPScan" title="WPScan"></a>
    </td>
  </tr>
  <tr>
    <td width="20%"><b>Code</b></td>
    <td>
      <a href="docs/tools/02-api-connectors.md#checkmarx-one"><img src="docs/images/integrations/checkmarx.svg" width="48" height="48" alt="Checkmarx One, Checkmarx SAST, KICS, 2ms" title="Checkmarx One, Checkmarx SAST, KICS, 2ms"></a>
      <a href="docs/tools/02-api-connectors.md#fortify-software-security-center"><img src="docs/images/integrations/fortify.svg" width="48" height="48" alt="OpenText Fortify: Software Security Center, Static Code Analyzer, WebInspect" title="OpenText Fortify: Software Security Center, Static Code Analyzer, WebInspect"></a>
      <a href="docs/tools/02-api-connectors.md#veracode"><img src="docs/images/integrations/veracode.svg" width="48" height="48" alt="Veracode" title="Veracode"></a>
      <a href="docs/tools/02-api-connectors.md#snyk"><img src="docs/images/integrations/snyk.svg" width="48" height="48" alt="Snyk Code, Snyk Open Source" title="Snyk Code, Snyk Open Source"></a>
      <a href="docs/tools/02-api-connectors.md#sonarqube"><img src="docs/images/integrations/sonarqube.svg" width="48" height="48" alt="SonarQube" title="SonarQube"></a>
      <a href="docs/tools/02-api-connectors.md#semgrep"><img src="docs/images/integrations/semgrep.svg" width="48" height="48" alt="Semgrep" title="Semgrep"></a>
      <a href="docs/tools/02-api-connectors.md#github-advanced-security"><img src="docs/images/integrations/github.svg" width="48" height="48" alt="GitHub Advanced Security: code scanning and secret scanning; GitHub issues" title="GitHub Advanced Security: code scanning and secret scanning; GitHub issues"></a>
      <a href="docs/tools/02-api-connectors.md#gitlab-vulnerabilities"><img src="docs/images/integrations/gitlab.svg" width="48" height="48" alt="GitLab SAST, DAST, dependency and container scanning, secret detection, API fuzzing; GitLab issues and CI" title="GitLab SAST, DAST, dependency and container scanning, secret detection, API fuzzing; GitLab issues and CI"></a>
      <a href="docs/tools/02-api-connectors.md#kiuwan"><img src="docs/images/integrations/kiuwan.svg" width="48" height="48" alt="Kiuwan" title="Kiuwan"></a>
      <a href="docs/tools/01-report-formats.md#format-code-climate-report"><img src="docs/images/integrations/codeclimate.svg" width="48" height="48" alt="Code Climate" title="Code Climate"></a>
      <a href="docs/tools/01-report-formats.md#format-horusec-scan"><img src="docs/images/integrations/horusec.svg" width="48" height="48" alt="Horusec" title="Horusec"></a>
      <a href="docs/tools/01-report-formats.md#format-bearer-cli"><img src="docs/images/integrations/bearer.svg" width="48" height="48" alt="Bearer CLI" title="Bearer CLI"></a>
      <a href="docs/tools/01-report-formats.md#format-bandit-scan"><img src="docs/images/integrations/bandit.svg" width="48" height="48" alt="Bandit (PyCQA)" title="Bandit (PyCQA)"></a>
      <a href="docs/tools/01-report-formats.md#format-gosec-scanner"><img src="docs/images/integrations/gosec.svg" width="48" height="48" alt="gosec" title="gosec"></a>
      <a href="docs/tools/01-report-formats.md#format-staticcheck-scan"><img src="docs/images/integrations/go.svg" width="48" height="48" alt="Staticcheck, govulncheck (Go)" title="Staticcheck, govulncheck (Go)"></a>
      <a href="docs/tools/01-report-formats.md#format-brakeman-scan"><img src="docs/images/integrations/ruby.svg" width="48" height="48" alt="Brakeman, bundler-audit (Ruby)" title="Brakeman, bundler-audit (Ruby)"></a>
      <a href="docs/tools/01-report-formats.md#format-rubocop-scan"><img src="docs/images/integrations/rubocop.svg" width="48" height="48" alt="RuboCop" title="RuboCop"></a>
      <a href="docs/tools/01-report-formats.md#format-eslint-scan"><img src="docs/images/integrations/eslint.svg" width="48" height="48" alt="ESLint" title="ESLint"></a>
      <a href="docs/tools/01-report-formats.md#format-nodejsscan"><img src="docs/images/integrations/nodejs.svg" width="48" height="48" alt="NodeJsScan (Node.js)" title="NodeJsScan (Node.js)"></a>
      <a href="docs/tools/01-report-formats.md#format-phpstan-scan"><img src="docs/images/integrations/phpstan.svg" width="48" height="48" alt="PHPStan" title="PHPStan"></a>
      <a href="docs/tools/01-report-formats.md#format-psalm-scan"><img src="docs/images/integrations/psalm.svg" width="48" height="48" alt="Psalm" title="Psalm"></a>
      <a href="docs/tools/01-report-formats.md#format-infer-scan"><img src="docs/images/integrations/infer.svg" width="48" height="48" alt="Infer (Meta)" title="Infer (Meta)"></a>
      <a href="docs/tools/01-report-formats.md#format-slither-scan"><img src="docs/images/integrations/slither.svg" width="48" height="48" alt="Slither (Trail of Bits)" title="Slither (Trail of Bits)"></a>
      <a href="docs/tools/01-report-formats.md#format-codechecker-report-native"><img src="docs/images/integrations/codechecker.svg" width="48" height="48" alt="CodeChecker (Ericsson)" title="CodeChecker (Ericsson)"></a>
      <a href="docs/tools/01-report-formats.md#format-cppcheck-scan"><img src="docs/images/integrations/cpp.svg" width="48" height="48" alt="Cppcheck, Flawfinder (C and C++)" title="Cppcheck, Flawfinder (C and C++)"></a>
      <a href="docs/tools/01-report-formats.md#format-checkstyle-scan"><img src="docs/images/integrations/checkstyle.svg" width="48" height="48" alt="Checkstyle" title="Checkstyle"></a>
      <a href="docs/tools/01-report-formats.md#format-pmd-scan"><img src="docs/images/integrations/pmd.svg" width="48" height="48" alt="PMD" title="PMD"></a>
      <a href="docs/tools/01-report-formats.md#format-spotbugs-scan"><img src="docs/images/integrations/spotbugs.svg" width="48" height="48" alt="SpotBugs" title="SpotBugs"></a>
      <a href="docs/tools/01-report-formats.md#format-shellcheck-scan"><img src="docs/images/integrations/shellcheck.svg" width="48" height="48" alt="ShellCheck" title="ShellCheck"></a>
      <a href="docs/tools/01-report-formats.md#format-sarif"><img src="docs/images/integrations/sarif.svg" width="48" height="48" alt="SARIF (OASIS): any tool that writes SARIF" title="SARIF (OASIS): any tool that writes SARIF"></a>
    </td>
  </tr>
  <tr>
    <td width="20%"><b>Dependencies and SBOMs</b></td>
    <td>
      <a href="docs/tools/02-api-connectors.md#black-duck-sca"><img src="docs/images/integrations/blackduck.svg" width="48" height="48" alt="Black Duck SCA, Coverity" title="Black Duck SCA, Coverity"></a>
      <a href="docs/tools/02-api-connectors.md#mend-sca"><img src="docs/images/integrations/mend.svg" width="48" height="48" alt="Mend SCA" title="Mend SCA"></a>
      <a href="docs/tools/02-api-connectors.md#sonatype-nexus-iq"><img src="docs/images/integrations/sonatype.svg" width="48" height="48" alt="Sonatype Nexus IQ, OSS Index, AuditJS, Nancy" title="Sonatype Nexus IQ, OSS Index, AuditJS, Nancy"></a>
      <a href="docs/tools/02-api-connectors.md#jfrog-xray"><img src="docs/images/integrations/jfrog.svg" width="48" height="48" alt="JFrog Xray" title="JFrog Xray"></a>
      <a href="docs/tools/01-report-formats.md#format-fossa-connectors-import"><img src="docs/images/integrations/fossa.svg" width="48" height="48" alt="FOSSA" title="FOSSA"></a>
      <a href="docs/tools/01-report-formats.md#format-meterian-scan"><img src="docs/images/integrations/meterian.svg" width="48" height="48" alt="Meterian" title="Meterian"></a>
      <a href="docs/tools/01-report-formats.md#format-scantist-scan"><img src="docs/images/integrations/scantist.svg" width="48" height="48" alt="Scantist" title="Scantist"></a>
      <a href="docs/tools/01-report-formats.md#format-dependency-check-scan"><img src="docs/images/integrations/dependency-check.svg" width="48" height="48" alt="OWASP Dependency-Check" title="OWASP Dependency-Check"></a>
      <a href="docs/tools/02-api-connectors.md#dependency-track"><img src="docs/images/integrations/dependency-track.svg" width="48" height="48" alt="OWASP Dependency-Track" title="OWASP Dependency-Track"></a>
      <a href="docs/tools/01-report-formats.md#format-cyclonedx-scan"><img src="docs/images/integrations/cyclonedx.svg" width="48" height="48" alt="CycloneDX" title="CycloneDX"></a>
      <a href="docs/tools/01-report-formats.md#format-github-dependabot-alerts"><img src="docs/images/integrations/dependabot.svg" width="48" height="48" alt="GitHub Dependabot" title="GitHub Dependabot"></a>
      <a href="docs/tools/01-report-formats.md#format-osv-scan"><img src="docs/images/integrations/google.svg" width="48" height="48" alt="OSV-Scanner (Google); Google sign-in" title="OSV-Scanner (Google); Google sign-in"></a>
      <a href="docs/tools/01-report-formats.md#format-retire-js-scan"><img src="docs/images/integrations/retirejs.svg" width="48" height="48" alt="Retire.js" title="Retire.js"></a>
      <a href="docs/tools/01-report-formats.md#format-npm-audit-scan"><img src="docs/images/integrations/npm.svg" width="48" height="48" alt="npm audit" title="npm audit"></a>
      <a href="docs/tools/01-report-formats.md#format-yarn-audit-scan"><img src="docs/images/integrations/yarn.svg" width="48" height="48" alt="Yarn audit" title="Yarn audit"></a>
      <a href="docs/tools/01-report-formats.md#format-safety-scan"><img src="docs/images/integrations/safety.svg" width="48" height="48" alt="Safety" title="Safety"></a>
      <a href="docs/tools/01-report-formats.md#format-pip-audit-scan"><img src="docs/images/integrations/pip-audit.svg" width="48" height="48" alt="pip-audit (PyPA)" title="pip-audit (PyPA)"></a>
      <a href="docs/tools/01-report-formats.md#format-uv-audit-scan"><img src="docs/images/integrations/uv.svg" width="48" height="48" alt="uv audit" title="uv audit"></a>
      <a href="docs/tools/01-report-formats.md#format-cargoaudit-scan"><img src="docs/images/integrations/cargo-audit.svg" width="48" height="48" alt="cargo-audit (RustSec)" title="cargo-audit (RustSec)"></a>
      <a href="docs/tools/01-report-formats.md#format-mix-audit-scan"><img src="docs/images/integrations/elixir.svg" width="48" height="48" alt="mix audit (Elixir)" title="mix audit (Elixir)"></a>
      <a href="docs/tools/01-report-formats.md#format-composer-audit-scan"><img src="docs/images/integrations/composer.svg" width="48" height="48" alt="Composer audit" title="Composer audit"></a>
      <a href="docs/tools/01-report-formats.md#format-php-symfony-security-check"><img src="docs/images/integrations/symfony.svg" width="48" height="48" alt="Symfony security check" title="Symfony security check"></a>
      <a href="docs/tools/01-report-formats.md#format-dotnet-vulnerable-packages-scan"><img src="docs/images/integrations/dotnet.svg" width="48" height="48" alt=".NET vulnerable packages" title=".NET vulnerable packages"></a>
      <a href="docs/tools/01-report-formats.md#format-xeol-parser"><img src="docs/images/integrations/xeol.svg" width="48" height="48" alt="Xeol" title="Xeol"></a>
      <a href="docs/tools/01-report-formats.md#format-bomber-scan"><img src="docs/images/integrations/bomber.svg" width="48" height="48" alt="bomber" title="bomber"></a>
    </td>
  </tr>
  <tr>
    <td width="20%"><b>Secrets</b></td>
    <td>
      <a href="docs/tools/01-report-formats.md#format-ggshield-scan"><img src="docs/images/integrations/gitguardian.svg" width="48" height="48" alt="GitGuardian ggshield" title="GitGuardian ggshield"></a>
      <a href="docs/tools/01-report-formats.md#format-gitleaks-scan"><img src="docs/images/integrations/gitleaks.svg" width="48" height="48" alt="Gitleaks" title="Gitleaks"></a>
      <a href="docs/tools/01-report-formats.md#format-trufflehog-scan"><img src="docs/images/integrations/trufflehog.svg" width="48" height="48" alt="TruffleHog" title="TruffleHog"></a>
      <a href="docs/tools/01-report-formats.md#format-detect-secrets-scan"><img src="docs/images/integrations/detect-secrets.svg" width="48" height="48" alt="detect-secrets (Yelp)" title="detect-secrets (Yelp)"></a>
      <a href="docs/tools/01-report-formats.md#format-nosey-parker-scan"><img src="docs/images/integrations/nosey-parker.svg" width="48" height="48" alt="Nosey Parker (Praetorian)" title="Nosey Parker (Praetorian)"></a>
      <a href="docs/tools/01-report-formats.md#format-rusty-hog-scan"><img src="docs/images/integrations/rusty-hog.svg" width="48" height="48" alt="Rusty Hog (New Relic)" title="Rusty Hog (New Relic)"></a>
      <a href="docs/tools/01-report-formats.md#format-kingfisher-scan"><img src="docs/images/integrations/kingfisher.svg" width="48" height="48" alt="Kingfisher (MongoDB)" title="Kingfisher (MongoDB)"></a>
      <a href="docs/tools/01-report-formats.md#format-talisman-scan"><img src="docs/images/integrations/talisman.svg" width="48" height="48" alt="Talisman (Thoughtworks)" title="Talisman (Thoughtworks)"></a>
      <a href="docs/tools/01-report-formats.md#format-secretlint-scan"><img src="docs/images/integrations/secretlint.svg" width="48" height="48" alt="Secretlint" title="Secretlint"></a>
      <a href="docs/tools/01-report-formats.md#format-tartufo-scan"><img src="docs/images/integrations/tartufo.svg" width="48" height="48" alt="tartufo (GoDaddy)" title="tartufo (GoDaddy)"></a>
      <a href="docs/tools/01-report-formats.md#format-whispers-scan"><img src="docs/images/integrations/whispers.svg" width="48" height="48" alt="Whispers (Skyscanner)" title="Whispers (Skyscanner)"></a>
      <a href="docs/tools/01-report-formats.md#format-n0s1-scanner"><img src="docs/images/integrations/n0s1.svg" width="48" height="48" alt="n0s1 (Spark 1)" title="n0s1 (Spark 1)"></a>
    </td>
  </tr>
  <tr>
    <td width="20%"><b>Cloud, containers, IaC</b></td>
    <td>
      <a href="docs/tools/02-api-connectors.md#amazon-inspector"><img src="docs/images/integrations/aws.svg" width="48" height="48" alt="Amazon Inspector, AWS Security Hub, S3 report buckets" title="Amazon Inspector, AWS Security Hub, S3 report buckets"></a>
      <a href="docs/tools/02-api-connectors.md#microsoft-defender-for-cloud"><img src="docs/images/integrations/azure.svg" width="48" height="48" alt="Microsoft Defender for Cloud" title="Microsoft Defender for Cloud"></a>
      <a href="docs/tools/02-api-connectors.md#google-cloud-security-command-center"><img src="docs/images/integrations/google-cloud.svg" width="48" height="48" alt="Google Cloud Security Command Center" title="Google Cloud Security Command Center"></a>
      <a href="docs/tools/02-api-connectors.md#wiz"><img src="docs/images/integrations/wiz.svg" width="48" height="48" alt="Wiz" title="Wiz"></a>
      <a href="docs/tools/02-api-connectors.md#prisma-cloud-compute"><img src="docs/images/integrations/prisma-cloud.svg" width="48" height="48" alt="Prisma Cloud Compute / Twistlock (Palo Alto Networks)" title="Prisma Cloud Compute / Twistlock (Palo Alto Networks)"></a>
      <a href="docs/tools/01-report-formats.md#format-prowler-scan"><img src="docs/images/integrations/prowler.svg" width="48" height="48" alt="Prowler" title="Prowler"></a>
      <a href="docs/tools/01-report-formats.md#format-scout-suite-scan"><img src="docs/images/integrations/nccgroup.svg" width="48" height="48" alt="Scout Suite, VCG (NCC Group)" title="Scout Suite, VCG (NCC Group)"></a>
      <a href="docs/tools/01-report-formats.md#format-checkov-scan"><img src="docs/images/integrations/checkov.svg" width="48" height="48" alt="Checkov (Bridgecrew)" title="Checkov (Bridgecrew)"></a>
      <a href="docs/tools/02-api-connectors.md#aqua-security"><img src="docs/images/integrations/aqua.svg" width="48" height="48" alt="Aqua Security, tfsec, kube-bench" title="Aqua Security, tfsec, kube-bench"></a>
      <a href="docs/tools/02-api-connectors.md#trivy-operator"><img src="docs/images/integrations/trivy.svg" width="48" height="48" alt="Trivy, Trivy Operator" title="Trivy, Trivy Operator"></a>
      <a href="docs/tools/02-api-connectors.md#anchore-enterprise"><img src="docs/images/integrations/anchore.svg" width="48" height="48" alt="Anchore Enterprise / Engine, Grype" title="Anchore Enterprise / Engine, Grype"></a>
      <a href="docs/tools/01-report-formats.md#format-docker-scout-scan"><img src="docs/images/integrations/docker.svg" width="48" height="48" alt="Docker Scout" title="Docker Scout"></a>
      <a href="docs/tools/02-api-connectors.md#harbor"><img src="docs/images/integrations/harbor.svg" width="48" height="48" alt="Harbor" title="Harbor"></a>
      <a href="docs/tools/02-api-connectors.md#sysdig-secure"><img src="docs/images/integrations/sysdig.svg" width="48" height="48" alt="Sysdig Secure" title="Sysdig Secure"></a>
      <a href="docs/tools/01-report-formats.md#format-clair-scan"><img src="docs/images/integrations/clair.svg" width="48" height="48" alt="Clair (Quay)" title="Clair (Quay)"></a>
      <a href="docs/tools/01-report-formats.md#format-kubescape-json-importer"><img src="docs/images/integrations/kubescape.svg" width="48" height="48" alt="Kubescape" title="Kubescape"></a>
      <a href="docs/tools/01-report-formats.md#format-kubeaudit-scan"><img src="docs/images/integrations/kubeaudit.svg" width="48" height="48" alt="kubeaudit (Shopify)" title="kubeaudit (Shopify)"></a>
      <a href="docs/tools/01-report-formats.md#format-hadolint-dockerfile-check"><img src="docs/images/integrations/hadolint.svg" width="48" height="48" alt="Hadolint" title="Hadolint"></a>
    </td>
  </tr>
  <tr>
    <td width="20%"><b>Mobile, pentest, GRC</b></td>
    <td>
      <a href="docs/tools/02-api-connectors.md#mobsf"><img src="docs/images/integrations/mobsf.svg" width="48" height="48" alt="MobSF" title="MobSF"></a>
      <a href="docs/tools/01-report-formats.md#format-hackerone-cases"><img src="docs/images/integrations/hackerone.svg" width="48" height="48" alt="HackerOne" title="HackerOne"></a>
      <a href="docs/tools/01-report-formats.md#format-bugcrowd-scan"><img src="docs/images/integrations/bugcrowd.svg" width="48" height="48" alt="Bugcrowd" title="Bugcrowd"></a>
      <a href="docs/tools/02-api-connectors.md#ciso-assistant"><img src="docs/images/integrations/ciso-assistant.svg" width="48" height="48" alt="CISO Assistant (intuitem)" title="CISO Assistant (intuitem)"></a>
    </td>
  </tr>
  <tr>
    <td width="20%"><b>Tickets, chat, CI, sign-in</b></td>
    <td>
      <a href="docs/connectors/03-issue-trackers.md#supported-trackers"><img src="docs/images/integrations/jira.svg" width="48" height="48" alt="Jira tickets" title="Jira tickets"></a>
      <a href="docs/connectors/03-issue-trackers.md#supported-trackers"><img src="docs/images/integrations/servicenow.svg" width="48" height="48" alt="ServiceNow tickets" title="ServiceNow tickets"></a>
      <a href="docs/connectors/03-issue-trackers.md#supported-trackers"><img src="docs/images/integrations/azure-devops.svg" width="48" height="48" alt="Azure DevOps work items, Azure Pipelines artifacts" title="Azure DevOps work items, Azure Pipelines artifacts"></a>
      <a href="docs/automation/01-triage-rules.md#how-a-playbook-works"><img src="docs/images/integrations/slack.svg" width="48" height="48" alt="Slack notifications" title="Slack notifications"></a>
      <a href="docs/automation/01-triage-rules.md#how-a-playbook-works"><img src="docs/images/integrations/teams.svg" width="48" height="48" alt="Microsoft Teams notifications" title="Microsoft Teams notifications"></a>
      <a href="docs/tools/02-api-connectors.md#jenkins-build-artifacts"><img src="docs/images/integrations/jenkins.svg" width="48" height="48" alt="Jenkins build artifacts" title="Jenkins build artifacts"></a>
      <a href="docs/tools/02-api-connectors.md#github-actions-artifacts"><img src="docs/images/integrations/github-actions.svg" width="48" height="48" alt="GitHub Actions artifacts" title="GitHub Actions artifacts"></a>
      <a href="docs/administration/02-sign-in.md#single-sign-on-openid-connect"><img src="docs/images/integrations/okta.svg" width="48" height="48" alt="Okta sign-in" title="Okta sign-in"></a>
      <a href="docs/administration/02-sign-in.md#single-sign-on-openid-connect"><img src="docs/images/integrations/keycloak.svg" width="48" height="48" alt="Keycloak sign-in" title="Keycloak sign-in"></a>
    </td>
  </tr>
</table>

Not listed? Any tool that writes SARIF or CycloneDX works, and so does a generic CSV or JSON file. Every format and
connector is in the [tool catalog](docs/tools/README.md).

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
    WK["worker<br/>imports · playbooks ·<br/>notifications · reports"]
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
  CI -->|"HTTPS /api/v3"| W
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
| **worker** | Background work: imports, connector syncs, advisory feeds, playbooks, owner updates, notifications, tickets and reports |
| **scheduler** | Starts periodic jobs: scheduled connectors and playbooks, SLA checks, reports, threat-intelligence updates, advisory feeds and the nightly owner check |
| **PostgreSQL 19** | All application data, in a Docker volume on the server |
| **Valkey 9.2** | Job queue and shared cache |

### Data model

```mermaid
erDiagram
  ORGANIZATION ||--o{ ASSET : contains
  ASSET ||--o{ ASSET : "parent of"
  ASSET ||--o{ ASSESSMENT : has
  ASSESSMENT ||--o{ SCAN : has
  SCAN ||--o{ FINDING : produces
  FINDING }o--o{ VULNERABILITY : references
  FINDING }o--o{ LOCATION : "found at"
  ASSET }o--o{ LOCATION : exposes
  ACCEPTED_RISK }o--o{ FINDING : accepts
  ASSET ||--o{ CONTROL : "protected by"
  CONTROL }o--o{ VULNERABILITY : "acts against"
  FINDING ||--o{ NOTE : has
  ASSET }o--|| SERVICE_LEVEL : uses
  ASSET }o--|| RISK_MODEL : uses
  USER }o--o{ ASSET : "member (role)"
  USER }o--o{ ORGANIZATION : "member (role)"
```
### Application architecture

```mermaid
flowchart TB
  subgraph fe["Frontend: React 19 + TypeScript + Vite + Tailwind"]
    UI["Pages: Command Center, Findings, Scope, Statistics,<br/>Dashboards, Reports, Playbooks, Settings"]
    RQ["TanStack Query API client<br/>(session cookie + CSRF)"]
    UI --> RQ
  end

  subgraph be["Backend: Django 5.2 + Django REST Framework"]
    AUTH["Authentication<br/>session, API token, TOTP MFA, LDAP, OIDC, SAML"]
    RBAC["Authorization (authz)<br/>roles on organizations / assets, config permissions"]
    subgraph apps["Django apps"]
      CORE["core<br/>users, roles, groups, settings,<br/>audit log"]
      INV["inventory<br/>orgs, assets, assessments, scans,<br/>SLA, risk models, locations"]
      FIND["findings<br/>findings, vulnerabilities, accepted risks,<br/>controls, status, SLA, scoring, enrichment"]
      ING["ingest<br/>parsers, upload / update scan,<br/>dedupe, custom formats, connectors"]
      AUTO["automation<br/>playbooks, run history, outbox,<br/>incoming webhooks"]
      INS["insights<br/>dashboards, metrics, reports,<br/>search, calendar"]
      INT["integrations<br/>notifications, issue trackers"]
    end
    OUT["Outbound guard<br/>(webhooks, trackers, connectors, feeds)"]
  end

  RQ -->|"REST /api/v3"| AUTH --> RBAC --> apps
  AUTO --> OUT
  INT --> OUT
  ING --> OUT
  FIND --> OUT
  apps --> DB[("PostgreSQL")]
  apps --> Q[("Valkey / Celery")]
```
| App | Responsibility |
|---|---|
| `core` | Users, groups, roles and permission catalog, authorization helpers, MFA, LDAP/OIDC/SAML backends, account lockout, system settings, optional features, audit log, alerts, outbound HTTP guard |
| `inventory` | Organizations, assets, memberships, assessments, scans, scanners, environments, upload history, service level agreements, risk models, regulations, custom fields, duplicate groups, locations |
| `findings` | Findings, vulnerabilities (CVE/GHSA with EPSS/KEV), notes, files, bundles, accepted risks, controls, write-ups, fix guides; status, SLA, scoring, grading and enrichment services |
| `ingest` | Parser framework and 143 parsers, upload and update-scan engine, matching and deduplication, custom formats, connected tools |
| `automation` | Playbooks: playbook graphs, node catalog, executor, event dispatch, run history, outbox, incoming webhooks |
| `insights` | Dashboards and widget engine, Statistics metrics, Command Center, posture score, My tasks, search, calendar, report builder and schedules |
| `integrations` | Notification routing (in-app, email, Slack, Teams, webhooks), notification rules, issue trackers and ticket links |
| `advisories` | Advisory feeds (CISA KEV, NVD, GitHub, RSS / Atom), the watchlist, NVD's affected versions per CVE |
| `software` | Software inventory, its uploads, version-aware CVE matching against NVD and KEV, the software check's findings |
| `api_v3` | The REST API under `/api/v3/`: the same calls as the 1.x API for scripts (`/api/v2/`) with Yaqiz's own names, and its documentation at `/api/v3/docs/` |



## Quick start

You need a Linux x86_64 server (Ubuntu 24.04 or 26.04, Debian 13, RHEL or Rocky Linux 9) with 4 vCPU, 8 GB RAM, 50 GB
disk and Docker Engine 29 with the Compose plugin 2.17 or newer, a DNS name and your TLS certificate.

```bash
VERSION=2.2.6
curl -LO https://github.com/0peng/yaqiz-releases/releases/download/v$VERSION/yaqiz-$VERSION-onprem.tar.gz
curl -LO https://github.com/0peng/yaqiz-releases/releases/download/v$VERSION/yaqiz-$VERSION-onprem.tar.gz.sha256
sha256sum -c yaqiz-$VERSION-onprem.tar.gz.sha256
sudo mkdir -p /opt/yaqiz && sudo tar xzf yaqiz-$VERSION-onprem.tar.gz --strip-components=1 -C /opt/yaqiz
sudo cp fullchain.pem /opt/yaqiz/deploy/certs/tls.crt && sudo cp private.key /opt/yaqiz/deploy/certs/tls.key && sudo chmod 600 /opt/yaqiz/deploy/certs/tls.key
cd /opt/yaqiz && sudo ./deploy/install.sh --host vm.example.com --tls provided --offline yaqiz-$VERSION-images.tar.gz
```

- The installer checks its options, generates random secrets, loads the images, starts the platform and schedules
  the nightly backup.
- It prints the address, the administrator password, the **Installation ID** and the system status. Sign in at
  `https://vm.example.com` as **admin**.
- Send the Installation ID to your vendor: your license is issued for it. Install the license file you receive under
  **Settings › License**, or with `sudo ./deploy/license.sh your-company.lic`. Until then Yaqiz is view only.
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
- **Kubernetes** (optional): a Helm chart in the package (`deploy/kubernetes/`) runs the same images across a cluster
  for horizontal scaling, self-healing and rolling upgrades, with example values for managed datastores and for an
  air-gapped cluster. The single-server install stays the default. See [Kubernetes](docs/installation.md#kubernetes).
- **External PostgreSQL**: your own PostgreSQL 16–19 server (`--db-host`; see
  [Your own PostgreSQL server](docs/installation.md#your-own-postgresql-server)).
- **Air-gapped**: the release package contains every container image, so the server needs no internet access.
- **Connected**: with outbound HTTPS, Yaqiz also fetches EPSS, CISA KEV, NVD and advisory feeds and reaches cloud tools.

## Upgrading

Extract the new release over your installation folder and run the upgrade. Your settings, certificates, data, backups
and license are kept, and the upgrade takes a backup first.

```bash
VERSION=2.2.6
sudo tar xzf yaqiz-$VERSION-onprem.tar.gz --strip-components=1 -C /opt/yaqiz
cd /opt/yaqiz && sudo ./deploy/upgrade.sh --offline yaqiz-$VERSION-images.tar.gz
```

Read the release notes of the new version first. If you skip versions, the [upgrade notes](docs/upgrade-notes.md) list
what each one asks of you. The full procedure is in [Installation › Upgrade](docs/installation.md#upgrade).

Upgrading to 2.2.6? It is a drop-in upgrade from 2.2.5, and there is nothing to do. From 2.2.4 or older, read the next
paragraph as well. More is in [Upgrading to 2.2.6](docs/upgrade-notes.md#upgrading-to-226) and in the [release
notes](https://github.com/0peng/yaqiz-releases/releases/tag/v2.2.6).

Upgrading to 2.2.5? It is a drop-in upgrade from 2.2.4. After it, open **Settings › System status**: it names what has to
change on your side, for example an old address of Microsoft Teams. If you use Qualys, choose the new version of its
interface: now when a connector still uses version 2.0, otherwise before August 2027. From 2.2.5 on, every package has a
signature that shows who made it: check it before you unpack the package ([Verify and
extract](docs/installation.md#3-verify-and-extract)). More is in [Upgrading to
2.2.5](docs/upgrade-notes.md#upgrading-to-225) and in the [release
notes](https://github.com/0peng/yaqiz-releases/releases/tag/v2.2.5).

Upgrading to 2.2.4? On a single server there is nothing to do: the versions since 2.0.2 are drop-in upgrades, and their
database changes run by themselves. 2.2.4 is a security release that we recommend for every installation; with Kubernetes
or a virtual machine built from the package, read [Upgrading to 2.2.4](docs/upgrade-notes.md#upgrading-to-224) first
([release notes](https://github.com/0peng/yaqiz-releases/releases/tag/v2.2.4)). 2.2.3 lets you say who decides about a
control: first the owner of the finding, then for example AppSec and the VAPT lead ([Upgrading to
2.2.3](docs/upgrade-notes.md#upgrading-to-223), [release
notes](https://github.com/0peng/yaqiz-releases/releases/tag/v2.2.3)). 2.2.2 adds [controls](docs/findings/09-controls.md), which lower the risk of a finding while a firewall
or another measure stops the attack, and puts the findings with the highest risk on top of **Fix first**
([Upgrading to 2.2.2](docs/upgrade-notes.md#upgrading-to-222),
[release notes](https://github.com/0peng/yaqiz-releases/releases/tag/v2.2.2)). 2.2.1 keeps generated reports, which
2.2.0 deleted after 90 days, and makes SAML single sign-on work on a standard installation
([Upgrading to 2.2.1](docs/upgrade-notes.md#upgrading-to-221)).

Upgrading to 2.0.1 or 2.0.2? Both are drop-in maintenance upgrades with nothing to do. 2.0.1 reopens the built-in API
documentation page and improves @-mentions in finding notes; 2.0.2 lets an approver decide a risk acceptance's findings
one by one, tidies the **Accepted risks** queue, makes the API documentation page configurable (`YQ_API_DOCS`) and adds
an optional Kubernetes install ([Upgrading to 2.0.2](docs/upgrade-notes.md#upgrading-to-202)).

Upgrading to 2.0.0? The menu has new sections and names (**Statistics**, **Playbooks**, **Accepted risks**,
**Connected tools** …), and the roles Reader, API_Importer and Writer are **Viewer**, **Uploader** and **Analyst**.
Scripts and pipelines keep working on `/api/v2/`, which the upgrade leaves on: move them to `/api/v3/`, then turn the
1.x API off. The findings **Export** files have new column names, and every accepted risk now goes to an approver
([Upgrading to 2.0.0](docs/upgrade-notes.md#upgrading-to-200)).

Upgrading to 1.1.30? The asset **Grade** (A–F) and **Deduplicate findings** are back, and the asset list's **CSV
(page)** export has its `grade` column again in place of the `health` column of 1.1.29. Locations that scans deleted
before 1.1.30 left on assets can be listed and removed with a command
([Upgrading to 1.1.30](docs/upgrade-notes.md#upgrading-to-1130)).

Upgrading to 1.1.29? The screens use Yaqiz's own names (**Assessments**, **Scans**, **Upload scan**, **Open**,
**Fixed** …) and each scanner has one name. Scripts, pipelines and old bookmarks keep working
([Upgrading to 1.1.29](docs/upgrade-notes.md#upgrading-to-1129)).

Upgrading to 1.1.28? Who owns a vulnerability changes: only its owner team and its assignee, no longer the members
of its asset. The upgrade changes no owner; afterwards, give the routing teams access, set your assets' owners and
read the routing preview before **Apply** ([Upgrading to 1.1.28](docs/upgrade-notes.md#upgrading-to-1128)).

Upgrading from 1.1.24 or earlier? Check **Settings › License** first: if **Issued for** says **Any installation**,
install a license for your Installation ID before the upgrade, because 1.1.25 and later refuse a license that names no
installation and the upgrade stops before changing anything
([Upgrading to 1.1.25](docs/upgrade-notes.md#upgrading-to-1125)).

## Support

- **Status:** `sudo ./deploy/status.sh` in `/opt/yaqiz`, or **Settings › System status**, shows the services, the
  configuration checks and the recent errors.
- **Troubleshooting:** the [troubleshooting guide](docs/support/05-troubleshooting.md) lists symptoms with the check
  and the fix.
- **Help from your vendor:** create a support bundle (versions, status and logs; passwords and secrets are removed) and
  send the file it prints:

  ```bash
  cd /opt/yaqiz && sudo ./deploy/support-bundle.sh
  ```

## Security

Yaqiz is built to run inside sensitive networks

- TLS with HSTS and a strict Content Security Policy.
- Two-step verification, account lockout, sign-out after inactivity and single sign-on.
- Every query filtered by the user's roles.
- Secrets never shown again after saving, encrypted at rest and masked in the audit log.
- Outbound requests checked against internal and cloud-metadata addresses.
- Containers with few rights, with the database and the queue never published.
- Random secrets generated at installation in a root-only file.
- Backups checked after writing and, if you choose, encrypted.

If you believe you have found a security vulnerability in Yaqiz, please report it privately — do not open a public issue or pull request, and do not disclose it publicly until a fix is available.

## License

Yaqiz is commercial software. Each installation runs with a license file that names your organization, the
installation it is for (its Installation ID), the expiry date and the number of users and assets. The license is
checked on your server, offline. Without a valid license, and after expiry and a grace period, Yaqiz is view only:
everything stays visible, nothing is deleted, and installing the renewed license restores full access at once. See
[License](docs/administration/05-license.md).

This repository publishes the Yaqiz release packages and their documentation. It does not contain the platform's
source code.
