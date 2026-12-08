# Excel: Synthetic Data Generation & Dynamic Dashboards

![Dashboard Screenshot](Sales_data_dashboard.png)

## Overview
This project demonstrates end-to-end data manipulation in Excel, focusing on two core competencies:
1. **Procedural Data Generation:** Constructing a realistic, synthetic dataset from scratch.
2. **Automated Reporting:** Building a dynamic dashboard architecture that automatically updates when new data is ingested.

## Project Workflow
1. **Data Generation:** Developed a 200-row transactional sales report for a fictional electronics retailer. Leveraged Excel functions such as `=RANDBETWEEN()`, `=CHOOSE()`, and `=DATE()` to randomly populate constraints for `Date`, `Product`, `Region`, and `Units Sold`.
2. **Data Modeling & Analysis:** Structured the raw data as a dynamic Excel Table and utilized Pivot Tables for categorical aggregation.
3. **Dashboard Architecture:** Designed a front-end dashboard linked directly to the Pivot Tables. Because the underlying data is housed in a defined Excel Table, the entire dashboard updates dynamically via the "Refresh All" command when new rows are added.

## Key Insights (Synthetic Data)
* **Top Performing Product:** CPU
* **Highest Revenue Region:** South

## Technical Skills Applied
* **Microsoft Excel**
* **Procedural Functions:** `RANDBETWEEN`, `CHOOSE`
* **Data Modeling:** Excel Tables (Dynamic Ranges)
* **Aggregation:** Pivot Tables & PivotCharts
* **Reporting:** Dynamic Dashboards ("Refresh All" automation)
