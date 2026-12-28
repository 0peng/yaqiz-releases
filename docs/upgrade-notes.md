# Upgrade notes

[Documentation](README.md) › Upgrade notes

What changes when you upgrade an existing installation, version by version, and what to do before or after. **Read
the notes of every version after the one you run, up to the one you install.** Going from 1.1.17 to 1.1.21, for
example, read 1.1.18, 1.1.19, 1.1.20 and 1.1.21. The upgrade itself is described in the
[installation guide](installation.md#upgrade), and the full list of changes of each version is in its release notes on the
[Releases page](https://github.com/0peng/yaqiz-releases/releases).

The notes of each version use the screen names of their time. Those before 1.1.29 say **Engagements**, **Import
scan** …: the table in [Upgrading to 1.1.29](#upgrading-to-1129) gives the 1.1.29 name for each, except the grade,
which 1.1.30 brings back ([Upgrading to 1.1.30](#upgrading-to-1130)). Those before 2.0.0 use the 1.x menu
(**Inventory › Assets**, **Triage engine**, **Risk acceptances** …), the roles Reader, API_Importer and Writer, and
`/api/v2/`: the table in [Upgrading to 2.0.0](#upgrading-to-200) gives the 2.0.0 names.

## At a glance

| Upgrading to | Before or after the upgrade |
|---|---|
| [2.2.6](#upgrading-to-226) | On a single server there is nothing to do; a drop-in upgrade from 2.2.5 without a database migration. The dialog **Add control** no longer shows who decides: the request goes by itself to the people who confirm and approve it, and its page shows who they are. **Kubernetes or your own image registry**: push the images of 2.2.6 first. From 2.2.4 or older, read [Upgrading to 2.2.5](#upgrading-to-225) as well |
| [2.2.5](#upgrading-to-225) | On a single server there is nothing to do before the upgrade, unless a flow of your own, for example in Power Automate, reads the messages to Teams; a drop-in upgrade from 2.2.4 without a database migration. **Kubernetes or your own image registry**: push the images of 2.2.5 first. After the upgrade, open **Settings › System status**: it names an old address of Microsoft Teams, certificates of your own authorities that a later version refuses, and your own database server when it runs PostgreSQL 14 or 15. **Microsoft Teams**: messages to addresses with `webhook.office.com` do not arrive any more, so make a new address in Teams. **Qualys**: a connector with version 2.0 needs another version now, one with 5.0 before August 2027. Servers with Debian 11, Amazon Linux 2 or Oracle Linux 7 get an end-of-life finding within a day. From this version on, every package has a signature. Before you go back, read [Going back](#going-back-from-225) |
| [2.2.4](#upgrading-to-224) | A security release, recommended for every installation. On a single server there is nothing to do; a drop-in upgrade from 2.2.3 without a database change. People who may see only some of the organizations now find only the teams of these organizations. **Kubernetes**: before the upgrade, push four images, and add programs of yours that connect to the database of the chart to `networkPolicy.dataStores.extraFrom`. **Your own image registry**: push all images of the package. **A virtual machine built from an older package**: the upgrade tells you at its end what to change on it |
| [2.2.3](#upgrading-to-223) | Nothing to do; a drop-in upgrade from 2.2.2, and its database changes run by themselves. A superuser can ask for more than one approval of controls: first the owner of the finding, then for example AppSec and the VAPT lead. Until you set this up, one approval is enough, as before. Only a superuser can switch off **Block self-approval** now. Before you go back, read [Going back](#going-back-from-223) |
| [2.2.2](#upgrading-to-222) | Nothing to do; a drop-in upgrade from 2.2.1, 2.2.0 and 2.1.x, and its database change runs by itself. A **control**, for example a web application firewall, can lower the risk of a finding after a second person has approved it; no risk changes before that. The Home tile **Reduced with controls** counts these findings now. **Findings › Fix first** has a new order: the risk level comes first, and the SLA date sorts within a level. Scripts that use `o=worklist` get the new order too, and webhooks for accepted risks get the messages about controls. Before you go back to 2.2.1, read [Going back](#going-back-from-222) |
| [2.2.1](#upgrading-to-221) | Nothing to do; a drop-in upgrade from 2.2.0 and 2.1.x. Generated reports are kept: 2.2.0 deleted those older than 90 days, from 2.2.1 on nothing is deleted until you set `YQ_REPORT_RETENTION_DAYS` or `YQ_REPORT_RETENTION_MAX`. SAML sign-in works on a standard installation; if you set `YQ_SAML_*` before, check the points in the section |
| [2.2.0](#upgrading-to-220) | Install 2.2.6 instead. On 2.2.0, set `YQ_REPORT_RETENTION_DAYS=0` in `.env` to keep generated reports that are older than 90 days. The database changes run by themselves. With **Notify on SLA breach** on, the first hourly check announces the open findings that are past their SLA date or due within 14 days. New findings can get a slightly higher or a lower priority, because reachability now counts. Scripts: `POST /reports/` answers before the report is ready |
| [2.1.0](#upgrading-to-210) | Nothing to do; the database changes run by themselves. A scan update now closes a finding that the report itself marks as fixed, a false positive or not open, and reopens a finding you set to **Inactive** when the report lists it as open. For SAML sign-in, install 2.2.1 or later |
| [2.0.4](#upgrading-to-204) | Nothing to do. The messages about the license are clearer |
| [2.0.3](#upgrading-to-203) | Nothing to do; a security release, recommended for every installation. Changing your own password now ends your API token: give scripts that use it a new one. Only a superuser can relax the 1.x API, password sign-in, password length and inactivity settings |
| [2.0.2](#upgrading-to-202) | Nothing to do; a drop-in upgrade from 2.0.1. An approver can accept or reject the findings of a pending risk acceptance one by one, and the **Accepted risks** queue hides rejected and revoked requests by default. The interactive API documentation page is configurable with `YQ_API_DOCS` (`swagger`, `redoc` or `off`). A Helm chart for Kubernetes ships under `deploy/kubernetes/` |
| [2.0.1](#upgrading-to-201) | Nothing to do; a drop-in upgrade from 2.0.0. The built-in API documentation page (`/api/v3/docs/`) opens again, @-mentions in finding notes suggest and insert a real user, and the `/api/v3/` reference reads in plain language. A few labels are corrected in the web app |
| [2.0.0](#upgrading-to-200) | The menu has new sections and names, and the roles Reader, API_Importer and Writer are **Viewer**, **Uploader** and **Analyst**. Scripts and pipelines keep working on `/api/v2/`, which the upgrade leaves on: move them to `/api/v3/`, then turn **1.x API for scripts** off. The findings **Export** files have new column names: update anything that reads them. Outbound webhooks keep the 1.x payload format until you switch them to 2.0. Findings accepted quickly before stay risk accepted; from now on every accepted risk goes to an approver: give playbooks with an **Add to Accepted Risk** step their risk acceptance |
| [1.1.30](#upgrading-to-1130) | Nothing to do for most installations. The asset **Grade** (A–F) and **Deduplicate findings** are back. The **CSV (page)** export of the asset list has the `grade` column again in place of the `health` column of 1.1.29: update anything that reads it. Deleting findings now also removes the locations only they reported; locations that earlier deletes left on assets can be listed and removed with `prune_location_links` |
| [1.1.29](#upgrading-to-1129) | Nothing to do for most installations, but the screens use new names: **Assessments**, **Scans**, **Upload scan**, **Open**, **Fixed** and more (the full list is in the section). Each scanner now has one name, and scans recorded under an earlier name move to it. Old browser addresses and bookmarks still work. Uploads from scripts and pipelines are unchanged: the API keeps its paths and field names, and earlier scanner names still upload. Scripts that read finding statuses, scanner names or assessment statuses from the API must expect the new values |
| [1.1.28](#upgrading-to-1128) | No owner changes during the upgrade, but **Owner** and **Group** now count only the owner team and the assignee: review triage rules, report schedules and widgets that filter by them. **After** the upgrade: give the **Database team** and every route team access, give owners access with **Give access…** (formerly **Assign owner…**), set owners with **Default owners**, **Bulk edit…** or a change plan, check **Data Quality**, read the routing preview before **Apply**. Rename the change plan column `asset_owner`. Scripts: routing **Apply** answers 202, Home `unassigned` is `no_owner`. Own PostgreSQL behind a pooler: `YQ_DATABASE_JIT_OFF` |
| [1.1.27](#upgrading-to-1127) | Not released on its own: its changes (asset category; renaming, deleting and restoring dashboards) come with 1.1.28 |
| [1.1.26](#upgrading-to-1126) | Nothing to do. **Calendar** and **Finding groups** under **Settings › System Settings** now take effect: while one is off, its page leaves the menu. While Yaqiz is view only, scripts no longer get an API token with a user name and password |
| [1.1.25](#upgrading-to-1125) | **Before** the upgrade, check **Settings › License**. If **Issued for** says **Any installation**, ask your vendor for a license for your **Installation ID** and install it first, or give it to the upgrade with `--license`: Yaqiz 1.1.25 refuses a license that names no installation. Otherwise nothing to do |
| [1.1.24](#upgrading-to-1124) | Create the group **Database team** (or choose another team), give owners access with **Assign owner…** (**Give access…** from 1.1.28), set the **Server owner** and **Application owner** of your assets, then open **Vulnerability routing** and click **Apply**. Add `software` to saved filters on `"category": "application"` |
| [1.1.23](#upgrading-to-1123) | Give servers whose **Asset type** is empty the type **Server**: the End of life dashboard and the new Servers dashboard count servers only. Run **Test connection** first when you add a ManageEngine connector |
| [1.1.22](#upgrading-to-1122) | Nothing to do. The server now checks its own files at start-up and runs compiled code only; a normal upgrade is unaffected. Do not edit files inside the containers |
| [1.1.21](#upgrading-to-1121) | Check that your license is valid: without one, Yaqiz is now strictly view only (API tokens and exports included). Ask for renewals with your **Installation ID** |
| [1.1.20](#upgrading-to-1120) | Nothing to do. The starter dashboard **Ownership** is added; split charts add up groups that share a name |
| [1.1.19](#upgrading-to-1119) | Nothing to do. A **Landing page** chosen earlier now takes effect; **Mandatory** note types are now enforced; API scripts that create findings send a description |
| [1.1.18](#upgrading-to-1118) | Nothing to do. The Insights menu keeps its seven pages; superusers can now change it for everyone |
| [1.1.17](#upgrading-to-1117) | Nothing to do. The starter dashboards are listed without **(template)** after their names |
| [1.1.16](#upgrading-to-1116) | Nothing to do. The UAE, Saudi Arabia and Egypt regulations are added; your own regulations are kept |
| [1.1.15](#upgrading-to-1115) | Nothing to do. For the software check, the server reaches `services.nvd.nist.gov`, or you load NVD feed files |
| [1.1.14](#upgrading-to-1114) | Nothing to do |
| [1.1.13](#upgrading-to-1113) | Nothing to do. To flag end-of-life servers, import a scan of them or set their operating system |
| [1.1.12](#upgrading-to-1112) | Nothing to do. Some counts change because filters do what they say |
| [1.1.11](#upgrading-to-1111) | Nothing to do. Three things count differently |
| [1.1.10](#upgrading-to-1110) | Review **Outbound connections**; scripts that read their API token must store it; switch on two-step verification for administrators when ready |
| [1.1.9](#upgrading-to-119) | Nothing to do. Posture scores change |
| [1.1.8](#upgrading-to-118) | Free disk space for the move to PostgreSQL 19 (the size of the database plus 1 GB); outbound HTTPS for advisories |
| [1.1.6](#upgrading-to-116) | Switch issue-tracker mappings with an automatic push mode to **Manual** first if no tickets should be created yet |
| [1.1.5](#upgrading-to-115) | Keep a copy of `YQ_DATA_KEYS` in your vault; check single sign-on with an email domain allow-list; check the backup schedule |
| [1.1.4](#upgrading-to-114) | Scripts: scan imports larger than 8 MB return a background job |
| [1.1.3](#upgrading-to-113) | Nothing to do. The demo accounts of the former `--demo` option are switched off |

## Every upgrade

* *(New in 2.2.5)* Check the signature of the package before you unpack it ([Verify and
  extract](installation.md#3-verify-and-extract)). It shows who made the package.
* Your settings, certificates, data, backups and license are kept, and the upgrade takes a backup first.
* Database changes are applied by the upgrade itself.
* Browser tabs left open during an upgrade keep the previous version of the app until they are reloaded: reload Yaqiz
  after upgrading (sessions are kept).
* Afterwards, open **Settings › System status** and fix anything it lists.

## Upgrading to 2.2.6

2.2.6 is a small version, in which the dialog **Add control** is shorter. It is a drop-in upgrade from 2.2.5: your data,
license and settings are kept, and 2.2.6 brings no database migration. Check the new package before you unpack it, with
its `.sig` file beside it. The script must answer `GOOD: …`:

```bash
/opt/yaqiz/deploy/check-package.sh yaqiz-2.2.6-onprem.tar.gz
```

Then unpack the package over your installation and run the upgrade as usual ([installation
guide](installation.md#upgrade)):

```bash
sudo tar xzf yaqiz-2.2.6-onprem.tar.gz --strip-components=1 -C /opt/yaqiz
```

```bash
cd /opt/yaqiz && sudo ./deploy/upgrade.sh --offline yaqiz-2.2.6-images.tar.gz
```

**Before the upgrade**

* **A single server on 2.2.5**: nothing to do.
* **Kubernetes or your own image registry**: push the images of 2.2.6 first, as for every version.
* **From 2.2.4 or older**: read [Upgrading to 2.2.5](#upgrading-to-225) as well. It says what to do before and after the
  upgrade, for example for Microsoft Teams and Qualys. These versions do not have the script that checks a package:
  check it as for a first installation ([Verify and extract](installation.md#3-verify-and-extract)).

**What you will see after the upgrade**

* The dialog **Add control** no longer has the box **Who decides**. Nothing else changes: the request goes by itself to
  the people who confirm and approve it, they find it under **My tasks**, and the risk stays as it is until the last
  approval.
* The page of the request shows who they are, and who has decided already, as before.
* When nobody can decide about a request, a message above the buttons of the dialog says so, and what you can do about
  it ([Ask for a control](findings/09-controls.md#ask-for-a-control)).

### Going back from 2.2.6

How to go back is described in the installation guide in the package (`docs/on-prem-installation.md`, section 7). To go
back to 2.2.5, your data needs no other step. To go back further, also read [Going back from
2.2.5](#going-back-from-225).

[2.2.6 release notes](https://github.com/0peng/yaqiz-releases/releases/tag/v2.2.6)

## Upgrading to 2.2.5

With 2.2.5, messages to Microsoft Teams work again with the addresses that Teams makes today, Qualys can be read with
its newest interface, and **System status** says early what has to change on your side before a later version of Yaqiz.
It is a drop-in upgrade from 2.2.4, 2.2.3, 2.2.2, 2.2.1, 2.2.0 and 2.1.x: your data, license and settings are kept, and
2.2.5 brings no database migration. Coming from an older version, the database changes of the versions between run by
themselves. Run the upgrade as usual ([installation guide](installation.md#upgrade)):

```bash
cd /opt/yaqiz && sudo ./deploy/upgrade.sh --offline yaqiz-2.2.5-images.tar.gz
```

**Before the upgrade**

* **A single server on 2.2.4**: nothing to do, unless you have a flow of your own for the messages to Teams (next point).
* **A flow of your own**, for example in Power Automate, that reads `title` and `text` of the messages to Teams: change it
  together with the upgrade, because it finds no text any more. The new form is an Adaptive Card under `attachments`.
* **Kubernetes or your own image registry**: push the images of 2.2.5 first, as for every version.
* **From 2.2.3 or older**: read [Upgrading to 2.2.4](#upgrading-to-224) first. With Kubernetes or your own image
  registry, there is more to do before the upgrade, and with a virtual machine after it.
* **Signature**: 2.2.5 is the first package that has one. Check it before you unpack the package ([Verify and
  extract](installation.md#3-verify-and-extract)).

**After the upgrade**

Open **Settings › System status**. It says which of the first four points concern you. Apart from a flow of your own (see
above), what worked with 2.2.4 still works, so you have time until the days below.

* **Microsoft Teams, now**: Microsoft switched the old addresses for Teams (`….webhook.office.com`) off in May 2026, so
  messages to them do not arrive. Make a new address in Teams, copy it into Yaqiz and into the playbooks that have their
  own, and send a test message ([Microsoft Teams](connectors/04-notifications.md#microsoft-teams-changed-in-225)). If
  your firewall or proxy allows only named servers, allow the one in the new address: it ends with
  `.api.powerplatform.com` (HTTPS). Addresses with `logic.azure.com` that somebody made with Workflows in Teams ended as
  well, on 30 November 2025: copy the new one from the flow. System status cannot tell them from addresses of Azure Logic
  Apps, which still work, so send a test message.
* **Certificates of your own authorities, before spring 2027**: Yaqiz then moves to a newer version of Python, which
  checks certificates more strictly. System status names the certificates in `deploy/ca/` and in your connectors that it
  will refuse. It does not look at the certificates of your servers: check them yourself ([Certificates of your own
  authorities](support/05-troubleshooting.md#certificates-of-your-own-authorities-new-in-225)).
* **Your own PostgreSQL server, before autumn 2027**: a version of Yaqiz planned for then needs PostgreSQL 16 or newer.
  Versions 14 and 15 still work ([Your own PostgreSQL server](installation.md#your-own-postgresql-server)). The database
  in our package is not concerned.
* **Passwords**: your installation keeps its minimum length, and every password that exists keeps working. When the
  minimum is below 15 characters and two-step verification is not required for everybody, System status recommends to
  raise it ([Local accounts](administration/02-sign-in.md#local-accounts)).
* **Qualys**: look at your connectors yourself, because System status does not name them. Does one use version 2.0?
  Change it now: Qualys names December 2026 as the end of its host list and its KnowledgeBase. After that, syncs fail,
  but no finding is closed. In **Qualys VMDR**, choose 6.0 under **API version**, and in **Qualys Web Application
  Scanning** 4.0 under **KnowledgeBase version**. Then press **Test connection** and save. Version 5.0 of Qualys VMDR ends
  in August 2027: do the same before that. Until you change it, a connector keeps its version ([Qualys
  VMDR](tools/02-api-connectors.md#qualys-vmdr), [Qualys Web Application
  Scanning](tools/02-api-connectors.md#qualys-web-application-scanning)).

**What you will see after the upgrade**

* **Messages to Teams** are cards with the text and the button **Open in Yaqiz**. Teams shows the text exactly as it is.
  In 1.1.0 to 2.2.4, the title of a finding from a scan could become a link in the channel. Write your own message in a
  playbook as plain text.
* **A test message** to Slack or Teams, under **Settings › System status** ([Send a test
  message](connectors/04-notifications.md#send-a-test-message-new-in-225)).
* **Outbox**: a message of a playbook that was answered with a redirect is now **Failed**. Up to 2.2.4 it was **Sent**,
  but it never arrived.
* **End of support**: servers with Debian 11, Amazon Linux 2 or Oracle Linux 7 get an end-of-life finding within a day
  after the upgrade. If you pay the maker for longer support, change the day of the entry or switch it off
  ([End-of-support list](administration/04-end-of-support-list.md#change-a-date-or-the-severity)).
* **Qualys**: when Qualys writes into its answer that a version ends, Yaqiz still reads the whole list. Before, it could
  miss the rest of a long list and close the findings of the hosts in it.
* **The web app** is built with the current versions of its libraries, because some of the old ones got no corrections
  any more. The pages look and work as before.
* **Charts**: long names beside the bars stand on one line. When one chart cannot be drawn, it says so in its own place,
  and the rest of the page stays. In 1.1.0 to 2.2.4, the name of a tag could take a whole dashboard away ("This page
  could not be displayed").
* **SAML**: an answer with a document type declaration (DTD) is refused. Identity providers do not send one, so nothing
  changes for your people.
* **Scans of our images**: the package has a file for scanners with the known weaknesses that do not affect Yaqiz ([A
  scanner names weaknesses in the images of
  Yaqiz](support/05-troubleshooting.md#a-scanner-names-weaknesses-in-the-images-of-yaqiz-new-in-225)).
* **Requirements**: the pages name versions of Docker, Linux, PostgreSQL and Helm that still get corrections, and the
  oldest browsers that a later version of Yaqiz will work with ([What you need](installation.md#what-you-need)). What ran
  with 2.2.4 still runs.

**For scripts**

* A new call sends a test message to Slack or Teams, and System status has two more checks ([API
  overview](automation/04-api.md#new-in-225)).

### Going back from 2.2.5

How to go back is described in the installation guide in the package (`docs/on-prem-installation.md`, section 7). To go
back to 2.2.4, your data needs no other step. But look into `deploy/ca/` first (with Kubernetes: into the Secret that
`extraCASecret` names), because 2.2.4 does not start with a file there that it cannot read:

1. Take every file out that **System status** cannot read.
2. Save every certificate in the binary format (DER) as PEM. This command names the files that are not PEM:

   ```bash
   cd /opt/yaqiz && grep -L BEGIN deploy/ca/*.crt
   ```

   For each of them, do this with its name in the place of `company-ca.crt`. The name stays, so a setting that names the
   file, such as `YQ_LDAP_CA_FILE` in `.env`, still finds it:

   ```bash
   sudo openssl x509 -inform der -in deploy/ca/company-ca.crt -out company-ca.pem \
     && sudo cp company-ca.pem deploy/ca/company-ca.crt
   ```

To go back further, also read [Going back from 2.2.4](#going-back-from-224).

[2.2.5 release notes](https://github.com/0peng/yaqiz-releases/releases/tag/v2.2.5)

## Upgrading to 2.2.4

2.2.4 is a security release. We checked the product and the way we build it, and corrected the weak points of Yaqiz that
we found. We recommend it for every installation. It is a drop-in upgrade from 2.2.3, 2.2.2, 2.2.1, 2.2.0 and 2.1.x: your
data, license and settings are kept, and 2.2.4 changes nothing in the database by itself. Coming from an older version, the
database changes of the versions between run by themselves. Run the upgrade as usual ([installation
guide](installation.md#upgrade)):

```bash
cd /opt/yaqiz && sudo ./deploy/upgrade.sh --offline yaqiz-2.2.4-images.tar.gz
```

**Before the upgrade**

* **Single server**: nothing to do. The files of the package now belong to root when root unpacks it, as the command in the
  installation guide does.
* **Your own image registry**: push all images of the package, `api`, `web`, `postgres` and `valkey` (and `postgres16` only
  when you come from a version before 1.1.8).
* **Kubernetes**: push the four images. If another program of yours connects to the database of the chart, for example a
  backup job, add it to `networkPolicy.dataStores.extraFrom`. If you keep your own Secret, add `YQ_QUEUE_PASSWORD` to it;
  the notes that Helm shows contain the command. With Argo CD or another tool that renders the chart itself, one more step
  is needed: see `deploy/kubernetes/README.md` in the package.

**What you will see after the upgrade**

* **Names of other organizations stay private.** People who may see only some of the organizations find only the teams of
  these organizations, their own teams, and the teams that see every organization. People who manage groups, users, settings
  or members, and people who see every asset, still find all teams. The API no longer shows people the names of organizations
  that they may not see, of their assets, assessments, scans and users, or the titles of their findings. A shared dashboard,
  view, report layout or playbook shows who made it only to people who may look that person up.
* **Your own database server**: the upgrade does not change how Yaqiz connects. **Settings › System status** now warns when
  this connection is not encrypted. A new installation with its own database server needs an encrypted connection, unless you
  accept one without encryption on purpose ([Your own PostgreSQL
  server](installation.md#your-own-postgresql-server)).
* **PDF reports**: wide tables get a smaller font or a landscape page and are no longer cut off, and every page of a table
  begins with the names of its columns. Many reports have fewer pages.
* **Controls**: an owner who asks for a control is no longer held up because they once wrote the finding or corrected its
  category.
* **OpenID Connect**: service users can no longer sign in to the web interface this way, and sign-ins are in the audit log.
* **On a phone**, the menu starts as a narrow bar with icons and opens over the page.
* **A virtual machine that you built from an older package**: the upgrade tells you at its end what to change on it, with the
  exact commands. It changes nothing on the operating system by itself.

**For scripts**

* A group that you may not look up gives 404, and a list filter with the ID of a record that does not exist gives an empty
  list instead of error 400. All changes are in the [API overview](automation/04-api.md#new-in-224).

### Going back from 2.2.4

How to go back is described in the installation guide in the package (`docs/on-prem-installation.md`, section 7). To go back
to 2.2.3, your data needs no other step. Unpack the older package with `--no-same-owner`, so that its files belong to root:

```bash
sudo tar xzf yaqiz-2.2.3-onprem.tar.gz --no-same-owner --strip-components=1 -C /opt/yaqiz
```

To go back further, also read [Going back from 2.2.3](#going-back-from-223).

[2.2.4 release notes](https://github.com/0peng/yaqiz-releases/releases/tag/v2.2.4)

## Upgrading to 2.2.3

2.2.3 lets you say who decides about controls. It is a drop-in upgrade from 2.2.2, 2.2.1, 2.2.0 and 2.1.x. Your data,
license and settings are kept. The upgrade makes two changes to the database by itself, which are quick. Run the upgrade as
usual ([installation guide](installation.md#upgrade)):

```bash
cd /opt/yaqiz && sudo ./deploy/upgrade.sh --offline yaqiz-2.2.3-images.tar.gz
```

**What you will see after the upgrade**

* **Who decides.** The dialog **Add control** names the people who can approve the request. When nobody else can, it says
  so before you send the request. *(Changed in 2.2.6: only the page of the request names them, [Upgrading to
  2.2.6](#upgrading-to-226).)*
* **Approval in steps, when you want it.** Under **Settings › System settings**, section **Accepted risks**, a superuser
  can ask the owner of the finding to confirm a control first, and choose who has to approve it, for example AppSec and
  the VAPT lead. Until then, one approval is enough, as before ([Who approves
  controls](administration/07-system-settings.md#who-approves-controls-new-in-223)).
* **My tasks** starts with **Waiting for your decision**: controls to confirm or to approve, and accepted risks to
  approve. Before, they stood at the end, under **No due date**. A request for a control that is switched off, or whose
  findings are all closed, is not listed any more, and neither is your own request for an accepted risk that somebody
  else has to approve.
* **Block self-approval** can be switched off only by a superuser. Before, everybody who may change the system settings
  could do it.
* The page **System settings** saves only what you changed on it. Before, it saved the whole page, so it could undo what
  somebody else had changed since you opened it.
* The permission **Approve or reject accepted risks** is called **Approve or reject accepted risks and controls**. The roles do not change.
* For the approval of a control, two accounts with the same e-mail address count as one person. Somebody with two such accounts can no longer change the address in the profile. An administrator can.
* The audit log also shows who was added to a group or removed from it, changes of the **SSO group mappings**, and when
  somebody set the password of another person.

**For scripts**

* In the answer of `/api/v3/my-work/`, everything that waits for a decision is in the section `decide`, no longer in
  `no_due_date`.
* The answers about controls have new fields, and there is one new call, `confirm/`. A script that approves controls works
  as before until you set up the steps. All changes are in the [API overview](automation/04-api.md#new-in-223).

### Going back from 2.2.3

How to go back is described in the installation guide in the package (`docs/on-prem-installation.md`, section 7).

* **Restore the backup** that the upgrade to 2.2.3 took. Everything is then as it was before the upgrade.
* **Keep the newer data**, when you go back to 2.2.2. It does not know the new settings: one approval is enough again,
  also for requests that wait. It cannot delete a control, an asset, its organization or a user with a confirmation or an
  approval from 2.2.3: it answers with a server error. Switch the control off or deactivate the user instead.

To go back further, also read [Going back from 2.2.2](#going-back-from-222).

[2.2.3 release notes](https://github.com/0peng/yaqiz-releases/releases/tag/v2.2.3)

## Upgrading to 2.2.2

2.2.2 brings controls, which lower the risk of a finding while something else stops the attack, and a new order for
**Fix first**. It is a drop-in upgrade from 2.2.1, 2.2.0 and 2.1.x. Your data, license and settings are kept, and there
is nothing to configure. The upgrade makes one change to the database by itself, which is quick in a large database too.
Coming from an older version, the database changes of 2.1.0 and 2.2.0 also run by themselves. Run the upgrade as usual
([installation guide](installation.md#upgrade)):

```bash
cd /opt/yaqiz && sudo ./deploy/upgrade.sh --offline yaqiz-2.2.2-images.tar.gz
```

**What you will see after the upgrade**

* **Controls.** When a web application firewall or another protective measure blocks an attack on an asset, or makes it
  harder, add it to the finding with **⋯ › Add control…**. After a second person has approved it, the finding stays open
  with a lower risk until an end date. Nothing changes until the first control is approved
  ([Controls](findings/09-controls.md)).
* **No role has to change.** Controls use the permissions of accepted risks: an Analyst can ask for a control, a
  Maintainer or an Owner approves it. **Block self-approval** holds for controls too
  ([Who may do what](findings/09-controls.md#who-may-do-what)).
* **Fix first goes by risk level.** **Findings › Fix first** lists the open findings by risk level: **Urgent** first,
  then **Needs action**, **Medium** and **Low**. Within a level the SLA date decides, the earliest first, so the longest
  overdue finding is on top. Up to 2.2.1 everything past its SLA date came first, whatever its risk, so an overdue Low
  finding stood above an Urgent one that was due the next day. Only the order changes: the findings, their risk and
  their SLA dates stay the same ([The findings lists](findings/01-introduction.md#the-findings-lists)).
* **Two tiles of Home count differently.** **Reduced with controls** counts the open findings with a control in place.
  Up to 2.2.1 it counted the active accepted risks with the decision **Reduce**; the small line below the number still
  names them. **Needs attention**, also as a filter, leaves out findings whose attack a control blocks and whose risk is
  Medium or Low ([Home](reports/01-home-and-posture.md#reduced-with-controls-changed-in-222)).
* **Accepted risks** has a second tab, **Controls**, with all requests and approvals. **My tasks** and the asset page
  have a tab **Controls** too.
* **The menu highlights the list you opened.** Before, it highlighted **Risk accepted** when you opened **Findings ›
  Fixed**, and **Fix first** when you opened **Findings › Open**. The lists themselves were right.

**For scripts, webhooks and playbooks**

* `o=worklist` gives the new order of **Fix first**. If a script needs the order by SLA date alone, use `o=sla_due_date`
  (on `/api/v2/`: `o=sla_expiration_date`).
* The findings **Export** has two more columns at the end, `control_effect` and `risk_without_control`.
* While a control is in place, `risk`, `risk_score` and `priority` of a finding are the lower values, also in the
  filters of widgets, reports and playbooks.
* Alerts about controls use the events of accepted risks. A webhook that gets these events gets them for controls too,
  with the fields `control_use` and `workflow_state`
  ([Alerts about controls](connectors/04-notifications.md#alerts-about-controls-new-in-222)).
* The playbook steps **Change Priority** and **Set Risk** start from the values without a control, and what they set
  stays: a control no longer lowers the risk of that finding
  ([Playbooks and controls](automation/01-triage-rules.md#playbooks-and-controls-new-in-222)).
* A finding that is copied to another asset through the API gets a risk of its own for that asset. Up to 2.2.1 the copy
  kept the risk of the original.

All API changes are in the [API overview](automation/04-api.md#new-in-222).

### Going back from 2.2.2

How to go back is described in the installation guide in the package (`docs/on-prem-installation.md`, section 7).
Versions before 2.2.2 do not know controls, so choose one of these ways:

* **Restore the backup** that the upgrade to 2.2.2 took. Everything is then as it was before the upgrade. Always do this
  when you go back to 2.1.x or earlier.
* **Keep the newer data**, when you go back to 2.2.1 or 2.2.0. Before you go back, switch every control off: open
  **Respond › Accepted risks**, tab **Controls**, and choose **Switch control off…** in the **⋯** menu of each active
  one. Otherwise the findings keep the lower risk until the older version calculates it again. The older version cannot
  delete the assets, findings and users that a control refers to.

[2.2.2 release notes](https://github.com/0peng/yaqiz-releases/releases/tag/v2.2.2)

## Upgrading to 2.2.1

2.2.1 is a maintenance release and a drop-in upgrade from 2.2.0 and 2.1.x. Your data, license and settings are kept, and
there is nothing to configure. It changes no database table; coming from an older version, the database changes of 2.1.0
and 2.2.0 run by themselves. Run the upgrade as usual ([installation guide](installation.md#upgrade)):

```bash
cd /opt/yaqiz && sudo ./deploy/upgrade.sh --offline yaqiz-2.2.1-images.tar.gz
```

**What you will see after the upgrade**

* **Generated reports are kept.** 2.2.0 deletes generated reports that are older than 90 days, for the first time one
  day after it was installed. From 2.2.1 on they stay until somebody deletes them. If you do want old reports to be
  deleted, set a limit in `.env` and run `docker compose up -d`: `YQ_REPORT_RETENTION_DAYS` (for example `90`) is the
  age in days, `YQ_REPORT_RETENTION_MAX` the number of reports to keep for each user. A limit you have already set stays
  as it is. Reports that 2.2.0 has deleted do not come back with the upgrade: generate them again, or take the files
  from a backup made before
  ([How long reports are kept](reports/05-reports-and-schedules.md#how-long-reports-are-kept-changed-in-221)).
* **SAML single sign-on works on a standard installation.** In 2.1.0 and 2.2.0 nobody could sign in with SAML there;
  LDAP and OpenID Connect were not affected. **Settings › System status** now checks the SAML settings and says what is
  wrong with them, for example that the provider's metadata could not be downloaded, and when a sign-in is refused, the
  log of the `api` service says why ([Single sign-on (SAML 2.0)](administration/02-sign-in.md#single-sign-on-saml-20)).

**If you have already set `YQ_SAML_*`,** check these points:

1. The addresses registered at the provider end with a slash: `https://<your site>/saml2/metadata/` and
   `https://<your site>/saml2/acs/`.
2. By default, the provider must sign both its response and the assertion in it. If it can sign only one of them, set
   `YQ_SAML_WANT_RESPONSE_SIGNED=false` or `YQ_SAML_WANT_ASSERTIONS_SIGNED=false`. An answer without any signature is
   refused whatever is set.
3. Yaqiz no longer asks for a *persistent* name ID, which some providers refuse. If yours needs the request, set
   `YQ_SAML_NAME_ID_FORMAT=urn:oasis:names:tc:SAML:2.0:nameid-format:persistent`.

What to enter at Microsoft Entra ID, AD FS, Okta, Google Workspace and Keycloak is in the installation guide in the
package (`docs/on-prem-installation.md`, section 4a).

[2.2.1 release notes](https://github.com/0peng/yaqiz-releases/releases/tag/v2.2.1)

## Upgrading to 2.2.0

**Install 2.2.6 instead.** It has everything that 2.2.0 adds, and it keeps the generated reports that 2.2.0 deletes
after 90 days ([Upgrading to 2.2.1](#upgrading-to-221)). On a server that still runs 2.2.0, set
`YQ_REPORT_RETENTION_DAYS=0` in `.env` and run `docker compose up -d`.

No required configuration change. The upgrade makes its database changes by itself. What is new or works differently
after the upgrade, on 2.2.1 too:

* **SLA alerts come in steps.** While **Notify on SLA breach** is on (**Settings › System settings › SLA & grading**),
  Yaqiz announces an open finding 14 days, 7 days and 1 day before its SLA date, and once more when the date has passed:
  each step once, also when a check was missed. The members of the finding's owner team get the alert directly; without
  an owner team it goes to the people who chose the event under **My alerts**. An asset with **Mute SLA breach alerts**
  gets neither kind. Before, the alerts came three days before the date, also for a muted asset, and the day after it.
  **The first hourly check after the upgrade** therefore announces the findings that are already past their SLA date or
  due within 14 days, in one alert per asset and owner team for each of the two. Other steps can be set through the API
  ([SLA alerts](administration/03-slas-and-prioritization.md#sla-alerts)).
* **Reachability counts for new findings.** An upload records whether the vulnerable code can be reached, when the
  scanner reports it (Snyk, Semgrep, govulncheck, Black Duck) or a tag such as `reachability:reachable` says so. A new
  finding that says nothing about it counts as potentially reachable on an asset marked **Internet accessible**.
  Reachability is a factor of the risk model, so such findings get a slightly higher priority than the same findings got
  before, and findings that the scanner or a tag calls unreachable a lower one. Findings already in Yaqiz keep the value
  they have ([Reachability](administration/03-slas-and-prioritization.md#reachability)).
* **Reports in the background.** **Generate report** no longer waits for the file: the report shows **Queued** and
  **Running** until it is ready, and **Report ready** arrives as an alert. Scripts that download a report right after
  `POST /reports/` must wait until its `status` is `done` ([REST API](automation/04-api.md#new-in-220)). Reports can
  carry your logo and an accent color (**Settings › System settings › Banners**), and their charts are drawn as bars and
  lines ([Reports and schedules](reports/05-reports-and-schedules.md)).
* **Bulk actions on everything a filter finds.** On the findings list, tick the whole page and click **Select all …
  matching**: the bulk action then covers up to 50,000 findings
  ([Select all matching findings](findings/02-statuses.md#select-all-matching-findings)). A bulk change by `filters`
  through the API covers as many (before, the first 5,000).
* **Saved views.** **Views** above the findings list saves the filters, the sort, the columns and the page size under a
  name, for yourself or for one of your teams ([Saved views](findings/06-filters-and-views.md#saved-views)).
* **Custom formats** read Excel files, turn the values of a status column into open, fixed or false positive, and can
  change a value while it is read ([Custom formats](import/04-universal-parser.md)).
* **Connected tools try again.** With most connectors, a request that times out or gets HTTP 429, 502, 503 or 504 is
  sent up to three times before the sync fails ([Scanner connectors](connectors/02-scanner-connectors.md)).
* **Health checks and logs.** `/api/v3/liveness/` and `/api/v3/readiness/` join `/api/v3/health/`, and the Helm chart
  uses them
  ([Addresses for a monitoring system](administration/06-system-status-and-audit.md#addresses-for-a-monitoring-system-new-in-220)).
  `YQ_LOG_FORMAT=json` in `.env` writes the log of the `api` service as JSON, and `YQ_LOG_SYSLOG` also sends it to a
  syslog server; without them the logs stay as they are ([Server commands](support/01-server-commands.md), section 4).
* **Why a finding has its score.** `GET /api/v3/findings/{id}/explain/` answers every factor of the priority, and an
  SSVC decision (Track, Track*, Attend or Act) next to it
  ([API queries](support/03-api-queries.md#how-a-findings-score-was-reached-new-in-220)).
* The optional feature **AI assistant**, which had no function, is no longer listed under **Settings › Optional
  features**.

Reload browser tabs that were open during the upgrade.

[2.2.0 release notes](https://github.com/0peng/yaqiz-releases/releases/tag/v2.2.0)

## Upgrading to 2.1.0

No required configuration change. The upgrade makes its database changes by itself. For SAML single sign-on install
2.2.1 or later: on a standard installation of 2.1.0 or 2.2.0 a sign-in could not complete. What is new or works
differently after the upgrade:

* **A scan update follows the state in the report.** When the report itself marks a finding as fixed, a false positive
  or not open, the update closes the finding, or leaves it closed; before, it stayed open or was reopened. A fixed
  finding that the report lists as open is reopened, as before, unless you chose **Do not reopen**. In a **Generic
  findings file**, a **Status** column with words such as Open, Closed, Fixed or False positive is read this way too
  ([Updating a scan](import/05-reimport.md#when-the-report-says-what-is-fixed-new-in-210)).
* **Inactive findings are reopened too.** When the report lists a finding as open that you set to **Inactive**, the
  update now reopens it; before, it stayed inactive. To keep such a finding closed, mark it as a false positive or out
  of scope, or accept its risk, before the next update of its scan
  ([How findings are matched](import/05-reimport.md#how-findings-are-matched)).
* **Preview changes** on **Upload scan** shows what a report would create, update, close or reopen, and changes nothing
  (reports up to 8 MB; `dry_run` in the API)
  ([Preview changes](import/02-one-or-many-assets.md#preview-changes-new-in-210)).
* **Fix first** in the **Findings** menu lists the open findings in the order to fix them: past their SLA date first,
  then due within 14 days, then the others, each by risk. *(Changed in 2.2.2: by risk level first,
  [Upgrading to 2.2.2](#upgrading-to-222).)*
* **Retest.** **Request retest** in a finding's **⋯** menu asks a colleague to check the fix. A result of **Pass**
  closes the finding, **Fail** leaves it open. The tester gets a **Retest requested** alert
  ([Retest a fix](findings/02-statuses.md#retest-a-fix)).
* **PDF reports**, next to HTML, CSV, Excel and JSON ([Reports and schedules](reports/05-reports-and-schedules.md)).
* **SSO group mappings** (**Settings › SSO group mappings**, permission **Manage groups**) put the members of a group at
  your identity provider or directory into a Yaqiz team at each sign-in, for SAML, OpenID Connect and LDAP, and take
  them out again. Nothing changes until you add a mapping
  ([SSO group mappings](administration/02-sign-in.md#sso-group-mappings-new-in-210)).
* **Total findings** and **Remediated** are shown on the pages of organizations and assessments, next to the open count.

Reload browser tabs that were open during the upgrade.

[2.1.0 release notes](https://github.com/0peng/yaqiz-releases/releases/tag/v2.1.0)

## Upgrading to 2.0.4

No configuration change and no database change: run the upgrade as usual
([installation guide](installation.md#upgrade)). What works differently after the upgrade:

* **Clearer license messages.** When Yaqiz cannot check its license, for example because the installation is damaged,
  **Settings › License** and **Settings › System status** say so
  ([License](administration/05-license.md#the-license-page)).
* **Settings › License** warns when the **Installation ID** of this installation is no longer the one recorded first,
  for example after a database was restored onto new infrastructure. Compare it with the installation your license
  names.

[2.0.4 release notes](https://github.com/0peng/yaqiz-releases/releases/tag/v2.0.4)

## Upgrading to 2.0.3

2.0.3 is a security release, recommended for every installation. No configuration change and no database change: run the
upgrade as usual ([installation guide](installation.md#upgrade)). What works differently after the upgrade:

* **Changing your password ends your API token.** When you change your own password under **Profile**, your API token
  stops working. Create a new one and store it in every script that used the old one
  ([API tokens](automation/03-api-tokens.md#revoke-a-token)). The tokens of service users are not affected.
* **Relaxing sign-in settings needs a superuser.** Everyone who may edit the system settings can still make sign-in
  stricter. Only a superuser can turn **1.x API for scripts (/api/v2/)** or **Allow password sign-in** on again, lower
  **Minimum password length**, or lengthen or turn off **Sign out after inactivity**
  ([Who can relax these settings](administration/02-sign-in.md#who-can-relax-these-settings-changed-in-203)).
* **People and teams of your directory only.** Where people are limited to their own organizations, the assignee, the
  reviewers, the owner team, the contacts of an asset and the owner of an assessment or scan can only be people and
  teams they may look up. If your installation does not limit people, nothing changes.
* **More attempts count.** Wrong current passwords when changing a password, and wrong codes when managing two-step
  verification, count toward the lock of the account, as at sign-in. Browsers that signed in before the upgrade are
  recognized again after their next sign-in; from then on, a password change and **Unlock** also end this recognition.
* **Incoming webhooks** answer at most 120 calls a minute from one address; further calls get `429 Too Many Requests`.
  Set another rate with `YQ_WEBHOOK_RATE` in `.env` (for example `300/min`).
* Whether an account has an API token, and since when, is shown only to those who may manage that account.

[2.0.3 release notes](https://github.com/0peng/yaqiz-releases/releases/tag/v2.0.3)

## Upgrading to 2.0.2

2.0.2 is a maintenance release and a drop-in upgrade from 2.0.1. Your data, license and settings are kept; there are
no data or configuration changes. Run the upgrade as usual ([installation guide](installation.md#upgrade)):

```bash
cd /opt/yaqiz && sudo ./deploy/upgrade.sh --offline yaqiz-2.0.2-images.tar.gz
```

**What you will see after the upgrade**

* **Accept or reject findings one by one.** On a pending risk acceptance, an approver can **Accept** or **Reject** each
  finding on its own, as well as **Approve remaining** and **Reject remaining** in the header. Accepting a finding risk
  accepts it straight away and records the approver; rejecting one sends it back to open. The request resolves on its
  own once every finding has been decided — **Active** if any was accepted, **Rejected** if none. Accepting is still an
  approval, so the requester cannot accept their own request's findings while **Block self-approval** is on
  ([Accepted risks](findings/04-risk-acceptances.md)).
* **A tidier Accepted risks queue.** **Respond › Accepted risks** shows the live states — **Pending approval**,
  **Active** and **Expired** — by default; **Rejected** and **Revoked** requests are shown when you select them under
  **State**. The API is unchanged and still returns every state.
* **A configurable API documentation page.** The server setting `YQ_API_DOCS` chooses what `/api/v3/docs/` serves:
  `swagger` (the default, with *Try it out*), `redoc` (a read-only reference) or `off` (no documentation or schema
  page). It changes only the documentation page, which only people who are signed in can open
  ([REST API](automation/04-api.md#new-in-202)).
* **A clearer API token page.** The token page explains that the characters it shows are only a fingerprint: the full
  token is shown once, with a copy button, when it is created or replaced, and cannot be retrieved afterwards. How
  tokens are stored has not changed ([API tokens](automation/03-api-tokens.md)).

**Kubernetes (optional).** Alongside the single-host Docker Compose install, which stays the default and fully
supported, the package now ships a Helm chart under `deploy/kubernetes/` for running Yaqiz on a cluster, with
horizontal scaling, self-healing and rolling upgrades. It uses the same images and `YQ_*` settings. See
[Installation › Kubernetes](installation.md#kubernetes) and `deploy/kubernetes/README.md` inside the package.

## Upgrading to 2.0.1

2.0.1 is a maintenance release and a drop-in upgrade from 2.0.0. Your data, license and settings are kept; there are
no data or configuration changes. Run the upgrade as usual ([installation guide](installation.md#upgrade)):

```bash
cd /opt/yaqiz && sudo ./deploy/upgrade.sh --offline yaqiz-2.0.1-images.tar.gz
```

**What you will see after the upgrade**

* **The API documentation page opens again.** In 2.0.0 the built-in reference at **Settings › API** (`/api/v3/docs/`)
  showed a blank page, because the page's content security policy blocked the script it loaded; it now loads that
  script from the server and opens under the same policy. Only people who are signed in can open it.
* **@-mentions in finding notes.** Typing **@** in a note suggests the people you can mention and inserts the one you
  pick, so the mention reaches a real user, who is notified. Service accounts, such as scanners that only file
  findings, are not suggested ([Triage findings](findings/01-introduction.md)).
* **A clearer API reference.** The `/api/v3/` reference describes the API in plain language — a short summary for every
  operation, descriptions that name the real fields and permissions, and operations grouped under the menu names the
  web app uses. The API itself is unchanged, so scripts need no changes ([REST API](automation/04-api.md#new-in-201)).
* **Smaller fixes in the web app.** The automation editor's link to a playbook's past runs reads **Run history**, and
  its webhook trigger is named **Incoming webhook** throughout; the vulnerability routing note refers to **Playbooks**;
  the **Payload format** option is shown for every integration that posts a Yaqiz payload (a generic webhook,
  ServiceNow and Linear); and the asset-import dialog for bulk changes lists the columns it accepts (`risk_model`,
  `sla_policy`).

## Upgrading to 2.0.0

2.0.0 is a major release. The menu has a new order and new names, three built-in roles are renamed, every accepted
risk now goes to an approver, and scripts get an API with Yaqiz's own names under `/api/v3/`. Your data, license and
settings are kept, and scripts written for 1.x keep working. No configuration change: run the upgrade as usual. It
takes a backup first and makes its database changes by itself ([installation guide](installation.md#upgrade)):

```bash
cd /opt/yaqiz && sudo ./deploy/upgrade.sh --offline yaqiz-2.0.0-images.tar.gz
```

**What you will see after the upgrade**

The menu has six sections: **Workspace**, **Findings**, **Respond**, **Scope**, **Intake** and **Settings**.

| 1.1.30 | 2.0.0 |
|---|---|
| Sections **Overview**, **Act**, **Inventory**, **Connect** | **Workspace**, **Respond**, **Scope**, **Intake**; the findings lists have a section of their own, **Findings** |
| **Insights** | **Statistics**; its pages keep their names |
| **My work** | **My tasks** |
| **Reporting › Generated**, **Templates**, **Schedules** | **Reports › Created**, **Layouts**, **Scheduled** |
| **Triage engine › Rules**, **Runs**, **Deliveries**, **Webhook receivers** | **Playbooks › Playbooks**, **Run history**, **Outbox**, **Incoming webhooks** |
| **Risk acceptances** | **Accepted risks** |
| **Assets › Hierarchy**, **Change plans**, **Needs attention** | **Assets › Structure**, **Bulk changes**, **Missing context** |
| **Components**, **Locations** | **Libraries**, **Footprint** |
| **Connect › Upstream**, **Downstream** | **Intake › Connected tools**, **Respond › Ticketing** |
| **Connect › Upload › Upload scan**, **Custom formats** | **Intake › Upload scan**, **Custom formats** |
| **Connect › Upload › Scan history** | Gone from the menu: it was the same page as **Scope › Scans** |
| **Feature flags**, **Data model** | **Optional features**, **Lists & fields** |
| **Matching configuration**, **Dedupe pools**, **Mitigation policies**, **Finding enrichment** | **Match rules**, **Duplicate groups**, **Fix guidance**, **Auto-enrichment** |
| **Notifications › Personal**, **System**, **Webhooks** | **Notifications › My alerts**, **Team alerts**, **Outbound webhooks** |
| Roles **Reader**, **API_Importer**, **Writer** | **Viewer**, **Uploader**, **Analyst** |
| Risk band **Needs Action** | **Needs action** |
| Fix guide **General Mitigation Policy** | **General fix guide**, unless you renamed it |
| **Accept risk (quick)**, **Add to accepted risk…** | **Submit risk acceptance…** (see **Accepted risks** below) |

The pages use the same words inside: a playbook (was a rule), a report layout (was a template), an accepted risk, a
library, a bulk change (was a change plan), a duplicate group, a fix guide, team alerts. Messages, alert titles and
permission descriptions follow. **Vulnerability explorer**, **Advisories**, **Advisory feeds** and **Root causes** keep
their names, and so do the roles **Maintainer** and **Owner**. What each role may do does not change, and every
membership keeps its role. Scripts that look up a built-in role by its name must use the new name, on `/api/v2/` too.

**Settings › Optional features** names the features as the menu does: Triage Engine, Locations, Upstream Connectors,
Remediation Center and Dedupe Pools are **Playbooks**, **Footprint**, **Connected tools**, **Fix campaigns** and
**Duplicate groups**, and the others are in sentence case (**Root cause correlation**, **Custom fields**, **AI
assistant**). A name you changed yourself stays. Risk Acceptance Approvals is no longer listed: approval is always
required. Three settings that nothing used are gone from **Settings › System settings** and the API: false positive
history, retroactive false positive history and the product grade switch.

**Browser addresses.** The addresses of the pages do not change (`/rules`, `/risk-acceptances`, `/integrations` …), so
bookmarks keep working. Links with 1.x filters, such as `/findings?test=12&verified=true` in an e-mail, open the same
list: the web app changes them to the v3 names (`/findings?scan=12&confirmed=true`).

**Custom roles.** A custom role that is already called **Viewer**, **Uploader** or **Analyst** is renamed to
`<name> (custom)`, for example **Viewer (custom)** (**Viewer (custom 2)** if that name is taken too), so that the
built-in role can take the name. The upgrade prints each rename and the audit log records it. Its people and groups keep
it.

**Scripts and CI pipelines keep working.** The upgrade turns the 1.x API for scripts on, so scripts that call
`/api/v2/` with an API token, and `POST /api/v2/api-token-auth/`, work as before. `/api/v3/` offers the same calls with
the names the app uses: `assessments/` and `scans/` instead of `engagements/` and `tests/`, `upload/` and
`upload/update/` instead of `import-scan/` and `reimport-scan/`, `upload_format` instead of `scan_type`, `confirmed` and
`fixed` instead of `verified` and `mitigated`, and so on. Its documentation is at `/api/v3/docs/`, and a 1.x name sent
to `/api/v3/` is refused with a 400 that names the v3 name. Your API tokens work on both. To move:

1. Change each script with the tables of **Moving scripts to /api/v3/** in the
   [2.0.0 release notes](https://github.com/0peng/yaqiz-releases/releases/tag/v2.0.0) ([REST API](automation/04-api.md#new-in-200)).
   A script gets a token from **Profile › API token** or with `POST /api/v3/auth/token/`.
2. Watch **Settings › System status**: its check **1.x API for scripts** says how many script calls `/api/v2/` answered
   in the last 30 days and who called last.
3. When no script calls it any more, turn **1.x API for scripts (/api/v2/)** off under **Settings › System settings ›
   API**. A request to `/api/v2/` with an API token, and `POST /api/v2/api-token-auth/`, are then refused with
   `410 Gone` and the code `legacy_api_off`, and System status counts the refused calls. Turn the switch on again if a
   forgotten script still needs it.

The web app, `/api/v2/health/` and incoming webhooks (`/api/v2/hooks/…`) work whether the switch is on or off; the
health check is also at `/api/v3/health/`. On `/api/v3/`, the audit log, finding history, the Statistics and Home
counts, saved filters and custom Statistics widgets use the v3 names too; `/api/v2/` shows them as before. A new
installation starts with the 1.x API off.

**Findings export.** The CSV, JSON and Excel files of **Export** on the findings list use new column names:
`asset_name`, `organization_name`, `assessment_name`, `upload_format`, `sla_due_date`, `sla_days_left` and
`remediation` (before: `asset`, `organization`, `engagement`, `scan_type`, `sla_expiration_date`, `sla_days_remaining`
and `mitigation`). Update anything that reads these files. `GET /api/v2/findings/export/` keeps the 1.x columns.

**Accepted risks.** A risk is accepted in one way only: **Submit risk acceptance…**, on a finding's **⋯** menu, in the
**Bulk actions** of the findings list (for the selected findings of one asset), on an asset's page and on **Accepted
risks**. The request goes to an approver, someone with the permission **Approve or reject accepted risks** such as a
Maintainer, and its findings are risk accepted once it is approved. While **Block self-approval** is on in **Settings ›
System settings** (the default), the person who submits a request cannot approve it. **Accept risk (quick)**, **Add to
accepted risk…** and the asset setting **Allow quick acceptance** are gone; **Allow acceptance with approval** is called
**Allow risk acceptance**. What the upgrade does:

* Findings accepted quickly before the upgrade stay risk accepted; nothing about them changes. No accepted risk lists
  them. To put one through approval, use **Unaccept risk** on it, then submit a risk acceptance.
* Pending risk acceptances stay pending, and approved ones stay approved.
* Quick acceptance is turned off on every asset, so it also stays off if you go back to 1.1.x.
* **Playbooks**: the step **Accept Risk** is called **Add to Accepted Risk** and needs the risk acceptance to add the
  findings to. Until you choose one in each playbook that has the step, the step does nothing and the run reports it,
  and the playbook cannot be saved.
* **Scripts**: `POST findings/<id>/accept-risk/` answers `410 Gone`, and a bulk edit with `"risk_accept": "accept"` or
  the status `risk_accepted` is refused. Submit a risk acceptance with `POST /api/v3/risk-acceptances/` instead: it is
  created **Pending approval**. Assets no longer have `simple_risk_acceptance`.

**Webhooks: a payload format.** Outbound webhooks (**Notifications › Outbound webhooks**) and generic-webhook ticketing
(**Respond › Ticketing**) have a **Payload format**. Those that exist before the upgrade keep **1.x**, which sends the
event names of 1.x; new ones start with **2.0**. Switch each one to **2.0** once its receiver understands the new names:

| 1.x | 2.0 |
|---|---|
| `engagement_added` | `assessment_added` |
| `test_added` | `scan_created` |
| `close_engagement` | `assessment_closed` |
| `upcoming_engagement` | `assessment_upcoming` |

The event name is in the payload's `event` and in the `X-Yaqiz-Event` header. In the 2.0 format, a generic-webhook
ticket names its bundle `bundle` (`finding_group` in 1.x).

**Playbook files.** **Export** on a playbook saves `<name>.yaqiz-playbook.json` in the format `yaqiz-playbook/v1`, with
the v3 names. **Import** takes these files and the `yaqiz-rule/v1` files exported from 1.x.

**Locked accounts.** **Settings › Users** marks an account that is locked after failed sign-ins **Locked**, and
**Unlock** on the user's page lifts the lock, for every address at once; `manage.py unlock_account` on the server still
works. Browsers that signed in to an account before the upgrade are recognised again only after their first successful
sign-in on 2.0.0. Until then, while the account is locked after failed sign-ins from many addresses, they cannot sign
in to it either: **Unlock** it if the attempts were the user's own.

**Log parsers.** If you read the API's logs with a tool, the lines now start with the level and the logger name, for
example `ERROR django.request: Internal Server Error`. `./deploy/status.sh` lists only real errors under "Errors in the
last 30 minutes", or "none".

**Going back to 1.1.x** works as before: extract its package over the installation folder and run its
`./deploy/upgrade.sh --no-build` (`docs/on-prem-installation.md`, section 7, in the package). 1.x then lists its
built-in roles Reader, API_Importer and Writer next to Viewer, Uploader and Analyst, and adds its fix guide **General
Mitigation Policy** again. The next upgrade to 2.0.0 merges them back into the 2.0 ones, with the people, groups and
findings that use them; the audit log records each merged role. To undo every change of the upgrade instead, restore
the backup it took.

Reload browser tabs that were open during the upgrade.

[2.0.0 release notes](https://github.com/0peng/yaqiz-releases/releases/tag/v2.0.0)

## Upgrading to 1.1.30

1.1.30 brings back two names that 1.1.29 changed, the asset **Grade** (A–F) and **Deduplicate findings**, and deleting
findings now also clears the locations that only they reported. No configuration change. Back up before you upgrade, as
for every release, then run the upgrade as usual; it makes these changes by itself
([installation guide](installation.md#upgrade)):

```bash
cd /opt/yaqiz && sudo ./deploy/upgrade.sh --offline yaqiz-1.1.30-images.tar.gz
```

**What you will see after the upgrade**

| 1.1.29 | Now |
|---|---|
| Health (0–100, coloured by its band) | **Grade** (A–F). The score from 0 to 100 shows when you point at the grade, for example "Grade B, score 72/100" |
| No health score | **Not graded** (shown as —) |
| Health band filter (Green, Lime, Yellow, Orange, Red) | **Grade** filter (A, B, C, D, F) |
| **Settings › System settings › SLA & health**: **Asset health**, **Score bands** | **SLA & grading**: **Asset grading**, **Grade thresholds (minimum score)** |
| Only confirmed findings count towards health | Only confirmed findings count towards grades |
| Spot duplicates | **Deduplicate findings** |
| Widget editor and report **Chart** block: **Tool**, **Tool category** | **Scanner**, **Scanner category**, as the lists and filters already said |
| Report findings table: column **Tool** | Column **Scanner** |
| **My work**: **Assigned to Me**, **Approval Requested**, **Due in 7 Days** … | **Assigned to me**, **Approval requested**, **Due in 7 days** … |

The other names of 1.1.29 stay, for example **Prune old duplicates**, **Remember false positives** and **Keep at most**.
A few messages, page titles and breadcrumbs that 1.1.29 missed now use the menu's names too, for example **Settings ›
System settings**, **Triage engine**, **Advisory feeds** and **End of support (EOS/EOL)**. Saved widgets and reports keep
working: only the words change, not the keys they store. Coming from 1.1.28 or earlier, you never see the
health score: the grade and **Deduplicate findings** keep the names you know, and the rest of
[Upgrading to 1.1.29](#upgrading-to-1129) applies.

**Asset list export.** The **CSV (page)** export of the asset list has the `grade` column (A–F) again, in place of the
`health` column of 1.1.29. Update anything that reads that file. Coming from 1.1.28 or earlier, the column stays
`grade`: nothing to change. The API still returns `grade` and `grade_numeric`, unchanged.

**Reports.** The **Assets** table of a report shows the grade (A–F) in a column called **Grade**, and **Not graded** for
an asset that has not been scanned yet. The JSON of a report has the letter in `grade` again, not the score.

**Starter dashboard.** The two asset tables of the starter dashboard **Default Dashboard** get their earlier titles
back, **Top 10 Graded Assets** and **Bottom 10 Graded Assets** (1.1.29: **Healthiest 10 Assets** and **Least Healthy 10
Assets**), unless you renamed them yourself. Copies of the dashboard are not changed.

**Locations left by earlier deletes.** From 1.1.30, deleting findings (one, several selected, or with their scan or
assessment) also removes the asset's locations (host names, IP addresses, URLs) that no remaining finding of the asset
reports. Locations from the asset inventory (change plans) and locations added through the API stay, and merging findings is
unchanged. The upgrade does not remove the locations that deletes before 1.1.30 left on assets. To list them:

```bash
cd /opt/yaqiz && sudo docker compose exec api python manage.py prune_location_links
```

The list shows each asset with the locations that none of its findings report. Nothing is changed. A location that
someone added to an asset through the API before 1.1.30 looks the same as a leftover, so check the list first. To remove the
links listed, run the command again with `--apply` (add `--asset <id>` to limit it to one asset). The locations
themselves stay, with any other assets they belong to
([Server commands](support/01-server-commands.md#3-management-commands-inside-the-api-container)).

[1.1.30 release notes](https://github.com/0peng/yaqiz-releases/releases/tag/v1.1.30)

## Upgrading to 1.1.29

1.1.29 gives Yaqiz its own words throughout: pages, menus, forms, filters, e-mails, reports, Insights and browser
addresses. Nothing is removed and no data is lost. No configuration change: run the upgrade as usual
([installation guide](installation.md#upgrade)):

```bash
cd /opt/yaqiz && sudo ./deploy/upgrade.sh --offline yaqiz-1.1.29-images.tar.gz
```

**What you will see after the upgrade**

| Before | Now |
|---|---|
| Engagement / Engagements | Assessment / Assessments |
| Test (the result of one scan upload) | Scan |
| Test type | Scanner |
| Import scan / Reimport | Upload scan / Update scan |
| Import History | Scan history |
| Universal Parsers | Custom formats |
| Finding Groups / Finding Templates | Bundles / Write-ups |
| Prioritization Engines / Note Types | Risk models / Comment types |
| Active / Verified / Mitigated | Open / Confirmed / Fixed |
| Under review / Under defect review | In review / Fix in review |
| Mitigation | How to fix |
| Hash code | Fingerprint |
| Grade (A–F) | Health (0–100) |
| Risk decision Mitigate | Reduce |
| Insights pages Executive / Program / Remediation / Tool / Priority | Leadership / Coverage / Fix progress / Sources / Risk |

The release notes on the [Releases page](https://github.com/0peng/yaqiz-releases/releases) list every renamed field,
option and setting. The menus use sentence case, for example **Audit logs** and **Matching configuration**.

**Browser addresses.** Pages moved to new addresses, for example `/assessments`, `/scans`, `/upload`,
`/custom-formats`, `/bundles` and `/write-ups`. Old addresses, bookmarks and links in older e-mails open the new page.

**One name per scanner.** Each scanner now appears once, with its product's name: for example **Trivy**, **ZAP**,
**Semgrep**, **Tenable (Nessus, Tenable.io, Tenable.sc)**, **SARIF (any tool)** and **Generic findings file**. During
the upgrade:

* scans recorded under an earlier name move to the scanner's one entry, with their findings and history;
* saved filters, triage rules and dashboards that named a scanner follow it to its new name;
* a matching setup you changed for a scanner is kept;
* custom formats are renamed "*name* (custom format)", for example **Payroll audit (custom format)**.

**Stored values that merge.** These cannot be told apart again after the upgrade (the upgrade's backup keeps the old
data):

* assessment statuses **Scheduled** becomes **Planned**; **Blocked** and **Waiting for Resource** become **On hold**;
* assets that **Run on** the built-in option **Web service** move to **API or web service**.

Built-in options and Insights pages are renamed only if you have not renamed them yourself.

**Uploads from scripts and pipelines need no change.** The API keeps its paths (`/api/v2/engagements/`,
`/api/v2/import-scan/` …), its field names and the values a script sends. Earlier scanner names still upload:
`scan_type=Trivy Scan` lands on **Trivy**, and `/api/v2/scan-types/` lists the new names with the earlier ones as
`aliases`. The finding status filters (`status_any` and the others) accept both the earlier and the new words. A
triage rule condition written with an earlier scanner name still matches.

**Some values the API sends back change.** Check scripts that compare them:

* a finding's `display_status` and its status history use the new words: `Open`, `Fixed`, `In review`,
  `False positive`, `Out of scope`, `Risk accepted` (before: `Active`, `Mitigated`, `Under Review` …);
* scanner names are the single new names: a scan uploaded as `Trivy Scan` comes back with `"scan_type": "Trivy"`;
* assessment statuses: `Scheduled` is stored as `Not Started`, and `Blocked` and `Waiting for Resource` as `On Hold`;
* the messages of refusals and alerts use the new words, and `url` and `link` fields point to `/assessments/<id>`
  and `/scans/<id>`.

[API queries](support/03-api-queries.md) shows the answers of today's version, on `/api/v3/` since 2.0.0.

**One export changes.** The **CSV (page)** export of the asset list has a `health` column (the score, 0–100) in place
of `grade` (the letter A–F). Update anything that reads that file. The API still returns `grade` and `grade_numeric`.
1.1.30 brings `grade` back: going straight to 1.1.30 or later, change nothing
([Upgrading to 1.1.30](#upgrading-to-1130)).

## Upgrading to 1.1.28

1.1.28 also brings the changes of 1.1.27, which was not released on its own: the asset category, and renaming,
deleting and restoring dashboards ([Upgrading to 1.1.27](#upgrading-to-1127)). **Who counts as the owner of a
vulnerability changes**, so read this section before you upgrade.

No configuration change: run the upgrade as usual ([installation guide](installation.md#upgrade)):

```bash
cd /opt/yaqiz && sudo ./deploy/upgrade.sh --offline yaqiz-1.1.28-images.tar.gz
```

**What the upgrade changes in the database.** The changes run by themselves while Yaqiz starts. Large tables are read
and updated in batches, so they are never locked for long:

* **Asset category** (from 1.1.27): every asset gets a **Category**, worked out from its asset type and operating
  system, 2,000 assets at a time. None is set by hand yet ([The asset
  category](assets/01-introduction.md#the-asset-category-new-in-1128)).
* **Built-in dashboards** (from 1.1.27): two small changes let superusers rename and delete them.
* **Owners of assets**: new columns for the **Database owner**, the **Business owner** and where each owner came from,
  and the list of default owner rules, which starts empty: no rule is created. The server owners and application
  owners your assets already have are recorded as **Set by hand**, in one quick update.
* **Vulnerability routing**: a **Database** route to a team (the 1.1.24 default) becomes a route to the **Database
  owner**, with that team as its **If nobody can take it** team; with no team chosen, the team called **Database
  team** stays the fallback. Every other route is kept as it is.
* **Vulnerabilities without an owner**: those with neither an owner team nor an assignee are marked **Not set** under
  **Owner set**, 50,000 at a time, so that routing can reach them again. Those whose owner was deleted earlier get an
  owner at the next change on their asset, at the next **Apply**, or with **Give them an owner** on **Inventory ›
  Assets › Data Quality**.
* **Code and dependency scanner findings**: the open findings of SAST, SCA, secrets, IaC, code, dependency and
  container tools whose category was worked out automatically are classified again, 10,000 at a time. Some become
  **Application**: "redis-py" or "react-router" in an SCA finding is a library of your application, not a database or
  a router. A category set by hand is kept, and closed findings keep theirs. Nothing is routed then: these findings
  keep their owners until the next **Apply** or a change on their asset. With the default routes, those whose owner
  was not set by hand then go to the **Application owner** instead of the server owner or the database owner
  ([Categories](findings/01-introduction.md#categories)).
* **Ownership dashboard and connectors**: the built-in **Ownership** dashboard gets its new numbers (see below), and
  connector records get a column for owner problems.

**How long it takes.** On a test server, marking 300,000 vulnerabilities without an owner took about 20 seconds, and
classifying 150,000 open code-scanner findings again about 15 seconds. Plan for one to two minutes per million
vulnerabilities for each of these two steps; the other changes take seconds. Yaqiz opens once they are done.

**The upgrade changes no vulnerability's owner and no asset's owner roles.** From then on, whenever routing runs (a
new or reopened vulnerability, a change of an asset's owners or of who can see the asset, **Apply**), a vulnerability
goes only to an owner who can see it ([Vulnerability routing](administration/10-vulnerability-routing.md)):

* a team route, an **If nobody can take it** team and the **Database team** are used only when that team can see the
  asset and its vulnerabilities;
* a role nobody can take, with no usable fallback team, leaves a routed vulnerability with **No owner**; until 1.1.26
  it kept the owner it had;
* for **Database**, a route to **A team** with no team chosen still means the team called **Database team**;
* owners set by hand are kept by routing, but are removed, with a note on the vulnerability, when an access change
  made after the upgrade means they can no longer see it; the vulnerability is then routed again. Owners stored before
  the upgrade who cannot see their vulnerabilities are left as they are: **Inventory › Assets › Data Quality** counts
  them, and its **Check owners** removes them and routes those vulnerabilities again
  ([Fixes](assets/09-data-quality.md#fixes)).

Saving the routes still changes only where new vulnerabilities go. **Apply** now runs in the background: the page
shows **Updating owners…** and then the result.

**Ownership is now only the owner team and the assignee.** Members of an asset or an organization no longer own its
vulnerabilities: membership gives access, not ownership. A person owns what is assigned to them, and what one of their
teams owns while nobody is assigned; a team owns what it is the owner team of, and what is assigned to one of its
members while no team owns it. A vulnerability with neither has **No owner**. This holds in the **Owner** and
**Group** filters of the findings and asset lists, the Insights pages, dashboards, reports, triage-rule scopes and
**My Work** ([Owner and group](assets/04-owners-and-members.md#owner-and-group-whose-work-is-it)). So **triage rules,
report schedules and widgets that filter by Owner or Group match fewer vulnerabilities**: those that only the members
of their asset or organization owned now count as **No owner**. On screen:

* **Home**: **Critical / High, unassigned** is now **Critical / High, no owner**: no owner team and no assignee. A
  vulnerability with an owner team and nobody assigned is no longer counted there
  ([Snapshot](reports/01-home-and-posture.md#snapshot)).
* **Ownership** dashboard: **Unassigned Critical and High** becomes **No owner — Critical and High** if you kept that
  number as shipped, and four numbers are added once: **Assets without a server owner**, **Databases without a
  database owner**, **Applications without an application owner** and **Open vulnerabilities with no owner**. A
  deleted Ownership dashboard gets them too and stays deleted; **Restore built-in dashboards…** brings back the 1.1.28
  board. Copies are not changed ([The Ownership dashboard](reports/03-dashboards.md#the-ownership-dashboard)).
* **My Work**: **Unassigned urgent findings** is now **Urgent findings without an owner**, and the new section
  **Unclaimed team work** lists what your teams own and nobody has taken yet ([My
  Work](reports/01-home-and-posture.md#my-work)).
* **Inventory › Assets › All**: **Assign owner…** is now **Give access…**, and the same dialog can also remove access
  ([Give access…](assets/04-owners-and-members.md#give-access-a-role-on-many-assets-at-once)).
* The asset form: **People** is now **Contacts (information only)**: the technical contact, the team manager and the
  asset manager are for information and own nothing.
* A user's page: the **Active** checkbox is gone; use **Deactivate** and **Reactivate**
  ([Users](administration/01-users-groups-roles.md#users)).
* **Settings › Risk & Matching › Vulnerability routing**: the **Database** row goes to the **Database owner**, and
  each owner role has an **If nobody can take it** team.

**Column choices** on **Inventory › Assets › All**, **Inventory › Endpoints › All** and an organization's **Assets**
tab are kept. New columns are added: **Business owner** everywhere, and **Server owner** and **Application owner** on
the asset list and an organization's **Assets** tab. **Asset manager** is now hidden by default; if you opened the
asset list or an organization's **Assets** tab before, turn it off under **Columns**.

**Action needed after the upgrade.**

1. **Give the route teams access.** Open **Settings › Risk & Matching › Vulnerability routing** and note every team it
   names: a team route, an **If nobody can take it** team, and the **Database team**. Each needs access of its own to
   the assets it handles, with a role that can see assets and vulnerabilities: a membership of the team on the
   organization (the organization's **Members** tab) or on the assets (**Give access…**), or a global role of the
   team. What its members can see does not count. Or choose a fallback team that has access. Otherwise the
   vulnerabilities nobody can take get no owner the next time they are routed ([Vulnerability
   routing](administration/10-vulnerability-routing.md)).
2. **Set the owners of your assets.** Give your assets their **Server owner**, **Database owner** and **Application
   owner** by rule under **Settings › Risk & Matching › Default owners** ([Default
   owners](administration/11-default-owners.md)), with **Bulk edit…** on **Inventory › Assets › All**, or with a
   change plan ([Owner columns](assets/02-hierarchy-and-change-plans.md#owner-columns)). Each team or person must be
   able to see the assets: give access first with **Give access…** where needed ([Give
   access…](assets/04-owners-and-members.md#give-access-a-role-on-many-assets-at-once)). Then open **Inventory ›
   Assets › Data Quality** and work through what it lists ([Work through the
   checks](assets/09-data-quality.md#work-through-the-checks)).
3. **Read the routing preview before you apply.** On **Vulnerability routing**, the **Open vulnerabilities** card says
   "N vulnerabilities get a new owner; M lose their routed owner (nobody can take them)". If M is larger than you
   expect, give the teams access or choose fallback teams first (step 1). Then click **Apply**.
4. **Review the Owner and Group filters** of triage rules, report schedules, dashboard widgets and saved views: they
   now match only what an owner team or an assignee owns ([Triage rules](automation/01-triage-rules.md), [Reports and
   schedules](reports/05-reports-and-schedules.md)).
5. **Check your system notification rules for Asset added.** **Asset added** notifications are now sent when a
   connector run or an import creates assets, so rules saved before under **Settings › Notifications › System** start
   sending them. Personal subscriptions are not turned on for you ([Asset
   added](connectors/04-notifications.md#asset-added-new-in-1128)).
6. **Rename the change plan column `asset_owner`.** In 1.1.28 it still sets the **asset manager**, and warns that it
   will mean the business owner in a later release. Rename it to `asset_manager` to keep setting the asset manager, or
   to `business_owner` to set the business owner; `accountable_owner` sets the business owner too ([Owner
   columns](assets/02-hierarchy-and-change-plans.md#owner-columns)).
7. **ManageEngine connectors.** **ManageEngine Endpoint Central** keeps **Owner from Endpoint Central** on
   **Information only (Assigned user)** until you choose **Business owner**. **ManageEngine ServiceDesk Plus** has no
   such option: its user fields name the device's user, not its owner ([Owner from Endpoint
   Central](connectors/02-scanner-connectors.md#owner-from-endpoint-central-new-in-1128)).
8. **Scripts.** `POST /api/v2/owner-routing/apply/` now answers 202 `{"queued": true}` and runs in the background:
   follow it with `GET /api/v2/ownership/status/`. The Home snapshot item `unassigned` of `/api/v2/command-center/` is
   now `no_owner`. Deleting a member, a user or a team with `?handover_user=` or `?handover_group=` answers 200 with
   `handed_over` and `not_handed_over` instead of 204. User details leave out `email` unless the reader manages users
   or is that user ([REST API](automation/04-api.md)).
9. **Reload** browser tabs that were open during the upgrade, and check **Settings › System Status**: its new check
   **Owners and routing** warns when assets have waited more than an hour for their owners and routing, usually
   because the background worker is stopped.

**Your own PostgreSQL server.** Yaqiz now turns PostgreSQL's JIT compilation off for its own connections: on
PostgreSQL 14 to 18, where it is on by default, it made the ownership queries far slower. Nothing to do, unless a
connection pooler between Yaqiz and the server refuses startup options: then set `YQ_DATABASE_JIT_OFF=false` in `.env`
and turn JIT off for the Yaqiz database user instead, with `ALTER ROLE yaqiz SET jit = off;` ([Your own PostgreSQL
server](installation.md#your-own-postgresql-server)).

What else is new or works differently after the upgrade:

* **Four owners per asset.** Besides the **Server owner** and **Application owner**, an asset can have a **Database
  owner** and a **Business owner**: one person accountable for its risk, who never receives vulnerabilities. Only a
  team or a person who can see the asset and its vulnerabilities can hold one. Each owner says where it came from:
  **Set by hand**, **Set by rule** or from a connector; a value set by hand always wins. Giving or clearing any of the
  four needs the permission to choose the asset's owners (`member.manage`), as the server and application owners have
  since 1.1.24 ([The four owners of an asset](assets/04-owners-and-members.md#the-four-owners-of-an-asset)).
* **When someone loses access**, for example a member removed or a user deactivated, the dialog first shows what
  changes for the owners, and **Hand over to** passes their work to a team or a person ([When someone loses
  access](administration/01-users-groups-roles.md#when-someone-loses-access-new-in-1128)).
* **Asset category** (from 1.1.27). Assets have a **Category** with the names of the finding categories: on the asset
  page, as a column and filters of the asset list, as the findings filter **Asset category (Windows OS, Database …)**,
  in widgets and as the change plan column `category` after `asset_type`. An exported change plan uploaded again still
  changes nothing ([The asset category](assets/01-introduction.md#the-asset-category-new-in-1128)).
* **Rename, delete and restore dashboards** (from 1.1.27). The ⋮ menu of **Dashboards** has **Rename…** and **Delete**
  for the dashboards you own. Superusers can also rename and delete the built-in dashboards for everyone, and bring a
  deleted one back with **Restore built-in dashboards…**. A renamed **Default Dashboard** still opens first
  ([Dashboards](reports/03-dashboards.md)).
* **Delete asset** on the asset page now needs the delete permission on that asset; before, the permission on any
  asset was enough.
* **E-mail addresses** of people (assignees, members, note authors and others) are shown only to those who manage
  users and to the person themselves.
* **Triage rules.** The action **Set Owner Team** skips closed vulnerabilities, as **Assign** does. The rule editor
  warns when a rule assigns vulnerabilities that have no owner: that sets the owner by hand, and routing will not
  change it. Use an **If nobody can take it** team instead ([Triage rules](automation/01-triage-rules.md)).

[1.1.28 release notes](https://github.com/0peng/yaqiz-releases/releases/tag/v1.1.28)

## Upgrading to 1.1.27

1.1.27 was not released on its own. Its changes, the asset category and renaming, deleting and restoring dashboards,
come with 1.1.28: see [Upgrading to 1.1.28](#upgrading-to-1128).

## Upgrading to 1.1.26

No configuration change and no database change: run the upgrade as usual
([installation guide](installation.md#upgrade)). What is new or works differently after the upgrade:

* **The switches Calendar and Finding groups take effect.** Both are under **Settings › System Settings › General**
  and on by default. Before, turning **Calendar** off did nothing, and turning **Finding groups** off only stopped
  imports from grouping findings. Now, while one is off, its page is not in the menu or in the search (Ctrl K):
  **Overview › Calendar** for **Calendar**, **Inventory › Findings › Groups** for **Finding groups**. The page itself,
  opened from a bookmark or a link, says "The calendar is turned off" or "Finding groups are turned off". If a switch
  was turned off before the upgrade, its page disappears after it; turning the switch on brings the page back at once
  ([System settings](administration/07-system-settings.md)).
* **While Finding groups is off,** the import form does not offer **Group findings by**, a finding's page does not
  show its group, the API makes, renames and deletes no group (403 from `/api/v2/finding-groups/`), and a bulk edit of
  findings that would change their group is refused as a whole (400, naming `finding_group`). The groups made before
  are kept with their findings and can still be read through the API, and an issue tracker set to **One ticket per
  finding group** keeps using the group's ticket ([Bundles](user-guide/04-working-with-findings.md#bundles)).
* **No API token for scripts while view only.** While Yaqiz is view only for lack of a valid license, a script that
  asks for a token with a user name and password (`POST /api/v2/api-token-auth/`) is refused with 403
  `license_read_only`, before the password is checked. Before, it got a new token that nothing could use, and the
  token it had stopped working. That token is now kept, and works again once a valid license is installed
  ([Tokens from a script](automation/03-api-tokens.md#tokens-from-a-script)).
* **A new sign-in page and mark.** The sign-in page says what Yaqiz is for, and the Yaqiz mark is a lime ring on a
  near-black disc, in the sidebar, on the sign-in page and as the browser-tab icon. The posture ring on Home is
  unchanged ([Sign in](user-guide/01-first-steps.md#sign-in)).

Reload browser tabs that were open during the upgrade: the new mark, the new sign-in page and the menus that follow
the two switches appear after the reload.

[1.1.26 release notes](https://github.com/0peng/yaqiz-releases/releases/tag/v1.1.26)

## Upgrading to 1.1.25

**A license now works only on the installation it is issued for.** A license that names no installation was accepted
on every server it was installed on; on 1.1.21 to 1.1.24, **Settings › License** shows it as **Issued for: Any
installation (issued before licenses named one)**. Yaqiz 1.1.25 refuses such a license: it cannot be installed, and an
installed one leaves Yaqiz view only until a license for this installation is installed. Nothing is deleted
([One license, one installation](administration/05-license.md#one-license-one-installation-new-in-1121)).

**Action needed before the upgrade: check Settings › License.**

1. If **Issued for** says **This installation**, nothing changes: upgrade as usual
   ([installation guide](installation.md#upgrade)).
2. If it says **Any installation (issued before licenses named one)**, copy the **Installation ID** from the same page
   and ask your vendor for a license for it, with the same terms. Install it before the upgrade, under **Settings ›
   License** or with `sudo ./deploy/license.sh your-company.lic`, and check that **Issued for** now says **This
   installation**. Or give it to the upgrade itself:

   ```bash
   cd /opt/yaqiz && sudo ./deploy/upgrade.sh --offline yaqiz-1.1.25-images.tar.gz --license ~/your-company.lic
   ```

3. An installation older than 1.1.21 has no Installation ID yet: it gets one with the upgrade. Upgrade with
   `--license-later` (below), then send the ID that `sudo ./deploy/license.sh --id` shows to your vendor. Yaqiz is view
   only until you install the license you receive.

**The upgrade checks the license first.** Before it changes anything, the upgrade stops when the installed license names
no installation, and prints this installation's ID and what to do. It also stops when the file given with `--license` is
for another installation or for none. Add `--license-later` to upgrade anyway, for example when the new license is not
there yet: Yaqiz is then view only until a license for this installation is installed.

No configuration or database change. Reload browser tabs that were open during the upgrade.

[1.1.25 release notes](https://github.com/0peng/yaqiz-releases/releases/tag/v1.1.25)

## Upgrading to 1.1.24

No configuration change: run the upgrade as usual
([installation guide](installation.md#upgrade)). The upgrade applies its database changes by itself:

* It adds the owner roles of assets, how each vulnerability got its owner, and an end-of-life flag set by hand,
  without rewriting existing rows.
* It marks every vulnerability that already has an owner team or an assignee as **set by hand**, so that routing never
  changes it. This is done in batches, so a large database is never locked for long.
* It moves **Application** vulnerabilities that are installed programs to the new category **Software**, also in
  batches. A category set by hand is kept.

**Vulnerability routing is on after the upgrade, and no owner you have changes.** Right after the upgrade no asset has
a server owner or an application owner yet, so routing only gives new database vulnerabilities to the Database team,
once that group exists. As you set the roles of an asset, its open vulnerabilities without an owner get one; **Apply**
gives the remaining open vulnerabilities their owners. Owners set by hand, and so every owner set before the upgrade,
are never changed ([Vulnerability routing](administration/10-vulnerability-routing.md)).

**Action needed after the upgrade: set up the owners, then apply routing.**

*Going straight to 1.1.28 or later?* Then follow the steps of [Upgrading to 1.1.28](#upgrading-to-1128) instead: the
**Database** row goes to the **Database owner**, with the **Database team** as its fallback, **Assign owner…** is
**Give access…**, and **Settings › Risk & Matching › Default owners** sets the owners by rule.

1. **Create the Database team.** Database vulnerabilities go to the group called **Database team** by default. Open
   **Settings › Groups**, create **Database team** and add the people who look after your databases. Or open **Settings
   › Risk & Matching › Vulnerability routing** and choose another team in the **Database** row; **Create Database
   team** there creates the group too. Until either is done, database vulnerabilities keep the owner they have
   ([The Database team](administration/10-vulnerability-routing.md#the-database-team)).
2. **Give the owners access.** Only a team or a person with access to an asset can be its server owner or application
   owner. On **Inventory › Assets › All**, tick the assets and click **Assign owner…** for each team or person
   ([Assign owner…](assets/04-owners-and-members.md#assign-owner-a-role-on-many-assets-at-once)). Give the Database team
   access to the database servers the same way, so that it sees what it owns. A role on the organization works too.
3. **Set the Server owner and Application owner of your assets.** Tick the assets and click **Bulk edit…**, then set
   **Server owner** and **Application owner** to **A team** or **A person**
   ([Change many assets at once](assets/01-introduction.md#change-many-assets-at-once)). From a spreadsheet, fill the
   `server_owner` and `application_owner` columns of a change plan; its `owner` and `owner_group` columns can give the
   access of step 2 in the same plan ([Server owner and application owner
   columns](assets/02-hierarchy-and-change-plans.md#server-owner-and-application-owner-columns-new-in-1124)). An
   application on a server uses the server's roles unless it has its own.
4. **Apply routing.** Open **Settings › Risk & Matching › Vulnerability routing**, check the route of each category,
   and click **Apply** under **Open vulnerabilities**. The card first says how many open vulnerabilities will get a new
   owner, and the dialog asks before anything changes. Step 3 has already routed the open vulnerabilities of the assets
   you changed; **Apply** catches the rest, such as the database vulnerabilities. Owners set by hand are not changed
   ([Apply routing to the open
   vulnerabilities](administration/10-vulnerability-routing.md#apply-routing-to-the-open-vulnerabilities)).

How the roles decide each owner, with an example server, is in
[Who owns which vulnerability](assets/04-owners-and-members.md#who-owns-which-vulnerability-an-example-new-in-1124).

What else is new or works differently after the upgrade:

* **A vulnerability's own owner wins.** A vulnerability with an owner team or an assignee is owned by exactly them in
  the **Owner** and **Group** filters of the findings list and the Insights pages, in the owner groupings of
  dashboards (such as the **Ownership** dashboard) and in **My Work**. The members of its asset no longer own it as
  well, so **Owner and Group views can show fewer vulnerabilities for asset members**. Who may see a vulnerability does
  not change ([Owner and group](assets/04-owners-and-members.md#owner-and-group-whose-work-is-it)).
* **Saved filters on `"category": "application"`.** **Application** now means your own code and the libraries it uses.
  Installed programs (browsers, Java, Office, Adobe …) are **Software**. Saved views, dashboard widgets, report
  filters, triage rules and scripts that select `"category": "application"` no longer include them: add `software` to
  keep them, for example `{"category": "application,software"}`
  ([Categories](findings/01-introduction.md#categories)). Charts grouped by **Category** show **Software** as a group
  of its own, and the **Application** group gets smaller.
* **Assign sets the owner team too.** **Bulk actions › Assign…** on the findings list sets the assignee, the owner
  team or both. An owner team must have access to a finding, as an assignee must. Closed findings are skipped
  ([Assign](findings/02-statuses.md#assign-assignee-and-owner-team)).
* **Triage rules count as set by hand.** The rule actions **Assign** and **Set Owner Team** set the owner by hand:
  routing never changes it, and rules run after an import, so they win
  ([Triage rules](automation/01-triage-rules.md)).
* **End of life by hand.** **Edit › End of life (EOS/EOL)** and **Bulk edit (severity, category, EOL)…** (called
  **Edit severity / plan…** before) set the flag to **Yes** or **No**; it stays on later imports. Nothing changes
  until someone sets it.
* **Row menus.** The **⋯** menus on the last rows of a table were cut off, for example under **Settings › Asset
  attributes**. They now open upwards when needed.

Reload browser tabs that were open during the upgrade.

[1.1.24 release notes](https://github.com/0peng/yaqiz-releases/releases/tag/v1.1.24)

## Upgrading to 1.1.23

No configuration change. The upgrade applies its database changes by itself and adds three starter dashboards. One
thing needs your attention: the asset type of your servers.

**Action needed: check your server types.** The **End of life (EOS/EOL)** dashboard now counts only assets whose
**Asset type** is **Server**, and so does the new **Servers** dashboard. An end-of-life Windows 10 PC is no longer
counted as an end-of-life server. A server whose asset type is empty is not counted either, so it drops out of both
dashboards. Give those servers their type after the upgrade:

1. Open **Inventory › Assets › All**.
2. Click **Add filter** › **Asset type is not** and choose **Server**, **Endpoint** and **Application**. The list now
   shows only assets with no type (or a type of your own).
3. Click **Add filter** › **Operating system** and type `Windows Server`.
4. Tick the servers (the box in the header ticks the whole page) and click **Bulk edit…**.
5. Set **Asset type** to **Server** and click **Apply**. A message says how many assets were updated.
6. Do the same for your Unix and Linux servers: remove the **Operating system** filter and add **Operating system
   family** › **Unix/Linux** instead. Untick any computer that is not a server: macOS also counts as Unix/Linux.

Then open the End of life (EOS/EOL) dashboard and check that **End-of-life servers** shows the number you expect
([End of life dashboard](reports/04-end-of-life-dashboard.md#which-assets-count-as-servers-new-in-1123)).

What else is new or works differently after the upgrade:

* **End of life (EOS/EOL) dashboard.** The upgrade updates the starter widget by widget, and only where a widget is
  still exactly as shipped: it keeps its title and place, and its filters add the asset type. A widget a superuser
  changed, and copies of the dashboard, are left as they are; add the filters yourself if you want the same counts
  ([The widgets](reports/04-end-of-life-dashboard.md#the-widgets)).
* **Three new starter dashboards.** **Servers**, **Software** and **Application vulnerabilities** appear in the
  Dashboards list for everyone. **Default Dashboard** still opens first. Your own dashboards are not changed
  ([Dashboards](reports/03-dashboards.md#choose-a-dashboard)).
* **ManageEngine connectors.** **ManageEngine ServiceDesk Plus** (asset inventory) and **ManageEngine Endpoint
  Central** are new under **Connect › Upstream**. Their field names were built from ManageEngine's API documentation and
  not yet checked against a live server: click **Test connection** before you save, and tell your vendor if a field
  stays empty. Tickets in ServiceDesk Plus still go through **Connect › Downstream**, as before
  ([Asset inventory connectors](connectors/02-scanner-connectors.md#asset-inventory-connectors-new-in-1123)).
* **Connectors no longer create duplicate assets.** A discovery now finds an existing asset by name in any letter
  case, by serial number and by short host name. Records that are already mapped keep their asset. When more than one
  asset fits, the record stays **New** for you to map, and the connector's log says why. When the license's asset limit
  is reached, a discovery leaves the remaining records **New**, finishes, and shows **Warning**; syncs carry on
  ([How existing assets are found](connectors/02-scanner-connectors.md#how-existing-assets-are-found-new-in-1123)).
* **Operating system sources.** A change plan or an endpoint upload now marks the operating system it sets as **From
  an upload**, which an inventory connector may replace. Values that uploads set before 1.1.23 stay **Set by hand**,
  which scans and connectors never replace
  ([Operating system and end of life](assets/05-operating-system-and-end-of-life.md#where-the-operating-system-comes-from)).
* **Insights date ranges.** The **Timeframe** of the Insights pages is now a calendar. Counts for a range that ends
  before today stop at its last day. Links and bookmarks with the old quick ranges still work
  ([Timeframe](reports/02-insights.md#timeframe)).

Reload browser tabs that were open during the upgrade: the new logo, the Home **Snapshot** card and the calendars
appear after the reload.

[1.1.23 release notes](https://github.com/0peng/yaqiz-releases/releases/tag/v1.1.23)

## Upgrading to 1.1.22

Nothing to do, and nothing changes on screen. The upgrade replaces the whole program as always. Two things are
different under the hood, both to make the licensing harder to tamper with on the server:

* **The backend ships as compiled code.** Customer images now contain compiled byte code instead of readable Python
  source. The product works exactly as before; this only makes the program harder to read and edit on the server.
* **The server checks its own files at start-up.** If a protected file (for example the license code or the view-only
  enforcement) has been changed, Yaqiz refuses to start and the log names the file. A normal upgrade replaces
  the whole image and never trips this. The check never looks at your data, settings, certificates, backups, uploads
  or the files you are meant to edit (`.env`, `deploy/`).

So: do not edit files inside the running containers. If you ever see Yaqiz refuse to start naming a protected file and
you did not change anything, reinstall from your vendor's package and contact your vendor
([Tamper resistance](administration/05-license.md#tamper-resistance-new-in-1122),
[Troubleshooting](support/05-troubleshooting.md)).

[1.1.22 release notes](https://github.com/0peng/yaqiz-releases/releases/tag/v1.1.22)

## Upgrading to 1.1.21

A small database change (the Installation ID), applied by the upgrade. Before you upgrade, check **Settings ›
License**: the status must be **Licensed**, **Trial**, **Expiring soon** or **Expired, grace period**. What is new or
works differently after the upgrade:

* **Without a valid license, view only.** Until now, exports, reports, API tokens and scheduled jobs kept working
  without a license. Now, without a valid license (none installed, or after the grace period), people can only look:
  no changes, no CSV or Excel exports, no reports, every request with an API token answers 403
  `license_read_only` (scripts and CI pipelines stop), and scheduled jobs (connector syncs, scheduled rules, report
  e-mails, feeds) wait. Everything starts again at once when a license is installed
  ([License › View only](administration/05-license.md#view-only)).
* **Installation ID.** The upgrade gives your installation an **Installation ID**, shown under **Settings › License**
  and by `sudo ./deploy/license.sh`. Your current license names no installation and keeps working until it expires
  (on 1.1.21 to 1.1.24 only: 1.1.25 refuses it, see [Upgrading to 1.1.25](#upgrading-to-1125)). Send the
  Installation ID to your vendor when you ask for the renewal: new licenses work only on the installation they name. A
  backup restored onto a new server keeps the ID.
* **The server clock.** Turning the clock back no longer brings an expired license back. If the server clock was set
  too far ahead by mistake, **Settings › License** and **System Status** say so; see
  [The server clock](administration/05-license.md#the-server-clock-new-in-1121).
* **Buttons follow permissions.** People no longer see buttons, menus and bulk selection for actions their roles do
  not allow. What they may do has not changed.
* **People accounts need a name and an email address.** A new person needs a first name, a last name, an email address
  and a password, and no two accounts can share an email address. Existing accounts keep working; the form asks for
  the missing fields the next time the account is saved, and an address two accounts already share stays as it is.
  Service users, directory and single sign-on accounts are not
  affected. Scripts that create people with `POST /users/` must send `first_name`, `last_name`, `email` and
  `password`.
* **Insights: Page settings.** **Rename page** in the ⋮ menu of Insights is now **Page settings**, with **Visible to**.
  Every existing page stays visible to everyone.
* **Short menu.** Custom roles have a **Short menu** switch, off for every existing role.

Reload browser tabs that were open during the upgrade.

[1.1.21 release notes](https://github.com/0peng/yaqiz-releases/releases/tag/v1.1.21)

## Upgrading to 1.1.20

No configuration change and no database change. What is new or works differently after the upgrade:

* **Ownership dashboard.** The starter dashboard **Ownership** is added at the first start after the upgrade: open
  findings under each group and each person, by severity ([The Ownership dashboard](reports/03-dashboards.md#the-ownership-dashboard)).
  Every user sees it with the findings they may see. A dashboard of yours with the same name is not touched.
* **Table widget and owner groupings.** Dashboards and Insights pages of widgets can use the **Table** widget, and
  findings group by **Owner group** and **Owner**. Existing widgets are not changed.
* **Split charts of groups that share a name.** A chart with **Split series by**, grouped by a name that several
  records share (engagements named "Nov" on several assets, for example), showed the counts of one of them for that
  name. It now adds them up, so such charts can show larger numbers than before; they now match the chart without
  the split.

Reload browser tabs that were open during the upgrade.

[1.1.20 release notes](https://github.com/0peng/yaqiz-releases/releases/tag/v1.1.20)

## Upgrading to 1.1.19

No configuration change. Every form and field was tested in a browser for this release, and the fixes make some
values required or limited that were not before. What works differently after the upgrade:

* **Landing page.** **Settings › System Settings › General › Landing page** now takes effect after signing in. The
  upgrade changes the old default, `/dashboard` (which was not a page), to Home (`/`), where everyone landed before. If
  an administrator chose another page, users now land there.
* **Note types.** **Single** and **Mandatory** now apply ([Data Model](administration/07-system-settings.md#lists--fields)).
  With a note type marked **Mandatory**, a user who closes a finding, marks it a false positive or puts it out of scope
  must add a note of that type first; imports, connectors and rules are not held back. Check **Settings › Data Model ›
  Note Types** if you are not sure which types are marked.
* **Required and limited values.** A new finding needs a description, also through the API, and scripts that create
  universal parsers send a *description* mapping. Annual revenue is limited to 9,999,999,999,999.99 with two decimals.
  A rule condition whose operator needs a value is refused without one when the rule is saved; existing rules run as
  before.
* **Shared folder connectors.** File patterns outside the imports folder (absolute, or with `..`) are refused when the
  connector is saved. Such patterns never imported anything.

Reload browser tabs that were open during the upgrade.

[1.1.19 release notes](https://github.com/0peng/yaqiz-releases/releases/tag/v1.1.19)

## Upgrading to 1.1.18

No configuration change. The upgrade adds a table for the Insights menu and fills it with the seven pages of 1.1.17
(Executive, Priority, Program, Remediation, Aging, Tool and Endpoints) in the same order, so everyone sees the same
menu as before. From then on superusers change it for everyone with the **⋮** button of any Insights page: they add
pages of widgets, rename and move pages, remove built-in pages (and restore them) and delete the pages they added
([Changing the Insights menu](reports/02-insights.md#changing-the-insights-menu)). An upgrade never brings back a
built-in page a superuser removed. Reload browser tabs that were open during the upgrade.

[1.1.18 release notes](https://github.com/0peng/yaqiz-releases/releases/tag/v1.1.18)

## Upgrading to 1.1.17

No configuration change and no database change. **Overview › Dashboards** lists the starter dashboards, Default
Dashboard, End of life (EOS/EOL), Endpoints and Risk & Exploitability, by their names, without **(template)** after
them. They are the same dashboards: everyone sees them, superusers change them with **Customize**, and everyone else
copies one with **Customize a copy**. Your own dashboards and the ★ of your default are as before. Reload browser tabs
that were open during the upgrade.

[1.1.17 release notes](https://github.com/0peng/yaqiz-releases/releases/tag/v1.1.17)

## Upgrading to 1.1.16

No configuration change. The upgrade applies two small database changes by itself: change plans record whether they
are endpoint uploads, and NVD feed file loads whether they were uploaded or loaded with the command. The new
regulations are added when Yaqiz starts. Then:

* Your own regulations are kept as they are: nothing is renamed or deleted. A regulation with the name of a built-in
  one, in any letter case, is not added a second time; only its empty jurisdiction, description and reference are
  filled. A regulation named "UAE Information Assurance Regulation" is treated as the UAE Information Assurance
  Standard that replaced it: it keeps its name and acronym and gets the standard's description and link.
* Software at OpenSSL 1.1.1a to 1.1.1u can show more CVEs, and software at 1.1.1v fewer, after the first daily check
  (within a day) or **Check now**; with **Create findings from software matches** on, the findings follow. Nothing has
  to be loaded again.
* NVD feed files loaded with `import_nvd_files` before 1.1.16 are not listed (their data is in use): load them again
  only if you want them listed.
* **Inventory › Endpoints** becomes **Inventory › Endpoints › All**, at the same address.
* Scripts: the change plans list (`/api/v2/hierarchy/plans/`) refuses unknown query keys (400), and the rows of
  `/api/v2/software/nvd-files/` have `source`, with `created_by` empty for files loaded with the command.

[1.1.16 release notes](https://github.com/0peng/yaqiz-releases/releases/tag/v1.1.16)

## Upgrading to 1.1.15

No configuration change. The upgrade applies its database changes by itself: the software inventory (empty) and NVD's
affected-version data, the endpoint fields, normalized asset types and the starter **Endpoints** dashboard. Then:

* Asset types are stored as standard types: host, server, VM and virtual machine become `server`; workstation, laptop,
  desktop, PC and endpoint become `endpoint`; router, switch and firewall become `network_device`; repo becomes
  `repository`, docker image `container`, cloud `cloud_resource`, and `Application` in any letter case `application`.
  Words whose meaning is unclear (service, app, mobile, network …) and custom types stay as they are, and applications
  on servers are recognized as before. The original spelling is not kept. The API and uploads store these words the
  same way: `asset_type=Workstation` reads back `endpoint`.
* The software inventory starts empty. The check after your first software upload looks the products up in NVD, so the
  server must reach `services.nvd.nist.gov` over HTTPS. Servers without internet access load NVD feed files instead:
  copy them into `deploy/feeds/` in the installation folder, run
  `docker compose exec api python manage.py import_nvd_files /app/feeds/<file>` and switch **Look products up in NVD**
  off (see [Software Check](administration/09-software-check.md#servers-without-internet-access)).
* Findings from software stay off until an administrator switches on **Create findings from software matches**
  (**Settings › Risk & Matching › Software Check**), so open finding counts do not change by themselves.
* **Many assets** imports from the web interface create hosts that match no asset as Servers unless you choose
  Endpoints; through the API they stay without a type unless `unmatched_asset_type` is sent.
* Every import sets the **Last seen** of the assets it reports, and endpoints show none until their next scan, import or
  sync.
* Asset exports have five more columns after `operating_system`.

[1.1.15 release notes](https://github.com/0peng/yaqiz-releases/releases/tag/v1.1.15)

## Upgrading to 1.1.14

No configuration change. The upgrade applies its database changes by itself: application identifiers and inventory
addresses on assets, the IP addresses written in asset descriptions, the aging methodology with its defaults,
background match checks, and the two new widgets of the starter **End of life (EOS/EOL)** dashboard where it was not
changed. Then:

* Every IP address written in an asset's description becomes an IP address of that asset, so imports match the server
  by it at once; an address found in the descriptions of several assets, or already an address of another asset, is
  left as it was. The log of the api service says how many addresses it moved.
* The age filters (`age_gte`, `age_lte`) count a closed finding's age until its closing date, as its **Age** column
  always showed; open findings give the same results as before. With the default aging settings, every other age, range
  and chart counts as in 1.1.13.
* A superuser who requested a risk acceptance can no longer approve it while **Block self-approval** is on.
* Scripts that send `dry_run=true` to `/api/v2/import-scan/split/` with a report larger than the synchronous limit
  (`YQ_SYNC_IMPORT_MB`, 8 MB) get 202 with a check address to poll instead of 400 `too_large_to_check`.
* With **Background imports from the UI** on (**Settings › System Settings › Imports**), imports started on **Add
  findings** start with **Run in background** switched on.
* Creating a ServiceNow tracker with the option `table` is refused (the option was never used).

[1.1.14 release notes](https://github.com/0peng/yaqiz-releases/releases/tag/v1.1.14)

## Upgrading to 1.1.13

No configuration change. The upgrade adds the operating-system and end-of-life fields to assets and fills the
end-of-support list with its 28 built-in entries. After the upgrade no asset has an operating system yet, so nothing is
flagged: import a scan of your servers, or set the operating system of the servers you know with **Inventory › Assets ›
Bulk edit…**. Then:

* Open finding counts rise by one per end-of-life server (unless a scanner already reports it), under the tool "Yaqiz
  end-of-life check".
* Scripts that send a query parameter a list does not know get a 400 naming it instead of an unfiltered list: correct or
  remove the parameter.
* Generic Findings Import refuses Qualys and Tenable exports: choose their own scan type.

[1.1.13 release notes](https://github.com/0peng/yaqiz-releases/releases/tag/v1.1.13)

## Upgrading to 1.1.12

No configuration change. The upgrade makes three database changes by itself: it recomputes **Mitigated within SLA**,
makes the oldest of each group of duplicates left without an original the new original (with a note on it), and updates
the starter **Approaching SLA Violation** tile where it was not changed. Some numbers change because filters now do what
they say:

* Saved filters, dashboard widgets and scripts that use `is_open=false` or `outside_of_sla=true` select what they name,
  so their counts can change.
* Dashboard charts grouped by **Category** show vulnerability categories. To keep tool categories, choose **Tool
  category**.
* A widget, report block or schedule with a misspelled filter key shows "Unknown filter: …" instead of numbers until the
  key is corrected.
* Scripts: errors without a field answer `{"detail": "..."}` instead of a list, and
  `POST /api/v2/users/{id}/api_token/` answers 201 instead of 200.

[1.1.12 release notes](https://github.com/0peng/yaqiz-releases/releases/tag/v1.1.12)

## Upgrading to 1.1.11

No configuration change and no database change. Three things count differently:

* The findings filter **Tool** (`test_type`) now means the tool of the finding's test, as Insights, dashboards and Home
  count. **Found by** (`found_by`) still means any tool that reported the finding. Saved filters and dashboard widgets
  that use `test_type` can show fewer findings than before: those that only another tool reported.
* An asset's **Mitigated** tile counts the findings closed as fixed only, no longer false positives or out-of-scope
  findings.
* A connector record's finding number is the number in its last report.

[1.1.11 release notes](https://github.com/0peng/yaqiz-releases/releases/tag/v1.1.11)

## Upgrading to 1.1.10

* **Internal destinations need an entry**: the upgrade allows the internal servers your integrations already use
  (*Allowed the internal destinations of existing integrations* in the audit log). Review the list under **Settings ›
  System Settings › Outbound connections**; internal servers you add later need an entry first.
* **API tokens can no longer be displayed**. Existing tokens keep working, and scripts that send
  `Authorization: Token …` need no change. A script that read its token from `GET /api/v2/auth/api-token/` must store
  it instead; `POST /api/v2/api-token-auth/` returns a new token on every call and the previous one stops working, so
  pipelines that run in parallel under one account should store one token as a secret.
* **Require two-step verification for administrators** is added switched off: switch it on when your administrators are
  ready, then check **Settings › System Status**.
* **Triage rules**: if a run lists findings left unchanged, give the rule's owner the permission named there.
* **Going back to 1.1.9**: API tokens do not work there (create new ones in 1.1.9).

[1.1.10 release notes](https://github.com/0peng/yaqiz-releases/releases/tag/v1.1.10)

## Upgrading to 1.1.9

No configuration change. Posture scores change after the upgrade (formula version 2): areas without data of their own
(SLA posture with no tracked findings, exploit pressure with no exploit data) earn points only as far as recent scans
cover your assets, and the Home page says *No score yet* until the first scan is imported.

[1.1.9 release notes](https://github.com/0peng/yaqiz-releases/releases/tag/v1.1.9)

## Upgrading to 1.1.8

* **The bundled database moves from PostgreSQL 16 to PostgreSQL 19**, automatically and once: Yaqiz stops, the data is
  copied in one transaction and the row count of every table is compared before the new version starts. If anything
  fails, nothing is lost and the previous version starts again. The move needs the size of the database plus 1 GB free
  where Docker keeps its data (`df -h /var/lib/docker` shows it) and makes the upgrade a few minutes longer. An
  external PostgreSQL server (`--db-host`) is not changed.
* **The PostgreSQL 16 data is kept unchanged** in its volume, for going back to your previous version. Once the new
  version runs well, remove it with the command the upgrade prints (`docker volume rm yaqiz_pgdata`). Going back is
  described in `docs/on-prem-installation.md`, section 7, in the package.
* The job queue runs on **Valkey 9.2**, on a new volume: running jobs finish before the switch, and the upgrade prints
  how to remove the old queue volume.
* **Backups made by 1.1.8 and later restore only into 1.1.8 and later**, not into 1.1.7 or earlier.
* **People are signed out after 30 minutes without activity**; a minute before, a **Still there?** dialog offers **Stay
  signed in**. Change the time, or turn it off with 0, under **Settings › System Settings › Users › Sign out after
  inactivity**. API tokens (scripts, CI/CD) are not affected.
* **Advisories** need the server to reach `www.cisa.gov`, `services.nvd.nist.gov`, `api.github.com` and the RSS feeds
  you turn on or add, over HTTPS. Without that, the **Advisories** page stays empty and each feed shows its last error.

[1.1.8 release notes](https://github.com/0peng/yaqiz-releases/releases/tag/v1.1.8)

## Upgrading to 1.1.6

**Issue-tracker mappings set to an automatic push mode** start creating tickets after the upgrade (with *all matching
findings*: within 30 minutes, at most 200 per mapping and run). Switch a mapping to **Manual** first if that is not
wanted yet. Jira tickets are closed with the transition named in the tracker's options (`close_transition`, default
"Done"); a workflow without it shows a **Sync error** on the ticket.

[1.1.6 release notes](https://github.com/0peng/yaqiz-releases/releases/tag/v1.1.6)

## Upgrading to 1.1.5

* **Keep a copy of `YQ_DATA_KEYS`** from `/opt/yaqiz/.env` in your password vault. The upgrade adds this key, which
  encrypts stored credentials. Backups do not contain it, and restoring on another server needs it.
* **Single sign-on with an email domain allow-list**: the identity provider must send `email_verified`. Microsoft Entra
  ID does not: add it as an optional claim, or set `YQ_OIDC_REQUIRE_EMAIL_VERIFIED=false`.
* After the upgrade, open **Settings › System Status**. If it reports no backup schedule, run
  `sudo ./deploy/schedule-backups.sh` (an upgrade does not change how backups are scheduled).
* An external database configured with a `docker-compose.override.yml`: move its settings to `.env`, so that backups
  dump that server.

[1.1.5 release notes](https://github.com/0peng/yaqiz-releases/releases/tag/v1.1.5)

## Upgrading to 1.1.4

A scan import larger than 8 MB returns a background job that finishes shortly after, rather than a synchronous
response.

[1.1.4 release notes](https://github.com/0peng/yaqiz-releases/releases/tag/v1.1.4)

## Upgrading to 1.1.3

Installations made with the former `--demo` option had demo accounts (alice, bob, carol, ci-bot) that shared one
published password; the upgrade switches their passwords off, and the `--demo` option and `YQ_SEED_DEMO` no longer
exist. Very old HTTPS clients without modern ciphers can no longer connect (every current browser is supported).

[1.1.3 release notes](https://github.com/0peng/yaqiz-releases/releases/tag/v1.1.3)

## Related

* [Installation](installation.md): install, upgrade and operate
* [Troubleshooting](support/05-troubleshooting.md): upgrades
* [Server commands](support/01-server-commands.md)
