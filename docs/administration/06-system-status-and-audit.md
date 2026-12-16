# System status and audit log

[Documentation](../README.md) › [Administration](README.md)

Two pages tell administrators how the installation is doing and who did what. **System status** checks that Yaqiz is
configured and healthy; the **audit log** records every change and sign-in. This page explains both, how to send a test
email, and the alerts and notifications that reach administrators. Fixes on the server are described in the
[support guide](../support/README.md); routing notifications to Slack, Teams and email in
[Notifications](../connectors/04-notifications.md).

## System status

**Settings › System status** answers one question: is this installation configured and healthy? Superusers and holders
of **Edit system settings** can open it.

Each check shows a green (**OK**), grey (**Information**), amber (**Warning**) or red (**Problem**) icon, a one-line
summary and, for warnings and problems, **How to fix**. A line at the top counts the problems and warnings, and the
checks follow in that order: problems, warnings, information, then those that are OK. Click **Check again** after a
fix.

| Check | What it tells you |
|---|---|
| **Background jobs** | The worker and scheduler run; without them background uploads, playbooks, emails and syncs stop |
| **Database** | The database is reachable, its version and size |
| **Disk space** | Free space on the data disk: amber below 15% or 10 GB, red below 5% or 2 GB |
| **Backups** | The last backup, its encryption and location, and the copy to another server |
| **Stored credentials** | Tracker tokens, webhook secrets and similar are encrypted and readable |
| **Email** | A mail server is configured and the last playbook email did not fail |
| **TLS certificate** | Validity, expiry within 30 days, host name match, self-signed |
| **License** | Valid, in trial, expiring, in grace or expired; a license for another installation; a server clock behind the latest date seen *(1.1.21)*; a license that names no installation *(1.1.25)*. The fix names the Installation ID |
| **Vulnerability feeds (EPSS, KEV)** | When the feeds last loaded; amber after 3 days without an update |
| **Owners and routing** *(new in 1.1.28)* | Assets that have waited more than an hour for their owners and vulnerability routing |
| **Sign-in** | The active sign-in methods; incomplete LDAP or single sign-on settings; administrators without MFA |
| **Site address and administrator email** | Links in emails work, and superusers have a real email address |
| **1.x API for scripts** *(new in 2.0.0)* | Whether scripts may still use `/api/v2/`, how many script calls it answered (or refused) in the last 30 days, and who called last |
| **Time zone and clock** | The server time zone and time |

Backups are amber when none is recorded, after 36 hours without one or when the copy to another server failed, and red
after 7 days. They are grey when they are kept only on the server's own disk, where one disk failure takes them with
the data. On the server, `./deploy/status.sh` shows the same checks with the services and the errors of the last 30
minutes. *(Changed in 2.0.0)* Under "Errors in the last 30 minutes" it lists only real errors: lines logged at the
ERROR or CRITICAL level and Python tracebacks, or "none". A new installation no longer shows migration names there.

**Owners and routing** *(new in 1.1.28)*. After a change that can give an asset other owners (a new asset, an upload,
an edit, a change of access), Yaqiz applies the [default owner rules](11-default-owners.md) to the asset and routes
its vulnerabilities ([Vulnerability routing](10-vulnerability-routing.md)); for large changes this runs in the
background. The check is amber when assets have waited more than an hour for it: "12 assets have waited more than an
hour for their owners and vulnerability routing." The usual cause is a stopped background worker: check **Background
jobs** and start it again. The nightly ownership check, which runs after the end-of-life check, takes these assets up.
When nothing waits, the check reads "Owners and vulnerability routing are up to date." **Scope › Assets › Data
quality** shows what the owners look like ([Data quality](../assets/09-data-quality.md)).

