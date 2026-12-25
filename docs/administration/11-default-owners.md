# Default owners

[Documentation](../README.md) › [Administration](README.md)

*(new in 1.1.28)* **Settings › Risk & matching › Default owners** gives assets their owners automatically, with rules
such as "Windows servers → Windows team", "Linux servers → Linux team" or "Laptops → Desktop team". A rule picks assets
by organization, asset type, category, operating system and tags, and gives them a **Server owner**, **Database
owner**, **Application owner** or **Business owner**. This page explains how a rule is built, how the rules choose an
owner, what they never change, when they run, the assets a rule could not serve, and who may change the rules. What
each owner does is described in [The four owners of an
asset](../assets/04-owners-and-members.md#the-four-owners-of-an-asset); which owner gets the vulnerabilities of each
category in [Vulnerability routing](10-vulnerability-routing.md).

## Who can see and change it

Seeing the rules needs **Edit system settings** (`config.settings`). Others read "Seeing the default owner rules
requires the `config.settings` permission."

Changing them also needs the permission to choose the owners of assets (`member.manage`) held through a global role,
because the rules choose owners. Without it the page is read only: "You can view the default owner rules. Changing them
requires the `config.settings` permission and the `member.manage` permission given globally, because the rules choose
owners." While Yaqiz is view only for lack of a valid license, nobody can change them
([View only](05-license.md#view-only)).

An organization, a team or a person you cannot see is shown as "An organization you cannot see", "A team you cannot
see" or "A person you cannot see". Every change of the rules is recorded in the audit log
([System status and audit log](06-system-status-and-audit.md#audit-log)).

## The rules

The **Rules** card lists the rules in the order they are tried, numbered from 1. Each row shows:

* the **Name**, with **Off** when the rule is turned off;
* **Assets:** the conditions, for example "Organization: Finance · Type: Server · Operating system contains
  “Windows”", or "Every asset", and how many assets you can see that match them ("matches 12 assets"), whoever owns
  them now;
* **Owners:** what the rule gives, for example "Server owner: Linux team (team)", or **None**;
* the assets the rule could not serve, if any ([below](#assets-a-rule-could-not-serve)).

With the permission to change them, each row also has the arrows **Move up** and **Move down**, a switch that turns
the rule on or off, **Edit** and **Delete**. With no rule yet, the page reads "No default owner rules yet" and offers
**New rule**. The upgrade to 1.1.28 creates no rules.

The **How it works** card sums up the rules below, and **Vulnerability routing** at the top opens the routing page.

## Create or change a rule

1. Click **New rule**, or **Edit** on a rule. The dialog **New default owner rule** (or **Edit default owner rule**)
   opens.
2. Enter a **Name**, for example `Windows servers`.
3. Set the conditions. "The rule applies to the assets that match every condition you set. A condition left empty
   matches any asset."
   * **Organizations**: "Any of these. None chosen: any organization."
   * **Asset types**: **Server**, **Endpoint**, **Application**, **Network device**, **Cloud resource**, **Container**
     or **Repository**, any of these. An application on a server gets a server owner or database owner from a rule
     only when **Application** is chosen here.
   * **Categories**: the asset's category, worked out from its type and operating system unless set by hand: **Windows
     OS**, **Unix / Linux OS**, **Application**, **Software**, **Web (servers, CMS, web apps)**, **Database**,
     **Network / hardware**, **TLS & configuration** or **Other**, any of these
     ([The asset category](../assets/01-introduction.md#the-asset-category-new-in-1128)).
   * **Operating system contains**: a text such as `Windows Server`, in any letter case. "Matches the reported text,
     which can differ between scanners; prefer the asset category."
   * **Tags**: "Any of these tags, in any letter case." At most 50.
4. Under **Owners**, choose at least one. For the **Server owner**, the **Database owner** and the **Application
   owner**, choose **A team** or **A person**, then which one; **Not given by this rule** leaves that owner to other
   rules. The **Business owner** is always a person.
5. Click **Create** (or **Save**).

The dialog refuses to save without a name ("Give the rule a name."), with **A team** or **A person** but not which one
("Choose the team or the person."), without any owner ("Choose at least one owner.") or, for an edit, when nothing
changed ("Nothing to save: change a field first."). A person who is inactive cannot be chosen. When you remove every
organization from a rule that had some, the dialog warns: "With no organization chosen, the rule applies to the assets
of every organization."

### Before a change is saved

Every change, a new rule, an edit, a move up or down, the switch and **Delete**, is counted first. When it changes no
owner, it is saved at once. Otherwise a dialog asks, for example:

> This changes 14 owners on 12 assets; up to 85 open vulnerabilities may get a new owner.
> Owners set by hand or by a connector are kept. The owners are updated in the background.

Click the button of the change (**Create**, **Save**, **Move**, **Turn on**, **Turn off** or **Delete**) to go ahead.
Deleting a rule cannot be undone. Then "Owners are being updated in the background.": the rules are applied to every
asset, and the page shows "Applying the default owner rules" and, when it is done, "Default owner rules applied".

## How the rules choose an owner

* A rule applies to an asset when the asset matches every condition the rule sets. A condition left empty matches any
  asset.
* The rules are tried from the top. For each owner, the first turned-on rule that matches the asset and gives that
  owner gives it, if its team or person can see the asset and its vulnerabilities. Otherwise the next rule is tried.
  A person who is inactive is skipped the same way.
* One asset can get its owners from several rules: for example the server owner from "Windows servers" and the
  business owner from a rule for the organization.
* An application on a server uses the server's server owner and database owner. A rule gives it these only when its
  **Asset types** include **Application**; any rule may give it an application owner and a business owner
  ([An application on a server](../assets/04-owners-and-members.md#an-application-on-a-server)).
* The business owner is accountable for the asset's risk: vulnerabilities are never routed to the business owner.

On the asset, an owner given by a rule reads **Set by rule** and the rule's name, for example **Set by rule Windows
servers**, or **Set by a default owner rule** once that rule is deleted
([Where an owner came from](../assets/04-owners-and-members.md#where-an-owner-came-from-new-in-1128)).

## What the rules never change

The rules fill owners that are empty, and replace or clear only the owners a rule set. They never change:

* an owner set by hand, in the asset form, with **Bulk edit…**, by a bulk change or through the API;
* an owner set by hand to **Nobody**: it stays empty on purpose (the asset filter **Owner left empty on purpose**
  finds these);
* an owner a connector set, such as the business owner from ManageEngine Endpoint Central
  ([Owner from Endpoint Central](../connectors/02-scanner-connectors.md#owner-from-endpoint-central-new-in-1128)).

So an owner set by a rule follows its rule: when the rule changes, or its team or person can no longer see the asset,
the owner moves to the next rule that fits, or is cleared. Owners from before 1.1.28 count as set by hand, so the rules
leave them as they are.

In the asset form, **Use the default** clears an owner set by hand and gives it back to the rules ("Chosen by the
default owner rules"). **Keep (set by hand)** keeps an owner a rule or a connector set as it is, so that rules and
connectors no longer change it. **Bulk edit…** on **Scope › Assets › All** offers **Use the default** for many
assets at once ([Set the owners](../assets/04-owners-and-members.md#set-the-owners)).

## When the rules run

The rules are applied:

* to a new asset, before its first vulnerabilities are routed: an asset created by hand, by an upload (**By name** or
  **Many assets**), by a pipeline, by a bulk change or by a connector;
* to an asset whose organization, asset type, parent, operating system, category or tags change, also when a scan,
  a connector or a playbook changes them ([Playbooks](../automation/01-triage-rules.md));
* to every asset, after each change of the rules;
* when someone gains access, to the assets they can now see; when someone loses access, to the assets where a rule
  gave them an owner, which moves to the next rule that fits or is cleared
  ([When someone loses access](01-users-groups-roles.md#when-someone-loses-access-new-in-1128));
* to every asset every night, after the end-of-life check ("Nightly owner check");
* to every asset with **Apply default owner rules** on **Scope › Assets › Data quality**
  ([Data quality](../assets/09-data-quality.md)).

*(New in 2.1.0)* When a sign-in puts someone into a team or takes them out of it through an [SSO group
mapping](02-sign-in.md#sso-group-mappings-new-in-210), the rules take it up in the nightly run, not at once.

When the server, database or application owner of an asset changes, its open vulnerabilities, and those of the
applications on it that use its owners, are routed again ([Vulnerability routing](10-vulnerability-routing.md)). A
change of the business owner routes nothing. An asset whose owners did not change is not routed again.

Large changes run in the background. **Settings › System status** warns when assets have waited more than an hour for
their owners and routing ([Owners and routing](06-system-status-and-audit.md#system-status)).

## Assets a rule could not serve

When a rule matches an asset for an owner but its team or person cannot see the asset or is inactive, and no later rule
gives that owner either, the owner stays empty. The last apply over every asset lists these assets under the rule, in
amber: "3 assets left without an owner (checked …)", with the reasons, for example "Linux team cannot see
srv03.example.com" or "alice is inactive" (**Show all N reasons** for more). "No other rule gave these assets that
owner. Give the rule's team or person access to them, or choose another owner." Give access with **Give access…** on
**Scope › Assets › All**
([Give access…](../assets/04-owners-and-members.md#give-access-a-role-on-many-assets-at-once)).

An owner set by hand or by a connector, and an application that uses its server's owner, are not listed.

### Rules turned off by a deletion

A rule is turned off, and says why, when all its organizations or all its owners are deleted:

* "Turned off: its organizations were deleted. Choose organizations again, or none for any organization, then turn it
  on." Turning such a rule on without organizations always asks first: "It has no organizations left, so it will apply
  to the assets of every organization."
* "Turned off: its owners were deleted. Choose an owner, then turn it on."

**Scope › Assets › Data quality** counts the rules that need attention, turned off or with assets they could not
serve, under **Default owner rules that need attention** ([Data quality](../assets/09-data-quality.md)).

## Example: servers by operating system

1. Click **New rule**. Name it `Windows servers`, choose the asset type **Server** and the category **Windows OS**, and
   choose **A team** and **Windows team** as the **Server owner**. Click **Create**, then confirm.
2. Create `Linux servers` in the same way, with **Unix / Linux OS** and **Linux team**.
3. Create `Laptops` with the asset type **Endpoint** and **Desktop team** as the **Server owner**.
4. Give each team a role on the organizations it looks after, with **Give access…**: a team owns only what it can see
   itself.
5. Check the rows for assets left without an owner, then check **Scope › Assets › Data quality**.

Every Windows server without a server owner now gets **Windows team**, and its vulnerabilities of the categories routed
to the server owner go to that team. A server whose server owner was set by hand keeps it.

## Through the API

`/api/v3/owner-rules/` lists, creates, changes and deletes the rules, `POST /api/v3/owner-rules/reorder/` sets their
order, and `POST /api/v3/owner-rules/preview/` counts what a change would do before it is saved (`assets`,
`owners_changed`, `findings_affected`). A rule has `name`, `enabled`, `organizations`, `asset_types`, `categories`,
`operating_system_contains`, `tags`, a team or a person for each role (`server_owner_group` or `server_owner_user`,
the same for `database_owner` and `application_owner`) and `business_owner`
([API overview](../automation/04-api.md#new-fields-filters-and-calls)).

## Related

* [Owners and members](../assets/04-owners-and-members.md): access, the four owners, and where each came from
* [Vulnerability routing](10-vulnerability-routing.md): which owner gets the vulnerabilities of each category
* [Data quality](../assets/09-data-quality.md): assets without owners, and the rules that need attention
* [Users, groups and roles](01-users-groups-roles.md): `member.manage`, and what happens when someone loses access
* [System status and audit log](06-system-status-and-audit.md)
