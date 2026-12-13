# 🧸 Maven Fuzzy Factory — End-to-End E-Commerce SQL Analytics

**PostgreSQL | SQL Data Analytics | Database Design | Business Intelligence | Query Optimization**

An end-to-end SQL analytics portfolio project built around the Maven Fuzzy Factory e-commerce dataset. The project demonstrates how relational database design and analytical SQL can be used to investigate product performance, revenue trends, customer behaviour, marketing channel performance, cross-selling, and refunds.

The repository includes the source datasets, a data dictionary, a consolidated PostgreSQL project script, and screenshots documenting selected SQL work.

---

## 📌 Project Overview

Maven Fuzzy Factory is an e-commerce toy retailer dataset containing information about products, website sessions, pageviews, orders, order items, and refunds.

The objective of this project is to build a structured SQL analytics workflow that moves from database design and data loading to business-focused analysis, reusable database routines, data-quality automation, and indexing.

Rather than presenting isolated SQL queries, the project organizes the work into six stages:

1. Relational database schema design
2. Data loading and validation
3. Business analysis using JOINs and subqueries
4. Advanced analysis using CTEs and window functions
5. Stored procedures and trigger-based controls
6. Indexing and query-plan inspection using EXPLAIN ANALYZE

## 🎯 Business Objectives

The analysis is designed to answer questions such as:

- Which products generate the highest revenue, profit, and profit margin?
- How does revenue change month over month?
- Which products have comparatively high refund rates?
- Which products are frequently purchased together?
- Which marketing sources and campaigns generate orders and revenue?
- How do conversion rates differ across traffic sources?
- How does revenue differ for orders attributed to new versus repeat website sessions?
- Which customers fall into high-, medium-, and low-spending groups?
- What are the highest-revenue days within each month?
- How can database routines and constraints support refund data quality?

---

## 📂 Repository Structure

| Folder / File | Purpose |
|---|---|
| [Raw Data/](Raw%20Data/) | Original source CSV files, compressed website-session data, and data dictionary |
| [SQL/](SQL/) | Main PostgreSQL project script and SQL-related files |
| [Screenshots/](Screenshots/) | Screenshots documenting selected SQL outputs and project work |
| [Project Documentation/](Project%20Documentation/) | Supporting project documentation |
| [SQL/Maven_Fuzzy_Factory_SQL_Project.sql](SQL/Maven_Fuzzy_Factory_SQL_Project.sql) | Consolidated SQL workflow covering all six project stages |

## 📊 Dataset & Source Files

**Dataset:** Maven Fuzzy Factory — E-Commerce Toy Retailer

