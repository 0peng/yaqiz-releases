# CI/CD pipelines

[Documentation](../README.md) › [Automation & API](README.md)

A pipeline can send its scan results to Yaqiz on every build: a dependency scan, a container scan, a static analysis.
It uses the same import as the **Add Findings** page, through the REST API with an API token. This page explains how to
set a pipeline up, the import calls and their fields, how names find the right asset, and what the answers mean. What an
import does with the findings is explained in [Introduction to importing](../import/01-introduction.md) and
[Re-import](../import/05-reimport.md). Tokens are covered in [API tokens](03-api-tokens.md).

## Set up a pipeline

1. **Get a token.** Ask an administrator for a service user with the **API_Importer** role on the organization the
   pipeline imports into, and for its token ([API tokens](03-api-tokens.md)). For your own scripts you can use your
   personal token.
2. **Store it** in your CI system as a secret, for example `YAQIZ_API_TOKEN`. Never write it into the pipeline file.
3. **Build the command.** Open **Connect › Import › Add Findings** and choose the scan type, the destination and the
   options as for a manual import. The **Automate from CI/CD** card on the right shows the matching `curl` command, with
   your choices as form fields. Click its copy button and paste the command into the pipeline. *(Since 1.1.21)*
   Without the permission to import scans, the page is not in the menu, and its address says "You need the
   `import.scan` permission to import scan reports."
4. **Run the pipeline once** and check the import under **Connect › Import › Import History**.

![Add Findings page with its destinations and the CI/CD command](../user-guide/images/03-add-findings.png)

## The import calls

All three take the report as a multipart upload (`-F "file=@report.json"`) and the token in the
`Authorization: Token …` header.

| Call | What it does |
|---|---|
| `POST /api/v2/import-scan/` | Creates a new test with the findings of the report, on every call |
| `POST /api/v2/reimport-scan/` | Updates a test: closes what was fixed, adds what is new |
| `POST /api/v2/import-scan/split/` | One report for many assets: each host's findings go to its own asset |

For a pipeline that runs on every build, `reimport-scan` keeps one up-to-date test instead of a new test per build.
Pass the `test` id, or names as below: Yaqiz then re-imports into the newest test of that scan type in the engagement
(with that `test_title`, if you send one), and creates it on the first run.

```bash
curl --fail -X POST "https://vm.example.com/api/v2/reimport-scan/" \
  -H "Authorization: Token $YAQIZ_API_TOKEN" \
  -F "file=@trivy-report.json" \
  -F "scan_type=Trivy Scan" \
  -F "organization_name=Payments Platform" \
  -F "asset_name=Payment Gateway" \
  -F "engagement_name=CI/CD Pipeline" \
  -F "auto_create_context=true" \
  -F "commit_hash=$COMMIT_SHA"
```

`--fail` makes `curl` exit with an error when Yaqiz refuses the import, so the pipeline step fails visibly.

## Fields

* **Where to**: `engagement` (an id), or `organization_name`, `asset_name` and `engagement_name`; for a re-import also
  `test`. `test_title` names the test.
* **`auto_create_context`**: `true` creates the organization, asset and engagement when they do not exist yet. An
  engagement created this way has the type CI/CD and the status In Progress.
* **What to import**: `scan_type` (required; the name as on the **Add Findings** page), `scan_date`,
  `minimum_severity`, `active`, `verified`.
* **Closing**: `close_old_findings`, `close_old_findings_product_scope` (across the whole asset), `do_not_reactivate`.
* **Build details**: `version`, `branch_tag`, `commit_hash`, `build_id`, `environment`, `service`.
* **Grouping and tags**: `group_by`, `tags`, `apply_tags_to_findings`, `apply_tags_to_endpoints`.
* **Other**: `push_to_tracker` (open tickets for new findings), `background_import`.

The full list, with the fields of a split import, is in [API queries](../support/03-api-queries.md).

## How names find the asset

Since Yaqiz 1.1.12, `organization_name`, `asset_name` and `engagement_name` match in any letter case: "web shop" finds
the asset "Web Shop", instead of creating a second asset. An exact match always wins. When several names differ only in
letter case and none matches exactly, the import is refused with the names it found, for example "Several engagements
of this asset are named 'ci/cd pipeline' in different letter cases: 'CI/CD Pipeline', 'CI/CD pipeline'. Use the exact
name."

