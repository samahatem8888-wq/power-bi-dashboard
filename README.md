# Sales & Profit Performance Dashboard

A single-page Power BI report on 600 orders, built to answer one question: where does the money come from, and where does the profit leak?

![Dashboard](screenshots/dashboard-all.png)

## What the report shows

| KPI | Value |
| --- | --- |
| Total Sales | $652.17K |
| Net Profit | $198.53K |
| Total Orders | 600 |
| Average Order Value | $1.09K |

## What the data said

1. **Technology carries the business.** It is 45.8% of sales and the largest profit block, 83K of the 198.5K total; Office Supplies and Furniture split the rest almost evenly (28.4% and 25.8%).
2. **Sales are concentrated in one region.** Central is 37% of sales, then East 25%, South 21% and West 17%.
3. **Mobile Wallet is the leading payment method** at 28.4%, ahead of PayPal and Debit Card.

## Inside the report

Four KPI cards and seven charts: monthly sales trend, sales by product category, sales by region, top 10 sub-categories, profit by product category, profit against total sales, and sales by payment method. Four slicers filter everything: period (year, quarter, month, day), product category, region and client segment.

## Data

One sales table with nine fields: Order ID, Order Date, Client Segment, Region, Payment Method, Product Category, Sub-Category, Total Sales Amount, Net Profit.

## Open it

Download the .pbix and open it in Power BI Desktop. Screenshots of a region view and a region-plus-segment view are in `screenshots/`.