**Source:** [Maven Analytics Data Playground](https://mavenanalytics.io/data-playground)

The repository's `Raw Data/` folder currently contains the following source assets:

| File | Description |
|---|---|
| `products.csv` | Product master data |
| `orders.csv` | Order-level transactions |
| `order_items.csv` | Individual items within orders |
| `order_item_refunds.csv` | Refund transactions |
| `website_sessions.zip` | Compressed website source data; inspect the archive to confirm which CSV files it contains |
| `maven_fuzzy_factory_data_dictionary.csv` | Field definitions and table descriptions |

The SQL script documents the expected dataset row counts:

| Table | Expected Rows |
|---|---:|
| products | 4 |
| website_sessions | 472,871 |
| website_pageviews | 1,188,124 |
| orders | 32,313 |
| order_items | 40,025 |
| order_item_refunds | 1,731 |
| **Total** | **1,735,068** |

*These are the expected counts documented in the SQL workflow. They should be confirmed against the loaded PostgreSQL tables when the script is executed.*

### Preparing the compressed source data

Extract the ZIP file before loading the website-session data. For example, in PowerShell:

```powershell
Expand-Archive -Path ".\Raw Data\website_sessions.zip" -DestinationPath ".\Raw Data\"
```

The current repository listing does not show a separate `website_pageviews.csv` file. However, the master SQL script expects both `website_sessions.csv` and `website_pageviews.csv`. After extraction, check whether both are present; obtain or add the missing pageviews CSV before running the full load if it is not in the archive. Follow the data dictionary to understand the columns, identifiers, and relationships before loading the source files.

---

## 🗄️ Database Design

**Database platform:** PostgreSQL

The project defines six relational tables:

| Table | Role |
|---|---|
| `products` | Product master information |
| `website_sessions` | Website traffic and session attributes |
| `website_pageviews` | Page-level website activity |
| `orders` | Order-level revenue and cost information |
| `order_items` | Product-level order details |
| `order_item_refunds` | Refund transactions |

### Schema design and integrity

The DDL implementation includes:

- Primary keys for unique record identification.
- Foreign keys for key relationships between sessions, pageviews, products, orders, order items, and refunds.
- CHECK constraints for positive prices, costs, and refund amounts, alongside order cost-versus-price validation.
- PostgreSQL data types such as `TIMESTAMP`, `BOOLEAN`, `BIGINT`, `DECIMAL`, and `GENERATED BY DEFAULT AS IDENTITY`.

The schema is designed to preserve transactional relationships and enforce core data-integrity rules.

---

## ⚙️ Project Workflow

### Step 1 — Database Schema (DDL)

Created the relational structure for the six core tables.

**SQL concepts:**
- CREATE TABLE
- Primary and foreign keys
- CHECK constraints
- Identity columns
- Numeric and timestamp data types

**Purpose:** Establish a structured foundation for e-commerce transaction and website activity analysis.

### Step 2 — Data Loading & Validation

The master SQL script contains PostgreSQL `COPY` statements for bulk-loading the six tables.

The documented dependency order is:

```text
products
   |
website_sessions
   |
website_pageviews
   |
orders
   |
order_items
   |
order_item_refunds
```

The workflow also includes identity-sequence synchronization and row-count verification queries.

**Important setup:** Update the local file paths in the `COPY` statements to match your machine before running the script. The script currently contains example Windows paths. It also temporarily changes `session_replication_role` during bulk loading; this requires suitable database privileges and should only be used with care in a controlled setup.

### Step 3 — Business Analysis: JOINs & Subqueries

The SQL script includes eight business-focused analytical queries:

| # | Analysis | Business Purpose |
|---:|---|---|
| 1 | Product revenue, cost and profit | Identify profitable products and margins |
| 2 | Monthly revenue trends | Understand revenue movement and order value |
| 3 | Refund rate by product | Identify products associated with refunds |
| 4 | Cross-sell analysis | Examine products purchased together |
| 5 | Traffic sources by revenue | Compare marketing source and campaign performance |
| 6 | Conversion rate by traffic source | Evaluate session-to-order conversion |
| 7 | New vs. repeat-session attribution | Compare order and revenue contribution by session type |
| 8 | Clean vs. refunded orders | Understand refund-related order distribution |

**SQL techniques:** INNER JOIN, LEFT JOIN, GROUP BY, aggregate functions, CASE expressions, COALESCE, NULLIF, and subqueries.

### Step 4 — Advanced SQL: CTEs & Window Functions

The project includes eight advanced analytical query patterns:

| Technique / Analysis | Application |
|---|---|
| SUM() OVER() | Cumulative revenue analysis |
| LAG() | Month-over-month revenue comparison |
| RANK() | Product revenue ranking |
| Customer order sequencing | Order-frequency analysis |
| RANK() with PARTITION BY | Top revenue days within each month |
| AVG() OVER() | Product performance versus average |
| LAG() on refund rates | Month-over-month refund trend comparison |
| NTILE(3) | High-, medium-, and low-spending customer segmentation |

**SQL concepts:** Common Table Expressions (CTEs), window functions, partitioning, ranking, running totals, and analytical segmentation.

### Step 5 — Stored Procedures & Triggers

The project defines four reusable stored procedures:

| Procedure | Purpose |
|---|---|
| `get_product_sales_summary` | Product-level sales, revenue, cost, profit, and margin summary |
| `get_monthly_revenue_report` | Monthly revenue and order reporting for a selected year |
| `get_refund_analysis` | Refund analysis for a selected date range |
| `get_traffic_performance` | Traffic and conversion analysis for a selected date range |

It also defines three refund-related triggers:

1. **Refund audit logging:** records new refund insertions in an audit table.
2. **Positive refund validation:** blocks refund amounts that are zero or negative.
3. **Refund-versus-item-price validation:** blocks a refund amount greater than the original item price.

These definitions demonstrate PostgreSQL PL/pgSQL, trigger functions, parameterized procedures, and database-level data-quality controls. **Implementation caveat:** the procedure bodies currently contain bare `SELECT` statements. In PL/pgSQL, a query that returns rows must have an output destination; calling these procedures as written can fail with a “query has no destination for result data” error. Before presenting the procedures as fully runnable report routines, revise their output handling (for example, use `refcursor` outputs or implement them as set-returning functions) and test each call.

### SQL validation notes

Before treating every analytical output as a final business KPI, review the aggregation grain in the current script:

- The monthly revenue query joins `orders` to `order_items` but sums the order-level `orders.price_usd`. Orders with multiple item rows can therefore be counted more than once. Aggregate from `orders` alone for order-level revenue, or aggregate item-level revenue from `order_items` consistently.
- The clean-versus-refunded order query joins orders directly to refund rows. An order with multiple refund records can appear more than once. Aggregate refunds to one row per order or use an existence check before classifying orders.
- The repeat/new analysis uses `is_repeat_session` from the session associated with an order. Treat this as session-based attribution, not a definitive customer-lifecycle classification.

These are validation points in the current SQL implementation, not verified business findings.

### Step 6 — Performance Optimization & Indexing

The SQL script defines **21 indexes across five tables**:

| Table | Indexes Defined |
|---|---:|
| orders | 5 |
| order_items | 4 |
| order_item_refunds | 3 |
| website_sessions | 5 |
| website_pageviews | 4 |
| **Total** | **21** |

The implementation uses single-column and composite indexes on selected date, identifier, traffic-source, campaign, device, and URL fields.

The script also includes:

- `EXPLAIN ANALYZE` before index creation.
- `EXPLAIN ANALYZE` after index creation.
- Index inventory queries using PostgreSQL system catalogs.
- Comments on cases where indexes may not be beneficial, such as small tables, low-cardinality fields, and write-heavy workloads.

**Note:** The repository contains the SQL definitions and comparison queries. Actual execution plans and measured speed improvements should be reported only after running the queries in the target PostgreSQL environment.

---

## 🖼️ Project Screenshots

The [Screenshots folder](Screenshots/) contains the project's existing visual evidence.

Selected screenshots:

### 1. Customer Order Frequency Analysis

![Customer Order Frequency Analysis](Screenshots/Screenshot%202026-05-28%20010830.png)

### 2. Refund Rate Trend Using LAG()

![Refund Rate Trend](Screenshots/Screenshot%202026-05-28%20010918.png)

### 3. Refund Analysis Stored Procedure

![Refund Analysis Stored Procedure](Screenshots/Screenshot%202026-05-28%20011007.png)

---

## 🛠️ Tools & Technologies

| Technology | Usage |
|---|---|
| PostgreSQL | Relational database and analytical SQL |
| SQL | Data definition, loading, querying, and analysis |
| PL/pgSQL | Stored procedures and trigger functions |
| pgAdmin 4 | PostgreSQL database management environment |
| EXPLAIN ANALYZE | Query-plan inspection and performance analysis |
| Git & GitHub | Project versioning and documentation |

---

## 🧠 Skills Demonstrated

- Relational database design and normalization concepts
- Primary keys, foreign keys, and database constraints
- Bulk data loading and validation workflows
- Complex multi-table JOINs and subqueries
- Aggregations and business KPI calculations
- CTEs and advanced window functions
- Revenue, profitability, conversion, and refund analysis
- Customer segmentation and cross-sell analysis
- PL/pgSQL stored procedures and trigger functions
- Audit logging and database-level validation
- Index design and query-plan inspection
- Translating business questions into SQL analysis

---

## 🚀 How to Run the Project

1. Install PostgreSQL and open your preferred SQL client, such as pgAdmin 4.
2. Clone or download this repository.
3. Review the files in [Raw Data/](Raw%20Data/) and the data dictionary.
4. Extract `website_sessions.zip` into the raw-data folder.
5. Open [Maven_Fuzzy_Factory_SQL_Project.sql](SQL/Maven_Fuzzy_Factory_SQL_Project.sql).
6. Create or select the intended database and prepare the six source tables.
7. Update the local CSV file paths in the `COPY` statements.
8. Execute the schema and data-loading sections in the documented dependency order.
9. Verify table counts and relationships before proceeding.
10. Run the analytical queries, procedures, triggers, and indexing sections.
11. Compare the relevant `EXPLAIN ANALYZE` output before and after indexing.

**Execution note:** The master SQL file is a consolidated workflow, not a universally path-independent one-click installer. Review the database setup, permissions, CSV paths, and execution order for your environment before running it.

---

## 📁 Key Project Links

- **[Complete GitHub Repository](https://github.com/codernav01/Maven-fuzzy-factory-sql-analytics)**
- [Raw Data](https://github.com/codernav01/Maven-fuzzy-factory-sql-analytics/tree/main/Raw%20Data)
- [SQL Scripts](https://github.com/codernav01/Maven-fuzzy-factory-sql-analytics/tree/main/SQL)
- [Screenshots](https://github.com/codernav01/Maven-fuzzy-factory-sql-analytics/tree/main/Screenshots)
- [Master SQL Project File](https://github.com/codernav01/Maven-fuzzy-factory-sql-analytics/blob/main/SQL/Maven_Fuzzy_Factory_SQL_Project.sql)

---

## 👤 Author

**Navjot Singh**

Data Analytics | SQL | PostgreSQL | Python | Business Intelligence

- GitHub: [@codernav01](https://github.com/codernav01)

---

*This project is intended for educational and portfolio demonstration. Dataset ownership and usage terms remain with the original dataset publisher. Analytical conclusions should be supported by executed SQL results.*
