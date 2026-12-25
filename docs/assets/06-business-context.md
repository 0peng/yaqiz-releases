# Business context

[Documentation](../README.md) › [Model Your Assets](README.md)

The same vulnerability matters more on a payment gateway open to the internet than on an internal test server.
Yaqiz weighs every finding by the business context of its asset: how critical it is, how much data and revenue
depend on it, and who can reach it. This page explains these fields, the regulations an asset falls under, the
**Missing context** list of assets that miss them, the **Priority drivers** card that shows their effect, and the
asset's grade. How priorities and SLA dates are calculated is described in
[SLAs and prioritization](../administration/03-slas-and-prioritization.md).

## The fields

They are in the **Business context** card of the asset form ([Organizations and assets](01-introduction.md)):

| Field | What to enter | Effect on priority |
|---|---|---|
| **Business criticality** | **Mission critical**, **High**, **Moderate**, **Low** or **Minimal**, or **No business impact** | Raises or lowers it |
| **Records held** | The number of customer, employee or other personal records the asset stores or processes | Its share of the organization's total |
| **Annual revenue (USD)** | The revenue that depends on the asset, up to 9,999,999,999,999.99 with two decimals | Its share of the organization's total |
| **Internet accessible** | On when it can be reached from the internet | Raises it when on |
| **Used by customers** | On when customers or partners use it | Raises it when on |
| **Regulations** | For example PCI DSS, or UAE IAS | None: recorded only |

