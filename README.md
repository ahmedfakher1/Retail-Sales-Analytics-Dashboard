# Retail Sales Analytics Dashboard

![Cover](cover.jpg)

**The first dashboard looked finished and said Electronics were 59% of revenue. The real figure was 93.7%. This is how a cleaner dataset changed the answer.**

[See the full project on my portfolio](https://ahmedfakher-analytics.vercel.app/#/projects/retail-sales-analytics-dashboard)

| Total revenue | Orders | Units sold | Average order value |
| --- | --- | --- | --- |
| **$215,889** | **104** | **513** | **$2,226** |

## Overview

An interactive Excel dashboard built from a messy sales export. The first version used Power Query, Power Pivot and DAX. A second look at the data showed that its category chart could not be trusted, so the dashboard was rebuilt from the raw file with every fix logged and every number traceable.

**The problem:** The export listed the same laptop as Electronics in one row and as an accessory in the next. One keyboard had two names. Dates came in three formats. The charts still looked perfect, which is exactly why mistakes like these are dangerous.

**The goal:** Give a small business a dashboard it can trust, inside the tool it already uses, with a clear record of what was changed in the data and why.

## Dashboard

![Excel dashboard showing $215,889 revenue, a category doughnut at 93.7% Electronics, revenue by product, monthly revenue for 2023 and 2024, and units by region](Dashboard.png)
*The rebuilt Excel dashboard, with a year selector, KPIs, category, product, monthly and regional views.*

## What the data says

* **Electronics bring in 93.7% of revenue.** That is $202.3K of $215.9K. Before the categories were fixed, the same data said 59%.
* **One laptop is three quarters of the business.** Laptop Pro 15 earned $161.9K, 75% of all revenue. The 4K Monitor follows with $40.4K.
* **The best seller by units earns the least.** Wireless Mouse sold the most units, 148, and brought in only $3.4K.
* **December is strong in both years.** It brought in $23.1K in 2023 and $21.6K in 2024. Overall, 2024 finished 17.8% ahead of 2023.

## Recommendations

* Protect laptop stock and supplier terms first. Most of the revenue depends on a single product.
* Use the mouse and keyboard as add-ons to laptop orders, where they can raise the value of a sale.
* Fix the category at data entry with a product list, so the same error cannot come back.

## Good to know

With only 104 orders, a few large laptop sales can move a whole month, so the monthly pattern is a hint and not a forecast.

## The data and how it was prepared

A raw retail sales export of 104 orders across 2023 and 2024, with customer, product, category, region, order date, quantity and unit price.

* Corrected 48 orders whose category did not match the product.
* Merged Mech. Keyboard and Mechanical Keyboard into one product.
* Converted three date formats into real dates, 47 of them written day first.
* Filled 8 missing prices with the product's average known price, and marked them as estimates.
* Left 7 missing quantities empty. Those orders are counted, but no revenue was invented for them.

The workbook keeps the raw data untouched and logs every fix, so anyone can check it.

## Files

* `Retail_Sales_Analytics_Dashboard.xlsx`: dashboard, calculations, clean data, quality log and the untouched raw data
* `DATASET.xlsx`: the original raw export

## Tools

Excel, Power Query, Power Pivot, DAX
