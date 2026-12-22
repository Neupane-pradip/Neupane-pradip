<h1 align="center">Hi, I'm Pradip Neupane 👋</h1>

<p align="center">
  <strong>Data Engineering-focused MSc Data Science student at Tampere University</strong>
</p>

<p align="center">
  Building reliable data pipelines and analytics warehouses with Python, SQL, PostgreSQL, dbt, Docker, and Databricks, and reporting on them in Power BI.
</p>

<p align="center">
  <a href="https://github.com/Neupane-pradip/finland--mobility--intelligence">🚆 Finland Mobility</a> ·
  <a href="https://github.com/Neupane-pradip/retail-data-platform">🛒 Retail Data Platform</a> ·
  <a href="https://github.com/Neupane-pradip/tampere-transport-data-platform">🚌 Tampere Transport Platform</a> ·
  <a href="https://github.com/Neupane-pradip/weather-data-pipeline">🌦️ Weather Pipeline</a> ·
  <a href="https://github.com/Neupane-pradip/fpl-analytics-elt">⚽ FPL Analytics</a> ·
  <a href="https://github.com/Neupane-pradip/online-retail-sales-analytics">📊 Online Retail Analytics</a> ·
  <a href="https://www.linkedin.com/in/pradip-neupane-785bb4237/">💼 LinkedIn</a> ·
  <a href="mailto:neupanepradip32@gmail.com">✉️ Contact</a>
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img alt="SQL" src="https://img.shields.io/badge/SQL-336791?style=flat-square"/>
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
  <img alt="dbt" src="https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white"/>
  <img alt="DuckDB" src="https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black"/>
  <img alt="Snowflake" src="https://img.shields.io/badge/Snowflake-29B5E8?style=flat-square&logo=snowflake&logoColor=white"/>
  <img alt="Databricks" src="https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white"/>
  <img alt="Power BI" src="https://img.shields.io/badge/Power_BI-F2C811?style=flat-square"/>
  <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white"/>
</p>

---

## 👨‍💻 About me

I'm an MSc Data Science student at Tampere University with a background in software development and mathematics.

My main focus is **data engineering**. I learn by building end-to-end projects: collecting data from files and APIs, validating it, loading it into databases, modeling it for analytics, testing the pipeline, and making failures observable.

I'm currently targeting **data engineering internships, trainee positions, and junior data engineer roles**.

## 🚀 Featured data engineering projects

### 🚆 Finland Mobility Intelligence

**Databricks · PySpark · Delta Lake · Unity Catalog · SQL · pytest · GitHub Actions**

A daily Databricks pipeline that turns Finnish railway API data into punctuality metrics for long-distance trains between Helsinki, Tampere, and Turku.

<p align="center">
  <a href="https://github.com/Neupane-pradip/finland--mobility--intelligence">
    <img src="assets/finland-architecture.png" alt="Architecture of Finland Mobility Intelligence: the Digitraffic API feeds five Databricks steps (raw, Bronze, Silver, quality gate, Gold) and an AI/BI dashboard; a failed quality check stops the run and emails; two jobs run at 06:00 and 07:00; train IC 45 on 15 December is followed through every step" width="100%"/>
  </a>
</p>

**What I implemented:**
- Bronze, Silver, and Gold Delta tables (medallion architecture), scheduled as a five-task Databricks Job every morning
- A quality gate with 5 checks that stops the job before bad data reaches the Gold tables
- Safe reruns with `MERGE` and `replaceWhere`, plus a backfill for earlier days
- Late-arriving data found with Delta time travel and handled by a second job that reloads each day once its data is complete
- Silver, quality, and Gold logic in a tested Python package, run on local Spark by GitHub Actions on every push
- A Databricks AI/BI dashboard for punctuality by route and station

**Result:** across 2,596 trains over 24 days, 84.3% arrived on time (under 5 minutes late). Helsinki–Turku was the most punctual route at 97.2%; Tampere had the most late departures.

