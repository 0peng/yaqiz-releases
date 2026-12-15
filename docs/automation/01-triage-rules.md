# Triage rules

[Documentation](../README.md) › [Automation & API](README.md)

The triage engine runs rules that react to new findings, finished uploads, asset changes, schedules and inbound
webhooks. A rule can change findings and assets, open tickets and send messages for you. This page explains how a rule
is built, its triggers, scopes, conditions and actions, how to test it with a dry run, and how to check its runs and
deliveries. For the statuses a rule can set, see [Finding statuses and triage](../findings/02-statuses.md). For the
issue trackers behind **Create a Ticket**, see [Issue trackers](../connectors/03-issue-trackers.md).

## Before you start

**Act › Triage engine** (**Rules**, **Runs**, **Deliveries**, **Webhook receivers**) appears in the menu only when:

* the **Triage Engine** feature flag is on under **Settings › Feature flags** (it is by default, marked Beta), and
* you hold the configuration permission **Manage triage rules** (`config.rules`). Only a superuser can grant it,
  through a global role ([Users, groups and roles](../administration/01-users-groups-roles.md)).

A rule acts with the permissions of its **owner**, the user who created it: it changes only findings and assets that
the owner may edit. Other rule administrators can open your rules, but only you or a superuser can change, run or
delete them.

