# Macro Asset Forecasting with SARIMAX

A finance-focused research project analyzing monthly S&P 500 index and gold-futures price series with SARIMAX forecasting and uncertainty intervals. This is a research demonstration, **not** a live trading system or investment recommendation.

## Existing work

- [S&P 500 analysis notebook](macro-asset-forecasting-sarimax/S%26P500%20prediction.ipynb)
- [Gold analysis notebook](macro-asset-forecasting-sarimax/Gold%20price%20prediction.ipynb)
- Data source: Yahoo Finance via `yfinance`; S&P 500 index (`^GSPC`) and gold futures (`GC=F`)
- Forecasting tools: Python, pandas, statsmodels SARIMAX, and matplotlib
- Methods already present: stationarity testing, SARIMAX specification and fitting, historical plots, and forecast confidence intervals

## Existing figures

**S&P 500 forecast**

![S&P 500 2026 forecast](macro-asset-forecasting-sarimax/Figures/sp500_2026_forecast_linkedin.png)

**Gold forecast**

![Gold 2026 forecast](macro-asset-forecasting-sarimax/Figures/gold_forecast_2026.png)

## Reproduce the notebooks

1. Use Python 3.11+ and a virtual environment.
2. Install dependencies: `pip install -r requirements.txt`.
3. Open notebooks in Jupyter and run cells from top to bottom.
4. Internet access is required to download the underlying market data. Results can differ if a data vendor revises historical prices.

## Validation work before this is interview-ready

- [ ] Set an explicit train/validation/test cutoff and guard against look-ahead bias.
- [ ] Compare SARIMAX with a simple last-value or seasonal-naive benchmark.
- [ ] Report out-of-sample MAE and RMSE for both assets.
- [ ] Record forecast interval coverage, residual checks and failure modes.
- [ ] Put reusable loading/model/evaluation functions under `src/`.
- [ ] Add automated smoke tests and a documented reproducible run.
- [ ] Explain whether each model actually uses external regressors; do not present a univariate SARIMA specification as a macro-causal model.

## Interpretation cautions

Forecast confidence intervals reflect modeling assumptions, not guaranteed future price bounds. Commodity futures, index levels and investable ETF returns are not interchangeable. Backtests and forecasts require careful timing, corporate-action adjustments where relevant, and realistic transaction costs.

## Current status

**Research prototype:** the original forecasting notebooks and charts are available; audited out-of-sample performance metrics are not yet documented. See the checklist above for the next validation sprint.
