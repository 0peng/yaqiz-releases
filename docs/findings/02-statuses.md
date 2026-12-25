# Finding statuses and triage

[Documentation](../README.md) › [Triage Findings](README.md)

Triage means deciding what each finding needs: a fix, a second opinion, or a decision that it is not a real or not a
relevant risk. This page explains each status a finding can have, how to set it on one finding or on many at once, how
to have a fix retested *(new in 2.1.0)*, and how findings are reopened. To accept a risk, with an owner, an expiry date
and an approver, see [Accepted risks](04-risk-acceptances.md). A control *(new in 2.2.2)* is not a status: the finding
stays **Open** with a lower risk ([Controls](09-controls.md)). For the **Duplicate** status, see
[Duplicates and deduplication](03-duplicates.md). To list findings by status, see
[Filters and saved views](06-filters-and-views.md).

## The statuses

A finding shows one status at a time. **Confirmed** is not a status but a badge next to it: someone confirmed that the
finding is real.

| Status | What it means | How it is set |
|---|---|---|
| **Open** | Someone needs to act on it | A new finding from an upload; **Reopen** |
| **In review** | Open, waiting for a reviewer's opinion | **⋯ › Request review** |
| **Fixed** | Fixed and closed | **Close**; a scan update that no longer lists it; a retest that passed *(new in 2.1.0)*; a report that says so |
| **False positive** | Not a real issue; closed | **⋯ › False positive**; a report that says so |
| **Out of scope** | Real, but not yours to fix; closed | **⋯ › Out of scope** |
| **Risk accepted** | Known risk, deliberately not fixed for now | A risk acceptance, once an approver approves it (**⋯ › Submit risk acceptance…**) |
| **Duplicate** | The same issue as another finding (the original) | Deduplication; **⋯ › Mark as duplicate of…** |
| **Inactive** | Not open, without a closing decision | **Bulk actions › Change status… › Inactive**; a playbook; a report that says so |

**Open (actionable)** findings are the open ones that are not fixed, false positive, out of scope, risk accepted or a
duplicate. Findings in review are open too. Open findings are what **Findings › Open** and **Fix first**, My tasks, the
SLA clock and most counts on Home and Statistics are about. **Closed** means Fixed, False positive or Out of scope.

