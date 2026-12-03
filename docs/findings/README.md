# Triage Findings

[Documentation](../README.md)

A finding is one vulnerability or weakness on one of your assets. The pages of this section explain how to read a
finding, how to move it to a decision (fixed, false positive, out of scope or accepted risk), how Yaqiz handles
duplicates, and how to find the findings that matter with filters, the Vulnerability Explorer and advisories. They are
written for analysts and asset owners on Yaqiz 1.1.16; what is new in this release is marked *(new in 1.1.16)*.

| Page | What it covers |
|---|---|
| [Introduction to Findings](01-introduction.md) | What a finding is, the parts of a finding page, the findings lists |
| [Finding statuses and triage](02-statuses.md) | Each status and how it is set, reviews, bulk actions, reopening |
| [Duplicates and deduplication](03-duplicates.md) | How duplicates are found, clusters, correcting duplicates |
| [Risk acceptances](04-risk-acceptances.md) | Simple and full risk acceptances, approvals, expiry |
| [Creating findings by hand](05-creating-findings.md) | The **New Finding** form, its fields, finding templates |
| [Filters and saved views](06-filters-and-views.md) | Filter groups, asset type *(new in 1.1.15)*, yes/no filters, age and aged findings, end-of-life servers, owners, saved views |
| [Vulnerability Explorer](07-vulnerability-explorer.md) | Findings grouped by vulnerability, root cause and component; counts that open their findings and the endpoint vulnerabilities *(new in 1.1.16)* |
| [Advisories](08-advisories.md) | New CVEs and exploited vulnerabilities, the watchlist, affected findings |

New to triage? Read the introduction, then [Finding statuses and triage](02-statuses.md) and
[Filters and saved views](06-filters-and-views.md).

New in 1.1.16: every count in the **Vulnerability Explorer** opens the findings it counts, and **Assets affected** can
be shown from **Columns**. **Inventory › Endpoints › Vulnerabilities** is the same page for your endpoints, sorted by
the number of endpoints affected ([Endpoints](../assets/08-endpoints.md#inventory--endpoints--vulnerabilities)).

New in 1.1.15: the filter **Asset type (endpoint, server …)** on **Findings** and in the **Vulnerability Explorer**
keeps the findings of servers, endpoints or any other asset type, and the column **Asset type** shows it. When an
administrator switches on findings from software, the software inventory adds one finding per CVE that affects
software installed on an asset, found by **Yaqiz software check**
([Software inventory and CVE matching](../assets/07-software-inventory.md#findings-from-software)).

New in 1.1.14: the **Age** of a finding follows the aging methodology your administrator sets, the list sorts by age,
and the filters **Aged (past the aging threshold)** and **On end-of-life server (EOS/EOL)** are new; the filter about
end-of-life software is now called **End-of-life software (EOS/EOL)**. A superuser who requested a risk acceptance can
no longer approve it while **Block self-approval** is on.

## Related sections

* How findings get into Yaqiz: [Introduction to importing](../import/01-introduction.md)
* The assets that findings belong to: [Organizations and assets](../assets/01-introduction.md)
* Servers past end of support: [Operating system and end of life](../assets/05-operating-system-and-end-of-life.md)
* Workstations and laptops: [Endpoints](../assets/08-endpoints.md)
* Rules that do the routine triage for you: [Automation & API](../automation/README.md)
* Deadlines and priorities: [SLAs and prioritization](../administration/03-slas-and-prioritization.md)
* Counting findings over time: [Insights](../reports/02-insights.md), and how old they are:
  [Vulnerability aging](../reports/07-vulnerability-aging.md)
* Every filter key, for scripts and dashboards: [Filter queries](../support/02-filter-queries.md)
