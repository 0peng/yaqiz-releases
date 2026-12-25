# Introduction to Findings

[Documentation](../README.md) › [Triage Findings](README.md)

A finding is one vulnerability, weakness or misconfiguration on one asset: a missing patch on srv01.example.com, a
vulnerable library in a web shop, a weak TLS setting on a gateway. This page explains where findings come from, what a
finding page shows and where the findings lists are. To mark findings as False positive or Risk accepted, see
[Finding statuses and triage](02-statuses.md). To lower the risk of a finding because something blocks the attack, see
[Controls](09-controls.md) *(new in 2.2.2)*. To narrow a list, see [Filters and saved views](06-filters-and-views.md).
To add a finding by hand, see [Creating findings by hand](05-creating-findings.md).

## Where findings come from

Findings come from scanner reports that you upload, from connectors that pull from your tools, from CI/CD pipelines
and from people who record them by hand. Yaqiz also creates one finding for each server whose operating system is past
its end of support *(new in 1.1.13)*: see
[Operating system and end of life](../assets/05-operating-system-and-end-of-life.md). When an administrator switches
them on, the software inventory creates one finding per CVE that affects software installed on an asset, found by
**Yaqiz software check** *(new in 1.1.15)*: see
[Software inventory and CVE matching](../assets/07-software-inventory.md#findings-from-software).

Every finding belongs to a scan, and every scan to an assessment of an asset:
**Organization › Asset › Assessment › Scan › Finding**. As each finding arrives, Yaqiz:

1. compares it with the findings already there, so that an issue reported twice is tracked once
   ([Duplicates and deduplication](03-duplicates.md));
2. adds exploit data for its CVEs: the EPSS probability and whether CISA lists it as known exploited (KEV);
3. works out its category, such as **Windows OS** or **Web (servers, CMS, web apps)** ([Categories](#categories)),
   whether it concerns software past its end of life, and *(new in 2.2.0)* whether its vulnerable code can be reached;
4. computes its priority and risk from the severity, the exploit data, the reachability and the business context of the
   asset, and sets its SLA due date. *(New in 2.2.2)* When an approved control of the asset covers its vulnerabilities,
   the risk is lower from the start ([Controls](09-controls.md));
5. *(new in 1.1.24)* gives it an owner by its category: the server owner or the application owner of its asset, or a
   team ([Vulnerability routing](../administration/10-vulnerability-routing.md)). Playbooks run after that and win.

## The parts of a finding page

Click a finding's title in any list to open it.

![A finding page with its header, tabs, Threat Intelligence, Footprint and Details](../images/finding-detail.png)

**Header.** The breadcrumb shows where the finding lives (**Organization › Asset › Assessment › Scan › #id**). Next to
the title are the severity, the status and badges such as **Confirmed**, **Known exploited** and *(new in 2.2.2)*
**Control in place**, the tags and when it was last reviewed. The buttons are **Close** (or **Reopen** on a closed
finding), **Edit** and **⋯** (More actions). Buttons you may not use are not shown. A banner says when the finding is a
duplicate, with a link to the original, or when it is in review. *(New in 2.1.0)* Another says when it is waiting for a
retest, and from whom, or that the last retest failed ([Retest a fix](02-statuses.md#retest-a-fix)).

**Severity, risk and priority.** The **Details** card on the right shows all three:

| Field | What it is |
|---|---|
| **Severity** | Critical, High, Medium, Low or Info, as the tool reported it. Change it with **Edit**. |
| **Risk** | A band, **Urgent**, **Needs action**, **Medium** or **Low**, with a bar for the 0-100 risk score. *(New in 2.2.2)* While a control lowers it, the line below says so, for example "Urgent without the control". |
| **Priority** | The number that lists are sorted by. It grows with exploit evidence, exposure and business context. |

**Priority override** and **Risk override** under **Edit** replace the computed values for one finding. *(New in 2.2.2)*
A control lowers the risk until an end date, after a second person has approved it ([below](#controls-new-in-222)). How
the priority is computed is set by administrators: see
[SLAs and prioritization](../administration/03-slas-and-prioritization.md). *(New in 2.2.0)* The API says what each
factor added to the priority of a finding
([Why a finding has its priority](../administration/03-slas-and-prioritization.md#why-a-finding-has-its-priority)).

**SLA.** **SLA** counts the days left until the **SLA due date**: amber within 7 days, "Due today", then a negative
number in red once the finding is overdue. After the finding is closed, **Within SLA** says whether it was closed in
time. *(Changed in 2.2.0)* When your administrator has switched SLA alerts on, one goes out 14, 7 and 1 days before the
due date and one when it has passed: to the owner team or, when the finding has none, to the people who subscribed
([SLA alerts](../administration/03-slas-and-prioritization.md#sla-alerts)).

**Status.** One of Open, In review, Fixed, False positive, Out of scope, Risk accepted, Duplicate or Inactive;
see [Finding statuses and triage](02-statuses.md).

**Footprint.** Every affected URL, host, file or dependency, with its own status (for example **Open** or **Fixed**)
and the date it was first seen. Click a value to open the location.

**Libraries and vulnerability IDs.** **Library** names the package and version, **Fix** the version that fixes it
(or "No fix available"), and **Vulnerability IDs** the CVE or other identifiers, each a link to its public page. To see
every finding of one CVE or one library, use the [Vulnerability explorer](07-vulnerability-explorer.md).

**EPSS and KEV.** The **Threat Intelligence** card shows the **EPSS probability (30 days)** with its percentile, whether
the CVE is **Listed** in **CISA KEV** (with the federal due date), the **Exploit maturity** and the **Reachability**.
Before the first enrichment run it says "No enrichment data yet".

**Reachability.** Whether the vulnerable code can be reached: **Reachable runtime**, **Reachable static**, **Potentially
reachable**, **Unreachable** or **Unknown**. *(New in 2.2.0)* Yaqiz fills it in when an upload or a connector creates
the finding: from the report file, when the scanner analyzes it (Snyk, Semgrep, Black Duck and govulncheck can), or from
a tag such as `reachable` or `unreachable`. When neither says anything, a finding on an **Internet accessible** asset is
**Potentially reachable**, and any other is **Unknown**. A reachable finding gets a higher priority, an unreachable one
a lower priority ([Reachability](../administration/03-slas-and-prioritization.md#reachability)). **Edit › Reachability**
sets it by hand, and later uploads keep it. The **Threat Intelligence** card shows it only next to exploit data: for a
finding without any, look under **Edit**.

<a name="controls-new-in-222"></a>

**Controls.** *(New in 2.2.2)* Once somebody has asked for a control on the finding, the card **Controls** below the
tabs lists what protects the asset from the attack, for example "WAF in front of Payment Gateway": what it does
(**Blocks the attack** or **Makes the attack harder**), its proof, until when, who approved it, and why it has no effect
when it has none. The line at the bottom compares the risk without and with the control. Requests that wait for approval
are listed too, and controls that ended in the last 30 days. To ask for the first one, choose **⋯ › Add control…**. The
finding stays open until it is fixed ([Controls](09-controls.md)).

**Category and end of life.** **Category** says what the finding is about (marked **set by hand** when someone chose
it). **End of life (EOS/EOL)** reads "Yes: end-of-life / end-of-support software" for findings about software past its
vendor support. A finding on an end-of-life server that is about something else is not marked; the filter **On
end-of-life server (EOS/EOL)** finds those *(new in 1.1.14)*
([Filters and saved views](06-filters-and-views.md#end-of-life-and-category)). *(New in 1.1.24)* **Edit › End of life
(EOS/EOL)** sets it by hand: **Automatic** (with the value worked out now), **Yes** or **No**. As the field's hint
says, "Yes or No stays on later uploads; Automatic works it out from the title." A value set by hand is marked **set by
hand**, and the **End of life** filter, the EOL badge and the dashboards follow it.

**Assignee and owner team.** **Assignee** is the person who works on the finding; **Owner team** is the group
responsible for it. Change them with **Edit**. *(New in 1.1.24)* **Owner set** says how the owner was set: "Routed:
Server owner of srv01.example.com" when Yaqiz routed it by its category, or "Set by hand". An owner set by hand, on
this page, with **Bulk actions › Assign…** or by a playbook, is never changed by routing. The assignee and the owner
team must be able to see the finding, and a closed finding cannot get a new one: otherwise **Save** is refused, for
example with "The team Database team has no access to this finding. Give it access to the asset first."
([Vulnerability routing](../administration/10-vulnerability-routing.md#how-a-vulnerability-got-its-owner)). *(Since
2.0.3)* They must also be among the people and teams you may look up
([Assign](02-statuses.md#assign-assignee-and-owner-team)).

![The Details card of a finding: Assignee Not specified, Owner team Server team, Owner set Routed: Server owner of
srv01.example.com](../images/finding-owner-set.png)

**Age.** The **Age** of a finding, in days, is counted as your administrator set it under **Settings › Risk & matching
› Vulnerability aging** *(new in 1.1.14)*: by default from the discovered date to today, or to its closing date for a
closed finding ([Vulnerability aging methodology](../administration/08-vulnerability-aging.md)).

**Notes.** Type a note and click **Add note**. Mention a colleague to alert them: *(changed in 2.0.1)* type **@** and
Yaqiz suggests the people you can mention and inserts the one you pick, so the mention reaches a real user, who is
notified; service accounts, such as scanners that only file findings, are not suggested. Tick **Private: only you (the
author) can see it** to keep a note to yourself. Notes typed when closing a finding appear here too.
*(New in 1.1.19)* Choose a **Comment type** when your administrator has set some up. The pencil next to a note edits it
(permission *note.edit*: Analyst and above) and the bin deletes it after asking (*note.delete*: Maintainer and above).
A comment type marked **Single** allows one note of that type per finding; one marked **Mandatory** asks for a note of
that type before the finding is closed, marked a false positive or put out of scope
([Comment types](../administration/07-system-settings.md#lists--fields)).

**Files.** Attach evidence, up to 50 MB per file (documents, images, reports and archives), and click **Upload**. A file
name may be up to 255 bytes long (in UTF-8, for example 140 Arabic letters); a longer one is refused with a message.
*(New in 1.1.19)* The bin next to a file deletes it after asking (permission *finding.edit*).

**History.** **Status changes** (from, to, when, who and the source, such as import, bulk, rule or *(since 2.1.0)*
retest), **Field changes** and **Uploads**.

**Duplicates panel.** **Duplicate & Similar Findings** has two tabs: **Duplicate cluster** lists the original and its
duplicates, **Similar findings** lists findings that look alike. See [Duplicates and deduplication](03-duplicates.md).

The other tabs hold the **Description**, **How to fix**, **Fix guidance** (your organization's standard guidance),
**Impact**, **References** and **How to reproduce**, plus **Request / Response** when the tool recorded HTTP traffic.
Cards on the right show the **Accepted risk** and the issue tracker **Tickets** of the finding, when it has them.
*(New in 1.1.19)* The **Custom fields** card shows the fields your administrator set up under **Settings › Lists &
fields › Custom fields**, when one of them is filled in; change them with **Edit**
([Lists & fields](../administration/07-system-settings.md#lists--fields)).

## Categories

Every finding gets one category, worked out from its title, its library, the scanner's own category, the operating
system of its host and the kind of scanner. **Edit › Category** sets it by hand; **Automatic** works it out again.

| Category | Covers |
|---|---|
| **Windows OS**, **Unix / Linux OS** | The operating system: Windows updates, Remote Desktop, the Linux kernel, OpenSSH, Samba … |
| **Application** | Your own applications: the findings of code and package scanners (SAST, SCA, secrets, IaC, container scans), and libraries and frameworks such as Log4j, Spring, Struts, ASP.NET, npm, PyPI, Maven and NuGet |
| **Software** *(new in 1.1.24)* | Installed programs: browsers, Java runtimes, .NET, Office, Adobe, archivers, remote-access and collaboration tools |
| **Web (servers, CMS, web apps)** | Web servers such as Apache, nginx, IIS and Tomcat, content management systems, and web flaws such as XSS and SQL injection |
| **Database** | Database servers such as SQL Server, MySQL, PostgreSQL, Oracle Database, MongoDB and Redis |
| **Network / hardware** | Network devices and their firmware, management boards, printers |
| **TLS & configuration** | Certificates, ciphers and protocols, and service settings such as SMB signing, SNMP and default passwords |
| **Other** | Everything else |

*(New in 1.1.24)* **Software** was split out of **Application**. For an **Application** finding, the kind of scanner
wins: an OpenJDK finding of a container scan is **Application**, while Java installed on a server is **Software**. The
upgrade moves existing **Application** findings that are installed programs to **Software**; a category set by hand is
kept. The category decides who owns a new finding
([Vulnerability routing](../administration/10-vulnerability-routing.md#the-defaults)).

## The findings lists

| Where | What it lists |
|---|---|
| **Findings › Fix first** *(new in 2.1.0)* | The open findings in the order to fix them: by risk level, from Urgent to Low, and within a level by SLA date *(changed in 2.2.2)* |
| **Findings › Open** | Open (actionable) findings: not closed, accepted or duplicate |
| **Findings › Fixed** | Findings closed as fixed |
| **Findings › Risk accepted** | Findings whose risk was accepted |
| **Findings › All** | Every finding you may see |
| **Findings › Bundles** | Bundles: findings bundled for joint triage and tickets. *(Changed in 1.1.26)* Not shown while **Bundles** is turned off under **Settings › System settings** |
| **Workspace › My tasks** | Your assigned findings, and the reviews, accepted risks and controls *(new in 2.2.2)* waiting for you |
| An asset, assessment or scan page | The findings of that object, with the same filters |

Lists are sorted by priority, highest first, except **Fix first**; a click on the **Age** heading sorts by age, as the
aging methodology counts it *(new in 1.1.14)*. Above the table, one button per severity shows its count and filters the
list. **Views** *(new in 2.2.0)*, **Keyword search**, **Add filter**, **Columns** and **Export** (CSV, XLSX or JSON, up
to 50,000 findings) work as described in [Filters and saved views](06-filters-and-views.md). **Columns** adds **Asset
type** *(new in 1.1.15)*. *(New in 2.2.2)* A small green shield next to the **Risk** says that a control lowers it:
point at the shield to read the risk without the control. **My tasks** also offers shortcuts such as **My open
findings** and **Urgent findings without an owner**.

*(New in 2.1.0)* **Fix first** opens the **Fix-first worklist**, a list to work from top to bottom. *(Changed in 2.2.2)*
The risk level decides the order: **Urgent** findings come first, then **Needs action**, **Medium** and **Low**. The level
comes from the severity, the exploitation, the exposure and how critical the asset is
([SLAs and prioritization](../administration/03-slas-and-prioritization.md)). A finding with a control in place has the
level that is left with the control ([Controls](09-controls.md)). Within a level the SLA due date decides, the earliest
first, so the longest overdue finding is on top; on the same day the highest risk score. The columns **Risk** and
**SLA** show both. Up to 2.2.1 every finding past its SLA due date came first, whatever its risk. Filters work as in
every list, for example **Owned by group ID (or none)** for the work of your team. A click on a column heading sorts by
that column instead: choose **Fix first** again to go back to the worklist. An **Export** holds the same findings, but
sorted by priority; its column `sla_days_left` tells which are overdue.

![Open findings list with severity buttons, filter chips and selected rows](../user-guide/images/04-findings-list.png)

A number or chart on Home, on a Statistics page or on a dashboard opens this list with exactly the findings it counted;
see [Home and posture](../reports/01-home-and-posture.md). *(New in 1.1.23)* So do the numbers under **Open findings**
in the **Snapshot** card on Home, for example **Critical / High, no owner** (*changed in 1.1.28*: formerly
**Critical / High, unassigned**; [Snapshot](../reports/01-home-and-posture.md#snapshot)).

## Common ways to work with findings

* **From top to bottom.** *(New in 2.1.0)* Open **Findings › Fix first** and start with the first row: the Urgent
  findings, and of these the longest overdue.
* **New urgent findings first.** Open **Findings › Open**: it is already sorted by priority. Add the
  filter **Risk** set to **Urgent**, assign the findings or open tickets for them.
* **By deadline.** Filter by **Outside of SLA**, or **SLA days remaining ≤** `7`, to fix what is overdue or due soon.
* **By team.** Use **Owned by group ID (or none)**, or the team queue on **My tasks**, so each team sees its own
  work. *(New in 1.1.24)* A finding with an owner team or an assignee is owned by them only
  ([Owner and group](../assets/04-owners-and-members.md#owner-and-group-whose-work-is-it)).
* **By vulnerability.** Start from the [Vulnerability explorer](07-vulnerability-explorer.md) or **Respond › Root
  causes**: one upgrade can close many findings.
* **By new threats.** Check [Advisories](08-advisories.md) for new exploited vulnerabilities that affect you.
* **With the lists you need every day.** *(New in 2.2.0)* Save the filters, the columns and the sort order under a name
  with **Views › Save current view…**, for yourself or for your team
  ([Saved views](06-filters-and-views.md#saved-views)).
* **With a second look at the fix.** *(New in 2.1.0)* Before a finding is closed, have a colleague check the fix with
  **⋯ › Request retest** ([Retest a fix](02-statuses.md#retest-a-fix)).
* **With a control until the fix is there.** *(New in 2.2.2)* When something already blocks the attack, for example a
  web application firewall, say so with **⋯ › Add control…**. After the approval, **Fix first** goes by its lower risk,
  so the findings that nothing protects move up ([Controls](09-controls.md)).
* **Let playbooks do the routine.** Assign owners, open tickets and send messages with
  [Playbooks](../automation/01-triage-rules.md).

## Related

* [Finding statuses and triage](02-statuses.md)
* [Controls](09-controls.md)
* [Duplicates and deduplication](03-duplicates.md)
* [Filters and saved views](06-filters-and-views.md)
* [Organizations and assets](../assets/01-introduction.md)
* [Issue trackers](../connectors/03-issue-trackers.md)
