# Connectors

[Documentation](../README.md)

Connectors link Yaqiz with the tools around it. Upstream connectors pull findings from scanners, cloud tools and the
report files your pipelines write, on a schedule; downstream connectors open tickets for findings in Jira, ServiceDesk
Plus and other trackers and keep them in step; notifications reach people in the alert bell, by email, in Slack and
Teams, and other systems through webhooks. Written for Yaqiz 1.1.16, which changes nothing in this section; what is
new in 1.1.15 is marked *(new in 1.1.15)*.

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
| [Introduction to connectors](01-introduction.md) | Upstream and downstream, how a sync works, records, network |
| [Scanner connectors](02-scanner-connectors.md) | **Connect › Upstream**: API connectors, **Test connection** and asset inventory connectors *(new in 1.1.23)*, report files, schedules |
| [Issue trackers](03-issue-trackers.md) | **Connect › Downstream**: trackers, mappings, push modes, tickets |
| [Notifications](04-notifications.md) | Slack, Teams, email, webhooks, notification settings, advisory alerts |

## Related sections

* [Supported Tools](../tools/README.md): every API connector with the settings it needs, and every report format.
* [Import Data](../import/README.md): how imports and re-imports treat findings, which connectors use too.
* [Automation & API](../automation/README.md): triage rules that open tickets and send messages.
* [Administration](../administration/README.md): outbound connections, feature flags and permissions.
