# Finding statuses and triage

[Documentation](../README.md) › [Triage Findings](README.md)

Triage means deciding what each finding needs: a fix, a second opinion, or a decision that it is not a real or not a
relevant risk. This page explains each status a finding can have, how to set it on one finding or on many at once, and
how findings are reopened. To accept a risk, with an owner, an expiry date and an approver, see
[Risk acceptances](04-risk-acceptances.md). For the **Duplicate** status, see
[Duplicates and deduplication](03-duplicates.md). To list findings by status, see
[Filters and saved views](06-filters-and-views.md).

## The statuses

A finding shows one status at a time. **Confirmed** is not a status but a badge next to it: someone confirmed that the
finding is real.

| Status | What it means | How it is set |
|---|---|---|
| **Open** | Someone needs to act on it | A new finding from an upload; **Reopen** |
| **In review** | Open, waiting for a reviewer's opinion | **⋯ › Request review** |
| **Fixed** | Fixed and closed | **Close**; a scan update that no longer lists it |
| **False positive** | Not a real issue; closed | **⋯ › False positive** |
| **Out of scope** | Real, but not yours to fix; closed | **⋯ › Out of scope** |
| **Risk accepted** | Known risk, deliberately not fixed for now | A risk acceptance, once an approver approves it (**⋯ › Submit risk acceptance…**) |
| **Duplicate** | The same issue as another finding (the original) | Deduplication; **⋯ › Mark as duplicate of…** |
| **Inactive** | Not open, without a closing decision | **Bulk actions › Change status… › Inactive**, a playbook |

**Open (actionable)** findings are the open ones that are not fixed, false positive, out of scope, risk accepted or a
duplicate. Findings in review are open too. Open findings are what **Findings › Open**, My tasks, the SLA clock and
most counts on Home and Statistics are about. **Closed** means Fixed, False positive or Out of scope.

## Who may change a status

Status changes need the permission "Change finding status (close, reopen, false positive, out of scope, remove risk
acceptance, confirm, duplicates, reviews)". The Analyst, Maintainer and Owner roles have it on the
organizations and assets where they are granted. Editing a finding's fields needs "edit" on findings. Buttons and menu
entries you may not use are not shown.

## Change the status of one finding

1. Open the finding.
2. Click **Close**, or open the **⋯** (More actions) menu and choose the action.
3. Where a dialog opens, type a **Note** that explains the decision and click **Confirm**. A note is required for
   **Close**, **False positive** and **Out of scope**; it is kept in the finding's **Notes**.

