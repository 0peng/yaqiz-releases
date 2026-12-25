# Duplicates and deduplication

[Documentation](../README.md) › [Triage Findings](README.md)

When two scans, or two scanners, report the same issue on the same asset, Yaqiz keeps one finding open, the original,
and marks the others as duplicates of it. This page explains how duplicates are found, how a cluster of duplicates is
shown, how to correct Yaqiz by hand, and what happens when an original is deleted. Updating a scan with a newer report
works differently: it updates the existing findings instead of creating duplicates, see
[Updating a scan](../import/05-reimport.md). For the other statuses, see [Finding statuses and triage](02-statuses.md).

## How deduplication works

Deduplication runs on every upload, for each finding the upload creates:

1. Yaqiz compares the new finding with the findings already on the same asset, first those of the same scanner, then
   those of other scanners.
2. It compares them by the fields the scanner's match rule names, for example the title, the CVE and the
   library. Administrators choose these rules (see [For administrators](#for-administrators) below).
3. When an existing finding matches, the oldest match becomes the original. The new finding becomes a **Duplicate**:
   it is neither open nor confirmed, and it does not count among the open findings.
4. When the match comes from another scanner, that scanner is added to the original's **Found by**.

What a new finding is compared with:

* Findings of the same asset. An assessment with **Match findings within this assessment only** compares only within
  itself. A duplicate group widens the comparison to a group of assets.
* Findings that are not duplicates themselves. A finding closed as **Fixed** is not used as an original: when a
  fixed issue comes back, the new finding stays open. False positive and out-of-scope findings are used, so the
  decision you made applies to the new report too.
* Findings with the same **Service**, when an asset is shared by several services.

*(New in 1.1.23)* Connectors no longer create a second asset for a host that is already there in another letter case
or under its short host name, such as `pc-01` and `PC-01.example.com`. The findings of one host are on one asset and
are compared with each other
([How existing assets are found](../connectors/02-scanner-connectors.md#how-existing-assets-are-found-new-in-1123)).

Findings that you add by hand are not checked for duplicates; mark them yourself if needed.

## The duplicate cluster

An original and its duplicates form a cluster.

* On a duplicate, a banner reads "This finding is a duplicate of #… (asset)", with a link to the original.
* On every member, **Duplicate & Similar Findings › Duplicate cluster** lists the other members of the cluster, the
  original and the duplicates, with their severity, asset and status. The tab shows how many there are.
* **Similar findings** lists findings that are not linked but look alike: the same title, a shared vulnerability ID,
  or the same CWE and file path. Use it to spot duplicates that the match rules missed.
* *(New in 2.2.2)* With a duplicate group, an original can stand for duplicates on other assets. A control protects only
  its own asset, so it does not lower the risk of such an original
  ([Why a control has no effect](09-controls.md#why-a-control-has-no-effect)).

In lists, the filter **Duplicate** set to **Yes** shows only duplicates, and **No** hides them. The **Upload history**
of a scan links to the duplicates each upload created, and **Scope › Libraries** counts them per library.

## Correct a duplicate by hand

All three actions are in the **⋯** menu of the finding and need the permission "Change finding status (close, reopen,
false positive, out of scope, remove risk acceptance, confirm, duplicates, reviews)".

**Mark as duplicate.** On the finding that should be the duplicate:

1. Choose **⋯ › Mark as duplicate of…**.
2. Enter the **Original finding ID**, the number at the end of the original's address (for example `57` in
   `https://vm.example.com/findings/57`). It must be a finding you can see.
3. Click **Mark duplicate**.

If the finding you name is itself a duplicate, the new duplicate joins the cluster of its original. If the finding had
duplicates of its own, they move to the new original, so a cluster always has one original.

**Reset duplicate status.** On a duplicate, choose **⋯ › Reset duplicate status**. The finding becomes independent
again: open, unless it was closed.

**Set as original.** On a duplicate, choose **⋯ › Set as original**. It becomes the original of its cluster; the
previous original and the other members become its duplicates. Use it when the newer report is the one your team works
from.

A duplicate cannot be reopened or confirmed. Reset its duplicate status first.

## When an original is deleted

Since Yaqiz 1.1.12, deleting an original does not leave its duplicates without an original:

* The oldest remaining duplicate becomes the new original. It is open again, unless it was closed or risk accepted
  itself.
* The other duplicates become duplicates of the new original.
* The new original gets the note "The original finding #… was deleted: this finding is now the original", followed by
  the number of duplicates it now has.

The same happens when a scan, an assessment or an asset is deleted together with an original. The upgrade to 1.1.12
repaired duplicates that earlier versions had left without an original.

## End-of-life servers

*(New in 1.1.13.)* When a scanner already reports that a server's operating system is past its end of support, the
"Unsupported operating system" finding that Yaqiz creates for that server is a duplicate of the scanner's finding, so
the server is not counted twice. If the scanner's finding is closed while the server is still end of life, the Yaqiz
finding opens again. See [Operating system and end of life](../assets/05-operating-system-and-end-of-life.md).

## For administrators

* **Settings › System settings**, section **Deduplication**: **Deduplicate findings** switches deduplication on or off.
  **Prune old duplicates** with **Keep at most** keeps only the newest duplicates of each original (once a day;
  originals are never deleted). *(Removed in 2.0.0)* **Remember false positives**, which Yaqiz did not use, is gone.
* **Settings › Risk & matching › Match rules**: per scanner, the rule for **Same scanner**, **Across
  scanners** and **Update scan** matching. The **Algorithm** is **Fingerprint**, **Tool's finding ID**, **Tool's
  finding ID, then fingerprint**, **Title, severity and location** or **Disabled**; **Fingerprint fields** names the
  compared fields (`service` is always included). **Recompute fingerprints** applies new fields to the findings
  already there. **Changed from defaults only** lists your changes; **Reset to default** undoes one.
* **Settings › Risk & matching › Duplicate groups**: groups of assets whose findings are compared with each other, with
  the **Kind** **Same scanner** or **Across scanners**. Adding an asset needs the permission to configure that asset.
  Duplicate groups apply to later uploads.

Changes to match rules apply to the next uploads; existing duplicate links are kept.

## Related

* [Finding statuses and triage](02-statuses.md)
* [Updating a scan](../import/05-reimport.md)
* [Scan history](../import/06-import-history.md)
* [Filters and saved views](06-filters-and-views.md)
* [System settings](../administration/07-system-settings.md)
