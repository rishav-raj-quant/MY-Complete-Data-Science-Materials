# 2. Cloud Computing Fundamentals and Architecture

## 2.1 What is cloud computing?

Cloud computing provides on-demand access to computing resources over a network. Instead of buying and operating every physical server, an organization can provision services from a cloud provider and pay according to the pricing model.

Cloud does not mean that computers disappear. Physical data centres, networks, storage systems and operational teams still exist; the provider manages much of that infrastructure.

## 2.2 Service models

- IaaS — Infrastructure as a Service. The provider manages physical infrastructure and virtualization; the customer manages operating systems, applications and much of the configuration. Example: a virtual machine.
- PaaS — Platform as a Service. The provider manages more of the runtime and platform; the customer focuses on application code and configuration. Example: a managed application platform.
- SaaS — Software as a Service. The customer uses a complete application managed by the provider.
- FaaS/serverless — code runs in response to events without the user managing the underlying server fleet. Billing is often tied to execution and resources, subject to service-specific rules.

Serverless does not mean there are no servers. It means server management is abstracted from the application team.

## 2.3 Deployment models

- Public cloud: services are provided over a shared provider platform with logical isolation.
- Private cloud: cloud-like infrastructure dedicated to one organization.
- Hybrid cloud: integration between private/on-premises systems and public cloud.
- Multi-cloud: use of more than one cloud provider.

Multi-cloud can improve choice or meet specific requirements, but it also increases operational complexity, skills requirements, identity integration and cost-management work.

## 2.4 Core architecture building blocks

### Regions and availability zones

A region is a geographic area containing cloud infrastructure. Availability zones are distinct infrastructure locations within a region, designed to reduce correlated failures. Their exact design and naming differ by provider.

Do not assume that two zones are always independent of every possible failure. Review provider documentation and design for realistic failure scenarios.

### Compute

Compute executes application code. Options include virtual machines, containers, managed application platforms, serverless functions and specialized accelerators.

Choose based on control, portability, startup time, scaling pattern, runtime requirements, operational effort and cost.

### Storage

- Block storage: virtual disks attached to compute instances.
- File storage: shared filesystem semantics.
- Object storage: stores objects with metadata and identifiers; useful for images, backups, logs, data lakes and static assets.

Storage choice depends on access pattern, durability, latency, throughput, consistency behaviour, lifecycle and cost.

### Databases

Relational databases organize data into tables and support SQL and transactional workloads. NoSQL databases include document, key-value, wide-column and graph models. Managed databases reduce operational burden but do not remove the need for schema design, backups, access control and performance monitoring.

### Networking

A virtual private cloud or equivalent provides an isolated network space. Subnets divide address ranges. Route tables direct traffic. Firewalls and security groups control traffic. Gateways connect networks to other destinations.

## 2.5 Shared responsibility model

The cloud provider is responsible for security of the cloud, such as physical data centres and underlying managed infrastructure. The customer is responsible for security in the cloud, such as identity, data, configuration and application code. The exact boundary depends on the service model.

Using a managed database does not automatically make its data secure. The customer still needs correct identities, network rules, encryption settings, backups and governance.

## 2.6 Scalability and elasticity

- Vertical scaling: increase resources of one machine.
- Horizontal scaling: add more instances.
- Elasticity: automatically or dynamically adjust capacity as demand changes.
- Load balancing: distribute traffic across healthy targets.
- Caching: store frequently used data closer to consumers to reduce latency or backend load.

Stateless application instances are generally easier to scale horizontally. Store durable state in appropriate databases or storage services rather than relying on one instance's local disk.

## 2.7 Reliability and disaster recovery

Important terms:

- Availability: proportion of time a service is usable.
- Fault tolerance: ability to continue operating despite certain failures.
- Backup: recoverable copy of data.
- RTO: target time to restore a service after disruption.
- RPO: target maximum amount of data loss measured in time.
- Disaster recovery: people, processes and technology used to restore operations.

A backup is not proven until restoration has been tested. A multi-zone design is not a substitute for backups or regional disaster recovery.

## 2.8 Cloud cost fundamentals

Cloud bills can include compute time, storage capacity, requests, data transfer, managed service fees, support and licensing. Data egress and idle resources can become significant costs.

Good practice:
- Set budgets and billing alerts.
- Tag resources by owner, project and environment.
- Shut down unused development resources.
- Right-size compute.
- Use lifecycle policies for data.
- Review logs, snapshots and unattached disks.
- Estimate monthly cost before deployment.

## 2.9 Architecture example: three-tier web application

A typical design has:
1. Presentation tier: browser or mobile client.
2. Application tier: API and business logic behind a load balancer.
3. Data tier: managed relational database and object storage.

Add identity controls, TLS, private database networking, backups, monitoring, secrets management and deployment automation. A diagram should show trust boundaries, data flows and which components are public or private.

## 2.10 Questions

1. Explain IaaS, PaaS and SaaS using one example each.
2. Why might a team choose managed database hosting?
3. What is the difference between a region and an availability zone?
4. What does the shared responsibility model mean?
5. When is horizontal scaling preferable?
6. Explain RTO and RPO with a business example.
7. Why is a tested restore more valuable than simply having a backup job?

## Official references

- [AWS Cloud Adoption Framework](https://aws.amazon.com/cloud-adoption-framework/)
- [Azure Well-Architected Framework](https://learn.microsoft.com/azure/well-architected/)
- [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework)
