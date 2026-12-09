# Module 03: Time-Series Analysis, Nonlinear Calibration & Forecasting

**Notebook:** [`time_series_and_regression_modeling.ipynb`](./time_series_and_regression_modeling.ipynb)

## Overview

This module develops a full time-series and regression pipeline: proving trend existence, filtering periodic seasonality and noise, selecting parsimonious nonlinear calibration models, and forecasting future threshold crossings with quantified uncertainty.

## Case Studies

1. **Time-Series Trend Detection (Split-Half $t$-Test & Foster–Stewart Records)**
   - Variance homogeneity check ($F = 1.642 < 2.818$), Student's $t$-test ($t = 4.879$, $p = 7.06 \times 10^{-5}$), and Foster–Stewart record test ($d = -7$, $t_d = -2.971$) confirming a statistically significant decline in daily energy consumption.
   - 20,000-trial permutation test validating $\sigma_2$, tie effects, and discrete critical thresholds.
2. **Signal Smoothing & Seasonality Filtering**
   - Centered moving averages ($m = 3, 7$) cross-checked via prefix sums and `np.convolve` (`ma7 = 74.99 %` on day 16), compared against exponential smoothing ($\alpha = 0.1$, 9-day lag causing a `+7.00 %` overestimate on day 29).
   - Fourier spectral attenuation across window widths $m = 2 \dots 14$ confirming complete weekly-cycle cancellation at $m = 7$ and $m = 14$.
3. **Nonlinear Pump Calibration & Fisher Model Selection**
   - Manual OLS line (`k1 = 3.7372`), normal-equation parabola (`linalg.solve`), residual standard deviations $S_1 \dots S_5$, and sequential Fisher $F$-tests selecting a cubic model (`deg = 3`, $S = 1.29\ \%$, `35/36` points inside $\pm 2S$).
   - Diagnostic analysis of the W-shaped greedy-stopping pitfall and validation of an improved last-significant-step selection rule.
4. **Forecasting, Confidence Bands & Model Risk**
   - Linear trend forecast reaching the `35 %` operational limit on day **58.75** with 95 % confidence interval `[56.98, 60.67]` ($\Delta_f = \pm 1.72\ \%$).
   - Comparison against an exponential decay model ($S_{\text{exp}} = 0.97\ \%$ vs. $S_0 = 0.85\ \%$, predicting day **76.85**) and sample-size horizon sensitivity (truncating from 29 to 19 days widens the forecast interval by **2.25×**).
