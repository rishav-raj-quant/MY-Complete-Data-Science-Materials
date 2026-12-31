# 3. AWS — Detailed Study Notes

These notes introduce the main AWS building blocks. AWS service names, limits and prices change; use the official documentation for current details.

## 3.1 AWS account structure

An AWS account is an administrative and billing boundary. AWS Organizations can group accounts and apply organization-level governance. Separate accounts are commonly used for production, development, security and shared services.

Use IAM identities and roles rather than sharing root credentials. Protect the root user with MFA and avoid using it for routine work.

## 3.2 IAM: identity and access management

IAM controls who can access which AWS resources and what actions they can perform.

Core concepts:
- Principal: identity making a request, such as a user, role or service.
- Policy: document describing allowed or denied actions and resources.
- Role: identity with permissions that can be assumed by a trusted principal.
- Least privilege: grant only the permissions needed for a task.
- MFA: adds an authentication factor beyond a password.

Prefer temporary role credentials and federation over long-lived access keys. Review policies regularly. An explicit deny can override an allow. Never place credentials in code or public repositories.

## 3.3 VPC and networking

A VPC is a logically isolated network. Subnets divide the VPC address range. Route tables determine where traffic is sent. Internet gateways enable internet connectivity for suitable public subnet routes. NAT gateways can allow private-subnet resources to initiate outbound internet access without accepting unsolicited inbound internet connections.

Security groups are stateful virtual firewalls associated with network interfaces/resources. Network ACLs are stateless subnet-level controls. Apply restrictive inbound and outbound rules.

A public subnet is generally defined by its routing configuration, not merely by its name. A resource also needs appropriate addressing and security rules to be reachable.

## 3.4 EC2 and compute

Amazon EC2 provides virtual machine instances. Instance families vary by CPU, memory, storage and accelerator characteristics.

Important choices:
- Instance family and size.
- Operating system image (AMI).
- Network placement and security group.
- Storage volumes and encryption.
- Instance role and permissions.
- User data/bootstrap configuration.
- Scaling and load balancing.

Avoid choosing a large instance by guesswork. Measure CPU, memory, disk and network needs.

## 3.5 Storage

- S3: object storage for files, backups, static assets, logs and data lakes.
- EBS: block volumes for EC2.
- EFS: managed shared file storage for supported Linux workloads.
- S3 lifecycle policies can transition or expire objects based on rules.
- Versioning and object lock can help protect against certain deletion or modification scenarios when configured correctly.

S3 buckets should not be made public unless there is a deliberate, reviewed requirement. Use encryption, bucket policies, access controls, logging and lifecycle rules.

## 3.6 Databases

- RDS: managed relational database service for supported engines.
- Aurora: AWS relational database engine compatible with selected MySQL and PostgreSQL interfaces.
- DynamoDB: managed key-value and document database.
- ElastiCache: managed in-memory caching options.

Understand backups, replication, failover, indexes, query plans, connection limits and data retention. Managed does not mean maintenance-free.

## 3.7 Load balancing and scaling

Elastic Load Balancing distributes requests to targets. Auto Scaling can add or remove compute capacity based on policies and health. Design applications to tolerate instance replacement; do not store irreplaceable state on ephemeral instances.

## 3.8 Serverless and integration

Lambda runs functions in response to events. API Gateway can expose managed APIs. SQS provides queues, SNS supports publish/subscribe notifications, and EventBridge routes events. Step Functions orchestrates workflows.

Design event consumers to handle retries and duplicate deliveries. Use idempotency so processing the same event twice does not cause harmful repeated effects.

## 3.9 Monitoring and security services

CloudWatch supports metrics, logs and alarms. CloudTrail records account activity and API events. KMS manages cryptographic keys. Secrets Manager stores and rotates supported secrets. Systems Manager provides operational capabilities for managed instances.

Set alerts on meaningful service indicators, not just every available metric.

## 3.10 Beginner AWS lab

1. Create an account and configure MFA on the root user.
2. Set a budget and billing alert before creating resources.
3. Create a least-privilege IAM role for a lab.
4. Create a VPC and a small test compute resource following current AWS tutorial guidance.
5. Deploy a simple web service.
6. Enable logs and inspect access.
7. Stop or delete all billable resources and confirm the billing console.

Do not put real credentials or personal data in the lab.

## 3.11 Interview questions

1. Explain IAM user vs role.
2. What is the difference between a security group and a network ACL?
3. What is the purpose of a NAT gateway?
4. Compare S3, EBS and EFS.
5. When would you choose RDS vs DynamoDB?
6. How do Auto Scaling and a load balancer work together?
7. Why should event-driven consumers be idempotent?

## Official references

- [AWS documentation](https://docs.aws.amazon.com/)
- [AWS IAM User Guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/)
- [Amazon VPC documentation](https://docs.aws.amazon.com/vpc/)
- [Amazon S3 documentation](https://docs.aws.amazon.com/s3/)
- [Amazon EC2 documentation](https://docs.aws.amazon.com/ec2/)
