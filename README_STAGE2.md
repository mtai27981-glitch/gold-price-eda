# Gold Price Forecasting & Market Analysis — Stage 2: EDA

## Notebook
`notebooks/02_exploratory_data_analysis.ipynb`

## Run locally
```bash
pip install -r requirements.txt
jupyter notebook
```
Open the notebook and run all cells from the repository root.

## Dataset
The notebook reads `data/processed/gold_xauusd_cleaned.csv`, produced in Stage 1.

## EDA scope
- Dataset validation and descriptive statistics
- Closing-price trend and moving average
- Observation-to-observation return distribution
- Annual price profile
- OHLC correlation and intraperiod range
- Review of flagged OHLC observations
- Export of summary tables and figures

## Important data caveats
- The supplied data ends on 2026-05-10 and is not a live feed.
- The source provider and redistribution license have not yet been verified. Confirm these before making the repository public.
- The source Volume column was excluded because 2,942 of 2,956 values were missing.
- Twelve rows are flagged for OHLC review. They are retained in the cleaned data and excluded only from OHLC-specific analysis.
- Returns are calculated between consecutive available observations, which may not be consecutive calendar days.
