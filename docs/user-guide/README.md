# Yaqiz user guide

A walkthrough of Yaqiz for the people who use it every day: security analysts, asset owners, team leads and
administrators. It follows the path a finding takes, from the scanner report to the fix, and shows each screen you
use along the way.

Written for **Yaqiz 2.2.6**, with the menu and names its screens use since 2.0.0 (Workspace, Respond, Scope, Intake;
Statistics, Playbooks, Accepted risks …; see [what was renamed](../upgrade-notes.md#upgrading-to-200)) and since 1.1.29
(Assessments, Scans, Upload scan, Open, Fixed …). The walkthrough was first written for 1.1.12; the passages that later
releases changed say so, marked *(new in …)* or *(changed in …)*. What changed since 1.1.12:

* **1.1.13**: the operating system of an asset, the end-of-support list and a finding for each end-of-life server.
* **1.1.14**: vulnerability aging and the **Aging** page of Insights, the **Age** calendar, findings on end-of-life
  servers, background checks of large reports, and the addresses, owners and applications of change plans.
* **1.1.15**: asset types and endpoints, the **Asset type** filter and the **Endpoints** page of Insights, the software
  inventory, and new hosts of an upload created as servers or endpoints.
* **1.1.16**: **Inventory › Endpoints** with its vulnerabilities and uploads, the regulations of the UAE, Saudi Arabia
  and Egypt, and the **Asset type** of a rule's asset scope.
* **1.1.17**: the starter dashboards listed without *(template)*.
* **1.1.18**: Insights pages that superusers add, rename, move and remove.
* **1.1.19**: the **Team name** in the sidebar and in reports, the **Landing page**, **Start from a write-up** on
  **New Finding**, custom fields on findings, comment types, and editing and deleting notes and files.
* **1.1.20**: the **Table** widget and the **Ownership** dashboard.
* **1.1.21**: buttons and menus that follow your permissions, the **Short menu** of a role, Insights pages for chosen
  people, the Installation ID and view only without a license.
* **1.1.22**: nothing you see on screen changes.
* **1.1.23**: the new logo, the **Custom** period and the **Snapshot** on Home, the **Timeframe** calendar of Insights,
  the **Servers**, **Software** and **Application vulnerabilities** dashboards, the filter examples, the ManageEngine
  asset inventory connectors, **Test connection** and the copy buttons.
* **1.1.24**: the **Server owner** and **Application owner** of assets, vulnerability routing by category, whose work a
  finding is, the **Software** category, the owner team in **Assign**, and the end of life set by hand.
* **1.1.25**: a license must name its installation.
* **1.1.26**: the new sign-in page and mark, the **Calendar** and **Bundles** switches that hide their pages, and no
  API token for scripts while Yaqiz is view only.
* **1.1.27** and **1.1.28**: the four owners of an asset (server, database, application and business owner), default
  owner rules, **Give access…** (formerly **Assign owner…**), findings owned only by their owner team and assignee,
  **Unclaimed team work** on **My work**, and the asset and owner groupings of dashboards.
* **1.1.29**: new names on the screens, for example assessments and scans (before: engagements and tests), **Upload
  scan** and **Update scan** (import and reimport), bundles (finding groups), write-ups (finding templates), risk models
  (prioritization engines), and **Open**, **Confirmed** and **Fixed** (active, verified and mitigated). Each scanner
  appears once. The API keeps its names.
* **1.1.30**: the asset **Grade** (A to F) and **Deduplicate findings** are back (1.1.29 showed a health score and
  said **Spot duplicates**), and deleting findings, a scan or an assessment also removes from the asset the locations
  that no other finding reports.
* **2.0.0**: a menu with six sections (Workspace, Findings, Respond, Scope, Intake, Settings) and new names, for
  example **Statistics**, **My tasks**, **Playbooks**, **Ticketing**, **Connected tools**, **Libraries**, **Bulk
  changes** and **Optional features**; the roles **Viewer**, **Uploader** and **Analyst**; risk acceptance only through
  **Submit risk acceptance…**, approved by someone else; **Unlock** for locked accounts; and the `/api/v3/` API with a
  switch for the 1.x API.
* **2.0.1** and **2.0.2**: people suggested when you type **@** in a note, and an approver who can accept or reject the
  findings of a pending request one by one.
* **2.0.3** and **2.0.4**: an API token that ends when you change your own password, sign-in settings that only a
  superuser can relax, and clearer license messages.
* **2.1.0**: **Findings › Fix first**, retests of a fix, **Preview changes** before an upload, a scan update that follows
  the state the report gives a finding, reports as PDF, **SSO group mappings**, and **Total findings** and **Remediated**
  on the pages of organizations and assessments.
* **2.2.0**: saved **Views** of a findings list, **Select all … matching** for bulk actions, the **Reachability** of a new
  finding filled in by the upload, SLA alerts 14, 7 and 1 days before the date, custom formats for Excel files and status
  columns, and reports made in the background, with your logo and color.
* **2.2.1**: generated reports stay until somebody deletes them, and SAML single sign-on works on a standard installation.
* **2.2.2**: controls, such as a web application firewall, that lower the risk of a finding after a second person has
  approved them; **Reduced with controls** on Home counts these findings; **Fix first** sorts by risk level first and by
  SLA date within a level; and the menu highlights the list you opened.
* **2.2.3**: controls can be approved in steps, first by the owner of the finding and then for example by AppSec and the
  VAPT lead; the dialog **Add control** says who decides (until 2.2.5); and **My tasks** starts with
  **Waiting for your decision**.
* **2.2.4**: people who may see only some of the organizations find only the teams of these organizations, and wide
  tables in PDF reports are no longer cut off.
* **2.2.5**: messages to Microsoft Teams with the addresses that Teams makes today, a test message to Slack and Teams,
  two more checks of **System status**, version 6.0 of the Qualys interface, and passwords of 15 characters on a new
  installation.
* **2.2.6**: the dialog **Add control** is shorter. The page of the request says who decides.

Installing, upgrading and operating the server (TLS, directory sign-in, single sign-on, email, backups) is covered by
the installation guide, `docs/on-prem-installation.md`, in the release package, and summarized in
[Installation](../installation.md). The [documentation home](../README.md) covers the same ground by topic, one
subject per page. The [support guide](../support/README.md) holds the server commands, every **Filters (JSON)** key of
dashboards and reports with ready-made queries, the API calls, read-only database queries and troubleshooting.

![The Yaqiz Command Center](images/01-home.png)

## How Yaqiz works

```
  Scanners and reports            Yaqiz                                             Your teams
 ──────────────────────  ┌──────────────────────────────────────────────────┐  ─────────────────────
  Nessus, ZAP, Trivy,  ──▶  Upload      deduplicate, enrich (EPSS, KEV),   ──▶  My tasks, findings lists
  Semgrep, … 143 tools   │  Connectors  prioritize by business context,     │   Jira and other trackers
  Excel / Word / CSV   ──▶  CI/CD API   set SLA due dates                  ──▶  email, Slack, Teams
  pentest reports        │              playbooks act on them               │   dashboards and reports
  advisory feeds       ──▶  Advisories  match new CVEs to your findings    ──▶  alerts on new CVEs
                         └──────────────────────────────────────────────────┘
```

1. **Bring findings in** from scanner reports, spreadsheets and Word reports, API connectors and CI/CD pipelines.
2. Yaqiz **deduplicates** them, so a finding reported by several tools or scans is tracked once, and **enriches** them
   with exploit data (EPSS probability, CISA known exploited vulnerabilities).
3. Each finding gets a **priority** from its severity, exploitability and the business context of its asset, and an
   **SLA due date**.
4. Analysts **triage** the findings: confirm, assign, accept the risk, mark false positives, or *(new in 2.2.2)* add the
   control that already stops the attack. **Playbooks** do the routine part automatically: assign owners, open tickets,
   notify people.
5. **Dashboards, statistics and scheduled reports** show the posture, the trends and who needs to act.
6. **Advisory feeds** (CISA KEV, NVD, the GitHub Advisory Database and the RSS feeds you turn on or add) bring in new
   CVEs and zero-days. The **Advisories** page shows which of your open findings and assets each one affects and which
   match your watchlist, and alerts tell you about new ones that concern you.

## Chapters

| Chapter | What you learn | For |
|---|---|---|
| [1. First steps](01-first-steps.md) | Sign in, two-step verification, signing out after inactivity, changing your password *(changed in 2.0.3)*, the layout, Home and My tasks, why menus differ between users, the short menu and view only without a license *(new in 1.1.21)* | Everyone |
| [2. Inventory](02-inventory.md) | Organizations, assets, the asset structure and bulk changes, assessments and scans, members and roles, giving access to many assets at once, the server owner and application owner *(new in 1.1.24)*, how many findings were fixed (**Remediated**, *new in 2.1.0*), the controls of an asset *(new in 2.2.2)* | Everyone; asset owners |
| [3. Bringing in findings](03-bringing-in-findings.md) | Uploading scanner reports, **Preview changes** *(new in 2.1.0)*, one upload for many assets (matched by host or by an Asset column), Excel / Word / CSV findings, custom formats, also for Excel files *(new in 2.2.0)*, updating a scan, the 49 API connectors and the tool catalog, **Test connection** *(new in 1.1.23)*, collecting report files, CI/CD | Analysts, DevOps |
| [4. Working with findings](04-working-with-findings.md) | Finding lists and filters (category, end of life, age, owner), **Fix first** *(new in 2.1.0)*, saved views *(new in 2.2.0)*, what a number opens, the finding page, statuses, retests *(new in 2.1.0)*, accepted risks and their approval, controls that lower a risk *(new in 2.2.2)*, bundles and write-ups, the Vulnerability explorer, Advisories | Analysts, asset owners |
| [5. Automation and integrations](05-automation.md) | Playbooks, run history and outbox, incoming webhooks, playbooks and controls *(new in 2.2.2)*, ticketing in Jira, ServiceDesk Plus and other issue trackers, Slack and Teams *(changed in 2.2.5)*, advisory alerts | Analysts, team leads |
| [6. Dashboards and reports](06-dashboards-and-reports.md) | Home and the posture score, the **Snapshot** *(new in 1.1.23)*, **Reduced with controls** *(changed in 2.2.2)*, dashboards, statistics with their filters (owner, category, age), Statistics pages of your own *(new in 1.1.18)*, cards and charts that open the findings they count, reports (also PDF, *new in 2.1.0*, with your logo and color, *new in 2.2.0*), layouts and schedules, how long reports are kept *(changed in 2.2.1)*, the calendar | Team leads, managers |
| [7. Administration](07-administration.md) | Users, groups and roles, who approves controls *(new in 2.2.2)*, sign-in and sign-out after inactivity, SAML and **SSO group mappings** *(new in 2.1.0)*, unlocking accounts *(new in 2.0.0)*, resetting two-step verification, the landing page *(new in 1.1.19)*, the **Calendar** and **Bundles** switches *(changed in 1.1.26)*, SLAs and risk models, the end-of-support list, vulnerability routing *(new in 1.1.24)*, advisory feeds, notifications, the API and the 1.x API switch *(new in 2.0.0)*, optional features, license, System status with a test message to Slack and Teams *(new in 2.2.5)*, audit logs, command-line help | Administrators |

New to Yaqiz? Read chapters 1 to 4 in order: after them you can upload your first report and work through its
findings. Administrators setting up a new installation start with [chapter 7](07-administration.md), section
"Your first week".

## Conventions

* Menu paths use **›**: **Scope › Assets › Structure** means the **Assets** entry in the **Scope** section of the
  sidebar, then **Structure**. Button and field names are in **bold**, exactly as on screen.
* What you see depends on your role and on the optional features your administrator turned on: buttons for actions your
  roles do not allow are not shown *(changed in 1.1.21)*. When a page or button described here is missing, check
  **Profile › Your permissions** or ask your administrator (chapter 1 explains why).
* The screenshots were taken on a test installation filled with fictional sample data: the organizations, people,
  assets and findings in them are made up. Your own installation starts empty and shows only your organization's
  data (the **Advisories** page also lists public advisories from the feeds, once the server can reach them).
* Most screenshots show Yaqiz 2.2.2. A few are older: a menu entry or a button added since can be missing on them.
  Numbers on your screen differ with your data.
