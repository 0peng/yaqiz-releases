# Playbooks

[Documentation](../README.md) › [Automation & API](README.md)

Playbooks react to new findings, finished uploads, asset changes, schedules and incoming webhooks. A playbook can change
findings and assets, open tickets and send messages for you. This page explains how a playbook is built, its triggers,
scopes, conditions and actions, how to test it with a dry run, and how to check its run history and outbox. *(new in
2.0.0)* Triage rules are called playbooks, and the triage engine **Playbooks**. For the statuses a playbook can set, see
[Finding statuses and triage](../findings/02-statuses.md). For the issue trackers behind **Create a Ticket**, see
[Issue trackers](../connectors/03-issue-trackers.md).

## Before you start

**Respond › Playbooks** (**Playbooks**, **Run history**, **Outbox**, **Incoming webhooks**) appears in the menu only
when:

* the optional feature **Playbooks** is on under **Settings › Optional features** (it is by default, marked Beta), and
* you hold the configuration permission **Manage playbooks** (`config.rules`). Only a superuser can grant it,
  through a global role ([Users, groups and roles](../administration/01-users-groups-roles.md)).

A playbook acts with the permissions of its **owner**, the user who created it: it changes only findings and assets that
the owner may edit. Other playbook administrators can open your playbooks, but only you or a superuser can change, run
or delete them.

