# 11. Hands-on Projects, Portfolio Standards and Interview Preparation

## 11.1 How to build a strong portfolio project

A project should demonstrate a real problem, thoughtful design and reproducible implementation—not merely a collection of tools.

Every project should include:
- Problem statement and intended user.
- Architecture diagram and data-flow explanation.
- Technology choices and alternatives considered.
- Setup and deployment instructions.
- Data provenance and license information.
- Tests and validation evidence.
- Security and privacy considerations.
- Cost estimate and cleanup procedure.
- Monitoring, failure handling and rollback.
- Known limitations and future improvements.

## 11.2 Project A — Cloud-hosted analytics platform

**Goal:** build a pipeline that ingests public data and produces a curated analytical dataset.

Possible components: object storage, scheduled ingestion, Python or Spark transformations, a SQL analytics engine and a dashboard.

Milestones:
1. Choose a public, permitted dataset.
2. Define raw, cleaned and curated layers.
3. Add schema and quality checks.
4. Make ingestion repeatable and idempotent.
5. Add pipeline logs and failure notifications.
6. Document cost and retention.
7. Publish a short findings report.

## 11.3 Project B — Secure machine-learning API

**Goal:** deploy a trained model behind an API.

Milestones:
1. Establish a simple baseline and leakage-safe evaluation.
2. Track experiment and model versions.
3. Define strict request and response schemas.
4. Containerize the application.
5. Add authentication and rate limits.
6. Store secrets outside source code.
7. Deploy to a test environment.
8. Add metrics, logs, health checks and rollback.
9. Document limitations and model monitoring.

## 11.4 Project C — Credit-risk model platform

**Goal:** demonstrate responsible end-to-end credit-risk modelling.

Include target definition, data lineage, missing-data policy, leakage prevention, train/validation/test design, baseline comparison, calibration, discrimination metrics, stability analysis, explainability, fairness review where appropriate, model documentation, access control and monitoring.

Do not use real customer data in a public repository. Use synthetic or properly licensed anonymized data. Do not claim regulatory approval or production readiness without evidence.

## 11.5 Project D — Streaming market-data research pipeline

**Goal:** process permitted market events and measure pipeline reliability.

Include timestamp normalization, schema validation, duplicate handling, event ordering assumptions, lag metrics, replay strategy and storage. Respect exchange and vendor licensing. Do not imply that a backtest is profitable without robust out-of-sample testing and realistic costs.

## 11.6 Project E — RAG knowledge assistant

**Goal:** answer questions from a controlled document collection with citations.

Include document permissions, ingestion and chunking strategy, embeddings, retrieval evaluation, reranking if useful, source attribution, prompt-injection tests, sensitive-data controls, latency and token-cost monitoring.

## 11.7 Interview preparation topics

### Fundamentals
- Explain the difference between a VM and a container.
- Explain public and private subnets.
- Explain DNS, TCP, TLS and HTTP.
- Explain IaaS, PaaS and SaaS.
- Describe shared responsibility.

### Cloud architecture
- Design a secure, highly available web application.
- Explain how to keep a database private.
- Describe backup and disaster recovery.
- Explain how to reduce cloud costs.
- Compare managed services with self-managed infrastructure.

### DevOps and containers
- Explain a CI/CD pipeline.
- Explain Terraform state.
- Describe a safe deployment and rollback.
- Explain Kubernetes Deployment, Service and Ingress.
- Explain how secrets should reach an application.

### Data and AI
- Explain ETL vs ELT.
- Explain Spark partitioning and shuffle.
- Explain Kafka topics, partitions and consumer groups.
- Describe model monitoring and data drift.
- Explain RAG and how to evaluate retrieval.

### Security and reliability
- Authentication vs authorization.
- Least privilege and short-lived credentials.
- Metrics vs logs vs traces.
- SLI vs SLO vs SLA.
- Incident response and postmortem.

## 11.8 A repeatable architecture interview method

When asked to design a system:
1. Clarify users, scale, latency and availability requirements.
2. Identify data types, sensitivity and retention.
3. Estimate traffic and storage at a rough level.
4. Draw the high-level components and data flow.
5. Explain identity, network and encryption controls.
6. Explain scaling, failure handling and recovery.
7. Describe observability and operational ownership.
8. Estimate costs and identify trade-offs.
9. State assumptions and unresolved questions.

## 11.9 Self-assessment rubric

Score each area from 1 to 5:
- 1: recognize terms but cannot explain them.
- 2: explain basic concepts with help.
- 3: complete a guided lab independently.
- 4: design and troubleshoot a small system.
- 5: compare trade-offs, justify architecture and teach the concept.

Track evidence, not confidence alone. Link each score to a lab, code sample, diagram or explanation.

## 11.10 Final project checklist

- [ ] Problem and scope are clear.
- [ ] Architecture diagram is included.
- [ ] Data and software licenses are respected.
- [ ] Secrets and private information are excluded.
- [ ] Tests and validation are reproducible.
- [ ] Security controls are documented.
- [ ] Cost and cleanup steps are documented.
- [ ] Monitoring and failure handling are explained.
- [ ] Limitations are honest and specific.
- [ ] README allows another person to reproduce the work.
