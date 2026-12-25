# Issue trackers

[Documentation](../README.md) › [Connectors](README.md)

Issue trackers are the ticketing side of connectors: Yaqiz opens a ticket for a finding in the tracker your engineers
use and keeps the ticket in step with the finding. This page covers **Respond › Ticketing** (called **Connect ›
Downstream** before 2.0.0): the supported trackers, mappings from assets to projects, push modes, how tickets are closed
and reopened, and ManageEngine ServiceDesk Plus in detail. For connectors in general, see
[Introduction to connectors](01-introduction.md). To open tickets from a playbook, see
[Playbooks](../automation/01-triage-rules.md).

## The Ticketing page

**Respond › Ticketing** has three tabs: **Issue trackers** (the connections), **Mappings** (which assets go to which
project) and **Tickets** (every ticket Yaqiz created). Everyone can view the page. Adding and changing trackers and
mappings needs "Manage connected tools and ticketing" (`config.connectors`). A tracker on your internal network
must be allowed under **Settings › System settings › Outbound connections**
([System settings](../administration/07-system-settings.md)).

*(new in 1.1.21)* Without that permission, the page says "You can view this configuration, but changing it requires
`config.connectors` permission.", and **Add tracker**, **Add mapping**, **Test connection** and the menus to edit and
delete are not shown. While Yaqiz is view only for lack of a valid license, nobody sees them, and the run every 30
minutes that creates the tickets of **Automatic for all matching findings** mappings and reads the status of tickets
waits until a license is installed ([View only](../administration/05-license.md#view-only)).

## Supported trackers

| Type | Sign-in | Project in a mapping |
|---|---|---|
| Jira | **Username**: the account email; secret: an API token | Project key, e.g. `SEC` |
| GitHub Issues | Personal access token | `owner/repository` |
| GitLab Issues | Access token | Project ID or `group/project` |
| Azure DevOps Boards | Personal access token | Project name |
| ManageEngine ServiceDesk Plus | Technician API key, or a Zoho client for the cloud | The group the requests go to |
| ServiceNow, Linear | Secret, sent as a bearer token | Any value your receiver understands |
| Generic webhook | Shared secret (optional), sent as a bearer token | Any routing key |

**ServiceNow**, **Linear** and **Generic webhook** receive JSON events at the URL you enter: `ticket.create` (with the
finding's ID, title, severity, asset, description and link, and the mapping's project), `ticket.close`,
`ticket.reopen` and `ticket.comment`. Point the URL at a receiver that creates and updates the ticket. If the receiver
answers `ticket.create` with JSON that has a `key` (and a `url`), Yaqiz stores them; otherwise the ticket is called
`YQ-` and the finding's number. The secret, when you enter one, is sent as `Authorization: Bearer`. Yaqiz does not read
the ticket's status back from these trackers. For ServiceNow, a Scripted REST API (or a small service) receives the
events and creates the incident; Yaqiz does not call ServiceNow's Table API. For Linear, a small service creates the
issue; Yaqiz does not call Linear's API. *(Since 1.1.14 the form says so, and these types take no options.)*

*(new in 2.0.0)* A **Generic webhook** tracker has a **Payload format**, **2.0** or **1.x**: "Which names the payload
uses. Choose 1.x only for a receiver written for Yaqiz 1.x." In the 2.0 format the `ticket.create` of a bundle ticket
holds the bundle under `bundle`; in 1.x under `finding_group`. Trackers that existed before the upgrade keep **1.x**;
new ones start with **2.0**. Switch to **2.0** once the receiver reads `bundle`
([Payload format](04-notifications.md#payload-format-new-in-200)). *(Changed in 2.0.1)* The **Payload format** is shown
for every tracker that posts a Yaqiz payload — **ServiceNow** and **Linear** as well as **Generic webhook**.

## Add a tracker

1. On **Issue trackers**, click **Add tracker** and choose the **Type**.
2. Enter a **Name** and the **URL**, for example `https://jira.example.com`.
3. Enter the **Username** and the secret the form asks for. Secrets are write-only: they are never shown again.
4. Optionally fill in **Options (JSON)** (see below) and, for a tracker that posts a Yaqiz payload (a **Generic
   webhook**, **ServiceNow** or **Linear**), the **Payload format**, then click **Add tracker**.
5. Click **Test connection** on the tracker's card. "Connection OK" means that Yaqiz reached the tracker and, for
   Jira, GitHub, GitLab and ServiceDesk Plus, signed in with the credentials.

| Type | Options (JSON) |
|---|---|
| Jira | `close_transition` (default "Done"), `reopen_transition` (default "To Do"), `priority_mapping` |
| GitHub Issues | `close_state_reason`: `completed` (the default) or `not_planned`, the reason GitHub shows on the issues Yaqiz closes *(new in 1.1.14)* |
| Azure DevOps Boards | `close_state` (default "Done"), `reopen_state` (default "New") |
| ServiceDesk Plus | `close_state`, `reopen_state`, `closure_code`, `priority_mapping`, `data_centre` |

GitLab Issues, ServiceNow, Linear and Generic webhook take no options. An option name that Yaqiz does not know is
refused when the tracker is saved ("Unknown options: …"). *(Since 1.1.14:)* that includes the ServiceNow option `table`,
which was never used; a tracker saved earlier with it keeps working. For GitHub, GitLab and Azure DevOps the form shows
**Username** as **Not used**.

Jira's `priority_mapping` names the Jira priority of each severity. Without it, Critical becomes Highest, High High,
Medium Medium, Low Low and Info Lowest.

## Map assets to a project

1. On **Mappings**, click **Add mapping** and choose the **Issue tracker**.
2. Under **Applies to**, choose **One asset** or **Every asset of an organization**, and pick it. An asset mapping
   takes precedence over its organization's mapping.
3. Enter the **Project**, the **Issue type** (default **Bug**), an optional **Component** and **Labels**, and the
   **Minimum severity** (default **Low**). Lower severities are never pushed.
4. Choose the **Push mode** and the options below, then click **Add mapping**.

| Setting | What it does |
|---|---|
| **Push mode: Manual** | Tickets only when someone or something asks for one (see below). |
| **Push mode: Automatic for new findings** | Also every new finding of an upload or sync at or above the minimum. |
| **Push mode: Automatic for all matching findings** | Also every open finding in scope, at most 200 per run. |
| **Push finding notes as comments** | Public notes are added to the ticket; private notes are not. |
| **Close tickets when findings are fixed** | Closing a finding closes its ticket; reopening it reopens it. |
| **One ticket per bundle** | The findings of a bundle share one ticket. While **Bundles** is turned off under **Settings › System settings**, the bundles made before keep their ticket, and findings uploaded meanwhile belong to no bundle and get tickets of their own. |

With **Automatic for all matching findings**, Yaqiz creates tickets when you save the mapping and then every 30
minutes, highest priority first, until every open finding in scope has one.

Tickets are also created, whatever the push mode, by:

* **Push to issue tracker** in a finding's action menu, or the bulk action of the same name on the findings list;
* the **Create a Ticket** node of a playbook ([Playbooks](../automation/01-triage-rules.md));
* an upload through the API with `push_to_tracker=true`, for the new findings at or above the minimum severity.

![Ticketing, Mappings tab with two Jira mappings: the organization Retail to the project SEC and the
asset Web shop to the project SHOP](../user-guide/images/05-downstream-mappings.png)

## What a ticket holds

A ticket has the finding's title, severity, risk, priority, asset, vulnerability IDs, CWE, location, description,
how to fix and a link back to Yaqiz. Jira and GitLab tickets get the label `yaqiz` besides the mapping's labels; GitHub
issues get a `severity:` label such as `severity:high`. A ticket for a bundle lists the bundle's findings (up
to 100), and its severity is the highest of the bundle. Automatic pushes skip duplicates and closed findings.

*(New in 2.2.2)* While a control lowers the risk of a finding, a new ticket gives both levels, for example "Medium
(Urgent without the control)" ([Controls](../findings/09-controls.md)). A bundle's ticket names no risk. The text of a
ticket that exists already does not change when a control starts or ends. Controls do not decide which findings get a
ticket: the **Minimum severity** of the mapping does, and a control does not change the severity.

## Closing and reopening tickets

With **Close tickets when findings are fixed**, a finding that is closed, marked false positive or marked out of
scope closes its ticket, and a reopened finding reopens it. This follows every change: the finding page, a retest that
passed *(new in 2.1.0)*, bulk actions, playbooks and scan updates. The ticket of an **Inactive** finding stays open. A
bundle ticket closes when every finding of the bundle is closed.

Every 30 minutes Yaqiz reads the status of each ticket from its tracker and shows it under **Status**. This is for
information only: a ticket closed in the tracker does not close the finding. Webhook-type trackers (ServiceNow,
Linear, Generic webhook) cannot be asked and keep the status Yaqiz last set. When the tracker refuses a change, for
example a Jira workflow without the transition named in `close_transition`, **Sync error** says why and the ticket
stays as it was.

The **Tickets** tab lists every ticket with its **Tracker**, **Finding**, **Status**, **Created**, **Last synced** and
**Sync error**; filter it by tracker or by status. A finding's **Tickets** card shows its tickets too. Deleting a
mapping keeps the existing ticket links; deleting a tracker removes its mappings and links but never the tickets in the
tracker itself.

## ManageEngine ServiceDesk Plus

Yaqiz opens a ServiceDesk Plus request for each finding, on premises or in ServiceDesk Plus Cloud. *(new in 1.1.23)* To
bring the computers and servers of its asset inventory into Yaqiz, add the ServiceDesk Plus connector under **Intake ›
Connected tools** ([Asset inventory connectors](02-scanner-connectors.md#asset-inventory-connectors-new-in-1123)).

* **URL**: the address of your server, for example `https://servicedesk.example.com:8080`, or of your cloud portal.
* **On premises**: leave **Username** empty and enter a technician's API key (in ServiceDesk Plus: Admin ›
  Technicians › Generate API key).
* **Cloud**: use a Zoho self-client with the scope `SDPOnDemand.requests.ALL`. Enter its client ID in **Username** and,
  in the key field, the client secret, a space, then the refresh token. Add your Zoho data centre to the options, for
  example `{"data_centre": "eu"}` (us, eu, in, au, jp, ca, uk, sa or cn).
* **Options**: `close_state` (default "Closed") and `closure_code` for a closed finding, `reopen_state` (default
  "Open"), and `priority_mapping` with the priority of each of the five severities. Without it, Critical and High
  become High, Medium stays Medium, Low and Info become Low.
* **In a mapping**, **Project** is the ServiceDesk Plus group, **Issue type** the request type (the default "Bug" is
  not sent), **Component** the category. Labels are not sent.

A closed finding sets its request to the `close_state` status with a resolution and closure comments saying whether
the finding was fixed, a false positive or out of scope. Public notes become notes for the technicians; the requester
does not see them. **Test connection** answers "Signed in to ServiceDesk Plus and read the request list." when the
credentials work.

## Related

* [Introduction to connectors](01-introduction.md)
* [Playbooks](../automation/01-triage-rules.md)
* [Finding statuses and triage](../findings/02-statuses.md)
* [Controls](../findings/09-controls.md)
* [Troubleshooting tickets](../support/05-troubleshooting.md#connectors-tickets-email-and-advisories)
