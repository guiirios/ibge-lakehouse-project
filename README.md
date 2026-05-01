# 🇧🇷 IBGE Population Lakehouse on Databricks

> 🟢 **Project Status: In Progress**
>
> This project is currently under development. I am actively working on **Phase 1: Architecture Design**, including the creation of the end-to-end solution diagram.
>
> The repository will be continuously updated as new phases are completed, including data ingestion, transformation, and analytics.


> Building a modern Lakehouse pipeline using public Brazilian population data.

![Databricks](https://img.shields.io/badge/Platform-Databricks-red?style=for-the-badge\&logo=databricks)
![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge\&logo=python)
![Apache Spark](https://img.shields.io/badge/Apache%20Spark-Processing-orange?style=for-the-badge\&logo=apachespark)
![Delta Lake](https://img.shields.io/badge/Delta%20Lake-Storage-0A84FF?style=for-the-badge)
![SQL](https://img.shields.io/badge/SQL-Analytics-green?style=for-the-badge\&logo=postgresql)

---

## 📖 Project Overview

This project demonstrates how to build an end-to-end **Lakehouse data pipeline** using public population data from the Brazilian Institute of Geography and Statistics (**IBGE**).

Using **Databricks Free Edition**, the solution covers the full data lifecycle—from API ingestion to analytical insights—while applying modern data engineering best practices.

It is designed to provide hands-on experience with:

* Data ingestion from external APIs
* Distributed processing with Apache Spark
* Delta Lake storage
* SQL-based analytics
* Lakehouse architecture principles

---

## 🎯 Objectives

* Build a complete and scalable data pipeline
* Apply the Medallion Architecture (Bronze and Silver layers)
* Transform raw data into analytics-ready datasets
* Generate business insights using SQL
* Practice real-world data engineering workflows

---

## 🏗️ Solution Architecture

```text
IBGE API
   ↓
Databricks Free Edition
   ├── Bronze Layer (Raw Data)
   ├── Silver Layer (Cleaned Data)
   └── Analytics Layer (SQL Insights)
```

This architecture separates raw and refined data, improving:

* Data quality
* Reusability
* Traceability
* Maintainability

---

## 📊 Data Source

**Source:** IBGE SIDRA API
**Dataset:** Resident Population Estimates by State (UF)

* Public and free access
* JSON format
* Long historical time series
* No authentication required
* Ideal for analytical exploration

🔗 API Endpoint:
`https://apisidra.ibge.gov.br/values/t/6579/n3/all/v/9324/p/all`

---

## ⚙️ Technology Stack

| Category    | Technology              |
| ----------- | ----------------------- |
| Platform    | Databricks Free Edition |
| Language    | Python                  |
| Processing  | Apache Spark            |
| Storage     | Delta Lake              |
| Analytics   | SQL / Spark SQL         |
| Data Source | IBGE SIDRA API          |

---

## 🔄 Data Pipeline

### 1. Ingestion Layer (Bronze)

* Extract data from the IBGE API
* Store raw JSON data
* Load data into a Bronze Delta table
* Preserve original source structure for traceability

**Bronze Table:** `bronze.population_raw`

---

### 2. Transformation Layer (Silver)

* Parse JSON structure
* Rename and standardize columns
* Convert data types
* Remove invalid or null records
* Create analytics-ready datasets

**Silver Table:** `silver.population_by_state_year`

---

## 📈 Analytical Use Cases

This project enables analysis such as:

* Total population by year
* Population distribution by state
* Population growth over time
* Ranking of the most populous states
* Trend analysis across Brazil

Example business questions:

* Which states have grown the most over time?
* How has Brazil's population evolved historically?
* Which regions concentrate the largest populations?

---

## 📂 Repository Structure

```text
ibge-population-lakehouse/
├── architecture/
│   └── diagram.png
├── ingestion/
│   └── ingest_population_ibge.py
├── processing/
│   └── bronze_to_silver.py
├── analytics/
│   └── population_metrics.sql
└── README.md
```

---

## 🧠 Key Learnings

* Lakehouse architecture fundamentals
* API-based data ingestion
* Apache Spark transformations
* Delta Lake table management
* SQL analytics and reporting
* Data pipeline organization and best practices

---

## 🚀 Why This Project Matters

This project simulates a real-world data engineering workflow using a simple yet meaningful public dataset. It demonstrates the ability to:

* Design scalable data architectures
* Build robust ETL/ELT pipelines
* Work with cloud-native analytics tools
* Deliver actionable insights from raw data

---

## 📌 Skills Demonstrated

`Data Engineering` `Apache Spark` `Databricks` `Delta Lake` `Python` `SQL` `ETL` `Lakehouse Architecture` `API Integration`

---

