# Hierarchy and change plans

[Documentation](../README.md) › [Model Your Assets](README.md)

Assets can have child assets: the servers of a platform, the services of an application. This page shows how to set
a parent, how to read the hierarchy tree, and how change plans create, move, change and delete many assets at once
from a CSV or Excel file, with a review before anything is written. Single assets are added and edited as described in
[Organizations and assets](01-introduction.md).

## Parent and child assets

An asset can have a **parent asset** in the same organization, for example **Checkout API** under **Web shop**, or
the servers srv01.example.com and srv02.example.com under **HR System**.

* A parent and its child always belong to the same organization. Moving a parent to another organization moves its
  children along.
* Set the parent in the asset form (**Parent asset**, which needs `asset.edit` on the parent), with **Add child
  asset** in the **…** menu of the parent, or with a change plan.
* A role on an asset does not reach its child assets; a role on the organization reaches all of them
  ([Owners and members](04-owners-and-members.md)). **Assign owner…** can include the child assets.
* Deleting a parent keeps its children; they become top-level.

## The hierarchy tree

**Inventory › Assets › Hierarchy** shows each organization, its top-level assets and their child assets, with
**Grade**, **Open** and **Critical** per row. An organization row adds up all of its assets, and a parent row shows
how many open findings its children have, for example **2 children · +32 open below**. Type in **Find an asset** to
filter the tree, and use **Expand all** and **Collapse all**.

![Hierarchy tree: Retail with Web shop and its child assets](../user-guide/images/02-asset-hierarchy.png)

## Change plans

**Inventory › Assets › Change Plans** changes many assets from one spreadsheet. Nothing is written when you upload:
Yaqiz first shows every effect for review, and an applied plan can be undone. You can create plans if you may edit,
configure or add assets somewhere, or create organizations; each row is still checked against your permissions on
its own asset. The list shows the plans you created or applied (superusers and global Owners see all).

### Prepare the file

1. Click **Download current state** for one row per asset you may export (needs `asset.export`), or **Empty
   template** to start from scratch.
2. Edit the file in Excel and keep only the rows you change. Each row needs `asset_id` or `asset_name`; the other
   columns are optional.

The columns are `asset_id`, `asset_name`, `organization`, `parent_id`, `parent_name`, `asset_type`,
`business_criticality`, `user_records`, `revenue`, `external_audience`, `internet_accessible`,
`prioritization_engine`, `sla_configuration`, `lifecycle`, `operating_system` *(new in 1.1.13)*, `technical_contact`,
`team_manager`, `asset_manager`, `tags_add`, `tags_remove` and `delete`.

* An empty cell changes nothing; `null` clears a value. `null` in `parent_id` or `parent_name` makes the asset
  top-level.
* Contacts are usernames, engines and SLA configurations are names, tags are comma-separated, and yes/no columns take
  `true` or `false`.
* Changing `organization` moves the asset and its children. A row without `asset_id` whose `asset_name` does not exist
  yet, with an `organization`, becomes a new asset.
* `operating_system` sets the operating system by hand, so scans no longer change it; `null` clears it and lets scans
  fill it in again. The end-of-life state is worked out when the plan runs
  ([Operating system and end of life](05-operating-system-and-end-of-life.md)).
* `yes` in `delete` deletes the asset with its engagements, tests and findings; its other cells are ignored and its
  child assets become top-level. Deleting needs the Owner role on the asset.

This file moves the existing asset 42 under **Web shop**, creates **Mobile app** in **Retail**, and records the
operating system of a server:

```csv
asset_id,asset_name,organization,parent_name,business_criticality,internet_accessible,operating_system,tags_add
42,,,Web shop,,,,
,Mobile app,Retail,,high,true,,"pci,tier1"
,srv02.example.com,,,,,Windows Server 2012 R2 Standard,
```

### Import, review and run

1. Click **Import CSV / Excel** and choose the **File**: CSV or `.xlsx` (first sheet), up to 10 MB and 10,000 rows.
   Optionally enter a **Plan name**.
2. Leave **Create assets that don't exist yet** on. Switch on **Create organizations that don't exist yet** only if
   unknown organization names should become new organizations. Click **Create plan for review**.
3. Review the plan. The tiles count **Operations**, **With changes**, **Assets created**, **Assets moved**, **Parents
   changed**, **Fields changed**, **Organizations created**, **Assets deleted** and **Errors**; the cards list each
   change. Watch **Parent links removed** (a parent and its child must stay in one organization) and
   **Recalculation** (findings that will be rescored). **Export as CSV** downloads the review.
4. If there are **Errors**, fix the file and import it again: a plan with errors cannot run.
5. Click **Run plan** and confirm (**Run plan and delete** when the plan deletes assets). The status changes to
   **Applying**, then **Applied**.

![Draft change plan under review, with summary tiles and change cards](../user-guide/images/02-change-plan-review.png)

### Undo, stale and failed plans

* **Undo** on an applied plan creates a draft that reverses every change and deletes the assets the plan created,
  with everything recorded under them since. Review it and run it. Organizations the plan created are kept, and
  assets deleted in the meantime are left out. Deleted assets cannot be restored, not even by Undo.
* **Stale** means the hierarchy changed after your review, for example findings were imported into an asset the plan
  deletes, so the plan did not run. Click **Re-run dry run** to review the current state in a new plan.
* **Discard** abandons a draft; **Review again** rebuilds a **Failed** plan.

## Delete assets

* One asset: on the asset page, **…** › **Delete asset**, and confirm.
* Several assets: tick them on **Inventory › Assets › All** and click **Delete…**. A change plan opens and shows, for
  each asset, how many engagements, tests and findings go with it and which child assets become top-level. Run it to
  delete.

## Related

* [Organizations and assets](01-introduction.md)
* [Owners and members](04-owners-and-members.md): give a team a role on a platform and its servers.
* [Operating system and end of life](05-operating-system-and-end-of-life.md)
* [Filter queries](../support/02-filter-queries.md): the asset keys, also `has_parent` and `parent`.
