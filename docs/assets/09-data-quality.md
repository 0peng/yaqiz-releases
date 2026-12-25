# Data quality

[Documentation](../README.md) › [Model Your Assets](README.md)

*(New in 1.1.28)* **Scope › Assets › Data quality** checks the asset inventory and its owners: assets without an
owner, owners who cannot see what they own, open vulnerabilities without an owner, possible duplicates and missing
facts. Each check counts what is wrong, and each count opens the list it counts, so you can work through it. This page
explains every check, the fixes administrators can run, the **ownership problems** button of the asset list, the
**Data quality** filters and the API. The owners themselves are explained in [Owners and
members](04-owners-and-members.md).

## The page

The page is titled **Data quality**: "Checks of the asset inventory and its owners. Each count opens the list it
counts; counts cover what you may see." Everyone who can sign in may open it. The counts cover only the assets and
vulnerabilities you may see, so two people can see different numbers.

* The checks that find something are shown as cards, the most serious first: **High**, then **Medium**, then **Low**.
  A card shows the name of the check and its severity, the count with what it counts (assets, open vulnerabilities,
  rules or records), a description, **View** to open the list, and the fixes you may run.
* The checks that find nothing are listed under **No problems**. When no check finds anything, the page says "No
  problems found."
* While an owner update runs, the top of the page reads, for example, "Updating owners… (started 2 min ago)", with what
  runs and who started it. Afterwards it shows **Last update:** with what ran last, when, by whom and the result, and
  how many assets are still waiting for an owner update.

