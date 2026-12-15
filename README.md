# Power BI Business Spend Dashboard

## Overview

A multi-layer Power BI reporting system that combines procurement, contract, and supplier data. Executives use summary views to see the full picture, and detailed drilldowns to find the cause of changes.

## Problem

Procurement data sat in different places: requests, contracts, and supplier records. Leaders could not see one clear view. Questions needed manual analysis each time.

## What I built

- A data model that joins procurement, contract, and supplier data.
- Executive-level views of total spend, savings, and key trends.
- Drilldowns from summary to category, supplier, and request level.
- Clear labels and layouts so users can read the report without training.
- Data checks so the numbers stay correct and consistent.

## Tools

Power BI, Excel, SQL

## Sample files

This repo includes a small model sample. It uses **fake sample data** with 10 spend requests. It is not company data.

- `sample_spend_data.csv` - one flat sample table. In Power BI, split it into fact and lookup tables: a Spend (fact) table, a Supplier table, a Contract table, a Category table, and a Date table.
- `spend_measures.dax` - core DAX measures: total spend, total savings, savings %, spend vs contract, request count, and year-over-year spend change.

How to try it:

1. Open Power BI Desktop and get data from `sample_spend_data.csv`.
2. Add a Date table and link it to `request_date`.
3. Add the measures from `spend_measures.dax`.
4. Build a summary page with total spend, savings, and trend cards. Add slicers for year, category, and supplier. Add a drilldown by supplier and request.

Note: The real dashboard is work done for my employer. The report and data belong to the company. The files here use sample data. DAX measures are shown as text, because Power BI Desktop is needed to run them. I can walk through the design in an interview.

## Outcome

Executives get one clear view of spend. They can find the reason for a change in a few clicks. This improves transparency and supports confident procurement decisions.

Note: This is a work project. The data and the report belong to my employer. This page describes my approach. I can walk through the design in an interview.
