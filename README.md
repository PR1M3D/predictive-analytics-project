# Predictive Analytics Project

Replication notebooks for monthly energy price forecasting (WTI, Brent and Henry Hub), comparing econometric models and forecast combination schemes against a random-walk benchmark.

## Notebooks

- `Initial replication.ipynb` — initial replication: VAR, BVAR (Minnesota prior), futures and combination schemes, with Diebold–Mariano tests and MSPE-ratio figures.
- `Extensive replication.ipynb` — extensive replication, adding a Quantile Regression Averaging (QRA) extension on top of the point forecasts.

## Data

Data files are in the `data/` folder (CSV versions of the original spreadsheets):

- `data/Data Updated.csv`
- `data/WTI Futures Monthly.csv`
- `data/Brent Futures Monthly.csv`
- `data/Henry Hub Futures Monthly.csv`

## Requirements

Python with `numpy`, `pandas`, `scipy`, `matplotlib` and `openpyxl`.

Run either notebook top to bottom.