Clicking a count or **View** opens the list it counts: the asset list or the findings list with the filters of the
check, the default owner rules, or the records of a connector. The filters are those of the lists, so you can add more
and save the view ([Data quality filters](#data-quality-filters)).

## The checks

A check appears only where it means something: the owner checks follow how [Vulnerability
routing](../administration/10-vulnerability-routing.md) is set, and the checks of rules and connectors are shown only
to those who manage them.

### Owners

| Check | Severity | What it counts | Shown |
|---|---|---|---|
| **Assets without a server owner** | High | "Servers, endpoints, network devices, cloud resources and other assets whose operating system and hardware vulnerabilities nobody owns: no server owner, or one who cannot see the asset." | While routing sends at least one category to the **Server owner** |
| **Databases without a database owner** | Medium | "Databases, and assets with open database vulnerabilities, without a database owner who can see them. Their database vulnerabilities go to the fallback team, if any." | While routing sends a category to the **Database owner** |
| **Applications without an application owner** | Medium | "Applications, and assets with open application vulnerabilities, without an application owner who can see them." | While routing sends a category to the **Application owner** |
| **Assets without a business owner** | Low | "Assets with no business owner, or one who is inactive or cannot see the asset." | Once a business owner is set on any asset, or a default owner rule gives one |
| **Owners who cannot see their assets** | High | "An owner of these assets cannot see them or their vulnerabilities, or is inactive. Hand the role over, or give the owner access." | Always |

The first four open the asset list with **Missing owner** set to that owner. Which assets they look at:

* **Server owner**: every asset type except **Application**, **Container** and **Repository**;
* **Database owner**: the assets of the category **Database** ([The asset
  category](01-introduction.md#the-asset-category-new-in-1128));
* **Application owner**: applications, and the assets of the category **Application** or **Web (servers, CMS, web
  apps)**;
* for each of the three, also any asset with an open vulnerability of a category routed to that owner;
* **Business owner**: every asset type except **Endpoint** and **Container**.

An application on a server that uses the server's owner is not counted, as long as that owner can see the
application. An owner left empty on purpose, set to **Nobody** by hand with nothing taken from a server, is not
counted either: the card says how many there are, for example "3 left without an owner on purpose", and the number
opens those assets (the filter **Owner left empty on purpose**). That line also shows under **No problems**.

**Owners who cannot see their assets** opens the asset list with **An owner cannot see it** set to **Yes**. It counts
an owner in use (the asset's own, or the server's for an application on it) or a business owner who is inactive or
cannot see the asset or its vulnerabilities. The **Owners** card of each asset says which owner and why, for example
"Server team cannot see Payroll API". Give the owner access with **Give access…**, or choose another owner
([Owners and members](04-owners-and-members.md#who-can-be-an-owner)).

### Vulnerabilities

| Check | Severity | What it counts | Shown |
|---|---|---|---|
| **Vulnerabilities without an owner** | High | "Open vulnerabilities (not Info) of a category that routing gives an owner, with neither an owner team nor an assignee." | While routing is on and gives at least one category an owner |
| **Owners who cannot see their vulnerabilities** | High | "Open vulnerabilities whose owner team or assignee can no longer see them." | Always |

They open the findings list with **Has an owner** set to **No**, the severities **Critical** to **Low** and the
categories routing gives an owner; and with **Owner cannot see it** set to **Yes**. The card of **Vulnerabilities
without an owner** adds: "To route every open vulnerability again, use Vulnerability routing (preview, then Apply)."

*(New in 2.1.0)* If you use [SSO group mappings](../administration/02-sign-in.md#sso-group-mappings-new-in-210), look at
**Owners who cannot see their vulnerabilities** now and then: a sign-in that takes someone out of a group changes no
owner by itself.

A vulnerability can be without an owner because nobody who can see it holds the owner role its category goes to, and
no team of **If nobody can take it** can see it either, or because it got no owner before routing reached it. Its
page shows **No owner** and, when routing found nobody, why, for example "Nobody can take Unix / Linux OS on
srv02.example.com" ([How a vulnerability got its
owner](../administration/10-vulnerability-routing.md#how-a-vulnerability-got-its-owner)).

### The inventory

| Check | Severity | What it counts |
|---|---|---|
| **Possible duplicates** | Medium | "Assets of one organization that share a name, a serial number, a MAC address or an IP address: the same device recorded twice?" ([below](#possible-duplicates)) |
| **Asset type missing** | Low | "Assets with no asset type." |
| **Operating system missing** | Low | "Servers and endpoints with no operating system." |
| **Priority data missing** | Low | "Assets without business criticality, records held or revenue (the Missing context list)." ([Business context](06-business-context.md)) |
| **Applications without a server** | Low | "Applications not placed on the server they run on. For information: they need their own owners." |
| **Never scanned** | Low | "Assets no scan or upload has reported yet." |
| **Not seen for 30 days** | Low | "Assets no scan, upload or connector has reported for 30 days." Assets never reported count too |

These are always shown. Each opens the asset list with the matching filter, such as **Missing information** set to
**Asset type**, **Never scanned**, or **Not seen in last N days (or never)** set to 30.

### Rules and connectors

| Check | Severity | What it counts | Shown to |
|---|---|---|---|
| **Default owner rules that need attention** | Medium | "Rules a deletion turned off, and rules whose owner is inactive or cannot see assets they match, so that no rule gave those assets an owner." | Holders of **Edit system settings** (`config.settings`). Opens **Settings › Risk & matching › Default owners** ([Default owners](../administration/11-default-owners.md)) |
| **Connector records left to map** | Medium | "Records a connector found that are not mapped to an asset yet (new, or refused by automatic mapping)." | Holders of **Manage connected tools and ticketing** (`config.connectors`). One card per connector, named on the card; opens its records under **New** |
| **Owners a connector could not give** | Low | "Records whose owner in the tool could not be made the asset's business owner." | The same. One card per connector; opens its records under **Owner problems** ([Owner from Endpoint Central](../connectors/02-scanner-connectors.md#owner-from-endpoint-central-new-in-1128)) |

A connector record left to map is a device the connector found that is not linked to an asset yet: map it or create
the asset from it ([Records](../connectors/01-introduction.md#records)).

## Possible duplicates

An asset recorded twice splits its vulnerabilities and its owners in two. Yaqiz names two assets as possible
duplicates when both are in the same organization and they share one of these:

* the name, in any letter case ("Same name"); a name that is an IP address is compared as that address;
* a short name and a fully qualified name that starts with it, such as `srv01` and `srv01.example.com`, or a host name
  an asset inventory reported for one of them and the name of the other ("Same host name"); `web.a.example.com` and
  `web.b.example.com` are different hosts;
* a serial number of at least five characters, except placeholders such as `TO BE FILLED BY O.E.M.` or `Default
  string` ("Same serial number" and the number);
* a MAC address, except random or virtual (locally administered) addresses and all zeros or broadcast ("Same MAC
  address" and the address);
* an IP address an asset inventory reported in the last 30 days, the addresses marked **Inventory** on the asset,
  except loopback, link-local and multicast addresses ("Same IP address" and the address). Endpoints are never
  compared by IP address: their addresses change.

Never named as duplicates: a parent and its child, two applications on the same server, and assets sharing a value
with more than two others, such as a shared NAT address or a cluster name. You see a pair only when you may see both
assets. The pairs are worked out again at most every 5 minutes.

The asset page names up to 10 possible duplicates of the asset in an amber note, for example "Possible duplicate of
srv01 (Same host name)", with **All possible duplicates** ([Owners and members](04-owners-and-members.md#the-owners-card-new-in-1128)).
The filter **Possible duplicate** set to **Yes** lists the assets pair by pair, until you sort by a column.

When two records are the same device, correct the one that is wrong (its name, serial number or addresses), or delete
it. Deleting an asset deletes its assessments, scans and findings ([Delete
assets](02-hierarchy-and-change-plans.md#delete-assets)).

## Fixes

Some checks offer a fix: a button that changes owners for the whole installation, not only for what you may see.

| Fix | Offered on | What it does | What it never does |
|---|---|---|---|
| **Apply default owner rules** | The four owner checks and **Vulnerabilities without an owner** | Runs the [default owner rules](../administration/11-default-owners.md) over every asset: fills the owners that are empty, and replaces or clears the owners a rule set when another rule now fits or none does. Then routes the open vulnerabilities of the assets whose server, database or application owner changed | Change an owner set by hand or by a connector |
| **Give them an owner** | **Vulnerabilities without an owner** | Gives each vulnerability the check lists the owner routing gives it now, and records in the audit log how many got one | Clear or change an owner, or touch other vulnerabilities: unlike **Apply** on Vulnerability routing, vulnerabilities that have an owner keep it |
| **Check owners** | **Owners who cannot see their vulnerabilities** | Removes from every open vulnerability an owner team or assignee who can no longer see it, with a note on the vulnerability ("Owner alice removed after a data quality check: no longer able to see this vulnerability."), and routes those vulnerabilities again | Change the owners of assets |

The first two start at once. **Check owners** asks first: "Check the owners of 12 open vulnerabilities? Owners who can no longer see them are
removed, and these vulnerabilities are routed again. It runs in the background." Owners stored before 1.1.28 who
cannot see their vulnerabilities are left as they were by the upgrade; this is how to remove them
([Upgrade notes](../upgrade-notes.md#upgrading-to-1128)).

**Who may run them.** The fixes are shown to holders of **Edit system settings** (`config.settings`) while Yaqiz has a
valid license. **Apply default owner rules** also needs `member.manage` held through a global role, as changing the
rules does; without it, the button is not offered. Others read "Fixes are run by administrators with the
config.settings permission and member.manage given globally.", or, without a valid license, "Yaqiz is view only:
fixes need a valid license."

**In the background.** A fix starts in the background: the message reads "Running in the background", and the top of
the page shows "Updating owners…" until it is done, then the result under **Last update:**, for example "12
vulnerabilities got an owner; 3 still have none (1 routed to Nobody, 2 nobody can take)". One owner update runs at a
time: while one runs, the fix buttons are greyed out with "An owner update is running: wait until it is done." The
lists and counts are refreshed when it ends. If owner updates seem not to finish, check **Owners and routing** under
**Settings › System status** ([System status](../administration/06-system-status-and-audit.md#system-status)).

### Work through the checks

After an upgrade, or after a large upload, this order works well:

1. **Owners who cannot see their assets**: give each owner access, or choose another
   ([Give access…](04-owners-and-members.md#give-access-a-role-on-many-assets-at-once)).
2. **Assets without a server owner** and the other owner checks: write default owner rules, then **Apply default owner
   rules**, and set the rest with **Bulk edit…** ([Default owners](../administration/11-default-owners.md),
   [Change many assets at once](01-introduction.md#change-many-assets-at-once)). Set an owner to **Nobody** where none
   is wanted.
3. **Vulnerabilities without an owner**: **Give them an owner**, or choose a team under **If nobody can take it** on
   [Vulnerability routing](../administration/10-vulnerability-routing.md).
4. **Owners who cannot see their vulnerabilities**: **Check owners**.
5. **Possible duplicates** and the other checks of the inventory, as time allows.

## The ownership problems button

While at least one of the four **High** owner checks finds something, **Scope › Assets › All** shows an amber
button such as **3 ownership problems** that opens this page. Its tooltip reads "Scope › Data quality: owners
missing or unable to see their assets, and vulnerabilities without an owner". The number counts checks, not assets:
"3 ownership problems" means that three of these four find something:

* **Assets without a server owner** (while routing uses the server owner);
* **Owners who cannot see their assets**;
* **Vulnerabilities without an owner** (while routing gives owners);
* **Owners who cannot see their vulnerabilities**.

Like the page, it counts what you may see, and it is worked out again at most every 5 minutes. **Scope ›
Endpoints › All** does not show it.

## Data quality filters

The asset list has a filter group **Data quality** ([The asset list](01-introduction.md#the-asset-list)):

| Filter | Key | Finds |
|---|---|---|
| **Missing owner**: **Server owner**, **Database owner**, **Application owner** or **Business owner** | `missing_owner` | Assets where that owner is expected but nobody who can see the asset holds it, its own or the server's; owners left empty on purpose are left out |
| **An owner cannot see it**: **Yes** or **No** | `owner_without_access` | Assets where an owner in use, or the business owner, cannot see the asset or its vulnerabilities, or is inactive |
| **Possible duplicate**: **Yes** or **No** | `possible_duplicate` | Assets that may be the same device as another ([Possible duplicates](#possible-duplicates)) |
| **Missing information**: **Asset type** or **Operating system (servers and endpoints)** | `missing` | Assets without an asset type; servers and endpoints without an operating system |
| **Owner left empty on purpose**: one of the four owners | `owner_set_to_nobody` | Assets where that owner is expected and was set to **Nobody** by hand |

The values of the keys are `server_owner`, `database_owner`, `application_owner` and `business_owner`, and for
`missing` `asset_type` and `operating_system`, for example `/assets?missing_owner=server_owner`. They work in the page
address and in dashboard filters ([Filter queries](../support/02-filter-queries.md#41-asset-keys)). The asset scopes
of playbooks offer them too, except **Possible duplicate** ([Playbooks](../automation/01-triage-rules.md)).

On the findings list, **Has an owner** (`has_owner`) and **Owner cannot see it** (`owner_without_access`), in the group
**People**, find the open vulnerabilities of the two vulnerability checks
([Filters and saved views](../findings/06-filters-and-views.md)).

## From a script

`GET /api/v3/data-quality/` lists the checks you receive, with `can_fix` (whether you may run the fixes) and, for each
check, its `key`, `label`, `description`, `severity` (`high`, `medium`, `low`), `model` (`asset`, `finding`, `rule`
or `connector`), `count`, the filters it opens (`params`) or a page (`link`), its `fixes`, the `connector` of a
connector check and, for the owner checks, `set_to_nobody`. Any signed-in user may call it; the counts cover what the
caller may see.

```bash
curl -s -H "Authorization: Token $YAQIZ_API_TOKEN" "https://vm.example.com/api/v3/data-quality/"
curl -s -H "Authorization: Token $YAQIZ_API_TOKEN" "https://vm.example.com/api/v3/data-quality/summary/"
```

`GET /api/v3/data-quality/summary/` answers `{"issues": 3}`, the number behind the **ownership problems** button.

`POST /api/v3/data-quality/fix/` runs a fix. It takes the `check` and the `fix`: `rules` (**Apply default owner
rules**), `routing` (**Give them an owner**) or `reconcile` (**Check owners**). It answers 202 `{"queued": true}`;
follow it with `GET /api/v3/ownership/status/`, which answers `{"running", "last", "pending_assets"}`:

```bash
curl -s -X POST -H "Authorization: Token $YAQIZ_API_TOKEN" -H "Content-Type: application/json" \
  -d '{"check": "findings_owner_cannot_see", "fix": "reconcile"}' \
  "https://vm.example.com/api/v3/data-quality/fix/"
curl -s -H "Authorization: Token $YAQIZ_API_TOKEN" "https://vm.example.com/api/v3/ownership/status/"
```

The check keys are `server_owner_missing`, `database_owner_missing`, `application_owner_missing`,
`business_owner_missing`, `owner_cannot_serve`, `possible_duplicate`, `missing_asset_type`,
`missing_operating_system`, `priority_data_missing`, `application_without_server`, `never_scanned`, `not_seen`,
`findings_without_owner`, `findings_owner_cannot_see`, `rules_need_attention`, `connector_unmapped` and
`connector_owner_problems`. Refusals:

* 403 "Fixing data quality problems requires the config.settings permission.";
* 403 "Applying default owner rules sets owners: that needs the member.manage permission." (`rules` without
  `member.manage` given globally);
* 400 "Choose a check that offers a fix." or "This check offers no such fix.";
* 403 while Yaqiz is view only ([View only](../administration/05-license.md#view-only)).

See also [REST API](../automation/04-api.md).

## Related

* [Owners and members](04-owners-and-members.md): the four owners, who can hold them, and what happens when someone
  loses access.
* [Default owners](../administration/11-default-owners.md): rules that give assets their owners.
* [Vulnerability routing](../administration/10-vulnerability-routing.md): which category goes to which owner.
* [Organizations and assets](01-introduction.md): the asset list and its filters.
* [System status and audit log](../administration/06-system-status-and-audit.md): the **Owners and routing** check.
