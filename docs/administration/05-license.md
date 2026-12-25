# License

[Documentation](../README.md) › [Administration](README.md)

A Yaqiz installation runs with a license file from your vendor. The license names who the installation is licensed
to, the installation it is for, until when, and how many assets and users it allows. This page explains how to read
the license status, get and install a license, what happens near and after the expiry date, what view only means and
what the limits block. Server-side license commands are in [Server commands](../support/01-server-commands.md).

## The License page

**Settings › License** has three cards.

![The Status card of Settings › License, with the Installation ID and its Copy button](../images/license-installation-id.png)

* **Status**, with a badge (**Licensed**, **Trial**, **Expiring soon**, **Expired, grace period**, **Expired** or **No
  license**) and a message, then:
  * **Installation ID**, with a **Copy** button *(new in 1.1.21)*: the ID your license is issued for;
  * **Licensed to**, **License id**, **Edition**;
  * **Issued for** *(new in 1.1.21)*: **This installation**. Before 1.1.25 it could also say **Any installation
    (issued before licenses named one)**; such a license is now refused *(changed in 1.1.25)*;
  * **Expires** (or **Trial ends**), **Days left**, **Grace period after expiry**;
  * **Mode**: **Full access**, or **View only (no changes, exports, reports or API tokens)**.
* **Usage**: **Assets** and **Users (active, excluding service users)**, each against the license limit.
* **Install a license**: for superusers.

Licenses are checked on the server itself; no internet connection is needed.

*(New in 2.0.4)* Two messages of the **Status** card, also shown by the **License** check of **Settings › System
status**, are about the installation, not about your license file:

* "License verification is unavailable: …" Yaqiz cannot check any license, for example because the installation is
  damaged. The badge then reads **unverifiable**, and Yaqiz is [view only](#view-only) until this is fixed; nothing is
  deleted. Reinstall from your vendor's package (an [upgrade](../installation.md#upgrade) over the same folder keeps
  your data), and contact your vendor if the message stays.
* "Warning: this installation's ID has changed from … to … since it was first recorded." A license issued for the
  earlier ID is refused. If you did not expect this, contact your vendor before you ask for another license.

## One license, one installation *(new in 1.1.21)*

Every installation has an **Installation ID**, like `YQI-7KQ2-M9XD-4TPR-H3WF`. Your vendor issues each license for one
Installation ID, and it works on that installation only. On another installation it is refused with *This license is
for installation …, and this installation is …. Ask your vendor for a license for ….*

You find the Installation ID:

* under **Settings › License**, with a **Copy** button;
* in the summary the installer prints;
* on the server, with `sudo ./deploy/license.sh --id` (`sudo ./deploy/license.sh` shows it with the status).

What keeps the ID, and the license with it:

* **Upgrades** keep the ID.
* **A backup restored onto a new server** keeps the ID, so the license keeps working after a move. Stop the old server:
  the license is for one installation.
* **A new installation without your data** (a test server, a reinstall from scratch) gets a new ID and needs its own
  license.

