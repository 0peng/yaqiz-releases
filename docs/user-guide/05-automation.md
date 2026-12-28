# 5. Automation and integrations

Playbooks react to new findings, finished uploads, asset changes, schedules and incoming webhooks. A playbook can
change findings and assets, open tickets and send messages for you. *(Changed in 2.0.0)* Playbooks were called rules
of the Triage engine before. This chapter shows how to build, test and monitor a playbook, how to check what it sent,
and how to connect issue trackers (among them ManageEngine ServiceDesk Plus) and chat tools. It ends with the alerts
about new advisories, which reach people through the notification settings rather than through playbooks.

In this chapter:

* [Before you start](#before-you-start)
* [How a playbook works](#how-a-playbook-works)
* [Build your first playbook](#build-your-first-playbook)
* [Test with a dry run, then go live](#test-with-a-dry-run-then-go-live)
* [Versions, templates, export and import](#versions-templates-export-and-import)
* [Run history: what a playbook did and why](#run-history-what-a-playbook-did-and-why)
* [Outbox: what was sent](#outbox-what-was-sent)
* [Incoming webhooks](#incoming-webhooks)
* [Ticketing](#ticketing)
* [ManageEngine ServiceDesk Plus](#manageengine-servicedesk-plus)
* [Slack, Teams and outbound webhooks](#slack-teams-and-outbound-webhooks)
* [Advisory alerts](#advisory-alerts)

## Before you start

**Respond › Playbooks** appears in the menu only when both of these are true:

* The optional feature **Playbooks** is on under **Settings › Optional features**. It is on by default and marked Beta.
* You hold the **Manage playbooks** (`config.rules`) configuration permission. Only a superuser can grant it,
  through a global role (see [chapter 7](07-administration.md#users-groups-and-roles)).

A playbook acts with the permissions of its **owner**, the user who created it. It only changes findings and assets
that its owner may edit. A playbook that only sends messages needs view access. Other playbook administrators can open
your playbooks, but only you or a superuser can change, run or delete them.

## How a playbook works

A playbook is a small flow chart. Items (findings or assets) enter at the **trigger** and travel along the connections.
On the way, **logic** nodes route them, **action** nodes change them and **egress** nodes send messages. Each playbook
has exactly one trigger, and the connections may not form a loop. A change made by a playbook does not start the same
playbook again.

| Trigger (palette name) | Starts when | Settings |
|---|---|---|
| **On Finding Event** | An upload or connector sync creates findings, or findings are updated, closed or reopened | **Event**, **Scope** |
| **When a Scan Has Landed** | An upload or scan update finishes | **Scanners**, **Emit**, **Scope** |
| **On Asset Event** | Assets are created or updated | **Event**, **Asset scope** |
| **On a Schedule** | Every N minutes (15 to 525,600). Yaqiz checks for due playbooks every 15 minutes | **Every (minutes)**, **Entity**, scope |
| **Manual Run** | Someone clicks **Run now** | **Entity**, scope |
| **On an Incoming Webhook** | An [incoming webhook](#incoming-webhooks) gets a payload | **Find findings by**, **Value path in payload** |

An upload with **Many assets** ([chapter 3](03-bringing-in-findings.md#one-upload-for-many-assets)) counts as one
upload per asset: **When a Scan Has Landed** starts once for each asset's upload, and **On Finding Event** for the
findings that each of them creates.

**Scope** uses the same filters as the findings list. Click **Add filter**, or switch to **Raw JSON**. Since Yaqiz
1.1.8 they include **Category**, **End of life (EOS/EOL)** (since 1.1.14 **End-of-life software (EOS/EOL)**, next to
**On end-of-life server (EOS/EOL)** and **Aged (past the aging threshold)**) and **Age at most (days)**
([chapter 4](04-working-with-findings.md#find-the-findings-you-need)), and the ownership filters
**Owned by user ID (or none)** and **Owned by group ID (or none)**, which *(changed in 1.1.28)* count only the owner
team and the assignee ([chapter 2](02-inventory.md#give-access-to-many-assets)). In a playbook's scope, enter a user ID:
`me` matches nobody there. *(New in 1.1.24)* **Owner set** keeps the findings by how they got their owner: **Routed by
category**, **Set by hand** or **Not set** (**No owner** before 1.1.28). *(New in 1.1.23)* Under **Raw JSON**,
ready-made examples are listed below the box: click one to use it. The keys the scope accepts are listed as buttons
too; click one to add it, then type its value.

The **Asset scope** of **On Asset Event**, and of **On a Schedule** and **Manual Run** when **Entity** is **Assets**,
uses the asset filters, such as **Name contains**, **Business criticality** and **Not scanned in last N days**. Since
1.1.16 it has an **Asset type** field: choose **Server**, **Endpoint** or another type, one or several
([Playbooks](../automation/01-triage-rules.md#scope-and-asset-scope)). *(New in 1.1.24)* The group **Owners** keeps
the assets by their server owner and application owner, and *(new in 1.1.28)* database owner and business owner, for
example **Has a server owner** = **No** for the servers that nobody owns yet
([chapter 2](02-inventory.md#the-owners-of-an-asset)).

The other nodes are grouped in the palette:

* **Logic**: **If / Filter** sends items that match its **Conditions** to its `true` output and all other items to
  `false`. Set **Match** to **All conditions** or **Any condition**. **Limit** passes at most N items, highest
  priority first.
* **Findings**: Set Severity, Set a Field, Set Status, Add Tags, Remove Tags, Add a Note, Assign, Set Owner Team,
  Request Review, Add to Accepted Risk, Set Fix Guide, Change Priority, Set Risk, Set Planned Fix Date.
  *(Changed in 2.0.0)* **Add to Accepted Risk** (called **Accept Risk** before) adds the findings to the risk
  acceptance you enter under **Risk acceptance id**; they are risk accepted once an approver approves it
  ([chapter 4](04-working-with-findings.md#accepted-risks)). **Set Fix Guide** was called **Set Mitigation Policy**.
  *(Changed in 2.2.2)* **Change Priority** and **Set Risk** start from the values without a
  [control](04-working-with-findings.md#controls), and what they set counts as set by hand: a control no longer lowers
  the risk of that finding
  ([Playbooks and controls](../automation/01-triage-rules.md#playbooks-and-controls-new-in-222)). *(Changed in 1.1.24)*
  An owner that **Assign** or **Set Owner Team** gives counts as set by hand: vulnerability routing by category never
  changes it. Playbooks run after the routing of an upload, so a playbook wins
  ([Vulnerability routing](../administration/10-vulnerability-routing.md#an-owner-set-by-hand-is-never-changed)).
* **Assets** (the asset of each item): Set an Asset Field, Add Asset Tags, Set SLA Configuration, Set Risk Model.
* **Egress**: Create a Ticket, Send a Slack Message, Send a Microsoft Teams Message, Send an Email, Call a Webhook,
  Raise an In-App Alert.

A condition compares a field, such as `finding.severity`, `finding.known_exploited`, `finding.epss_score` or
`asset.internet_accessible`, with a value. Operators include **equals**, **is one of**, **is at least** and **is more
than N days ago**. *(Changed in 1.1.19)* A condition whose operator needs a value is refused without one when you save
the playbook, and changing the operator clears a value of another kind; playbooks saved earlier run as before until they
are saved again. Texts accept tokens such as `{{count}}` and `{{rule.name}}`. Notes, field values and messages sent with
**One message per item** also accept finding fields, for example `{{finding.title}}`.

## Build your first playbook

This example handles a new Critical finding on an internet-facing asset. The playbook raises the risk, assigns the
finding, opens a Jira issue, emails the asset owner and posts to a Microsoft Teams channel. First, make sure that:

* The asset, or its organization, is mapped to a Jira project under **Respond › Ticketing** (see
  [Ticketing](#ticketing)).
* You have an address for the channel, or an administrator has set one under **Settings › System settings** (section
  **Notifications**). *(Changed in 2.2.5)* In Teams, open the menu of the channel, choose **Workflows** and then **Send
  webhook alerts to a channel**. The old addresses with `webhook.office.com` do not work any more ([Microsoft
  Teams](../connectors/04-notifications.md#microsoft-teams-changed-in-225)).

1. Open **Respond › Playbooks › Playbooks** and click **New playbook**. The editor opens with an **On Finding Event**
   trigger on the canvas. A new playbook starts in **Dry run** mode.
2. In **Name**, enter `Critical internet-facing findings`. Explain the purpose in **Description**.
3. Select the trigger node. In the settings panel on the right, set **Event** to **Created**.
4. With the trigger still selected, click **If / Filter** in the **Nodes** palette on the left. The node is added below
   the trigger and connected to it. Keep **Match** on **All conditions** and click **Add condition** twice:
   * `finding.severity` **equals** `Critical`
   * `asset.internet_accessible` **equals** `true`
5. With **If / Filter** selected, click **Set Risk**. The new node is connected to the `true` output. Set **Risk** to
   **Urgent**. To move the findings further up sorted lists as well, add **Change Priority**, for example with
   **Operation** `add` and **Value** `20`.
6. Click **Assign** and choose the **User**. The user must be able to see the findings. Otherwise saving fails with
   "… cannot see the findings this playbook acts on".
7. Click **Create a Ticket**. Keep **Skip findings that already have a ticket** on.
8. Click **Send an Email**. In **Recipients (comma separated)**, enter the owner's address, for example
   `app-owner@example.com`. Recipients are fixed addresses. The email is a digest that lists up to **Max rows**
   findings.
9. Click **Send a Microsoft Teams Message**. Paste the address of the channel into **Webhook URL (empty = system
   setting)**, or leave it empty to use the system setting. Turn on **One message per item** to post one card per
   finding. *(Changed in 2.2.5)* Write the **Message** as plain text: Teams shows stars and links in Markdown as you typed
   them.
10. Click an empty part of the canvas. The **Playbook overview** panel should show **0** warnings. Click **Save** or
    press Ctrl+S. The page header shows the version, for example **v1**.

Action nodes pass every item on, so you can chain them in one line. To connect nodes yourself, drag from a node's
bottom handle to another node's top handle. Press Delete to remove the selected node or connection. **Tidy up**
rearranges the graph, and **Duplicate** in the settings panel copies a node.

![Playbook editor showing the example playbook from trigger to Teams message](images/05-rule-editor.png)

## Test with a dry run, then go live

A dry run evaluates the playbook and records what *would* change. It saves nothing and sends nothing.

1. In the editor, click **Dry run**. Unsaved changes are saved first.
2. The **Dry run result** panel shows **Considered**, **Would change**, **Unchanged** and the recorded changes. Badges
   on the nodes show how many items went in and out of each node.
3. Click **View run details** for the full list (see [Run history](#run-history-what-a-playbook-did-and-why)).

> **Caution:** **Dry run** and **Run now** do not wait for the trigger event. They take **every** finding or asset in
> the trigger's scope, whatever the **Event** setting. Add a **Scope** filter, for example open findings only, before
> you run a ticketing or email playbook by hand.

A playbook in **Dry run** mode also runs when its trigger fires, but it only records the result. Leave the playbook
like this for a few days and check its runs. When the results look right:

1. Set **Mode** to **Live** and click **Save**.
2. Leave the playbook enabled. To pause a playbook, turn its **On** switch off in the playbooks list, or switch it
   to **Disabled** in the editor.

**Run now** applies the playbook at once to every item in scope and sends its messages. Yaqiz asks you to confirm with
**Run live**.

The playbooks list shows each playbook's trigger, number of nodes, version, mode and last run. Filter it by **Enabled**,
**Mode** or **Trigger**. The row menu offers **Edit**, **Run now**, **Dry run**, **Run history**, **Export JSON** and
**Delete**.

## Versions, templates, export and import

* **Versions**: every save that changes the graph creates a new version. Renaming a playbook or switching its mode
  does not. Click **Versions** in the editor to see who saved each version. **Restore** saves an old graph as a new
  version. Each run records the version that ran.
* **From template** (playbooks list) offers four starting points: *Escalate known-exploited findings*, *Auto-close
  informational findings*, *Daily SLA breach digest to Slack* and *Ticket critical findings on internet-facing
  assets*. A playbook created from a template starts disabled and in dry-run mode.
* **Export JSON** downloads a `.yaqiz-playbook.json` file. Webhook URLs and secrets are masked, so enter them again
  after an import. **Import** (playbooks list) takes the file or pasted JSON, also a file exported by Yaqiz 1.x. An
  imported playbook starts disabled.

## Run history: what a playbook did and why

**Respond › Playbooks › Run history** lists every execution with its trigger, **Status**, mode, duration and the counts
**Considered**, **Changed** and **Unchanged**. Filter by **Playbook**, **Status** or **Dry run**, or choose **Run
history** in a playbook's menu. Click a run to open its details:

* **Flow**: the graph of the version that ran, with items in → out on each node.
* **Changes**: up to 200 recorded changes, each linked to its finding or asset. Click a node name to filter the list.
* **Node statistics**, **Details** and the messages in the **Outbox** that the run produced.

| Status | Meaning |
|---|---|
| **Success** | The run finished. A **Finished with warnings** box lists skipped steps, for example users skipped for findings they cannot see, or nodes with invalid settings. |
| **Error** | The run stopped and shows the error. The owner gets a **Playbook run failed** notification. |
| **Skipped** | The playbook has no active owner. A superuser takes the playbook over by opening and saving it. |
| **Running** | The run is still in progress. |

If a playbook changed nothing, check these points in order:

1. Is the playbook enabled and in **Live** mode?
2. Is **Items considered** zero? Then the trigger's scope matched nothing, or the matching findings are outside the owner's
   permissions.
3. Which nodes are missing in **Node statistics**? A node that got no items is not listed. The node before it is
   usually an **If / Filter** whose conditions do not match. Its **Out** does not show this, because it counts both
   outputs, `true` and `false`.
4. Read the warnings box on the run.

![Run details with flow, changes and outbox](images/05-run-details.png)

## Outbox: what was sent

**Respond › Playbooks › Outbox** lists every message that your playbooks produced: Slack, Microsoft Teams, Email,
Webhook, In-app alert and Ticket. Superusers see the messages of all playbooks. Filter by **Channel** or **Status**,
and click a row to see its **Payload** and **Result**. For URL destinations only the host is shown, because
webhook URLs contain credentials. The **Result** is the HTTP status, the mail server's reply code, or why the message
was not delivered; what the receiver sends back is not stored.

| Status | Meaning |
|---|---|
| **Sent** | The receiver accepted the message. For email, the result reads "SMTP 250 (accepted by the mail server)". |
| **Failed** | The message was not delivered. The **Result** says why. |
| **Dry run** | Recorded by a dry run. Nothing was sent. |

Common reasons for **Failed**:

* **Email is not configured**: the result starts with "Email is not configured, so nothing was sent". Since 1.1.5
  Yaqiz records such an email as not delivered instead of reporting it as sent. Ask an administrator to set up the mail
  server and send a test email under **Settings › System status** (see
  [chapter 7](07-administration.md#system-status)). The **Send an Email** node shows the same warning under
  **Recipients**.
* **The mail server refused the message**: the result quotes the server's error, for example a refused recipient.
* **Webhook, Slack or Teams**: the result shows the HTTP status, for example `HTTP 404`, or a connection error that
  names the host. Check the URL and the secret. *(Changed in 2.2.5)* A redirect, such as `HTTP 302`, is **Failed** too: Yaqiz
  does not follow it, so the message does not arrive. Enter the final URL. Up to 2.2.4 such a message was **Sent**.
* **Teams** *(new in 2.2.5)*: an address with `webhook.office.com` was switched off by Microsoft in May 2026. Make a new
  one ([Microsoft Teams](../connectors/04-notifications.md#microsoft-teams-changed-in-225)).
* **Ticket**: "No issue tracker mapping for this finding's asset or organization", or "Finding severity is below the
  mapping minimum". Fix the mapping under **Respond › Ticketing**.

If no message appears in the outbox at all, no item reached the node, or the node had nothing to send to. A Slack or
Teams node with an empty **Webhook URL** and no URL in **System settings** sends nothing, and an email node without
recipients does the same. *(New in 2.2.5)* **Settings › System status** says so when an active playbook sends to Slack or
Teams without an address.

A Teams message that is **Sent** can still be missing in the channel. Teams only says that it has taken the message:
look into the history of the flow in Power Automate.

![Outbox with the drawer of a failed email delivery](images/05-deliveries.png)

## Incoming webhooks

An incoming webhook gives another system, such as a SIEM or a CI pipeline, an endpoint that starts one of your
playbooks. The playbook finds findings from values in the posted JSON. *(Changed in 2.0.0)* Incoming webhooks were
called webhook receivers.

1. Build a playbook with the trigger **On an Incoming Webhook**. Set **Find findings by** (**Finding id**, **Tool's
   finding ID** or **Vulnerability id**) and **Value path in payload**, for example `finding_id` or `data.finding.id`.
   Save it and set **Mode** to **Live** when you are ready.
2. Open **Respond › Playbooks › Incoming webhooks** and click **New incoming webhook**.
3. Enter a **Name** and choose the **Playbook**. You can only attach playbooks that you own.
4. Optionally enter a **Shared secret**. Callers must then send it in the `X-Yaqiz-Secret` header.
5. Click **Create incoming webhook**. The dialog shows the **Endpoint URL** and an example request. Copy the URL now: it
   contains a token and is not shown in full again.

```bash
curl -X POST "https://vm.example.com/api/v3/hooks/<token>/" \
  -H "Content-Type: application/json" \
  -H "X-Yaqiz-Secret: <shared secret>" \
  -d '{"items": [{"finding_id": 123}]}'
```

*(Changed in 2.0.0)* The address is on `/api/v3/`. An address on `/api/v2/hooks/` from before 2.0.0 keeps working,
also when the 1.x API is turned off ([chapter 7](07-administration.md#api)).

The payload can be one JSON object, a list of objects, or `{"items": [...]}` with up to 10,000 items. A disabled or
unknown incoming webhook answers 404, and a wrong secret answers 403. An incoming webhook without a playbook accepts and
counts payloads but runs nothing. The **Received** and **Last received** columns show the traffic. To replace a leaked
URL, choose **Endpoint & curl example** in the row menu, then **Generate new URL**. The old URL stops working
immediately.

*(New in 2.0.3)* One address can call incoming webhooks 120 times a minute; further calls are answered 429 until the
minute has passed. If your system sends more, put several items into one call, or ask a server administrator to raise
the limit (`YQ_WEBHOOK_RATE` in `.env`, `120/min` by default).

## Ticketing

**Respond › Ticketing** sends findings to the issue trackers that your engineers use. The page has three tabs: **Issue
trackers**, **Mappings** and **Tickets**. Everyone can view the page. Changing it needs the **Manage connected tools and
ticketing** (`config.connectors`) permission. *(Changed in 2.0.0)* The page was **Connect › Downstream**.

1. On **Issue trackers**, click **Add tracker**. Choose the **Type**: Jira, GitHub Issues, GitLab Issues, Azure DevOps
   Boards, ManageEngine ServiceDesk Plus, ServiceNow, Linear or Generic webhook.
2. Enter a **Name** and the **URL**, for example `https://jira.example.com`. For Jira, enter the account email in
   **Username** and the API token in **API token**. Secrets are write-only. ServiceDesk Plus asks for other
   credentials: see [ManageEngine ServiceDesk Plus](#manageengine-servicedesk-plus).
3. Optionally fill **Options (JSON)**. For Jira, `{"close_transition": "Done", "reopen_transition": "To Do"}` names
   the workflow transitions that Yaqiz uses. Click **Add tracker**, then **Test connection** on its card.
4. On **Mappings**, click **Add mapping**. Choose the **Issue tracker** and, under **Applies to**, either **One
   asset** or **Every asset of an organization**. An asset mapping takes precedence over its organization's mapping.
5. Enter the **Project** (for Jira, the project key such as `SEC`), the **Issue type**, an optional **Component** and
   **Labels**, and the **Minimum severity**. Lower severities are never pushed.
6. Choose the **Push mode** and the options below, then click **Add mapping**.

| Setting | What happens |
|---|---|
| **Push mode: Manual** | Tickets only from **Push to issue tracker** in a finding's action menu (or the bulk action of the same name), from an upload with the push option, or from a playbook's **Create a Ticket** node, as in the [example playbook](#build-your-first-playbook). |
| **Push mode: Automatic for new findings** | Also every new finding of an upload or connector sync at or above the minimum severity. |
| **Push mode: Automatic for all matching findings** | Also every open finding already in scope: when you save the mapping, then every 30 minutes, at most 200 tickets per run. |
| **Push finding notes as comments** | Public notes on the finding are added to its ticket. Private notes are not. |
| **Close tickets when findings are fixed** | Closing a finding, or marking it false positive or out of scope, closes its ticket; reopening the finding reopens it. This follows every change: the finding page, bulk actions, playbooks and scan updates. |
| **One ticket per bundle** | The findings of a [bundle](04-working-with-findings.md#bundles) share one ticket, which closes when every finding of the bundle is closed. |

A ticket contains the finding title, severity, risk, priority, asset, vulnerability IDs, CWE, location, description,
how to fix and a link back to Yaqiz. *(New in 2.2.2)* While a control lowers the risk, a new ticket gives both levels,
for example "Medium (Urgent without the control)". Jira issues also get the label `yaqiz`. The ServiceNow and Linear
types send the same JSON events as **Generic webhook** (`ticket.create`, `ticket.close`, `ticket.reopen`,
`ticket.comment`) to the URL that you enter. *(New in 2.0.0)* These three types have a **Payload format** (shown for
ServiceNow and Linear since 2.0.1): **2.0** sends a bundle's ticket with the key `bundle`, **1.x** with `finding_group`,
as Yaqiz 1.x did. Choose **1.x** only for a receiver written for Yaqiz 1.x; trackers from before the upgrade keep
**1.x**.

**What syncs back.** Yaqiz stores the ticket key and link. They appear in the finding's **Tickets** card and on the
**Tickets** tab, with **Status**, **Last synced** and **Sync error**. Every 30 minutes Yaqiz reads each ticket's status
from the tracker and shows it under **Status**; this is information only, a ticket closed in the tracker does not close
the finding. Webhook-type trackers cannot be asked and keep the status Yaqiz last set. When the tracker refuses a
change, for example a Jira workflow without the transition named in the tracker's options (`close_transition`,
default "Done"), **Sync error** says why and the ticket stays as it was.

![Ticketing, Mappings tab with two Jira mappings: the organization Retail to the project SEC and the asset Web shop to the project SHOP](images/05-downstream-mappings.png)

## ManageEngine ServiceDesk Plus

Yaqiz opens a ServiceDesk Plus request for a finding, on premises or in ServiceDesk Plus Cloud, and keeps the request
in step with the finding. *(New in 1.1.23)* ServiceDesk Plus can also bring in your asset inventory, as a connected
tool under **Intake › Connected tools** ([chapter 3](03-bringing-in-findings.md#connected-tools)); tickets still go
through **Respond › Ticketing**, as described here.

**Add the tracker**

1. On **Respond › Ticketing**, tab **Issue trackers**, click **Add tracker** and choose
   **ManageEngine ServiceDesk Plus** as the **Type**.
2. Enter a **Name** and the **URL**: the address of your ServiceDesk Plus server, for example
   `https://servicedesk.example.com:8080`, or the address of your ServiceDesk Plus Cloud portal (the field shows an
   example).
3. Enter the credentials. The key field is labeled
   **On premises: technician API key · Cloud: client secret, a space, the refresh token**.
   * **On premises**: leave **Username** empty and enter a technician's API key (in ServiceDesk Plus: Admin ›
     Technicians › Generate API key).
   * **ServiceDesk Plus Cloud**: use a Zoho self-client with the scope `SDPOnDemand.requests.ALL`. Enter its client ID
     in **Username**, and in the key field the client secret, a space, then the refresh token. In **Options (JSON)**,
     add `data_centre` with the Zoho data centre of your account: `us`, `eu`, `in`, `au`, `jp`, `ca`, `uk`, `sa` or
     `cn`, for example `{"data_centre": "eu"}`.
4. Optionally add more keys to **Options (JSON)**:
   * `close_state`: the status a request gets when its finding is closed (default `Closed`), and `closure_code`, a
     closure code to set with it.
   * `reopen_state`: the status a request gets when its finding is reopened (default `Open`).
   * `priority_mapping`: the name of the ServiceDesk Plus priority for each severity. Without it, Critical and High
     become High, Medium stays Medium, and Low and Info become Low. With it, list all five severities: a severity left
     out is sent without a priority.
5. Click **Add tracker**, then **Test connection** on its card. "Connection OK: Signed in to ServiceDesk Plus and read
   the request list." means that the credentials work.

**Map assets to a group**

On **Mappings**, click **Add mapping** as for any tracker ([above](#ticketing)). For ServiceDesk Plus,
the fields mean:

* **Project**: the ServiceDesk Plus group the requests go to.
* **Issue type**: the request type. The default, **Bug**, is not sent.
* **Component**: the category (optional).
* **Labels** are not sent to ServiceDesk Plus.

**What Yaqiz creates and keeps in sync**

* One request per finding, or one per bundle with **One ticket per bundle**. Its subject is the finding title (for a
  bundle, the bundle's name and its number of findings), its description holds the same details as any ticket, and the
  severity (for a bundle, the highest) sets its priority. The ticket key links to the request in
  ServiceDesk Plus.
* With **Close tickets when findings are fixed**, a finding that is closed, or marked false positive or out of
  scope, sets its request to the `close_state` status, with a resolution and closure comments saying that the finding
  is fixed, a false positive or out of scope (and the `closure_code`, if set). Reopening the finding sets the request
  to `reopen_state`.
* With **Push finding notes as comments**, public notes on the finding are added to the request as notes for the
  technicians; the requester does not see them.
* Every 30 minutes Yaqiz reads the status of each request and shows it under **Status** on the **Tickets** tab and in
  the finding's **Tickets** card. A request closed in ServiceDesk Plus does not close the finding.
* When ServiceDesk Plus refuses a change, **Sync error** shows its message and the request stays as it was.

## Slack, Teams and outbound webhooks

* **In playbooks**: **Send a Slack Message** and **Send a Microsoft Teams Message** post to the **Webhook URL** in the
  node. When that field is empty, they use **Slack incoming webhook URL** or **Teams webhook URL** from
  **Settings › System settings** (section **Notifications**). **Call a Webhook** posts JSON to any URL, with an
  optional **Bearer secret**.
* **A test message** *(new in 2.2.5)*: an administrator can send one to the addresses of the system settings, under
  **Settings › System status** ([Send a test
  message](../connectors/04-notifications.md#send-a-test-message-new-in-225)).
* **Platform events**, such as uploads, SLA breaches, accepted risks, controls *(new in 2.2.2)*, retest requests *(new
  in 2.1.0)* and new advisories ([Advisory alerts](#advisory-alerts)), are routed to Slack, Teams, email and outbound
  webhooks under **Settings › Notifications › Team alerts**. JSON receivers for those events are set up under **Settings
  › Notifications › Outbound webhooks**. See [chapter 7](07-administration.md#notifications).
* **SLA alerts** *(changed in 2.2.0)*, sent while **Notify on SLA breach** is on, come when 14, 7 and 1 days are left
  and once the due date has passed (before: three days before it and on the day after). For a finding with an owner team
  they go to the people of that team, subscribed or not, instead of to everyone who subscribed. The channels of **Team
  alerts** get all of them ([SLA alerts](../administration/03-slas-and-prioritization.md#sla-alerts)).

## Advisory alerts

The **Advisories** page ([chapter 4](04-working-with-findings.md#advisories)) lists new CVEs, exploited vulnerabilities
and vendor advisories as the advisory feeds deliver them. Its alerts are notification events, not playbook triggers: no
playbook starts on a new advisory. The three events are in the **Advisories** group of **Settings › Notifications › My
alerts** and **Team alerts**:

* **New exploited vulnerability (CISA KEV)**: a new entry in the CISA catalog of known exploited vulnerabilities.
* **New advisory matching the watchlist**: a new advisory names a term of the watchlist (and has at least the feed's
  minimum severity for watchlist alerts, when one is set).
* **New advisory affecting your findings**: a CVE of a new advisory is carried by an open finding.

Who receives them:

* Each person subscribes under **Settings › Notifications › My alerts**, as an in-app alert or by email. An alert about
  affected findings counts only the findings that person can see, and comes only when they can see at least one.
* **Settings › Notifications › Team alerts** sends the events to Slack, Teams, email and outbound webhooks; there,
  an alert about affected findings counts all findings. An outbound webhook receives the events as
  `advisory_exploited`, `advisory_watchlist` and `advisory_affects_findings`, in the `X-Yaqiz-Event` header and in the
  `event` field of the JSON.
* A feed's first successful poll fills the list without alerts, and more than 10 advisories for the same event in one
  poll arrive as one summary.

Administrators choose the feeds, keep the watchlist and set each feed's minimum severity for watchlist alerts under
**Settings › Risk & matching › Advisory feeds** ([chapter 7](07-administration.md#advisory-feeds)).

Next: [6. Dashboards and reports](06-dashboards-and-reports.md)
