# 7. Cloud Security and Governance

Security is a continuous engineering responsibility. A secure design combines identity, network controls, encryption, safe software practices, monitoring, governance and tested incident response.

## 7.1 Identity and access management

Authentication establishes who or what is making a request. Authorization determines what that identity is allowed to do.

Apply:
- Least privilege: grant only the required actions on required resources.
- Role-based access: assign permissions through roles where possible.
- MFA for human access.
- Short-lived credentials for workloads.
- Separate administrative and ordinary accounts.
- Regular access reviews and removal of unused identities.
- Strong controls for emergency or break-glass access.

Do not share administrator accounts or store access keys in source code.

## 7.2 Network security

Use private subnets for components that do not need direct public access. Limit inbound ports and source ranges. Segment workloads according to trust and business needs. Use TLS for data in transit. Review outbound access as well as inbound access.

A network perimeter alone is not sufficient. Workload identity, application authorization and data-level controls remain necessary.

## 7.3 Encryption and secrets

Encryption at rest protects stored data; encryption in transit protects communication. Key management includes creation, permissions, rotation, backup and recovery. A secret is not the same thing as an encryption key, although both require protection.

Never:
- Commit passwords, API keys, certificates or private keys.
- Put secrets in Docker images or public logs.
- Send credentials through chat or issue trackers.
- Reuse one credential across unrelated environments.

Use a secrets manager, scoped permissions and rotation. If a secret is exposed, revoke or rotate it immediately and investigate access logs.

## 7.4 Data protection

Classify data by sensitivity and business impact. Minimize collection. Define retention and deletion. Restrict access to production data. Use synthetic or masked data in development where practical. Apply backup encryption and test restoration.

## 7.5 Secure software development

- Keep dependencies and base images updated.
- Scan code, dependencies, containers and infrastructure definitions.
- Review authentication and authorization logic.
- Validate input and encode output.
- Protect against injection, broken access control and insecure deserialization.
- Use secure defaults and explicit configuration.
- Review third-party actions, packages and build artifacts.

## 7.6 Governance and compliance

Governance defines policies, ownership, controls, evidence and accountability. Compliance frameworks may apply depending on industry, geography and data. A tool cannot make an organization compliant by itself; people, processes and evidence are also required.

Use policy as code where suitable to prevent unsafe resource configurations. Maintain asset inventories, ownership tags, audit trails and documented exceptions.

## 7.7 Threat modelling

A simple threat-modelling exercise:
1. Identify assets and sensitive data.
2. Draw components and data flows.
3. Mark trust boundaries and entry points.
4. Identify threats and abuse cases.
5. Estimate likelihood and impact.
6. Choose mitigations.
7. Assign owners and review residual risk.

## 7.8 Incident response

A basic lifecycle:
- Prepare: roles, contact lists, logging, playbooks and exercises.
- Detect and analyse: identify indicators and establish scope.
- Contain: limit ongoing harm while preserving evidence.
- Eradicate: remove the cause and attacker access.
- Recover: restore safely and monitor.
- Learn: document the incident and improve controls.

Follow applicable law and organizational policy. Preserve evidence and avoid making unsupported claims about a breach.

## 7.9 Practical lab

Create a threat model for a cloud-hosted API. Identify data assets, public endpoints, roles, secrets, database access and logging. Write a least-privilege access plan, a secret-rotation procedure and a short incident runbook.

## 7.10 Questions

1. Authentication vs authorization?
2. Why are short-lived credentials preferred?
3. What is the difference between encryption at rest and in transit?
4. Why is a private subnet not sufficient by itself?
5. What should happen after an API key is accidentally published?
6. What is threat modelling?
7. Why must incident response be practised?

## Official references

- [AWS Security documentation](https://docs.aws.amazon.com/security/)
- [Azure security documentation](https://learn.microsoft.com/azure/security/)
- [Google Cloud security](https://cloud.google.com/security)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
