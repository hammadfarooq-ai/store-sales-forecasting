# Store Sales Forecasting

Time series forecasting for store sales (Corporación Favorita) using a **hybrid LightGBM + XGBoost ensemble** with multi-lag and multi-window features.

## Overview

- **Pipeline:** Global tree-based ensemble · Multi-lag (7 / 63 / 365 / 730 days) · Multi-window (full + 2015) · 528 total fits  
- **Metric:** RMSLE (Root Mean Squared Log Error)  
- **Architecture:** Input → Preprocessing → Feature engineering → Darts time series → Ensemble → Blended submission  

## Data

Place competition data in the `data/` folder:

You can download all files from the [Kaggle competition data page](https://www.kaggle.com/competitions/store-sales-time-series-forecasting/data) (Kaggle account required).

| File | Description |
|------|-------------|
| `train.csv` | Historical sales (id, date, store_nbr, family, sales, onpromotion) |
| `test.csv` | Dates/stores to forecast |
| `transactions.csv` | Store transactions |
| `holidays_events.csv` | Holidays and events |
| `oil.csv` | Oil price |
| `stores.csv` | Store metadata |
| `sample_submission.csv` | Submission format |

## Setup

1. Clone or download this repo.
2. Create a virtual environment (recommended):

   ```bash
   python -m venv .venv
   .venv\Scripts\activate   # Windows
   # source .venv/bin/activate   # Linux/macOS
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Add the competition data files into `data/`.

## Usage

1. Open the notebook:

   ```bash
   jupyter notebook t127-hybrid-lightgbm-xgboost-ensemble.ipynb
   ```

2. Run all cells. The notebook will:
   - Load and preprocess the data
   - Build lag and time-series features
   - Train the LightGBM + XGBoost ensemble
   - Produce `submission_tier127.csv`

## Requirements

- Python 3.10+ (notebook was developed on 3.12)
- See `requirements.txt` for package versions.

## Output

- **Submission file:** `submission_tier127.csv` (ready for upload to the competition).

## License

For competition use, follow the [Kaggle Store Sales - Time Series Forecasting](https://www.kaggle.com/competitions/store-sales-time-series-forecasting) rules and data terms.
