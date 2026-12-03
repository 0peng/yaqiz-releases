# Automation & API

[Documentation](../README.md)

Yaqiz can do the routine part of vulnerability management for you. Triage rules assign owners, set priorities, open
tickets and send messages when findings arrive or change. CI/CD pipelines import their scan results on every build. And
everything you do in the web interface can also be scripted through the REST API with an API token. The pages of this
section are for analysts, team leads, DevOps engineers and administrators on Yaqiz 1.1.16; what is new in this release
is marked *(new in 1.1.16)*.

| Page | What it covers |
|---|---|
| [Triage rules](01-triage-rules.md) | The Triage Engine: triggers, conditions, actions, dry runs, runs and deliveries |
| [CI/CD pipelines](02-ci-cd.md) | Imports from pipelines, the import API, the **Automate from CI/CD** card |
| [API tokens](03-api-tokens.md) | Personal and service-user tokens, expiry, rotation and revocation |
| [API overview](04-api.md) | Base URL, authentication, paging, errors, refused filter keys |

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
