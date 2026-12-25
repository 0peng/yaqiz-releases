# Assessments and scans

[Documentation](../README.md) › [Model Your Assets](README.md)

Below each asset, findings are grouped by assessment and scan. An assessment is a time-boxed activity on one asset: a
penetration test, a review, a CI/CD pipeline. A scan is the result of one upload into an assessment. This page
explains both, how to create an assessment, and what the assessment and scan pages show. Uploading reports into them
is covered in [Introduction to uploading](../import/01-introduction.md) and [Update a scan](../import/05-reimport.md).
Before 1.1.29, assessments were called engagements and scans were called tests. *(Changed in 2.0.0)* The API
`/api/v3/` uses the new names (`assessments/`, `scans/`); the 1.x API for scripts (`/api/v2/`) keeps the old ones.

## How they fit together

```
Web shop                      asset
└─ Q4 penetration test        assessment  Manual, 1 Oct to 15 Oct, owner: Maria Lopez
   ├─ ZAP                     scan        the first upload of the ZAP report
   └─ Burp Suite              scan        another tool, same assessment
```

* An assessment belongs to one asset, and its name is unique there.
* A scan belongs to one assessment. A finding belongs to a scan, and through it to the asset.
* An upload creates a scan, or updates one when you choose **Update scan**. Uploads from pipelines and the **Upload
  scan** button of an asset can create the assessment on the fly
  ([Introduction to uploading](../import/01-introduction.md)).

<a name="engagements"></a>

## Assessments

**Scope › Assessments › Active** shows the assessments whose status is not **Done** or **Cancelled**;
**Scope › Assessments › All** shows every one. The buttons **Active**, **Overdue** (active, past the end date)
and **All** switch between these views, and **Calendar** shows the assessments on a calendar
([Calendar](../reports/06-calendar.md)). *(Changed in 1.1.26)* While the calendar is turned off under **Settings ›
System settings**, the button opens a page that says "The calendar is turned off".

<a name="create-an-engagement"></a>

### Create an assessment

1. Click **New assessment**, or use **New assessment** on an asset's **Assessments** tab or **…** menu.
2. Choose the **Asset** (`Web shop`) and enter a **Name** (`Q4 penetration test`).
3. Choose the **Type**: **Manual** for manual work such as a pentest, **Pipeline** for a CI/CD pipeline.
4. Set **Status**, **Starts** and **Ends** (by default today and two weeks later).
5. Optionally fill in **Owner**, **Version**, **Description**, the **Build & source** fields (**Branch**, **Build
   ID**, **Commit**, **Repository URL**) and **Tags**.
6. Leave **Match findings within this assessment only** off, unless findings must not be matched against the rest of
   the asset ([Duplicates](../findings/03-duplicates.md)).
7. Click **Create assessment**.

*(Changed in 1.1.21)* **New assessment** is shown only to people who may create assessments (`assessment.add`).

The statuses are **Planned**, **In progress**, **On hold**, **Done** and **Cancelled**. *(Changed in 1.1.29)* The
upgrade turns **Scheduled** into **Planned**, and **Blocked** and **Waiting for Resource** into **On hold**
([Upgrade notes](../upgrade-notes.md#upgrading-to-1129)).

<a name="the-engagement-page"></a>

### The assessment page

The page shows tiles, **Details** and the tabs **Scans** and **Findings**. The tiles are **Scans**, **Total findings**
(every finding, whatever its status) *(new in 2.1.0)*, **Open**, **Remediated** (closed as fixed) *(new in 2.1.0)*,
**Critical**, **High** and **Ends**; click a number of findings to open them.

* **Upload scan** uploads a report into this assessment.
* **Finish** asks "Mark … as done?" and, with **Finish assessment**, sets the status to **Done** without changing its
  findings; **Reopen** sets it to **In progress**.
* The **…** menu offers **Open in scan list** and **Delete assessment**, which deletes its scans and findings too.
  *(Changed in 1.1.30)* It also removes the locations on the asset's **Footprint** tab that only those findings
  reported; locations from the asset inventory and those added through the API stay
  ([The asset page](01-introduction.md#the-asset-page)).

<a name="tests"></a>

## Scans

**Scope › Scans** lists every scan with its scanner, scanner category, asset, assessment, environment and finding
counts. *(Changed in 2.0.0)* **Scan history**, the same page, is no longer in the menu. Filter by **Scanner**, **Scanner
category**, **Organization**, **Asset** or **Assessment**; **Upload scan** opens the upload page.

The scan page shows **Total findings**, **Open**, **Duplicates** and **Uploads**, the **Details**, the **Match
rules** used for deduplication, and the tabs **Findings** and **Upload history**. The upload history lists what each
upload created, closed and reactivated ([Scan history](../import/06-import-history.md)).

* **Update scan** loads a newer report of the same scan into this scan ([Update a scan](../import/05-reimport.md)).
  *(New in 2.1.0)* Before you upload a report of up to 8 MB, **Preview changes** shows how many findings it would
  create, close, reopen or leave untouched. Nothing is saved.
* The **…** menu offers **Upload a new scan into the assessment** and **Delete scan**, which deletes its findings
  too. *(Changed in 1.1.30)* Like **Delete assessment**, it also removes the asset's locations that only those findings
  reported.

<a name="the-end-of-life-check-engagement"></a>

## The end-of-life check assessment

*(new in 1.1.13)* When an asset's operating system is past its end of support, Yaqiz itself creates a finding for it
([Operating system and end of life](05-operating-system-and-end-of-life.md)). That finding lives in an assessment
and a scan that Yaqiz creates on the asset:

| What | Name | Notes |
|---|---|---|
| Assessment | **Yaqiz end-of-life check** | Type **Pipeline**, status **In progress** |
| Scan | **Operating system end of support** | Scanner **Yaqiz end-of-life check**, scanner category **Infrastructure** |

Keep them: Yaqiz updates, closes and reopens the finding there. To filter these findings, use the scanner
**Yaqiz end-of-life check** (the filter **Scanner (of the scan)**, `"scanner": "Yaqiz end-of-life check"` in the
API).

## Related

* [Organizations and assets](01-introduction.md)
* [Introduction to uploading](../import/01-introduction.md) and [Update a scan](../import/05-reimport.md)
* [Calendar](../reports/06-calendar.md): assessments and scans by date.
* [CI/CD pipelines](../automation/02-ci-cd.md): assessments created by pipelines.
