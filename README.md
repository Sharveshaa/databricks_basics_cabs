# End-to-End Data Engineering Project — Transportation Analytics (Databricks SDP)

This project demonstrates an end-to-end modern data engineering pipeline built using **Python, Spark, and Databricks LakeFlow Spark Declarative Pipelines (SDP)** in a transportation domain. The goal is to simulate a real-world enterprise scenario where a growing ride-hailing company needs faster, region-specific analytics with minimal operational overhead.

The project is built entirely using the **Databricks Free Edition** and follows a **Medallion Architecture (Bronze → Silver → Gold)** with incremental streaming, CDC handling, and role-based access control.

---

## 📌 Problem Statement

A fictional ride-hailing company, **GoodCabs**, operates across multiple cities in India. As the business scales, regional managers face delays in receiving actionable data and must manually export and reshape dashboards.

The data team decides to modernize their platform using **LakeFlow Spark Declarative Pipelines**, aiming to:

- Deliver faster region-level analytics
- Reduce manual pipeline orchestration
- Enable incremental processing
- Improve maintainability and innovation

---

## 🧠 Key Concepts Demonstrated

- Declarative vs Imperative data pipelines
- LakeFlow Spark Declarative Pipelines (SDP)
- Materialized views & streaming tables
- Auto CDC (Change Data Capture)
- Incremental processing
- Autoloader streaming ingestion
- Medallion architecture
- Unity Catalog access control
- Region-specific analytics views
- Continuous pipeline execution

---

## 🏗 Architecture Overview

```
Mobile App → OLTP → S3 (CSV Files)
                  ↓
              Bronze Layer
                  ↓
              Silver Layer
                  ↓
              Gold Layer (Analytics Views)
```

Data is ingested from Amazon S3, processed through Bronze, Silver, and Gold layers, and exposed as analytics-ready views for regional managers.

---

## 📂 Dataset

Two primary datasets:

1. **City (Dimension Table)**
   - city_id
   - city_name

2. **Trips (Fact Table)**
   - trip_id
   - business_date
   - city_id
   - passenger ratings
   - driver ratings
   - distance
   - revenue

Additionally, a **Calendar Dimension** is programmatically generated.

---

## 🥉 Bronze Layer

Raw ingestion layer.

- City data ingested as materialized view
- Trips data ingested as streaming table using Autoloader
- Metadata columns added:
  - file_name
  - ingest_timestamp
- Change Data Feed enabled

Purpose:
Store raw, auditable, incremental data.

---

## 🥈 Silver Layer

Cleaned and validated layer.

- Column standardization
- Metadata tracking
- Validation rules (expectations)
- Auto CDC upserts
- Schema evolution support
- Calendar dimension generation

Purpose:
Business-ready structured data.

---

## 🥇 Gold Layer

Analytics and consumption layer.

- Join Trips + City + Calendar
- Fully denormalized analytics table
- City-specific views for regional managers
- BI / AI ready datasets

Purpose:
Optimized for dashboards and decision-making.

---

## ⚡ Incremental Streaming

- Trips data uses Autoloader
- Only new files are processed
- Pipeline runs in continuous mode
- Supports real-time ingestion
- Avoids full reprocessing

This simulates production-grade streaming pipelines.

---

## 🔐 Data Governance

Unity Catalog is used for:

- Role-based access control (RBAC)
- City-level permissions
- Regional manager isolation
- Secure data sharing

Each city manager only sees their own analytics view.

---

## 🚀 Benefits of Declarative Pipelines

- 60–70% less code than procedural pipelines
- Automatic orchestration
- Built-in CDC handling
- Incremental processing
- Fewer operational errors
- Faster development
- Enterprise-grade scalability

---

## 🛠 Tools & Technologies

- Databricks (Free Edition)
- Python
- Apache Spark
- LakeFlow Spark Declarative Pipelines
- Amazon S3
- Unity Catalog
- Delta Lake
- Streaming Autoloader
- SQL

---

## ▶ How to Run

1. Create Databricks Free Edition account
2. Upload datasets to Amazon S3
3. Configure external location
4. Import project notebooks
5. Create catalog + schemas
6. Build SDP pipelines
7. Run in triggered or continuous mode
8. Verify Bronze → Silver → Gold outputs

---

## 📈 Outcomes

- Automated regional analytics
- Near real-time incremental updates
- City-specific dashboards ready
- Reduced operational complexity
- Scalable modern data platform

---

## 🎯 Learning Goals

This project teaches:

- Modern lakehouse architecture
- Declarative pipeline design
- Streaming data engineering
- CDC patterns
- Data governance
- Incremental analytics pipelines
- Real-world enterprise workflow

---

## 📌 Conclusion

This project proves how declarative pipelines simplify enterprise data engineering. Instead of writing large orchestration-heavy codebases, engineers can focus on business logic while Databricks handles execution, scaling, and optimization.

A production-ready pipeline can be built with minimal infrastructure using free tools.

---

Built as a hands-on learning project exploring modern Databricks data engineering patterns.

