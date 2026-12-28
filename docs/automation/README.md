# Automation & API

[Documentation](../README.md)

Yaqiz can do the routine part of vulnerability management for you. Playbooks assign owners, set priorities, open
tickets and send messages when findings arrive or change. CI/CD pipelines upload their scan results on every build. And
everything you do in the web interface can also be scripted through the REST API with an API token. The pages of this
section are for analysts, team leads, DevOps engineers and administrators. Written for Yaqiz 2.2.6; 2.2.3 added the
approval of controls in steps to the API, 2.2.2 the controls. 2.2.0 makes reports in the background and adds saved
views, the explanation of a score and health checks to the API, 2.1.0 the preview of an upload, retests and SSO group
mappings; 2.0.3 ends your API token when you change your password. 2.0.0 calls triage rules playbooks and gives scripts
an API with Yaqiz's own names under `/api/v3/`. 1.1.29 gave the pages Yaqiz's own words and kept the API's paths, field
names and the values a script sends. In 1.1.28 only the owner team and the assignee own a vulnerability, so rule scopes
and scripts that filter by owner or group match fewer vulnerabilities. 1.1.28 also brings the changes of 1.1.27, which
was not released on its own, such as the asset category. What each release added is marked with its version, such as
*(new in 1.1.28)*.

| Page | What it covers |
|---|---|
| [Playbooks](01-triage-rules.md) | Playbooks: triggers, conditions (a value is required, *1.1.19*), actions (**Add to Accepted Risk**, *changed in 2.0.0*), playbooks and owners (owners set by hand, *new in 1.1.24*; ownership, closed vulnerabilities and the warning on playbooks for vulnerabilities without an owner, *new in 1.1.28*), scopes (asset type, *new in 1.1.16*; examples and keys, *new in 1.1.23*; owners, *new in 1.1.24*; category, owner and data quality filters, *new in 1.1.28*), playbooks and controls *(new in 2.2.2)*, dry runs, export and import *(changed in 2.0.0)*, run history and outbox, messages to Teams *(changed in 2.2.5)*, incoming webhooks and their limit *(new in 2.0.3)*, playbooks while Yaqiz is view only *(1.1.21)* |
| [CI/CD pipelines](02-ci-cd.md) | Uploads from pipelines, the upload API (`/api/v3/upload/`, *new in 2.0.0*), the **Automate from a pipeline** card, the preview of an upload (`dry_run`, *new in 2.1.0*), owners by category for uploaded findings *(new in 1.1.24)*, default owners for assets an upload creates and the category of code-scanner findings *(new in 1.1.28)*, refusals without a valid license *(1.1.21)* |
| [API tokens](03-api-tokens.md) | Personal and service-user tokens, the 1.x API for scripts *(new in 2.0.0)*, copying a new token *(new in 1.1.23)*, expiry, rotation and revocation, also when you change your password *(changed in 2.0.3)*, **Deactivate** and **Reactivate** *(changed in 1.1.28)*, no tokens while Yaqiz is view only *(changed in 1.1.21, 1.1.25 and 1.1.26)* |
| [API overview](04-api.md) | Base URL, authentication, paging, errors, refused filter keys, and what each release changed in the API, from vulnerability routing and asset owners *(new in 1.1.24)*, a license that names no installation *(new in 1.1.25)* and the **Bundles** switch *(new in 1.1.26)* to ownership, default owner rules, data quality, the asset category and dashboards *(new in 1.1.28)*, with the changes that need a script update, the new words of 1.1.29 and the values the API sends back in them, what a script may notice in 1.1.30, the API with Yaqiz's own names under `/api/v3/` *(new in 2.0.0)*, the calls new in 2.1.0, 2.2.0, 2.2.2, 2.2.3 and 2.2.5, and the answers changed in 2.2.4 |