*(New in 1.1.19)* When your administrator has marked a comment type **Mandatory**, add a note of that type under the
finding's **Notes** before you close it, mark it a false positive or put it out of scope. Otherwise the action is
refused, for example with "Add a Remediation note before closing this finding." The same holds for **Clear review**
with a closing **Resulting status** and for **Bulk actions**. Uploads, connectors and playbooks are not held back
([Introduction to Findings](01-introduction.md#the-parts-of-a-finding-page)).

| Action | Where | Result |
|---|---|---|
| **Close** | Header, open findings | **Fixed** |
| **Reopen** | Header, closed findings | **Open** (see [Reopening](#reopening)) |
| **Mark confirmed** / **Mark not confirmed** | ⋯ menu | Adds or removes the **Confirmed** badge |
| **False positive** | ⋯ menu | **False positive**; the **Confirmed** badge is removed |
| **Out of scope** | ⋯ menu | **Out of scope** |
| **Submit risk acceptance…** | ⋯ menu, open findings | Opens a risk acceptance for this finding; **Risk accepted** once an approver approves it |
| **Unaccept risk** | ⋯ menu, risk-accepted findings | Takes it out of its risk acceptance: **Open** again |
| **Mark as duplicate of…** | ⋯ menu | **Duplicate** of the **Original finding ID** you enter |

Duplicates and false positives cannot be confirmed. Closing a finding, or marking it false positive, takes it out of
any risk acceptance. Closing it, or marking it false positive or out of scope, also marks its open locations
accordingly and, when the issue tracker mapping says so, closes its ticket
([Issue trackers](../connectors/03-issue-trackers.md)). Once its risk is accepted, a finding loses its assignee.

The ⋯ menu also offers **Request review** (or **Clear review**), **Push to issue tracker**, **Copy finding** and
**Delete**. Prefer closing to deleting: a closed finding keeps its history. *(Changed in 1.1.30)* Deleting a finding,
here or with **Bulk actions › Delete…**, also removes from its asset the locations that no other finding of the asset
reports. Locations from the asset inventory (bulk changes) and locations added to the asset by hand stay.

## Request a review

To get a second opinion before you decide:

1. Choose **⋯ › Request review**.
2. Pick the **Reviewers** (at most 100; they must be able to see the finding) and write a **Note**.
3. Click **Request review**. The finding becomes **In review**, loses its **Confirmed** badge, and the reviewers get an
   alert. They find it on **My tasks** under **Reviews**.

The reviewer then chooses **⋯ › Clear review**, picks the **Resulting status** (**Keep open**, **Confirmed**, **False
positive**, **Out of scope** or **Fixed**), adds a **Note** and clicks **Clear review**.

## Bulk actions

1. In any findings list, tick the findings. The box in the header row selects the whole page. One bulk action handles
   at most 5,000 findings. *(Since 1.1.21)* The boxes are shown only when your roles let you edit or delete findings,
   and **Bulk actions** offers only the actions you may use.
2. Click **Bulk actions** and choose **Change status…**.
3. Choose the **Status**: **Fixed (close)**, **False positive**, **Out of scope**, **Confirmed**, **Not confirmed**,
   **Open (reopen)**, **Inactive** or **Fix in review**. Add a **Note**; it is recorded on each finding when closing.
4. Click **Apply**.

If some findings could not be changed, a dialog "N findings were skipped" lists them with the reason, for example that
you may not make this change on that finding's asset. The other findings were changed. *(Since 1.1.19)* Other reasons
are, for example, a missing mandatory note, reviewers who cannot see the finding, or an issue tracker that refused the
finding. When no finding was changed, the dialog says "No selected finding was changed." It stays open after the
selection is cleared, until you click **Close**.

The same menu offers **Bulk edit (severity, category, EOL)…**, **Tags…**, **Assign…**, **Request review…**,
**Unaccept risk**, **Submit risk acceptance…**, **Push to issue tracker** and **Delete…**. **Fix in review** (called
Under defect review until 1.1.28) marks findings for a review of their fix without changing the status they show.
*(Changed in 2.0.0)* Bulk actions no longer accept risk: **Accept risk (quick)** is gone, and **Submit risk
acceptance…** submits the selected findings of one asset for approval
([Risk acceptances](04-risk-acceptances.md#where-to-submit)). The API's bulk edit refuses `"risk_accept": "accept"`
and the status `risk_accepted`.

### Bulk edit (severity, category, EOL)

**Bulk edit (severity, category, EOL)…** was called **Edit severity / plan…** before 1.1.24. It opens **Bulk edit**,
where each field left on **Unchanged** stays as it is:

* **Severity**;
* **Category**, or **Automatic** to work it out again ([Categories](01-introduction.md#categories));
* *(new in 1.1.24)* **End of life (EOS/EOL)**: **Yes**, **No** or **Automatic**. "Yes or No stays on later uploads;
  Automatic works it out again.";
* **Planned fix date** and **Planned fix version**.

*(Since 1.1.19)* **Apply** stays disabled until you choose at least one change ("Choose at least one change.").

### Assign: assignee and owner team

*(New in 1.1.24)* **Assign…** opens **Assign findings**. It sets the assignee, the owner team, or both:

* **Assignee**: **Unchanged**, **Assign to…** a person, or **Unassign**;
* **Owner team**: **Unchanged**, **Set team…**, or **Remove team**.

![The Assign findings dialog: Assignee Unchanged, Owner team Set team… with Platform Engineering, and the note that
closed findings are skipped, and so are findings the person or team may not see](../images/findings-assign-owner-team.png)

"Closed findings are skipped, and so are findings the person or team may not see. An owner set here is set by hand.
Routing does not change an owner set by hand, but that owner is removed when it can no longer see the vulnerability."
The dialog "N findings were skipped" gives each reason: "closed findings cannot be assigned", "the assignee has no
access to this finding", "closed findings cannot be given an owner team" or "the team Database team has no access to
this finding". To give a team access, add it as a member of the asset or its organization
([Owners and members](../assets/04-owners-and-members.md#give-access-a-role-on-many-assets-at-once)).

An owner set with **Assign…** counts as set by hand: routing by category never changes it
([Vulnerability routing](../administration/10-vulnerability-routing.md#an-owner-set-by-hand-is-never-changed)).

## Reopening

**Reopen** in the header of a closed finding makes it **Open** again: the **Fixed on** date is cleared and a false
positive or out-of-scope decision is undone.

* **Risk-accepted findings.** Yaqiz asks you to confirm, because reopening takes the finding out of its risk
  acceptance.
* **Duplicates** cannot be reopened. Use **Reset duplicate status** first
  ([Duplicates and deduplication](03-duplicates.md)).
* **The SLA clock.** When the asset's SLA configuration has **Restart on reactivation**, the clock starts again on the
  day the finding is reopened. Otherwise the original due date stays, so a reopened finding can be overdue at once.
* **Scan updates.** **Update scan** reopens a Fixed finding that the new report lists again (**Reopened**), unless the
  update used **Do not reopen**. It never changes false positives, out-of-scope, risk-accepted or duplicate findings,
  so your decisions survive. See [Updating a scan](../import/05-reimport.md).
* **End-of-life findings** *(new in 1.1.13)*. The "Unsupported operating system" finding of a server closes by itself
  when the server's operating system is upgraded or cleared, with a note that starts "Closed by the Yaqiz end-of-life
  check", and opens again if the server becomes end of life again. A risk-accepted, false positive or out-of-scope
  end-of-life finding is never changed.

Every change is listed under **History › Status changes**, with who made it and its source: `manual`, `import`,
`reimport`, `bulk`, `rule`, `risk_acceptance` or, for the end-of-life finding, `end_of_life`.

## Related

* [Introduction to Findings](01-introduction.md)
* [Risk acceptances](04-risk-acceptances.md)
* [Duplicates and deduplication](03-duplicates.md)
* [Playbooks](../automation/01-triage-rules.md): change statuses automatically with **Set Status**
* [SLAs and prioritization](../administration/03-slas-and-prioritization.md)