The regulations to choose from are kept under **Settings › Lists & fields › Regulations** ([below](#regulations)).

* Changing any of them rescores the asset's findings. For records held and revenue, the other assets of the
  organization are rescored too, because the shares change.
* *(New in 2.2.0)* **Internet accessible** also counts for the **Reachability** of new findings: when neither the
  scanner nor a tag says whether the vulnerable code can be reached, a finding that an upload or a connector creates on
  such an asset starts as **Potentially reachable**, which raises its priority a little more. Switching it on later does
  not change the reachability of existing findings
  ([Reachability](../administration/03-slas-and-prioritization.md#reachability)).
* *(New in 2.2.2)* Leave **Internet accessible** and **Used by customers** on when something protects the asset, for
  example a web application firewall in front of it: they say who can reach the asset. The protection belongs in a
  control. It lowers the risk of the findings whose attack it stops, and only of these, until an end date
  ([Controls](../findings/09-controls.md)).
* To set them for many assets at once, use **Bulk edit…** (criticality and exposure) or a bulk change (all of them)
  ([Structure and bulk changes](02-hierarchy-and-change-plans.md)).
* The asset list filters by **Business criticality**, **Internet accessible**, **Used by customers** and **Missing
  priority data**.
* The API and bulk changes keep the field names: `business_criticality` stores `very high`, `high`, `medium`, `low`,
  `very low` or `none`, **Records held** is `user_records` and **Used by customers** is `external_audience`.

## Regulations

**Regulations** records the laws, regulations and standards an asset falls under, for example the payment card
standard for a payment gateway or a data protection law for an HR system. It does not change the priority of findings.

### Choose the regulations of an asset

In the asset form, card **Business context**, **Regulations** shows each regulation by its acronym: click one to select
it, click it again to clear it. *(new in 1.1.16)* The regulations are grouped by country (Egypt, European Union,
International, Saudi Arabia, United Arab Emirates, United States …), those without a jurisdiction last under **Other**.
Point at an acronym, in the form or on the asset page, to see the regulation's name and jurisdiction.

<a name="settings--data-model--regulations"></a>

### Settings › Lists & fields › Regulations

**Settings › Lists & fields › Regulations** lists the regulations to choose from ("Compliance frameworks that apply to
assets"), with the columns **Regulation** (the acronym, the name and the start of the description), **Category**
(Privacy, Financial, Education, Healthcare, Corporate, Cybersecurity, Public sector or Other), **Jurisdiction** and
**Reference**
(**Open** opens the official page). Adding, changing and deleting regulations needs **Edit system settings**
(`config.settings`).

*(new in 1.1.16)* The list filters by **Jurisdiction** and by **Category**, and the search box (**Filter
regulations…**) also searches the descriptions. A country includes its emirates and free zones: **United Arab
Emirates** lists the regulations of the whole country and those of Dubai, Abu Dhabi, DIFC and ADGM. To keep only one
of them, choose it, for example **United Arab Emirates (Dubai)**.

![Settings › Lists & fields › Regulations filtered to the jurisdiction United Arab Emirates: 16 results, among them ADGM
DPR, FSRA Cyber Risk, ADHICS, CBUAE ORM, DFSA Cyber Risk, DIFC DPL, the four DESC standards of Dubai, UAE PDPL, UAE
Health ICT Law, UAE CIIP, UAE IAS, UAE Cloud Policy and UAE IoT Policy, each with its description, category,
jurisdiction and an Open link](../images/settings-regulations-uae.png)

**New regulation** opens a form with **Name** (required), **Acronym**, **Category**, **Jurisdiction** ("e.g. EU, US,
Global"), **Description** and **Reference URL** (http, https, ftp or ftps). Write the jurisdiction of your own
regulations as the built-in ones do, a country with the emirate, region or free zone in brackets
(`United Arab Emirates (Dubai)`), so that the filter and the asset form put them with their country.

### Built-in regulations

*(new in 1.1.16)* Yaqiz comes with 40 regulations. The 12 international ones built in before, PCI DSS, GDPR, HIPAA,
SOX, FedRAMP, ISO 27001, SOC 2, CRA, DORA, NIS2, CCPA and FERPA, now have a jurisdiction and a description. The 28 new
ones are the main cybersecurity and data protection regulations of the United Arab Emirates, Saudi Arabia and Egypt.
Each has its own acronym, a jurisdiction, a short description and, for all but the Egyptian cybercrime law, a link to
the regulator's or the official page.

**United Arab Emirates: cybersecurity**

| Acronym | Name | Jurisdiction | Category |
|---|---|---|---|
| UAE IAS | UAE Information Assurance Standard | United Arab Emirates | Cybersecurity |
| UAE Cloud Policy | UAE National Cloud Security Policy | United Arab Emirates | Cybersecurity |
| UAE IoT Policy | UAE National Internet of Things Security Policy | United Arab Emirates | Cybersecurity |
| UAE CIIP | UAE Critical Information Infrastructure Protection (CIIP) Policy | United Arab Emirates | Cybersecurity |
| DESC ISR | Dubai Information Security Regulation | United Arab Emirates (Dubai) | Cybersecurity |
| DESC CSP | Dubai Cloud Service Provider (CSP) Security Standard | United Arab Emirates (Dubai) | Cybersecurity |
| DESC IoT | Dubai Internet of Things (IoT) Security Standard | United Arab Emirates (Dubai) | Cybersecurity |
| DESC ICS | Dubai Industrial Control Systems (ICS) Security Standard | United Arab Emirates (Dubai) | Cybersecurity |
| ADHICS | Abu Dhabi Healthcare Information and Cyber Security Standard | United Arab Emirates (Abu Dhabi) | Healthcare |
| CBUAE ORM | CBUAE Operational Risk Management Regulation | United Arab Emirates | Financial |
| DFSA Cyber Risk | DFSA Cyber Risk Management Rules | United Arab Emirates (DIFC) | Financial |
| FSRA Cyber Risk | ADGM FSRA Cyber Risk Management Rules | United Arab Emirates (ADGM) | Financial |

**United Arab Emirates: data protection and health data**

| Acronym | Name | Jurisdiction | Category |
|---|---|---|---|
| UAE PDPL | Federal Decree-Law No. 45 of 2021 Concerning the Protection of Personal Data | United Arab Emirates | Privacy |
| UAE Health ICT Law | Federal Law No. 2 of 2019 Concerning the Use of Information and Communication Technology in Health Fields | United Arab Emirates | Healthcare |
| DIFC DPL | DIFC Data Protection Law No. 5 of 2020 | United Arab Emirates (DIFC) | Privacy |
| ADGM DPR | ADGM Data Protection Regulations 2021 | United Arab Emirates (ADGM) | Privacy |

**Saudi Arabia**

| Acronym | Name | Category |
|---|---|---|
| NCA ECC | Essential Cybersecurity Controls | Cybersecurity |
| NCA CSCC | Critical Systems Cybersecurity Controls | Cybersecurity |
| NCA CCC | Cloud Cybersecurity Controls | Cybersecurity |
| NCA DCC | Data Cybersecurity Controls | Cybersecurity |
| NCA OTCC | Operational Technology Cybersecurity Controls | Cybersecurity |
| KSA PDPL | Saudi Personal Data Protection Law | Privacy |
| SAMA CSF | SAMA Cyber Security Framework | Financial |
| CST CRF | CST Cybersecurity Regulatory Framework for ICT Service Providers | Cybersecurity |
| NDMO Standards | NDMO Data Management and Personal Data Protection Standards | Public sector |

**Egypt**

| Acronym | Name | Category |
|---|---|---|
| Egypt PDPL | Personal Data Protection Law No. 151 of 2020 | Privacy |
| Egypt Cybercrime Law | Anti-Cyber and Information Technology Crimes Law No. 175 of 2018 | Cybersecurity |
| EG-FinCSF | Egyptian Financial Cybersecurity Framework | Financial |

The description of each says who it applies to and, where it matters, which edition it is, for example that the UAE
Information Assurance Standard succeeds the UAE Information Assurance Regulation and that the NCA's ECC is ECC-2:2024.
Built-in regulations can be edited like your own.

### After upgrading to 1.1.16

The upgrade adds the new regulations when Yaqiz starts. Your own regulations are kept as they are:

* **Nothing is renamed or deleted.**
* **A regulation with the name of a built-in one**, in any letter case, is not added a second time: it is that
  regulation. Only its empty **Jurisdiction**, **Description** and **Reference URL** are filled in; what you wrote
  stays, and so do its name, acronym and category.
* **A regulation named "UAE Information Assurance Regulation"** is treated as the UAE Information Assurance Standard
  that replaced it: it keeps its name and acronym, and gets the standard's description and link.
* A jurisdiction, description or reference of a built-in regulation that you empty is filled in again at the next
  start. To keep your own text, edit it instead of emptying it.

The assets keep the regulations they had.

<a name="needs-attention-assets-with-missing-context"></a>

## Missing context: assets without business context

When **Business criticality**, **Records held** or **Annual revenue (USD)** is not set, the asset's findings are
scored as if that field had no weight. The asset page then warns "The risk model is using incomplete business context:
missing Records held" (with the missing fields) and a **Fill in now** link, and the asset list marks the row
**incomplete**.

**Scope › Assets › Missing context** (page **Assets missing context**; **Needs attention** before 2.0.0) lists every
asset you can see that misses one of the three fields, with a **Missing** column.

1. Click a row, or its **Fill in** button.
2. In the **Business context** dialog, fill in the fields marked **missing**, and check **Internet accessible** and
   **Used by customers**.
3. Click **Save**. Yaqiz rescores the asset's findings. The asset leaves the list once all three fields are set.

*(New in 1.1.28)* **Scope › Assets › Data quality** counts these assets too, as **Priority data missing**, next to
the other gaps of your inventory such as missing owners and possible duplicates ([Data quality](09-data-quality.md)).

The **Needs attention** tile on Home is something else: it counts open findings that cannot wait, Critical and High past
their SLA date and known exploited ones ([Home and the Posture Score](../reports/01-home-and-posture.md)).

## Priority drivers

The **Priority drivers** card on the asset's **Overview** shows, for each field, its value and its **Effect on
priority**. The risk model and its maximum priority are named at the top, and the SLA days per severity at the bottom.

| Factor | Effect shown |
|---|---|
| **Business criticality** | A factor, from × 0.75 (**Minimal**) to × 1.25 (**Mission critical**) |
| **Records held** | The asset's share of the records held by the assets of its organization, in percent |
| **Revenue** | The asset's share of the revenue of its organization, in percent |
| **Used by customers** | **+35%** when on |
| **Internet accessible** | **+65%** when on |

**High** shows × 1.13, **Moderate** and **No business impact** × 1.00, **Low** × 0.88. A missing field shows
**Missing**, and the card offers **Complete business context**. How much each factor counts in the end also depends on
the asset's risk model ([SLAs and prioritization](../administration/03-slas-and-prioritization.md)).

<a name="asset-health"></a>

## Grades

Each asset has a grade from **A** to **F** that summarizes its open findings. It appears in the asset list (**Grade**),
the asset structure, the asset page (**Posture**), Statistics, dashboards and reports. Point at a grade to see its score
from 0 to 100, for example "Grade B, score 84/100". *(Changed in 1.1.30)* 1.1.29 showed the score as the asset's health,
coloured by its band; 1.1.30 shows the grade again, as before 1.1.29.

* The score starts at 100. The most severe open finding caps it: Critical at 40, High at 60, Medium at 80, Low at 95.
  Every further open finding takes off a few points (Critical more than Low), less and less as the backlog grows.
* Only open findings count: risk-accepted, false positive, out-of-scope, duplicate and closed findings do not. The
  severity counts, not the risk: a control *(new in 2.2.2)* does not change the grade.
* The letter follows the **Grade thresholds (minimum score)** under **Settings › System settings › SLA & grading**: by
  default **A** from 90, **B** from 80, **C** from 70, **D** from 60, and **F** below. An administrator can also switch
  on **Only confirmed findings count towards grades**.
* **Not graded** (shown as —): an asset that has never been scanned has no grade. It is not shown as an A, and the
  **Grade** filter does not match it. Since 1.1.12.
* The **Grade** filter of the asset list and of playbooks offers **A**, **B**, **C**, **D** and **F**. The API
  keeps its names: `grade` is the letter and `grade_numeric` the score.

The grade changes after an upload, when findings are triaged, and when the end-of-life check adds or closes a finding
*(new in 1.1.13)*.

## Related

* [SLAs and prioritization](../administration/03-slas-and-prioritization.md)
* [Organizations and assets](01-introduction.md)
* [Controls](../findings/09-controls.md)
* [Data quality](09-data-quality.md)
* [Operating system and end of life](05-operating-system-and-end-of-life.md)
* [Statistics](../reports/02-insights.md): the **Risk** page shows where risk concentrates.
