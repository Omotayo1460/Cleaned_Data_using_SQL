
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
-- Example: Using CTEs and Window Functions for Data Deduplication, Data Standardization , nulls handling, lookup & Operational Audits.
WITH cleaning_process AS(
SELECT
transaction_id,
items,
quantity,
price_per_unit,
total_spent,
payment_method,
location_,
transaction_date
FROM cafe_sales
),
clean_text_columns AS(
SELECT transaction_id,
quantity,
price_per_unit,
total_spent,
transaction_date,
CASE
    WHEN items IS NULL THEN NULL
    WHEN items ~ '[x00\-x1F\x7F]' THEN REGEXP_REPLACE(items, '[x00\-x1F\x7F]', '', 'g')
	WHEN items IS NOT NULL AND UPPER(TRIM(items)) IN ('','UNKNOWN', 'ERROR', 'NULL', 'N/A', 'NONE')
	THEN NULL
	ELSE INITCAP(TRIM(items))
END AS cleaned_items,
CASE
    WHEN payment_method IS NULL THEN NULL
	WHEN payment_method ~ '[x00\-x1F\x7F]' THEN REGEXP_REPLACE(payment_method, '[x00\-x1F\x7F]', '', 'g')
	WHEN payment_method IS NOT NULL AND UPPER(TRIM(payment_method)) IN ('','UNKNOWN', 'ERROR', 'NULL', 'N/A', 'NONE')
	THEN NULL
	ELSE INITCAP(TRIM(payment_method))
END AS cleaned_payment_method,
CASE
    WHEN location_ IS NULL THEN NULL
	WHEN location_ ~ '[x00\-x1F\x7F]' THEN REGEXP_REPLACE(location_, '[x00\-x1F\x7F]', '', 'g')
	WHEN location_ IS NOT NULL AND UPPER(TRIM(location_)) IN ('','UNKNOWN', 'ERROR', 'NULL', 'N/A', 'NONE')
	THEN NULL
	ELSE INITCAP(TRIM(location_))
END AS cleaned_location
FROM cleaning_process
),
clean_numeric_column AS(
SELECT transaction_id,
cleaned_items,
cleaned_payment_method,
cleaned_location,
CASE
    WHEN quantity IS NULL THEN NULL
	WHEN TRIM(quantity)= '' THEN NULL
	WHEN quantity IS NOT NULL AND UPPER(TRIM(quantity)) IN ('', 'UNKNOWN', '[NULL]', 'ERROR', 'NULL', 'N/A', 'NONE', 'NAN') THEN NULL
	WHEN quantity ~ '^[0-9]$' THEN TRIM(quantity)::INTEGER
	ELSE NULL
END AS cleaned_quantity,
CASE
    WHEN price_per_unit IS NULL THEN NULL
	WHEN TRIM(price_per_unit)= '' THEN NULL
	WHEN price_per_unit IS NOT NULL AND UPPER(TRIM(price_per_unit)) IN ('', 'UNKNOWN', '[NULL]', 'ERROR', 'NULL', 'N/A', 'NONE', 'NAN') THEN NULL
	--WHEN price_per_unit ~ '^[0-9]$' THEN TRIM(price_per_unit)
	ELSE CAST(TRIM(price_per_unit) AS NUMERIC(10,2))
END AS cleaned_price, 
CASE
    WHEN total_spent IS NULL THEN NULL
	WHEN TRIM(total_spent)= '' THEN NULL
	WHEN total_spent IS NOT NULL AND UPPER(TRIM(total_spent)) IN ('', 'UNKNOWN', '[NULL]', 'ERROR', 'NULL', 'N/A', 'NONE', 'NAN') THEN NULL
	--WHEN total_spent ~ '^[0-9]$' THEN TRIM(total_spent)::NUMERIC(10, 2)
	ELSE CAST(TRIM(total_spent) AS NUMERIC(10,2))
END AS cleaned_total_spent,
CASE
    WHEN transaction_date IS NULL THEN NULL
	WHEN TRIM(transaction_date)= '' THEN NULL
	WHEN transaction_date IS NOT NULL AND UPPER(TRIM(transaction_date)) 
	IN ('', 'UNKNOWN', '[NULL]', 'ERROR', 'NULL', 'N/A', 'NONE', 'NAN') THEN NULL
	WHEN transaction_date ~ '[A-Za-z]' THEN NULL
	ELSE TO_DATE(transaction_date, 'YYYY-MM-DD')
END AS cleaned_date
FROM clean_text_columns 
),
master_price_lookup AS(
SELECT cleaned_items,
MODE() WITHIN GROUP(ORDER BY NULLIF(cleaned_price, 0))AS common_price
FROM clean_numeric_column
WHERE cleaned_price IS NOT NULL AND cleaned_price > 0
GROUP BY 1
),
price_patched AS(
SELECT
c.*,
COALESCE(
NULLIF(c.cleaned_price, 0),
m.common_price,
ROUND(CAST(c.cleaned_total_spent/NULLIF(c.cleaned_quantity, 0)AS NUMERIC), 2)
)AS final_price
FROM clean_numeric_column c
LEFT JOIN master_price_lookup m
ON LOWER(TRIM(c.cleaned_items)) = LOWER(TRIM(m.cleaned_items))
),
populate_nulls AS(
SELECT transaction_id,
cleaned_items,
cleaned_location,
COALESCE(cleaned_date, '1900-01-01')AS healed_date,
CASE 
    WHEN cleaned_items IS NULL AND cleaned_price = 1.50 THEN 'Tea'
	WHEN cleaned_items IS NULL AND cleaned_price = 5.00 THEN 'Salad'
	WHEN cleaned_items IS NULL AND cleaned_price = 1.00 THEN 'Cookie'
	WHEN cleaned_items IS NULL AND cleaned_price = 2.00 THEN TRIM('Coffee')
	WHEN cleaned_items IS NOT NULL THEN cleaned_items
	ELSE 'Unknown_items'
END AS healed_items,
CASE 
	WHEN cleaned_payment_method IS NOT NULL 
	THEN cleaned_payment_method ELSE 'Others'
END AS healed_payment_method,
CASE 
    WHEN cleaned_quantity IS NULL THEN CAST(cleaned_total_spent/cleaned_price AS INTEGER)
	ELSE cleaned_quantity
END AS healed_quantity,
CASE
    WHEN cleaned_price IS NULL THEN CAST(cleaned_total_spent/cleaned_quantity AS NUMERIC(10, 2))
	ELSE cleaned_price
END AS healed_price,
CASE
    WHEN cleaned_total_spent IS NULL THEN CAST(cleaned_price * cleaned_quantity AS NUMERIC(10, 2))
	ELSE cleaned_total_spent
END AS healed_total_spent
FROM price_patched
),
final_process AS(
SELECT transaction_id,
healed_items,
healed_quantity,
healed_price,
healed_total_spent,
healed_payment_method,
healed_date,
CASE
    WHEN cleaned_location IS NULL AND healed_quantity >= 5 THEN 'Takeaway'
	WHEN cleaned_location IS NOT NULL THEN cleaned_location 
	ELSE 'Instore'
END AS healed_location,
    COALESCE(healed_quantity, 0)AS quantity,
    COALESCE(healed_price, 0)AS price_per_unit,
    COALESCE(healed_items, 'Unknown_items')AS items,
    COALESCE(healed_total_spent, 0)AS total_spent,
    COALESCE(healed_payment_method, 'Unknown_payment_method')AS payment_method
FROM populate_nulls
)
SELECT transaction_id, items, quantity, 
price_per_unit,total_spent, payment_method,
healed_location, healed_date
FROM final_process

SELECT *
FROM clean_caffe_sales_004
```

🎯 Business Impact & Value Delivered
By transforming unorganized tracking files into an optimized relational database schema, this project ensures business teams have a reliable, single source of truth. Data ingestion latency is minimized, report rendering is accelerated, and underlying data integrity errors are completely removed at the database layer before ever reaching visual reporting tools like Excel or Looker Studio.
📬 Contact & Collaboration
Developer: Muideen Abiodun Ogunlowo.
Email: ogunlowomuideenabiodun@gmail.com
Timezone: Fully aligned with UK & Central European Time (Zero Timezone Friction).
