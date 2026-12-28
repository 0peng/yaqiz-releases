# 1. First steps

This chapter shows you how to sign in to Yaqiz, protect your account with two-step verification and find your way
around the interface. It ends with the two pages you will open most often, Home and My tasks, and explains why two
people can see different menus and different data.

In this chapter:

* [Sign in](#sign-in)
* [Sign out](#sign-out)
* [Change your password](#change-your-password)
* [Two-step verification](#two-step-verification)
* [Your profile](#your-profile)
* [The layout](#the-layout)
* [Home: the Command Center](#home-the-command-center)
* [My tasks](#my-tasks)
* [What you can see: permissions and optional features](#what-you-can-see-permissions-and-optional-features)

## Sign in

Yaqiz runs on a server inside your network. Your administrator gives you its address, for example
`https://vm.example.com`. The sign-in page tells you which kind of account to use:

* **Use your Yaqiz account.** You have a local account: use the username and password your administrator gave you.
* **Use your directory (Active Directory / LDAP) account.** Use your usual directory username and password.
* A **Sign in with …** button, followed by the name of your identity provider, means single sign-on is set up. Click
  it and sign in at your identity provider. *(New in 2.2.0)* If there is more than one such button, your administrator
  tells you which one is yours. Under the button the form is marked **or** when password sign-in is also allowed, or
  **administrators** when the password form is kept for administrators only.

![Sign-in page with a heading and four highlights on the left, and the Yaqiz mark, an administrator message and
the username and password form on the right](images/01-sign-in.png)

*(Changed in 1.1.26)* On a wide screen, the left half of the sign-in page says what Yaqiz is for: "Not another
scanner. What comes after the scan.", a short summary and four highlights. The form is on the right, under the Yaqiz
mark; on a narrow screen it is the whole page.

1. Open the Yaqiz address in your browser. If you open a link to a page while signed out, Yaqiz takes you to the
   sign-in page first and back to that page afterwards. Otherwise you land on Home, or *(new in 1.1.19)* on the page
   your administrator chose as the **Landing page**.
2. Click **Sign in with …**, or enter your **Username** and **Password** and click **Sign in**. After **Sign in with
   …** you land on Home: to open a page from a link, click the link again.
3. If two-step verification is on for your account, enter the code from your authenticator app (see
   [Two-step verification](#two-step-verification)).

An amber box above the form is a message from your administrator, such as an acceptable-use notice. The first time
you sign in with a directory or single sign-on account, Yaqiz creates your account automatically. Until someone gives
you a role on an organization or asset, most pages are empty (see
[What you can see](#what-you-can-see-permissions-and-optional-features)).

If sign-in fails, the message tells you why:

* **Invalid username or password.** Check the spelling and Caps Lock. Directory users use their directory password.
* **Too many failed sign-in attempts …** or **This account is temporarily locked …** Wait a few minutes, sign in from
  a browser you used before, or ask your administrator to unlock the account.
* **Password sign-in is disabled. Use your organization's single sign-on.** Use the **Sign in with …** button.
* **Single sign-on did not complete …** Your identity provider account may not be allowed to use Yaqiz; contact your
  administrator, who finds the reason in the log of the server
  ([Troubleshooting](../support/05-troubleshooting.md#the-site-and-signing-in)).
* **Service users cannot log in interactively.** Service accounts are for scripts and CI/CD only.

## Sign out

To sign out, click your initials in the top-right corner and choose **Sign out**. The sign-in page opens and every
other Yaqiz tab of the same browser follows, so nothing stays on screen on a shared computer. If you signed in with
single sign-on, this signs you out of Yaqiz only: on a shared computer, sign out at your identity provider too.

Yaqiz also signs you out on its own:

* **After inactivity.** After 30 minutes without activity (clicks, typing, scrolling, changes), Yaqiz signs you out
  of the web interface. Your administrator can choose another time or turn this off
  ([chapter 7](07-administration.md#sign-out-after-inactivity)). Activity in any Yaqiz tab of your browser counts; a
  page that only refreshes itself does not. A minute before, a **Still there?** dialog counts down the seconds: click
  **Stay signed in** to continue.
* **At the end of the session.** Whatever your activity, a session ends 12 hours after you signed in, unless your
  administrator set another length.

Scripts and CI/CD pipelines that use an API token are not affected.

An open page notices within a minute, without a refresh, that your session has ended, also when an administrator has
deactivated your account. It then shows the sign-in page with the reason, for example "You were signed out after 30
minutes without activity. Sign in again to continue." or "Your session reached its maximum length. Sign in again to
continue." After you sign in, Yaqiz takes you back to the page you had open, or to Home if you used **Sign in with …**.

## Change your password

Yaqiz does not force a password change at the first sign-in. If your administrator gave you an initial password,
change it right away. This applies to local accounts only: directory and single sign-on users change their password
in the directory or identity provider. There is no self-service "forgot password" link; ask your administrator to set
a new password if you lose yours.

1. Click your initials in the top-right corner and choose **Profile**.
2. In the **Change password** card, fill in **Current password**, **New password** and **Confirm new password**.
3. Click **Change password**. You stay signed in.

*(Changed in 2.2.5)* Your administrator decides how many characters the new password needs: 15 on a new installation,
often 9 on an older one. When it is too short, the message names the number. The new password must differ from the
current one, and is refused when it is too common, entirely numeric or too similar to your user name or email.

*(Changed in 2.0.3)* A new password also ends your API token, if you have one. Create a new token (see [Your
profile](#your-profile)) and store it in every script that used the old one. A wrong current password counts as a failed
sign-in: after too many, your account is locked for a while.

## Two-step verification

Two-step verification adds a 6-digit code from an authenticator app on your phone (any app that supports TOTP codes)
to every sign-in. It is available to local and directory accounts; with single sign-on, your identity provider
handles it. Your administrator can make it mandatory for everyone.

**Turn it on yourself**

1. Open **Profile** and find the **Two-step verification** card (its badge shows **Off**).
2. Click **Set up**. A QR code and a **Setup key** appear.
3. In your authenticator app, add an account and scan the QR code (or type the setup key).
4. Enter the 6-digit code the app shows and click **Verify**.
5. Yaqiz shows 10 recovery codes. Click **Copy codes** or **Download** (`yaqiz-recovery-codes.txt`) and store them
   somewhere safe, then click **Done**. The codes are not shown again.

![Two-step verification card on the profile page with the QR code and setup key](images/01-two-step-setup.png)

**When your administrator requires it**, the first sign-in after your password shows **Set up two-step
verification** with the same QR code. Enter the code, click **Verify and continue**, save the recovery codes and click
**I saved my codes, continue**.

**Signing in with a code.** After your password, enter the code and click **Verify**. Lost your phone? Click **Use a
recovery code** and type one of your saved codes (format `1a2b3c-4d5e6f`); each code works once. After five wrong
codes, or if you wait more than five minutes, you start again with your password.

**Managing it later.** The card shows how many recovery codes are left. Click **New recovery codes** to replace them,
or **Turn off** (not offered when your administrator requires two-step verification); both ask for a current code
from your app. *(Changed in 2.0.3)* Wrong codes count as failed sign-ins here too. If you lost both your phone and your
recovery codes, ask your administrator to reset your two-step verification.

## Your profile

Open **Profile** from the menu under your initials. Besides the password and two-step verification cards it holds:

* **Personal information**: **First name**, **Last name**, **Email** (used for email notifications), **Title**,
  **Phone number** and **Time zone**. Click **Save** after a change. *(new in 1.1.21)* With a local account, **First
  name**, **Last name** and **Email** must be filled in and cannot be cleared; directory and single sign-on accounts
  take them from there.
* **API token**: a personal token for scripts and CI/CD pipelines, with an example `curl` command for uploading a scan.
  Click **Create token** and choose when it expires (after 30, 90, 180 or 365 days, or never). The token is shown
  **once**, when it is created: copy it into your script's or CI system's secrets. *(new in 1.1.23)* Click the copy
  button next to it: it says **Copied** only when the token really was copied. If the browser blocks copying, Yaqiz
  selects the token and says "The browser blocked copying. The text is selected: press Ctrl+C to copy it." (Cmd+C on a
  Mac). One click on the token also selects all of it. Yaqiz keeps only a fingerprint, so
  afterwards the card shows only the token's first characters and when it was created, last used and expires. If a
  token is lost, click **Replace token** (the old one stops working at once); **Revoke** deletes it, and *(changed in
  2.0.3)* so does changing your password. Treat a token like a password: it has all of your permissions. A token cannot
  create a new token or change two-step verification: those need a sign-in in the web interface. The menu entry **API
  token** jumps straight to this card.

  ![The API token card on the profile page: the token's first characters, when it was created, last used and expires, with Replace token and Revoke](images/01-api-token.png)
* **Account**: your username, how you sign in, your **Global role**, your **Groups**, and your last login.
* **Your permissions**: the permissions you hold everywhere. If it says you have none, your access comes from
  memberships on organizations and assets (chapter 2).

## The layout

![Home page with the sidebar, the top bar and the Command Center](images/01-home.png)

**Sidebar.** The menu on the left is grouped into sections. Click an entry with an arrow to expand it. Use the **«**
button next to the logo to collapse the sidebar to icons and **»** to expand it again; Yaqiz remembers your choice.
*(changed in 1.1.26)* The logo is a lime ring on a near-black disc, in the sidebar, on the sign-in page and in the
browser tab. From 1.1.23 to 1.1.25 it was a ring of five parts in the colors of the Posture Score, and before that a
blue square with a "Y"; the posture ring on Home is unchanged. The screenshots in this guide may still show an older
logo. *(new in 1.1.19)* Under the product name, the sidebar shows your **Team name** when your administrator set one.

*(Changed in 2.0.0)* The menu has six sections, in this order, and many entries have new names (for example
**Statistics** was **Insights**, **My tasks** was **My work** and **Playbooks** was **Triage engine**):

* **Workspace**: **Home**, **Dashboards**, **Statistics**, **My tasks**, **Reports** (Created, Layouts, Scheduled) and
  **Calendar**. **Statistics** holds Leadership, Risk, Coverage, Fix progress and Sources, since 1.1.14 **Aging** and
  since 1.1.15 **Endpoints**. *(new in 1.1.18)* Superusers choose the Statistics pages for everyone, so your list can
  differ, and *(new in 1.1.21)* a page can be shown to chosen people only.
* **Findings**: **Findings** (Fix first, Open, Fixed, Risk accepted, All, Bundles, Write-ups). *(New in 2.1.0)* **Fix
  first** lists the open findings in the order to work on them: by risk level, from Urgent to Low, and within a level by
  SLA date *(changed in 2.2.2)* ([chapter 4](04-working-with-findings.md)).
* **Respond**: **Playbooks** (Playbooks, Run history, Outbox, Incoming webhooks), **Vulnerability explorer**,
  **Advisories** (new CVEs, exploited vulnerabilities and vendor advisories), **Root causes**, **Accepted risks** (with
  the tab **Controls**, *new in 2.2.2*) and **Ticketing** (issue trackers).
* **Scope**: **Organizations**, **Assets** (All, Structure, Bulk changes, Missing context, Data quality),
  **Assessments**, **Scans**, **Endpoints** (All, Vulnerabilities, Uploads), **Software** (All, Vulnerabilities,
  Uploads), **Libraries** and **Footprint**.
* **Intake**: **Upload scan**, **Connected tools** (scanner API connectors, and *(new in 1.1.23)* asset inventory
  connectors) and **Custom formats**.
* **Settings**: configuration pages, shown only to administrators (see
  [What you can see](#what-you-can-see-permissions-and-optional-features)).

**Short menu** *(new in 1.1.21)*. If every role you hold has **Short menu** switched on, the sidebar shows only
**Home**, **Dashboards**, **Statistics**, **Reports** and **Calendar**, plus **Settings** if you hold a configuration
permission, and the search box offers the same pages. Administrators use it for people who only read, such as
executives ([chapter 7](07-administration.md#users-groups-and-roles)). It changes the menu only: what you may see and
do still follows your roles.

**Top bar.** From left to right:

* **Search findings, assets, CVEs…** opens the search box (also **Ctrl K**, or **⌘ K** on a Mac, and the **Search**
  field at the top of the sidebar). Type at least two characters to find findings (by title, CVE or library),
  assets, organizations, assessments, scans, vulnerabilities and menu pages. Use the arrow keys and Enter to open a
  result, or choose **Search findings for "…"** to see a filtered findings list. Results only include what you may
  see.
* The book icon opens the **API documentation** in a new tab.
* The moon or sun icon switches between light and dark theme. Until you choose, Yaqiz follows your operating system
  setting; your choice is remembered in this browser.
* The bell shows your **Alerts**, with a red badge for unread ones. Click an alert to open the related page; click
  **Mark all read** to clear the badge.
* Your initials, username and role open the menu with **Profile**, **API token** and **Sign out**.

**Choosing your notifications.** **Settings › Notifications › My alerts** (page **My alerts**) lets you tick,
per event (for example **SLA breached**, **Review requested** or, *new in 2.1.0*, **Retest requested**), whether it
reaches you as an **In-app alert** in the bell and by **Email**; click **Save**. The **Advisories** group holds the
alerts about new advisories, for example **New exploited vulnerability (CISA KEV)**. Email needs an address in your
profile and mail enabled by your administrator. If your sidebar has no Settings section, open the page at the address
`/settings/notifications` (after the Yaqiz address, for example `https://vm.example.com/settings/notifications`).

**Banners.** Colored bars above the top bar carry messages from your administrator (some have a **Dismiss** link). A
red bar saying Yaqiz is in read-only mode means you can view and export, but not change anything for now. *(new in
1.1.21)* A red bar saying Yaqiz is view only, for example "No license is installed. Yaqiz is view only until an
administrator installs one under Settings › License.", means that no valid license is installed (see [Without a valid
license](#what-you-can-see-permissions-and-optional-features)).

**Lists.** Most pages are tables: click a row to open it, click a column header to sort, use **Add filter** and the
search field to narrow the list, and **Columns** to choose visible columns (remembered in this browser). *(New in
2.2.0)* **Views** above a findings list keeps its filters, sorting, columns and page size under a name, for you or for
your team ([Filters and saved views](../findings/06-filters-and-views.md)). The footer shows the Yaqiz version, which is
useful when you contact support.

## Home: the Command Center

**Workspace › Home** greets you and summarizes how findings flow from your scanners to a fix. Every number counts
only the organizations and assets you may see, and every tile is a link to the matching list.

1. Pick the time window at the top right: **7d**, **30d**, **90d** or **1y** (remembered in this browser). *(new in
   1.1.23)* For any other period, click **Custom**, pick the first and the last day on the calendar, and click
   **Apply**. Each number is compared with a period of the same length just before.
2. Read the **Posture Score** (out of 1000: **Strong** from 800, **Needs attention** from 600, otherwise **At
   risk**) and its parts: **Open severity burden**, **SLA posture**, **Coverage confidence**, **Exploit pressure**
   and **Automation health**. The tile **Weakest posture area** names the part that would raise the score most. As
   long as none of the assets you can see has been scanned, there is no score: the card says **No score yet** and
   offers **Upload scan** and **Connect a scanner**, because nothing found is not the same as secure.
3. Follow the **Flow** card: **Processed** findings in the window, **Unique after dedupe**, **Ready to work** (open
   findings rated Urgent or Needs action) and **Resolved**, plus **Top sources** and **Open by risk**.
4. Use the tiles below to jump to work: **Needs attention** (past-SLA Critical/High or known exploited findings; *since
   2.2.2* without those whose attack a control blocks and whose risk is Medium or Low), **Open findings**, **Vulnerable
   assets**, **In progress**, **Assets scanned**, **Accepted risk** and **Reduced with controls** *(changed in 2.2.2:
   the open findings with a [control](04-working-with-findings.md#controls) in place)*.
5. *(new in 1.1.23)* Look at the **Snapshot** card for the whole installation as it is now: your assets by type,
   end-of-life and never-scanned assets, open findings, software and its CVEs, fix progress, connected tools and
   advisories. Every number opens the list behind it
   ([Snapshot](../reports/01-home-and-posture.md#snapshot)).

While you can see no assets and no findings, Home shows a **Get started** card with **Upload scan** (if you may
upload scans), **Set up a connector** (if you manage connectors) and **Add an organization** (if you may add
organizations or assets). Chapters 2 and 3 cover these steps.

## My tasks

**Workspace › My tasks** (called **My work** before 2.0.0) is your personal to-do list. It collects:

* findings assigned to you that are open or in review (**Assigned to me**),
* findings whose review you were asked for (**Review requested**),
* active accepted risks you own or approve that expire within 30 days (**Accepted risk expiring**),
* pending accepted risks you may approve (**Approval requested**),
* *(new in 2.2.2)* the controls that wait for your approval (**Approval requested**),
* *(new in 2.2.3)* the controls that you have to confirm as the owner of the finding (**Confirmation requested**),
* *(new in 2.2.2)* the controls that end within 30 days (**Control ends**): those you asked for, and those you confirmed or
  approved, when you may ask for them again ([chapter 4](04-working-with-findings.md#controls)),
* *(new in 1.1.28)* the open findings your teams own that nobody has taken yet (**Unclaimed team work**).

*(New in 2.1.0)* Retests are not listed here: when you are asked for one, the alert bell says "Retest requested:" and
the title of the finding, and the alert opens the finding ([chapter 4](04-working-with-findings.md#retest-a-fix)).

![My tasks with the four counters and the section Waiting for your decision](images/01-my-work.png)

1. Check the counters: **Overdue** (due today or earlier), **Due in 7 days**, **Reviews waiting** and **Waiting on
   others** (reviews you requested). Click a counter to jump to its items.
2. Narrow the list with the tabs **All**, **Findings**, **Reviews**, **Accepted risks** and **Controls** *(new in
   2.2.2)*. **Waiting for your decision** comes first *(new in 2.2.3)*: the accepted risks and controls that somebody
   else waits for. The other items are grouped into **Overdue**, **Due in 7 days**, **Later** and **No due date**; the due
   date is the finding's SLA date, the accepted risk's expiration date or the last day of a control. Switch between list
   and grid with the two icons at the top right.
3. Click the button on an item (**Resolve finding**, **Complete review**, **Review accepted risk**, **Approve accepted
   risk** or, *new in 2.2.2*, **Decide on control**, **Confirm control** *(new in 2.2.3)* or **Extend control**) to open
   it, or **Start triage** to open all your open assigned findings in the findings list.
4. *(New in 1.1.28)* If you are a member of a team, **Unclaimed team work** lists the open findings whose **Owner
   team** is one of your teams and that nobody is assigned to, those due first at the top. Click **Take it** to assign
   a finding to yourself: your team stays its owner team, and the row reads "Assigned to you". If a colleague took it
   first, the row reads "Taken by" and their name. Without the permission to edit the finding, the row offers **View**
   instead. The link below the section opens them all in the findings list.
5. On the right, **My team's queue** counts the open findings your teams own (**Open team queue** opens them) and how
   many are "not taken by anyone yet". **Shortcuts** link to **My open findings**, **Findings I review**, **Urgent
   findings without an owner** and **Accepted risks**. *(Changed in 1.1.28)* The team queue counts what the
   **Group** filter of Statistics counts: the findings whose owner team is one of your teams, and the findings assigned
   to one of their members while no team owns them. Being a member of an asset or an organization no longer counts:
   members can see findings, they do not own them
   ([Owner and group](../assets/04-owners-and-members.md#owner-and-group-whose-work-is-it)).

When nothing is waiting, the page says **You're all caught up**.

## What you can see: permissions and optional features

Two colleagues can see different menus and different data. Three things decide what you see:

* **Your access to data.** You see only the organizations and assets where you hold a role, either through a
  membership (on an organization or asset, for you or one of your groups) or through a global role that applies
  everywhere. Everything below them (assessments, scans, findings) follows, and so do search results, Home numbers
  and reports. Chapter 2 explains memberships and roles. Superusers see everything.
* **Your permissions.** Some menu entries need a configuration permission: **Intake › Connected tools** needs
  `config.connectors` and **Respond › Playbooks** needs `config.rules`. The **Settings** section appears only for
  superusers and users with at least one configuration permission; some of its pages then show "You can view this
  configuration, but changing it requires … permission". If you may configure assets (`asset.configure`) but hold no
  configuration permission, the section shows just **Risk & matching › Duplicate groups**. *(Changed in 1.1.21)* The
  menu also leaves out the pages you cannot read, for example **Findings** without the permission to view findings
  and **Intake › Upload scan** without the permission to upload scans. On the other pages, the buttons, menus and
  selection checkboxes for actions you may not use are hidden, for example **New organization**, **Edit**, **Delete**
  or **Bulk edit…**. A page that exists only for one action, such as **Upload scan** or **New
  asset**, names the permission it needs instead of showing its form: "You need the `upload.scan` permission to upload
  scan reports." What you may do has not changed: the server refused these actions before as well.
* **Optional features.** Administrators turn optional modules on or off for everyone under **Settings › Optional
  features** (called **Feature flags** before 2.0.0). **Footprint** (feature Footprint), **Root causes** (feature Root
  cause correlation), **Connected tools** (feature Connected tools) and **Playbooks** (feature Playbooks) disappear from
  the menu when their feature is off. *(New in 1.1.26)* **Workspace › Calendar** and **Findings › Bundles** disappear
  the same way, also from the short menu and the search, when an administrator turns off **Calendar** or **Bundles**
  under **Settings › System settings**; opened from a bookmark or a link, the page says that it is turned off.

**Without a valid license** *(new in 1.1.21)*. Until an administrator installs a valid license, or once a license has
expired and its grace period has ended, Yaqiz is view only for everyone, administrators included. You can open every
page, but nothing can be added, changed, deleted, uploaded, exported or reported, and the buttons for it are not shown.
Requests with an API token are refused, so scripts and CI pipelines stop, and no new token can be created,
*(changed in 1.1.26)* also not by a script that asks for one with a user name and password. Scheduled jobs, such as
connector syncs, playbooks, report emails and advisory feeds, wait. Your profile, password and two-step verification,
revoking an API token and **Settings › License** keep working. As soon as a license is installed, everything works
again ([License](07-administration.md#license)).

If a page or button described in this guide is missing, check **Profile › Your permissions** and ask your
administrator. Installing Yaqiz and setting up directory sign-in, single sign-on, email and backups are covered in the
installation guide (`docs/on-prem-installation.md` in the release package).

Next: [2. Inventory](02-inventory.md)
