# DemandIndex: Market-Neutral Consumer Demand Index Using Residual Variance Weighting

## Overview

Traditional consumption indices such as the NIFTY India Consumption Index and the S&P Global Luxury Index are primarily market-cap weighted. As a result, their movements often reflect changes in investor sentiment, market liquidity, and macroeconomic conditions rather than underlying consumer demand.

This project introduces **DemandIndex**, a quantitative framework designed to isolate demand-driven signals from equity market data by removing broad market effects and emphasizing firm-specific behavior.

The methodology uses rolling factor regressions and residual variance weighting to construct a market-neutral demand index that tracks changes in consumer demand across multiple sectors of the Indian economy.

---

## Motivation

Existing consumption indices face several challenges:

* Market-cap bias favors large companies and may not accurately represent shifts in consumer demand.
* Index performance is often influenced by interest rates, liquidity conditions, and overall market sentiment.
* High correlation with benchmark indices makes it difficult to separate genuine demand trends from systematic market risk.
* Traditional approaches lack a mechanism for isolating company-specific demand signals.

This project aims to address these limitations through a factor-model based approach.

---

## Methodology

### 1. Data Collection

Historical price data for selected Indian consumer-facing companies is collected using Yahoo Finance.

The universe includes companies from sectors such as:

* Luxury and discretionary consumption
* FMCG
* Electronics
* Fashion
* Hospitality
* Travel
* Automobiles
* Real Estate

The NIFTY 50 index is used as the market benchmark.

---

### 2. Market Factor Regression

For each stock, a rolling linear regression is estimated against the market index:

Rᵢₜ = αᵢ + βᵢRₘₜ + εᵢₜ

where:

* Rᵢₜ is the stock return
* Rₘₜ is the market return
* εᵢₜ represents the residual return

The residual captures the portion of returns not explained by market movements.

---

### 3. Rolling Residual Variance Estimation

A 90-day rolling window is used to estimate residual variance:

σ²ₑ,ᵢ = Var(εᵢ)

Residual variance is interpreted as a measure of market-independent activity.

Companies exhibiting larger residual variance are assumed to be more sensitive to firm-specific demand shocks rather than broad market factors.

---

### 4. Dynamic Portfolio Weighting

Each stock receives a dynamic weight proportional to its residual variance:

wᵢ(t) = σ²ₑ,ᵢ / Σσ²ₑ

This weighting scheme allocates greater importance to firms exhibiting stronger idiosyncratic demand behavior.

---

### 5. Index Construction

The daily index return is calculated as:

R_Index,t = Σ wᵢ(t)Rᵢ,t

Cumulative returns are then compounded to create the final demand index.

---

## Results

The framework was used to construct:

### Indian Luxury Demand Index (ILDI)

Tracks demand-driven behavior among premium and discretionary consumption companies.

### Rural Demand Index (RDI)

Tracks demand patterns within rural-facing sectors including agriculture, FMCG, fertilizers, mobility, and rural finance.

Comparisons were performed against:

* NIFTY 50
* NIFTY Consumption Index

Additional analysis includes:

* Rolling correlation analysis
* Lead-lag relationship testing
* Sector-level decomposition
* Benchmark performance comparison

---

## Key Findings

* The index captures demand-oriented movements that are partially independent of broad market trends.
* Dynamic residual-variance weighting adapts to changing consumer behavior over time.
* Sector decomposition provides granular visibility into demand drivers.
* The framework offers an alternative perspective to traditional market-cap weighted consumption indices.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-Learn
* Matplotlib
* yFinance
* Statistical Factor Models
* Time-Series Analysis

---

## Repository Structure

```text
DemandIndex-Factor-Model/
│
├── Demand_Index.ipynb
├── README.md
├── docs/
│   └── DemandIndex.pdf
│
├── results/
│   ├── ILDI_vs_NIFTY.png
│   ├── Rolling_Correlation.png
│   └── Lead_Lag_Analysis.png
│
└── requirements.txt
```

---

## Future Improvements

* Multi-factor risk models beyond market beta
* Nonlinear factor estimation
* Alternative weighting methodologies
* Robustness testing across different market regimes
* Real-time index updating and dashboard visualization

---

## Disclaimer

This project is intended for educational and research purposes only and should not be interpreted as investment advice or a production-ready trading strategy.

