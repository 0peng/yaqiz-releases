# Notifications

[Documentation](../README.md) › [Connectors](README.md)

Notifications tell people and other systems what happened in Yaqiz: a scan was uploaded, an SLA was breached, a risk
acceptance waits for approval, a connector failed, a connector or an upload added assets, a new exploited vulnerability
was published. This page covers the channels (the alert bell, email, Slack, Microsoft Teams and webhooks), the
personal and system notification settings, the **Asset added** notification *(new in 1.1.28)*, notification webhooks
and the advisory alerts. Messages that triage rules send are described in
[Triage rules](../automation/01-triage-rules.md); tickets in [Issue trackers](03-issue-trackers.md).

## Channels

| Channel | Who receives it | Set up under |
|---|---|---|
| **In-app alert** | A user, in the alert bell | **Settings › Notifications › Personal** |
| **Email** | A user, at the address in their profile | **Settings › Notifications › Personal** |
| **Email** (system) | The recipients for system emails | **Settings › System settings**, **Notifications** |
| **Slack** | One Slack channel, by its incoming webhook | **Settings › System settings**, **Notifications** |
| **Teams** | One Microsoft Teams channel, by its webhook | **Settings › System settings**, **Notifications** |
| **Webhooks** | Your own systems, as JSON | **Settings › Notifications › Webhooks** |

Which event goes to which system channel is chosen under **Settings › Notifications › System**.

## Set up the system channels

1. Go to **Settings › System settings**, section **Notifications**.
2. Turn on **Email** and enter the **Recipients for system emails** (comma separated, at most 50). Email also needs
   the mail server of the installation; send a test email under **Settings › System status**
   ([System status and audit log](../administration/06-system-status-and-audit.md)).
3. Turn on **Slack** and paste the **Slack incoming webhook URL**, and turn on **Microsoft Teams** and paste the
   **Teams webhook URL**. The URLs are secrets: only their start is shown after saving.
4. Turn on **Webhooks** to deliver events to notification webhooks, and set the **Webhook timeout** (seconds).
5. Click **Save settings**, then route the events under **Settings › Notifications › System**.

This section can be changed by holders of "Manage system notifications" (`config.notifications`) even without the
other system settings. Slack, Teams and webhook servers on your internal network must be allowed under **Outbound
connections** ([System settings](../administration/07-system-settings.md)).

## Personal notifications

**Settings › Notifications › Personal** (**My notifications**) shows every event with two columns, **In-app alert**
and **Email**. Tick what you want, then click **Save**. Users without the **Settings** menu open the page with
**Search** (Ctrl K), entry **Notifications › Personal**. Email needs an address in your profile and email turned on by
an administrator.

