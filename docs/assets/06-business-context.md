# Business context

[Documentation](../README.md) › [Model Your Assets](README.md)

The same vulnerability matters more on a payment gateway open to the internet than on an internal test server.
Yaqiz weighs every finding by the business context of its asset: how critical it is, how much data and revenue
depend on it, and who can reach it. This page explains these fields, the regulations an asset falls under, the
**Needs Attention** list of assets that miss them, the **Priority drivers** card that shows their effect, and the asset
grade. How priorities and SLA dates are calculated is described in
[SLAs and prioritization](../administration/03-slas-and-prioritization.md).

## The fields

They are in the **Business context** card of the asset form ([Organizations and assets](01-introduction.md)):

| Field | What to enter | Effect on priority |
|---|---|---|
| **Business criticality** | **Very High** down to **Very Low**, or **None** | Raises or lowers it |
| **User records** | The user records the asset stores or processes | Its share of the organization's total |
| **Annual revenue (USD)** | The revenue that depends on the asset, up to 9,999,999,999,999.99 with two decimals | Its share of the organization's total |
| **Internet accessible** | On when it can be reached from the internet | Raises it when on |
| **External audience** | On when customers or partners use it | Raises it when on |
| **Regulations** | For example PCI DSS, or UAE IAS | None: recorded only |

