# Controls

[Documentation](../README.md) › [Triage Findings](README.md)

*(New in 2.2.2)* A control is a protective measure of an asset, for example a web application firewall in front of a web
shop. It does not fix a vulnerability, but it blocks an attack on it or makes the attack harder. When somebody adds a
control to a finding and another person approves it, the finding stays open with a lower risk until an end date. *(New
in 2.2.3)* Your administrator can ask for more than one person: first the owner of the finding, then for example AppSec
(the application security team) and the VAPT lead (who leads vulnerability assessment and penetration testing). This
page explains what a control changes, how to ask for one, who decides, how to approve, extend, end and switch it off,
the rules with small examples, why a control sometimes has no effect, and what it does not change. The calls for scripts
are at the end. To decide that a finding is not fixed for now, see [Accepted risks](04-risk-acceptances.md). How Yaqiz
works out the risk is described in [SLAs and prioritization](../administration/03-slas-and-prioritization.md).

## What a control does

An example. The asset **Payment Gateway** is reachable from the internet, customers use it, and it is mission critical.
A scan finds Log4Shell (CVE-2021-44228) on it, and the finding is **Urgent**. But there is a web application firewall in
front of the asset, and one of its rules blocks this attack. With the control, Yaqiz shows the risk that is left:

| The control | Risk score | Risk |
|---|---|---|
| None | 88.6 | **Urgent** |
| **Makes the attack harder** | 57.8 | **Needs action** |
| **Blocks the attack** | 27.0 | **Medium** |

The finding stays **Open** in all three cases, because the vulnerability is still there.

A risk score says how bad an attack would be and how easy it is. A control changes only how easy it is:

| Part of the score | Makes the attack harder | Blocks the attack |
|---|---|---|
| Exploitation: EPSS, known exploited (CISA KEV), exploit maturity | Counts half | Does not count |
| Exposure: internet accessible, used by customers, the number of locations, reachable code | Counts half | Does not count |
| Severity, business criticality, records held, revenue | Does not change | Does not change |
| "A known exploited finding is at least **Needs action**" (**Actively exploited floor** of the risk model) | Still holds | Does not hold |

### Control or accepted risk?

| | Control | Accepted risk |
|---|---|---|
| Use it when | Something stops or slows the attack until you fix the finding | You decide not to fix the finding for now |
| The finding | Stays **Open**, with a lower risk | Becomes **Risk accepted** and leaves the open lists |
| The SLA date | Does not change, and the alerts still come | Does not count while the risk is accepted |
| The end date | Required, at most 180 days ahead | Optional |
| What it covers | The vulnerability on the asset, in later scans too, or only the findings you chose | Only the findings you ticked |
| Approval | By another person, or in several steps *(new in 2.2.3)* | By another person |

A risk acceptance with the decision **Reduce** also takes its findings out of the open lists. To keep them open with a
lower risk, use a control. A control also works on an asset that does not allow risk acceptance.

### Types, effects and states

* **Type**: **Web application firewall (WAF)**, **IPS or virtual patch**, **Endpoint protection (EDR)**, **Network
  segmentation**, **Restricted access (VPN, MFA)**, **Hardened configuration** or **Other**. The type is for your
  information; it does not change the score.
* **Effect**: **Blocks the attack** or **Makes the attack harder**.
* **State** of a request:

| State | What it means |
|---|---|
| **Pending approval** | Somebody asked for it, and it still needs an approval. The risk does not change. When it is approved in steps, the lists say what it waits for, for example "waits for VAPT lead" *(new in 2.2.3)* |
| **Active** | Approved. It lowers the risk through its last day |
| **Switched off** | Approved, but the control is switched off, so it does not count |
| **Rejected** | An approver refused it, or the owner of the finding *(new in 2.2.3)* |
| **Expired** | Its last day has passed |
| **Revoked** | Somebody ended or withdrew it, or a later approval replaced it |

## Ask for a control

