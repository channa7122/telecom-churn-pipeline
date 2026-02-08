# 📞 Telecom Customer Churn Data Pipeline

## 🚀 Project Overview
This project is an end-to-end **ELT (Extract, Load, Transform)** data pipeline designed to analyze customer churn for a telecom provider. It leverages the **Modern Data Stack** to ingest raw data, transform it into a clean Star Schema, and visualize key metrics like Churn Score, CLTV (Customer Lifetime Value), and Revenue Churn.

## 🏗 Architecture
**Architecture Pattern:** Medallion Architecture (Bronze -> Silver -> Gold)

1.  **Ingestion (EL):** **Airbyte** is used to ingest raw CSV data (Demographics, Services, Status, etc.) into **Snowflake** (`RAW` schema).
2.  **Transformation (T):** **dbt (Data Build Tool)** performs data cleaning, testing, and modeling.
    * **Bronze (Raw):** Raw data ingestion.
    * **Silver (Staging):** Data cleaning, type casting (e.g., `Yes/No` -> `BOOLEAN`), and logic standardization.
    * **Gold (Serving):** Dimensional modeling (Star Schema) with Surrogate Keys for optimal Power BI performance.
3.  **Orchestration & Quality:** dbt handles the dependency graph and runs data quality tests (`unique`, `not_null`) to ensure integrity.
4.  **Visualization:** **Power BI** connects to the Gold Layer for dashboarding.

![Data Flow Diagram](assets/data_flow.png)
*(Note: Place your architecture diagram in the assets folder)*

## 🛠 Tech Stack
* **Data Warehouse:** Snowflake
* **Transformation:** dbt Core (SQL + Jinja)
* **Ingestion:** Airbyte (Simulated via manual load for this demo repo)
* **BI Tool:** Power BI
* **Language:** SQL, Python

## 📊 Data Model (Star Schema)
The project transforms messy raw data into a structured Star Schema optimized for analytics:

* **Fact Table:** `fact_service` (Contains metrics: Revenue, Churn Score, Data Usage)
* **Dimensions:**
    * `dim_customer` (Demographics, Age Groups)
    * `dim_location` (Geo-spatial data)
    * `dim_service` (Internet types, Contracts)
    * `dim_status` (Churn reasons, Satisfaction scores)

![Data Modeling](assets/data_modeling.png)

## ⚡ How to Run This Project

### Prerequisites
* Python 3.8+
* dbt-snowflake
* A Snowflake Account

### Setup
1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/YOUR_USERNAME/telecom-churn-pipeline.git](https://github.com/YOUR_USERNAME/telecom-churn-pipeline.git)
    cd telecom-churn-pipeline
    ```

2.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

3.  **Configure dbt profile:**
    * Create `~/.dbt/profiles.yml` with your Snowflake credentials.
    * Ensure the profile name matches `dbt_project.yml` (`snowflake`).

4.  **Run the pipeline:**
    ```bash
    # Test connection
    dbt debug

    # Load seeds (if any) and run models
    dbt run

    # Run data quality tests
    dbt test
    ```