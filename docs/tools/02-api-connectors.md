# API connectors

[Documentation](../README.md) › [Supported Tools](README.md)

Yaqiz has 49 API connectors that sign in to a tool and pull its findings, or *(new in 1.1.23)* its asset inventory,
on a schedule, and 7 report-file
connectors that collect the files any supported tool writes. This page lists every one of them with what it pulls,
what Yaqiz calls a record for it, and what it needs: the server address, the credentials and the options. To add one,
see [Scanner connectors](../connectors/02-scanner-connectors.md). For the report files Yaqiz reads, see
[Report formats](01-report-formats.md).

## The tool catalog

All connectors start from the **Tool catalog** on **Intake › Connected tools**: 143 cards, one per scanner under the
scanner's name, in groups such as **Vulnerability management** or **Cloud and containers**. 51 cards are marked
**API**: they have an API connector, and some connectors serve several cards, such as GitHub Advanced Security for code
scanning and Dependabot alerts. **Connect to the API** opens the connector's form; **Collect report files** opens a
report-file connector with the card's scanner already chosen as **Report format**. Three connectors have a card of
their own: the Generic JSON Feed and, *(new in 1.1.23)* in the group **Asset inventory**, **ManageEngine ServiceDesk
Plus** and **ManageEngine Endpoint Central**. Searching for Desktop Central or UEM also finds Endpoint Central.

## How to read the entries

* **Needs** are the fields you must fill in. Where the address field has a default that is an example address
  (`example.com`, `example.local`), replace it with your server.
