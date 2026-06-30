
# Advanced SQL Database Audit & Data Cleaning Pipeline

## 📌 Project Overview
This repository contains a production-grade relational database portfolio focused on enforcing strict data isolation principles and 100% data integrity. The objective of this project was to take highly unstructured, messy source datasets and program an optimized SQL pipeline to scrub anomalies, eliminate architectural redundancy, and transform the data into clean, production-ready tables for downstream business intelligence.

## 🛠️ Tech Stack & SQL Concepts Used
* **Database Engine:** PostgreSQL (pgAdmin4)
* **Advanced Querying:** Common Table Expressions (CTEs), Multi-layered Subqueries, Window Functions
* **Database Architecture:** Schema Design, Performance Tuning, Data Isolation, Integrity Constraints

---

## 🚀 Key Database Engineering Achievements

* **Pristine Data Cleaning & Validation:** Engineered automated scripts to identify and isolate null configurations, clean inconsistent data types, and validate source transaction records before structural ingestion.
* **Query Optimization & Architecture:** Programmed performance-tuned queries using CTEs and window functions to compute moving metrics, accelerating baseline execution performance[cite: 1].
* **Schema Design & ERD Alignment:** Structured a clean relational model that enforces data isolation principles, significantly reducing data redundancy across tables[cite: 1].

---

## 📈 Sample SQL Implementation Blueprint

```sql
-- Example: Utilizing CTEs and Window Functions for Data Deduplication & Operational Audits
WITH RankedTransactions AS (
    SELECT 
        transaction_id,
        location_id,
        total_spent,
        transaction_timestamp,
        ROW_NUMBER() OVER (
            PARTITION BY transaction_id 
            ORDER BY transaction_timestamp DESC
        ) as row_num
    FROM staging_sales_table
    WHERE total_spent IS NOT NULL
)
SELECT 
    transaction_id,
    location_id,
    total_spent,
    transaction_timestamp
FROM RankedTransactions
WHERE row_num = 1;
```

🎯 Business Impact & Value Delivered
By transforming unorganized tracking files into an optimized relational database schema, this project ensures business teams have a reliable, single source of truth[cite: 1, 2]. Data ingestion latency is minimized, report rendering is accelerated, and underlying data integrity errors are completely removed at the database layer before ever reaching visual reporting tools like Excel or Looker Studio[cite: 1].
📬 Contact & Collaboration
Developer: Muideen Abiodun Ogunlowo[cite: 1, 2]
Email: ogunlowomuideenabiodun@gmail.com[cite: 1, 2]
Timezone: Fully aligned with UK & Central European Time (Zero Timezone Friction)[cite: 1]
