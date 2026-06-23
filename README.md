# Preserving Cointegration: An Asymmetric GJR-GARCH-CCC Approach to Log-Price Pairs Trading

A multi-stage quantitative pipeline deploying a Univariate Asymmetric GJR-GARCH(1,1) & Constant Conditional Correlation (CCC) Multivariate Integration framework for statistical arbitrage.

## Project Overview
Traditional statistical arbitrage strategies rely on ordinary least squares (OLS) regressions to construct a stationary price spread. However, asset prices routinely experience structural regime shifts and periods of intense volatility clustering, which can cause static leashes to break out-of-sample.

This project implements a multi-stage quantitative framework to overcome this limitation:
1. **Mathematical Optimization:** Deploying an asymmetric univariate GJR-GARCH(1,1) engine to capture conditional variance waves and isolate the "leverage effect" (asymmetric responses to market panic).
2. **Multivariate Linkage:** Utilizing Bollerslev's Constant Conditional Correlation (CCC) framework to synthesize a dynamic, time-varying covariance matrix.
3. **Dimensional Alignment:** Transitioning the strategy from raw dollar prices to natural log-price space, mathematically matching our return-space volatility parameters to the price-space hedging execution.
4. **Empirical Validation:** Running a strict out-of-sample backtest to demonstrate how the dynamic framework mitigates tail risk and captures alpha where traditional static models collapse.

## Repository Layout
* `Stat_Arb.ipynb`: Jupyter notebook containing data transformation equations (scaling returns by 100 for Maximum Likelihood Estimation stability), mathematical frameworks, and analysis.
* `requirements.txt`: Explicit package dependencies needed to execute the modeling engine.

## Getting Started
To install the tracking requirements locally, execute:
```bash
pip install -r requirements.txt