When you name an organization, the asset must be in it. Asset names are unique across organizations, so an asset of
that name in another organization is refused with a message that names its organization. Without
`auto_create_context`, a missing organization, asset or engagement is refused: "Asset not found and
auto_create_context is not enabled."

## Answers

| Status | Meaning |
|---|---|
| **201** | Imported: the answer holds the `test` id and the `statistics` (created, closed, duplicates, …) |
| **202** | Queued as a background import; an alert tells the user when it is done. For a **Many assets** check (`dry_run=true`) of a large report: queued as a background check, with a `check_url` to poll *(new in 1.1.14)* |
| **400** | A field is missing or wrong; the answer names the field |
| **403** | The token's user may not import there, or may not create what is missing. *(Since 1.1.21)* Also every call while Yaqiz is view only, without a valid license: the answer has the code `license_read_only` ([API tokens](03-api-tokens.md)). *(Since 1.1.26)* So does a request for a token with a user name and password (`POST /api/v2/api-token-auth/`): keep the stored token |
| **404** | The engagement or test was not found, or the user may not see it |

A report larger than 8 MB always runs in the background, and so do all API imports when **Background imports from the
API** is on in the system settings and the call does not send `background_import=false`. Permissions and the destination
are checked before the import is queued, so a refusal still comes back at once. Calls made with an API token follow
**Background imports from the API**; imports started in the browser follow **Background imports from the UI**
*(which takes effect since 1.1.14)*.

*(New in 1.1.13.)* A Qualys export (with a `QID` column) or a Tenable or Nessus export (with a `Plugin ID` column) sent
as `Generic Findings Import` is refused with the scan type to use instead: **Qualys Scan** or **Tenable Scan**. See
[Spreadsheets and Word reports](../import/03-spreadsheets-and-word.md).

## Tips

* One service user per pipeline, or per team, makes the audit log and the import history readable.
* Send `commit_hash`, `branch_tag` or `build_id`: the test page and the import history show them.
* A dry check of a **Many assets** split is `dry_run=true`: it reports which asset each host would go to and imports
  nothing ([One upload or many assets](../import/02-one-or-many-assets.md)). *(new in 1.1.14)* For a report larger
  than the synchronous limit (`YQ_SYNC_IMPORT_MB`, 8 MB), or with `background_import=true`, the check runs in the
  background: the answer is **202** with `check_id` and `check_url`. Ask `GET` on `check_url` until its `status` is
  `done` (or `failed`): its `result` is the same preview as a direct check. `DELETE` on it cancels the check. In 1.1.13
  such a check answered 400 `too_large_to_check`. See
  [API queries](../support/03-api-queries.md#5-imports).
* Rules with the trigger **When a Scan Has Landed** can act on every pipeline import, for example to open tickets for
  new critical findings ([Triage rules](01-triage-rules.md)).
* *(New in 1.1.24)* The new findings of a pipeline import get their owner by category, as those of any import
  ([Vulnerability routing](../administration/10-vulnerability-routing.md)). A rule that sets an owner runs after the
  import and wins. *(changed in 1.1.28)* A route gives a finding only to an owner who can see it; with nobody who can,
  it goes to the route's **If nobody can take it** team, if that team can see it, or stays with **No owner**.
* *(new in 1.1.28)* An asset that the import creates (`auto_create_context=true`) gets its owners from the default
  owner rules before its findings are routed, so the first import already reaches the right team
  ([Default owners](../administration/11-default-owners.md)). Without a matching rule it has no owners, and
  **Inventory › Assets › Data Quality** counts it ([Data quality](../assets/09-data-quality.md)). An **Asset added**
  notification announces the new asset ([Notifications](../connectors/04-notifications.md)).
* *(new in 1.1.28)* The findings of SAST, SCA, secrets, IaC, code, dependency and container scanners get the category
  **Application**, even when they name a product: "redis-py" or "react-router" in a dependency scan is a library of
  your application, not a database or a router. With the default routes they go to the **Application owner** of the
  asset. Operating-system advisories keep their operating-system category, whatever the scanner, and DAST findings
  stay **Web (servers, CMS, web apps)** ([Categories](../findings/01-introduction.md#categories)).

## Related

* [API tokens](03-api-tokens.md)
* [API overview](04-api.md)
* [Import history](../import/06-import-history.md)
* [Supported report formats](../tools/01-report-formats.md)
