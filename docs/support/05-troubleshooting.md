# 5. Troubleshooting

Symptoms that administrators and support meet most often, each with the check that finds the cause and the fix. The
examples use the address `vm.example.com` and the IP address `192.0.2.10`: put in your own. Commands run on the server in
the installation folder (`cd /opt/yaqiz`), with `sudo` when you are not `root`; they are explained in
[1. Server commands](01-server-commands.md). Written for **Yaqiz 2.2.6**; what each release added is marked with its
version, such as *(1.1.24)*. *(2.0.0)* The menu paths are those of 2.0.0 (**Workspace**, **Findings**, **Respond**,
**Scope**, **Intake**, **Settings**), and the rows marked *(2.0.0)* cover locked accounts, the 1.x API, accepted risks
that wait for approval and the webhook payload format. Those marked *(2.0.3)* to *(2.2.5)* cover SAML and the teams of
single sign-on users, refused changes of sign-in settings, API tokens after a password change, reports in the
background, SLA alerts, controls, messages to Slack and Teams, the versions of Qualys, certificates of your own
authorities, the signature of a package, and scans of Yaqiz itself.

**Start here, whatever the problem:**

```bash
sudo ./deploy/status.sh
```

It shows the services, whether the web address answers, the checks of **Settings › System status** and the errors of
the last 30 minutes. When the cause is not clear, collect a support bundle (secrets removed) and send its file to the
vendor:

```bash
sudo ./deploy/support-bundle.sh
```

Contents:

