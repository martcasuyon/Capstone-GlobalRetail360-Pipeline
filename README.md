# GlobalRetail-360: End-to-End Databricks Medallion Pipeline

An end-to-end Lakehouse data engineering pipeline built on Databricks using the Medallion Architecture (Bronze, Silver, Gold),
Auto Loader, Delta Lake, Databricks Workflows, and Databricks Dashboards.

## 1. Business Problem & Case Study Overview
**Client**: GlobalRetail Inc. (mid-sized e-commerce company)
**Challenge**: The company has data siloed in various CSV files and manual trackers. They are experiencing "Data Drift" (inconsistent schemas) 
and cannot calculate their Daily Active Revenue or Customer Lifetime Value.
**Solution:** Automated incremental ingestion, data cleansing, curated business aggregations, query optimization, and BI reporting on Databricks.



| Raw CSV Files | ---> | Bronze Layer | ---> | Silver Layer | ---> | Gold Layer |
| (Unity Catalog | | (bronze_raw Delta) | | (silver_cleaned Delta)| | (total_revenue_by_country) & (Top Products)|

