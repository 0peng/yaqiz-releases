# Upgrade notes

[Documentation](README.md) › Upgrade notes

What changes when you upgrade an existing installation, version by version, and what to do before or after. **Read
the notes of every version after the one you run, up to the one you install.** Going from 1.1.17 to 1.1.21, for
example, read 1.1.18, 1.1.19, 1.1.20 and 1.1.21. The upgrade itself is described in the
[installation guide](installation.md#upgrade), and the full list of changes of each version is in its release notes on the
[Releases page](https://github.com/0peng/yaqiz-releases/releases).

## At a glance

| Upgrading to | Before or after the upgrade |
|---|---|
| [1.1.26](#upgrading-to-1126) | Nothing to do. **Calendar** and **Finding groups** under **Settings › System Settings** now take effect: while one is off, its page leaves the menu. While Yaqiz is view only, scripts no longer get an API token with a user name and password |
| [1.1.25](#upgrading-to-1125) | **Before** the upgrade, check **Settings › License**. If **Issued for** says **Any installation**, ask your vendor for a license for your **Installation ID** and install it first, or give it to the upgrade with `--license`: Yaqiz 1.1.25 refuses a license that names no installation. Otherwise nothing to do |
| [1.1.24](#upgrading-to-1124) | Create the group **Database team** (or choose another team), give owners access with **Assign owner…**, set the **Server owner** and **Application owner** of your assets, then open **Vulnerability routing** and click **Apply**. Add `software` to saved filters on `"category": "application"` |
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

* Your settings, certificates, data, backups and license are kept, and the upgrade takes a backup first.
* Database changes are applied by the upgrade itself.
* Browser tabs left open during an upgrade keep the previous version of the app until they are reloaded: reload Yaqiz
  after upgrading (sessions are kept).
* Afterwards, open **Settings › System Status** and fix anything it lists.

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
  finding group** keeps using the group's ticket ([Finding groups](user-guide/04-working-with-findings.md#finding-groups)).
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
* **Note types.** **Single** and **Mandatory** now apply ([Data Model](administration/07-system-settings.md#data-model)).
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
