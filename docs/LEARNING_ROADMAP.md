# Learning Roadmap: From Foundations to Applied AI and Quantitative Finance

This roadmap organizes the repository into a progression. Move forward when you can explain a concept, implement it, test it, and interpret its limitations—not simply after watching a video.

## Suggested study rhythm

With approximately two focused hours per day:
- 60 minutes: learn one concept and take concise notes.
- 40 minutes: solve problems or implement the concept without copying.
- 20 minutes: explain the result, review mistakes, and schedule spaced revision.

Use the [study log template](STUDY_LOG_TEMPLATE.md) to record progress.

## Phase 0 — Mathematical and computational foundations

**Topics:** Algebra, functions, logarithms, exponents, calculus intuition, descriptive statistics, probability, distributions, Bayes' theorem, linear algebra, Python fundamentals and Git.

**Practice:** Implement mean, variance, standard deviation and covariance. Simulate probability distributions. Write reusable Python functions and test edge cases.

**Move on when:** You can explain a statistic, interpret probability, manipulate NumPy arrays and write functions independently.

## Phase 1 — Data analytics and SQL

**Topics:** Pandas, NumPy, data cleaning, missing values, joins, grouping, SQL CTEs, subqueries, window functions, EDA and visualization.

**Practice:** Analyze a dataset from raw input to a findings report. Write queries using ROW_NUMBER, RANK, DENSE_RANK, LAG and rolling aggregates. Explain data leakage and selection bias.

**Move on when:** You can reproduce an analysis from a clean environment and justify each transformation.

## Phase 2 — Statistics and classical machine learning

**Topics:** Sampling, confidence intervals, hypothesis testing, statistical power, regression, regularization, trees, random forests, boosting, SVM, KNN, clustering, cross-validation, calibration and model interpretation.

**Practice:** Build a baseline first. Use leakage-safe splits and pipelines. Report suitable metrics such as precision, recall, F1, ROC-AUC, PR-AUC and calibration.

**Move on when:** You can defend the metric, split strategy, baseline and limitations.

## Phase 3 — Deep learning, NLP and modern AI

**Topics:** Neural networks, backpropagation, optimization, CNNs, sequence models, attention, transformers, embeddings, LLM prompting, RAG, evaluation, tool use and agent workflows.

**Practice:** Train a small model and inspect learning curves. Build a citation-backed retrieval system. Create a small agent with explicit tool permissions and an evaluation set.

**Move on when:** You can distinguish model, retrieval, data and orchestration failures.

## Phase 4 — Production engineering and MLOps

**Topics:** APIs, Docker, CI, experiment tracking, model registry, monitoring, drift, reproducible environments, secrets management, latency, throughput, cost and rollback design.

**Practice:** Package a model behind an API. Add tests for data validation and prediction contracts. Track experiments and document reproduction steps.

**Move on when:** Another person can run the project from its documented setup and reproduce its main result.

## Phase 5 — Finance, credit risk and quantitative research

**Topics:** Financial statements, accounting ratios, corporate finance, valuation, fixed income, PD/LGD/EAD, scorecards, model validation, time series, volatility, market microstructure, portfolio risk, VaR/Expected Shortfall and regime models.

**Practice:** Build a transparent credit-risk baseline. Reproduce a valuation or risk calculation. Use walk-forward evaluation for time series and prevent look-ahead and survivorship bias. Include realistic transaction costs in backtests.

**Move on when:** You can explain economic meaning, uncertainty, implementation risk and model limitations—not only performance metrics.

## Recommended repository sequence

1. [Python Bootcamp](https://github.com/rishav-raj-quant/mY-Python-Bootcamp)
2. [Complete Data Science Materials](../RESOURCE_CATALOG.md)
3. [AI & ML Algorithmic Foundry](https://github.com/rishav-raj-quant/ai-ml-algorithmic-foundry)
4. [FinGenAI Masterclass](https://github.com/rishav-raj-quant/FinGenAI-Masterclass)
5. [NSE Regime HMM](https://github.com/rishav-raj-quant/nse-regime-hmm)
6. [Credit Risk Assessment ML](https://github.com/rishav-raj-quant/credit-risk-assessment-ml)

This is a suggested sequence, not a claim that every linked repository or result has been independently audited.
