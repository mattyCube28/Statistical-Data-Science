# Module 02: Hypothesis Testing, Distribution Fit & Correlation Analysis

**Notebook:** [`hypothesis_testing_and_correlation.ipynb`](./hypothesis_testing_and_correlation.ipynb)

## Overview

This module focuses on separating real statistical structure from random fluctuations across four core workflows: binary anomaly detection, normality testing, multivariate linear correlation, and robust rank-order agreement.

## Case Studies

1. **Alarm Threshold Optimization (Type I vs. Type II Errors)**
   - Analytical error rates for pump-current monitoring under normal $N(16.7, 3.4)$ and fault $N(27.3, 3.4)$ regimes, verified via 200,000-sample Monte Carlo simulation.
   - Threshold recalibration (`23.2 A` → `22.29 A` at $\alpha = 5\ \%$) and multi-sample averaging showing that $n = 3$ consecutive readings push both $\alpha$ and $\gamma$ below `0.35 %`.
2. **Normality Assessment (Pearson's $\chi^2$ Goodness-of-Fit)**
   - Histogram binning, tail-merging ($\ge 5$ per bin), manual $\chi^2$ calculation (`18.71 > 7.815`), and `scipy.stats.chisquare` integration (`11.18`, $p = 0.0108$) confirming right-skewed non-normality.
   - 20,000-trial Monte Carlo analysis quantifying boundary-clipping distortion on empirical $\chi^2$ quantiles.
3. **Bivariate & Multiple Linear Correlation**
   - Pearson correlation between air humidity and greenhouse illuminance ($r = -0.5337$, $T = -2.823$, $p = 0.0105$), cross-checked with a 20,000-trial permutation test ($p = 0.0100$).
   - Multiple correlation adding air temperature raises explained variance $R^2$ from **28.5 %** to **49.9 %** ($r_{y|xz} = 0.7061$), with confounding analysis.
4. **Non-Parametric Rank Agreement (Spearman's $\rho$ & Kendall's $\tau$)**
   - Inter-inspector consistency across 12 water-quality samples ($\rho = 0.9720$, $\tau = 0.9091$, only 3 inversions out of 66 pairs).
   - Outlier robustness stress test demonstrating nearly 4× lower sensitivity of Spearman's $\rho$ compared to Pearson's $r$.
