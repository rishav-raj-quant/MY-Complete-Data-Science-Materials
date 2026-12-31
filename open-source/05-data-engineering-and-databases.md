# Data Engineering and Databases — Open-Source Catalogue

This track connects SQL and analytics experience with reliable pipelines, distributed processing and modern data platforms.

## Processing and query engines

| Project | Upstream | What to study |
|---|---|---|
| Apache Spark | [apache/spark](https://github.com/apache/spark) | Distributed data processing and Spark SQL |
| Apache DataFusion | [apache/datafusion](https://github.com/apache/datafusion) | Extensible query engine |
| DuckDB | [duckdb/duckdb](https://github.com/duckdb/duckdb) | Analytical SQL on local files |
| ClickHouse | [ClickHouse/ClickHouse](https://github.com/ClickHouse/ClickHouse) | Column-oriented analytical database |

## Streaming and orchestration

| Project | Upstream | What to study |
|---|---|---|
| Apache Kafka | [apache/kafka](https://github.com/apache/kafka) | Event streaming and distributed logs |
| Apache Airflow | [apache/airflow](https://github.com/apache/airflow) | Scheduling and workflow orchestration |
| Dagster | [dagster-io/dagster](https://github.com/dagster-io/dagster) | Data assets and orchestration |
| Temporal | [temporalio/temporal](https://github.com/temporalio/temporal) | Durable application workflows |

## Analytics engineering and data lifecycle

| Project | Upstream | What to study |
|---|---|---|
| dbt Core | [dbt-labs/dbt-core](https://github.com/dbt-labs/dbt-core) | SQL transformations, tests and documentation |
| MLflow | [mlflow/mlflow](https://github.com/mlflow/mlflow) | Experiment tracking and ML lifecycle |
| DVC | [iterative/dvc](https://github.com/iterative/dvc) | Data and model versioning |

## Databases and application backends

| Project | Upstream | What to study |
|---|---|---|
| PostgreSQL | [postgres/postgres](https://github.com/postgres/postgres) | Relational database architecture and SQL |
| Redis | [redis/redis](https://github.com/redis/redis) | In-memory data structures, caching and messaging patterns |
| Supabase | [supabase/supabase](https://github.com/supabase/supabase) | Postgres-based application backend |

## Suggested end-to-end data platform project

Build a **loan portfolio analytics pipeline using synthetic data**:

1. Ingest daily sample records into a raw landing area.
2. Validate schemas, keys, missingness and duplicate handling.
3. Use Spark only when the workload justifies distributed processing; otherwise start with SQL, pandas or DuckDB.
4. Orchestrate a reproducible pipeline with Airflow or Dagster.
5. Transform and test analytical tables with dbt.
6. Load results into PostgreSQL or DuckDB and create a dashboard.
7. Add lineage, data-quality checks, logging, retries and failure alerts.
8. Document the data dictionary, refresh schedule and known limitations.

## Design concepts to understand

Batch versus streaming, idempotency, schema evolution, partitioning, late-arriving data, exactly-once claims, retry semantics, data contracts, lineage, access control, encryption, retention and recovery.

Choose one tool in each category first. You do not need Spark, Kafka, Airflow, Dagster and Temporal in the same beginner project.
