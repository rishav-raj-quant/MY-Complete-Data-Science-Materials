# 8. Data Engineering and Cloud Analytics

## 8.1 What is data engineering?

Data engineering builds systems that collect, move, validate, transform, store and serve data. Its goal is dependable data for analytics, reporting, machine learning and operational applications.

A pipeline should be correct, observable, recoverable, secure and cost-aware.

## 8.2 ETL and ELT

- ETL: extract data, transform it, then load it into the target system.
- ELT: extract and load raw data first, then transform inside the target platform.

ETL and ELT are patterns rather than competing products. The right choice depends on data volume, governance, compute location, latency and platform capabilities.

## 8.3 Batch and streaming

Batch processing handles accumulated data at scheduled intervals. Streaming processes events continuously or in small increments. Streaming systems introduce ordering, late-arriving events, duplicates, replay, state and delivery-semantics challenges.

Do not claim exactly-once business outcomes merely because a platform advertises exactly-once processing semantics. End-to-end correctness depends on source, processing, sink and transaction design.

## 8.4 Data lake, warehouse and lakehouse

- Data lake: stores data in flexible formats, often on object storage.
- Data warehouse: optimized for structured analytics, governed schemas and SQL workloads.
- Lakehouse: combines aspects of lakes and warehouses, often using table formats and transaction/log layers over object storage.

Raw, cleaned and curated zones are common organization patterns. Define ownership, schema, retention and quality expectations for each layer.

## 8.5 Data quality

Useful dimensions include:
- Completeness: expected values are present.
- Validity: values meet rules and types.
- Accuracy: values represent reality correctly.
- Consistency: related datasets agree.
- Uniqueness: duplicate records are controlled.
- Timeliness: data arrives within the required window.

Implement checks for nulls, ranges, uniqueness, referential integrity, schema changes and freshness. Quarantine bad records rather than silently dropping them.

## 8.6 Spark

Apache Spark is a distributed processing engine. A driver coordinates work; executors run tasks. Data is partitioned so work can run in parallel.

Important concepts:
- DataFrame: distributed tabular abstraction.
- Transformation: describes a computation.
- Action: triggers execution and returns or writes results.
- Lazy evaluation: transformations are planned until an action requires execution.
- Shuffle: data movement between partitions, often expensive.
- Partitioning: controls parallel work and data distribution.
- Cache/persist: retain reused intermediate data when beneficial.

Avoid collecting very large datasets to the driver. Inspect query plans and partition sizes. Skewed keys can create uneven workloads.

## 8.7 Kafka and event streaming

Kafka stores ordered records in topics divided into partitions. Producers write records; consumers read them. Consumer groups distribute partitions across consumers.

Key ideas:
- Offset: position of a record within a partition.
- Retention: how long records are retained.
- Replication: copies across brokers for resilience.
- Consumer lag: difference between produced and consumed positions.
- Schema evolution: change event structure without breaking consumers.

Design consumers to tolerate retries and duplicate events. Use idempotency and explicit schema compatibility policies.

## 8.8 Orchestration and transformation

Airflow schedules and coordinates workflows as directed acyclic graphs. dbt focuses on SQL-based transformations, testing and documentation in analytical platforms. Orchestration does not replace data-quality validation.

## 8.9 Example pipeline

1. Collect permitted source data.
2. Land raw files in object storage.
3. Validate file format, schema and freshness.
4. Transform into cleaned tables.
5. Apply business rules and deduplicate.
6. Publish curated datasets.
7. Record lineage and pipeline metrics.
8. Alert on failed jobs or stale data.

## 8.10 Finance and risk data considerations

For financial data, preserve timestamps, time zones, source identifiers, corporate-action adjustments, revisions and lineage. Prevent look-ahead leakage. Restrict personally identifiable and customer financial information. Define retention and audit requirements.

## 8.11 Practical lab

Build a batch pipeline using a public dataset. Store raw data, validate schema, transform it with Python or Spark, write curated output and produce a data-quality report. Add a retry policy and a freshness alert.

## 8.12 Questions

1. ETL vs ELT?
2. Batch vs streaming?
3. What is a shuffle in Spark?
4. Why can data skew reduce performance?
5. What is a Kafka consumer group?
6. What is consumer lag?
7. How do you handle late and duplicate events?
8. Why are lineage and data-quality checks important?

## Official references

- [Apache Spark documentation](https://spark.apache.org/docs/latest/)
- [Apache Kafka documentation](https://kafka.apache.org/documentation/)
- [Apache Airflow documentation](https://airflow.apache.org/docs/)
- [dbt documentation](https://docs.getdbt.com/)
