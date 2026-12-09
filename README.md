# Ministry of Health Data Warehouse & Power BI Analytics

Academic data warehousing and business intelligence project developed for **NIBM Higher National Diploma in Software Engineering (HNDSE, 2025)**, supervised by **Mr. M.S. Madushanka**.

> **Note:** All datasets used in this project are synthetic/mock datasets generated for academic analysis due to healthcare data privacy restrictions.

## Project Overview
This project designs and implements a healthcare data warehouse to analyze patient visits, hospital workload, disease categories, treatment costs, daily revenue, emergency cases, deaths, and bed occupancy.

- **Schema Type:** Galaxy Schema in Oracle (`FACT_VISIT` and `FACT_DAILY_SUMMARY` sharing `DIM_PATIENT`, `DIM_HOSPITAL`, `DIM_DISEASE`, and `DIM_DATE`)
- **ETL Tool:** Talend Open Studio (`tMap` transformations, cleaning, validation, and loading to Oracle)
- **Visualization:** Microsoft Power BI interactive dashboard

## Team Contributions
- **Ruwin Kaushalya (`MAHDSE251F-028`):** Power BI Dashboard development, interactive visuals, and insight reporting.
- **Ahmed Zameer (`MAHDSE251F-029`):** Database design and implementation, ETL processing with Talend, and mock data generation.

## Repository Structure
- `data/` — Dimension and fact CSV datasets (`dim_*`, `fact_daily_summary_1000.csv`, `fact_visit_1000_no_null.csv`)
- `powerbi/` — Power BI report (`Healthcare_Dashboard_Ruwin_New.pbix`) and dashboard screenshots
- `docs/` — Project report (`Data_Warehouse_Report.pdf`)

## Power BI Dashboard Preview

### Full Interactive Dashboard
![Healthcare Dashboard Overview](powerbi/screenshots/01-full-healthcare-dashboard.png)

### Visual Breakdown
| Patient Count by Hospital | Total Patients by Gender |
| :---: | :---: |
| ![Patient Count by Hospital](powerbi/screenshots/02-patient-count-by-hospital.png) | ![Total Patients by Gender](powerbi/screenshots/03-total-patients-by-gender.png) |

| Treatment Cost by Disease | Bed Occupancy by Hospital |
| :---: | :---: |
| ![Treatment Cost by Disease](powerbi/screenshots/04-treatment-cost-by-disease.png) | ![Bed Occupancy by Hospital](powerbi/screenshots/05-bed-occupancy-by-hospital..png) |
