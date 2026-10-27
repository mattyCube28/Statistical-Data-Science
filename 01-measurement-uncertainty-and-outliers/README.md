# Module 01: Measurement Uncertainty, Tolerance Design & Censored Data Estimation

**Notebook:** [`measurement_uncertainty_and_outliers.ipynb`](./measurement_uncertainty_and_outliers.ipynb)

## Overview

This module investigates how raw sensor noise, finite precision, anomalous readings, and hardware range saturation propagate into derived engineering metrics — and how to quantify or correct them rigorously.

## Case Studies

1. **Nonlinear Error Propagation & Monte Carlo Uncertainty**
   - Analytical partial derivatives vs. `sympy.diff` verification for $f(x, y) = \sin(x^2 + 1) + \ln(x^2 y) + x$.
   - Worst-case linear bound ($\Delta f = 0.03298$, $\delta f = 1.06\ \%$) compared against a $101 \times 101$ grid search (`0.03352`) and a 100,000-sample Monte Carlo distribution.
2. **Inverse Tolerance Allocation & Instrument Cost Optimization**
   - Equal-influence tolerance allocation for a half-cylinder volume $V = \frac{1}{2}\pi R^2 L$ with target accuracy $\Delta V = 0.2\text{ m}^3$.
   - Required precision of $\pi$ (2 decimal places sufficient) and minimum-cost sensor selection (`700` credits via equal-influence vs. combinatorial search across all 25 instrument pairs).
3. **Statistical Outlier Detection (Grubbs' Test)**
   - Detection of an anomalous voltage reading (`56.8 V`) in repeated measurements ($T = 2.729 > T_{\text{crit}} = 2.343$ at $\alpha = 0.05$).
   - 100,000-trial parametric bootstrap reproducing critical values under `ddof=1` vs. `ddof=0`.
4. **Doubly Censored Sensor Parameter Recovery**
   - Iterative truncated-normal estimation for a sensor clipped to `[99, 129] cm`, validated against an uncensored reference sensor and a 500-trial Monte Carlo bias benchmark.
