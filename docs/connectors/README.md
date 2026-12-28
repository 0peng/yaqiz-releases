# Connectors

[Documentation](../README.md)

Connectors link Yaqiz with the tools around it. Connected tools pull findings from scanners, cloud tools and the
report files your pipelines write, and *(new in 1.1.23)* assets from your asset inventory, on a schedule; ticketing
opens tickets for findings in Jira, ServiceDesk Plus and other trackers and keeps them in step; notifications reach
people in the alert bell, by email, in Slack and Teams, and other systems through outbound webhooks. Written for Yaqiz
2.2.6; what each release added is marked with its version, such as *(new in 1.1.23)*. 1.1.27, 2.0.2 to 2.0.4, 2.2.1 and
2.2.6 change nothing in this section.

New in 2.2.5: messages to Microsoft Teams need a new address, because Microsoft switched the old ones off in May 2026
([Microsoft Teams](04-notifications.md#microsoft-teams-changed-in-225)). **Settings › System status** says when messages
to Slack or Teams do not arrive, and sends a [test message](04-notifications.md#send-a-test-message-new-in-225).
**Qualys VMDR** can be read with version 6.0 of the Qualys interface. Change Qualys connectors with version 2.0 now, and
those with 5.0 before August 2027 ([API connectors](../tools/02-api-connectors.md#qualys-vmdr)). Certificates in
`deploy/ca/` can also have the binary format of Windows, and System status names those that a later version of Yaqiz will
refuse ([Certificates of your own
authorities](../support/05-troubleshooting.md#certificates-of-your-own-authorities-new-in-225)).

New in 2.2.3: when a control is approved in steps, the people who have to decide get an alert in the bell: "Confirm
control: …" or "Approve control: …" ([Alerts about controls](04-notifications.md#alerts-about-controls-new-in-222)).

New in 2.2.2: the events of accepted risks also carry the alerts about controls, for example "Control requested: …" and
"Control ends soon: …", and a webhook can tell them apart
([Alerts about controls](04-notifications.md#alerts-about-controls-new-in-222)). A new ticket of a finding with a
control gives both risks, "Medium (Urgent without the control)"
([What a ticket holds](03-issue-trackers.md#what-a-ticket-holds)).

New in 2.2.0: most connectors send a request again when the tool does not answer or is busy for a moment, so a sync no
longer fails over a short interruption ([What a sync does](02-scanner-connectors.md#what-a-sync-does)). The SLA
notifications come in steps, 14 days, 7 days and 1 day before the SLA date and once it has passed, and go to the
finding's owner team when it has one ([SLA alerts](04-notifications.md#sla-alerts-changed-in-220)).

New in 2.1.0: the notification **Retest requested** tells people that they are asked to retest a finding
([Events](04-notifications.md#events)). When a collected report says itself that a finding is fixed, a false positive or
not open, the sync closes it ([Updating a
scan](../import/05-reimport.md#when-the-report-says-what-is-fixed-new-in-210)).

New in 2.0.0: the upstream connectors are **Connected tools** (**Intake › Connected tools**), the downstream page is
**Ticketing** (**Respond › Ticketing**), and **Settings › Notifications** has **My alerts**, **Team alerts** and
**Outbound webhooks** (were **Personal**, **System** and **Webhooks**). A record that the tool no longer lists is
**Missing in the tool** ([Records](01-introduction.md#records)). Outbound webhooks and generic-webhook trackers have a
**Payload format**: those made before the upgrade keep **1.x**, new ones send the 2.0 event names, such as
`assessment_added` ([Payload format](04-notifications.md#payload-format-new-in-200)). The permission
`config.connectors` is called "Manage connected tools and ticketing", and `config.notifications` "Manage team alerts".

New in 1.1.30: **Notify on SLA breach**, which the SLA notifications need, is in the section **SLA & grading** of
**Settings › System settings** again, as before 1.1.29 ([Events](04-notifications.md#events)).

New in 1.1.29: the pages use Yaqiz's own words. The engagement "Connector - *name*" of a connector is now an assessment,
and each record has a scan instead of a test; an issue tracker offers **Close tickets when findings are fixed** and
**One ticket per bundle** ([Issue trackers](03-issue-trackers.md)); and the notification events read **Assessment
added**, **Scan added**, **Scan uploaded**, **Scan uploaded with no findings**, **Assessment finished** and **Upcoming
assessment** ([Notifications](04-notifications.md)). Connector settings and the API do not change.

New in 1.1.28: an asset that a connector creates gets its owners from the default owner rules before its findings are
routed ([Default owners](../administration/11-default-owners.md)), and new findings go to an owner only when that owner
can see them ([Vulnerability routing](../administration/10-vulnerability-routing.md)). A discovery that creates assets
sends **Asset added** notifications ([Asset added](04-notifications.md#asset-added-new-in-1128)). **ManageEngine
Endpoint Central** can make the computer's owner the asset's **Business owner**
([Owner from Endpoint Central](02-scanner-connectors.md#owner-from-endpoint-central-new-in-1128)); ServiceDesk Plus has
no such option. The summary of a run says how many assets it created and how many of them have no owner, how many
records are left to map and how many owner values could not be applied, and "N created" now reads "N findings created"
([State and failures](02-scanner-connectors.md#state-and-failures)). Findings of code and dependency scanners are filed
as **Application** ([Categories](../findings/01-introduction.md#categories)).

New in 1.1.24: vulnerability routing, on by default, gives the new findings of every sync an owner by their category,
as for any upload ([Vulnerability routing](../administration/10-vulnerability-routing.md#when-routing-runs)).

New in 1.1.21: people see only the buttons they may use. Without "Manage upstream and downstream connectors" (now
"Manage connected tools and ticketing"), **Connect › Downstream** (now **Respond › Ticketing**) says that you can only
view it, and offers no **Test connection**. While Yaqiz is view only for lack of a valid license, the connector pages
say so and offer no buttons to add, change, test, discover or sync, the notification settings are shown without a way to
change them, and the issue trackers' run every 30 minutes waits, like the scheduled syncs
([View only](../administration/05-license.md#view-only)).

New in 1.1.19: a **Shared folder** connector refuses a file pattern outside the imports folder when you save it, not
only when it runs.

New in 1.1.23: **Test connection** in the form of every upstream connector, before you save, and on its page: it signs
in and says what the connector would find, or exactly what failed. **ManageEngine ServiceDesk Plus** and **ManageEngine
Endpoint Central** bring in your asset inventory. A discovery finds existing assets by name in any letter case, serial
number and short host name, so connectors no longer create duplicate assets; when the license's asset limit is
reached, the remaining records stay **New**.

New in 1.1.15: Microsoft Defender for Endpoint and CrowdStrike Falcon Spotlight create each device as an **Endpoint**
(workstations, laptops, macOS) or a **Server** (Windows Server, Linux, CrowdStrike Server or Domain Controller) and give
its **Last seen**; devices mapped before get their type at the next sync, and a type already set is never changed.

New in 1.1.14: host records of connectors such as Qualys VMDR, CrowdStrike or Defender for Endpoint are mapped to the
server with their IP address, and a sync sends each finding of a server on to the application it was found on; issue
tracker forms say what each tracker uses, and GitHub issues that Yaqiz closes get a close reason.

| Page | What it covers |
|---|---|
| [Introduction to connectors](01-introduction.md) | Connected tools and ticketing, how a sync works and finds existing assets *(new in 1.1.23)*, records, who can set them up, network |
| [Scanner connectors](02-scanner-connectors.md) | **Intake › Connected tools**: API connectors, **Test connection** and asset inventory connectors *(new in 1.1.23)*, the business owner from Endpoint Central *(new in 1.1.28)*, report files, mapping records, the license's asset limit *(new in 1.1.23)*, schedules, what a sync does, short interruptions *(new in 2.2.0)*, run summaries |
| [Issue trackers](03-issue-trackers.md) | **Respond › Ticketing**: trackers, mappings, push modes, tickets, the risk of a finding with a control *(new in 2.2.2)*, the **Payload format** of a generic webhook *(new in 2.0.0)* |
| [Notifications](04-notifications.md) | Slack, Teams with its new addresses *(changed in 2.2.5)*, a test message *(new in 2.2.5)*, email, outbound webhooks and their **Payload format** *(new in 2.0.0)*, my alerts and team alerts, SLA alerts in steps *(changed in 2.2.0)*, alerts about controls *(new in 2.2.2)*, **Asset added** *(new in 1.1.28)*, advisory alerts |

## Related sections

* [Supported Tools](../tools/README.md): every API connector with the settings it needs, and every report format.
* [Upload data](../import/README.md): how uploads and scan updates treat findings, which connectors use too.
* [Automation & API](../automation/README.md): playbooks that open tickets and send messages.
* [Administration](../administration/README.md): outbound connections, optional features and permissions.
