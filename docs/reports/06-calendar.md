# Calendar

[Documentation](../README.md) › [Metrics & Reports](README.md)

**Overview › Calendar** shows assessment schedules and scans on the assets you can see, one month at a time. Use it
to see which pentests and reviews are planned, which pipelines run, and which scans failed. This page explains how to
move through the calendar, what it shows and how to open an entry. Assessments and scans themselves are described in
[Assessments and scans](../assets/03-engagements-and-tests.md).

## What it shows

* **Assessments** as bars from their **Starts** date to their **Ends** date, colored by status. The legend below the
  calendar names **Planned**, **In progress**, **On hold** and **Done**, and **Cancelled** assessments are struck
  through. *(1.1.29)* The statuses Scheduled, Blocked and Waiting for Resource became **Planned** and **On hold**, so
  the legend no longer shows them.
* **Scans** from their start to their end, marked **Scan**, or **Failed scan** for the scans that failed.
* When a week holds more entries than fit, a **+N more** link lists the rest of the day.

Like every page, the calendar shows only the assets you may see. Long assessments, such as a pipeline assessment that
runs all year, are drawn after the short ones of the week, so the short ones stay readable.

## Move through the months

1. Use the arrows (**Previous month**, **Next month**) to change the month, or click **Today** to come back to the
   current month.
2. Use the **Assessments** buttons **Manual** and **Pipeline** to show or hide each assessment type. Both are on by
   default. *(Fixed in 1.1.19)* With both off, turning one back on shows that type only.
3. Switch **Show scans** off to see the assessments only.

Your choices are kept in the page address, so a bookmark opens the calendar the same way. *(1.1.29)* With the scans
hidden the address holds `scans=false`; a bookmark with the earlier `tests=false` still works. *(Fixed in 1.1.19)* A
month that does not exist in the address, such as `month=2026-13`, opens the current month.

## Open an entry

* Point at an entry to see its type, title, asset, status, dates and owner.
* Click a day number to list everything on that day, then click an entry to open its assessment or scan page.

## When the calendar is turned off *(new in 1.1.26)*

An administrator can turn the calendar off for everyone with **Calendar** under **Settings › System settings**
(section **General**, on by default). While it is off, **Overview › Calendar** is not in the menu, the short menu or
the search (Ctrl K), and the page itself, opened from a bookmark, a link or the **Calendar** button of **Inventory ›
Assessments**, says "The calendar is turned off". People who may change system settings get a link to the setting;
everyone else reads "An administrator can turn it on under Settings › System settings." Turning it on brings the
calendar back at once. Before 1.1.26 the switch did nothing
([System settings](../administration/07-system-settings.md)).

## Related

* [Assessments and scans](../assets/03-engagements-and-tests.md)
* [Dashboards](03-dashboards.md): assessments by status or type with the **Assessments** data model.
* [CI/CD pipelines](../automation/02-ci-cd.md): assessments created by pipelines.
