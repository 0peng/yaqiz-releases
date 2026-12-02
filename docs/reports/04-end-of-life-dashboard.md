# End of life dashboard

[Documentation](../README.md) › [Metrics & Reports](README.md)

*(new in 1.1.13)* The starter dashboard **End of life (EOS/EOL)** shows the servers whose operating system is past, or
close to, its end of support, every open finding on them and on the applications they run *(new in 1.1.14)*, and the
findings about end-of-life software. This page explains each of its widgets and
what it counts, how to copy and adapt it, and how to build the same view with your own widgets. How Yaqiz decides
that a server is end of life is explained in
[Operating system and end of life](../assets/05-operating-system-and-end-of-life.md); dashboards in general in
[Dashboards](03-dashboards.md).

## Open it

Open **Overview › Dashboards** and choose **End of life (EOS/EOL) (template)** in the drop-down list of the title.
The dashboard appears for everyone after the upgrade to 1.1.13; dashboards that existed before are not changed. It
stays empty until assets have an operating system: import a scan of your servers or set their operating system with
**Bulk edit…**.

*(new in 1.1.14)* The upgrade to 1.1.14 adds the tile **Open findings on end-of-life servers** and the chart **Open
findings per end-of-life server**, renames the tile **Open findings on end-of-life software** to **Open findings about
end-of-life software**, and lays the dashboard out anew. It does so only where the starter dashboard is exactly as
1.1.13 created it. A starter a superuser changed (a widget renamed, moved, resized, added or removed) and your copies
are left as they are: add the two widgets yourself ([below](#build-the-same-view)).

![End of life (EOS/EOL) dashboard: the tiles End-of-life servers 3, Open findings on end-of-life servers 19,
Reaching end of support in 180 days 1, Open findings about end-of-life software 4 and Risk-accepted end-of-life
findings 0; the chart Open findings per end-of-life server by severity, with the servers srv01, srv05 and srv02 and
the applications HR Portal, Payroll API and Intranet; the servers by operating system version and by organization; and
the two tables of servers with their end-of-support dates](../images/dashboard-end-of-life.png)

In the example, three servers are end of life and 19 findings are open on them and on the applications of
srv01.example.com, while only 4 of those are about end-of-life software.

## The widgets

"Servers" here means every asset with an operating system, whatever its asset type.

| Widget | Type and data model | Filters (JSON) |
|---|---|---|
| **End-of-life servers** | Count tile, assets | `{"end_of_life": "true"}` |
| **Open findings on end-of-life servers** *(new in 1.1.14)* | Count tile, findings | `{"is_open": "true", "asset_end_of_life": "true"}` |
| **Reaching end of support in 180 days** | Count tile, assets | `{"end_of_support_next_days": 180}` |
| **Open findings about end-of-life software** | Count tile, findings | `{"is_open": "true", "end_of_life": "true"}` |
| **Risk-accepted end-of-life findings** | Count tile, findings | `{"end_of_life": "true", "risk_accepted": "true"}` |
| **Open findings per end-of-life server** *(new in 1.1.14)* | Stacked bar, findings, **Group by** **Asset**, **Split series by** **Severity**, **Limit** 25 | `{"is_open": "true", "asset_end_of_life": "true"}` |
| **End-of-life servers by operating system** | Horizontal bar, assets | `{"end_of_life": "true"}` |
| **End-of-life servers by organization** | Horizontal bar, assets | `{"end_of_life": "true"}` |
| **End-of-life servers (longest unsupported first)** | Top records, assets | `{"end_of_life": "true"}` |
| **Servers reaching end of support in the next 180 days** | Top records, assets | `{"end_of_support_next_days": 180}` |

* **End-of-life servers** counts the assets that are end of life today.
* **Open findings on end-of-life servers** *(new in 1.1.14)* counts every open finding of the end-of-life servers,
  whatever it is about (missing patches, Java, browsers, databases …), and of the applications running on them
  ([Findings on end-of-life servers](../assets/05-operating-system-and-end-of-life.md#findings-on-end-of-life-servers)).
  It opens `/findings?is_open=true&asset_end_of_life=true`.
* **Open findings about end-of-life software** (called **Open findings on end-of-life software** in 1.1.13) counts
  every open finding flagged **End of life (EOS/EOL)**, on any asset:
  the "Unsupported operating system" finding of each end-of-life server, and scanner findings about end-of-life
  software, also applications. When a scanner reports the same end-of-life operating system, the generated finding is
  its duplicate, so each server counts once. Findings on end-of-life servers that are not about end of life, such as
  a missing patch, are not counted here but in **Open findings on end-of-life servers**
  ([Insights](02-insights.md#end-of-life-findings-and-end-of-life-servers)).
* **Reaching end of support in 180 days** counts assets that are not end of life yet: their date is still to come.
  These are the assets with an amber badge in the asset list.
* **Risk-accepted end-of-life findings** counts the end-of-life findings whose risk is accepted, for example for
  servers covered by paid extended security updates.
* **Open findings per end-of-life server** *(new in 1.1.14)* shows, for up to 25 end-of-life servers and
  applications on them, their open findings stacked by severity, the server with the most first. A bar opens that
  asset's findings.
* **End-of-life servers by operating system** groups by **Operating system version**: one bar per end-of-support
  entry, up to 15 bars. "Windows Server 2012 R2 Standard" and "Windows Server 2012 R2 Datacenter" are one bar,
  **Windows Server 2012 R2**. A bar opens the servers of that entry (`end_of_support_entry` in the address). For one
  bar per spelling, group by **Operating system** instead: it uses the exact text written on each asset.
* The two tables rank by end-of-support date, oldest first (**Rank by** `end_of_support_date`, **Order** **Lowest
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

* **A longer horizon**: set the filters of both "reaching" widgets to `{"end_of_support_next_days": 365}` and change
  their titles.
* **One organization**: add the organization's id to every widget, for example `{"end_of_life": "true",
  "organization": "4"}` for Internal IT. Asset and finding widgets both take `organization`.
* **Tagged servers only**: add `"tags": "pci"` to the asset widgets.
* **How old the exposure is**: a **Stacked bar** of findings, **Group by** **Age range**, **Split series by**
  **Severity**, filters `{"is_open": "true", "asset_end_of_life": "true"}` *(new in 1.1.14)*.
* **A new widget**: **Horizontal bar**, **Data model** `asset`, **Group by** **Business criticality**, filters
  `{"end_of_life": "true"}`, to see how critical the end-of-life servers are.

## Build the same view

Any dashboard can hold the same widgets. Add them with **Add widget** ([Dashboards](03-dashboards.md)):

| Widget | **Widget type** | **Data model** | Settings |
|---|---|---|---|
| End-of-life servers | **Count tile** | `asset` | **Unit label** `Assets`, **Color** `red` |
| Open findings on end-of-life servers | **Count tile** | `finding` | **Unit label** `Findings`, **Color** `critical`, filters `{"is_open": "true", "asset_end_of_life": "true"}` |
| Open end-of-life findings | **Count tile** | `finding` | **Unit label** `Findings`, **Color** `high` |
| Open findings per end-of-life server | **Stacked bar** | `finding` | **Group by** **Asset**, **Split series by** **Severity**, **Limit** 25, filters `{"is_open": "true", "asset_end_of_life": "true"}` |
| End-of-life servers by OS | **Horizontal bar** | `asset` | **Group by** **Operating system version**, **Limit** 15 |
| End-of-life servers by organization | **Horizontal bar** | `asset` | **Group by** **Organization**, **Limit** 15 |
| End-of-life servers | **Top records** | `asset` | **Rank by** `end_of_support_date`, **Lowest first**, **Limit** 25 |
| End-of-life servers or not | **Donut** | `asset` | **Group by** **End of life**, no filters |

Use the filters of the table above. The asset list offers the same filters, so a count can be checked on
**Inventory › Assets › All** with **Add filter** › **End of life (EOS/EOL)** or **End of support within N days**.

For a document, use a report template with an **Assets table** whose **Columns** include **Operating system**, **End
of life** and **End of support date**, and the asset filters `{"end_of_life": "true"}`
([Reports and schedules](05-reports-and-schedules.md)).

## Related

* [Operating system and end of life](../assets/05-operating-system-and-end-of-life.md)
* [End-of-support list](../administration/04-end-of-support-list.md)
* [Dashboards](03-dashboards.md)
* [Risk acceptances](../findings/04-risk-acceptances.md)
