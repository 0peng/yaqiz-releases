# Administration

[Documentation](../README.md)

These pages are for the people who run a Yaqiz installation: who may sign in and what they may do, how deadlines and
priorities are computed, which operating systems count as end of life, how the age of a vulnerability is counted, how
the software inventory is checked against NVD, who owns a new vulnerability *(new in 1.1.24)*, which owners assets get
by default *(new in 1.1.28)*, the license, the health of the installation and the system-wide settings. Most pages are
under **Settings** in the sidebar, which appears only for superusers and for users who hold at least one configuration
permission. Server tasks such as TLS, the mail server, backups and upgrades are done on the server: see the [support
guide](../support/README.md) for the server commands. Written for Yaqiz 2.2.5; what each release added is marked with
its version, such as *(new in 1.1.24)*.

| Page | What it covers |
|---|---|
| [Users, groups and roles](01-users-groups-roles.md) | Roles (**Viewer**, **Uploader** and **Analyst**, *renamed in 2.0.0*), permissions, people see only what their roles allow *(new in 1.1.21)*, the short menu and a read-only view for executives *(new in 1.1.21)*, users (a person needs a name, an email address and a password, *changed in 1.1.21*; **Unlock** of a locked account, *new in 2.0.0*), service users, groups, also as server or application owner *(new in 1.1.24)* and filled by your directory *(new in 2.1.0)*, who may ask for and approve controls *(new in 2.2.2)* |
| [Sign-in](02-sign-in.md) | The sign-in page *(changed in 1.1.26)*, local accounts, the length of a password *(changed in 2.2.5)*, two-step verification, LDAP, single sign-on with OpenID Connect and SAML 2.0 (SAML *new in 2.1.0*, on a standard installation from 2.2.1 on), SSO group mappings *(new in 2.1.0)*, sign-out, sign-in protection (**Unlock** on the user's page, *new in 2.0.0*), who can relax these settings *(changed in 2.0.3)* |
| [SLAs and prioritization](03-slas-and-prioritization.md) | SLA configurations, SLA alerts *(changed in 2.2.0)*, risk models (called prioritization engines before 1.1.29), reachability and why a finding has its priority *(new in 2.2.0)*, what a control changes in the score *(new in 2.2.2)*, fix guidance (called mitigation policies before 2.0.0) |
| [End-of-support list](04-end-of-support-list.md) | *(New in 1.1.13)* Operating systems and their support dates (Debian 11, Amazon Linux 2 and Oracle Linux 7 *new in 2.2.5*), who owns an end-of-life finding *(1.1.24)* |
| [License](05-license.md) | The Installation ID and one license per installation *(new in 1.1.21)*, a license must name this installation *(changed in 1.1.25)*, installing and renewing the license, view only without a valid license *(changed in 1.1.21)*, also no token for a script *(changed in 1.1.26)*, messages about the installation *(new in 2.0.4)*, the server clock *(new in 1.1.21)*, limits, tamper resistance *(new in 1.1.22)*, usage |
| [System status and audit log](06-system-status-and-audit.md) | Health checks (the license check also covers the server clock, *1.1.21*, and a license that names no installation, *1.1.25*; the sign-in check the SAML settings, *2.2.1*; Slack and Teams, and the certificates of your own authorities, *2.2.5*), test email, test message *(new in 2.2.5)*, addresses for a monitoring system *(new in 2.2.0)*, audit log (also changes to the Statistics menu, *1.1.18*, and to vulnerability routing, *1.1.24*, controls, *2.2.2*, and the members of groups, *2.2.3*), admin alerts, the 1.x API for scripts *(new in 2.0.0)* |
| [System settings](07-system-settings.md) | Settings (the **Team name** in the sidebar and in reports, and the **Landing page** after sign-in, *1.1.19*; **Calendar** and **Bundles** that take effect, *changed in 1.1.26*; the **API** section, *new in 2.0.0*; your logo and color on reports, *new in 2.2.0*; SLA alerts in steps, *changed in 2.2.0*; **Block self-approval** also for controls, *new in 2.2.2*; who confirms and approves controls, *new in 2.2.3*), optional features, connections (**Test connection** of connected tools, *1.1.23*), feeds (**Clear the stored key**, *new in 1.1.19*), webhooks (**Payload format**, *new in 2.0.0*), comment types (*1.1.19*), regulations of the UAE, Saudi Arabia and Egypt *(new in 1.1.16)*, your first week (also vulnerability routing, *1.1.24*) |
| [Vulnerability aging methodology](08-vulnerability-aging.md) | *(New in 1.1.14)* Where age starts, risk-accepted findings, age ranges, aged after |
| [Software check](09-software-check.md) | *(New in 1.1.15)* Findings from software, NVD lookups, NVD feed files for servers without internet access, also those loaded with the command *(new in 1.1.16)* |
| [Vulnerability routing](10-vulnerability-routing.md) | *(New in 1.1.24)* Who owns a new vulnerability by its category: the server, database or application owner, or a team, with an **If nobody can take it** team; Apply, owners set by hand, how a vulnerability got its owner |
| [Default owners](11-default-owners.md) | *(New in 1.1.28)* Rules that give assets their server, database, application and business owners by organization, asset type, category, operating system and tags; what they never change, when they run, assets a rule could not serve |

Setting up a new installation? Start with [Your first week](07-system-settings.md#your-first-week).

New in 2.2.5: **System status** says when messages to Slack or Teams do not arrive, names certificates of your own
authorities that a later version of Yaqiz will refuse, and sends a test message ([System status and audit
log](06-system-status-and-audit.md#system-status)). A new installation asks for passwords of 15 characters ([Local
accounts](02-sign-in.md#local-accounts)). The end-of-support list has three more systems, so their servers get an
end-of-life finding within a day after the upgrade ([End-of-support list](04-end-of-support-list.md#built-in-entries)).
What to do after the upgrade is in [Upgrading to 2.2.5](../upgrade-notes.md#upgrading-to-225).

New in 2.2.4: people who may see only some of the organizations find only the teams of these organizations, and **System
status** says whether the connection to your own database server is encrypted ([Upgrading to
2.2.4](../upgrade-notes.md#upgrading-to-224)).

New in 2.2.3: you can say who decides about controls: the owner of the finding confirms a control first, then one person of
each approver you choose approves it, for example AppSec and the VAPT lead ([Who approves
controls](07-system-settings.md#who-approves-controls-new-in-223)). Only a superuser can choose the approvers, or switch off the
confirmation or **Block self-approval**, and the audit log also shows who joined or left a group.

New in 2.2.2: a control, such as a web application firewall in front of an asset, lowers the risk score of the findings
it protects until an end date, after a second person has approved it
([What a control changes](03-slas-and-prioritization.md#controls-new-in-222)). There is nothing to set up: controls use
the permissions of accepted risks, **Block self-approval** and **Notify before expiration**, and the audit log records
them.

New in 2.2.1: SAML single sign-on works on a standard installation, and **Settings › System status** says what is wrong
with its settings ([Sign-in](02-sign-in.md#single-sign-on-saml-20)). Generated reports stay until somebody deletes them;
a limit can be set on the server ([System settings](07-system-settings.md#system-settings)).

New in 2.2.0: **Settings › System settings** puts your logo and an accent color on reports ([System
settings](07-system-settings.md#system-settings)), and **Notify on SLA breach** sends its alerts in steps before the SLA
date ([SLA alerts](03-slas-and-prioritization.md#sla-alerts)). A monitoring system can ask Yaqiz whether it runs
([System status and audit log](06-system-status-and-audit.md#addresses-for-a-monitoring-system-new-in-220)), and the log
of the application can be written as JSON or sent to a syslog server ([Server
commands](../support/01-server-commands.md#4-services-logs-and-resources-docker-compose)). The optional feature **AI
assistant**, which had no effect, is gone.

New in 2.1.0: SAML 2.0 single sign-on (use 2.2.1 or later for it), and the page **Settings › SSO group mappings**, which
puts the members of a group of your directory or identity provider into a Yaqiz group at each sign-in, and takes them
out again ([SSO group mappings](02-sign-in.md#sso-group-mappings-new-in-210)).

New in 2.0.4: **Settings › License** says so when Yaqiz cannot check its license, and warns when the Installation ID has
changed ([The License page](05-license.md#the-license-page)).

New in 2.0.3: only a superuser can relax the settings that protect sign-in ([Who can relax these
settings](02-sign-in.md#who-can-relax-these-settings-changed-in-203)), and people who change their own password need a
new API token ([Local accounts](02-sign-in.md#local-accounts)).

New in 2.0.0: the menu has new names, such as **Settings › Optional features** (was **Feature flags**) and **Settings ›
Lists & fields** (was **Data model**). The built-in roles Reader, API_Importer and Writer are now **Viewer**,
**Uploader** and **Analyst** ([Users, groups and roles](01-users-groups-roles.md)), and **Unlock** on a user's page lifts
the lock of an account marked **Locked** ([Sign-in protection](02-sign-in.md#sign-in-protection)). The new section
**API** of **Settings › System settings** turns the 1.x API for scripts (`/api/v2/`) on or off
([System settings](07-system-settings.md)).

New in 1.1.30: under **Settings › System settings**, the section **SLA & grading** is back, with **Asset grading**
(grades A–F) and **Grade thresholds (minimum score)**, and the first duplicate setting reads **Deduplicate findings**
again ([System settings](07-system-settings.md)). More page titles and breadcrumbs use sentence case, such as **End
of support (EOS/EOL)**, **Service level agreements**, **Vulnerability aging** and **Dedupe pools**.

New in 1.1.29: the pages use Yaqiz's own words. **Prioritization engines** are now **Risk models**, **Test types**
are **Scanners**, **Note types** are **Comment types**, and the switch **Finding groups** is **Bundles**. Under
**Settings › System settings**, the duplicate settings read **Prune old duplicates**, **Keep at most** and **Remember
false positives** (1.1.29 also renamed **Deduplicate findings** and the section **SLA & grading**; 1.1.30 brought both
names back) ([System settings](07-system-settings.md)). **Settings › Roles** names the objects **Assessments**,
**Scans** and **Bundles** ([Users, groups and roles](01-users-groups-roles.md)). Menus and page titles are in sentence
case, such as **Risk & matching** and **Audit logs**, and the old browser addresses, such as `/settings/engines`, open
the new pages.

New in 1.1.26: **Calendar** and **Finding groups** (now **Bundles**) under **Settings › System settings** take effect.
While one is off, its page is not in anyone's menu or search and says that it is turned off; with **Bundles** off, no
bundle is made, renamed or deleted, and the bundles made before are kept ([System settings](07-system-settings.md)).
While Yaqiz is view only, a script that asks for an API token with a user name and password is refused too ([View
only](05-license.md#view-only)).

New in 1.1.25: a license works only on the installation it names. **Settings › License** refuses a license that names
no installation, and Yaqiz is view only while such a license is installed; the upgrade to 1.1.25 checks this before it
changes anything ([One license, one installation](05-license.md#one-license-one-installation-new-in-1121)).

New in 1.1.16: NVD feed files loaded with `manage.py import_nvd_files` are listed in **Settings › Risk & matching ›
Software check** with **By** **Command line**, and counted in **NVD feed files loaded**. Versions ending in "v", such as
OpenSSL 1.1.1v, are compared correctly ([Software check](09-software-check.md#versions-ending-in-v)). **Settings › Lists
& fields › Regulations** has 40 built-in regulations with a jurisdiction, and filters by **Jurisdiction** and
**Category** ([System settings](07-system-settings.md#lists--fields)).

## Related sections

* Server commands, filter keys, API and database queries: [Support guide](../support/README.md)
* Organizations, assets and memberships: [Owners and members](../assets/04-owners-and-members.md)
* The server owner and application owner of assets *(new in 1.1.24)*: [The four owners of an
  asset](../assets/04-owners-and-members.md#the-four-owners-of-an-asset)
* Operating systems of assets: [Operating system and end of life](../assets/05-operating-system-and-end-of-life.md)
* Where ages are shown: [Vulnerability aging](../reports/07-vulnerability-aging.md)
* The software inventory that the Software check matches:
  [Software inventory and CVE matching](../assets/07-software-inventory.md)
* Tokens and service users for scripts: [API tokens](../automation/03-api-tokens.md)
* Slack, Teams, email and issue trackers: [Notifications](../connectors/04-notifications.md)
