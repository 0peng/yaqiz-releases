# End-of-support list

[Documentation](../README.md) › [Administration](README.md)

*(New in 1.1.13.)* The end-of-support list, under **Settings › Risk & matching › End of support (EOS/EOL)**, names
operating systems and the day their vendor stops supporting them. Yaqiz compares the operating system of every asset
with this list: an asset whose operating system matches an enabled entry is end of life from that day on, and gets one
"Unsupported operating system" finding. This page explains the built-in entries, how to add entries for firmware and
appliances, how to change a date or a severity, how to switch an entry off, and how to test what a text matches. How an
asset gets its operating system, and where end-of-life servers show up, is described in
[Operating system and end of life](../assets/05-operating-system-and-end-of-life.md) and the
[End-of-life dashboard](../reports/04-end-of-life-dashboard.md).

## Who may see and change it

* The page is in the **Settings** section, which superusers and holders of any configuration permission see.
* Changing it needs **Edit system settings** (`config.settings`). Others read "You can view this configuration, but
  changing it requires `config.settings` permission."
* Every signed-in user may read the list through the API (`GET /api/v3/end-of-support/`); changes need
  `config.settings` there too.

## The page

![End of support page: an operating system check and the Windows Server entries](../images/admin-end-of-support.png)

Above the list, **Check an operating system** tests a text (see below). Each row of the list shows:

* **Operating system**: the entry's name, a **Built-in** or **Added** badge, a **Disabled** badge when it is switched
  off, and its pattern in small type;
* **End of support**: the date, in red once it has passed, otherwise with "in N days"; "changed (built-in: …)" when
  you changed the date of a built-in entry;
* **Finding severity**: the severity of the findings it creates;
* **Assets**: how many assets match it, and how many of them are end of life. Click the number to open
  **Scope › Assets** filtered to those assets;
* **Reference**: a link to the vendor's lifecycle page.

Use the search box above the table to filter the entries by name or pattern.

## Built-in entries

Yaqiz ships 31 entries with the vendors' dates *(28 before 2.2.5)*:

| Operating systems | End of support |
|---|---|
| Windows Server 2003, Windows Server 2003 R2 | 14 Jul 2015 |
| Windows Server 2008, Windows Server 2008 R2 | 14 Jan 2020 |
| Windows Server 2012, Windows Server 2012 R2 | 10 Oct 2023 |
| Windows Server 2016 | 12 Jan 2027 |
| Windows XP; Windows Vista; Windows 7 | 8 Apr 2014; 11 Apr 2017; 14 Jan 2020 |
| Windows 8.1; Windows 10 | 10 Jan 2023; 14 Oct 2025 |
| CentOS 6; CentOS 7; CentOS Linux 8; CentOS Stream 8 | 30 Nov 2020; 30 Jun 2024; 31 Dec 2021; 31 May 2024 |
| Red Hat Enterprise Linux 5; 6; 7 | 31 Mar 2017; 30 Nov 2020; 30 Jun 2024 |
| Ubuntu 14.04 LTS; 16.04 LTS; 18.04 LTS; 20.04 LTS | 30 Apr 2019; 30 Apr 2021; 31 May 2023; 31 May 2025 |
| Debian 8 (jessie); Debian 9 (stretch); Debian 10 (buster) | 30 Jun 2020; 30 Jun 2022; 30 Jun 2024 |
| Debian 11 (bullseye) *(new in 2.2.5)* | 31 Aug 2026 |
| Amazon Linux 2 *(new in 2.2.5)* | 30 Jun 2026 |
| Oracle Linux 7 *(new in 2.2.5)* | 31 Dec 2024 |
| SUSE Linux Enterprise Server 11; 12 | 31 Mar 2019; 31 Oct 2024 |

* The dates are the end of extended support for Windows, of the maintenance phase for Red Hat Enterprise Linux and
  CentOS, of standard support for Ubuntu LTS, of long-term support for Debian, of general support for SUSE Linux
  Enterprise Server, and of premier support for Oracle Linux. Paid extensions are not counted: record a server covered by
  one with a [risk acceptance](../findings/04-risk-acceptances.md) on its end-of-life finding.
