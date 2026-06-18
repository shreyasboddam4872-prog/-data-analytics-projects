# Data Analytics Projects

A collection of data analytics projects covering Python-based EDA, transaction data analysis, Power BI dashboarding, and Excel-based economic indicator analysis. Each project demonstrates a different stage of the analytics workflow — from raw data cleaning and feature engineering to dashboard design and inflation analysis.

## Tech Stack

`Python` · `Pandas` · `NumPy` · `Matplotlib` · `Seaborn` · `Power BI` · `Excel`

## Projects

| # | Project | Tools | File |
|---|---------|-------|------|
| 1 | PhonePe Pulse Transaction Analysis | Python, Pandas, Seaborn | `phonepay(project)using_python (1).ipynb` |
| 2 | Superstore Sales & Customer EDA | Python, Pandas, Seaborn | `python-eda-project.ipynb` |
| 3 | E-commerce Sales Dashboard | Power BI | `powerbi dashboard on e commerece.pbix` |
| 4 | India CPI Inflation Analysis | Excel | `shreyas 's cpi answers.xlsx` |

---

## 1. PhonePe Pulse Transaction Analysis

Analysis of PhonePe's public transaction dataset (Q1 2018–Q2 2021), covering state and district-level digital payment activity across India.

**Process**
- Loaded and inspected 5 related sheets (state transactions, transaction-type split, device data, district transactions, district demographics) from a single multi-sheet Excel source using `pandas`
- Ran structural checks (`.head()`, `.tail()`, `.describe()`) and calculated missing-value percentages across all 5 datasets to assess data quality before analysis
- Aggregated state-level transaction volume and value, and identified the most frequent transaction type per state per quarter
- Cross-validated district-level aggregates against state-level totals to catch inconsistencies between granular and rolled-up data
- Engineered a **User-to-Population Ratio** metric by merging transaction data with district demographics to compare digital adoption relative to population
- Calculated the correlation between population density and transaction volume
- Computed device brand usage ratios per state and Average Transaction Value (ATV) rankings
- Built 7+ visualizations (dual-axis time series, pie chart, bar charts, scatter plot) to communicate trends and closed with a written insights summary

**core-customizations **
- Analyzed PhonePe Pulse transaction data (Q1 2018–Q2 2021) spanning 5 linked datasets across Indian states and districts using Python (Pandas, Seaborn, Matplotlib)
- Performed data quality validation by cross-checking district-level aggregates against state-level totals to identify discrepancies
- Engineered custom metrics (User-to-Population Ratio, Average Transaction Value) to surface state-level digital payment adoption trends
- Built 7+ visualizations to communicate transaction trends, device brand distribution, and demographic correlation with payment volume
- Delivered insights on regional payment growth and device-specific optimization opportunities

---

## 2. Superstore Sales & Customer EDA

End-to-end exploratory data analysis on a retail sales dataset, covering the full pipeline from raw CSV to a multi-section analytical dashboard.

**Process**
- Loaded raw sales data, identified and removed duplicate records
- Standardized inconsistent date formats across `Order Date` and `Ship Date`, and flagged mismatches between order ID year and order date year
- Built a missing-value imputation strategy: derived `Days to Ship` to back-fill missing `Ship Mode`, and used median imputation for missing `Quantity` (with documented rationale for choosing median over mean)
- Applied PII-safe data handling — dropped raw `Customer Name`, replaced it with masked initials, and standardized `Postal Code` to a consistent 5-character string format
- Cleaned inconsistent categorical data by mapping state abbreviations to full names
- Engineered 8+ derived features: `Original Price`, `Total Sales`, `Total Profit`, `Discount Price`, `Shipping Urgency` (categorical bucket from shipping days), `Days Since Last Order`, and customer-level aggregated totals merged back into the main dataset
- Detected and capped outliers across 9 numeric columns using a 3×IQR method (chosen over the standard 1.5×IQR to avoid over-flagging in a high-variance dataset)
- Segmented customers into sales/profit quintiles and cross-analyzed performance across product categories, shipping modes, regions, and time, producing 15+ charts and pivot tables (heatmaps, violin plots, time series, YoY growth charts)

** implementation of eda-tech-stack**
- Conducted end-to-end EDA on a retail sales dataset using Python (Pandas, NumPy, Matplotlib, Seaborn) — covering cleaning, imputation, feature engineering, and visualization.
- Designed a missing-value imputation strategy combining derived fields and statistically justified methods to preserve data integrity
- Engineered 8+ derived features (Total Sales, Total Profit, Shipping Urgency, Days Since Last Order, customer-level aggregates) to support deeper segmentation
- Implemented outlier handling using a 3×IQR capping method across 9 numerical metrics, with documented statistical rationale
- Segmented customers into sales/profit quintiles and produced 15+ visualizations and pivot tables analyzing regional, seasonal, and shipping-mode performance



## 3. E-commerce Sales Dashboard (Power BI)

A one-page interactive Power BI report connecting `Products` and `Orders` data tables to track e-commerce performance.

**Process**
- Modeled relationships between `Products` and `Orders` tables to support cross-filtering
- Built a donut chart showing product-wise total sales (revenue) and a pie chart showing customer distribution by location
- Added a stacked area chart to visualize monthly revenue performance trends over time
- Added KPI cards for at-a-glance performance tracking
- Implemented a slicer and action button for interactive, self-service filtering

**core-visualizations **
- Designed an interactive Power BI dashboard connecting Products and Orders tables to track e-commerce sales performance
- Built a one-page report featuring a donut chart for product-wise revenue, a pie chart for geographic customer distribution, a stacked area chart for monthly revenue trends, and KPI cards for key metrics
- Implemented slicers and action buttons to enable dynamic, self-service filtering for business stakeholders

---

## 4. India CPI Inflation Analysis (Excel)

Analysis of India's Consumer Price Index (CPI) data (2013–2023) across Rural, Urban, and Combined sectors, broken down into 26 expenditure sub-categories.

**Process**
- **Basket weight analysis** — calculated each broad expenditure category's percentage contribution to the overall CPI using official category weights (e.g. Food & Beverages contributing the largest share of the index)
- **YoY trend analysis** — computed annual average CPI values and Year-over-Year inflation percentages across a multi-year span
- **MoM inflation analysis** — calculated Month-over-Month inflation rates for the Food & Beverages category
- **Pre- vs post-COVID comparison** — segmented the dataset by COVID period and compared average inflation trends across 5 major expenditure categories (Food, Health, Fuel, Transport, Household Goods) to assess pandemic-driven price shifts
- **Category-specific seasonal analysis** — examined monthly price movement patterns for the Oils & Fats category

**key-points**
- Analyzed 10 years (2013–2023) of India's CPI data across Rural, Urban, and Combined sectors and 26 expenditure sub-categories using Excel
- Performed a weighted basket-contribution analysis to identify the dominant drivers of overall CPI movement
- Calculated Year-over-Year and Month-over-Month inflation rates using time-series formulas across a decade of monthly data
- Conducted a pre- vs post-COVID comparative inflation analysis across 5 major expenditure categories to quantify pandemic-driven price shifts
- Performed category-specific seasonal trend analysis to identify monthly price volatility patterns
