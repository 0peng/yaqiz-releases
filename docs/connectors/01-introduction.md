# Introduction to connectors

[Documentation](../README.md) › [Connectors](README.md)

Connectors link Yaqiz with the tools around it. Connected tools bring findings in from scanners and other tools;
ticketing sends findings out to the issue trackers your teams work in; notifications tell people and systems what
happened. *(changed in 2.0.0)* Connected tools were called upstream connectors, and ticketing downstream. This page
explains the two directions, how a connector syncs, what a record is, and what every connector needs from the network.
To set one up, see [Scanner connectors](02-scanner-connectors.md), [Issue trackers](03-issue-trackers.md) or
[Notifications](04-notifications.md).

## Connected tools and ticketing

| Direction | Menu | What it does |
|---|---|---|
| In | **Intake › Connected tools** | Pulls findings from tool APIs and report files, on a schedule or on demand. |
| Out | **Respond › Ticketing** | Opens tickets in Jira and other trackers and keeps them in step. |
| Notifications | **Settings › Notifications** (**My alerts**, **Team alerts**, **Outbound webhooks**) | Sends events to the alert bell, email, Slack, Teams and outbound webhooks. |

Connected tools use the same processing as a scan upload, so a synced finding is deduplicated, prioritized and given an
SLA and, *(new in 1.1.24)*, an owner by its category like any other
([Introduction to uploading](../import/01-introduction.md#what-happens-on-upload)). *(changed in 1.1.28)* The asset's
Server, Database or Application owner, or a team, gets a finding only when it can see it; when nobody can take it, the
finding has **No owner** ([Vulnerability routing](../administration/10-vulnerability-routing.md)). Ticketing mappings
and notifications work the same for findings from every source.

## How a connector syncs

A connector is one configured connection to one tool: its address, its credentials and a few options. It works in three
steps:

1. **Discover**: the connector asks the tool what it holds, for example its scans, sites, projects, hosts or image
   repositories, and lists each one as a *record*.
2. **Map**: you map each record to a Yaqiz asset, create an asset for it, or ignore it. With automatic mapping, new
   records are mapped to the asset of the same name in the connector's default organization, or to a new asset there.
   *(new in 1.1.23)* The name is compared in any letter case, then by serial number and short host name, so `PC-01`
   and `pc-01.example.local` are not made two assets; when more than one asset fits, the record stays **New** for you
   to map ([How existing assets are found](02-scanner-connectors.md#how-existing-assets-are-found-new-in-1123)).
   A record of one host that has no asset of its name there is first matched by its IP address and host name, as
   **Many assets** does *(new in 1.1.14)*
   ([Discover, map and sync](02-scanner-connectors.md#discover-map-and-sync)). *(new in 1.1.28)* An asset the
   discovery creates gets its owners from the default owner rules before any finding reaches it
   ([Default owners](../administration/11-default-owners.md)), and is announced with an **Asset added** notification
   ([Notifications](04-notifications.md#asset-added-new-in-1128)).
3. **Sync**: the connector fetches the findings of every mapped record and updates them in the assessment
   "Connector - *name*" of the record's asset, one scan per record. The findings of a server with applications go on
   to the application they were found on *(new in 1.1.14)*.

The first sync of a record creates its scan and closes nothing. Every later sync closes the findings that the tool no
longer reports and reopens those that came back, as a scan update does
([Updating a scan and closing fixed findings](../import/05-reimport.md)).

Connectors of two kinds pull findings:

* **API connectors** sign in to a tool's API, for example Tenable Nessus, Qualys VMDR or Microsoft Defender for
  Endpoint. Yaqiz has 49 of them ([API connectors](../tools/02-api-connectors.md)). *(new in 1.1.23)* Two of them,
  **ManageEngine ServiceDesk Plus** and **ManageEngine Endpoint Central**, bring in your asset inventory: computers
  and servers with their user, model, serial number and addresses
  ([Asset inventory connectors](02-scanner-connectors.md#asset-inventory-connectors-new-in-1123)). *(new in 1.1.28)*
  Endpoint Central can also make each computer's owner the **Business owner** of its asset
  ([Owner from Endpoint Central](02-scanner-connectors.md#owner-from-endpoint-central-new-in-1128)).
* **Report-file connectors** collect the report files that a tool writes, from a web server, a shared folder on the
  Yaqiz server, an S3 bucket or a CI system, and read them with the parser of any format Yaqiz can upload
  ([Collect report files](02-scanner-connectors.md#collect-report-files)).

*(new in 1.1.23)* Before you save a connector, click **Test connection**: Yaqiz signs in with the settings of the form
and says what the connector would find, or exactly what failed (the address, the certificate, the credentials, the
outbound rules). Nothing is saved or uploaded ([Test connection](02-scanner-connectors.md#test-connection-new-in-1123)).

## Records

A record is one thing the tool reports on: one scan, site, project, application, host, cloud account or image
repository, depending on the tool. Some connectors let you choose between one record per host and one record for
everything. Each record has a state:

| State | Meaning |
|---|---|
| **New** | Discovered, not mapped yet. It is not synced. |
| **Mapped** | Mapped to an asset. Every sync brings in its findings. |
| **Ignored** | You chose not to bring it in. |
| **Missing in the tool** | The tool no longer lists it. It is not synced, and its findings stay as they are. *(changed in 2.0.0: was **Missing upstream**)* |

Several records may be mapped to the same asset, for example the http and https addresses of one site. Each record has
a scan of its own, so their syncs never close each other's findings.

*(new in 1.1.28)* A record of an Endpoint Central connector that gives business owners can also have an owner problem:
the computer's owner could not be made the asset's business owner, and the record's **Owner** column says why. The
**Owner problems** filter lists those records.

## Ticketing: tickets for findings

On **Respond › Ticketing** you add an issue tracker, map assets or whole organizations to one of its projects, and
choose whether findings are pushed by hand or automatically. Yaqiz then creates one ticket per finding (or per
bundle), closes it when the finding is closed and reopens it when the finding comes back. The tracker's status of each
ticket is read back every 30 minutes and shown in Yaqiz ([Issue trackers](03-issue-trackers.md)).

## Who can set them up

* **Intake › Connected tools** is shown when the optional feature **Connected tools** is on under **Settings › Optional
  features** (it is by default) and you hold "Manage connected tools and ticketing" (`config.connectors`).
* **Respond › Ticketing** is visible to everyone; adding trackers and mappings needs the same permission.
  *(new in 1.1.21)* Without it, the page says that you can only view it, and offers no buttons to add, change or test.
* *(new in 1.1.28)* Choosing **Business owner** under **Owner from Endpoint Central** also needs `member.manage`
  through a global role, such as **Maintainer** or **Owner**: the connector then chooses owners of assets
  ([Owner from Endpoint Central](02-scanner-connectors.md#owner-from-endpoint-central-new-in-1128)).
* Team alerts need "Manage team alerts" (`config.notifications`). Every user chooses their own alerts under **My
  alerts**.
* While Yaqiz is view only for lack of a valid license, nobody can add, change, test, discover or sync, administrators
  included, and scheduled syncs wait until a license is installed. *(new in 1.1.21)* The pages say so and show no such
  buttons, and the issue trackers' run every 30 minutes waits too
  ([View only](../administration/05-license.md#view-only)).

See [Users, groups and roles](../administration/01-users-groups-roles.md).

## Network and credentials

* Yaqiz connects only to public addresses unless a superuser allows an internal server under **Settings › System
  settings › Outbound connections**. That applies to self-hosted scanners, trackers, web servers, S3 storage and
  webhooks on your network ([System settings](../administration/07-system-settings.md)).
* Cloud tools need the Yaqiz server to reach their API over HTTPS.
* *(new in 2.2.0)* A sync does not fail over a short interruption: when the tool does not answer or is busy for a
  moment, most connectors send the request up to three times ([What a sync
  does](02-scanner-connectors.md#what-a-sync-does)).
* Keep **Verify TLS certificate** on. For a server with a certificate from an internal CA, the server administrator
  puts the CA certificate into `deploy/ca/` ([Certificates of your own
  authorities](../support/05-troubleshooting.md#certificates-of-your-own-authorities-new-in-225), *changed in 2.2.5*).
* Passwords, tokens and keys are stored encrypted and never shown again. When you edit a connector, leave a secret
  field empty to keep the stored value.

## Related

* [Scanner connectors](02-scanner-connectors.md)
* [Issue trackers](03-issue-trackers.md)
* [Notifications](04-notifications.md)
* [API connectors](../tools/02-api-connectors.md)
