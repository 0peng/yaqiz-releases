# Yaqiz documentation

Yaqiz brings the findings of your scanners, penetration tests and cloud tools into one place, deduplicates them,
prioritizes them by the business context of each asset, and follows them until they are fixed. This documentation is
organised by topic: pick a section below, or start with [Where to start](#where-to-start).

Written for **Yaqiz 1.1.14**. Features new in 1.1.14 are marked *(new in 1.1.14)*; those of 1.1.13 keep their
*(new in 1.1.13)* mark. Installing and upgrading are described in the [main README](../README.md) and in the
installation guide in the release package.

<table>
  <tr>
    <td width="25%" valign="top">
      <a href="import/README.md"><img src="images/icons/import.svg" width="48" height="48" alt="Import Data"></a>
      <h3><a href="import/README.md">Import Data</a></h3>
      Upload scanner reports, spreadsheets and Word reports, for one asset or for many at once, down to the
      application on each server <em>(new in 1.1.14)</em>, and re-import to close what was fixed.
    </td>
    <td width="25%" valign="top">
      <a href="findings/README.md"><img src="images/icons/findings.svg" width="48" height="48" alt="Triage Findings"></a>
      <h3><a href="findings/README.md">Triage Findings</a></h3>
      Work through findings: statuses, duplicates, risk acceptances, filters and saved views (also by age and on
      end-of-life servers, <em>new in 1.1.14</em>), the Vulnerability Explorer and advisories.
    </td>
    <td width="25%" valign="top">
      <a href="assets/README.md"><img src="images/icons/assets.svg" width="48" height="48" alt="Model Your Assets"></a>
      <h3><a href="assets/README.md">Model Your Assets</a></h3>
      Organizations, assets and their hierarchy, owners and business context, the addresses and applications of a
      server <em>(new in 1.1.14)</em>, and servers whose operating system reached end of life.
    </td>
    <td width="25%" valign="top">
      <a href="reports/README.md"><img src="images/icons/reports.svg" width="48" height="48" alt="Metrics &amp; Reports"></a>
      <h3><a href="reports/README.md">Metrics &amp; Reports</a></h3>
      Track your security posture with Home, Insights and dashboards, see how old the backlog is with
      vulnerability aging <em>(new in 1.1.14)</em>, and send scheduled reports.
    </td>
  </tr>
  <tr>
    <td width="25%" valign="top">
      <a href="connectors/README.md"><img src="images/icons/connectors.svg" width="48" height="48" alt="Connectors"></a>
      <h3><a href="connectors/README.md">Connectors</a></h3>
      Pull findings from scanners and cloud tools, push tickets to Jira and other trackers, and notify Slack, Teams
      and email.
    </td>
    <td width="25%" valign="top">
      <a href="automation/README.md"><img src="images/icons/automation.svg" width="48" height="48" alt="Automation &amp; API"></a>
      <h3><a href="automation/README.md">Automation &amp; API</a></h3>
      Let triage rules do the routine work, import from CI/CD pipelines and use the REST API with an API token.
    </td>
    <td width="25%" valign="top">
      <a href="tools/README.md"><img src="images/icons/tools.svg" width="48" height="48" alt="Supported Tools"></a>
      <h3><a href="tools/README.md">Supported Tools</a></h3>
      Every report format and API connector Yaqiz reads, by category, with the files and settings each one needs.
    </td>
    <td width="25%" valign="top">
      <a href="administration/README.md"><img src="images/icons/administration.svg" width="48" height="48" alt="Administration"></a>
      <h3><a href="administration/README.md">Administration</a></h3>
      Users, roles and sign-in, SLAs and prioritization, the end-of-support list, the vulnerability aging
      methodology <em>(new in 1.1.14)</em>, license and system status.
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
      <a href="../README.md"><img src="images/icons/install.svg" width="40" height="40" alt="Install and upgrade"></a>
      <h3><a href="../README.md">Install and upgrade</a></h3>
      Requirements, step-by-step installation, upgrades, licenses and what changed in each release.
    </td>
  </tr>
</table>

## Where to start

| You are | Read first |
|---|---|
| New to Yaqiz | [Introduction to importing](import/01-introduction.md), then [Introduction to Findings](findings/01-introduction.md) and [Organizations and assets](assets/01-introduction.md) |
| An analyst triaging findings | [Finding statuses](findings/02-statuses.md), [Filters and saved views](findings/06-filters-and-views.md), [Risk acceptances](findings/04-risk-acceptances.md) |
| An asset owner | [Owners and members](assets/04-owners-and-members.md), [Addresses, owners and applications](assets/02-hierarchy-and-change-plans.md#addresses-owners-and-applications), [Operating system and end of life](assets/05-operating-system-and-end-of-life.md) |
| A team lead or manager | [Insights](reports/02-insights.md), [Vulnerability aging](reports/07-vulnerability-aging.md), [Dashboards](reports/03-dashboards.md), [Reports and schedules](reports/05-reports-and-schedules.md) |
| Connecting your tools | [Scanner connectors](connectors/02-scanner-connectors.md), [CI/CD pipelines](automation/02-ci-cd.md), [Supported tools](tools/README.md) |
| An administrator | [Users, groups and roles](administration/01-users-groups-roles.md), [Sign-in](administration/02-sign-in.md), [System settings](administration/07-system-settings.md), [Aging methodology](administration/08-vulnerability-aging.md), [Support guide](support/README.md) |

## Conventions

* Menu paths use **›**: **Connect › Import › Add Findings** is the **Import** entry in the **Connect** section of the
  sidebar, then **Add Findings**. Button and field names are in **bold**, exactly as on screen.
* What you see depends on your role and on the modules your administrator enabled. When a page or button described
  here is missing, check **Profile › Your permissions** or ask your administrator.
* Examples and screenshots use fictional sample data: the organizations, people, assets and findings in them are made
  up.
