# Yaqiz user guide

A walkthrough of Yaqiz for the people who use it every day: security analysts, asset owners, team leads and
administrators. It follows the path a finding takes, from the scanner report to the fix, and shows each screen you
use along the way.

Written for **Yaqiz 1.1.12**; the passages that later releases changed say so, up to 1.1.24 (vulnerability aging, the
**Age** calendar of Insights, findings on end-of-life servers, background checks of large reports, the inventory columns
of change plans, the asset types and endpoints, the **Asset type** filter of Insights, the software inventory, and in
1.1.16 the endpoint uploads and vulnerabilities, the regulations of the UAE, Saudi Arabia and Egypt, and the **Asset
type** of a rule's asset scope, in 1.1.17 the starter dashboards listed without *(template)*, in 1.1.18 the Insights
pages that superusers add, rename, move and remove, in 1.1.19 **Start from template** on New Finding, note types, and
editing and deleting notes and files, in 1.1.20 the **Table** widget and the **Ownership** dashboard, in 1.1.21 the
**Short menu** of a role, Insights pages for chosen people, the Installation ID and view only without a license, and in
1.1.23 the new logo, the **Custom** period and the **Snapshot** on Home, the **Timeframe** calendar of Insights, the
**Servers**, **Software** and **Application vulnerabilities** dashboards, the filter examples, the ManageEngine asset
inventory connectors, **Test connection** and the copy buttons, and in 1.1.24 the **Server owner** and **Application
owner** of assets, vulnerability routing by category, whose work a finding is, the **Software** category, the owner
team in **Assign**, and the end of life set by hand, and in 1.1.25 the license that must name its installation). Installing, upgrading and operating the server (TLS, directory
sign-in, single sign-on, email, backups) is covered by the installation guide, `docs/on-prem-installation.md`, in the
release package, and summarized in [Installation](../installation.md). The [documentation home](../README.md)
covers the same ground by topic, one subject per page. The [support guide](../support/README.md) holds the server
commands, every **Filters (JSON)** key of dashboards and reports with ready-made queries, the API calls, read-only
database queries and troubleshooting.

![The Yaqiz Command Center](images/01-home.png)

## How Yaqiz works

```
  Scanners and reports            Yaqiz                                             Your teams
 ──────────────────────  ┌──────────────────────────────────────────────────┐  ─────────────────────
  Nessus, ZAP, Trivy,  ──▶  Import      deduplicate, enrich (EPSS, KEV),   ──▶  My Work, findings lists
  Semgrep, … 143 types   │  Connectors  prioritize by business context,     │   Jira and other trackers
  Excel / Word / CSV   ──▶  CI/CD API   set SLA due dates                  ──▶  email, Slack, Teams
  pentest reports        │              Triage Engine rules act on them     │   dashboards and reports
  advisory feeds       ──▶  Advisories  match new CVEs to your findings    ──▶  alerts on new CVEs
                         └──────────────────────────────────────────────────┘
```

1. **Bring findings in** from scanner reports, spreadsheets and Word reports, API connectors and CI/CD pipelines.
2. Yaqiz **deduplicates** them, so a finding reported by several tools or scans is tracked once, and **enriches** them
   with exploit data (EPSS probability, CISA known exploited vulnerabilities).
3. Each finding gets a **priority** from its severity, exploitability and the business context of its asset, and an
   **SLA due date**.
4. Analysts **triage** the findings: confirm, assign, accept the risk or mark false positives. **Rules** in the Triage
   Engine do the routine part automatically: assign owners, open tickets, notify people.
5. **Dashboards, insights and scheduled reports** show the posture, the trends and who needs to act.
6. **Advisory feeds** (CISA KEV, NVD, the GitHub Advisory Database and the RSS feeds you turn on or add) bring in new
   CVEs and zero-days. The **Advisories** page shows which of your open findings and assets each one affects and which
   match your watchlist, and alerts tell you about new ones that concern you.

## Chapters

| Chapter | What you learn | For |
|---|---|---|
| [1. First steps](01-first-steps.md) | Sign in, two-step verification, signing out after inactivity, the layout, Home and My Work, why menus differ between users | Everyone |
| [2. Inventory](02-inventory.md) | Organizations, assets, the hierarchy and change plans, engagements and tests, members and roles, assigning an owner to many assets at once, the server owner and application owner *(new in 1.1.24)* | Everyone; asset owners |
| [3. Bringing in findings](03-bringing-in-findings.md) | Importing scanner reports, one upload for many assets (matched by host or by an Asset column), Excel / Word / CSV findings, the Universal Parser, the 54 connectors and the tool catalog, collecting report files, CI/CD | Analysts, DevOps |
| [4. Working with findings](04-working-with-findings.md) | Finding lists and filters (category, end of life, age, owner), what a number opens, the finding page, statuses, risk acceptances, groups, the Vulnerability Explorer, Advisories | Analysts, asset owners |
| [5. Automation and integrations](05-automation.md) | Triage Engine rules, runs and deliveries, webhook receivers, Jira, ServiceDesk Plus and other issue trackers, Slack and Teams, advisory alerts | Analysts, team leads |
| [6. Dashboards and reports](06-dashboards-and-reports.md) | Home and the posture score, dashboards, insights with their filters (owner, category, age), cards and charts that open the findings they count, reports and schedules, the calendar | Team leads, managers |
| [7. Administration](07-administration.md) | Users, groups and roles, sign-in and sign-out after inactivity, resetting two-step verification, SLAs and prioritization, vulnerability routing *(new in 1.1.24)*, advisory feeds, notifications, license, System Status, audit log, command-line help | Administrators |

New to Yaqiz? Read chapters 1 to 4 in order: after them you can import your first report and work through its
findings. Administrators setting up a new installation start with [chapter 7](07-administration.md), section
"Your first week".

## Conventions

* Menu paths use **›**: **Connect › Import › Add Findings** means the **Import** entry in the **Connect** section of the
  sidebar, then **Add Findings**. Button and field names are in **bold**, exactly as on screen.
* What you see depends on your role and on the modules your administrator enabled. When a page or button described
  here is missing, check **Profile › Your permissions** or ask your administrator (chapter 1 explains why).
* The screenshots were taken on a test installation filled with fictional sample data: the organizations, people,
  assets and findings in them are made up. Your own installation starts empty and shows only your organization's
  data (the **Advisories** page also lists public advisories from the feeds, once the server can reach them).
