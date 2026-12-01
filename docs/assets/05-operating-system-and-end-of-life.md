# Operating system and end of life

[Documentation](../README.md) › [Model Your Assets](README.md)

*(new in 1.1.13)* A server whose operating system is out of vendor support gets no more security fixes. Yaqiz records
the **Operating system** of every asset, compares it with the end-of-support list, flags the servers that are end of
life (EOS/EOL) and gives each of them one finding, whether or not a scanner reports it. This page explains the field,
where its value comes from, how the end-of-life state and the finding are worked out, and where to find end-of-life
servers. Administrators keep the list of operating systems and dates
([End-of-support list](../administration/04-end-of-support-list.md)); the
[End of life dashboard](../reports/04-end-of-life-dashboard.md) shows them all.

## The Operating system field

The **Operating system** is in the **Classification** card of the asset form. Below it, **End of life (EOS/EOL)** shows
the state that the operating system gives. You cannot type the state: Yaqiz works it out.

![Classification card: Operating system from a scan, End of life since 2020](../images/assets-classification-os.png)

The line under the field says where the value comes from:

| Hint | Meaning |
|---|---|
| **From a scan (Tenable Scan)** | A scan set it; the next scan that states another operating system updates it |
| **Set by hand** | Someone typed it, or set it with **Bulk edit…**, a change plan or the API; scans leave it alone |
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
Qualys, Rapid7 InsightVM, OpenVAS / Greenbone, Microsoft Defender for Endpoint and CrowdStrike Spotlight. An import
sets the asset's operating system only when the report gives one clear answer for it:

* an import into one asset: every host of the report states an operating system, and it is the same one;
* **Many assets**: the same rule over the hosts matched to each asset
  ([One asset or many assets](../import/02-one-or-many-assets.md));
* a report that names only the family, such as `Windows` or `Linux`, sets nothing;
* a re-import keeps the value current when the server was upgraded.

**By hand.** Typing it makes the value "set by hand".

* **Asset form**: **Edit**, then **Classification** › **Operating system**, then **Save changes**.
* **Many assets**: tick them on **Inventory › Assets › All**, click **Bulk edit…** and choose **Operating system** ›
  **Set to…** (or **Clear**).
