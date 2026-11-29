# Traffic and Air Quality Analytics | Microsoft Fabric

## Overview

Data engineering bootcamp project integrating historical traffic counts, PM2.5 measurements and weather observations in a Microsoft Fabric Lakehouse. The notebooks demonstrate Bronze, Silver and Gold transformations, analytical modelling and an introductory regression model. The original report also describes pipeline orchestration, ADLS Gen2 shortcuts and Power BI reporting.

## Architecture

```mermaid
flowchart LR
    A[Traffic CSV] --> D[OneLake raw files]
    B[Air quality CSV] --> D
    C[Weather JSON] --> D
    D --> E[Bronze tables]
    E --> F[Silver transformations]
    F --> G[Gold fact and dimensions]
    G --> H[PM2.5 regression]
    G --> I[Power BI reporting]
    H --> I
    J[ADLS Gen2 shortcut enhancement] -.-> D
```

## Technology stack

| Technology | Role |
|---|---|
| Microsoft Fabric Lakehouse / OneLake | Storage and managed tables |
| ADLS Gen2 shortcuts | External storage integration described in report |
| PySpark / Spark SQL | Ingestion, transformations and joins |
| Fabric Data Pipelines | Notebook orchestration described in report |
| pandas / scikit-learn | Linear regression |
| Power BI | Reporting described in report |

## Implementation

| Notebook | Purpose |
|---|---|
| [01_bronze_ingestion](notebooks/01_bronze_ingestion.ipynb) | Load CSV and JSON into Bronze tables |
| [02_traffic_silver](notebooks/02_traffic_silver.ipynb) | Unpivot hourly counts, cast values, filter and deduplicate |
| [03_air_quality_silver](notebooks/03_air_quality_silver.ipynb) | Filter New York State observations and clean PM2.5 values |
| [04_weather_silver](notebooks/04_weather_silver.ipynb) | Flatten hourly JSON arrays and clean numeric fields |
| [05_gold_star_schema](notebooks/05_gold_star_schema.ipynb) | Aggregate daily weather, join datasets and create fact and dimension tables |
| [06_ml_prediction](notebooks/06_ml_prediction.ipynb) | Fit linear regression using temperature and wind speed; save predictions |
| [gold_final_notebook](notebooks/gold_final_notebook.ipynb) | Alternative exploratory Gold workflow |

## Getting started

1. Create a Fabric Lakehouse and attach it to the imported notebooks.
2. Obtain authorized source datasets using the [dataset guide](datasets/README.md). Upload them to `Files/raw`.
3. Match the filenames in notebook 01 to your local inputs. Its last cell references an additional weather file not supplied; skip that cell unless you have that file.
4. Run notebooks 01 through 05 in order, checking schemas, row counts and join cardinality.
5. Run notebook 06 only after validating the Gold table and confirming sufficient data. The alternative Gold notebook is exploratory, not a required execution step.

## Scope and limitations

- The supplied notebooks have been preserved at source-code level; saved outputs and environment-specific metadata were removed. They have not been executed during packaging.
- The original report describes Power BI dashboards, Fabric orchestration and ADLS shortcuts; deployable pipeline exports and Power BI files were not supplied.
- The Gold joins use dates rather than a common geographic and temporal grain, which can multiply rows and combine mismatched locations. Validate cardinality and aggregate to a consistent grain before interpreting KPIs. The air filter is for New York State, not exclusively NYC.
- Dimension tables are created, but their generated IDs are not incorporated into the fact table; the model is a star-schema prototype.
- The regression fits and predicts on the same data. It is a demonstration, not a validated forecast; no held-out evaluation is included.
- The alternative Gold notebook references an undefined `city_intelligence_fixed` variable in its final cell. Review before running.
- The weather file covers a limited period; the traffic filename differs from the notebook path. Full source data are excluded pending redistribution permission.

## Documentation

See the [project summary](documentation/project-summary.md) for the report-derived workflow and reporting scope.

## Author

Kriti Komati — Data Engineering Bootcamp Project
