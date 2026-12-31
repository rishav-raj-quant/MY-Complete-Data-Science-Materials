# 4. Microsoft Azure and Google Cloud — Detailed Notes

## 4.1 Microsoft Azure

Azure organizes resources through management groups, subscriptions, resource groups and individual resources. Resource groups are logical containers for resources that are managed together.

### Identity and governance
- Microsoft Entra ID provides identity and access capabilities.
- Azure role-based access control (Azure RBAC) assigns permissions at scopes such as management group, subscription, resource group or resource.
- Managed identities allow supported Azure resources to authenticate to other services without embedding credentials in application configuration.
- Azure Policy can audit or enforce organizational configuration requirements.

### Networking
- Virtual Network (VNet) provides a private network boundary.
- Subnets divide address space.
- Network Security Groups filter traffic.
- Azure Load Balancer provides layer 4 load balancing.
- Application Gateway provides application-layer web traffic capabilities.
- VPN Gateway and ExpressRoute support different hybrid connectivity patterns.

### Compute and application hosting
- Virtual Machines provide infrastructure-level control.
- App Service hosts web applications and APIs as a managed platform.
- Azure Functions provides event-driven serverless execution.
- Azure Kubernetes Service (AKS) provides managed Kubernetes.
- Container Apps supports managed container application workloads.

### Storage and databases
- Blob Storage is object storage.
- Azure Files provides managed file shares.
- Managed disks provide VM block storage.
- Azure SQL provides managed SQL database options.
- Cosmos DB is a globally distributed NoSQL database service with multiple APIs.

### Operations
Azure Monitor, Log Analytics and Application Insights help collect and analyse telemetry. Key Vault supports secrets, keys and certificates. Service Bus provides enterprise messaging; Event Grid supports event routing.

## 4.2 Google Cloud Platform

Google Cloud uses organizations, folders, projects and resources. Projects are important boundaries for APIs, permissions, quotas and billing association.

### Identity and governance
- Cloud IAM grants roles to principals on resource hierarchies.
- Service accounts represent workloads and applications.
- Organization Policy can constrain resource configurations.
- Prefer short-lived credentials and workload identity federation where suitable.

### Networking
- VPC networks and subnets provide networking.
- Firewall rules control traffic.
- Cloud Load Balancing distributes traffic.
- Cloud NAT provides outbound connectivity for private instances.
- Cloud VPN and Cloud Interconnect support hybrid connectivity.

### Compute and containers
- Compute Engine provides virtual machines.
- Cloud Run runs containerized services on a managed platform.
- Cloud Functions provides event-driven functions.
- Google Kubernetes Engine (GKE) provides managed Kubernetes.
- Artifact Registry stores build artifacts and container images.

### Storage and databases
- Cloud Storage is object storage.
- Persistent Disk provides block storage.
- Cloud SQL provides managed relational databases.
- Spanner provides a horizontally scalable relational database service.
- Bigtable is a wide-column NoSQL service.
- Firestore is a document database.

### Data and operations
BigQuery is a managed analytical data warehouse. Pub/Sub provides messaging. Dataflow supports stream and batch processing. Cloud Monitoring and Cloud Logging provide observability. Secret Manager stores secrets.

## 4.3 Mapping concepts across providers

| Capability | AWS | Azure | Google Cloud |
|---|---|---|---|
| Virtual machines | EC2 | Virtual Machines | Compute Engine |
| Object storage | S3 | Blob Storage | Cloud Storage |
| Virtual network | VPC | VNet | VPC network |
| Managed Kubernetes | EKS | AKS | GKE |
| Serverless functions | Lambda | Azure Functions | Cloud Functions |
| Managed relational DB | RDS | Azure SQL / managed database options | Cloud SQL |
| Secrets | Secrets Manager | Key Vault | Secret Manager |
| Monitoring | CloudWatch | Azure Monitor | Cloud Monitoring |

This table is a conceptual map, not a claim that the products have identical features, pricing, APIs or operational behaviour.

## 4.4 How to choose a provider

Consider existing organizational skills, compliance requirements, data residency, service availability, integration needs, latency, pricing, support, portability and exit strategy. Avoid choosing solely based on a free-tier headline or a popular online tutorial.

## 4.5 Multi-cloud caution

Multi-cloud can be useful for strategic, regulatory or technical reasons. It also creates complexity in identity, networking, logging, security policy, deployment, skills and incident response. Learn one platform deeply before adopting multi-cloud architecture.

## 4.6 Practice exercise

Design the same small application in AWS, Azure and Google Cloud on paper. For each, identify compute, private networking, public entry point, database, object storage, secrets, logs, backup and IAM. Then compare operational trade-offs rather than only service names.

## Official references

- [Azure documentation](https://learn.microsoft.com/azure/)
- [Azure Well-Architected Framework](https://learn.microsoft.com/azure/well-architected/)
- [Google Cloud documentation](https://cloud.google.com/docs)
- [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework)