➡️ [Explore Finland Mobility Intelligence](https://github.com/Neupane-pradip/finland--mobility--intelligence)

---

### 🛒 Retail Data Platform

**Python · PostgreSQL · Docker Compose · dbt · GitHub Actions**

A retail data platform that takes raw CSV data through validated ingestion into PostgreSQL and then transforms it into an analytics-ready dbt warehouse.

<p align="center">
  <a href="https://github.com/Neupane-pradip/retail-data-platform">
    <img src="assets/retail-architecture.svg" alt="Animated architecture of the Retail Data Platform: CSV files are validated, rejected rows are saved with the reason, valid rows load into PostgreSQL, dbt builds the warehouse, and a reconciled, tested sales report comes out; GitHub Actions runs it on every push" width="100%"/>
  </a>
</p>

**What I implemented:**
- Validation and rejection reporting for customers, products, orders, and order items
- Transactional PostgreSQL loads and foreign-key protection
- Version-aware order upserts so older source records cannot overwrite newer data
- Replay-safe loading and duplicate handling
- Reconciliation between stored order totals and order-item totals
- dbt staging models, dimensions, fact tables, and reporting models
- Python tests and dbt data-quality tests
- GitHub Actions CI with PostgreSQL, migrations, pipeline execution, reconciliation, and dbt build/test
- Docker Compose setup that starts PostgreSQL with the schema migrations applied, so the whole project runs locally with one command

➡️ [Explore the Retail Data Platform](https://github.com/Neupane-pradip/retail-data-platform)

---

### 🚌 Tampere Public Transport Data Platform

**Python · GraphQL · PostgreSQL · JSON · Psycopg · unittest**

A real-world API pipeline that collects Tampere public transport departure data from Digitransit, stores raw snapshots, validates and transforms records, and loads observations into PostgreSQL.

<p align="center">
  <a href="https://github.com/Neupane-pradip/tampere-transport-data-platform">
    <img src="assets/tampere-architecture.svg" alt="Animated architecture of the Tampere Public Transport Data Platform: every 5 minutes departures are fetched from Digitransit with retries, saved as raw JSON, validated, loaded into PostgreSQL without duplicates and analysed with SQL, with each stage tracked" width="100%"/>
  </a>
</p>

**What I implemented:**
- GraphQL API ingestion for real-time and scheduled departure information
- Bounded retries for temporary server, timeout, and connection failures
- Raw timestamped JSON snapshots for traceability
- Validation and transformation before database loading
- Transactional PostgreSQL loads with duplicate protection
- Pipeline-run tracking with stages, outcomes, filenames, and row counts
- Automated unit and pipeline tests, including rollback testing
- SQL-based data quality, analysis, and monitoring
- Scheduled local collection workflow

➡️ [Explore the Tampere Transport Data Platform](https://github.com/Neupane-pradip/tampere-transport-data-platform)

---

### 🌦️ Weather Data Pipeline

**Python · PostgreSQL · Pandas · Streamlit**

A multi-city weather pipeline that collects temperature data for Helsinki, London, and Berlin and turns it into historical records and an interactive dashboard.

<p align="center">
  <a href="https://github.com/Neupane-pradip/weather-data-pipeline">
    <img src="assets/weather-architecture.svg" alt="Animated architecture of the Weather Data Pipeline: every 15 minutes the current temperature for Helsinki, London and Berlin is fetched from Open-Meteo with retries, validated, and stored in PostgreSQL without duplicates; a Streamlit dashboard reads the history" width="100%"/>
  </a>
</p>

**Highlights:**
- Scheduled 15-minute data collection
- API retries and per-city failure handling
- PostgreSQL persistence and duplicate prevention
- Timestamped logging
- Automated retry testing
- Streamlit dashboard for temperature history

➡️ [Explore the Weather Data Pipeline](https://github.com/Neupane-pradip/weather-data-pipeline)

---

### ⚽ FPL Analytics ELT

**Python · DuckDB · SQL · pytest · GitHub Actions**

A daily ELT pipeline that turns live Fantasy Premier League API data into a DuckDB star schema and builds an append-only price history that survives every rebuild.

<p align="center">
  <a href="https://github.com/Neupane-pradip/fpl-analytics-elt">
    <img src="assets/fpl-architecture.svg" alt="Animated architecture of the FPL Analytics ELT pipeline: a daily GitHub Actions run restores yesterday's database, extracts the FPL API, loads raw tables, builds a star schema, passes a 7-check quality gate, appends a daily snapshot, and uploads the database for the next run" width="100%"/>
  </a>
</p>

**What I implemented:**
- API extraction with a request timeout and raw JSON storage for traceability
- DuckDB star schema (player, team, gameweek dimensions and a season-stat fact table) built with SQL
- A 7-check SQL quality gate (keys, required values, references, value ranges) that stops bad loads and sends a Slack alert
- Incremental, append-only daily snapshots with idempotent re-runs (composite primary key, transactional replace) to track player price changes
- Price-change analysis with SQL window functions (`LAG`, `QUALIFY`)
- Scheduled GitHub Actions run that carries the database between stateless runners as a 90-day artifact
- 13 pytest tests run in CI on every push, using a fake API response so they need no network

➡️ [Explore FPL Analytics ELT](https://github.com/Neupane-pradip/fpl-analytics-elt)

---

### 📊 Online Retail Sales Analytics *(in progress)*

**Power BI · DAX · Power Query · Python**

A Power BI project on 1 million+ real transactions from a UK online retailer, focused on data quality and modelling.

**Highlights so far:**
- Star schema with a sales fact table and product, customer, and date dimensions
- Data cleaning in Power Query, with every business rule documented
- Cancellation rate corrected from 7.3% to 2.4% after cleaning
- KPIs checked independently with a Python script
- Overview and Products pages finished; Customers and Data Quality pages still to come

➡️ [Explore Online Retail Sales Analytics](https://github.com/Neupane-pradip/online-retail-sales-analytics)

## 🧰 Skills demonstrated in my projects

| Area | Technologies & practices |
|---|---|
| **Programming** | Python, SQL, PySpark, DAX |
| **Data Engineering** | ETL/ELT, API ingestion, validation, dimensional modeling, analytics transformations |
| **Databases** | PostgreSQL, DuckDB |
| **Lakehouse** | Databricks, Delta Lake, medallion architecture, Databricks Jobs |
| **Transformation** | dbt Core, SQL models, staging, dimensions, fact tables |
| **Infrastructure** | Docker, Docker Compose |
| **APIs & Formats** | REST, GraphQL, JSON, CSV |
| **Reliability** | Transactions, retries, logging, duplicate protection, idempotent append-only loads, reconciliation, rollback |
| **Data Quality** | Validation rules, rejection reports, dbt tests, SQL quality checks |
| **Testing & CI** | pytest, unittest, integration testing, GitHub Actions |
| **Analytics & BI** | Power BI, Power Query, Databricks AI/BI dashboards, Pandas, Streamlit |
| **Development** | Git, GitHub, environment-based configuration |

## 🏅 Accreditation

**Databricks Academy**
- Accreditation — Databricks Fundamentals · October 2026
- Knowledge Badge — Advanced Techniques with Apache Spark Declarative Pipelines · December 2026
- Knowledge Badge — Build Data Pipelines with Apache Spark Declarative Pipelines · December 2026
- Knowledge Badge — DevOps Essentials for Data Engineering · December 2026
- Knowledge Badge — Deploy Workloads with Lakeflow Jobs · November 2026
- Knowledge Badge — Data Ingestion with Lakeflow Connect · November 2026

**Snowflake** — [University Platform Skills Badge](https://achieve.snowflake.com/18f5eab3-c1d8-42c5-8c2b-92cdbd546dee) · November 2026  
**DataCamp** — Data Engineer in Python · September 2026

➡️ [Verify all Databricks and Snowflake credentials](https://www.credential.net/profile/pradipneupane84319/wallet)

## 📚 Currently developing

I'm continuing to deepen my data engineering skills through progressively more realistic projects, with focus on:

- Workflow orchestration and scheduling
- Incremental and historical data loading at larger scale (started with daily snapshots in FPL Analytics ELT)
- Cloud data engineering
- Monitoring and data observability
- Deeper Databricks skills: Unity Catalog, Delta Lake, and PySpark
- Snowflake
- Power BI reporting and visualization
- Microsoft Azure and Microsoft Fabric

## 🎓 Education

**MSc in Data Science — Tampere University**  
In progress · First semester completed · Expected graduation: December 2027

**BSc in Computing Science and Electrical Engineering**  
Completed · Major: Software Development · Minor: Mathematics

## 📫 Let's connect

I'm interested in data engineering internships, trainee opportunities, junior roles, and collaboration on practical data projects.

**Email:** [neupanepradip32@gmail.com](mailto:neupanepradip32@gmail.com)  
**LinkedIn:** [pradip-neupane-785bb4237](https://www.linkedin.com/in/pradip-neupane-785bb4237/)

---

<p align="center">
  <em>Learning data engineering by building systems that collect, validate, transform, test, and explain real data.</em>
</p>
