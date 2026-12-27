# Users, groups and roles

[Documentation](../README.md) › [Administration](README.md)

Two things decide what someone can do in Yaqiz: where they hold a role (globally, or on an organization or asset) and
which permissions that role contains. This page explains the built-in roles, the configuration permissions for the
administration pages, custom roles, and how to manage users, service users and groups. It also explains what Yaqiz
shows before an action takes access away from an owner, and how to hand their work over *(new in 1.1.28)*. How people
sign in is covered in [Sign-in](02-sign-in.md). Giving people a role on one organization or asset, and the owners of an
asset, are covered in [Owners and members](../assets/04-owners-and-members.md).

## Where a role applies

A **role** is a set of permissions. You grant it in three ways:

* as the **Global role** of a user: it applies to every organization and asset;
* as the **Global role** of a group: every member of the group gets it everywhere;
* as a **membership** on one organization or asset: open it, go to the **Members** tab and click **Add member**, or
  select assets on **Scope › Assets › All** and choose **Give access…**. A role on an organization applies to all
  its assets.

Everything below an asset (assessments, scans, findings) follows. Superusers see and may do everything.

*(Changed in 1.1.28)* A role gives access, not ownership. Members of an asset or an organization can see it; they do
not own it or its vulnerabilities. An asset's owners are its **Server owner**, **Database owner**, **Application
owner** and **Business owner**, and a vulnerability is owned only by its owner team and its assignee
([Owners and members](../assets/04-owners-and-members.md)). A team or a person can hold an owner role only while it can
see the asset and its vulnerabilities.

People see only what their roles allow *(new in 1.1.21)*. Buttons, menus and bulk selection for actions they may not
take are not shown: **New asset**, **Edit**, **Delete**, **Upload scan**, **Bulk edit**, **Give access…** (called
**Assign owner…** before 1.1.28), **Export**, **Change status** and the other triage actions, adding and removing
members, uploads. A list offers no selection checkboxes when none of its bulk actions is allowed. Pages that exist only
to do one thing, such as **New finding** or **Intake › Upload scan**, say which permission is needed instead of
showing a form, and the menu leaves out pages a person cannot read (**Findings** needs the finding view permission).
What people may do has not changed: the server refused these actions before as well.

## Built-in roles

| Role | What it allows |
|---|---|
| **Viewer** | View everything in scope |
| **Uploader** | View, plus upload and update scans (for CI/CD service users) |
| **Analyst** | View, upload scans, triage and edit findings, assessments and scans; generate reports and export |
| **Maintainer** | Analyst, plus edit assets, delete objects, give and remove access and choose the owners of assets, approve or reject accepted risks and controls *(new in 2.2.2)* |
| **Owner** | Maintainer, plus delete assets, edit and delete organizations, give and remove the **Owner** role |

Maintainer and Owner as a **global** role also allow creating organizations. Built-in roles cannot be changed.
*(Changed in 2.0.0)* **Viewer**, **Uploader** and **Analyst** were called **Reader**, **API_Importer** and **Writer**.
What they allow did not change, and every membership keeps its role.
*(Changed in 1.1.28)* The descriptions say what a membership is: the **Owner** role reads "Full control of the asset,
including deleting it and choosing its owners. Membership is access, not ownership." Holding the **Owner** role on an
asset does not make anyone its owner.

**Member permissions** *(changed in 1.1.28)*. Two special permissions decide who gives access and who chooses owners.
In **Settings › Roles** they now read:

| Permission | What it allows |
|---|---|
| **Give and remove access (except owner access roles) and choose the asset's owners** (`member.manage`) | Add and remove members, **Give access…** and **Remove access** on **Scope › Assets › All**, and set or clear the Server, Database, Application and Business owner |
| **Give and remove owner access roles** (`member.manage_owner`) | Also give or take away a role marked **Owner access role**, such as the built-in **Owner** |

What they allow is otherwise unchanged. You can only give a role whose permissions you hold yourself. Held through a
global role, `member.manage` is also needed to change the [Default owners](11-default-owners.md) rules.

