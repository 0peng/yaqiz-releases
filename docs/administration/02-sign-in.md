# Sign-in

[Documentation](../README.md) › [Administration](README.md)

Yaqiz accepts three kinds of accounts: local accounts with a Yaqiz password, directory accounts (LDAP or Active
Directory) and single sign-on accounts (OpenID Connect and, *new in 2.1.0*, SAML 2.0). This page explains each of them,
two-step verification and how to reset it, how groups of your directory or identity provider become teams in Yaqiz
*(new in 2.1.0)*, signing out after inactivity, the protection against password guessing, and who may relax these
settings *(changed in 2.0.3)*. The settings are in **Settings › System settings**, section **Users**, except LDAP and
single sign-on, which are set on the server. Who may do what once signed in is covered in [Users, groups and
roles](01-users-groups-roles.md).

![Sign-in page with a heading and four highlights on the left, and the Yaqiz mark, an administrator message and
the username and password form on the right](../user-guide/images/01-sign-in.png)

*(Changed in 1.1.26)* On a wide screen, the left half of the sign-in page says what Yaqiz is for, with a short summary
and four highlights; the form is on the right, under the Yaqiz mark, a lime ring on a near-black disc. The message
above the form is the **Login banner** (**Settings › System settings**, section **Banners**).

## Local accounts

A user administrator creates local accounts under **Settings › Users** ([Users, groups and
roles](01-users-groups-roles.md)) and gives the person an initial password.

* *(Changed in 2.2.5)* On a new installation, a new password needs at least 15 characters, as NIST recommends when a
  password is the only proof. An installation made with an earlier version keeps its number: 9, unless somebody changed
  it. When it is below 15 and two-step verification is not required for everybody, **Settings › System status**
  recommends to raise it with **Minimum password length** (section **Users**; never less than 9). Passwords that exist
  keep working.
* A password is also refused when it is too common, entirely numeric or too similar to the user name or email.
* People change their password under **Profile › Change password**. Yaqiz does not force a change at first sign-in, so
  ask people to change an initial password at once. *(Changed in 2.0.3)* Changing their own password also revokes their
  API token: scripts that use it need a new one ([API tokens](../automation/03-api-tokens.md)).
* There is no "forgot password" link. To set a new password, open the user under **Settings › Users** and fill in
  **New password** in **Profile & access**, then click **Save**. If someone else may have used the account, also click
  **Revoke** on its **API token** card.

## Two-step verification

Two-step verification adds a 6-digit code from an authenticator app to every sign-in. It is for local and directory
accounts; single sign-on users rely on their identity provider, and service users are exempt.

* People turn it on themselves under **Profile › Two-step verification**. They get 10 recovery codes, each usable once.
* **Require two-step verification** (section **Users**) makes every local and LDAP user set it up at their next
  sign-in.
