# Clinical Trial Transparency

Hi, hello: Welcome to my Clinical Trial Transparency project. This project features a cloud pipeline that pulls clinical
trial records from ClinicalTrials.gov and county disease estimates from the CDC, loads them into an AWS S3 bucket, then into
Snowflake, then transforms the data using dbt from a raw staging layer all the way up to BI-ready gold tables. It also refreshes
daily via GitHub Actions. The gold tables are used to populate a dashboard that aims to provide insight on whether
clinical trials report their results on time, why they stop early, and whether trial sites are located where diseases are running rampant.

**[Tableau Dashboard](https://public.tableau.com/app/profile/edidiong.ekpoh8227/viz/ClinicalTrialReporting/Overview?publish=yes)**

![Clinical Trial Reporting, Overview](docs/img/overview.png)

[Overview](#overview) | [Pipeline](#pipeline) | [Data Modeling](#data-modeling) | [Dashboard](#dashboard)
| [Results](#results) | [Limitations](#limitations) | [Data Sources](#data-sources) | **[Run it Yourself](#run-it-yourself)**


## Overview

Clinical trials are as effective as the results they share and how many people can take part. United States
law (FDAAA 801) requires many trials to post results on ClinicalTrials.gov within a year of completion, but compliance has
long been uneven; many trials stop before finishing, and trial sites tend to cluster around large medical centers, leaving
other potential participants potentially unaccounted for. This project takes in the registry's raw JSON and the CDC's 
county health estimates into a user-friendly dashboard that focuses on three questions:

1. **Do clinical trials report their results on time?**
2. **Why do clinical trials stop early?**
3. **Are trial sites located where the disease burden is?**

**Stack:** ClinicalTrials.gov API v2 · CDC PLACES (Socrata API) · Python · AWS S3 · Snowflake · dbt · GitHub Actions · Tableau Public · Power BI


## Pipeline
 
```mermaid
flowchart LR
    A[ClinicalTrials.gov<br>API v2] -->|ctgov.py| C[AWS S3<br>gzipped NDJSON]
    B[CDC PLACES<br>Socrata API] -->|places.py| C
    C -->|load.py<br>COPY INTO| D[Snowflake<br>STAGING]
    D -->|dbt| E[Bronze<br>full history]
    E -->|dbt| F[Silver<br>latest version + business rules]
    F -->|dbt| G[Gold<br>facts, dimensions, marts]
    G -->|export.py| H[CSV]
    H --> I[Dashboards]
```

- **Extract** - A GitHub Actions workflow runs daily. `ctgov.py` requests only trials that have been updated since the last run
from the ClinicalTrials.gov API, after a one-time full backfill. `places.py` pulls CDC PLACES county estimates for each new release.
Every download is stored in an S3 bucket as gzipped NDJSON, filled in date-partitioned folders.
- **Load** - `load.py` runs a `COPY INTO` statement from an S3 external stage into Snowflake staging tables. Snowflake's load history
skips files that have already loaded.
- **Transform** - The same workflow then runs `dbt source freshness` and `dbt build`, which builds and tests every layer.
- **Publish** - `export.py` writes the gold tables to CSV for Tableau Public. Service users sign in to Snowflake with key
pairs, and each job has its own role.

## Data Modeling

dbt builds four layers on top of the raw Snowflake tables:

| Layer | Materialized as | Purpose |
|---|---|---|
| Staging | Tables (loaded by COPY INTO) | Raw records just as they arrived from S3 |
| Bronze | Incremental tables | Permanent history of every version of every record, with exact duplicates removed |
| Silver | Views | The latest version of each trial, split into conditions, locations, sponsors and interventions, plus the key questions: which trials must report, whether they reported on time, why they stopped, and which county each site is in |
| Gold | Tables | Star schema (trial, sponsor, condition and county dimensions, four fact tables), a county burden-vs-access mart, and a pipeline-status table |
 
**Data quality:** 108 dbt tests (uniqueness, not-null, relationships and accepted values, plus 7 custom tests such as
one row per county and condition, scores within valid ranges, and results never dated before completion), and source
freshness checks on the staging tables before every build.

## Dashboard

![Dashboard Tabs](docs/img/tabs.png)

The dashboard has four tabs and a filter drawer that opens from the Filters button.
 
| Tab | Question | Highlights |
|---|---|---|
| **Overview** | Are trial results shared on time, and do trials reach the people who need them? | Charts that give a peek into each of the ensuing tabs |
| **Reporting** | Do clinical trials report their results on time? | On-time, reported and unreported rates; trend since 2008; sponsor group × phase heat map; outcome mix; the 10 sponsors reporting worst |
| **Early Stops** | Why do clinical trials stop early? | Stated reasons, reasons by phase, stops per year, how long trials ran before stopping |
| **Access Gap** | Are trial sites located where the disease burden is? | County maps (gap score, trial access, prevalence) for one condition at a time; burden vs access scatter; the 15 counties with the largest gap |

## Results
 
*Data as of 11/27/2026. Unless noted, reporting figures cover probable applicable clinical trials (ACTs) and early-stop
figures cover terminated trials.*
 
### Do clinical trials report their results on time?
- **Fewer than half of the trials that are legally required to report do so on time.** 47.9% of probable ACTs that were due posted results within the one-year deadline. 78.5% have posted results at some point, leaving **21.5% with no results on ClinicalTrials.gov at all**. A further 2,551 trials requested a delay and are excluded.
- **The typical trial reports right at the deadline:** the median time from primary completion to results submission is 364 days.
- **On-time reporting has improved only modestly** since the 2017 Final Rule, from roughly 44% to a peak of about 56% for trials completing in 2024. The reported rate dips for the most recent years because those trials are still close to their deadline.
- **Industry is the most punctual in late-stage trials:** 67.9% on time in Phase 3 and 66.8% in Phase 4, versus 43.8% and 42.1% for academic sponsors. But industry also has the highest share of trials that were never reported (23.6%, versus 20.2% for academic and 13.5% for U.S. federal).
- **Without a legal requirement, reporting mostly doesn't happen.** Across all interventional trials, only 11.6% reported on time and **74.9% have never posted results**. Unreported rates reach 81.5% for academic sponsors, compared to 59.4% for industry and 37.5% for U.S. federal sponsors. The all-trials on-time rate has roughly doubled since 2008 (about 7% to 14%), but it remains far below the rate for trials the law covers.
 
### Why do clinical trials stop early?
- **25,274 trials were terminated after enrolling participants**, involving about 3.47 million people.
- **Low enrollment is the most common stated reason (32.8%)**, roughly two and a half times as common as safety or efficacy concerns (12.6% combined). Funding and sponsor decisions account for another ~15%.
- **COVID-19 caused a visible spike:** COVID-related terminations are concentrated in 2020–2022, when total stops peaked at about 2,000 a year.
- **Stops driven by trial data become more common as trials advance:** safety or efficacy accounts for 15.5% of Phase 1 terminations and 24.2% of Phase 3. Enrollment problems dominate Phase 4 (46.1%).
- **A further 12,688 trials were withdrawn before enrolling anyone.** Their stated reasons are more vague: 34% "other" and 10.1% unspecified, then enrollment (23.6%) and funding (16.4%). Only 1.7% cite safety or efficacy.
- **Many reasons are vague overall:** 7.0% of terminations give no usable reason, and about a quarter fall into "other".
 
### Are trial sites located where the disease burden is?
- **For every condition checked, most affected adults live in a county with no active trial site for that condition:**
 
  | Condition | Affected adults in zero-site counties | High-burden counties with no sites | Counties with any site | Sites per 10k affected |
  |---|---|---|---|---|
  | COPD | 75.5% | 457 | 13.1% | 0.45 |
  | Coronary heart disease | 71.9% | 387 | 16.8% | 0.62 |
  | Hypertension | 70.0% | 458 | 17.3% | 0.13 |
  | Diabetes | 66.2% | 386 | 22.5% | 0.88 |
 
- **High-burden, zero-site counties far outnumber well-served low-burden ones:** 386–458 per condition vs just 18–40 low-burden counties with high trial access.
- **The largest gaps fall in the same few regions, whatever the condition:**
  - **Mississippi Delta and Alabama Black Belt:** Holmes, Coahoma, Sunflower, Leflore and Yazoo counties (MS); Dallas and Macon counties (AL). They top the lists for diabetes (17–21% prevalence) and hypertension (46–53%).
  - **Central Appalachia:** McDowell, Mingo, Logan and Wyoming counties (WV), and Scott, Grundy and Cocke counties (TN). They top the lists for COPD (10.5–13.6%) and coronary heart disease.
  - **South Texas border:** Starr, Willacy and Maverick counties (TX), for diabetes.
- **Hypertension has the largest mismatch:** it's the most common condition, yet has the fewest sites per affected adult (0.13 per 10,000).


## Limitations
- Registry data is entered by sponsors, and results published only in journals aren't counted.
- Probable-ACT status and stop reasons are inferred from registry fields with rules, not legal or clinical review.
- Trials outside the legal requirement (including many non-U.S. sponsors) aren't obliged to post results on ClinicalTrials.gov.
- CDC PLACES prevalence figures are model-based estimates.
- Each site is assigned to the county holding the largest share of its ZIP code's residents.
- Status history starts when this pipeline began collecting data.

## Data sources

- [ClinicalTrials.gov API v2](https://clinicaltrials.gov/data-api/api), U.S. National Library of Medicine
- [CDC PLACES: County Data](https://www.cdc.gov/places/), Centers for Disease Control and Prevention
- [HUD USPS ZIP Code Crosswalk](https://www.huduser.gov/portal/datasets/usps_crosswalk.html)


## Run it Yourself

You need an AWS account (an S3 bucket and an IAM role for Snowflake), a Snowflake account (the free trial is fine),
a [Socrata app token (optional)](https://data.cdc.gov/profile/edit/developer_settings), and Python 3.12.
 
**1. Clone and install**
```bash
git clone https://github.com/EdidiongEkpoh/ctgov.git
cd ctgov
pip install -r requirements.txt
cp .env.example .env
```
 
**2. Fill in `.env`** (and add the same names as GitHub repository secrets)
```bash
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_DEFAULT_REGION=
CTGOV_BUCKET=
SOCRATA_APP_TOKEN=
SNOWFLAKE_ACCOUNT=<orgname-accountname>
SNOWFLAKE_WAREHOUSE=CTGOV_WH
SNOWFLAKE_DATABASE=CTGOV
SNOWFLAKE_LOADER_USER=
SNOWFLAKE_LOADER_PRIVATE_KEY_PATH=
SNOWFLAKE_DBT_USER=
SNOWFLAKE_DBT_PRIVATE_KEY_PATH=
```
 
**3. Set up Snowflake**
- Create the `CTGOV` database, the `CTGOV_WH` warehouse, and the LOADER, TRANSFORMER, and REPORTER roles.
- Create a storage integration for your S3 bucket, an external stage on top of it, and the staging tables.
- Create a service user for each job and attach its public key (key-pair authentication).
 
**4. Load history and build**
```bash
python extract/ctgov.py --mode backfill     # first run; daily runs use --mode incremental
python extract/places.py
python extract/load.py
cd dbt && dbt deps && dbt seed && dbt build --target prod && cd ..
```
 
**5. Automate**
- Trigger the workflow once from the **Actions** tab. After that, it runs every day.
 
**6. Dashboards**
```bash
python scripts/export.py    # writes exports/*.csv that you can use in Tableau, Power BI, etc.
```
 
### Repository layout
```
.github/workflows/daily.yml   scheduled end-to-end run
extract/ctgov.py              ClinicalTrials.gov API -> S3 (incremental + backfill)
extract/places.py             CDC PLACES API -> S3
extract/load.py               S3 -> Snowflake staging (COPY INTO)
dbt/                          bronze, silver and gold models, seeds, macros, tests
scripts/export.py             gold tables -> exports/*.csv
```
 
[Back to top](#clinical-trial-transparency)