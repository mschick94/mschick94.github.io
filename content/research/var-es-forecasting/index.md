---
title: "Forecasting 10-Day-Ahead Portfolio Value-at-Risk and Expected Shortfall: Univariate, Multivariate, and Copula Approaches"
date: 2026-09-14
description: "Work in Progress"
author: ["Manuel Schick", "Anne Opschoor"]
tags: ["Value-at-Risk", "Expected Shortfall", "Volatility Models", "Tail Risk", "Basel Regulation", "Work in Progress"]
---

**Work in Progress**

---

<!--more-->

We investigate the joint impact of portfolio aggregation, inclusion of high-frequency data and skewness on the quality of 10-day ahead Expected Shortfall (ES) and Value-at-Risk (VaR) of a portfolio of 50 stocks. The ES and VaR forecasts are constructed using daily returns and realized (co)variance from 2003 until 2023, turned into a single portfolio. We model the multivariate distribution directly or use a copula specification. In addition, we allow for different distributions of innovations, including parametric distributions that explicitly account for skewness. Using proper scoring rules and backtests, we find that ES and VaR forecasts based on a $t$-copula with constant correlations can statistically not be beaten by any competitor. This implies that including high-frequency, as well using (parametric) skewed distributions does statistically not produce better risk forecasts. Our results are robust to portfolio size, estimation window and portfolio weights.

**[Download Draft (PDF) →](/papers/VaR_ES_PF.pdf)**

---

**[Code on GitHub →](https://github.com/mschick94/cumulative-value-at-risk-expected-shortfall)**