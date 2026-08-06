# Modern-Cloud-Data-Warehouse-Architecture-Azure-ADF-Databricks-and-Synapse
An end-to-end Azure data engineering pipeline featuring a Medallion Architecture (Bronze/Silver/Gold) on ADLS Gen2, using Azure Data Factory for ingestion, Azure Databricks (PySpark) for transformation, Azure Synapse Analytics for data warehousing, and Power BI for reporting.

## Project Overview

This project builds a real-time data pipeline using Microsoft Azure cloud services. 

It takes raw data from an on-premise SQL database, cleans and processes it in the cloud using the Medallion Architecture (Bronze, Silver, and Gold layers), and loads the final data into a data warehouse for interactive reporting in Power BI.


The data flows step-by-step through the following pipeline:

1. On-Premise SQL Server: The original source system where business data lives.
2. Azure Data Factory (ADF): Copies the raw data out of the SQL database and into Azure storage.
3. Azure Data Lake Storage (ADLS Gen2): Stores the data in three separate stages:
   * Bronze Layer: Stores the exact raw data as it was extracted.
   * Silver Layer: Stores cleaned and standardized data (removes errors and duplicates).
   * Gold Layer: Stores final business summaries and calculations ready for reports.
4. Azure Databricks: Uses Python and Spark to transform the data between the Bronze, Silver, and Gold layers.
5. Azure Synapse Analytics: Serves as the central data warehouse to quickly query the Gold layer data.
6. Power BI: Displays the final charts, business KPIs, and visual dashboards for business users.

---

## Tools & Technologies Used

* Azure Data Factory (ADF): For data ingestion and orchestration.
* Azure Data Lake Storage Gen2 (ADLS): For cloud file storage.
* Azure Databricks (PySpark): For fast data transformation and data cleaning.
* Azure Synapse Analytics: For data warehousing and querying.
* Power BI: For creating business reports and dashboards.
* SQL Server: As the source database.
* GitHub: For code version control.

---

## Project Structure
```text
End-to-End-Azure-Data-Engineering-Real-Time-Project/
│
├── adf/                # Data Factory pipelines and setup files
├── databricks/         # Python/Spark scripts for mounting storage and cleaning data
├── synapse/            # SQL scripts and queries for the data warehouse
├── powerbi/            # Power BI dashboard files (.pbix)
├── screenshots/        # Photos of working pipelines and dashboards
└── README.md           # Project documentation
