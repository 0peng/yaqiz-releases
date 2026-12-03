# Software Check

[Documentation](../README.md) › [Administration](README.md)

*(new in 1.1.15)* The [software inventory](../assets/07-software-inventory.md) compares the versions of your software
with the affected versions that NVD lists for each CVE. **Settings › Risk & Matching › Software Check** decides
whether those matches become findings, whether Yaqiz looks products up in NVD online, and, on servers without internet
access, which NVD feed files it has loaded. This page explains each setting, where the NVD data comes from, how to load
NVD feed files on an offline server, and what to check after the upgrade. *(New in 1.1.16)* NVD feed files loaded on
the server with `import_nvd_files` are listed and counted like the files loaded on this page.

![Settings › Risk & Matching › Software Check: the card Findings with Create findings from software matches off and the
rules of those findings, the card Checks against NVD with Look products up in NVD on, 18 CVEs with version data, 18
affected-version criteria, 1 NVD feed file loaded and the last check, and the card NVD feed files with
nvdcve-2.0-2025.json.gz loaded](../images/settings-software-check.png)

## Who can see and change it

Every signed-in user can read the settings. Changing them, **Check all now** and loading NVD feed files need **Edit
system settings** (`config.settings`); without it the page shows the settings read-only. **Open the software list**
opens **Inventory › Software › All**.

## The settings

| Setting | Off | On | Default |
|---|---|---|---|
| **Create findings from software matches** | The software inventory lists the CVEs of each software item, and nothing else changes | Every asset gets one finding per CVE that affects software installed on it | Off |
| **Look products up in NVD** | Yaqiz matches with the NVD data at hand: the NVD feed and the files you load | Each product is looked up in the NVD CVE API about once a week | On |

A change takes effect at once ("Saved."). Switching findings on or off brings every asset's findings in line in the
background ("Saved. Findings are brought in line in the background.").

## Findings from software

With **Create findings from software matches** on, the software inventory's matches count like a scanner's findings:
SLAs, triage rules, tickets, Insights and reports include them.

* Each finding is one CVE on one asset: "CVE-2024-38476 in Apache Software Foundation HTTP Server 2.4.57", with the
  severity and CVSS from NVD and the software as its component.
* The findings are made by the test type **Yaqiz software check**, in an engagement of that name on each asset (test
  **Installed software**).
* A finding closes by itself when the software is upgraded to a version the CVE does not affect, or removed from the
  asset, and reopens if it is affected again.
* A risk acceptance is kept: an accepted finding, a false positive or an out-of-scope finding is never closed or
  changed.
* When a scanner reports the same CVE on the same asset, the software check's finding is a duplicate of the scanner's,
  so nothing is counted twice. When the scanner stops reporting it, the software check's finding counts again.
* Only affected software makes findings: **May be affected (version unknown)** never does.
* Switching the setting off closes the findings it made.

The findings of an asset are brought up to date after every check, after its software changes, and after every import
into the asset. Before switching it on, check the software matched **By name** on **Inventory › Software › All**
(filter **Matched by** › **Name (to confirm)**): a wrong name match would become findings.

## Where the NVD data comes from

Yaqiz keeps, for each CVE it knows, the versions that NVD lists as affected. The data comes three ways:

