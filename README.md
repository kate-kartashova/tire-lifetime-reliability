# Reliability Data Analysis: Tire Lifetime Prediction

Automotive tire lifetime prediction using regression and reliability engineering methods.  
The dataset contains 20 observations with time-to-failure (`time`, days), operating temperature (°C), vehicle weight (kg), and a group label (A/B).

## Repository structure

```
├── data/
│   └── data_regression_analysis.csv
├── 01_eda.ipynb               ← Data inspection & exploratory analysis
├── 02_regression.ipynb        ← Regression modelling & statistical validation
├── 03_reliability.ipynb       ← Weibull distribution & AFT model
└── README.md
```

## Analysis overview

**Part 1 — EDA** (`01_eda.ipynb`)  
Summary statistics, distribution plots, correlation analysis, and comparison of groups A and B. Key finding: `temperature` drives tire lifetime with a strong exponential-decay relationship (Pearson r = −0.94).

**Part 2 — Regression** (`02_regression.ipynb`)  
Baseline linear regression → log-linear regression → stratified interaction model. Statistical validation via OLS significance table (F-test, t-tests), Shapiro-Wilk residual diagnostics, and Leave-One-Out cross-validation. Key finding: `log(time) ~ temperature` explains 96.5% of variance (F = 491, p < 0.0001); `weight` is not a significant predictor (p = 0.95).

**Part 3 — Reliability** (`03_reliability.ipynb`)  
Weibull distribution fit (k ≈ 1.4, wear-out failure mode confirmed), survival curves stratified by temperature group, and Weibull Accelerated Failure Time (AFT) model. Key finding: the log-linear regression from Part 2 is mathematically equivalent to a Weibull AFT model — the OLS coefficient β₁ = −0.027 matches the AFT MLE estimate β₁ = −0.026.

## Main results

| Temperature | Predicted median lifetime | P10 | P90 |
|---|---|---|---|
| 20 °C | 993 days | 810 days | 1132 days |
| 40 °C | 587 days | 478 days | 668 days |
| 60 °C | 346 days | 282 days | 394 days |
| 80 °C | 204 days | 167 days | 233 days |

Each additional 1 °C of operating temperature reduces expected tire lifetime by approximately **2.7%**.

## Stack

Python 3 · pandas · numpy · matplotlib · seaborn · scikit-learn · scipy
