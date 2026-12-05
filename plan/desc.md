## Title

**UrbanPulse — Urban Mobility Forecasting and Operations Intelligence**

## Description

UrbanPulse is a cloud-deployed application that processes large, messy transport and weather datasets to help mobility analysts understand travel patterns, forecast demand, and investigate unusual activity.

The first version will focus on **predicting hourly taxi pickups by city zone**, with an interactive map, operational dashboard, and an AI assistant that answers questions using verified business metrics.

The proposed data sources are **NYC Taxi and Limousine Commission trip records**, taxi-zone reference data, and **NOAA hourly weather observations**. These provide large trip datasets and opportunities to investigate timestamp inconsistencies, missing observations, invalid values, and mismatched geographical or temporal granularity. Actual quality issues will be established through profiling. [TLC](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page?authuser=0\&utm_source=chatgpt.com)

**Target scale:** start with one month for development, then expand to a multi-year dataset targeting tens of millions of records.

Recorded pickups represent **observed activity**, not total unmet passenger demand. The application will make that distinction explicit.

## Plan

| Phase | Work | New concepts and practical outcome |
|---|---|---|
| **1. Define the problem** | Select city zones, forecast horizon, users, and business metrics. Predict the next 24 hours of pickups per zone. | Requirements, data contracts, measurable acceptance criteria. |
| **2. Collect and profile data** | Download trip records, zone mappings, and weather observations. Investigate schema changes, missing periods, duplicates, impossible durations, and suspicious fares. | Large-scale profiling, schema evolution, data provenance. |
| **3. Build the processing pipeline** | Use PySpark to clean, join, and aggregate records. Store raw, validated, and analytical datasets separately in S3. | Distributed processing, partitioned Parquet, incremental ingestion, Bronze/Silver/Gold data layers. |
| **4. Verify the pipeline** | Check schemas, identifiers, timestamps, accepted/rejected record totals, and join cardinality. Quarantine invalid records and verify that rerunning a batch does not duplicate data. | Data quality gates, reconciliation, idempotency, integration testing. |
| **5. Create the analytical warehouse** | Load curated aggregates into Snowflake. Build fact and dimension tables, then define shared business metrics through semantic views. | Dimensional modelling, warehouse design, semantic layers, governed metrics. |
| **6. Train and evaluate models** | Compare seasonal baselines against a gradient-boosting model. Use chronological splits and rolling backtests; inspect errors by zone, hour, and demand level. Track experiments and register model versions. | Leakage prevention, experiment tracking, model registry, reproducibility, promotion gates. |
| **7. Deploy the application** | Build a FastAPI prediction service and a browser interface with maps, forecasts, and historical comparisons. Deploy containers on AWS with automated checks and rollback support. | Docker, API contracts, cloud deployment, CI/CD, health checks. |
| **8. Add enterprise AI capabilities** | Let users ask questions such as “Which zones had the largest increase in evening pickups?” Query approved metrics and display the executed SQL, data period, and supporting results. | Governed natural-language analytics, access control, audit logs, AI evaluation. |
| **9. Monitor operation** | Track pipeline failures, data freshness, API latency, prediction errors, drift, and cloud expenditure. | Observability, service objectives, delayed-label monitoring, cost management. |
| **10. Extend with streaming** | Replay historical trip events through Kafka and Spark Structured Streaming, including deliberately late and duplicate events. | Event time, watermarks, checkpointing, deduplication, recovery. |

**Delivery order:** complete the data pipeline, forecasting model, and deployed app first. Add the AI assistant and streaming after that foundation works.

Historical replay will be clearly labelled as a simulation. A publicly accessible application is a live deployment; it does not automatically have live source data.

## Tools needed

| Area | Proposed tools | Purpose |
|---|---|---|
| Data investigation | Python, Pandas, SQL, Jupyter | Profiling and small-scale experimentation. |
| Large-scale processing | Apache Spark / PySpark | Process trip-level data beyond a comfortable Pandas workflow. |
| Data lake | AWS S3, Parquet | Store versioned raw data and partitioned processed datasets. |
| Warehouse and transformations | Snowflake, dbt Core | Analytical tables, reusable transformations, documentation, and SQL tests. |
| Semantic views | Snowflake Semantic Views | Define consistent dimensions, relationships, and metrics for analytical queries. |
| Forecasting | scikit-learn, LightGBM | Baselines and tabular time-series forecasting. |
| Model lifecycle | MLflow | Track experiments, artifacts, and registered model versions. |
| Verification | pytest, dbt tests, explicit Spark validation checks | Validate transformations, data contracts, and API behaviour. |
| Application | FastAPI, React, Plotly, MapLibre | Prediction API, charts, and geographical exploration. |
| Deployment | Docker, AWS EC2, GitHub Actions | Container hosting and automated delivery. |
| Scheduling | Prefect | Scheduled ingestion, dependencies, retries, and run history. |
| Monitoring | Prometheus, Grafana, CloudWatch | Application metrics, logs, infrastructure health, and alerts. |
| Enterprise AI extension | Snowflake Cortex Analyst | Natural-language questions over governed analytical data. |
| Streaming extension | Kafka, Spark Structured Streaming | Controlled event replay and incremental processing. |

Snowflake semantic views define business meaning for analytical queries; Cortex Analyst can use that context to answer natural-language questions. MLflow provides model version management, while Spark Structured Streaming supports incremental stream processing. [Snowflake Documentation](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents-get-started?utm_source=chatgpt.com)

**What “enterprise AI” means here:** an assistant with defined data access, consistent metrics, evaluated answers, traceable queries, and monitored costs. Adding a chatbot alone does not meet that standard.

For verification of AI answers, maintain a benchmark of questions with known SQL results. Test numerical correctness, ambiguous questions, unsupported requests, and access restrictions. Snowflake also provides Cortex Analyst evaluation capabilities. [Snowflake Documentation](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-analyst-evaluations?utm_source=chatgpt.com)

**Cost approach:** develop on a small local subset, run Spark jobs when needed, store full raw data in S3, and load curated aggregates into Snowflake. Treat Snowflake, Cortex, and AWS usage as budgeted services.

## Expected output

1. **A deployed UrbanPulse application** with a zone map, historical trends, next-day hourly forecasts, and anomaly indicators.
2. **A reproducible large-data pipeline** with incremental ingestion, validation reports, rejected-record tracking, and documented recovery procedures.
3. **An analytical warehouse and semantic views** providing consistent definitions for trip count, average duration, and other approved metrics.
4. **A versioned forecasting model** accompanied by baseline comparisons, backtesting results, and performance breakdowns.
5. **An evaluated AI analytics assistant** that provides answers grounded in query results and identifies unsupported questions.
6. **An operations dashboard** showing data freshness, job failures, API health, prediction performance, and costs.
7. **An open-source repository and technical case study** documenting architecture, deployment, verification, limitations, and measured outcomes.

**Proposed success criteria—not promised results:**

| Dimension | Acceptance target |
|---|---|
| Scale | Process at least 10 million trip records and report runtime, resource usage, and cost. |
| Data integrity | Reconcile input records with accepted and quarantined records; repeated ingestion creates no duplicate output. |
| Forecasting | Target at least 10% lower MAE than the weekly seasonal baseline on a fixed held-out period; report zone-level regressions. |
| API | Target p95 response time below one second for precomputed forecast retrieval under a documented load. |
| AI correctness | Target at least 90% result correctness on 50 or more independently checked, in-scope questions. |
| Recovery | Demonstrate recovery from a failed ingestion run and rollback to a previous model version. |
| Transparency | Display source-data timestamps, forecast origin, and model version in the application. |