**1.x API for scripts** *(new in 2.0.0)*. Scripts written for Yaqiz 1.x call `/api/v2/` with an API token; the web app
uses `/api/v3/`. While the 1.x API is on, the check is grey and counts the script calls of the last 30 days and the
last caller: "The 1.x API is on: 12 script calls in the last 30 days, last by ci-bot on 12 Dec. Move these scripts to
/api/v3/, then turn it off." With no calls, it says you can turn it off. Once it is off, the check is green, or amber
when it refused script calls in the last 30 days (it names the last caller). Turn it off or on under **Settings ›
System settings**, section **API** ([System settings](07-system-settings.md#system-settings)).

![System status with two warnings listed first](../user-guide/images/07-system-status.png)

**Send a test email.** In the **Send a test email** card, enter a **Recipient** (your own address by default) and click
**Send test email**. The card shows what the mail server answered: accepted, or the reason it refused. This is the
same path as notifications and the email action of playbooks. The button is off while email is not configured; up to 10
test emails can be sent per hour.

## The admin banner

When a check is amber or red, superusers and holders of **Edit system settings** see a colored bar on every other page:
"This installation needs attention: …", red for problems and amber for warnings. Click **View system status**, or
**Dismiss** to hide it for the session until the counts change.

## Audit log

**Settings › Audit logs** (page **Audit log**) records who changed what, and when. Entries cannot be changed or
deleted. Opening the page needs **View audit logs** (`config.audit`).

1. Search with **Search object, actor…**, or filter by **Action** (**Create**, **Update**, **Delete**, **Login**,
   **Logout**, **Action**), **Type** (the kind of object) and **Actor**.
2. Read the columns: **When**, **Actor**, **Action**, **Object type**, **Object**, **Changes** and **IP address**.
3. Click an entry to see each changed field with its value **Before** and **After**.

Among others, the log records sign-ins and failed sign-ins, sign-in locks and *(new in 2.0.0)* each **Unlock**,
resets of two-step verification, the creation, replacement and revocation of API tokens (with the token's first
characters only), changes to roles, users and system settings, and the outbound connections a superuser allowed.
*(New in 1.1.18)* It records the changes to the Statistics menu: pages added, changed, removed or restored ([Changing
the Statistics menu](../reports/02-insights.md#changing-the-statistics-menu)). *(New in 1.1.21)* It records the license
clock reset requests and resets made on the server ([The server clock](05-license.md#the-server-clock-new-in-1121)),
with the actor "command line". *(New in 1.1.24)* It also records each change of the vulnerability routes and each **Apply**,
with the number of vulnerabilities that got a new owner and, *(changed in 1.1.28)*, the number that lost their routed
owner ([Vulnerability routing](10-vulnerability-routing.md)).

*(New in 1.1.28)* It also records:

* who created, changed, deleted or restored a dashboard (type `dashboardlayout`). Deleting and restoring a built-in
  dashboard show as a change of its `removed` field ([Dashboards](../reports/03-dashboards.md));
* the default owner rules (type `ownerrule`): each rule created, changed or deleted, a new order ("Default owner rules
  reordered"), a rule turned off because its organizations or its owners were deleted, and each run that changed
  owners ("Default owner rules applied: 5 owners changed on 4 assets, 9 vulnerabilities re-routed")
  ([Default owners](11-default-owners.md));
* the owner check after someone lost access, as one entry such as "Owners checked after deactivation: 12
  vulnerabilities lost their owner, 12 re-routed" (with a handover, it also says how many were handed over and to
  whom), and one entry for each vulnerability and each asset owner a handover changed ([When someone loses
  access](01-users-groups-roles.md#when-someone-loses-access-new-in-1128));
* the business owners a connector set or released ("Business owners set by connector …"), and the vulnerabilities
  that **Give them an owner** on **Scope › Assets › Data quality** gave an owner.

Owners changed on an asset's page, with **Bulk edit** or a bulk change are recorded as changes of the asset. For
long-term retention or reporting, read the log through the API ([API queries](../support/03-api-queries.md)).

## Alerts and notifications for administrators

Some events reach administrators without any setup:

* **An account locked by password guessing.** When 50 failed sign-ins from several addresses lock an account, every
  superuser gets an in-app alert. *(Changed in 2.0.0)* It leads to the user's page, where **Unlock** lifts the lock; it
  also names the command that does the same on the server ([Sign-in](02-sign-in.md#sign-in-protection)).
* **The license.** Superusers see a banner while the license is in trial, expiring or in its grace period. Without a
  valid license every user sees a red banner: Yaqiz is view only ([License](05-license.md)).
* **The admin banner** of System status, above.

Others are notification events that you route under **Settings › Notifications › Team alerts** (needs **Manage team
alerts**): for each event, tick the channels **Email**, **Slack**, **Teams** or **Webhooks**, then click
**Save**. The **Channel status** line at the top shows which channels are enabled. Events useful to
administrators include **Connector failure**, **Playbook run failed**, **Scan uploaded with no findings** and
**Report generated**. The channels themselves are set up in **Settings › System settings**, section **Notifications**
([System settings](07-system-settings.md)). Each person chooses their own alerts under **Settings › Notifications ›
My alerts**.

*(New in 1.1.28)* **Asset added** is now sent when a connector run or an upload creates assets: one notification per
asset for up to 10, otherwise one per organization ("N assets added to …"). Assets created with **New asset**, through
the assets API or by a bulk change are not announced. Routing for **Asset added** saved before 1.1.28 starts sending;
check yours after the upgrade ([Notifications](../connectors/04-notifications.md)).

## Related

* [System settings](07-system-settings.md)
* [License](05-license.md)
* [Sign-in](02-sign-in.md)
* [Support guide](../support/README.md): server commands and troubleshooting
* [Notifications](../connectors/04-notifications.md)
