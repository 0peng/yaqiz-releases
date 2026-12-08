# Owners and members

[Documentation](../README.md) › [Model Your Assets](README.md)

Yaqiz keeps teams apart: you see an organization or an asset, and everything below it, only when you hold a role on
it. This page explains where roles come from, the built-in roles, how to add members to an organization or an asset,
how to give a team a role on many assets at once with **Assign owner…**, the **Server owner** and **Application
owner** of an asset *(new in 1.1.24)*, who owns which vulnerability, how the **Owner** and **Group** filters count a
team's work, and how the asset manager differs from a finding's assignee. Users, groups and the roles themselves are
managed by administrators ([Users, groups and roles](../administration/01-users-groups-roles.md)).

## Who sees what

You see an organization, asset, engagement, test or finding only when one of these gives you a role on it:

| Role given by | Applies to |
|---|---|
| A **global role** on your user or one of your groups | Everything |
| A membership on the **organization**, for you or one of your groups | All of its assets, also new ones |
| A membership on the **asset**, for you or one of your groups | That asset only (its organization: read-only) |

A membership on an asset does not reach its child assets. Search results, Home, Insights, dashboards and reports
follow the same rule. Superusers see everything.

## Roles

| Role | May |
|---|---|
| **Reader** | View everything in scope |
| **API_Importer** | View, import and reimport scans (for CI/CD service users) |
| **Writer** | View, import, triage and edit findings, engagements and tests |
| **Maintainer** | Writer, plus edit assets, delete objects and manage members |
| **Owner** | Full control, including deleting assets and managing owners |

As global roles, **Maintainer** and **Owner** can also create organizations. Administrators can define more roles
under **Settings › Roles**. Your own global permissions are listed under **Profile › Your permissions**.

## Add a member

1. Open the organization or the asset and click the **Members** tab.
2. Click **Add member**, choose **User** or **Group**, select who, and pick a **Role**.
3. Click **Add member**. To remove a member, click the trash icon in its row.

![Members tab of Retail with the Add member dialog](../user-guide/images/02-organization-members.png)

Managing members needs `member.manage` there (**Maintainer** or **Owner**). *(Changed in 1.1.21)* Without it, the
**Members** tab shows no **Add member** and no trash icons. You can only grant or remove a role whose permissions you
hold there, and only owners can grant the **Owner** role. A team that looks after a whole business
unit is best added once on the organization: its **Members** tab covers all of its assets.

## Assign owner…: a role on many assets at once

A team that looks after a platform needs a role on the platform's asset and on the assets of its servers.

1. Open **Inventory › Assets › All** and tick the assets. Filter first if that helps, for example by **Organization**.
2. Click **Assign owner…**. The dialog is titled with the count, for example **Assign an owner to 3 assets**.
3. Choose **A group (team)** or **A person**, then pick the **Group** or the **Person**.
4. Choose the **Role on the assets**: **Reader** views, **Writer** also triages and edits findings, **Maintainer** also
   edits the assets and manages members. The list also offers **Owner** and the roles your administrator created.
5. Tick **Also their child assets (for example the servers of a platform)** to give the same role on every asset below
   the ticked ones, at every level.
6. Click **Assign**. A message says on how many assets the role was added and how many already had it.

![Assign an owner to 3 assets: a group gets Maintainer, child assets included](../user-guide/images/02-assign-owner.png)

* The person or group becomes a member of each asset, as on its **Members** tab. Each new membership is recorded in
  the audit log.
* Nothing is taken away. Where they already have this role, nothing changes; a different role they hold is kept and
  the new one is added next to it. To remove a role, use the asset's **Members** tab.
* It is all or nothing. You need `member.manage` on every asset, child assets included, and may only give a role whose
  permissions you hold there. If one asset fails, nothing changes and the message names it: "Nothing was changed: you
  may not give the role … on …".
* At most 1,000 assets at once, child assets included.
* The button appears when you may manage members on at least one asset, through a global role or a membership.

