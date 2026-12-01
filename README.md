# 🚚 LaDe Last-Mile Delivery Operations Performance Dashboard (PostgreSQL & Power BI)

**An end-to-end last-mile logistics analytics solution transforming 1.48 million Shanghai delivery records into interactive operational audits, exception tracking, and dynamic recommendations using PostgreSQL, Power Query, Power BI, and DAX.**

<img width="1322" height="745" alt="Logistics Operations Overview" src="https://github.com/user-attachments/assets/df1c46d0-915d-4a76-967e-e9686d412f1a" />


---

# 📖 Project Overview

Last-mile delivery networks generate massive volumes of timestamped operational data every day, yet raw delivery logs rarely reveal where bottlenecks, extreme delays, or data-integrity anomalies are concentrated.

This project demonstrates an end-to-end Business Intelligence workflow, using **PostgreSQL** for data preparation and analytical views, and **Power BI** for Star Schema modeling, advanced DAX, and interactive reporting; to analyze the **LaDe Shanghai last-mile delivery dataset** across **1,483,748 reporting-period deliveries** (May 1 – October 31, 2022).

The interactive report consists of four integrated pages:

* **Logistics Operations Overview:** Executive KPIs, monthly volume/duration trends, day-of-week demand, and operational highlights
* **Regional & Courier Performance:** Granular regional scorecards, workload concentration, and courier-level volume and delay rankings
* **Delivery Quality & Exceptions:** Duration-band distributions, extreme-delay trends, zero-minute scan audits, and an isolated **November Carry-over Deliveries** investigation
* **Actionable Recommendations & Insights:** Filter-aware executive narratives and a **Priority Action Watchlist** featuring custom SVG status badges

---

# 🎯 Business Objective

Design an interactive operational audit dashboard that enables logistics managers to monitor:

* Overall delivery volume and seasonal growth
* Typical (Median) vs. upper-tail (P95) delivery durations
* Regional and courier workload distribution
* Later-day delivery rates and extreme-delay bottlenecks (>1,000 minutes)
* Telemetry and scan-integrity anomalies (zero-minute deliveries)
* Cross-month carry-over deliveries accepted in late October and completed in November

while automatically translating active filter selections into prioritized, actionable interventions.

---

## 🌐 Explore the Interactive Dashboard

You can interact with the live report directly via the **Power BI Service** by scanning the QR code below. Screenshots of the Power BI analysis and selected PostgreSQL query snippets are also included in this repository for quick review.<br>

<img width="190" height="217" alt="Power BI Service QR Code" src="https://github.com/user-attachments/assets/09e984d9-4da7-4347-980b-bfe2e98055ea" />


> **Note:** Use the live Power BI Service link to interact with synced Region, Courier, and Date slicers, dynamic chart titles, and the Priority Action Watchlist directly in your browser; no desktop download required.
---

## 📂 Data Source

**Dataset:** LaDe (Last-Mile Delivery) – Shanghai Delivery Dataset (`delivery_sh.csv`)

**Scope:**
* **Full Dataset:** 1,483,864 records
* **Reporting Period:** May 1 – October 31, 2022 (1,483,748 completed deliveries across 52 regions and 1,733 couriers)
* **Carry-over Population:** 116 records accepted between October 25 and October 31, 2022, and delivered in November 2022 (isolated for separate investigation)

---

# ❓ Business Questions Answered

The dashboard was built around operational investigation rather than static reporting.

### Operations & Demand
* How did delivery volume scale across the May - October 2022 reporting period?
* Is delivery demand concentrated on specific days of the week or uniform across the week?

### Speed & Tail-End Reliability
* How do typical delivery times (Median) compare against extreme upper-tail delays (P95 and Average)?
* Did delivery turnaround times improve as monthly order volume scaled?

### Regional & Courier Performance
* Which regions and couriers carry the highest operational workload?
* Are delays spread evenly across the network, or concentrated among specific regions and couriers?

### Delivery Quality & Data Integrity
* How prevalent are later-day deliveries and extreme delays exceeding 1,000 minutes?
* How many zero-minute deliveries exist, and where should telemetry/batch-scanning audits focus?
* What characterizes the 116 October-accepted orders that carried over into November?

---

# 📊 Dashboard Features

## Executive KPIs

* **Total Deliveries:** 1,483,748
* **Median Delivery Time:** 72 mins
* **P95 Delivery Time:** 322 mins
* **Later-day Delivery Rate:** 0.41% (6,058 trips)
* **Unique Couriers:** 1,733
* **Zero-Minute Deliveries:** 3,148 (0.21%)
* **Deliveries Over 1,000 Minutes:** 5,341 (0.36%)