* [The site and signing in](#the-site-and-signing-in)
* [Certificates](#certificates)
* [People see nothing, or not enough](#people-see-nothing-or-not-enough)
* [Vulnerability routing and owners](#vulnerability-routing-and-owners) *(new in 1.1.24)*
* [Uploads](#uploads)
* [Numbers that look wrong](#numbers-that-look-wrong)
* [Software inventory and endpoints](#software-inventory-and-endpoints) *(new in 1.1.15)*
* [Connectors, tickets, email and advisories](#connectors-tickets-email-and-advisories)
* [Scripts and the API](#scripts-and-the-api)
* [Upgrades](#upgrades)
* [Server resources and license](#server-resources-and-license)
* [A scanner names weaknesses in the images of
  Yaqiz](#a-scanner-names-weaknesses-in-the-images-of-yaqiz-new-in-225) *(new in 2.2.5)*

---

## The site and signing in

| Symptom | Check | Fix |
|---|---|---|
| The site does not open at all | `sudo docker compose ps` (every service `running`, `healthy`); `sudo docker compose logs --since 30m web api` | `sudo docker compose up -d`; if a service keeps restarting, its log names the reason |
| A service keeps restarting and the log says a protected file was modified *(1.1.22)* | `sudo docker compose logs --since 10m api` | A shipped program file was changed, so Yaqiz refuses to start ([Tamper resistance](../administration/05-license.md#tamper-resistance-new-in-1122)). Do not edit files inside the containers. Reinstall from your vendor's package — an upgrade over the same folder keeps your data, settings and backups ([Upgrade](../installation.md#upgrade)). If you changed nothing, contact your vendor |
| **Bad Request (400)** when opening the site by its IP address or another name | `sudo grep -E '^YQ_(SITE_URL\|ALLOWED_HOSTS\|CSRF_TRUSTED_ORIGINS)=' .env` | Yaqiz answers only the names in `YQ_ALLOWED_HOSTS` (by default the name of `YQ_SITE_URL`). Add every name and IP people use, see below |
| The name opens a different server, for example the old tool it replaces | `nslookup vm.example.com` on a user's computer | The DNS record points elsewhere: ask the DNS administrator to point the name at the Yaqiz server. Nothing to change in Yaqiz |
| Sign-in goes round in a loop, or "CSRF verification failed" | `sudo grep '^YQ_SITE_URL=' .env` | `YQ_SITE_URL` must be exactly the address people type (scheme, name, port). Other addresses go in `YQ_CSRF_TRUSTED_ORIGINS`, see below |
| "Too many failed sign-in attempts" | **Settings › Users** marks the account **Locked** *(2.0.0)*; **Settings › Audit logs** shows the lock | **Unlock** on **Settings › Users** › the user *(2.0.0)*, or `sudo docker compose exec api python manage.py unlock_account <username>`. Both lift the lock for every address at once |
| Forgotten password | | The user's administrator sets a new one under **Settings › Users**, or `sudo docker compose exec api python manage.py changepassword <username>` |
| Lost authenticator app (two-step verification) | Confirm the person's identity first | **Settings › Users** › the user › **Reset MFA**, or for the only administrator `sudo docker compose exec api python manage.py reset_mfa <username>` |
| The **⋯** menu of the last rows of a table is cut off, so **Edit** or **Delete** cannot be clicked (for example under **Settings › Lists & fields › Asset attributes**) | The version: `cat VERSION` | Fixed in 1.1.24: the menus open upwards when needed. Before, make the window taller or scroll so that the row is higher |
| Directory (LDAP) or single sign-on users cannot sign in | **Settings › System status**; `sudo docker compose logs --since 30m api \| grep -i -e ldap -e oidc -e saml` | The log line names the cause (bind refused, certificate, missing claim). See the installation guide, sections on LDAP and single sign-on; for SAML *(2.2.1)* also [below](#saml-sign-in-does-not-complete) |
| The sign-in page has no **Sign in with …** button for SAML *(2.2.1)* | `sudo grep -E '^YQ_SAML_(ENABLED\|IDP_METADATA)' .env` | The button appears once `YQ_SAML_ENABLED=true` and the provider's metadata are set (`YQ_SAML_IDP_METADATA_URL` or `YQ_SAML_IDP_METADATA_FILE`). Then `sudo docker compose up -d`, and reload the page ([Single sign-on (SAML 2.0)](../administration/02-sign-in.md#single-sign-on-saml-20)) |
| Someone who signs in through LDAP or single sign-on is not in the team they should be in, or drops out of a team at each sign-in *(2.1.0)* | **Settings › SSO group mappings**: the **Provider** and the **Provider group** of the mapping; for SAML `sudo docker compose logs --since 30m api \| grep "sent no groups"` | Write the group as the provider sends it: for LDAP its full name (DN), for Entra ID with SAML its Object ID. A mapped team keeps only people whom the provider reports in the group, so give others a team without a mapping. A change takes effect at the next sign-in ([SSO group mappings](../administration/02-sign-in.md#sso-group-mappings-new-in-210)) |
| **Save settings** is refused with "Only superusers can …", for example "… lower the minimum password length." or "… switch username/password login back on." *(2.0.3)* | Whether you are a superuser: **Profile** | Only a superuser can relax the settings that protect sign-in; nothing of the change was saved. Ask a superuser, or take this change back and save the others ([Who can relax these settings](../administration/02-sign-in.md#who-can-relax-these-settings-changed-in-203)) |

**Allow more addresses.** To open Yaqiz by its name, its short name and its IP address, list all three. These commands
replace the two settings, or add them:

```bash
sudo sed -i '/^YQ_ALLOWED_HOSTS=/d;/^YQ_CSRF_TRUSTED_ORIGINS=/d' .env
```

```bash
echo 'YQ_ALLOWED_HOSTS=vm.example.com,vm,192.0.2.10,localhost,127.0.0.1,api' | sudo tee -a .env
```

```bash
echo 'YQ_CSRF_TRUSTED_ORIGINS=https://vm.example.com,https://vm,https://192.0.2.10' | sudo tee -a .env
```

```bash
sudo docker compose up -d
```

Keep `localhost,127.0.0.1,api` in `YQ_ALLOWED_HOSTS`: the health check and the containers use them. Sessions and data
are kept. Single sign-on with SAML works only under the address in `YQ_SITE_URL`.

### SAML sign-in does not complete

*(New in 2.2.1)* The sign-in page then says "Single sign-on did not complete." First look at the **Sign-in** check of
**Settings › System status**: it names a setting that is wrong. Then let the person try again, and read why it failed:

```bash
sudo docker compose logs --since 10m api | grep SAML
```

| In the log | What to do |
|---|---|
| "the identity provider's metadata could not be downloaded" | The rest of the line says why. **TLS error**: put the certificate of the authority that signed the provider's certificate into `deploy/ca/` as a `.crt` file, then `sudo docker compose restart api worker beat`. **Connection failed** or **timed out**: open the firewall, or save the metadata as a file and set `YQ_SAML_IDP_METADATA_FILE` |
| "Signature missing for response" or "Signature missing for assertion" | Let the provider sign both its response and the assertion in it. If it can sign only one of them, set `YQ_SAML_WANT_RESPONSE_SIGNED=false` or `YQ_SAML_WANT_ASSERTIONS_SIGNED=false` for the one the line names |
| "sent no attribute … with the user name" | The line ends with the names that did arrive: set `YQ_SAML_ATTR_USERNAME` to the right one, or let the provider send the attribute |
| "sent no groups" | The person is signed in, but gets no team from the SSO group mappings and is taken out of the mapped teams. Let the provider send the groups, or set `YQ_SAML_ATTR_GROUPS` to one of the names in the line |
| "Unsolicited response" | The sign-in started at the provider (its tile or its test button), or Yaqiz was opened under another address than `YQ_SITE_URL`. Start at Yaqiz's sign-in page. Only if your people need the tile at the provider, set `YQ_SAML_ALLOW_UNSOLICITED=true`. This is less safe, because Yaqiz then no longer checks that the sign-in was started in this browser ([Single sign-on (SAML 2.0)](../administration/02-sign-in.md#single-sign-on-saml-20)) |
| "AudienceRestrictions conditions not satisfied", "made for the address …" or "no answer arrived" | At the provider, correct the entity ID (`https://vm.example.com/saml2/metadata/`) and the address for answers (`https://vm.example.com/saml2/acs/`), with your own address and the slash at the end |
| "another account already uses that user name" | A local, LDAP or OpenID Connect account has this name, and SAML never takes over an account. Give that account another **Username** under **Settings › Users**, then sign in again |
| "Can't use response" | The clocks of the two servers differ by more than a minute: check the time on both |
| "Your license allows … users and … are in use" | The person would get a new account, and the license has no free seat. Deactivate an account nobody uses, or ask your vendor for a larger license |

After a change in `.env`, run `sudo docker compose up -d`. More messages, and what to enter at each identity provider,
are in the installation guide in the package (`docs/on-prem-installation.md`, section 4a).

---

## Certificates

| Symptom | Check | Fix |
|---|---|---|
| The browser warns **NET::ERR_CERT_COMMON_NAME_INVALID** or "not secure" for a name | The names in the certificate, below | Browsers read the names from the **Subject Alternative Name**, not from the common name: ask for a certificate whose Subject Alternative Name lists every name and IP people use |
| **NET::ERR_CERT_AUTHORITY_INVALID** | `openssl x509 -in deploy/certs/tls.crt -noout -issuer` | A self-signed certificate, or a missing intermediate: put the full chain (server certificate first, then the intermediates) in `tls.crt` |
| `web` does not start after a certificate change | `sudo docker compose logs --since 10m web` | Usually a key that does not belong to the certificate: compare them as below |
| A connector or ticketing tool with an internal CA fails with a certificate error | `curl -sv https://<tool-host>/ -o /dev/null` on the host | Put the CA certificate in `deploy/ca/` as a `.crt` file, then `sudo docker compose restart api worker beat` ([below](#certificates-of-your-own-authorities-new-in-225)) |
| **System status** warns under **Your own certificate authorities** *(2.2.5)* | The check names the certificate, its file or connector, and the reason | Renew it, or take it out when nothing needs it any more. Then restart as above ([below](#certificates-of-your-own-authorities-new-in-225)) |

**The names in the certificate in use, and the one the browser receives:**

```bash
openssl x509 -in deploy/certs/tls.crt -noout -subject -enddate -ext subjectAltName
```

```bash
echo | openssl s_client -connect 192.0.2.10:443 -servername vm.example.com 2>/dev/null | openssl x509 -noout -subject -ext subjectAltName
```

### Install a certificate from your CA

1. **Create a key and a certificate request (CSR) with every name in the Subject Alternative Name.** The key stays on
   the server:

   ```bash
   sudo openssl req -new -newkey rsa:3072 -nodes -keyout deploy/certs/new.key -out deploy/certs/new.csr -subj "/CN=vm.example.com" -addext "subjectAltName=DNS:vm.example.com,DNS:vm,IP:192.0.2.10"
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

### Certificates of your own authorities *(new in 2.2.5)*

Yaqiz trusts the certificates in `deploy/ca/` when it connects to your servers: LDAP, the mail server, connected tools,
ticketing, webhooks, or a proxy that inspects TLS.

1. Copy the certificate of the authority that signed the certificate of the server into `deploy/ca/`. The file must be
   readable for everybody, and its name must end with `.crt`: rename a `.cer` file. *(Changed in 2.2.5)* PEM and the
   binary format of Windows (DER) both work.
2. Restart, because Yaqiz reads the folder only when it starts:

   ```bash
   sudo docker compose restart api worker beat
   ```

   With Kubernetes, the certificates are in the Secret that `extraCASecret` names. After a change there:

   ```bash
   kubectl -n yaqiz rollout restart deployment yaqiz-api yaqiz-worker yaqiz-beat
   ```

3. Open **Settings › System status**. **Your own certificate authorities** names a file that Yaqiz cannot read, and one
   that is not in use yet. A file that cannot be read no longer stops the start of Yaqiz or its other connections: it is
   left out.

**What these certificates need from spring 2027 on.** Yaqiz then moves to a newer version of Python, which checks
certificates more strictly. Some authorities that companies made themselves do not pass this check. Then the sign-in
with LDAP, mail or a connected tool would stop working. Until then, everything works as before: you have time to renew
them.

* **The certificate of an authority** needs Basic Constraints (marked as critical), Key Usage and a Subject Key
  Identifier. System status already looks at them, also at those of your connectors, and names the ones that will be
  refused.
* **The certificate of each server** that this authority signed needs an Authority Key Identifier. System status does
  not look at them: only you can. A certificate that a server signed for itself, with its own name in it, is fine as it
  is.
* The connection to your own PostgreSQL server does not use this check.

To look at the certificate of a server:

```bash
openssl s_client -connect ldap.example.com:636 </dev/null 2>/dev/null | openssl x509 -noout -subject -ext authorityKeyIdentifier
```

The answer must hold the line `X509v3 Authority Key Identifier`. For LDAP with StartTLS (port 389), add `-starttls ldap`
after the address, and for a mail server on port 587 `-starttls smtp`:

```bash
openssl s_client -connect mail.example.com:587 -starttls smtp </dev/null 2>/dev/null | openssl x509 -noout -subject -ext authorityKeyIdentifier
```

---

## People see nothing, or not enough

Yaqiz shows each person only the organizations and assets where they, or one of their groups, have a role.

| Symptom | Check | Fix |
|---|---|---|
| A user's Home, Findings and Statistics are empty | **Settings › Users** › the user: **Global role** and groups; the organization's **Members** tab | Give a role: on the organizations they work on (**Members** › **Add member**), or a **Global role** for all of them. For managers who only read, for example a CTO, the global role **Viewer** (**Reader** before 2.0.0) shows everything without allowing changes |
| A user sees one organization but not another | The other organization's **Members** tab | Add the user, or one of their groups, there |
| A menu or button described in the user guide is missing | **Profile › Your permissions** | The role lacks that permission, or the module is switched off: ask an administrator (user guide, chapter 1) |
| A page says "You need the … permission to …" instead of showing a form *(1.1.21)* | **Profile › Your permissions** | The page exists only for that action, and the person's roles lack the permission it names. Give them a role that has it ([Users, groups and roles](../administration/01-users-groups-roles.md)) |
| The menu shows only **Home**, **Dashboards**, **Statistics**, **Reports** and **Calendar** *(1.1.21)*, or the same without **Calendar** while it is turned off *(1.1.26)* | **Settings › Users** › the user: the global role, the groups and the memberships; **Settings › Roles**: **Short menu** | Every role the person holds has **Short menu**. Give them a role without it, or switch it off on the custom role ([Short menu](../administration/01-users-groups-roles.md#short-menu-new-in-1121)) |
| **Workspace › Calendar** or **Findings › Bundles** is missing for everyone, or the page says "The calendar is turned off" or "Bundles are turned off" *(1.1.26)* | **Settings › System settings**, section **General**: **Calendar** and **Bundles** (**Finding groups** before 1.1.29) | The switch is off. Turn it on and click **Save settings**: the page, its menu entry and, for bundles, **Bundle findings by** on **Upload scan** and the bundle on a finding's page come back at once ([System settings](../administration/07-system-settings.md)) |
| A Statistics page is missing from one person's menu *(1.1.21)* | As a superuser, on that page: **⋮ › Page settings** › **Visible to** | The page is only for chosen people and groups. Add the person or one of their groups, or choose **Everyone** ([Who sees a page](../reports/02-insights.md#who-sees-a-page)) |
| An asset owner does not see a new asset | The asset's **Members** tab | Roles given on an organization apply to all its assets; for one asset, **Give access…** on **Scope › Assets › All** (**Assign owner…** before 1.1.28) |
| A team does not see the vulnerabilities whose **Owner team** it is *(1.1.24)* | The asset's **Members** tab; the team's roles under **Settings › Groups**; **Owner cannot see it** on the findings list | Owning a vulnerability gives no access. Give the team a role on the assets or their organization with **Give access…**. *(Changed in 1.1.28)* Routing gives a team only the vulnerabilities it can see, and removes an owner that can no longer see a vulnerability after an access change. An owner stored before the upgrade to 1.1.28 stays: **Scope › Assets › Data quality** counts these, and **Check owners** removes them |

---

## Vulnerability routing and owners

*(new in 1.1.24)* Who owns a vulnerability by its category is set under **Settings › Risk & matching › Vulnerability
routing**, and the **Server owner** and **Application owner** of each asset on the asset
([Vulnerability routing](../administration/10-vulnerability-routing.md), [Server owner and Application
owner](../assets/04-owners-and-members.md#server-owner-and-application-owner-new-in-1124)). *(Changed in 1.1.28)* An
asset also has a **Database owner** and a **Business owner**, the **Default owners** rules fill the owners nobody set,
and a route to a role has an **If nobody can take it** team. A team or a person gets a vulnerability only when they can
see it ([Default owners](../administration/11-default-owners.md)). The **Owner set** row of a finding says how it got
its owner.

| Symptom | Check | Fix |
|---|---|---|
| Database vulnerabilities are not routed: they keep no owner, or their earlier one | **Vulnerability routing**: the **Database** row; an amber note "There is no team called Database team yet …" | *(Changed in 1.1.28)* The **Database** row goes to the **Database owner**; when nobody can take it, to its **If nobody can take it** team, or else to the group called **Database team**. With no such group, create it (the button next to the note, or **Settings › Groups**), or choose another team, and **Save**. Then click **Apply** for the open ones. Give the team access to the database servers with **Give access…**: a team that cannot see a vulnerability does not get it |
| A vulnerability is not routed at all | The finding's **Owner set**; **Route vulnerabilities by category**; the route of its **Category**; the asset's **Server owner**, **Database owner** and **Application owner** | **Set by hand**: routing never changes it (also every owner set before the upgrade to 1.1.24); clear both the owner team and the assignee to let routing take it. Routing off: switch it on and **Save**. The route is **Nobody**, or nobody who can see the asset holds the role (for an application: on it or on its server) and the route has no usable **If nobody can take it** team: set the role or the fallback team. *(Changed in 1.1.28)* The vulnerability then has no owner, and its page says why. Closed vulnerabilities are never routed |
| A person route left the vulnerability without an owner (the role is held by a person, but **Assignee** is empty) | Whether the person may see the vulnerability: their roles on the asset, its organization, or a global role | A person becomes the assignee only when they may see the vulnerability. A membership on a server does not reach its applications, so the server owner may not see an application's vulnerabilities. Give access with **Give access…** (tick **Also their child assets**), then click **Apply** |
| A role is refused: "Database team has no access to srv02.example.com. Give them access first with Give access… on the asset list." | The asset's **Members** tab | Only a team or a person with access to the asset can hold a role. Give them a role on the asset or its organization with **Give access…**, then set the role. In a bulk change, the `owner` or `owner_group` column of the same bulk change gives the access |
| "Nothing was changed: you may not change the owners of …", or "Giving an owner role or the business owner needs the member.manage permission." | **Profile › Your permissions**; your role on the assets | Giving or clearing an owner needs `member.manage` on the asset (**Maintainer** or **Owner**). In **Bulk edit**, one refused asset leaves every asset unchanged: untick it, or ask for the role |
| **Apply** changed nothing, or the card says "No open vulnerability would change owner." (*1.1.28*; before: "No open vulnerability would get a new owner.") | **Owner set** filter on **Findings › Open**; the assets' roles (**Has a server owner**); the routes | Expected when every open vulnerability already has the owner of its route, or its owner was **Set by hand** (the upgrade marked every existing owner so), or the assets have no roles yet, or the routes are **Nobody**. Set the roles first ([Upgrade notes](../upgrade-notes.md#upgrading-to-1124)). With unsaved changes, **Save** first: the count is for the saved routes |
| **Apply** is not shown, or says "Routing is off. Turn it on and save first." | **Profile › Your permissions**; **Route vulnerabilities by category** | **Apply** needs **Edit system settings** (`config.settings`). Switch routing on and click **Save** |
| A vulnerability's owner changed by itself | The finding's **Owner set**; the audit log (**Apply**, changes of the routes) | Its asset's **Server owner** or **Application owner** changed, its category changed, or someone clicked **Apply**: a routed or unowned vulnerability follows the routes. To keep an owner, set it by hand (**Edit** or **Bulk actions › Assign…**) |
| **Owner set** says "Routed by category" | The route of its category and the asset's roles | The vulnerability was routed earlier, but today's routes lead elsewhere, or routing is off. Click **Apply** to route it again |
| **Bulk actions › Assign…** skipped findings: "the team … has no access to this finding", or **Save** on a finding says "The team … has no access to this finding. Give it access to the asset first." | The team's roles on the asset | An owner team must be able to see the finding, as an assignee must. Give the team access with **Give access…**. Closed findings are skipped too |
| A bulk change says "'dba' is both a group name and a user name: write group:dba or user:dba." | **Settings › Groups**, **Settings › Users** | Write `group:dba` or `user:dba` in the `server_owner`, `database_owner` or `application_owner` cell |
| A bulk change says "No group or active user named '…' was found." | **Settings › Groups**, **Settings › Users** | Use the exact group name, or the user name or e-mail address of an active user; `null` clears the role |
| A playbook assigned a vulnerability that routing would give to another owner | The playbook's steps | Expected: playbooks run after a scan upload and win, and their **Assign** and **Set Owner Team** count as set by hand. Change the playbook, or remove the step, to let routing decide |

---

<a name="imports"></a>

## Uploads

| Symptom | Check | Fix |
|---|---|---|
| The upload stays **queued** | `sudo docker compose exec worker celery -A yaqiz inspect ping` | No answer: `sudo docker compose restart worker`. A large upload can take minutes: **Scope › Scans** shows when it is done |
| A report under **Workspace › Reports › Created** stays **queued** *(2.2.0)* | The same command | Reports are generated by the background worker since 2.2.0. No answer: `sudo docker compose restart worker`. While the worker is busy with other jobs, the report waits |
| The upload fails or finds no findings | **Scan type** on **Upload scan** | Choose the scanner and format that produced the file; the **Scan type** picker searches by scanner name and file extension |
| An Excel 97-2003 (`.xls`) or Word 97-2003 (`.doc`) file is refused | | Open it and save it as Excel Workbook (`.xlsx`) or Word Document (`.docx`) |
| **Many assets**: hosts under **No matching asset** | The preview's **Matched by** column; **Download CSV** | Give each server its IP addresses and host names with the `ip_addresses` and `hostnames` columns of a bulk change *(1.1.14)*, name each asset after its host name or IP address, or write the IP in its **Description**; for reports whose findings are not hosts (pentests, audits), add an **Asset** column; or choose **Create an asset for each one** |
| **Many assets**: **More than one possible asset** | The **Possible assets** listed | Choose only one organization under **Only these organizations**, or rename one of the assets |
| **Check matches** (**Many assets**) shows **Checking matches…** for a long time | The card says whether the check is queued or running; `sudo docker compose exec worker celery -A yaqiz inspect ping`; `sudo docker compose logs --since 30m worker` | *(1.1.14)* A report larger than 8 MB is checked by the background worker. Queued for more than a minute: the worker is busy or not running (the card points to **Settings › System status**); restart it with `sudo docker compose restart worker` and click **Check matches** again. Running: a large report takes a few minutes. A spreadsheet that is large because of thousands of empty or formatted rows below the data: delete those rows, save, and check again |
| **The check failed** after **Checking matches…**, or "The check is no longer there (it was cancelled, or removed after a day)" | The reason on the card; `sudo docker compose logs --since 30m worker` | Fix what the reason names (scanner, file) and click **Check again**. A check is cancelled when you leave the page or change the file or an option, and removed after a day: check again |
| **Check matches** says "This report is larger than 8 MB, too large to check matches here." | The version: `cat VERSION` | Before 1.1.14: use **Import without checking**, or raise `YQ_SYNC_IMPORT_MB` (below). Since 1.1.14 such a report is checked in the background |
| A **Generic findings file** upload is refused: "This looks like a Qualys export (it has a QID column). Upload it with the scanner 'Qualys VMDR' …" (or "a Tenable or Nessus export (it has a Plugin ID column)") | The file's columns | Since 1.1.13 a scanner's own export is not read as generic findings, which would lose its hosts and severity levels. Choose the scanner **Qualys VMDR** or **Tenable (Nessus, Tenable.io, Tenable.sc)** and upload it again. *(1.1.29)* Before 1.1.29 the message said "Choose the scan type Qualys Scan …". For a findings spreadsheet of your own that only keeps the scanner's id, rename the column (for example `Qualys QID`) |
| **Many assets**: the rows of a **Generic findings file** spreadsheet are listed as "(no host in the report)" | The spreadsheet's column names | Give the rows a `Host` column, or (1.1.13) an `IP`, `IP Address`, `DNS`, `DNS Name`, `Hostname`, `FQDN` or `NetBIOS` column; or an **Asset** column that names each row's asset |
| Findings landed on the wrong asset | The scan's asset; the preview's **Matched by** | On the scan's page, **⋯ › Delete scan** (its findings and upload history go with it; *(1.1.30)* so do the host names and addresses that only its findings gave the asset), then upload again with **Many assets**, or into the right asset |
| **A finding is not routed to its application**: it stays on the server, although the application is set up *(1.1.14)* | The application's page: **Application** card (**Runs on**, **Told apart on its server by**); the finding's **Locations**; the preview's **Warnings** | (1) The finding has no service location: only findings with a URL location (`https://192.0.2.20:8443`, a page URL, or a spreadsheet's **Port** column) move to an application; missing patches and host findings stay on the server, as intended. (2) No identifier fits: the port, host name or URL path of the application differs from the finding's (a URL without a port means 443 for `https`, 80 for `http`). Add the right one with a bulk change. (3) Two applications fit equally ("… share the port 8443 and cannot be told apart"): give each its own port, host name or URL path. (4) The application is not of type `application`, has no parent, or its parent is not the server the host matched. (5) You may not upload scans to the application: its findings stay on the server. (6) The upload went to one asset (**New scan** or **Update scan**): only **Many assets** and connector syncs route |
| **Many assets** leaves a host out with the warning "… belongs to 2 assets (…): its N findings cannot be routed and are left out" *(1.1.14)* | The two assets' **Addresses and host names** cards; `GET /locations/?asset=<id>` | The same IP address or host name is on two assets (a bulk change, earlier uploads, an asset named after it, or an application's host name). Keep it on one asset: remove it from the other (undo the bulk change that added it, or `…_remove` in a new bulk change through the API), or choose only one organization under **Only these organizations** |
| A host name or IP address of a deleted scan still shows on the asset (its **Addresses and host names** card), or **Many assets** still matches that host to the asset *(1.1.30)* | `sudo docker compose exec api python manage.py prune_location_links --asset <id>` (the id is in the asset's address): it lists the links that no finding of the asset reports, and changes nothing | Before 1.1.30, deleting a scan or an assessment left the host names and addresses of its findings on the asset; since 1.1.30 deleting findings, scans and assessments removes them. Check the list: a location added to the asset by hand before 1.1.30 is listed too. Then run the command again with `--apply` to remove the links listed; the locations themselves stay ([1. Server commands](01-server-commands.md), section 3) |
| A bulk change shows **Warnings** | The **Warnings** card: **Row**, **Asset**, **Field**, **Value** | The bulk change can run, but findings of those hosts would not reach the right asset. Fix the file: keep an address on one asset only; give each application of a server its own port, host name or URL path; do not give an application its server's address ([Addresses, owners and applications](../assets/02-hierarchy-and-change-plans.md#addresses-owners-and-applications)) |
| A bulk change refuses `ports` ("Ports identify an application on its server …") or a host name with a port on a server | The row's `asset_type` and `parent_name` | A port tells applications apart: set `asset_type` to `application` and `parent_name` (or `parent_id`) to the server, or leave the cell empty |
| A bulk change says "User '…' was not found" or "Group '…' was not found" | **Settings › Users**, **Settings › Groups** | `owner` takes the user name or e-mail address of an active user, `owner_group` the exact group name |
| **Run in background** is switched on by itself on **Upload scan** | **Settings › System settings › Uploads** › **Background uploads from the UI** | Since 1.1.14 that setting takes effect: switch it off there, or switch **Run in background** off for one upload |
| A scan update created duplicates instead of updating | The scan's **Match rules** card | Update the same scan (**Update scan**) and keep its scanner; for spreadsheets, give each finding a stable **UniqueIdFromTool** |

**Check larger reports first.** `YQ_SYNC_IMPORT_MB` (in MB, default 8) is the size up to which **Check matches** and a
direct upload work while the browser waits; larger reports are uploaded in the background. To raise it, remove any
earlier line, add the new one, and recreate the services:

```bash
sudo sed -i '/^YQ_SYNC_IMPORT_MB=/d' .env
```

```bash
echo 'YQ_SYNC_IMPORT_MB=16' | sudo tee -a .env
```

```bash
sudo docker compose up -d
```

Each such check keeps a web worker busy for longer: raise the value in small steps. See
[1. Server commands](01-server-commands.md), section 9.

---

## Numbers that look wrong

| Symptom | Check | Fix |
|---|---|---|
| A card on Statistics or Home opens a list with other findings or another count | The version: **Settings › System status**, or `cat VERSION` | Upgrade to 1.1.11 or later: every number opens exactly the findings it counted. Reload open tabs after the upgrade |
| **Owner** or **Group** shows fewer than expected, for example 8 findings for a team with 40 devices | **Scope › Assets › All** filtered by the organization: the **Open** and **Last scanned** columns | Statistics counts findings, not assets: devices with no findings (never scanned) add nothing. Upload a scan of those devices |
| The organization page shows **Open findings 0** | The findings' status (**All** list) | Findings closed as fixed, false positive or accepted risk are not open. Spreadsheet rows marked as fixed (the `Mitigated` column) come in closed |
| Home shows **No score yet** | | Nothing you can see has been scanned yet: upload a scan |
| Assignee is empty although the asset has a **Service manager** (**Asset manager** before 1.1.29) | | The service manager is not copied into findings. Assign in bulk (**Bulk actions › Assign…**), or with a playbook (**When a Scan Has Landed** › **Assign**), or *(1.1.24)* make the person the asset's **Server owner** or **Application owner** so that its vulnerabilities are routed to them |
| **Owner** or **Group** counts fewer findings after the upgrade to 1.1.24, also on the **Ownership** dashboard and in **My tasks** | The findings' **Assignee** and **Owner team** | Expected: a finding with an owner team or an assignee now belongs only to them; the members of its asset no longer own it as well. Until 1.1.28, findings without an owner still counted for the members ([Owner and group](../assets/04-owners-and-members.md#owner-and-group-whose-work-is-it)) |
| **Owner** or **Group** counts fewer findings after the upgrade to 1.1.28, also on the **Ownership** dashboard, in **My tasks**, in report schedules and in playbook scopes *(1.1.28)* | The findings' **Assignee** and **Owner team**; the filter **Has an owner** set to **No** | Expected: only the owner team and the assignee own a finding. The members of its asset or its organization no longer own the findings without an owner: these now count as **No owner**. Give them an owner with vulnerability routing and the asset's owners ([Owner and group](../assets/04-owners-and-members.md#owner-and-group-whose-work-is-it)) |
| **Application** counts fell after the upgrade to 1.1.24, and a **Software** category appeared | A chart grouped by **Category** | Expected: installed programs (browsers, Java, Office, Adobe …) moved from **Application** to **Software**. Saved filters with `"category": "application"` need `software` added to keep them ([Categories](../findings/01-introduction.md#categories)) |
| The **End of life** filter or badge disagrees with the finding's title | The finding's **End of life (EOS/EOL)** row: **set by hand** | Since 1.1.24 someone can set it to **Yes** or **No** by hand, and it stays on later uploads. **Edit › End of life (EOS/EOL)** › **Automatic** works it out again |
| A dashboard widget or a report block shows "Unknown filter: …" instead of numbers; a scheduled report fails with it | The widget's or block's **Filters (JSON)**, the schedule's **Runtime filters (JSON)** | Saved before 1.1.12 with a misspelt key, or a key of another data model; earlier versions did not check it and counted too much. Correct or remove the key ([2. Filter queries](02-filter-queries.md), section 8) |
| After the upgrade to 2.0.0 the **Filters (JSON)** of a widget, block or schedule show other keys, for example `scanner` instead of `test_type`, or a key typed as before is refused with "Unknown filter: test_type. …" *(2.0.0)* | The keys of the box | Expected: the boxes use the v3 names. Filters saved before keep working and are shown with the v3 names; a 1.x key typed now is unknown. Type the v3 name ([2. Filter queries](02-filter-queries.md#v3-names-of-the-filter-keys-200)) |
| A dashboard says "This page could not be displayed" *(1.1.0 to 2.2.4)* | `cat VERSION`; the names of the tags on this dashboard | In these versions, the name of a tag could take a whole dashboard away. Upgrade to 2.2.5 or later. If a chart then says "This chart could not be displayed", the rest of the page still works: tell your vendor which chart it is |
| Counts changed after the upgrade to 1.1.12 | The filters of the widget, block or saved address | `"is_open": "false"` and other "No" answers now select the opposite of "Yes"; **Needs attention** counts open findings only; **Outside of SLA** leaves out accepted, false positive and out-of-scope findings; runtime report filters narrow every block. See [2. Filter queries](02-filter-queries.md), section 8 |
| A chart grouped by **Category** shows Windows OS, Web, … instead of SAST, Container, … | The widget's **Group by** | Since 1.1.12 **Category** is the vulnerability category. For the category of the scanner, choose **Scanner category** (**Tool category** before 1.1.30) |
| An asset shows **Not graded** (—) instead of a grade | Its **Last scanned** | Nothing has been scanned on it yet: upload a scan. *(1.1.30)* 1.1.29 showed it as **No health score**; versions before 1.1.12 showed such an asset as A |
| A finding is not **Risk accepted** although someone submitted a risk acceptance for it *(2.0.0)* | The accepted risk on **Respond › Accepted risks**: its state | **Pending approval**: every accepted risk goes to an approver, and its findings are risk accepted only once an approver (someone with the permission **Approve or reject accepted risks and controls**, such as a Maintainer) approves it. While **Block self-approval** is on (the default), the person who submitted it cannot approve it. **Rejected**: submit a new one. Quick acceptance, which accepted a finding at once, is gone; findings accepted that way before the upgrade stay risk accepted |
| A finding that was a duplicate is open again, with the note "The original finding #… was deleted" | The finding's notes and history | Its original was deleted, alone or with its scan, assessment or asset: the oldest duplicate became the original. Close it, or mark it as a duplicate of another finding, if it should not be open |
| Open finding counts rose after the upgrade to 1.1.13 | A chart grouped by **Scanner**; `/findings?is_open=true&scanner=Yaqiz%20end-of-life%20check` | Each end-of-life server gets one "Unsupported operating system" finding (scanner **Yaqiz end-of-life check**), unless a scanner already reports the same end-of-life operating system. Expected: fix or accept them |
| Open finding counts rose after **Create findings from software matches** was switched on *(1.1.15)* | A chart grouped by **Scanner**; `/findings?is_open=true&scanner=Yaqiz%20software%20check` | Expected: each asset gets one finding per CVE that affects software installed on it (scanner **Yaqiz software check**), unless a scanner already reports that CVE on the asset. Check the software matched **By name** first; switching the setting off closes these findings |
| **Aged counts differ from before**, or the **Age** filters give other numbers after the upgrade to 1.1.14 | **Settings › Risk & matching › Vulnerability aging**; whether the filters keep closed findings | With the default methodology, `age_gte` and `age_lte` now count a closed finding until its closing date, as its **Age** column always showed (1.1.13 counted until today): filters without `"is_open": "true"` can count fewer old findings. If someone changed **Age starts at**, **Include risk-accepted findings in aging**, the **Age ranges** or **Aged after**, every age, range and aged count follows it: the page shows when it was last changed, and the audit log who changed it ([Vulnerability aging methodology](../administration/08-vulnerability-aging.md)) |
| **Statistics › Aging** counts fewer findings than the **Leadership** page | The **Timeframe** | **Aging** covers the open backlog as of today and ignores **Timeframe**; the other pages count within the timeframe. With **Include risk-accepted findings in aging** on, **Aging** also counts risk-accepted findings |
| An age range or the **Aged** column counts a finding that the Findings page shows as younger | The finding's dates: discovered, created, published, SLA start | **Age starts at** may be another date than the discovered date. The **Age** column, the filters and Statistics all use the same start, so compare with the **Age** column, not the discovered date |
| **On end-of-life servers** (Statistics) or `asset_end_of_life` counts more than **End-of-life software** | | Expected *(1.1.14)*: it counts every finding on end-of-life servers and their applications, whatever it is about; **End-of-life software** counts only the findings about end-of-life software |
| An application's findings are not counted **on end-of-life servers** | The application's page: **Runs on**; the server's **End of life** badge | Only assets whose parent is the end-of-life server count. Set the application's parent to the server (`parent_name` in a bulk change) |
| A server is not flagged end of life (no **End of life** badge, no "Unsupported operating system" finding) | The asset's **Classification** card: **Operating system** and its **End of life (EOS/EOL)** line | See [A server is not flagged end of life](#a-server-is-not-flagged-end-of-life) below |
| An end-of-life finding did not close after the server was upgraded, or it is open again after someone closed it | The asset's **Operating system** and **End of life** line; the finding's status, notes and history | See [An end-of-life finding did not close](#an-end-of-life-finding-did-not-close) below |
| A finding has a lower risk than before, or **Fix first** no longer lists it at the top *(2.2.2)* | The finding: the badge **Control in place** and the card **Controls** | An approved control lowers its risk until the end date: the line under **Risk** gives the level without it. Its priority and risk score are lower too. When the control does not work any more, click **End now** on its page or switch it off ([Controls](../findings/09-controls.md)) |
| A control does not lower the risk of a finding *(2.2.2)* | The card **Controls** of the finding: it gives the reason | It waits for approval, has ended or is switched off; the finding has a vulnerability that no control covers; its risk is set by hand or by a playbook; or it stands for duplicates on other assets ([Why a control has no effect](../findings/09-controls.md#why-a-control-has-no-effect)) |
| A finding is **Urgent** again, and nobody changed it *(2.2.2)* | The **Notes** of the finding: "No control acts on this finding any more. …"; **Respond › Accepted risks**, tab **Controls**, with the state **Expired**, **Switched off** or **Revoked** (choose **Revoked** under **State** to see it) | The last day of a control has passed, or somebody ended it or switched it off. If it still works, choose **Ask again…**, or **Switch control on** when it was switched off ([Extend, end and switch off](../findings/09-controls.md#extend-end-and-switch-off)) |
| **Reduced with controls** on Home shows another number after the upgrade to 2.2.2 | The small line below the number | Expected: it now counts the open findings with a control in place. Before, it counted the active accepted risks with the decision **Reduce**, which are still there ([Home](../reports/01-home-and-posture.md#reduced-with-controls-changed-in-222)) |
| **Needs attention** does not list a known exploited finding *(2.2.2)* | The badge **Control in place** on the finding; the filter **Control in place** | Expected when a control blocks the attack and the risk is Medium or Low. The finding is open and keeps its SLA date |

### A server is not flagged end of life

Read the **End of life (EOS/EOL)** line under the asset's **Operating system** (**Edit** › **Classification**), then:

* **Unknown (no operating system)**: the asset has none. Right after the upgrade to 1.1.13 no asset has one. Upload a
  scan that reports it (Nessus and Tenable, Qualys, Rapid7 InsightVM, OpenVAS / Greenbone, Microsoft Defender for
  Endpoint, CrowdStrike Spotlight, or their connectors), or set it by hand: **Scope › Assets › All**, tick the
  servers, **Bulk edit…** › **Operating system** › **Set to…**.
* **The scan gave no version.** A scan that names only the family (`Windows`, `Linux`) sets nothing, and an upload to
  one asset whose hosts report different operating systems sets nothing either. A name without a version, such as
  `Microsoft Windows Server`, is stored but matches no entry. Set the full name by hand, for example
  `Windows Server 2012 R2 Standard`: scans then leave it alone.
* **Not matched: no end-of-support entry matches.** Test the text with **Check an operating system** on **Settings ›
  Risk & matching › End of support (EOS/EOL)**, or on the server:
  `sudo docker compose exec api python manage.py recompute_end_of_life --check "<operating system>"`. A supported system
  (Windows Server 2019) matches nothing on purpose. For firmware, appliances or a spelling the built-in patterns miss,
  an administrator adds an entry of their own (**New entry**).
* **The matching entry is disabled**: it shows a **Disabled** badge on the list and matches nothing. Enable it
  (**Enable** in its **⋯** menu) if it should count.
* **Supported until …**: the entry matches, but its date is still to come. The server is flagged on that day, for
  example Windows Server 2016 on 12 January 2027; meanwhile the asset list shows an amber **End of support in …** badge
  when the date is less than 180 days away. To flag it earlier, an administrator changes the entry's date.

After a fix, the state is worked out at once. If the badge still looks wrong, run
`sudo docker compose exec api python manage.py recompute_end_of_life --asset <id>` (the id is in the asset's address)
and check that the daily run happens ([4. Database queries](04-database-queries.md), section 2.8).

### An end-of-life finding did not close

The "Unsupported operating system" finding closes by itself, with a note, when the asset's operating system no longer
matches its entry: upgraded, cleared, or the entry disabled, deleted or given a later date. When it stays open:

* **The operating system still names the old version.** A scan that ran before the upgrade, or a value set by hand,
  keeps it: a scan never overwrites a value set by hand (the hint reads **Set by hand**). Correct the operating system
  on the asset, or clear it so that the next scan fills it in, or upload a new scan of the server.
* **The finding is risk accepted** (or a false positive, or out of scope): Yaqiz never changes such a finding, so it
  neither closes nor reopens. End the risk acceptance, or close the finding by hand, when the cover ends or the server
  is upgraded.
* **It came back after someone closed it.** While the server is end of life, the next recomputation reopens the
  finding (its SLA date is kept). For a server you keep on purpose, for example with paid extended security updates,
  submit a risk acceptance with an expiration date instead (**Submit risk acceptance…**; the finding is risk accepted
  once an approver approves it).
* **The open finding is the scanner's.** When a scanner reports the same end-of-life operating system, its finding
  counts and the generated one is its duplicate. The scanner's finding closes when an update of that scanner's scan no
  longer reports it.

---

## Software inventory and endpoints

| Symptom | Check | Fix |
|---|---|---|
| Software shows **Unknown** instead of a number of CVEs, or the notice "NVD cannot be reached from this server (…)" *(1.1.15)* | The reason: hover **Unknown**, or open the software; the card **Checks against NVD** on **Settings › Risk & matching › Software check** | See [Software shows no NVD data instead of its CVEs](#software-shows-no-nvd-data-instead-of-its-cves) below |
| A software item lists CVEs of another product, or its **Matched by** column shows **By name** in amber *(1.1.15)* | The software page: the note **Matched by name** and the **CVEs** tab | Without a CPE name, Yaqiz matches the vendor and product names with NVD's, and a product of a similar name can match. Click the right CPE name the note offers (**Use cpe:2.3:…**), or enter it under **Edit** › **CPE name**: the software is matched exactly from then on. Check this software (filter **Matched by** › **Name (to confirm)**) before you switch on **Create findings from software matches** |
| Software shows **May be affected** but no CVEs *(1.1.15)* | Its **Version** (**Unknown** when empty) | The version is empty, or is not a version number (for example `latest`): Yaqiz cannot compare it, so it lists the product's CVEs as possible, and these never become findings. Enter the installed version |
| A software upload warns "… matches no asset you can see: the software is not installed on it." or "… matches 2 assets (…)" *(1.1.15)* | The review's **Hosts not matched**; the `installed_on` column | Write the asset's name, or one of its IP addresses or host names, as Yaqiz has them; for a host that several assets share, the asset's name. Add a missing asset first (**Scope › Assets › Bulk changes**), then upload again |
| No findings come from the software inventory *(1.1.15)* | **Settings › Risk & matching › Software check** › **Create findings from software matches** | It is off by default. Switched on, every asset gets one finding per CVE that affects software installed on it, under the scanner **Yaqiz software check**, in the background. **May be affected** never makes a finding, and when a scanner reports the same CVE on the asset, its finding counts and the software check's is a duplicate ([Software check](../administration/09-software-check.md#findings-from-software)) |
| `check_software` answers "A software check is running already; try again when it is done." *(1.1.15)* | **Last checked** on **Scope › Software › All** (**Checking against NVD…** while one runs) | Wait for the running check (the daily check, a check after an upload, or **Check all now**). A check that was stopped by a restart can hold the lock for up to 3 hours ([4. Database queries](04-database-queries.md), section 10.5) |
| A Microsoft Defender for Endpoint or CrowdStrike Falcon Spotlight sync did not make a device an **Endpoint** or a **Server** *(1.1.15)* | The asset's **Asset type**; what the tool reports as the device's type and platform | The connector fills in the type only when the asset has none: a type set by hand, by a bulk change or by an import is never changed, and devices mapped before 1.1.15 get their type at their next sync. A device whose tool names no kind and no known platform stays **Not set**, and a Linux device counts as a server ([Endpoints](../assets/08-endpoints.md#how-endpoints-get-into-yaqiz)). Set the type with **Bulk edit…** › **Asset type**: syncs keep it |
| Endpoints never seen come last in the **Last seen** column, whichever way it is sorted *(1.1.15)* | | Expected: an endpoint that no upload or connector has reported (**Never**) comes after the others in both orders, as assets without an end-of-support date do. To list only stale and never-seen endpoints, use the filter **Not seen in last N days (or never)** |
| Setting **Last seen** is refused: "Must not be in the future." *(1.1.15)* | The date and its time zone | A date more than a day ahead is refused. Write the date of the last report, with `Z` or an offset for a time (`2026-11-30T08:15:00Z`) |
| An endpoint upload warns "'srv-410.example.com' is not an endpoint (asset type Server): it keeps that type, and the row's other cells change it. …" *(1.1.16)* | The asset's **Asset type**; the row's `asset_type` cell | Expected: an endpoint upload never turns an asset of another type into an endpoint without you seeing it. The upload can run, and the asset keeps its type. To make it an endpoint, write `endpoint` in its `asset_type` cell (the review then warns "… changes its asset type from Server to Endpoint …"); otherwise remove the row ([Endpoints](../assets/08-endpoints.md#endpoints-and-other-asset-types)) |
| An endpoint upload has the error "'server' is not an endpoint: an endpoint upload takes endpoints only (asset_type endpoint, or empty). …" or "… an endpoint upload deletes endpoints only. …" *(1.1.16)* | The row's `asset_type` and `delete` cells | Leave `asset_type` empty or write `endpoint`. Add and change other assets in **Scope › Assets › Bulk changes**, and delete them in **Scope › Assets › All** |
| An endpoint upload says "The file has none of the expected columns: …" *(1.1.16)* | The first row of the file | The header row is missing or misspelled. Download the endpoint template from **Scope › Endpoints › Uploads** and keep its header row (`asset_name`, `organization` …) |
| An NVD feed file loaded with `import_nvd_files` is listed as **Failed** with "The load was stopped before the end." *(1.1.16)* | When the command was stopped | The command was stopped with Ctrl+C, or the `api` container restarted, before the end of the file. Load the file again |
| Loading an NVD feed file says "The file is damaged: it could not be unpacked (gzip)." or "The file is damaged: it ends before its list of vulnerabilities does." *(1.1.19)* | How the file was downloaded and copied; its size (`ls -l`) | The download or the copy to the server was cut short. Download the file again from NVD, copy it again and load it again. Before 1.1.19 this was reported as an unexpected error |

### Software shows no NVD data instead of its CVEs

Yaqiz shows **Unknown** instead of **0** when it has no NVD data for a product: the list of CVEs is unknown, not empty.
The reason, on the software page or when you hover **Unknown**, says why:

* **"NVD could not be reached to look up … (…)"**: the online lookup failed. The text in brackets is the error, for
  example **Connection timed out** or **TLS error**. Check from the server that it reaches NVD:

  ```bash
  curl -s -o /dev/null -w '%{http_code}\n' "https://services.nvd.nist.gov/rest/json/cves/2.0?resultsPerPage=1"
  ```

  `200` means that NVD answers; `000` means that no answer came back: the firewall, DNS or a proxy stops HTTPS to
  `services.nvd.nist.gov`. Allow it there. When the **NVD** feed's address (**Settings › Risk & matching › Advisory
  feeds**) is a mirror on your internal network, a superuser allows that host under **Settings › System settings ›
  Outbound connections**. Yaqiz tries a failed lookup again after an hour; to try at once, run
  `sudo docker compose exec api python manage.py check_software --force-lookups`.
* **"Online NVD lookups are switched off …"**: **Look products up in NVD** is off. Load NVD feed files, switch lookups
  on, or give the software a CPE name.
* **"There is no NVD feed …"** or **"The NVD feed is switched off …"**: lookups use the address and API key of the
  **NVD** feed. Add the feed or switch it on, or load NVD feed files.
* **"Not looked up in NVD yet: the next check does it."**: the software was added after the last check. At most 200
  products are looked up per run, so thousands of products take several days; an NVD API key on the NVD feed makes
  each run faster.

**Servers without internet access.** Download the NVD JSON 2.0 files for the years your software may be affected by
(`nvdcve-2.0-2024.json.gz` …) on a computer with internet access, copy them into `deploy/feeds/` in the installation
folder, and load them, then switch **Look products up in NVD** off:

```bash
sudo docker compose exec api python manage.py import_nvd_files /app/feeds/nvdcve-2.0-2024.json.gz /app/feeds/nvdcve-2.0-2025.json.gz
```

Files up to 200 MB can also be loaded on **Settings › Risk & matching › Software check**, card **NVD feed files**.
**CVEs with version data** on that page then counts the CVEs Yaqiz knows, and the software is checked again. Which
lookups failed, and what each file loaded: [4. Database queries](04-database-queries.md), sections 10.3 to 10.5. The
settings and the NVD data: [Software check](../administration/09-software-check.md).

---

## Connectors, tickets, email and advisories

| Symptom | Check | Fix |
|---|---|---|
| "Requests to … are not allowed: it is an internal address" | The connector's error; `sudo docker compose exec -T api python manage.py shell -c "from apps.core import outbound; print(outbound.explain('https://<tool-host>/'))"` | A superuser adds the host or network under **Settings › System settings › Outbound connections** (1.1.10 and later) |
| A sync fails with a timeout or "Cannot resolve host" | `curl -sv https://<tool-host>/ -o /dev/null` on the host | Firewall or DNS between the Yaqiz server and the tool. *(2.2.0)* After a timeout, or HTTP 429, 502, 503 or 504, most connectors try the request up to three times before the sync fails |
| **Test connection** *(1.1.23)* says "Could not connect to …: check the server URL and port, that the server is running, and that no firewall or proxy stops Yaqiz from reaching it." | The **Server URL** and its port; `curl -sv https://<tool-host>:<port>/ -o /dev/null` on the host | Correct the address or the port, start the tool's server, or open the firewall between the Yaqiz server and the tool |
| **Test connection** says "… did not answer within 60 seconds: check the server URL and port, and that Yaqiz can reach it." | The same `curl` command, with `--max-time 60` | A firewall that drops the traffic, or a wrong port. A tool that is slow only now and then: test again later. *(2.2.0)* Most connectors try three times first, so this answer can take about three minutes |
| **Test connection** says "The TLS certificate of … is not trusted. Put the CA certificate into deploy/ca/ (recommended), or turn off certificate verification for this connector." | `openssl s_client -connect <tool-host>:<port> -showcerts </dev/null` on the host: who signed the certificate | Put the certificate of the CA that signed it into `deploy/ca/` ([Certificates](#certificates)). Set **Verify TLS certificate** to **No: self-signed certificate (evaluation only)** only for a test |
| **Test connection** says "Sign-in refused: … answered HTTP 401 Unauthorized." (or 403 Forbidden) | The credentials in the form; the account in the tool | 401: wrong or expired credentials, enter them again. 403: the account signs in but may not use the API, or may not see what the connector reads; give it that permission in the tool |
| **Test connection** says "… answered 404 Not Found for …: check the server URL, and that it is the product this connector is for" | The **Server URL**: no extra path, the right port | The address points to another product, or to a version that has no such API. Use the address of the tool's own server |
| **Test connection** says "Yaqiz did not connect: Requests to … are not allowed: it is an internal address." | **Settings › System settings › Outbound connections** | A superuser allows the host or its network there, then test again |
| A Qualys connector says "… does not offer version … of the Qualys …" *(2.2.5)* | The **API version** of the connector, for Qualys Web Application Scanning the **KnowledgeBase version** | Your Qualys platform is older than this version, or Qualys has ended it. Choose another version and press **Test connection**. 6.0 is the newest; Qualys ends 5.0 in August 2027, and parts of 2.0 in December 2026. The findings stay as they are until a sync works again ([Qualys VMDR](../tools/02-api-connectors.md#qualys-vmdr)) |
| A ManageEngine connector *(1.1.23)* says "The server answered, but not like ServiceDesk Plus with an asset list" (or "… Endpoint Central with a computer list") | The **Server URL**: on premises the server with its port, such as `https://sdp.example.com:8080`; in the cloud the portal URL | Correct the address, then test again |
| ServiceDesk Plus says "ServiceDesk Plus refused the asset list (status …): check that the technician or OAuth scope may view assets." | The technician's role in ServiceDesk Plus; in the cloud, the scope of the refresh token | Give the technician permission to view assets, or generate the refresh token with the scope `SDPOnDemand.assets.READ` |
| ServiceDesk Plus says "No asset would be brought in: check Bring in and the skipped states." | **Bring in**, **Also bring in these product types**, **Skip assets in these states** | Tick **Computers** or **Servers and virtual machines**, name the product types you use, or remove a state you skip by mistake |
| A field stays empty after a ManageEngine sync, for example the department or the serial number | The asset's page; the record in ServiceDesk Plus or Endpoint Central | The field names of these connectors were not yet checked against a live server. Tell your vendor which field stays empty, with the product version |
| A discovery *(1.1.23)* leaves records **New**: "… records stay New because more than one asset fits: map them by hand." | The run in the **Operations log**: the lines below name the assets, for example "2 assets have its short host name pc-004 (…)" | Map each record by hand with **Map to asset**. To avoid it next time, delete or rename the duplicate assets |
| A connector shows **Warning**: "Your license allows … assets and … are in use. … records were not turned into assets and stay New" | **Settings › License**: the asset limit; the **New** records | Map the records to existing assets, remove assets you no longer need, or ask your vendor for a larger license and click **Discover** again. Syncs of mapped records carry on |
| **Create asset** says "An asset named '…' already exists in organization '…'. Map the record to it explicitly or rename it." | Where the asset of that name is (any letter case) | Map the record to that asset with **Map to asset**, or rename one of them. Since 1.1.23 a second asset whose name differs only in letter case is never created |
| Scheduled syncs do not run | `sudo docker compose ps beat`; `sudo docker compose logs --since 2h beat` | `sudo docker compose restart beat` |
| Tickets are not created | The mapping's mode on **Respond › Ticketing**; the finding's ticket shows **Sync error** | **Manual** mappings push only on request; a sync error names the tracker's answer (permission, missing field, workflow) |
| A webhook receiver does not recognise the events after the upgrade to 2.0.0, or one set up since gets `assessment_added` and `scan_created` instead of `engagement_added` and `test_added` *(2.0.0)* | The **Payload format** of the webhook (**Settings › Notifications › Outbound webhooks**) or of the generic webhook tracker (**Respond › Ticketing**); the `event` of the payload and the `X-Yaqiz-Event` header | **2.0** sends the new event names (`assessment_added`, `scan_created`, `assessment_closed`, `assessment_upcoming`) and names a ticket's bundle `bundle`; **1.x** sends the old ones (`engagement_added`, `test_added`, `close_engagement`, `upcoming_engagement`, `finding_group`). Webhooks and trackers that existed before the upgrade keep 1.x, new ones start with 2.0. Choose **1.x** for a receiver written for Yaqiz 1.x, or update the receiver and choose **2.0** |
| Emails do not arrive | `sudo docker compose exec api python manage.py system_status --test-email you@example.com` | The command shows the mail server's answer; fix the SMTP settings with `./deploy/install.sh --smtp-…` |
| Messages to Slack or Teams do not arrive *(2.2.5)* | **Settings › System status**: the check **Slack and Microsoft Teams**, then **Send a test message**. For playbooks: **Respond › Playbooks › Outbox** | The check and the test say why. Microsoft switched the addresses with `webhook.office.com` off in May 2026: make a new one ([Microsoft Teams](../connectors/04-notifications.md#microsoft-teams-changed-in-225)). When Teams has taken the message and the channel stays empty, look into the history of the flow in Power Automate |
| Slack or Teams is switched on, but no message comes *(2.2.5)* | **Settings › Notifications › Team alerts**: is an event ticked for the channel? | Tick the events and click **Save**. After an installation, none is chosen |
| **Advisories** stays empty | **Settings › Risk & matching › Advisory feeds**: each feed's last error | The server needs HTTPS to `www.cisa.gov`, `services.nvd.nist.gov`, `api.github.com` and the RSS feeds you use |

---

## Scripts and the API

| Symptom | Check | Fix |
|---|---|---|
| A script gets 400 `{"severty": ["Unknown filter. Use the filter keys of findings."]}` (or "… of assets.", "… of assessments.", "… of scans."; before 1.1.29 "… of engagements." and "… of tests.") after the upgrade to 1.1.13; the Findings page shows the same for a bookmarked address | The parameter the answer names | Since 1.1.13 the lists refuse a parameter they do not know, instead of answering an unfiltered list. Correct its spelling or letter case (`severty`, `Severity`), use Yaqiz's key for parameters of other products (`vulnerability_id` for `cve`, `tags` for `tag`), and remove cache-busting parameters (`_=…`) and the page-only keys `tab`, `view` and `bc`. The accepted keys: [2. Filter queries](02-filter-queries.md#when-a-key-or-a-value-is-wrong). *(2.0.0)* The web app changes addresses with 1.x keys (`test`, `verified` …) to the v3 names when they open; `product` and `prod_type` are refused there: use `asset` and `organization` |
| A script gets 400 `{"engagement_name": ["Not a v3 field: use assessment_name."]}`, or "Not a v3 value: use … instead of …", from `/api/v3/` *(2.0.0)* | The field, parameter or value the answer names | `/api/v3/` takes Yaqiz's names only: use the name the answer gives (`scanner` for `test_type`, `confirmed` for `verified` …). `product`, `product_name`, `prod_type` and `push_to_jira` are not accepted: use `asset`, `asset_name`, `organization` and `push_to_tracker`. The filter keys: [2. Filter queries](02-filter-queries.md#v3-names-of-the-filter-keys-200) |
| A script on `/api/v2/` gets 410 Gone with the code `legacy_api_off`: "The 1.x API (/api/v2/) is turned off for scripts on this installation. …" *(2.0.0)* | **Settings › System settings**, section **API**: **1.x API for scripts (/api/v2/)**; **Settings › System status**, check **1.x API for scripts** | The switch is off (a new installation starts with it off; an upgraded one keeps it on). Move the script to `/api/v3/` with the names of the upgrade notes, or turn the switch on and click **Save settings**. System status shows how many script calls `/api/v2/` answered in the last 30 days and who called last. *(2.0.3)* Only a superuser can turn the switch on. The web app, `/api/v2/health/` and incoming webhooks (`/api/v2/hooks/…`) are never refused |
| `POST /findings/<id>/accept-risk/` answers 410 Gone: "Risks are no longer accepted directly. Submit a risk acceptance for the findings: they are risk accepted once an approver approves it." *(2.0.0)*; a bulk edit with `"risk_accept": "accept"` or the status `risk_accepted` is refused with the same message | | Quick acceptance is gone. Submit a risk acceptance with `POST /api/v3/risk-acceptances/` ([3. API queries](03-api-queries.md#submit-a-risk-acceptance-changes-data)): it is created **Pending approval**, and its findings are risk accepted once an approver approves it. Its `needs_another_approver` is true for the requester while self-approval is blocked. `"risk_accept": "remove"` still takes findings out of their accepted risk |
| A script that sends `dry_run=true` to `/upload/split/` (`/import-scan/split/` on `/api/v2/`) gets 202 instead of the preview *(1.1.14)* | The answer's `check_url` | The report is larger than `YQ_SYNC_IMPORT_MB` (8 MB), or the call sent `background_upload=true` (`background_import=true` on `/api/v2/`): the check runs in the background. `GET` the `check_url` until `status` is `done`, then read `result` ([3. API queries](03-api-queries.md#a-check-in-the-background)). 1.1.13 answered 400 `too_large_to_check` |
| A superuser's approval of an accepted risk they requested is refused: "You cannot approve an accepted risk you requested.", or a change to it: "You requested this accepted risk: … needs another approver." *(1.1.14)* | **Settings › System settings**, section **Accepted risks** › **Block self-approval** | Since 1.1.14 **Block self-approval** applies to superusers too: another approver approves it. *(2.0.0)* The request's page no longer offers its requester **Approve**: it says that another approver approves it |
| A request for a control waits and nobody approves it *(2.2.3)* | The page of the request: the card **Approval** says who can decide now. **Settings › System settings**, section **Accepted risks** › **Who approves controls**: a yellow box names approvers without the right to approve | Give the approvers a role with **Approve or reject accepted risks and controls** on the asset, such as Maintainer. A superuser can approve instead of them, unless they asked for the control or added it to the asset. Instead of the owner of the finding, a superuser can confirm it when no owner can, or after three days. When the page says that nobody can decide, assign the finding to a team or make a second superuser ([Approval in steps](../findings/09-controls.md#approval-in-steps-new-in-223)) |
| Approving a control is refused: "You cannot approve a control you asked for." *(2.2.2)* | **Settings › System settings**, section **Accepted risks** › **Block self-approval** | While it is on, another approver approves the control, also when a superuser asked for it. *(2.2.3)* With an approval in steps, this is always so, also while it is off. Switching a control on again is refused in the same way when you asked for one of its approvals |
| Saving the **Vulnerability IDs** of a finding, or a `PATCH` of `vulnerability_ids`, is refused: "A control acts against these vulnerabilities, so this change lowers the risk of the finding: …" *(2.2.2)* | The controls of the asset that are approved for these ids | A person who may approve controls, and who did not ask for this one, makes the change. *(2.2.3)* When the system settings name the approvers, it has to be one of them, or a superuser ([Who may do what](../findings/09-controls.md#who-may-do-what)) |
| A receiver of webhooks handles a control as an accepted risk *(2.2.2)* | The fields of the message: `control_use`, or `control` | Alerts about controls use the events of accepted risks. Let the receiver look for these two fields ([Alerts about controls](../connectors/04-notifications.md#alerts-about-controls-new-in-222)) |
| Creating a ServiceNow tracker is refused: "Unknown options: table." *(1.1.14)* | The tracker's **Options (JSON)** | Remove `table`: it was never used. ServiceNow, Linear and generic webhook trackers take no options |
| A script gets 400 `{"kindd": ["Unknown filter. Use the filter keys of bulk changes."]}` (before 2.0.0 "… of change plans.") from `/change-plans/` (`/hierarchy/plans/` on `/api/v2/`) after the upgrade to 1.1.16 | The query string | The list of bulk changes refuses unknown query keys since 1.1.16, as the other lists do. Its keys are `status`, `source`, `kind` (`assets` or `endpoints`) and `q`, besides `limit`, `offset` and `o` ([3. API queries](03-api-queries.md#bulk-changes-change-plans)) |
| A script that compares an asset's `asset_type` with its own word (`Workstation`, `host`) finds nothing after the upgrade to 1.1.15 | `GET /assets/<id>/`: `asset_type` and `asset_type_label` | The common words are stored as the standard types `server`, `endpoint`, `application`, `network_device`, `cloud_resource`, `container` and `repository`; `asset_type_label` is the word on screen. Compare with those, or filter with `asset_type=`, which accepts the synonyms (`asset_type=Workstation` keeps the endpoints). An asset sent with `"asset_type": "Laptop"` is stored as `endpoint` |
| A script that creates findings gets 400 "Enter a description: say what the finding is and where it was found." after the upgrade to 1.1.19 | The request body | Since 1.1.19 `POST /findings/` needs a `description`, as the **New finding** form always did. Send one ([3. API queries](03-api-queries.md#add-a-finding-by-hand-changes-data)) |
| A script that creates people with `POST /users/` gets 400 "First name is required." ("Last name …", "Email …", "A password is required. …") or "Another account uses this e-mail address." after the upgrade to 1.1.21 | The fields the answer names | Since 1.1.21 a person needs a first name, a last name, an email address of their own and a password. A service user (`"is_service_user": true`) needs only a username ([3. API queries](03-api-queries.md#create-a-user-or-a-service-user-changes-data)) |
| 401 "Invalid token." | | The token was replaced or revoked, or *(2.0.3)* its owner changed their own password, which ends the token: tokens are shown once and cannot be displayed again. Create a new one under **Profile › API token** (or on the service user's page) and store it in the script's secret store |
| 401 "Token expired." | | Create a new token, with a longer expiry if needed |
| 403 | The token's user: **Profile › Your permissions** | The user lacks the permission or the role on that organization or asset |
| Changes are refused with "No license is installed …" or read-only mode | `sudo ./deploy/license.sh` | Install the license: `sudo ./deploy/license.sh customer.lic` |
| Every request with an API token answers 403 `license_read_only` *(1.1.21)* | `sudo ./deploy/license.sh` | Without a valid license Yaqiz is view only and API tokens are refused. Install the license; the scripts work again at once |
| `POST /auth/token/` (`/api-token-auth/` on `/api/v2/`) answers 403 `license_read_only` *(1.1.26)* | `sudo ./deploy/license.sh` | Yaqiz is view only, so no token is issued; the password was not checked. The token the script already stored is kept: install the license and it works again, without a new token |
| A script gets 403 "Bundles are turned off. …" (before 1.1.29 "Finding groups are turned off. …") from `/bundles/` (`/finding-groups/` on `/api/v2/`), or 400 with the same message under `bundle` (`finding_group` on `/api/v2/`) from `/findings/bulk/` *(1.1.26)* | **Settings › System settings**, section **General**: **Bundles** | The switch is off: no bundle is made, renamed or deleted, and the bulk request changed nothing. Turn the switch on, or send the bulk request without `bundle` ([3. API queries](03-api-queries.md#bundles)) |
| A script that reads error lists (`["…"]`) breaks after the upgrade to 1.1.12 | The answer body | A refusal without a field now answers `{"detail": "…"}`: read `detail`. Field errors (`{"severity": ["…"]}`) are unchanged |
| A script that expects 200 from `POST /users/{id}/api-token/` (`api_token/` on `/api/v2/`) reports a failure | The status code | Since 1.1.12 the call answers 201 Created; accept both |
| Downloading a report right after `POST /reports/` answers 400 "The report has no file yet." *(2.2.0)* | The report's `status` | Reports are generated in the background since 2.2.0. Ask `GET /reports/{id}/` until `status` is `done` (or `failed`), then download the file ([3. API queries](03-api-queries.md#generate-a-report-changes-data)) |
| An incoming webhook (`/api/v3/hooks/…`) answers 429 Too Many Requests *(2.0.3)* | How often the sender calls | One address may call 120 times a minute. Send several items in one call, as a list, or set a higher rate, for example `YQ_WEBHOOK_RATE=300/min` in `.env`, and run `sudo docker compose up -d` |
| The `file` link of an attachment or a report answers 404 | The version | Before 1.1.12 the link pointed to `/media/…`, which is not served: download with `/files/{id}/download/` or `/reports/{id}/download/`, or upgrade |
| An upload by name created a second asset, organization or assessment that differs only in letter case (`web shop` next to `Web shop`) | The asset list | Since 1.1.12 names match in any letter case. Upload the extra asset's reports again to the right asset, then delete the extra one |
| An upload by name answers 400 "Several assets are named '…' in different letter cases" | The names listed | Send the exact name, or rename one of the assets so that the names differ by more than letter case |

The API calls themselves are in [3. API queries](03-api-queries.md).

---

## Upgrades

What changes in each version, and what to do before or after the upgrade, is in the
[upgrade notes](../upgrade-notes.md).

| Symptom | Check | Fix |
|---|---|---|
| The downloaded package is tiny, `tar` fails, or `sha256sum -c` does not print `OK` | `ls -l yaqiz-*-onprem.tar.gz*` (the package has several hundred MB) | The file name or version was empty or wrong (for example an unset `$VERSION`), and the download saved an error page. Delete the files and download again with the version written out |
| The check of the signature fails: `openssl` does not answer `Verified OK`, or `check-package.sh` says `NOT GOOD` *(2.2.5)* | Are the package and its `.sig` file of the same version, and complete? | Do not unpack the package. Download both files again. If the message comes again, tell your vendor. "The signature is missing" means that the `.sig` file is not beside the package; versions up to 2.2.4 have none ([Verify and extract](../installation.md#3-verify-and-extract)) |
| The upgrade stops | Its last lines; `sudo ./deploy/status.sh` | The message says why. Nothing changed before the switch-over; after it, the backup the upgrade took is in `backups/` |
| Pages look old or broken after an upgrade | | Reload the browser tabs that were open during the upgrade |
| After going back from 2.2.2 to 2.2.1, findings keep the lower risk of a control, or an asset, finding or user cannot be deleted *(2.2.2)* | Whether the controls were switched off before going back | Versions before 2.2.2 do not know controls. **Recalculate** under **Settings › Risk & matching › Risk models** works out the risks without the controls. The older version cannot delete what a control refers to: upgrade to 2.2.2 again, or restore the backup the upgrade took ([Going back](../upgrade-notes.md#going-back-from-222)) |
| Generated reports older than 90 days are gone *(2.2.0)* | The version: `cat VERSION`; `sudo grep '^YQ_REPORT_RETENTION' .env` | 2.2.0 deleted them, for the first time a day after it was installed. Since 2.2.1 reports stay until somebody deletes them, unless you set a limit. Upgrade to 2.2.1 or later, then generate the reports again, or take the files from a backup made before ([Upgrading to 2.2.1](../upgrade-notes.md#upgrading-to-221)) |
| After the upgrade to 2.2.0 or later many SLA alerts arrive at once | **Settings › System settings**, section **SLA & grading**: **Notify on SLA breach** | Expected once. Alerts now come 14, 7 and 1 days before the SLA date and when it has passed, and the first check after the upgrade sends the step that each open finding has already reached. Afterwards each step is sent once ([SLA alerts](../administration/03-slas-and-prioritization.md#sla-alerts)) |
| After the upgrade to 2.0.0 the roles are called **Viewer**, **Uploader** and **Analyst**, or a custom role is called `… (custom)` | **Settings › Roles**; **Settings › Audit logs** | Expected: Reader, API_Importer and Writer are now Viewer, Uploader and Analyst, with the same permissions and members. A custom role that already had one of these names was renamed to `<name> (custom)`, and the audit log records it. Scripts that look up a built-in role by its name need the new name, on `/api/v2/` too ([Upgrade notes](../upgrade-notes.md#upgrading-to-200)) |
| After the upgrade to 2.0.0 a tool that reads the files of **Export** on the Findings list misses columns | The file's header row | Expected: the CSV, JSON and Excel files use the new names `asset_name`, `organization_name`, `assessment_name`, `upload_format`, `sla_due_date`, `sla_days_left` and `remediation` (before: `asset`, `organization`, `engagement`, `scan_type`, `sla_expiration_date`, `sla_days_remaining` and `mitigation`). Update the tool; `GET /api/v2/findings/export/` keeps the 1.x columns |
| After the upgrade to 1.1.26 **Workspace › Calendar** or **Findings › Bundles** (**Groups** before 1.1.29) is missing from the menu, or the page says it is turned off | **Settings › System settings**, section **General**: **Calendar** and **Bundles** | Expected when the switch was off before the upgrade: since 1.1.26 it takes effect. Turn it on to bring the page back ([Upgrade notes](../upgrade-notes.md#upgrading-to-1126)) |
| After the upgrade to 1.1.24 nothing seems routed: new vulnerabilities get no owner | **Settings › Risk & matching › Vulnerability routing**; the assets' **Server owner** and **Application owner** | Expected until the roles are set: right after the upgrade no asset has a role, and the Database team may not exist. Follow the steps of the [upgrade notes](../upgrade-notes.md#upgrading-to-1124), then click **Apply** |
| After the upgrade to 1.1.24 saved filters, widgets or playbooks on `"category": "application"` count fewer findings | The filter's categories | Add `software`: `{"category": "application,software"}` |
| After the upgrade to 1.1.23 the starter dashboard **End of life (EOS/EOL)** counts fewer end-of-life servers, or the **Servers** dashboard misses servers | **Scope › Assets › All**, **Add filter** › **Asset type is not** › **Server**, **Endpoint**, **Application**, then **Operating system** `Windows Server` | Expected: both dashboards now count only assets whose **Asset type** is **Server**; an end-of-life Windows 10 PC is an endpoint. Tick the servers, **Bulk edit…** › **Asset type** › **Server** › **Apply** ([Upgrade notes](../upgrade-notes.md#upgrading-to-1123)) |
| After the upgrade to 1.1.23 a widget of the **End of life (EOS/EOL)** dashboard still counts endpoints | Whether a superuser changed the widget, or whether it is a copy | The upgrade updates only widgets left exactly as shipped. Add `"asset_type": "server"` to the widget's filters ([End of life dashboard](../reports/04-end-of-life-dashboard.md#the-widgets)) |
| After the upgrade to 1.1.19 people land on another page after signing in | **Settings › System settings**, section **General**: **Landing page** | Expected: since 1.1.19 the **Landing page** takes effect. Its default is Home (`/`); the upgrade changed the old default `/dashboard` to Home and kept any other page. A link a person followed to the sign-in page still wins. Set the page you want there ([System settings](../administration/07-system-settings.md)) |
| After the upgrade to 1.1.14 the starter dashboard **End of life (EOS/EOL)** has no tile **Open findings on end-of-life servers** | Whether the starter dashboard was changed before the upgrade | The upgrade updates only a starter left exactly as 1.1.13 created it. Add the tile and the chart yourself ([End of life dashboard](../reports/04-end-of-life-dashboard.md#build-the-same-view)) |
| How many IP addresses the upgrade to 1.1.14 took from asset descriptions | `sudo docker compose logs api \| grep "IP addresses in asset descriptions"` | The line counts the addresses that became IP addresses of their asset, those left to description matching (in several descriptions) and those skipped (already an address of another asset). Shown only when some description holds an address |
| After the upgrade to 1.1.13 no server is end of life, and the starter dashboard **End of life (EOS/EOL)** is empty | **Scope › Assets › All**, **Columns** › **Operating system** | No asset has an operating system right after the upgrade. Upload a scan of your servers, or set their operating system with **Bulk edit…** |
| After the upgrade to 1.1.15 assets show another type, for example **Endpoint** where `Workstation` was typed, or **Server** for `host` | **Scope › Assets › All**, **Columns** › **Type**; [4. Database queries](04-database-queries.md), section 2.15 | Expected: the upgrade stores the common words for a standard type as that type ([Endpoints](../assets/08-endpoints.md)). The original spelling is not kept, and the change cannot be undone. Filters with the old word still work. Words whose meaning is not clear (`service`, `app`, `component`) stay as typed. To change a type, use **Bulk edit…** › **Asset type** |
| After the upgrade to 1.1.15 **Scope › Software** is empty, and **CVEs with version data** is `0` | | Expected: the software inventory starts empty. Upload your software list ([Software inventory](../assets/07-software-inventory.md)). The NVD feed's next refresh starts keeping affected versions; online lookups or NVD feed files bring the older CVEs ([Software check](../administration/09-software-check.md#after-upgrading-to-1115)) |
| After the upgrade to 1.1.16 software at OpenSSL 1.1.1a to 1.1.1u shows more CVEs, and software at 1.1.1v fewer | **Scope › Software › All**, the software's **CVEs** tab | Expected: 1.1.16 compares a final "v" as a letter, so 1.1.1v comes after 1.1.1u; before, it counted as 1.1.1. The first daily check after the upgrade corrects the CVEs, and the findings when **Create findings from software matches** is on; **Check now** does it at once ([Software check](../administration/09-software-check.md#versions-ending-in-v)) |
| After the upgrade to 1.1.16 **NVD feed files** does not list the files loaded with `import_nvd_files` | **CVEs with version data** on **Settings › Risk & matching › Software check** | Expected: loads made with the command before 1.1.16 left no record. Their data is in use. Load them again only if you want them listed; loads from 1.1.16 on are listed with **By** **Command line** |
| After the upgrade to 1.1.16 a regulation of yours appears next to a built-in one with a similar name | **Settings › Lists & fields › Regulations**, filter **Jurisdiction** | Expected: a regulation is matched by its name, in any letter case. A regulation with the same name as a built-in one is not added twice (only its empty fields are filled), and nothing is renamed or deleted; one with another name stays a regulation of its own. To keep one, choose the built-in regulation on the assets that have yours, then delete yours. A built-in regulation that you delete comes back at the next start ([Business context](../assets/06-business-context.md#after-upgrading-to-1116)) |
| After the upgrade to 1.1.16 **Scope › Endpoints** opens a menu group | | Expected: the endpoint list is **Scope › Endpoints › All**, at the same address (`/assets/endpoints`); the group adds **Vulnerabilities** and **Uploads** |
| Not enough disk for the upgrade | `df -h /var/lib/docker` | Free space, then run the upgrade again; afterwards, delete the previous `yaqiz-<old version>-images.tar.gz` |

---

## Server resources and license

| Symptom | Check | Fix |
|---|---|---|
| Disk full | `df -h`; `sudo docker system df`; `sudo du -sh backups/` | Keep fewer backups: `sudo ./deploy/schedule-backups.sh --keep 7`; move backups to a share (`--backup-dir`) |
| Slow pages | `sudo docker stats --no-stream`; long-running queries in [4. Database queries](04-database-queries.md) | More memory or CPU for the server; large uploads run in the background |
| "View only" banner: no valid license | `sudo ./deploy/license.sh`: the status and the Installation ID | Send the Installation ID to your vendor and install the license or renewal: `sudo ./deploy/license.sh customer.lic` |
| "This license is for installation …, and this installation is …" *(1.1.21)* | `sudo ./deploy/license.sh --id` | The license was issued for another installation (a test server, a reinstall without your data). Ask your vendor for a license for this Installation ID. To move a licensed installation to a new server, restore its backup there: the ID comes with it |
| "This license is not issued for one installation, and a license works only on the installation it names" *(1.1.25)* | **Settings › License**; `sudo ./deploy/license.sh --id` | The license names no installation (issued before 1.1.21) and is refused since 1.1.25; if it is still installed, Yaqiz is view only. Send the Installation ID to your vendor and install the license you receive. Nothing was deleted |
| The upgrade stops with "The installed license names no installation" *(1.1.25)* | **Settings › License** › **Issued for**; `sudo ./deploy/license.sh` | Nothing was changed. Install a license for this installation first (`sudo ./deploy/license.sh new.lic`), or run the upgrade again with `--license new.lic`. To upgrade now and install it afterwards, add `--license-later` (view only until then) |
| The upgrade stops with "… is for installation …, and this installation is …" or "… names no installation" for the `--license` file *(1.1.25)* | `sudo ./deploy/license.sh --id` | Nothing was changed. The file is for another installation, or for none: ask your vendor for a license for this Installation ID |
| The license status says "License verification is unavailable: …" and Yaqiz is view only | `sudo ./deploy/license.sh`; **Settings › License** | Yaqiz cannot check any license, for example because the installation is damaged; your license file is not the cause. Reinstall from your vendor's package (an [upgrade](../installation.md#upgrade) over the same folder keeps your data), and contact your vendor if the message stays |
| The license status warns "this installation's ID has changed from … to …" *(2.0.4)* | `sudo ./deploy/license.sh --id` | The Installation ID is not the one recorded first, so a license issued for the earlier ID is refused. Contact your vendor before you ask for another license |
| The license status says the server clock is behind the latest date seen *(1.1.21)* | `date` on the server; **Settings › System status** | If the clock is wrong now, set it right. If it is right now and was set too far ahead before, run `sudo ./deploy/license.sh --reset-clock`, send the request to your vendor and apply their reset code with `sudo ./deploy/license.sh --reset-clock reset.txt` |

---

## A scanner names weaknesses in the images of Yaqiz *(new in 2.2.5)*

A scanner such as Trivy or Grype compares only the version of each part. It cannot see that Yaqiz does not use, or does
not contain, the function with the weakness. So it can name weaknesses that do not affect Yaqiz.

The package has a file for scanners, `sbom/yaqiz.openvex.json` (VEX). It says for each of these weaknesses why Yaqiz is
not affected, and the scanner leaves them out. In 2.2.5 and 2.2.6, it names Pillow (CVE-2026-137940) and all Critical
and High ones in the programs and libraries of Debian: 28 on 27 December 2026. We looked at each of them, and Debian has
no correction yet. The lists on the release page (`yaqiz-<version>-sbom.zip`) hold the same file.

In the installation folder, with Trivy, or with Grype from version 0.108 on:

```bash
trivy sbom sbom/api.cdx.json --vex sbom/yaqiz.openvex.json
```

```bash
grype sbom:sbom/api.cdx.json --vex sbom/yaqiz.openvex.json
```

* The file works for the images as well: `trivy image --vex sbom/yaqiz.openvex.json …`.
* A scanner still shows the Medium and Low ones of Debian, and those that nobody has rated.
* Use the file only for Yaqiz: in another program, the same part can have the weakness.
* Every version of Yaqiz brings the corrections that Debian has on the day of the build, so install the newest version.
  Do not change anything inside the containers: what you change there is gone when the container is made again, at the
  latest with the next upgrade.
* `sbom/README.txt` in the package says what each list holds.

---

When none of this explains the problem, send the support bundle to the vendor with a short description: what you did,
what you expected, what happened, and when.
