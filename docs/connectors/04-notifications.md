# Notifications

[Documentation](../README.md) › [Connectors](README.md)

Notifications tell people and other systems what happened in Yaqiz: a scan was uploaded, an SLA was breached, an
accepted risk or a control waits for approval, a connector failed, a connector or an upload added assets, a new
exploited vulnerability was published. This page covers the channels (the alert bell, email, Slack, Microsoft Teams and
outbound webhooks), the address that Microsoft Teams needs *(changed in 2.2.5)*, the test message *(new in 2.2.5)*, **My
alerts** and **Team alerts** (called personal and system notifications before 2.0.0), the SLA alerts *(changed in
2.2.0)*, the alerts about controls *(new in 2.2.2)*, the **Asset added** notification *(new in 1.1.28)*, outbound
webhooks with their **Payload format** *(new in 2.0.0)* and the advisory alerts. Messages that playbooks send are
described in [Playbooks](../automation/01-triage-rules.md); tickets in [Issue trackers](03-issue-trackers.md).

## Channels

| Channel | Who receives it | Set up under |
|---|---|---|
| **In-app alert** | A user, in the alert bell | **Settings › Notifications › My alerts** |
| **Email** | A user, at the address in their profile | **Settings › Notifications › My alerts** |
| **Email** (system) | The recipients for system emails | **Settings › System settings**, **Notifications** |
| **Slack** | One Slack channel, by its incoming webhook | **Settings › System settings**, **Notifications** |
| **Teams** | One Microsoft Teams channel, by the address that Workflows in Teams makes for it *(changed in 2.2.5)* | **Settings › System settings**, **Notifications** |
| **Webhooks** | Your own systems, as JSON | **Settings › Notifications › Outbound webhooks** |

Which event goes to which system channel is chosen under **Settings › Notifications › Team alerts**.

## Set up the system channels

1. Go to **Settings › System settings**, section **Notifications**.
2. Turn on **Email** and enter the **Recipients for system emails** (comma separated, at most 50). Email also needs
   the mail server of the installation; send a test email under **Settings › System status**
   ([System status and audit log](../administration/06-system-status-and-audit.md)).
