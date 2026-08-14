# Data Pipeline Learning & Testing Application

## Problem Statement

We are building a **learning and testing application** to understand and validate an end-to-end data pipeline:

**Data → PostgreSQL → Snowflake → Sigma (BI)**

The application will provide a controlled environment to learn how data moves across different systems and to test **connectivity, data ingestion, transformation, data accuracy, and consistency** at each stage.

## Data Pipeline Flow

```mermaid
flowchart LR
    A[Data Source] -->|Ingest / Load Data| B[PostgreSQL]
    B -->|Data Transfer / ETL| C[Snowflake]
    C -->|Connection / Query| D[Sigma BI]
    D -->|Visualization & Reporting| E[Dashboard]

```

## Pipeline Components

| Layer           | Purpose                                                                           |
| --------------- | --------------------------------------------------------------------------------- |
| **Data Source** | Provides the initial/raw data for the application                                 |
| **PostgreSQL**  | Stores and manages the application data                                           |
| **Snowflake**   | Acts as the analytical data warehouse for processing and analysis                 |
| **Sigma BI**    | Connects to Snowflake and presents the data through dashboards and visualizations |

## Testing Scope

The application will help validate:

* **Database Connectivity** – PostgreSQL, Snowflake, and Sigma connections
* **Data Ingestion** – Verify that source data is correctly loaded into PostgreSQL
* **Data Transfer** – Verify that PostgreSQL data is correctly available in Snowflake
* **Data Transformation** – Validate transformations and business logic applied to the data
* **Data Accuracy** – Compare data across PostgreSQL, Snowflake, and Sigma
* **Data Consistency** – Ensure the same expected values are maintained across layers
* **Dashboard Validation** – Verify that Sigma dashboards display the expected data and metrics

## Overall Objective

The goal is to create a **hands-on learning and testing environment** where users can understand the complete data lifecycle:

> **Source → Database → Data Warehouse → BI → Dashboard**

while also providing the ability to identify and validate issues at each stage of the pipeline.