1. **The NVD advisory feed** (**Settings › Risk & Matching › Advisory Feeds**, polled every hour) brings the affected
   versions of new and changed CVEs ([Advisory feeds and the watchlist](07-system-settings.md#advisory-feeds-and-the-watchlist)).
2. **Online lookups**: with **Look products up in NVD** on, each product of the inventory is looked up in the NVD CVE
   API, which brings the older CVEs of that product too.
3. **NVD feed files** that you load, on servers without internet access ([below](#servers-without-internet-access)).

The card **Checks against NVD** shows **CVEs with version data**, **Affected-version criteria**, **NVD feed files
loaded** (files loaded on this page, and *(new in 1.1.16)* with the command on the server), **Last successful lookup**
and **Last check** (**Running now** during a check).
**Check all now** checks all the software again.

Software is checked once a day (the `beat` service looks every hour whether the daily check is due), after each upload,
when a version or CPE name changes, when new NVD data or KEV entries arrive, and on **Check now**.

## Online lookups

* Lookups use the address and the API key of the **NVD** feed in **Settings › Risk & Matching › Advisory Feeds**. The
  feed must exist and be on: otherwise no lookup runs, and software without NVD data says why.
* At most 200 products are looked up per run, 6 seconds apart without an NVD API key (NVD's limit) and 1 second apart
  with one. A product is looked up again after 7 days, and after 1 hour when its lookup failed. Thousands of products
  can take several days to look up: an NVD API key (free, from NVD) makes each run faster; enter it on the NVD feed.
* The server must reach `services.nvd.nist.gov` over HTTPS. When NVD cannot be reached, the run stops, and the
  software list, the software pages and this page
  show "NVD cannot be reached from this server (…). Software without NVD data shows why instead of "no CVEs". Allow the
  address in Settings › System Settings › Outbound connections, or load NVD feed files (Settings › Software Check)."
* Switch lookups off on servers that cannot reach NVD, so that the software says "Online NVD lookups are switched off"
  instead of reporting a failed lookup, and load NVD feed files instead.

## Servers without internet access

NVD publishes its data as JSON 2.0 files, one per year (`nvdcve-2.0-2024.json.gz`, `nvdcve-2.0-2025.json.gz` …), on its
data feeds page. Download them on a computer with internet access, then load them in one of two ways.

**In the web interface**, for files up to 200 MB:

1. On **Settings › Risk & Matching › Software Check**, card **NVD feed files (servers without internet access)**,
   choose the file (`.json` or `.json.gz`) and click **Load file**.
2. "File received. It is loaded in the background; the software is checked again afterwards." The table lists the
   last ten loads with **File**, **Status** (**Queued**, **Loading**, **Loaded** or **Failed** with the reason),
   **CVEs**, **Criteria**, **Loaded** and **By**: the user who uploaded the file, or *(new in 1.1.16)* **Command line**
   for a file loaded on the server.

**On the server**, for larger files or many files at once:

1. Copy the files into `deploy/feeds/` in the installation folder. Inside the `api` container that folder is
   `/app/feeds/` (read-only).
2. Load them:

   ```bash
   docker compose exec api python manage.py import_nvd_files /app/feeds/nvdcve-2.0-2024.json.gz /app/feeds/nvdcve-2.0-2025.json.gz
   ```

   Each file answers with a line such as `nvdcve-2.0-2025.json.gz: 14820 CVEs with 61237 affected-version criteria.`,
   and `, 12 rejected CVEs removed` when the file marks CVEs as rejected. A missing file gives `<file>: no such file.`
   and the command ends with `1 of 2 files could not be loaded.`
3. The software is checked again afterwards. *(New in 1.1.16)* Each file loaded with the command is listed in the
   table of the page, as an upload is, with its status, CVE and criteria counts and time, and **By** shows **Command
   line**. A loaded file counts in **NVD feed files loaded**. A file that cannot be read is listed as **Failed** with
   the reason. A load stopped with Ctrl+C is listed as **Failed** with "The load was stopped before the end." instead
   of staying at **Loading**. A missing file (`no such file`) is not listed. Before 1.1.16 the loads made with the
   command were not listed and not counted.

A file may hold up to 400,000 CVEs and 3 GB of unpacked JSON. A file replaces the data Yaqiz holds for each CVE in it,
whatever the file's age, so load current files rather than an old copy. Loading the same file again changes nothing:
its line then counts 0 affected-version criteria, because only new or changed criteria are written. Load every year
your software may be affected by (the older years matter for old software), then load the current year's file again
from time to time to keep up with new CVEs.

To check the software without asking NVD, as the daily check does with lookups off:

```bash
docker compose exec api python manage.py check_software --no-lookups
```

It answers, for example, `8 items checked; 6 affected.`, with the findings created, closed or reopened when findings
from software are on ([Server commands](../support/01-server-commands.md#3-management-commands-inside-the-api-container)).

## From a script

The settings are `GET` and `PUT /api/v2/software/settings/` (`create_findings`, `online_lookups`); an NVD feed file is
a multipart `POST /api/v2/software/nvd-files/` with the field `file` (answer 202, then `GET` lists the loads):

```bash
curl -s -X PUT -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" "https://vm.example.com/api/v2/software/settings/" -d '{"create_findings": true}'
curl -s -X POST -H "Authorization: Token $TOKEN" -F "file=@nvdcve-2.0-2025.json.gz" "https://vm.example.com/api/v2/software/nvd-files/"
```

See [API queries](../support/03-api-queries.md#software-inventory).

## Versions ending in "v"

*(Fixed in 1.1.16)* A final "v" in a version is a letter like the others: OpenSSL 1.1.1u is before 1.1.1v, and 1.1.1v
before 1.1.1w and 1.1.2. Before 1.1.16 the check read the "v" as no letter at all, so OpenSSL 1.1.1v counted as 1.1.1:
the CVEs fixed in 1.1.1v were missed on 1.1.1a to 1.1.1u, and software at 1.1.1v was shown as affected by the CVEs
fixed in 1.1.1a to 1.1.1u. A "v" right before a number is still left out (Jetty's 9.4.51.v20230217 matches NVD's
9.4.51), and so is a "v" in front (v2.4.58). See
[Software inventory and CVE matching](../assets/07-software-inventory.md).

## After upgrading to 1.1.16

* No configuration change is needed. Nothing has to be loaded again.
* The first daily check after the upgrade (within a day) matches all software against the NVD data already stored.
  Software at OpenSSL 1.1.1a to 1.1.1u can show more CVEs, and software at 1.1.1v fewer. With **Create findings from
  software matches** on, the findings are created or closed to match. **Check now** on **Inventory › Software › All**
  does the same at once for the software you can see.
* NVD feed files loaded with `import_nvd_files` before 1.1.16 left no record, so they are not listed; their data is in
  use. Load them again only if you want them listed.
* On a server that loads NVD feed files with the command, software whose product is in none of the loaded files is
  shown as checked with no known CVEs, as after an upload, instead of "no NVD data".
* For scripts: each row of `GET /api/v2/software/nvd-files/` has `source`, `upload` or `command`; `created_by` is
  empty for files loaded with the command.

## After upgrading to 1.1.15

* No configuration change is needed. The upgrade adds the software inventory, empty, and the NVD feed's next refresh
  starts keeping affected versions.
* **Create findings from software matches** is off and **Look products up in NVD** is on. The check that runs after
  your first software upload looks its products up in NVD, 200 at most; the daily checks look up the rest.
* On a server without internet access, load the NVD feed files first (`deploy/feeds/` and `import_nvd_files`), and
  switch **Look products up in NVD** off.
* Allow `services.nvd.nist.gov` if your outbound proxy or firewall does not yet.

## Related

* [Software inventory and CVE matching](../assets/07-software-inventory.md)
* [System settings](07-system-settings.md#advisory-feeds-and-the-watchlist): the NVD feed, its address and API key
* [Server commands](../support/01-server-commands.md#3-management-commands-inside-the-api-container): `import_nvd_files`
  and `check_software`
* [Advisories](../findings/08-advisories.md)
