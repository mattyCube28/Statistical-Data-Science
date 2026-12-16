# Applied Statistical Data Science

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Scientific_Computing-013243?logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-Statistical_Modeling-8CAAE6?logo=scipy&logoColor=white)
![SymPy](https://img.shields.io/badge/SymPy-Symbolic_Math-3B5526?logo=sympy&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

A hands-on collection of end-to-end **applied statistical modeling, signal processing, and quantitative data science** workflows implemented from first principles in Python (`numpy`, `scipy`, `sympy`, `matplotlib`) and cross-verified against standard scientific libraries and Monte Carlo simulations.

Every module pairs **analytical derivations** (exact formulas implemented manually) with **computational verification** (library cross-checks, grid search, permutation tests, and Monte Carlo stress tests) and **actionable engineering recommendations**.

---

## Repository Structure

```text
statistical-data-science/
├── README.md
├── requirements.txt
├── LICENSE
├── .gitignore
├── 01-measurement-uncertainty-and-outliers/
│   ├── README.md
│   └── measurement_uncertainty_and_outliers.ipynb
├── 02-hypothesis-testing-and-correlation/
│   ├── README.md
│   └── hypothesis_testing_and_correlation.ipynb
└── 03-time-series-and-regression-modeling/
    ├── README.md
    └── time_series_and_regression_modeling.ipynb
```

---

## Modules Overview

| # | Module | Core Methods & Techniques | Status |
| :---: | :--- | :--- | :---: |
| **01** | [Measurement Uncertainty & Outliers](./01-measurement-uncertainty-and-outliers/) | Nonlinear error propagation (`sympy`), inverse tolerance allocation, combinatorial cost optimization, Grubbs' outlier test, doubly censored normal parameter recovery (iterative MLE), Monte Carlo bias analysis | ✅ Complete |
| **02** | [Hypothesis Testing & Correlation](./02-hypothesis-testing-and-correlation/) | Neyman–Pearson threshold optimization (Type I / II errors), multi-sample averaging, Pearson's $\chi^2$ goodness-of-fit, Pearson & multiple correlation ($R^2$), permutation testing, Spearman's $\rho$ & Kendall's $\tau$ rank agreement | ✅ Complete |
| **03** | [Time Series & Regression Modeling](./03-time-series-and-regression-modeling/) | Split-half $t$-test & Foster–Stewart record test, centered moving averages & exponential smoothing, Fourier spectral attenuation, OLS polynomial calibration & Fisher $F$-test model selection, linear/exponential forecasting with confidence bands | ✅ Complete |
| **04** | *Upcoming Module 4* | Planned expansion | 🔜 Planned |
| **05** | *Upcoming Module 5* | Planned expansion | 🔜 Planned |

---

## Selected Highlights & Quantitative Findings

- **Censored Sensor Recovery (Module 01):** Ignoring range-clipping on a `[99, 129] cm` water-level sensor underestimates the true standard deviation by **38 %** (`8.85` vs. `14.19 cm`). Iterative truncated-normal estimation recovers `μ = 111.05 cm`, `σ = 12.88 cm`, closely matching the uncensored reference sensor (`110.71 ± 14.19 cm`).
- **Alarm Threshold Optimization (Module 02):** Lowering a pump-current alarm threshold from `23.2 A` to `22.29 A` reduces missed-fault risk from **11.39 %** to **7.04 %** at a 5 % false-alarm budget; averaging just **3 consecutive readings** drives both error rates below **0.35 %**.
- **Nonlinear Pump Calibration & Model-Selection Pitfall (Module 03):** Sequential Fisher $F$-testing selects a cubic polynomial (`deg = 3`, `S = 1.29 %`, **97.2 %** of observations inside $\pm 2S$). An extended diagnostic demonstrates how greedy $F$-stopping fails on symmetric W-shaped data (`deg = 1` instead of `4`) and validates a last-significant-step rule that handles both cases cleanly.
- **Forecasting Uncertainty vs. Model Risk (Module 03):** While the 95 % linear confidence band predicts threshold crossing on day **58.8 ± 2 days** (`[56.98, 60.67]`), an exponential fit with comparable in-sample error (`S = 0.97 %` vs. `0.85 %`) extrapolates to day **76.9** — highlighting that structural model choice dominates statistical noise over long horizons.

---

## Quick Start

### 1. Clone the repository
```bash
git clone https://github.com/mattyCube28/Statistical-Data-Science.git
cd Statistical-Data-Science
```

### 2. Create a virtual environment and install dependencies
```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS / Linux:
source .venv/bin/activate

pip install -r requirements.txt
```

### 3. Launch Jupyter
```bash
jupyter lab
```
All notebooks are committed with pre-rendered outputs and embedded plots so they can also be inspected directly on GitHub without running code locally.

---

## Tech Stack

- **Python 3.10+** — core language
- **NumPy** — vectorized numerical arrays, linear algebra (`linalg.solve`), polynomial fitting (`polyfit`/`polyval`), random simulations
- **SciPy (`scipy.stats`)** — probability distributions, hypothesis tests, rank statistics, quantiles
- **SymPy** — symbolic differentiation and formula verification
- **Matplotlib** — publication-style statistical visualizations and diagnostic plots

---

## License

This project is released under the [MIT License](./LICENSE).
