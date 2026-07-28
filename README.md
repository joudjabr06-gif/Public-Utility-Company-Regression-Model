# Public-Utility-Company-Regression-Model
# this allows you to edit the README just like a text in colab 
# use this like a landing page for your proect
# Apple Quarterly Revenue Forecasting

Time series regression forecasting Apple's quarterly revenue using OLS with a time trend and a seasonal dummy for Q1 releases. Built for AFM 244 (Week 11).

## Requirements

```
pandas
numpy
statsmodels
matplotlib
```

Install with `pip install -r requirements.txt` or `pip install pandas numpy statsmodels matplotlib`.

## Usage

Open `AFM244_S26_Week11_Thursday.ipynb` in Jupyter or Colab and run all cells top to bottom. Requires `qSales_2024.csv` in the same directory.

## Data

- Source file: `qSales_2024.csv`
- Filtered to Apple only (`tic == 'AAPL'`), 89 quarterly observations from 2001Q1 to 2023Q2
- `datadate` converted to datetime for proper time series handling

## Workflow

1. **Visualize first** — plot revenue over time to check for trend/seasonality before modeling
2. **Build time index** — add a `time` column (1, 2, 3, ...) as the independent variable
3. **Split data** — first 75% training, last 25% testing (chronological split, not random, since this is time series)
4. **Model 1: Trend only**
   - `apple revenue = -13,536 + 1,077 * time`
   - Simple linear trend, no seasonality
5. **Model 2: Trend + seasonal dummy**
   - Added `release_dummy_variable` (1 if `fqtr == 1`, else 0) to capture Q1 seasonality
   - Added `release_dummy_interaction` (`time * release_dummy_variable`) to let the trend slope differ in Q1
   - `apple revenue = -11,044 + 933 * time + (-10,422) * release_dummy_variable + 578 * release_dummy_interaction`
6. **Predictions** — `model1.get_prediction(x_test).summary_frame(alpha=0.2)` gives 80% confidence intervals (both mean CI and observation CI)

## Key takeaways

- Model 2 fits noticeably better — Q1 predictions jump correctly (e.g. row 71, 79, 83, 87 all show the seasonal spike) instead of following a flat trend line like Model 1 does
- `obs_ci_lower`/`obs_ci_upper` are the relevant range for individual forecasts, not `mean_se`
- Watch for `SettingWithCopyWarning` when creating new columns on a filtered DataFrame — doesn't break the code but should be cleaned up with `.copy()` if reusing this pattern

## Repo structure

```
.
├── AFM244_S26_Week11_Thursday.ipynb   # main notebook
├── qSales_2024.csv                    # input data
├── requirements.txt
└── README.md
```