* **Require two-step verification for administrators** does the same for superusers and for users whose global role
  (their own or a group's) may manage users, roles or system settings. It is on for new installations.
* Any settings administrator can switch these options on; only a superuser can switch them off. Nobody is locked out:
  an account without two-step verification sets it up at its next sign-in.
* **Settings › System status** warns while administrators sign in with a password alone.

![Two-step verification card with the QR code and setup key](../user-guide/images/01-two-step-setup.png)

**Reset two-step verification.** When someone has lost both their phone and their recovery codes:

1. Confirm who they are, for example by calling them back.
2. Open their page under **Settings › Users** and click **Reset MFA** (shown while their two-step verification is on).
3. Confirm **Reset MFA**. Their authenticator and recovery codes are removed. Until they set it up again, their
   password alone signs them in; when two-step verification is required, they set it up at their next sign-in.

You cannot reset your own account this way, and only a superuser can reset an account that holds permissions you do not
hold. Every reset is recorded in the audit log. If the only administrator is locked out, a server administrator runs
`docker compose exec api python manage.py reset_mfa <username>` in the installation folder
([Server commands](../support/01-server-commands.md)).

## Directory accounts (LDAP / Active Directory)

The server administrator sets the `YQ_LDAP_*` variables in `.env` and restarts Yaqiz (installation guide, section 4a).
Then:

* the sign-in page asks for the directory account, and people use their usual directory password;
* an account is created at the first sign-in, without permissions: it joins the **Default group** with its role, if you
  set one (section **Users**), otherwise grant roles by hand;
* *(new in 2.1.0)* the groups of the directory can decide the teams ([SSO group
  mappings](#sso-group-mappings-new-in-210));
* the user's page shows **Sign-in: Directory (LDAP)**. Passwords are changed in the directory, not in Yaqiz.

*(Changed in 2.2.5)* When an authority of your own signed the certificate of the directory, the file of this authority
(`YQ_LDAP_CA_FILE`, or a `.crt` file in `deploy/ca/`) may be PEM or the binary format of Windows (DER). From spring 2027
on, Yaqiz checks these certificates more strictly, and **Settings › System status** already names those that will not
pass ([Certificates of your own
authorities](../support/05-troubleshooting.md#certificates-of-your-own-authorities-new-in-225)).

## Single sign-on (OpenID Connect)

The server administrator sets the `YQ_OIDC_*` variables and registers `https://vm.example.com/oidc/callback/` (your own
address) as the redirect URI at the identity provider. Then:

* the sign-in page shows a **Sign in with …** button, followed by the name of your identity provider;
* an account is created at the first sign-in and bound to the provider's subject identifier, never to the name or email
  address it sends;
* *(new in 2.1.0)* the groups the provider sends can decide the teams ([SSO group
  mappings](#sso-group-mappings-new-in-210));
* the user's page shows **Sign-in: Single sign-on**. Two-step verification is the identity provider's job.

## Single sign-on (SAML 2.0)

*(New in 2.1.0. Use 2.2.1 or later: on a standard installation of 2.1.0 or 2.2.0 a SAML sign-in could not complete.)*
Yaqiz works with SAML 2.0 identity providers such as Microsoft Entra ID, AD FS, Okta, Google Workspace and Keycloak. The
site must be on HTTPS, and people must open it under the address in `YQ_SITE_URL`. LDAP, OpenID Connect and SAML can be
on at the same time.

The server administrator sets it up in the installation folder. Use your own address instead of `vm.example.com`:

1. Set `YQ_SAML_ENABLED=true` in `.env` and run `docker compose up -d`. Yaqiz then describes itself at
   `https://vm.example.com/saml2/metadata/`.
2. Register Yaqiz at the identity provider. Many providers can import the page of step 1. By hand, enter these values;
   every address ends with a slash:

   | At the provider | Value |
   |---|---|
   | Entity ID, also called identifier or audience | `https://vm.example.com/saml2/metadata/` |
   | Address for answers, also called reply URL or ACS URL | `https://vm.example.com/saml2/acs/` |
   | Start address, also called sign-on URL or home URL: where Yaqiz's tile in the provider's app list leads | `https://vm.example.com/saml2/login/` |
   | Logout URL (optional) | `https://vm.example.com/saml2/ls/` |
   | Signatures | The response **and** the assertion in it, with SHA-256 |

3. Tell Yaqiz about the provider in `.env`, then run `docker compose up -d` again:

   | Setting | What to enter |
   |---|---|
   | `YQ_SAML_PROVIDER_NAME` | The name on the sign-in button, for example `Corporate SSO` |
   | `YQ_SAML_IDP_METADATA_URL` | The address of the provider's metadata, starting with `https://`. If the server cannot reach it, save the metadata as `deploy/ca/idp-metadata.xml` and set `YQ_SAML_IDP_METADATA_FILE=/etc/yaqiz/ca/idp-metadata.xml` instead |
   | `YQ_SAML_ATTR_USERNAME`, `YQ_SAML_ATTR_EMAIL`, `YQ_SAML_ATTR_FIRST_NAME`, `YQ_SAML_ATTR_LAST_NAME`, `YQ_SAML_ATTR_GROUPS` | The names under which the provider sends the user name, the email address, the first and last name and the groups. The defaults are `uid`, `email`, `givenName`, `sn` and `groups`; the names Entra ID uses are in `.env.example` |
   | `YQ_SAML_WANT_RESPONSE_SIGNED`, `YQ_SAML_WANT_ASSERTIONS_SIGNED` | Both signatures are required by default. For a provider that can sign only one, such as Google Workspace, set the other to `false`. An answer without any signature is always refused |
   | `YQ_SAML_ALLOW_UNSOLICITED` | `true` also accepts sign-ins that start at the provider, such as the tiles of Google Workspace and Okta. This is less safe: Yaqiz then no longer checks that the sign-in was started in this browser. Set it only if your people need these tiles. By default people start at Yaqiz's sign-in page, or at the start address above |

4. Open **Settings › System status**: the **Sign-in** check says what is wrong with the settings, for example that the
   provider's metadata could not be downloaded.
5. Sign in with the new button. Until it works, keep an administrator's session open in another browser.

Then:

* the sign-in page shows a **Sign in with …** button, followed by the name of your identity provider;
* an account is created at the first sign-in, without permissions: it joins the **Default group**, if you set one, and
  the teams of the [SSO group mappings](#sso-group-mappings-new-in-210);
* the user name the provider sends decides which account it is, in any letter case. SAML never takes over an account
  made in another way: if a local, LDAP or OpenID Connect account already uses the name, the sign-in is refused until
  that account gets another user name;
* the user's page shows **Sign-in: Single sign-on (SAML)**. Two-step verification is the identity provider's job;
* **Sign out** ends the session in Yaqiz only. A sign-out at the provider also ends it in Yaqiz, if the provider sends
  its logout by redirect;
* *(new in 2.2.5)* an answer with a document type declaration (DTD) is refused. Identity providers do not send one.

<img src="../images/sign-in-sso.png" width="420" alt="The sign-in form with the button Sign in with Corporate SSO above the fields for the user name and the password">

When a sign-in is refused, the sign-in page says "Single sign-on did not complete." The log of the `api` service says
why ([Troubleshooting](../support/05-troubleshooting.md#saml-sign-in-does-not-complete)):

```bash
docker compose logs api --since 10m | grep SAML
```

The complete guide is in the release package: `docs/on-prem-installation.md`, section 4a, *SAML 2.0 single sign-on*. It
has the steps for Entra ID, AD FS, Okta, Google Workspace and Keycloak, every setting, a key pair of Yaqiz's own for
signed requests and encrypted answers, and the messages of the log.

Once everyone signs in through single sign-on or LDAP, turn off **Allow password sign-in** (section **Users**).
Superusers can still sign in with a password as a break-glass path.

## SSO group mappings *(new in 2.1.0)*

**Settings › SSO group mappings** puts the members of a group of your directory or identity provider into a Yaqiz team
(a group under **Settings › Groups**), with a role in the team if you choose one. It works for LDAP, OpenID Connect and
SAML accounts and is applied at every sign-in, so access follows your directory.

1. Click **New mapping**.
2. Choose the **Identity provider**: **OIDC**, **LDAP** or **SAML**, the way these people sign in.
3. Enter the **Provider group** as the provider sends it. Letter case does not count:

   | Identity provider | Provider group | Read from |
   |---|---|---|
   | **LDAP** | The full name (DN) of the group, for example `CN=AppSec,OU=Groups,DC=corp,DC=example,DC=com` | The person's `memberOf` attribute |
   | **OIDC** | The group as the provider sends it | The claim `groups` in the answer of `YQ_OIDC_USERINFO_ENDPOINT`; for another claim, set `YQ_OIDC_GROUPS_CLAIM` in `.env` |
   | **SAML** | The group as the provider sends it; for Entra ID its Object ID | The attribute `groups`; for another one, set `YQ_SAML_ATTR_GROUPS` in `.env` |

4. Choose the **Yaqiz team** and its **Role in team**, or leave **Membership only (no role)**.
5. Click **Create mapping**.

![SSO group mappings with three examples: an LDAP group mapped to Server team as membership only, an OIDC group to
Security engineers with the role Analyst, and a SAML group to Database team with the role
Maintainer](../images/settings-sso-group-mappings.png)

At each sign-in of a person through that provider:

* they join the team of every mapping whose provider group they are in, with the role of the mapping;
* they leave the mapped teams whose provider group they are no longer in, also when someone added them by hand, and
  also when the provider sends no groups at all;
* teams without a mapping for this identity provider stay as they are, and nobody leaves the **Default group**.

A person has one role in each team: do not map two provider groups to the same team with different roles. When you
delete the last mapping of a team, or choose another team in it, the members of the earlier team stay in it: use
**Remove from group** on the group's page. When a sign-in takes a person out of a team, no handover is offered:
**Scope › Assets › Data quality** counts the vulnerabilities whose owner can no longer see them, and **Check owners**
removes these owners ([Data quality](../assets/09-data-quality.md#fixes)).

Changing the mappings needs **Manage groups** (`config.groups`). You can map only to a team and a role whose permissions
you hold yourself; superusers can map to any.

## Sign out after inactivity

**Sign out after inactivity** (section **Users**) signs people out of the web interface after a time without activity:
clicks, typing, scrolling or changes, in any Yaqiz tab of their browser. A page that only refreshes itself is not
activity, so an unattended screen is signed out.

1. Enter the minutes: 30 by default, from 5 to 1440 (24 hours); `0` turns it off. *(Changed in 2.0.3)* Only a
   superuser can lengthen the time or turn it off.
2. Click **Save settings**.

A minute before, people see **Still there?** with **Stay signed in**. Whatever the activity, a session also ends after
its maximum length, 12 hours by default (`YQ_SESSION_AGE_SECONDS` on the server). API tokens are not affected.

![Sign out after inactivity set to 30 minutes](../user-guide/images/07-sign-out-inactivity.png)

## Sign-in protection

**Sign-in protection** (section **Users**) shows the limits that protect accounts from password guessing:

* 10 failed attempts from one address lock that address out of the account for 15 minutes; wrong codes count too;
* 50 failed attempts from all addresses lock the account for everyone except browsers that signed in to it before, and
  superusers get an alert that leads to the user's page;
* at most 20 sign-in requests per minute come from one address.

The server administrator changes them in `.env` (`YQ_LOGIN_LOCKOUT_ATTEMPTS`, `YQ_LOGIN_LOCKOUT_SECONDS`,
`YQ_LOGIN_LOCKOUT_ACCOUNT_ATTEMPTS`, `YQ_LOGIN_RATE`).

*(Changed in 2.0.3)* The same limits hold in the profile: a wrong **Current password** under **Change password** and a
wrong code under **Two-step verification** count as failed attempts. After **Unlock** or a new password, a browser
counts as one that signed in before only from its next sign-in on.

*(New in 2.0.0)* **Settings › Users** marks a locked account **Locked**. To lift every lock on it at once, for every
address, open the user and click **Unlock**, then confirm ([Users, groups and roles](01-users-groups-roles.md#users)).
Unlocking an account that holds permissions you do not hold needs a superuser. On the server,
`docker compose exec api python manage.py unlock_account <username>` does the same; before 2.0.0 it was the only way.

## Who can relax these settings *(changed in 2.0.3)*

Everyone who holds **Edit system settings** can make sign-in stricter. Only a superuser can relax it again:

* switch **Require two-step verification** or **Require two-step verification for administrators** off;
* turn **Allow password sign-in** on again;
* lower the **Minimum password length**;
* raise the minutes of **Sign out after inactivity**, or set them to `0`;
* turn **1.x API for scripts (/api/v2/)** on (section **API**).

For anyone else, **Save settings** answers, for example, "Only superusers can lower the minimum password length." and
saves nothing.

## The login banner

A **Login banner** (section **Banners**) is shown above the sign-in form, for example an acceptable-use notice.

## Related

* [Users, groups and roles](01-users-groups-roles.md)
* [System settings](07-system-settings.md)
* [System status and audit log](06-system-status-and-audit.md)
* [API tokens](../automation/03-api-tokens.md)
* [Troubleshooting](../support/05-troubleshooting.md): people who cannot sign in