---

## Interactive Filters (Synced Across Pages)

* **Date Range** (`May 1, 2022 – October 31, 2022`)
* **Region ID** (`Dim_Region`)
* **Courier ID** (`Dim_Courier`)

---

## Visualizations & Dynamic Intelligence

* **Dynamic Narrative Titles:** Every chart title and recommendation card updates automatically to reflect the active slicer context (network-wide, multi-region, single-region, or targeted single-courier audit).
* **Custom SVG Status Badges:** Cylindrical, color-coded status pills (`ACTION REQUIRED`, `UNDER REVIEW`, `MONITORING`) rendered natively inside the Priority Action Watchlist table via DAX Image URLs.
* **Isolated Carry-over Section:** Dedicated November carry-over KPIs separated from May - October completion metrics so carry-over orders are never misread as November demand.

---

# 🛠 Technical Stack

| Tool | Purpose |
| --- | --- |
| **PostgreSQL** | Raw data ingestion (`delivery_sh_raw`), cleaning (`delivery_sh_clean`), feature engineering, and analytical views |
| **Power Query (M)** | Dimension table creation (`Dim_Region`, `Dim_Courier`) and data standardization |
| **Power BI Desktop** | Star Schema data modeling and interactive 4-page dashboard development |
| **DAX** | Reporting-period KPIs, dynamic narrative titles, filter-aware recommendations, and SVG pill generation |
| **SVG (Inline Data URLs)** | Custom cylindrical status badges with embedded sort keys inside native Power BI tables |

---

# 🗂 Data Model

The dashboard uses a **Star Schema** in Power BI designed around clean one-to-many (`1 -> *`) single-direction relationships.

<img width="1606" height="711" alt="Data Model" src="https://github.com/user-attachments/assets/c1c79e7d-69ad-49c5-9dde-0455a7d3ba54" />


### Fact & Analytical Tables
* `public delivery_analysis_base`: Primary delivery-level fact table (1.48M+ rows)
* `public carryover_deliveries_november_2022`: Dedicated 116-row carry-over view linked via `order_id` (`1:1`)
* `Priority Watchlist`: Aggregated entity-level watchlist (Regions & Couriers) ranked by SLA impact

### Dimension & Organization Tables
* `DateTable`: Marked Date table (`May 1 – Nov 30, 2022`) linked to `delivery_date`
* `Dim_Region`: Unique region lookup table (52 regions) built in Power Query
* `Dim_Courier`: Unique courier lookup table (1,733 couriers) built in Power Query
* `KPI Measures`: Dedicated measure container for organized DAX governance

---

# 🧹 Data Quality Assessment

Before building visuals, the dataset was audited in PostgreSQL to validate completeness and boundary rules.

### Findings
* **No nulls or duplicates** were found in required order IDs or timestamps, and **no negative delivery durations** existed.
* **Year Standardization:** Source timestamp strings lacked a 4-digit year; the SQL cleaning pipeline explicitly standardized timestamps to `2022`.
* **116 November Carry-over Records:** Orders accepted in late October (Oct 25 - 31) but delivered in November were retained for traceability and isolated from May - October reporting KPIs.
* **3,148 Zero-Minute Deliveries (0.21%):** Identical accept and delivery timestamps were preserved as telemetry/batch-scanning investigation candidates rather than deleted as assumed errors.
* **Extreme Durations:** 5,341 May - October deliveries exceeded 1,000 minutes (5,457 in the full dataset, max 47,739 minutes). These were retained for exception analysis, prompting the use of **Median** and **P95** alongside **Average** duration.

---

# ⚠ Challenges & Solutions

## Challenge 1
**Disconnected SQL aggregate views prevented slicers from filtering visuals consistently.**

### Solution
Instead of forcing ambiguous many-to-many relationships onto summary views, visuals were rebuilt directly on top of the granular `public delivery_analysis_base` fact table connected to Power Query dimension tables (`Dim_Region`, `Dim_Courier`, and `DateTable`).

---

## Challenge 2
**Visual-level Top 10 filters distorted dynamic chart titles.**

### Solution
When counting active regions inside a Top 10 Courier bar chart, `DISTINCTCOUNT` on the fact table only counted regions belonging to those 10 couriers. Counting active regions from `Dim_Region` instead ensured dynamic titles always reflected the true slicer state.

---

