# Volatility Clustering Analysis

A quantitative research project that investigates **volatility clustering** in the Nifty 50 index using historical market data. The analysis demonstrates one of the most well-documented stylized facts of financial markets through return analysis, rolling volatility, autocorrelation, and distributional characteristics.

---

## Overview

Financial markets exhibit periods of persistently high and low volatility rather than constant variance over time. This phenomenon, known as **volatility clustering**, is explored using daily Nifty 50 data from September 2007 to the present.

The project provides both visual and statistical evidence supporting the presence of volatility clustering in equity markets.

---

## Methodology

The analysis includes:

- Daily logarithmic return calculation
- Squared and absolute return series
- 21-day and 63-day annualized rolling volatility
- Autocorrelation analysis of squared and absolute returns
- Lag relationship analysis
- Return distribution analysis
- Volatility regime visualization during major market events

---

## Features

- Historical Nifty 50 data collection using Yahoo Finance
- Log return computation
- Rolling volatility estimation
- Autocorrelation function (ACF) analysis
- Volatility clustering visualization
- Return distribution and fat-tail analysis
- Export of processed datasets and summary statistics

---

## Charts

![Rolling 21-day and 63-day volatility](figures/2_rolling_volatility.png)

![Autocorrelation of absolute returns](figures/5_acf_absolute_returns.png)

All eight charts from the notebook are in `figures/`.

---

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels
- yFinance

---

## Repository Structure

```
volatility-clustering-analysis/
|-- volatility_clustering_analysis.ipynb
|-- figures/                   charts from the notebook
|-- requirements.txt
|-- LICENSE
+-- README.md
```

---

## How to Run

1. Install the packages: `pip install -r requirements.txt`.
2. Open the notebook and run all cells. Prices are downloaded from Yahoo Finance, so no other files are needed.

The charts here use data up to 29 December 2026. The notebook always downloads the latest prices, so new results will differ slightly.

---

## Applications

This project can be used for:

- Quantitative finance research
- Volatility modelling
- Risk management
- Financial time series analysis
- Educational demonstrations of market stylized facts

---

## Disclaimer

This project is intended for educational and research purposes only and should not be considered investment advice.

---

**Author:** Navon Isaac Shapurkar
