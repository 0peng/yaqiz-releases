# 7. Administration

This chapter is for administrators. It starts with what to set up in the first week, then describes each page under
**Settings**, **Risk & matching**, **Data model**, **Notifications** and **Audit logs**. Server tasks such as TLS, the
mail server (SMTP), the LDAP server, backups and upgrades are covered in the installation guide
(`docs/on-prem-installation.md` in the release package); [Command-line help](#command-line-help) shows where to find
the commands for operating the server.

In this chapter:

* [Your first week](#your-first-week)
* [Users, groups and roles](#users-groups-and-roles)
* [Sign-in methods](#sign-in-methods)
* [System settings](#system-settings)
* [Outbound connections](#outbound-connections)
* [Feature flags](#feature-flags)
* [License](#license)
* [System status](#system-status)
* [Risk & matching](#risk--matching)
* [Advisory feeds](#advisory-feeds)
* [Data model](#data-model)
* [Notifications](#notifications)
* [Audit logs](#audit-logs)
* [Command-line help](#command-line-help)

The **Settings** part of the menu appears only for superusers and for users who hold at least one configuration
permission. Users who may configure assets (`asset.configure`) but hold no configuration permission see only
**Settings › Risk & matching › Dedupe pools**.

## Your first week

1. **Settings › System status**: fix every red and amber check, then send a test email. Under **Backups**, check that
   the nightly backup ran and that it is not kept only on the server's own disk.
2. **Settings › License**: send the **Installation ID** to your vendor and install the license file you receive
   (superusers only). Until then Yaqiz is view only.
3. **Settings › System settings**: set the **Team name** and, if people should not start on Home, the **Landing
   page**; under **Notifications** turn on **Email** and set the recipients and the Slack or Teams URLs; under
   **Users** choose the **Default group**, decide on **Require two-step verification** and set **Sign out after
   inactivity** (30 minutes by default); add a **Login banner** if your policy needs one. Click **Save settings**.
4. **Settings › Roles** and **Settings › Groups**: create one group per team and decide which roles they get.
5. **Settings › Users**: create accounts, or let LDAP and single sign-on users create theirs at first sign-in. Create a
   service user for each CI/CD pipeline.
6. Grant access where people work: on an organization or asset, open the **Members** tab and add users or groups.
7. **Settings › Risk & matching**: choose the default configuration under **Service level agreements** and the
   default risk model under **Risk models**, and check that **Finding enrichment** loads EPSS and KEV data. *(New in
   1.1.24, changed in 1.1.28)* Check the routes of **Vulnerability routing** and their **If nobody can take it** teams,
   give the teams access to their assets, and set the server, database and application owners of your assets, by hand
   or with rules under **Default owners** ([chapter 2](02-inventory.md#the-owners-of-an-asset)). Then check
   **Inventory › Assets › Data quality**.
8. **Settings › Risk & matching › Advisory feeds**: turn on the vendor feeds you use, put the products and vendors you
   run on the watchlist, and check under **Last poll** that the enabled feeds poll without errors.
9. **Settings › Notifications › System**: choose which events go to Slack, Teams, email and webhooks, among them the
   advisory alerts. Users set their own alerts under **Settings › Notifications › Personal**.
10. **Settings › Feature flags**: switch on or off the optional modules.

## Users, groups and roles

A **role** is a set of permissions. You grant a role in three ways:

* as the **Global role** of a user: it applies to every organization and asset;
* as the **Global role** of a group: every member gets it everywhere;
* as a **membership** on one organization or asset: open the organization or asset, go to the **Members** tab and
  click **Add member**. Organization roles are inherited by the organization's assets.

| Built-in role | What it allows |
|---|---|
| **Reader** | View everything in scope. |
| **API_Importer** | View, plus upload and update scans (for CI/CD service users). |
| **Writer** | View, upload scans, triage and edit findings, assessments and scans; generate reports and export. |
| **Maintainer** | Writer, plus edit assets, delete objects and manage members. As a global role, also creates organizations. |
| **Owner** | Full control of the asset, including deleting it and choosing its owners. Membership is access, not ownership. As a global role, also creates organizations. |

**Configuration permissions** control the administration pages. They apply only through a global role, and only
superusers can grant them.

| Permission | Code | Pages |
|---|---|---|
| Manage users, groups, roles | `config.users`, `config.groups`, `config.roles` | Settings › Users, Groups, Roles |
| Edit system settings | `config.settings` | System settings, System status, End of support (EOS/EOL), Vulnerability aging, Vulnerability routing, Software check, Matching configuration, Dedupe pools, Mitigation policies, Finding enrichment sources, Advisory feeds, Custom fields, Asset attributes, Regulations, Comment types |
| Manage SLA configurations | `config.sla` | Service level agreements |
| Manage risk models | `config.engines` | Risk models |
| Manage scanners, environments | `config.test_types`, `config.environments` | Scanners, Environments |
| Manage upstream and downstream connectors | `config.connectors` | Connect › Upstream, Downstream |
| Manage triage rules | `config.rules` | Act › Triage engine |
| Manage system notifications | `config.notifications` | Notifications › System, Webhooks |
| Manage custom formats | `config.parsers` | Connect › Upload › Custom formats |
| View audit logs | `config.audit` | Audit logs |
| Manage write-ups and report templates | `config.templates` | Write-ups, report templates |

The codes did not change in 1.1.29: `config.engines` is **Manage risk models**, `config.test_types` **Manage
scanners**, `config.parsers` **Manage custom formats** and `config.templates` **Manage write-ups and report
templates**.

**Custom roles.** Built-in roles are read-only. On **Settings › Roles**, select a role and click **Clone**, or click
**New custom role** and choose **Start from**. In **Object permissions**, click a cell to toggle view, add, edit or
delete for an object; click a row or column header to toggle all of it. Add **Special permissions** such as **Approve
or reject risk acceptances** or **Generate reports**, then click **Save**. **Owner access role** marks roles that only
holders of **Give and remove owner access roles** may give or remove as a membership; only superusers can set it. Such a
role gives access, not ownership. A role that is still assigned cannot be deleted.

![Roles page with a custom role selected](images/07-roles.png)

**Short menu** *(new in 1.1.21)*. Switch on **Short menu** on a custom role for people who only read, such as
executives: when every role they hold has it, their menu shows only **Home**, **Dashboards**, **Insights**,
**Reporting** and **Calendar** (and **Settings** if they hold a configuration permission). *(Since 1.1.26)*
**Calendar** is left out while it is turned off under **Settings › System settings**. It changes the menu only; the
role's permissions still decide what they see and do. Since 1.1.21 everyone sees only the buttons their roles allow, so
people who only read get no **Edit**, **Delete** or **Upload scan** buttons. See
[Short menu](../administration/01-users-groups-roles.md#short-menu-new-in-1121), with an example for executives.

**Users.** On **Settings › Users**, click **New user** and fill in **Username**, the names, **Email**, **Password** and
the **Global role**. **Active**, **Superuser** and **Service user** are checkboxes. Click **Create user**. Since 1.1.21 a
person needs the first and last name, an email address no other account uses, and a password; a service user needs
only a username. Only superusers can grant superuser status, and other administrators can only assign roles whose
permissions they hold themselves. A user's page shows **Effective permissions**, including access through groups and
memberships, and offers **Reset MFA**, **Deactivate** (**Reactivate** for an inactive user) and **Delete**. Prefer
**Deactivate**: it keeps the user's history attributable. *(New in 1.1.28)* Before it deactivates or deletes a user,
the dialog says what that changes for owners, and **Hand over to** passes the user's owner roles and open
vulnerabilities to a team or a person
([When someone loses access](../administration/01-users-groups-roles.md#when-someone-loses-access-new-in-1128)).

**Reset two-step verification.** When someone has lost both their phone and their recovery codes, confirm who they are,
open their page under **Settings › Users** and click **Reset MFA** (shown while their two-step verification is on).
Their authenticator and recovery codes are removed. Until they set it up again, their password alone signs them in;
when **Require two-step verification** is on, they must set it up at their next sign-in. You cannot reset your own
account here, and only a superuser can reset an account that holds permissions you do not hold. Every reset is
recorded in the audit log.

If the only administrator is locked out this way, a server administrator runs
`docker compose exec api python manage.py reset_mfa <username>` on the server, in the installation folder (see
[Command-line help](#command-line-help)); this reset is recorded in the audit log too. The command uses the exact user
name. A name that differs only in letter case is accepted only when exactly one account matches it; when several do,
the command lists them and asks for the exact name.

**Groups.** On **Settings › Groups**, click **New group**, enter a **Name** and optionally a **Global role**, and click
**Create group**. On the group's page, choose a **User** and a **Role in group** and click **Add member**.

**Service users and API tokens.** A service user (checkbox **Service user**) is meant for CI/CD. It cannot sign in to
the web interface and does not need two-step verification. Give it the **API_Importer** role on the organizations it
uploads to. To give a pipeline its token, open the service user under **Settings › Users** and click **Create
token** on its **API token** card: the token is shown once, to you, so copy it into the CI system's secrets.
**Replace token** stops the old one at once, and **Revoke** deletes it; a leaked token can be revoked even while the
license has expired or read-only mode is on (since 1.1.21, without a valid license no API token works at all).
Creating, replacing and revoking tokens is written to the audit log (with
the token's first characters only). The pipeline sends it as `Authorization: Token <token>`. People create their own
token in the user menu under **API token** ([chapter 1](01-first-steps.md#your-profile)); Yaqiz cannot show a token
again after it was created.

**Who sees whom.** User pickers (assignee, reviewer, owner) and @mentions list the people who share an organization
with you: members of your organizations and of their assets, the members of your groups, and the people who see every
organization. User administrators and people who manage the members of an organization or asset (they add people who
are not members yet) still find everyone.

## Sign-in methods

LDAP / Active Directory and single sign-on (OpenID Connect) are configured on the server; see section 4a of the
installation guide. In the web interface you then see:

* With LDAP on, the sign-in page asks for the directory account. With single sign-on on, it shows a **Sign in with
  …** button.
* Directory and single sign-on accounts are created at their first sign-in, without permissions. They join the
  **Default group** with its role, if you set one under **System settings** (section **Users**). Otherwise, grant
  roles by hand.
* The user's page shows the **Sign-in** source: **Local password**, **Directory (LDAP)** or **Single sign-on**.
* **Require two-step verification** (section **Users**) makes local and LDAP users enroll an authenticator app at
  their next sign-in. Single sign-on users rely on the identity provider's MFA.
* **Require two-step verification for administrators** (section **Users**) does the same for superusers and for users
  whose global role manages users, roles or system settings; nobody is locked out. It is on for new installations and
  off after an upgrade from 1.1.9: switch it on when your administrators are ready. **Settings › System status** warns
  while administrators sign in with a password alone.
* Only a superuser can switch either two-step verification option **off**; any settings administrator can switch them
  on.
* **Sign-in protection** (section **Users**) shows the limits that protect accounts from password guessing: 10 failed
  attempts from one address lock that address out of the account for 15 minutes, 50 failed attempts from all addresses
  lock the account, and at most 20 sign-in requests per minute come from one address. They are set on the server
  (`YQ_LOGIN_LOCKOUT_ATTEMPTS`, `YQ_LOGIN_LOCKOUT_SECONDS`, `YQ_LOGIN_LOCKOUT_ACCOUNT_ATTEMPTS`, `YQ_LOGIN_RATE` in
  `.env`).
* Once everyone uses single sign-on or LDAP, turn off **Allow password sign-in**. Superusers can always sign in with a
  password as a break-glass path.

## System settings

**Settings › System settings** holds instance-wide behavior in sections; use **Filter sections** to find one. Change
values, then click **Save settings**, or **Discard**. All sections need **Edit system settings**; the
**Notifications** section can also be changed with **Manage system notifications**.

| Section | Key options |
|---|---|
| **General** | **Team name** (*changed in 1.1.19*: shown under the product name in the sidebar and in the footer of HTML and PDF reports), **Landing page** (*changed in 1.1.19*: now takes effect; where people land after signing in, `/` (Home) by default), **Calendar** and **Bundles** (*changed in 1.1.26*: now take effect, see below), **Read-only mode** (superusers only: blocks changes by everyone else) |
| **Deduplication** | **Deduplicate findings**, **Prune old duplicates**, **Keep at most**, **Remember false positives** |
| **SLA & grading** | **Finding SLAs**, **Notify on SLA breach**, **Asset grading** (grades A to F from the open findings), **Only confirmed findings count towards grades**, **Grade thresholds (minimum score)** (the lowest score of grades A to D; scores below the D threshold are graded F) |
| **Risk acceptance** | **Default expiration**, **Notify before expiration**, **Block self-approval** (superusers included since 1.1.14) |
| **Assessments** | **Auto-finish assessments** and its **Days after the end date** |
| **Uploads** | **Background uploads from the UI** (since 1.1.14 it switches **Run in background** on for uploads on **Upload scan**), **Background uploads from the API**, **Background threshold** |
| **Notifications** | **Email** and **Recipients for system emails**, **Slack** and its URL, **Microsoft Teams** and its URL, **Webhooks** and **Webhook timeout** |
| **Enrichment** | **EPSS scores**, **CISA KEV catalog** and their feed URLs |
| **Banners** | **Announcement** with style, **Login banner**, **Report disclaimer** |
| **Users** | **Default group**, **Role in the default group**, **Minimum password length**, **Sign out after inactivity**, **Require two-step verification**, **Require two-step verification for administrators**, **Allow password sign-in**, sign-in protection |
| **Outbound connections** | **Allowed internal destinations** (superusers only); see [Outbound connections](#outbound-connections) |

![System settings, Notifications section](images/07-system-settings.png)

*(Changed in 1.1.26)* **Calendar** and **Bundles** (section **General**, both on by default; **Bundles** was called
**Finding groups** before 1.1.29) now do what their names say. While **Calendar** is off, **Overview › Calendar** is
not in anyone's menu or search, and the page, opened from a bookmark or a link, says "The calendar is turned off".
While **Bundles** is off, the same goes for **Inventory › Findings › Bundles** ("Bundles are turned off"); the
**Upload scan** page does not offer **Bundle findings by**, a finding's page does not show its bundle, and no bundle
can be made, renamed or deleted. The bundles made before are kept with their findings. Turning a switch on brings
everything back at once ([System settings](../administration/07-system-settings.md)).

### Sign out after inactivity

People are signed out of the web interface after a time without activity: clicks, typing, scrolling or changes, in
any Yaqiz tab of their browser. A page that only refreshes itself is not activity, so an unattended screen is signed
out. Set the time in **Sign out after inactivity** (section **Users**) and click **Save settings**: 30 minutes by
default, from 5 to 1440 minutes (24 hours); 0 turns it off. A minute before, the person sees **Still there?** with
**Stay signed in**. API tokens (scripts, CI/CD) are not affected.

![The Users section of System settings with Sign out after inactivity set to 30 minutes](images/07-sign-out-inactivity.png)

Whatever the activity, a session also ends after its maximum length: 12 hours after sign-in by default. This maximum
is set on the server (`YQ_SESSION_AGE_SECONDS` in `.env`; installation guide, section 9). An open page notices within a
minute that its session ended, also when you deactivate the account, and shows the sign-in page with the reason.

## Outbound connections

Yaqiz connects only to public addresses. Webhooks, Slack and Teams, issue trackers, upstream connectors, the
report-file connectors and the advisory feeds reach a server on your internal network (such as 10.x.x.x,
172.16.x.x–172.31.x.x and 192.168.x.x) only once a superuser lists it under **Settings › System settings › Outbound
connections**:

1. In **Allowed internal destinations**, enter one entry per line: a host name (`jira.example.com`), an IP address
   (`192.0.2.10`) or a network (`198.51.100.0/24`, no broader than /8; IPv6 /32). Every port of a listed host is
   allowed.
2. Click **Save settings**. The change is recorded in the audit log.

![The Outbound connections card in System settings with the list of allowed internal destinations](images/07-outbound-connections.png)

* Loopback, link-local and cloud metadata addresses (169.254.169.254 and its IPv6 counterparts) and Yaqiz's own
  services are always refused, even when listed.
* Every destination is checked when it is saved and again when the connection is made, so a name that later resolves
  to a different address is caught.
* A refused destination says how to allow it, for example: *Requests to jira.example.com are not allowed: it is an
  internal address. A superuser can allow it under Settings › System settings › Outbound connections.*
* The server administrator can also list destinations in `.env` (`YQ_OUTBOUND_ALLOW`); the card shows them under
  **From the server configuration**, and names an entry there that is broader than allowed (it is ignored).
* The upgrade to 1.1.10 allowed the internal servers your integrations already used (*Allowed the internal
  destinations of existing integrations* in the audit log). Review the list and remove what you no longer need.

## Feature flags

**Settings › Feature flags** turns optional modules on or off for every user at once. Only superusers can change
them. These flags have a visible effect:

* **Locations**, **Upstream Connectors**, **Triage Engine** and **Root Cause Correlation** show or hide the menu entries
  **Inventory › Locations**, **Connect › Upstream**, **Act › Triage engine** and **Act › Root causes**. **Upstream
  Connectors** also shows or hides the **Upstream connectors** numbers of the **Snapshot** on Home *(new in 1.1.23)*.
* **Risk Acceptance Approvals** (off by default, Beta) makes new risk acceptances wait for approval.

The page also lists other modules, for example **Custom Fields**, **Dedupe Pools** and **AI Assistant**.

## License

**Settings › License** shows the **Installation ID** with a **Copy** button *(new in 1.1.21)*, who the installation is
licensed to, the **Edition**, what it was **Issued for** (*changed in 1.1.25*: always **This installation**), the
expiry date, the **Grace period after expiry** and the **Mode**, plus usage of **Assets** and **Users (active,
excluding service users)** against the license limits.

![The Status card of Settings › License with the Installation ID](../images/license-installation-id.png)

A license is issued for one installation: send the Installation ID to your vendor when you ask for a license or a
renewal. A license that names no installation is refused *(changed in 1.1.25)*. To install it, a superuser pastes the
license text or clicks **Choose file**, then **Install**; it takes effect at once. A banner warns before expiry. Without
a valid license, and after expiry and the grace period (14 days unless the license says otherwise), Yaqiz is view only
*(changed in 1.1.21)*: everyone can look at every page, change their own profile and install a license, but nothing can
be changed, exported or reported, API tokens are refused, no new token is issued (*changed in 1.1.26*: also not to a
script that asks for one with a user name and password) and scheduled jobs wait. Nothing is deleted. Limits only block
creating more assets or users than licensed. See [License](../administration/05-license.md).

## System status

**Settings › System status** answers one question: is this installation configured and healthy? Superusers and
holders of **Edit system settings** can open it. Each check shows a green (OK), grey (information), amber (warning) or
red (problem) icon, a one-line summary and, for warnings and problems, **How to fix**. A line at the top counts the
problems and warnings, for example "2 warnings need attention", and the checks follow in that order: problems,
warnings, information, then the checks that are OK. Click **Check again** after a fix. Most fixes happen on the
server; the installation guide explains them.

| Check | What it tells you |
|---|---|
| **Background jobs** | The worker and scheduler run. If not, background scan uploads, triage rules, emails, connector syncs, reports and SLA checks stop. |
| **Database** | The database is reachable, its version and size. Amber when an external database server is newer than PostgreSQL 19, which the backup cannot dump. |
| **Disk space** | Free space on the data disk. Amber below 15% or 10 GB, red below 5% or 2 GB. |
| **Backups** | When the last backup ran and its size, whether it is encrypted, the folder or mounted share it is in, and whether it was copied to another server. Amber when no backup is recorded, after 36 hours without one, or when the copy to the other server failed; red after 7 days. Grey when the backups are only on the server's own disk, where a disk failure, a lost server or ransomware takes them together with the data. |
| **Stored credentials** | Tracker tokens, webhook secrets and similar are encrypted with a dedicated data key. |
| **Email** | A mail server is configured, the sender address is real, and the last rule email did not fail. Amber when email is not configured but notifications or rules use it. |
| **TLS certificate** | Validity, expiry within 30 days, host name match, self-signed. |
| **License** | Valid, in trial, expiring, in grace or expired; a license for another installation, or *(new in 1.1.25)* one that names no installation; a server clock behind the latest date seen. |
| **Vulnerability feeds (EPSS, KEV)** | When the feeds last loaded. Amber after 3 days without an update. |
| **Owners and routing** *(new in 1.1.28)* | Amber when assets have waited more than an hour for their owners and vulnerability routing, usually because the background worker is stopped. The nightly ownership check takes them up ([System status](../administration/06-system-status-and-audit.md#system-status)). |
| **Sign-in** | Which sign-in methods are active, and whether LDAP or single sign-on settings are incomplete. |
| **Site address and administrator email** | Links in emails work, and superusers have a real email address. |
| **Time zone and clock** | The server time zone and time. |

Backups are set up on the server: where they go, their encryption and the copy to another server are described in the
installation guide, section 6.

**Send a test email** sends a message to the address you enter (your own by default) and shows the mail server's
answer: accepted, or the reason it was refused. The button is off while email is not configured. You can send up to
10 test emails per hour.

**The admin banner.** When a check is amber or red, superusers and holders of **Edit system settings** see a colored
bar on every other page: "This installation needs attention: …". It is red for problems and amber for warnings. Click
**View system status**, or **Dismiss** to hide it until the counts change.

![System status with 2 warnings listed first, Email and a self-signed TLS certificate, then Backups and Time zone and clock as information, then Background jobs, Database and Disk space as OK](images/07-system-status.png)

## Risk & matching

These pages are under **Settings › Risk & matching**.

* **Service level agreements** (`config.sla`): remediation deadlines. Yaqiz ships **Default**, **PCI DSS 6.3.3**,
  **FedRAMP Rev 5**, **FedRAMP VDR**, **Risk based** and **No SLA Enforced**. Click **New SLA configuration**, choose
  the **Basis** (severity or risk band), the days per severity or band and **SLA starts on** (**Detection date**,
  **Vulnerability publish date**, **Fix available date** or **Earliest known date**). Options: **Default
  configuration**, **Restart on reactivation**, **Cap by KEV due date** and **VDR tiering**. Saving recomputes the
  due dates. Assign a configuration to an asset in the asset's **SLA configuration** field (needs `asset.configure`).
* **Risk models** (`config.engines`; called **Prioritization Engines** before 1.1.29): how severity, exploitability,
  exposure and business context become a priority. Yaqiz ships **Default** and **Exploit-driven**; **New risk model**
  adds one. **Multipliers** run from 0 (ignored) through 1.0 (default) to 2. **Risk bands** set the score thresholds
  (0 to 100) between Low, Medium, Needs Action and Urgent. **Actively exploited floor**, **Reachable floor** and
  **Unreachable ceiling** bound the band. Use **Try it** to score a hypothetical finding, **Save**, then
  **Recalculate** to rescore the findings of the risk model's assets.
* **End of support (EOS/EOL)** (`config.settings`, new in 1.1.13): operating systems and the day their vendor stops
  supporting them. An asset whose operating system matches an enabled entry is end of life from that day on and gets
  one "Unsupported operating system" finding. Add entries for firmware and appliances, change a date or a severity, or
  test a text with **Check an operating system**; see
  [End-of-support list](../administration/04-end-of-support-list.md).
* **Vulnerability aging** (`config.settings`, new in 1.1.14): how the age of a finding is counted: **Age starts at**
  (**Discovered date** by default), **Include risk-accepted findings in aging**, the **Age ranges** and **Aged after
  (days)** per severity. Every age, age filter and age chart follows it; see
  [Vulnerability aging methodology](../administration/08-vulnerability-aging.md).
* **Matching configuration** (`config.settings`): per scanner, how findings count as the same: **Same scanner**,
  **Across scanners** and **Update scan**. Set the **Algorithm** (such as **Fingerprint**, **Tool's finding ID**,
  **Tool's finding ID, then fingerprint** or **Title, severity and location**) and the **Fingerprint fields**;
  **Recompute fingerprints** applies new fields to old findings. **Changed from defaults only** shows your
  customizations; **Reset to default** undoes one.
* **Dedupe pools**: groups of assets whose findings deduplicate against each other (**Kind**: **Same scanner** or
  **Across scanners**). Adding or removing an asset needs `asset.configure` on it.
* **Mitigation policies** (`config.settings`): standard remediation guidance with a **Title**, the **Policy** text and
  an optional **Default policy**. Attach a policy to findings by hand or with a rule's **Set Mitigation Policy** node.
* **Finding enrichment**: shows **CVEs tracked**, **Known exploited (KEV)** and **Last enriched**. Under **Sources**,
  turn **EPSS lookup** and **CISA KEV lookup** on or off and optionally set an internal mirror in **EPSS feed URL**
  and **KEV feed URL**; an empty URL uses the public feed. Enrichment runs daily; superusers can click **Run
  enrichment now**. Without internet access, a server administrator loads feed files on the server (installation
  guide, section 4). KEV status raises risk through each risk model's **Actively exploited floor** and can cap SLAs.
* **Advisory feeds** (`config.settings`): the feeds and the watchlist of the **Advisories** page; see
  [Advisory feeds](#advisory-feeds).
* **Software check** (`config.settings`, new in 1.1.15): whether the software inventory's CVE matches become findings,
  whether products are looked up in NVD, and the NVD feed files of servers without internet access. Since 1.1.16 the
  files loaded on the server with `import_nvd_files` are listed too, with **By** **Command line**, and counted in **NVD
  feed files loaded**; see [Software check](../administration/09-software-check.md).
* **Vulnerability routing** (`config.settings`, new in 1.1.24, changed in 1.1.28): who owns a new finding, by its
  category: the asset's **Server owner**, **Database owner** or **Application owner**, a team or nobody. **Route
  vulnerabilities by category** turns it on or off. A route to an owner can name a team under **If nobody can take
  it**, which gets the vulnerabilities when nobody who can see them holds that owner; without one, they get no owner.
  **Database** goes to the **Database owner** by default and, when nobody can take it and no other team is chosen, to
  the team called **Database team**: create it with **Create Database team** (also needs `config.groups`) and give it
  access to the database assets. A team or a person gets a vulnerability only when they can see it. The **Open
  vulnerabilities** card counts how many open findings would get a new owner or lose their routed owner, and **Apply**
  updates them in the background. Routing never changes an owner set by hand. See
  [Vulnerability routing](../administration/10-vulnerability-routing.md).
* **Default owners** (`config.settings`, new in 1.1.28): ordered rules that give assets their server, database,
  application and business owners by organization, asset type, category, operating system and tags, for example
  "Linux servers → Linux team". Rules fill only empty owners and never change an owner set by hand or by a connector.
  Changing them also needs `member.manage` given globally. See
  [Default owners](../administration/11-default-owners.md).

![The Default risk model with its multipliers for vulnerability, exposure and business context](images/07-prioritization-engine.png)

## Advisory feeds

**Settings › Risk & matching › Advisory feeds** decides where the **Advisories** page (**Act › Advisories**,
[chapter 4](04-working-with-findings.md#advisories)) gets new CVEs, exploited vulnerabilities and vendor advisories, and
which of them alert people. Changing it needs **Edit system settings** (`config.settings`); without it, the page shows
the watchlist and the alerts but not the feeds.

![Advisory feeds with the three built-in feeds turned on and polled, the four vendor RSS feeds turned off and never polled, the watchlist and the Alerts card](images/07-advisory-feeds.png)

**Feeds.** Yaqiz polls every enabled feed every hour. Three feeds are built in and turned on: **CISA KEV**
(vulnerabilities exploited in the wild), **NVD** (every new CVE) and the **GitHub Advisory Database**. They can be
turned off but not deleted. Four vendor RSS feeds are ready but start turned off: **CISA cybersecurity advisories**,
**Microsoft Security Update Guide**, **Cisco PSIRT** and **Fortinet PSIRT**; turn on the ones you use with the
**Enabled** switch.

* **Add RSS feed** adds any other RSS or Atom feed, for example of a vendor or a CERT: enter a **Name** and the **Feed
  URL**, then click **Add feed**.
* **Last poll** shows when each feed was polled, its last success and its last error; **Advisories** counts what it
  brought in. **Poll now** polls a feed at once.
* Click a feed to edit it: its **Feed URL**, an optional **NVD API key** or **GitHub token** for higher rate limits
  (stored write-only), and the **Minimum severity for watchlist alerts**.

**Watchlist.** List the products, vendors and keywords that matter to you, for example `FortiOS`, `Windows Server 2016`
or `Cisco IOS XE`, and click **Add term**. An advisory matches when a term appears as a whole word in its title,
summary or products. Each term shows its matches in the last 30 days; its switch pauses it. **Suggestions from your
assets** proposes terms from asset tags (`vendor:`, `os:`, `app:`, `model:`, `series:`) and the most common components
of open findings; one click adds a term.

**Alerts.** Advisories reach people through the notification rules, with three events in the **Advisories** group of
**Settings › Notifications**: **New exploited vulnerability (CISA KEV)**, **New advisory matching the watchlist** and
**New advisory affecting your findings**. Each user subscribes under **Personal**; **System** sends them to Slack,
Teams, email and webhooks ([Notifications](#notifications)). A personal alert about affected findings counts only the
findings that person can see, and comes only when they can see at least one; the **System** channels get the counts
over all findings. A feed's first successful poll fills the list without alerts, and more than 10 advisories for the
same event in one poll arrive as one summary.

A new **CISA KEV** entry also marks the matching findings as known exploited within the hour, without waiting for the
daily enrichment (when **CISA KEV lookup** is on under **Finding enrichment**).

**Network.** The server needs to reach the feeds over HTTPS: `www.cisa.gov`, `services.nvd.nist.gov`,
`api.github.com`, and the host of every RSS feed you turn on. A feed that cannot be reached shows its error under
**Last poll**; when no feed can be reached, the **Advisories** page stays empty. On a server without internet access,
turn the feeds off, or point their **Feed URL** at an internal mirror. With an empty **Feed URL**, the **CISA KEV**
feed uses the **KEV feed URL** of **Finding enrichment**, so one mirror serves both.

## Data model

These pages are under **Settings › Data model**.

| Page | Purpose and fields |
|---|---|
| **Custom fields** | Typed fields on **Assets**, **Findings** or **Assessments** (**Applies to**): **Type** (Text, Integer, Decimal, Boolean, Date, Single select, Multi select, URL), **Label**, **Key**, **Options**, **Help text**, **Order**, **Required**. |
| **Scanners** | The scanners and kinds of testing that scans and uploads are recorded as: **Category**, and **Active** (inactive scanners are hidden from the upload forms). *(Changed in 1.1.29)* The **Static tool** and **Dynamic tool** check boxes are gone: each scanner keeps its setting, and its category says what kind of tool it is. Needs `config.test_types`. |
| **Environments** | Where scanned code runs, with a **Production mapping**. Needs `config.environments`. |
| **Asset attributes** | Option lists for an asset's **Runs on**, **Stage** and **Built by** fields: **Label**, **Value**, **Icon**, **Order**. |
| **Regulations** | Compliance frameworks for assets (PCI DSS, GDPR, ISO 27001, NIS2 and others are built in). Since 1.1.16, 40 are built in, among them the cybersecurity and data protection regulations of the UAE, Saudi Arabia and Egypt, each with a **Jurisdiction**, a description and a link. Filter the list by **Jurisdiction** (a country includes its emirates and free zones) and **Category**; the asset form groups the regulations by country ([Regulations](../assets/06-business-context.md#regulations)). |
| **Comment types** | Categories for the notes on findings (the **Notes** tab of a finding). **Single** allows one note of the type per finding; **Mandatory** requires one. *(Changed in 1.1.19)* The rules now apply: a second note of a **Single** type is refused, and someone who closes a finding, marks it a false positive or puts it out of scope must first add a note of each **Mandatory** type. Uploads and connectors are not held back. |

Pages without another permission named here need **Edit system settings**.

## Notifications

These pages are under **Settings › Notifications**.

* **Personal** (**My notifications**): every user chooses which events reach them as an **In-app alert** (the bell)
  and by **Email**, then clicks **Save**. Email needs an address in the user's profile and email enabled under
  **System settings**. Users without the **Settings** menu open the page with **Search** (Ctrl K), entry
  **Notifications › Personal**.
* **System**: routes events instance-wide to **Slack**, **Teams**, **Email** and **Webhooks**. Chips at the top show
  which channels are enabled; a disabled channel delivers nothing. Configure the channels under **System settings**
  (section **Notifications**). Needs **Manage system notifications**.
* **Webhooks**: click **New webhook** and enter a **Name**, a **URL** and optionally **Auth header name** and **Auth
  header value** (write-only). Events arrive as JSON POST requests with an `X-Yaqiz-Event` header. Use **Send test
  event** in the row menu. After failed deliveries a webhook can become **Temporarily inactive**; when errors go on
  for more than a day it becomes **Inactive**. Fix the receiver, then click **Activate** in the row menu.

Events include asset added, scan uploaded, finding added, closed or reopened, SLA breached or approaching, risk
acceptance requested, approved or expiring, review requested, user mentioned, connector failure, rule run failed,
report generated, and the advisory alerts **New exploited vulnerability (CISA KEV)**, **New advisory matching the
watchlist** and **New advisory affecting your findings** (see [Advisory feeds](#advisory-feeds)).

## Audit logs

**Settings › Audit logs** records who changed what, and when; entries cannot be changed. The page needs **View audit
logs** (`config.audit`). Search by object or actor, and filter by **Action** (**Create**, **Update**, **Delete**,
**Login**, **Logout**, **Action**), **Type** and **Actor**. Click an entry to see its changes. Failed sign-ins are
recorded too.

## Command-line help

Some tasks are done on the server rather than in the web interface: installing, upgrading, backups and restores,
logs, and recovering access, for example with `reset_mfa`. *(New in 1.1.30)* `prune_location_links` lists the
locations that deletes before 1.1.30 left on assets, and removes them with `--apply`
([chapter 2](02-inventory.md#locations-and-components)). Run the commands on the Yaqiz server, in the installation
folder (`/opt/yaqiz` by default), as `root` or with `sudo`.

* `./deploy/help.sh` prints every command for operating and troubleshooting the server. `./deploy/help.sh <topic>`
  prints one topic: `start`, `status`, `logs`, `services`, `sign-in`, `license`, `backup`, `restore`, `upgrade`,
  `database`, `queue`, `tls`, `config`, `support` or `commands`.
* `docs/cli-reference.md`, in the release package and in the installation folder, explains each deployment script and
  management command, what it changes, and the command that solves each common problem.
* Every script in `deploy/` shows its options with `--help` without changing anything.
* `./deploy/status.sh` shows the services, the checks of **Settings › System status**, whether a nightly backup is
  scheduled and the errors of the last 30 minutes: start there when something does not work.

How to install, upgrade, back up and restore Yaqiz is described in the installation guide
(`docs/on-prem-installation.md` in the release package).

Back to the [guide index](README.md)
