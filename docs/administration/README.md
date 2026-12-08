# Administration

[Documentation](../README.md)

These pages are for the people who run a Yaqiz installation: who may sign in and what they may do, how deadlines and
priorities are computed, which operating systems count as end of life, how the age of a vulnerability is counted, how
the software inventory is checked against NVD, who owns a new vulnerability *(new in 1.1.24)*, the license, the health
of the installation and the system-wide settings. Most pages are under **Settings** in the sidebar, which appears
only for superusers and for users who hold at least one configuration permission. Server tasks such as TLS, the mail
server, backups and upgrades are done on the server: see the [support guide](../support/README.md) for the server
commands. Written for Yaqiz 1.1.16; what is new in this release is marked *(new in 1.1.16)*.

| Page | What it covers |
|---|---|
| [Users, groups and roles](01-users-groups-roles.md) | Roles, permissions, the short menu, users, service users, groups |
| [Sign-in](02-sign-in.md) | Local accounts, two-step verification, LDAP, single sign-on, sign-out, sign-in protection |
| [SLAs and prioritization](03-slas-and-prioritization.md) | SLA configurations, prioritization engines, policies |
| [End-of-support list](04-end-of-support-list.md) | *(New in 1.1.13)* Operating systems and their support dates |
| [License](05-license.md) | The Installation ID, installing and renewing the license, view only without a license, the server clock, usage |
| [System status and audit log](06-system-status-and-audit.md) | Health checks, test email, audit log, admin alerts |
| [System settings](07-system-settings.md) | Settings, feature flags, connections, feeds, webhooks, regulations of the UAE, Saudi Arabia and Egypt *(new in 1.1.16)*, your first week |
| [Vulnerability aging methodology](08-vulnerability-aging.md) | *(New in 1.1.14)* Where age starts, risk-accepted findings, age ranges, aged after |
| [Software Check](09-software-check.md) | *(New in 1.1.15)* Findings from software, NVD lookups, NVD feed files for servers without internet access, also those loaded with the command *(new in 1.1.16)* |
| [Vulnerability routing](10-vulnerability-routing.md) | *(New in 1.1.24)* Who owns a new vulnerability by its category: the server owner, the application owner or a team; the Database team, Apply, owners set by hand |

Setting up a new installation? Start with [Your first week](07-system-settings.md#your-first-week).

New in 1.1.16: NVD feed files loaded with `manage.py import_nvd_files` are listed in **Settings › Risk & Matching ›
Software Check** with **By** **Command line**, and counted in **NVD feed files loaded**. Versions ending in "v", such as
OpenSSL 1.1.1v, are compared correctly ([Software Check](09-software-check.md#versions-ending-in-v)). **Settings › Data
Model › Regulations** has 40 built-in regulations with a jurisdiction, and filters by **Jurisdiction** and
**Category** ([System settings](07-system-settings.md#data-model)).

## Related sections

* Server commands, filter keys, API and database queries: [Support guide](../support/README.md)
* Organizations, assets and memberships: [Owners and members](../assets/04-owners-and-members.md)
* The server owner and application owner of assets *(new in 1.1.24)*: [Server owner and Application
  owner](../assets/04-owners-and-members.md#server-owner-and-application-owner-new-in-1124)
* Operating systems of assets: [Operating system and end of life](../assets/05-operating-system-and-end-of-life.md)
* Where ages are shown: [Vulnerability aging](../reports/07-vulnerability-aging.md)
* The software inventory that the Software Check matches:
  [Software inventory and CVE matching](../assets/07-software-inventory.md)
* Tokens and service users for scripts: [API tokens](../automation/03-api-tokens.md)
* Slack, Teams, email and issue trackers: [Notifications](../connectors/04-notifications.md)
