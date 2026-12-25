# Owners and members

[Documentation](../README.md) › [Model Your Assets](README.md)

Yaqiz keeps teams apart: you see an organization or an asset, and everything below it, only when you hold a role on
it. *(Changed in 1.1.28)* A role gives access, not ownership. Members can see an asset; they do not own it or its
vulnerabilities. Who is responsible is set apart from that, in the four owners of the asset.

This page explains where roles come from, the built-in roles, how to add and remove members, how to give or remove
access on many assets at once with **Give access…**, the four owners of an asset and how to set them, what happens to
owners when someone loses or gains access, who owns which vulnerability, how the **Owner** and **Group** filters count
a team's work, and how the contacts of an asset differ from its owners. Users, groups and the roles themselves are
managed by administrators ([Users, groups and roles](../administration/01-users-groups-roles.md)). Which category of
vulnerability goes to which owner is set under [Vulnerability routing](../administration/10-vulnerability-routing.md),
the owners of new assets by [Default owners](../administration/11-default-owners.md) *(new in 1.1.28)*, and
**Scope › Assets › Data quality** lists the owners that are missing ([Data quality](09-data-quality.md)).

## Who sees what

You see an organization, asset, assessment, scan or finding only when one of these gives you a role on it:

| Role given by | Applies to |
|---|---|
| A **global role** on your user or one of your groups | Everything |
| A membership on the **organization**, for you or one of your groups | All of its assets, also new ones |
| A membership on the **asset**, for you or one of your groups | That asset only (its organization: read-only) |

A membership on an asset does not reach its child assets. Search results, Home, Statistics, dashboards and reports
follow the same rule. Superusers see everything.

