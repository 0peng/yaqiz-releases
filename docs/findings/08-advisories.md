# Advisories

[Documentation](../README.md) › [Triage Findings](README.md)

An advisory is a public notice about a vulnerability: a new CVE, a vulnerability exploited in the wild (often the first
sign of a zero-day) or a vendor's security advisory. **Respond › Advisories** collects them from advisory feeds, shows
which of your open findings each one affects and which match your watchlist, and lets you mark them as reviewed. This page
covers the user side: reading the page, going from an advisory to your findings, reviewing and alerts. Choosing the
feeds and keeping the watchlist is an administrator task, see
[System settings](../administration/07-system-settings.md).
To see the vulnerabilities your findings already carry, use the [Vulnerability explorer](07-vulnerability-explorer.md).

## Where advisories come from

Yaqiz polls its advisory feeds every hour. By default these are **CISA KEV** (the catalog of known exploited
vulnerabilities), **NVD** (every new CVE) and the **GitHub Advisory Database**, plus the RSS feeds your administrator
turned on or added, for example a vendor's security advisories. The **watchlist** names the products, vendors and
keywords that matter to you, such as `FortiOS` or `Windows Server 2016`.

Advisories are public information, so everyone sees the same list. What differs from one person to the next is which of
their findings an advisory affects. With the permission "Edit system settings", **Feeds and watchlist** at the top of
the page opens the feed settings.

![Advisories page with summary tiles, tabs and CISA KEV entries](../user-guide/images/04-advisories.png)

## Read the page

1. **Tiles.** **New this week** (with the total below), **Exploited this week** (added to CISA KEV), **Watchlist
   matches this week**, **Affecting your findings** (advisories with a CVE of an open finding you can see) and **Not
   reviewed**. Click a tile to open the matching list. *(New in 1.1.23)* The **Advisories** numbers of the
   **Snapshot** card on Home open this page too: **Affecting your findings**, **Of those, not reviewed** and
   **Watchlist matches not reviewed** ([Snapshot](../reports/01-home-and-posture.md#snapshot)).
2. **Tabs.**
   * **All**: every advisory, newest first.
   * **Exploited (KEV)**: the CISA KEV entries, and advisories of other feeds for a CVE in the KEV catalog.
   * **Matches watchlist**: advisories that name a watchlist term as a whole word in their title, summary or products.
   * **Affects my findings**: advisories with a CVE that an open finding you can see carries.
   * **Not reviewed**: advisories nobody has marked as reviewed yet.
3. **Search and filters.** Type in **Search title, summary, CVE**, or click **Add filter** for **Severity**, **Source
   type**, **Published from** and **Published to**. Click the **Published**, **CVSS** or **EPSS** heading to sort.
4. **Rows.** The **ID** (a link to the advisory's web page), the **Title** with the products it names, **Severity**,
   **CVSS**, **EPSS**, **Exploited** (a **KEV** badge), **Watchlist** (the matching terms), **Affects**, the **Source**
   feed and **Reviewed**. CISA KEV entries have no severity or CVSS score of their own: their severity shows
   **Unknown**.

Click a row to open the advisory in a panel on the right: its summary, **Source**, **Published**, **First seen**,
**CVSS** with the vector, **EPSS**, **CWE** and **Known exploited**; for a CISA KEV entry also the **KEV date**, the
**Required action** and its **Due date**; then the **CVEs**, **Products** and **References**. **Open advisory** opens
its web page.

## From an advisory to your findings

Yaqiz compares the CVEs of each advisory with the vulnerability IDs of the open findings you may see.

1. When some match, **Affects** shows how many, for example **6 findings on 6 assets**, and the panel repeats it:
   "Affects 6 findings on 6 assets that you can see."
2. Click the count, or **Open findings** in the panel. The findings list opens with the filters **Vulnerability ID
   (exact)** and **Open (actionable)** set.
3. Assign, ticket, close or accept those findings as usual, or *(new in 2.2.2)* add the control that stops the attack
   ([Controls](09-controls.md)). Each CVE under **CVEs** in the panel opens the open findings of that CVE alone.

The counts include only the findings you may see, so a colleague in another team can see other numbers for the same
advisory. An advisory about a product you run, with no finding yet, is a reason to scan that product: see
[Introduction to uploading](../import/01-introduction.md).

## Mark an advisory reviewed

When you have checked an advisory, for example found that you do not run the product, click **Mark reviewed** in its
row or panel. It then shows **Reviewed** for everyone, with who reviewed it and when, and leaves the **Not reviewed**
tab. Click **Reviewed** to take it back.

Marking needs the permission "Edit system settings" or a global role that may edit findings, such as Analyst. Others
see **Reviewed** or **Not reviewed** only.

## Alerts about new advisories

To hear about new advisories without opening the page, subscribe under **Settings › Notifications › My alerts** to:

* **New exploited vulnerability (CISA KEV)**: a new entry in the CISA catalog;
* **New advisory matching the watchlist**;
* **New advisory affecting your findings**: comes only when you can see at least one affected finding, and counts
  only those.

Choose **In-app alert**, **Email** or both, and click **Save**. If your sidebar has no **Settings** section, open the
address `/settings/notifications` of Yaqiz, for example `https://vm.example.com/settings/notifications`: **Ctrl K**
does not list the **Settings** pages for you either. A feed's first successful poll fills the list without
alerts, and more than 10 advisories for the same event in one poll arrive as one summary. Administrators can also send
these events to Slack, Teams, email and webhooks; see [Notifications](../connectors/04-notifications.md).

*(New in 2.2.2)* One alert comes without a subscription. When a vulnerability that a control covers is added to the CISA
catalog, the people who asked for the control and approved it get "Check control: …", because the control may not stop
the attack that is used now ([Controls](09-controls.md#when-attackers-start-to-use-the-vulnerability)).

## When the page is empty

**No advisories yet** means no feed has delivered anything so far. The feeds are polled every hour, and the server must
be able to reach them. Ask your administrator to check **Last poll** under **Settings › Risk & matching › Advisory
feeds**. *(Since 1.1.21)* Without a valid license Yaqiz is view only and the feeds are not polled; they start again on
their own once a license is installed ([License](../administration/05-license.md#view-only)).

## Related

* [Vulnerability explorer](07-vulnerability-explorer.md)
* [Filters and saved views](06-filters-and-views.md)
* [System settings](../administration/07-system-settings.md): advisory feeds and the watchlist
* [Notifications](../connectors/04-notifications.md)