*(Changed in 2.1.0)* A report can carry the status of its findings, for example in
[the Status column](../import/03-spreadsheets-and-word.md#the-status-column-new-in-210) of a spreadsheet. **Update
scan** now gives an open finding the status its report states: fixed, false positive or inactive
([Reopening](#reopening)).

## Who may change a status

Status changes need the permission "Change finding status (close, reopen, false positive, out of scope, remove risk
acceptance, confirm, duplicates, reviews)". The Analyst, Maintainer and Owner roles have it on the
organizations and assets where they are granted. *(New in 2.1.0)* Retests need the same permission. Editing a finding's
fields needs "edit" on findings. Buttons and menu entries you may not use are not shown.

## Change the status of one finding

1. Open the finding.
2. Click **Close**, or open the **⋯** (More actions) menu and choose the action.
3. Where a dialog opens, type a **Note** that explains the decision and click **Confirm**. A note is required for
   **Close**, **False positive** and **Out of scope**; it is kept in the finding's **Notes**.

*(New in 1.1.19)* When your administrator has marked a comment type **Mandatory**, add a note of that type under the
finding's **Notes** before you close it, mark it a false positive or put it out of scope. Otherwise the action is
refused, for example with "Add a Remediation note before closing this finding." The same holds for **Clear review**
with a closing **Resulting status**, for a retest that passed *(new in 2.1.0)* and for **Bulk actions**. Uploads,
connectors and playbooks are not held back
([Introduction to Findings](01-introduction.md#the-parts-of-a-finding-page)).

| Action | Where | Result |
|---|---|---|
| **Close** | Header, open findings | **Fixed** |
| **Reopen** | Header, closed findings | **Open** (see [Reopening](#reopening)) |
| **Mark confirmed** / **Mark not confirmed** | ⋯ menu | Adds or removes the **Confirmed** badge |
| **False positive** | ⋯ menu | **False positive**; the **Confirmed** badge is removed |
| **Out of scope** | ⋯ menu | **Out of scope** |
| **Submit risk acceptance…** | ⋯ menu, open findings | Opens a risk acceptance for this finding; **Risk accepted** once an approver approves it |
| **Add control…** *(new in 2.2.2)* | ⋯ menu, open findings | Stays **Open**. Its risk goes down once an approver approves the control ([Controls](09-controls.md)) |
| **Unaccept risk** | ⋯ menu, risk-accepted findings | Takes it out of its risk acceptance: **Open** again |
| **Mark as duplicate of…** | ⋯ menu | **Duplicate** of the **Original finding ID** you enter |
| **Request retest** *(new in 2.1.0)* | ⋯ menu, open findings | Stays **Open**; a tester checks the fix ([Retest a fix](#retest-a-fix)) |
| **Record retest result** *(new in 2.1.0)* | ⋯ menu, while a retest is waiting | **Fixed** after a pass; stays **Open** after a fail |

Duplicates and false positives cannot be confirmed. Closing a finding, or marking it false positive, takes it out of
any risk acceptance. Closing it, or marking it false positive or out of scope, also marks its open locations
accordingly and, when the issue tracker mapping says so, closes its ticket
([Issue trackers](../connectors/03-issue-trackers.md)). *(Since 2.1.0)* Setting it **Inactive** marks its open locations
as fixed. Once its risk is accepted, a finding loses its assignee.

The ⋯ menu also offers **Request review** (or **Clear review**), **Push to issue tracker**, **Copy finding** and
**Delete**. Prefer closing to deleting: a closed finding keeps its history. *(Changed in 1.1.30)* Deleting a finding,
here or with **Bulk actions › Delete…**, also removes from its asset the locations that no other finding of the asset
reports. Locations from the asset inventory (bulk changes) and locations added to the asset by hand stay.

## Request a review

To get a second opinion before you decide:

1. Choose **⋯ › Request review**.
2. Pick the **Reviewers** (at most 100; they must be able to see the finding and, *since 2.0.3*, be people you may
   [look up](#assign-assignee-and-owner-team)) and write a **Note**.
3. Click **Request review**. The finding becomes **In review**, loses its **Confirmed** badge, and the reviewers get an
   alert. They find it on **My tasks** under **Reviews**.

The reviewer then chooses **⋯ › Clear review**, picks the **Resulting status** (**Keep open**, **Confirmed**, **False
positive**, **Out of scope** or **Fixed**), adds a **Note** and clicks **Clear review**.

## Retest a fix

*(New in 2.1.0)* When somebody says that a finding is fixed, a retest has another person check it before the finding is
closed, and the finding keeps who checked it, when, and with what result.

1. On the open finding, choose **⋯ › Request retest**.
2. Choose the **Tester** and, if you like, write a **Note**, for example what was changed and where. The tester must be
   able to see the finding and be somebody you may [look up](#assign-assignee-and-owner-team).
3. Click **Request retest**. The finding stays open and shows "Awaiting retest — assigned to bob (requested by alice)."
   The tester gets an alert with a link to it.
4. After the check, choose **⋯ › Record retest result** and pick the **Result**:
   * **Pass — the fix is confirmed, close the finding**: the finding becomes **Fixed**, as with **Close**. The **Note**
     is required, and so are the notes of **Mandatory** comment types
     ([Change the status of one finding](#change-the-status-of-one-finding)). *(New in 2.2.2)* When a control is in
     place, the dialog reminds you to test without it: a test that the control stopped does not show that the finding is
     fixed.
   * **Fail — the issue is still present**: the finding stays open and shows "Retest failed by bob — the issue is still
     present", followed by the **Note** if you wrote one.
5. Click **Record result**.

**⋯ › Cancel retest** takes the request back and leaves the finding as it is. A finding has one retest at a time; after
a failed or cancelled one you can request the next.

* **Who may do it.** Requesting, recording and cancelling need the permission to change finding statuses
  ([Who may change a status](#who-may-change-a-status)). Choose a tester who has it, or record the result for them:
  somebody who may only see the finding cannot record it.
* **Open findings only.** A closed finding offers no retest. When a fixed finding turns out not to be fixed, click
  **Reopen**.
* **Many findings at once.** When the testers deliver a report that says which findings are fixed, load it with **Update
  scan** instead ([The Status column](../import/03-spreadsheets-and-word.md#the-status-column-new-in-210)).
* **The history.** The note of each step is kept in the finding's **Notes**, and a pass is listed under **History ›
  Status changes** with the source `retest`. The page itself shows only a retest that is waiting or that failed last;
  the API lists every one, with the tester, the dates and the result
  ([Retests](../support/03-api-queries.md#retests-changes-data-new-in-210)).
* **The alert.** It is the event **Retest requested**, and it always reaches the tester in the app. For an email as
  well, the tester ticks **Email** for it under **Settings › Notifications › My alerts**, in the group **Automation &
  reports** ([Notifications](../connectors/04-notifications.md)). **My tasks** does not list retests, and no filter
  finds them.

## Bulk actions

1. In any findings list, tick the findings. The box in the header row selects the whole page. One bulk action handles
   at most 5,000 ticked findings; *(new in 2.2.0)* **Select all … matching** takes up to 50,000
   ([below](#select-all-matching-findings)). *(Since 1.1.21)* The boxes are shown only when your roles let you edit or
   delete findings, and **Bulk actions** offers only the actions you may use.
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
**Unaccept risk**, **Submit risk acceptance…**, **Add control…** *(new in 2.2.2)*, **Push to issue tracker** and
**Delete…**. **Fix in review** (called Under defect review until 1.1.28) marks findings for a review of their fix
without changing the status they show. *(Changed in 2.0.0)* Bulk actions no longer accept risk: **Accept risk (quick)**
is gone, and **Submit risk acceptance…** submits the selected findings of one asset for approval
([Accepted risks](04-risk-acceptances.md#where-to-submit)). *(New in 2.2.2)* **Add control…** asks for the approval of a
control on the selected findings of one asset, at most 500 ([Controls](09-controls.md#ask-for-a-control)). The API's
bulk edit refuses `"risk_accept": "accept"` and the status `risk_accepted`.

### Select all matching findings

*(New in 2.2.0)* A bulk action can change everything your filters find, not only the page on the screen:

1. Set the filters, so that the list shows exactly the findings you want to change.
2. Tick the box in the header row. When the filters find more than the page shows, **Select all 175 matching** appears
   next to **Bulk actions**, with their number.
3. Click it: "25 selected" becomes "175 matching". Then choose from **Bulk actions** as usual.

The action changes the findings that match at that moment, up to 50,000. When there are more, split them with filters,
for example by severity. Findings you may not change are skipped and listed, as in every bulk action. Check the number
before **Delete…**, which cannot be undone.

* Changing a filter or ticking a box takes you back to the ticked findings.
* The list needs at least one filter. On **Findings › All** without one, the action is refused with "No findings
  selected."
* **Submit risk acceptance…** and **Add control…** *(new in 2.2.2)* are not offered, because each covers the findings of
  one asset: tick them.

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

*(Changed in 2.0.3)* You can choose only people and teams you may look up. Most users may look up the people and teams
of the organizations they have access to, the members of their own groups, and those who see every asset. Superusers,
user administrators, people who see every asset and people who may manage members can choose everyone. Anybody else is
refused like somebody who does not exist. This holds for the **Assignee** and **Owner team** here and under **Edit**,
for the **Assignee** of a new finding, and for reviewers and testers. An owner that a finding already has can stay.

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
  update used **Do not reopen**. *(Changed in 2.1.0)* An **Inactive** finding is reopened in the same way. When the
  report itself says that a finding is fixed, a false positive or inactive, an open finding is closed accordingly
  (**Closed**), and a closed one stays closed. An update never changes false positives, out-of-scope, risk-accepted or
  duplicate findings, so your decisions survive. **Preview changes** on the upload page shows what an update would close
  and reopen *(new in 2.1.0)*. See [Updating a scan](../import/05-reimport.md).
* **Controls** *(new in 2.2.2)*. A closed finding keeps the risk it was closed with. When it is reopened, the controls
  that act on that day count ([Controls](09-controls.md)).
* **End-of-life findings** *(new in 1.1.13)*. The "Unsupported operating system" finding of a server closes by itself
  when the server's operating system is upgraded or cleared, with a note that starts "Closed by the Yaqiz end-of-life
  check", and opens again if the server becomes end of life again. A risk-accepted, false positive or out-of-scope
  end-of-life finding is never changed.

Every change is listed under **History › Status changes**, with who made it and its source: `manual`, `import`,
`reimport`, `bulk`, `rule`, `risk_acceptance`, `retest` *(new in 2.1.0)* or, for the end-of-life finding, `end_of_life`.

## Related

* [Introduction to Findings](01-introduction.md)
* [Accepted risks](04-risk-acceptances.md)
* [Controls](09-controls.md)
* [Duplicates and deduplication](03-duplicates.md)
* [Playbooks](../automation/01-triage-rules.md): change statuses automatically with **Set Status**
* [SLAs and prioritization](../administration/03-slas-and-prioritization.md)
