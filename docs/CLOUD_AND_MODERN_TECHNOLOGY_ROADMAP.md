# Cloud Computing and Modern Technology Roadmap

A practical path from infrastructure fundamentals to secure, observable production platforms. Learn concepts first, then implement a workload on one cloud before comparing providers. Do not try to master all three cloud platforms at once.

## 1. Systems foundations

- Linux: shell, permissions, processes, services, logs, SSH and package management.
- Networking: TCP/IP, DNS, HTTP/HTTPS, TLS, ports, routing, subnetting, firewalls, proxies, load balancing and VPNs.
- Systems: CPU, memory, storage, filesystems, virtualization, containers and resource limits.
- Git, GitHub, testing and collaborative workflows.

**Lab:** provision a Linux VM, secure SSH, configure a firewall, deploy a small web service and inspect its logs.

## 2. Cloud fundamentals

Learn shared responsibility, regions and availability zones, IAM, billing, quotas, elasticity, high availability, disaster recovery, and IaaS/PaaS/SaaS/serverless models.

### Amazon Web Services (AWS)
IAM, Organizations, VPC, EC2, Auto Scaling, Elastic Load Balancing, S3, EBS, EFS, RDS, DynamoDB, ElastiCache, Lambda, API Gateway, ECS, EKS, ECR, CloudWatch, CloudTrail, KMS, Secrets Manager, SQS, SNS, EventBridge and Step Functions.

### Microsoft Azure
Entra ID, RBAC, subscriptions, resource groups, VNets, Virtual Machines, VM Scale Sets, Load Balancer, Application Gateway, Blob Storage, Azure Files, Azure SQL, Cosmos DB, Functions, App Service, Container Apps, AKS, Monitor, Log Analytics, Key Vault, Service Bus and Event Grid.

### Google Cloud Platform (GCP)
IAM, organizations, projects, VPC, Compute Engine, Cloud Storage, Persistent Disk, Cloud SQL, Bigtable, Spanner, Cloud Run, Cloud Functions, GKE, Artifact Registry, Cloud Monitoring, Logging, Secret Manager, Pub/Sub and Dataflow.

**Learning strategy:** choose one provider as the primary platform. Build equivalent small deployments on the other two only after learning the core concepts. Similar services are not always identical.

## 3. Cloud architecture and reliability

- Multi-tier and event-driven architectures.
- Stateless services, caching, queues and asynchronous processing.
- Horizontal and vertical scaling, health checks and load balancing.
- Availability, RTO/RPO, backup, restore and disaster recovery.
- Well-Architected principles, architecture diagrams and threat modelling.
- Cost estimation, budgets, tagging, rightsizing and FinOps.

**Lab:** design a highly available web application, document failure scenarios, estimate costs and test backup restoration.

## 4. Containers and orchestration

Docker images, layers, volumes, networks, registries and Compose. Kubernetes: Pods, Deployments, Services, Ingress, ConfigMaps, Secrets, probes, autoscaling, persistent volumes, Helm, namespaces, RBAC, network policies and resource limits. Explore ECS, EKS, AKS and GKE.

**Lab:** containerize an API, run it locally, deploy it to Kubernetes and add health checks and resource limits.

## 5. DevOps, platform engineering and infrastructure as code

- CI/CD with GitHub Actions and deployment strategies.
- Terraform; also understand CloudFormation and Bicep.
- Ansible, GitOps with Argo CD or Flux, Helm and artifact management.
- Blue/green, canary and rolling deployments.
- Developer platforms, reusable templates and service catalogues.

**Lab:** provision infrastructure with Terraform, test an application in CI, scan the build and deploy through a controlled pipeline.

## 6. Cloud security and governance

Least privilege, identity federation, MFA, workload identities, encryption in transit and at rest, key/certificate management, secrets, private networking, zero-trust concepts, vulnerability management, image/dependency scanning, audit logs, data classification, retention, compliance mapping, incident response, policy as code and software bills of materials (SBOMs).

**Lab:** remove hard-coded secrets, apply least-privilege roles, enable audit logs and write an incident-response runbook.