* **Optional** are the fields you may leave empty, such as filters that limit what is discovered. **Verify TLS
  certificate** is on unless you turn it off; for an internal CA, the server administrator installs the CA certificate
  instead ([Certificates](../support/05-troubleshooting.md#certificates)).
* **Scanner** is the scanner of the scans the connector creates, the same as for an upload of that tool's report
  ([Report formats](01-report-formats.md)). *(new in 1.1.28)* The findings of SAST, SCA, Secrets, IaC and Container
  scanners are filed in the category **Application** ([Categories](01-report-formats.md#categories)).
* Every connector also has the common settings **Name**, **Sync schedule**, **Minimum severity**, **Default
  organization** and automatic mapping
  ([Add an API connector](../connectors/02-scanner-connectors.md#add-an-api-connector)). *(new in 1.1.23)* ManageEngine
  ServiceDesk Plus, which brings in no findings, has no **Minimum severity**.
* Secrets are stored encrypted and never shown again. Cloud tools need the Yaqiz server to reach their API over HTTPS;
  servers on your network must be allowed under **Settings › System settings › Outbound connections**.
* *(new in 2.2.0)* Most connectors send a request again when the tool does not answer or is busy for a moment ([What a
  sync does](../connectors/02-scanner-connectors.md#what-a-sync-does) says how, and names the exceptions).

This list is generated from the connector registry of Yaqiz 1.1.13. Up to 2.2.6, only 1.1.23 adds connectors: *(new
in 1.1.23)* the group **Asset inventory** is added, and every connector has **Test connection** in its form
([Add an API connector](../connectors/02-scanner-connectors.md#add-an-api-connector)). *(new in 1.1.28)* ManageEngine
Endpoint Central has the option **Owner from Endpoint Central** ([below](#manageengine-endpoint-central)). *(changed in
2.2.5)* Qualys VMDR can be read with version 6.0 of the Qualys interface ([below](#qualys-vmdr)), and the option **API
version** of Qualys Web Application Scanning is now called **KnowledgeBase version**
([below](#qualys-web-application-scanning)).

| Group | API connectors |
|---|---|
| [Vulnerability management](#vulnerability-management) | 7 |
| [Endpoint security](#endpoint-security) | 3 |
| [Asset inventory](#asset-inventory) *(new in 1.1.23)* | 2 |
| [Web application scanning (DAST)](#web-application-scanning-dast) | 7 |
| [Code and dependencies (SAST / SCA)](#code-and-dependencies-sast--sca) | 16 |
| [Cloud and containers](#cloud-and-containers) | 11 |
| [Mobile](#mobile) | 1 |
| [Platforms and report feeds](#platforms-and-report-feeds) | 2 |
| [Report files](#report-files) | 7 ways to collect files |

## Vulnerability management

### Greenbone / OpenVAS

Results of the last finished report of every Greenbone (OpenVAS) scan task, read from gvmd over GMP (TLS). One record
per scan task.

* **Needs**: **gvmd address** (default `https://gvm.example.local:9390`), **Username**, **Password**.
* **Optional**: **gvmd CA certificate (PEM)**, **Import results**, **Minimum quality of detection (%)**, **Apply
  Greenbone overrides**, **Only tasks whose name contains**.
* **Scanner**: OpenVAS (Greenbone).

### ManageEngine Vulnerability Manager Plus

Open vulnerabilities of managed computers from ManageEngine Vulnerability Manager Plus or Endpoint Central (build
11.3.2430.01 or later).

* **Needs**: **Server URL** (default `https://vmp.example.local:8383`).
* **Sign-in**: an **API auth token**, or a technician user name and **Password** with the **Sign-in type**
  (local or Active Directory account). **Records**: one per computer, or one for the whole server.
* **Optional**: **API auth token**, **Or: technician username**, **Password**, **Sign-in type**, **AD domain (Active
  Directory sign-in)**, **Records**, **Verify TLS certificate**.
* **Scanner**: ManageEngine Vulnerability Manager Plus.

### Qualys SSL Labs

TLS assessments of your public host names by Qualys SSL Labs (API v4): grade, protocols, cipher suites, TLS
vulnerabilities and certificate issues. One record per host name.

* **Needs**: **SSL Labs API URL** (default `https://api.ssllabs.com/api/v4`), **Registered email**, **Host names**.
* **Optional**: **Use a cached assessment up to (hours)**.
* **Scanner**: SSL Labs.

### Qualys VMDR

Open vulnerabilities of the hosts in Qualys VMDR / Vulnerability Management (Host List Detection API, with KnowledgeBase
details), on Qualys Cloud Platform or a Private Cloud Platform. One record per host or one for the subscription.

* **Needs**: **API server URL** (default `https://qualysapi.qualys.com`), **Username**, **Password**.
* **Optional**: **Records**, **Only hosts in asset groups**, **Potential vulnerabilities**, **API version**, **Verify
  TLS certificate**.
* **Scanner**: Qualys VMDR.

*(changed in 2.2.5)* **API version** is the version of the Qualys interface that Yaqiz reads:

| API version | Until when |
|---|---|
| **6.0 (newest)** | Qualys names no end |
| **5.0 (Qualys ends it in August 2027)** | Qualys supports it until February 2027 and names August 2027 as its end. This is the default; before 2.2.5 it was called **Current (recommended)** |
| **2.0 (Qualys ends it in December 2026, its detections in June 2027)** | Qualys names December 2026 as the end of its host list and its KnowledgeBase. After that, syncs fail, but no finding is closed |

* Before August 2027, open each connector, choose **6.0**, press **Test connection** and save. The test says which
  versions answered. It also asks for one entry of the KnowledgeBase, because a sync needs it. If your platform does not
  know 6.0 yet, the test says so: stay with 5.0 and try again later.
* Does a connector use 2.0? Change it now.
* Until you change it, a connector keeps its version.
* We could not try 6.0 with a real Qualys subscription. It follows the tools and descriptions that Qualys has published.

### Rapid7 InsightVM / Nexpose

Open vulnerabilities of every site of a Rapid7 InsightVM or Nexpose Security Console (API v3), exported as an XML Export
2.0 report. One record per site.

* **Needs**: **Security Console URL** (default `https://insightvm.example.local:3780`), **Console username**,
  **Password**.
* **Optional**: **Only sites whose name contains**, **Verify TLS certificate**.
* **Scanner**: Rapid7 InsightVM.

### Tenable Nessus

Latest results of every Nessus scan: Nessus Professional / Manager on-prem or Tenable Vulnerability Management (cloud).
One record per scan.

* **Needs**: **Server URL** (default `https://nessus.example.local:8834`), **API access key**, **API secret key**.
* **Optional**: **Only scans in folder**, **Only scans whose name contains**, **Verify TLS certificate**.
* **Scanner**: Tenable (Nessus, Tenable.io, Tenable.sc).

### Tenable Security Center

Latest completed result of every scan in Tenable Security Center (Tenable.sc, 5.13 or later), downloaded as a .nessus
file. One record per scan.

* **Needs**: **Server URL** (default `https://securitycenter.example.local`), **API access key**, **API secret key**.
* **Optional**: **Only scans whose name contains**, **Scan results of the last (days)**, **Verify TLS certificate**.
* **Scanner**: Tenable (Nessus, Tenable.io, Tenable.sc).

## Endpoint security

### CrowdStrike Falcon Spotlight

Open vulnerabilities of Falcon hosts from CrowdStrike Falcon Spotlight (Falcon Spotlight subscription). One record per
host, or one for all hosts.

* **Needs**: **Falcon cloud** (default `https://api.crowdstrike.com`), **API client ID**, **API client secret**.
* **Optional**: **Member CID (Flight Control only)**, **Records**, **Only hosts matching (FQL)**.
* **Scanner**: CrowdStrike Falcon Spotlight.

### Microsoft Defender for Endpoint

Open software vulnerabilities of devices from Microsoft Defender for Endpoint / Defender Vulnerability Management (Plan
1, Plan 2 or the Defender Vulnerability Management add-on). One record per device, or one for the whole tenant.

* **Needs**: **API endpoint** (default `https://api.security.microsoft.com`), **Directory (tenant) ID**, **Application
  (client) ID**, **Client secret**.
* **Optional**: **Records**, **Devices**, **Only devices in device group**.
* **Scanner**: Microsoft Defender for Endpoint.

### Wazuh

Vulnerabilities detected by Wazuh on its agents: from the Wazuh indexer (Wazuh 4.8 and later) or the Wazuh server API
(4.7 and earlier). One record per agent.

* **Needs**: **Wazuh indexer or server API URL** (default `https://wazuh-indexer.example.local:9200`), **Username**,
  **Password**.
* **Optional**: **Read from**, **CA certificate (PEM)**.
* **Scanner**: Wazuh.

## Asset inventory

*(new in 1.1.23)* These connectors bring your computers and servers into Yaqiz as assets, with their user, model,
serial number and addresses. They have cards of their own in the group **Asset inventory**. Their field names were
built from ManageEngine's API documentation and not yet checked against a live server: click **Test connection**
before you save, and tell your vendor if a field stays empty
([Asset inventory connectors](../connectors/02-scanner-connectors.md#asset-inventory-connectors-new-in-1123)).

### ManageEngine ServiceDesk Plus

Computers and servers of the ServiceDesk Plus asset inventory (CMDB), on premises or in the cloud: assigned user,
department, model, serial number, addresses. One record per asset. It brings in no findings. Tickets for findings in
ServiceDesk Plus are set up in **Respond › Ticketing**; the card links there (**Open Ticketing**).

* **Needs**: **Server URL** (default `https://sdp.example.local:8080`; in the cloud, the portal URL such as
  `https://sdpondemand.manageengine.com/app/itdesk`).
* **Sign-in**: on premises, a **Technician API key (on premises)** (ServiceDesk Plus › your profile › **Generate API
  Key**; the technician needs to view assets). In the cloud, choose the **Edition** of your data centre (**Cloud, United
  States (accounts.zoho.com)**, **Cloud, Europe (accounts.zoho.eu)** …) and fill in **OAuth client id (cloud)**, **OAuth
  client secret (cloud)** and **OAuth refresh token (cloud)**, generated for the scope `SDPOnDemand.assets.READ` with a
  Self Client in the Zoho API console of your data centre.
* **Optional**: **Edition** (default **On premises (technician API key)**), **Bring in** (**Computers: workstations,
  laptops, desktops and tablets (as endpoints)** and **Servers and virtual machines (as servers)**, both ticked),
  **Also bring in these product types** (for example `Router, Firewall`; monitors, printers and other assets that are
  not computers are skipped unless named here), **Skip assets in these states** (default `Disposed, Retired`),
  **Organization for servers** (empty: the default organization), **Verify TLS certificate**.
* **Scanner**: none; it brings in assets only, no findings.
* *(new in 1.1.28)* It has no option for the business owner: its user fields name the person who uses the device, not
  its owner. The assigned user it fills in is for information only.

### ManageEngine Endpoint Central

The computers that Endpoint Central manages, as Yaqiz assets, with their operating system, addresses and user, their
installed software and their open vulnerabilities. One record per computer.

* **Needs**: **Server URL** (default `https://ec.example.local:8383`; in the cloud,
  `https://endpointcentral.manageengine.com` or the domain of your data centre).
* **Sign-in**: as for ManageEngine Vulnerability Manager Plus, an **API auth token**, or a technician user name and
  **Password** with the **Sign-in type** (local or Active Directory account).
* **Optional**: **API auth token**, **Or: technician username**, **Password**, **Sign-in type**, **AD domain (Active
  Directory sign-in)**, **Bring in** (all three ticked by default: **Computer details: operating system, addresses,
  user, last contact**, **Installed software (Scope › Software)** and **Open vulnerabilities as findings
  (Vulnerability Manager Plus add-on, build 11.3.2430.01 or later)**), **Organization for servers**, *(new in 1.1.28)*
  **Owner from Endpoint Central** (**Information only (Assigned user)**, the default, or **Business owner**), **Verify
  TLS certificate**.
* **Scanner**: ManageEngine Vulnerability Manager Plus, for the open vulnerabilities. The installed software goes
  into **Scope › Software**.
* *(new in 1.1.28)* With **Owner from Endpoint Central** set to **Business owner**, the computer's owner in Endpoint
  Central (its e-mail address or user name, never the logged-on user) becomes the asset's business owner when it
  matches an active Yaqiz account that can see the asset. Choosing it needs `member.manage` through a global role
  ([Owner from Endpoint Central](../connectors/02-scanner-connectors.md#owner-from-endpoint-central-new-in-1128)).

## Web application scanning (DAST)

### Acunetix

Open vulnerabilities of every Acunetix target, with their details: Acunetix Premium or Acunetix 360 on-premises (API v1)
and Acunetix Online. One record per target.

* **Needs**: **Server URL** (default `https://acunetix.example.local:3443`), **API key**.
* **Optional**: **Only targets whose address or description contains**, **Verify TLS certificate**.
* **Scanner**: Acunetix.

### Burp Suite DAST

Issues of the latest completed scan of every site in Burp Suite DAST (formerly Burp Suite Enterprise Edition), through
its GraphQL API. One record per site; false positives are left out.

* **Needs**: **Server URL** (default `https://burp-dast.example.local:8443`), **API key**.
* **Optional**: **Only sites in folder**, **Only sites whose name contains**, **Verify TLS certificate**.
* **Scanner**: Burp Suite.

### Invicti Enterprise

Open issues of every website in Invicti Enterprise (formerly Netsparker Enterprise), on-demand or on-premises. One
record per website; false positives, fixed, accepted-risk and ignored issues are left out.

* **Needs**: **Server URL** (default `https://www.netsparkercloud.com`), **API user ID**, **API token**.
* **Optional**: **Only websites in group**, **Only websites whose name or URL contains**, **Verify TLS certificate**.
* **Scanner**: Invicti (Netsparker).

### Nuclei (ProjectDiscovery Cloud)

Open Nuclei results of every scan in ProjectDiscovery Cloud Platform, including command-line runs uploaded with nuclei
-dashboard. One record per scan. Self-hosted Nuclei runs: pull their -jsonl files with the "Report from URL" connector.

* **Needs**: **API URL** (default `https://api.projectdiscovery.io`), **API key**.
* **Optional**: **Team id**, **Only scans whose name contains**, **Verify TLS certificate**.
* **Scanner**: Nuclei.

### Qualys Web Application Scanning

Open vulnerabilities of the web applications in Qualys Web Application Scanning (WAS API 3.0), on Qualys Cloud Platform
or a Private Cloud Platform. One record per web application.

* **Needs**: **API server URL** (default `https://qualysapi.qualys.com`), **Username**, **Password**.
* **Optional**: **Only web applications with tag**, **Only web applications whose name or URL contains**, **Sensitive
  content findings**, **Threat, impact and solution text**, **KnowledgeBase version**, **Verify TLS certificate**.
* **Scanner**: Qualys WAS.
* *(changed in 2.2.5)* **KnowledgeBase version** (before: **API version**) says where the threat, impact and solution
  texts come from: **4.0 (newest)**, the default, or **2.0 (Qualys ends it in December 2026)**. Does a connector use
  2.0? Change it to 4.0 now.

### StackHawk

Findings of the latest HawkScan of every StackHawk application environment (StackHawk API). One record per application
and environment; scans that are still running or failed close nothing.

* **Needs**: **API URL** (default `https://api.stackhawk.com`), **API key**.
* **Optional**: **Organization id**, **Only environments named**, **Only applications whose name contains**.
* **Scanner**: StackHawk.

### ZAP

Alerts of every site known to a running ZAP (Zed Attack Proxy, formerly OWASP ZAP), daemon or desktop, through the ZAP
API, imported like a ZAP report. One record per site; false positives are left out.

* **Needs**: **ZAP API URL** (default `http://zap.example.local:8080`), **API key**.
* **Optional**: **Only sites whose URL contains**, **Verify TLS certificate**.
* **Scanner**: ZAP.

## Code and dependencies (SAST / SCA)

### Black Duck SCA

Open vulnerabilities of the bill of materials of every Black Duck project version (Black Duck SCA / Hub REST API). One
record per project version.

* **Needs**: **Server URL** (default `https://blackduck.example.com`), **Access token (user menu › Access Tokens, Read
  scope)**.
* **Optional**: **Project versions**, **Only projects whose name contains**, **Verify TLS certificate**.
* **Scanner**: Black Duck.

### Checkmarx One

Open SAST, SCA and IaC (KICS) results of the latest completed scan of every Checkmarx One project, multi-tenant regions
or single-tenant. One record per project.

* **Needs**: **API base URL** (default `https://ast.checkmarx.net`), **Tenant name**, **API key (Identity and Access
  Management › API Keys)**.
* **Optional**: **IAM URL (single-tenant only)**, **Branch**, **Only projects whose name contains**, **Verify TLS
  certificate**.
* **Scanner**: Checkmarx One.

### Checkmarx SAST (CxSAST)

Results of the latest finished full scan of every project of a Checkmarx SAST (CxSAST) server, from the scan's XML
report. One record per project. For Checkmarx One, use the Checkmarx One connector.

* **Needs**: **Server URL** (default `https://cxsast.example.com`), **User name**, **Password**.
* **Optional**: **Only projects whose name contains**, **Verify TLS certificate**.
* **Scanner**: Checkmarx SAST.

### Dependency-Track

SCA findings from Dependency-Track projects.

* **Needs**: **API server URL**, **API key**.
* **Scanner**: Dependency-Track.

### Fortify Software Security Center

Current audited results (the current-state FPR) of every application version in Fortify / OpenText SSC: open issues
only, without suppressed and 'Not an Issue' ones. One record per application version.

* **Needs**: **SSC URL** (default `https://ssc.example.local:8443/ssc`), **SSC token (CIToken)**.
* **Optional**: **Only applications whose name contains**, **Inactive versions**, **Verify TLS certificate**.
* **Scanner**: Fortify Static Code Analyzer.

### GitHub Advanced Security

Code scanning and Dependabot alerts for every repository of an organization.

* **Needs**: **API URL** (default `https://api.github.com`), **Personal access token**, **Organization**.
* **Scanner**: GitHub code scanning and GitHub Dependabot, each with a card of its own.

### GitLab vulnerabilities

Detected and confirmed vulnerabilities from the GitLab Ultimate vulnerability report (SAST, dependency and container
scanning, DAST, secret detection ...), GitLab.com or Self-Managed. One record per project.

* **Needs**: **GitLab URL** (default `https://gitlab.com`), **Access token (read_api)**.
* **Optional**: **Group path**, **Include subgroups**, **Or: project paths**, **Verify TLS certificate**.
* **Scanner**: Generic findings file. The connector is offered on the catalog cards **GitLab API fuzzing**,
  **GitLab container scanning**, **GitLab dependency scanning**, **GitLab DAST**, **GitLab secret detection** and
  **GitLab SAST**.

### HCL AppScan on Cloud / AppScan 360°

Issues of every application in HCL AppScan on Cloud or AppScan 360° (static, dynamic and open-source issues). One record
per application.

* **Needs**: **AppScan URL** (default `https://cloud.appscan.com`), **API Key ID**, **API Key Secret**.
* **Optional**: **Only applications whose name contains**, **Verify TLS certificate**.
* **Scanner**: HCL AppScan.

### JFrog Xray

Security violations of JFrog Xray watches (the repositories and builds each watch covers), through the Xray REST API.
One record per watch.

* **Needs**: **JFrog Platform URL** (default `https://jfrog.example.com`), **Access token (Administration › User
  Management › Access Tokens)**.
* **Optional**: **Watches**, **Verify TLS certificate**.
* **Scanner**: JFrog Xray.

### Kiuwan

Security defects (vulnerabilities) of the last analysis of every Kiuwan application, Kiuwan cloud or on-premises
(optionally every defect). One record per application.

* **Needs**: **Kiuwan URL** (default `https://api.kiuwan.com`), **User name**, **Password**.
* **Optional**: **Corporate domain ID (single sign-on accounts only)**, **Defects**, **Only applications whose name
  contains**, **Verify TLS certificate**.
* **Scanner**: Kiuwan.

### Mend SCA

Active security alerts (vulnerable open source libraries) of every Mend project or product, through the Mend API 2.0.
One record per project, or one per product.

* **Needs**: **Mend URL** (default `https://saas.mend.io`), **User email**, **User key (Profile › User Keys)**.
* **Optional**: **Organization API key (optional; Settings › Integrate)**, **Records**, **Only products whose name
  contains**, **Verify TLS certificate**.
* **Scanner**: Mend (WhiteSource).

### Semgrep

SAST, supply-chain and secrets findings from Semgrep AppSec Platform.

* **Needs**: **API URL** (default `https://semgrep.dev`), **API token**, **Deployment slug**.
* **Scanner**: Semgrep.

### Snyk

Open source, container and code issues from Snyk projects.

* **Needs**: **API URL** (default `https://api.snyk.io`), **API token**, **Organization id**.
* **Scanner**: Snyk Open Source and Container.

### SonarQube

Open vulnerability issues from SonarQube / SonarCloud projects (security hotspots are not fetched).

* **Needs**: **Server URL**, **User token**.
* **Optional**: **Organization (SonarCloud only)**.
* **Scanner**: SonarQube.

### Sonatype Nexus IQ

Security issues of the latest policy evaluation of every Sonatype Nexus IQ (Lifecycle) application, at the stage you
choose. One record per application.

* **Needs**: **IQ Server URL** (default `https://iq.example.com`), **User token code (or user name)**, **User token
  passcode (or password)**.
* **Optional**: **Evaluation stage**, **Only applications whose name contains**, **Verify TLS certificate**.
* **Scanner**: Sonatype Nexus IQ.

### Veracode

Static analysis (SAST) and software composition analysis (SCA) findings of the policy scan of every Veracode application
profile, and optionally of its sandboxes (Veracode REST APIs). One record per application, plus one per sandbox.

* **Needs**: **API URL** (default `https://api.veracode.com`), **API ID**, **API secret key**.
* **Optional**: **Findings**, **Sandboxes**, **Only sandboxes whose name contains**, **Only applications whose name
  contains**.
* **Scanner**: Veracode.

## Cloud and containers

### Amazon Inspector

Active Amazon Inspector findings: package vulnerabilities of EC2 instances, ECR images and Lambda functions, network
reachability and code vulnerabilities, for every account the access key sees. One record per account and Region, or one
per resource type.

* **Needs**: **AWS partition**, **Regions**, **Access key ID**, **Secret access key**.
* **Optional**: **Session token**, **Endpoints**, **Records**.
* **Scanner**: Amazon Inspector.

### Anchore Enterprise

Vulnerabilities of the newest analyzed image (or a chosen tag) of every image repository in Anchore Enterprise (API v2;
Anchore Engine with API v1). One record per repository.

* **Needs**: **API URL**, **User name**, **Password**.
* **Optional**: **Account**, **Tag**, **Will-not-fix vulnerabilities**, **Verify TLS certificate**.
* **Scanner**: Anchore Enterprise.

### Aqua Security

Vulnerabilities of the images scanned by Aqua (Aqua Enterprise self-hosted, or Aqua SaaS). One record per image
(registry, repository and tag), or one per repository for a chosen tag.

* **Needs**: **Aqua URL**.
* **Sign-in**: choose under **Sign in with**: a user name (the email on SaaS) and **Password**, or an API key
  and secret (Aqua SaaS).
* **Optional**: **Sign in with**, **User name or email**, **Password**, **API key (SaaS)**, **API key secret (SaaS)**,
  **Role of the API token (SaaS)**, **Only registry**, **Tag**, **Verify TLS certificate**.
* **Scanner**: Aqua Security.

### AWS Security Hub

Active findings of AWS Security Hub (Security Hub CSPM controls, Amazon Inspector, GuardDuty, Macie and every integrated
product) for every account the access key sees. One record per account and Region, or one per product.

* **Needs**: **AWS partition**, **Regions**, **Access key ID**, **Secret access key**.
* **Optional**: **Session token**, **Endpoints**, **Records**, **Leave out products**.
* **Scanner**: AWS Security Hub.

### Google Cloud Security Command Center

Active findings of every Security Command Center source (Security Health Analytics, Event Threat Detection,
vulnerability findings ...) of Google Cloud organizations, folders or projects. One record per organization, folder or
project.

* **Needs**: **Service account key (JSON)**, **Records**.
* **Optional**: **Organization, folder or project IDs**.
* **Scanner**: Google Security Command Center.

### Harbor

Vulnerability reports of the container images in a Harbor registry (2.x): the newest artifact, or a chosen tag, of every
repository. One record per repository.

* **Needs**: **Harbor URL** (default `https://harbor.example.local`), **Robot account name**, **Robot account secret**.
* **Optional**: **Only projects**, **Tag**, **Verify TLS certificate**.
* **Scanner**: Harbor.

### Microsoft Defender for Cloud

Unhealthy security recommendations (assessments) of the resources of every Azure subscription, from Microsoft Defender
for Cloud. One record per subscription.

* **Needs**: **Cloud** (default `https://management.azure.com`), **Directory (tenant) ID**, **Application (client) ID**,
  **Client secret**.
* **Optional**: **Only these subscriptions**.
* **Scanner**: Microsoft Defender for Cloud.

### Prisma Cloud Compute

Vulnerabilities (and optionally compliance issues) of deployed images, registry images or hosts from Prisma Cloud
Compute (formerly Twistlock), SaaS or self-hosted Console. One record per image repository, or per host.

* **Needs**: **Console URL**, **User name or access key ID**, **Password or secret key**.
* **Optional**: **Import**, **Tag (registry images)**, **Compliance issues**, **API version**, **Verify TLS
  certificate**.
* **Scanner**: Prisma Cloud Compute (Twistlock).

### Sysdig Secure

Vulnerability management results from Sysdig Secure: running workloads and hosts (runtime), registry images or pipeline
scans. One record per workload or host, or per image repository.

* **Needs**: **Sysdig Secure URL** (default `https://secure.sysdig.com`), **Sysdig Secure API token**.
* **Optional**: **Import**, **Tag (registry and pipeline)**, **Verify TLS certificate**.
* **Scanner**: Sysdig.

### Trivy Operator

Vulnerability, configuration audit and exposed secret reports that the Trivy Operator keeps in a Kubernetes cluster,
read from the Kubernetes API. One record per namespace.

* **Needs**: **Kubernetes API server URL** (default `https://kubernetes.example.local:6443`), **Service account token**.
* **Optional**: **Cluster CA certificate (PEM)**, **Import**, **Only these namespaces**.
* **Scanner**: Trivy Operator.

### Wiz

Open vulnerability findings (and optionally open issues) from Wiz, through the Wiz GraphQL API. One record per Wiz
project, or one for the whole tenant.

* **Needs**: **API endpoint URL** (default `https://api.us17.app.wiz.io/graphql`), **Authentication endpoint**,
  **Service account client ID**, **Service account client secret**.
* **Optional**: **Records**, **Import**, **Verify TLS certificate**.
* **Scanner**: Wiz, for the vulnerabilities and the issues. The issues go to a scan of their own, named like the
  record's scan followed by "(Wiz Issues Scan)", so that neither part closes the other's findings.

## Mobile

### MobSF

Static analysis findings of the latest scan of every Android and iOS app in Mobile Security Framework (MobSF REST API).
One record per app (platform and package name or bundle id); zipped source code gets records of its own.

* **Needs**: **MobSF URL** (default `https://mobsf.example.com`), **REST API key**.
* **Optional**: **Only apps whose name or package contains**, **Verify TLS certificate**.
* **Scanner**: MobSF.

## Platforms and report feeds

### CISO Assistant

Pull the open findings (pentests, audits, red team and other findings assessments) and vulnerabilities of CISO
Assistant, the open-source GRC platform. One record per CISO Assistant asset.

* **Needs**: **Server URL** (default `https://ciso-assistant.example.com`), **Personal access token**.
* **Optional**: **Only domain**, **Pull**, **Verify TLS certificate**.
* **Scanner**: CISO Assistant.

### Generic JSON Feed

Any HTTP endpoint returning findings in the generic JSON format (one URL per record, '{record}' placeholder supported).

* **Needs**: **Feed URL (use {record} for per-project feeds)**.
* **Optional**: **Records (comma separated; empty = single feed)**, **Bearer token**.
* **Scanner**: Generic findings file (a catalog card of its own in **Platforms and report feeds**).

## Report files

Report-file connectors collect the files that a scanner or a pipeline writes and read them as reports of the chosen
**Report format**: any of the scanners in [Report formats](01-report-formats.md). Each line of the connector's list
becomes a record, and each sync reads that record's newest file again. In the **Tool catalog** they are offered by
**Collect report files** on every card, under the names below; files larger than the upload limit are not imported.

### Web server (URL)

Downloads report files from a web server, for example self-hosted Nuclei `-jsonl` output, Trivy JSON or OpenVAS
exports that a script publishes. Its page calls it **Report from URL**. One record per URL.

* **Needs**: **Web server URL**, **Report URLs** (paths on the server such as `/nuclei/latest.jsonl`, or full http(s)
  addresses, separated by spaces or new lines), **Report format**.
* **Optional**: **Authorization header name** and **Header value**, only when the server needs a sign-in, such as
  `Authorization` with `Bearer <token>`; **Verify TLS certificate**. The header goes to the web server only.

### Shared folder

Collects the files that a scanner or a script writes into `imports/` in the installation folder of the Yaqiz server.
One record per file pattern; each sync reads the newest matching file.

* **Needs**: **File patterns**, one per line, relative to the folder, such as `trivy/*.json` or
  `nightly/**/openvas-*.xml`; **Report format**.
* The folder is read-only for Yaqiz, which never changes or deletes a file in it. A file changed in the last 10
  seconds waits for the next sync.
* *(new in 1.1.19)* A pattern outside the folder, absolute or with `..`, is refused when the connector is saved, not
  only when it runs: "File pattern 1 is not relative: write it relative to the imports folder, e.g. `trivy/*.json`."
  or "File pattern 1 contains .. or a control character: only files inside the imports folder can be imported."

### S3 bucket

Collects report files from an S3-compatible bucket: AWS S3, MinIO, Ceph or Wasabi. Its page calls it **S3-compatible
bucket**. One record per key prefix; each sync reads the newest object under it.

* **Needs**: **Endpoint URL** (AWS: `https://s3.<region>.amazonaws.com`), **Region**, **Bucket**, **Access key ID**
  and **Secret access key** of a key that may only list and read the bucket, **Key prefixes** (one per line, such as
  `trivy/`, or the exact key of an object), **Report format**.
* **Optional**: **Session token** (temporary credentials), **Path-style addressing** (choose Yes for MinIO, Ceph and
  most self-hosted storage), **Verify TLS certificate**.

### GitLab CI artifacts

Collects a file that a GitLab CI job keeps as an artifact, from the latest successful pipeline of a branch or tag. One
record per project, branch, job and file.

* **Needs**: **API URL** (`https://gitlab.com/api/v4` or your GitLab's `/api/v4`), **Access token (read_api)**,
  **Artifacts** (one per line: `project | branch | job | file`, such as `shop/web | main | trivy | reports/trivy.json`),
  **Report format**.
* **Optional**: **Verify TLS certificate**. The file must be in the job's `artifacts:paths`.

### GitHub Actions artifacts

Collects a file from the newest GitHub Actions artifact of a name that has not expired. One record per repository,
artifact and file.

* **Needs**: **API URL** (`https://api.github.com`, or your GitHub Enterprise Server's `/api/v3`), **Access token**
  (read access to Actions), **Artifacts** (one per line: `owner/repository | artifact | file | branch`; the file may be
  left out when the artifact holds one file, the branch is optional), **Report format**.
* **Optional**: **Verify TLS certificate**.

### Azure Pipelines artifacts

Collects a file from an artifact of the latest successful run of an Azure DevOps pipeline. Its page calls it **Azure
DevOps pipeline artifacts**. One record per pipeline, artifact and file.

* **Needs**: **Organization URL** (`https://dev.azure.com/<organization>`, or the collection URL of Azure DevOps
  Server), **Personal access token** (Build, Read), **Artifacts** (one per line:
  `project | pipeline ID | artifact | file | branch`; file and branch optional), **Report format**.
* **Optional**: **Verify TLS certificate**. The pipeline ID is the `definitionId` in the pipeline's address.

### Jenkins build artifacts

Collects a file that a Jenkins job archives, from its last successful or unstable build. Its page calls it
**Jenkins**. One record per job and artifact.

* **Needs**: **Jenkins URL**, **User name** and its **API token** (a user that may read the jobs), **Artifacts** (one
  per line: `job path | artifact path`, such as `team/api-service/main | reports/trivy.json`), **Report format**.
* **Optional**: **Verify TLS certificate**.

## Related

* [Scanner connectors](../connectors/02-scanner-connectors.md)
* [Introduction to connectors](../connectors/01-introduction.md)
* [Report formats](01-report-formats.md)
* [Troubleshooting connectors](../support/05-troubleshooting.md#connectors-tickets-email-and-advisories)
