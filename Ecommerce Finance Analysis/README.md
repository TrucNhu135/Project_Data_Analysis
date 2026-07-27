# 🛒 G-Store | E-Commerce Performance & Analytics Dashboard

An end-to-end Power BI analytics project designed to evaluate e-commerce business performance, user conversion behavior, traffic acquisition efficiency, and product/refund quality for **G-Store**.

---

## 📌 Executive Summary

This dashboard provides executive leadership and marketing teams with actionable insights into revenue growth, sales funnels, acquisition channels, and product quality issues. By analyzing customer touchpoints from initial visit to final purchase and refund request, this project identifies critical operational bottlenecks and delivers high-impact strategic recommendations.

---

## 📊 Key Dashboard Pages & Features

### 1. 📈 Executive Overview
- **High-Level Metrics:** Total Revenue ($1.94M), Total Orders (32K), Total Sessions (473K), and Average Order Value ($59.99).
- **Monthly Performance:** Visualizes monthly session volume alongside conversion rate trends.
- **Top Products:** Highlights best-selling items such as *The Original Mr. Fuzzy* ($1,211.1K revenue) and *The Forever Love Bear*.
- **Operational Health Monitor:** Tracks overall refund rate (5.36%), repeat session rate (16.61%), and device conversion disparity (Desktop 8.50% vs. Mobile 3.09%).

### 2. 🚀 Traffic and Acquisition Analysis
- **Paid vs. Organic Traffic:** Analysis of 473K Paid Sessions vs. 83K Organic Sessions.
- **Source Matrix & Performance:** Evaluates performance across channels (`gsearch`, `bsearch`, `socialbook`, and `NULL`).
- **Top Channel:** `gsearch` drives the majority of acquisition volume (~1.276M sessions/pageviews).
- **Device Breakdown:** Identifies that **73.34%** of traffic originates from Desktop vs. **26.66%** from Mobile.

### 3. 🔄 Conversion Funnel & Web Behavior
- **Funnel Drop-off Analysis:** Tracks user progression through 6 key stages:
  1. *Landers / Home* (473K)
  2. *Products* (471K)
  3. *Cart* (95K)
  4. *Shipping* (64K)
  5. *Billing* (52K)
  6. *Order Confirmation* (32K)
- **Key Friction Metric:** Identifies a major **drop-off at the "Product-to-Cart" step** (only 36.35% conversion from product page to cart).

### 4. 📦 Product & Refund Quality
- **Quality Metrics:** Total Refund Amount ($85.34K), Overall Refund Rate (5.3%), Primary Product Revenue ($1.64M).
- **Margin vs. Refund Matrix:** Plots Gross Profit Margin against Refund Rate per item:
  - *The Birthday Sugar Panda:* High profit margin (65%), but highest refund risk (~6%).
  - *The Hudson River Mini Bear:* High profit margin (68%), low refund rate (<2%).
  - *The Original Mr. Fuzzy:* Lower margin (~60%), medium refund rate (~5.2%).

### 5. 💡 Strategic Recommendations
3-Pillar Optimization Strategy based on data insights:
1. **Mobile Experience & Checkout Optimization:** Address the 2.7x conversion gap between Desktop (8.50%) and Mobile (3.09%).
2. **Product Page Social Proof & Funnel Fix:** Mitigate the 79.8% drop between Product views and Cart additions by introducing reviews, trust badges, and prominent CTAs.
3. **Product Quality Audit & Portfolio Management:** Investigate Q3 supply chain spikes in refunds (reaching 9.5%) and audit vendor quality for *The Birthday Sugar Panda*.

---

## 🎯 Target Impact & Business Value

| Focus Area | Baseline Metric | Target Metric | Expected Outcome |
| :--- | :---: | :---: | :--- |
| **Mobile Conversion** | 3.09% | **5.50%** | ~2.7x Mobile conversion uplift |
| **Product-to-Cart Rate** | 36.35% | **45.0%** | ~100K additional product pageviews converted to cart |
| **Overall Refund Rate** | 5.36% | **4.00%** | ~$35K refund loss mitigated |
| **Total Revenue Impact** | - | - | **$150K – $250K Recovered Revenue** |

---

## 🛠️ Tech Stack & Tools Used

- **Business Intelligence:** Power BI Desktop / Power BI Service
- **Data Modeling:** DAX (Data Analysis Expressions), Star Schema Architecture
- **Data Transformation:** Power Query (ETL process, data cleansing, data type casting)
- **Design & UI/UX:** Custom Color Palettes, Slicers, Dynamic Tooltips, Navigation Menu Bar

---
![OverviewDashboard](./OverviewDashboard.png)
![Traffic&Acquisition](./Traffic%20and%20Acquisition.png)
![Funnel](./Funnel.png)
![Product&RefundQuality](./Product%20and%20Refund%20Quality.png)
![Recommendations](./Recommendation.png)