3. Turn on **Slack** and paste the **Slack incoming webhook URL**, and turn on **Microsoft Teams** and paste the
   **Teams webhook URL** ([where it comes from](#microsoft-teams-changed-in-225)). The URLs are secrets: only their start
   is shown after saving.
4. Turn on **Webhooks** to deliver events to outbound webhooks, and set the **Webhook timeout** (seconds).
5. Click **Save settings**, then route the events under **Settings › Notifications › Team alerts**.
6. *(New in 2.2.5)* Send a [test message](#send-a-test-message-new-in-225) to Slack or Teams.

This section can be changed by holders of "Manage team alerts" (`config.notifications`) even without the
other system settings. Slack, Teams and webhook servers on your internal network must be allowed under **Outbound
connections** ([System settings](../administration/07-system-settings.md)).

### Microsoft Teams *(changed in 2.2.5)*

Microsoft switched the old addresses for Teams (`….webhook.office.com`) off in May 2026. If Yaqiz still has such an
address, its messages do not arrive. **Settings › System settings** says so below the field **Teams webhook URL**, and
**Settings › System status** warns when messages go to such an address. To make a new address:

1. In Teams, open the menu of the channel, choose **Workflows** and then **Send webhook alerts to a channel**. Copy the
   address that Teams shows.
2. Paste it into **Teams webhook URL** and click **Save settings**. A playbook that has an old address of its own needs a
   new one as well ([Messages from playbooks](#messages-from-playbooks)).
3. Send a [test message](#send-a-test-message-new-in-225).

Good to know:

* Addresses with `logic.azure.com` that somebody made with Workflows in Teams ended as well, on 30 November 2025. Copy
  the new one from the flow. Addresses of Azure Logic Apps are not concerned. System status cannot tell the two apart,
  so send a test message.
* If your firewall or proxy allows only named servers, allow the one in the new address: it ends with
  `.api.powerplatform.com` (HTTPS).
* A message is a card with the text and the button **Open in Yaqiz**. If you built a flow of your own in Power Automate
  that reads `title` and `text` of the old form, it finds no text any more: change it to the new form, an Adaptive Card
  under `attachments`.
* Teams shows the text exactly as it is. Stars and links in Markdown are shown as you typed them, and empty lines and
  spaces at the start of a line are left out.

### Send a test message *(new in 2.2.5)*

**Settings › System status** has the card **Send a test message**, with a button for each stored address: **Send to
Slack** and **Send to Microsoft Teams**. Superusers and holders of **Edit system settings** can use it, up to 10 times
per hour together with the test emails. While Yaqiz is view only, the card is not shown.

![The card Send a test message with the buttons Send to Slack and Send to Microsoft Teams, and below them the answer:
Accepted: the receiver answered HTTP 202 Accepted. It passes the message on by itself, so look there whether it
arrived.](../images/system-status-test-message.png)

| The card says | What it means |
|---|---|
| Delivered: the receiver answered HTTP 200 OK. | The message has arrived, for example in Slack |
| Accepted: the receiver answered HTTP 202 Accepted. It passes the message on by itself, so look there whether it arrived. | Teams has taken the message. When the channel stays empty, the flow in Teams failed after that: look into its history in Power Automate |
| Not delivered: the receiver answered HTTP 404 Not Found; check the URL. | The address is wrong, or it has ended. The number and the hint differ with the reason |
| Connection timed out (*host*) | The server of Yaqiz does not reach the address: check the firewall and the proxy |

The check **Slack and Microsoft Teams** on the same page shows when the last message was refused, and when a channel is
switched on but nothing is sent ([System status](../administration/06-system-status-and-audit.md#system-status)).

## My alerts

**Settings › Notifications › My alerts** shows every event with two columns, **In-app alert** and **Email**. Tick what
you want, then click **Save**. Users without the **Settings** menu open the page at the address
`/settings/notifications`. Email needs an address in your profile and email turned on by an administrator.

You only hear about what you may see: an event about an asset reaches you only when you have access to that asset and
its findings. **Connector failure** and **Playbook run failed** reach only holders of the matching configuration
permission. New users start with in-app alerts for **Scan uploaded**, **SLA breached**, **Accepted risk
expiring/expired**, **Review requested**, **Retest requested** *(new in 2.1.0)*, **User mentioned**, **Accepted risk
requested**, **Connector failure**, **Playbook run failed** and **Report generated**. *(new in 1.1.28)* **Asset added**
is not among them: tick it yourself to hear about new assets ([Asset added](#asset-added-new-in-1128)).

When you are asked for something, you hear about it in the alert bell whatever you ticked: **Review requested** when you
are to review a finding, *(new in 2.1.0)* **Retest requested** when you are to check whether it is really fixed. *(New
in 2.2.2)* It is the same when somebody decides about a control you asked for
([Alerts about controls](#alerts-about-controls-new-in-222)). Tick **Email** to get it by email too.

## Team alerts

**Settings › Notifications › Team alerts** routes events for the whole installation to **Slack**, **Teams**, **Email**
and **Webhooks**. Chips at the top show which channels are enabled; a column marked "channel off" delivers nothing until
the channel is turned on in the system settings. Tick the events per channel and click **Save**. The page needs "Manage
team alerts". *(new in 1.1.28)* An **Asset added** column ticked before 1.1.28 starts sending with the upgrade, because
the event is sent now: check it ([Asset added](#asset-added-new-in-1128)).

*(new in 1.1.21)* While Yaqiz is view only for lack of a valid license, **My alerts** and **Team alerts** show the
events greyed out, without **Save**, and **Outbound webhooks** offers no **New webhook** and no row menu
([View only](../administration/05-license.md#view-only)).

## Events

The events are grouped as on the page:

* **Inventory & uploads**: Asset added (sent *(new in 1.1.28)*: see [below](#asset-added-new-in-1128)), Assessment
  added, Scan added, Scan uploaded, Scan uploaded with no findings, Assessment finished, Upcoming assessment.
* **Findings & SLAs**: Finding added, Finding closed, Finding reopened, SLA breached, SLA breach approaching. SLA
  notifications are sent only while **Notify on SLA breach** is on (**System settings**, section **SLA & grading**), in
  steps *(changed in 2.2.0)* ([below](#sla-alerts-changed-in-220)).
* **Accepted risks & reviews**: Accepted risk requested, Accepted risk approved, Accepted risk expiring/expired,
  Review requested, User mentioned. *(New in 2.2.2)* The three events about accepted risks also carry the alerts about
  controls ([below](#alerts-about-controls-new-in-222)).
* **Advisories**: New exploited vulnerability (CISA KEV), New advisory matching the watchlist, New advisory affecting
  your findings (see [Advisory alerts](#advisory-alerts)).
* **Automation & reports**: Retest requested *(new in 2.1.0)*, Connector failure, Playbook run failed, Report generated,
  Other. A failed background upload arrives as **Other**.

An email's subject starts with `[Yaqiz]`. A Slack message has the link **Open in Yaqiz**, and a Teams message the button
**Open in Yaqiz** *(changed in 2.2.5)*.

## SLA alerts *(changed in 2.2.0)*

While **Notify on SLA breach** is on (**Settings › System settings**, section **SLA & grading**), Yaqiz checks every
hour how long each open finding has until its SLA date, and announces it in steps:

* **SLA breach approaching**: 14 days, 7 days and 1 day before the date.
* **SLA breached**: when the date has passed.

Each step is announced once. When a check was missed, for example while the server was down, the next one catches up
with the latest step. When the date of a finding is moved to later, its steps start again. One message covers the
findings of one asset and one owner team: it names up to 20 of them, and its link opens the findings of the asset that
are past their date, or due soon.

Who receives it:

* **The owner team.** When a finding has an **Owner team**, the members who may see it get an in-app alert, whatever
  they ticked under **My alerts**; those who ticked **Email** get an email too. Nobody else gets it under **My alerts**.
* **Those who ticked it.** For a finding without an owner team, or whose team has no active member, the alert goes to
  everybody who ticked the event under **My alerts** and may see the finding.
* **Team alerts** send it to the channels ticked there, in both cases.

An asset with **Mute SLA breach alerts** sends neither of the two events. Before 2.2.0, the alerts came three days
before the date and on the day after it. The first check after an upgrade from such a version announces every open
finding that is past its date or due within 14 days, once. Other steps, at most ten, can be set through the API: the
setting is `sla_escalation_days` ([SLA alerts](../administration/03-slas-and-prioritization.md#sla-alerts)).

## Alerts about controls *(new in 2.2.2)*

A control lowers the risk of findings until an end date, after a second person has approved it
([Controls](../findings/09-controls.md)). The alerts about it use the events of accepted risks. Whoever ticked these
events gets them after the upgrade, and nothing has to be ticked again:

| Alert | When | Event | Who gets it |
|---|---|---|---|
| "Control requested: …" | Somebody asks for the approval of a control | **Accepted risk requested** | Those who ticked the event, and **Team alerts** |
| "Confirm control: …" *(new in 2.2.3)* | Approval in steps: the owner of the finding has to confirm it | **Accepted risk requested** | The owners who can confirm it. When none of them can, or after three days: the administrators (superusers) |
| "Approve control: …" *(new in 2.2.3)* | Approval in steps: it is up to the approvers now | **Accepted risk requested** | The people who can approve it. When nobody else is left for one of the approvers: the administrators |
| "Request changed: …" *(new in 2.2.3)* | Approval in steps: a request that you confirmed or approved has changed, so you decide again when it is your turn | **Accepted risk requested** | The people whose decision does not count any more |
| "Control approved: …" | An approver approved it. In steps: the last approval | **Accepted risk approved** | The person who asked, and **Team alerts** |
| "Control rejected: …" | An approver refused it, or the owner of the finding *(new in 2.2.3)* | **Accepted risk approved** | The person who asked |
| "Control ends soon: …" | Some days before its last day: 10 by default (**Notify before expiration** in the system settings) | **Accepted risk expiring/expired** | Those who ticked the event, and **Team alerts** |
| "Control ended: …" | Its last day has passed, or somebody ended it before | **Accepted risk expiring/expired** | Those who ticked the event, and **Team alerts** |
| "Control switched off: …" | Somebody switched it off while it lowered a risk | **Accepted risk expiring/expired** | Those who ticked the event, and **Team alerts** |
| "Control not approved: …" | A request reached its end date before everybody had approved it | **Accepted risk expiring/expired** | The person who asked |
| "Control deleted: …" | Somebody deleted the control while a request for it waited for approval | **Accepted risk expiring/expired** | The person who asked |
| "Check control: …" | A vulnerability it covers is now known to be exploited | **Accepted risk expiring/expired** | The people who asked for it, confirmed and approved it, and **Team alerts** |

* An alert goes only to people who may see the accepted risks of the asset.
* The person who asked, or approved, gets the alerts addressed to them in the alert bell whatever they ticked.
* *(New in 2.2.3)* "Confirm control: …", "Approve control: …" and "Request changed: …" come only when the system
  settings ask for an [approval in steps](../findings/09-controls.md#approval-in-steps-new-in-223). They go to the alert
  bell of these people, and to them by email if they ticked it, not to **Team alerts** or webhooks. Everybody gets it
  once for a request, and again when the request has changed. A new owner of the finding gets it within an hour. When
  more than three requests come to one person at once, for example after a change of the settings, they get one alert
  for all: "4 controls wait for your decision".
* An extension is a new request, so it sends "Control requested: …" again. Withdrawing a request sends no alert.

Outbound webhooks get these alerts under the names of the events of accepted risks. Two more fields say that it is about
a control: `control_use`, the id of the request in the API, and its `workflow_state` (`pending`, `active`, `expired` or
`revoked`). For a control that was switched off, `control` is the id of the control instead of both. A receiver that
works with the events of accepted risks should look for these fields:

```json
{"event": "risk_acceptance_requested", "title": "Control requested: WAF in front of Payment Gateway",
 "description": "It blocks the attack: CVE-2021-44228. Until 2027-03-25.",
 "url": "https://vm.example.com/risk-acceptances/controls/3", "asset": {"id": 2, "name": "Payment Gateway"},
 "control_use": 3, "workflow_state": "pending"}
```

## Asset added *(new in 1.1.28)*

**Asset added** tells you that a connector or an upload created assets. Before 1.1.28 the event could be ticked but
was never sent.

It is sent for the assets that are created by:

* a connector's discovery, when it maps new records to new assets, in a scheduled run too
  ([Scanner connectors](02-scanner-connectors.md#discover-map-and-sync));
* an upload: **Many assets** with **Create an asset for each one in organization**, or an upload **By name** that
  creates its asset, from the **Upload scan** page, a pipeline or the API
  ([One asset or many assets](../import/02-one-or-many-assets.md#unmatched-hosts-and-new-assets)).

How many notifications a run or an upload sends:

* **Up to 10 new assets**: one for each asset, for example "Asset added: pc-0101" with "pc-0101 was added to Retail by
  connector Endpoint Central (HQ)." (or "by a scan upload"). It links to the asset.
* **More than 10**: one per organization, for example "24 assets added to Retail". Its link opens those assets on
  **Assets › All**, filtered by the organization and **Added on or after (date or time)**.

Assets that a person creates are not announced: on the asset form, with a bulk change or an endpoint upload, or with
**Create asset** on a connector's page.

Who receives it:

* **My alerts**: only those who tick **Asset added** under **Settings › Notifications › My alerts**, and only about the
  assets they may see. A summary counts only those assets, and nobody gets a summary of assets they may not see. Nobody
  is subscribed by the upgrade, and new users are not subscribed by default.
* **Team alerts**: the channels ticked for **Asset added** under **Settings › Notifications › Team alerts**. A column
  ticked before 1.1.28 starts sending now ([Upgrade notes](../upgrade-notes.md#upgrading-to-1128)).
* **Outbound webhooks** receive the event as `asset_added`; a notification about one asset names it in `asset`.

## Outbound webhooks

1. Go to **Settings › Notifications › Outbound webhooks** and click **New webhook**.
2. Enter a **Name** and the **URL**, and optionally an **Auth header name** (for example `Authorization`) and an
   **Auth header value**. The value is write-only.
3. Keep the **Payload format** **2.0** unless the receiver was written for Yaqiz 1.x
   ([below](#payload-format-new-in-200)).
4. Save, then choose **Send test event** in the row menu. The result shows the receiver's HTTP status, never its
   answer.
5. Route events to **Webhooks** under **Settings › Notifications › Team alerts**.

Each event arrives as a JSON `POST` with the event key in the `X-Yaqiz-Event` header and in the `event` field:

```json
{"event": "scan_added", "title": "New Trivy scan on Web shop",
 "description": "3 new, 1 closed, 0 reopened, 12 unchanged.", "url": "https://vm.example.com/scans/42",
 "asset": {"id": 7, "name": "Web shop"}}
```

A webhook whose receiver does not answer, or answers with a server error, becomes **Temporarily inactive** and keeps
receiving events. When the errors go on for more than a day, it becomes **Inactive** and receives nothing. Fix the
receiver, then click **Activate** in the row menu.

### Payload format *(new in 2.0.0)*

Each outbound webhook has a **Payload format**, **2.0** or **1.x**: "Which event names it receives. Choose 1.x only for
a receiver written for Yaqiz 1.x." Webhooks that existed before the upgrade keep **1.x**; new ones start with **2.0**.
Four events have new names in the 2.0 format, in the `X-Yaqiz-Event` header and in the `event` field:

| 1.x | 2.0 |
|---|---|
| `engagement_added` | `assessment_added` |
| `test_added` | `scan_created` |
| `close_engagement` | `assessment_closed` |
| `upcoming_engagement` | `assessment_upcoming` |

The other events, such as `scan_added`, `asset_added`, `retest_requested` *(new in 2.1.0)* and the advisory events, have
the same name in both formats. Change the receiver to read the 2.0 names, then switch the webhook to **2.0**. The
**Generic webhook** issue tracker has its own **Payload format**
([Issue trackers](03-issue-trackers.md#supported-trackers)).

## Advisory alerts

The advisory feeds bring new CVEs, exploited vulnerabilities and vendor advisories to **Respond › Advisories**
([Advisories](../findings/08-advisories.md)). Three notification events report them:

* **New exploited vulnerability (CISA KEV)**: a new entry in the CISA catalog of known exploited vulnerabilities.
* **New advisory matching the watchlist**: a new advisory names a term of the watchlist (and has at least the feed's
  minimum severity for watchlist alerts, when one is set).
* **New advisory affecting your findings**: a CVE of a new advisory is carried by an open finding.

Everyone who subscribes receives the first two. The third reaches a person only when they can see at least one affected
finding, and counts only those; the system channels get the total counts. Webhooks receive the events as
`advisory_exploited`, `advisory_watchlist` and `advisory_affects_findings`. A feed's first successful poll fills the
list without alerts, and more than 10 advisories for one event in one poll arrive as one summary. Administrators choose
the feeds and keep the watchlist under **Settings › Risk & matching › Advisory feeds**. Advisory alerts are not playbook
triggers: no playbook starts on a new advisory.

## Messages from playbooks

Playbooks send their own messages with the nodes **Send a Slack Message**, **Send a Microsoft Teams Message**,
**Send an Email**, **Call a Webhook** and **Raise an In-App Alert**. Slack and Teams nodes with an empty **Webhook
URL** use the URLs of the system settings. *(Changed in 2.2.5)* When a Teams node has an old address of its own, it needs
a new one too ([Microsoft Teams](#microsoft-teams-changed-in-225)). Write its **Message** as plain text. What a playbook
sent is listed under **Respond › Playbooks › Outbox** ([Playbooks](../automation/01-triage-rules.md#outbox)).

## Related

* [Issue trackers](03-issue-trackers.md)
* [Controls](../findings/09-controls.md)
* [Playbooks](../automation/01-triage-rules.md)
* [System settings](../administration/07-system-settings.md)
* [System status](../administration/06-system-status-and-audit.md)
* [Troubleshooting messages and email](../support/05-troubleshooting.md#connectors-tickets-email-and-advisories)
