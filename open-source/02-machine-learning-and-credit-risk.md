# Machine Learning and Credit Risk — Open-Source Catalogue

This section connects classical ML with model governance practices useful in lending, mortgage analytics and other banking risk work. The projects are tools for research and learning; they do not replace a bank's approved model-risk, validation or compliance framework.

## Model development

| Project | Upstream | What to study | Relevance |
|---|---|---|---|
| scikit-learn | [scikit-learn/scikit-learn](https://github.com/scikit-learn/scikit-learn) | Pipelines, preprocessing, logistic regression, trees, ensembles and evaluation | Core model baseline |
| XGBoost | [dmlc/xgboost](https://github.com/dmlc/xgboost) | Gradient boosting and regularization | Strong tabular-data benchmark |
| LightGBM | [microsoft/LightGBM](https://github.com/microsoft/LightGBM) | Efficient gradient boosting for larger tabular datasets | Useful for wide/large risk datasets |
| CatBoost | [catboost/catboost](https://github.com/catboost/catboost) | Gradient boosting with categorical features | Useful when categorical variables are important |
| PyTorch | [pytorch/pytorch](https://github.com/pytorch/pytorch) | Neural networks, tensor operations and training loops | Learn after classical ML foundations |
| Transformers | [huggingface/transformers](https://github.com/huggingface/transformers) | Pretrained models, tokenizers and fine-tuning patterns | NLP and generative AI |

## Imbalance, explainability and tuning

| Project | Upstream | What to study | Relevance |
|---|---|---|---|
| imbalanced-learn | [scikit-learn-contrib/imbalanced-learn](https://github.com/scikit-learn-contrib/imbalanced-learn) | Sampling strategies and imbalanced classification | Default/rare-event outcomes |
| SHAP | [shap/shap](https://github.com/shap/shap) | Local and global feature attribution | Model explanation and review |
| Optuna | [optuna/optuna](https://github.com/optuna/optuna) | Hyperparameter optimization | Efficient model tuning |

## Reproducibility, tracking and monitoring

| Project | Upstream | What to study | Relevance |
|---|---|---|---|
| MLflow | [mlflow/mlflow](https://github.com/mlflow/mlflow) | Experiment tracking, model registry and lifecycle | Track model versions and experiments |
| DVC | [iterative/dvc](https://github.com/iterative/dvc) | Data/model versioning and reproducible pipelines | Track data and artifact lineage |
| Evidently | [evidentlyai/evidently](https://github.com/evidentlyai/evidently) | Data and model quality/drift monitoring | Monitor changing portfolios and populations |

## A responsible credit-risk project workflow

1. Define the target, observation window, performance window and point-in-time eligibility rules.
2. Establish a simple, interpretable baseline before trying complex models.
3. Split data by time and/or borrower/entity to avoid leakage; keep a genuinely untouched test period.
4. Inspect class imbalance, missingness, outliers, population shifts and label quality.
5. Compare discrimination and calibration: ROC-AUC/PR-AUC, KS where appropriate, confusion matrix, Brier score, calibration curve and threshold trade-offs.
6. Review performance by meaningful segments and protected/fairness dimensions where legally and institutionally appropriate.
7. Explain predictions with appropriate methods, while documenting their limitations.
8. Track datasets, code, parameters, model artifacts and approvals.
9. Monitor drift, stability, calibration, performance and operational failures after deployment.
10. Document intended use, exclusions, limitations, human oversight and rollback conditions.

## Suggested portfolio project

**Credit-risk model lifecycle demonstration**
- Use a public, licensed or synthetic dataset—never upload confidential bank data.
- Compare logistic regression with one boosting model.
- Use an out-of-time evaluation split.
- Explain predictions with SHAP and assess calibration.
- Track runs with MLflow and version the pipeline with DVC.
- Create a model card covering data, target, limitations, intended use and monitoring plan.

## Guardrails

A high AUC alone does not demonstrate a safe or suitable credit model. Check target leakage, selection bias, reject inference limitations, calibration, stability, explainability, fairness, policy constraints and the consequences of decision thresholds. Follow the relevant institution's validation and governance processes.
