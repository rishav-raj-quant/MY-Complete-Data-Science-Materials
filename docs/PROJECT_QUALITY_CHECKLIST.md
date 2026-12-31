# Project Quality and Reproducibility Checklist

Use this checklist before treating any notebook, model or repository as a reliable portfolio project.

## 1. Problem definition
- [ ] State the user/business problem and intended decision.
- [ ] Define the target variable, unit of analysis and prediction horizon.
- [ ] Document exclusions, assumptions and known limitations.
- [ ] Identify a useful baseline.

## 2. Data integrity
- [ ] Document source, access date, license/terms and provenance.
- [ ] Describe rows, columns, units, time range and sampling frequency.
- [ ] Check duplicates, missingness, invalid values and outliers.
- [ ] Separate identifiers, features, targets and post-outcome fields.
- [ ] Check leakage, look-ahead bias and train/test contamination.
- [ ] Never commit credentials, tokens, personal data or restricted datasets.

## 3. Methodology
- [ ] Explain why the method fits the problem.
- [ ] Compare against a simple baseline.
- [ ] Use a split strategy appropriate to the data; use time-aware splits for temporal data.
- [ ] Fit preprocessing only on training data.
- [ ] Record random seeds and relevant environment versions.
- [ ] Explain metric choice, threshold choice and class-imbalance handling.

## 4. Evaluation
- [ ] Report sample sizes and class/target distribution.
- [ ] Include relevant metrics and uncertainty where possible.
- [ ] Inspect error cases and subgroup performance where appropriate.
- [ ] For financial backtests, include fees, taxes, slippage, latency and execution assumptions.
- [ ] Distinguish in-sample, validation and untouched out-of-sample results.
- [ ] Do not present simulated or unverified performance as live results.

## 5. Engineering
- [ ] Provide clear installation and run instructions.
- [ ] Pin or constrain dependencies in a requirements/lock file.
- [ ] Separate configuration from code; use environment variables for secrets.
- [ ] Add tests for critical functions and data contracts.
- [ ] Handle errors and invalid inputs explicitly.
- [ ] Keep notebooks readable and restart/run them from top to bottom.
- [ ] Avoid committing large generated files unless essential and permitted.

## 6. Documentation
- [ ] Include problem, approach, data, results and limitations in the README.
- [ ] Add an architecture/workflow diagram when useful.
- [ ] Provide example commands and expected output.
- [ ] Cite papers, datasets, libraries and borrowed code.
- [ ] Preserve third-party license and notice files.
- [ ] Mark unfinished work honestly; remove unsupported production-ready claims.

## 7. Final review
- [ ] A fresh user can reproduce the main result.
- [ ] Tests pass, or known failures are documented.
- [ ] Results are consistent with code and data.
- [ ] No secrets or sensitive data are present in tracked files.
- [ ] Limitations and next steps are clear.

## Minimum project report template

1. Objective
2. Dataset and provenance
3. Exploratory analysis
4. Baseline
5. Method and rationale
6. Validation design
7. Results
8. Error analysis
9. Limitations and risks
10. Reproduction instructions
11. References and licenses
