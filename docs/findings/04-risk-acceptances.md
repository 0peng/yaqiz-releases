# Accepted risks

[Documentation](../README.md) › [Triage Findings](README.md)

Accepting a risk means deciding, on purpose, not to fix a finding for now. *(Changed in 2.0.0)* Yaqiz offers one way:
**Submit risk acceptance…**. A risk acceptance (an accepted risk) is a documented decision with an owner, an expiry
date and the findings it covers. An approver approves it, and only then are its findings risk accepted. This page
explains how to submit one, how approval and expiry work, and an example for servers covered by paid extended security
updates. For the other statuses, see [Finding statuses and triage](02-statuses.md). *(New in 2.2.2)* When something
blocks the attack, or makes it harder, until you fix the finding, use a control instead: the finding stays open with a
lower risk ([Control or accepted risk?](09-controls.md#control-or-accepted-risk)).

## Where to submit

| Where | The form starts with |
|---|---|
| **⋯ › Submit risk acceptance…** on an open finding | The finding and its asset |
| **Bulk actions › Submit risk acceptance…** on a findings list | The selected findings of one asset |
| **⋯ › Submit risk acceptance** on an asset's page, or **Submit risk acceptance** on its **Accepted risks** tab | The asset |
| **Submit risk acceptance** on **Respond › Accepted risks** | Nothing: you choose the asset |

A risk acceptance covers the open findings of one asset. From **Bulk actions**, the form takes the asset that most of
the selected findings belong to. Findings of other assets, and findings that are not open (fixed, risk accepted, false
positive or out of scope), are left out, and the form says so under **Asset**. Submit one risk acceptance per asset.
Tick the findings for it: after **Select all … matching** *(new in 2.2.0)*, **Bulk actions** does not offer it.

Submitting needs the permission to add accepted risks and the permission to edit findings; the Analyst, Maintainer and
Owner roles have both. *(Since 1.1.21)* Without them, **Submit risk acceptance…** is not shown. Findings you may not
edit are left out of the request. The asset must allow it: **Allow risk acceptance** in the **Risk & SLA** card of the
asset form, on by default. The asset's **Overview** shows **Accepting risks: With approval** or **Not allowed**; when
it is not allowed, the form says "Risk acceptance is turned off for this asset."

## Submit a risk acceptance

1. Choose **Submit risk acceptance…** in one of the places above. The **Submit risk acceptance** form opens.
2. Enter a **Name** and choose the **Asset**. A risk acceptance covers findings of one asset.
3. Choose the **Recommendation** (what the security team advises) and the **Decision** (what was decided): **Accept**,
   **Avoid**, **Reduce** (called Mitigate until 1.1.28), **Fix** or **Transfer**. Explain them under **Recommendation
   details** and **Decision details**: compensating controls, business justification, ticket references. With every
   decision, also with **Reduce**, the findings become risk accepted and leave the open lists. *(New in 2.2.2)* To keep
   them open with a lower risk, choose **Add control…** on the finding ([Controls](09-controls.md)).
4. Enter **Accepted by**: the name or role of the person who accepts the risk, for example `CISO`. You become the
   **Owner** of the risk acceptance, as its requester.
5. Check the **Expiration date**. It is proposed 90 days ahead; leave it empty for no expiry.
6. Choose what happens on expiry: **Reactivate findings on expiry** (on by default) and **Restart SLA on expiry**.
7. Under **Accepted findings**, tick the open findings of the asset that this decision covers (**Filter open
   findings** helps; at most 5,000). Click **Submit for approval**.

The risk acceptance is **Pending approval**. Its findings stay open until an approver approves it (see
[Approvals](#approvals)).

![Submit risk acceptance dialog with findings selected](../user-guide/images/04-risk-acceptance-new.png)

**Respond › Accepted risks** has two tabs *(new in 2.2.2)*: **Accepted risks**, described here, and **Controls**
([Controls](09-controls.md#where-you-see-it)). The first lists every risk acceptance with its **Asset**, **State**,
**Decision**, number of **Findings**, **Accepted by**, **Owner** and **Expires** date; **Recommendation** is a column
you can add. *(Changed in 2.0.2)* By default the list shows the live states — **Pending approval**, **Active** and
**Expired**; **Rejected** and **Revoked** requests are left out of the queue until you ask for them under **State**.
Filter by **State** (**Pending approval**, **Active**, **Rejected**, **Expired**, **Revoked**), **Expiring within N
days**, **Asset** or **Owner**.

## Approvals

*(Changed in 2.0.0)* Every risk acceptance goes to an approver. Until 1.1.30 this needed the **Risk Acceptance
Approvals** feature flag; it is no longer listed. A pending risk acceptance's page says "Awaiting approval", and its
findings are not risk accepted until it is approved.

1. People who subscribed to the **Accepted risk requested** notification are alerted, and the request appears on the
   **Workspace › My tasks** page of those who may approve it, tab **Accepted risks**, as **Approval requested**.
2. The approver opens the risk acceptance and reads the decision and the findings. *(Changed in 2.0.2)* They decide
   each finding on its own — **Accept** or **Reject** it — or use **Approve remaining** and **Reject remaining** in the
   header to decide everything still under review at once.

Approving needs the permission "Approve or reject accepted risks and controls" (the Maintainer and Owner roles have it). With
**Block self-approval** on (the default, under **Settings › System settings**, section **Accepted risks**), the
requester cannot approve their own request; accepting a finding is an approval, so this covers accepting findings too.
Since 1.1.14 this applies to superusers too, and *(since 2.2.2)* it holds for controls as well. The requester's page
offers no **Accept** and says "You requested it, so another approver approves it."; they can still **Reject** findings
if they may approve. If the request changes after the approver opened it, approving is refused until they review it
again.

### Decide findings one by one

*(New in 2.0.2.)* A risk acceptance groups several findings, and an approver decides each one:

* **Accept** a finding and it becomes **Risk accepted** straight away; the first acceptance records the approver. The
  request stays **Pending approval** while other findings are still to review.
* **Reject** a finding and it leaves the request and goes back to open, with an optional reason saved to the finding's
  history.
* **Approve remaining** and **Reject remaining** in the header decide everything still under review at once; rejecting
  in bulk behaves exactly like rejecting one by one.
* A short line tracks progress, for example *3 accepted · 2 to review*. The request resolves on its own once every
  finding has been decided: **Active** if any finding was accepted, **Rejected** if none were.

Accepting a finding removes its assignee, and it no longer counts as open or outside its SLA. A finding that was closed
in the meantime, or that is in another risk acceptance, is left as it is. The requester gets the **Accepted risk
approved** notification when the request becomes active.

Widening an approved risk acceptance also needs an approver, and not its requester while **Block self-approval** is
on: adding findings to it, a later expiration date or none, keeping its findings accepted on expiry (turning
**Reactivate findings on expiry** off), restarting their SLA on expiry, and reinstating it once it expired.

## Expiry

* **Before.** The **Accepted risk expiring/expired** notification goes out some days before the expiration date: 10
  by default (**Notify before expiration**, section **Accepted risks** of the system settings). **My tasks** lists it
  for its owner and its approver as **Accepted risk expiring** from 30 days ahead.
* **On the date.** The risk acceptance becomes **Expired**. With **Reactivate findings on expiry**, its findings are
  open again and their SLA clock resumes; with **Restart SLA on expiry**, the clock starts again from that day.
  Without **Reactivate findings on expiry**, the findings stay risk accepted.

On the risk acceptance page you can also:

* **Expire now**, with a **Reason**, to end it early. *(Since 1.1.19)* It is offered only on an **Active** risk
  acceptance; a pending one is approved or rejected;
* **Reinstate** an expired one with a **New expiration date** (an approver other than the requester). Left empty, the
  date follows **Default expiration** of the system settings (180 days by default). The findings that are still open
  are risk accepted again;
* **Edit** its texts, date and expiry options;
* **⋯ › Add findings…** (or **Add findings** above the findings table) to add more findings of the same asset, or remove
  one with its icon in the findings table (it becomes open again);
* **⋯ › Delete** it: its findings stop being risk accepted.

**Unaccept risk** on a finding's **⋯** menu, or in **Bulk actions**, takes it out of its risk acceptance: it is open
again. **Reopen** does the same.

## Quick acceptance

*(Removed in 2.0.0)* Until 1.1.30, **Accept risk (quick)** set a finding to **Risk accepted** without a risk
acceptance or an approval, and **Add to accepted risk…** added a finding to an existing risk acceptance. Both are gone,
and so is the asset option **Allow quick acceptance**; **Allow acceptance with approval** is now called **Allow risk
acceptance**.

* Findings accepted quickly in 1.x stay risk accepted after the upgrade. No risk acceptance lists them, and they never
  expire. To put one through approval, choose **⋯ › Unaccept risk** on it, then submit a risk acceptance for it.
* Risk acceptances that were pending stay pending, and approved ones stay approved.
* Scripts: `POST /api/v3/risk-acceptances/` submits a risk acceptance, which is created **Pending approval**.
  `POST findings/<id>/accept-risk/` answers `410 Gone`, and a bulk edit that accepts risk is refused.

## Example: extended security updates for an end-of-life server

*(New in 1.1.13.)* Yaqiz opens an "Unsupported operating system" finding for each server whose operating system is past
its end of support, for example "Unsupported operating system: Windows Server 2012 R2 (end of support 10 Oct 2023)".
When the Internal IT organization pays for extended security updates for srv01.example.com, record that decision:

1. Open the finding of srv01.example.com and choose **⋯ › Submit risk acceptance…**.
2. Name it `Extended security updates for srv01.example.com`.
3. Set **Decision** to **Reduce** and write in **Decision details** that the vendor still delivers security updates
   under a paid contract, with its reference.
4. Set the **Expiration date** to the day the extended updates end, keep **Reactivate findings on expiry** on, and
   click **Submit for approval**. An approver approves it.

While the acceptance is active, the end-of-life check leaves the finding as it is. When the acceptance expires, the
finding is open again, and the server counts as end of life until it is upgraded. A risk acceptance covers the
findings of one asset, so submit one per server. The **End of life (EOS/EOL)** dashboard counts risk-accepted
end-of-life findings separately; see
[End-of-life dashboard](../reports/04-end-of-life-dashboard.md).

## Accepting risk with playbooks

The **Add to Accepted Risk** step of a playbook (called Accept Risk until 1.1.30) adds findings to the risk acceptance
it names (**Risk acceptance id**). They are risk accepted once an approver approves it, or at once if it is already
approved: the playbook's owner must then be an approver who did not request it. Its **Never accept above**
setting (Medium by default) keeps it from accepting severe findings. It skips findings that are not open, already risk
accepted or of another asset. *(Changed in 2.0.0)* A playbook whose **Add to Accepted Risk** names no risk acceptance
cannot be saved, and *(since 1.1.19)* neither can one that names a risk acceptance that does not exist. If the risk
acceptance is deleted later, the step changes nothing and the run reports it. See
[Playbooks](../automation/01-triage-rules.md).

## Related

* [Finding statuses and triage](02-statuses.md)
* [Controls](09-controls.md): keep a finding open with a lower risk *(new in 2.2.2)*
* [Operating system and end of life](../assets/05-operating-system-and-end-of-life.md)
* [End-of-support list](../administration/04-end-of-support-list.md)
* [System settings](../administration/07-system-settings.md)
* [Notifications](../connectors/04-notifications.md)
