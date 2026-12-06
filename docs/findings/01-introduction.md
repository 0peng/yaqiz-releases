# Introduction to Findings

[Documentation](../README.md) › [Triage Findings](README.md)

A finding is one vulnerability, weakness or misconfiguration on one asset: a missing patch on srv01.example.com, a
vulnerable library in a web shop, a weak TLS setting on a gateway. This page explains where findings come from, what a
finding page shows and where the findings lists are. To mark findings as False Positive or Risk Accepted, see
[Finding statuses and triage](02-statuses.md). To narrow a list, see [Filters and saved views](06-filters-and-views.md).
To add a finding by hand, see [Creating findings by hand](05-creating-findings.md).

## Where findings come from

Findings come from scanner reports that you import, from connectors that pull from your tools, from CI/CD pipelines
and from people who record them by hand. Yaqiz also creates one finding for each server whose operating system is past
its end of support *(new in 1.1.13)*: see
[Operating system and end of life](../assets/05-operating-system-and-end-of-life.md). When an administrator switches
them on, the software inventory creates one finding per CVE that affects software installed on an asset, found by
**Yaqiz software check** *(new in 1.1.15)*: see
[Software inventory and CVE matching](../assets/07-software-inventory.md#findings-from-software).

Every finding belongs to a test, and every test to an engagement of an asset:
**Organization › Asset › Engagement › Test › Finding**. As each finding arrives, Yaqiz:

1. compares it with the findings already there, so that an issue reported twice is tracked once
   ([Duplicates and deduplication](03-duplicates.md));
2. adds exploit data for its CVEs: the EPSS probability and whether CISA lists it as known exploited (KEV);
3. works out its category, such as **Windows OS** or **Web (servers, CMS, web apps)**, and whether it concerns
   software past its end of life;
4. computes its priority and risk from the severity, the exploit data and the business context of the asset, and sets
   its SLA due date.

## The parts of a finding page

Click a finding's title in any list to open it.

![A finding page with its header, tabs, Threat Intelligence, Locations and Details](../images/finding-detail.png)

**Header.** The breadcrumb shows where the finding lives (**Organization › Asset › Engagement › Test › #id**). Next to
the title are the severity, the status and badges such as **Verified** and **Known exploited**, the tags and when it
was last reviewed. The buttons are **Close** (or **Reopen** on a closed finding), **Edit** and **⋯** (More actions).
Buttons you may not use are not shown. A banner says when the finding is a duplicate, with a link to the original, or
when it is under review.

**Severity, risk and priority.** The **Details** card on the right shows all three:

| Field | What it is |
|---|---|
| **Severity** | Critical, High, Medium, Low or Info, as the tool reported it. Change it with **Edit**. |
| **Risk** | A band, **Urgent**, **Needs Action**, **Medium** or **Low**, with a bar for the 0-100 risk score. |
| **Priority** | The number that lists are sorted by. It grows with exploit evidence, exposure and business context. |

**Priority override** and **Risk override** under **Edit** replace the computed values for one finding. How the
priority is computed is set by administrators: see
[SLAs and prioritization](../administration/03-slas-and-prioritization.md).

**SLA.** **SLA** counts the days left until the **SLA due date**: amber within 7 days, "Due today", then a negative
number in red once the finding is overdue. After the finding is closed, **Within SLA** says whether it was closed in
time.

**Status.** One of Active, Under Review, Mitigated, False Positive, Out Of Scope, Risk Accepted, Duplicate or Inactive;
see [Finding statuses and triage](02-statuses.md).

**Locations.** Every affected URL, host, file or dependency, with its own status (for example **Active** or
**Mitigated**) and the date it was first seen. Click a value to open the location.

**Components and vulnerability IDs.** **Component** names the package and version, **Fix** the version that fixes it
(or "No fix available"), and **Vulnerability IDs** the CVE or other identifiers, each a link to its public page. To see
every finding of one CVE or one component, use the [Vulnerability Explorer](07-vulnerability-explorer.md).

**EPSS and KEV.** The **Threat Intelligence** card shows the **EPSS probability (30 days)** with its percentile, whether
the CVE is **Listed** in **CISA KEV** (with the federal due date), the **Exploit maturity** and the **Reachability**.
Before the first enrichment run it says "No enrichment data yet".

**Category and end of life.** **Category** says what the finding is about (marked **set by hand** when someone chose
it). **End of life (EOS/EOL)** reads "Yes: end-of-life / end-of-support software" for findings about software past its
vendor support. A finding on an end-of-life server that is about something else is not marked; the filter **On
end-of-life server (EOS/EOL)** finds those *(new in 1.1.14)*
([Filters and saved views](06-filters-and-views.md#end-of-life-and-category)).

**Age.** The **Age** of a finding, in days, is counted as your administrator set it under **Settings › Risk & Matching
› Vulnerability Aging** *(new in 1.1.14)*: by default from the discovered date to today, or to its closing date for a
closed finding ([Vulnerability aging methodology](../administration/08-vulnerability-aging.md)).

**Notes.** Type a note and click **Add note**. Mention a colleague with @username to alert them; tick **Private: only
you (the author) can see it** to keep a note to yourself. Notes typed when closing a finding appear here too.
*(New in 1.1.19)* Choose a **Note type** when your administrator has set some up. The pencil next to a note edits it
(permission *note.edit*: Writer and above) and the bin deletes it after asking (*note.delete*: Maintainer and above).
A note type marked **Single** allows one note of that type per finding; one marked **Mandatory** asks for a note of
that type before the finding is closed, marked a false positive or put out of scope
([Note types](../administration/07-system-settings.md#data-model)).

**Files.** Attach evidence, up to 50 MB per file (documents, images, reports and archives), and click **Upload**. A file
name may be up to 255 bytes long (in UTF-8, for example 140 Arabic letters); a longer one is refused with a message.
*(New in 1.1.19)* The bin next to a file deletes it after asking (permission *finding.edit*).

**History.** **Status changes** (from, to, when, who and the source, such as import, bulk or rule), **Field changes**
and **Imports**.

**Duplicates panel.** **Duplicate & Similar Findings** has two tabs: **Duplicate cluster** lists the original and its
duplicates, **Similar findings** lists findings that look alike. See [Duplicates and deduplication](03-duplicates.md).

The other tabs hold the **Description**, **Mitigation**, **Mitigation Policy** (your organization's standard guidance),
**Impact**, **References** and **Steps to Reproduce**, plus **Request / Response** when the tool recorded HTTP traffic.
Cards on the right show the **Risk acceptance** and the issue tracker **Tickets** of the finding, when it has them.

## The findings lists

| Where | What it lists |
|---|---|
| **Inventory › Findings › Open** | Open (actionable) findings: active, not closed, accepted or duplicate |
| **Inventory › Findings › Mitigated** | Findings closed as fixed |
| **Inventory › Findings › Risk Accepted** | Findings whose risk was accepted |
| **Inventory › Findings › All** | Every finding you may see |
| **Inventory › Findings › Groups** | Finding groups: findings bundled for joint triage and tickets |
| **Overview › My Work** | Your assigned findings, reviews and risk acceptances waiting for you |
| An asset, engagement or test page | The findings of that object, with the same filters |

Lists are sorted by priority, highest first; a click on the **Age** heading sorts by age, as the aging methodology
counts it *(new in 1.1.14)*. Above the table, one button per severity shows its count and filters the list. **Keyword
search**, **Add filter**, **Columns** and **Export** (CSV, XLSX or JSON, up to 50,000 findings) work as described in
[Filters and saved views](06-filters-and-views.md). **Columns** adds **Asset type** *(new in 1.1.15)*. **My Work** also offers shortcuts such as **My open findings** and
**Unassigned urgent findings**.

![Open findings list with severity buttons, filter chips and selected rows](../user-guide/images/04-findings-list.png)

A number or chart on Home, on an Insights page or on a dashboard opens this list with exactly the findings it counted;
see [Home and posture](../reports/01-home-and-posture.md).

## Common ways to work with findings

* **New urgent findings first.** Open **Inventory › Findings › Open**: it is already sorted by priority. Add the
  filter **Risk** set to **Urgent**, assign the findings or open tickets for them.
* **By deadline.** Filter by **Outside of SLA**, or **SLA days remaining ≤** `7`, to fix what is overdue or due soon.
* **By team.** Use **Owned by group ID**, or the team queue on **My Work**, so each team sees its own work.
* **By vulnerability.** Start from the [Vulnerability Explorer](07-vulnerability-explorer.md) or **Act › Root Causes**:
  one upgrade can close many findings.
* **By new threats.** Check [Advisories](08-advisories.md) for new exploited vulnerabilities that affect you.
* **Let rules do the routine.** Assign owners, open tickets and send messages with
  [Triage Engine rules](../automation/01-triage-rules.md).

## Related

* [Finding statuses and triage](02-statuses.md)
* [Duplicates and deduplication](03-duplicates.md)
* [Filters and saved views](06-filters-and-views.md)
* [Organizations and assets](../assets/01-introduction.md)
* [Issue trackers](../connectors/03-issue-trackers.md)
