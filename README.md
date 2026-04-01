# Databricks Data Lakehouse Project

This repository showcases an **end-to-end Data Lakehouse implementation** built using **Databricks, PySpark, and Spark SQL**.

The project demonstrates how raw data is ingested, transformed, and modeled into **analytics-ready datasets** using modern data engineering practices.

This project was completed as part of a Databricks bootcamp and implemented by me to practice building a modern Data Lakehouse using PySpark and Spark SQL.

---

# 🏗️ Architecture

This project follows the **Medallion Architecture**:

### 🥉 Bronze Layer

* Raw data ingestion
* Schema inference
* Stored as Delta tables
* No transformation applied

### 🥈 Silver Layer

* Data cleaning and standardization
* Handling null values and duplicates
* Data validation and type casting
* Data integration from CRM and ERP systems

### 🥇 Gold Layer

* Dimensional modeling (Star Schema)
* Fact and Dimension tables
* Analytics-ready datasets

---

# 📖 Project Overview

This project includes:

* Data ingestion using PySpark
* Data transformation using Spark SQL
* Data modeling using Fact & Dimension tables
* Medallion architecture implementation
* Data orchestration using notebooks
* Analytics-ready dataset creation

---

# 🛠️ Technologies Used

* Databricks
* Apache Spark
* PySpark
* Spark SQL
* Delta Lake
* Medallion Architecture

---

# 📂 Project Structure

```
scripts/
│
├── init_lakehouse.ipynb
│
├── bronze/
│   └── bronze.ipynb
│
├── silver/
│   ├── silver_orchestration.ipynb
│   │
│   ├── crm/
│   │   ├── silver_crm_cust_info.ipynb
│   │   ├── silver_crm_prd_info.ipynb
│   │   └── silver_crm_sales_details.ipynb
│   │
│   └── erp/
│       ├── silver_erp_cust_az12.ipynb
│       ├── silver_erp_loc_a101.ipynb
│       └── silver_erp_px_cat_g1v2.ipynb
│
└── gold/
    ├── gold_dim_customer.ipynb
    ├── gold_dim_products.ipynb
    ├── gold_fact_sales.ipynb
    └── gold_orchestration.ipynb
```

---

# 🚀 Key Features

* End-to-end Data Lakehouse implementation
* Medallion Architecture (Bronze → Silver → Gold)
* PySpark-based ETL pipelines
* Spark SQL transformations
* Delta Lake storage
* Dimensional data modeling
* Notebook orchestration

---

# 🎯 Skills Demonstrated

* Data Lakehouse Architecture
* Databricks Workflow
* PySpark ETL Development
* Spark SQL Transformations
* Delta Lake Implementation
* Data Modeling (Star Schema)
* Data Engineering Best Practices

---

# 🔗 GitHub Repository

https://github.com/AriefDR/databricks_bootcamp_2026

---

# 🌟 About Me

Hi, I'm **Arief Dwi Rachmadian** 👋

I'm a **Data Engineer** focused on building modern data platforms and scalable data pipelines.
This project is part of my learning journey to strengthen my skills in **Databricks and PySpark-based data engineering**.

Tech stack I work with:

* PostgreSQL
* Databricks
* PySpark
* SQL
* Data Warehouse & Data Lakehouse Architecture
