# Report formats

[Documentation](../README.md) › [Supported Tools](README.md)

Yaqiz reads 143 report formats out of the box, one scanner for each. This page lists every scanner, grouped by
category as in the **Scan type** picker on **Intake › Upload scan**, with the file types it accepts, what it reads
and the names it had until 1.1.28. To upload a report, see
[One asset or many assets](../import/02-one-or-many-assets.md). To pull findings from a tool's API instead, see
[API connectors](02-api-connectors.md).

## How to use this list

* **The name in bold is the scanner**: choose it in the **Scan type** picker, send it as `upload_format` from a
  pipeline on `/api/v3/` (`scan_type` on `/api/v2/`, the 1.x API for scripts; [CI/CD
  pipelines](../automation/02-ci-cd.md)), or choose it as the **Report format** of a report-file connector
  ([Scanner connectors](../connectors/02-scanner-connectors.md#collect-report-files)).
* *(New in 1.1.29)* **"Earlier names"** are the names the same scanner had until 1.1.28, when some tools had several
  scan types. They still work when you upload, in the API, the CLI and pipelines: `upload_format=Trivy Scan` lands on
  **Trivy**. The picker shows them under the scanner's name after **Also:**, and its search finds them. An update of a
  scan may send any name of the scan's scanner ([Update a scan](../import/05-reimport.md)).
* **The file types** are what the format usually comes as. The picker shows them, and **Upload scan** warns when the
  file's extension does not match. Fortify `.fpr` and Black Duck report `.zip` files are uploaded as they are.
* **A format that is not listed** can still come in: write your findings into a
  [Generic findings file](../import/03-spreadsheets-and-word.md) spreadsheet, or teach Yaqiz the format with a
  [custom format](../import/04-universal-parser.md), from CSV, JSON, XML or Excel *(new in 2.2.0)*. Custom formats
  appear in the picker under **Other**.
* The picker's search box finds a scanner by its name, an earlier name, its category, a word of its description or a
  file extension, and shows how many scan types exist.
* *(New in 2.1.0)* **Fixed findings in a report**: when the report itself marks a finding as fixed, a false positive or
  not open, a scan update closes the finding ([When the report says what is
  fixed](../import/05-reimport.md#when-the-report-says-what-is-fixed-new-in-210)).
* *(New in 2.2.0)* **Reachability**: some scanners say whether the vulnerable code can be reached. The reports of **Snyk
  Open Source and Container**, **Semgrep**, **Black Duck** and **govulncheck** fill in the **Reachability** of new
  findings, which counts in their priority ([What happens on
  upload](../import/01-introduction.md#what-happens-on-upload)).

This list is generated from the parser registry of Yaqiz 1.1.13, unchanged up to 2.2.2, with the scanner names of
1.1.29. The same 143 scanners are the tools of the **Tool catalog** on **Intake › Connected tools**, which groups them
a little differently (see [Catalog groups](#catalog-groups)).

## Categories

| Category | Scanners | What the category holds |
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

These are the categories of the scanners, shown in the **Category** column of the
[Scans list](../import/06-import-history.md). Each finding also has a category of its own, such as **Windows OS**,
**Database** or **Application**, which decides who owns it ([Categories](../findings/01-introduction.md#categories)).
*(new in 1.1.28)* The findings of the SAST, SCA, Secrets, IaC and Container scanners are **Application** findings, even
when they name a product: "react-router", "redis-py", "pg (node-postgres)" or "sqlite-jdbc" in a dependency scan are
libraries of your application, not a router or a database server. Until 1.1.26 such findings could be filed as
**Network / hardware**, **Database**, **Web** or **Unix / Linux OS**. Operating-system advisories, whose title names
the operating system (such as "Ubuntu …" or "Red Hat …") or a Windows update, stay **Unix / Linux OS** or **Windows
OS**. With the default routes, Application findings go to the asset's **Application owner**
([Vulnerability routing](../administration/10-vulnerability-routing.md)).

## API

API security testing reports. 2 scanners.

* <a name="format-gitlab-api-fuzzing-report-scan"></a>**GitLab API fuzzing** (`.json`). GitLab API fuzzing report (gl-api-fuzzing-report.json) and coverage-guided fuzzing
  report (gl-coverage-fuzzing-report.json). Earlier name: GitLab API Fuzzing Report Scan.
* <a name="format-stackhawk-hawkscan"></a>**StackHawk** (`.json`). StackHawk HawkScan scan-completed webhook JSON (scanCompleted.scan and findings with their
  paths). Earlier names: StackHawk HawkScan, StackHawk Scan.

## Cloud

Cloud security posture and cloud workload findings. 7 scanners.

* <a name="format-aws-inspector2-scan"></a>**Amazon Inspector** (`.json`). Amazon Inspector v2 findings JSON (aws inspector2 list-findings): package, network
  reachability and code findings. Earlier names: AWS Inspector2 Scan, Amazon Inspector Scan.
* <a name="format-aws-security-hub-scan"></a>**AWS Security Hub** (`.json`). AWS Security Hub ASFF findings JSON (Security Hub controls, Inspector, GuardDuty,
  Macie, partner products). Earlier names: AWS Security Hub Scan, AWS Security Finding Format (ASFF) Scan.
* <a name="format-google-cloud-security-command-center-scan"></a>**Google Security Command Center** (`.json`). Google Cloud Security Command Center findings JSON (gcloud scc findings
  list --format=json, or the findings.list API response). Earlier names: Google Cloud Security Command Center Scan, GCP
  SCC Scan.
* <a name="format-microsoft-defender-for-cloud-scan"></a>**Microsoft Defender for Cloud** (`.csv`). Microsoft Defender for Cloud recommendations CSV export (unhealthy
  resources only). Earlier names: Microsoft Defender for Cloud Scan, Azure Security Center Recommendations Scan.
* <a name="format-prowler-scan"></a>**Prowler** (`.json`, `.ocsf.json`). Prowler OCSF JSON (v4+) or v3 JSON output for AWS, Azure, GCP and Kubernetes;
  failed checks only. Earlier name: Prowler Scan.
* <a name="format-scout-suite-scan"></a>**ScoutSuite** (`.js`, `.json`). NCC Group ScoutSuite results file
  (scoutsuite_results_&lt;provider&gt;-&lt;account&gt;.js or its JSON) for AWS, Azure, GCP and other clouds. Earlier
  names: Scout Suite Scan, ScoutSuite Scan.
* <a name="format-wiz-scan"></a>**Wiz** (`.csv`). Wiz Issues CSV export (and the Wiz vulnerability findings CSV). Earlier names: Wiz Scan, Wiz Issues
  Scan.

## Container

Container image and Kubernetes workload scanners. 11 scanners.

* <a name="format-anchore-engine-scan"></a>**Anchore Enterprise** (`.json`). Anchore Engine/Enterprise image vulnerability report (`vulnerabilities` list with
  package and feed data). Earlier names: Anchore Engine Scan, Anchore Enterprise Scan.
* <a name="format-aqua-scan"></a>**Aqua Security** (`.json`). Aqua Security image scan JSON (scannercli --jsonfile / console scan result, and the older
  'cves' layout). Earlier names: Aqua Scan, Aqua Security Scan.
* <a name="format-clair-scan"></a>**Clair** (`.json`). Clair v4 vulnerability report JSON, clairctl report or klar output. Earlier name: Clair Scan.
* <a name="format-docker-scout-scan"></a>**Docker Scout** (`.sarif`, `.json`). Docker Scout `cves` output in SARIF or GitLab container-scanning JSON format.
  Earlier name: Docker Scout Scan.
* <a name="format-gitlab-container-scan"></a>**GitLab container scanning** (`.json`). GitLab container scanning report (gl-container-scanning-report.json), also of
  container scanning for the registry and cluster image scanning. Earlier name: GitLab Container Scan.
* <a name="format-anchore-grype"></a>**Grype** (`.json`). Anchore Grype JSON output for container images, directories and SBOMs. Earlier names: Anchore
  Grype, Grype Scan.
* <a name="format-harbor-vulnerability-scan"></a>**Harbor** (`.json`). Harbor artifact vulnerability report JSON (API additions/vulnerabilities, with or without the
  media-type wrapper). Earlier name: Harbor Vulnerability Scan.
* <a name="format-twistlock-image-scan"></a>**Prisma Cloud Compute (Twistlock)** (`.json`, `.csv`). Prisma Cloud Compute (Twistlock) twistcli JSON image scan and
  the Compute console vulnerability CSV export. Earlier names: Twistlock Image Scan, Prisma Cloud Compute Scan,
  Twistlock Scan.
* <a name="format-sysdig-vulnerability-report"></a>**Sysdig** (`.csv`, `.json`). Sysdig Secure vulnerability report CSV and sysdig-cli-scanner JSON scan result. Earlier
  names: Sysdig Vulnerability Report, Sysdig CLI Scan.
* <a name="format-trivy-scan"></a>**Trivy** (`.json`). Aqua Trivy JSON output: OS/library vulnerabilities, IaC misconfigurations and secrets (image, fs,
  repo, config and k8s scans). Earlier name: Trivy Scan.
* <a name="format-trivy-operator-scan"></a>**Trivy Operator** (`.json`). Trivy Operator reports from a Kubernetes cluster (kubectl get vulnerabilityreports,
  configauditreports or exposedsecretreports -o json): image vulnerabilities, failed configuration checks and exposed
  secrets per workload. Earlier name: Trivy Operator Scan.

## DAST

Web application scanners (dynamic testing). 13 scanners.

* <a name="format-acunetix-scan"></a>**Acunetix** (`.xml`). Acunetix XML scan export (ScanGroup/Scan/ReportItems). Earlier name: Acunetix Scan.
* <a name="format-burp-scan"></a>**Burp Suite** (`.xml`). Burp Suite Professional/Enterprise XML issue export (request/response may be base64 encoded).
  Earlier names: Burp Scan, Burp Suite Scan, Burp Enterprise Scan.
* <a name="format-fortify-webinspect-scan"></a>**Fortify WebInspect** (`.xml`). Fortify WebInspect XML export (Sessions/Session/Issues); one finding per check and
  URL. Earlier names: Fortify WebInspect Scan, WebInspect Scan.
* <a name="format-gitlab-dast-report"></a>**GitLab DAST** (`.json`). GitLab DAST report (gl-dast-report.json) of browser-based DAST and the older ZAP-based
  DAST. Earlier name: GitLab DAST Report.
* <a name="format-hcl-appscan-scan"></a>**HCL AppScan** (`.xml`). HCL / IBM AppScan Standard XML report (xml-report) and HCL AppScan on Cloud (ASoC) XML issue
  export. Earlier names: HCL AppScan Scan, AppScan Standard Scan, IBM AppScan DAST.
* <a name="format-invicti-scan"></a>**Invicti (Netsparker)** (`.json`, `.xml`). Invicti / Netsparker (Enterprise, Standard, Acunetix 360) JSON or XML
  vulnerabilities report. Earlier names: Invicti Scan, Netsparker Scan, Acunetix360 Scan.
* <a name="format-nikto-scan"></a>**Nikto** (`.json`, `.xml`). Nikto JSON or XML report of web server misconfigurations and risky files. Earlier name:
  Nikto Scan.
* <a name="format-nuclei-scan"></a>**Nuclei** (`.json`, `.jsonl`). ProjectDiscovery Nuclei JSON lines or JSON array output; matches grouped per template
  with each target as a location. Earlier name: Nuclei Scan.
* <a name="format-qualys-webapp-scan"></a>**Qualys WAS** (`.xml`). Qualys Web Application Scanning XML report (vulnerabilities, sensitive content and
  information gathered). Earlier names: Qualys Webapp Scan, Qualys WAS Scan.
* <a name="format-appspider-scan"></a>**Rapid7 AppSpider** (`.xml`). Rapid7 AppSpider VulnerabilitiesSummary.xml report (VulnSummary/VulnList/Vuln). Earlier
  names: AppSpider Scan, Rapid7 AppSpider Scan.
* <a name="format-wapiti-scan"></a>**Wapiti** (`.json`, `.xml`). Wapiti web application scanner JSON (-f json) or XML (-f xml) report. Earlier name:
  Wapiti Scan.
* <a name="format-wpscan"></a>**WPScan** (`.json`). WPScan 3.x JSON report (wpscan --format json): WordPress core, theme and plugin vulnerabilities
  and interesting findings. Earlier name: WPScan JSON.
* <a name="format-zap-scan"></a>**ZAP** (`.xml`, `.json`). OWASP ZAP traditional XML or JSON report; one finding per alert type with every affected
  URL as a location. Earlier names: ZAP Scan, OWASP ZAP Scan.

## IaC

Infrastructure as code and Kubernetes configuration checks. 7 scanners.

* <a name="format-checkov-scan"></a>**Checkov** (`.json`). Checkov JSON report for Terraform, CloudFormation, Kubernetes, Dockerfile, Helm, ARM, secrets
  and SCA checks. Earlier name: Checkov Scan.
* <a name="format-hadolint-dockerfile-check"></a>**Hadolint** (`.json`). Hadolint JSON output (Dockerfile best practices and embedded ShellCheck rules). Earlier names:
  Hadolint Dockerfile check, Hadolint Scan.
* <a name="format-kics-scan"></a>**KICS** (`.json`). Checkmarx KICS JSON report for Terraform, CloudFormation, Kubernetes, Docker, Ansible and other
  IaC. Earlier name: KICS Scan.
* <a name="format-kubeaudit-scan"></a>**Kubeaudit** (`.json`, `.jsonl`, `.log`). Shopify kubeaudit JSON-lines output (kubeaudit all --format json) for
  Kubernetes manifests and clusters. Earlier name: Kubeaudit Scan.
* <a name="format-kubescape-json-importer"></a>**Kubescape** (`.json`). Kubescape JSON results for Kubernetes clusters and manifests (NSA, MITRE, CIS frameworks).
  Earlier names: Kubescape JSON Importer, Kubescape Scan.
* <a name="format-terrascan-scan"></a>**Terrascan** (`.json`). Terrascan JSON report (terrascan scan -o json) of policy violations in Terraform, Kubernetes,
  Helm, CloudFormation and Dockerfiles. Earlier name: Terrascan Scan.
* <a name="format-tfsec-scan"></a>**tfsec** (`.json`). tfsec JSON results for Terraform (AWS, Azure, GCP, Kubernetes ... checks). Earlier name: TFSec
  Scan.

## Infrastructure

Network, host and TLS scanners, endpoint agents and configuration audits. 15 scanners.

* <a name="format-crowdstrike-falcon-spotlight-scan"></a>**CrowdStrike Falcon Spotlight** (`.csv`, `.json`). CrowdStrike Falcon Spotlight vulnerabilities: console CSV export
  or Spotlight API (combined vulnerabilities) JSON. Earlier names: CrowdStrike Falcon Spotlight Scan, CrowdStrike
  Spotlight Scan.
* <a name="format-kube-bench-scan"></a>**kube-bench** (`.json`). kube-bench JSON results of the CIS Kubernetes Benchmark (FAIL and WARN checks). Earlier
  names: kube-bench Scan, CIS Kubernetes Benchmark (kube-bench).
* <a name="format-lynis-scan"></a>**Lynis** (`.dat`, `.txt`). Lynis system audit report (lynis-report.dat): warnings, suggestions and vulnerable
  packages. Earlier names: Lynis Scan, Lynis Audit.
* <a name="format-manageengine-vulnerability-manager-plus"></a>**ManageEngine Vulnerability Manager Plus** (`.json`). ManageEngine Vulnerability Manager Plus / Endpoint Central
  vulnerability API export (JSON). Earlier name: ManageEngine Endpoint Central.
* <a name="format-microsoft-defender-for-endpoint-scan"></a>**Microsoft Defender for Endpoint** (`.json`, `.csv`). Microsoft Defender for Endpoint vulnerability management data:
  machinesVulnerabilities API or software-vulnerabilities-by-machine export (JSON or CSV). Earlier names: Microsoft
  Defender for Endpoint Scan, MSDefender Parser, Defender Vulnerability Management Scan.
* <a name="format-nmap-scan"></a>**Nmap** (`.xml`). Nmap XML output: open ports as informational findings plus vulners/NSE vuln script results. Earlier
  name: Nmap Scan.
* <a name="format-openscap-vulnerability-scan"></a>**OpenSCAP** (`.xml`). OpenSCAP `oscap xccdf eval` results: XCCDF 1.2 Benchmark/TestResult or ARF report; failed rules
  become findings. Earlier names: Openscap Vulnerability Scan, OpenSCAP Scan, OpenSCAP XCCDF Scan.
* <a name="format-openvas-scan"></a>**OpenVAS (Greenbone)** (`.xml`, `.csv`). Greenbone/OpenVAS XML report or CSV results export; results grouped per NVT
  with hosts as locations. Earlier names: OpenVAS Scan, Greenbone Scan, OpenVAS Parser.
* <a name="format-qualys-scan"></a>**Qualys VMDR** (`.xml`, `.csv`). Qualys VM/VMDR XML or CSV: scan results, and Scan-based or Host-based vulnerability
  reports; grouped per QID with hosts as locations. Earlier names: Qualys Scan, Qualys VMDR Scan.
* <a name="format-rapid7-insightvm-scan"></a>**Rapid7 InsightVM** (`.xml`). Rapid7 InsightVM / Nexpose XML Export 2.0 report; one finding per vulnerability per
  asset. Earlier names: Rapid7 InsightVM Scan, Nexpose Scan, InsightVM Scan.
* <a name="format-ssl-labs-scan"></a>**SSL Labs** (`.json`). Qualys SSL Labs API v3 / ssllabs-scan JSON: poor grades, TLS vulnerabilities, protocols,
  cipher suites and certificate issues. Earlier names: SSL Labs Scan, Qualys SSL Labs Scan.
* <a name="format-sslyze-scan-json"></a>**SSLyze** (`.json`). SSLyze 5.x/6.x --json_out results; one finding per TLS weakness (protocol, cipher,
  vulnerability, certificate, HSTS) per server. Earlier names: SSLyze Scan (JSON), Sslyze Scan.
* <a name="format-tenable-scan"></a>**Tenable (Nessus, Tenable.io, Tenable.sc)** (`.nessus`, `.xml`, `.csv`). Tenable Nessus/Tenable.io/Tenable.sc .nessus
  XML or CSV export; findings grouped per plugin with every host as a location. Earlier names: Tenable Scan, Nessus
  Scan, Tenable.sc Scan, Tenable.io Scan.
* <a name="format-testssl-scan"></a>**testssl.sh** (`.json`, `.csv`). testssl.sh --jsonfile, --jsonfile-pretty or --csvfile results; only checks rated LOW
  or above become findings. Earlier names: Testssl Scan, testssl.sh Scan.
* <a name="format-wazuh"></a>**Wazuh** (`.json`). Wazuh vulnerability detector data: 4.x API /vulnerability/{agent_id} response or 4.8+ indexer
  (wazuh-states-vulnerabilities) export. Earlier names: Wazuh Scan, Wazuh Vulnerability Scan.

## Mobile

Mobile application analysis. 1 scanner.

* <a name="format-mobsf-scan"></a>**MobSF** (`.json`). MobSF static analysis JSON report (Android / iOS) and mobsfscan CLI JSON output. Earlier names:
  MobSF Scan, Mobile Security Framework Scan.

## Other

Formats that any tool or person can write. 1 scanner.

* <a name="format-generic-findings-import"></a>**Generic findings file** (`.csv`, `.xlsx`, `.docx`, `.json`). Findings from a spreadsheet, a Word report or JSON:
  CSV, Excel (.xlsx) or Word (.docx) with Title and Severity columns (download a template), or the generic JSON format.
  Host columns (IP, DNS, host name, FQDN, NetBIOS) and, *(new in 1.1.14)*, a **Port** column send each row to its server
  or to the application on that port with **Many assets** ([Excel, Word and CSV
  findings](../import/03-spreadsheets-and-word.md#hosts-and-the-asset-column)). *(new in 2.1.0)* A **Status** column
  says what is fixed ([The Status column](../import/03-spreadsheets-and-word.md#the-status-column-new-in-210)). Earlier
  name: Generic Findings Import.

## Pentest

Penetration tests, bug bounty programs and GRC findings. 3 scanners.

* <a name="format-bugcrowd-scan"></a>**Bugcrowd** (`.csv`). Bugcrowd submissions CSV export (priority P1-P5, state, VRT, target, bug URL). Earlier names:
  BugCrowd Scan, Bugcrowd Submissions.
* <a name="format-ciso-assistant"></a>**CISO Assistant** (`.json`). CISO Assistant findings (pentests, audits, red team) and vulnerabilities: the JSON of
  its API (/api/findings/, /api/vulnerabilities/), one page or the list of results; open items only.
* <a name="format-hackerone-cases"></a>**HackerOne** (`.json`). HackerOne API v1 reports JSON (GET /v1/reports) with severity, weakness and structured scope.
  Earlier names: HackerOne Cases, HackerOne Scan.

## SAST

Static code analysis (source code, linters and code-quality reports). 35 scanners.

* <a name="format-bandit-scan"></a>**Bandit** (`.json`). Bandit JSON report for Python source code. Earlier name: Bandit Scan.
* <a name="format-bearer-cli"></a>**Bearer** (`.json`). Bearer CLI security report in JSON (bearer scan --format json), grouped by severity. Earlier
  names: Bearer CLI, Bearer Scan.
* <a name="format-brakeman-scan"></a>**Brakeman** (`.json`). Brakeman JSON report for Ruby on Rails applications. Earlier name: Brakeman Scan.
* <a name="format-checkmarx-one-scan"></a>**Checkmarx One** (`.json`). Checkmarx One JSON scan results (CLI JSON report or results API) with SAST, SCA and KICS
  findings. Earlier names: Checkmarx One Scan, Checkmarx One SAST Scan.
* <a name="format-checkmarx-scan"></a>**Checkmarx SAST** (`.xml`). Checkmarx CxSAST XML report (CxXMLResults): one finding per query result with its source
  and sink. Earlier names: Checkmarx Scan, Checkmarx SAST Scan, Checkmarx Scan detailed.
* <a name="format-checkstyle-scan"></a>**Checkstyle** (`.xml`). Checkstyle XML results, also written by ESLint, detekt, ktlint, PHP_CodeSniffer, ShellCheck
  and other linters. Earlier name: Checkstyle Scan.
* <a name="format-code-climate-report"></a>**Code Climate** (`.json`). Code Climate issues JSON, also the GitLab Code Quality report
  (gl-code-quality-report.json) many linters write. Earlier names: Code Climate Report, GitLab Code Quality Report.
* <a name="format-codechecker-report-native"></a>**CodeChecker** (`.json`). CodeChecker JSON export (CodeChecker parse --export json): Clang Static Analyzer,
  clang-tidy and other analyzers. Earlier name: Codechecker Report native.
* <a name="format-coverity-scan-json-report"></a>**Coverity** (`.json`). Coverity JSON report (cov-format-errors --json-output-v7 / v10, cov-run-desktop, coverity
  scan) of quality and security issues. Earlier name: Coverity Scan JSON Report.
* <a name="format-cppcheck-scan"></a>**Cppcheck** (`.xml`). Cppcheck XML report (version 2) for C and C++ code. Earlier name: Cppcheck Scan.
* <a name="format-devskim-scan"></a>**DevSkim** (`.json`, `.sarif`). Microsoft DevSkim JSON report (devskim analyze -f json); DevSkim SARIF is read too.
  Earlier name: DevSkim Scan.
* <a name="format-eslint-scan"></a>**ESLint** (`.json`). ESLint JSON output (JavaScript/TypeScript); security plugin rules are rated higher. Earlier
  name: ESLint Scan.
* <a name="format-flawfinder-scan"></a>**Flawfinder** (`.csv`, `.sarif`). Flawfinder CSV report (--csv) for C and C++ code; Flawfinder SARIF (--sarif) is
  read too. Earlier name: Flawfinder Scan.
* <a name="format-fortify-scan"></a>**Fortify Static Code Analyzer** (`.fpr`, `.fvdl`, `.xml`). Fortify Static Code Analyzer results: .fpr project file
  (audit.fvdl plus audit.xml triage) or a bare FVDL document. Earlier names: Fortify Scan, Fortify SCA Scan, Micro Focus
  Fortify Scan.
* <a name="format-github-code-scanning-alerts"></a>**GitHub code scanning** (`.json`). GitHub code scanning alerts (CodeQL and third-party SARIF uploads) exported from
  the REST API. Earlier names: GitHub Code Scanning Alerts, GitHub CodeQL Alerts.
* <a name="format-gitlab-sast-report"></a>**GitLab SAST** (`.json`). GitLab SAST report (gl-sast-report.json) of GitLab's SAST and IaC analyzers, every schema
  version GitLab still writes. Earlier name: GitLab SAST Report.
* <a name="format-gosec-scanner"></a>**gosec** (`.json`). gosec JSON report for Go source code. Earlier names: Gosec Scanner, Gosec Scan.
* <a name="format-horusec-scan"></a>**Horusec** (`.json`). Horusec JSON report (horusec start -o json) with the findings of the Horusec engine and its
  tools. Earlier name: Horusec Scan.
* <a name="format-infer-scan"></a>**Infer** (`.json`). Infer report.json (infer run) for C, C++, Objective-C and Java code. Earlier name: Infer Scan.
* <a name="format-kiuwan-scan"></a>**Kiuwan** (`.csv`). Kiuwan Code Security vulnerabilities exported as CSV. Earlier names: Kiuwan Scan, Kiuwan SAST
  Scan.
* <a name="format-nodejsscan"></a>**njsscan** (`.json`). njsscan (NodeJsScan) JSON report of Node.js code and template findings. Earlier names:
  NodeJsScan, njsscan Scan.
* <a name="format-phpstan-scan"></a>**PHPStan** (`.json`). PHPStan JSON report (phpstan analyse --error-format=json) for PHP code. Earlier name: PHPStan
  Scan.
* <a name="format-pmd-scan"></a>**PMD** (`.csv`, `.xml`). PMD CSV or XML report (pmd check -f csv / -f xml): the Security, Error Prone and
  Multithreading rules and custom rule sets, for Java, Apex, JavaScript and the other PMD languages. Earlier name: PMD
  Scan.
* <a name="format-psalm-scan"></a>**Psalm** (`.json`, `.sarif`). Psalm JSON report (--output-format=json) for PHP, taint analysis issues included; Psalm
  SARIF is read too. Earlier name: Psalm Scan.
* <a name="format-rubocop-scan"></a>**RuboCop** (`.json`). RuboCop JSON report (rubocop --format json) for Ruby: every offense, the Security cops rated
  higher. Earlier name: Rubocop Scan.
* <a name="format-sarif"></a>**SARIF (any tool)** (`.sarif`, `.json`). Any tool producing SARIF 2.1.0 output (CodeQL, Semgrep, Checkov, ESLint,
  Bandit, Snyk Code, ...). Earlier name: SARIF.
* <a name="format-semgrep-json-report"></a>**Semgrep** (`.json`). Semgrep CLI/App JSON output (code findings and Supply Chain reachability findings).
  *(new in 2.2.0)* Supply Chain findings fill in **Reachability**. Earlier names: Semgrep JSON Report, Semgrep Scan.
* <a name="format-shellcheck-scan"></a>**ShellCheck** (`.json`). ShellCheck JSON report (shellcheck -f json1, or the legacy -f json) for shell scripts.
  Earlier name: ShellCheck Scan.
* <a name="format-slither-scan"></a>**Slither** (`.json`). Slither JSON report (slither --json) for Solidity smart contracts: detectors with impact and
  confidence. Earlier name: Slither Scan.
* <a name="format-snyk-code-scan"></a>**Snyk Code** (`.json`, `.sarif`). Snyk Code results (snyk code test --json or --sarif); issues ignored in Snyk are
  left out. Earlier name: Snyk Code Scan.
* <a name="format-sonarqube-scan"></a>**SonarQube** (`.json`). SonarQube/SonarCloud issues and security hotspots exported from the Web API as JSON. Earlier
  names: SonarQube Scan, SonarQube API Export, SonarCloud Scan.
* <a name="format-spotbugs-scan"></a>**SpotBugs** (`.xml`). SpotBugs / FindBugs XML report (BugCollection), including Find Security Bugs results. Earlier
  names: SpotBugs Scan, FindSecBugs Scan, FindBugs Scan.
* <a name="format-staticcheck-scan"></a>**Staticcheck** (`.json`). Staticcheck JSON report (staticcheck -f json, one diagnostic per line) for Go code. Earlier
  name: Staticcheck Scan.
* <a name="format-vcg-scan"></a>**VCG** (`.xml`, `.csv`). VisualCodeGrepper (VCG) XML or CSV export for C/C++, Java, C#, VB, PHP, PL/SQL, COBOL and R
  code. Earlier name: VCG Scan.
* <a name="format-veracode-scan"></a>**Veracode** (`.xml`). Veracode Detailed Report XML with static, dynamic and software composition analysis (SCA)
  flaws. Earlier names: Veracode Scan, Veracode Detailed Report.

## SCA

Software composition analysis: vulnerable, outdated or end-of-life packages. 32 scanners.

* <a name="format-dotnet-vulnerable-packages-scan"></a>**.NET vulnerable packages** (`.json`). The .NET SDK's dotnet list package --vulnerable --format json report of
  vulnerable NuGet packages. Earlier name: Dotnet Vulnerable Packages Scan.
* <a name="format-auditjs-scan"></a>**AuditJS** (`.json`). Sonatype AuditJS JSON output (auditjs ossi --json) for npm dependencies, checked against OSS
  Index. Earlier name: AuditJS Scan.
* <a name="format-blackduck-hub-scan"></a>**Black Duck** (`.csv`, `.zip`, `.json`). Black Duck project version vulnerability report (security CSV or the report
  ZIP containing it) and the REST API vulnerable-bom-components JSON. *(new in 2.2.0)* A CSV column **Reachable** or
  **Reachability** fills in **Reachability** when it says `reachable`, `potentially reachable` or `unreachable`; a yes or
  no is not understood. Earlier names: Blackduck Hub Scan, Black Duck Scan, BlackDuck API.
* <a name="format-bomber-scan"></a>**bomber** (`.json`). bomber JSON output (bomber scan --output json) of the vulnerable packages of an SBOM. Earlier
  name: bomber Scan.
* <a name="format-bundler-audit-scan"></a>**bundler-audit** (`.txt`, `.json`). bundler-audit (`bundle-audit check`) text output or `--format json` report of
  vulnerable gems in Gemfile.lock. Earlier name: Bundler-Audit Scan.
* <a name="format-cargoaudit-scan"></a>**cargo-audit** (`.json`). cargo-audit `--json` report of vulnerable, unmaintained, unsound and yanked Rust crates
  (RustSec). Earlier names: CargoAudit Scan, cargo-audit Scan.
* <a name="format-composer-audit-scan"></a>**Composer audit** (`.json`). Composer `composer audit --format=json` report of PHP packages with security advisories
  (and abandoned packages). Earlier name: Composer Audit Scan.
* <a name="format-cyclonedx-scan"></a>**CycloneDX** (`.json`, `.cdx.json`). CycloneDX JSON BOM or VEX document with a vulnerabilities section (spec
  1.4-1.6). Earlier names: CycloneDX Scan, CycloneDX VEX.
* <a name="format-dependency-track-finding-packaging-format-fpf-export"></a>**Dependency-Track** (`.json`, `.fpf`). OWASP Dependency-Track Finding Packaging Format (FPF) v1.x export, including
  analysis state and suppression. Earlier names: Dependency Track Finding Packaging Format (FPF) Export,
  Dependency-Track Scan.
* <a name="format-fossa-connectors-import"></a>**FOSSA** (`.json`). FOSSA issues (fossa test --format json, or the FOSSA API issues export): vulnerabilities, licence
  and policy issues. Earlier names: FOSSA - Connectors Import, FOSSA Scan.
* <a name="format-github-dependabot-alerts"></a>**GitHub Dependabot** (`.json`). GitHub Dependabot alerts exported from the REST API (list) or the GraphQL
  vulnerabilityAlerts query. Earlier names: GitHub Dependabot Alerts, Github Vulnerability Scan.
* <a name="format-gitlab-dependency-scanning-report"></a>**GitLab dependency scanning** (`.json`). GitLab dependency scanning report (gl-dependency-scanning-report.json),
  every schema version GitLab still writes. Earlier name: GitLab Dependency Scanning Report.
* <a name="format-govulncheck-scanner"></a>**govulncheck** (`.json`). govulncheck `-json` output (stream of config/progress/osv/finding messages) for Go modules
  and binaries. *(new in 2.2.0)* Fills in **Reachability**: a called function is reachable, an imported package
  potentially reachable. Earlier names: Govulncheck Scanner, govulncheck Scan.
* <a name="format-jfrog-xray-unified-scan"></a>**JFrog Xray** (`.json`). JFrog Xray vulnerabilities export (unified rows JSON) and the Xray REST API artifact summary
  JSON. Earlier names: JFrog Xray Unified Scan, JFrog Xray Scan, JFrog Xray API Summary Artifact Scan.
* <a name="format-mend-scan"></a>**Mend (WhiteSource)** (`.json`). Mend (WhiteSource) SCA vulnerability report JSON: legacy vulnerability report /
  alerts API and the Mend Platform API 3.0 findings. Earlier names: Mend Scan, Whitesource Scan, Mend SCA Scan.
* <a name="format-meterian-scan"></a>**Meterian** (`.json`). Meterian JSON report of vulnerable open-source dependencies, for every language it scans.
  Earlier name: Meterian Scan.
* <a name="format-mix-audit-scan"></a>**mix_audit** (`.json`). mix_audit JSON output (mix deps.audit --format json) for Elixir and Hex dependencies in
  mix.lock. Earlier name: Mix Audit Scan.
* <a name="format-nancy-scan"></a>**Nancy** (`.json`). Sonatype Nancy JSON output (nancy sleuth --output json) for Go module dependencies. Earlier name:
  Nancy Scan.
* <a name="format-npm-audit-scan"></a>**npm audit** (`.json`). npm audit --json output (npm v7+ report version 2 and the legacy npm 6 advisories format).
  Earlier names: NPM Audit Scan, NPM Audit v7+ Scan.
* <a name="format-ossindex-devaudit-sca-scan-importer"></a>**OSS Index DevAudit** (`.json`). Sonatype OSS Index DevAudit JSON output (--output-file) for NuGet, npm, Composer,
  Bower, OS and other packages. Earlier names: OssIndex Devaudit SCA Scan Importer, DevAudit Scan.
* <a name="format-osv-scan"></a>**OSV-Scanner** (`.json`). Google OSV-Scanner JSON output for lockfiles, SBOMs and container images. Earlier names:
  OSV Scan, OSV-Scanner Scan.
* <a name="format-dependency-check-scan"></a>**OWASP Dependency-Check** (`.xml`, `.json`). OWASP Dependency-Check XML or JSON report. Earlier names: Dependency
  Check Scan, OWASP Dependency Check Scan.
* <a name="format-pip-audit-scan"></a>**pip-audit** (`.json`). pip-audit JSON report of vulnerable Python packages (PyPI advisory database / OSV). Earlier
  names: pip-audit Scan, Pip Audit Scan.
* <a name="format-retire-js-scan"></a>**Retire.js** (`.json`). Retire.js JSON report of vulnerable JavaScript libraries. Earlier names: Retire.js Scan,
  RetireJS Scan.
* <a name="format-safety-scan"></a>**Safety** (`.json`). Safety CLI JSON report of vulnerable Python packages (safety check --json 1.x/2.x and safety
  scan --output json 3.x). Earlier names: Safety Scan, Safety (pyup) Scan.
* <a name="format-scantist-scan"></a>**Scantist** (`.json`). Scantist SCA JSON report of vulnerable open-source libraries (one row per issue). Earlier
  name: Scantist Scan.
* <a name="format-snyk-scan"></a>**Snyk Open Source and Container** (`.json`, `.sarif`). Snyk CLI JSON for Open Source and Container tests (single or
  --all-projects); Snyk Code SARIF is also accepted. *(new in 2.2.0)* The JSON fills in **Reachability** when Snyk says
  what is reachable. Earlier names: Snyk Scan, Snyk Open Source Scan, Snyk Container Scan.
* <a name="format-sonatype-application-scan"></a>**Sonatype Nexus IQ** (`.json`). Sonatype Nexus IQ application report JSON (raw report with security data, or the
  policy violations report). Earlier names: Sonatype Application Scan, Sonatype Nexus IQ Scan.
* <a name="format-php-symfony-security-check"></a>**Symfony security check** (`.json`). Symfony security check JSON output (symfony check:security,
  local-php-security-checker) of vulnerable Composer packages. Earlier names: PHP Symfony Security Check, Symfony
  Security Check Scan.
* <a name="format-uv-audit-scan"></a>**uv audit** (`.json`). uv audit JSON output (uv audit --output-format json, uv tool audit) for Python dependencies.
  Earlier name: uv audit Scan.
* <a name="format-xeol-parser"></a>**Xeol** (`.json`). xeol JSON output (-o json) of end-of-life packages in container images, directories and SBOMs.
  Earlier names: Xeol Parser, Xeol Scan.
* <a name="format-yarn-audit-scan"></a>**yarn audit** (`.json`, `.jsonl`). yarn audit JSON output: yarn v1 `yarn audit --json` (JSON lines) and yarn berry
  `yarn npm audit --json`. Earlier name: Yarn Audit Scan.

## Secrets

Hard-coded secrets in code, files, git history and other systems. 16 scanners.

* <a name="format-2ms-scan"></a>**2ms** (`.json`). Checkmarx 2ms JSON report of secrets in files, git history, Confluence, Discord, Slack and Paligo.
  Earlier name: 2ms Scan.
* <a name="format-credscan-scan"></a>**CredScan** (`.csv`). Microsoft Credential Scanner (CredScan) CSV output. Earlier name: CredScan Scan.
* <a name="format-detect-secrets-scan"></a>**detect-secrets** (`.baseline`, `.json`). Yelp detect-secrets baseline JSON (.secrets.baseline from detect-secrets
  scan / audit). Earlier names: Detect-secrets Scan, detect-secrets Baseline.
* <a name="format-ggshield-scan"></a>**GitGuardian ggshield** (`.json`). GitGuardian ggshield secret scan JSON output (path, repo, docker and commit-range
  scans). Earlier names: Ggshield Scan, GitGuardian Scan.
* <a name="format-github-secrets-detection-report-scan"></a>**GitHub secret scanning** (`.json`). GitHub secret scanning alerts exported from the REST API (repository,
  organization or enterprise list); secrets are masked. Earlier names: Github Secrets Detection Report Scan, GitHub
  Secret Scanning Alerts.
* <a name="format-gitlab-secret-detection-report"></a>**GitLab secret detection** (`.json`). GitLab secret detection report (gl-secret-detection-report.json); secrets are
  masked. Earlier name: GitLab Secret Detection Report.
* <a name="format-gitleaks-scan"></a>**Gitleaks** (`.json`). Gitleaks JSON report of hard-coded secrets in git repositories and files. Earlier name:
  Gitleaks Scan.
* <a name="format-kingfisher-scan"></a>**Kingfisher** (`.json`, `.jsonl`). MongoDB Kingfisher secret scan JSON or JSON lines report (kingfisher scan --format
  json / jsonl), 1.x and 2.x. Earlier name: Kingfisher Scan.
* <a name="format-n0s1-scanner"></a>**n0s1** (`.json`). n0s1 JSON report of secrets leaked in Jira, Confluence, GitHub, GitLab, Slack and other platforms.
  Earlier name: n0s1 Scanner.
* <a name="format-nosey-parker-scan"></a>**Nosey Parker** (`.jsonl`, `.json`). Nosey Parker findings report (noseyparker report --format json or --format
  jsonl), v0.14 and later. Earlier name: Nosey Parker Scan.
* <a name="format-rusty-hog-scan"></a>**Rusty Hog** (`.json`). Rusty Hog JSON output (Choctaw, Duroc, Gottingen, Essex, Hante, Ankamali and Berkshire hogs).
  Earlier names: Rusty Hog Scan, Choctaw Hog Scan, Duroc Hog Scan, Gottingen Hog Scan, Essex Hog Scan, Hante Hog Scan,
  Ankamali Hog Scan, Berkshire Hog Scan.
* <a name="format-secretlint-scan"></a>**Secretlint** (`.json`). secretlint JSON formatter output (secretlint --format json). Earlier name: Secretlint Scan.
* <a name="format-talisman-scan"></a>**Talisman** (`.json`). ThoughtWorks Talisman scan report JSON (talisman --scan --reportdirectory, report.json).
  Earlier name: Talisman Scan.
* <a name="format-tartufo-scan"></a>**Tartufo** (`.json`). tartufo JSON output (tartufo --output-format json) of secrets in git history and folders.
  Earlier name: Tartufo Scan.
* <a name="format-trufflehog-scan"></a>**TruffleHog** (`.json`, `.jsonl`). TruffleHog v3 JSON lines output (git, GitHub, filesystem, Docker, S3 sources),
  verified secrets rated Critical. Earlier names: Trufflehog Scan, TruffleHog v3 Scan.
* <a name="format-whispers-scan"></a>**Whispers** (`.json`). Whispers JSON output of hard-coded secrets and dangerous functions in config files and code
  (1.x and 2.x). Earlier name: Whispers Scan.

## Catalog groups

The **Tool catalog** on **Intake › Connected tools** shows one card per scanner, under the scanner's name, in these
groups:

* **Vulnerability management**: the Infrastructure scanners, except the two below and kube-bench.
* **Endpoint security**: CrowdStrike Falcon Spotlight and Microsoft Defender for Endpoint.
* **Asset inventory** *(new in 1.1.23)*: no report format, only the cards of the ManageEngine ServiceDesk Plus and
  ManageEngine Endpoint Central connectors ([API connectors](02-api-connectors.md#asset-inventory)).
* **Web application scanning (DAST)**: the DAST and API scanners.
* **Code (SAST)** and **Dependencies (SCA)**: the SAST and SCA scanners, except the next ones.
* **Code and dependencies (SAST / SCA)**: Checkmarx One, Semgrep, Snyk Open Source and Container, and Veracode.
* **Secrets**, **Infrastructure as code**, **Mobile**: the Secrets, IaC and Mobile scanners.
* **Cloud and containers**: the Cloud and Container scanners, and kube-bench.
* **Pentests and bug bounty**: Bugcrowd and HackerOne.
* **Platforms and report feeds**: CISO Assistant, SARIF (any tool) and Generic findings file.

## Related

* [API connectors](02-api-connectors.md)
* [Excel, Word and CSV findings](../import/03-spreadsheets-and-word.md)
* [Custom formats](../import/04-universal-parser.md)
* [Scanner connectors](../connectors/02-scanner-connectors.md)
