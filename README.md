<h1 align="center">Hi, I'm Pradip Neupane 👋</h1>

<p align="center">
  <strong>MSc Data Science student at Tampere University, focused on data engineering</strong>
</p>

<p align="center">
  I build tested data pipelines and analytics warehouses with Python, SQL, Databricks, PostgreSQL and dbt.<br/>
  Looking for a <strong>data engineering internship, trainee position or junior role</strong>.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/pradip-neupane-785bb4237/">💼 LinkedIn</a> ·
  <a href="mailto:neupanepradip32@gmail.com">✉️ neupanepradip32@gmail.com</a>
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

## 🚀 Featured projects

### 🚆 [Finland Mobility Intelligence](https://github.com/Neupane-pradip/finland--mobility--intelligence)

**Databricks · PySpark · Delta Lake · Unity Catalog · SQL · pytest · GitHub Actions**

A daily Databricks pipeline that turns Finnish railway API data into punctuality metrics for long-distance trains between Helsinki, Tampere and Turku.

<p align="center">
  <a href="https://github.com/Neupane-pradip/finland--mobility--intelligence">
    <img src="assets/finland-architecture.png" alt="Architecture of Finland Mobility Intelligence: the Digitraffic API feeds five Databricks steps (raw, Bronze, Silver, quality gate, Gold) and an AI/BI dashboard; a failed quality check stops the run and emails; two jobs run at 06:00 and 07:00; train IC 45 on 15 December is followed through every step" width="100%"/>
  </a>
</p>

- Bronze, Silver and Gold Delta tables, built every morning by a scheduled Databricks Job
- A quality gate with 5 checks that stops bad data before it reaches Gold
- Safe reruns, plus a second job that reloads each day once late-arriving data is complete
- Transformation logic in a tested Python package, run on local Spark in CI

**Result:** across 2,596 trains over 24 days, 84.4% arrived on time (under 5 minutes late). Helsinki–Turku was the most punctual route at 97.2%.

### 🛒 [Retail Data Platform](https://github.com/Neupane-pradip/retail-data-platform)

**Python · PostgreSQL · dbt · Docker Compose · GitHub Actions**

Takes 100k real Olist orders from raw CSV through validated ingestion into PostgreSQL and an analytics-ready dbt warehouse.

<p align="center">
  <a href="https://github.com/Neupane-pradip/retail-data-platform">
    <img src="assets/retail-architecture.svg" alt="Animated architecture of the Retail Data Platform: CSV files are validated, rejected rows are saved with the reason, valid rows load into PostgreSQL, dbt builds the warehouse, and a reconciled, tested sales report comes out; GitHub Actions runs it on every push" width="100%"/>
  </a>
</p>

- Validation that saves every rejected row with its reason
- Transactional, replay-safe loads; older source records cannot overwrite newer ones
- dbt staging, dimension, fact and reporting models with 66 tests
- CI that runs the whole pipeline, including reconciliation of order totals

### More projects

| Project | What it does | Stack |
|---|---|---|
| 🚌 [Tampere Transport Data Platform](https://github.com/Neupane-pradip/tampere-transport-data-platform) | Collects Tampere departures from a GraphQL API, with raw snapshots, retries, run tracking and duplicate protection | Python, GraphQL, PostgreSQL |
| ⚽ [FPL Analytics ELT](https://github.com/Neupane-pradip/fpl-analytics-elt) | Daily pipeline from the Fantasy Premier League API to a star schema, with a quality gate and append-only price history | Python, DuckDB, SQL, GitHub Actions |
| 📊 [Online Retail Sales Analytics](https://github.com/Neupane-pradip/online-retail-sales-analytics) *(in progress)* | Report on 1 million+ transactions; cleaning corrected the cancellation rate from 7.3% to 2.4% | Power BI, DAX, Power Query |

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

## 🎓 Education

**MSc in Data Science — Tampere University**  
In progress · First semester completed · Expected graduation: December 2027

**BSc in Computing Science and Electrical Engineering**  
Completed · Major: Software Development · Minor: Mathematics
