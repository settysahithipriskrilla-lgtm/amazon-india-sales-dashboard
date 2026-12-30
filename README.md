# Amazon India Sales Analytics Dashboard

An interactive 4-page Power BI sales analytics dashboard built to track revenue, profitability, order fulfillment, and regional performance for Amazon India using a custom **Dark Navy (`#232F3E`)** and **Amazon Orange (`#FF9900`)** theme.

**Author:** Sahithi Priskrilla Setty  
**Repository:** `amazon-india-sales-dashboard`

---

## Project Overview

This project analyzes Amazon India sales data to uncover revenue drivers, profit margins, order return/cancellation patterns, and payment method preferences across regions. The dashboard is structured into four focused report pages so stakeholders can move from high-level KPIs down to category, fulfillment, and regional insights.

### Repository Structure
- `data/Amazon Sales Data India.xlsx` — Original untouched dataset
- `dashboard/AMAZON_INDIA_DASHBOARD.pbix` — 4-page Power BI Desktop report
- `screenshots/` — Static PNG previews of all dashboard pages (`dashboard.png`, `02_category_product.png`, `03_order_status.png`, `04_payment_regions.png`)

---

## Dataset Details
- **Source File:** `data/Amazon Sales Data India.xlsx`[span_3](start_span)[span_3](end_span)
- **Scope:** Replace this line with your exact row count, column count, and date range from Excel before committing.

---

## Key Performance Indicators (KPIs)

| Metric | Value |
| :--- | :--- |
| **Total Sales** | ₹155.79M |
| **Total Profit** | ₹33.17M |
| **Profit Margin** | 21.29% |
| **Return Rate** | 4.85% |
| **Cancellation Rate** | 5.00% |

---

## Dashboard Pages & Previews

### 1. Overview
High-level executive summary featuring core KPI cards, sales and profit trends, and interactive slicers.

![Overview Dashboard](screenshots/dashboard.png)

### 2. Category & Product
Breakdown of revenue and profitability across product categories and top-performing items.

![Category & Product](screenshots/02_category_product.png)

### 3. Order Status
Analysis of delivered, returned, and cancelled orders to monitor fulfillment efficiency.

![Order Status](screenshots/03_order_status.png)

### 4. Payment & Regions
Distribution of payment methods and state/regional sales performance across India.

![Payment & Regions](screenshots/04_payment_regions.png)

---

## Key Findings
1. **Strong Overall Profitability:** The business generated **₹155.79M** in total sales and **₹33.17M** in profit, maintaining a healthy **21.29%** overall profit margin.
2. **Manageable Fulfillment Friction:** Return rate stands at **4.85%** and cancellation rate at **5.00%**, meaning nearly 1 in 10 orders does not complete as a final sale.
3. **Actionable Visibility Across Segments:** Separating the report into Category, Order Status, and Payment/Regional views highlights which product lines and payment channels contribute most to both revenue and order drop-offs.

## Recommendations
1. **Reduce the 5.00% Cancellation Rate:** Review checkout, delivery-delay, and Cash-on-Delivery confirmation steps to lower pre-delivery cancellations.
2. **Target the 4.85% Return Rate:** Audit the top returned product categories and improve sizing, product descriptions, and packaging quality checks.
3. **Double Down on High-Margin Categories & Regions:** Prioritize inventory and promotional spend on segments consistently performing above the **21.29%** profit margin benchmark.

---

## How to View
- **Quick Preview:** Browse all four dashboard screenshots directly above or inside the `screenshots/` folder
- **Interactive Report:** Download `dashboard/AMAZON_INDIA_DASHBOARD.pbix` and open it in **Power BI Desktop**
-
