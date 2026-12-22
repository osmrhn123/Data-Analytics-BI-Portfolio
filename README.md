# Healthcare Data Analytics & Business Intelligence Portfolio

Hi, I'm **Osama Rehan**, a Medical Imaging Technology graduate with experience in healthcare operations, clinical coordination and patient-facing services.

I'm building my career in **Data Analytics, Business Intelligence and AI-assisted reporting**, combining healthcare domain knowledge with practical analytical skills.

My approach is domain-first: understanding the underlying business or clinical workflow, assessing data quality before analysis, avoiding unsupported assumptions and translating data into meaningful, practical insights.

## Areas of Focus

- **Data Quality & Data Governance:** Data validation, duplicate detection, referential integrity, missing-value analysis and audit documentation.
- **Healthcare Analytics:** Patient demographics, encounter patterns, clinical data exploration, healthcare utilization and operational workflows.
- **Business Intelligence & Reporting:** Excel, Google Sheets, KPI analysis, dashboards and analytical reporting.
- **AI-Assisted Analytics:** Using AI to support analytical reasoning, explore solutions, review methodologies and improve reporting workflows.

---

## Featured Project

# Synthetic Healthcare EHR Data Analysis & Interactive Dashboard

**Project type:** Healthcare Data Analytics | Data Quality Audit | Business Intelligence

**Tools:** Python (pandas, NumPy), Google Sheets, Git and GitHub.

### 1. Project Overview

Healthcare datasets can contain missing information, duplicate records, inconsistent identifiers and incomplete reporting periods. If these issues are not investigated before analysis, they can lead to misleading conclusions.

In this project, I conducted a data-quality audit and analytical review of **11 linked synthetic Electronic Health Record (EHR) datasets**.

The objective was to assess data reliability, identify potential quality issues, analyse healthcare utilization patterns and consolidate the results into an interactive Google Sheets dashboard with documented limitations.

### 2. Dataset Overview

| Metric | Result |
|---|---:|
| Source tables | 11 |
| Raw records | 171,585 |
| Retained records | 169,406 |
| Exact duplicate rows identified | 2,179 |
| Unique patients | 1,462 |
| Encounters | 20,524 |
| Reporting period | 1920–November 2017 |

### 3. Key Data Quality Findings

**Duplicate records**

Identified 2,179 exact duplicate rows:

- 2,172 in `observations.csv`
- 7 in `procedures.csv`

Documented the removal decisions and maintained an audit-trail approach to preserve transparency.

**Referential integrity issues**

The `ENCOUNTER` identifier in `claims.csv` produced a 0.00% match rate against `encounters.csv`.

The claims dataset contained 20,523 unlinked records, each carrying a synthetic $100 placeholder fee.

Rather than treating these records as valid encounter-linked claims, I documented the linkage failure and restricted conclusions that depended on this relationship.

**Missing clinical information**

Reviewed missing clinical dates and fields, avoiding assumptions such as:

- Treating missing condition end dates as confirmation that a condition remains active.
- Treating blank encounter reasons as routine visits.
- Confusing missing values with genuine zero values or unknown categories.

**Reporting-period limitations**

Identified a truncated 2017 reporting window ending November 1, alongside 651 encounters recorded before 2008.

These limitations were documented to prevent unsupported year-to-year comparisons.

### 4. Healthcare Utilization & Clinical Observations

The exploratory analysis identified several patterns:

| Observation | Result |
|---|---:|
| Outpatient encounters | 8,629 |
| Emergency admissions | 694 |
| Seasonal flu shot records | 7,247 |
| Viral sinusitis records | 1,125 |
| Patients with viral sinusitis | 686 |
| Prediabetes records | 458 |
| Hypertension records | 373 |

These observations highlight the importance of distinguishing between record-level activity and unique-patient counts.

For example, the number of condition records should not automatically be interpreted as the number of affected individuals.

All findings are descriptive observations from synthetic data, not clinical conclusions about real patients.

### 5. Dashboard & Deliverables

The analysis was consolidated into a five-tab Google Sheets dashboard and reporting workbook.

**Included sections:**

1. Executive Dashboard — consolidated KPIs and overview.
2. Clinical Insights — descriptive analysis of selected clinical records.
3. Patient Demographics — patient population summaries.
4. Data Quality & Cleaning Log — documented data-quality findings and cleaning decisions.
5. Final Analytical Report — plain-language findings, limitations and interpretation.

**[View the Interactive Healthcare EHR Dashboard](https://docs.google.com/spreadsheets/d/1tM1oq5mn5ajN4wYmXu07bGwXjtIje73i_k0uS8JN4Js/edit)**

### 6. Methodology & Analytical Approach

The project followed a structured analytical workflow:

1. Dataset inspection and structural assessment.
2. Identification of missing values and duplicate
## Connect
- LinkedIn: [   www.linkedin.com/in/muhammad-osama-r-6552b6256             ]