*(Changed in 1.1.25)* **A license that names no installation is refused.** Such a license (issued before 1.1.21, shown
as **Issued for: Any installation**) used to work on any server. Now it is not installed (*This license is not issued
for one installation, and a license works only on the installation it names. Ask your vendor for a license for
YQI-….*), and if one is still installed, Yaqiz is [view only](#view-only) until a license for this installation is
installed. Nothing is deleted. Ask your vendor for a license for your Installation ID before you upgrade from 1.1.24
or earlier to 1.1.25 or later: the upgrade stops before changing anything while such a license is installed
([Upgrading to 1.1.25](../upgrade-notes.md#upgrading-to-1125)).

## Get and install a license

You need to be a superuser.

1. Install Yaqiz. Without a license it runs [view only](#view-only), so you can already sign in and set it up.
2. Copy the **Installation ID** from **Settings › License** and send it to your vendor.
3. When the license file arrives, open **Settings › License**.
4. Paste the license text into the box (it starts with `-----BEGIN YAQIZ LICENSE-----`), or click **Choose file** and
   pick the `.lic` file (at most 64 KB).
5. Click **Install** if you pasted the text; a chosen file is installed at once.
6. Check the **Status** card: the new expiry date and limits, and **Issued for** **This installation**.

The new license replaces the current one immediately, without a restart: buttons come back and scheduled jobs start
again on their own. On the server, `sudo ./deploy/license.sh your-company.lic` does the same.

For a **renewal**, or more users and assets, send your vendor the Installation ID again and install the new file the
same way.

## Before and after the expiry date

* **From 30 days before**, the status is **Expiring soon** and a banner on every page warns superusers, with a
  **Manage license** link, so you can renew in time.
* **After the expiry date**, a grace period follows with full access: 14 days unless the license says otherwise. The
  status is **Expired, grace period**.
* **After the grace period**, Yaqiz is [view only](#view-only). Nothing is deleted, and installing the renewed license
  restores full access at once.
* **Without any license**, Yaqiz is view only from the start. Trials are licenses your vendor issues, usually short and
  without a grace period.

## View only

Without a valid license (none installed, a license for another installation, *(1.1.25)* a license that names no
installation, a license that cannot be verified, or after the grace period) people can look at every page and
nothing more. A red banner tells every user why. *(Changed in 1.1.21: before, exports, reports, API tokens and
scheduled jobs kept working.)*

| | Without a valid license |
|---|---|
| Sign in, open every page, search and filter | Yes |
| Your own profile, password and two-step sign-in | Yes |
| Revoke API tokens | Yes |
| Install a license (**Settings › License**, superusers) | Yes |
| Add, change, delete, upload, sync (administrators too) | No: the buttons are not shown, settings pages show their values without **Save** |
| CSV and Excel exports, generated reports, report previews | No: refused, and the buttons are not shown |
| Requests with an API token (scripts, CI pipelines), new tokens | No: refused |
| A token for a script that signs in with a user name and password (`POST /api/v3/auth/token/`, on the 1.x API `POST /api/v2/api-token-auth/`) *(1.1.26)* | No: refused before the password is checked; the token the user already has is kept |
| Scheduled jobs: connector syncs, scheduled playbooks, report e-mails, issue-tracker sync, advisory feeds, enrichment, the daily checks, *(new in 1.1.28)* the nightly ownership check, *(new in 2.2.0)* the clean-up of old reports, *(new in 2.2.2)* the check that ends a [control](../findings/09-controls.md) after its last day | They wait, and start again on their own once a license is installed |

The API answers 403 with the code `license_read_only`. *(Changed in 1.1.26)* Before, a script that asked for a token
with a user name and password got a new one while Yaqiz was view only: a token nothing could use, which replaced the
one the script had. Now it is refused, and the existing token works again as soon as a valid license is installed.

## The server clock *(new in 1.1.21)*

License dates are judged by the server clock. Turning the clock back does not bring an expired license back: Yaqiz also
goes by the latest date it has seen and by its newest records. While the clock is behind those, the **Status** message
and **Settings › System status** say so, and dates are judged by the latest date seen.

If the clock was set too far ahead by mistake:

1. Set the server clock right.
2. On the server, make a reset request:

   ```bash
   cd /opt/yaqiz && sudo ./deploy/license.sh --reset-clock
   ```

3. Send the request it prints to your vendor. They send back a reset code (a file).
4. Apply it:

   ```bash
   sudo ./deploy/license.sh --reset-clock reset.txt
   ```

A reset code works only on your installation, once, within 7 days, and only with the server clock showing the right
date. A new request replaces the previous one. The request and the reset are recorded in the audit log.

## Limits

When the license limits assets or users, the **Usage** card shows how many are in use. A limit blocks only creating
more assets or users than licensed; existing data and existing users are never affected. Service users do not count.
The API answers 403 with the code `license_limit`. While all licensed users are in use, someone who signs in through
LDAP or single sign-on for the first time gets no account and cannot sign in; the log of the `api` service says why.

*(New in 1.1.23)* When a connected tool finds new hosts after the asset limit is reached, it stops creating assets
and leaves the remaining records **New**. The tool's page and the summary of the sync say how many were not created
("… not created: asset limit reached (see the log)"); the sync itself carries on.

To free a seat, deactivate users who no longer need access with **Deactivate** on their page. *(Changed in 1.1.28)*
It first shows what changes for the owners of assets and vulnerabilities and lets you hand them over
([When someone loses access](01-users-groups-roles.md#when-someone-loses-access-new-in-1128)).

## What a license is and is not

A license file is signed, not encrypted: anyone can read what it says (your organization, the installation, the dates
and limits). Changing anything in it, such as a date or a limit, breaks the signature and the file is refused. Only your
vendor can issue one.

## Tamper resistance *(new in 1.1.22)*

The license check is part of the program, and from 1.1.22 the program is harder to change on the server:

* **The backend runs as compiled code.** Customer images contain compiled byte code, not readable source. Nothing you
  can see or do changes; the code is simply harder to read and edit.
* **The server checks its own files when it starts.** If a protected file, such as the license code or the
  view-only enforcement, has been changed, Yaqiz refuses to start and the log names the file. Other, non-critical
  changes are written to the log but do not stop the server.

A normal upgrade replaces the whole program, so it never trips this check. The check never looks at your data,
settings, certificates, backups, uploads or the files you are meant to edit (`.env`, `deploy/`).

This raises the effort needed to get around licensing. It is a strong deterrent, not an absolute guarantee: whoever
runs the server ultimately controls it. If Yaqiz reports a protected file as changed and you changed nothing, reinstall
from your vendor's package (an upgrade over the same folder keeps your data) and contact your vendor
([Troubleshooting](../support/05-troubleshooting.md)).

## Remove a license

A superuser can click **Remove** on the **Install a license** card. Yaqiz then becomes view only for everyone until a
license is installed again; nothing is deleted. Remove a license only when your vendor asks you to.

## Related

* [Installation › Licenses](../installation.md#licenses)
* [System status and audit log](06-system-status-and-audit.md): the **License** check
* [System settings](07-system-settings.md): read-only mode for maintenance
* [Server commands](../support/01-server-commands.md)
* [Troubleshooting](../support/05-troubleshooting.md)
