# Amazon Sales Performance Analysis

An Excel case study that turns 250 Amazon orders (2 February to 2 April 2025) into an interactive sales dashboard.

## Dashboard

![Excel dashboard with KPI cards, charts and slicers](image/dashboard.png)
With slicer :
![Excel dashboard with KPI cards, charts and slicers](image/slicer_dashboard.png)
Slicers filter the dashboard by category, customer location, month and order status.

## Business Questions
- Which products and categories generate the most sales?
- Which cities perform well or poorly?
- How do payment methods influence orders?
- What share of orders is delivered, pending or cancelled?

## Key Metrics

| Metric | Value |
|---|---|
| Gross sales (all order statuses) | 243,845 |
| Total orders | 250 |
| Units ordered | 714 |
| Average order value | 975.38 |

| Order status | Orders | Share of orders | Sales value |
|---|---|---|---|
| Delivered | 88 | 35.2% | 88,530 |
| Pending | 85 | 34.0% | 90,285 |
| Cancelled | 77 | 30.8% | 65,030 |

## Sales Overview

![Sales by category](image/sales_by_Category.png)
![Sales by Product](image/sales_by_Product.png)
![Sales by city](image/sales_by_Customer_Location.png)
![order status share](image/sales_by_Status.png)


## Insights
- **Two categories drive sales.** Electronics (53.3%) and Home Appliances (43.1%) make up 96.4% of gross sales.
- **Three products lead.** Refrigerators, laptops and smartphones bring in 75.8% of gross sales.
- **City performance varies.** Miami is highest (31,700) and San Francisco lowest (16,195).
- **PayPal is used most**, with 60 orders and 69,645 in sales. Amazon Pay has the fewest orders (41).
- **Only 36.3% of gross sales value has been delivered.** The rest is pending or cancelled.

## Recommendations
1. Find out why orders are cancelled, for example by recording a cancellation reason.
2. Review pending orders and follow up on delayed ones.
3. Keep the leading electronics and appliances in stock.
4. Test targeted offers in San Francisco and Los Angeles.

## Process
1. **Data cleaning:** checked formats and consistency of the order data.
2. **Preprocessing:** added Month, Day of Week and Order Status Flag (`Completed` is shown as `Delivered`).
3. **Analysis:** built PivotTables for categories, products, cities, payment methods, order status and top customers.
4. **Dashboard:** added KPI cards, PivotCharts and slicers.

**Tools:** Microsoft Excel (PivotTables, PivotCharts, slicers, formulas)

## Repository Files

| File | Contents |
|---|---|
| [Amazon_Sales_Analysis.xlsx](Amazon_Sales_Analysis.xlsx) | Raw data, cleaned data, PivotTables and dashboard |
| [Amazon_Sales_Performance_Analysis.pdf](Amazon_Sales_Performance_Analysis.pdf) | Project documentation |
| `images/` | Images used in this README |

To use the dashboard, download the workbook and open it in desktop Excel.
