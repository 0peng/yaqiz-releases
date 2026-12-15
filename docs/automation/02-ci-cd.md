# CI/CD pipelines

[Documentation](../README.md) › [Automation & API](README.md)

A pipeline can send its scan results to Yaqiz on every build: a dependency scan, a container scan, a static analysis. It
uses the same upload as the **Upload scan** page, through the REST API with an API token. This page explains how to set
a pipeline up, the upload calls and their fields, how names find the right asset, and what the answers mean. What an
upload does with the findings is explained in [Introduction to uploading](../import/01-introduction.md) and [Updating a
scan](../import/05-reimport.md). Tokens are covered in [API tokens](03-api-tokens.md). The API keeps its earlier paths
and field names, such as `import-scan` and `engagement`; below, each field says what it is called on the pages.

## Set up a pipeline

1. **Get a token.** Ask an administrator for a service user with the **API_Importer** role on the organization the
   pipeline uploads into, and for its token ([API tokens](03-api-tokens.md)). For your own scripts you can use your
   personal token.
2. **Store it** in your CI system as a secret, for example `YAQIZ_API_TOKEN`. Never write it into the pipeline file.
3. **Build the command.** Open **Connect › Upload › Upload scan** and choose the scanner (**Scan type**), the
   destination and the options as for an upload by hand. The **Automate from a pipeline** card on the right shows the
   matching `curl` command, with your choices as form fields. Click its copy button and paste the command into the
   pipeline. *(Since 1.1.21)* Without the permission to upload scans, the page is not in the menu, and its address says
   "You need the `import.scan` permission to upload scan reports."
4. **Run the pipeline once** and check the upload under **Connect › Upload › Scan history**.

![Upload scan page with its destinations and the pipeline command](../user-guide/images/03-add-findings.png)

## The upload calls

All three take the report as a multipart upload (`-F "file=@report.json"`) and the token in the
`Authorization: Token …` header.

| Call | What it does |
|---|---|
| `POST /api/v2/import-scan/` | Uploads a new scan with the findings of the report, on every call (**New scan**) |
| `POST /api/v2/reimport-scan/` | Updates a scan: closes what was fixed, adds what is new (**Update scan**) |
| `POST /api/v2/import-scan/split/` | One report for many assets: each host's findings go to its own asset (**Many assets**) |

