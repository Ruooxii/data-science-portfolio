---
title: Yang Ruoxi — Data Science Portfolio
---


# Yang Ruoxi — Data Science Portfolio

## About me

I am Yang Ruoxi (student ID MC564835), a Master's student in Information Systems at the University of Macau. I am learning how to turn public official data into clear, reproducible analysis — from defining a research question and auditing data sources, to building models and communicating findings honestly, including their limitations.

## Technical skills

- **Languages & tools:** Python, Jupyter Notebook, Git and GitHub, GitHub Pages
- **Data:** pandas, NumPy, data cleaning, coverage audits, release-calendar reconstruction, exploratory data analysis
- **Visualization:** Matplotlib, Plotly, Bokeh, interactive and map-based charts
- **Modelling:** scikit-learn, statsmodels, time-series features, expanding-window backtesting, SHAP interpretation
- **Practice:** reproducible analysis, unit testing, responsible data sharing

---

## Featured project — Macau Housing Analytics & Forecasting

### Project title

**Macau Housing Analytics & Forecasting** — a group Semester Project for CISC7204 (Class M, Team 03), completed in 2026.

### Research question

*How has Macau's overall residential property price index (RPPI) changed, how do the official price indicators differ, and can a model beat a "latest published index" baseline when forecasting out of sample?*

The target is the DSEC overall RPPI (2011 = 100), a monthly rolling three-month index. DSF declared prices per square metre are used as an independent descriptive indicator. Quarterly GDP is used only when already published at the forecast origin.

### Approach

I handled the data foundation of the project (Person 1, Data Collection & Preparation): documenting official public sources, auditing snapshots with exact URLs and hashes, reconstructing the release calendar to avoid data leakage, cleaning source tables, and leading exploratory analysis and figure interpretation. The team then compared Naive, SARIMAX, Ridge, Random Forest and XGBoost models with expanding-window backtesting across 1, 3, 6 and 12 steps.

### Visualization

![Macau overall RPPI trend with component context](images/rppi_overview.png)

*Figure 1 — Overall RPPI trend and component context (DSEC, 2011 = 100).*

![Expanding-window backtest comparison](images/model_backtest.png)

*Figure 2 — Candidate models compared against the Naive baseline in expanding-window backtesting.*

More figures, the codebook and the full analysis are in the [project repository](https://github.com/Ruooxii/data-science-project).

### Findings

> **At a glance:** over 20 held-out forecast origins, the 3-step XGBoost A model reduced mean absolute error to **3.18 index points** from **3.55** for the Naive baseline — both measured in RPPI index points (2011 = 100).

- The pre-selected 3-step **XGBoost A** model reached a mean absolute error of about **3.18 index points** over 20 held-out origins, versus **3.55** for the Naive latest-index baseline.
- DSEC RPPI and DSF declared average price are **not interchangeable** — they differ in construction and are described separately.
- Longer horizons are harder: the 12-step conditional model has only 11 held-out origins and its weaker results are retained rather than hidden.

**Caveat:** four RPPI release dates are proxied by labelled directory dates, so the backtest should be read with that limitation in mind (details below).

### Limitation

Four RPPI release dates are proxied by labelled directory dates (with a 14-day sensitivity check), some historical first-release vintages cannot be fully reconstructed, and DSF prices and interest rates are not used in the current forecast. Correlation and SHAP results describe model behaviour, not causation. The raw official snapshots are not redistributed because their redistribution terms were not fully verified; exact download URLs and hashes are provided instead.

### Project status

**Completed** — data frozen as of 2026-11-07, RPPI shown through 2026-09. Not updated in real time.

### Repository

[github.com/Ruooxii/data-science-project](https://github.com/Ruooxii/data-science-project) — includes the README, requirements file, two executed notebooks, source code, processed tables, figures, results and tests.

---

## Contact

- GitHub: [Ruooxii](https://github.com/Ruooxii)
- Email: mc56483@um.edu.mo
