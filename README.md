# Clinical Trial Transparency

A project that features a data pipeline built on data from ClinicalTrials.gov and the CDC. It extracts data from 
their respective APIs, loads the data into Snowflake, transforms it from its staging to gold layers, then exports
the data for local BI dashboard creation. This project checks in on the punctuality of clinical trial reporting
using this data, and examines the current state of trial reporting. It examines various factors that affect reporting
timing, investigates why some trials stop early, and takes a peak at some counties that are heavily burdened with diseases 
and checks if their are an adequate amount of local trial locations that could potentially aid in patient outcomes.

**Dashboard:** [Tableau Public](https://public.tableau.com/app/profile/edidiong.ekpoh8227/viz/ClinicalTrialTransparency/Overview) **Screenshots:** [`docs/`](docs/)

![Overview](docs/overview.png)

## Architecture

```
ClinicalTrials.gov API v2 ─┐                    ┌─ STAGING ─ BRONZE ─ SILVER ─ GOLD ─┐
                           ├─► AWS S3 ─► Snowflake                                   ├─► CSV ─► Tableau
CDC PLACES (Socrata API) ──┘  (gzipped    (COPY INTO)  └──────── dbt (25 models) ────┘
                               NDJSON)
                        ▲
         GitHub Actions: daily
```

| Layer/Script | Function |
|---|---|
| **scripts/ctgov.py** | Downloads trial records from ClinicalTrials.gov |
| **scripts/places.py** | Downloads CDC PLACES data: estimates of how common diseases are in every U.S. counties |
| **scripts/load.py** | Loads files from Amazon S3 bucket into a database in Snowflake and skips files that have already been loaded. |
| **Bronze** | Permanent history of every version of every record with exact duplicates removed. |
| **Silver** | The latest version of each trial split into multiple tables (e.g. conditions, locations, sponsors, and reporting information) |
| **Gold** | Fact and dimension tables meant for BI use |
| **scripts/export.py** | Copies gold tables from Snowflake into CSV files. |

## Data Quality
- **108 dbt tests:** Uniqueness, not-null, relationships and accepted values, plus 7 custom tests.
- **Source freshness checks** on staging tables before every dbt build.

## Key Commands to Run Project Yourself

```bash
pip install -r requirements.txt
cp .env.example.env

python extract/ctgov.py --mode backfill
python extract/places.py 
python extract/load.py

cd dbt && dbt deps && dbt seed && dbt build --target prod && cd ..
python scripts/export.py
```

# Limitations
- Registry data is entered by sponsors. Results published only in journals are not accounted for.
- Probable-ACT status and stop reasons come from rules applied to registry fields.
- CDC PLACCES prevalence figures are model-based estimates.
- Each site is assigned to the county holding the largest share of its ZIP code's residents.

## Data sources

- [ClinicalTrials.gov API v2](https://clinicaltrials.gov/data-api/api), U.S. National Library of Medicine
- [CDC PLACES: County Data](https://www.cdc.gov/places/), Centers for Disease Control and Prevention
- [HUD USPS ZIP Code Crosswalk](https://www.huduser.gov/portal/datasets/usps_crosswalk.html)
