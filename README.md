# NYC-Yellow-Taxi-Data-Warehouse-Business-Intelligence-Solution


## Project Overview

This project focuses on building a Data Warehouse and Business Intelligence solution using the NYC TLC Yellow Taxi Trip dataset covering 2021–2025.

The main objective was to take raw taxi trip data, clean and transform it, organize it into a structured Data Warehouse, and use Power BI to analyse trip patterns and operational performance.

## Tech Stack

- **Python:** Data cleaning, transformation and ETL.
- **Pandas & NumPy:** Data processing and analysis.
- **Google Colab:** ETL development and execution.
- **Parquet:** Source and intermediate data storage.
- **Microsoft SQL Server:** Data Warehouse implementation.
- **Power BI:** Data visualization and business intelligence.

## What I Did

### 1. Data Extraction & ETL

- Worked with 60 monthly Parquet files covering 2021–2025.
- Generated reproducible 1% samples to make processing manageable.
- Performed data profiling to identify missing values, duplicates and invalid records.
- Cleaned and standardized schemas and data types across monthly files.
- Handled anomalies in trip distance, duration, fares, passenger counts and additional charges.
- Investigated special cases such as daylight saving time-related duration issues.
- Integrated the Taxi Zone Lookup dataset to enrich pickup and drop-off locations.
- Created data quality flags and separated rejected records for further inspection.

### 2. Data Warehouse Development

- Created the `TLC_DW` database using Microsoft SQL Server.
- Implemented a Snowflake Schema for dimensional modelling.
- Created a staging layer using `stg_trip`.
- Developed the central `Fact_Trip` table and related dimension tables for dates, time, locations, boroughs, providers, rates and payment methods.
- Used surrogate keys and established relationships between fact and dimension tables.
- Loaded the transformed data into the Data Warehouse and performed validation checks.

### 3. Data Mart Development

Created `DM_Operations_Performance` to organize warehouse data for operational performance analysis and reporting.

### 4. Power BI & Business Intelligence

Connected Power BI to the Data Warehouse to explore taxi trip data and develop interactive business intelligence reports.

The analytical areas included:

- Trip and revenue trends.
- Average fare, distance and duration.
- Geographical analysis by borough and taxi zones.
- Payment method and rate-code distributions.
- Time-based comparisons across different years and months.

## Project Results

| Metric | Result |
|---|---:|
| Source period | 2021–2025 |
| Monthly source files | 60 |
| Cleaned trip records | 1,987,598 |
| Rejected records | 31 |


## Repository Structure

```text
NYC-Yellow-Taxi-DWBI/
│
├── ETL/
│   └── ETL notebooks
    └── ETL logs
├── BI
└── README.md
```
All the datasets and data warehouse files can be taken from this
https://drive.google.com/drive/folders/1lWT0nk4nF6Q0Uubg682GDkttyb2oML71?usp=share_link

## Dataset

Source: [NYC Taxi & Limousine Commission (TLC) Trip Record Data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page)

The project uses Yellow Taxi trip records from 2021 to 2025.