*(new in 1.1.14)* From a spreadsheet, the `owner` (user names or e-mail addresses) and `owner_group` (group names)
columns of a change plan give the same **Owner** role, asset by asset, with a review before anything changes and an undo
afterwards ([Addresses, owners and applications](02-hierarchy-and-change-plans.md#addresses-owners-and-applications)).
**Download current state** lists each asset's owners in these two columns.

## Server owner and Application owner *(new in 1.1.24)*

Every asset has two owner roles. They decide who owns its vulnerabilities, by category
([Vulnerability routing](../administration/10-vulnerability-routing.md)):

| Role | Owns | Gets by default |
|---|---|---|
| **Server owner** | "The operating system, the hardware and the installed software." | **Windows OS**, **Unix / Linux OS**, **Software**, **Network / hardware**, **TLS & configuration** and **Other** |
| **Application owner** | "The organisation's own applications (code and libraries) and the web." | **Application** and **Web (servers, CMS, web apps)** |

**Database** vulnerabilities go to the **Database team** by default, not to a role.

* Each role is held by **Nobody**, **A team** or **A person**: one team or one person, not both.
* Only a team or a person with access to the asset can hold a role: a member of the asset or of its organization, or
  someone with a global role. Otherwise the change is refused with "Database team has no access to srv02.example.com.
  Give them access first with Assign owner…". Give access first
  ([Assign owner…](#assign-owner-a-role-on-many-assets-at-once)).
* Giving or clearing a role needs `member.manage` on the asset (**Maintainer** or **Owner**), as for **Assign owner…**.
* An application on a server (an asset of type **Application** whose **Parent asset** is the server) without a role of
  its own uses the server's. The asset page then shows, for example, "Server team (team)" and below it "from
  srv01.example.com".
* A role gives no access by itself, and the members of the asset keep theirs. Holders of a role also count as owners of
  the asset where the Insights pages count assets with the **Owner** and **Group** filters, such as **Assets tested**.

### Set the roles

* **One asset**: **Edit** the asset. The card **Owners**, "Who owns this asset's vulnerabilities, by category
  (Settings › Vulnerability routing)", has a **Server owner** and an **Application owner**: choose **Nobody**, **A
  team** or **A person**, then the team or the person. On an application, **Nobody** reads **Same as the server**, and
  the hint names the server's role: "Same as the server: Server team (team), the server owner of srv01.example.com."
  Click **Save changes**.
* **Many assets**: tick them on **Inventory › Assets › All** and click **Bulk edit…**. **Server owner** and
  **Application owner** each offer **Unchanged**, **A team**, **A person** or **Nobody**. If one of the selected assets
  is refused, nothing is changed ([Change many assets at once](01-introduction.md#change-many-assets-at-once)).
* **From a spreadsheet**: the `server_owner` and `application_owner` columns of a change plan ([Server owner and
  application owner columns](02-hierarchy-and-change-plans.md#server-owner-and-application-owner-columns-new-in-1124)).

![The Owners card of the asset form of the application Payroll API: Server owner Same as the server, with the hint Same
as the server: Server team (team), the server owner of srv01.example.com; Application owner A person, Alex Morgan
(app.owner); and the note that only a team or a person with access to the asset can hold a
role](../images/asset-owner-roles.png)

When a role changes, the open vulnerabilities of the asset, and of the applications on it that use its roles, are
routed again. Owners set by hand stay ([An owner set by hand is never
changed](../administration/10-vulnerability-routing.md#an-owner-set-by-hand-is-never-changed)).

The asset list shows the roles in the **Server owner** and **Application owner** columns (add them with **Columns**)
and finds them with the filters **Has a server owner**, **Server owner (team)**, **Server owner (person)** and the same
for the application owner ([The asset list](01-introduction.md#the-asset-list)).

## Who owns which vulnerability: an example *(new in 1.1.24)*

The organization Internal IT has four assets:

* **srv01.example.com**, a Windows server. Its **Server owner** is the team **Server team**. Server team is also a
  member of the organization, with the role **Writer**, so it sees all of its assets. Sam, a member of Server team,
  looks after Java on the servers.
* **Payroll API**, an application on srv01 (its **Parent asset** is srv01). Its **Application owner** is the person
  Alex Morgan (user name app.owner), a member of Payroll API. It has no server owner of its own, so it uses srv01's:
  Server team.
* **db01.example.com**, a database server. Its **Server owner** is Server team too. The group **Database team** is a
  member of it.
* **srv02.example.com**, a Linux server. Nobody holds its roles yet.

With the default routes, after **Apply**:

| Vulnerability | Category | Goes to | Owner | Why |
|---|---|---|---|---|
| Microsoft Windows Security Update on srv01 | Windows OS | Server owner | Owner team **Server team** | srv01's server owner |
| Google Chrome Prior to 130.0 on srv01 | Software | Server owner | Owner team **Server team** | An installed program goes to the server owner |
| SWEET32 cipher suites on srv01 | TLS & configuration | Server owner | Owner team **Server team** | srv01's server owner |
| Apache Log4j on Payroll API | Application | Application owner | Assignee **app.owner** | Payroll API's application owner, a person who may see it |
| Windows SMB Server on Payroll API | Windows OS | Server owner | Owner team **Server team** | Payroll API has no server owner: it uses srv01's |
| Microsoft SQL Server on db01 | Database | A team | Owner team **Database team** | The Database route wins over db01's server owner |
| OpenSSH weak key exchange on srv02 | Unix / Linux OS | Server owner | None | Nobody holds srv02's server owner role |
| Oracle Java SE on srv01, assigned to Sam by hand | Software | Server owner | Assignee **Sam**, unchanged | An owner set by hand is never changed |

* The **Owner set** row of each finding says why: "Routed: Server owner of srv01.example.com" (also for the Windows SMB
  finding on Payroll API, whose role comes from srv01), "Routed: Application owner of Payroll API", "Routed: Database
  team takes Database" or "Set by hand" ([How a vulnerability got its
  owner](../administration/10-vulnerability-routing.md#how-a-vulnerability-got-its-owner)).
* A team becomes the **Owner team**; a person becomes the **Assignee**. Had Alex Morgan no access to Payroll API, the
  Log4j finding would have stayed without an owner
  ([Team routes and person routes](../administration/10-vulnerability-routing.md#team-routes-and-person-routes)).
* The OpenSSH finding gets its owner as soon as someone sets srv02's **Server owner**: the change routes its open
  findings again.
* Who may see the findings does not change: Server team still sees the Log4j finding, through its role on the
  organization. But it no longer owns it: the finding has its own owner, Alex Morgan
  ([below](#owner-and-group-whose-work-is-it)).

## Owner and group: whose work is it

The **Owner** and **Group** filters of the Insights pages, and the **Owned by user ID (or me)** and **Owned by group
ID** filters of the findings list, count a person's or a team's work. *(Changed in 1.1.24)* **A finding's own owner
wins:**

* **A finding with an owner team or an assignee** is owned by exactly them: the owner team and its members, and the
  assignee (with, for a group, the groups the assignee is in). The members of its asset do not own it as well.
* **A finding with neither** is owned by the members of its asset, on the asset or on its organization, as before.

So:

* **A person owns** the findings assigned to them, the findings whose **Owner team** is one of their groups, and the
  findings without an owner on assets where they or one of their groups are members.
* **A group owns** the findings whose **Owner team** it is, the findings assigned to one of its members, and the
  findings without an owner on assets where the group is a member.

In the example above, the **Group** filter set to Server team counts six open findings: the four routed to it
(Windows update, Chrome, SWEET32, Windows SMB), the Oracle Java finding assigned to Sam (a member of Server team), and
the OpenSSH finding, which has no owner and is in Internal IT, where Server team is a member. It no longer counts the
Log4j finding of Alex Morgan or the SQL Server finding of the Database team, although Server team may see both. Before
1.1.24 it counted them too, because Server team is a member of their organization. Likewise, the **Owner** filter
set to Alex Morgan (`owned_by` `me` when Alex looks) counts the Log4j finding only: the Windows SMB finding is on
Payroll API too, but it has its own owner, Server team.

Who may see a finding does not change. Once a team is assigned to its assets, or holds their roles, its work shows up
([Insights](../reports/02-insights.md), [Filters and saved views](../findings/06-filters-and-views.md)). *(New in
1.1.20)* The **Owner group** and **Owner** groupings of dashboards follow the same rules, so a **Table** shows every
team or person at once, a column per severity; the starter dashboard **Ownership** has them ready
([The Ownership dashboard](../reports/03-dashboards.md#the-ownership-dashboard)). *(New in 1.1.24)* So does **My
Work**: its team queue counts what the **Group** filter counts.

## Asset manager and assignee

These look alike but do different things:

| Field | Where | What it does |
|---|---|---|
| **Asset manager** | **People** card of the asset form | Names the person in charge of the asset. Shown in the list |
| **Technical contact**, **Team manager** | **People** card | Name contacts for the asset |
| Member | **Members** tab, **Assign owner…** | Gives access and a role; counts for **Owner** and **Group** |
| **Server owner**, **Application owner** *(new in 1.1.24)* | **Owners** card of the asset form | Receive the asset's new vulnerabilities by category. Give no access |
| **Assignee** | A finding | The person who works on this finding; it appears in their **My Work** |
| **Owner team** | A finding | The group responsible for this finding |

The **People** fields give no access and assign no finding. An asset manager who should see the asset's findings also
needs a membership. To hand findings to someone, assign them, by hand or with a triage rule
([Triage rules](../automation/01-triage-rules.md)), or *(new in 1.1.24)* make them the server owner or application owner
of the asset so that its vulnerabilities are routed to them.

## Related

* [Users, groups and roles](../administration/01-users-groups-roles.md)
* [Organizations and assets](01-introduction.md)
* [Hierarchy and change plans](02-hierarchy-and-change-plans.md): parent and child assets.
* [Introduction to Findings](../findings/01-introduction.md): assignees and owner teams of findings.
* [Vulnerability routing](../administration/10-vulnerability-routing.md): which category goes to which role.