*(Since 1.1.21)* Without a valid license Yaqiz is view only: playbooks can be opened, but not changed, run (also as a
dry run), imported or exported. Playbooks **On a Schedule** wait, and incoming webhooks refuse what they are sent.
Everything starts again once a license is installed ([License](../administration/05-license.md#view-only)).

<a name="how-a-rule-works"></a>

## How a playbook works

A playbook is a small flow chart. Items, findings or assets, enter at the **trigger** and travel along the connections.
**Logic** nodes route them, action nodes change them and **Egress** nodes send messages. A playbook has exactly one
trigger, the connections may not form a loop, and a change made by a playbook does not start the same playbook again.

| Trigger | Starts when |
|---|---|
| **On Finding Event** | Findings are created, updated, closed or reopened (**Event**). *(new in 2.1.0)* A retest with the result **Pass** closes the finding, so it counts as closed |
| **When a Scan Has Landed** | A scan upload or a scan update finishes (**Scanners**, **Emit**). *(new in 2.1.0)* **Preview changes** on **Upload scan** changes nothing and starts no playbook |
| **On Asset Event** | Assets are created or updated |
| **On a Schedule** | Every N minutes, from 15 to 525,600; due playbooks are picked up every 15 minutes |
| **Manual Run** | Someone clicks **Run now** |
| **On an Incoming Webhook** | An [incoming webhook](#incoming-webhooks) gets a payload |

The other nodes, by palette group:

* **Logic**: **If / Filter** sends items that match its **Conditions** to `true` and the others to `false`
  (**Match**: **All conditions** or **Any condition**). **Limit** passes at most N items, highest priority first.
* **Findings**: Set Severity, Set a Field, Set Status, Add Tags, Remove Tags, Add a Note, **Assign**, **Set Owner
  Team**, Request Review, **Add to Accepted Risk**, Set Fix Guide, Change Priority, Set Risk, Set Planned Fix Date.
  **Assign** and **Set Owner Team** change only open findings that the user or the team can see; *(changed in 1.1.28)*
  **Set Owner Team** now skips closed vulnerabilities too, as **Assign** does. *(new in 1.1.24)* An owner they give
  counts as set by hand, even when it is the owner that vulnerability routing chose: routing by category never changes
  it. See [Playbooks and owners](#playbooks-and-owners).
  *(changed in 2.0.0)* **Add to Accepted Risk** (was **Accept Risk**) adds the findings to the risk acceptance whose
  id you enter in **Risk acceptance id**: they are risk accepted once an approver approves it
  ([Accepted risks](../findings/04-risk-acceptances.md)). It skips findings above **Never accept above** and
  findings of another asset than the risk acceptance's. A playbook with this step cannot be saved until you choose the
  risk acceptance; a step without one, kept from 1.x, changes nothing and the run lists a warning. To add findings to a
  risk acceptance that is already approved, the playbook's owner needs the permission to approve it, and while **Block
  self-approval** is on, it must not be the person who requested it. **Set Fix Guide** was called **Set Mitigation
  Policy**. *(changed in 2.2.2)* **Change Priority** and **Set Risk** start from the values without a control. See
  [Playbooks and controls](#playbooks-and-controls-new-in-222).
* **Assets** (the asset of each item): Set an Asset Field, Add Asset Tags, Set SLA Configuration, Set Risk Model.
  *(new in 1.1.28)* When **Set an Asset Field** changes the `asset_type`, or **Add Asset Tags** gives an asset a
  new tag, the default owner rules run again for that asset, as they do after an edit by hand
  ([Default owners](../administration/11-default-owners.md)). A dry run does not.
* **Egress**: Create a Ticket, Send a Slack Message, Send a Microsoft Teams Message, Send an Email, Call a Webhook,
  Raise an In-App Alert. *(changed in 2.2.5)* The Teams step needs an address that Workflows in Teams makes. Old addresses,
  which contain `webhook.office.com`, do not work any more: enter a new one ([Microsoft
  Teams](../connectors/04-notifications.md#microsoft-teams-changed-in-225)). Write its **Message** as plain text: Teams shows
  stars and links in Markdown as you typed them.

A condition compares a field, such as `finding.severity`, `finding.known_exploited`, `finding.epss_score`,
`asset.internet_accessible` or, in a playbook over assets, `asset.grade` (the grade, A to F), with a value, using
operators such as **equals**, **is one of**, **is at least** or **is more than N days ago**. *(Since 1.1.19)* A
condition whose operator needs a value is refused without one when the playbook is saved, and changing the operator
clears a value of another kind. *(changed in 2.2.0)* `finding.reachability` is now filled in by the upload that creates
a finding, so a condition on it, or a scope with **Reachability**, works for new findings without a playbook or a person
setting it first ([Filter queries](../support/02-filter-queries.md#exploitability)). Texts accept tokens such as
`{{count}}` and `{{rule.name}}`, and per-item texts finding fields such as `{{finding.title}}`.

## Scope and asset scope

The **Scope** of a trigger says which findings the playbook considers. It uses the filters of the findings list
([Filters and saved views](../findings/06-filters-and-views.md)): click **Add filter**, or switch to **Raw JSON**. In a
scope, enter a user id where the list accepts `me`: `me` matches nobody in a playbook. *(new in 1.1.14)* Scopes take the
filters **On end-of-life server (EOS/EOL)** (`asset_end_of_life`: every finding on an end-of-life server or an
application on it) and **Aged (past the aging threshold)** (`aged`), and the finding field `finding.age` of conditions
counts days as the aging methodology does
([Vulnerability aging methodology](../administration/08-vulnerability-aging.md)). *(new in 1.1.15)* Scopes take
**Asset type (endpoint, server …)** (`asset_type`), for example to route the findings of endpoints to the desktop team
([Endpoints](../assets/08-endpoints.md)). **Set an Asset Field** with the field `asset_type` stores common words as the
standard type: `Workstation` becomes `endpoint`.

The **Asset scope** says which assets the playbook considers: on **On Asset Event**, and on **On a Schedule** and
**Manual Run** when **Entity** is **Assets**. Its filters include **Name contains**, **Grade** (A, B, C, D or F; called
**Health band** in 1.1.29), **Business criticality**, **Internet accessible**, **Not scanned in last N days**, **Has
open findings** and **Tags (any)**, and, in the group **Operating system** *(new in 1.1.13)*:

* **End of life (EOS/EOL)**: **Yes** for servers whose operating system is past its end of support, **No** for others;
* **Operating system contains**: a text such as `Windows Server` or `CentOS`.

See [Operating system and end of life](../assets/05-operating-system-and-end-of-life.md). *(new in 1.1.15)* In **Raw
JSON**, an asset scope also takes the asset keys of endpoints, for example `{"asset_type": "endpoint",
"not_seen_past_days": "30"}` for the endpoints that no scan, upload or connector has reported for 30 days
([Filter queries](../support/02-filter-queries.md#41-asset-keys)).

*(new in 1.1.16)* The asset scope has an **Asset type** field in the group **Asset**: choose **Server**, **Endpoint**,
**Application**, **Network device**, **Cloud resource**, **Container** or **Repository**, one or several. A playbook
over your laptops, for example, takes **Asset type** = **Endpoint**. Before 1.1.16, `asset_type` could be set only in
**Raw JSON**. As in the asset list, a common word is read as its type: `Workstation` selects endpoints. The finding
scope keeps its own filter **Asset type (endpoint, server …)**.

*(new in 1.1.23)* Under **Raw JSON**, **Examples:** and the keys of the scope are listed as buttons: click an example to
fill in the scope, or a key to add it. A key that does not exist says what to use instead, for example "Unknown filter:
severty. Did you mean severity?" ([Filters (JSON)](../reports/03-dashboards.md#examples-and-keys-new-in-1123)), and adds
"A rule skips keys it does not know.": the playbook can still be saved, but such a key does not narrow its scope. The
finding scope also offers **Asset operating system (Windows, Unix/Linux …)** and **Application security (applications
and app-sec scanners)**. In **Raw JSON**, an asset scope also takes `os_family` (`windows`, `unix`, `other`, `unknown`)
and `never_scanned`.

*(new in 1.1.24, changed in 1.1.28)* The asset scope has a group **Owners**: **Has a server owner**, **Has a database
owner**, **Has an application owner**, **Has a business owner**, **Server owner team ids**, **Server owner user ids**,
**Database owner team ids**, **Database owner user ids**, **Application owner team ids**, **Application owner user ids**
and **Business owner user ids** (`has_server_owner`, `server_owner_group`, `server_owner_user`, the same for
`database_owner` and `application_owner`, `has_business_owner` and `business_owner`). The database owner and the
business owner are new in 1.1.28, and the user ids no longer offer `me`, which matches nobody in a playbook. An
application without a role of its own matches with its server's; the business owner is never inherited. A playbook **On
a Schedule** over the servers without a server owner, for example, takes `{"asset_type": "server", "has_server_owner":
"false"}` ([Owners and members](../assets/04-owners-and-members.md)).

*(new in 1.1.28)* The asset scope also has:

* **Category** in the group **Asset** (`category`): **Windows OS**, **Unix / Linux OS**, **Application**,
  **Software**, **Web (servers, CMS, web apps)**, **Database**, **Network / hardware**, **TLS & configuration** or
  **Other**, the category of the asset
  ([The asset category](../assets/01-introduction.md#the-asset-category-new-in-1128)).
* **Never scanned** and **Not seen in last N days (or never)** in the group **Scanning** (`never_scanned`,
  `not_seen_past_days`).
* A group **Data quality**, with the checks of **Scope › Assets › Data quality**: **Missing owner**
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

## Playbooks and owners

*(changed in 1.1.28)* Only the owner team and the assignee own a vulnerability. Members of an asset or an organization
have access to its vulnerabilities but do not own them. In a scope:

* **Owned by user ID** (`owned_by`) matches the findings assigned to that person, and those owned by one of the
  person's teams while nobody is assigned;
* **Owned by group ID** (`owned_by_group`) matches the findings whose owner team it is, and those assigned to one of
  its members while no team owns them.

Before 1.1.28 these filters also matched the findings on assets and organizations that the person or team was a member
of. **A playbook whose scope uses them now matches fewer vulnerabilities**: open it, click **Dry run**, and compare
**Considered** with earlier runs ([Owners and members](../assets/04-owners-and-members.md)).

**Assign** and **Set Owner Team** set the owner by hand: vulnerability routing never changes it later, and playbooks run
after an upload, so on an uploaded vulnerability the playbook wins over the route of its category
([Vulnerability routing](../administration/10-vulnerability-routing.md)). They skip findings that the user, or the team
through its own access, cannot see; the run lists them under its warnings, for example "Set Owner Team (n3): skipped
for items they cannot see: Database team (4)." A team gets that access through a membership on the organization or
the assets, or a global role.

*(new in 1.1.28)* When the scope of a finding playbook picks vulnerabilities without an owner (**Has an owner** =
**No**, or **Owner set** = **Not set**), each **Assign** and **Set Owner Team** node of the playbook warns "Sets the
owner by hand: routing will not change it", and **Playbook overview** lists the warning. The node's settings say "This
playbook's scope picks vulnerabilities without an owner. Assigning them here sets the owner by hand, and routing will
not change it later. To catch vulnerabilities nobody can take, choose a fallback team in Vulnerability routing instead."
The playbook can still be saved. In most cases the better choice is an **If nobody can take it** team under **Settings ›
Risk & matching › Vulnerability routing**: routing then still moves those vulnerabilities to the right owner once their
asset has one.

To give assets their owners, use default owner rules under **Settings › Risk & matching › Default owners** rather than
a playbook ([Default owners](../administration/11-default-owners.md)). A playbook changes vulnerabilities, not
the owners of assets.

## Playbooks and controls *(new in 2.2.2)*

A control lowers the risk of a finding until an end date, after a second person has approved it
([Controls](../findings/09-controls.md)). In a playbook:

* **Change Priority** and **Set Risk** start from the priority and the risk without the control. **Set Risk** to
  **Urgent**, for example, changes nothing on a finding that is Urgent without its control: the control still counts.
* What these two steps set counts as set by hand. It stays when the control has ended, and as long as it is there, no
  control lowers the risk of this finding, a new one included. To change that, empty **Priority override** or **Risk
  override** under **Edit** on the finding. To leave findings with a control alone, add the filter **Control in place** =
  **No** to the scope.
* **Control in place** (`has_control`) in a scope keeps the findings with a control (**Yes**) or without one (**No**).
* The filter **Risk**, conditions on `finding.risk`, `finding.risk_score` and `finding.priority`, and the step **Limit**
  read the values with the control.
* **When a Scan Has Landed** and **On Finding Event** see the lower risk of a new finding, because the controls count
  before the playbooks start.
* An approval, the end of a control and switching it off start no playbook. No step asks for a control or approves one.

## Example: send new end-of-life findings to the server team

This playbook gives every new end-of-life finding on a Windows server to the Windows server team and opens a ticket.

1. Open **Respond › Playbooks › Playbooks** and click **New playbook**. The editor opens with an **On Finding Event**
   trigger. A new playbook starts in **Dry run** mode.
2. Enter a **Name**, for example `End-of-life Windows findings to the server team`.
3. Select the trigger. Set **Event** to **Created**. Under **Scope**, add **End-of-life software (EOS/EOL)** = **Yes**
   (called **End of life (EOS/EOL)** before 1.1.14) and **Category** = **Windows OS**.
4. With the trigger selected, click **Set Owner Team** in the **Nodes** palette and choose the **Group**. The new node
   is connected below the trigger. The findings' **Owner team** is set to that group. *(Since 1.1.28)* The group needs
   access of its own to the servers, through a membership or a global role: a finding it cannot see is skipped.
5. Click **Assign** and choose the **User**, for example the team lead. The user must be able to see the findings.
   *(new in 1.1.24)* Both owners count as set by hand: vulnerability routing by category does not change them. If the
   server team should get these findings anyway, a default owner rule or a route by category may be enough
   ([Playbooks and owners](#playbooks-and-owners)).
6. Click **Create a Ticket** and keep **Skip findings that already have a ticket** on.
7. Click an empty part of the canvas: the **Playbook overview** panel should show no warnings. Click **Save** (or press
   Ctrl+S).

*(Since 1.1.19)* When a save is refused, "The playbook was not saved:" lists each problem once, for example a condition
without a value, a user, group or risk acceptance that does not exist, or *(new in 2.0.0)* an **Add to Accepted Risk**
step without a risk acceptance. Following a link of the app with unsaved changes asks "This playbook has unsaved
changes. Leave and discard them?" first.

The "Unsupported operating system" findings that Yaqiz creates for end-of-life servers *(new in 1.1.13)* start
**On Finding Event** like uploaded findings, so this playbook picks them up too.

To work on the servers themselves, use **On a Schedule** with **Entity** set to **Assets**, an **Asset scope** of
**End of life (EOS/EOL)** = **Yes**, and an asset action such as **Add Asset Tags**. **On Asset Event** starts when
assets are created or edited, not when the daily end-of-life check finds a server past its end of support.

![Playbook editor showing a playbook from the trigger to a Teams message](../user-guide/images/05-rule-editor.png)

## Test with a dry run, then go live

A dry run evaluates the playbook and records what *would* change. It saves nothing and sends nothing.

1. In the editor, click **Dry run**. Unsaved changes are saved first.
2. The **Dry run result** panel shows **Considered**, **Would change**, **Unchanged** and the recorded changes. Badges
   on the nodes show how many items went in and out of each node.
3. When the results look right, set **Mode** to **Live**, keep the playbook **Enabled** and click **Save**.

**Dry run** and **Run now** do not wait for the trigger event: they take every finding or asset in the trigger's scope.
Add a scope, for example open findings only, before you run a ticketing or email playbook by hand. **Run now** asks you
to confirm with **Run live**.

**Versions.** Every save that changes the graph creates a version; **Versions** in the editor shows who saved each one,
and **Restore** brings an old graph back as a new version. **From template** in the playbooks list offers ready-made
playbooks, which start disabled and in dry-run mode. *(changed in 1.1.28)* The template **Escalate known-exploited
findings** now says what it does: "Raise the risk and tag known-exploited findings." It sets the risk of new
known-exploited findings to **Urgent** and tags them `kev`; it sends no message to their owners. **Export JSON**
downloads a playbook (webhook URLs and secrets masked), and **Import** reads one back, disabled. *(changed in 2.0.0)*
The file is `<name>.yaqiz-playbook.json` in the format `yaqiz-playbook/v1`, with the names of `/api/v3/`. **Import**
takes these files and the `yaqiz-rule/v1` files exported from Yaqiz 1.x.

## Run history

**Respond › Playbooks › Run history** lists every execution with its **Trigger**, **Status**, mode, duration and the
counts **Considered**, **Changed** and **Unchanged**. The trigger is `manual`, `schedule`, `webhook` or the event that
started the run, such as `upload.completed` after an upload (`import.completed` in 1.x). Click a run for its **Flow**
(items in and out per node), its **Changes** (each linked to its finding or asset), **Node statistics** and the
**Outbox** messages it produced.

| Status | Meaning |
|---|---|
| **Success** | The run finished; a box lists skipped steps, if any |
| **Error** | The run stopped; the owner gets a **Playbook run failed** notification |
| **Skipped** | The playbook has no active owner; a superuser takes it over by opening and saving it |
| **Running** | Still in progress |

If a playbook changed nothing: check that it is enabled and **Live**; if **Considered** is zero, the scope matched
nothing the owner may see; otherwise look in **Node statistics**: a node that got no
items is not listed, and the node before it is usually an **If / Filter** whose conditions do not match. Its **Out**
counts both outputs, `true` and `false`. *(changed in
1.1.28)* A scope with **Owned by user ID** or **Owned by group ID** matches fewer findings than before: only those the
person or team owns ([Playbooks and owners](#playbooks-and-owners)). When the box of a **Success** run says "skipped for
items they cannot see", the user or team it names needs access to those assets.

![Run details with the flow, the changes and the outbox messages](../user-guide/images/05-run-details.png)

## Outbox

**Respond › Playbooks › Outbox** lists every message your playbooks produced, by channel (Slack, Microsoft Teams,
Email, Webhook, In-app alert, Ticket), with the status **Sent**, **Failed** or **Dry run**. Click a row to see its
**Payload** and **Result**: the HTTP status, the mail server's reply code, or why the message was not delivered. What
the receiver sends back is not stored. Common reasons for **Failed** are an email server that is not configured, a
wrong webhook URL (the result shows the HTTP status), and a finding whose asset has no issue tracker mapping.
*(changed in 2.2.5)* A message that was answered with a redirect is **Failed** too, because it never arrived. Up to 2.2.4 it
was **Sent**. **Settings › System status** says when the last message to Slack or Teams was refused.

## Incoming webhooks

An incoming webhook gives another system, such as a SIEM, an endpoint that starts one of your playbooks.

1. Build a playbook with the trigger **On an Incoming Webhook**: set **Find findings by** (**Finding id**, **Tool's
   finding ID** or **Vulnerability id**) and **Value path in payload**, for example `finding_id`.
2. Open **Respond › Playbooks › Incoming webhooks**, click **New incoming webhook**, enter a **Name**, choose the
   **Playbook** and, optionally, a **Shared secret** that callers send in the `X-Yaqiz-Secret` header.
3. Click **Create incoming webhook** and copy the **Endpoint URL** at once: it holds a token and is not shown in full
   again.

The caller posts JSON to the URL, for example `{"items": [{"finding_id": 123}]}`. **Generate new URL**, under
**Endpoint & curl example** in the row menu, replaces a leaked URL; the old one stops working at once.

*(new in 2.0.3)* Yaqiz answers at most 120 calls a minute from one address and refuses further calls with `429 Too Many
Requests`. The `Retry-After` header says how many seconds the caller should wait. A system with many findings to report
sends them as the `items` of one call, at most 10,000. If that is not possible, the server administrator raises the rate
with `YQ_WEBHOOK_RATE` in `.env`, for example `300/min`.

## Related

* [Finding statuses and triage](../findings/02-statuses.md)
* [Controls](../findings/09-controls.md)
* [Issue trackers](../connectors/03-issue-trackers.md)
* [Notifications](../connectors/04-notifications.md)
* [End-of-support list](../administration/04-end-of-support-list.md)
* [API queries](../support/03-api-queries.md): list, run and inspect playbooks from a script
