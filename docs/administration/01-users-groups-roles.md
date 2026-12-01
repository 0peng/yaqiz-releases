# Users, groups and roles

[Documentation](../README.md) › [Administration](README.md)

Two things decide what someone can do in Yaqiz: where they hold a role (globally, or on an organization or asset) and
which permissions that role contains. This page explains the built-in roles, the configuration permissions for the
administration pages, custom roles, and how to manage users, service users and groups. How people sign in is covered in
[Sign-in](02-sign-in.md). Giving people a role on one organization or asset is covered in
[Owners and members](../assets/04-owners-and-members.md).

## Where a role applies

A **role** is a set of permissions. You grant it in three ways:

* as the **Global role** of a user: it applies to every organization and asset;
* as the **Global role** of a group: every member of the group gets it everywhere;
* as a **membership** on one organization or asset: open it, go to the **Members** tab and click **Add member**. A role
  on an organization applies to all its assets.

Everything below an asset (engagements, tests, findings) follows. Superusers see and may do everything.

## Built-in roles

| Role | What it allows |
|---|---|
| **Reader** | View everything in scope |
| **API_Importer** | View, plus import and re-import scans (for CI/CD service users) |
| **Writer** | View, import, triage and edit findings, engagements and tests; generate reports and export |
| **Maintainer** | Writer, plus edit assets, delete objects, manage members, approve risk acceptances |
| **Owner** | Maintainer, plus delete assets, edit and delete organizations, manage owners |

Maintainer and Owner as a **global** role also allow creating organizations. Built-in roles cannot be changed.

## Configuration permissions

Configuration permissions open the administration pages. They apply only through a global role, and only a superuser
can grant them.

| Permission | Code |
|---|---|
| Manage users, Manage groups, Manage roles | `config.users`, `config.groups`, `config.roles` |
| Edit system settings | `config.settings` |
| Manage SLA configurations | `config.sla` |
| Manage prioritization engines | `config.engines` |
| Manage test types, Manage environments | `config.test_types`, `config.environments` |
| Manage upstream and downstream connectors | `config.connectors` |
| Manage triage rules | `config.rules` |
| Manage system notifications | `config.notifications` |
| Manage universal parsers | `config.parsers` |
| View audit logs | `config.audit` |
| Manage finding and report templates | `config.templates` |

**Edit system settings** covers System Settings, System Status, Matching Configuration, Dedupe Pools, Mitigation
Policies, Finding Enrichment, Advisory Feeds, Custom Fields, Asset Attributes, Regulations, Note Types and *(new in
1.1.13)* the [End-of-support list](04-end-of-support-list.md). Users who hold any configuration permission see the
**Settings** section; on pages they may not change, they read "You can view this configuration, but changing it
requires … permission". Users who may configure assets but hold no configuration permission see only
**Settings › Risk & Matching › Dedupe Pools**.

## Custom roles

1. Open **Settings › Roles**. Select a role and click **Clone**, or click **New custom role** and choose **Start from**.
2. Enter a **Name** and a **Description**.
3. Under **Object permissions**, click a cell to switch view, add, edit or delete for an object; click a row or column
   heading to switch all of it.
4. Add **Special permissions** such as **Approve or reject risk acceptances**, **Generate reports** or **Import and
   reimport scan reports**, and, as a superuser, **Configuration permissions**.
5. Click **Save**.

**Owner role** marks roles whose holders may manage owners (superusers only). A role that is still assigned, as a
global role, in a membership or in the default group, cannot be deleted.

![Roles page with a custom role selected and its object permissions](../user-guide/images/07-roles.png)

## Users

1. Open **Settings › Users** and click **New user**.
2. Fill in **Username**, **Email**, **First name**, **Last name**, an optional **Password** and the **Global role**.
   Tick **Active**, and **Superuser** or **Service user** where needed.
3. Click **Create user**.

Directory and single sign-on accounts are created at their first sign-in and need no form ([Sign-in](02-sign-in.md)).
Only superusers can make someone a superuser, and other administrators can only grant roles whose permissions they
hold themselves.

A user's page shows **Profile & access** (where you can set a **New password**), **Effective permissions** with the
access that comes through groups and memberships, the organization and asset memberships, the **Account** card (how they
sign in, whether MFA is enabled, the last login) and their **Groups**. The header offers:

* **Reset MFA**, when two-step verification is on for that user ([Sign-in](02-sign-in.md));
* **Deactivate** (or **Reactivate**): they can no longer sign in or use their API token, and their history is kept;
* **Delete**: prefer **Deactivate**, which keeps their actions attributable.

You cannot deactivate or delete yourself.

## Service users

A service user is an account for a pipeline or an integration. It cannot sign in to the web interface and does not need
two-step verification. Tick **Service user** when you create it, give it the **API_Importer** role on the organizations
it imports into, then click **Create token** on its **API token** card. See
[API tokens](../automation/03-api-tokens.md).

## Groups

1. Open **Settings › Groups** and click **New group**. Enter a **Name**, a **Description** and, optionally, a **Global
   role**, then click **Create group**.
2. On the group's page, choose a **User** and a **Role in group** and click **Add member**.
3. Give the group a role on organizations or assets through their **Members** tab, so all its members get it.

One group per team is a good start: rules can make a group the **Owner team** of findings, and the findings filter
**Owned by group ID** lists what a team owns. Under **Settings › System Settings**, section **Users**, the **Default
group** and **Role in the default group** are given to every new user, including directory and single sign-on users at
their first sign-in.

## Who sees whom

User pickers (assignee, reviewer, owner) and @mentions list the people who share an organization with you: members of
your organizations and of their assets, the members of your groups, and the people who see every organization. User
administrators, and people who manage members of an organization or asset, still find everyone.

## Related

* [Sign-in](02-sign-in.md)
* [Owners and members](../assets/04-owners-and-members.md)
* [API tokens](../automation/03-api-tokens.md)
* [System status and audit log](06-system-status-and-audit.md)
