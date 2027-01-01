<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg"/>
  <img src="assets/banner-light.svg" alt="Pradip Neupane, data engineering. I turn messy real-world data into numbers people can trust. 99,441 orders in, 98,089 accepted, 1,352 rejected, each with a reason." width="100%"/>
</picture>

<p align="center"><sub>This banner is real data from my retail project. Each blue dot is about 500 orders, one column per month.</sub></p>

<p align="center">
  <strong>MSc Data Science student at Tampere University</strong><br/>
  Looking for a <strong>data engineering internship, trainee position or junior role</strong><br/><br/>
  <a href="https://www.linkedin.com/in/pradip-neupane-785bb4237/">LinkedIn</a> ·
  <a href="mailto:neupanepradip32@gmail.com">neupanepradip32@gmail.com</a>
</p>

## Pipelines I built

### 🚆 [A train data pipeline that runs itself every morning](https://github.com/Neupane-pradip/finland-mobility-intelligence)

<p align="center"><a href="https://github.com/Neupane-pradip/finland-mobility-intelligence"><img src="assets/finland-architecture.png" alt="Data pipeline drawn as a train line inside a Databricks box. A 06:00 daily run and a 07:00 lookback both go through Fetch, Bronze, Silver, a quality gate and Gold, then to a dashboard and a Genie Agent. If a check fails, the run stops and sends an email. Result: 86.1% of long-distance trains between Helsinki, Tampere and Turku arrived under 5 minutes late, 28 Nov to 28 Dec 2026" width="600"/></a></p>

- **Bad data stops the run.** If one of 5 checks fails, the results are not updated and I get an email.
- **Late data is not lost.** A second job loads each day again the next morning.
- **Safe to run twice.** Loading a day again replaces it, so no train is counted twice.

**What comes out:** a dashboard that is updated every day.

<a href="https://github.com/Neupane-pradip/finland-mobility-intelligence"><img src="assets/trains-dashboard.png" alt="My train dashboard: 3,276 trains, 86.1% on time, average delay 2.5 minutes, with late departures by station and on-time share by route" width="100%"/></a>

### 🛒 [A retail pipeline that explains every rejected row](https://github.com/Neupane-pradip/retail-data-platform)

<a href="https://github.com/Neupane-pradip/retail-data-platform"><img src="assets/retail-architecture.svg" alt="Retail pipeline: CSV files are checked row by row, rejected rows are saved with a reason, valid rows go into a database, and a sales report and a rejection report come out. The whole chain is tested on every pull request" width="100%"/></a>

- **Nothing disappears silently.** 1,352 of 99,441 real orders were rejected, each with a saved reason.
- **Old data cannot replace new data.** An older version of an order never overwrites a newer one.
- **Tested from start to end.** 69 code tests and 66 data tests, and the whole pipeline runs on every pull request.
- **Fast enough:** 111,158 order lines load in about 45 seconds on my PC.

### More pipelines

| Project | What makes it reliable |
|---|---|
| ⚽ [Fantasy Premier League prices](https://github.com/Neupane-pradip/fpl-analytics-elt) | Runs every day, checks the data, and adds one row per player to a price history |
| 🚌 [Tampere public transport](https://github.com/Neupane-pradip/tampere-transport-data-platform) | Tries again when the API fails, keeps the raw data, skips duplicates and records every run |

**Also built:** [a Power BI sales report](https://github.com/Neupane-pradip/online-retail-sales-analytics) on 1 million+ rows, where cleaning changed the cancellation rate from 7.3% to 2.4%.

## Background

- **MSc in Data Science**, Tampere University · Expected graduation: summer 2028
- **BSc in Computing Science and Electrical Engineering** · Major in Software Development, minor in Mathematics
- **Certificates:** Databricks Fundamentals and 5 Databricks badges, [Snowflake University Platform badge](https://achieve.snowflake.com/18f5eab3-c1d8-42c5-8c2b-92cdbd546dee), DataCamp Data Engineer in Python · [Verify Databricks and Snowflake](https://www.credential.net/profile/pradipneupane84319/wallet)
- **Skills:** Python, SQL, PostgreSQL, dbt, Databricks, PySpark, Power BI, Docker, GitHub Actions
