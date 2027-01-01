---
layout: page
title: Logistics Analysis & Dashboard
description: SQL-driven exploratory data analysis and Tableau dashboard for food delivery operations.
img: #https://raw.githubusercontent.com/arakhia/Logiticts-Delivery-Dataset/main/Docs/Images/Logistics_Dashboard_Mockup.png
importance: 2
category: Projects
---

A data analysis project built with **SQL** and **Tableau** that explores food delivery logistics data to support operational and business decisions.

## Business Questions Explored
- Which types of food are purchased the most, and at what time of day?
- How are customers placing orders (apps, calls, etc.)?
- Which stores generate the highest sales?
- What are the peak hours during the day, and is there a relationship between delivery time and peak hours?

## Dashboard Preview

**Mockup**

<p>
  <img src="https://raw.githubusercontent.com/arakhia/Logiticts-Delivery-Dataset/main/Docs/Images/Logistics_Dashboard_Mockup.png" alt="Logistics Dashboard Mockup" style="width: 100%; border-radius: 8px; margin-top: 0.5rem;">
</p>

**Tableau Dashboard**

<p>
  <img src="https://raw.githubusercontent.com/arakhia/Logiticts-Delivery-Dataset/main/Docs/Images/Logistics_Dashboard_Screenshot.PNG" alt="Logistics Dashboard Screenshot" style="width: 100%; border-radius: 8px; margin-top: 0.5rem;">
</p>

## Data Source
- [Kaggle — Porter Delivery Time Estimation](https://www.kaggle.com/datasets/ranitsarkar01/porter-delivery-time-estimation)

## Exploratory Data Analysis — SQL Queries

**Orders per food category**

```sql
SELECT store_primary_category, COUNT(*) AS TotalOrders
FROM dataset
GROUP BY store_primary_category
ORDER BY TotalOrders DESC;
```

**Food categories by sales (window functions)**

```sql
SELECT
  outter_logistics.store_primary_category,
  outter_logistics.MaxSubTotal,
  outter_logistics.SumSubTotal
FROM (
  SELECT
    logistics.*,
    MAX(CAST(subtotal AS float)) OVER (PARTITION BY store_primary_category) AS MaxSubTotal,
    SUM(CAST(subtotal AS float)) OVER (PARTITION BY store_primary_category) AS SumSubTotal
  FROM dataset logistics
  WHERE store_primary_category <> ''
) outter_logistics
GROUP BY
  outter_logistics.store_primary_category,
  outter_logistics.MaxSubTotal,
  outter_logistics.SumSubTotal
ORDER BY outter_logistics.MaxSubTotal DESC;
```

**Delivery duration and time-of-day shift classification**

```sql
SELECT
  *,
  DATEDIFF(MINUTE, created_at, actual_delivery_time) AS delivery_time_minutes,
  CASE
    WHEN CONVERT(Time, created_at) BETWEEN '00:00:00' AND '05:59:59' THEN 'early_morning'
    WHEN CONVERT(Time, created_at) BETWEEN '06:00:00' AND '11:59:59' THEN 'morning'
    WHEN CONVERT(Time, created_at) BETWEEN '12:00:00' AND '17:59:59' THEN 'afternoon'
    WHEN CONVERT(Time, created_at) BETWEEN '18:00:00' AND '23:59:59' THEN 'night'
    ELSE 'undefined'
  END AS order_shift,
  CASE
    WHEN CONVERT(Time, actual_delivery_time) BETWEEN '00:00:00' AND '05:59:59' THEN 'early_morning'
    WHEN CONVERT(Time, actual_delivery_time) BETWEEN '06:00:00' AND '11:59:59' THEN 'morning'
    WHEN CONVERT(Time, actual_delivery_time) BETWEEN '12:00:00' AND '17:59:59' THEN 'afternoon'
    WHEN CONVERT(Time, actual_delivery_time) BETWEEN '18:00:00' AND '23:59:59' THEN 'night'
    ELSE 'undefined'
  END AS delivery_shift
FROM dataset;
```

## Tech Stack
SQL · Tableau Public

## Links
- [Interactive Tableau Dashboard](https://public.tableau.com/views/Logistics_DashBoard/Dashboard2?:language=en-US&:display_count=n&:origin=viz_share_link)
- [View repository on GitHub](https://github.com/arakhia/Logiticts-Delivery-Dataset)