# BlinkIT Grocery Sales Analysis Dashboard

![Microsoft Excel](https://img.shields.io/badge/Tool-Microsoft%20Excel-217346?logo=microsoft-excel&logoColor=white)
![Domain](https://img.shields.io/badge/Domain-Retail%20Analytics-0A7EA4)
![Project](https://img.shields.io/badge/Project-Data%20Analytics-blue)

An Excel-based retail analytics project designed to explore grocery sales performance across product categories, fat content, outlet types, outlet sizes, location tiers, and outlet establishment years. The workbook contains a dashboard, a source-data worksheet, and supporting KPI and summary tables.

## Table of Contents

- [Project Overview](#project-overview)
- [Business Problem](#business-problem)
- [Project Objectives](#project-objectives)
- [Tools and Techniques](#tools-and-techniques)
- [Dataset Description](#dataset-description)
- [Dashboard Preview](#dashboard-preview)
- [Dashboard and Analysis](#dashboard-and-analysis)
- [Key Metrics in the Dashboard](#key-metrics-in-the-dashboard)
- [Key Findings](#key-findings)
- [Data Quality Note](#data-quality-note)
- [Repository Structure](#repository-structure)
- [How to Use](#how-to-use)
- [Skills Demonstrated](#skills-demonstrated)
- [Author](#author)

## Project Overview

Retail businesses need to understand which products and outlet segments contribute to sales, and how performance differs across locations and store formats. This project uses Microsoft Excel to organize and summarize grocery sales records and present selected metrics through a dashboard.

The workbook includes **8,523 item records** in its `BlinkIT Grocery Data` worksheet and 12 fields covering product attributes, outlet information, item visibility, sales, and ratings.

## Business Problem

Grocery retailers need visibility into questions such as:

- Which product categories generate the highest sales?
- How do sales differ between Low Fat and Regular products?
- Which outlet types contribute the most to total sales?
- How does outlet location tier relate to sales performance?
- How do outlet size and establishment year compare?
- What are the average sales and ratings across the dataset?

This dashboard provides a consolidated view of these measures to support sales exploration and business discussion. It is a descriptive analytics project and does not establish why one product or outlet segment performs better than another.

## Project Objectives

1. Summarize overall grocery sales performance.
2. Compare sales across product fat-content categories.
3. Analyze sales by item type and product category.
4. Compare sales across different outlet types.
5. Examine sales by outlet size and location tier.
6. Explore sales by outlet establishment year.
7. Present key metrics and comparisons in an Excel dashboard.

## Tools and Techniques

**Tool identified in the supplied project file:** Microsoft Excel.

Workbook elements identified during inspection:

- Structured source-data worksheet
- KPI calculations and supporting summary tables
- Excel charts and dashboard visualizations
- Category-wise and outlet-wise sales comparisons

> The workbook was inspected as an Excel file. This README does not claim the use of SQL, Python, Power BI, Power Query, or Power Pivot because those workflows are not evidenced in the supplied file.

## Dataset Description

The `BlinkIT Grocery Data` worksheet contains **8,523 records** and the following 12 fields:

| Field | Description |
|---|---|
| Item Fat Content | Fat-content classification of the item |
| Item Identifier | Unique item code |
| Item Type | Grocery product category |
| Outlet Establishment Year | Year the outlet was established |
| Outlet Identifier | Outlet code |
| Outlet Location Type | Outlet location tier |
| Outlet Size | Outlet size classification |
| Outlet Type | Outlet format |
| Item Visibility | Item visibility value |
| Item Weight | Recorded item weight |
| Sales | Sales value for the item |
| Rating | Recorded item rating |

### Dataset snapshot

- Records: **8,523**
- Fields: **12**
- Product categories: **16**
- Outlet types: **4**
- Outlet location tiers: **3**
- Unique outlet identifiers: **10**
- Missing values in `Item Weight`: **1,463**

## Dashboard Preview

![BlinkIT Grocery Sales Dashboard](screenshots/dashboard-preview.png)

*Snapshot of the Excel dashboard displaying grocery sales KPIs and comparisons across product categories and outlet segments.*

> Save your dashboard screenshot in the repository as `screenshots/dashboard-preview.png`, or update the image path above to match the actual screenshot filename.

## Dashboard and Analysis

The workbook contains three worksheets:

| Worksheet | Role |
|---|---|
| `DashBoard` | Main dashboard containing eight charts |
| `Data Design` | KPI calculations and supporting summary tables |
| `BlinkIT Grocery Data` | Source grocery item records |

The `Data Design` worksheet includes summaries for:

- Total sales, average sales, number of items, and average rating
- Sales by item fat content
- Sales by outlet size
- Average sales by outlet type
- Sales by outlet location tier
- Total sales by outlet type
- Fat-content sales across outlet location tiers
- Sales by item type
- Sales by outlet establishment year
- Item count by outlet type

## Key Metrics in the Dashboard

The following values are read from the supplied `Data Design` worksheet:

| Metric | Value shown in workbook |
|---|---:|
| Total sales | 1,201,681.49 |
| Average sales | 140.99 |
| Number of items | 8,523 |
| Average rating | 3.97 |

*The workbook does not specify a currency for the Sales field, so no currency symbol is assumed.*

## Key Findings

Based on the summary tables in the supplied workbook:

1. **Fruits and Vegetables** recorded the highest sales among item types, at approximately **178,124.08**.
2. **Snack Foods** ranked second among item types, at approximately **175,433.92**.
3. **Supermarket Type1** recorded the highest total sales among outlet types, at approximately **787,549.89**.
4. **Tier 3** outlets recorded the highest sales among location tiers, at approximately **472,133.03**.
5. **Low Fat** products contributed approximately **776,319.69** in sales, compared with approximately **425,361.80** for Regular products.
6. The **2018 establishment-year group** recorded the highest sales in the year-wise summary, at approximately **204,522.26**.

These are descriptive findings from the workbook's saved summary tables. They do not establish the causes of sales differences.

## Data Quality Note

The supplied source worksheet contains a few data-quality observations that should be considered before further analysis:

- The `Item Weight` field contains **1,463 blank values**.
- The `Item Fat Content` field contains inconsistent capitalization, including `Low Fat` and `low fat`.

The `Data Design` worksheet reports Low Fat and Regular sales summaries. The source data also contains lowercase `low fat` entries, so standardizing category labels would help ensure consistent grouping if the source data is cleaned and the summaries are rebuilt.

This README documents the workbook as supplied. It does not claim that missing item weights or inconsistent labels have already been corrected.

## Repository Structure

Suggested GitHub repository layout:

```text
blinkit-grocery-data-analysis/
│
├── README.md
├── BlinkIT Grocery Data Excel.xlsx
└── screenshots/
    └── dashboard-preview.png
```

## How to Use

1. Download or clone this repository.
2. Open the Excel workbook in Microsoft Excel.
3. Review the `BlinkIT Grocery Data` worksheet to understand the source fields.
4. Review `Data Design` for KPI calculations and supporting summary tables.
5. Open the `DashBoard` worksheet to explore the visual summaries.
6. Review the data-quality observations before using the figures for further analysis.

## Skills Demonstrated

- Retail and grocery sales data exploration
- Spreadsheet-based data analysis
- KPI calculation and interpretation
- Category-wise sales analysis
- Outlet and location performance analysis
- Data visualization
- Dashboard presentation
- Data quality awareness

## Author

**Ashutosh Purkar**

Aspiring Data Analyst | B.Pharm Student

- GitHub: [Aashu18102005](https://github.com/Aashu18102005)
- LinkedIn: [Ashutosh Purkar](https://www.linkedin.com/in/ashutosh-purkar-3a3340270/)

---

*This project is intended for learning and portfolio demonstration. The dataset is used for descriptive sales analysis; conclusions should be limited to the fields and summaries available in the workbook.*
