# 6. DevOps, CI/CD and Infrastructure as Code

## 6.1 DevOps principles

DevOps is a set of practices that improve collaboration between software development and operations. It emphasizes automation, small and safe changes, shared ownership, feedback and continuous improvement. It is not merely a toolset or a job title.

## 6.2 Continuous integration and delivery

- Continuous Integration (CI): developers frequently integrate changes; automated builds and tests provide rapid feedback.
- Continuous Delivery: software is kept in a releasable state, with deployment often requiring an approval.
- Continuous Deployment: qualifying changes are automatically deployed to production.

A typical pipeline:
1. Developer opens a pull request.
2. CI checks formatting, static analysis and tests.
3. Dependencies and artifacts are built.
4. Security and dependency scans run.
5. An artifact is versioned and stored.
6. Deployment occurs in a controlled environment.
7. Smoke tests and health checks validate the release.
8. Monitoring detects regressions; rollback procedures are available.

## 6.3 GitHub Actions concepts

A workflow is defined in YAML under the GitHub Actions workflow directory. Events trigger workflows. Jobs contain steps and run on runners. Steps may use shell commands or reusable actions.

Protect secrets, pin third-party actions according to organizational policy, restrict token permissions and avoid running untrusted pull-request code with privileged credentials.

## 6.4 Infrastructure as Code

Infrastructure as Code (IaC) defines infrastructure in version-controlled files. Benefits include repeatability, review, change history and easier recreation.

Terraform core concepts:
- Provider: plugin that manages a platform.
- Resource: infrastructure object to create or manage.
- Data source: reads information about existing objects.
- Variable: input parameter.
- Output: value exposed after planning or applying.
- State: mapping between configuration and managed real resources.
- Plan: proposed changes.
- Apply: executes approved changes.
- Module: reusable group of configuration.

Typical Terraform workflow:
1. Write configuration.
2. Run formatting and validation.
3. Initialize providers and modules.
4. Review a plan.
5. Apply only after reviewing intended changes.
6. Store state securely with appropriate access and locking.
7. Review drift and update configuration deliberately.

Do not commit state files or secret-bearing plans to public repositories. State can contain sensitive values. Use secure remote state and access controls suitable for the environment.

## 6.5 Configuration management and GitOps

Ansible can automate configuration using inventories, modules and playbooks. GitOps uses a Git repository as the declared desired state and controllers reconcile deployed environments toward that state. Argo CD and Flux are common Kubernetes GitOps tools.

IaC and configuration management overlap but are not identical. Terraform commonly provisions infrastructure; Ansible commonly configures systems and applications. Real-world tool boundaries vary.

## 6.6 Deployment strategies

- Rolling deployment: replace instances gradually.
- Blue/green: maintain two environments and switch traffic after validation.
- Canary: send a small portion of traffic to a new version and expand if healthy.
- Feature flags: enable or disable application behaviour without requiring a full redeployment.

Every strategy needs monitoring, rollback criteria and database migration planning.

## 6.7 Secrets and supply-chain security

Use a secrets manager or secure CI secret store. Restrict secret exposure to required jobs. Prefer short-lived identity federation over long-lived credentials. Scan dependencies, container images and source code. Generate and retain provenance or SBOM information when required.

## 6.8 Practical lab

Build a small API, add unit tests, create a CI workflow, build a container image, scan dependencies and deploy to a test environment. Create Terraform configuration for a minimal environment, review the plan and document cleanup. Use budget alerts before any cloud deployment.

## 6.9 Interview questions

1. What is the difference between CI and CD?
2. Why is infrastructure as code useful?
3. What is Terraform state and why must it be protected?
4. What is the difference between Terraform and Ansible?
5. Compare rolling, blue/green and canary deployments.
6. What is GitOps?
7. How can CI pipelines avoid exposing credentials?

## Official references

- [GitHub Actions](https://docs.github.com/actions)
- [Terraform documentation](https://developer.hashicorp.com/terraform/docs)
- [Ansible documentation](https://docs.ansible.com/)
- [Argo CD documentation](https://argo-cd.readthedocs.io/)
