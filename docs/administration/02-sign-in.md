# Sign-in

[Documentation](../README.md) › [Administration](README.md)

Yaqiz accepts three kinds of accounts: local accounts with a Yaqiz password, directory accounts (LDAP or Active
Directory) and single sign-on accounts (OpenID Connect). This page explains each of them, two-step verification and how
to reset it, signing out after inactivity, and the protection against password guessing. The settings are in
**Settings › System settings**, section **Users**, except LDAP and single sign-on, which are set on the server. Who may
do what once signed in is covered in [Users, groups and roles](01-users-groups-roles.md).

![Sign-in page with a heading and four highlights on the left, and the Yaqiz mark, an administrator message and
the username and password form on the right](../user-guide/images/01-sign-in.png)

*(Changed in 1.1.26)* On a wide screen, the left half of the sign-in page says what Yaqiz is for, with a short summary
and four highlights; the form is on the right, under the Yaqiz mark, a lime ring on a near-black disc. The message
above the form is the **Login banner** (**Settings › System settings**, section **Banners**).

## Local accounts

A user administrator creates local accounts under **Settings › Users** ([Users, groups and
roles](01-users-groups-roles.md)) and gives the person an initial password.

* Passwords have at least 9 characters; raise the minimum with **Minimum password length** (section **Users**). A
  password is also refused when it is too common, entirely numeric or too similar to the user name or email.
* People change their password under **Profile › Change password**. Yaqiz does not force a change at first sign-in, so
  ask people to change an initial password at once.
* There is no "forgot password" link. To set a new password, open the user under **Settings › Users** and fill in
  **New password** in **Profile & access**, then click **Save**.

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
* the user's page shows **Sign-in: Directory (LDAP)**. Passwords are changed in the directory, not in Yaqiz.

## Single sign-on (OpenID Connect)

The server administrator sets the `YQ_OIDC_*` variables and registers `https://vm.example.com/oidc/callback/` (your own
address) as the redirect URI at the identity provider. Then:

* the sign-in page shows a **Sign in with …** button, followed by the name of your identity provider;
* an account is created at the first sign-in and bound to the provider's subject identifier, never to the name or email
  address it sends;
* the user's page shows **Sign-in: Single sign-on**. Two-step verification is the identity provider's job.

Once everyone signs in through single sign-on or LDAP, turn off **Allow password sign-in** (section **Users**).
Superusers can still sign in with a password as a break-glass path.

## Sign out after inactivity

**Sign out after inactivity** (section **Users**) signs people out of the web interface after a time without activity:
clicks, typing, scrolling or changes, in any Yaqiz tab of their browser. A page that only refreshes itself is not
activity, so an unattended screen is signed out.

1. Enter the minutes: 30 by default, from 5 to 1440 (24 hours); `0` turns it off.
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

*(New in 2.0.0)* **Settings › Users** marks a locked account **Locked**. To lift every lock on it at once, for every
address, open the user and click **Unlock**, then confirm ([Users, groups and roles](01-users-groups-roles.md#users)).
Unlocking an account that holds permissions you do not hold needs a superuser. On the server,
`docker compose exec api python manage.py unlock_account <username>` does the same; before 2.0.0 it was the only way.

## The login banner

A **Login banner** (section **Banners**) is shown above the sign-in form, for example an acceptable-use notice.

## Related

* [Users, groups and roles](01-users-groups-roles.md)
* [System settings](07-system-settings.md)
* [System status and audit log](06-system-status-and-audit.md)
* [API tokens](../automation/03-api-tokens.md)
* [Troubleshooting](../support/05-troubleshooting.md): people who cannot sign in
