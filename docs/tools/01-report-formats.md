# Report formats

[Documentation](../README.md) › [Supported Tools](README.md)

Yaqiz reads 143 report formats out of the box. This page lists every one of them, grouped by category as in
the **Scan type** picker on **Connect › Import › Add Findings**, with the file types each format accepts, what it
reads and the other names it is accepted under. To import a report, see
[One asset or many assets](../import/02-one-or-many-assets.md). To pull findings from a tool's API instead, see
[API connectors](02-api-connectors.md).

## How to use this list

* **The name in bold is the scan type**: choose it in the **Scan type** picker, send it as `scan_type` from a pipeline
  ([CI/CD pipelines](../automation/02-ci-cd.md)), or choose it as the **Report format** of a report-file connector
  ([Scanner connectors](../connectors/02-scanner-connectors.md#collect-report-files)).
* **"Also accepted as"** lists other names of the same format. Each name is a scan type of its own in Yaqiz, so use
  one name for every import of a scan: a re-import must use the scan type that the test has.
* **The file types** are what the format usually comes as. The picker shows them, and **Add Findings** warns when the
  file's extension does not match. Fortify `.fpr` and Black Duck report `.zip` files are uploaded as they are.
* **A format that is not listed** can still come in: write your findings into a
  [Generic Findings Import](../import/03-spreadsheets-and-word.md) spreadsheet, or teach Yaqiz the format with a
  [Universal Parser](../import/04-universal-parser.md). Universal parsers appear in the picker under **Other**.
* The picker's search box finds a format by its name, another name, its category, a word of its description or a file
  extension, and shows how many scan types exist.

This list is generated from the parser registry of Yaqiz 1.1.13, unchanged in 1.1.14. The same 143 formats are the
tools of the **Tool catalog** on **Connect › Upstream**, which groups them a little differently (see
[Catalog groups](#catalog-groups)).

## Categories

| Category | Formats | What the category holds |
|---|---|---|
| [API](#api) | 2 | API security testing reports. |
| [Cloud](#cloud) | 7 | Cloud security posture and cloud workload findings. |
| [Container](#container) | 11 | Container image and Kubernetes workload scanners. |
| [DAST](#dast) | 13 | Web application scanners (dynamic testing). |
| [IaC](#iac) | 7 | Infrastructure as code and Kubernetes configuration checks. |
| [Infrastructure](#infrastructure) | 15 | Network, host and TLS scanners, endpoint agents and configuration audits. |
| [Mobile](#mobile) | 1 | Mobile application analysis. |
| [Other](#other) | 1 | Formats that any tool or person can write. |
| [Pentest](#pentest) | 3 | Penetration tests, bug bounty programs and GRC findings. |
| [SAST](#sast) | 35 | Static code analysis (source code, linters and code-quality reports). |
| [SCA](#sca) | 32 | Software composition analysis: vulnerable, outdated or end-of-life packages. |
| [Secrets](#secrets) | 16 | Hard-coded secrets in code, files, git history and other systems. |

## API

API security testing reports. 2 formats.

* **GitLab API Fuzzing Report Scan** (`.json`). GitLab API fuzzing report (gl-api-fuzzing-report.json) and
  coverage-guided fuzzing report (gl-coverage-fuzzing-report.json).
* **StackHawk HawkScan** (`.json`). StackHawk HawkScan scan-completed webhook JSON (scanCompleted.scan and findings with
  their paths). Also accepted as: StackHawk Scan.

## Cloud

Cloud security posture and cloud workload findings. 7 formats.

* **AWS Inspector2 Scan** (`.json`). Amazon Inspector v2 findings JSON (aws inspector2 list-findings): package, network
  reachability and code findings. Also accepted as: Amazon Inspector Scan.
* **AWS Security Hub Scan** (`.json`). AWS Security Hub ASFF findings JSON (Security Hub controls, Inspector, GuardDuty,
  Macie, partner products). Also accepted as: AWS Security Finding Format (ASFF) Scan.
* **Google Cloud Security Command Center Scan** (`.json`). Google Cloud Security Command Center findings JSON (gcloud
  scc findings list --format=json, or the findings.list API response). Also accepted as: GCP SCC Scan.
* **Microsoft Defender for Cloud Scan** (`.csv`). Microsoft Defender for Cloud recommendations CSV export (unhealthy
  resources only). Also accepted as: Azure Security Center Recommendations Scan.
* **Prowler Scan** (`.json`, `.ocsf.json`). Prowler OCSF JSON (v4+) or v3 JSON output for AWS, Azure, GCP and
  Kubernetes; failed checks only.
* **Scout Suite Scan** (`.js`, `.json`). NCC Group ScoutSuite results file
  (scoutsuite_results_&lt;provider&gt;-&lt;account&gt;.js or its JSON) for AWS, Azure, GCP and other clouds. Also
  accepted as: ScoutSuite Scan.
* **Wiz Scan** (`.csv`). Wiz Issues CSV export (and the Wiz vulnerability findings CSV). Also accepted as: Wiz Issues
  Scan.

## Container

Container image and Kubernetes workload scanners. 11 formats.

* **Anchore Engine Scan** (`.json`). Anchore Engine/Enterprise image vulnerability report (`vulnerabilities` list with
  package and feed data). Also accepted as: Anchore Enterprise Scan.
* **Anchore Grype** (`.json`). Anchore Grype JSON output for container images, directories and SBOMs. Also accepted as:
  Grype Scan.
* **Aqua Scan** (`.json`). Aqua Security image scan JSON (scannercli --jsonfile / console scan result, and the older
  'cves' layout). Also accepted as: Aqua Security Scan.
* **Clair Scan** (`.json`). Clair v4 vulnerability report JSON, clairctl report or klar output.
* **Docker Scout Scan** (`.sarif`, `.json`). Docker Scout `cves` output in SARIF or GitLab container-scanning JSON
  format.
* **GitLab Container Scan** (`.json`). GitLab container scanning report (gl-container-scanning-report.json), also of
  container scanning for the registry and cluster image scanning.
* **Harbor Vulnerability Scan** (`.json`). Harbor artifact vulnerability report JSON (API additions/vulnerabilities,
  with or without the media-type wrapper).
* **Sysdig Vulnerability Report** (`.csv`, `.json`). Sysdig Secure vulnerability report CSV and sysdig-cli-scanner JSON
  scan result. Also accepted as: Sysdig CLI Scan.
* **Trivy Operator Scan** (`.json`). Trivy Operator reports from a Kubernetes cluster (kubectl get vulnerabilityreports,
  configauditreports or exposedsecretreports -o json): image vulnerabilities, failed configuration checks and exposed
  secrets per workload.
* **Trivy Scan** (`.json`). Aqua Trivy JSON output: OS/library vulnerabilities, IaC misconfigurations and secrets
  (image, fs, repo, config and k8s scans). Also accepted as: Trivy.
* **Twistlock Image Scan** (`.json`, `.csv`). Prisma Cloud Compute (Twistlock) twistcli JSON image scan and the Compute
  console vulnerability CSV export. Also accepted as: Prisma Cloud Compute Scan, Twistlock Scan.

## DAST

Web application scanners (dynamic testing). 13 formats.

* **Acunetix Scan** (`.xml`). Acunetix XML scan export (ScanGroup/Scan/ReportItems).
* **AppSpider Scan** (`.xml`). Rapid7 AppSpider VulnerabilitiesSummary.xml report (VulnSummary/VulnList/Vuln). Also
  accepted as: Rapid7 AppSpider Scan.
* **Burp Scan** (`.xml`). Burp Suite Professional/Enterprise XML issue export (request/response may be base64 encoded).
  Also accepted as: Burp Suite Scan, Burp Enterprise Scan.
* **Fortify WebInspect Scan** (`.xml`). Fortify WebInspect XML export (Sessions/Session/Issues); one finding per check
  and URL. Also accepted as: WebInspect Scan.
* **GitLab DAST Report** (`.json`). GitLab DAST report (gl-dast-report.json) of browser-based DAST and the older
  ZAP-based DAST.
* **HCL AppScan Scan** (`.xml`). HCL / IBM AppScan Standard XML report (xml-report) and HCL AppScan on Cloud (ASoC) XML
  issue export. Also accepted as: AppScan Standard Scan, IBM AppScan DAST.
* **Invicti Scan** (`.json`, `.xml`). Invicti / Netsparker (Enterprise, Standard, Acunetix 360) JSON or XML
  vulnerabilities report. Also accepted as: Netsparker Scan, Acunetix360 Scan.
* **Nikto Scan** (`.json`, `.xml`). Nikto JSON or XML report of web server misconfigurations and risky files.
* **Nuclei Scan** (`.json`, `.jsonl`). ProjectDiscovery Nuclei JSON lines or JSON array output; matches grouped per
  template with each target as a location.
* **Qualys Webapp Scan** (`.xml`). Qualys Web Application Scanning XML report (vulnerabilities, sensitive content and
  information gathered). Also accepted as: Qualys WAS Scan.
* **Wapiti Scan** (`.json`, `.xml`). Wapiti web application scanner JSON (-f json) or XML (-f xml) report.
* **WPScan** (`.json`). WPScan 3.x JSON report (wpscan --format json): WordPress core, theme and plugin vulnerabilities
  and interesting findings. Also accepted as: WPScan JSON.
* **ZAP Scan** (`.xml`, `.json`). OWASP ZAP traditional XML or JSON report; one finding per alert type with every
  affected URL as a location. Also accepted as: OWASP ZAP Scan.

## IaC

Infrastructure as code and Kubernetes configuration checks. 7 formats.

* **Checkov Scan** (`.json`). Checkov JSON report for Terraform, CloudFormation, Kubernetes, Dockerfile, Helm, ARM,
  secrets and SCA checks.
* **Hadolint Dockerfile check** (`.json`). Hadolint JSON output (Dockerfile best practices and embedded ShellCheck
  rules). Also accepted as: Hadolint Scan.
* **KICS Scan** (`.json`). Checkmarx KICS JSON report for Terraform, CloudFormation, Kubernetes, Docker, Ansible and
  other IaC.
* **Kubeaudit Scan** (`.json`, `.jsonl`, `.log`). Shopify kubeaudit JSON-lines output (kubeaudit all --format json) for
  Kubernetes manifests and clusters.
* **Kubescape JSON Importer** (`.json`). Kubescape JSON results for Kubernetes clusters and manifests (NSA, MITRE, CIS
  frameworks). Also accepted as: Kubescape Scan.
* **Terrascan Scan** (`.json`). Terrascan JSON report (terrascan scan -o json) of policy violations in Terraform,
  Kubernetes, Helm, CloudFormation and Dockerfiles.
* **TFSec Scan** (`.json`). tfsec JSON results for Terraform (AWS, Azure, GCP, Kubernetes ... checks).

## Infrastructure

Network, host and TLS scanners, endpoint agents and configuration audits. 15 formats.

* **CrowdStrike Falcon Spotlight Scan** (`.csv`, `.json`). CrowdStrike Falcon Spotlight vulnerabilities: console CSV
  export or Spotlight API (combined vulnerabilities) JSON. Also accepted as: CrowdStrike Spotlight Scan.
* **kube-bench Scan** (`.json`). kube-bench JSON results of the CIS Kubernetes Benchmark (FAIL and WARN checks). Also
  accepted as: CIS Kubernetes Benchmark (kube-bench).
* **Lynis Scan** (`.dat`, `.txt`). Lynis system audit report (lynis-report.dat): warnings, suggestions and vulnerable
  packages. Also accepted as: Lynis Audit.
* **ManageEngine Vulnerability Manager Plus** (`.json`). ManageEngine Vulnerability Manager Plus / Endpoint Central
  vulnerability API export (JSON). Also accepted as: ManageEngine Endpoint Central.
* **Microsoft Defender for Endpoint Scan** (`.json`, `.csv`). Microsoft Defender for Endpoint vulnerability management
  data: machinesVulnerabilities API or software-vulnerabilities-by-machine export (JSON or CSV). Also accepted as:
  MSDefender Parser, Defender Vulnerability Management Scan.
* **Nmap Scan** (`.xml`). Nmap XML output: open ports as informational findings plus vulners/NSE vuln script results.
* **Openscap Vulnerability Scan** (`.xml`). OpenSCAP `oscap xccdf eval` results: XCCDF 1.2 Benchmark/TestResult or ARF
  report; failed rules become findings. Also accepted as: OpenSCAP Scan, OpenSCAP XCCDF Scan.
* **OpenVAS Scan** (`.xml`, `.csv`). Greenbone/OpenVAS XML report or CSV results export; results grouped per NVT with
  hosts as locations. Also accepted as: Greenbone Scan, OpenVAS Parser.
* **Qualys Scan** (`.xml`, `.csv`). Qualys VM/VMDR XML or CSV: scan results, and Scan-based or Host-based vulnerability
  reports; grouped per QID with hosts as locations. Also accepted as: Qualys VMDR Scan.
* **Rapid7 InsightVM Scan** (`.xml`). Rapid7 InsightVM / Nexpose XML Export 2.0 report; one finding per vulnerability
  per asset. Also accepted as: Nexpose Scan, InsightVM Scan.
* **SSL Labs Scan** (`.json`). Qualys SSL Labs API v3 / ssllabs-scan JSON: poor grades, TLS vulnerabilities, protocols,
  cipher suites and certificate issues. Also accepted as: Qualys SSL Labs Scan.
* **SSLyze Scan (JSON)** (`.json`). SSLyze 5.x/6.x --json_out results; one finding per TLS weakness (protocol, cipher,
  vulnerability, certificate, HSTS) per server. Also accepted as: Sslyze Scan.
* **Tenable Scan** (`.nessus`, `.xml`, `.csv`). Tenable Nessus/Tenable.io/Tenable.sc .nessus XML or CSV export; findings
  grouped per plugin with every host as a location. Also accepted as: Nessus Scan, Tenable.sc Scan, Tenable.io Scan.
* **Testssl Scan** (`.json`, `.csv`). testssl.sh --jsonfile, --jsonfile-pretty or --csvfile results; only checks rated
  LOW or above become findings. Also accepted as: testssl.sh Scan.
* **Wazuh** (`.json`). Wazuh vulnerability detector data: 4.x API /vulnerability/{agent_id} response or 4.8+ indexer
  (wazuh-states-vulnerabilities) export. Also accepted as: Wazuh Scan, Wazuh Vulnerability Scan.

## Mobile

Mobile application analysis. 1 formats.

* **MobSF Scan** (`.json`). MobSF static analysis JSON report (Android / iOS) and mobsfscan CLI JSON output. Also
  accepted as: Mobile Security Framework Scan.

## Other

Formats that any tool or person can write. 1 formats.

* **Generic Findings Import** (`.csv`, `.xlsx`, `.docx`, `.json`). Findings from a spreadsheet, a Word report or JSON:
  CSV, Excel (.xlsx) or Word (.docx) with Title and Severity columns (download a template), or the generic JSON format.
  Host columns (IP, DNS, host name, FQDN, NetBIOS) and, *(new in 1.1.14)*, a **Port** column send each row to its
  server or to the application on that port with **Many assets**
  ([Excel, Word and CSV findings](../import/03-spreadsheets-and-word.md#hosts-and-the-asset-column)).

## Pentest

Penetration tests, bug bounty programs and GRC findings. 3 formats.

* **BugCrowd Scan** (`.csv`). Bugcrowd submissions CSV export (priority P1-P5, state, VRT, target, bug URL). Also
  accepted as: Bugcrowd Submissions.
* **CISO Assistant** (`.json`). CISO Assistant findings (pentests, audits, red team) and vulnerabilities: the JSON of
  its API (/api/findings/, /api/vulnerabilities/), one page or the list of results; open items only.
* **HackerOne Cases** (`.json`). HackerOne API v1 reports JSON (GET /v1/reports) with severity, weakness and structured
  scope. Also accepted as: HackerOne Scan.

## SAST

Static code analysis (source code, linters and code-quality reports). 35 formats.

* **Bandit Scan** (`.json`). Bandit JSON report for Python source code.
* **Bearer CLI** (`.json`). Bearer CLI security report in JSON (bearer scan --format json), grouped by severity. Also
  accepted as: Bearer Scan.
* **Brakeman Scan** (`.json`). Brakeman JSON report for Ruby on Rails applications.
* **Checkmarx One Scan** (`.json`). Checkmarx One JSON scan results (CLI JSON report or results API) with SAST, SCA and
  KICS findings. Also accepted as: Checkmarx One SAST Scan.
* **Checkmarx Scan** (`.xml`). Checkmarx CxSAST XML report (CxXMLResults): one finding per query result with its source
  and sink. Also accepted as: Checkmarx SAST Scan, Checkmarx Scan detailed.
* **Checkstyle Scan** (`.xml`). Checkstyle XML results, also written by ESLint, detekt, ktlint, PHP_CodeSniffer,
  ShellCheck and other linters.
* **Code Climate Report** (`.json`). Code Climate issues JSON, also the GitLab Code Quality report
  (gl-code-quality-report.json) many linters write. Also accepted as: GitLab Code Quality Report.
* **Codechecker Report native** (`.json`). CodeChecker JSON export (CodeChecker parse --export json): Clang Static
  Analyzer, clang-tidy and other analyzers.
* **Coverity Scan JSON Report** (`.json`). Coverity JSON report (cov-format-errors --json-output-v7 / v10,
  cov-run-desktop, coverity scan) of quality and security issues.
* **Cppcheck Scan** (`.xml`). Cppcheck XML report (version 2) for C and C++ code.
* **DevSkim Scan** (`.json`, `.sarif`). Microsoft DevSkim JSON report (devskim analyze -f json); DevSkim SARIF is read
  too.
* **ESLint Scan** (`.json`). ESLint JSON output (JavaScript/TypeScript); security plugin rules are rated higher.
* **Flawfinder Scan** (`.csv`, `.sarif`). Flawfinder CSV report (--csv) for C and C++ code; Flawfinder SARIF (--sarif)
  is read too.
* **Fortify Scan** (`.fpr`, `.fvdl`, `.xml`). Fortify Static Code Analyzer results: .fpr project file (audit.fvdl plus
  audit.xml triage) or a bare FVDL document. Also accepted as: Fortify SCA Scan, Micro Focus Fortify Scan.
* **GitHub Code Scanning Alerts** (`.json`). GitHub code scanning alerts (CodeQL and third-party SARIF uploads) exported
  from the REST API. Also accepted as: GitHub CodeQL Alerts.
* **GitLab SAST Report** (`.json`). GitLab SAST report (gl-sast-report.json) of GitLab's SAST and IaC analyzers, every
  schema version GitLab still writes.
* **Gosec Scanner** (`.json`). gosec JSON report for Go source code. Also accepted as: Gosec Scan.
* **Horusec Scan** (`.json`). Horusec JSON report (horusec start -o json) with the findings of the Horusec engine and
  its tools.
* **Infer Scan** (`.json`). Infer report.json (infer run) for C, C++, Objective-C and Java code.
* **Kiuwan Scan** (`.csv`). Kiuwan Code Security vulnerabilities exported as CSV. Also accepted as: Kiuwan SAST Scan.
* **NodeJsScan** (`.json`). njsscan (NodeJsScan) JSON report of Node.js code and template findings. Also accepted as:
  njsscan Scan.
* **PHPStan Scan** (`.json`). PHPStan JSON report (phpstan analyse --error-format=json) for PHP code.
* **PMD Scan** (`.csv`, `.xml`). PMD CSV or XML report (pmd check -f csv / -f xml): the Security, Error Prone and
  Multithreading rules and custom rule sets, for Java, Apex, JavaScript and the other PMD languages.
* **Psalm Scan** (`.json`, `.sarif`). Psalm JSON report (--output-format=json) for PHP, taint analysis issues included;
  Psalm SARIF is read too.
* **Rubocop Scan** (`.json`). RuboCop JSON report (rubocop --format json) for Ruby: every offense, the Security cops
  rated higher.
* **SARIF** (`.sarif`, `.json`). Any tool producing SARIF 2.1.0 output (CodeQL, Semgrep, Checkov, ESLint, Bandit, Snyk
  Code, ...).
* **Semgrep JSON Report** (`.json`). Semgrep CLI/App JSON output (code findings and Supply Chain reachability findings).
  Also accepted as: Semgrep Scan.
* **ShellCheck Scan** (`.json`). ShellCheck JSON report (shellcheck -f json1, or the legacy -f json) for shell scripts.
* **Slither Scan** (`.json`). Slither JSON report (slither --json) for Solidity smart contracts: detectors with impact
  and confidence.
* **Snyk Code Scan** (`.json`, `.sarif`). Snyk Code results (snyk code test --json or --sarif); issues ignored in Snyk
  are left out.
* **SonarQube Scan** (`.json`). SonarQube/SonarCloud issues and security hotspots exported from the Web API as JSON.
  Also accepted as: SonarQube API Export, SonarCloud Scan.
* **SpotBugs Scan** (`.xml`). SpotBugs / FindBugs XML report (BugCollection), including Find Security Bugs results. Also
  accepted as: FindSecBugs Scan, FindBugs Scan.
* **Staticcheck Scan** (`.json`). Staticcheck JSON report (staticcheck -f json, one diagnostic per line) for Go code.
* **VCG Scan** (`.xml`, `.csv`). VisualCodeGrepper (VCG) XML or CSV export for C/C++, Java, C#, VB, PHP, PL/SQL, COBOL
  and R code.
* **Veracode Scan** (`.xml`). Veracode Detailed Report XML with static, dynamic and software composition analysis (SCA)
  flaws. Also accepted as: Veracode Detailed Report.

## SCA

Software composition analysis: vulnerable, outdated or end-of-life packages. 32 formats.

* **AuditJS Scan** (`.json`). Sonatype AuditJS JSON output (auditjs ossi --json) for npm dependencies, checked against
  OSS Index.
* **Blackduck Hub Scan** (`.csv`, `.zip`, `.json`). Black Duck project version vulnerability report (security CSV or the
  report ZIP containing it) and the REST API vulnerable-bom-components JSON. Also accepted as: Black Duck Scan,
  BlackDuck API.
* **bomber Scan** (`.json`). bomber JSON output (bomber scan --output json) of the vulnerable packages of an SBOM.
* **Bundler-Audit Scan** (`.txt`, `.json`). bundler-audit (`bundle-audit check`) text output or `--format json` report
  of vulnerable gems in Gemfile.lock.
* **CargoAudit Scan** (`.json`). cargo-audit `--json` report of vulnerable, unmaintained, unsound and yanked Rust crates
  (RustSec). Also accepted as: cargo-audit Scan.
* **Composer Audit Scan** (`.json`). Composer `composer audit --format=json` report of PHP packages with security
  advisories (and abandoned packages).
* **CycloneDX Scan** (`.json`, `.cdx.json`). CycloneDX JSON BOM or VEX document with a vulnerabilities section (spec
  1.4-1.6). Also accepted as: CycloneDX VEX.
* **Dependency Check Scan** (`.xml`, `.json`). OWASP Dependency-Check XML or JSON report. Also accepted as: OWASP
  Dependency Check Scan.
* **Dependency Track Finding Packaging Format (FPF) Export** (`.json`, `.fpf`). OWASP Dependency-Track Finding Packaging
  Format (FPF) v1.x export, including analysis state and suppression. Also accepted as: Dependency-Track Scan.
* **Dotnet Vulnerable Packages Scan** (`.json`). The .NET SDK's dotnet list package --vulnerable --format json report of
  vulnerable NuGet packages.
* **FOSSA - Connectors Import** (`.json`). FOSSA issues (fossa test --format json, or the FOSSA API issues export):
  vulnerabilities, licence and policy issues. Also accepted as: FOSSA Scan.
* **GitHub Dependabot Alerts** (`.json`). GitHub Dependabot alerts exported from the REST API (list) or the GraphQL
  vulnerabilityAlerts query. Also accepted as: Github Vulnerability Scan.
* **GitLab Dependency Scanning Report** (`.json`). GitLab dependency scanning report
  (gl-dependency-scanning-report.json), every schema version GitLab still writes.
* **Govulncheck Scanner** (`.json`). govulncheck `-json` output (stream of config/progress/osv/finding messages) for Go
  modules and binaries. Also accepted as: govulncheck Scan.
* **JFrog Xray Unified Scan** (`.json`). JFrog Xray vulnerabilities export (unified rows JSON) and the Xray REST API
  artifact summary JSON. Also accepted as: JFrog Xray Scan, JFrog Xray API Summary Artifact Scan.
* **Mend Scan** (`.json`). Mend (WhiteSource) SCA vulnerability report JSON: legacy vulnerability report / alerts API
  and the Mend Platform API 3.0 findings. Also accepted as: Whitesource Scan, Mend SCA Scan.
* **Meterian Scan** (`.json`). Meterian JSON report of vulnerable open-source dependencies, for every language it scans.
* **Mix Audit Scan** (`.json`). mix_audit JSON output (mix deps.audit --format json) for Elixir and Hex dependencies in
  mix.lock.
* **Nancy Scan** (`.json`). Sonatype Nancy JSON output (nancy sleuth --output json) for Go module dependencies.
* **NPM Audit Scan** (`.json`). npm audit --json output (npm v7+ report version 2 and the legacy npm 6 advisories
  format). Also accepted as: NPM Audit v7+ Scan.
* **OssIndex Devaudit SCA Scan Importer** (`.json`). Sonatype OSS Index DevAudit JSON output (--output-file) for NuGet,
  npm, Composer, Bower, OS and other packages. Also accepted as: DevAudit Scan.
* **OSV Scan** (`.json`). Google OSV-Scanner JSON output for lockfiles, SBOMs and container images. Also accepted as:
  OSV-Scanner Scan.
* **PHP Symfony Security Check** (`.json`). Symfony security check JSON output (symfony check:security,
  local-php-security-checker) of vulnerable Composer packages. Also accepted as: Symfony Security Check Scan.
* **pip-audit Scan** (`.json`). pip-audit JSON report of vulnerable Python packages (PyPI advisory database / OSV). Also
  accepted as: Pip Audit Scan.
* **Retire.js Scan** (`.json`). Retire.js JSON report of vulnerable JavaScript libraries. Also accepted as: RetireJS
  Scan.
* **Safety Scan** (`.json`). Safety CLI JSON report of vulnerable Python packages (safety check --json 1.x/2.x and
  safety scan --output json 3.x). Also accepted as: Safety (pyup) Scan.
* **Scantist Scan** (`.json`). Scantist SCA JSON report of vulnerable open-source libraries (one row per issue).
* **Snyk Scan** (`.json`, `.sarif`). Snyk CLI JSON for Open Source and Container tests (single or --all-projects); Snyk
  Code SARIF is also accepted. Also accepted as: Snyk Open Source Scan, Snyk Container Scan.
* **Sonatype Application Scan** (`.json`). Sonatype Nexus IQ application report JSON (raw report with security data, or
  the policy violations report). Also accepted as: Sonatype Nexus IQ Scan.
* **uv audit Scan** (`.json`). uv audit JSON output (uv audit --output-format json, uv tool audit) for Python
  dependencies.
* **Xeol Parser** (`.json`). xeol JSON output (-o json) of end-of-life packages in container images, directories and
  SBOMs. Also accepted as: Xeol Scan.
* **Yarn Audit Scan** (`.json`, `.jsonl`). yarn audit JSON output: yarn v1 `yarn audit --json` (JSON lines) and yarn
  berry `yarn npm audit --json`.

## Secrets

Hard-coded secrets in code, files, git history and other systems. 16 formats.

* **2ms Scan** (`.json`). Checkmarx 2ms JSON report of secrets in files, git history, Confluence, Discord, Slack and
  Paligo.
* **CredScan Scan** (`.csv`). Microsoft Credential Scanner (CredScan) CSV output.
* **Detect-secrets Scan** (`.baseline`, `.json`). Yelp detect-secrets baseline JSON (.secrets.baseline from
  detect-secrets scan / audit). Also accepted as: detect-secrets Baseline.
* **Ggshield Scan** (`.json`). GitGuardian ggshield secret scan JSON output (path, repo, docker and commit-range scans).
  Also accepted as: GitGuardian Scan.
* **Github Secrets Detection Report Scan** (`.json`). GitHub secret scanning alerts exported from the REST API
  (repository, organization or enterprise list); secrets are masked. Also accepted as: GitHub Secret Scanning Alerts.
* **GitLab Secret Detection Report** (`.json`). GitLab secret detection report (gl-secret-detection-report.json);
  secrets are masked.
* **Gitleaks Scan** (`.json`). Gitleaks JSON report of hard-coded secrets in git repositories and files.
* **Kingfisher Scan** (`.json`, `.jsonl`). MongoDB Kingfisher secret scan JSON or JSON lines report (kingfisher scan
  --format json / jsonl), 1.x and 2.x.
* **n0s1 Scanner** (`.json`). n0s1 JSON report of secrets leaked in Jira, Confluence, GitHub, GitLab, Slack and other
  platforms.
* **Nosey Parker Scan** (`.jsonl`, `.json`). Nosey Parker findings report (noseyparker report --format json or --format
  jsonl), v0.14 and later.
* **Rusty Hog Scan** (`.json`). Rusty Hog JSON output (Choctaw, Duroc, Gottingen, Essex, Hante, Ankamali and Berkshire
  hogs). Also accepted as: Choctaw Hog Scan, Duroc Hog Scan, Gottingen Hog Scan, Essex Hog Scan, Hante Hog Scan,
  Ankamali Hog Scan, Berkshire Hog Scan.
* **Secretlint Scan** (`.json`). secretlint JSON formatter output (secretlint --format json).
* **Talisman Scan** (`.json`). ThoughtWorks Talisman scan report JSON (talisman --scan --reportdirectory, report.json).
* **Tartufo Scan** (`.json`). tartufo JSON output (tartufo --output-format json) of secrets in git history and folders.
* **Trufflehog Scan** (`.json`, `.jsonl`). TruffleHog v3 JSON lines output (git, GitHub, filesystem, Docker, S3
  sources), verified secrets rated Critical. Also accepted as: TruffleHog v3 Scan.
* **Whispers Scan** (`.json`). Whispers JSON output of hard-coded secrets and dangerous functions in config files and
  code (1.x and 2.x).

## Catalog groups

The **Tool catalog** on **Connect › Upstream** shows one card per format, under the name people know the tool by, in
these groups:

* **Vulnerability management**: the Infrastructure formats, except the two below and kube-bench.
* **Endpoint security**: CrowdStrike Falcon Spotlight and Microsoft Defender for Endpoint.
* **Web application scanning (DAST)**: the DAST and API formats.
* **Code (SAST)** and **Dependencies (SCA)**: the SAST and SCA formats, except the next ones.
* **Code and dependencies (SAST / SCA)**: Checkmarx One, Semgrep, Snyk and Veracode.
* **Secrets**, **Infrastructure as code**, **Mobile**: the Secrets, IaC and Mobile formats.
* **Cloud and containers**: the Cloud and Container formats, and kube-bench.
* **Pentests and bug bounty**: Bugcrowd and HackerOne.
* **Platforms and report feeds**: CISO Assistant, SARIF and the generic findings format.

## Related

* [API connectors](02-api-connectors.md)
* [Excel, Word and CSV findings](../import/03-spreadsheets-and-word.md)
* [Universal Parser](../import/04-universal-parser.md)
* [Scanner connectors](../connectors/02-scanner-connectors.md)
