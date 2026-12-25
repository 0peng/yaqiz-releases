# API tokens

[Documentation](../README.md) › [Automation & API](README.md)

Scripts and CI/CD pipelines authenticate to the Yaqiz API with an API token instead of a password. This page explains
personal tokens and the tokens of service users, how long they last, how to replace a token without downtime and what to
do when one leaks. How to use a token in a call is shown in [API overview](04-api.md); setting up a pipeline in
[CI/CD pipelines](02-ci-cd.md). Creating service users is covered in
[Users, groups and roles](../administration/01-users-groups-roles.md).

*(new in 2.0.0)* Scripts call `/api/v3/`, documented at `/api/v3/docs/`. Scripts written for Yaqiz 1.x call `/api/v2/`;
the same token works on both. Whether `/api/v2/` still answers them depends on the switch **1.x API for scripts
(/api/v2/)** ([The 1.x API for scripts](#the-1x-api-for-scripts)).

## What a token is

* A token carries **all the permissions of its user**. Treat it like a password and keep it in a secret store.
* It is sent in every request as `Authorization: Token <token>`.
* It is **shown once**, when it is created. Yaqiz keeps only a fingerprint of it, so nobody, not even an administrator,
  can display it again. If it is lost, replace it.
* Each account has **at most one token**. Creating a new one replaces the old one, which stops working at once.
* A token is not affected by **Sign out after inactivity** or by the maximum length of a web session.
* A token cannot create a new token or change two-step verification for its own account: both need a sign-in in the
  web interface. So an expiring token cannot renew itself.

## Your personal token

1. Click your initials in the top-right corner and choose **API token** (or open **Profile** and find the **API token**
   card).
2. Click **Create token** and choose when it **Expires**: **In 30 days**, **In 90 days**, **In 180 days**, **In 365
   days** or **Never** (the default).
3. Click **Create token**. The dialog **Your new API token** shows the token: click the copy button and store it now.
   "Copy it now: it is not shown again."
4. Click **Done**.

*(new in 1.1.23)* Copying the token:

* The copy button says **Copied** ("Copied to clipboard") only when the token really was copied. Yaqiz reached over
  plain HTTP or a self-signed address, where browsers often refuse the clipboard, copies through a fallback.
* If the browser blocks copying altogether, Yaqiz selects the token for you and says "The browser blocked copying. The
  text is selected: press Ctrl+C to copy it." (Cmd+C on a Mac). Press the keys, then paste the token where you store
  it.
* One click on the token selects all of it ("Click to select the whole token"), ready to copy by hand.

The token is still shown only once. If you closed the dialog without storing it, click **Replace token** and copy the
new one.

After **Done**, the card shows the token's first characters, when it was **Created**, **Last used** and when it
**Expires**. *(New in 2.0.2)* A note on the card explains that these first characters are only a fingerprint, not a
token you can copy: the full token is shown once, with a copy button, when it is created or replaced, and cannot be
retrieved afterwards. An amber badge warns when it expires within 14 days; an expired token is marked **Expired** and
refused. The card also shows an example `curl` command that uploads a scan with the token (**Example: upload a scan**).

![The API token card with the token's first characters and its dates](../user-guide/images/01-api-token.png)

## Tokens of service users

A service user is an account for a pipeline or an integration. It cannot sign in to the web interface and does not need
two-step verification. A user administrator creates it and its token:

1. **Settings › Users › New user**: enter a **Username** such as `ci-payments`, tick **Service user** and click **Create
   user**.
2. Give it the **Uploader** role (called **API_Importer** before 2.0.0) on the organizations it uploads into (the
   **Members** tab of the organization), or another role if it needs more.
3. Open the user and click **Create token** on its **API token** card. Choose the expiry and copy the token from the
   dialog **New API token for ci-payments** into the CI system's secrets.

On the page of a person (not a service user), administrators see the same card without **Create token**: people create
their own token, and an administrator can only **Revoke** it, for example when someone leaves.
*(changed in 2.0.3)* For an account that holds permissions you do not hold, only a superuser sees the details of the
token.

## Replace a token without downtime

A token that is replaced stops working at once, so plan the switch:

1. Click **Replace token** on the card. Yaqiz warns: "The current token (…) stops working at once. Update every script
   and pipeline that uses it." Choose the expiry and click **Replace token**.
2. Copy the new token into every secret store that held the old one.
3. Run each pipeline once, or check **Last used**, to confirm that the new token works.

Set yourself a reminder before the expiry date; there is no automatic renewal. On the server, an administrator can also
create or replace a token with `docker compose exec api python manage.py drf_create_token -r <username>`
([Server commands](../support/01-server-commands.md)).

## Revoke a token

Click **Revoke** on the card and confirm **Revoke token**. The token stops working at once: scripts and pipelines that
use it are refused with "Invalid token.". Do this when a token may have leaked; it works even while the license has
expired or read-only mode is on.

*(changed in 2.0.3)* **Changing your password revokes your token too.** When you change your own password under
**Profile › Change password**, your token stops working at once, and the message **Password changed** does not mention
it. Create a new token and store it in every script that used the old one. Service users have no password to change, so
their tokens are not affected: use them for pipelines. A new password that an administrator sets for somebody does not
end that person's token; if the account may have been misused, click **Revoke** as well.

Deactivating a user also stops their token: requests with it are refused with "User inactive or deleted.". *(changed
in 1.1.28)* A user administrator does this with **Deactivate** on the user's page, which replaces the **Active**
checkbox: "They will no longer be able to sign in or use their API token." The dialog also shows what becomes of the
vulnerabilities and owner roles the user holds, and can hand them over to a person or a team
([Users, groups and roles](../administration/01-users-groups-roles.md)). **Reactivate** lets the account sign in again,
and the token it had works again unless it was revoked or has expired. Deleting a user deletes the token.

*(Changed in 1.1.21)* Without a valid license (none installed, a license for another installation, one that Yaqiz cannot
verify, or expired after its grace period) Yaqiz is view only: every request with an API token answers 403 with the code
`license_read_only`, and no new token can be created (**Create token** and **Replace token** are not shown; **Revoke**
is). Scripts and CI pipelines work again as soon as a license is installed. *(Changed in 1.1.25)* A license that names
no installation is not valid any more either, so it leaves Yaqiz view only too. *(Changed in 1.1.26)* A script that asks
for a token with a user name and password is refused as well ([Tokens from a script](#tokens-from-a-script)). See
[License](../administration/05-license.md#view-only).

Creating, replacing and revoking tokens is recorded in the audit log, with the token's first characters only.

## Tokens from a script

`POST /api/v3/auth/token/` with a user name and password returns a token. Every call creates a **new** token and the
previous one stops working, so a pipeline must not call it on every run: create the token once and store it. Accounts
with two-step verification also send the current code as `code`. Single sign-on accounts (OpenID Connect or, *(new in
2.1.0)*, SAML) have no password and create their token in the web interface. See
[API queries](../support/03-api-queries.md).

*(Changed in 1.1.26)* While Yaqiz is view only, without a valid license, this call answers 403 with the code
`license_read_only`, before the password is checked, and the token the user already has is kept. Before 1.1.26 it
returned a new token that nothing could use, and the token in use stopped working. The script works again with its
stored token as soon as a license is installed.

## The 1.x API for scripts

*(new in 2.0.0)* `/api/v3/` offers the calls of `/api/v2/` with the names the app uses: `assessments/` and `scans/`,
`upload/` and `upload/update/`, `upload_format`, `assessment_name` and so on ([API overview](04-api.md#new-in-200)).
`/api/v2/`, the 1.x API for scripts, keeps the 1.x names for scripts written before 2.0.0. The switch **1.x API for
scripts (/api/v2/)** under **Settings › System settings › API** decides whether it answers them:

* It is on after an upgrade from 1.x, so scripts and pipelines keep working, and off on a new installation.
* While it is off, a request to `/api/v2/` with an API token, and `POST /api/v2/api-token-auth/`, are refused with
  `410 Gone` and the code `legacy_api_off`. The token itself still works on `/api/v3/`.
* `/api/v2/health/` and incoming webhooks (`/api/v2/hooks/…`) answer whether the switch is on or off, and so does the
  web interface.

**Settings › System status** shows, under **1.x API for scripts**, how many script calls `/api/v2/` answered in the
last 30 days and who called last. Move each script to `/api/v3/`, and turn the switch off once nothing calls `/api/v2/`
any more ([Upgrading to 2.0.0](../upgrade-notes.md#upgrading-to-200)).
*(changed in 2.0.3)* Everyone who may edit the system settings can turn the switch off; only a superuser can turn it on
again.

## When a call is refused

| Answer | What to do |
|---|---|
| 401 "Invalid token." | The token was replaced or revoked, or mistyped: create a new one. *(Since 2.0.3)* It is also revoked when its owner changes their own password |
| 401 "Token expired." | Replace it, and choose a longer expiry if needed |
| 401 "User inactive or deleted." | The account was deactivated: ask a user administrator to **Reactivate** it *(changed in 1.1.28: before, the **Active** checkbox)* |
| 403 | The token works, but its user lacks the permission: check the user's roles |
| 403 with the code `license_read_only` | *(Since 1.1.21)* Yaqiz is view only, without a valid license: an administrator installs one under **Settings › License**. *(Since 1.1.26)* Also the answer to `POST /api/v3/auth/token/`; keep the stored token |
| 410 with the code `legacy_api_off` | *(new in 2.0.0)* The script calls `/api/v2/` while the 1.x API for scripts is off: move it to `/api/v3/`, or ask a superuser to turn the switch on again ([The 1.x API for scripts](#the-1x-api-for-scripts)) |

## Related

* [API overview](04-api.md)
* [CI/CD pipelines](02-ci-cd.md)
* [Sign-in](../administration/02-sign-in.md)
* [System status and audit log](../administration/06-system-status-and-audit.md)
