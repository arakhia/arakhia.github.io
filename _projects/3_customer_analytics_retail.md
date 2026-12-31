---
layout: page
title: Customer Analytics & Retail Segmentation
description: SQL customer analytics KPIs (APV, APF, Customer Value, CLV) and customer segmentation using Python.
# Copy customers_segmentation_icon.png into assets/img/ and uncomment below for the project grid card thumbnail:
# img: assets/img/customers_segmentation_icon.png
importance: 3
category: Projects
---

A business-focused analytics project using the **Online Retail** dataset and SQL to compute core customer KPIs, paired with a Python notebook for **Mall Customer Segmentation**.

## Overview
Covers foundational customer analytics metrics including Churn Rate, Retention Rate, Customer Lifetime Value (CLV), Conversion Rate, Customer Acquisition Cost, Monthly Active Users, and Customer Segmentation.

## Key Metrics & KPIs
- **Average Purchase Value (APV):** `Total Revenue / Number of Orders` [1]
- **Average Purchase Frequency Rate (APF):** `Number of Purchases / Number of Customers` [1]
- **Customer Value:** `Average Purchase Value × Average Purchase Frequency Rate` [1]
- **Customer Lifetime Value (CLV):** `Customer Value × Average Customer Lifespan` [1]

## SQL Queries

```sql
-- Average Purchase Value (APV)
SELECT ROUND(SUM(CAST(UnitPrice AS float) * CAST(Quantity AS float)) / COUNT(DISTINCT InvoiceNo), 2) AS average_purchase_value
FROM [Online Retail];

-- Average Purchase Frequency Rate (APF)
SELECT ROUND(COUNT(DISTINCT InvoiceNo) / COUNT(DISTINCT CustomerID), 2) AS average_purchase_value
FROM [Online Retail];

-- Customer Value = APV * APF
SELECT
  ROUND(SUM(CAST(UnitPrice AS float) * CAST(Quantity AS float)) / COUNT(DISTINCT InvoiceNo), 2)
  * ROUND(COUNT(DISTINCT InvoiceNo) / COUNT(DISTINCT CustomerID), 2) AS value
FROM [Online Retail]
WHERE ISNUMERIC(Quantity) = 1 AND ISNUMERIC(UnitPrice) = 1;

-- Customer Lifetime Value = Customer Value * Average Customer Lifespan [2]
-- Average Customer Lifespan [2] = 1 / Churn Rate (other methods are available)
WITH first_month_customers AS (
  SELECT COUNT(DISTINCT CustomerID) AS count
  FROM [Online Retail]
  WHERE YEAR(InvoiceDateFormatted) = 2011 AND MONTH(InvoiceDateFormatted) = 1
),
last_month_customers AS (
  SELECT COUNT(DISTINCT CustomerID) AS count
  FROM [Online Retail]
  WHERE YEAR(InvoiceDateFormatted) = 2011 AND MONTH(InvoiceDateFormatted) = 12
),
customer_value AS (
  SELECT
    CustomerID,
    ROUND(SUM(CAST(UnitPrice AS float) * CAST(Quantity AS float)) / COUNT(DISTINCT InvoiceNo), 2)
    * ROUND(COUNT(DISTINCT InvoiceNo) / COUNT(DISTINCT CustomerID), 2) AS value
  FROM [Online Retail]
  WHERE ISNUMERIC(Quantity) = 1 AND ISNUMERIC(UnitPrice) = 1
  GROUP BY CustomerID
)
SELECT
  CustomerID,
  (1 / (CAST((first_month_customers.count - last_month_customers.count) AS float) / CAST(first_month_customers.count AS float)))
  * customer_value.value AS CLV
FROM first_month_customers, last_month_customers, customer_value
ORDER BY CLV DESC;
```

> **Note:** Due to dataset limitations, unit price is used as revenue in these calculations.

## Mall Customers Segmentation

Clusters customers into segments based on **Income** and **Spending Score**. Explore the full walkthrough in the [customers_segmentation.ipynb notebook on GitHub].
<iframe
  src="/assets/html/customers_segmentation.html"
  width="100%"
  height="750"
  style="border: 1px solid #ddd; border-radius: 8px; background: #fff;">
</iframe>


## Tech Stack
SQL · Python · Jupyter Notebook

## Credits & References
- Customer clustering inspired by (and data sourced from) the [Absent Data YouTube Channel](https://www.youtube.com/watch?v=iwUli5gIcU0)
- [1] [HubSpot — How to Calculate Customer Lifetime Value](https://blog.hubspot.com/service/how-to-calculate-customer-lifetime-value)
- [2] [Zoho Subscriptions — What Is Customer Lifetime Value (CLV)?](https://www.zoho.com/subscriptions/guides/what-is-customer-lifetime-value-clv.html)

## Links
- [Segmentation Notebook (`customers_segmentation.ipynb`)](https://github.com/arakhia/Customer-Analytics-Retail/blob/master/customers_segmentation.ipynb)
- [View repository on GitHub](https://github.com/arakhia/Customer-Analytics-Retail)