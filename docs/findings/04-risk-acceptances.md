# Risk acceptances

[Documentation](../README.md) › [Triage Findings](README.md)

Accepting a risk means deciding, on purpose, not to fix a finding for now. Yaqiz offers two ways: a quick acceptance
(called a simple acceptance until 1.1.28), a status change on one finding, and an acceptance with approval (called a
full risk acceptance until 1.1.28), a documented decision with an owner, an expiry date and, if your administrator
wants it, an approval. This page explains both, how approval and expiry work, and an
example for servers covered by paid extended security updates. For the other statuses, see
[Finding statuses and triage](02-statuses.md).

## Quick or with approval

| | Quick acceptance | Acceptance with approval |
|---|---|---|
| Where | **⋯ › Accept risk (quick)** on a finding, or **Bulk actions** | **Act › Risk acceptances** |
| Record | A note on the finding | Name, decision, justification, owner, findings |
| Expiry | None: it lasts until someone undoes it | An expiration date (or none), with an alert before |
| Approval | No | Optional, with the **Risk Acceptance Approvals** feature |
| Asset option | **Allow quick acceptance** | **Allow acceptance with approval** |

Both asset options are in the **Risk & SLA** card of the asset form and are on by default. A quick acceptance needs the
permission "Change finding status (close, reopen, false positive, out of scope, accept risk, confirm, duplicates,
reviews)", an acceptance with approval the permission to add risk acceptances; the Writer, Maintainer and Owner roles
have both. *(Since 1.1.21)* Without the permission to add risk acceptances, **New risk acceptance** is not shown. Only
open findings can be accepted. Accepting a finding removes its assignee, and it no longer counts as open or outside its
SLA.

## Quick acceptance

1. Open the finding and choose **⋯ › Accept risk (quick)**. For many findings, tick them in a list and choose
   **Bulk actions › Accept risk (quick)**.
2. The finding becomes **Risk accepted**.

To undo it, choose **⋯ › Unaccept risk** (or the bulk action of the same name), or **Reopen**.

## Create an acceptance with approval

1. Open **Act › Risk acceptances** and click **New risk acceptance**. From a finding, **⋯ › Add to risk acceptance…**
   opens the same dialog with the finding and its asset already chosen.
2. Enter a **Name** and choose the **Asset**. A risk acceptance covers findings of one asset.
3. Choose the **Recommendation** (what the security team advises) and the **Decision** (what was decided): **Accept**,
   **Avoid**, **Reduce** (called Mitigate until 1.1.28), **Fix** or **Transfer**. Explain them under **Recommendation
   details** and **Decision details**: compensating controls, business justification, ticket references.
4. Enter **Accepted by**: the name or role of the person who accepts the risk, for example `CISO`. You become the
   **Owner** of the risk acceptance.
5. Check the **Expiration date**. It is proposed 90 days ahead; leave it empty for no expiry.
6. Choose what happens on expiry: **Reactivate findings on expiry** (on by default) and **Restart SLA on expiry**.
7. Under **Accepted findings**, tick the open findings of the asset that this decision covers (**Filter open
   findings** helps; at most 5,000). Click **Create risk acceptance**.

The findings become **Risk accepted**. A finding that is already in another risk acceptance is left out, and so are
findings you may not edit.

![New risk acceptance dialog with findings selected](../user-guide/images/04-risk-acceptance-new.png)

**Act › Risk acceptances** lists every risk acceptance with its **State**, **Decision**, **Recommendation**, number of
**Findings**, **Accepted by**, **Owner** and **Expires** date. Filter by **State** (**Pending approval**, **Active**,
**Rejected**, **Expired**, **Revoked**), **Expiring within N days**, **Asset** or **Owner**.

## Approvals

When an administrator turns on the **Risk Acceptance Approvals** feature flag (off by default, under **Settings ›
Feature flags**), a new risk acceptance starts as **Pending approval**. Its page says "Awaiting approval", and its
findings are not accepted until it is approved.

1. People who subscribed to the **Risk acceptance requested** notification are alerted, and the request appears on
   the **My work** page of those who may approve it, under **Approval requested**.
2. The approver opens the risk acceptance, reads the decision and the findings, and clicks **Approve**, or **Reject**
   with a **Reason**.

Approving needs the permission "Approve or reject risk acceptances" (the Maintainer and Owner roles have it). With
**Block self-approval** on (the default, under **Settings › System settings**, section **Risk acceptance**), the
requester cannot approve their own request. Since 1.1.14 this applies to superusers too: another approver approves
their requests, and a triage rule cannot widen an approved acceptance that the rule's owner requested. If the request
changes after the approver
opened it, **Approve** is refused until they review it again. While approvals are on, an approver is also needed to
extend an approved risk acceptance, to reinstate an expired one, or to keep findings accepted or restart their SLA on
expiry.

## Expiry

* **Before.** The **Risk acceptance expiring/expired** notification goes out some days before the expiration date: 10
  by default (**Notify before expiration**, section **Risk acceptance** of the system settings). **My work** lists it
  for its owner under **Acceptance expiring** from 30 days ahead.
* **On the date.** The risk acceptance becomes **Expired**. With **Reactivate findings on expiry**, its findings are
  open again and their SLA clock resumes; with **Restart SLA on expiry**, the clock starts again from that day.
  Without **Reactivate findings on expiry**, the findings stay risk accepted.

On the risk acceptance page you can also:

* **Expire now**, with a **Reason**, to end it early. *(Since 1.1.19)* It is offered only on an **Active** risk
  acceptance;
* **Reinstate** an expired one with a **New expiration date**;
* **Edit** its texts, date and expiry options;
* **⋯ › Add findings…** to add more findings of the same asset, or remove one with its icon in the findings table
  (it becomes open again);
* **⋯ › Delete** it: its findings stop being risk accepted.

## Example: extended security updates for an end-of-life server

*(New in 1.1.13.)* Yaqiz opens an "Unsupported operating system" finding for each server whose operating system is past
its end of support, for example "Unsupported operating system: Windows Server 2012 R2 (end of support 10 Oct 2023)".
When the Internal IT organization pays for extended security updates for srv01.example.com, record that decision:

1. Open the finding of srv01.example.com and choose **⋯ › Add to risk acceptance…**.
2. Name it `Extended security updates for srv01.example.com`.
3. Set **Decision** to **Reduce** and write in **Decision details** that the vendor still delivers security updates
   under a paid contract, with its reference.
4. Set the **Expiration date** to the day the extended updates end, keep **Reactivate findings on expiry** on, and
   click **Create risk acceptance**.

While the acceptance is active, the end-of-life check leaves the finding as it is. When the acceptance expires, the
finding is open again, and the server counts as end of life until it is upgraded. A risk acceptance covers the
findings of one asset, so create one per server. The **End of life (EOS/EOL)** dashboard counts risk-accepted
end-of-life findings separately; see
[End-of-life dashboard](../reports/04-end-of-life-dashboard.md).

## Accepting risk with rules

The **Accept Risk** node of a triage rule accepts findings automatically, as a quick acceptance or by adding them to
an existing risk acceptance. Its **Never accept above** setting (Medium by default) keeps it from accepting severe
findings. *(Since 1.1.19)* A rule whose **Accept Risk** names a risk acceptance that does not exist is refused when it
is saved. See [Triage rules](../automation/01-triage-rules.md).

## Related

* [Finding statuses and triage](02-statuses.md)
* [Operating system and end of life](../assets/05-operating-system-and-end-of-life.md)
* [End-of-support list](../administration/04-end-of-support-list.md)
* [System settings](../administration/07-system-settings.md)
* [Notifications](../connectors/04-notifications.md)