*(Since 1.1.21)* Without a valid license Yaqiz is view only: rules can be opened, but not changed, run (also as a dry
run), imported or exported. Rules **On a Schedule** wait, and webhook receivers refuse what they are sent. Everything
starts again once a license is installed ([License](../administration/05-license.md#view-only)).

## How a rule works

A rule is a small flow chart. Items, findings or assets, enter at the **trigger** and travel along the connections.
**Logic** nodes route them, action nodes change them and **Egress** nodes send messages. A rule has exactly one trigger,
the connections may not form a loop, and a change made by a rule does not start the same rule again.

| Trigger | Starts when |
|---|---|
| **On Finding Event** | Findings are created, updated, closed or reopened (**Event**) |
| **When a Scan Has Landed** | A scan upload or a scan update finishes (**Scanners**, **Emit**) |
| **On Asset Event** | Assets are created or updated |
| **On a Schedule** | Every N minutes, from 15 to 525,600; due rules are picked up every 15 minutes |
| **Manual Run** | Someone clicks **Run now** |
| **On an Inbound Webhook** | A [webhook receiver](#webhook-receivers) gets a payload |

The other nodes, by palette group:

* **Logic**: **If / Filter** sends items that match its **Conditions** to `true` and the others to `false`
  (**Match**: **All conditions** or **Any condition**). **Limit** passes at most N items, highest priority first.
* **Findings**: Set Severity, Set a Field, Set Status, Add Tags, Remove Tags, Add a Note, **Assign**, **Set Owner
  Team**, Request Review, Accept Risk, Set Mitigation Policy, Change Priority, Set Risk, Set Planned Fix Date.
  **Assign** and **Set Owner Team** change only open findings that the user or the team can see; *(changed in 1.1.28)*
  **Set Owner Team** now skips closed vulnerabilities too, as **Assign** does. *(new in 1.1.24)* An owner they give
  counts as set by hand, even when it is the owner that vulnerability routing chose: routing by category never changes
  it. See [Rules and owners](#rules-and-owners).
* **Assets** (the asset of each item): Set an Asset Field, Add Asset Tags, Set SLA Configuration, Set Risk Model.
  *(new in 1.1.28)* When **Set an Asset Field** changes the `asset_type`, or **Add Asset Tags** gives an asset a
  new tag, the default owner rules run again for that asset, as they do after an edit by hand
  ([Default owners](../administration/11-default-owners.md)). A dry run does not.
* **Egress**: Create a Ticket, Send a Slack Message, Send a Microsoft Teams Message, Send an Email, Call a Webhook,
  Raise an In-App Alert.

A condition compares a field, such as `finding.severity`, `finding.known_exploited`, `finding.epss_score`,
`asset.internet_accessible` or, in a rule over assets, `asset.grade` (the grade, A to F), with a value, using operators
such as **equals**, **is one of**, **is at least** or **is more than N days ago**. *(Since 1.1.19)* A condition whose
operator needs a value is refused without one when the rule is saved, and changing the operator clears a value of
another kind. Texts accept tokens such as `{{count}}` and `{{rule.name}}`, and per-item texts finding fields such as
`{{finding.title}}`.

## Scope and asset scope

The **Scope** of a trigger says which findings the rule considers. It uses the filters of the findings list
([Filters and saved views](../findings/06-filters-and-views.md)): click **Add filter**, or switch to **Raw JSON**. In a
scope, enter a user id where the list accepts `me`: `me` matches nobody in a rule. *(new in 1.1.14)* Scopes take the
filters **On end-of-life server (EOS/EOL)** (`asset_end_of_life`: every finding on an end-of-life server or an
application on it) and **Aged (past the aging threshold)** (`aged`), and the finding field `finding.age` of conditions
counts days as the aging methodology does
([Vulnerability aging methodology](../administration/08-vulnerability-aging.md)). *(new in 1.1.15)* Scopes take
**Asset type (endpoint, server …)** (`asset_type`), for example to route the findings of endpoints to the desktop team
([Endpoints](../assets/08-endpoints.md)). **Set an Asset Field** with the field `asset_type` stores common words as the
standard type: `Workstation` becomes `endpoint`.

The **Asset scope** says which assets the rule considers: on **On Asset Event**, and on **On a Schedule** and **Manual
Run** when **Entity** is **Assets**. Its filters include **Name contains**, **Grade** (A, B, C, D or F; called
**Health band** in 1.1.29), **Business criticality**, **Internet accessible**, **Not scanned in last N days**, **Has
open findings** and **Tags (any)**, and, in the group **Operating system** *(new in 1.1.13)*:

* **End of life (EOS/EOL)**: **Yes** for servers whose operating system is past its end of support, **No** for others;
* **Operating system contains**: a text such as `Windows Server` or `CentOS`.

See [Operating system and end of life](../assets/05-operating-system-and-end-of-life.md). *(new in 1.1.15)* In **Raw
JSON**, an asset scope also takes the asset keys of endpoints, for example `{"asset_type": "endpoint",
"not_seen_past_days": "30"}` for the endpoints that no scan, upload or connector has reported for 30 days
([Filter queries](../support/02-filter-queries.md#41-asset-keys)).

*(new in 1.1.16)* The asset scope has an **Asset type** field in the group **Asset**: choose **Server**, **Endpoint**,
**Application**, **Network device**, **Cloud resource**, **Container** or **Repository**, one or several. A rule over
your laptops, for example, takes **Asset type** = **Endpoint**. Before 1.1.16, `asset_type` could be set only in **Raw
JSON**. As in the asset list, a common word is read as its type: `Workstation` selects endpoints. The finding scope
keeps its own filter **Asset type (endpoint, server …)**.

*(new in 1.1.23)* Under **Raw JSON**, **Examples:** and the keys of the scope are listed as buttons: click an example to
fill in the scope, or a key to add it. A key that does not exist says what to use instead, for example "Unknown filter:
severty. Did you mean severity?" ([Filters (JSON)](../reports/03-dashboards.md#examples-and-keys-new-in-1123)), and adds
"A rule skips keys it does not know.": the rule can still be saved, but such a key does not narrow its scope. The
finding scope also offers **Asset operating system (Windows, Unix/Linux …)** and **Application security (applications
and app-sec scanners)**. In **Raw JSON**, an asset scope also takes `os_family` (`windows`, `unix`, `other`, `unknown`)
and `never_scanned`.

*(new in 1.1.24, changed in 1.1.28)* The asset scope has a group **Owners**: **Has a server owner**, **Has a database
owner**, **Has an application owner**, **Has a business owner**, **Server owner team ids**, **Server owner user ids**,
**Database owner team ids**, **Database owner user ids**, **Application owner team ids**, **Application owner user
ids** and **Business owner user ids** (`has_server_owner`, `server_owner_group`, `server_owner_user`, the same for
`database_owner` and `application_owner`, `has_business_owner` and `business_owner`). The database owner and the
business owner are new in 1.1.28, and the user ids no longer offer `me`, which matches nobody in a rule. An application
without a role of its own matches with its server's; the business owner is never inherited. A rule **On a Schedule**
over the servers without a server owner, for example, takes `{"asset_type": "server", "has_server_owner": "false"}`
([Owners and members](../assets/04-owners-and-members.md)).

*(new in 1.1.28)* The asset scope also has:

* **Category** in the group **Asset** (`category`): **Windows OS**, **Unix / Linux OS**, **Application**,
  **Software**, **Web (servers, CMS, web apps)**, **Database**, **Network / hardware**, **TLS & configuration** or
  **Other**, the category of the asset
  ([The asset category](../assets/01-introduction.md#the-asset-category-new-in-1128)).
* **Never scanned** and **Not seen in last N days (or never)** in the group **Scanning** (`never_scanned`,
  `not_seen_past_days`).
* A group **Data quality**, with the checks of **Inventory › Assets › Data quality**: **Missing owner**
  (`missing_owner`: **Server owner**, **Database owner**, **Application owner** or **Business owner**), **An owner
  cannot see it** (`owner_without_access`), **Missing information** (`missing`: **Asset type** or **Operating system
  (servers and endpoints)**) and **Owner left empty on purpose** (`owner_set_to_nobody`)
  ([Data quality](../assets/09-data-quality.md)).

*(new in 1.1.28)* The finding scope offers:

* **Asset category (Windows OS, Database …)** (`asset_category`): the findings on assets of a category, for example
  `{"asset_category": "database"}`. A finding keeps its own **Category**; this filter reads the category of its asset.
* **Has an owner** (`has_owner`): **No** keeps the findings with neither an owner team nor an assignee.
* **Owner cannot see it** (`owner_without_access`): the owner team or the assignee can no longer see the finding.
* **Asset business owner (id)** (`asset_business_owner`).
* **Owned by user ID (or none)** and **Owned by group ID (or none)** (`owned_by`, `owned_by_group`): `none` keeps what
  no person, or no team, owns.

*(new in 1.1.24)* **Owner set** (`owner_source`) is **Routed by category**, **Set by hand** or **Not set**:
`{"owner_source": "none"}` keeps the findings without an owner.

## Rules and owners

*(changed in 1.1.28)* Only the owner team and the assignee own a vulnerability. Members of an asset or an organization
have access to its vulnerabilities but do not own them. In a scope:

* **Owned by user ID** (`owned_by`) matches the findings assigned to that person, and those owned by one of the
  person's teams while nobody is assigned;
* **Owned by group ID** (`owned_by_group`) matches the findings whose owner team it is, and those assigned to one of
  its members while no team owns them.

Before 1.1.28 these filters also matched the findings on assets and organizations that the person or team was a member
of. **A rule whose scope uses them now matches fewer vulnerabilities**: open it, click **Dry run**, and compare
**Considered** with earlier runs ([Owners and members](../assets/04-owners-and-members.md)).

**Assign** and **Set Owner Team** set the owner by hand: vulnerability routing never changes it later, and rules run
after an upload, so on an uploaded vulnerability the rule wins over the route of its category
([Vulnerability routing](../administration/10-vulnerability-routing.md)). They skip findings that the user, or the team
through its own access, cannot see; the run lists them under its warnings, for example "Set Owner Team (n3): skipped
for items they cannot see: Database team (4)." A team gets that access through a membership on the organization or
the assets, or a global role.

*(new in 1.1.28)* When the scope of a finding rule picks vulnerabilities without an owner (**Has an owner** = **No**, or
**Owner set** = **Not set**), each **Assign** and **Set Owner Team** node of the rule warns "Sets the owner by hand:
routing will not change it", and **Rule overview** lists the warning. The node's settings say "This rule's scope picks
vulnerabilities without an owner. Assigning them here sets the owner by hand, and routing will not change it later. To
catch vulnerabilities nobody can take, choose a fallback team in Vulnerability routing instead." The rule can still be
saved. In most cases the better choice is an **If nobody can take it** team under **Settings › Risk & matching ›
Vulnerability routing**: routing then still moves those vulnerabilities to the right owner once their asset has one.

To give assets their owners, use default owner rules under **Settings › Risk & matching › Default owners** rather than
a triage rule ([Default owners](../administration/11-default-owners.md)). A triage rule changes vulnerabilities, not
the owners of assets.

## Example: send new end-of-life findings to the server team

This rule gives every new end-of-life finding on a Windows server to the Windows server team and opens a ticket.

1. Open **Act › Triage engine › Rules** and click **New rule**. The editor opens with an **On Finding Event** trigger.
   A new rule starts in **Dry run** mode.
2. Enter a **Name**, for example `End-of-life Windows findings to the server team`.
3. Select the trigger. Set **Event** to **Created**. Under **Scope**, add **End-of-life software (EOS/EOL)** = **Yes**
   (called **End of life (EOS/EOL)** before 1.1.14) and **Category** = **Windows OS**.
4. With the trigger selected, click **Set Owner Team** in the **Nodes** palette and choose the **Group**. The new node
   is connected below the trigger. The findings' **Owner team** is set to that group. *(Since 1.1.28)* The group needs
   access of its own to the servers, through a membership or a global role: a finding it cannot see is skipped.
5. Click **Assign** and choose the **User**, for example the team lead. The user must be able to see the findings.
   *(new in 1.1.24)* Both owners count as set by hand: vulnerability routing by category does not change them. If the
   server team should get these findings anyway, a default owner rule or a route by category may be enough
   ([Rules and owners](#rules-and-owners)).
6. Click **Create a Ticket** and keep **Skip findings that already have a ticket** on.
7. Click an empty part of the canvas: the **Rule overview** panel should show no warnings. Click **Save** (or press
   Ctrl+S).

*(Since 1.1.19)* When a save is refused, "The rule was not saved:" lists each problem once, for example a condition
without a value, or a user, group or risk acceptance that does not exist. Following a link of the app with unsaved
changes asks "This rule has unsaved changes. Leave and discard them?" first.

The "Unsupported operating system" findings that Yaqiz creates for end-of-life servers *(new in 1.1.13)* start
**On Finding Event** like uploaded findings, so this rule picks them up too.

To work on the servers themselves, use **On a Schedule** with **Entity** set to **Assets**, an **Asset scope** of
**End of life (EOS/EOL)** = **Yes**, and an asset action such as **Add Asset Tags**. **On Asset Event** starts when
assets are created or edited, not when the daily end-of-life check finds a server past its end of support.

![Rule editor showing a rule from the trigger to a Teams message](../user-guide/images/05-rule-editor.png)

## Test with a dry run, then go live

A dry run evaluates the rule and records what *would* change. It saves nothing and sends nothing.

1. In the editor, click **Dry run**. Unsaved changes are saved first.
2. The **Dry run result** panel shows **Considered**, **Would change**, **Unchanged** and the recorded changes. Badges
   on the nodes show how many items went in and out of each node.
3. When the results look right, set **Mode** to **Live**, keep the rule **Enabled** and click **Save**.

**Dry run** and **Run now** do not wait for the trigger event: they take every finding or asset in the trigger's scope.
Add a scope, for example open findings only, before you run a ticketing or email rule by hand. **Run now** asks you to
confirm with **Run live**.

**Versions.** Every save that changes the graph creates a version; **Versions** in the editor shows who saved each one,
and **Restore** brings an old graph back as a new version. **From template** in the rules list offers ready-made rules,
which start disabled and in dry-run mode. *(changed in 1.1.28)* The template **Escalate known-exploited findings** now
says what it does: "Raise the risk and tag known-exploited findings." It sets the risk of new known-exploited findings
to **Urgent** and tags them `kev`; it sends no message to their owners. **Export JSON** downloads a rule (webhook URLs
and secrets masked), and **Import** reads one back, disabled.

## Runs

**Act › Triage engine › Runs** lists every execution with its trigger, **Status**, mode, duration and the counts
**Considered**, **Changed** and **Unchanged**. Click a run for its **Flow** (items in and out per node), its
**Changes** (each linked to its finding or asset), **Node statistics** and the **Deliveries** it produced.

| Status | Meaning |
|---|---|
| **Success** | The run finished; a box lists skipped steps, if any |
| **Error** | The run stopped; the owner gets a **Rule run failed** notification |
| **Skipped** | The rule has no active owner; a superuser takes it over by opening and saving it |
| **Running** | Still in progress |

If a rule changed nothing: check that it is enabled and **Live**; if **Considered** is zero, the scope matched nothing
the owner may see; otherwise look in **Node statistics** for the node whose **Out** drops to zero. *(changed in
1.1.28)* A scope with **Owned by user ID** or **Owned by group ID** matches fewer findings than before: only those the
person or team owns ([Rules and owners](#rules-and-owners)). When the box of a **Success** run says "skipped for items
they cannot see", the user or team it names needs access to those assets.

![Run details with the flow, the changes and the deliveries](../user-guide/images/05-run-details.png)

## Deliveries

**Act › Triage engine › Deliveries** lists every message your rules produced, by channel (Slack, Microsoft Teams,
Email, Webhook, In-app alert, Ticket), with the status **Sent**, **Failed** or **Dry run**. Click a row to see its
**Payload** and **Result**: the HTTP status, the mail server's reply code, or why the message was not delivered. What
the receiver sends back is not stored. Common reasons for **Failed** are an email server that is not configured, a
wrong webhook URL (the result shows the HTTP status), and a finding whose asset has no issue tracker mapping.

## Webhook receivers

A webhook receiver gives another system, such as a SIEM, an endpoint that starts one of your rules.

1. Build a rule with the trigger **On an Inbound Webhook**: set **Find findings by** (**Finding id**, **Tool's finding
   ID** or **Vulnerability id**) and **Value path in payload**, for example `finding_id`.
2. Open **Act › Triage engine › Webhook receivers**, click **New receiver**, enter a **Name**, choose the **Rule** and,
   optionally, a **Shared secret** that callers send in the `X-Yaqiz-Secret` header.
3. Click **Create receiver** and copy the **Endpoint URL** at once: it holds a token and is not shown in full again.

The caller posts JSON to the URL, for example `{"items": [{"finding_id": 123}]}`. **Generate new URL** in the row menu
replaces a leaked URL; the old one stops working at once.

## Related

* [Finding statuses and triage](../findings/02-statuses.md)
* [Issue trackers](../connectors/03-issue-trackers.md)
* [Notifications](../connectors/04-notifications.md)
* [End-of-support list](../administration/04-end-of-support-list.md)
* [API queries](../support/03-api-queries.md): list, run and inspect rules from a script
