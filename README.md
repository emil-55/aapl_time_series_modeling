# AAPL time-series modeling (price + direction)

This project tries to predict next-day AAPL close price using regression and next-day direction using classification from the previous 10 days of OHLCV data using scikit-learn pipelines and leakage-aware splitting.

> Note: The notebook is written in Croatian. This README provides an English summary.

## How to run
```bash
pip install -r requirements.txt
jupyter notebook aapl_time_series_modeling.ipynb

