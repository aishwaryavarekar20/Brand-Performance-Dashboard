# Brand-Performance-Dashboard

## Description

Azure T-Shirt Sales Analysis is an interactive Power BI dashboard that analyses men's t-shirt sales by brand. It draws its data from an Azure SQL database and shows sales prices, profit margins, discounts, and product variety, so you can see which brands sell well, which earn the best margins, and which offer the most discounts.

## Motivation

Pricing and brand decisions are hard to make from a raw product table with thousands of rows. Comparing brands on price, margin, and variety takes manual work in a spreadsheet. This dashboard calculates those comparisons automatically and keeps them connected to the live database, so the analysis stays current as the data changes.

## Overview

The report has two pages:

| Page | What it shows |
|---|---|
| **Brands** | A list of available brands, shown as a multi-row card |
| **Details** | Top and bottom brands by average sales price, average profit %, number of varieties, and average discount %, with a scrolling list of brands |

## Data Model

The report uses one main table, **Tshirt**, which was loaded from the `dbo.Men+Tshirt` table in Azure SQL.

| Field | What it holds |
|---|---|
| Brand | The t-shirt brand |
| Title | The product name, used to count varieties per brand |
| Sales Price | The price the product is sold at |
| Marked Price | The original price shown to customers. When the original price is missing, it is estimated as 1.5 times the sales price. |
| Profit % | Profit margin for each product |
| Discount % | Discount applied to each product |

BRANDS PAGE
<img width="1450" height="722" alt="Brands Page" src="https://github.com/user-attachments/assets/772580ba-d53d-4f36-9bc2-7361a950c1a8" />

DETAILS PAGE
<img width="1570" height="720" alt="Details Page" src="https://github.com/user-attachments/assets/4be6d397-7e43-4b0c-b912-bf1248a45a59" />

## Key Metrics

| Metric | Meaning |
|---|---|
| Average Sales Price | Average selling price for a brand |
| Average Profit % | Average profit margin for a brand |
| Number of Varieties | Count of different products for a brand |
| Average Discount % | Average discount offered by a brand |

## Features

- **Brand ranking**: see the top 5 and bottom 5 brands on each measure.
- **Price comparison**: compare average sales prices across brands.
- **Margin analysis**: find the brands with the highest and lowest average profit.
- **Discount analysis**: see which brands discount the most.
- **Product variety**: see which brands offer the widest range.

## Tools

| Tool | Used for |
|---|---|
| Azure SQL Database | Storing the t-shirt product data |
| Power Query (M) | Connecting to Azure SQL and cleaning the data |
| DAX | Writing calculated columns and measures |
| Power BI Desktop | Building the report and visuals |
