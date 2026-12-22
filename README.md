# Retail Sales Analytics Dashboard

An interactive Excel dashboard built from a messy retail sales export (104 orders, 2023 and 2024).

![Dashboard](Dashboard.png)

## Key figures

| Metric | Value |
| --- | --- |
| Total revenue | $215,889 |
| Orders | 104 |
| Units sold | 513 |
| Average order value | $2,226 |

## What the data says

* Electronics bring in 93.7% of revenue. Before the categories were fixed, the same data said 59%.
* Laptop Pro 15 alone earned $161.9K, 75% of the total.
* Wireless Mouse sold the most units (148) and earned the least ($3.4K).
* 2024 revenue finished 17.8% ahead of 2023.

## What was fixed in the raw data

* 48 orders had a category that did not match the product.
* One keyboard appeared under two names.
* Dates came in three formats.
* 8 missing prices were filled with the product's average known price (an estimate).
* 7 missing quantities were left empty, and no revenue was invented for them.

Every fix is counted in the `Quality_Log` sheet.

## Files

* `Retail_Sales_Analytics_Dashboard.xlsx`: dashboard, calculations, clean data, product rules, quality log and the untouched raw data
* `DATASET.xlsx`: the original raw export

## How to use it

Open the workbook and choose All, 2023 or 2024 in the yellow cell on the Dashboard sheet.
