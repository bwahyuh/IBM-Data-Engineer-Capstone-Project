# IBM Data Engineer Capstone Project

![Build Status](https://img.shields.io/badge/Build-Passing-brightgreen)
![Python](https://img.shields.io/badge/Python-3.9%2B-blue?logo=python&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.0-00758F?logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-4.4-47A248?logo=mongodb&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-13-336791?logo=postgresql&logoColor=white)
![Apache Airflow](https://img.shields.io/badge/Apache%20Airflow-2.0-017CEE?logo=apache-airflow&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache%20Spark-3.0-E25A1C?logo=apache-spark&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

## 📖 Project Overview

This repository contains the comprehensive **Capstone Project** for the **IBM Data Engineer Professional Certificate**. 

The project simulates a real-world scenario for **SoftCart**, an e-commerce company, requiring the implementation of a complete Data Engineering lifecycle. The solution encompasses designing transactional databases, setting up NoSQL storage, architecting Data Warehouses, automating ETL pipelines, and performing Big Data Analytics.

---

## 🏗️ Architecture Pipeline

The following diagram illustrates the end-to-end data flow implemented in this project, from data ingestion to analytics.

```mermaid
graph TD
    subgraph "Data Sources (OLTP & NoSQL)"
        A[("MySQL\n(Sales Data)")]
        B[("MongoDB\n(Product Catalog)")]
        C["Web Server\n(Access Logs)"]
    end

    subgraph "ETL & Orchestration"
        D["Python Automation\n(Data Sync)"]
        E["Apache Airflow\n(DAG Pipeline)"]
    end

    subgraph "Data Warehousing"
        F[("PostgreSQL\n(Staging DW)")]
        G[("IBM Db2\n(Production DW)")]
    end

    subgraph "Analytics & Reporting"
        H["Apache Spark\n(Big Data Analytics)"]
        I["Cognos / BI\n(Reporting)"]
    end

    A -->|Sync New Records| D
    B -->|Export/Import| F
    D -->|Load| G
    F -->|Transform & Load| G
    C -->|Extract & Transform| E
    E -->|Load Log Data| H
    G -->|Sales Forecasting| H
    G -->|Aggregation Queries| I

```

---

## 🛠️ Tech Stack

* **Languages:** Python, SQL, Bash Scripting.
* **Databases:** MySQL (OLTP), MongoDB (NoSQL), PostgreSQL (Staging), IBM Db2 (Production).
* **Orchestration:** Apache Airflow.
* **Big Data Engine:** Apache Spark (PySpark).
* **Containerization:** Docker (Environment Setup).

---

## 🚀 Key Modules & Features

### 1. MySQL OLTP Database

Designed the transactional backbone for sales data.

* **Schema Design:** Implemented `sales_data` table with strict data typing.
* **Optimization:** Created index `ts` on timestamp columns for query performance.
* **Backup Strategy:** Developed `datadump.sh` bash script for automated data exports.

### 2. MongoDB NoSQL Catalog

Managed unstructured product catalog data.

* **Data Ingestion:** Imported `catalog.json` into the `electronics` collection.
* **Querying:** Performed analysis on product types (e.g., Laptops, Smartphones) and screen sizes.
* **Export:** Exported specific fields to CSV for downstream processing.

### 3. PostgreSQL Staging Data Warehouse

Architected the intermediate storage layer.

* **Star Schema Design:** Designed the schema using pgAdmin ERD tool.
* **Fact Table:** `softcartFactSales`
* **Dimensions:** `DimDate`, `DimCategory`, `DimCountry`, `DimItem`.


* **Implementation:** Deployed the schema to a PostgreSQL instance.

### 4. IBM Db2 Production Data Warehouse

Built the cloud-native production warehouse for high-performance reporting.

* **OLAP Operations:** Executed complex aggregation queries using `GROUPING SETS`, `ROLLUP`, and `CUBE` to analyze sales across multiple dimensions.
* **Materialized Views:** Created **MQT (Materialized Query Tables)** (`total_sales_per_country`) to cache heavy query results for instant reporting.

### 5. ETL Automation with Python

Developed custom scripts to bridge OLTP and OLAP systems.

* **Synchronization:** Wrote `automation.py` using `mysql-connector` and `ibm_db`.
* **Logic:** The script automatically detects the `last_row_id` in the Production DW and incrementally loads new records from MySQL.

### 6. Apache Airflow Pipelines

Orchestrated log processing workflows.

* **DAG Implementation:** Created the `process_web_log` DAG.
* **Tasks:**
1. **Extract:** Parse IP addresses from `accesslog.txt`.
2. **Transform:** Filter out specific IP addresses (e.g., `198.46.149.143`).
3. **Load:** Archive processed data into `weblog.tar`.



### 7. Big Data Analytics with Spark

Leveraged PySpark for advanced insights.

* **Search Analysis:** Processed `searchterms.csv` to identify trending products (e.g., "gaming laptop").
* **Predictive Modeling:** Deployed a pre-trained Linear Regression model to forecast 2023 sales based on historical data.

---

## 👤 Author

[**Bagas Wahyu Herdiansyah**](https://www.linkedin.com/in/bagas-wahyu-herdiansyah/)

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.