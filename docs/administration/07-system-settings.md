# System settings

[Documentation](../README.md) › [Administration](README.md)

The behavior of the whole installation is set in a few places: **Settings › System settings**, the **Optional
features**, the feeds that bring in exploit data and advisories, and the channels that notifications use. This page
explains each of them, the outbound connections Yaqiz may make to your internal network, and what to set up in the
first week of a new installation. Sign-in options are covered in [Sign-in](02-sign-in.md), deadlines and priorities in
[SLAs and prioritization](03-slas-and-prioritization.md). Server settings in `.env`, TLS, email and backups are done on
the server: see the [support guide](../support/README.md).

## System settings

**Settings › System settings** holds instance-wide behavior in sections; on a wide screen, **Filter sections** on the
left finds one. Change values, then click **Save settings**, or **Discard**. Every section needs **Edit system
settings** (`config.settings`); the **Notifications** section can also be changed with **Manage team alerts**. *(Changed
in 2.0.3)* The settings that protect sign-in can be made stricter by any of these administrators, but only a superuser
can relax them ([Who can relax these settings](02-sign-in.md#who-can-relax-these-settings-changed-in-203)). *(New in
2.2.3)* The page saves only what you changed on it. What somebody else changed since you opened the page stays.

| Section | Main settings |
|---|---|
| **General** | **Team name**, **Landing page**, **Calendar**, **Bundles**, **Read-only mode** |
| **Deduplication** | **Deduplicate findings**, **Prune old duplicates**, **Keep at most** |
| **SLA & grading** | **Finding SLAs**, **Notify on SLA breach**, **Only confirmed findings count towards grades**, **Grade thresholds (minimum score)** for the grades A to D |
| **Accepted risks** | **Default expiration**, **Notify before expiration**, **Block self-approval**, **The owner confirms controls first** and **Who approves controls** *(new in 2.2.3)* |
| **Assessments** | **Auto-finish assessments** and its **Days after the end date** |
| **Uploads** | **Background uploads from the UI**, **Background uploads from the API**, **Background threshold** |
| **API** *(new in 2.0.0)* | **1.x API for scripts (/api/v2/)** |
| **Notifications** | **Email**, **Slack**, **Microsoft Teams** and **Webhooks**, with their addresses and URLs |
| **Enrichment** | **EPSS scores** and **CISA KEV catalog**, with their feed URLs |
| **Outbound connections** | **Allowed internal destinations** |
| **Banners** | **Announcement** and its style, **Login banner**, **Report disclaimer**, **Report accent colour** and **Report logo** *(new in 2.2.0)* |
| **Users** | Default group, passwords, sign-out after inactivity, two-step verification, password sign-in |

*(Since 1.1.19)* The **Team name** is shown under the product name in the sidebar and in the footer of HTML and PDF
reports. The **Landing page** is where users go after signing in, for example `/` (Home) or `/findings`; a link
someone followed to the sign-in page still wins. People who use a **Sign in with …** button (single sign-on) land on
Home.

* **Calendar** and **Bundles** (both on by default; **Bundles** was called **Finding groups** before 1.1.29) show or
  hide a part of Yaqiz for everyone *(changed in 1.1.26)*. While **Calendar** is off, **Workspace › Calendar** is not
  in the menu, the short menu or the search (Ctrl K), and the page itself, opened from a bookmark, a link or the
  **Calendar** button of **Scope › Assessments**, says "The calendar is turned off". While **Bundles** is off,
  **Findings › Bundles** goes the same way ("Bundles are turned off"), the **Upload scan** page does not offer
  **Bundle findings by**, a finding's page does not show its bundle, and no bundle can be made, renamed or deleted,
  through the API or by a bulk edit of findings. The bundles made before are kept with their findings and can
  still be read through the API, and an issue tracker set to **One ticket per bundle** keeps using the bundle's ticket.
  On the page that is turned off, people who may change these settings get a link to them; everyone else reads that an
  administrator can turn it on under **Settings › System settings**. Turning a switch on brings everything back at
  once. Before 1.1.26, **Calendar** did nothing and **Finding groups** only stopped uploads from bundling findings.
* **Read-only mode** (superusers only) blocks changes by everyone else, for example during maintenance. Signing in,
  viewing, exporting and revoking API tokens keep working, and a red banner explains the situation.
* In **Notifications**, **Recipients for system emails** takes up to 50 addresses. The Slack and Teams URLs are stored
  secrets: only their start is shown, and you replace them to change them. *(Changed in 2.2.5)* Teams needs a new kind of
  address, and the section says so when yours is an old one that Microsoft switched off ([Microsoft
  Teams](../connectors/04-notifications.md#microsoft-teams-changed-in-225)). Email needs a mail server set up on the
  server; the section says so when it is missing.
* **Announcement** is shown at the top of every page; tick **Users can dismiss it** to let people hide it.
* **Report accent colour** and **Report logo** (section **Banners**, *new in 2.2.0*) give HTML and PDF reports your
  look. Pick a color or type its code, such as `#0f766e`, and choose an image of up to 1 MB. **Reset** and **Remove** go
  back to the default blue and to no logo ([Logo and accent
  color](../reports/05-reports-and-schedules.md#logo-and-accent-color-new-in-220)).
* Generated reports stay until somebody deletes them *(changed in 2.2.1)*. There is no setting for it on this page: to
  have old reports deleted every day, the server administrator sets `YQ_REPORT_RETENTION_DAYS` or
  `YQ_REPORT_RETENTION_MAX` in `.env` ([How long reports are
  kept](../reports/05-reports-and-schedules.md#how-long-reports-are-kept-changed-in-221)).
* **Block self-approval** (section **Accepted risks**, on by default) keeps the requester of an accepted risk from
  approving it. Since 1.1.14 it applies to superusers too. *(Changed in 2.0.0)* Every accepted risk now goes to an
  approver; while this is on, the requester's request page does not offer them **Approve** and says that another
  approver approves it ([Accepted risks](../findings/04-risk-acceptances.md)). *(New in 2.2.2)* It holds for controls
  too: while it is on, nobody can approve a control they asked for ([Controls](../findings/09-controls.md)). *(Changed in
  2.2.3)* Only a superuser can switch it off.
* *(New in 2.2.2)* **Notify before expiration** (section **Accepted risks**) also says how many days before its last day
  Yaqiz warns that a control ends. **Default expiration** is for accepted risks only: for a control, 90 days are
  suggested, and 180 days are the maximum.
* Section **SLA & grading** grades each asset A, B, C, D or F from its open findings. Each asset gets a score from 0
  to 100; **Grade thresholds (minimum score)** set the lowest score for A, B, C and D (90, 80, 70 and 60 by default),
  and scores below the D threshold are graded F. With **Only confirmed findings count towards grades**, only
  confirmed findings lower the score. *(Changed in 1.1.30)* 1.1.29 called this section **SLA & health** and showed the
  score in colored bands instead of the grade.
* **Notify on SLA breach** (section **SLA & grading**, off by default, *changed in 2.2.0*) sends an alert 14 days, 7
  days and 1 day before the SLA date of an open finding, and once more when the date has passed. The members of the
  finding's owner team get it directly; without an owner team, it goes to the people who chose the event under **My
  alerts**. The channels chosen under **Team alerts** get it in both cases. Other days can be set only through the API
  ([SLA alerts](03-slas-and-prioritization.md#sla-alerts)).
* **Background uploads from the UI** (section **Uploads**) makes **Run in background** start switched on for uploads
  started on the **Upload scan** page; it can still be switched off for one upload. It takes effect since 1.1.14;
  before, the setting was saved but not used. **Background uploads from the API** runs in the background the API calls
  to `/api/v3/upload/`, `/api/v3/upload/update/` and `/api/v3/upload/split/` that do not send `background_upload`
  (on the 1.x API: `/api/v2/import-scan/`, `/api/v2/reimport-scan/` and `/api/v2/import-scan/split/` without
  `background_import`). Reports larger than the **Background threshold** run in the background either way ([One asset
  or many assets](../import/02-one-or-many-assets.md#run-in-background-and-the-8-mb-limit)).
* **1.x API for scripts (/api/v2/)** (section **API**, *new in 2.0.0*) lets scripts written for Yaqiz 1.x keep
  calling `/api/v2/` with an API token. It is on for installations upgraded from 1.x and off for new installations.
  *(Changed in 2.0.3)* Only a superuser can turn it on. While it is off, these calls and `POST /api/v2/api-token-auth/`
  are refused with `410 Gone` and the code `legacy_api_off`; scripts use `/api/v3/` instead (its documentation is at
  `/api/v3/docs/`). The web app, `/api/v2/health/` and incoming webhooks (`/api/v2/hooks/…`) are never affected.
  **Settings › System status** shows how many script calls `/api/v2/` answered in the last 30 days and who called last
  ([System status and audit log](06-system-status-and-audit.md#system-status)): move those scripts to `/api/v3/`, then
  turn the switch off.
* **Minimum password length** (section **Users**) counts for new passwords. *(Changed in 2.2.5)* A new installation
  starts with 15 characters. An installation made with an earlier version keeps its number: 9, unless somebody changed
  it ([Local accounts](02-sign-in.md#local-accounts)).

*(Changed in 2.0.0)* Three settings that had no effect are gone from this page and from the API: **Remember false
positives** (false positive history), retroactive false positive history and **Asset grading** (the product grade
switch). Assets are graded as before.

![System settings, Notifications section](../user-guide/images/07-system-settings.png)

<img src="../images/settings-banners-report-logo.png" width="450" alt="The Banners section with the login banner, the report disclaimer, the report accent colour and the report logo">

### Who approves controls *(new in 2.2.3)*

One person who may approve is enough for a [control](../findings/09-controls.md), as long as they did not ask for it. When
you want more people to look at it, set it up in the section **Accepted risks**, as a superuser. (Everybody who may change
the settings can switch the first point on, but only a superuser can switch it off again.)

1. **The owner confirms controls first.** Before anybody approves a control, the owner of the finding confirms that it is
   really there: the person the finding is assigned to, or a member of its owner team.
2. **Who approves controls.** Click **Add approver**, enter a **Name** that the pages will show, such as **AppSec**, and
   choose teams, people, or both. Add the next one, for example **VAPT lead** with one person. One person of each has to
   approve. There can be up to five.
3. Click **Save settings**.

You can also use just one of the two, the confirmation or the approvers. Without both, one approval is enough, as before.

* The approvers also need the right to approve on the asset, for example with the role Maintainer. When somebody does not
  have it on any asset, a yellow box under the list names them after you save. When none of them has it on the asset
  of a control, the page of the control says so, and a superuser approves instead. *(Changed in 2.2.6)* The dialog
  **Add control** says so only when no superuser can approve it either.
* A superuser can approve instead of one of the approvers, or of all of them. So a control does not wait for ever when
  somebody is away.
* Requests that wait already follow the new settings as soon as you save, and the people who can decide now get an alert.
  Before you save, the page says how many requests there are. Controls that are approved already stay approved.
* Whoever manages the teams you choose decides who can approve. Changes of the teams and of the owners are in the audit
  log ([Audit log](06-system-status-and-audit.md#audit-log)).
* When you delete or deactivate the last person of an approver, or delete its team, the dialog warns you that nobody
  would be left for this approver. Then only a superuser can approve instead.
* Before you switch on **The owner confirms controls first**, check that your findings have an owner ([Vulnerability
  routing](10-vulnerability-routing.md)). When none of the findings of a request has one, a superuser confirms it. When
  only some have none, nobody is asked for these; the page of the request shows **No owner** beside them.

How a request then goes from person to person is described in [Approval in
steps](../findings/09-controls.md#approval-in-steps-new-in-223).

![The section Accepted risks of the system settings: The owner confirms controls first is on, and under Who approves
controls there are two approvers, AppSec with a team and VAPT lead with one
person](../images/settings-control-approvers.png)

## Optional features

**Settings › Optional features** turns optional modules on or off for everyone at once. Only superusers can change
them; others see "Only superusers can change optional features."

* **Footprint**, **Connected tools**, **Playbooks** and **Root cause correlation** (all on by default) show or hide
  **Scope › Footprint**, **Intake › Connected tools**, **Respond › Playbooks** and **Respond › Root causes**.

The page also lists the modules **Custom fields**, **Custom formats**, **Duplicate groups** and **Fix campaigns**.
*(Changed in 2.2.0)* **AI assistant**, a switch that had no effect, is no longer listed.

*(Changed in 2.0.0)* This page was called **Feature flags**. The features have the names the menu uses: **Triage
Engine**, **Locations**, **Upstream Connectors**, **Remediation Center** and **Dedupe Pools** are now **Playbooks**,
**Footprint**, **Connected tools**, **Fix campaigns** and **Duplicate groups**, and the others are in sentence case. A
name you changed yourself stays. **Risk Acceptance Approvals** is no longer listed: every accepted risk waits for an
approver ([Accepted risks](../findings/04-risk-acceptances.md)).

## Outbound connections

Yaqiz connects only to public addresses. Webhooks, Slack and Teams, issue trackers, connected tools, report-file
connectors and advisory feeds reach a server on your internal network (such as 10.x.x.x, 172.16.x.x–172.31.x.x or
192.168.x.x) only once a superuser allows it:

1. In **System settings**, section **Outbound connections**, enter one entry per line under **Allowed internal
   destinations**: a host name (`jira.example.com`), an IP address (`192.0.2.10`) or a network (`198.51.100.0/24`, no
   broader than /8). Every port of a listed host is allowed.
2. Click **Save settings**. The change is recorded in the audit log.

Loopback, link-local and cloud metadata addresses, and Yaqiz's own services, are always refused. A refused destination
says how to allow it. Entries in `.env` (`YQ_OUTBOUND_ALLOW`) are shown under **From the server configuration**. The
servers people sign in with (LDAP, OpenID Connect and SAML) are set in `.env` and need no entry here.

*(New in 1.1.23)* **Test connection** on a connected tool shows the same message before the tool is saved, so you can
allow the address first ([Test connection](../connectors/02-scanner-connectors.md#test-connection-new-in-1123)).

![The Outbound connections card](../user-guide/images/07-outbound-connections.png)

## Auto-enrichment

**Settings › Risk & matching › Auto-enrichment** (called **Finding enrichment** before 2.0.0) shows **CVEs tracked**,
**Known exploited (KEV)** and **Last enriched**. Under **Sources**, turn **EPSS lookup** and **CISA KEV lookup** on or
off, and set an internal mirror in **EPSS feed URL** or **KEV feed URL** if the server has no internet access (an empty
URL uses the public feed). *(New in 2.0.3)* A feed of more than 64 MB, or more than 256 MB unpacked, is refused.
Enrichment runs daily; superusers can click **Run enrichment now**. The data raises the priority of exploitable findings
and can cap SLA due dates.

## Advisory feeds and the watchlist

**Settings › Risk & matching › Advisory feeds** decides where the [Advisories](../findings/08-advisories.md) page gets
new CVEs, exploited vulnerabilities and vendor advisories. Changing it needs **Edit system settings**.

* **Feeds.** **CISA KEV**, **NVD** and the **GitHub Advisory Database** are built in and on. Four vendor RSS feeds
  start off: **CISA cybersecurity advisories**, **Microsoft Security Update Guide**, **Cisco PSIRT** and **Fortinet
  PSIRT**; turn on those you use with the **Enabled** switch. **Add RSS feed** adds any other RSS or Atom feed.
* **Polling.** Every enabled feed is polled every hour. **Last poll** shows the last success or error, and **Poll now**
  polls a feed at once. Click a feed to set its **Feed URL** (up to 1,000 characters), an optional API key or token for
  higher rate limits, and the **Minimum severity for watchlist alerts**. A stored key is kept when the box is left
  blank; *(new in 1.1.19)* tick **Clear the stored key** to remove it.
* **Watchlist.** List the products, vendors and keywords you run, for example `FortiOS` or `Windows Server 2016`, and
  click **Add term**. **Suggestions from your assets** proposes terms from asset tags and common libraries. Removing
  a term asks for confirmation.
* **Network.** The server must reach the feeds over HTTPS (`www.cisa.gov`, `services.nvd.nist.gov`, `api.github.com`
  and each RSS feed's host), or use internal mirrors.
* **NVD and the software inventory** *(new in 1.1.15)*. The NVD feed's refresh also keeps the affected versions of the
  CVEs it reads, and the online lookups of the software inventory use the NVD feed's address and API key. Without the
  NVD feed, or with it off, Yaqiz cannot look products up in NVD; servers without internet access load NVD feed files
  instead ([Software check](09-software-check.md)).

![Advisory feeds with the feeds, the watchlist and the Alerts card](../user-guide/images/07-advisory-feeds.png)

## Notification channels and webhooks

Notifications reach people in the bell, by email, in Slack or Teams, and as webhooks to your own systems.

1. **Channels.** In **System settings**, section **Notifications**, switch on **Email**, **Slack**, **Microsoft Teams**
   or **Webhooks** and fill in their addresses or URLs. *(New in 2.2.5)* Then send a test message to Slack or Teams under
   **Settings › System status** ([Send a test
   message](../connectors/04-notifications.md#send-a-test-message-new-in-225)).
2. **Routing.** Under **Settings › Notifications › Team alerts**, tick which events go to which channel
   ([System status and audit log](06-system-status-and-audit.md)).
3. **Webhooks.** Under **Settings › Notifications › Outbound webhooks**, click **New webhook** and enter a **Name**, the
   **URL** and, optionally, an **Auth header name** and **Auth header value** (write-only). Events arrive as JSON POST
   requests with an `X-Yaqiz-Event` header. *(New in 2.0.0)* **Payload format** decides the event names: **2.0** sends
   `assessment_added`, `scan_created`, `assessment_closed` and `assessment_upcoming`, **1.x** the names of Yaqiz 1.x
   (`engagement_added`, `test_added`, `close_engagement`, `upcoming_engagement`). New webhooks start with **2.0**;
   webhooks from before the upgrade keep **1.x** until you switch them. Use **Send test event** in the row menu. After
   delivery errors a webhook is deactivated for a while, and after repeated failures for good; fix the receiver and
   click **Activate**.

The routing and the events are described in [Notifications](../connectors/04-notifications.md).

## Lists & fields

**Settings › Lists & fields** (called **Data model** before 2.0.0) holds **Custom fields** (typed fields on assets,
findings or assessments), **Scanners** (needs **Manage scanners**), **Environments** (needs **Manage environments**),
**Asset attributes**, **Regulations** and **Comment types**. The others need **Edit system settings**. *(Changed in
1.1.29)* **Scanners** was called **Test types**, and **Comment types** was called **Note types**.

*(Since 1.1.19)* **Comment types** are offered as **Comment type** when someone adds a note to a finding. A type marked
**Single** allows one note of that type per finding. A type marked **Mandatory** asks for a note of that type before
someone closes a finding, marks it a false positive or puts it out of scope; uploads, connectors and playbooks are not
held back by it.

*(New in 1.1.16)* **Regulations** comes with 40 built-in regulations, among them the main cybersecurity and data
protection regulations of the United Arab Emirates, Saudi Arabia and Egypt, each with a jurisdiction, a short
description and, where there is one, a link to the regulator's page. Filter the list by **Jurisdiction** (a country
includes its emirates and free zones) and **Category**. The asset form groups the regulations by country. The upgrade
adds the new regulations without renaming or deleting yours; see
[Business context](../assets/06-business-context.md#regulations).

## Your first week

1. **Settings › System status**: fix every red and amber check, then send a test email. Check that the nightly backup
   ran and is not kept only on the server's own disk ([System status and audit log](06-system-status-and-audit.md)).
2. **Settings › License**: send the **Installation ID** to your vendor and install the license file you receive; until
   then Yaqiz is view only ([License](05-license.md)).
3. **Settings › System settings**: set the **Team name**; under **Notifications**, set up email and the Slack or Teams
   URLs; under **Users**, choose the **Default group**, decide on two-step verification and **Sign out after
   inactivity**; under **Banners**, add a **Login banner** if your policy needs one, and your **Report logo** *(new in
   2.2.0)*. Click **Save settings**. *(New in 2.2.5)* Then send a test message to Slack or Teams under **Settings › System
   status**.
4. **Settings › Roles** and **Settings › Groups**: create one group per team and decide its roles
   ([Users, groups and roles](01-users-groups-roles.md)). *(New in 1.1.28)* A team that is to own assets or
   vulnerabilities needs access to them itself, through its global role or a membership: its members' access does not
   count.
5. **Settings › Users**: create accounts, or let LDAP and single sign-on users create theirs at first sign-in; create a
   service user for each CI/CD pipeline ([API tokens](../automation/03-api-tokens.md)). *(New in 2.1.0)* With LDAP or
   single sign-on, let the groups of your directory fill the groups of Yaqiz under **Settings › SSO group mappings**
   ([Sign-in](02-sign-in.md#sso-group-mappings-new-in-210)).
6. Grant access where people work: on each organization or asset, open the **Members** tab and add users or groups,
   or select assets on **Scope › Assets › All** and choose **Give access…** *(changed in 1.1.28)*. Access is not
   ownership: the owners of an asset are chosen apart ([Owners and members](../assets/04-owners-and-members.md)).
7. **Settings › Risk & matching**: choose the default SLA configuration (**Service level agreements**) and risk model
   (**Risk models**), and check that **Auto-enrichment** loads EPSS and KEV data.
8. **Settings › Risk & matching › End of support (EOS/EOL)** *(new in 1.1.13)*: check the built-in entries and add your
   firmware and appliances ([End-of-support list](04-end-of-support-list.md)). **Vulnerability aging** *(new in
   1.1.14)*: choose where a finding's age starts and set the **Aged after** days of your policy
   ([Vulnerability aging methodology](08-vulnerability-aging.md)).
9. **Settings › Risk & matching › Advisory feeds**: turn on the vendor feeds you use, fill in the watchlist, and check
   **Last poll**. **Software check** *(new in 1.1.15)*: on a server without internet access, load the NVD feed files and
   switch **Look products up in NVD** off; decide whether software matches become findings
   ([Software check](09-software-check.md)). **Vulnerability routing** *(new in 1.1.24)*: check which category goes to
   the server owner, the database owner *(new in 1.1.28)*, the application owner or a team, and choose a team under
   **If nobody can take it** *(new in 1.1.28)* for what no owner can take; databases use the team called **Database
   team** unless you choose one ([Vulnerability routing](10-vulnerability-routing.md)). **Default owners** *(new in
   1.1.28)*: give your assets their owners by type, operating system, category, organization or tags
   ([Default owners](11-default-owners.md)); set the others on the asset page or with **Bulk edit**. Then check
   **Scope › Assets › Data quality** *(new in 1.1.28)* ([Data quality](../assets/09-data-quality.md)) and click
   **Apply** on the routing page.
10. **Settings › Notifications › Team alerts**: choose which events go to which channel. **Settings › Optional
    features**: switch the optional modules on or off.

## Related

* [Sign-in](02-sign-in.md)
* [System status and audit log](06-system-status-and-audit.md)
* [Notifications](../connectors/04-notifications.md)
* [Advisories](../findings/08-advisories.md)
* [Software check](09-software-check.md)
* [Vulnerability routing](10-vulnerability-routing.md)
* [Default owners](11-default-owners.md) *(new in 1.1.28)*
* [Data quality](../assets/09-data-quality.md) *(new in 1.1.28)*
* [Support guide](../support/README.md)