For a pipeline that runs on every build, `reimport-scan` keeps one up-to-date scan instead of a new scan per build.
Pass `test` (the scan's id), or names as below: Yaqiz then updates the newest scan of that scanner in the assessment
(with that `test_title`, if you send one), and creates it on the first run.

```bash
curl --fail -X POST "https://vm.example.com/api/v2/reimport-scan/" \
  -H "Authorization: Token $YAQIZ_API_TOKEN" \
  -F "file=@trivy-report.json" \
  -F "scan_type=Trivy" \
  -F "organization_name=Payments Platform" \
  -F "asset_name=Payment Gateway" \
  -F "engagement_name=CI/CD Pipeline" \
  -F "auto_create_context=true" \
  -F "commit_hash=$COMMIT_SHA"
```

`--fail` makes `curl` exit with an error when Yaqiz refuses the upload, so the pipeline step fails visibly.

*(Changed in 1.1.29)* `scan_type` takes the scanner's name as the **Upload scan** page shows it, such as `Trivy`. The
earlier names, such as `Trivy Scan`, still work and land on the same scanner, so pipelines need no change.

## Fields

* **Where to**: `engagement` (the assessment's id), or `organization_name`, `asset_name` and `engagement_name` (the
  assessment's name); for a scan update also `test` (the scan's id). `test_title` names the scan.
* **`auto_create_context`**: `true` creates the organization, asset and assessment when they do not exist yet. An
  assessment created this way has the type **Pipeline** and the status **In progress** (stored as `CI/CD` and
  `In Progress`).
* **What to upload**: `scan_type` (required; the scanner's name, as on the **Upload scan** page), `scan_date`,
  `minimum_severity`, `active` (**Open**), `verified` (**Confirmed**).
* **Closing**: `close_old_findings`, `close_old_findings_product_scope` (across the whole asset), `do_not_reactivate`.
* **Build details**: `version`, `branch_tag` (**Branch**), `commit_hash` (**Commit**), `build_id`, `environment`,
  `service`.
* **Bundles and tags**: `group_by` (**Bundle findings by**), `tags`, `apply_tags_to_findings`,
  `apply_tags_to_endpoints`.
* **Other**: `push_to_tracker` (open tickets for new findings), `background_import`.

The full list, with the fields of a **Many assets** upload, is in [API queries](../support/03-api-queries.md).

## How names find the asset

Since Yaqiz 1.1.12, `organization_name`, `asset_name` and `engagement_name` match in any letter case: "web shop" finds
the asset "Web Shop", instead of creating a second asset. An exact match always wins. When several names differ only in
letter case and none matches exactly, the upload is refused with the names it found, for example "Several assessments
of this asset are named 'ci/cd pipeline' in different letter cases: 'CI/CD Pipeline', 'CI/CD pipeline'. Use the exact
name."

When you name an organization, the asset must be in it. Asset names are unique across organizations, so an asset of
that name in another organization is refused with a message that names its organization. Without
`auto_create_context`, a missing organization, asset or assessment is refused: "Asset not found and
auto_create_context is not enabled." (or "Organization …" or "Assessment …").

## Answers

| Status | Meaning |
|---|---|
| **201** | Uploaded: the answer holds `test` (the scan's id) and the `statistics` (created, closed, duplicates, …) |
| **202** | Queued as a background upload; an alert tells the user when it is done. For a **Many assets** check (`dry_run=true`) of a large report: queued as a background check, with a `check_url` to poll *(new in 1.1.14)* |
| **400** | A field is missing or wrong; the answer names the field |
| **403** | The token's user may not upload there, or may not create what is missing. *(Since 1.1.21)* Also every call while Yaqiz is view only, without a valid license: the answer has the code `license_read_only` ([API tokens](03-api-tokens.md)). *(Since 1.1.26)* So does a request for a token with a user name and password (`POST /api/v2/api-token-auth/`): keep the stored token |
| **404** | The assessment or scan was not found, or the user may not see it |

A report larger than 8 MB always runs in the background, and so do all API uploads when **Background uploads from the
API** is on in the system settings and the call does not send `background_import=false`. Permissions and the
destination are checked before the upload is queued, so a refusal still comes back at once. Calls made with an API
token follow **Background uploads from the API**; uploads started in the browser follow **Background uploads from the
UI** *(which takes effect since 1.1.14)*.

*(New in 1.1.13.)* A Qualys export (with a `QID` column) or a Tenable or Nessus export (with a `Plugin ID` column) sent
as **Generic findings file** (`Generic Findings Import`) is refused with the scanner to use instead: **Qualys VMDR** or
**Tenable (Nessus, Tenable.io, Tenable.sc)**. See
[Spreadsheets and Word reports](../import/03-spreadsheets-and-word.md).

## Tips

* One service user per pipeline, or per team, makes the audit log and the scan history readable.
* Send `commit_hash`, `branch_tag` or `build_id`: the scan page and its **Upload history** show them.
* A dry check of a **Many assets** split is `dry_run=true`: it reports which asset each host would go to and uploads
  nothing ([One upload or many assets](../import/02-one-or-many-assets.md)). *(new in 1.1.14)* For a report larger
  than the synchronous limit (`YQ_SYNC_IMPORT_MB`, 8 MB), or with `background_import=true`, the check runs in the
  background: the answer is **202** with `check_id` and `check_url`. Ask `GET` on `check_url` until its `status` is
  `done` (or `failed`): its `result` is the same preview as a direct check. `DELETE` on it cancels the check. In 1.1.13
  such a check answered 400 `too_large_to_check`. See
  [API queries](../support/03-api-queries.md#5-imports).
* Rules with the trigger **When a Scan Has Landed** can act on every pipeline upload, for example to open tickets for
  new critical findings ([Triage rules](01-triage-rules.md)).
* *(New in 1.1.24)* The new findings of a pipeline upload get their owner by category, as those of any upload
  ([Vulnerability routing](../administration/10-vulnerability-routing.md)). A rule that sets an owner runs after the
  upload and wins. *(changed in 1.1.28)* A route gives a finding only to an owner who can see it; with nobody who can,
  it goes to the route's **If nobody can take it** team, if that team can see it, or stays with **No owner**.
* *(new in 1.1.28)* An asset that the upload creates (`auto_create_context=true`) gets its owners from the default
  owner rules before its findings are routed, so the first upload already reaches the right team
  ([Default owners](../administration/11-default-owners.md)). Without a matching rule it has no owners, and
  **Inventory › Assets › Data quality** counts it ([Data quality](../assets/09-data-quality.md)). An **Asset added**
  notification announces the new asset ([Notifications](../connectors/04-notifications.md)).
* *(new in 1.1.28)* The findings of SAST, SCA, secrets, IaC, code, dependency and container scanners get the category
  **Application**, even when they name a product: "redis-py" or "react-router" in a dependency scan is a library of
  your application, not a database or a router. With the default routes they go to the **Application owner** of the
  asset. Operating-system advisories keep their operating-system category, whatever the scanner, and DAST findings
  stay **Web (servers, CMS, web apps)** ([Categories](../findings/01-introduction.md#categories)).

## Related

* [API tokens](03-api-tokens.md)
* [API overview](04-api.md)
* [Scan history](../import/06-import-history.md)
* [Supported report formats](../tools/01-report-formats.md)
