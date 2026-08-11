# Superstore Sales Data Pipeline

## Project Overview
End to end data pipeline built on Azure using Databricks, Delta Lake and Power BI

## Architecture
Raw CSV → Bronze → Silver → Gold → Power BI

## Tools Used
- Azure Data Lake Storage Gen2
- Azure Databricks
- PySpark
- Delta Lake
- Power BI

## Medallion Architecture
- Bronze: Raw CSV ingested via Auto Loader
          9,994 rows
- Silver: Cleaned and transformed data
          9,694 rows
- Gold:   4 aggregated business tables

## Key Findings
- West region highest sales $713,471
- Tables and Bookcases losing money
- November peak sales month
- Sean Miller highest sales but negative profit

## Dashboard
<img width="1877" height="1087" alt="Screenshot 2026-08-10 204852" src="https://github.com/user-attachments/assets/327c3109-e3e8-4efa-b636-89cdbd1fff74" />

[Add screenshot of Power BI dashboard here][02_Silver_Transformation.ipynb](https://github.com/user-attachments/files/30918580/02_Silver_Transformation.ipynb)
[01_bronze_ingestion.ipynb](https://github.com/user-attachments/files/30918578/01_bronze_ingestion.ipynb)
[Gold _aggregation.ipynb](https://github.com/user-attachments/files/30918575/Gold._aggregation.ipynb)
