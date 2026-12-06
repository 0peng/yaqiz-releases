# Owners and members

[Documentation](../README.md) › [Model Your Assets](README.md)

Yaqiz keeps teams apart: you see an organization or an asset, and everything below it, only when you hold a role on
it. This page explains where roles come from, the built-in roles, how to add members to an organization or an asset,
how to give a team a role on many assets at once with **Assign owner…**, how the **Owner** and **Group** filters count
a team's work, and how the asset manager differs from a finding's assignee. Users, groups and the roles themselves are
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

Managing members needs `member.manage` there (**Maintainer** or **Owner**). You can only grant or remove a role whose
permissions you hold there, and only owners can grant the **Owner** role. A team that looks after a whole business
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

## Owner and group: whose work is it

The **Owner** and **Group** filters of the Insights pages, and the **Owned by user ID (or me)** and **Owned by group
ID** filters of the findings list, count a person's or a team's work:

* **A person owns** the findings assigned to them, the findings whose **Owner team** is one of their groups, and the
  findings on assets where they or one of their groups are members, on the asset or on its organization.
* **A group owns** the findings whose **Owner team** it is, the findings assigned to one of its members, and the
  findings on assets where the group is a member, on the asset or on its organization.

So once a team is assigned to its assets, its work shows up there
([Insights](../reports/02-insights.md), [Filters and saved views](../findings/06-filters-and-views.md)). *(New in
1.1.20)* The **Owner group** and **Owner** groupings of dashboards follow the same rules, so a **Table** shows every
team or person at once, a column per severity; the starter dashboard **Ownership** has them ready
([The Ownership dashboard](../reports/03-dashboards.md#the-ownership-dashboard)).

## Asset manager and assignee

These look alike but do different things:

| Field | Where | What it does |
|---|---|---|
| **Asset manager** | **People** card of the asset form | Names the person in charge of the asset. Shown in the list |
| **Technical contact**, **Team manager** | **People** card | Name contacts for the asset |
| Member | **Members** tab, **Assign owner…** | Gives access and a role; counts for **Owner** and **Group** |
| **Assignee** | A finding | The person who works on this finding; it appears in their **My Work** |
| **Owner team** | A finding | The group responsible for this finding |

The **People** fields give no access and assign no finding. An asset manager who should see the asset's findings also
needs a membership. To hand findings to someone, assign them, by hand or with a triage rule
([Triage rules](../automation/01-triage-rules.md)).

## Related

* [Users, groups and roles](../administration/01-users-groups-roles.md)
* [Organizations and assets](01-introduction.md)
* [Hierarchy and change plans](02-hierarchy-and-change-plans.md): parent and child assets.
* [Introduction to Findings](../findings/01-introduction.md): assignees and owner teams of findings.
