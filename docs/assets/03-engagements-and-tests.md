# Engagements and tests

[Documentation](../README.md) › [Model Your Assets](README.md)

Below each asset, findings are grouped by engagement and test. An engagement is a time-boxed activity on one asset: a
penetration test, a review, a CI/CD pipeline. A test is the result of one scan import into an engagement. This page
explains both, how to create an engagement, and what the engagement and test pages show. Importing reports into them
is covered in [Introduction to importing](../import/01-introduction.md) and [Re-imports](../import/05-reimport.md).

## How they fit together

```
Web shop                      asset
└─ Q4 penetration test        engagement  Interactive, 1 Oct to 15 Oct, lead: Maria Lopez
   ├─ ZAP Scan                test        the first import of the ZAP report
   └─ Burp Enterprise Scan    test        another tool, same engagement
```

* An engagement belongs to one asset, and its name is unique there.
* A test belongs to one engagement. A finding belongs to a test, and through it to the asset.
* An import creates a test, or updates one when you reimport. Imports from pipelines and the **Import scan** button of
  an asset can create the engagement on the fly ([Introduction to importing](../import/01-introduction.md)).

## Engagements

**Inventory › Engagements › Active** shows the engagements whose status is not **Completed** or **Cancelled**;
**Inventory › Engagements › All** shows every one. The buttons **Active**, **Overdue** (active, past the target end)
and **All** switch between these views, and **Calendar** shows the engagements on a calendar
([Calendar](../reports/06-calendar.md)). *(Changed in 1.1.26)* While the calendar is turned off under **Settings ›
System Settings**, the button opens a page that says "The calendar is turned off".

### Create an engagement

1. Click **New engagement**, or use **New engagement** on an asset's **Engagements** tab or **…** menu.
2. Choose the **Asset** (`Web shop`) and enter a **Name** (`Q4 penetration test`).
3. Choose the **Type**: **Interactive** for manual work such as a pentest, **CI/CD** for a pipeline.
4. Set **Status**, **Target start** and **Target end** (by default today and two weeks later).
5. Optionally fill in **Lead**, **Version**, **Description**, the **Build & source** fields (**Branch / tag**,
   **Build ID**, **Commit hash**, **Source code repository URL**) and **Tags**.
6. Leave **Deduplicate only within this engagement** off, unless findings must not be matched against the rest of the
   asset ([Duplicates](../findings/03-duplicates.md)).
7. Click **Create engagement**.

*(Changed in 1.1.21)* **New engagement** is shown only to people who may create engagements (`engagement.add`).

The statuses are **Not Started**, **Scheduled**, **In Progress**, **On Hold**, **Waiting for Resource**, **Blocked**,
**Completed** and **Cancelled**.

### The engagement page

The page shows tiles, **Details** and the tabs **Tests** and **Findings**.

* **Import scan** imports a report into this engagement.
* **Close** sets the status to **Completed** without changing its findings; **Reopen** sets it to **In Progress**.
* The **…** menu offers **Open in test list** and **Delete engagement**, which deletes its tests and findings too.

## Tests

**Inventory › Tests**, also opened by **Connect › Import › Import History**, lists every test with its test type,
category, asset, engagement, environment and finding counts. Filter by **Test type**, **Category**, **Organization**,
**Asset** or **Engagement**; **Import scan** opens the import page.

The test page shows **Total findings**, **Open**, **Duplicates** and **Imports**, the **Details**, the **Matching
policy** used for deduplication, and the tabs **Findings** and **Import history**. The import history lists what each
import created, closed and reactivated ([Import history](../import/06-import-history.md)).

* **Reimport** loads a newer report of the same scan into this test ([Re-imports](../import/05-reimport.md)).
* The **…** menu offers **Import a new scan into engagement** and **Delete test**.

## The end-of-life check engagement

*(new in 1.1.13)* When an asset's operating system is past its end of support, Yaqiz itself creates a finding for it
([Operating system and end of life](05-operating-system-and-end-of-life.md)). That finding lives in an engagement
and a test that Yaqiz creates on the asset:

| What | Name | Notes |
|---|---|---|
| Engagement | **Yaqiz end-of-life check** | Type **CI/CD**, status **In Progress** |
| Test | **Operating system end of support** | Tool **Yaqiz end-of-life check**, tool category **Infrastructure** |

Keep them: Yaqiz updates, closes and reopens the finding there. To filter these findings, use the tool
**Yaqiz end-of-life check** (`"test_type": "Yaqiz end-of-life check"`).

## Related

* [Organizations and assets](01-introduction.md)
* [Introduction to importing](../import/01-introduction.md) and [Re-imports](../import/05-reimport.md)
* [Calendar](../reports/06-calendar.md): engagements and tests by date.
* [CI/CD pipelines](../automation/02-ci-cd.md): engagements created by pipelines.
