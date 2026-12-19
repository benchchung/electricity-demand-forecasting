## Electricity Demand Forecasting

Final project for CSC 4880 Artificial Intelligence, by Benjamin Chung.

This project compares next-day hourly electricity demand forecasts for two grid regions: the California Independent System Operator (CAISO) and the Electric Reliability Council of Texas (ERCOT).

## Models

- Weekly baseline (seasonal naive): copies demand from 168 hours earlier.
- Linear regression.
- XGBoost.
- Multilayer perceptron (MLP).
- The operators' published forecasts, used as benchmarks.

The learned models take demand from 48 and 168 hours earlier, plus local hour, weekday, and month. A separate set of experiments adds observed temperature as an optimistic reference.

## Data

Demand and operator forecasts come from the U.S. Energy Information Administration's Form EIA-930.

Download the workbooks here:

- [CAISO workbook](https://www.eia.gov/electricity/gridmonitor/knownissues/xls/CISO.xlsx)
- [ERCOT workbook](https://www.eia.gov/electricity/gridmonitor/knownissues/xls/ERCO.xlsx)

Save them as:

```text
data/raw/CISO.xlsx
data/raw/ERCO.xlsx
```

The notebooks read the `Published Hourly Data` sheet. The final evaluation needs data from 2019 through 2025.

I downloaded the workbooks on November 16, 2026. EIA can revise historical values, so a later download may give different results.

Weather comes from the [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api), using ERA5 temperature data. The weather cells download and cache responses as needed, so they require an internet connection.

## Installation

I developed this project on Windows with Python 3.14.

Create and activate a virtual environment in PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Install the dependencies:

```powershell
python -m pip install -r requirements.txt
```

Start Jupyter:

```powershell
python -m jupyter notebook
```

You can also open the notebooks in PyCharm and select the project's virtual environment as the notebook interpreter.

## Running the Project

Run each notebook from top to bottom, in this order:

1. `data_audit.ipynb`: checks for missing data, suspicious readings, timestamp continuity, and daylight saving behavior, and plots demand patterns.
2. `week2_baselines.ipynb`: evaluates the weekly baseline, linear regression, and the operator forecasts.
3. `week3_models.ipynb`: evaluates XGBoost and the MLP, runs the weather experiments, and calculates permutation importance.
4. `week4_final.ipynb`: fits the selected final models, evaluates the reserved test period, builds prediction bands, examines heat waves, and shows the dashboard.

Keep the notebooks in the repository root so the relative data paths work.

Model fitting and weather downloads can take several minutes. Each notebook creates files that later notebooks use.

## Evaluation Design

- Initial training: 2019 through 2022.
- Validation: 2023, with the training window expanding each month.
- Final test: January 2024 through December 2025.

Each forecast is issued at 12:00 UTC and covers the following UTC date. I assume a demand reading becomes available 12 hours after its timestamp.

The selected final models are XGBoost for CAISO and the MLP for ERCOT. Their weights stay frozen during testing, while the lagged demand inputs update as new readings arrive.

In every comparison, all methods are scored on the same valid hours using mean absolute error (MAE) and mean absolute percentage error (MAPE).

## Final Test Results

| Region | Forecast | MAE (MWh) | MAPE (%) |
|---|---|---:|---:|
| CAISO | Weekly baseline | 1,721.25 | 6.40 |
| CAISO | XGBoost without weather | 1,112.80 | 4.21 |
| CAISO | Operator forecast | 1,919.90 | 7.55 |
| ERCOT | Weekly baseline | 4,612.66 | 8.50 |
| ERCOT | MLP without weather | 3,313.96 | 6.06 |
| ERCOT | Operator forecast | 1,250.28 | 2.30 |

CAISO scores use 17,209 shared valid hours. ERCOT scores use 17,400.

XGBoost was the best CAISO forecast overall, but during identified heat waves its MAPE rose to 7.02%, while the operator's was 5.64%. Its nominal 90% prediction band covered only 64.37% of readings during those events.

In ERCOT, the operator forecast stayed far more accurate than the selected MLP. Across the full test period, the prediction bands covered 91.22% of readings in CAISO and 84.68% in ERCOT.

## Interactive Dashboard

Open `week4_final.ipynb` and run the dashboard cell once the final results exist.

The dashboard lets you pick a region and a time period. It shows actual demand, the model and operator forecasts, the prediction bands, and the evaluation metrics.

The controls need a running notebook kernel. GitHub's static preview shows the saved outputs but cannot run the controls.

## Saved Results

The notebooks generate these files:

- `splits.json`: the chronological split configuration.
- `week2_results.csv`: scores for the baseline and linear regression.
- `week3_results.csv`: scores for the nonlinear models and weather experiments.
- `week4_plan.json`: the final model selections and evaluation settings.
- `week4_heat_thresholds.json`: the frozen regional heat wave thresholds.
- `week4_predictions.csv`: hourly test predictions and evaluation flags.
- `week4_results.csv`: final test scores overall, by year, and by month.
- `week4_interval_coverage.csv`: prediction band coverage.
- `week4_heatwave_results.csv`: heat wave and other-hour comparisons.

The final report covers the experiments and findings. A separate model card summarizes intended use, performance, and limitations.

## Limitations

- EIA's historical values can contain revisions and reporting errors.
- I kept the suspicious positive demand readings in the data.
- The reporting delay is an assumption, and the operators may use different information and issue times.
- Every experiment used fixed model settings and a single random seed.
- The observed weather experiments use information that does not exist at forecast issue time, so they stayed out of final model selection.
- Each weather proxy averages four locations per region, which covers a small part of each region.
- Prediction band coverage varies, and it drops during difficult conditions.
- These models are educational prototypes. Operational use would need more validation and a reliability review.

## AI Assistance

ChatGPT helped with Python code, debugging, and explanations.