# Phase 4 — Power BI Dashboard Guide
## NexaTel Customer Churn Analytics | Ishita Prasad

---

## 📁 STEP 1 — Open Power BI Desktop

1. Click **Start** → search **"Power BI Desktop"** → Open it
2. On the welcome screen, click **"Get data"** (or close the welcome screen)

---

## 📂 STEP 2 — Import the Cleaned CSV Files

You will import **11 tables**. Do each one the same way:

**How to import each file:**
1. Click **Home → Get Data → Text/CSV**
2. Navigate to: `d:\DOWNLOADS\ec4aeca2a8032be0347eb12ca3d29c96\NexaTel_Customer_Churn_Analytics\data\cleaned\`
3. Select the file → click **Open**
4. In the preview window → click **Transform Data** (NOT Load)
5. This opens **Power Query Editor** — fix dates here (see Step 3)
6. Click **Close & Apply**
7. Repeat for the next file

**Files to import (in this order):**

| # | File | Table Name in Power BI |
|---|------|----------------------|
| 1 | `customers_clean.csv` | customers |
| 2 | `subscriptions_clean.csv` | subscriptions |
| 3 | `billing_clean.csv` | billing |
| 4 | `plans_clean.csv` | plans |
| 5 | `support_tickets_clean.csv` | support_tickets |
| 6 | `complaints_clean.csv` | complaints |
| 7 | `contracts_clean.csv` | contracts |
| 8 | `network_quality_clean.csv` | network_quality |
| 9 | `retention_campaigns_clean.csv` | retention_campaigns |
| 10 | `states_clean.csv` | states |
| 11 | `cities_clean.csv` | cities |

---

## 🔧 STEP 3 — Fix Date Columns in Power Query

> **Why?** Dates are stored as text (DD-MM-YYYY). Power BI won't recognise them as dates automatically.

For **each table** that has date columns, do this in Power Query:

1. Click the column header (e.g., `acquisition_date`)
2. Right-click → **Change Type → Using Locale...**
3. Set **Data Type:** Date
4. Set **Locale:** English (India)
5. Click OK

**Date columns to fix per table:**

| Table | Date Columns |
|-------|-------------|
| customers | acquisition_date, churn_date |
| subscriptions | start_date, end_date |
| billing | billing_date, due_date, payment_date |
| support_tickets | created_date, resolved_date |
| complaints | complaint_date, resolved_date |
| contracts | start_date, end_date, renewal_date |
| retention_campaigns | campaign_date |
| network_quality | report_date |

**After fixing all dates → Click "Close & Apply"**

---

## 🔗 STEP 4 — Create Table Relationships (Data Model)

1. Click **Model view** (icon on left sidebar — looks like 3 boxes connected)
2. You will see all 11 tables. Create these relationships by dragging columns:

| From (Many side) | Column | To (One side) | Column | Cardinality |
|-----------------|--------|---------------|--------|-------------|
| subscriptions | customer_id | customers | customer_id | Many-to-One |
| billing | customer_id | customers | customer_id | Many-to-One |
| complaints | customer_id | customers | customer_id | Many-to-One |
| support_tickets | customer_id | customers | customer_id | Many-to-One |
| retention_campaigns | customer_id | customers | customer_id | Many-to-One |
| contracts | customer_id | customers | customer_id | Many-to-One |
| network_quality | city_id | cities | city_id | Many-to-One |
| subscriptions | plan_id | plans | plan_id | Many-to-One |
| customers | plan_id | plans | plan_id | Many-to-One |
| customers | state_id | states | state_id | Many-to-One |
| cities | state_id | states | state_id | Many-to-One |
| customers | city_id | cities | city_id | Many-to-One |

**How to create a relationship:**
- In Model view, drag `subscriptions[customer_id]` and drop it onto `customers[customer_id]`
- A line appears — double-click it to verify it says "Many to One (*:1)"

---

## 📐 STEP 5 — Create DAX Measures

1. Click on the **customers** table (in the Fields pane on the right)
2. Click **Home → New Measure**
3. Type each formula below, press Enter, then repeat

### Core Measures

```dax
Total Customers = COUNTROWS(customers)
```

```dax
Active Customers = 
CALCULATE(COUNTROWS(customers), customers[customer_status] = "Active")
```

```dax
Churned Customers = 
CALCULATE(COUNTROWS(customers), customers[customer_status] = "Churned")
```

```dax
Churn Rate % = 
DIVIDE([Churned Customers], [Total Customers]) * 100
```

```dax
Retention Rate % = 100 - [Churn Rate %]
```

### Revenue Measures

```dax
MRR = 
CALCULATE(
    SUM(subscriptions[monthly_charge_inr]),
    subscriptions[subscription_status] = "Active"
)
```

```dax
ARPU = DIVIDE([MRR], [Active Customers])
```

```dax
Revenue Lost Monthly = 
CALCULATE(
    SUM(subscriptions[monthly_charge_inr]),
    customers[customer_status] = "Churned"
)
```

### Support Measures

```dax
FCR Rate % = 
DIVIDE(
    CALCULATE(COUNTROWS(support_tickets), support_tickets[first_contact_resolution] = "Yes"),
    COUNTROWS(support_tickets)
) * 100
```

```dax
Avg Resolution Hours = 
AVERAGEX(
    FILTER(support_tickets, support_tickets[status] = "Resolved"),
    support_tickets[resolution_hours]
)
```

### Contract & Tenure Measures

```dax
Contract Renewal Rate % = 
DIVIDE(
    CALCULATE(
        COUNTROWS(contracts),
        contracts[renewal_status] IN {"Renewed", "Auto-Renewed"}
    ),
    CALCULATE(
        COUNTROWS(contracts),
        contracts[renewal_status] IN {"Renewed", "Auto-Renewed", "Not Renewed", "Cancelled"}
    )
) * 100
```

```dax
Avg Tenure Active = 
AVERAGEX(
    FILTER(customers, customers[customer_status] = "Active"),
    customers[tenure_months]
)
```

```dax
Avg Tenure Churned = 
AVERAGEX(
    FILTER(customers, customers[customer_status] = "Churned"),
    customers[tenure_months]
)
```

---

## 🖥️ STEP 6 — Build the 5 Dashboard Pages

### How to add a new page:
Click the **"+"** button at the bottom of the canvas

---

### PAGE 1 — Executive Overview

**Visuals to add:**

| Visual Type | Fields | Purpose |
|------------|--------|---------|
| Card | [Total Customers] | Show 19,000 |
| Card | [Churn Rate %] | Show 18.45% |
| Card | [MRR] | Show Rs1.38 Cr |
| Card | [Revenue Lost Monthly] | Show Rs24L |
| Line Chart | X: acquisition_date (Month), Y: [Churned Customers] | Monthly churn trend |
| Donut Chart | Legend: customer_status, Values: [Total Customers] | Active vs Churned split |

**How to add a Card:**
1. Click **Visualizations pane → Card icon**
2. Drag the measure (e.g., [Total Customers]) into the **Fields** well
3. Format: Home → Format → Data label → font size 24, bold

---

### PAGE 2 — Customer & Segment Analysis

| Visual Type | Fields | Purpose |
|------------|--------|---------|
| Bar Chart | Axis: customer_segment, Values: [Churn Rate %] | Churn by segment |
| Bar Chart | Axis: tenure_months (binned), Values: [Churned Customers] | Churn by tenure |
| Bar Chart | Axis: plan_name (from plans), Values: [ARPU] | ARPU by plan |
| Table | customer_id, customer_name, tenure_months, customer_segment | Top at-risk details |

**How to bin tenure:**
- Right-click `tenure_months` in Fields → **New Group**
- Set bin size to 12 (12-month bands)

---

### PAGE 3 — Service & Support Analysis

| Visual Type | Fields | Purpose |
|------------|--------|---------|
| Gauge | Value: [FCR Rate %], Max: 100, Target: 78 | FCR vs target |
| Gauge | Value: [Avg Resolution Hours], Max: 48, Target: 24 | Resolution time vs target |
| Bar Chart | Axis: complaint_type, Values: COUNTROWS(complaints) | Complaints by category |
| Scatter Chart | X: unresolved_complaints count, Y: [Churn Rate %] | Complaints vs churn |

---

### PAGE 4 — Regional Analysis

| Visual Type | Fields | Purpose |
|------------|--------|---------|
| Bar Chart (H) | Axis: state_name (from states), Values: [Churned Customers] | Top states by churn |
| Map (Filled Map) | Location: state_name, Color: [Churn Rate %] | India churn map |
| Bar Chart | Axis: city_tier, Values: [ARPU] | ARPU by city tier |
| Bar Chart | Axis: state_name, Values: AVG(network_quality[dropped_call_rate]) | Network quality by state |

**For the map:** Click **Visualizations → Filled Map** → Drag `state_name` to Location field

---

### PAGE 5 — Campaigns & Revenue

| Visual Type | Fields | Purpose |
|------------|--------|---------|
| Bar Chart | Axis: campaign_type, Values: [Retained Customers] | Campaign effectiveness |
| Donut Chart | Legend: retained_flag, Values: COUNTROWS(retention_campaigns) | Retained vs not |
| Card | [MRR] | Monthly recurring revenue |
| Card | [Revenue Lost Monthly] | Revenue at risk |
| Line Chart | X: Month, Y: [MRR] | MRR trend over time |

---

## 💾 STEP 7 — Save the Dashboard

1. Click **File → Save As**
2. Navigate to: `d:\DOWNLOADS\ec4aeca2a8032be0347eb12ca3d29c96\NexaTel_Customer_Churn_Analytics\dashboard\`
3. File name: `Phase4_Dashboard_IshitaPrasad`
4. Click **Save**

> This saves as `.pbix` format automatically.

---

## ✅ Phase 4 Checklist

- [ ] All 11 CSVs imported
- [ ] Date columns converted to Date type
- [ ] All 12 relationships created in Model view
- [ ] All 13 DAX measures created
- [ ] Page 1 — Executive Overview built
- [ ] Page 2 — Customer & Segment Analysis built
- [ ] Page 3 — Service & Support Analysis built
- [ ] Page 4 — Regional Analysis built
- [ ] Page 5 — Campaigns & Revenue built
- [ ] Dashboard saved as `Phase4_Dashboard_IshitaPrasad.pbix`
- [ ] Management Report: `Phase4_Report_IshitaPrasad.docx` ✅ (already created!)

---

## 🎓 Interview Prep — Power BI Questions

**Q: What is a DAX measure vs a calculated column?**
> A measure is calculated at query time (dynamic — changes with filters). A calculated column is computed row-by-row at refresh time and stored in memory. Use measures for aggregations (like Churn Rate), calculated columns for row-level logic.

**Q: What is a star schema?**
> A data model with one central fact table (e.g., subscriptions) surrounded by dimension tables (customers, plans, states). It's efficient for BI tools and is what we built here with customers at the centre.

**Q: How did you calculate churn rate?**
> Snapshot churn = Churned customers / Total customers. Monthly churn = reconstructed from acquisition_date and churn_date to calculate how many customers left each calendar month divided by that month's active count.

**Q: Why use DIVIDE() instead of / in DAX?**
> DIVIDE handles division by zero gracefully (returns BLANK or a custom value). The / operator throws an error if the denominator is 0, which breaks visuals when filters reduce the data to zero rows.