* *(New in 2.2.5)* The upgrade to 2.2.5 adds the three new entries. Servers with one of these systems get an end-of-life
  finding with the next daily check, within a day after the upgrade. On the server,
  `docker compose exec api python manage.py recompute_end_of_life` does it at once. "Amazon Linux 2" does not match
  Amazon Linux 2023. If you pay the maker for longer support for all these servers, you can also [change the day of the
  entry](#change-a-date-or-the-severity) or [switch it off](#disable-or-delete-an-entry).
* Windows Server 2016 is still supported; its servers are flagged on 12 January 2027. Windows 10 does not match LTSC
  or LTSB editions or server builds.
* Every built-in entry creates High findings by default.
* Built-in entries cannot be deleted, renamed or given another pattern. A missing built-in entry is created again when
  Yaqiz starts. A later release that corrects a built-in date changes it only where you have not changed it yourself.

## How matching works

* A **pattern** is a regular expression, not case-sensitive, searched anywhere in the asset's operating system as
  scanners write it, for example "Microsoft Windows Server 2008 R2 Standard Service Pack 1", "Windows 2008 R2
  Enterprise 64 bit Edition", "CentOS Linux 7 (Core)" or "Ubuntu 18.04.6 LTS".
* When several enabled entries match, your own entries win over built-in ones, then the entry that matches the longest
  text, then the name.
* An asset is end of life when its operating system matches an enabled entry whose date is today or earlier. When the
  date is still ahead, the asset shows "Supported until …".
* Yaqiz works the state out again when an asset's operating system changes, when an entry is added, changed, disabled
  or deleted (in the background, within moments), after every upload into an asset, and once a day as dates pass. On
  the server, `docker compose exec api python manage.py recompute_end_of_life` does it at once
  ([Server commands](../support/01-server-commands.md)).

## Check an operating system

1. In **Check an operating system**, type the operating system as a scan reports it, for example
   `Microsoft Windows Server 2012 R2 Standard`.
2. Read the result next to it:
   * the entry and "end of life since …" in red, for example "Windows Server 2012 R2: end of life since Oct 10,
     2023" (dates follow your browser's language settings);
   * the entry and "supported until …" in green, when the date is still ahead;
   * "Not matched: no enabled entry matches."

Nothing is saved. On the server, `recompute_end_of_life --check "Windows Server 2012 R2 Standard"` prints the same.

## Add an entry for firmware or an appliance

The built-in list covers common server and desktop operating systems. Add your own entries for network firmware,
appliances and other systems that your scans report.

1. Click **New entry**.
2. **Operating system**: the name of the entry, as it should appear in finding titles, for example
   `ExampleNet Switch OS 2`.
3. **Pattern**: a regular expression that finds it in the asset's operating system, for example
   `examplenet[\s_-]*switch[\s_-]*os[\s_-]*2(?![0-9])`. `[\s_-]*` allows spaces, underscores or hyphens between words;
   `(?![0-9])` keeps version 2 from matching 20.
4. **End of support**: the vendor's date; the asset is end of life from this day on.
5. **Severity of the finding**: **Critical**, **High** (the default), **Medium** or **Low**.
6. **Reference URL**: the vendor's lifecycle page (http or https).
7. Keep **Enabled** ticked and click **Create entry**.
8. Test the pattern with **Check an operating system**, using the text from an asset's operating system.

Your entries are matched before the built-in ones, so an entry of your own also overrides a built-in entry for a special
build. A pattern is refused when it is not a valid regular expression, when it matches empty text ("The pattern matches
empty text, so it would match every operating system.") or when it can take too long to match ("…nested repetition
such as (a+)+; simplify it.").

An asset is matched only when it has an operating system: from a scan that reports it, or set by hand
([Operating system and end of life](../assets/05-operating-system-and-end-of-life.md)).

The findings of your own entries get a category like every finding, worked out from their title: **Windows OS** for
a Windows name, usually **Unix / Linux OS** for any other. For network firmware, choose **Network / hardware** with
**Edit** on the finding (or **Bulk actions › Bulk edit (severity, category, EOL)…**, called **Edit severity /
plan…** before 1.1.24); a category chosen by hand is kept.

## Change a date or the severity

1. Click the entry, or choose **Edit** in its **⋯** menu. The **Edit entry** dialog opens.
2. Change **End of support** or **Severity of the finding**. For a built-in entry, only these two and **Enabled** can be
   changed; the dialog says so.
3. Click **Save changes**.

A date that is still ahead makes the matching assets supported again: their end-of-life findings are closed with a
note that names the entry and its new date ("… is now supported until …"). A new severity is applied to the open
end-of-life findings of the entry, and their priority and SLA follow. To cover servers with paid extended support,
prefer a [risk acceptance](../findings/04-risk-acceptances.md) to a later date: it keeps the decision on record.

## Disable or delete an entry

* **Disable**: choose **Disable** in the entry's **⋯** menu (or untick **Enabled**). A disabled entry matches nothing:
  its end-of-life findings are closed. **Enable** switches it back on. Use this for a built-in entry you do not want.
* **Delete**: only your own entries; for a built-in entry the menu shows "Built-in: disable it instead". Assets that
  match only the deleted entry are no longer end of life, and their end-of-life findings are closed.

End-of-life findings that are risk accepted, false positive or out of scope are never changed by these actions.

## What an end-of-life asset gets

* The **End of life** badge with its end-of-support date on the asset and in **Scope › Assets**.
* One finding, for example "Unsupported operating system: Windows Server 2008 R2 (end of support 14 Jan 2020)", with
  the severity of the entry, flagged **End of life (EOS/EOL)**, in the scan "Operating system end of support" of the
  assessment "Yaqiz end-of-life check". Its scanner is "Yaqiz end-of-life check".
* *(New in 1.1.24)* An owner for that finding, as for any new vulnerability: by default the server owner of the asset
  ([Vulnerability routing](10-vulnerability-routing.md)). *(Changed in 1.1.28)* Only an owner who can see the asset
  takes it; otherwise the team chosen under **If nobody can take it** does, or the finding gets no owner.
* No second finding when a scanner already reports the same end-of-life operating system: the Yaqiz finding is then a
  duplicate of the scanner's.

So open finding counts rise by one per end-of-life server once its operating system is known. The finding closes by
itself when the operating system is upgraded or cleared, and opens again if the server becomes end of life again.

## Related

* [Operating system and end of life](../assets/05-operating-system-and-end-of-life.md)
* [End-of-life dashboard](../reports/04-end-of-life-dashboard.md)
* [Accepted risks](../findings/04-risk-acceptances.md)
* [Playbooks](../automation/01-triage-rules.md): playbooks that act on end-of-life servers and findings
* [Filters and saved views](../findings/06-filters-and-views.md)
