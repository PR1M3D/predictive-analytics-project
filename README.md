# Predictive Analytics Project

Forecasting oil and natural gas prices: a replication and extension of published research on monthly energy price forecasting.

This repository contains two notebooks. The first replicates the original study's point forecasts; the second extends them with quantile (tail-risk) forecasts.

## Notebooks

### `Initial replication.ipynb`

Initial replication of the original paper:

- Models: VAR, Bayesian VAR with a Minnesota prior, futures prices, and forecast combination schemes
- Benchmark: random walk
- Evaluation: Diebold–Mariano tests and MSPE-ratio figures
- Markets: WTI crude oil, Brent crude oil and Henry Hub natural gas

### `Extensive replication.ipynb`

Extensive replication with a Quantile Regression Averaging (QRA) extension:

- Combines the point forecasts above with quantile regression to produce tail-risk forecasts
- Evaluates quantile accuracy with pinball loss and coverage tests
- Finds the quantile extension helps most at short horizons, especially for natural gas downside risk, while simpler methods are safer beyond about six months

## Data

All data files are in the `data/` folder:

| File | Contents |
| --- | --- |
| `data/Data Updated.csv` | Monthly oil and natural gas price data |
| `data/WTI Futures Monthly.csv` | WTI futures prices |
| `data/Brent Futures Monthly.csv` | Brent futures prices |
| `data/Henry Hub Futures Monthly.csv` | Henry Hub futures prices |

## Requirements

- Python 3
- `numpy`
- `pandas`
- `scipy`
- `matplotlib`
- `openpyxl`

## Running

Open either notebook and run it top to bottom. The notebooks were developed in Google Colab and also run locally with the packages above installed.

## Author

Stylianos Nicolaou — Wrocław University of Science and Technology, Predictive Analytics course project.