*(New in 2.1.0)* Your groups can follow your identity provider (OpenID Connect, LDAP or SAML). An administrator maps the
provider's groups to groups in Yaqiz (teams) under **Settings › SSO group mappings**. Each time you sign in, you join
the mapped groups the provider reports for you, and leave those it no longer reports
([SSO group mappings](../administration/02-sign-in.md#sso-group-mappings-new-in-210)).

*(Changed in 1.1.28)* Seeing is not owning. A member of an asset or of its organization owns none of its
vulnerabilities: a vulnerability is owned only by its owner team and its assignee
([Owner and group: whose work is it](#owner-and-group-whose-work-is-it)). The **Members** tab says so: "Members can see
this asset; they are not its owners".

## Roles

| Role | May |
|---|---|
| **Viewer** | View everything in scope |
| **Uploader** | View, upload and update scans (for CI/CD service users) |
| **Analyst** | View, upload scans, triage and edit findings, assessments and scans |
| **Maintainer** | Analyst, plus edit assets, delete objects, give and remove access, and choose the owners of assets |
| **Owner** | Maintainer, plus delete assets, edit and delete organizations, and give and remove the **Owner** role |

*(Changed in 2.0.0)* **Viewer**, **Uploader** and **Analyst** were called **Reader**, **API_Importer** and **Writer**;
what they may do does not change, and every membership keeps its role.

As global roles, **Maintainer** and **Owner** can also create organizations. Administrators can define more roles
under **Settings › Roles**. Your own global permissions are listed under **Profile › Your permissions**.

*(Changed in 1.1.28)* The **Owner** role is a role like the others: it gives full access, not ownership. Its
description reads "Full control of the asset, including deleting it and choosing its owners. Membership is access, not
ownership." Two permissions decide who gives access and who chooses owners; under **Settings › Roles** they read:

* **Give and remove access (except owner access roles) and choose the asset's owners** (`member.manage`, in
  **Maintainer** and **Owner**);
* **Give and remove owner access roles** (`member.manage_owner`, in **Owner** only): needed to give or take away a role
  marked **Owner access role**, such as the built-in **Owner**
  ([Users, groups and roles](../administration/01-users-groups-roles.md#built-in-roles)).

## Add a member

1. Open the organization or the asset and click the **Members** tab.
2. Click **Add member**, choose **User** or **Group**, select who, and pick a **Role**.
3. Click **Add member**.

![Members tab of Customer Apps with the Add member dialog](../user-guide/images/02-organization-members.png)

The **Members** tab of an organization reads "Members can see this organization and its assets; they are not owners.
Organization roles are inherited by its assets." *(changed in 1.1.28)*. Managing members needs `member.manage` there
(**Maintainer** or **Owner**). *(Changed in 1.1.21)* Without it, the **Members** tab shows no **Add member** and no
trash icons. You can only grant or remove a role whose permissions you hold there. *(Changed in 1.1.28)* Giving a role
marked **Owner access role**, such as **Owner**, needs `member.manage_owner`; the **Role** field says so. A team that
looks after a whole business unit is best added once on the organization: its **Members** tab covers all of its
assets.

A new member owns nothing. Adding one runs the default owner rules for the assets the member can now see, so a rule
that skipped them for want of access can give them an owner role
([When someone gains access](../administration/01-users-groups-roles.md#when-someone-gains-access-new-in-1128)).

### Remove a member *(new in 1.1.28)*

Click the trash icon in the member's row. The **Remove member** dialog asks, for example, "Remove alice (Viewer) from
this asset?". It first checks what the removal changes for owners: the owner roles the member holds on assets they
could no longer see, and the open vulnerabilities they own there. When they keep access some other way, it reads "No
owner role and no open vulnerability is affected." **Hand over to** passes their work to a team or a person. Click
**Remove**; the message reads "Member removed". What the dialog lists, and what a handover can and cannot hand over,
is described in [When someone loses access](#when-someone-loses-or-gains-access-new-in-1128).

## Give access…: a role on many assets at once

<a name="assign-owner-a-role-on-many-assets-at-once"></a>

*(Changed in 1.1.28: formerly **Assign owner…**)* A team that looks after a platform needs a role on the platform's
asset and on the assets of its servers. **Give access…** gives one person or one group a role on the ticked assets.
It gives access only: to make someone responsible, use the owner fields
([The four owners of an asset](#the-four-owners-of-an-asset)).

1. Open **Scope › Assets › All** and tick the assets. Filter first if that helps, for example by **Organization**.
2. Click **Give access…**. The dialog is titled with the count, for example **Give 3 assets access**, and reads
   "Members can see the asset and its findings. To make someone responsible, use the owner fields (Server, Database,
   Application, Business owner)."
3. Keep **Give access** selected. Choose **A group (team)** or **A person**, then pick the **Group** or the **Person**.
4. Choose the **Role on the assets**: **Viewer** views only, **Analyst** also triages and edits findings, **Maintainer**
   also edits the assets and manages members. The list also offers **Owner** and the roles your administrator created.
5. Tick **Also their child assets (for example the servers of a platform)** to give the same role on every asset below
   the ticked ones, at every level.
6. Click **Give access**. A message says on how many assets the role was added and how many already had it, for
   example "Access given on 2 assets (1 already had this role)".

![Give access to 3 assets: a group gets Maintainer, child assets included](../user-guide/images/02-assign-owner.png)

* The person or group becomes a member of each asset, as on its **Members** tab. Each new membership is recorded in
  the audit log.
* Nothing is taken away. Where they already have this role, nothing changes; a different role they hold is kept and
  the new one is added next to it.
* It is all or nothing. You need `member.manage` on every asset, child assets included, and may only give a role whose
  permissions you hold there; a role marked **Owner access role** also needs `member.manage_owner`. If one asset
  fails, nothing changes and the message names it: "Nothing was changed: you may not give the role … on …".
* At most 1,000 assets at once, child assets included.
* The button appears when you may manage members on at least one asset, through a global role or a membership.

*(new in 1.1.14)* From a spreadsheet, the `owner` (user names or e-mail addresses) and `owner_group` (group names)
columns of a bulk change give the **Owner** role, asset by asset, with a review before anything changes and an undo
afterwards. *(New in 1.1.28)* They are also accepted as `access` and `access_group`: like **Give access…**, they give
access, not ownership ([Addresses, owners and
applications](02-hierarchy-and-change-plans.md#addresses-owners-and-applications)). **Download current state** lists
each asset's members with the **Owner** role in these two columns.

### Remove access *(new in 1.1.28)*

The same dialog removes access from many assets at once:

1. Tick the assets and click **Give access…**. Choose **Remove access**: the dialog is titled, for example, **Remove
   access to 3 assets**, and reads "Removes every role the person or group has on the selected assets, as on each
   asset's Members tab. Access through an organization, a group or a global role stays."
2. Choose **A group (team)** or **A person**, pick who, and tick **Also their child assets** if needed.
3. Click **Check what this removes**. Nothing is removed yet. The dialog counts the assets and the open
   vulnerabilities concerned: "Server team loses the roles on 3 assets." and "No open vulnerability loses its owner."
   or "4 open vulnerabilities lose their owner, who could no longer see them, and are routed again." When they have no
   role there, it reads "Server team has no role on these assets: there is nothing to remove."
4. Click **Remove access**. The message reads, for example, "Access removed on 3 assets".

As the dialog says, "Owner roles set by hand or by a connector stay, shown as an owner problem, until you choose other
owners. Those set by the default owner rules move to the next rule that fits, or are cleared." There is no handover
here: to hand someone's work over, remove the member on the asset's **Members** tab instead
([Remove a member](#remove-a-member-new-in-1128)). The same rules apply as for giving access: `member.manage` on every
asset, `member.manage_owner` for an owner access role, all or nothing, at most 1,000 assets.

## The four owners of an asset

<a name="server-owner-and-application-owner-new-in-1124"></a>

*(New in 1.1.24 with the server owner and the application owner; changed in 1.1.28)* Every asset has four owners.
Three of them receive the asset's vulnerabilities, by category; the fourth is accountable for its risk
([Vulnerability routing](../administration/10-vulnerability-routing.md)):

| Owner | Owns | Gets by default |
|---|---|---|
| **Server owner** | "The operating system, the hardware, the network, TLS and the installed software." | **Windows OS**, **Unix / Linux OS**, **Software**, **Network / hardware**, **TLS & configuration** and **Other** |
| **Database owner** *(new in 1.1.28)* | "The database software." | **Database** |
| **Application owner** | "The application or website: its own code and the libraries it uses." | **Application** and **Web (servers, CMS, web apps)** |
| **Business owner** *(new in 1.1.28)* | "One person accountable for the asset's risk." | Nothing: "Vulnerabilities are never routed to the business owner." |

* The server, database and application owner are each held by **Nobody**, **A team** or **A person**: one team or
  one person, not both. The business owner is one person, or nobody.
* *(Changed in 1.1.28)* **Database** vulnerabilities go to the **Database owner**. When nobody can take them, they go
  to the team chosen under **If nobody can take it** for the route, or else to the team called **Database team**, if
  that team can see the asset ([Vulnerability routing](../administration/10-vulnerability-routing.md)).
* An owner gives no access by itself, and the members of the asset keep theirs.

### Who can be an owner

*(Changed in 1.1.28)* Only a team or a person who can see the asset and its vulnerabilities can hold one of the four:

* a person who is active and holds a role with the view permissions of assets and findings (`asset.view` and
  `finding.view`) there: as a member of the asset or of its organization, through one of their groups, or with a
  global role;
* a team that holds such a role itself: a membership of the team on the asset or on its organization, or a global role
  of the team. What its members can see does not count.

Otherwise the change is refused, for example "Database team has no access to srv02.example.com. Give them access first
with Give access… on the asset list.", or "alice is inactive." for the business owner. Give access first
([Give access…](#give-access-a-role-on-many-assets-at-once)). For a new asset, the check is access to its organization
or to everything.

Giving, changing or clearing any of the four needs `member.manage` on the asset (**Maintainer** or **Owner**), as
giving access does. Without it, the change is refused with "Giving an owner role or the business owner needs the
member.manage permission." Default owner rules set owners on their own; changing the rules needs `member.manage` held
through a global role ([Default owners](../administration/11-default-owners.md)).

An owner who later loses access, or a person who is deactivated, stays an owner until someone chooses another: it is
shown as an owner problem, and routing passes it by
([When someone loses or gains access](#when-someone-loses-or-gains-access-new-in-1128)).

### An application on a server

An application on a server (an asset of type **Application** whose **Parent asset** is the server) without a server,
database or application owner of its own uses the server's, one level up. The asset page then shows, for example,
"Server team (team)" and below it "from srv01.example.com". *(Changed in 1.1.28)* This includes the **Database
owner**. The business owner is never taken from the server.

*(New in 1.1.28)* The server's owner must also be able to see the application. Otherwise it is shown as an owner
problem on the application ("Server team cannot see Payroll API"), and the application's vulnerabilities go to the
team of **If nobody can take it**, if one can see them, or get no owner. Give the server's owner access to the
application, or give the application its own owner.

### Where an owner came from *(new in 1.1.28)*

Each owner says where it came from:

| Shown as | Meaning |
|---|---|
| **Set by hand** | Set in the asset form, with **Bulk edit…**, by a bulk change or through the API. Owners from before 1.1.28 are recorded this way |
| **Set by rule** and the rule's name, such as **Set by rule Windows servers** | Given by a default owner rule; **Set by a default owner rule** once that rule is deleted |
| **From** and the connector's name, such as **From Endpoint Central** | Written by a connector (the business owner from ManageEngine Endpoint Central); **From connector** once that connector is deleted |
| **Not set** | Nobody, and nobody chose that |

**A value set by hand always wins.** Default owner rules fill owners that are empty, and replace or clear only those a
rule set ([Default owners](../administration/11-default-owners.md)). A connector changes only an owner that is
empty, set by a rule or set by that connector ([Owner from Endpoint
Central](../connectors/02-scanner-connectors.md#owner-from-endpoint-central-new-in-1128)). Nothing changes an owner
set by hand on its own, also when it is set to nobody: an owner set by hand to **Nobody** stays empty on purpose, and
the rules leave it so. The asset list finds those with **Owner left empty on purpose**.

## The Owners card *(new in 1.1.28)*

The **Overview** of the asset page has an **Owners** card with the **Server owner**, **Database owner**, **Application
owner** and **Business owner**
([The asset page](01-introduction.md#the-asset-page)):

* each with the team, marked "(team)", or the person, and where it came from (**Set by hand**, **Set by rule …**,
  **From …**); an empty one reads **Nobody** with **Not set** or **Set by hand**;
* for an application on a server, the owner it uses and "from" the server;
* a warning when an owner cannot do the job, for example "Server team cannot see Payroll API" or "alice is
  inactive";
* below them: "Vulnerabilities go to the server, database or application owner by category (Settings › Vulnerability
  routing), never to the business owner."

**Edit** on the card opens the asset form, for those who may manage the asset's members. Before 1.1.28, the owners were
rows under **Details**.

When another asset of the same organization has the same name, host name, serial number, MAC address or IP address,
an amber note above the tabs says "Possible duplicate of" that asset, with the reason, for example "(Same serial
number CZ12345678)". **All possible duplicates** opens the list of them. An asset recorded twice splits its owners and
its vulnerabilities in two ([Possible duplicates](09-data-quality.md#possible-duplicates)).

## Set the owners

### One asset

**Edit** the asset. *(Changed in 1.1.28)* The form opens for those who may edit the asset, change its SLA
configuration and risk model, or choose its owners (`asset.edit`, `asset.configure` or `member.manage` on
the asset); without `asset.edit`, an amber note says what you may still change
([Edit or move an asset](01-introduction.md#edit-or-move-an-asset)).

The section **Owners**, "Who owns this asset's vulnerabilities (by category: Settings › Vulnerability routing) and
who is accountable for its risk", has the four owners, each with its hint from the table above. For the server,
database and application owner, choose **Nobody**, **A team** or **A person**, then the team or the person. On an
application on a server, **Nobody** reads **Same as the server**, and the hint names the server's owner: "Same as the
server: Server team (team), the server owner of srv01.example.com." The business owner is a person, or **Nobody**.

Under each owner, a line says what saving does:

* **Keep (set by hand)**, on an owner set by a rule or a connector: keeps the current value and marks it set by hand,
  so that rules and connectors no longer change it ("Kept as set by hand when you save");
* **Use the default**, on an owner set by hand: clears it and gives it back to the default owner rules, which choose
  again at once ("Given back to the default owner rules when you save");
* a value you changed reads "Set by hand when you save"; **Undo** takes your change back;
* a business owner from a connector reads, for example, "Managed by Endpoint Central; change it there or set it by
  hand";
* on a new asset, an owner you leave empty reads "Chosen by the default owner rules unless you choose one".

At the bottom: "Only a team or a person who can see the asset and its vulnerabilities can be an owner. Give them access
first with Give access… on the asset list." Without `member.manage`, the section reads "Changing the owners needs the
permission to manage the asset's members." On a new asset it reads "The default owner rules (Settings › Default
owners) choose the owners of a new asset. Choosing them here needs the permission to manage members in its
organization."

![The Owners section of the asset form of the application Payroll: Server owner Same as the server, with the hint Same
as the server: Platform Engineering (team), the server owner of fin-web-01.example.com; Database owner Nobody;
Application owner A person, Dana Ruiz (dana), Set by hand when you save; Business owner Nobody; and the note that only a
team or a person who can see the asset can be an owner](../images/asset-owner-roles.png)

*(Changed in 1.1.28)* The section **People** is now **Contacts (information only)**, "Who to contact about this asset;
they are not its owners": **Technical contact**, **Team lead** and **Service manager**
([Contacts, owners and assignees](#service-manager-and-assignee)).

Click **Save changes**. *(New in 1.1.28)* When a server, database or application owner changes and that moves open
vulnerabilities, the dialog **Save the owners** first says how many, for example "4 vulnerabilities move to a new
owner, 1 loses its owner, 2 set by hand keep their owner." Click **Save changes** to save, or close the dialog to go
back. A change of the business owner alone moves nothing and is saved at once.

### Many assets

Tick the assets on **Scope › Assets › All** and click **Bulk edit…** ([Change many assets at
once](01-introduction.md#change-many-assets-at-once)). Each owner offers:

| Choice | Does |
|---|---|
| **Unchanged** | Leaves the owner as it is |
| **A team** (not for the business owner), **A person** | Sets it by hand |
| **Nobody** | "Nobody, set by hand: default owner rules leave it empty. An application on a server keeps using the server's owner." |
| **Use the default** | "Cleared and given back to the default owner rules (Settings › Default owners)." |

If the change moves open vulnerabilities, a second step says, for example, "12 vulnerabilities move to a new owner, 0
lose their owner, 3 set by hand keep their owner." and asks "Apply the changes to the 5 selected assets?". Click
**Apply**, or **Back**. If one of the selected assets is refused, nothing is changed. The owners are shown in the
dialog to those who may manage members; changing only the owners needs `member.manage` on the assets, not the right to
edit them.

### From a spreadsheet, a rule or a connector

* **Bulk changes**: the columns `server_owner` and `application_owner`, and *(new in 1.1.28)* `database_owner` and
  `business_owner` (also `accountable_owner`), set the owners by hand; `null` clears one and keeps it empty on purpose
  ([Owner columns](02-hierarchy-and-change-plans.md#owner-columns)). *(Changed in 1.1.28)* The column `asset_owner`
  still sets the **Service manager** (`asset_manager`), a contact, and the review warns that it will mean the business
  owner in a later release.
* **Default owner rules** *(new in 1.1.28)*: under **Settings › Risk & matching › Default owners**, rules such as
  "Linux servers → Linux team" give owners to the assets that have none, new assets included
  ([Default owners](../administration/11-default-owners.md)).
* **Connectors** *(new in 1.1.28)*: **ManageEngine Endpoint Central** can make the owner it knows the business owner
  of the endpoint ([Owner from Endpoint
  Central](../connectors/02-scanner-connectors.md#owner-from-endpoint-central-new-in-1128)).

When a server, database or application owner changes, however it changed, the open vulnerabilities of the asset, and
of the applications on it that use its owners, are routed again. Owners set by hand on vulnerabilities stay
([Vulnerability routing](../administration/10-vulnerability-routing.md)).

## When someone loses or gains access *(new in 1.1.28)*

An owner must be able to see what it owns. Access is lost when a member is removed from an asset or organization (on
its **Members** tab, or with **Remove access**), a person is deactivated or deleted, removed from a group, given
another global role, a group is deleted or given another global role, a role loses its view permissions, or an asset
moves to another organization.

What happens then:

* **Open vulnerabilities**: an owner team or assignee who can no longer see a vulnerability is removed from it, with a
  note on the vulnerability such as "Owner alice removed after asset access removed: no longer able to see this
  vulnerability.", and the vulnerability is routed again. This holds for owners set by hand too.
* **Owner roles set by hand or by a connector stay.** The asset page and the asset list show an owner problem, and
  routing passes the owner by: its vulnerabilities go to the team of **If nobody can take it**, if one can see them, or
  get no owner. Choose another owner, or give the owner access again.
* **Owner roles set by a default owner rule** move to the next rule that fits, or are cleared.
* **A deleted person or team** is removed from its owner roles; the default owner rules fill them where a rule fits.
* **A deactivated business owner** stays, shown as inactive, until someone chooses another.

Where it can, Yaqiz shows first what an action changes for owners and offers **Hand over to**, which passes the owner
roles and open vulnerabilities to a team or a person: when you remove a member on a **Members** tab, and on the pages
of users and groups. A handover changes only what you could change by hand (owner roles on assets where you hold
`member.manage`, vulnerabilities you may edit), never takes an owner role that a default owner rule set, and needs a
new owner who can see every asset concerned. The rest is handled as without a handover, and the dialog says so: "3
could not be handed over: you cannot edit them. They are handled as without a handover." The dialog and its messages
are described under [When someone loses
access](../administration/01-users-groups-roles.md#when-someone-loses-access-new-in-1128).

*(New in 2.1.0)* A person who signs in can also be taken out of a group by an [SSO group
mapping](../administration/02-sign-in.md#sso-group-mappings-new-in-210). Nobody is asked about a handover then, and no
vulnerability changes its owner at once: **Scope › Assets › Data quality** counts the vulnerabilities whose owner can no
longer see them, and its **Check owners** removes these owners ([Fixes](09-data-quality.md#fixes)).

When someone gets access, for example a new member or a reactivated person, Yaqiz runs the default owner rules for the
assets they can now see, and routes the vulnerabilities of the assets where an owner role they hold becomes usable.
This is not an **Apply** of routing: other vulnerabilities keep their owners ([When someone gains
access](../administration/01-users-groups-roles.md#when-someone-gains-access-new-in-1128)).

These updates run in the background ("Owners are being updated in the background.").
A nightly check catches what they missed. Owners stored before 1.1.28 who cannot see their vulnerabilities are left
as they were: **Scope › Assets › Data quality** counts them, and its **Check owners** removes them
([Data quality](09-data-quality.md)).

## Owners on the asset list

*(Changed in 1.1.28)* **Scope › Assets › All** shows the **Server owner**, **Application owner** and **Business
owner** columns by default; **Columns** adds the **Database owner** and the **Service manager**, a contact that is now
hidden by default. A warning icon marks an owner who cannot see the asset or its vulnerabilities, or is inactive, for
example "The Server owner cannot see this asset or its vulnerabilities, or is inactive. Open the asset to see why."
While there are ownership problems, an amber button such as **3 ownership problems** opens **Scope › Assets ›
Data quality** ([The asset list](01-introduction.md#the-asset-list)).

The filters of the **Ownership** group find assets by owner:

* **Has a server owner**, **Server owner (team)**, **Server owner (person)** (with **Me**), and the same for the
  application owner and *(new in 1.1.28)* the database owner. They match the owner an application takes from its
  server.
* *(New in 1.1.28)* **Has a business owner** and **Business owner** (with **Me**).
* *(New in 1.1.28)* **Owned by person (owner role or open vulnerability)** and **Owned by team (owner role or open
  vulnerability)**: the assets where the person or the team, or for a person one of their teams, for a team one of its
  members, holds a server, database or application owner role and can see the asset, and the assets of the open
  vulnerabilities they own. The business owner does not count here. **No person (an open vulnerability nobody owns)**
  and **No team (an open vulnerability no team owns)** find the assets of open vulnerabilities nobody owns.

The **Data quality** group *(new in 1.1.28)* has **Missing owner**, **An owner cannot see it**, **Possible duplicate**,
**Missing information** and **Owner left empty on purpose** ([Data quality](09-data-quality.md#data-quality-filters)).
**CSV (page)** writes the owners in the columns `server_owner`, `application_owner` and *(new in 1.1.28)*
`database_owner` (the team or person, also when an application uses its server's) and `business_owner` (the user name)
([Export assets](01-introduction.md#export-assets)). An organization's **Assets** tab has the same owner columns.

## Who owns which vulnerability: an example *(new in 1.1.24)*

*(Changed in 1.1.28)* The organization Internal IT has four assets:

* **srv01.example.com**, a Windows server. Its **Server owner** is the team **Server team**. Server team is also a
  member of the organization, with the role **Analyst**, so it sees all of its assets. Sam, a member of Server team,
  looks after Java on the servers.
* **Payroll API**, an application on srv01 (its **Parent asset** is srv01). Its **Application owner** is the person
  Alex Morgan (user name app.owner), a member of Payroll API with the role **Analyst**. It has no server owner of its
  own, so it uses srv01's: Server team, which can see Payroll API through its role on the organization. Its
  **Business owner** is the head of payroll, who receives no vulnerabilities.
* **db01.example.com**, a database server. Its **Server owner** is Server team too, and its **Database owner** is the
  group **Database team**, a member of db01.
* **srv02.example.com**, a Linux server. Nobody holds its owners yet.

With the default routes, after **Apply**:

| Vulnerability | Category | Goes to | Owner | Why |
|---|---|---|---|---|
| Microsoft Windows Security Update on srv01 | Windows OS | Server owner | Owner team **Server team** | srv01's server owner |
| Google Chrome Prior to 130.0 on srv01 | Software | Server owner | Owner team **Server team** | An installed program goes to the server owner |
| SWEET32 cipher suites on srv01 | TLS & configuration | Server owner | Owner team **Server team** | srv01's server owner |
| Apache Log4j on Payroll API | Application | Application owner | Assignee **app.owner** | Payroll API's application owner, a person who can see it |
| Windows SMB Server on Payroll API | Windows OS | Server owner | Owner team **Server team** | Payroll API has no server owner: it uses srv01's |
| Microsoft SQL Server on db01 | Database | Database owner | Owner team **Database team** | db01's database owner |
| OpenSSH weak key exchange on srv02 | Unix / Linux OS | Server owner | **No owner** | Nobody holds srv02's server owner, and no team is chosen under **If nobody can take it** |
| Oracle Java SE on srv01, assigned to Sam by hand | Software | Server owner | Assignee **Sam**, unchanged | An owner set by hand is kept |

* The **Owner set** row of each finding says why: "Routed: Server owner of srv01.example.com" (also for the Windows SMB
  finding on Payroll API, whose owner comes from srv01), "Routed: Application owner of Payroll API", "Routed: Database
  owner of db01.example.com" or "Set by hand". The OpenSSH finding shows **No owner** and "Nobody can take Unix /
  Linux OS on srv02.example.com" ([How a vulnerability got its
  owner](../administration/10-vulnerability-routing.md#how-a-vulnerability-got-its-owner)).
* A team becomes the **Owner team**; a person becomes the **Assignee**. Had Alex Morgan no access to Payroll API, the
  Log4j finding would have gone to the team of **If nobody can take it**, or would have had no owner.
* Had db01 no database owner, the SQL Server finding would still go to Database team, as the team that takes
  **Database** when nobody can: "Routed: Database team (no database owner can take it on db01.example.com)".
* The OpenSSH finding gets its owner as soon as someone sets srv02's **Server owner**: the change routes its open
  findings again. **Scope › Assets › Data quality** lists srv02 under **Assets without a server owner** and the
  finding under **Vulnerabilities without an owner** ([Data quality](09-data-quality.md)).
* Who may see the findings does not change: Server team still sees the Log4j finding, through its role on the
  organization. But it does not own it: the finding has its own owner, Alex Morgan
  ([below](#owner-and-group-whose-work-is-it)).

## Owner and group: whose work is it

The **Owner** and **Group** filters of the Statistics pages, and the **Owned by user ID (or me, or none)** and **Owned by
group ID (or none)** filters of the findings list, count a person's or a team's work. *(Changed in 1.1.28)* **Only the
owner team and the assignee own a finding.** The members of its asset or its organization never do:

* **A person owns** the findings assigned to them, and the findings whose **Owner team** is one of their groups while
  nobody is assigned.
* **A group owns** the findings whose **Owner team** it is, and the findings assigned to one of its members while no
  team owns them.
* **A finding with neither** has **No owner**. The findings filter **Has an owner** set to **No** lists them; `none` in
  the filters lists what no person (`owned_by=none`) or no team (`owned_by_group=none`) owns.

So when a finding has both, the assignee is the person who owns it, and the owner team the team that owns it. The
business owner of the asset owns none of its findings.

In the example above, the **Group** filter set to Server team counts five open findings: the four routed to it
(Windows update, Chrome, SWEET32, Windows SMB) and the Oracle Java finding assigned to Sam, a member of Server team.
It does not count the Log4j finding of Alex Morgan, the SQL Server finding of the Database team or the OpenSSH finding,
which has no owner, although Server team may see all three. Until 1.1.27 it also counted the OpenSSH finding, because
Server team is a member of Internal IT. The **Owner** filter set to Sam counts the same five: the Java finding
assigned to him and the four of Server team that nobody is assigned to. Set to Alex Morgan (`owned_by` `me` when Alex
looks), it counts the Log4j finding only: the Windows SMB finding is on Payroll API too, but its owner is Server team.

Who may see a finding does not change. Once a team owns assets' roles, or is assigned their findings, its work shows
up ([Statistics](../reports/02-insights.md), [Filters and saved views](../findings/06-filters-and-views.md)). The same
rules count everywhere: *(new in 1.1.20)* the **Owner group** and **Owner** groupings of dashboards, so a **Table**
shows every team or person at once, a column per severity, with the starter dashboard **Ownership** ([The Ownership
dashboard](../reports/03-dashboards.md#the-ownership-dashboard)); scheduled reports, playbook scopes and **My tasks**
*(new in 1.1.24)*. *(Changed in 1.1.28)* What nobody owns stands out: Home shows **Critical / High, no owner** (no
owner team and no assignee; [Snapshot](../reports/01-home-and-posture.md#snapshot)), the **Ownership** dashboard **No
owner — Critical and High**, and **My tasks** lists **Urgent findings without an owner** and, under **Unclaimed team
work**, what your teams own and nobody has taken yet ([My tasks](../reports/01-home-and-posture.md#my-tasks)).

<a name="asset-manager-and-assignee"></a>

## Service manager and assignee

These look alike but do different things:

| Field | Where | What it does |
|---|---|---|
| **Service manager**, **Technical contact**, **Team lead** | **Contacts (information only)** in the asset form *(called **People** before 1.1.28)*; **Details** on the asset page | Name the people to contact about the asset. Own nothing, give no access |
| Member | **Members** tab, **Give access…** | Gives access and a role. Owns nothing *(changed in 1.1.28)* |
| **Server owner**, **Database owner** *(new in 1.1.28)*, **Application owner** | **Owners** in the asset form and on the asset page | Receive the asset's vulnerabilities by category. Give no access |
| **Business owner** *(new in 1.1.28)* | **Owners** in the asset form and on the asset page | One person accountable for the asset's risk. Receives no vulnerabilities |
| **Assignee** | A finding | The person who works on this finding and owns it; it appears in their **My tasks** |
| **Owner team** | A finding | The group responsible for this finding, which owns it. *(New in 2.2.0)* Its members get the alerts about the finding's SLA, when an administrator turned **Notify on SLA breach** on ([SLA alerts](../administration/03-slas-and-prioritization.md#sla-alerts)) |

The contacts give no access and assign no finding. *(Changed in 2.0.3)* You can name the people you may see
([Who sees whom](../administration/01-users-groups-roles.md#who-sees-whom)); through the API too, anyone else is refused
like a user that does not exist. The same holds for the owner of an assessment. A service manager who should see the
asset's findings also needs a membership. To hand findings to someone, assign them, by hand or with a playbook
([Playbooks](../automation/01-triage-rules.md)), or make them the server, database or application owner of the
asset so that its vulnerabilities are routed to them. To make someone accountable for the asset without sending them
its vulnerabilities, make them its business owner.

## Related

* [Users, groups and roles](../administration/01-users-groups-roles.md): roles, and what happens when someone loses
  access.
* [Organizations and assets](01-introduction.md): the asset list, the asset page and **Bulk edit…**.
* [Structure and bulk changes](02-hierarchy-and-change-plans.md): parent and child assets, and the owner columns.
* [Data quality](09-data-quality.md) *(new in 1.1.28)*: missing owners, owners who cannot see their assets, and
  possible duplicates.
* [Default owners](../administration/11-default-owners.md) *(new in 1.1.28)*: rules that give assets their owners.
* [Vulnerability routing](../administration/10-vulnerability-routing.md): which category goes to which owner.
* [Introduction to Findings](../findings/01-introduction.md): assignees and owner teams of findings.
* [Upgrade notes](../upgrade-notes.md#upgrading-to-1128): what changes for owners when you upgrade to 1.1.28.
