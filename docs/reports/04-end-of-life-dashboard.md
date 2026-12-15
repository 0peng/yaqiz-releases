# End of life dashboard

[Documentation](../README.md) › [Metrics & Reports](README.md)

*(new in 1.1.13)* The starter dashboard **End of life (EOS/EOL)** shows the servers whose operating system is past, or
close to, its end of support, every open finding on them and on the applications they run *(new in 1.1.14)*, and the
findings about end-of-life software. *(new in 1.1.23)* Its server widgets count only assets whose **Asset type** is
**Server**. This page explains each of its widgets and what it counts, how to copy and adapt it, and how to build the
same view with your own widgets. How Yaqiz decides that a server is end of life is explained in
[Operating system and end of life](../assets/05-operating-system-and-end-of-life.md); dashboards in general in
[Dashboards](03-dashboards.md).

## Open it

Open **Overview › Dashboards** and choose **End of life (EOS/EOL)** in the drop-down list of the title.
The dashboard appears for everyone after the upgrade to 1.1.13; dashboards that existed before are not changed. It
stays empty until assets have an operating system: upload a scan of your servers or set their operating system with
**Bulk edit…**.

*(new in 1.1.14)* The upgrade to 1.1.14 adds the tile **Open findings on end-of-life servers** and the chart **Open
findings per end-of-life server**, renames the tile **Open findings on end-of-life software** to **Open findings about
end-of-life software**, and lays the dashboard out anew. It does so only where the starter dashboard is exactly as
1.1.13 created it. A starter a superuser changed (a widget renamed, moved, resized, added or removed) and your copies
are left as they are: add the two widgets yourself ([below](#build-the-same-view)).

*(new in 1.1.23)* The upgrade to 1.1.23 adds the asset type to the filters of the server widgets
([Which assets count as servers](#which-assets-count-as-servers-new-in-1123)). It changes a widget only where it is
still exactly as shipped, and keeps its title and place. A widget a superuser changed, and your copies, are left as
they are: add `"asset_type": "server"` to their filters yourself, as in the table below.

![End of life (EOS/EOL) dashboard: the tiles End-of-life servers 1, Open findings on end-of-life servers 1,
Reaching end of support in 180 days 0, Open findings about end-of-life software 4 and Risk-accepted end-of-life
findings 0; the chart Open findings per end-of-life server by severity, with the server fin-legacy-01; the servers by
operating system version and by organization; and the two tables of servers with their end-of-support dates, the first
with fin-legacy-01.example.com on Windows Server 2012 R2 Standard](../images/dashboard-end-of-life.png)

In the example, one server is end of life (fin-legacy-01.example.com) with 1 open finding on it, and 4 open findings
are about end-of-life software. The two counts answer different questions: the first counts every open finding on an
end-of-life server or its applications, the second the findings about end-of-life software on any asset.

## Which assets count as servers *(new in 1.1.23)*

"Servers" here means assets whose **Asset type** is **Server**. An end-of-life Windows 10 PC is an endpoint, not an
end-of-life server, so it is not counted (the **Endpoints** dashboard shows it). The two findings widgets about
end-of-life servers count the findings of the servers and of the applications that run on them.

Before 1.1.23, "servers" meant every asset with an operating system, whatever its asset type. A server whose asset
type is empty is now left out. To find such servers and give them the type **Server**:

1. Open **Inventory › Assets › All**.
2. Click **Add filter** › **Asset type is not** and choose **Server**, **Endpoint** and **Application**.
3. Click **Add filter** › **Operating system** and type `Windows Server` (or **Operating system family** ›
   **Unix/Linux** for Unix and Linux servers; macOS also counts as Unix/Linux, so untick any Mac).
4. Tick the servers, click **Bulk edit…**, set **Asset type** to **Server** and click **Apply**.

The tiles **Open findings about end-of-life software** and **Risk-accepted end-of-life findings** count findings on
any asset, as before.

## The widgets

| Widget | Type and data model | Filters (JSON) |
|---|---|---|
| **End-of-life servers** | Count tile, assets | `{"asset_type": "server", "end_of_life": "true"}` |
| **Open findings on end-of-life servers** *(new in 1.1.14)* | Count tile, findings | `{"is_open": "true", "asset_end_of_life": "true", "asset_type": "server,application"}` |
| **Reaching end of support in 180 days** | Count tile, assets | `{"asset_type": "server", "end_of_support_next_days": 180}` |
| **Open findings about end-of-life software** | Count tile, findings | `{"is_open": "true", "end_of_life": "true"}` |
| **Risk-accepted end-of-life findings** | Count tile, findings | `{"end_of_life": "true", "risk_accepted": "true"}` |
| **Open findings per end-of-life server** *(new in 1.1.14)* | Stacked bar, findings, **Group by** **Asset**, **Split series by** **Severity**, **Limit** 25 | `{"is_open": "true", "asset_end_of_life": "true", "asset_type": "server,application"}` |
| **End-of-life servers by operating system** | Horizontal bar, assets | `{"asset_type": "server", "end_of_life": "true"}` |
| **End-of-life servers by organization** | Horizontal bar, assets | `{"asset_type": "server", "end_of_life": "true"}` |
| **End-of-life servers (longest unsupported first)** | Top records, assets | `{"asset_type": "server", "end_of_life": "true"}` |
| **Servers reaching end of support in the next 180 days** | Top records, assets | `{"asset_type": "server", "end_of_support_next_days": 180}` |

*(new in 1.1.23)* The `asset_type` filters are new in 1.1.23. Before, the same widgets had the filters without
`asset_type`.

* **End-of-life servers** counts the servers that are end of life today. It opens
  `/assets?asset_type=server&end_of_life=true`.
* **Open findings on end-of-life servers** *(new in 1.1.14)* counts every open finding of the end-of-life servers,
  whatever it is about (missing patches, Java, browsers, databases …), and of the applications running on them
  ([Findings on end-of-life servers](../assets/05-operating-system-and-end-of-life.md#findings-on-end-of-life-servers)).
  It opens `/findings?is_open=true&asset_end_of_life=true&asset_type=server,application` *(new in 1.1.23)*.
* **Open findings about end-of-life software** (called **Open findings on end-of-life software** in 1.1.13) counts
  every open finding flagged **End of life (EOS/EOL)**, on any asset:
  the "Unsupported operating system" finding of each end-of-life server, and scanner findings about end-of-life
  software, also applications. When a scanner reports the same end-of-life operating system, the generated finding is
  its duplicate, so each server counts once. Findings on end-of-life servers that are not about end of life, such as
  a missing patch, are not counted here but in **Open findings on end-of-life servers**
  ([Insights](02-insights.md#end-of-life-findings-and-end-of-life-servers)). *(New in 1.1.24)* A finding whose flag
  someone set by hand counts as they set it: **Yes** counts, **No** does not
  ([End of life by hand](../findings/01-introduction.md#the-parts-of-a-finding-page)).
* **Reaching end of support in 180 days** counts servers that are not end of life yet: their date is still to come.
  These are the servers with an amber badge in the asset list. It opens
  `/assets?asset_type=server&end_of_support_next_days=180`.
* **Risk-accepted end-of-life findings** counts the end-of-life findings whose risk is accepted, for example for
  servers covered by paid extended security updates.
* **Open findings per end-of-life server** *(new in 1.1.14)* shows, for up to 25 end-of-life servers and
  applications on them, their open findings stacked by severity, the server with the most first. A bar opens that
  asset's findings.
* **End-of-life servers by operating system** groups by **Operating system version**: one bar per end-of-support
  entry, up to 15 bars. "Windows Server 2012 R2 Standard" and "Windows Server 2012 R2 Datacenter" are one bar,
  **Windows Server 2012 R2**. A bar opens the servers of that entry (`end_of_support_entry` in the address). For one
  bar per spelling, group by **Operating system** instead: it uses the exact text written on each asset.
* The two tables rank by end-of-support date, oldest first (**Rank by** **End of support date**, **Order** **Lowest
  first**). Each row shows the asset, its organization, its operating system, its grade and the date, in red when the
  date has passed.

Click a count tile to open the assets or findings it counted, a bar to open the assets of that operating system
version or organization, and a table row to open the asset.

## Copy and adapt it

Starter dashboards are shared, so adapt a copy:

1. Open the dashboard and click **Customize a copy**. Yaqiz creates **End of life (EOS/EOL) (my copy)** and opens it
   in edit mode. (Superusers see **Customize** instead, which changes the starter dashboard for everyone; use
   **Duplicate** in the menu to get a copy.)
2. On a widget, open the menu (⋮) and choose **Configure**. Change its **Title** or **Filters (JSON)**, and click
   **Save widget**.
3. Click **Save**.

Examples:

* **A longer horizon**: set the filters of both "reaching" widgets to `{"asset_type": "server",
  "end_of_support_next_days": 365}` and change their titles.
* **One organization**: add the organization's id to every widget, for example `{"asset_type": "server",
  "end_of_life": "true", "organization": "4"}` for Internal IT. Asset and finding widgets both take `organization`.
* **Tagged servers only**: add `"tags": "pci"` to the asset widgets.
* **How old the exposure is**: a **Stacked bar** of findings, **Group by** **Age range**, **Split series by**
  **Severity**, filters `{"is_open": "true", "asset_end_of_life": "true", "asset_type": "server,application"}`
  *(new in 1.1.14)*.
* **A new widget**: **Horizontal bar**, **Data model** **Assets**, **Group by** **Business criticality**, filters
  `{"asset_type": "server", "end_of_life": "true"}`, to see how critical the end-of-life servers are.
* **Endpoints as well** *(new in 1.1.23)*: remove `"asset_type": "server"` from a widget to count every end-of-life
  asset, as before 1.1.23. The **Endpoints** dashboard already shows the end-of-life endpoints.

## Build the same view

Any dashboard can hold the same widgets. Add them with **Add widget** ([Dashboards](03-dashboards.md)):

| Widget | **Widget type** | **Data model** | Settings |
|---|---|---|---|
| End-of-life servers | **Count tile** | **Assets** | **Unit label** `Assets`, **Color** `red` |
| Open findings on end-of-life servers | **Count tile** | **Findings** | **Unit label** `Findings`, **Color** `critical`, filters `{"is_open": "true", "asset_end_of_life": "true", "asset_type": "server,application"}` |
| Open end-of-life findings | **Count tile** | **Findings** | **Unit label** `Findings`, **Color** `high` |
| Open findings per end-of-life server | **Stacked bar** | **Findings** | **Group by** **Asset**, **Split series by** **Severity**, **Limit** 25, filters `{"is_open": "true", "asset_end_of_life": "true", "asset_type": "server,application"}` |
| End-of-life servers by OS | **Horizontal bar** | **Assets** | **Group by** **Operating system version**, **Limit** 15 |
| End-of-life servers by organization | **Horizontal bar** | **Assets** | **Group by** **Organization**, **Limit** 15 |
| End-of-life servers | **Top records** | **Assets** | **Rank by** **End of support date**, **Lowest first**, **Limit** 25 |
| End-of-life servers or not | **Donut** | **Assets** | **Group by** **End of life**, no filters |

Use the filters of the table above. The asset list offers the same filters, so a count can be checked on
**Inventory › Assets › All** with **Add filter** › **Asset type** › **Server**, then **End of life (EOS/EOL)** or **End
of support within N days**. *(new in 1.1.23)* The **Filters (JSON)** field of the widget editor offers the example
**End-of-life servers**: click it to fill in `{"asset_type": "server", "end_of_life": "true"}`
([Filters (JSON)](03-dashboards.md#filters-json)).

For a document, use a report template with an **Assets table** whose **Columns** include **Operating system**, **End
of life** and **End of support date**, and the asset filters `{"asset_type": "server", "end_of_life": "true"}`
([Reports and schedules](05-reports-and-schedules.md)).

## Related

* [Operating system and end of life](../assets/05-operating-system-and-end-of-life.md)
* [End-of-support list](../administration/04-end-of-support-list.md)
* [Dashboards](03-dashboards.md)
* [Risk acceptances](../findings/04-risk-acceptances.md)
