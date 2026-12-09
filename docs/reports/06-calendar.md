# Calendar

[Documentation](../README.md) › [Metrics & Reports](README.md)

**Overview › Calendar** shows engagement schedules and test runs on the assets you can see, one month at a time. Use
it to see which pentests and reviews are planned, which pipelines run, and which tests failed. This page explains how
to move through the calendar, what it shows and how to open an entry. Engagements and tests themselves are described
in [Engagements and tests](../assets/03-engagements-and-tests.md).

## What it shows

* **Engagements** as bars from their **Target start** to their **Target end**, colored by status. The legend below
  the calendar names **Scheduled**, **In Progress**, **Not Started**, **On Hold**, **Blocked** and **Completed**;
  **Waiting for Resource** has the color of **On Hold**, and **Cancelled** engagements are struck through.
* **Tests** from their start to their end, marked **Test**, or **Failed test** for the tests that failed.
* When a week holds more entries than fit, a **+N more** link lists the rest of the day.

Like every page, the calendar shows only the assets you may see. Long engagements, such as a CI/CD engagement that
runs all year, are drawn after the short ones of the week, so the short ones stay readable.

## Move through the months

1. Use the arrows (**Previous month**, **Next month**) to change the month, or click **Today** to come back to the
   current month.
2. Use the **Engagements** buttons **Interactive** and **CI/CD** to show or hide each engagement type. Both are on by
   default. *(Fixed in 1.1.19)* With both off, turning one back on shows that type only.
3. Switch **Show tests** off to see the engagements only.

Your choices are kept in the page address, so a bookmark opens the calendar the same way. *(Fixed in 1.1.19)* A month
that does not exist in the address, such as `month=2026-13`, opens the current month.

## Open an entry

* Point at an entry to see its type, title, asset, status, dates and lead.
* Click a day number to list everything on that day, then click an entry to open its engagement or test page.

## When the calendar is turned off *(new in 1.1.26)*

An administrator can turn the calendar off for everyone with **Calendar** under **Settings › System Settings**
(section **General**, on by default). While it is off, **Overview › Calendar** is not in the menu, the short menu or
the search (Ctrl K), and the page itself, opened from a bookmark, a link or the **Calendar** button of **Inventory ›
Engagements**, says "The calendar is turned off". People who may change system settings get a link to the setting;
everyone else reads "An administrator can turn it on under Settings › System Settings." Turning it on brings the
calendar back at once. Before 1.1.26 the switch did nothing
([System settings](../administration/07-system-settings.md)).

## Related

* [Engagements and tests](../assets/03-engagements-and-tests.md)
* [Dashboards](03-dashboards.md): engagements by status or type with the `engagement` data model.
* [CI/CD pipelines](../automation/02-ci-cd.md): engagements created by pipelines.
