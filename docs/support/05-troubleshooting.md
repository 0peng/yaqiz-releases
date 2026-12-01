# 5. Troubleshooting

Symptoms that administrators and support meet most often, each with the check that finds the cause and the fix. The
examples use the address `vm.example.com` and the IP address `10.0.0.10`: put in your own. Commands run on the server in
the installation folder (`cd /opt/yaqiz`), with `sudo` when you are not `root`; they are explained in
[1. Server commands](01-server-commands.md). Written for **Yaqiz 1.1.12**.

**Start here, whatever the problem:**

```bash
sudo ./deploy/status.sh
```

It shows the services, whether the web address answers, the checks of **Settings › System Status** and the errors of
the last 30 minutes. When the cause is not clear, collect a support bundle (secrets removed) and send its file to the
vendor:

```bash
sudo ./deploy/support-bundle.sh
```

Contents:

* [The site and signing in](#the-site-and-signing-in)
* [Certificates](#certificates)
* [People see nothing, or not enough](#people-see-nothing-or-not-enough)
* [Imports](#imports)
* [Numbers that look wrong](#numbers-that-look-wrong)
* [Connectors, tickets, email and advisories](#connectors-tickets-email-and-advisories)
* [Scripts and the API](#scripts-and-the-api)
* [Upgrades](#upgrades)
* [Server resources and license](#server-resources-and-license)

---

## The site and signing in

| Symptom | Check | Fix |
|---|---|---|
| The site does not open at all | `sudo docker compose ps` (every service `running`, `healthy`); `sudo docker compose logs --since 30m web api` | `sudo docker compose up -d`; if a service keeps restarting, its log names the reason |
| **Bad Request (400)** when opening the site by its IP address or another name | `sudo grep -E '^YQ_(SITE_URL\|ALLOWED_HOSTS\|CSRF_TRUSTED_ORIGINS)=' .env` | Yaqiz answers only the names in `YQ_ALLOWED_HOSTS` (by default the name of `YQ_SITE_URL`). Add every name and IP people use, see below |
| The name opens a different server, for example the old tool it replaces | `nslookup vm.example.com` on a user's computer | The DNS record points elsewhere: ask the DNS administrator to point the name at the Yaqiz server. Nothing to change in Yaqiz |
| Sign-in goes round in a loop, or "CSRF verification failed" | `sudo grep '^YQ_SITE_URL=' .env` | `YQ_SITE_URL` must be exactly the address people type (scheme, name, port). Other addresses go in `YQ_CSRF_TRUSTED_ORIGINS`, see below |
| "Too many failed sign-in attempts" | **Settings › Audit Logs** shows the lock | `sudo docker compose exec api python manage.py unlock_account <username>` |
| Forgotten password | | The user's administrator sets a new one under **Settings › Users**, or `sudo docker compose exec api python manage.py changepassword <username>` |
| Lost authenticator app (two-step verification) | Confirm the person's identity first | **Settings › Users** › the user › **Reset MFA**, or for the only administrator `sudo docker compose exec api python manage.py reset_mfa <username>` |
| Directory (LDAP) or single sign-on users cannot sign in | **Settings › System Status**; `sudo docker compose logs --since 30m api \| grep -i -e ldap -e oidc` | The log line names the cause (bind refused, certificate, missing claim). See the installation guide, sections on LDAP and single sign-on |

**Allow more addresses.** To open Yaqiz by its name, its short name and its IP address, list all three. These commands
replace the two settings, or add them:

```bash
sudo sed -i '/^YQ_ALLOWED_HOSTS=/d;/^YQ_CSRF_TRUSTED_ORIGINS=/d' .env
```

```bash
echo 'YQ_ALLOWED_HOSTS=vm.example.com,vm,10.0.0.10,localhost,127.0.0.1,api' | sudo tee -a .env
```

```bash
echo 'YQ_CSRF_TRUSTED_ORIGINS=https://vm.example.com,https://vm,https://10.0.0.10' | sudo tee -a .env
```

```bash
sudo docker compose up -d
```

Keep `localhost,127.0.0.1,api` in `YQ_ALLOWED_HOSTS`: the health check and the containers use them. Sessions and data
are kept.

---

## Certificates

| Symptom | Check | Fix |
|---|---|---|
| The browser warns **NET::ERR_CERT_COMMON_NAME_INVALID** or "not secure" for a name | The names in the certificate, below | Browsers read the names from the **Subject Alternative Name**, not from the common name: ask for a certificate whose Subject Alternative Name lists every name and IP people use |
| **NET::ERR_CERT_AUTHORITY_INVALID** | `openssl x509 -in deploy/certs/tls.crt -noout -issuer` | A self-signed certificate, or a missing intermediate: put the full chain (server certificate first, then the intermediates) in `tls.crt` |
| `web` does not start after a certificate change | `sudo docker compose logs --since 10m web` | Usually a key that does not belong to the certificate: compare them as below |
| A connector or ticketing tool with an internal CA fails with a certificate error | `curl -sv https://<tool-host>/ -o /dev/null` on the host | Put the CA certificate in `deploy/ca/` as a `.crt` file, then `sudo docker compose restart api worker beat` |

**The names in the certificate in use, and the one the browser receives:**

```bash
openssl x509 -in deploy/certs/tls.crt -noout -subject -enddate -ext subjectAltName
```

```bash
echo | openssl s_client -connect 10.0.0.10:443 -servername vm.example.com 2>/dev/null | openssl x509 -noout -subject -ext subjectAltName
```

### Install a certificate from your CA

1. **Create a key and a certificate request (CSR) with every name in the Subject Alternative Name.** The key stays on
   the server:

   ```bash
   sudo openssl req -new -newkey rsa:3072 -nodes -keyout deploy/certs/new.key -out deploy/certs/new.csr -subj "/CN=vm.example.com" -addext "subjectAltName=DNS:vm.example.com,DNS:vm,IP:10.0.0.10"
   ```

2. **Check the request before you send it.** It must list every name:

   ```bash
   sudo openssl req -in deploy/certs/new.csr -noout -text | grep -A1 "Subject Alternative Name"
   ```

   Send only `new.csr` to the certificate administrator, never the key.

3. **Copy the certificate you receive to the server**, for example with `scp` from your computer, and check it. A
   `.cer` file can be text (PEM) or binary (DER); this command reads both:

   ```bash
   sudo openssl x509 -in ~/vm.cer -noout -subject -enddate -ext subjectAltName 2>/dev/null || sudo openssl x509 -inform der -in ~/vm.cer -noout -subject -enddate -ext subjectAltName
   ```

   A binary file is converted to text with
   `sudo openssl x509 -inform der -in ~/vm.cer -out deploy/certs/new.crt`, a text file is simply copied:
   `sudo cp ~/vm.cer deploy/certs/new.crt`. A `.p7b` file holds the chain:
   `sudo openssl pkcs7 -print_certs -in ~/vm.p7b -out deploy/certs/new.crt`.

4. **Check that the certificate belongs to the key.** The two lines must be identical:

   ```bash
   sudo openssl x509 -in deploy/certs/new.crt -noout -pubkey | sha256sum
   ```

   ```bash
   sudo openssl pkey -in deploy/certs/new.key -pubout | sha256sum
   ```

   If they differ, the certificate was issued for another request: ask again with `new.csr`.

5. **Install it, keeping the old pair**, and restart the web server:

   ```bash
   sudo cp deploy/certs/tls.crt deploy/certs/tls.crt.old && sudo cp deploy/certs/tls.key deploy/certs/tls.key.old
   ```

   ```bash
   sudo cp deploy/certs/new.crt deploy/certs/tls.crt && sudo cp deploy/certs/new.key deploy/certs/tls.key && sudo chmod 600 deploy/certs/tls.key
   ```

   ```bash
   sudo docker compose restart web
   ```

6. **Check what the browser receives** (the `s_client` command above), and add the names to `YQ_ALLOWED_HOSTS` as in
   [The site and signing in](#the-site-and-signing-in). To go back, copy the `.old` files over `tls.crt` and `tls.key`
   and restart `web`.

Upgrades keep `deploy/certs`: release packages contain no certificate files.

---

## People see nothing, or not enough

Yaqiz shows each person only the organizations and assets where they, or one of their groups, have a role.

| Symptom | Check | Fix |
|---|---|---|
| A user's Home, Findings and Insights are empty | **Settings › Users** › the user: **Global role** and groups; the organization's **Members** tab | Give a role: on the organizations they work on (**Members** › **Add member**), or a **Global role** for all of them. For managers who only read, for example a CTO, the global role **Reader** shows everything without allowing changes |
| A user sees one organization but not another | The other organization's **Members** tab | Add the user, or one of their groups, there |
| A menu or button described in the user guide is missing | **Profile › Your permissions** | The role lacks that permission, or the module is switched off: ask an administrator (user guide, chapter 1) |
| An asset owner does not see a new asset | The asset's **Members** tab | Roles given on an organization apply to all its assets; for one asset, **Assign owner…** on **Inventory › Assets** |

---

## Imports

| Symptom | Check | Fix |
|---|---|---|
| The import stays **queued** | `sudo docker compose exec worker celery -A yaqiz inspect ping` | No answer: `sudo docker compose restart worker`. A large import can take minutes: **Import › Import History** shows when it is done |
| The import fails or finds no findings | **Scan type** on **Add Findings** | Choose the scan type of the tool and format that produced the file; the **Scan type** picker searches by tool name and file extension |
| An Excel 97-2003 (`.xls`) or Word 97-2003 (`.doc`) file is refused | | Open it and save it as Excel Workbook (`.xlsx`) or Word Document (`.docx`) |
| **Many assets**: hosts under **No matching asset** | The preview's **Matched by** column; **Download CSV** | Name each asset after its host name or IP address, or write the IP in its **Description**; for reports whose findings are not hosts (pentests, audits), add an **Asset** column; or choose **Create an asset for each one** |
| **Many assets**: **More than one possible asset** | The **Possible assets** listed | Choose only one organization under **Only these organizations**, or rename one of the assets |
| **Many assets**: a report larger than 8 MB "is too large to check" | | **Import without checking**: it imports in the background and a notification gives the result |
| Findings landed on the wrong asset | The test's asset; the preview's **Matched by** | On the test's page, **Delete test** (its findings and import history go with it), then import again with **Many assets**, or into the right asset |
| A re-import created duplicates instead of updating | The test's **Matching policy** card | Re-import into the same test (**Reimport**) and keep the scan type; for spreadsheets, give each finding a stable **UniqueIdFromTool** |

---

## Numbers that look wrong

| Symptom | Check | Fix |
|---|---|---|
| A card on Insights or Home opens a list with other findings or another count | The version: **Settings › System Status**, or `cat VERSION` | Upgrade to 1.1.11 or later: every number opens exactly the findings it counted. Reload open tabs after the upgrade |
| **Owner** or **Group** shows fewer than expected, for example 8 findings for a team with 40 devices | **Inventory › Assets** filtered by the organization: the **Open** and **Last scanned** columns | Insights counts findings, not assets: devices with no findings (never scanned) add nothing. Import a scan of those devices |
| The organization page shows **Open findings 0** | The findings' status (**All** list) | Findings closed as fixed, false positive or accepted risk are not open. Spreadsheet rows marked **Mitigated** come in closed |
| Home shows **No score yet** | | Nothing you can see has been scanned yet: import a scan |
| Assignee is empty although the asset has an **Asset manager** | | The asset manager is not copied into findings. Assign in bulk (**Bulk actions › Assign…**), or with a Triage Engine rule (**When a Scan Has Landed** › **Assign**) |
| A dashboard widget or a report block shows "Unknown filter: …" instead of numbers; a scheduled report fails with it | The widget's or block's **Filters (JSON)**, the schedule's **Runtime filters (JSON)** | Saved before 1.1.12 with a misspelt key, or a key of another data model; earlier versions ignored it and counted too much. Correct or remove the key ([2. Filter queries](02-filter-queries.md), section 8) |
| Counts changed after the upgrade to 1.1.12 | The filters of the widget, block or saved address | `"is_open": "false"` and other "No" answers now select the opposite of "Yes"; **Needs attention** counts open findings only; **Outside of SLA** leaves out accepted, false positive and out-of-scope findings; runtime report filters narrow every block. See [2. Filter queries](02-filter-queries.md), section 8 |
| A chart grouped by **Category** shows Windows OS, Web, … instead of SAST, Container, … | The widget's **Group by** | Since 1.1.12 **Category** is the vulnerability category. For the category of the tool, choose **Tool category** |
| An asset shows **Not graded** (—) | Its **Last scanned** | Nothing has been scanned on it yet: import a scan. Versions before 1.1.12 showed such an asset as A |
| A finding that was a duplicate is open again, with the note "The original finding #… was deleted" | The finding's notes and history | Its original was deleted, alone or with its test, engagement or asset: the oldest duplicate became the original. Close it, or mark it as a duplicate of another finding, if it should not be open |

---

## Connectors, tickets, email and advisories

| Symptom | Check | Fix |
|---|---|---|
| "Requests to … are not allowed: it is an internal address" | The connector's error; `sudo docker compose exec -T api python manage.py shell -c "from apps.core import outbound; print(outbound.explain('https://<tool-host>/'))"` | A superuser adds the host or network under **Settings › System Settings › Outbound connections** (1.1.10 and later) |
| A sync fails with a timeout or "Cannot resolve host" | `curl -sv https://<tool-host>/ -o /dev/null` on the host | Firewall or DNS between the Yaqiz server and the tool |
| Scheduled syncs do not run | `sudo docker compose ps beat`; `sudo docker compose logs --since 2h beat` | `sudo docker compose restart beat` |
| Tickets are not created | The mapping's mode on **Connect › Downstream**; the finding's ticket shows **Sync error** | **Manual** mappings push only on request; a sync error names the tracker's answer (permission, missing field, workflow) |
| Emails do not arrive | `sudo docker compose exec api python manage.py system_status --test-email you@company.com` | The command shows the mail server's answer; fix the SMTP settings with `./deploy/install.sh --smtp-…` |
| **Advisories** stays empty | **Settings › Risk & Matching › Advisory Feeds**: each feed's last error | The server needs HTTPS to `www.cisa.gov`, `services.nvd.nist.gov`, `api.github.com` and the RSS feeds you use |

---

## Scripts and the API

| Symptom | Check | Fix |
|---|---|---|
| 401 "Invalid token." | | The token was replaced or revoked: tokens are shown once and cannot be displayed again. Create a new one under **Profile › API token** (or on the service user's page) and store it in the script's secret store |
| 401 "Token expired." | | Create a new token, with a longer expiry if needed |
| 403 | The token's user: **Profile › Your permissions** | The user lacks the permission or the role on that organization or asset |
| Changes are refused with "No license is installed …" or read-only mode | `sudo ./deploy/license.sh` | Install the license: `sudo ./deploy/license.sh customer.lic` |
| A script that reads error lists (`["…"]`) breaks after the upgrade to 1.1.12 | The answer body | A refusal without a field now answers `{"detail": "…"}`: read `detail`. Field errors (`{"severity": ["…"]}`) are unchanged |
| A script that expects 200 from `POST /users/{id}/api_token/` reports a failure | The status code | Since 1.1.12 the call answers 201 Created; accept both |
| The `file` link of an attachment or a report answers 404 | The version | Before 1.1.12 the link pointed to `/media/…`, which is not served: download with `/files/{id}/download/` or `/reports/{id}/download/`, or upgrade |
| An import by name created a second asset, organization or engagement that differs only in letter case (`web shop` next to `Web shop`) | The asset list | Since 1.1.12 names match in any letter case. Import the extra asset's reports again into the right asset, then delete the extra one |
| An import by name answers 400 "Several assets are named '…' in different letter cases" | The names listed | Send the exact name, or rename one of the assets so that the names differ by more than letter case |

The API calls themselves are in [3. API queries](03-api-queries.md).

---

## Upgrades

| Symptom | Check | Fix |
|---|---|---|
| The downloaded package is tiny, `tar` fails, or `sha256sum -c` does not print `OK` | `ls -l yaqiz-*-onprem.tar.gz*` (the package is about 355 MB) | The file name or version was empty or wrong (for example an unset `$VERSION`), and the download saved an error page. Delete the files and download again with the version written out |
| The upgrade stops | Its last lines; `sudo ./deploy/status.sh` | The message says why. Nothing changed before the switch-over; after it, the backup the upgrade took is in `backups/` |
| Pages look old or broken after an upgrade | | Reload the browser tabs that were open during the upgrade |
| Not enough disk for the upgrade | `df -h /var/lib/docker` | Free space, then run the upgrade again; afterwards, delete the previous `yaqiz-<old version>-images.tar.gz` |

---

## Server resources and license

| Symptom | Check | Fix |
|---|---|---|
| Disk full | `df -h`; `sudo docker system df`; `sudo du -sh backups/` | Keep fewer backups: `sudo ./deploy/schedule-backups.sh --keep 7`; move backups to a share (`--backup-dir`) |
| Slow pages | `sudo docker stats --no-stream`; long-running queries in [4. Database queries](04-database-queries.md) | More memory or CPU for the server; large imports run in the background |
| "Read-only: no valid license" banner | `sudo ./deploy/license.sh` | Install the renewal: `sudo ./deploy/license.sh customer.lic` |

When none of this explains the problem, send the support bundle to the vendor with a short description: what you did,
what you expected, what happened, and when.