1. Open the finding and choose **⋯ › Add control…**. The dialog says what it is about, for example "Add control:
   CVE-2021-44228 on Payment Gateway".

   ![The top of a finding page: the menu of the ⋯ button, to the right of Close and Edit, is open, with the entry Add
   control… below Submit risk acceptance…](../images/controls-add-menu.png)
2. Under **Control**, choose a control of the asset, or **New control…** and enter its name and its **Type**. When the
   asset has no control yet, the dialog asks for the name and the type at once.
3. Under **Applies to**, choose what the control covers:
   * **This CVE on this asset, later scans too**: every finding of the asset with this vulnerability, now and in later
     scans. When it covers more than you see, the dialog says so, for example "Also covers 2 other open findings of this
     asset."
   * **Only this finding**: nothing else. This is the only choice for a finding without a CVE or another vulnerability
     ID, because a later scan could not be recognized.
4. When the finding has several vulnerabilities, tick those the control acts against under **Which vulnerabilities does
   it act against?**. At first, all are ticked. A finding keeps its risk until all its vulnerabilities are covered.
5. Under **What does it do to this attack?**, choose **Blocks the attack** or **Makes the attack harder**.
6. Under **Proof**, write how you know that it works against this attack, for example: "The WAF rule is in blocking
   mode, and a test request was refused on 20 December." With **Add file** you can add a log or a screenshot (the file
   types and the size are those of [finding attachments](01-introduction.md#the-parts-of-a-finding-page)).
7. Check **Valid until**. 90 days are suggested, and 180 days are the maximum.
8. The dialog does not show who decides *(changed in 2.2.6)*, and you do not choose anybody: the request goes by itself
   to the people who confirm and approve it. Only when nobody can decide about it, a message above the buttons says so,
   and what you can do about it.
9. The bottom of the dialog shows the risk after the approval: "Risk after approval: **Urgent** (88.6) becomes
   **Medium** (27.0)". Click **Ask for approval**.

   ![The dialog Add control: CVE-2021-44228 on Payment Gateway, filled in: the control WAF in front of Payment Gateway
   with its type, what it applies to, Blocks the attack, the proof and the last day, and at the bottom Risk after
   approval: Urgent (88.6) becomes Medium (27.0)](../images/controls-dialog.png)

The request is now **Pending approval**, and the risk stays as it is until it is approved. The people who can decide
about it find it under **My tasks**. The page of the request shows who they are, and who has decided already.

**For several findings of one asset:**

* On a findings list, tick the findings and choose **Bulk actions › Add control…**: up to 500 at once. Findings of other
  assets, and findings that are not open, are left out, and the dialog says so. After **Select all … matching** it is
  not offered: tick the findings.
* On the asset page, open the tab **Controls**. In the **⋯** menu of a control, choose **Use against findings…**, tick
  the findings and click **Continue**.

**While the request waits**, only you can change it. On its page, **Edit** changes the effect, the proof and the end
date, **Add file** adds a file, and **Withdraw** takes the request back. An approver who opened the request before a
change has to look at it again before they can approve it. This is also the case when a file was deleted, the control
got another name, or somebody gave a further finding the same vulnerability, by editing its **Vulnerability IDs** or by
merging findings. A finding that a new scan adds is no such change: the approval covers it too. When the request is
approved in steps, such a change can make it start again ([below](#when-the-request-changes)).

You can also add a control before there is a finding for it: **Add control** on the tab **Controls** of the asset. Such
a control lowers no risk by itself. It is there to be chosen later.

![The tab Controls of the asset Payment Gateway: the button Add control, the control WAF in front of Payment Gateway
with its switch in the column Switched on, and below it the list What they act against: CVE-2021-44228, Blocks the
attack, Active, until Mar 26, 2027](../images/controls-asset-tab.png)

## Approve or reject a request

1. Open the request. **Workspace › My tasks** has it at the top, under **Waiting for your decision** *(new in 2.2.3)*,
   as **Approval requested** with the button **Decide on control**. **Respond › Accepted risks**, tab **Controls**,
   lists it too. People who chose the event **Accepted risk requested** get the alert "Control requested: …".
2. Read the **Proof** and open its files. **Findings it would cover** shows the risk of each open finding without and
   with the control. **Other decisions** lists what else was decided about the same vulnerabilities, rejections included.
3. Click **Approve**, or click **Reject** and give a **Reason**, which the person who asked sees.

   ![The page of a request that waits for approval, as an approver sees it: the buttons Approve and Reject, the Proof,
   the Details, and under Findings it would cover the risk Urgent (88.6) without the control and Medium (27.0)
   with it](../images/controls-request.png)

After **Approve**, the risk of the findings changes at once. Each finding gets a note, for example "A control blocks the
attack on this finding now. The risk goes from Urgent to Medium." The person who asked gets an alert, also after
**Reject**.

* You need the permission **Approve or reject accepted risks and controls** on the asset. The Maintainer and Owner roles
  have it.
* While **Block self-approval** is on (**Settings › System settings**, section **Accepted risks**, on by default),
  nobody can approve what they asked for, superusers included.
* After the approval, nothing about it can be changed. To extend or change it, ask again ([below](#extend)).
* A request whose control is switched off, or whose end date has passed, cannot be approved. Switch the control on
  first, on the tab **Controls** of the asset.
* When your administrator has set up steps, one approval is not enough: see the next section.

## Approval in steps *(new in 2.2.3)*

A superuser can say who decides about controls, under **Settings › System settings**, section **Accepted risks** ([Who
approves controls](../administration/07-system-settings.md#who-approves-controls-new-in-223)). A request then goes this
way:

1. **The owner of the finding confirms it.** The owner is the person the finding is assigned to, or a member of its owner
   team. They know the asset and can say whether the control is really there. They click **Confirm**, or **Reject**.
2. **The approvers approve it**: one person of each, for example one of **AppSec** and the **VAPT lead**. They can do it
   in any order.
3. **The risk changes** with the last approval.

Your administrator can also ask for only one of the two: the confirmation by the owner, or the approvers.

![The page of a request that waits for the last approval, as an administrator sees it: the button Approve instead of VAPT
lead, and the card Approval: the owner of the finding confirmed it, AppSec approved it, and one person of VAPT lead still has to
approve it](../images/controls-steps.png)

Everybody sees on the page of the request, in the card **Approval**, who has confirmed and approved it and when, and who
is asked now. When the owner has to confirm it, the list of the findings shows who owns each of them. The people who are
asked have the request under **My tasks**, and they get an alert in the bell: "Confirm control: …" or "Approve control: …".
When you would expect a button and there is none, the yellow line at the top says why. Nobody is asked while the control is
switched off or covers no open finding.

### Who can decide

| Person | What they can do |
|---|---|
| The person who asked | Nothing: they cannot confirm, approve or reject it, not even as an administrator. They can change or withdraw the request |
| An owner of the finding | Confirms, or rejects. When the control covers findings of several owners, each of them confirms it. A finding whose CVE you left out of the request does not count |
| An approver | Approves for their own part, once the owner has confirmed. Can reject at any time |
| Who added the control to the asset | Cannot approve it |
| An administrator (superuser) | Approves instead of one of the approvers, or of all of them at once. The page shows it. Confirms instead of the owner only when no owner can do it, or when none has done it for three days |

* **An owner who asks** has confirmed the control by asking: a member of the owner team or, when no team owns the finding,
  the person it is assigned to.
* **You cannot take a finding to confirm a control.** When you made yourself, or your team, the owner of a finding, by
  hand or with a category that takes it from another owner to you, or when you took its owner team away, your own
  request does not count as the confirmation. Yaqiz is careful here: when no team owns the finding, and you wrote it
  yourself, or gave it a category that belongs to another owner, before somebody assigned it to you, somebody else has
  to confirm it, too. Somebody who takes the finding after the request cannot confirm it either: another owner does, or
  an administrator.
* **One person approves only once.** Somebody who belongs to two approvers, for example to AppSec and to the VAPT lead,
  approves for one of them, and somebody else approves for the other. An owner who has confirmed the control can still
  approve it when they are an approver too.
* **The right to approve** on the asset is still needed, for example with the role Maintainer.
* **Two accounts with the same e-mail address** count as one person.
* **A service user** can neither ask for a control nor decide about one, because nobody could tell who uses its token.

<a name="when-the-request-changes"></a>

### When the request changes

What people confirmed or approved counts only as long as the request says the same. It has to be confirmed and approved
again when

* the person who asked changes the effect or the proof, chooses a later end date or deletes a file;
* the control gets another name or type;
* another finding comes under the request, by an edit of its **Vulnerability IDs** or by a merge.

A further file or an earlier end date changes nothing. The people who have to decide again get an alert. Before you change
a request or delete a file, the dialog says who has decided already.

The confirmation always goes by the findings that the request covers now, and by their owners. When a covered finding
gets another owner, or a closed one is opened again, its owner is asked, too. When the person who asked gives another
finding to an owner who has confirmed already, that owner is asked again. When the finding of an owner is closed, the
request does not wait for this owner any more. When an administrator has confirmed instead of the owner, this counts for
the findings that the request covered at that time, also when one of them gets another owner later.

## Where you see it

| Where | What you see |
|---|---|
| The finding page | The badge **Control in place**. Under **Risk**, for example "Urgent without the control". The card **Controls**, once somebody has asked for one: what each control does, until when, who approved it, and the risk without and with it. A control that has ended stays on the card for 30 days |
| The findings lists | A small green shield next to the risk: point at it to read the risk without the control. The filter **Control in place** ([Filters](06-filters-and-views.md#controls-new-in-222)) |
| **Respond › Accepted risks**, tab **Controls** | All requests and approvals, with **Covers**, **Effect**, **State**, **Until**, **Asked for by** and **Approved by**. **Rejected** and **Revoked** ones are listed when you choose them under **State** |
| The page of a request | Click a control in one of these lists. The proof with its files, the findings it covers, who asked and who approved, what else was decided, and the buttons to approve, extend and end it |
| The asset page, tab **Controls** | The controls of the asset with the switch **Switched on**, and below **What they act against** |
| **Workspace › My tasks** | At the top the requests that wait for your decision, and from 30 days ahead the controls that end soon: those you asked for, and those you confirmed or approved when you may ask for them again |
| **Workspace › Home** | **Reduced with controls** counts the open findings with a control in place and opens them |

![A finding after the approval: the badge Control in place, the card Controls with what the control does, its proof, its
last day and who approved it, and in the Details the risk Medium with the line Urgent without the
control](../images/controls-finding.png)

People who may not see accepted risks see the lower risk and that a control is in place. They do not see its name or its
proof.

## Extend, end and switch off

<a name="extend"></a>

**Extend.** Open the page of the control and click **Extend…**. The dialog holds the values of the earlier request:
check the proof, add the files again if you still need them, choose the new date and click **Ask for approval**. The
earlier approval counts until its last day. When the new request is approved, it replaces the earlier one; while it
waits, the page of the earlier one has a link to it instead of the button. After the end, the button is called **Ask
again…**; the card **Controls** of the finding has it too.

**The end date.** The last day still counts. After it, Yaqiz ends the control with its hourly check, and the risk goes
back up by itself. The findings get a note, and the people who chose the event **Accepted risk expiring/expired** get an
alert. The same event warns them some days before: 10 by default (**Notify before expiration**, section **Accepted
risks** of the system settings). **My tasks** lists it from 30 days ahead as **Control ends**, with the button **Extend
control**, until somebody has asked to extend it. A request that nobody approved before its end date ends too, and the person who asked gets an alert.

**End now.** When the control no longer acts against this attack, for example because the rule was removed, click **End
now** on its page and give a **Reason**. The control ends before its last day, and the risk goes back up at once.

**Switch off.** When the control itself does not work, for example while the firewall is in maintenance, choose **Switch
control off…** in the **⋯** menu on its page or in the list under **Respond › Accepted risks**, or use the switch
**Switched on** on the tab **Controls** of the asset. It stops everything the control was approved for, and all these
findings have their risk without it again.

**Switch on again.** **Switch control on** brings back the approvals whose last day has not passed. It lowers risks
again, so it needs a person who may approve and, while **Block self-approval** is on, who did not ask for one of these
approvals. *(New in 2.2.3)* When your administrator has named the approvers, it needs one of them, or an administrator.
With an approval in steps, whoever asked can never do it.

**Change or delete a control.** On the tab **Controls** of the asset, **⋯ › Edit…** changes the name, the type and the
description. When the control has approvals, another name or type needs a person who may approve and did not ask for
them. *(New in 2.2.3)* When your administrator has named the approvers, this person has to be one of them, or an
administrator. **⋯ › Delete** is there while nothing has been decided about the control. Requests that wait for approval
are deleted with it, and the people who asked get an alert. After a decision, its approvals stay as a record: switch it
off instead.

## The rules, with examples

### Which findings a control covers

* **Only its own asset.** A control of **Payment Gateway** covers no finding of another asset, also not of its child
  assets. Add it to each asset it protects.
* **All vulnerabilities of a finding must be covered.** A finding of a library has CVE-2021-44228 and CVE-2017-5638. A
  firewall that is approved for the first one alone changes nothing: an attack on the second one still works. When an
  IPS is approved for the second one, both are covered, and the weaker of the two effects counts.
* **Later scans are covered too**, unless you chose **Only this finding**. The next scan finds CVE-2021-44228 on another
  port of the asset: the new finding gets the lower risk from the start.
* **New vulnerabilities are not.** When a vulnerability comes into a covered finding later, for example because two
  findings are merged, nobody has approved a control for it. The risk goes back up until somebody does.
* **CVE and GHSA.** When a finding has one CVE and a GHSA ID, Yaqiz takes them as two names of the same vulnerability. A
  scanner that reports only the GHSA ID is covered as well. The request shows this ID as **also known as**. A finding
  with another CVE is not covered, even when it has the same GHSA ID.
* **Findings without an ID**, such as an SQL injection in your own code, are covered only when the request names them.

### Several controls

* **The strongest counts.** Endpoint protection makes the attack harder, and a firewall blocks it: the attack is
  blocked. When the firewall is switched off, the endpoint protection still counts.
* **The same control, approved twice** for the same vulnerability: the latest approval counts. An approval that covers
  everything an earlier one covers replaces it, and the earlier one is **Revoked** with the reason "Replaced by a later
  approval."

### When attackers start to use the vulnerability

A control that worked in a test may not stop an attack that is used today. When a covered vulnerability is added to the
list of known exploited vulnerabilities (CISA KEV), the control stays, but Yaqiz asks you to check it. The finding gets
the note "This vulnerability is known to be exploited now. Check that the control still stops the attack.", and the
people who asked for, confirmed and approved the control get the alert "Check control: …".

## Why a control has no effect

The card **Controls** of the finding and the page of the control say why:

| What you read | What it means | What to do |
|---|---|---|
| **Pending approval** | An approval is still missing | Open the request: it says who can decide now |
| "CVE-2017-5638 is not covered." | The finding has a vulnerability that no control covers | Ask for a control for this one too, when it really acts against it |
| "The control is switched off." | Somebody switched the control off | A person who may approve switches it on when it works again |
| "The risk of this finding is set by hand." | **Risk override** or **Priority override** is set under **Edit**. The playbook steps **Set Risk** and **Change Priority** set them too | Empty the field when the risk should be worked out again |
| "A later approval of this control counts." | The same control was approved again for this vulnerability, for example with the other effect | Nothing |
| "This finding stands for duplicates on other assets, which the control does not protect." | The finding is the original of a duplicate on another asset ([duplicate groups](03-duplicates.md#for-administrators)) | Nothing. While the finding also stands for the other asset, it keeps the risk without the control |
| **Expired**, **Revoked** or **Rejected** | It has ended, or it was never approved | **Ask again…** when the control still works |

Two more cases:

* **The finding is closed.** A closed finding keeps the risk it was closed with. When it is reopened, the controls that
  act on that day count.
* **The level stays the same.** The score goes down, but not always to the next level. The note then says, for example,
  "The risk stays Medium."

## What a control does not change

* **The status.** The finding is open until it is fixed. Lists, statistics and reports count it as open.
* **The severity.**
* **The SLA date**, also when the SLA configuration goes by risk: the date follows the risk without the control. When
  the date passes, the finding is past its SLA date as before.
* **Closed findings.**
* **The grade of the asset and the Posture Score.** Neither of them uses the risk of a finding.

**What follows the lower risk:** the order of **Fix first** and of the other lists, the filter **Risk**, and every
number and chart by risk on Home, Statistics, dashboards and reports. **Needs attention** leaves out a finding when its
attack is blocked and its risk is Medium or Low. A control that only makes the attack harder keeps it there.

**Reports, tickets and exports say why the risk is lower.** Reports and new tickets write "Medium (Urgent without the
control)", and the **Export** of findings has the columns `control_effect` and `risk_without_control`.

**Notes say when it changes.** Whenever a control starts or stops to count on a finding, a note on the finding says why
and how the risk changes: after an approval or an end, and also when somebody edits the vulnerability IDs, merges
findings, sets the risk by hand or opens the finding again. With **Push finding notes as comments**, its ticket gets
these notes too ([Issue trackers](../connectors/03-issue-trackers.md)). A note never names the control.

**Retests.** A test that the control stopped does not show that the finding is fixed. Test without the control before
you record **Pass**; the dialog reminds you ([Retest a fix](02-statuses.md#retest-a-fix)).

**Playbooks.** The steps **Change Priority** and **Set Risk** start from the values without the control. What they set
counts as set by hand, so the control has no effect on this finding any more
([Playbooks](../automation/01-triage-rules.md#playbooks-and-controls-new-in-222)).

## Who may do what

Controls use the permissions of accepted risks, so no role has to change after the upgrade:

| Action | Permission | Built-in roles that have it |
|---|---|---|
| See controls, their proof and who approved them | **Accepted risks**, view (`risk_acceptance.view`) | All |
| Add a control to an asset | **Accepted risks**, add (`risk_acceptance.add`) | Analyst, Maintainer, Owner |
| Ask for the approval of a control | **Accepted risks**, add, and **Findings**, edit (`finding.edit`) | Analyst, Maintainer, Owner |
| Confirm a request as the owner of the finding *(new in 2.2.3)* | **Accepted risks**, view, and to be an owner of a finding it covers | All |
| Approve or reject a request | **Approve or reject accepted risks and controls** (`risk_acceptance.approve`), and to be one of the approvers when your administrator has named them *(new in 2.2.3)* | Maintainer, Owner |
| End now, switch off, edit | **Accepted risks**, edit (`risk_acceptance.edit`) | Analyst, Maintainer, Owner |
| Switch on a control that has approvals, or give it another name or type | As for an approval, and not the person who asked for one of them | Maintainer, Owner |
| Delete a control | **Accepted risks**, delete (`risk_acceptance.delete`) | Maintainer, Owner |

The **Vulnerability IDs** of a finding decide which control covers it. An edit that brings a finding under an approved
control lowers its risk, so it needs a person who may approve and did not ask for this control. *(New in 2.2.3)* When
your administrator has named the approvers, this person has to be one of them, or an administrator. The same is true
when findings are merged, and the control did not cover all of them before. The audit log records these changes, the
controls and every decision about them ([Audit log](../administration/06-system-status-and-audit.md#audit-log)).

## From a script

The examples use a token in the variable `YAQIZ_API_TOKEN` ([API tokens](../automation/03-api-tokens.md)). The body
names the findings by their ids. The calls to extend, end and switch off, and the files, are in [API
queries](../support/03-api-queries.md#controls-new-in-222).

**Look first** (changes nothing): what a control would do to finding 57.

```bash
curl -s -X POST -H "Authorization: Token $YAQIZ_API_TOKEN" -H "Content-Type: application/json" \
  -d '{"findings": [57]}' "https://yaqiz.example.com/api/v3/control-uses/preview/"
```

**Ask for approval.** `new_control` adds the control to the asset; for one that the asset has already, send its id as
`control` instead. `effect` is `blocks` or `reduces` (**Makes the attack harder**).

```bash
curl -s -X POST -H "Authorization: Token $YAQIZ_API_TOKEN" -H "Content-Type: application/json" \
  -d '{"findings": [57], "new_control": {"name": "WAF in front of Payment Gateway", "control_type": "waf"},
       "effect": "blocks", "valid_until": "2027-03-25",
       "proof": "The WAF rule is in blocking mode, and a test request was refused on 20 December."}' \
  "https://yaqiz.example.com/api/v3/control-uses/"
```

The answer (201) has the `id` of the request, its `workflow_state` `pending`, and for each finding the risk without and
with the control:

```json
{"id": 3, "workflow_state": "pending", "covers": "CVE-2021-44228", "effect": "blocks", "valid_until": "2027-03-25",
 "updated": "2026-12-25T09:15:10.369537Z", "findings_count": 1,
 "findings": [{"id": 57, "risk_without": {"risk": "urgent", "risk_score": 88.6},
               "risk_with": {"risk": "medium", "risk_score": 27.01}, "no_effect_because": ""}]}
```

**Approve it**, with the token of another person who may approve. `updated` is optional: when the request changed after
this time, the approval is refused.

```bash
curl -s -X POST -H "Authorization: Token $APPROVER_API_TOKEN" -H "Content-Type: application/json" \
  -d '{"updated": "2026-12-25T09:15:10.369537Z"}' "https://yaqiz.example.com/api/v3/control-uses/3/approve/"
```

`workflow_state` is now `active`. An approver who asked for the control gets `400` instead: "You cannot approve a control
you asked for." An account that may not approve, for example an Analyst, gets `403`.
To refuse the request, send `{"reason": "…"}` to `/control-uses/3/reject/`.

**In steps** *(new in 2.2.3)*. While other approvals are missing, `workflow_state` stays `pending`, `stage` says what is
next (`confirm` or `approve`), and `waits_for` names the steps that are next, for example `AppSec`. An owner of the
finding confirms the request with `POST /control-uses/3/confirm/`. For an approval, `approve_as` in the answer of
`GET /control-uses/3/` lists the steps that the owner of the token can take. Send one of them as `step`. An administrator
can send `all`, to approve instead of all approvers:

```bash
curl -s -X POST -H "Authorization: Token $APPROVER_API_TOKEN" -H "Content-Type: application/json" \
  -d '{"step": "all"}' "https://yaqiz.example.com/api/v3/control-uses/3/approve/"
```

A service user cannot ask for a control, confirm or approve it while the system settings say who decides.

## Related

* [Accepted risks](04-risk-acceptances.md)
* [Introduction to Findings](01-introduction.md)
* [SLAs and prioritization](../administration/03-slas-and-prioritization.md): how the risk score is worked out
* [Filters and saved views](06-filters-and-views.md)
* [Notifications](../connectors/04-notifications.md): the alerts about controls
* [API queries](../support/03-api-queries.md#controls-new-in-222): every call for controls
