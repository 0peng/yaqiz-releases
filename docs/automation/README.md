# Automation & API

[Documentation](../README.md)

Yaqiz can do the routine part of vulnerability management for you. Triage rules assign owners, set priorities, open
tickets and send messages when findings arrive or change. CI/CD pipelines import their scan results on every build. And
everything you do in the web interface can also be scripted through the REST API with an API token. The pages of this
section are for analysts, team leads, DevOps engineers and administrators. Written for Yaqiz 1.1.26, which gives a
script no API token while Yaqiz is view only, and changes no finding group while finding groups are turned off; what
each release added is marked with its version, such as *(new in 1.1.24)*.

| Page | What it covers |
|---|---|
| [Triage rules](01-triage-rules.md) | The Triage Engine: triggers, conditions (a value is required, *1.1.19*), actions, owners that count as set by hand *(new in 1.1.24)*, scopes (asset type, *new in 1.1.16*; examples and keys, *new in 1.1.23*; owners, *new in 1.1.24*), dry runs, runs and deliveries, rules while Yaqiz is view only *(1.1.21)* |
| [CI/CD pipelines](02-ci-cd.md) | Imports from pipelines, the import API, the **Automate from CI/CD** card, owners by category for imported findings *(new in 1.1.24)*, refusals without a valid license *(1.1.21)* |
| [API tokens](03-api-tokens.md) | Personal and service-user tokens, copying a new token *(new in 1.1.23)*, expiry, rotation and revocation, no tokens while Yaqiz is view only *(changed in 1.1.21, 1.1.25 and 1.1.26)* |
| [API overview](04-api.md) | Base URL, authentication, paging, errors, refused filter keys, and what each release changed in the API, from vulnerability routing and asset owners *(new in 1.1.24)* to a license that names no installation *(new in 1.1.25)* and the Finding groups switch *(new in 1.1.26)* |

New in 1.1.26: while Yaqiz is view only, `POST /api/v2/api-token-auth/` answers 403 with the code `license_read_only`
before the password is checked, and the user's token is kept
([Tokens from a script](03-api-tokens.md#tokens-from-a-script)). While **Finding groups** is turned off under
**Settings › System Settings**, `/api/v2/finding-groups/` makes, renames and deletes no group (403), and
`/api/v2/findings/bulk/` refuses a change of `finding_group` (400) ([API overview](04-api.md#new-in-1126)).

New in 1.1.25: a license that names no installation is refused, and while such a license is still installed Yaqiz is
view only: every request with an API token answers 403 with the code `license_read_only`
([API tokens](03-api-tokens.md#revoke-a-token), [API overview](04-api.md#new-in-1125)).

New in 1.1.24: an owner that a rule gives with **Assign** or **Set Owner Team** counts as set by hand, so vulnerability
routing by category never changes it; asset scopes take the owner roles of assets
([Triage rules](01-triage-rules.md#scope-and-asset-scope)). The API has vulnerability routing, the owner roles of
assets and how a finding got its owner ([API overview](04-api.md#new-in-1124)).

New in 1.1.23: the **Raw JSON** of a rule scope lists examples and keys to click, and names the key to use instead of
an unknown one ([Triage rules](01-triage-rules.md#scope-and-asset-scope)). The copy button of a new API token says
**Copied** only when the token really was copied ([API tokens](03-api-tokens.md#your-personal-token)).

New in 1.1.21: without a valid license Yaqiz is view only: rules cannot be changed or run, scheduled rules wait
([Triage rules](01-triage-rules.md#before-you-start)), requests with an API token are refused and no new token can be
created ([API tokens](03-api-tokens.md#revoke-a-token)). Through the API, a new person needs a name, an email address
and a password; a service user still needs only a username ([API overview](04-api.md#new-in-1121)).

New in 1.1.20: widget data groups findings by owner group and by owner, with totals, for the **Table** widget
([API overview](04-api.md#new-in-1120)).

New in 1.1.19: a rule condition that needs a value is refused without one, **Accept Risk** refuses a risk acceptance
that does not exist, and the rule editor asks before it discards unsaved changes
([Triage rules](01-triage-rules.md#example-send-new-end-of-life-findings-to-the-server-team)). Findings created
through the API need a description ([API overview](04-api.md#new-in-1119)).

New in 1.1.18: the API reads and changes the Insights menu ([API overview](04-api.md#new-in-1118)).

New in 1.1.16: the asset scope of a rule has an **Asset type** field
([Triage rules](01-triage-rules.md#scope-and-asset-scope)); the API downloads your endpoints as a spreadsheet
(`/api/v2/hierarchy/endpoints.csv/`), change plans have a `kind` (`assets` or `endpoints`), the Vulnerability Explorer
returns `assets_active`, and NVD feed files have a `source` ([API overview](04-api.md#new-in-1116)).

New in 1.1.15: rule scopes take the filter **Asset type (endpoint, server …)**; **Set an Asset Field** stores
`asset_type` as the other forms do; the API has the software inventory under `/api/v2/software/`, the endpoint fields
and filters of assets, and `unmatched_asset_type` for **Many assets** imports.

New in 1.1.14: a **Many assets** check of a large report answers 202 with an address to poll, rule scopes take the
filters **On end-of-life server (EOS/EOL)** and **Aged (past the aging threshold)**, and a finding's age follows the
aging methodology.

New to automation? Start with a rule in dry-run mode ([Triage rules](01-triage-rules.md)): it records what it would do
and changes nothing.

## Related sections

* What an import does: [Introduction to importing](../import/01-introduction.md)
* Tickets in Jira and other trackers: [Issue trackers](../connectors/03-issue-trackers.md)
* Slack, Teams, email and webhooks: [Notifications](../connectors/04-notifications.md)
* The findings that rules act on: [Triage Findings](../findings/README.md)
* Service users and roles: [Users, groups and roles](../administration/01-users-groups-roles.md)
* Every API call with an example: [API queries](../support/03-api-queries.md)
* Every filter key: [Filter queries](../support/02-filter-queries.md)
