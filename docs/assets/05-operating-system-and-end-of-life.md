# Operating system and end of life

[Documentation](../README.md) › [Model Your Assets](README.md)

*(new in 1.1.13)* A server whose operating system is out of vendor support gets no more security fixes. Yaqiz records
the **Operating system** of every asset, compares it with the end-of-support list, flags the servers that are end of
life (EOS/EOL) and gives each of them one finding, whether or not a scanner reports it. This page explains the field,
where its value comes from, how the end-of-life state and the finding are worked out, where to find end-of-life servers,
and how to see every finding on them and on the applications they run *(new in 1.1.14)*. Administrators keep the list of
operating systems and dates ([End-of-support list](../administration/04-end-of-support-list.md)); the
[End of life dashboard](../reports/04-end-of-life-dashboard.md) shows them all.

## The Operating system field

The **Operating system** is in the **Classification** card of the asset form. Below it, **End of life (EOS/EOL)** shows
the state that the operating system gives. You cannot type the state: Yaqiz works it out.

![Classification card of fin-legacy-01.example.com: Operating system Windows Server 2012 R2 Standard from an upload, End
of life since Oct 10, 2023](../images/assets-classification-os.png)

The line under the field says where the value comes from:

| Hint | Meaning |
|---|---|
| **From a scan (Tenable (Nessus, Tenable.io, Tenable.sc))** | A scan set it; the scanner is named in brackets; the next scan that states another operating system updates it |
| **From an upload** *(new in 1.1.23)* | A bulk change or an endpoint upload set it; scans leave it alone, an inventory connector may replace it |
| **From ManageEngine Endpoint Central** *(new in 1.1.23)* | An inventory connector set it ("From an inventory connector"); its next sync updates it, scans leave it alone |
| **Set by hand** | Someone typed it, or set it with **Bulk edit…** or the API; scans and connectors never change it. Values that a bulk change set before 1.1.23 also stay **Set by hand** |
| **Set by hand when saved: scans will not change it** | You changed the field; this applies once you save |
| **Empty: scans may fill it in** | No operating system yet |

