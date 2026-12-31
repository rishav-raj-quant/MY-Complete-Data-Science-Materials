# 10. Monitoring, Observability and Site Reliability Engineering

## 10.1 Monitoring vs observability

Monitoring tracks known conditions through metrics, logs and alerts. Observability is the ability to understand internal system behaviour from emitted telemetry, especially when investigating unexpected conditions.

The common telemetry signals are:
- Metrics: numerical measurements over time.
- Logs: timestamped event records.
- Traces: request journeys across services.
- Profiles: runtime resource and performance characteristics.

## 10.2 Metrics

A metric has a name, value and dimensions or labels. Examples include request count, error rate, latency, queue depth, CPU use and memory use.

Avoid high-cardinality labels such as unique user IDs or raw request paths when they can create excessive storage and cost. Never place secrets or sensitive personal data in metric labels.

## 10.3 Logs

Good logs are structured, timestamped, searchable and useful for diagnosis. Include correlation IDs where appropriate. Avoid logging passwords, tokens, payment data or unnecessary personal information. Define retention and access controls.

## 10.4 Distributed tracing

A trace follows a request across services. Spans represent operations and can include timing and parent-child relationships. Tracing helps identify slow dependencies and failure points in distributed applications.

Use sampling thoughtfully. Trace data can be large and may contain sensitive attributes if instrumentation is careless.

## 10.5 SLIs, SLOs and SLAs

- SLI: a measured indicator of service performance, such as successful request ratio or latency.
- SLO: a target for an SLI over a defined window.
- SLA: a formal service commitment, often with consequences if not met.

Example: an API team might define a monthly SLO for successful requests and a latency percentile. The exact target should reflect user needs and system capability, not be chosen arbitrarily.

## 10.6 Error budgets

An error budget is the permitted unreliability implied by an SLO. Teams can use it to balance release speed and reliability work. When the budget is being consumed too quickly, the team may slow risky changes and prioritize reliability.

## 10.7 Alert design

Alert on actionable symptoms and user impact. Each alert should have an owner, severity, diagnostic context and runbook. Too many noisy alerts lead to alert fatigue. A dashboard is not an alerting strategy.

## 10.8 Site reliability engineering practices

- Define service indicators and objectives.
- Automate repeatable operational tasks.
- Run capacity and resilience tests.
- Practise incident response.
- Conduct blameless postmortems.
- Track corrective actions to completion.
- Use progressive deployment and rollback.
- Review dependencies and failure domains.

## 10.9 Open-source observability stack

Prometheus collects and stores metrics. Grafana visualizes metrics and other data sources. OpenTelemetry provides APIs, SDKs and collectors for generating and exporting telemetry. A logging backend stores searchable logs. These tools need careful retention, access, scaling and cost design.

## 10.10 Practical lab

Instrument a small API with request count, latency and error metrics. Add structured logs and a trace. Create a dashboard and define an SLO. Simulate a dependency failure and write a short incident report with cause, impact and follow-up actions.

## 10.11 Questions

1. Metrics vs logs vs traces?
2. What makes an alert actionable?
3. What is an SLI?
4. How does an SLO differ from an SLA?
5. What is an error budget?
6. Why can high-cardinality labels be problematic?
7. What is a blameless postmortem?

## Official references

- [Google SRE books](https://sre.google/books/)
- [OpenTelemetry documentation](https://opentelemetry.io/docs/)
- [Prometheus documentation](https://prometheus.io/docs/)
- [Grafana documentation](https://grafana.com/docs/)