## Configuration permissions

Configuration permissions open the administration pages. They apply only through a global role, and only a superuser
can grant them.

| Permission | Code |
|---|---|
| Manage users, Manage groups, Manage roles | `config.users`, `config.groups`, `config.roles` |
| Edit system settings | `config.settings` |
| Manage SLA configurations | `config.sla` |
| Manage risk models | `config.risk_models` |
| Manage scanners, Manage environments | `config.scanners`, `config.environments` |
| Manage connected tools and ticketing | `config.connectors` |
| Manage playbooks | `config.rules` |
| Manage team alerts | `config.notifications` |
| Manage custom formats | `config.parsers` |
| View audit logs | `config.audit` |
| Manage write-ups and report layouts | `config.templates` |

*(Changed in 2.0.0)* The codes `config.risk_models` and `config.scanners` were `config.engines` and
`config.test_types`; the 1.x API for scripts (`/api/v2/`) still shows the old codes.

*(New in 2.1.0)* **Manage groups** also covers **Settings › SSO group mappings**, where the groups of your directory or
identity provider become teams in Yaqiz ([SSO group mappings](02-sign-in.md#sso-group-mappings-new-in-210)).

**Edit system settings** covers System settings, System status, Match rules, Duplicate groups, Fix guidance,
Auto-enrichment, Advisory feeds, Custom fields, Asset attributes, Regulations, Comment types, *(new in
1.1.13)* the [End-of-support list](04-end-of-support-list.md), *(new in 1.1.14)* [Vulnerability
aging](08-vulnerability-aging.md), *(new in 1.1.15)* [Software check](09-software-check.md), *(new in 1.1.24)*
[Vulnerability routing](10-vulnerability-routing.md) and *(new in 1.1.28)* [Default owners](11-default-owners.md)
(changing the rules also needs `member.manage` held through a global role) and the fixes on **Scope › Assets › Data
quality** ([Data quality](../assets/09-data-quality.md)). Users who hold any configuration permission see the
**Settings** section; on pages they may not change, they read "You can view this configuration, but changing it
requires … permission". Users who may configure assets but hold no configuration permission see only **Settings › Risk
& matching › Duplicate groups**.

## Custom roles

1. Open **Settings › Roles**. Select a role and click **Clone**, or click **New custom role** and choose **Start from**.
2. Enter a **Name** and a **Description**.
3. Under **Object permissions**, click a cell to switch view, add, edit or delete for an object; click a row or column
   heading to switch all of it.
4. Add **Special permissions** such as **Approve or reject accepted risks and controls**, **Generate reports** or
   **Upload scans and update scans**, and, as a superuser, **Configuration permissions**.
5. Click **Save**.

**Owner access role** *(called **Owner role** before 1.1.28)* marks roles that only holders of **Give and remove owner
access roles** (`member.manage_owner`) may give or take away as a membership. Such a role gives access, not ownership;
held globally, it also shows every bulk change and endpoint upload. Only superusers can switch it. A role that is still
assigned, as a global role, in a membership or in the default group, cannot be deleted.

*(New in 2.2.2)* The permissions of **Accepted risks** (view, add, edit, delete) and **Approve or reject accepted risks
and controls** (called **Approve or reject accepted risks** before 2.2.3) also decide who sees, adds, ends and approves
the controls that lower the risk of a finding. No role has to change after the upgrade ([Who may do
what](../findings/09-controls.md#who-may-do-what)). *(New in 2.2.3)* The system settings can name the teams and people who
have to approve a control. They need this permission too ([Who approves
controls](07-system-settings.md#who-approves-controls-new-in-223)).

### Removing view permissions *(new in 1.1.28)*

People and teams who can no longer see an asset or its vulnerabilities cannot own them. So before it saves a role that
loses **view** on **Assets** or **Findings** (`asset.view`, `finding.view`), the role editor asks first, in a dialog
named **Save** and the role's name: "Without asset.view, the holders of Executive viewer can no longer see
assets or vulnerabilities through this role." It counts:

* the people and teams that hold the role;
* the owner roles (Server, Database, Application or Business owner) held on assets they could no longer see;
* the open vulnerabilities that would lose their owner.

Click **Save** to go ahead, or **Cancel**. There is no handover here: owners set by hand or by a connector stay owners,
but routing skips them; owners set by the default owner rules move to the next rule that fits, or are cleared; open
vulnerabilities they can no longer see lose them as owner and are routed again. This runs in the background ("Owners
are being updated in the background."). To hand the work of one person or team over, change their access on their own
page instead ([When someone loses access](#when-someone-loses-access-new-in-1128)). Giving a role `asset.view` or
`finding.view` runs the default owner rules ([When someone gains access](#when-someone-gains-access-new-in-1128)).

### Short menu *(new in 1.1.21)*

**Short menu** on a custom role gives the people who hold it a menu with only **Home**, **Dashboards**, **Statistics**,
**Reports** and **Calendar** (and **Settings** if they hold a configuration permission). The search box (**Ctrl K**)
offers the same pages. Use it for people who only read, such as executives who follow dashboards, Statistics and reports.
*(Since 1.1.26)* **Calendar** is left out while it is turned off under **Settings › System settings**
([System settings](07-system-settings.md)).

![A custom role with Short menu switched on](../images/role-short-menu.png)

* It changes the menu only: what they may see and do still follows the role's permissions.
* A person gets the short menu only when **every** role they hold has it. A role without it, as a global role, a
  group's role or a role on an organization or asset, gives them the full menu. Superusers always get the full menu.
* Built-in roles cannot be changed: create a custom role or clone one. A clone keeps the setting.

<img src="../images/short-menu.png" width="256" alt="The short menu of an executive: Home, Dashboards, Statistics with its pages, Reports and Calendar">

### Example: a read-only view for executives

1. **Settings › Roles › New custom role**. Name it, for example "Executive viewer", and start from **Viewer**. Tick
   **Generate reports**, switch on **Short menu**, and click **Save**.
2. **Settings › Users › New user**: first and last name, email address, password, and **Global role** "Executive
   viewer".
3. **Statistics › ⋮ › Add page**, or **Page settings** of an existing page: under **Visible to**, choose **Only chosen
   people and groups** and tick the executives ([Statistics pages for chosen people](../reports/02-insights.md)).

![Roles page with a custom role selected and its object permissions](../user-guide/images/07-roles.png)

## Users

1. Open **Settings › Users** and click **New user**.
2. Fill in **Username**, **First name**, **Last name**, **Email**, **Password** and the **Global role**. **Active** is
   ticked; tick **Superuser** or **Service user** where needed.
3. Click **Create user**.

*(Changed in 1.1.21)* A person needs a first name, a last name, an email address and a password; a **Service user**
needs only a username. No two accounts can have the same email address (letter case does not count), and a person's
first name, last name and email address cannot be cleared, here or in their profile. Accounts created earlier without
them keep working; the form asks for them the next time the account is saved. Directory and single sign-on accounts
take their names from there.

Directory and single sign-on accounts are created at their first sign-in and need no form ([Sign-in](02-sign-in.md)).
Only superusers can make someone a superuser, and other administrators can only grant roles whose permissions they
hold themselves.

A user's page shows **Profile & access** (where you can set a **New password** and change the **Global role**),
**Effective permissions** with the access that comes through groups and memberships, the organization and asset
memberships, the **Account** card (how they sign in, whether MFA is enabled, the last login) and their **Groups**. The
header offers:

* **Unlock** *(new in 2.0.0)*, when the account is locked after failed sign-ins: the list and the user's page mark it
  **Locked**; its tooltip says how many failed attempts locked it, from one address or from several. **Unlock** lifts
  every lock on the account, for every address at once, and the audit log records it ([Sign-in
  protection](02-sign-in.md#sign-in-protection));
* **Reset MFA**, when two-step verification is on for that user ([Sign-in](02-sign-in.md));
* **Deactivate**: they can no longer sign in or use their API token, and their history is kept. The list shows them as
  **Inactive**. **Reactivate** gives the account back at once;
* **Delete**: prefer **Deactivate**, which keeps their actions attributable.

*(Changed in 1.1.28)* **Profile & access** no longer has an **Active** checkbox: use **Deactivate** and **Reactivate**.
**Deactivate** and **Delete** first show what they change for owners and offer a handover, and so does a **Save** that
gives the user another global role or removes **Superuser** when it affects owners
([When someone loses access](#when-someone-loses-access-new-in-1128)).

You cannot deactivate or delete yourself. Deactivating, deleting or unlocking an account that holds permissions you do
not hold needs a superuser. *(Changed in 2.0.3)* So does seeing when its API token was created, last used and expires.

## Service users

A service user is an account for a pipeline or an integration. It cannot sign in to the web interface and does not need
two-step verification. Tick **Service user** when you create it, give it the **Uploader** role on the organizations
it uploads into, then click **Create token** on its **API token** card. See
[API tokens](../automation/03-api-tokens.md).

## Groups

1. Open **Settings › Groups** and click **New group**. Enter a **Name**, a **Description** and, optionally, a **Global
   role**, then click **Create group**.
2. On the group's page, choose a **User** and a **Role in group** and click **Add member**.
3. Give the group a role on organizations or assets through their **Members** tab, so all its members get it.

One group per team is a good start. *(Changed in 1.1.28)* A team owns the open vulnerabilities it is the **Owner team**
of (given by routing, a playbook or by hand), and those assigned to one of its members while no team owns them; a
membership of an organization or asset no longer makes anyone an owner. The findings filter **Owned by group ID (or
none)** lists what a team owns. A group can also be the **Server owner**, *(new in 1.1.28)* **Database owner** or
**Application owner** of assets ([Owners and members](../assets/04-owners-and-members.md)), the owner a
[default owner rule](11-default-owners.md) gives, and the team of a route or the **If nobody can take it** team of
[Vulnerability routing](10-vulnerability-routing.md), such as the **Database team**.

*(New in 1.1.28)* A team owns only what the team itself can see. Give the group a role on the organizations (or the
assets) it handles through their **Members** tab, or a global role, with a role that can see assets and
vulnerabilities: what its members can see does not count. Otherwise default owner rules skip the team, routing passes
it by, and an owner role set by hand shows as an owner problem on **Scope › Assets › Data quality**.

Removing a member (**Remove from group**), **Delete group** and a new **Global role** of the group show what they change
for owners first ([When someone loses access](#when-someone-loses-access-new-in-1128)). A default owner rule left
without any owner because its teams and people were deleted is turned off and says so; a route whose team was deleted
leaves those vulnerabilities as they are, and the routing page warns.

Under **Settings › System settings**, section **Users**, the **Default group** and **Role in the default group** are
given to every new user, including directory and single sign-on users at their first sign-in.

*(New in 2.1.0)* **Settings › SSO group mappings** fills groups for you: people who sign in through LDAP or single
sign-on join the Yaqiz group mapped to their directory's or identity provider's group, with a role if you choose one,
and leave it when they are no longer in that group ([SSO group mappings](02-sign-in.md#sso-group-mappings-new-in-210)).

## When someone loses access *(new in 1.1.28)*

An owner must be able to see what they own. These actions can take that away, so Yaqiz first shows what they change
for owners:

| Action | Where | Needs |
|---|---|---|
| **Deactivate**, **Delete** | The user's page | **Manage users** |
| A new **Global role**, or **Superuser** removed, then **Save** | **Profile & access** on the user's page | **Manage users**; removing **Superuser** needs a superuser |
| **Remove from group** on a member, **Delete group**, a new **Global role**, then **Save** | The group's page | **Manage groups** |
| Removing a member | The **Members** tab of an organization or asset ([Owners and members](../assets/04-owners-and-members.md)) | Managing its members |

Deactivating, deleting and removing a member always ask first. A role change asks only when it affects owners;
otherwise it is saved at once. The dialog reads "Checking what this changes for owners…", then lists, under **What
changes for owners, on N assets**:

* owner roles set by hand or by a connector, which stay: "alice stays Server owner of srv01.example.com but can no
  longer see it; its vulnerabilities go to Ops team until you hand over". Ops team is the **If nobody can take it**
  team of the route; without a usable one the sentence ends "its vulnerabilities get no owner until you hand over",
  or names each category when they go to different teams;
* owner roles set by a default owner rule, which go to the next rule that fits ("Server owner of srv02.example.com
  moves to Linux team") or are emptied ("Server owner of srv03.example.com is cleared");
* the open vulnerabilities that would lose their owner: "12 open vulnerabilities would lose their owner, who could no
  longer see them, and be routed again unless you hand them over";
* owner roles on assets you cannot see, counted only.

When nothing is affected, it reads "No owner role and no open vulnerability is affected." When the check fails, it
says "What this changes for owners could not be checked: …" (with **Try again** where it can); you can still go ahead.

*(New in 2.1.0)* A sign-in that takes a person out of a group through an SSO group mapping asks nobody and offers no
handover ([SSO group mappings](02-sign-in.md#sso-group-mappings-new-in-210) says what to check).

Deleting a person or a team empties its owner roles: the default owner rules fill them where a rule fits, and its
vulnerabilities are routed again.

### Hand over

**Hand over to** offers **Nobody** (the default), **A team** or **A person**, but not the one losing access. Choose the
team or the person, then confirm. They take over:

* the owner roles listed that are not set by a default owner rule;
* the open vulnerabilities listed: a person becomes their assignee, a team their owner team, in place of the one
  losing access. An assignee or owner team the vulnerability has besides them is kept.

What a handover can and cannot do:

* It changes only what you could change by hand: owner roles on assets where you may choose the owners
  (`member.manage`), and vulnerabilities you may edit. The rest is handled as without a handover, and the dialog then
  says so: "3 could not be handed over: you cannot edit them. They are handled as without a handover."
* It never takes an owner role that a default owner rule set: that one follows its rule.
* The business owner is a person: a team cannot take it over.
* The team or the person must be able to see every asset concerned. Otherwise nothing is done and the dialog says, for
  example, "Linux team cannot view 2 of these assets." Give them access first (**Give access…**), or choose someone
  else.
* What is handed over counts as set by hand: default owner rules and routing no longer change it.

Without a handover, the open vulnerabilities lose that owner and are routed again: they get the owner routing gives
now, or **No owner** ([Vulnerability routing](10-vulnerability-routing.md)). Owner roles set by hand or by a connector
stay, shown as a problem on the asset's **Owners** card and counted on **Scope › Assets › Data quality**, until
you choose other owners ([Data quality](../assets/09-data-quality.md)).

Every vulnerability that loses its owner gets a note, such as "Owner alice removed after deactivation: no longer able
to see this vulnerability. Handed over to Linux team." The audit log records each change and a summary
([System status and audit log](06-system-status-and-audit.md#audit-log)). When the change concerns many assets, it
runs in the background: "Owners are being updated in the background."

**Example.** Alice leaves the company. She is the **Server owner** (set by hand) of two servers, and 12 open
vulnerabilities are assigned to her. Bob, her colleague, can see both servers.

1. Open her page under **Settings › Users** and click **Deactivate**.
2. Read the list: she stays Server owner of both servers but can no longer see them, and 12 open vulnerabilities would
   lose their owner.
3. Under **Hand over to**, choose **A person** and **bob**, then click **Deactivate**.

Bob becomes the Server owner of both servers (set by hand) and the assignee of the 12 vulnerabilities. Without the
handover, the vulnerabilities would be routed again, and the two servers would show an owner problem until someone
chose a new Server owner.

### From a script

Each action has a read-only preview, `GET …/impact/`: `/api/v3/users/{id}/impact/?action=deactivate` (or `delete`, or
`role` with `global_role` and `is_superuser`), `/api/v3/groups/{id}/impact/?action=delete` (or `role`),
`/api/v3/groups/{id}/members/{member_id}/impact/`, `/api/v3/roles/{id}/impact/?permissions=…`, and the member
previews of assets and organizations. A handover is `handover_user` or `handover_group` with the id: in the query
string of a `DELETE`, in the body of a `PATCH`.

```bash
curl -s -H "Authorization: Token $YAQIZ_API_TOKEN" "https://vm.example.com/api/v3/users/42/impact/?action=deactivate"
curl -s -X PATCH -H "Authorization: Token $YAQIZ_API_TOKEN" -H "Content-Type: application/json" \
  -d '{"is_active": false, "handover_group": 7}' "https://vm.example.com/api/v3/users/42/"
```

The answer adds `handed_over` and `not_handed_over` (and `queued` when the work runs in the background). *(Changed in
1.1.28)* A `DELETE` with a handover answers 200 with these counts instead of 204.

## When someone gains access *(new in 1.1.28)*

When someone gets access (a user reactivated or given a global role or **Superuser**, a person added to a group, a
group given a global role, a new membership on an organization or asset, a role given `asset.view` or
`finding.view`), Yaqiz:

* runs the [default owner rules](11-default-owners.md) for the assets they can now see, so a rule that skipped them can
  now give them an owner role;
* routes the open vulnerabilities of the assets where an owner role they hold becomes usable, and, for a team, the
  vulnerabilities without an owner that it can now take as the team or the **If nobody can take it** team of a route.

A grant is not an **Apply** of [Vulnerability routing](10-vulnerability-routing.md): other vulnerabilities keep their
owners. A directory or single sign-on account that joins the default group at its first sign-in, or *(new in 2.1.0)* a
group through an SSO group mapping, is taken up by the nightly ownership check.

## Who sees whom

User pickers (assignee, reviewer, owner) and @mentions list the people who share an organization with you: members of
your organizations and of their assets, the members of your groups, and the people who see every organization. User
administrators, and people who manage members of an organization or asset, still find everyone.

*(New in 2.2.4)* The same holds for teams, everywhere: in lists, fields, filters, uploads and the API, you find your own
teams, the teams with a role on your organizations or their assets, and the teams that see every organization. People who
manage groups, users, settings or members, and people who see every asset, still find all teams. A shared dashboard, view,
report layout or playbook names its maker only to people who can look that person up. A vulnerability or an asset that you
may see still shows its owner, also when that person or team belongs to another organization.

*(Changed in 2.0.3 and 2.1.0)* You can also save only people and teams you find this way; for teams, these are your own
and those with a role on your organizations or their assets. This holds for the assignee, the reviewers and the owner
team of a vulnerability, the **Technical contact**, **Team lead** and **Service manager** of an asset, the owner of an
assessment or scan, and the owner teams of assets and software. Through the API, any other id is answered like one that
does not exist.

*(Changed in 1.1.28)* Where Yaqiz names a person (assignees, members, note authors, owners and approvers of
accepted risks, assessment owners), their email address is shown only to those who hold **Manage users** and to the person
themselves. Others see the name and the user name: a group's member list then shows **Username** instead of **Email**,
and the people search of a Statistics page's **Visible to** no longer matches email addresses. Through the API, these
user details leave out `email`.

## Related

* [Sign-in](02-sign-in.md)
* [Owners and members](../assets/04-owners-and-members.md)
* [Default owners](11-default-owners.md)
* [Vulnerability routing](10-vulnerability-routing.md)
* [Data quality](../assets/09-data-quality.md)
* [API tokens](../automation/03-api-tokens.md)
* [System status and audit log](06-system-status-and-audit.md)
* [Upgrading to 1.1.28](../upgrade-notes.md#upgrading-to-1128)
