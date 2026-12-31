# Global Open-Source Repository Radar

A curated directory of important open-source repositories from major technology companies, cloud providers, AI labs, startups and developer communities. The goal is to help you learn from real engineering projects and follow the direction of the industry.

**Use the topic-based companion library:** [Open-Source Learning Library](./open-source/README.md) — focused catalogues for data science, credit risk, generative AI, cloud engineering, data platforms, quantitative finance and security. The companion pages add learning priorities and practical project ideas; this file remains the wider discovery radar.

**This is a curated learning list, not a live ranking or endorsement.** GitHub stars and trending positions change quickly. A project being popular does not mean it is secure, production-ready, suitable for every use case, or actively maintained. Check the repository's recent commits, releases, issues, license, security policy and governance before adopting it.

## How this catalogue is organized

- **Major labs and technology brands:** projects published by major technology companies and research organizations.
- **Cloud, infrastructure and developer platforms:** foundational systems used in production engineering.
- **Startups and newer product companies:** influential open-source projects from newer companies and specialist vendors.
- **Community-led and fast-rising projects:** projects gaining visible developer attention.
- **Finance and quantitative research:** open-source research and backtesting frameworks.

## 1. Major AI labs and technology brands

| Repository | Publisher | What to study |
|---|---|---|
| [Codex](https://github.com/openai/codex) | OpenAI | Coding agent architecture and developer workflows |
| [Claude Code](https://github.com/anthropics/claude-code) | Anthropic | Agentic coding workflows and terminal-based development |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | Google | Open-source AI agent in the terminal |
| [Transformers](https://github.com/huggingface/transformers) | Hugging Face | Model architectures, tokenizers, training and inference |
| [PyTorch](https://github.com/pytorch/pytorch) | PyTorch Foundation | Deep learning framework and tensor computation |
| [JAX](https://github.com/jax-ml/jax) | Google-led ecosystem | High-performance numerical computing and accelerator programming |
| [LiteRT](https://github.com/google-ai-edge/LiteRT) | Google AI Edge | On-device machine-learning deployment |
| [Semantic Kernel](https://github.com/microsoft/semantic-kernel) | Microsoft | AI orchestration and application integration |
| [AutoGen](https://github.com/microsoft/autogen) | Microsoft | Multi-agent application patterns; check current project direction and guidance |
| [ONNX](https://github.com/onnx/onnx) | Linux Foundation / ecosystem | Interoperable machine-learning model format |

## 2. Model inference, local AI and GPU engineering

| Repository | Publisher | What to study |
|---|---|---|
| [vLLM](https://github.com/vllm-project/vllm) | vLLM community | High-throughput LLM inference and serving |
| [SGLang](https://github.com/sgl-project/sglang) | SGLang community | Efficient LLM serving and structured generation |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | ggml community | Local inference and quantized model execution |
| [TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM) | NVIDIA | GPU-optimized LLM inference |
| [Triton Inference Server](https://github.com/triton-inference-server/server) | NVIDIA | Production model serving |
| [Ollama](https://github.com/ollama/ollama) | Ollama | Local model runtime and developer experience |
| [MLX](https://github.com/ml-explore/mlx) | Apple | Machine learning on Apple silicon |
| [DeepSpeed](https://github.com/microsoft/DeepSpeed) | Microsoft | Distributed and memory-efficient deep learning |

## 3. AI agents, RAG and application frameworks

| Repository | Publisher | What to study |
|---|---|---|
| [LangChain](https://github.com/langchain-ai/langchain) | LangChain | LLM application components |
| [LangGraph](https://github.com/langchain-ai/langgraph) | LangChain | Stateful agent workflows and orchestration |
| [LlamaIndex](https://github.com/run-llama/llama_index) | LlamaIndex | Data ingestion, retrieval and RAG |
| [RAGFlow](https://github.com/infiniflow/ragflow) | Infinity / RAGFlow | Document-centric RAG and retrieval infrastructure |
| [Haystack](https://github.com/deepset-ai/haystack) | deepset | Search, RAG and modular AI pipelines |
| [DSPy](https://github.com/stanfordnlp/dspy) | Stanford NLP | Programming and optimizing LM pipelines |
| [OpenClaw](https://github.com/openclaw/openclaw) | OpenClaw community | Open agent platform; study its permission model and security guidance before running |
| [Hermes Agent](https://github.com/NousResearch/hermes-agent) | Nous Research | Agent workflows and tool use |
| [MCP Servers](https://github.com/punkpeye/awesome-mcp-servers) | Community | Directory of Model Context Protocol servers; audit each server separately |
| [Firecrawl](https://github.com/firecrawl/firecrawl) | Firecrawl | Web crawling and extraction for AI applications |
| [Browser Use](https://github.com/browser-use/browser-use) | Browser Use | Browser automation for AI agents |

## 4. Cloud, infrastructure and platform engineering

| Repository | Publisher | What to study |
|---|---|---|
| [Kubernetes](https://github.com/kubernetes/kubernetes) | CNCF | Container orchestration |
| [Docker Compose](https://github.com/docker/compose) | Docker | Multi-container development and deployment |
| [Terraform](https://github.com/hashicorp/terraform) | HashiCorp | Infrastructure as code |
| [OpenTofu](https://github.com/opentofu/opentofu) | OpenTofu community | Open-source infrastructure as code |
| [Ansible](https://github.com/ansible/ansible) | Red Hat / community | Configuration management and automation |
| [Prometheus](https://github.com/prometheus/prometheus) | CNCF | Metrics collection and alerting |
| [Grafana](https://github.com/grafana/grafana) | Grafana Labs | Dashboards and observability |
| [OpenTelemetry Collector](https://github.com/open-telemetry/opentelemetry-collector) | CNCF | Vendor-neutral telemetry pipelines |
| [Argo CD](https://github.com/argoproj/argo-cd) | CNCF | GitOps continuous delivery |
| [Istio](https://github.com/istio/istio) | Istio community | Service mesh and traffic management |
| [Cilium](https://github.com/cilium/cilium) | Isovalent / CNCF | eBPF networking and security |
| [Backstage](https://github.com/backstage/backstage) | Spotify | Developer portals and platform engineering |

## 5. Data engineering, databases and analytics

| Repository | Publisher | What to study |
|---|---|---|
| [Apache Spark](https://github.com/apache/spark) | Apache Software Foundation | Distributed data processing |
| [Apache Kafka](https://github.com/apache/kafka) | Apache Software Foundation | Event streaming |
| [Apache Airflow](https://github.com/apache/airflow) | Apache Software Foundation | Workflow orchestration |
| [dbt Core](https://github.com/dbt-labs/dbt-core) | dbt Labs | Analytics engineering and SQL transformations |
| [MLflow](https://github.com/mlflow/mlflow) | MLflow community | Experiment tracking and ML lifecycle |
| [DuckDB](https://github.com/duckdb/duckdb) | DuckDB Labs | In-process analytical database |
| [ClickHouse](https://github.com/ClickHouse/ClickHouse) | ClickHouse | Columnar analytical database |
| [PostgreSQL](https://github.com/postgres/postgres) | PostgreSQL Global Development Group | Relational database internals |
| [Redis](https://github.com/redis/redis) | Redis | In-memory data structures and caching |
| [Supabase](https://github.com/supabase/supabase) | Supabase | Open-source backend platform and Postgres ecosystem |
| [DataFusion](https://github.com/apache/datafusion) | Apache Software Foundation | Extensible query engine |

## 6. Startups and newer developer-tool companies

These are useful examples of how focused companies package open-source infrastructure into developer products. Company status and ownership can change; check current project governance and commercial terms.

| Repository | Company / project | What to study |
|---|---|---|
| [Firecrawl](https://github.com/firecrawl/firecrawl) | Firecrawl | Web data infrastructure for AI |
| [RAGFlow](https://github.com/infiniflow/ragflow) | Infinity / RAGFlow | RAG and document intelligence |
| [Supabase](https://github.com/supabase/supabase) | Supabase | Postgres-based application backend |
| [Vercel AI SDK](https://github.com/vercel/ai) | Vercel | AI application development for web frameworks |
| [Modal client](https://github.com/modal-labs/modal-client) | Modal | Cloud execution for Python and AI workloads |
| [LiteLLM](https://github.com/BerriAI/litellm) | BerriAI | Unified interface and gateway patterns for model providers |
| [Temporal](https://github.com/temporalio/temporal) | Temporal | Durable execution and workflow orchestration |
| [Dagster](https://github.com/dagster-io/dagster) | Dagster Labs | Data orchestration and asset-based pipelines |
| [Browser Use](https://github.com/browser-use/browser-use) | Browser Use | Browser automation and agent infrastructure |
| [Crawl4AI](https://github.com/unclecode/crawl4ai) | Crawl4AI community | Web crawling for AI and data workflows |

## 7. Fast-rising and currently visible GitHub projects

GitHub's live Trending page is the best place to check what is gaining attention today. The projects below were visible in GitHub Trending / Explore or GitHub's 2026 Octoverse coverage around this catalogue's review date (31 December 2026). This is a dated snapshot, not a permanent ranking.

| Repository | Why it is worth investigating |
|---|---|
| [Cursor Plugins](https://github.com/cursor/plugins) | Official plugin ecosystem for Cursor |
| [RAGFlow](https://github.com/infiniflow/ragflow) | Agent-native retrieval and context infrastructure |
| [Firecrawl](https://github.com/firecrawl/firecrawl) | Web-to-data infrastructure for AI |
| [MinerU](https://github.com/opendatalab/MinerU) | Document parsing and extraction for AI workflows |
| [VoxCPM](https://github.com/OpenBMB/VoxCPM) | Multilingual text-to-speech and voice generation research |
| [Hermes Agent](https://github.com/NousResearch/hermes-agent) | Agent platform and tool workflows |
| [OpenClaw](https://github.com/openclaw/openclaw) | Open agent platform and integrations |
| [Superpowers](https://github.com/obra/superpowers) | Agentic software-development workflow and skills |
| [Skills for Real Engineers](https://github.com/mattpocock/skills) | Practical skills for coding agents |
| [Impeccable](https://github.com/pbakaus/impeccable) | Design guidance and review skills for coding agents |

For live changes, see [GitHub Trending](https://github.com/trending), [GitHub Explore](https://github.com/explore) and [GitHub Octoverse](https://github.blog/news-insights/octoverse/).

## 8. Defensive security and software supply-chain tools

Use these for authorized defensive engineering, code quality and securing your own systems. This list intentionally focuses on defensive tools and learning environments.

| Repository | Publisher | What to study |
|---|---|---|
| [OWASP Juice Shop](https://github.com/juice-shop/juice-shop) | OWASP | Intentionally vulnerable application for safe security training |
| [Trivy](https://github.com/aquasecurity/trivy) | Aqua Security | Vulnerability and configuration scanning |
| [Checkov](https://github.com/bridgecrewio/checkov) | Check Point / Bridgecrew | Infrastructure-as-code security checks |
| [Gitleaks](https://github.com/gitleaks/gitleaks) | Community | Detecting secrets accidentally committed to Git |
| [Semgrep](https://github.com/semgrep/semgrep) | Semgrep | Static analysis and secure coding checks |
| [OpenSSF Scorecard](https://github.com/ossf/scorecard) | OpenSSF | Assessing open-source project security practices |

## 9. Quantitative finance, market research and risk

Treat these as research and engineering frameworks, not ready-made profitable strategies. Check data licensing, exchange rules, execution assumptions and the risk of overfitting.

| Repository | Publisher | What to study |
|---|---|---|
| [LEAN](https://github.com/QuantConnect/Lean) | QuantConnect | Algorithmic trading engine and backtesting architecture |
| [Qlib](https://github.com/microsoft/qlib) | Microsoft | AI-oriented quantitative investment research |
| [Freqtrade](https://github.com/freqtrade/freqtrade) | Freqtrade | Strategy research and crypto trading automation |
| [vectorbt](https://github.com/polakowo/vectorbt) | Community / vectorbt | Vectorized portfolio research and backtesting |
| [Backtrader](https://github.com/mementum/backtrader) | Community | Event-driven strategy backtesting; review current maintenance status |
| [FinRL](https://github.com/AI4Finance-Foundation/FinRL) | AI4Finance Foundation | Reinforcement learning research for finance |

## 10. Suggested order for your learning

Do not clone every repository or try to learn them all at once. Follow a sequence:

1. **Foundations:** Python, Git, Linux, networking and SQL.
2. **Core ML:** PyTorch, Hugging Face Transformers and MLflow.
3. **Modern AI:** one agent framework, RAGFlow or LlamaIndex, and MCP concepts.
4. **Cloud and deployment:** Docker, Kubernetes, Terraform and one cloud provider.
5. **Data engineering:** Spark, Kafka, Airflow and dbt.
6. **Operations and security:** OpenTelemetry, Prometheus, Grafana, Trivy and Gitleaks.
7. **Finance specialization:** Qlib, LEAN and FinRL after statistics, time series and backtesting fundamentals.

## 11. How to evaluate a repository before adding it to your own stack

Check the following:

- Is the project active? Review recent commits and releases.
- Is there a clear license? A public repository is not automatically open-source for every use.
- Who controls the project: a foundation, company or individual?
- Are issues and pull requests handled responsibly?
- Is there documentation, tests and a security policy?
- Does it solve a problem you actually have?
- Can you run it safely in a sandbox?
- What are the cloud, GPU, API and maintenance costs?
- Does it collect telemetry or transmit data?
- Is it appropriate for production, or only for experimentation?

## 12. Review and maintenance

Review this catalogue monthly. Add projects only when they have a clear learning or engineering purpose. Record the date checked, owner, license, recent activity and why the project matters. Remove or mark projects that become archived, abandoned, renamed or superseded.

### Research sources

- [GitHub Trending — live](https://github.com/trending)
- [GitHub Explore](https://github.com/explore)
- [GitHub Octoverse 2026](https://github.blog/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/)
- [GitHub REST API documentation](https://docs.github.com/en/rest)
