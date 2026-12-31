# Learning Roadmap: Foundations to Applied AI, Cloud and Quantitative Finance

Move forward when you can explain a concept, implement it, test it and interpret its limitations—not simply after watching a video.

## Suggested study rhythm

With approximately two focused hours per day:
- 60 minutes: learn one concept and take concise notes.
- 40 minutes: solve problems or implement the concept without copying.
- 20 minutes: explain the result, review mistakes and schedule spaced revision.

Use the [study log template](STUDY_LOG_TEMPLATE.md) to record progress.

## Phase 0 — Mathematical and computational foundations

**Topics:** algebra, functions, logarithms, exponents, calculus intuition, descriptive statistics, probability, distributions, Bayes' theorem, linear algebra, Python fundamentals and Git.

**Practice:** implement mean, variance, standard deviation and covariance. Simulate probability distributions. Write reusable Python functions and test edge cases.

## Phase 1 — Data analytics and SQL

**Topics:** Pandas, NumPy, data cleaning, missing values, joins, grouping, SQL CTEs, subqueries, window functions, EDA and visualization.

**Practice:** analyze a dataset from raw input to a findings report. Write queries using ROW_NUMBER, RANK, DENSE_RANK, LAG and rolling aggregates.

## Phase 2 — Statistics and classical machine learning

**Topics:** sampling, confidence intervals, hypothesis testing, statistical power, regression, regularization, trees, random forests, boosting, SVM, KNN, clustering, cross-validation, calibration and model interpretation.

**Practice:** establish a baseline, use leakage-safe splits and report suitable metrics with error analysis.

## Phase 3 — Deep learning, NLP and modern AI

**Topics:** neural networks, backpropagation, optimization, CNNs, sequence models, attention, transformers, embeddings, LLM prompting, RAG, evaluation, tool use and agent workflows.

**Practice:** train a small model, build a citation-backed retrieval system and evaluate an agent with explicit tool permissions.

## Phase 4 — Cloud, systems and software engineering

**Topics:** Linux, networking, HTTP, DNS, TLS, APIs, cloud fundamentals, IAM, compute, storage, databases, virtual networks, AWS, Azure, Google Cloud, Docker and Kubernetes.

**Practice:** deploy a secure API on one cloud provider. Add a database, object storage, logs, health checks and a cost estimate.

**Move on when:** you can explain the architecture, access controls, failure modes and likely operating costs.

## Phase 5 — DevOps, infrastructure and reliability

**Topics:** CI/CD, GitHub Actions, Terraform, Ansible, GitOps, Helm, secrets management, policy as code, observability, OpenTelemetry, Prometheus, Grafana, SRE, SLOs, backups and disaster recovery.

**Practice:** provision infrastructure as code, run automated tests, deploy a container and create a dashboard with an alert.

## Phase 6 — Data engineering and production AI

**Topics:** ETL/ELT, Spark, Kafka, orchestration, data lakes, warehouses, lakehouses, data quality, MLflow, model registries, feature stores, model serving, GPU workloads, vector search, LLMOps and model monitoring.

**Practice:** build a reproducible data pipeline and deploy a monitored ML or RAG service.

## Phase 7 — Finance, credit risk and quantitative research

**Topics:** financial statements, accounting ratios, corporate finance, valuation, fixed income, PD/LGD/EAD, scorecards, model validation, time series, volatility, market microstructure, portfolio risk, VaR/Expected Shortfall and regime models.

**Practice:** build a transparent credit-risk baseline, reproduce a valuation or risk calculation and use walk-forward evaluation for time series. Include realistic transaction costs in backtests.

## Recommended repository sequence

1. [Python Bootcamp](https://github.com/rishav-raj-quant/mY-Python-Bootcamp)
2. [Complete Data Science Materials](../RESOURCE_CATALOG.md)
3. [AI & ML Algorithmic Foundry](https://github.com/rishav-raj-quant/ai-ml-algorithmic-foundry)
4. [Cloud & Modern Technology Roadmap](CLOUD_AND_MODERN_TECHNOLOGY_ROADMAP.md)
5. [FinGenAI Masterclass](https://github.com/rishav-raj-quant/FinGenAI-Masterclass)
6. [NSE Regime HMM](https://github.com/rishav-raj-quant/nse-regime-hmm)
7. [Credit Risk Assessment ML](https://github.com/rishav-raj-quant/credit-risk-assessment-ml)

The cloud curriculum is a guided roadmap; it does not imply every cloud service is free or already deployed. Check provider pricing and regional availability before creating resources.

This is a suggested sequence, not a claim that every linked repository or result has been independently audited.
