# Cloud and Platform Engineering — Open-Source Catalogue

Use these repositories to study infrastructure engineering. Start with Linux, networking and Docker; Kubernetes and service-mesh projects are advanced topics, not the first step.

## Containers, orchestration and infrastructure as code

| Project | Upstream | What to study | Suggested stage |
|---|---|---|---|
| Docker Compose | [docker/compose](https://github.com/docker/compose) | Multi-container local development | Start here |
| Kubernetes | [kubernetes/kubernetes](https://github.com/kubernetes/kubernetes) | Workloads, scheduling and orchestration architecture | Intermediate |
| Terraform | [hashicorp/terraform](https://github.com/hashicorp/terraform) | Infrastructure as code | Start after cloud basics |
| OpenTofu | [opentofu/opentofu](https://github.com/opentofu/opentofu) | Open-source infrastructure-as-code ecosystem | Compare with Terraform |
| Ansible | [ansible/ansible](https://github.com/ansible/ansible) | Configuration management and automation | Intermediate |
| Argo CD | [argoproj/argo-cd](https://github.com/argoproj/argo-cd) | GitOps deployment workflows | Advanced |

## Observability, networking and platform engineering

| Project | Upstream | What to study |
|---|---|---|
| Prometheus | [prometheus/prometheus](https://github.com/prometheus/prometheus) | Metrics collection and alerting |
| Grafana | [grafana/grafana](https://github.com/grafana/grafana) | Dashboards and observability |
| OpenTelemetry Collector | [open-telemetry/opentelemetry-collector](https://github.com/open-telemetry/opentelemetry-collector) | Metrics, logs and traces pipelines |
| Istio | [istio/istio](https://github.com/istio/istio) | Service mesh and traffic management |
| Cilium | [cilium/cilium](https://github.com/cilium/cilium) | eBPF networking and security |
| Backstage | [backstage/backstage](https://github.com/backstage/backstage) | Internal developer portals and platform engineering |
| Temporal | [temporalio/temporal](https://github.com/temporalio/temporal) | Durable workflow execution |

## Cloud-native startups and developer platforms

| Project | Upstream | What to study |
|---|---|---|
| Modal client | [modal-labs/modal-client](https://github.com/modal-labs/modal-client) | Python interfaces for cloud execution and compute |
| Supabase | [supabase/supabase](https://github.com/supabase/supabase) | Postgres-centered backend platform |
| Dagster | [dagster-io/dagster](https://github.com/dagster-io/dagster) | Data orchestration and asset-based pipelines |

These tools can have separate paid services, usage limits or commercial terms. Read current product pricing and the exact repository license before using them.

## Suggested hands-on progression

1. Create a small API and run it locally.
2. Containerize it with Docker and Compose.
3. Add health checks, environment configuration and structured logs.
4. Build a CI workflow that runs tests and scans dependencies.
5. Provision a small cloud environment with Terraform or OpenTofu.
6. Deploy to a managed container service before attempting a Kubernetes cluster.
7. Add Prometheus/Grafana or OpenTelemetry to understand service health.
8. Write a runbook covering alerts, backups, rollback and cost controls.

## Core cloud concepts to learn alongside the code

IAM and least privilege, VPC/VNet design, DNS, TLS, load balancing, object storage, managed databases, secrets management, autoscaling, backups, disaster recovery, cost estimates and shared responsibility.

Use your [Cloud & Modern Technology Roadmap](../docs/CLOUD_AND_MODERN_TECHNOLOGY_ROADMAP.md) and [Detailed Cloud Study Notes](../cloud/README.md) as the structured curriculum.
