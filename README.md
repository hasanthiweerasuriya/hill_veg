# Data-Driven Seasonal Production Optimization & Farm-Gate Income Stabilization (Sri Lanka Hill-Country Vegetable DSS)

**DS3993 Data Science Group Project — General Sir John Kotelawala Defence University (KDU)**  
**Supervisor:** Dr. D.U. Vidanagama  

An end-to-end, ex-ante Decision-Support System (DSS) and Explainable AI (XAI) forecasting pipeline for **Badulla** and **Nuwara Eliya** across **Cabbage, Carrot, Leeks, and Knolkhol** (`Maha` & `Yala` seasons, `2010–2024`).

---

## Key Empirical Findings & Benchmark Results

| Stage | Target / Scope | Selected Architecture | Out-of-Sample Performance (`2022–2024`) |
| :--- | :--- | :--- | :--- |
| **Stage 1: Production** | Badulla (4 crops) | Enhanced Log-Log Ridge (`α=5.0`, Win=8, Adaptive `MinYield`) | **`R² = 85.2%`** (`Log R² = 92.5%`, `MAPE = 16.3%`) |
| **Stage 1: Production** | Nuwara Eliya (4 crops) | Enhanced Log-Log Huber (`α=1.0`, `t-2` lag, `MAD > 4` cleaned) | **`R² = 95.3%`** (`Log R² = 98.1%`, `MAPE = 10.9%`) |
| **Stage 1: Combined** | Both Districts (8 series) | District-Level Log-Log Linear/Huber | **Mean `MT R² = 90.2%`** (`Log R² = 95.3%`) |
| **Stage 2: Price** | 8 District × Crop series | Constant-2021 CPI-Deflated Seasonal Log-Ratio + Crop-Selective XAI | **Mean Nominal `R² = +0.635`** (up to **`0.912`** on *Knolkhol × NE*), `Theil's U2 = 0.394`, `Dir. Acc. = 85.4%` |
| **Stage 3: XAI & DSS** | Interpretability & Risk | TreeSHAP + `80%–120%` Bounded Scenarios + Joint 80% Intervals | **`72.2%`** price memory vs. **`3.0%`** local supply (`β = -0.03`, price-taker economics) |

---

## Repository Structure

```text
hill-country-vegetable-dss/
├── app/                         # Interactive Chart.js + SHAP DSS Web Dashboard
├── data/
│   ├── raw/                     # Original DOA production, rainfall, HARTI farmgate & wholesale files
│   ├── processed/               # Cleaned single-source tables & selected_features.json
│   ├── integrated/              # Monthly/seasonal panels, integration_report.txt & Merged_Data_Backcast.xlsx
│   └── features/                # Engineered feature tables & feature_dictionary.xlsx
├── notebooks/                   # 8 modular, fully commented Jupyter notebooks (in execution order)
│   ├── 01_data_audit_and_initial_cleaning.ipynb
│   ├── 02_exploratory_data_analysis.ipynb
│   ├── 03_feature_engineering_and_spearman_selection.ipynb
│   ├── 04_baseline_and_rolling_cv_benchmarks.ipynb
│   ├── 05_production_forecasting_stage1.ipynb
│   ├── 06_price_forecasting_stage2_and_regressions.ipynb
│   ├── 07_xai_shap_and_pdp_analysis.ipynb
│   └── 08_dss_scenarios_risk_and_sensitivity.ipynb
├── results/
│   ├── model_benchmarks/        # Stage 1 & 2 CSV/Excel evaluations & out-of-sample predictions
│   ├── xai/                     # TreeSHAP global & local attribution tables
│   └── dss_and_risk/            # Scenario simulations, break-even thresholds (10A–10F), sensitivity checks
├── figures/
│   ├── eda/                     # Seasonality, trend & Spearman correlation heatmaps
│   ├── preprocessing_code/      # Code audit cards
│   ├── models_and_xai/          # Actual vs. Predicted plots, SHAP waterfall & Partial Dependence curves
│   └── risk_and_dss/            # Optimization, break-even & risk validation visuals
└── docs/
    ├── abstract/                # NSALS27 Extended Abstract drafts & formatted Word docs
    ├── blueprint/               # Master Project Audit & Blueprint (benchmark vs. DOA CROPIX)
    └── presentations/           # Final slides (HTML/PDF), speaker scripts & EDA deck
```

---

## Methodological Highlights

1. **Audit Before Modeling (`01`):** Identifies `2010–2015` constant-backcast prices (`SD ≈ 0`), imputes `2` missing `Extent (Ha)` values via group median, and fixes `2024 Maha` reporting typos using `MAD > 4`.
2. **Strict Ex-Ante Anti-Leakage (`03`):** Excludes same-season `Yield_t` and `Wholesale_t` (unavailable at planting); enforces chronological `PeriodTimeSeriesSplit` (`assert max(train_period) < min(val_period)`).
3. **CPI-Deflated Seasonal Log-Ratio (`06`):** Removes the `+49.7%` `2022–2024` inflation regime break so models predict stationary relative seasonal changes.
4. **Income Stabilization Over Naive Price-Fixing (`07–08`):** Empirically proves farmers are price takers (`β = -0.03`, 95% CI `[-0.20, +0.14]`), framing the DSS around break-even risk (`10E/10F`), calibrated `80%` joint revenue intervals (`Cov(e_Q, e_P)`), and `80%–120%` corridors to dampen Cobweb supply gluts.

---

## Team Members

| Member | Student ID | Primary Module Focus |
| :--- | :--- | :--- |
| **E.J. Wijethilaka** | `D/DBA/24/0019` | Data Audit, Preprocessing, `MAD > 4` Cleaning & EDA |
| **A.M. Absheer** | `D/DBA/24/0026` | Stage-1 Production Forecasting (Badulla Ridge & Nuwara Eliya Huber) |
| **H.R. Weerasuriya** | `D/DBA/24/0029` | Stage-2 CPI-Deflated Price Models, Window CV & TreeSHAP XAI |
| **K.J.N. Kadupitiya** | `D/DBA/21/0042` | DSS Risk Calibration (`10A–10F`), Sensitivity & Interactive Web Dashboard |

---

## Quick Start

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Launch Jupyter and run notebooks in order (01 -> 08)
jupyter lab notebooks/

# 3. Open the interactive DSS Dashboard directly in any browser
#    app/cultivation_dss_dashboard.html
```
