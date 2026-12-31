# Open-Source Learning Library

A practical, topic-based directory of important open-source projects from established technology companies, research labs, foundations, startups and developer communities.

This is a **learning index, not a bundle of copied repositories**. Each link points to its upstream project so that the original maintainers, Git history, license and security notices remain intact. Do not clone everything; select one project for a real learning task at a time.

## Choose a track

| Track | Catalogue | Why it belongs in this learning library |
|---|---|---|
| Data science and statistics | [Data Science & Statistics](./01-data-science-and-statistics.md) | Python analysis, numerical methods, statistics, visualization and efficient data frames |
| Machine learning and credit risk | [ML & Credit Risk](./02-machine-learning-and-credit-risk.md) | Model development, imbalanced data, explainability, experiment tracking and monitoring |
| Generative AI and agents | [Generative AI & Agents](./03-generative-ai-and-agents.md) | Models, coding agents, RAG, tools, evaluation and inference |
| Cloud and platform engineering | [Cloud & Platform Engineering](./04-cloud-and-platform-engineering.md) | Docker, Kubernetes, infrastructure as code, observability and reliable services |
| Data engineering and databases | [Data Engineering & Databases](./05-data-engineering-and-databases.md) | SQL systems, pipelines, streaming, orchestration and analytical engines |
| Quantitative finance and risk | [Quant Finance & Risk](./06-quantitative-finance-and-risk.md) | Derivatives, market research, backtesting, portfolio analytics and risk modelling |
| Security and developer workflows | [Security & Developer Tools](./07-security-and-developer-tools.md) | Secure software practices, supply-chain checks and coding workflows |
| Trending watchlist | [Trending Projects](./08-trending-watchlist.md) | A dated snapshot of fast-rising projects; not a quality ranking |

The broader [Global Open-Source Repository Radar](../GLOBAL_OPEN_SOURCE_REPOSITORY_RADAR.md) retains the extended brand, startup, infrastructure, security and finance list.

## Recommended order

For a data analyst moving toward senior data science, banking analytics, AI engineering and investment/risk research, use this sequence:

1. **Build foundations:** NumPy, pandas, SciPy, statsmodels, scikit-learn and SQL.
2. **Build dependable models:** XGBoost or LightGBM, CatBoost, SHAP, imbalanced-learn and Optuna.
3. **Make ML reproducible:** MLflow or DVC; add data/model validation and monitoring.
4. **Learn modern AI selectively:** PyTorch and Transformers first, then one of LangGraph or LlamaIndex, then RAG evaluation and model serving.
5. **Deploy one workload:** FastAPI, Docker, one cloud provider, CI/CD and basic monitoring.
6. **Scale data systems:** Spark, Kafka, Airflow or Dagster, dbt and a warehouse/lakehouse.
7. **Specialize in finance:** QuantLib, LEAN or Qlib; add portfolio/risk tools only after validating their assumptions.

Do not try to learn several frameworks that solve the same problem in parallel. Complete a small end-to-end project before moving to the next tool.

## How to use each repository

For every project you adopt, record:
- The problem it solves and why it is relevant to your project.
- The upstream owner, license, latest release and recent maintenance activity.
- Installation and minimum reproducible example.
- Data sent outside your machine, telemetry, credentials and required permissions.
- A small experiment with a baseline, tests and documented limitations.
- Hardware, cloud, API and ongoing maintenance costs.

## Inclusion rules

- Prefer official upstream repositories and vendor/foundation-owned projects for product-specific learning.
- Label community lists and fast-rising projects as community resources, not official endorsements.
- A public GitHub repository is not automatically open-source or free for every use. Read its license and commercial terms.
- Popularity is not evidence of security, accuracy, model quality or production readiness.
- Never place bank/customer data, credentials, API keys or broker secrets in a public repository.
- For trading and investment research, include fees, slippage, latency, look-ahead bias, survivorship bias and out-of-sample validation.

## Maintenance

Review the catalogue monthly. Confirm repository ownership, archived status, license, release activity, security advisories and documentation before using a project. Fast-moving tools should be learned from their current official documentation, not from an old tutorial alone.