## Challenge 3
**Native Power BI tables do not support rounded pill badges or custom severity sorting on image measures.**

### Solution
Built a DAX **Image URL** measure (`Status Pill SVG`) that renders crisp cylindrical SVG badges (`rx="14"`) and injects an invisible sort prefix (`id='1'`, `id='2'`, `id='3'`) at the start of the SVG string—locking `ACTION REQUIRED` to the top, followed by `UNDER REVIEW` and `MONITORING`.

---

# 📈 Key Findings & Recommendations

### **1. Scaling Volume & Turnaround Efficiency**
**Finding:** Monthly volume grew **18x** from **20,913** deliveries in May 2022 to **376,266** in October 2022, while median delivery time dropped **38%** (from **112 mins** in May to **69 mins** in October). Demand remained uniform across days of the week, peaking slightly on Sundays (**14.8%**).

**Recommendation:** Maintain current baseline shift scheduling across the week while planning hub capacity around sustained month-over-month volume growth.

---

### **2. Network-Wide SLA vs. Concentrated Tail Risk**
**Finding:** Overall same-day completion is strong at **99.59%** (**0.41%** later-day rate; **6,058** trips), with a **72-minute** median and **322-minute** P95. However, extreme delays (**1,000+ mins**) spiked sharply in **September 2022** (**2,051** incidents) and **October 2022** (**1,583** incidents).

**Recommendation:** Separate long-haul or multi-day parcels from standard same-day dispatch queues and review afternoon hub congestion and end-of-shift handoffs.

---

### **3. Extreme Outlier Concentration (Region 6 & Courier 2130)**
**Finding:** **Courier 2130** (operating exclusively in **Region 6**) completed **5,370** trips but recorded **3,053 later-day deliveries** (**56.85%** later-day rate), a **1,190-minute** median, and a **4,121-minute** P95; accounting for **63.9%** of all late trips network-wide and **97.9%** of late trips in Region 6.

**Recommendation:** Prioritize immediate operational audit of **Courier 2130** and **Region 6**, reviewing scan-out compliance, route load, and batching delays—rather than applying broad network-wide policy changes.

---

### **4. High-Volume Benchmark Operations**
**Finding:** **Region 42** handled the highest workload (**65,045** deliveries across 43 couriers) while maintaining a tight **58-minute** median, **151-minute** P95, and **0.02%** later-day rate. **Courier 1512** led individual volume (**7,336** trips in Region 9) with only **1** later-day delivery, though a **601-minute** P95 warrants tail-end review.

**Recommendation:** Use **Region 42** as an operational benchmark for high-volume hub workflows and cross-train single-zone peak couriers to build overflow coverage.

---

### **5. November Carry-over Concentration**
**Finding:** Of the **116** October-accepted orders completed in November (median **3,023 mins / ~50.4 hrs**; **41** trips exceeding 5,000 mins), **94 deliveries (81%)** originated from **Region 6 / Courier 2130**.

**Recommendation:** Audit month-end backlog clearance and late-October dispatch handoffs in Region 6 to eliminate multi-day carry-over queues.

---

### **6. Telemetry & Scan Integrity**
**Finding:** **3,148** deliveries (**0.21%**) recorded a **0-minute** duration (identical accept and delivery timestamps).

**Recommendation:** Flag batch-scanned or delayed-sync orders for supervisor review to ensure GPS acceptance and completion timestamps log accurately in real time.

---

# 📂 Repository Structure

```text
lade-last-mile-delivery-analytics
│
├── README.md
├── LICENSE
│
└── Images
    ├── 01_Logistics_Operations_Overview.png
    ├── 02_Regional_and_Courier_Performance.png
    ├── 03_Delivery_Quality_and_Exceptions.png
    ├── 04_Actionable_Recommendations_and_Insights.png
    ├── 05_Data_Model.png
    ├── 06_SQL_Query_Highlights.png
    └── Dashboard_QR_Code.png
```

---
# 👩‍💻 About the Author

**Ijeoma Lorretta, Anya**

Operations & Data Analyst

I enjoy transforming operational data into meaningful insights that support better business decisions. My interests include logistics analytics, supply chain performance, business intelligence, and dashboard design.

**Connect with me:**

* **LinkedIn:** https://www.linkedin.com/in/ijeoma-lorretta-anya
* **GitHub:** https://github.com/LiaBfab

---

# ⭐ If you found this project useful...

If you found this project interesting or helpful, consider giving the repository a **⭐ Star** or connecting with me on LinkedIn.
