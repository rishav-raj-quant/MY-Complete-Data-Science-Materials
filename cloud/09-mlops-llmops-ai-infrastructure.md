# 9. MLOps, LLMOps and AI Infrastructure

## 9.1 Why MLOps?

MLOps applies software engineering, data engineering and operational discipline to machine-learning systems. A model is only one part of a production ML service. Data, features, training code, dependencies, evaluation, deployment and monitoring all affect the result.

A reliable lifecycle includes:
1. Define the business problem and target.
2. Collect and validate permitted data.
3. Build a baseline.
4. Train and evaluate using leakage-safe splits.
5. Track code, data, parameters and metrics.
6. Register an approved model.
7. Deploy with controlled access.
8. Monitor service health and model behaviour.
9. Retrain or roll back under documented criteria.

## 9.2 Experiment tracking and reproducibility

Track dataset versions, source-code commit, parameters, environment, random seeds, metrics, artifacts and model versions. Reproducibility can still be affected by hardware, nondeterministic operations, library changes and data drift; document these limitations.

MLflow is commonly used for experiment tracking and model lifecycle workflows. A model registry helps manage versions, approval and stage transitions, but governance must be designed around it.

## 9.3 Model serving

Common serving patterns:
- Batch inference: score a large set of records on a schedule.
- Online inference: respond to individual requests with low latency.
- Streaming inference: process events as they arrive.
- Embedded inference: run within an application or device.

Define input/output schemas, validation, authentication, timeout behaviour, versioning, monitoring and rollback. Do not expose a prediction endpoint without access control and rate protection.

## 9.4 Model monitoring

Monitor both system and model indicators:
- Availability, latency, throughput, errors and resource utilization.
- Input schema violations and missing features.
- Feature distribution and data drift.
- Prediction distribution and model confidence where meaningful.
- Delayed ground-truth performance.
- Fairness and subgroup performance where legally and ethically appropriate.

Drift is a signal to investigate, not proof that a model has become inaccurate. A stable distribution does not prove model quality either.

## 9.5 LLMOps

LLMOps extends operational discipline to language-model applications.

Important components:
- Prompt and configuration versioning.
- Retrieval corpus and embedding versioning.
- Model selection and fallback policy.
- Evaluation datasets and human review.
- Retrieval quality and citation checks.
- Tool permission boundaries.
- Safety filters and prompt-injection handling.
- Latency, token use and cost tracking.
- Traceability of requests and outputs, with sensitive data protected.

## 9.6 RAG architecture

Retrieval-Augmented Generation commonly includes:
1. Ingest approved documents.
2. Extract and clean text.
3. Split content into chunks with useful metadata.
4. Create embeddings.
5. Store vectors and metadata.
6. Retrieve relevant chunks for a question.
7. Optionally rerank results.
8. Provide retrieved context to the language model.
9. Return an answer with source references.
10. Evaluate retrieval and answer quality.

RAG does not guarantee factual answers. Poor source quality, chunking, retrieval, access control or prompt design can produce incorrect output. Apply document-level permissions so retrieval cannot expose data a user is not authorized to see.

## 9.7 GPU and model serving infrastructure

GPU workloads need careful consideration of memory, batching, model size, precision, concurrency, throughput and latency. Inference servers such as vLLM can improve serving efficiency for supported models. Kubernetes and managed cloud services can orchestrate workloads, but GPU availability and pricing vary by region and provider.

## 9.8 Responsible deployment

Document intended use, prohibited use, evaluation coverage, limitations, privacy impact and human escalation. For credit or financial use cases, ensure appropriate validation, explainability, governance, auditability and regulatory review. Never treat an impressive demo as proof of suitability for consequential decisions.

## 9.9 Practical lab

Train a simple tabular model, log experiments, register a model, expose it through an API, validate inputs and add request metrics. Then create a small RAG prototype using public documents and test retrieval relevance, source attribution and prompt-injection resistance.

## 9.10 Questions

1. What does MLOps add beyond model training?
2. Why version data as well as code?
3. Batch inference vs online inference?
4. What is data drift and why is it not identical to model degradation?
5. Describe a RAG pipeline.
6. Why must retrieval enforce document permissions?
7. What should be monitored in an LLM application?
8. Why should credit-risk models have stronger governance than a toy demo?

## Official references

- [MLflow documentation](https://mlflow.org/docs/latest/)
- [KServe documentation](https://kserve.github.io/website/)
- [vLLM documentation](https://docs.vllm.ai/)
- [AWS SageMaker](https://docs.aws.amazon.com/sagemaker/)
- [Azure Machine Learning](https://learn.microsoft.com/azure/machine-learning/)
- [Vertex AI](https://cloud.google.com/vertex-ai/docs)
