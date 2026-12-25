# CI/CD pipelines

[Documentation](../README.md) › [Automation & API](README.md)

A pipeline can send its scan results to Yaqiz on every build: a dependency scan, a container scan, a static analysis. It
uses the same upload as the **Upload scan** page, through the REST API with an API token. This page explains how to set
a pipeline up, the upload calls and their fields, how to preview an upload *(new in 2.1.0)*, how names find the right
asset, and what the answers mean. What an upload does with the findings is explained in
[Introduction to uploading](../import/01-introduction.md) and [Updating a scan](../import/05-reimport.md). Tokens are
covered in [API tokens](03-api-tokens.md). *(changed in 2.0.0)* The calls below use `/api/v3/`, whose paths and fields
have the names of the pages, such as `upload/` and `assessment_name`. Pipelines written for 1.x, which call
`/api/v2/import-scan/` with `scan_type` and `engagement_name`, keep working while the 1.x API for scripts is on
([The 1.x API for scripts](03-api-tokens.md#the-1x-api-for-scripts)).

## Set up a pipeline

1. **Get a token.** Ask an administrator for a service user with the **Uploader** role (called **API_Importer** before
   2.0.0) on the organization the pipeline uploads into, and for its token ([API tokens](03-api-tokens.md)). For your
   own scripts you can use your personal token. *(changed in 2.0.3)* Changing your password ends that token: create a
   new one and store it again.
2. **Store it** in your CI system as a secret, for example `YAQIZ_API_TOKEN`. Never write it into the pipeline file.
3. **Build the command.** Open **Intake › Upload scan** and choose the scanner (**Scan type**), the destination and the
   options as for an upload by hand. The **Automate from a pipeline** card on the right shows the matching `curl`
   command, with your choices as form fields. Click its copy button and paste the command into the pipeline. *(Since
   1.1.21)* Without the permission to upload scans, the page is not in the menu, and its address says "You need the
   `upload.scan` permission to upload scan reports."
4. **Run the pipeline once** and check the upload under **Scope › Scans**.

![Upload scan page with its destinations and the pipeline command](../user-guide/images/03-add-findings.png)

## The upload calls

All three take the report as a multipart upload (`-F "file=@report.json"`) and the token in the
`Authorization: Token …` header.

| Call | What it does |
|---|---|
| `POST /api/v3/upload/` | Uploads a new scan with the findings of the report, on every call (**New scan**) |
| `POST /api/v3/upload/update/` | Updates a scan: closes what was fixed, adds what is new (**Update scan**) |
| `POST /api/v3/upload/split/` | One report for many assets: each host's findings go to its own asset (**Many assets**) |

For a pipeline that runs on every build, `upload/update/` keeps one up-to-date scan instead of a new scan per build.
Pass `scan` (the scan's id), or names as below: Yaqiz then updates the newest scan of that scanner in the assessment
(with that `scan_name`, if you send one), and creates it on the first run.

```bash
curl --fail -X POST "https://vm.example.com/api/v3/upload/update/" \
  -H "Authorization: Token $YAQIZ_API_TOKEN" \
  -F "file=@trivy-report.json" \
  -F "upload_format=Trivy" \
  -F "organization_name=Payments Platform" \
  -F "asset_name=Payment Gateway" \
  -F "assessment_name=CI/CD Pipeline" \
  -F "create_missing=true" \
  -F "commit=$COMMIT_SHA"
```

`--fail` makes `curl` exit with an error when Yaqiz refuses the upload, so the pipeline step fails visibly.

*(Changed in 1.1.29)* `upload_format` (`scan_type` on `/api/v2/`) takes the scanner's name as the **Upload scan** page
shows it, such as `Trivy`. The earlier names, such as `Trivy Scan`, still work and land on the same scanner, so
pipelines need no change.

*(new in 2.1.0)* `upload/update/` follows a report that says itself what is fixed: a finding that the report marks as
fixed, as a false positive or as not open is closed, whatever `close_missing` says ([When the report says what is
fixed](../import/05-reimport.md#when-the-report-says-what-is-fixed-new-in-210)).

### Preview an upload *(new in 2.1.0)*

Send `dry_run=true` with `upload/` or `upload/update/` to see what the call would do. Yaqiz runs the upload and takes
all of it back: nothing is saved, and no notification, playbook or ticket follows. The answer is **200** with the
`statistics` that the upload would have:

```json
{"dry_run": true, "asset_created": false,
 "statistics": {"created": {"critical": 1, "high": 2, "medium": 0, "low": 0, "info": 0, "total": 3},
                "closed": {"critical": 0, "high": 1, "medium": 4, "low": 0, "info": 0, "total": 5},
                "reactivated": {"critical": 0, "high": 0, "medium": 0, "low": 0, "info": 0, "total": 0},
                "untouched": {"critical": 0, "high": 6, "medium": 11, "low": 2, "info": 0, "total": 19},
                "duplicates": 1}}
```

* `asset_created` is `true` when the upload would create the asset. `warnings` is there when the upload would warn.
* The call needs the permissions of the upload, and is refused as the upload would be.
* A preview runs at once, whatever `background_upload` says, so a report larger than 8 MB (`YQ_SYNC_IMPORT_MB`) is
  refused with **400**.
* For many assets, `dry_run=true` with `upload/split/` checks the matches instead ([Tips](#tips)).

## Fields

* **Where to**: `assessment` (the assessment's id), or `organization_name`, `asset_name` and `assessment_name` (the
  assessment's name); for a scan update also `scan` (the scan's id). `scan_name` names the scan.
* **`create_missing`**: `true` creates the organization, asset and assessment when they do not exist yet. An
  assessment created this way has the type **Pipeline** and the status **In progress** (`pipeline` and `in_progress`
  in the API; `CI/CD` and `In Progress` on `/api/v2/`).
* **What to upload**: `upload_format` (required; the scanner's name, as on the **Upload scan** page), `scan_date`,
  `minimum_severity`, `active` (**Open**), `confirmed` (**Confirmed**).
* **Closing**: `close_missing`, `close_missing_asset_wide` (across the whole asset), `keep_closed`.
* **Build details**: `version`, `branch` (**Branch**), `commit` (**Commit**), `build`, `environment`, `service`.
* **Bundles and tags**: `bundle_by` (**Bundle findings by**), `tags`, `tag_findings`, `tag_locations`.
* **Other**: `push_to_tracker` (open tickets for new findings), `background_upload`, `dry_run` *(new in 2.1.0)*
  ([Preview an upload](#preview-an-upload-new-in-210)).

On `/api/v2/` these fields keep their 1.x names, such as `engagement_name`, `test_title`, `auto_create_context`,
`close_old_findings`, `commit_hash` and `group_by`; the
[2.0.0 release notes](https://github.com/0peng/yaqiz-releases/releases/tag/v2.0.0) list each one.

The full list, with the fields of a **Many assets** upload, is in [API queries](../support/03-api-queries.md).

## How names find the asset

Since Yaqiz 1.1.12, `organization_name`, `asset_name` and `assessment_name` match in any letter case: "web shop" finds
the asset "Web Shop", instead of creating a second asset. An exact match always wins. When several names differ only in
letter case and none matches exactly, the upload is refused with the names it found, for example "Several assessments
of this asset are named 'ci/cd pipeline' in different letter cases: 'CI/CD Pipeline', 'CI/CD pipeline'. Use the exact
name."

When you name an organization, the asset must be in it. Asset names are unique across organizations, so an asset of
that name in another organization is refused with a message that names its organization. Without
`create_missing`, a missing organization, asset or assessment is refused: "Asset not found and auto_create_context is
not enabled." (or "Organization …" or "Assessment …"; the message keeps the 1.x name of `create_missing`).

## Answers

| Status | Meaning |
|---|---|
| **200** | Nothing was uploaded: the preview of an upload (`dry_run=true`) *(new in 2.1.0)*, or a **Many assets** check |
| **201** | Uploaded: the answer holds `scan` (the scan's id) and the `statistics` (created, closed, duplicates, …) |
| **202** | Queued as a background upload; an alert tells the user when it is done. For a **Many assets** check (`dry_run=true`) of a large report: queued as a background check, with a `check_url` to poll *(new in 1.1.14)* |
| **400** | A field is missing or wrong; the answer names the field. *(new in 2.1.0)* Also a preview of a report larger than 8 MB |
| **401** | The token was replaced or revoked, or has expired; *(changed in 2.0.3)* a personal token also ends when its owner changes their own password ([When a call is refused](03-api-tokens.md#when-a-call-is-refused)) |
| **403** | The token's user may not upload there, or may not create what is missing. *(Since 1.1.21)* Also every call while Yaqiz is view only, without a valid license: the answer has the code `license_read_only` ([API tokens](03-api-tokens.md)). *(Since 1.1.26)* So does a request for a token with a user name and password (`POST /api/v3/auth/token/`): keep the stored token |
| **410** | *(new in 2.0.0)* A call to `/api/v2/` while the 1.x API for scripts is off: the answer has the code `legacy_api_off`; use `/api/v3/` ([API tokens](03-api-tokens.md#the-1x-api-for-scripts)). *(changed in 2.0.3)* Only a superuser can turn it on again |
| **404** | The assessment or scan was not found, or the user may not see it |

A report larger than 8 MB always runs in the background, and so do all API uploads when **Background uploads from the
API** is on in the system settings and the call does not send `background_upload=false`. Permissions and the
destination are checked before the upload is queued, so a refusal still comes back at once. Calls made with an API
token follow **Background uploads from the API**; uploads started in the browser follow **Background uploads from the
UI** *(which takes effect since 1.1.14)*.

*(New in 1.1.13.)* A Qualys export (with a `QID` column) or a Tenable or Nessus export (with a `Plugin ID` column) sent
as **Generic findings file** (`Generic Findings Import`) is refused with the scanner to use instead: **Qualys VMDR** or
**Tenable (Nessus, Tenable.io, Tenable.sc)**. See
[Spreadsheets and Word reports](../import/03-spreadsheets-and-word.md).

## Tips

* One service user per pipeline, or per team, makes the audit log and the scan history readable.
* Send `commit`, `branch` or `build`: the scan page and its **Upload history** show them.
* A dry check of a **Many assets** split is `dry_run=true`: it reports which asset each host would go to and uploads
  nothing ([One upload or many assets](../import/02-one-or-many-assets.md)). *(new in 1.1.14)* For a report larger
  than the synchronous limit (`YQ_SYNC_IMPORT_MB`, 8 MB), or with `background_upload=true`, the check runs in the
  background: the answer is **202** with `check_id` and `check_url`. Ask `GET` on `check_url` until its `status` is
  `done` (or `failed`): its `result` is the same preview as a direct check. `DELETE` on it cancels the check. In 1.1.13
  such a check answered 400 `too_large_to_check`. See
  [API queries](../support/03-api-queries.md#5-uploads).
* Playbooks with the trigger **When a Scan Has Landed** can act on every pipeline upload, for example to open tickets
  for new critical findings ([Playbooks](01-triage-rules.md)).
* *(New in 1.1.24)* The new findings of a pipeline upload get their owner by category, as those of any upload
  ([Vulnerability routing](../administration/10-vulnerability-routing.md)). A playbook that sets an owner runs after the
  upload and wins. *(changed in 1.1.28)* A route gives a finding only to an owner who can see it; with nobody who can,
  it goes to the route's **If nobody can take it** team, if that team can see it, or stays with **No owner**.
* *(new in 1.1.28)* An asset that the upload creates (`create_missing=true`) gets its owners from the default owner
  rules before its findings are routed, so the first upload already reaches the right team
  ([Default owners](../administration/11-default-owners.md)). Without a matching rule it has no owners, and **Scope ›
  Assets › Data quality** counts it ([Data quality](../assets/09-data-quality.md)). An **Asset added** notification
  announces the new asset ([Notifications](../connectors/04-notifications.md)).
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
