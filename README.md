# NexaTel Customer Churn Analytics

**Analyst:** Ishita Prasad  
**Tools Used:** Python (Pandas, NumPy, Matplotlib, Seaborn), JupyterLab, Power BI Desktop (DAX, Power Query), Chart.js (Interactive Web App)  
**Scope:** 19,000 deduplicated customers | 24 interconnected telecom tables (~757,000 raw records)  

[![Launch Live Dashboard](https://img.shields.io/badge/Live_Dashboard-Explore_Interactive_5--Page_App-005F9E?style=for-the-badge&logo=googlechrome&logoColor=white)](https://ishitapd.github.io/NexaTel-Customer-Churn-Analytics/)
[![Executive Report PDF](https://img.shields.io/badge/Executive_Report-View_PDF_Summary-003366?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](documentation/Phase4_Report_IshitaPrasad.pdf)

---

## Business Problem

NexaTel Digital Services Pvt. Ltd. is an integrated Indian telecom and digital-services operator across Prepaid Mobile, Postpaid Mobile, 4G/5G, Fiber Broadband, Enterprise Connectivity, IoT Solutions, Smart Home, and OTT Bundles.

Management needed data-backed answers to five operational questions:
1. Which customer segments, plans, and billing cycles have the highest churn — and why?
2. Are unresolved complaints and low support resolution rates driving customers away?
3. How much monthly recurring revenue (MRR) is being lost to churn, and in which segments?
4. Are network-quality issues (dropped call rates, downtime) causing regional churn spikes?
5. Do retention campaigns work, and which contract types are failing to renew?

---

## Project Structure (Organized by Phase)

```text
NexaTel_Customer_Churn_Analytics/
├── README.md                                  # End-to-end project documentation (Phases 1–4)
├── START_JUPYTER.bat                          # Local JupyterLab launcher
├── .gitignore                                 # Excludes raw/cleaned CSVs per PRD privacy rule
│
├── notebooks/
│   ├── Phase1_DataCleaning_IshitaPrasad.ipynb # Phase 1: Profiling, integrity & cleaning
│   ├── Phase2_EDA_IshitaPrasad.ipynb          # Phase 2: 10 EDA charts & churn drivers
│   └── Phase3_KPIs_IshitaPrasad.ipynb         # Phase 3: 10 Business KPIs + Cohort Retention
│
├── outputs/
│   ├── charts/                                # 17 exported PNG charts (Phases 1, 2, 3)
│   ├── dashboard_screenshots/                 # 5-page interactive dashboard captures
│   ├── reports/Phase1_DataQuality_Report.txt  # Written data quality audit summary
│   └── tables/                                # Cleaning logs, column profiles & KPI summary CSVs
│
├── dashboard/
│   ├── Phase4_Dashboard_IshitaPrasad.pbix     # Phase 4: 5-page Power BI Desktop dashboard
│   └── assets/                                # Custom NexaTel branding & transparent KPI icons
│
├── documentation/
│   ├── Phase4_Report_IshitaPrasad.docx        # Phase 4: Executive Management Report (Word)
│   ├── Phase4_Report_IshitaPrasad.pdf         # Phase 4: Executive Management Report (PDF)
│   └── Phase4_PowerBI_Guide_IshitaPrasad.md   # Data model, relationships & DAX reference
│
├── docs/                                      # GitHub Pages live interactive web dashboard
│   ├── index.html                             # 5-page interactive web app (Sidebar + Multi-Filter)
│   ├── data.js                                # Pre-aggregated segment/zone/cycle metrics (no PII)
│   ├── assets/                                # Dashboard icons & NexaTel brand logo
│   └── Phase4_Report_IshitaPrasad.pdf         # Linked via the top-right Export button
│
└── data/                                      # Local workspace (excluded from Git via .gitignore)
    ├── raw/                                   # 24 original untouched CSVs
    └── cleaned/                               # 24 validated _clean.csv files
```

> **Data Privacy Note:** Per project submission guidelines, raw and customer-level CSV files are excluded from this repository via `.gitignore`. Only cleaning logs, analytical summaries, charts, notebooks, dashboard artifacts, and pre-aggregated metrics are published.

---

## Interactive Dashboard Preview

**[Launch the Live 5-Page Interactive Dashboard →](https://ishitapd.github.io/NexaTel-Customer-Churn-Analytics/)**  
*(Supports single-click 5-page sidebar navigation, live **Date Range**, **Customer Segment**, **Region / Zone**, and **Billing Cycle** filtering, and one-click PDF **Export** on both desktop and mobile.)*

![Page 1 — Executive Overview](outputs/dashboard_screenshots/page1_executive_overview.png)

| Page 2 — Customer & Segment | Page 3 — Service & Support |
|---|---|
| ![Page 2 — Customer & Segment](outputs/dashboard_screenshots/page2_customer_segment.png) | ![Page 3 — Service & Support](outputs/dashboard_screenshots/page3_service_support.png) |

| Page 4 — Network & Regional | Page 5 — Campaigns & Revenue |
|---|---|
| ![Page 4 — Network & Regional](outputs/dashboard_screenshots/page4_network_regional.png) | ![Page 5 — Campaigns & Revenue](outputs/dashboard_screenshots/page5_campaigns_revenue.png) |

---

## Phase-by-Phase Execution & Findings

### Phase 1 — Data Cleaning & Quality Audit
* **Notebook:** [`notebooks/Phase1_DataCleaning_IshitaPrasad.ipynb`](notebooks/Phase1_DataCleaning_IshitaPrasad.ipynb)
* **Outputs:** [`outputs/reports/Phase1_DataQuality_Report.txt`](outputs/reports/Phase1_DataQuality_Report.txt), [`outputs/tables/cleaning_log.csv`](outputs/tables/cleaning_log.csv), [`outputs/tables/profiling_summary.csv`](outputs/tables/profiling_summary.csv), [`outputs/charts/p1_missing_by_table.png`](outputs/charts/p1_missing_by_table.png)

**What was audited & cleaned across all 24 tables (`756,952` total raw records):**
* **Duplicate Removal:** Identified and removed `76` duplicate `customer_id` rows (reducing `19,076` → `19,000` unique customers), `344` duplicate invoices in `billing`, and `276` duplicate records in `payments`.
* **Referential Integrity:** Verified primary/foreign keys across transactional tables; flagged `184` orphan `invoice_id` entries in `payments` missing a parent invoice in `billing`.
* **Date & Schema Validation:** Parsed text dates stored in `DD-MM-YYYY` format (`acquisition_date`, `churn_date`, `billing_date`, `created_date`, etc.) and `MM-YYYY` usage months.
* **Domain & Outlier Checks:** Flagged `1,130` GST calculation mismatches in `billing`, `23` impossible customer ages (`< 0` or `> 120`), and `102` `UNKNOWN_STATE` records in `subscriptions`.
* Saved all 24 validated datasets to `data/cleaned/` (`_clean.csv`) while preserving every original file in `data/raw/` untouched.

---

### Phase 2 — Exploratory Data Analysis (EDA)
* **Notebook:** [`notebooks/Phase2_EDA_IshitaPrasad.ipynb`](notebooks/Phase2_EDA_IshitaPrasad.ipynb)
* **Outputs:** 10 PNG charts (`viz1` through `viz10`) in [`outputs/charts/`](outputs/charts/) + [`outputs/tables/phase2_eda_summary.csv`](outputs/tables/phase2_eda_summary.csv)

**Key Patterns Discovered:**
* **Overall Churn Split:** `3,506` churned vs `15,494` active customers (`18.45%` snapshot churn).
* **Billing Cycle Impact:** Monthly-plan customers churn at **`22.2%`–`22.5%`** vs **`7.2%`–`7.9%`** for Annual-plan customers (~3x higher risk on monthly plans).
* **Early-Tenure Risk:** Customers in the **`0–3 month`** tenure band exhibit **`74.9%`** churn — making first-90-day onboarding the single steepest attrition driver.
* **Unresolved Complaints:** Customers with **`3+` unresolved complaints** churn at **`48.3%`**, compared to **`15.1%`** among customers with zero complaints.
* **Segment & Geography:** **Mass** segment has the highest churn rate (`26.7%`); **Maharashtra** (`305`), **Uttar Pradesh** (`285`), and **Tamil Nadu** (`280`) lead total churn volume.
* **Retention Campaigns:** Campaigns retain **`82.4%`** (`5,337` of `6,475` contacted customers).

| Monthly vs Annual Churn | Churn by Tenure Band | Churn vs Unresolved Complaints |
|---|---|---|
| ![Billing Cycle](outputs/charts/viz2_churn_by_billing_cycle.png) | ![Tenure](outputs/charts/viz3_churn_by_tenure.png) | ![Complaints](outputs/charts/viz4_churn_by_unresolved_complaints.png) |

---

### Phase 3 — Business KPI Calculations & Cohort Retention
* **Notebook:** [`notebooks/Phase3_KPIs_IshitaPrasad.ipynb`](notebooks/Phase3_KPIs_IshitaPrasad.ipynb)
* **Outputs:** 6 KPI charts in [`outputs/charts/`](outputs/charts/) + [`outputs/tables/phase3_kpi_summary.csv`](outputs/tables/phase3_kpi_summary.csv)

| # | KPI | Result | PRD Target | Status |
|---|---|---|---|---|
| 1 | Monthly Churn Rate *(12-mo avg)* | **0.605% / month** *(rising 0.46% → 0.91%)* | `< 2.1%` | Met *(rising trend)* |
| 2 | Customer Retention Rate *(12-mo)* | **92.58%** | — | Healthy |
| 3 | ARPU *(deduplicated active subs)* | **₹ 884.91 / month** | — | Baseline |
| 4 | Customer Lifetime Value *(CLV)* | **₹ 87,795.55** *(60% gross margin assumed)* | — | Illustrative |
| 5 | Monthly Revenue Lost to Churn | **₹ 24.0 Lakhs / month** *(₹ 2.89 Cr / yr)* | — | High Risk |
| 6 | Monthly Recurring Revenue (MRR) | **₹ 1.3843 Crores / month** | — | Baseline |
| 7 | First Contact Resolution (FCR) | **40.41%** *(all 31,490 tickets)* | `> 78%` | Below Target |
| 8 | Avg Resolution Time *(resolved)* | **16.04 hours** | `< 24 hrs` | Met |
| 9 | Contract Renewal Rate *(decided)* | **80.10%** *(Smart Home 69.3%, IoT 71.3%)* | `> 88%` | Below Target |
| 10 | Avg Customer Tenure *(Active)* | **87.1 months (7.3 years)** vs `32.1m` churned | — | Strong base |
| Bonus | Cohort Retention Analysis | 10 acquisition cohorts analysed | — | Complete |

> **Methodology Notes:**  
> * *CLV Disclosure:* Source tables contain no cost/COGS column, so CLV uses an explicit 60% gross margin assumption (`illustrative`).  
> * *MRR Reconciliation:* Phase 3 Python deduplicates to one latest active subscription per customer (`₹ 1.3843 Cr`); Power BI `SUM()` across all active subscription line items totals `₹ 14.92M` (`₹ 1.49 Cr`).

---

### Phase 4 — Power BI Dashboard, Live Web App & Management Report
* **Power BI Deliverable:** [`dashboard/Phase4_Dashboard_IshitaPrasad.pbix`](dashboard/Phase4_Dashboard_IshitaPrasad.pbix)
* **Management Report:** [`documentation/Phase4_Report_IshitaPrasad.pdf`](documentation/Phase4_Report_IshitaPrasad.pdf) ([Word `.docx`](documentation/Phase4_Report_IshitaPrasad.docx))
* **Live Interactive Web App:** [**Explore Live Dashboard →**](https://ishitapd.github.io/NexaTel-Customer-Churn-Analytics/) *(source in [`docs/`](docs/))*

**Data Model & DAX Architecture:**
* 11 cleaned tables modelled around `customers_clean` (`customer_id`) with single-direction Many-to-One (`*:1`) relationships and dimension lookups (`plans_clean`, `cities_clean`, `states_clean`).
* `16` DAX measures including `CROSSFILTER(..., Both)` scoped locally inside `[Churn Rate by Complaint %]` to isolate `Unresolved` (`25.59%`) vs `Resolved` (`18.76%`) churn without introducing global model ambiguity, plus a `State India` column (`& ", India"`) locking map visuals cleanly onto India.

**5 Dashboard Pages (Unified Sidebar Navigation, 4 Synced Slicers & Key Insights):**
1. **Executive Overview:** Total Customers, Churn %, Retention %, MRR, Monthly Revenue Lost, Monthly Churn Trend, Active vs Churned Donut.
2. **Customer & Segment:** Churn by Segment, Billing Cycle, ARPU by Top Plans, 12-Month Tenure Bands, Segment Performance Summary Table.
3. **Service & Support:** FCR & Resolution Time SLA Gauges, FCR by Ticket Category, Complaints by Type & Status, Churn by Complaint Status.
4. **Network & Regional:** India State Churn Bubble Map, Top 10 States by Churned Customers, Churn by City Tier, Top States by Dropped Call Rate %.
5. **Campaigns & Revenue:** MRR, Revenue Lost, Contract Renewal %, Campaign Retention %, Retention by Campaign, Outcome Split Donut, Renewal by Contract Type, Revenue Lost by Segment.

---

## Top Recommendations to Leadership

1. **90-Day Early-Tenure Onboarding Programme:** Address the `74.9%` churn rate in months `0–3` via Day 7/30/60 check-ins, welcome incentives for Annual plan upgrades, and automatic CRM alerts on first complaints.
2. **FCR Recovery Plan:** Raise First Contact Resolution from `40.41%` toward `>78%` through root-cause analysis on repeat-contact ticket categories, updated agent knowledge bases, and first-call escalation authority.
3. **Targeted Retention Outreach for High-Value Segments:** Scale the `82.4%`-effective retention campaigns using risk triggers (`3+` unresolved complaints, monthly plan, `<6m` tenure) focused on **Premium** (`₹ 12.0L/mo` at risk) and **Enterprise** accounts.
4. **IoT & Smart Home Renewal Intervention:** Assign dedicated renewal outreach 60 days ahead of expiry for **Smart Home (`69.3%`)** and **IoT Solutions (`71.3%`)** contracts.

---

## How to Reproduce Locally

```bash
pip install pandas numpy matplotlib seaborn openpyxl python-docx jupyterlab
```
1. Place the 24 NexaTel source CSVs inside `data/raw/`.
2. Launch JupyterLab (`python -m jupyterlab` inside `notebooks/`, or run `START_JUPYTER.bat` on Windows).
3. Execute the notebooks in sequence: `Phase1_DataCleaning_IshitaPrasad.ipynb` → `Phase2_EDA_IshitaPrasad.ipynb` → `Phase3_KPIs_IshitaPrasad.ipynb`.
4. Open `dashboard/Phase4_Dashboard_IshitaPrasad.pbix` in Power BI Desktop, or open `docs/index.html` in any browser for the interactive web dashboard.