* **Spreadsheet**: the `operating_system` column of a change plan; `null` clears it
  ([Change plans](02-hierarchy-and-change-plans.md#change-plans)).
* **API**: `PATCH /api/v2/assets/<id>/` with `{"operating_system": "Windows Server 2019 Standard"}`; an empty text
  clears it ([API](../automation/04-api.md)). The asset also returns, read-only, `operating_system_source` (`manual`,
  `scan` or empty), `end_of_life`, `end_of_support_date`, `end_of_support_entry_name` and `end_of_life_state`.

**A scan never overwrites a value set by hand.** To let scans take over again, clear the field: an empty value is
filled in by the next scan that states one.

## How Yaqiz decides end of life

The end-of-support list, under **Settings › Risk & Matching › End of Support (EOS/EOL)**, holds operating systems with
the date their vendor stops supporting them. It ships with 28 built-in entries, from Windows Server 2003 to 2016,
Windows XP to 10, CentOS, Red Hat Enterprise Linux, Ubuntu, Debian and SUSE Linux Enterprise Server. Administrators
add their own entries (network firmware, appliances), change a date or the finding's severity, and switch entries off
([End-of-support list](../administration/04-end-of-support-list.md)).

* Each entry has a pattern that is searched in the operating system text, in any letter case, so the many ways
  scanners write a name match: "Microsoft Windows Server 2008 R2 Standard Service Pack 1", "Windows 2008 R2 Enterprise
  64 bit Edition" and "WindowsServer2008R2" all match **Windows Server 2008 R2**.
* When several entries match, an entry an administrator added wins over a built-in one, then the longest match.
* An asset is end of life when an enabled entry matches and the entry's date is today or earlier. Windows Server 2016
  (end of support 12 January 2027) is flagged on that day.

**Check an operating system** at the top of the list shows which entry a text matches, without saving anything.

![End of Support (EOS/EOL) list filtered on Windows Server](../images/admin-end-of-support.png)

## The end-of-life finding

Every end-of-life asset gets one finding, for example:

**Unsupported operating system: Windows Server 2008 R2 (end of support 14 Jan 2020)**

* Its severity is the entry's **Finding severity**, **High** by default. Its category is **Windows OS** or **Unix /
  Linux OS**, and it is flagged **End of life (EOS/EOL)**.
* Its tool is **Yaqiz end-of-life check**, in an engagement of that name on the asset
  ([Engagements and tests](03-engagements-and-tests.md#the-end-of-life-check-engagement)).
* The description names the operating system, the entry, the date and where the operating system came from. The
  mitigation is to upgrade or retire the server.
* It is a finding like any other: it gets a priority and an SLA date, starts triage rules, sends notifications and
  opens tickets where a mapping does that automatically. The findings filter **End of life (EOS/EOL)**, Insights,
  dashboards, reports and SLAs count it.

Yaqiz keeps the finding in line with the asset:

| When | The finding |
|---|---|
| The operating system is upgraded to a supported version, or cleared | Is closed (mitigated), with a note saying why |
| The entry is switched off, deleted or given a later date | Is closed, with a note |
| The asset becomes end of life again | Is reopened; its SLA date is not restarted |
| The operating system changes to another end-of-life version | The old one is closed and a new one is created |
| It is risk accepted, a false positive or out of scope | Is left as it is |
| A scanner reports the same end-of-life operating system | Is a duplicate of the scanner's finding |

* **No double counting.** When the asset has an open or risk-accepted scanner finding about an end-of-life operating
  system (category **Windows OS** or **Unix / Linux OS**), the generated finding is its duplicate, whichever came
  first. Once the scanner's finding is closed, the generated one counts again, as long as the server is end of life.
* **Paid extended security updates.** For a server still covered by paid vendor updates, accept the risk on its
  finding with an expiration date at the end of that cover ([Risk acceptances](../findings/04-risk-acceptances.md)).
  Yaqiz never reopens or closes an accepted finding; when the acceptance expires, its own settings apply.

## Find end-of-life servers

**Inventory › Assets › All** has an **End of life** column. It shows a red badge with the end-of-support date and how
long ago it was, an amber **End of support in …** badge when the date is less than 180 days away, and — otherwise.
Click the heading to sort by end-of-support date. **Columns** › **Operating system** adds the operating system.

![Asset list of eight servers with the End of life and Operating system columns](../images/assets-list-end-of-life.png)

**Add filter** › **Operating system** offers:

| Filter | Key | Keeps |
|---|---|---|
| **End of life (EOS/EOL)** | `end_of_life` | **Yes**: end-of-life assets. **No**: all others |
| **Operating system** | `operating_system` | Assets whose operating system contains the text |
| **End of support within N days** | `end_of_support_next_days` | End of support still to come, within N days |
| **Operating system (exactly)** | `operating_system_exact` | Exactly this operating system, in any letter case |
| **End-of-support entry** | `end_of_support_entry` | Assets matched to these entries |

The keys work in the page address (`/assets?end_of_life=true`), in asset widgets of dashboards and in the **Asset
filters (JSON)** of reports. Two more keys have no chip: `end_of_support_after` and `end_of_support_before` keep the
assets whose end-of-support date is on or after, or on or before, a date (`YYYY-MM-DD`).

The asset page shows the operating system and the badge in its header; click the red badge to open the asset's
end-of-life findings. The **Details** card repeats both, with the source and date of the operating system.

![Header of srv01.example.com: the operating system and a red End of life badge](../images/asset-page-end-of-life.png)

Elsewhere:

* The **Assets** column of the end-of-support list counts and opens the assets you may view that match an entry.
* The starter dashboard **End of life (EOS/EOL)** counts and lists them
  ([End of life dashboard](../reports/04-end-of-life-dashboard.md)). Dashboard and report charts group assets by
  **Operating system version** (the matched entry, so all spellings of one version together) or by the exact
  **Operating system** text ([Dashboards](../reports/03-dashboards.md)).
* The report **Assets table** has the columns **Operating system**, **End of life** and **End of support date**
  ([Reports and schedules](../reports/05-reports-and-schedules.md)).
* Triage rules can scope assets by **End of life (EOS/EOL)** and **Operating system contains**
  ([Triage rules](../automation/01-triage-rules.md)).

## When the state is worked out

Yaqiz works out the end-of-life state, and brings the finding in line:

* when the operating system of an asset changes, by hand or by a scan;
* when an entry of the end-of-support list is added, changed, switched off or deleted;
* after every import into the asset;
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
2. Set the operating system of the servers you know with **Inventory › Assets › All** › **Bulk edit…**, or import a
   scan of your servers. Their end-of-life state and findings appear at once.
3. Expect open finding counts to rise by one per end-of-life server, unless a scanner already reports it.

## Related

* [End-of-support list](../administration/04-end-of-support-list.md)
* [End of life dashboard](../reports/04-end-of-life-dashboard.md)
* [Insights](../reports/02-insights.md#end-of-life-findings-and-end-of-life-servers): EOS / EOL filter
* [Risk acceptances](../findings/04-risk-acceptances.md)
* [Organizations and assets](01-introduction.md)