The **End of life (EOS/EOL)** line reads one of these (dates appear in your browser's format):

| State | Meaning |
|---|---|
| **End of life since** 14 Jan 2020 (Windows Server 2008 R2) | An entry matches and its date has passed (red) |
| **Supported until** 12 Jan 2027 (Windows Server 2016) | An entry matches; its date is still to come |
| **Not matched: no end-of-support entry matches** | No entry of the list matches, for example Windows Server 2019 |
| **Unknown (no operating system)** | The field is empty |

## Where the operating system comes from

**Scans.** These scanners state the operating system of each host, and so do their connectors: Nessus and Tenable,
Qualys, Rapid7 InsightVM, OpenVAS / Greenbone, Microsoft Defender for Endpoint and CrowdStrike Spotlight. An upload
sets the asset's operating system only when the report gives one clear answer for it:

* an upload into one asset: every host of the report states an operating system, and it is the same one;
* **Many assets**: the same rule over the hosts matched to each asset
  ([One asset or many assets](../import/02-one-or-many-assets.md));
* a report that names only the family, such as `Windows` or `Linux`, sets nothing;
* **Update scan** with a newer report keeps the value current when the server was upgraded.

**Inventory connectors** *(new in 1.1.23)*. ManageEngine Endpoint Central reads the operating system on each computer
through its agent. Its value replaces one from a scan or an upload, never one set by hand
([Asset inventory connectors](../connectors/02-scanner-connectors.md#asset-inventory-connectors-new-in-1123)).

**Uploads** *(new in 1.1.23)*. The `operating_system` column of a bulk change, and an endpoint upload, set the value
**From an upload**. A bulk change always writes what it says, whatever the source of the value before.

**By hand.** Typing it makes the value "set by hand".

* **Asset form**: **Edit**, then **Classification** › **Operating system**, then **Save changes**.
* **Many assets**: tick them on **Scope › Assets › All**, click **Bulk edit…** and choose **Operating system** ›
  **Set to…** (or **Clear**).
* **Spreadsheet**: the `operating_system` column of a bulk change; `null` clears it
  ([Bulk changes](02-hierarchy-and-change-plans.md#bulk-changes)). Since 1.1.23 the value is **From an upload**
  (above).
* **API**: `PATCH /api/v3/assets/<id>/` with `{"operating_system": "Windows Server 2019 Standard"}`; an empty text
  clears it ([API](../automation/04-api.md)). The asset also returns, read-only, `operating_system_source` (`manual`,
  `scan`, *(new in 1.1.23)* `upload`, `inventory`, or empty), `end_of_life`, `end_of_support_date`,
  `end_of_support_entry_name` and `end_of_life_state`.

**A scan never overwrites a value set by hand.** To let scans take over again, clear the field: an empty value is
filled in by the next scan that states one.

*(New in 1.1.28)* **A new operating system also changes what follows from it**, whoever sets it:

* The [asset category](01-introduction.md#the-asset-category-new-in-1128) is worked out again: a server reinstalled
  with Windows Server instead of CentOS becomes **Windows OS**. A category set by hand stays.
* The default owner rules look at the asset again, since a rule can match the operating system or the category, and
  may choose other owners for those not set by hand ([Default owners](../administration/11-default-owners.md)).
* Only when an owner changes are the asset's open vulnerabilities routed again. A change of facts that changes no owner
  routes nothing ([Vulnerability routing](../administration/10-vulnerability-routing.md#when-routing-runs)).

*(new in 1.1.23)* **Which value wins:**

| The value now | A scan | An inventory connector | A person, **Bulk edit…** or the API | A bulk change |
|---|---|---|---|---|
| Empty | Fills it in | Fills it in | Sets it | Sets it |
| **From a scan** | Updates it | Replaces it | Replaces it | Replaces it |
| **From an upload** | Leaves it | Replaces it | Replaces it | Replaces it |
| **From** an inventory connector | Leaves it | Updates it | Replaces it | Replaces it |
| **Set by hand** | Leaves it | Leaves it | Replaces it | Replaces it |

## How Yaqiz decides end of life

The end-of-support list, under **Settings › Risk & matching › End of support (EOS/EOL)**, holds operating systems with
the date their vendor stops supporting them. It ships with 31 built-in entries, from Windows Server 2003 to 2016,
Windows XP to 10, CentOS, Red Hat Enterprise Linux, Ubuntu, Debian and SUSE Linux Enterprise Server, and *(new in 2.2.5)*
Debian 11, Amazon Linux 2 and Oracle Linux 7. Administrators add their own entries (network firmware, appliances), change a
date or the finding's severity, and switch entries off
([End-of-support list](../administration/04-end-of-support-list.md)).

* Each entry has a pattern that is searched in the operating system text, in any letter case, so the many ways
  scanners write a name match: "Microsoft Windows Server 2008 R2 Standard Service Pack 1", "Windows 2008 R2 Enterprise
  64 bit Edition" and "WindowsServer2008R2" all match **Windows Server 2008 R2**.
* When several entries match, an entry an administrator added wins over a built-in one, then the longest match.
* An asset is end of life when an enabled entry matches and the entry's date is today or earlier. Windows Server 2016
  (end of support 12 January 2027) is flagged on that day.

**Check an operating system** at the top of the list shows which entry a text matches, without saving anything.

![End of support (EOS/EOL) list filtered on Windows Server](../images/admin-end-of-support.png)

## The end-of-life finding

Every end-of-life asset gets one finding, for example:

**Unsupported operating system: Windows Server 2008 R2 (end of support 14 Jan 2020)**

* Its severity is the entry's **Finding severity**, **High** by default. Its category is **Windows OS** or **Unix /
  Linux OS**, and it is flagged **End of life (EOS/EOL)**.
* Its scanner is **Yaqiz end-of-life check**, in an assessment of that name on the asset
  ([Assessments and scans](03-engagements-and-tests.md#the-end-of-life-check-assessment)).
* The description names the operating system, the entry, the date and where the operating system came from. **How to
  fix** says to upgrade or retire the server.
* It is a finding like any other: it gets a priority and an SLA date, starts playbooks, sends notifications and
  opens tickets where a mapping does that automatically. The findings filter **End-of-life software (EOS/EOL)**,
  Statistics, dashboards, reports and SLAs count it.
* *(new in 1.1.24)* Like any new vulnerability, it gets an owner by its category: by default the server owner of the
  asset. *(Changed in 1.1.28)* When the server owner cannot see the asset and its vulnerabilities, it goes to the
  team chosen under **If nobody can take it** for the route, if that team can, and otherwise it has no owner
  ([Vulnerability routing](../administration/10-vulnerability-routing.md)).

Yaqiz keeps the finding in line with the asset:

| When | The finding |
|---|---|
| The operating system is upgraded to a supported version, or cleared | Is closed (fixed), with a note saying why |
| The entry is switched off, deleted or given a later date | Is closed, with a note |
| The asset becomes end of life again | Is reopened; its SLA date is not restarted |
| The operating system changes to another end-of-life version | The old one is closed and a new one is created |
| It is risk accepted, a false positive or out of scope | Is left as it is |
| A scanner reports the same end-of-life operating system | Is a duplicate of the scanner's finding |

* **No double counting.** When the asset has an open or risk-accepted scanner finding about an end-of-life operating
  system (category **Windows OS** or **Unix / Linux OS**), the generated finding is its duplicate, whichever came
  first. Once the scanner's finding is closed, the generated one counts again, as long as the server is end of life.
* **Paid extended security updates.** For a server still covered by paid vendor updates, submit a risk acceptance for
  its finding (**Submit risk acceptance…**) with an **Expiration date** at the end of that cover; the finding is risk
  accepted once an approver approves it ([Accepted risks](../findings/04-risk-acceptances.md)). Yaqiz never reopens
  or closes an accepted finding; when the acceptance expires, its own settings apply.

## Find end-of-life servers

**Scope › Assets › All** has an **End of life** column. It shows a red badge with the end-of-support date and how
long ago it was, an amber **End of support in …** badge when the date is less than 180 days away, and — otherwise.
Click the heading to sort by end-of-support date. **Columns** › **Operating system** adds the operating system.
Workstations and laptops are checked the same way *(new in 1.1.15)*: **Scope › Endpoints › All** shows the **End of
life** and **Operating system** columns, for example for endpoints still on Windows 10, and the **Endpoints**
dashboard counts the **Endpoints on an end-of-life operating system** ([Endpoints](08-endpoints.md)).

![Asset list searched for fin: five assets, three servers and two applications, each type under its name, with the End
of life column (fin-legacy-01.example.com on Windows Server 2012 R2, past its end of life since Oct 10, 2023) and the
Operating system column](../images/assets-list-end-of-life.png)

**Add filter** › **Operating system** offers:

| Filter | Key | Keeps |
|---|---|---|
| **End of life (EOS/EOL)** | `end_of_life` | **Yes**: end-of-life assets. **No**: all others |
| **On an end-of-life server (the server or its applications)** *(new in 1.1.14)* | `on_end_of_life_server` | **Yes**: end-of-life servers and the assets whose parent is one, such as the applications running on them. **No**: all others |
| **Operating system** | `operating_system` | Assets whose operating system contains the text |
| **End of support within N days** | `end_of_support_next_days` | End of support still to come, within N days |
| **Operating system (exactly)** | `operating_system_exact` | Exactly this operating system, in any letter case |
| **Operating system family** *(new in 1.1.23)* | `os_family` | Assets of these families: **Windows**, **Unix/Linux**, **Other** or **Unknown** ([which is which](../reports/03-dashboards.md#charts-group-by-series-and-limits)) |
| **End-of-support entry** | `end_of_support_entry` | Assets matched to these entries |

The keys work in the page address (`/assets?end_of_life=true`), in asset widgets of dashboards and in the **Asset
filters (JSON)** of reports. Two more keys have no chip: `end_of_support_after` and `end_of_support_before` keep the
assets whose end-of-support date is on or after, or on or before, a date (`YYYY-MM-DD`).

The asset page shows the operating system and the badge in its header; click the red badge to open all the open
findings of the asset: on an end-of-life server every finding is exposed, not only the end-of-life one *(new in
1.1.14; it opened the end-of-life findings only before)*. The **Details** card repeats both, with the source and date
of the operating system.

![Header of fin-legacy-01.example.com: the operating system Windows Server 2012 R2 Standard and a red End of life
badge](../images/asset-page-end-of-life.png)

Elsewhere:

* The **Assets** column of the end-of-support list counts and opens the assets you may view that match an entry.
* The starter dashboard **End of life (EOS/EOL)** counts and lists them
  ([End of life dashboard](../reports/04-end-of-life-dashboard.md)). Dashboard and report charts group assets by
  **Operating system version** (the matched entry, so all spellings of one version together) or by the exact
  **Operating system** text ([Dashboards](../reports/03-dashboards.md)).
* The report **Assets table** has the columns **Operating system**, **End of life** and **End of support date**
  ([Reports and schedules](../reports/05-reports-and-schedules.md)).
* Playbooks can scope assets by **End of life (EOS/EOL)** and **Operating system contains**
  ([Playbooks](../automation/01-triage-rules.md)).

## Findings on end-of-life servers

*(new in 1.1.14)* A server past its end of support gets no more security fixes, so every vulnerability on it stays
open for good: the missing patches, but also its Java runtime, its browser, its database, and the applications that
run on it. Yaqiz counts all of them as findings **on an end-of-life server**:

* the findings of every asset that is end of life, whatever they are about;
* the findings of every asset whose parent is end of life: the applications running on the server
  ([Addresses, owners and applications](02-hierarchy-and-change-plans.md#addresses-owners-and-applications)).

This is different from the findings *about* end-of-life software (the findings filter **End-of-life software
(EOS/EOL)**, `end_of_life`): those are the "Unsupported operating system" finding and the scanner findings that say a
product is out of support, on any asset. *(New in 1.1.24)* The flag can also be set by hand on a finding, **Yes** or
**No**, and the filter follows it ([End of life by hand](../findings/01-introduction.md#the-parts-of-a-finding-page)).

| Where | How |
|---|---|
| **Statistics** | **EOS / EOL** › **On end-of-life servers**: every number, chart and table of the page ([Statistics](../reports/02-insights.md#end-of-life-findings-and-end-of-life-servers)) |
| Findings page, Vulnerability explorer | **Add filter** › **On end-of-life server (EOS/EOL)** = **Yes**, or `/findings?is_open=true&asset_end_of_life=true` |
| Asset list | **On an end-of-life server (the server or its applications)**: the servers and their applications |
| Dashboards | The tile **Open findings on end-of-life servers** and the chart **Open findings per end-of-life server** of the [End of life dashboard](../reports/04-end-of-life-dashboard.md), or any finding widget with `{"is_open": "true", "asset_end_of_life": "true"}` |
| Reports | The same filter in a block, or the runtime filter `{"asset_end_of_life": "true"}`, which also narrows an **Assets table** to the end-of-life servers and their applications |
| An asset page | The red **End of life** badge opens all the open findings of the server; an application shows **Server end of life** and, in its **Application** card, a red note |

![The Application card of an application on fin-legacy-01.example.com: Runs on fin-legacy-01.example.com, a red note
that the server is end of life (Windows Server 2012 R2 Standard) so the findings of this application count as
findings on an end-of-life server, and Open footprint](../images/asset-page-application.png)

In 1.1.13 the only way to count these findings was to tag the end-of-life servers and filter by the tag; the filter
follows upgrades by itself, so such tags are no longer needed.

## When the state is worked out

Yaqiz works out the end-of-life state, and brings the finding in line:

* when the operating system of an asset changes, by hand or by a scan;
* when an entry of the end-of-support list is added, changed, switched off or deleted;
* after every upload into the asset;
* once a day, because dates pass.

To do it at once, for example after restoring a backup, run on the server:

```bash
docker compose exec api python manage.py recompute_end_of_life
```

It answers, for example, `8 assets checked; 5 end-of-life; 5 findings created.` Running it again changes nothing
more. `--asset ID` limits it to one asset (repeat it for more), and `--check "Windows Server 2012 R2 Standard"` only
prints the entry a text matches. Management commands run in the installation folder, as in
[Server commands](../support/01-server-commands.md).

## After upgrading to 1.1.13

After the upgrade no asset has an operating system yet, so nothing is flagged. Then:

1. Check the end-of-support list: switch off entries you do not want and add your own
   ([End-of-support list](../administration/04-end-of-support-list.md)).
2. Set the operating system of the servers you know with **Scope › Assets › All** › **Bulk edit…**, or upload a
   scan of your servers. Their end-of-life state and findings appear at once.
3. Expect open finding counts to rise by one per end-of-life server, unless a scanner already reports it.

## Related

* [End-of-support list](../administration/04-end-of-support-list.md)
* [End of life dashboard](../reports/04-end-of-life-dashboard.md)
* [Statistics](../reports/02-insights.md#end-of-life-findings-and-end-of-life-servers): EOS / EOL filter
* [Filter queries](../support/02-filter-queries.md#714-end-of-life-servers): ready-made queries for end-of-life servers
* [Accepted risks](../findings/04-risk-acceptances.md)
* [Organizations and assets](01-introduction.md)