The regulations to choose from are kept under **Settings › Data Model › Regulations** ([below](#regulations)).

* Changing any of them rescores the asset's findings. For user records and revenue, the other assets of the
  organization are rescored too, because the shares change.
* To set them for many assets at once, use **Bulk edit…** (criticality and exposure) or a change plan (all of them)
  ([Hierarchy and change plans](02-hierarchy-and-change-plans.md)).
* The asset list filters by **Business criticality**, **Internet accessible**, **External audience** and **Missing
  priority data**.

## Regulations

**Regulations** records the laws, regulations and standards an asset falls under, for example the payment card
standard for a payment gateway or a data protection law for an HR system. It does not change the priority of findings.

### Choose the regulations of an asset

In the asset form, card **Business context**, **Regulations** shows each regulation by its acronym: click one to select
it, click it again to clear it. *(new in 1.1.16)* The regulations are grouped by country (Egypt, European Union,
International, Saudi Arabia, United Arab Emirates, United States …), those without a jurisdiction last under **Other**.
Point at an acronym, in the form or on the asset page, to see the regulation's name and jurisdiction.

### Settings › Data Model › Regulations

**Settings › Data Model › Regulations** lists the regulations to choose from ("Compliance frameworks that apply to
assets"), with the columns **Regulation** (the acronym, the name and the start of the description), **Category**
(Privacy, Finance, Education, Medical, Corporate, Security, Government or Other), **Jurisdiction** and **Reference**
(**Open** opens the official page). Adding, changing and deleting regulations needs **Edit system settings**
(`config.settings`).

*(new in 1.1.16)* The list filters by **Jurisdiction** and by **Category**, and the search box (**Filter
regulations…**) also searches the descriptions. A country includes its emirates and free zones: **United Arab
Emirates** lists the regulations of the whole country and those of Dubai, Abu Dhabi, DIFC and ADGM. To keep only one
of them, choose it, for example **United Arab Emirates (Dubai)**.

![Settings › Data Model › Regulations filtered to the jurisdiction United Arab Emirates: 16 results, among them ADGM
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
| UAE IAS | UAE Information Assurance Standard | United Arab Emirates | Security |
| UAE Cloud Policy | UAE National Cloud Security Policy | United Arab Emirates | Security |
| UAE IoT Policy | UAE National Internet of Things Security Policy | United Arab Emirates | Security |
| UAE CIIP | UAE Critical Information Infrastructure Protection (CIIP) Policy | United Arab Emirates | Security |
| DESC ISR | Dubai Information Security Regulation | United Arab Emirates (Dubai) | Security |
| DESC CSP | Dubai Cloud Service Provider (CSP) Security Standard | United Arab Emirates (Dubai) | Security |
| DESC IoT | Dubai Internet of Things (IoT) Security Standard | United Arab Emirates (Dubai) | Security |
| DESC ICS | Dubai Industrial Control Systems (ICS) Security Standard | United Arab Emirates (Dubai) | Security |
| ADHICS | Abu Dhabi Healthcare Information and Cyber Security Standard | United Arab Emirates (Abu Dhabi) | Medical |
| CBUAE ORM | CBUAE Operational Risk Management Regulation | United Arab Emirates | Finance |
| DFSA Cyber Risk | DFSA Cyber Risk Management Rules | United Arab Emirates (DIFC) | Finance |
| FSRA Cyber Risk | ADGM FSRA Cyber Risk Management Rules | United Arab Emirates (ADGM) | Finance |

**United Arab Emirates: data protection and health data**

| Acronym | Name | Jurisdiction | Category |
|---|---|---|---|
| UAE PDPL | Federal Decree-Law No. 45 of 2021 Concerning the Protection of Personal Data | United Arab Emirates | Privacy |
| UAE Health ICT Law | Federal Law No. 2 of 2019 Concerning the Use of Information and Communication Technology in Health Fields | United Arab Emirates | Medical |
| DIFC DPL | DIFC Data Protection Law No. 5 of 2020 | United Arab Emirates (DIFC) | Privacy |
| ADGM DPR | ADGM Data Protection Regulations 2021 | United Arab Emirates (ADGM) | Privacy |

**Saudi Arabia**

| Acronym | Name | Category |
|---|---|---|
| NCA ECC | Essential Cybersecurity Controls | Security |
| NCA CSCC | Critical Systems Cybersecurity Controls | Security |
| NCA CCC | Cloud Cybersecurity Controls | Security |
| NCA DCC | Data Cybersecurity Controls | Security |
| NCA OTCC | Operational Technology Cybersecurity Controls | Security |
| KSA PDPL | Saudi Personal Data Protection Law | Privacy |
| SAMA CSF | SAMA Cyber Security Framework | Finance |
| CST CRF | CST Cybersecurity Regulatory Framework for ICT Service Providers | Security |
| NDMO Standards | NDMO Data Management and Personal Data Protection Standards | Government |

**Egypt**

| Acronym | Name | Category |
|---|---|---|
| Egypt PDPL | Personal Data Protection Law No. 151 of 2020 | Privacy |
| Egypt Cybercrime Law | Anti-Cyber and Information Technology Crimes Law No. 175 of 2018 | Security |
| EG-FinCSF | Egyptian Financial Cybersecurity Framework | Finance |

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

## Needs Attention: assets with missing context

When **Business criticality**, **User records** or **Annual revenue (USD)** is not set, the asset's findings are
scored as if that field had no weight. The asset page then warns "Prioritization is using incomplete business
context" with a **Fill in now** link, and the asset list marks the row **incomplete**.

**Inventory › Assets › Needs Attention** (page **Assets needing attention**) lists every asset you can see that misses
one of the three fields, with a **Missing** column.

1. Click a row, or its **Fill in** button.
2. In the **Business context** dialog, fill in the fields marked **missing**, and check **Internet accessible** and
   **External audience**.
3. Click **Save**. Yaqiz rescores the asset's findings. The asset leaves the list once all three fields are set.

*(New in 1.1.28)* **Inventory › Assets › Data Quality** counts these assets too, as **Priority data missing**, next to
the other gaps of your inventory such as missing owners and possible duplicates ([Data quality](09-data-quality.md)).

The **Needs attention** tile on Home is something else: it counts urgent findings
([Home and the Posture Score](../reports/01-home-and-posture.md)).

## Priority drivers

The **Priority drivers** card on the asset's **Overview** shows, for each field, its value and its **Effect on
priority**. The engine and its maximum priority are named at the top, and the SLA days per severity at the bottom.

| Factor | Effect shown |
|---|---|
| **Business criticality** | A factor, from × 0.75 (**Very Low**) to × 1.25 (**Very High**) |
| **User records** | The asset's share of the user records of its organization, in percent |
| **Revenue** | The asset's share of the revenue of its organization, in percent |
| **External audience** | **+35%** when on |
| **Internet accessible** | **+65%** when on |

**High** shows × 1.13, **Medium** and **None** × 1.00, **Low** × 0.88. A missing field shows **Missing**, and the
card offers **Complete business context**. How much each factor counts in the end also depends on the asset's
prioritization engine ([SLAs and prioritization](../administration/03-slas-and-prioritization.md)).

## Grades

Each asset has a grade from **A** to **F** that summarizes its open findings. It appears in the asset list, the
hierarchy, the asset page (**Posture**), Insights, dashboards and reports.

* The score starts at 100. The most severe open finding caps it: Critical at 40, High at 60, Medium at 80, Low at 95.
  Every further open finding takes off a few points (Critical more than Low), less and less as the backlog grows.
* Only open findings count: risk-accepted, false positive, out-of-scope, duplicate and closed findings do not.
* The letter follows the **Grade thresholds** under **Settings › System Settings › SLA & grading**: by default **A**
  from 90, **B** from 80, **C** from 70, **D** from 60, and **F** below. An administrator can also count only verified
  findings.
* **Not graded** (shown as —): an asset that has never been scanned has no grade. It is not shown as an A, and the
  grade filters do not match it. Since 1.1.12.

The grade changes after an import, when findings are triaged, and when the end-of-life check adds or closes a finding
*(new in 1.1.13)*.

## Related

* [SLAs and prioritization](../administration/03-slas-and-prioritization.md)
* [Organizations and assets](01-introduction.md)
* [Data quality](09-data-quality.md)
* [Operating system and end of life](05-operating-system-and-end-of-life.md)
* [Insights](../reports/02-insights.md): the **Priority** page shows where risk concentrates.