New in 2.2.5: playbooks that send to Microsoft Teams with an old address of their own (`webhook.office.com`) need a new
one, because Microsoft switched the old ones off in May 2026 ([Playbooks](01-triage-rules.md#how-a-playbook-works)). In
the Outbox, a message that was answered with a redirect is **Failed**: before, it was **Sent**, but it never arrived.
Scripts can send a test message to Slack or Teams ([API overview](04-api.md#new-in-225)).

Changed in 2.2.4: scripts find only the groups that their user can look up, and merging findings refuses names that it does
not know ([API overview](04-api.md#new-in-224)).

New in 2.2.3: a control can be approved in steps. Scripts see it in the new fields `stage` and `waits_for` of a request,
and `POST /control-uses/{id}/confirm/` confirms one ([API overview](04-api.md#new-in-223)). Without the new settings,
scripts that ask for controls or approve them work as before. A script that reads **My tasks** finds what waits for a
decision in the new section `decide`.

New in 2.2.2: `/controls/` and `/control-uses/` add the controls of an asset, such as a web application firewall, and
ask for and approve the lower risk of the findings they protect. A finding says whether a control is in place
(`control_effect`, `risk_without_control`, the filter `has_control`). `o=worklist`, the order of **Fix first**, puts the
risk level before the SLA date ([API overview](04-api.md#new-in-222)). In a playbook, **Change Priority** and **Set
Risk** start from the values without the control ([Playbooks](01-triage-rules.md#playbooks-and-controls-new-in-222)).

New in 2.2.1: the API does not change. Generated reports stay until somebody deletes them; 2.2.0 deleted them after 90
days ([API overview](04-api.md#new-in-221)).

New in 2.2.0: reports are made in the background, so **a script that downloads a report right after
`POST /api/v3/reports/` must wait until its `status` is `done`**. A bulk change by `filters` changes up to 50,000
findings. New calls explain how the score of a finding was reached (`/findings/{id}/explain/`), keep saved views
(`/saved-views/`) and check the server's health (`/liveness/`, `/readiness/`); custom formats read Excel files and a
status column ([API overview](04-api.md#new-in-220)). `finding.reachability`, which playbooks can test, is now filled in
by the upload ([Playbooks](01-triage-rules.md)).

New in 2.1.0: `dry_run=true` previews an upload or a scan update. A scan update closes the findings that the report
itself marks as fixed, a false positive or not open, and reopens **Inactive** findings that the report lists as open.
New calls ask for a retest and record its result, and map the groups of an identity provider or directory to teams
(`/sso-group-mappings/`); `o=worklist` sorts findings by what to fix first, and reports can be PDF files
([API overview](04-api.md#new-in-210)).

New in 2.0.3: when people change their own password, their API token is revoked
([API tokens](03-api-tokens.md#revoke-a-token)). Incoming webhooks answer at most 120 calls a minute from one address
([Playbooks](01-triage-rules.md#incoming-webhooks)). In a script, the assignee, the owner team, the reviewers and the
contacts of an asset can only be people and teams the account may look up ([API overview](04-api.md#new-in-203)).

New in 2.0.2: an approver can accept or reject the findings of a pending risk acceptance one by one, also through the
API ([API overview](04-api.md#new-in-202)).

New in 2.0.0: the triage engine is **Playbooks** (**Respond › Playbooks**: **Playbooks**, **Run history**, **Outbox**,
**Incoming webhooks**), and a rule is a playbook. The action **Accept Risk** is **Add to Accepted Risk**: it needs the
risk acceptance to add the findings to, and a playbook cannot be saved without one. **Export** saves
`<name>.yaqiz-playbook.json` in the format `yaqiz-playbook/v1`; **Import** also takes the `yaqiz-rule/v1` files of 1.x
([Playbooks](01-triage-rules.md)). Pipelines and scripts use `/api/v3/`, with the names the app uses (`upload/`,
`upload_format`, `assessment_name` …), documented at `/api/v3/docs/`. The 1.x API (`/api/v2/`) stays on after an
upgrade and is off on a new installation ([API tokens](03-api-tokens.md#the-1x-api-for-scripts),
[API overview](04-api.md#new-in-200)). The role API_Importer is called **Uploader**.

New in 1.1.30: the asset scope of a rule filters by **Grade** (A, B, C, D or F) again, as before 1.1.29
([Playbooks](01-triage-rules.md#scope-and-asset-scope)). The API does not change. Deleting a scan, an assessment or
findings also removes the asset's locations that no remaining finding of the asset reports
([API overview](04-api.md#new-in-1130)).

New in 1.1.29: the pages use Yaqiz's own words. In rules, the action **Set Prioritization Engine** is now **Set Risk
Model** and **Set Planned Remediation Date** is **Set Planned Fix Date**, and the trigger **When a Scan Has Landed** has
the field **Scanners** (was **Scan types**); the asset scope **Grade** was called **Health band** in 1.1.29 only
([Playbooks](01-triage-rules.md)). The **Upload scan** page (was **Add Findings**) has the card **Automate from a
pipeline**. Each scanner has one name, such as `Trivy`, and pipelines that send an earlier name, such as `Trivy Scan`,
still work ([CI/CD pipelines](02-ci-cd.md)). API paths, field names and the values a script sends do not change; some
values the API sends back use the new words, such as a finding's `display_status` and the scanner's name
([API overview](04-api.md#new-in-1129)).

New in 1.1.28: only the owner team and the assignee own a vulnerability, so rule scopes with **Owned by user ID** or
**Owned by group ID** match fewer vulnerabilities; **Set Owner Team** skips closed vulnerabilities, as **Assign** does;
the rule editor warns "Sets the owner by hand: routing will not change it" on a rule for vulnerabilities without an
owner; scopes take the asset **Category**, the database and business owners and the data quality checks
([Playbooks](01-triage-rules.md#playbooks-and-owners)). Assets a pipeline creates get their owners from the default
owner rules, and code-scanner findings are **Application** findings ([CI/CD pipelines](02-ci-cd.md#tips)).
**Deactivate** on a user's page stops the user's token, and **Reactivate** lets it work again
([API tokens](03-api-tokens.md#revoke-a-token)). Scripts: routing **Apply** answers 202, the Home item `unassigned` is
`no_owner`, and owner filters match fewer findings ([API overview](04-api.md#changes-that-need-a-script-update)).

New in 1.1.26: while Yaqiz is view only, `POST /api/v2/api-token-auth/` answers 403 with the code `license_read_only`
before the password is checked, and the user's token is kept
([Tokens from a script](03-api-tokens.md#tokens-from-a-script)). While **Finding groups** (now **Bundles**) is turned
off under **Settings › System settings**, `/api/v2/finding-groups/` makes, renames and deletes no bundle (403), and
`/api/v2/findings/bulk/` refuses a change of `finding_group` (400) ([API overview](04-api.md#new-in-1126)).

New in 1.1.25: a license that names no installation is refused, and while such a license is still installed Yaqiz is
view only: every request with an API token answers 403 with the code `license_read_only`
([API tokens](03-api-tokens.md#revoke-a-token), [API overview](04-api.md#new-in-1125)).

New in 1.1.24: an owner that a rule gives with **Assign** or **Set Owner Team** counts as set by hand, so vulnerability
routing by category never changes it; asset scopes take the owner roles of assets
([Playbooks](01-triage-rules.md#scope-and-asset-scope)). The API has vulnerability routing, the owner roles of
assets and how a finding got its owner ([API overview](04-api.md#new-in-1124)).

New in 1.1.23: the **Raw JSON** of a rule scope lists examples and keys to click, and names the key to use instead of
an unknown one ([Playbooks](01-triage-rules.md#scope-and-asset-scope)). The copy button of a new API token says
**Copied** only when the token really was copied ([API tokens](03-api-tokens.md#your-personal-token)).

New in 1.1.21: without a valid license Yaqiz is view only: rules cannot be changed or run, scheduled rules wait
([Playbooks](01-triage-rules.md#before-you-start)), requests with an API token are refused and no new token can be
created ([API tokens](03-api-tokens.md#revoke-a-token)). Through the API, a new person needs a name, an email address
and a password; a service user still needs only a username ([API overview](04-api.md#new-in-1121)).

New in 1.1.20: widget data groups findings by owner group and by owner, with totals, for the **Table** widget
([API overview](04-api.md#new-in-1120)).

New in 1.1.19: a rule condition that needs a value is refused without one, **Accept Risk** (now **Add to Accepted
Risk**) refuses a risk acceptance that does not exist, and the rule editor asks before it discards unsaved changes
([Playbooks](01-triage-rules.md#example-send-new-end-of-life-findings-to-the-server-team)). Findings created
through the API need a description ([API overview](04-api.md#new-in-1119)).

New in 1.1.18: the API reads and changes the Insights menu (now **Statistics**) ([API overview](04-api.md#new-in-1118)).

New in 1.1.16: the asset scope of a rule has an **Asset type** field
([Playbooks](01-triage-rules.md#scope-and-asset-scope)); the API downloads your endpoints as a spreadsheet
(`/api/v2/hierarchy/endpoints.csv/`), change plans have a `kind` (`assets` or `endpoints`), the Vulnerability explorer
returns `assets_active`, and NVD feed files have a `source` ([API overview](04-api.md#new-in-1116)).

New in 1.1.15: rule scopes take the filter **Asset type (endpoint, server …)**; **Set an Asset Field** stores
`asset_type` as the other forms do; the API has the software inventory under `/api/v2/software/`, the endpoint fields
and filters of assets, and `unmatched_asset_type` for **Many assets** uploads.

New in 1.1.14: a **Many assets** check of a large report answers 202 with an address to poll, rule scopes take the
filters **On end-of-life server (EOS/EOL)** and **Aged (past the aging threshold)**, and a finding's age follows the
aging methodology.

New to automation? Start with a playbook in dry-run mode ([Playbooks](01-triage-rules.md)): it records what it would
do and changes nothing.

## Related sections

* What an upload does: [Introduction to uploading](../import/01-introduction.md)
* Tickets in Jira and other trackers: [Issue trackers](../connectors/03-issue-trackers.md)
* Slack, Teams, email and webhooks: [Notifications](../connectors/04-notifications.md)
* The findings that playbooks act on: [Triage Findings](../findings/README.md), and the controls that lower their risk:
  [Controls](../findings/09-controls.md)
* Service users and roles: [Users, groups and roles](../administration/01-users-groups-roles.md)
* Who owns a vulnerability: [Owners and members](../assets/04-owners-and-members.md),
  [Vulnerability routing](../administration/10-vulnerability-routing.md) and
  [Default owners](../administration/11-default-owners.md)
* Upgrade steps: [Upgrading to 2.2.2](../upgrade-notes.md#upgrading-to-222),
  [Upgrading to 2.2.1](../upgrade-notes.md#upgrading-to-221),
  [Upgrading to 2.2.0](../upgrade-notes.md#upgrading-to-220),
  [Upgrading to 2.0.0](../upgrade-notes.md#upgrading-to-200),
  [Upgrading to 1.1.28](../upgrade-notes.md#upgrading-to-1128)
* Every API call with an example: [API queries](../support/03-api-queries.md)
* Every filter key: [Filter queries](../support/02-filter-queries.md)
