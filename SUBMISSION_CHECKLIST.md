# NexaTel Customer Churn Analytics — PRD Submission Checklist

**Analyst:** Ishita Prasad  
**Reference Document:** `NexaTel_Project_PRD.docx` (Sections 3, 4 & 5)

---

## Deliverable Verification Matrix (PRD Section 5)

| PRD Requirement | Expected Deliverable | Actual File Submitted | Status |
|---|---|---|---|
| **Phase 1: Data Cleaning & Quality Check** | `Phase1_DataCleaning_[YourName].ipynb` with profiling, null/duplicate/integrity checks & QC findings | [`notebooks/Phase1_DataCleaning_IshitaPrasad.ipynb`](notebooks/Phase1_DataCleaning_IshitaPrasad.ipynb) + [`outputs/tables/cleaning_log.csv`](outputs/tables/cleaning_log.csv) | Complete |
| **Phase 2: Exploratory Data Analysis** | `Phase2_EDA_[YourName].ipynb` with all 10 required charts + PNG exports + observations | [`notebooks/Phase2_EDA_IshitaPrasad.ipynb`](notebooks/Phase2_EDA_IshitaPrasad.ipynb) + `outputs/charts/viz1..viz10.png` | Complete |
| **Phase 3: Churn KPI Calculations** | `Phase3_KPIs_[YourName].ipynb` with all 10 KPIs (+ Bonus Cohort Analysis) | [`notebooks/Phase3_KPIs_IshitaPrasad.ipynb`](notebooks/Phase3_KPIs_IshitaPrasad.ipynb) + [`outputs/tables/phase3_kpi_summary.csv`](outputs/tables/phase3_kpi_summary.csv) + 6 KPI PNGs | Complete |
| **Phase 4: Interactive Dashboard** | `Phase4_Dashboard_[YourName].pbix` with 5 pages, titles, >=2 charts/page, slicer | [`dashboard/Phase4_Dashboard_IshitaPrasad.pbix`](dashboard/Phase4_Dashboard_IshitaPrasad.pbix) + Live Web Dashboard [`docs/index.html`](docs/index.html) | Complete |
| **Phase 4: Management Report** | `Phase4_Report_[YourName].docx` / `.pdf` (2-3 pages, addressed to CCO, plain language, 3+ recommendations) | [`documentation/Phase4_Report_IshitaPrasad.docx`](documentation/Phase4_Report_IshitaPrasad.docx) & [`documentation/Phase4_Report_IshitaPrasad.pdf`](documentation/Phase4_Report_IshitaPrasad.pdf) | Complete |
| **Naming Convention** | All files named with analyst name (`IshitaPrasad`) | Verified across all 4 phases | Complete |
| **Data Integrity / No Fabrication** | Every reported figure traces back to analysis; margin assumption for CLV explicitly disclosed | Verified | Complete |
| **No Raw Data Shared** | Raw CSV files not shared in submission/GitHub repository | Protected via `.gitignore` | Complete |

---

## Phase-by-Phase Traceability Summary

1. **Phase 1 (`15 marks`):** Loaded all 24 raw CSVs (`756,952` total rows), flagged/cleaned `76` duplicate customers, `344` duplicate invoices, `276` duplicate payments, `184` broken invoice FKs in `payments`, `1,130` GST mismatches, `23` invalid ages, and `102` invalid subscription statuses. Saved 24 `_clean.csv` files cleanly without overwriting raw files.
2. **Phase 2 (`20 marks`):** Created all 10 required EDA charts (`viz1`–`viz10`) plus observations explaining segment churn (`26.7%` Mass), billing cycle (`22.2%` Monthly vs `7.9%` Annual), tenure (`74.9%` in `0-3m`), complaints (`48.3%` at `3+` unresolved), top states (`Maharashtra 305`), data usage (`49.2 GB` Metro), network quality, and campaign retention (`82.4%`).
3. **Phase 3 (`25 marks + 5 bonus`):** Calculated all 10 PRD KPIs (`0.605%` monthly churn, `92.58%` 12m retention, `Rs 884.91` ARPU, `Rs 87,795.55` illustrative CLV at 60% assumed margin, `Rs 24.0L/mo` lost, `Rs 1.3843 Cr` MRR, `40.41%` FCR, `16.04h` avg resolution, `80.10%` renewal rate, `87.1m` active tenure) plus Bonus Cohort Retention heatmap across 10 cohorts.
4. **Phase 4 (`20 + 15 + 5 marks`):** Built a 5-page Power BI `.pbix` dashboard (11 tables, star-schema model, 16 DAX measures, Segment slicer), an interactive 5-page HTML/Chart.js web dashboard (`docs/index.html`) ready for GitHub Pages hosting, and a plain-English 2-3 page Executive Report (Word + PDF) with 4 prioritized recommendations.
