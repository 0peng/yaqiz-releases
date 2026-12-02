# License

[Documentation](../README.md) › [Administration](README.md)

A Yaqiz installation runs with a license file from your vendor. The license names who the installation is licensed
to, until when, and how many assets and users it allows. This page explains how to read the license status, install or
renew a license, what happens near and after the expiry date, and what the limits block. Server-side license commands
are in [Server commands](../support/01-server-commands.md).

## The License page

**Settings › License** has three cards.

* **Status**, with a badge (**Licensed**, **Trial**, **Expiring soon**, **Expired, grace period**, **Expired** or **No
  license**) and a message, then: **Licensed to**, **License id**, **Edition**, **Expires** (or **Trial ends**), **Days
  left**, **Grace period after expiry** and **Mode**: **Full access**, or **Read-only (viewing and exporting still
  work)**.
* **Usage**: **Assets** and **Users (active, excluding service users)**, each against the license limit.
* **Install a license**: for superusers.

Licenses are checked on the server itself; no internet connection is needed.

## Install or renew a license

You need to be a superuser.

1. Open **Settings › License**.
2. Paste the license text into the box (it starts with `-----BEGIN YAQIZ LICENSE-----`), or click **Choose file** and
   pick the `.lic` file from your vendor (at most 64 KB).
3. Click **Install** if you pasted the text; a chosen file is installed at once.
4. Check the **Status** card: the new expiry date and limits.

The new license replaces the current one immediately. On the server, `./deploy/license.sh customer.lic` does the same,
and `./deploy/license.sh` shows the status.

## Before and after the expiry date

* **From 30 days before**, the status is **Expiring soon** and a banner on every page warns superusers, with a
  **Manage license** link, so you can renew in time.
* **After the expiry date**, a grace period follows with full access: 14 days unless the license says otherwise. The
  status is **Expired, grace period**.
* **After the grace period**, Yaqiz is **read-only**: everyone can still sign in, view, search and export, revoke API
  tokens, and a superuser can install a license. Nothing is deleted. Changes and imports are refused until a valid
  license is installed; the API answers 403 with the code `license_read_only`. A red banner tells every
  user why.
* **Without any license**, Yaqiz is read-only from the start. Trials are licenses your vendor issues, usually short and
  without a grace period.

## Limits

When the license limits assets or users, the **Usage** card shows how many are in use. A limit blocks only creating
more assets or users than licensed; existing data and existing users are never affected. Service users do not count.
The API answers 403 with the code `license_limit`.

To free a seat, deactivate users who no longer need access ([Users, groups and roles](01-users-groups-roles.md)).

## Remove a license

A superuser can click **Remove** on the **Install a license** card. Yaqiz then becomes read-only for everyone until a
license is installed again; nothing is deleted. Remove a license only when your vendor asks you to.

## Related

* [System status and audit log](06-system-status-and-audit.md): the **License** check
* [System settings](07-system-settings.md): read-only mode for maintenance
* [Server commands](../support/01-server-commands.md)
* [Troubleshooting](../support/05-troubleshooting.md)