You only hear about what you may see: an event about an asset reaches you only when you have access to that asset and
its findings. **Connector failure** and **Rule run failed** reach only holders of the matching configuration
permission. New users start with in-app alerts for **Scan uploaded**, **SLA breached**, **Risk acceptance
expiring/expired**, **Review requested**, **User mentioned**, **Risk acceptance requested**, **Connector failure**,
**Rule run failed** and **Report generated**. *(new in 1.1.28)* **Asset added** is not among them: tick it yourself
to hear about new assets ([Asset added](#asset-added-new-in-1128)).

## System notifications

**Settings › Notifications › System** routes events for the whole installation to **Slack**, **Teams**, **Email** and
**Webhooks**. Chips at the top show which channels are enabled; a column marked "channel off" delivers nothing until
the channel is turned on in the system settings. Tick the events per channel and click **Save**. The page needs
"Manage system notifications". *(new in 1.1.28)* An **Asset added** column ticked before 1.1.28 starts sending with the
upgrade, because the event is sent now: check it ([Asset added](#asset-added-new-in-1128)).

*(new in 1.1.21)* While Yaqiz is view only for lack of a valid license, **Personal** and **System** show the events
greyed out, without **Save**, and **Webhooks** offers no **New webhook** and no row menu
([View only](../administration/05-license.md#view-only)).

## Events

The events are grouped as on the page:

* **Inventory & uploads**: Asset added (sent *(new in 1.1.28)*: see [below](#asset-added-new-in-1128)), Assessment
  added, Scan added, Scan uploaded, Scan uploaded with no findings, Assessment finished, Upcoming assessment.
* **Findings & SLAs**: Finding added, Finding closed, Finding reopened, SLA breached, SLA breach approaching. SLA
  notifications are sent only while **Notify on SLA breach** is on (**System settings**, section **SLA & grading**).
* **Risk acceptance & reviews**: Risk acceptance requested, Risk acceptance approved, Risk acceptance
  expiring/expired, Review requested, User mentioned.
* **Advisories**: New exploited vulnerability (CISA KEV), New advisory matching the watchlist, New advisory affecting
  your findings (see [Advisory alerts](#advisory-alerts)).
* **Automation & reports**: Connector failure, Rule run failed, Report generated, Other. A failed background upload
  arrives as **Other**.

An email's subject starts with `[Yaqiz]`; Slack and Teams messages carry an **Open in Yaqiz** link.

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

Assets that a person creates are not announced: on the asset form, with a change plan or an endpoint upload, or with
**Create asset** on a connector's page.

Who receives it:

* **Personal**: only those who tick **Asset added** under **Settings › Notifications › Personal**, and only about the
  assets they may see. A summary counts only those assets, and nobody gets a summary of assets they may not see. Nobody
  is subscribed by the upgrade, and new users are not subscribed by default.
* **System**: the channels ticked for **Asset added** under **Settings › Notifications › System**. A column ticked
  before 1.1.28 starts sending now ([Upgrade notes](../upgrade-notes.md#upgrading-to-1128)).
* **Webhooks** receive the event as `asset_added`; a notification about one asset names it in `asset`.

## Notification webhooks

1. Go to **Settings › Notifications › Webhooks** and click **New webhook**.
2. Enter a **Name** and the **URL**, and optionally an **Auth header name** (for example `Authorization`) and an
   **Auth header value**. The value is write-only.
3. Save, then choose **Send test event** in the row menu. The result shows the receiver's HTTP status, never its
   answer.
4. Route events to **Webhooks** under **Settings › Notifications › System**.

Each event arrives as a JSON `POST` with the event key in the `X-Yaqiz-Event` header and in the `event` field:

```json
{"event": "scan_added", "title": "New Trivy scan on Web shop",
 "description": "3 new, 1 closed, 0 reopened, 12 unchanged.", "url": "https://vm.example.com/scans/42",
 "asset": {"id": 7, "name": "Web shop"}}
```

A webhook whose receiver does not answer, or answers with a server error, becomes **Temporarily inactive** and keeps
receiving events. When the errors go on for more than a day, it becomes **Inactive** and receives nothing. Fix the
receiver, then click **Activate** in the row menu.

## Advisory alerts

The advisory feeds bring new CVEs, exploited vulnerabilities and vendor advisories to **Act › Advisories**
([Advisories](../findings/08-advisories.md)). Three notification events report them:

* **New exploited vulnerability (CISA KEV)**: a new entry in the CISA catalog of known exploited vulnerabilities.
* **New advisory matching the watchlist**: a new advisory names a term of the watchlist (and has at least the feed's
  minimum severity for watchlist alerts, when one is set).
* **New advisory affecting your findings**: a CVE of a new advisory is carried by an open finding.

Everyone who subscribes receives the first two. The third reaches a person only when they can see at least one
affected finding, and counts only those; the system channels get the total counts. Webhooks receive the events as
`advisory_exploited`, `advisory_watchlist` and `advisory_affects_findings`. A feed's first successful poll fills the
list without alerts, and more than 10 advisories for one event in one poll arrive as one summary. Administrators choose
the feeds and keep the watchlist under **Settings › Risk & matching › Advisory feeds**. Advisory alerts are not rule
triggers: no triage rule starts on a new advisory.

## Messages from triage rules

Triage rules send their own messages with the nodes **Send a Slack Message**, **Send a Microsoft Teams Message**,
**Send an Email**, **Call a Webhook** and **Raise an In-App Alert**. Slack and Teams nodes with an empty **Webhook
URL** use the URLs of the system settings. What a rule sent is listed under **Act › Triage engine › Deliveries**
([Triage rules](../automation/01-triage-rules.md)).

## Related

* [Issue trackers](03-issue-trackers.md)
* [Triage rules](../automation/01-triage-rules.md)
* [System settings](../administration/07-system-settings.md)
* [Troubleshooting email](../support/05-troubleshooting.md#connectors-tickets-email-and-advisories)
