# System status and audit log

[Documentation](../README.md) › [Administration](README.md)

Two pages tell administrators how the installation is doing and who did what. **System status** checks that Yaqiz is
configured and healthy; the **audit log** records changes and sign-ins. This page explains both, how to send a test
email or, *new in 2.2.5*, a test message to Slack or Teams, the addresses a monitoring system can ask *(new in 2.2.0)*,
and the alerts and notifications that reach administrators. Fixes on the server are described in the [support
guide](../support/README.md); routing notifications to Slack, Teams and email in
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
| **Background jobs** | The worker and scheduler run; without them background uploads, reports *(2.2.0)*, playbooks, emails and syncs stop |
| **Database** | The database is reachable, its version and size. *(New in 2.2.4)* With your own database server also what the connection really does: a warning when it is not encrypted, a hint when the server's certificate is not checked. *(New in 2.2.5)* Says so when your own server runs PostgreSQL 14 (amber) or 15 (grey): a version of Yaqiz planned for autumn 2027 needs 16 or newer |
| **Disk space** | Free space on the data disk: amber below 15% or 10 GB, red below 5% or 2 GB |
| **Backups** | The last backup, its encryption and location, and the copy to another server |
| **Stored credentials** | Tracker tokens, webhook secrets and similar are encrypted and readable |
| **Email** | A mail server is configured and the last playbook email did not fail |
| **Slack and Microsoft Teams** *(new in 2.2.5)* | Messages that do not arrive: an old address of Teams, no address at all, or a last message that was refused; grey when a channel is switched on but no event is chosen |
| **TLS certificate** | Validity, expiry within 30 days, host name match, self-signed |
| **Your own certificate authorities** *(new in 2.2.5)* | The certificates in `deploy/ca/` and in your connectors: which one has expired, cannot be read, is not in use before a restart, or will be refused by a later version of Yaqiz |
| **License** | Valid, in trial, expiring, in grace or expired; a license for another installation; a server clock behind the latest date seen *(1.1.21)*; a license that names no installation *(1.1.25)*; a license that cannot be verified, or an Installation ID that has changed *(2.0.4)*. The fix names the Installation ID |
| **Vulnerability feeds (EPSS, KEV)** | When the feeds last loaded; amber after 3 days without an update |
| **Owners and routing** *(new in 1.1.28)* | Assets that have waited more than an hour for their owners and vulnerability routing |
| **Sign-in** | The active sign-in methods; incomplete LDAP or single sign-on settings; what is wrong with the SAML settings *(2.2.1)*; administrators without MFA; *(new in 2.2.5)* a recommendation when new passwords may have fewer than 15 characters and two-step verification is not required for everybody |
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
System settings**, section **API** ([System settings](07-system-settings.md#system-settings)); *(changed in 2.0.3)*
turning it on needs a superuser.

**Sign-in with SAML** *(new in 2.2.1)*. While SAML single sign-on is on, the **Sign-in** check also reads the metadata
of your identity provider. It is red, and names the setting to correct, when the metadata is missing, cannot be
downloaded or is not valid, when a file cannot be read, or when the site is not on HTTPS. If the provider's address
stops answering, people can still sign in with the metadata read before, for up to a day; the check says so
([Single sign-on (SAML 2.0)](02-sign-in.md#single-sign-on-saml-20)).

**Slack and Microsoft Teams** *(new in 2.2.5)*. Nobody notices a message that does not arrive, so this check looks for
it. It is there when Slack or Teams is set up, for team alerts or in a playbook. It is amber when Yaqiz still has an
address that Microsoft switched off in May 2026 ([Microsoft
Teams](../connectors/04-notifications.md#microsoft-teams-changed-in-225)), when team alerts or a playbook have no
address to send to, and when the last message was refused, whether it came from a team alert, a playbook or a test. It
is grey when a channel is switched on but nothing is sent, because no event is chosen under **Settings › Notifications ›
Team alerts**. An old address and a refused test make it amber only when something uses the address: an event is chosen
for the channel, or a playbook sends to it. The card **Send a test message** always shows how the test ended. Teams only
says that it has taken a message: when the flow in Teams fails after that, only the history of the flow shows it. The
check looks at the messages of the last 30 days and at playbooks that are enabled and **Live**, and names a playbook
only to people who may open it.

**Your own certificate authorities** *(new in 2.2.5)*. This check is there when you gave Yaqiz certificates of your own
authorities, in `deploy/ca/` or in a connector that is enabled. It names each one that has expired, that Yaqiz cannot
read, or that is not in use yet, because Yaqiz reads the folder only when it starts. It also names those that a later
version will refuse, with the reason: in spring 2027, Yaqiz moves to a newer version of Python, which checks
certificates more strictly. Until then, everything works as before. What such a certificate needs, and how to look at
the certificates of your servers, is in [Certificates of your own
authorities](../support/05-troubleshooting.md#certificates-of-your-own-authorities-new-in-225).

![System status with two warnings listed first: Slack and Microsoft Teams with an old address, and Your own certificate
authorities with a certificate that a later version of Yaqiz will refuse](../user-guide/images/07-system-status.png)

**Send a test email.** In the **Send a test email** card, enter a **Recipient** (your own address by default) and click
**Send test email**. The card shows what the mail server answered: accepted, or the reason it refused. This is the
same path as notifications and the email action of playbooks. The button is off while email is not configured.

**Send a test message** *(new in 2.2.5)*. This card is there when an address for Slack or Teams is stored. Click **Send
to Slack** or **Send to Microsoft Teams**: the card shows what came back ([Send a test
message](../connectors/04-notifications.md#send-a-test-message-new-in-225)). Up to 10 tests can be sent per hour, emails
and messages together.

## Addresses for a monitoring system *(new in 2.2.0)*

A monitoring system, a load balancer or a container platform can ask Yaqiz whether it runs. These addresses answer
without signing in. Ask under a name that people use for Yaqiz: under a name or IP address that is not in
`YQ_ALLOWED_HOSTS`, the answer is `400` ([Troubleshooting](../support/05-troubleshooting.md#the-site-and-signing-in)).

| Address | Answer |
|---|---|
| `/api/v3/liveness/` | `200` while the application runs. It looks at nothing else, so a database that is away for a moment does not matter |
| `/api/v3/readiness/` | `200` when the application can work: it reaches the database and the queue of the background jobs. Otherwise `503`. Under `checks`, the answer says which of the two failed; `worker` says when the background worker last reported, for information only |
| `/api/v3/health/` | `200` while the application reaches its database. This older address stays as it is |

They say nothing about backups, disk space, email or the certificate. For these, open System status, or run its checks
on the server with `docker compose exec api python manage.py system_status --strict`: the command ends with exit status
1 when a check is red ([Server
commands](../support/01-server-commands.md#3-management-commands-inside-the-api-container)).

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
owner ([Vulnerability routing](10-vulnerability-routing.md)). *(Changed in 2.0.3)* An API token that ends because its
owner changed their password is recorded as revoked. *(New in 2.2.1)* SAML sign-ins are recorded too; why one did not
complete is in the log of the `api` service ([Single sign-on (SAML 2.0)](02-sign-in.md#single-sign-on-saml-20)).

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

*(New in 2.2.2)* It records the controls of assets (type `control`) and what happened to them: who asked for a control,
who approved, rejected or ended it, and when it expired (type `control request`; the entry opens its page). A change of
the **Vulnerability IDs** of a finding is recorded with the finding ([Controls](../findings/09-controls.md)).

*(New in 2.2.3)* When a control is approved in steps, each confirmation and approval has an entry of its own, which says
for whom it counts. A change of the approvers is recorded with the system settings, for example "AppSec: AppSec Team". The
log also shows who was added to a group or removed from it, changes of the **SSO group mappings**, and when somebody set
the password of another person.

Owners changed on an asset's page, with **Bulk edit** or a bulk change are recorded as changes of the asset. For
long-term retention or reporting, read the log through the API ([API queries](../support/03-api-queries.md)). The
technical log of the application is another one: *(new in 2.2.0)* it can be written as JSON and sent to a syslog server
([Server commands](../support/01-server-commands.md#4-services-logs-and-resources-docker-compose)).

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
* [Certificates of your own
  authorities](../support/05-troubleshooting.md#certificates-of-your-own-authorities-new-in-225)
* [Support guide](../support/README.md): server commands and troubleshooting
* [Notifications](../connectors/04-notifications.md)
