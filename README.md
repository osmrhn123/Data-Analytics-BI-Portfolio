# Healthcare Data Analytics & Business Intelligence Portfolio

Hi, I'm Osama Rehan — a clinical manager and Medical Imaging Technology graduate transitioning into **Data Analytics, Business Intelligence, and AI-Assisted Reporting.

My work takes a "domain-first approach": understanding real clinical and operational workflows *before* writing queries, cleaning data without unsafe assumptions, and building practical, subscription-free reporting pipelines.

## Focus Areas
- Data Quality & Governance: Referential integrity checks, deduplication, quarantine logging, and non-assumptive handling of missing values (`NULL` vs. genuine `0` vs. `Unknown`).
- **Healthcare Operations & BI:** Patient utilization, chronic vs. acute condition trends, scheduling bottlenecks, and preventive care coverage.
- **Practical Tooling:** Microsoft Excel / Google Sheets, SQL (PostgreSQL, MySQL, BigQuery), Python (`pandas`, `numpy`), Looker Studio, and Power BI.



## Featured Project

**What was the core problem?**

Healthcare teams often treat raw or synthetic EHR exports as ready for revenue and staffing decisions, risking false conclusions from unverified joins, missing clinical dates, and duplicate logs.

**What business problem did I solve?**

I audited 11 linked synthetic EHR tables (171,585 raw rows to 169,406 clean rows across 1,462 patients and 20,524 encounters) and consolidated them into a 5-tab Google Sheets dashboard with explicit governance, KPI caveats, and a plain-language report so stakeholders can separate usable operational metrics from unverified data.

**What gaps did I identify?**

I found a 0.00% `ENCOUNTER` ID match rate between `claims.csv` and `encounters.csv` (20,523 unlinked rows with a flat $100 placeholder), 100% blank claim diagnoses, 1 patient with zero encounters or claims, 2,179 exact duplicate rows across observations and procedures, and a truncated 2017 window (ending November 1) alongside 651 pre-2008 encounters.

**What patterns stood out?**

Outpatient encounters (8,629) heavily outweighed emergency admissions (694), seasonal flu shots (7,247) led immunizations, and high-volume acute respiratory episodes (such as viral sinusitis at 1,125 records across 686 patients) sat alongside chronic cardiometabolic flags (prediabetes at 458 and hypertension at 373), showing why episode counts must be separated from unique-patient denominators.




### [Synthetic EHR Healthcare Data Analysis & Interactive Dashboard](https://docs.google.com/spreadsheets/d/1tM1oq5mn5ajN4wYmXu07bGwXjtIje73i_k0uS8JN4Js/edit)
- **Scope:** Audited 11 linked synthetic EHR CSV tables (`171,585` raw rows → `169,406` clean rows retained) covering `1,462` patients and `20,524` encounters (`1920–Nov 2017`).
- **Tools:** Python (`pandas`, `numpy`), Google Sheets (5-tab interactive model with dynamic KPI formulas and charts).
- **Key Highlights:**
  - Removed `2,179` exact duplicate rows (`2,172` in `observations.csv`, `7` in `procedures.csv`) and established an audit-trail quarantine policy.
  - Replaced unsafe clinical null assumptions (e.g., treating missing `STOP` dates as "active" or blank encounter reasons as "routine") with typed `NULL`s and separate indicator flags.
  - Uncovered a **0.00% `ENCOUNTER` ID match rate** between `claims.csv` and `encounters.csv` (`20,523` unlinked rows with a flat `$100` synthetic placeholder fee), **1 patient** with zero encounters/claims, and a truncated `2017` reporting window (Jan–Nov 1).
  - Delivered an Executive Dashboard, Clinical Insights, Patient Demographics, Data Quality & Cleaning Log, and Plain-Language Final Report.
- **Scope Note:** Executed as a one-time programmatic Python audit and Google Sheets build (no recurring scheduled triggers configured yet).

## Tech Stack
- **Data & Analytics:** SQL (PostgreSQL, BigQuery), Excel, Google Sheets, Python (`pandas`, `numpy`)
- **BI & Visualization:** Looker Studio, Google Sheets Dashboards
- **Workflow & Version Control:** Git / GitHub, pgAdmin 4

## Connect
- LinkedIn: [   www.linkedin.com/in/muhammad-osama-r-6552b6256             ]