## 7. Data engineering and cloud analytics

Object storage, data lakes, ETL/ELT, orchestration, data quality, warehouses, lakehouses, Spark, Kafka, Pub/Sub, Event Hubs, managed streaming, Airflow, dbt, batch vs streaming, schema evolution and lineage. Explore BigQuery, Redshift, Snowflake, Azure Data Factory and Databricks.

**Lab:** ingest public data into object storage, transform it, validate quality and publish a queryable analytical table.

## 8. MLOps, LLMOps and AI infrastructure

Training jobs, GPU basics, distributed workloads, experiment tracking, model registry, feature stores, data/model versioning, batch and online inference, model serving, autoscaling, drift/quality/latency/cost monitoring, vector search, RAG, evaluation, prompt/version management and guardrails.

Platforms: AWS SageMaker and Bedrock; Azure Machine Learning and Azure AI Foundry; Vertex AI. Open-source ecosystem: MLflow, KServe, Ray, vLLM and Kubernetes.

**Lab:** deploy a small ML model as an API, track experiments, monitor predictions and document rollback.

## 9. Observability and site reliability engineering

Metrics, logs, traces, correlation IDs, SLIs, SLOs, error budgets, alert design, OpenTelemetry, Prometheus, Grafana, centralized logging, incident management, postmortems, capacity planning, load testing and resilience testing.

**Lab:** instrument a service, build a dashboard, define an SLO and simulate an outage.

## 10. Additional technology domains

- Backend engineering: REST, GraphQL, gRPC, authentication and API design.
- Databases: relational, document, key-value, graph, time-series and search.
- Distributed systems: consistency, replication, partitioning, consensus and idempotency.
- Event-driven systems and message brokers.
- Edge computing, IoT device management and telemetry.
- Web/mobile application architecture.
- Blockchain fundamentals and smart-contract security as a separate specialist path.
- Privacy engineering, data governance and responsible AI.

## Portfolio projects

1. **Cloud analytics platform:** object storage, SQL warehouse, scheduled ingestion, data-quality tests and dashboard.
2. **Secure ML API:** Docker, managed compute, identity-based access, secrets vault, CI/CD and monitoring.
3. **Streaming market-data pipeline:** event ingestion, message broker, stream processing, storage and latency dashboard. Use permitted data and respect provider terms.
4. **Credit-risk model platform:** reproducible training, model registry, API inference, monitoring, access control and model documentation.
5. **Resilient web application:** load balancer, multiple instances, database backups, infrastructure as code and disaster-recovery runbook.
6. **RAG application:** document ingestion, retrieval evaluation, vector store, API deployment, tracing and cost monitoring.

Each project should include an architecture diagram, setup instructions, threat model, tests, cost estimate, operational runbook and known limitations. Never commit cloud credentials or private data.

## Suggested progression

1. Linux, Git and networking.
2. Cloud fundamentals and IAM.
3. Compute, storage, databases and networking on one provider.
4. Docker and CI/CD.
5. Terraform and Kubernetes fundamentals.
6. Cloud security, monitoring and reliability.
7. Data engineering and streaming.
8. MLOps/LLMOps and GPU workloads.
9. Multi-cloud comparison and architecture trade-offs.

## Official documentation

- [AWS Documentation](https://docs.aws.amazon.com/)
- [Microsoft Azure Documentation](https://learn.microsoft.com/azure/)
- [Google Cloud Documentation](https://cloud.google.com/docs)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Docker Documentation](https://docs.docker.com/)
- [Terraform Documentation](https://developer.hashicorp.com/terraform/docs)
- [GitHub Actions Documentation](https://docs.github.com/actions)
- [OpenTelemetry Documentation](https://opentelemetry.io/docs/)
- [Prometheus Documentation](https://prometheus.io/docs/)
- [Linux Kernel Documentation](https://www.kernel.org/doc/html/latest/)

This is a curriculum, not a claim that every service is free or that projects have already been deployed. Check current pricing, regional availability and service limits before creating billable resources.
