####  Netflix-Data-Analysis

Create a Netflix data cleaning pipeline with thee help of AWS S3, Snowflake and dbt (data build tool)

📌 **Project Overview**

This project demonstrates an **end-to-end modern data pipeline** for analyzing Netflix datasets.
We use **AWS S3** as a staging area, **Snowflake** as the cloud data warehouse, and **dbt (Data Build Tool)** for data transformations and modeling.

⚙️ **Tech Stack**

- **AWS S3** → Data storage & ingestion layer

- **Snowflake** → Cloud Data Warehouse for storage & analytics

- **dbt** → SQL-based transformation framework for building models

- **SQL** → For analytics and querying

#### 📂 Workflow

1.  **Data Ingestion** (Extract + Load)

    - Upload Netflix dataset (CSV/JSON/Parquet) into S3 bucket.

    - Create Snowflake stage to read data directly from S3.

    - Load raw data into Snowflake raw schema.

2. **Data Transformation** (Transform)

    - Use dbt to create models for:

    - Staging (stg_) models – cleaning & standardizing raw data

    - Dimension (dim_) tables – entities like shows, actors, categories

    - Fact (fct_) tables – analytical facts like viewing history, ratings

    - Mart tables – business-level aggregates for dashboards

3. **Analytics**

    - Query the final transformed data to get insights such as:

    - Count of movies vs TV shows

    - Most common genres

    - Trend of content released per year

    - Country-wise Netflix content distribution

#### Some DBT Command 

    - run dbt (for run all model)
    - dbt run --model dim_users (for particular one model)
    - dbt run --select fact_ratings
    - dbt seeds (this will create a table in with raw file)
    - dbt deps
    - dbt snapshots
    - dbt test
    - dbt docs generate
    - dbt docs serve
    - dbt complie