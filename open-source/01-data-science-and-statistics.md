# Data Science and Statistics — Open-Source Catalogue

Start here for reliable analytics foundations. The first group is the core toolkit; the later groups are optional additions for scale and specialist work.

## Core Python and numerical computing

| Project | Upstream | What to learn | Priority |
|---|---|---|---|
| NumPy | [numpy/numpy](https://github.com/numpy/numpy) | Arrays, vectorization, broadcasting and numerical computation | Essential |
| pandas | [pandas-dev/pandas](https://github.com/pandas-dev/pandas) | Data cleaning, joins, grouping, time series and tabular analysis | Essential |
| SciPy | [scipy/scipy](https://github.com/scipy/scipy) | Optimization, probability distributions, statistics and scientific algorithms | High |
| statsmodels | [statsmodels/statsmodels](https://github.com/statsmodels/statsmodels) | Statistical inference, regression, time series and econometrics | High |
| scikit-learn | [scikit-learn/scikit-learn](https://github.com/scikit-learn/scikit-learn) | Preprocessing, pipelines, classical ML, validation and metrics | Essential |
| JupyterLab | [jupyterlab/jupyterlab](https://github.com/jupyterlab/jupyterlab) | Reproducible notebooks and interactive development | Essential |

## Visualization and exploratory analysis

| Project | Upstream | What to learn | Priority |
|---|---|---|---|
| Matplotlib | [matplotlib/matplotlib](https://github.com/matplotlib/matplotlib) | Plot construction and publication-quality charts | Essential |
| Seaborn | [mwaskom/seaborn](https://github.com/mwaskom/seaborn) | Statistical visualizations and exploratory analysis | High |

## Performance and larger datasets

| Project | Upstream | What to learn | When to use |
|---|---|---|---|
| Polars | [pola-rs/polars](https://github.com/pola-rs/polars) | Lazy queries and efficient columnar DataFrames | When pandas performance or memory becomes a constraint |
| Dask | [dask/dask](https://github.com/dask/dask) | Parallel and larger-than-memory workflows | When data exceeds a single-process workflow |
| DuckDB | [duckdb/duckdb](https://github.com/duckdb/duckdb) | Local analytical SQL and querying files directly | For fast local analytics and prototypes |

## Practical learning exercises

1. **Banking portfolio analysis:** use pandas and NumPy to clean a synthetic loan dataset, calculate delinquency rates, cohort summaries and roll rates.
2. **Statistical validation:** use SciPy and statsmodels to compare groups, fit a logistic model and inspect assumptions.
3. **EDA report:** use Seaborn and Matplotlib to show distributions, missingness, outliers, correlations and segment differences.
4. **Efficient analytics:** run the same aggregation in pandas, Polars and DuckDB; compare correctness, memory and runtime on your own machine.

## Suggested learning sequence

NumPy → pandas → Matplotlib/Seaborn → SciPy/statsmodels → scikit-learn → SQL/DuckDB → Polars or Dask when needed.

## Important practice

- Keep raw data unchanged; document cleaning and transformation steps.
- Use synthetic or properly anonymized data for public portfolio projects.
- Distinguish statistical association from causation.
- Record missing-data treatment, sampling, population definition and confidence intervals.
- For time series, split chronologically; never let future observations leak into training features.
- Make notebooks reproducible with environment versions and fixed random seeds where appropriate.

The upstream repositories are the authoritative sources for installation, supported versions and current APIs.
