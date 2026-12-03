## 👩‍💻 About Me

Hi, I'm Qiuxia Fu, based in Stockholm. I work where **data, AI and delivery** meet: I build data pipelines and warehouses that business teams can trust, and I know what it takes to deliver data projects on time, with the right quality.

For three years I managed AI training-data projects at TikTok (ByteDance) and Magic Data Tech. That work showed me how much good decisions depend on good data, so I went deeper into the technical side and I build my own projects as follows:

**Background**
- 💼 **AI Project Manager at TikTok (ByteDance):** owned delivery of AI/LLM training-data pipelines for TikTok, CapCut and Lark at 99%+ data fidelity; built SQL dashboards to find bottlenecks, improving delivery efficiency by 20% and cutting lead time by 5–10 days
- 🤝 Led annotation teams and external suppliers: specifications, QA, supplier selection and negotiation (PMP-certified)
- 🎓 **M.Sc. in Information Systems, Stockholm University** (Data Warehousing, Big Data with NoSQL, System Integration); thesis on AI-enabled GDPR compliance screening

## 🚀 Featured Projects

### 🛒 Olist E-Commerce Data Platform: one dataset, three iterations

> **Problem:** An e-commerce business has orders, customers and products in separate raw tables. Analysts can't answer "revenue by customer region over time" consistently, and when a customer moves, their history is overwritten. Each iteration answers a new question: *Can analysts trust the model? Can it run daily without me? Can it run in the cloud, securely and cheaply?*

#### 1) [Dimensional data warehouse](https://github.com/Qiuxia-Fu/Olist-E-Commerce-Order-Data-Warehouse)
`dbt` `PostgreSQL` `Docker`
- **Kimball star schema** (10 dbt models: staging → snapshot → marts) over 99K orders, with grain and conformed dimensions defined in a bus matrix
- **SCD Type 2** customer dimension via dbt snapshots; fixed a non-unique natural key with window-function deduplication

#### 2) [Daily incremental pipeline](https://github.com/Qiuxia-Fu/Airflow-Orchestrated-Incremental-ETL-Pipeline)
`Airflow` `Docker` `GitHub Actions`
- Airflow-orchestrated **watermark-based extraction** with idempotent writes, so failed runs can be retried without duplicates
- **CI** runs unit tests and dbt data tests on every pull request

#### 3) [Cloud warehouse on BigQuery](https://github.com/Qiuxia-Fu/Olist-BigQuery-DW)
`GCP` `BigQuery` `dbt` `GitHub Actions` `Cloud Run`
- GCS landing zone → partitioned BigQuery raw layer → dbt, with row-count reconciliation; upgraded the SCD2 join from current-version to **point-in-time**
- **Benchmarked partitioning + clustering**: billed bytes for a seller-by-month query dropped ~62x (654 MB → 10.5 MB) at 100x scale
- Daily runs via GitHub Actions with **Workload Identity Federation** (no service account keys); read-only FastAPI service on Cloud Run

### 🚕 NYC Taxi Trip Data: one dataset, two iterations

> **Problem:** 22.6M trip records are too large to handle comfortably in pandas. The question was not just "use Spark" but *when Spark actually helps, what makes it slow*, and what a file-based data lake still can't do.

#### 1) [PySpark batch pipeline](https://github.com/Qiuxia-Fu/NYC_Taxi_PySpark_Batch)
`PySpark` `Python` `Parquet`
- A **Bronze / Silver / Gold** PySpark pipeline with data-quality filtering, broadcast joins to reference dimensions, and Hive-partitioned Parquet output
- A **benchmark against a memory-aware pandas baseline** on the same hardware. pandas won by 2.5x, and I traced why: a non-splittable input format, redundant logging passes and untuned shuffle partitions, not a lack of parallelism

#### 2) [Databricks lakehouse](https://github.com/Qiuxia-Fu/nyc-taxi-databricks-lakehouse)
`Databricks` `Delta Lake` `Unity Catalog` `PySpark` `Lakeflow Jobs`
- Rebuilt the pipeline as a **Delta Lake Medallion lakehouse** with an explicit data contract and 8 quality rules; row counts **reconcile at every layer**, from 22.6M raw rows to Gold
- Profiled **55 business-key collisions** (1 true duplicate, 54 distinct trips) to design a **deterministic surrogate key**, then built **idempotent CDC upserts with MERGE**: re-runs affect 0 rows
- Orchestrated as a **Git-sourced Databricks Job** (bronze → silver → apply_changes → gold) with assertion-based quality gates, and **least-privilege Unity Catalog grants** by Medallion layer

### 📺 [YouTube Data ELT Pipeline](https://github.com/Qiuxia-Fu/YouTube-ELT)
`Python` `Airflow` `Docker` `GitHub Actions` `PostgreSQL` `pytest`

> **Problem:** Channel performance data (views, likes, comments) lives behind an API and changes every day. It needs to land in a database automatically and be checked for quality before anyone uses it.

- A daily ELT pipeline: YouTube Data API → PostgreSQL staging → core schema, orchestrated by **3 Airflow DAGs**
- Fully containerized with Docker Compose (Postgres, Redis, Airflow webserver, scheduler and worker)
- SODA data-quality checks plus **pytest** unit and integration tests in GitHub Actions CI/CD

## 📂 Other Projects

- **💎 [Jewelry Retail BI Dashboard](https://app.powerbi.com/view?r=eyJrIjoiMzg3NmJhZjQtMWVlNC00Yjc3LWI4NjEtMjYxYWFmYWFiOGQyIiwidCI6IjAzMTUxMzIxLWYwMDEtNDIxOC1hM2I5LTRkODM1MzgxNzRjYiJ9):** lets management see where revenue comes from (market, product, season). Star schema across multiple fact tables, an ETL pipeline and an interactive Power BI dashboard. `Power BI` `DAX` `SQL`
- **📉 [Telco Customer Churn Analysis](https://github.com/Qiuxia-Fu/Telco-Customer-Churn-Analysis):** finds which customers are most likely to leave. New customers churn at 46%, nearly 7x the rate of long-tenure customers; the top 3 risk segments were validated in SQL. `Python` `pandas` `SQL`

## 🧰 Tech Stack

**Languages:** Python, SQL  
**Cloud & Warehouses:** GCP (BigQuery, Cloud Storage, Cloud Run), Databricks, PostgreSQL  
**Transformation & Modeling:** dbt, PySpark, pandas, Kimball dimensional modeling  
**Orchestration:** Apache Airflow, GitHub Actions  
**Quality & DevOps:** dbt tests, SODA, pytest, Docker, Git, CI/CD  
**BI:** Power BI, DAX

## 🔭 What I'm Working Toward

Data Engineer roles in Stockholm / Sweden. Feel free to reach out on [LinkedIn](https://www.linkedin.com/in/qiuxia-fu-109736324/) or by email at rionafu1005@gmail.com.
