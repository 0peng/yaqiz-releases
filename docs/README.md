# Yaqiz documentation

Yaqiz brings the findings of your scanners, penetration tests and cloud tools into one place, deduplicates them,
prioritizes them by the business context of each asset, and follows them until they are fixed. This documentation is
organised by topic: pick a section below, or start with [Where to start](#where-to-start).

Written for **Yaqiz 2.2.6**, with the menu, roles and API of 2.0.0 (**Statistics**, **Playbooks**, **Accepted
risks**, **Viewer**, **Analyst**, `/api/v3/` …; see [what was renamed](upgrade-notes.md#upgrading-to-200)) and the names
its screens use since 1.1.29 (Assessments, Scans, Upload scan, Open, Fixed …; see
[Upgrading to 1.1.29](upgrade-notes.md#upgrading-to-1129)); 1.1.30 brought back the asset **Grade** (A–F) and
**Deduplicate findings** ([Upgrading to 1.1.30](upgrade-notes.md#upgrading-to-1130)). The maintenance releases 2.0.1 and
2.0.2 follow: 2.0.1 fixes the built-in API documentation page and the @-mentions in finding notes, and 2.0.2 lets an
approver decide a risk acceptance's findings one by one and adds an optional Kubernetes install
([Upgrading to 2.0.1](upgrade-notes.md#upgrading-to-201), [Upgrading to 2.0.2](upgrade-notes.md#upgrading-to-202)).
2.0.3 is a security release: your API token ends when you change your own password, and only a superuser can relax the
sign-in settings ([Upgrading to 2.0.3](upgrade-notes.md#upgrading-to-203)). 2.0.4 makes the messages about the license
clearer ([Upgrading to 2.0.4](upgrade-notes.md#upgrading-to-204)). 2.1.0 adds **Fix first**, retests, the preview of an
upload, PDF reports, SAML sign-in and teams from the groups of your identity provider
([Upgrading to 2.1.0](upgrade-notes.md#upgrading-to-210)). 2.2.0 adds saved views, bulk actions on everything a filter
finds, SLA alerts in steps, your logo on reports and health checks for monitoring
([Upgrading to 2.2.0](upgrade-notes.md#upgrading-to-220)). 2.2.1 keeps generated reports until somebody deletes them and
makes SAML sign-in work on a standard installation ([Upgrading to 2.2.1](upgrade-notes.md#upgrading-to-221)). 2.2.2 adds
controls, such as a web application firewall, that lower the risk of a finding after a second person has approved them,
and puts the findings with the highest risk on top of **Fix first**
([Upgrading to 2.2.2](upgrade-notes.md#upgrading-to-222)). 2.2.3 lets you say who decides about a control: first the owner
of the finding, then for example AppSec and the VAPT lead ([Upgrading to
2.2.3](upgrade-notes.md#upgrading-to-223)). 2.2.4 is a security release: the names of other organizations stay private
everywhere ([Upgrading to 2.2.4](upgrade-notes.md#upgrading-to-224)). With 2.2.5, messages to Microsoft Teams work again
when you give Yaqiz a new address from Teams, Qualys can be read with its newest interface, **System status** says early
what has to change on your side, and every package has a signature ([Upgrading to
2.2.5](upgrade-notes.md#upgrading-to-225)). 2.2.6 makes the dialog **Add control** shorter ([Upgrading to
2.2.6](upgrade-notes.md#upgrading-to-226)). What a version adds or changes is marked *(new in 2.2.0)*, *(changed in
2.0.0)* and so on. Features new in 1.1.28 keep the mark *(new in 1.1.28)*, and so do those of 1.1.27, which was not
released on its own and comes with 1.1.28; those of 1.1.26, 1.1.25, 1.1.24, 1.1.23, 1.1.22, 1.1.21, 1.1.20, 1.1.19,
1.1.18, 1.1.17, 1.1.16, 1.1.15, 1.1.14 and 1.1.13 keep their marks. Installing, upgrading and operating the server are
described in [Installation](installation.md) and in the installation guide in the release package; what changes in each
version when you upgrade is in the [upgrade notes](upgrade-notes.md).

<table>
  <tr>
    <td width="25%" valign="top">
      <a href="import/README.md"><img src="images/icons/import.svg" width="48" height="48" alt="Upload Data"></a>
      <h3><a href="import/README.md">Upload Data</a></h3>
      Upload scanner reports, spreadsheets and Word reports, for one asset or for many at once, down to the
      application on each server, create new hosts as servers or endpoints <em>(new in 1.1.15)</em>, and update a scan to
      close what was fixed. Preview what a report would change before you upload it <em>(new in 2.1.0)</em>, and read
      Excel files and status columns of any tool with a custom format <em>(new in 2.2.0)</em>.
    </td>
    <td width="25%" valign="top">
      <a href="findings/README.md"><img src="images/icons/findings.svg" width="48" height="48" alt="Triage Findings"></a>
      <h3><a href="findings/README.md">Triage Findings</a></h3>
      Work through findings: statuses, duplicates, accepted risks, filters and saved views (also by asset type,
      <em>new in 1.1.15</em>), the Vulnerability explorer, also for endpoints <em>(new in 1.1.16)</em>, and
      advisories. Assign an owner team to many findings, set end of life by hand, and find installed software in a
      category of its own <em>(new in 1.1.24)</em>. See who owns each vulnerability, only its owner team and its
      assignee, or <b>No owner</b>, and filter by <b>Has an owner</b>, <b>Owner cannot see it</b> and the asset's
      category <em>(new in 1.1.28)</em>. Every accepted risk goes to an approver <em>(changed in 2.0.0)</em>, who can
      decide its findings one by one <em>(new in 2.0.2)</em>. Work through <b>Fix first</b> and have a fix retested
      before you close it <em>(new in 2.1.0)</em>; save a list with its filters and columns as a view, share it with
      your team, and change everything a filter finds at once <em>(new in 2.2.0)</em>. Add the control that blocks an
      attack, and the risk goes down until the fix is there <em>(new in 2.2.2)</em>.
    </td>
    <td width="25%" valign="top">
      <a href="assets/README.md"><img src="images/icons/assets.svg" width="48" height="48" alt="Model Your Assets"></a>
      <h3><a href="assets/README.md">Model Your Assets</a></h3>
      Organizations, assets and their hierarchy, owners and business context, servers and their applications, the
      software inventory with its CVEs and endpoints <em>(new in 1.1.15)</em>, endpoint uploads and the regulations of
      the UAE, Saudi Arabia and Egypt <em>(new in 1.1.16)</em>, end-of-life servers, and a server owner and an
      application owner on every asset who get its vulnerabilities by category <em>(new in 1.1.24)</em>. Four owners
      per asset, now with a database owner and a business owner, filled by default owner rules; an asset category;
      and a Data quality page that shows what is missing <em>(new in 1.1.28)</em>. See how many findings of an
      organization or an assessment were fixed <em>(new in 2.1.0)</em>, and keep the controls that protect an asset
      <em>(new in 2.2.2)</em>.
    </td>
    <td width="25%" valign="top">
      <a href="reports/README.md"><img src="images/icons/reports.svg" width="48" height="48" alt="Metrics &amp; Reports"></a>
      <h3><a href="reports/README.md">Metrics &amp; Reports</a></h3>
      Track your security posture with Home, Statistics and dashboards, follow servers or endpoints on their own
      <em>(new in 1.1.15)</em>, see what is open under each team and person <em>(new in 1.1.20)</em>, add Statistics
      pages of your own <em>(new in 1.1.18)</em> and show them to chosen people <em>(new in 1.1.21)</em>, pick any
      period on a calendar and follow servers, software and application vulnerabilities on dashboards of their own
      <em>(new in 1.1.23)</em>, see how old the backlog is, and send scheduled reports. Count what has no owner on
      the Ownership dashboard, and rename, delete and restore dashboards <em>(new in 1.1.28)</em>. Make reports as PDF
      <em>(new in 2.1.0)</em>, with your logo and color <em>(new in 2.2.0)</em>.
    </td>
  </tr>
  <tr>
    <td width="25%" valign="top">
      <a href="connectors/README.md"><img src="images/icons/connectors.svg" width="48" height="48" alt="Connectors"></a>
      <h3><a href="connectors/README.md">Connectors</a></h3>
      Pull findings from scanners and cloud tools, with endpoint security devices typed as endpoints or servers
      <em>(new in 1.1.15)</em>, bring in your asset inventory from ManageEngine and test every connection before you
      save it <em>(new in 1.1.23)</em>, push tickets to Jira and other trackers, and notify Slack, Teams and email.
      Take the business owner from Endpoint Central and announce new assets with <b>Asset added</b> notifications
      <em>(new in 1.1.28)</em>. Choose the payload format of webhooks <em>(new in 2.0.0)</em>. Get SLA alerts 14, 7 and
      1 days before the date <em>(changed in 2.2.0)</em>. Send a test message to Slack or Teams <em>(new in 2.2.5)</em>.
    </td>
    <td width="25%" valign="top">
      <a href="automation/README.md"><img src="images/icons/automation.svg" width="48" height="48" alt="Automation &amp; API"></a>
      <h3><a href="automation/README.md">Automation &amp; API</a></h3>
      Let playbooks do the routine work, also for one asset type <em>(new in 1.1.16)</em>, upload from CI/CD
      pipelines and use the REST API with an API token, with Yaqiz's own names under <code>/api/v3/</code>
      <em>(new in 2.0.0)</em> and a configurable documentation page <em>(new in 2.0.2)</em>. Preview an upload, ask for
      a retest <em>(new in 2.1.0)</em>, see how a score was reached and read saved views <em>(new in 2.2.0)</em> from a
      script.
    </td>
    <td width="25%" valign="top">
      <a href="tools/README.md"><img src="images/icons/tools.svg" width="48" height="48" alt="Supported Tools"></a>
      <h3><a href="tools/README.md">Supported Tools</a></h3>
      Every report format and API connector Yaqiz reads, by category, with the files and settings each one needs.
    </td>
    <td width="25%" valign="top">
      <a href="administration/README.md"><img src="images/icons/administration.svg" width="48" height="48" alt="Administration"></a>
      <h3><a href="administration/README.md">Administration</a></h3>
      Users, roles and sign-in, a short menu for people who only read <em>(new in 1.1.21)</em>, SLAs and
      risk models, the end-of-support list, the aging methodology, the Software check with NVD data for offline
      servers <em>(new in 1.1.15)</em>, also loaded on the command line <em>(new in 1.1.16)</em>, the license for your
      installation <em>(new in 1.1.21)</em>, which must name that installation <em>(changed in 1.1.25)</em>,
      vulnerability routing by category <em>(new in 1.1.24)</em>, the switches that turn the calendar and
      bundles off <em>(changed in 1.1.26)</em> and system status. Default owners, a fallback team for routing, and a
      handover when someone loses access <em>(new in 1.1.28)</em>. The roles Viewer, Uploader and Analyst, <b>Unlock</b>
      for locked accounts and the switch for the 1.x API <em>(new in 2.0.0)</em>. Sign-in settings that only a superuser
      can relax <em>(changed in 2.0.3)</em>, SAML sign-in and teams that follow the groups of your identity provider or
      directory <em>(new in 2.1.0)</em>.
    </td>
  </tr>
</table>

## More guides

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="user-guide/README.md"><img src="images/icons/guide.svg" width="40" height="40" alt="User guide"></a>
      <h3><a href="user-guide/README.md">User guide</a></h3>
      A walkthrough in seven chapters, from the first sign-in to reports, following the path a finding takes.
    </td>
    <td width="33%" valign="top">
      <a href="support/README.md"><img src="images/icons/support.svg" width="40" height="40" alt="Support guide"></a>
      <h3><a href="support/README.md">Support guide</a></h3>
      Server commands, every filter key with ready-made queries, API and database queries, and troubleshooting.
    </td>
    <td width="33%" valign="top">
      <a href="installation.md"><img src="images/icons/install.svg" width="40" height="40" alt="Install and upgrade"></a>
      <h3><a href="installation.md">Install and upgrade</a></h3>
      Requirements, step-by-step installation, upgrades, operations and licenses, with the
      <a href="upgrade-notes.md">upgrade notes</a> of every version.
    </td>
  </tr>
</table>

## Where to start

| You are | Read first |
|---|---|
| New to Yaqiz | [Introduction to uploading](import/01-introduction.md), then [Introduction to Findings](findings/01-introduction.md) and [Organizations and assets](assets/01-introduction.md) |
| An analyst triaging findings | [Finding statuses](findings/02-statuses.md) with [retests](findings/02-statuses.md#retest-a-fix) *(new in 2.1.0)*, [Filters and saved views](findings/06-filters-and-views.md) *(changed in 2.2.0)*, [Accepted risks](findings/04-risk-acceptances.md) *(changed in 2.0.0)*, [Controls](findings/09-controls.md) *(new in 2.2.2)* |
| An asset owner | [Owners and members](assets/04-owners-and-members.md) *(changed in 1.1.28)*, [Who owns which vulnerability](assets/04-owners-and-members.md#who-owns-which-vulnerability-an-example-new-in-1124) *(new in 1.1.24)*, [Data quality](assets/09-data-quality.md) *(new in 1.1.28)*, [Business context and regulations](assets/06-business-context.md#regulations), [Addresses, owners and applications](assets/02-hierarchy-and-change-plans.md#addresses-owners-and-applications), [Software inventory and CVE matching](assets/07-software-inventory.md), [Operating system and end of life](assets/05-operating-system-and-end-of-life.md) |
| Responsible for workstations and laptops | [Endpoints](assets/08-endpoints.md), [Endpoint uploads](assets/08-endpoints.md#inventory--endpoints--uploads) *(new in 1.1.16)*, [Statistics › Endpoints](reports/02-insights.md#asset-type-and-statistics--endpoints), [The Endpoints dashboard](reports/03-dashboards.md#the-endpoints-dashboard) |
| A team lead or manager | [Statistics](reports/02-insights.md), [Vulnerability aging](reports/07-vulnerability-aging.md), [Dashboards](reports/03-dashboards.md) *(changed in 1.1.28)*, [The Ownership dashboard](reports/03-dashboards.md#the-ownership-dashboard), [Reports and schedules](reports/05-reports-and-schedules.md) *(changed in 2.2.0)* |
| Connecting your tools | [Scanner connectors](connectors/02-scanner-connectors.md), [CI/CD pipelines](automation/02-ci-cd.md) *(changed in 2.1.0)*, [Supported tools](tools/README.md) |
| An administrator | [Users, groups and roles](administration/01-users-groups-roles.md) *(changed in 2.0.0)*, [Sign-in](administration/02-sign-in.md) *(changed in 2.1.0)*, [System settings](administration/07-system-settings.md) *(changed in 2.2.0)*, [Software check](administration/09-software-check.md), [Vulnerability routing](administration/10-vulnerability-routing.md) *(changed in 1.1.28)*, [Default owners](administration/11-default-owners.md) *(new in 1.1.28)*, [License](administration/05-license.md) *(changed in 2.0.4)*, [Support guide](support/README.md) |

## Conventions

* Menu paths use **›**: **Scope › Assets › All** is the **Assets** entry in the **Scope** section of the sidebar, then
  **All**. Button and field names are in **bold**, exactly as on screen.
* What you see depends on your role and on the modules your administrator enabled: buttons for actions your roles do
  not allow are not shown *(new in 1.1.21)*. When a page or button described here is missing, check **Profile › Your
  permissions** or ask your administrator.
* Examples and screenshots use fictional sample data: the organizations, people, assets, software and findings in
  them are made up. IP addresses of example assets are from the ranges reserved for documentation (192.0.2.0/24,
  198.51.100.0/24 and 203.0.113.0/24).
* Asset types are written as the screens show them (**Server**, **Endpoint**) and, in filters, files and the API, as
  they are stored (`server`, `endpoint`).
