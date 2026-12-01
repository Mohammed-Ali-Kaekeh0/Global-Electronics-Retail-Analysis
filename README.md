# Global Electronics Retail – Sales Analysis

## Project Overview

This project analyzes the sales performance of a global electronics retailer between 2016 and 2021 using Microsoft Excel.

The main goal is to understand sales performance, product profitability, customer behavior, and store performance.

## Tools Used

- Microsoft Excel
- Power Query
- Power Pivot
- DAX
- PivotTables
- PivotCharts
- Slicers

## Data Source

- **Dataset:** Global Electronics Retailer
- **Source:** Maven Analytics
- **License:** Public Domain
- **Data Type:** Fictitious Data

[Original Dataset](https://fe.mavenanalytics.io/data-playground/global-electronics-retailer)

## Project Steps

### 1. Data Profiling

- Explored the datasets and their structure.
- Checked data types, missing values, duplicates, and unique IDs.
- Identified data quality issues.

### 2. Data Cleaning & Transformation

- Cleaned and standardized data using Power Query.
- Handled missing values.
- Corrected data types.
- Created new columns.
- Merged and transformed tables.

### 3. Data Modeling

- Created fact and dimension tables.
- Created a Calendar Table.
- Organized the data using a Snowflake Schema.

### 4. Relationships

- Created relationships between tables.
- Defined primary and foreign keys.
- Managed active and inactive relationships.

#### Data Model
- ![Data Model](Screenshots/Relationship.png)


### 5. DAX Measures & KPIs

Created measures to calculate:

- Total Revenue
- Gross Profit
- Gross Margin %
- Total Units Sold
- Active Customers
- Repeat Purchase Rate
- Average Selling Price
- Revenue per Customer
- Revenue per Square Meter
- Average Delivery Days

### 6. Dashboard Development

Created four interactive dashboards:

- Overview
- Sales & Products
- Customers & Geographic
- Stores

### 7. Data Validation

- Checked calculations and totals.
- Tested relationships and filters.
- Verified dashboard results.
- Fixed calculation and visualization issues.

### 8. Business Analysis

- Analyzed business performance.
- Identified important patterns and trends.
- Provided recommendations based on the results.

---

## Dashboard Screenshots

### 1. Overview

![Overview](Screenshots/overview%20Page.png)

### 2. Sales & Products

![Sales & Products](Screenshots/Sales%20%26%20Products%20Page.png)

### 3. Customers & Geographic

![Customers & Geographic](Screenshots/Customers%20%26%20Geographic%20Page.png)

### 4. Stores

![Stores](Screenshots/Store%20Page.png)

---

## Key Business Insights

### 1. Revenue Decline

Revenue reached its highest level in 2019 at $18.26 million, then decreased by approximately 49% in 2020.

**Recommendation:** Investigate the reasons behind the revenue decline.

### 2. Geographic Performance

The United States was the largest market, generating $29.87 million and accounting for approximately 54% of total revenue.

**Recommendation:** Maintain performance in the US while exploring growth opportunities in other markets.

### 3. Sales Channel Performance

Physical stores generated 79.55% of total revenue, while online sales generated 20.45%. Both channels had similar gross margins.

**Recommendation:** Explore opportunities to increase online sales.

### 4. Product Performance

Computers and Home Appliances generated approximately 54% of total revenue. Home Appliances also had the highest gross profit per unit at approximately $342.

**Recommendation:** Focus on important product categories while considering both sales volume and profitability.

### 5. Customer Behavior

Approximately 61% of active customers placed more than one order during the analyzed period.

**Recommendation:** Consider loyalty programs and special offers to encourage repeat purchases.

### 6. Delivery Performance

Average delivery time decreased from 7.17 days in 2016 to 3.78 days in the available 2021 data, an improvement of approximately 47%.

**Recommendation:** Continue monitoring delivery performance and investigate ways to maintain faster delivery.

---

## Data Limitations

- The 2021 data may not cover the full year.
- Revenue and gross profit were calculated using the available product prices and costs.

## Conclusion

This project helped me practice the complete data analysis process, from data profiling and cleaning to data modeling, dashboard development, and business analysis using Excel.
