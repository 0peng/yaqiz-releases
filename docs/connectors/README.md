# Connectors

[Documentation](../README.md)

Connectors link Yaqiz with the tools around it. Upstream connectors pull findings from scanners, cloud tools and the
report files your pipelines write, and *(new in 1.1.23)* assets from your asset inventory, on a schedule; downstream
connectors open tickets for findings in Jira, ServiceDesk Plus and other trackers and keep them in step; notifications
reach people in the alert bell, by email, in Slack and Teams, and other systems through webhooks. Written for Yaqiz
1.1.30; 1.1.28 also contains the changes of 1.1.27. What each release added is marked with its version, such as *(new
in 1.1.23)*. 1.1.27 changes nothing in this section.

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

New in 1.1.21: people see only the buttons they may use. Without "Manage upstream and downstream connectors",
**Connect › Downstream** says that you can only view it, and offers no **Test connection**. While Yaqiz is view only
for lack of a valid license, the connector pages say so and offer no buttons to add, change, test, discover or sync,
the notification settings are shown without a way to change them, and the issue trackers' run every 30 minutes waits,
like the scheduled syncs ([View only](../administration/05-license.md#view-only)).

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
| [Introduction to connectors](01-introduction.md) | Upstream and downstream, how a sync works and finds existing assets *(new in 1.1.23)*, records, who can set them up, network |
| [Scanner connectors](02-scanner-connectors.md) | **Connect › Upstream**: API connectors, **Test connection** and asset inventory connectors *(new in 1.1.23)*, the business owner from Endpoint Central *(new in 1.1.28)*, report files, mapping records, the license's asset limit *(new in 1.1.23)*, schedules, what a sync does, run summaries |
| [Issue trackers](03-issue-trackers.md) | **Connect › Downstream**: trackers, mappings, push modes, tickets |
| [Notifications](04-notifications.md) | Slack, Teams, email, webhooks, notification settings, **Asset added** *(new in 1.1.28)*, advisory alerts |

## Related sections

* [Supported Tools](../tools/README.md): every API connector with the settings it needs, and every report format.
* [Upload data](../import/README.md): how uploads and scan updates treat findings, which connectors use too.
* [Automation & API](../automation/README.md): triage rules that open tickets and send messages.
* [Administration](../administration/README.md): outbound connections, feature flags and permissions.
