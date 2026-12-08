# Master Project Audit & Blueprint (DS3993)

**Project Title:** Data-Driven Seasonal Production Optimization and Farm-Gate Price Stabilization in Sri Lanka’s Hill-Country Vegetable Sector  
**Supervisor:** Dr. D.U. Vidanagama  
**Group Members (4 Members):**
1. **E.J. Wijethilaka** (`D/DBA/24/0019`)
2. **A.M. Absheer** (`D/DBA/24/0026`)
3. **H.R. Weerasuriya** (`D/DBA/24/0029`)
4. **K.J.N. Kadupitiya** (`D/DBA/21/0042`)

---

## 1. How to Compare Your Project with `digital.doa.gov.lk` (CROPIX)

The website you shared—**https://digital.doa.gov.lk/**—is **CROPIX** (*Crop Resources Optimizing operations through Precise Information eXchange*), the official digital agriculture portal launched by the **Department of Agriculture (DOA), Sri Lanka** with the **FAO**.

> [!TIP]
> **Using CROPIX (`digital.doa.gov.lk`) as your "Current System" in the Analysis & Design Reports is a game-changer!**  
> The KDU Project Manual awards **25 marks** in the Analysis Report for *Description of the Current System, Process Flows (DFDs), and Problems/Limitations of the Current System*. By benchmarking against CROPIX, your project immediately connects to Sri Lanka's real-world national agricultural system.

### Side-by-Side Comparison: DOA CROPIX vs. Your Hill-Country Cultivation DSS

| Dimension | Current System: DOA CROPIX (`digital.doa.gov.lk`) & HARTI/DCS | Limitations / Gaps in the Current System | Proposed System: Your Hill-Country Cultivation DSS + XAI |
| :--- | :--- | :--- | :--- |
| **1. Price & Supply Reporting** | Displays **live/historical HARTI commodity prices** and open datasets as descriptive dashboards. | **Descriptive, not predictive:** Shows what prices *were* or *are today*, not ex-ante seasonal farm-gate price forecasts before planting. | **Predictive Ex-Ante Forecasting:** Forecasts seasonal production (`Mean R² = 90.2%`) and CPI-deflated log-ratio farm-gate prices (`Mean R² = 63.5%`, up to `91.2%` on Knolkhol) before the season starts. |
| **2. Vegetable Early Warning System** | Provides biweekly planting guidance based on current growing extents and general crop suitability. | **Unverified "Cobweb" assumption:** Assumes local seasonal production directly dictates farm-gate price, without testing district-level supply–price elasticity or macroeconomic inflation shocks. | **Empirical Supply–Price & XAI Diagnosis:** Uses **TreeSHAP** to prove that market memory & basket spillovers drive **72.2%–85.2%** of seasonal farm-gate prices, whereas single-district production shock contributes only **~3.0%** ($\beta = -0.03$). |
| **3. Spatial & Temporal Granularity** | National or major wholesale market (DEC) level aggregates; fragmented PDF/Excel bulletins across DCS, HARTI, and Meteorology. | Missing historical farm-gate price records prior to 2015 (`20.4%` missing) and missing wholesale records (`60.2%` missing) across 2001–2025; contains unflagged data-entry anomalies (e.g., 2024 Maha yield typos). | **Harmonized District × Crop Panel (2010–2024):** Integrates Badulla & Nuwara Eliya across 4 crops (Cabbage, Carrot, Leeks, Knolkhol), applies backcasting audit (`2015+` observed regime filter) and robust **MAD > 4** anomaly correction. |
| **4. Decision Support & Financial Risk** | Static targets or general advisories without uncertainty bounds or revenue-risk intervals. | Does not quantify **farmer gross revenue risk**, **break-even price thresholds**, or **calibrated 80% uncertainty intervals** when a planner changes cultivated extent (`Ha`). | **Interactive Scenario & Financial Risk Simulator:** Allows planners to test $60\%\text{--}140\%$ cultivation extent scenarios with calibrated joint 80% revenue bands, break-even price drop thresholds, and local SHAP waterfalls. |

---

## 2. Chronological Audit of Everything You Have Done (Your Unified Story)

Your files had two slightly different stages of work (the early 2001–2025 EDA before backcasting vs. the 2010–2024 CPI-deflated modeling & XAI pipeline). Here is how they fit together seamlessly into **6 sequential phases**:

```mermaid
flowchart LR
    P1["Phase 1: Raw Data & Pre-Backcast EDA\n(2001–2025, N=400)\nMissingness Audit"] --> P2["Phase 2: Backcasting & Quality Audit\n(2010–2024, N=240)\nMAD > 4 Cleaning"]
    P2 --> P3["Phase 3: Feature Engineering & Screening\nSpearman + BH FDR\n5-Lens Selection"]
    P3 --> P4["Phase 4: Stage 1 Production Forecasting\nLog-Log Ridge & Huber\nMean MT R² = 90.2%"]
    P4 --> P5["Phase 5: Stage 2 Price & XAI (SHAP)\nCPI-Deflated Log-Ratio\nMean R² = 63.5% (Max 91.2%)"]
    P5 --> P6["Phase 6: Financial Risk & DSS Dashboard\n10A–10F Risk Validation\ncultivation_dss_dashboard.html"]
```

### Phase 1: Raw Multi-Source Data Collection & Pre-Backcast EDA (2001–2025, $N = 400$)
*Evidence: [Group project EDA presentation.pdf](file:///c:/Users/User/OneDrive/KDU/3yr5sem/GPDS/2ProgressReview/Group%20project%20EDA%20presentation.pdf)*
- **Sources:** Department of Census & Statistics (DCS — Production & Extent), HARTI (Farm-gate & Wholesale prices), Department of Meteorology (Seasonal Rainfall).
- **Initial Scope:** 25 years (2001–2025) $\times$ 2 seasons (Maha, Yala) $\times$ 2 districts (Badulla, Nuwara Eliya) $\times$ 4 vegetables (Cabbage, Carrot, Leeks, Knol Khol) = **400 observations**.
- **Pre-Backcast Data Quality Findings:**
  - Found **2 duplicate rows** (removed) and verified zero negative/garbage values.
  - Discovered critical historical missingness: `production_mt` missing 8 rows (`1.99%`), `extent_ha` missing 10 rows (`2.49%`), `farmgate_price` missing 82 rows (`20.40%` — only available from **2015 onwards**), and `wholesale_price` missing 242 rows (`60.20%` — only partially available from **2006 onwards**).
- **Initial Statistical Insights:**
  - **Shapiro-Wilk tests** proved all 6 numerical variables are significantly non-normal ($p < 0.001$), right-skewed (`production_mt` skewness $= 1.72$, `farmgate_price` skewness $= 1.40$), motivating **log-transformations** and **non-parametric Spearman correlations**.
  - Production strongly correlated with yield ($r = 0.83$) and extent ($r = 0.62$), while farm-gate and wholesale prices co-moved ($r = 0.71$). However, raw production vs. farm-gate price showed a weak linear relationship ($r = 0.19$).
  - Rolling 4-season standard deviation revealed a massive structural volatility break during the **2021–2024 economic crisis** (fertilizer ban + 49.7% CPI inflation surge).

### Phase 2: Backcasting Experiment, Structural Audit & Data Cleaning (2010–2024, $N = 240$)
*Evidence: [Merged_Data_Backcast.xlsx](file:///c:/Users/User/OneDrive/KDU/3yr5sem/GPDS/2ProgressReview/Merged_Data_Backcast.xlsx), [Book1_Commented_EDA.ipynb](file:///c:/Users/User/OneDrive/KDU/3yr5sem/GPDS/2ProgressReview/Book1_Commented_EDA.ipynb), [vegetable_model_prep (2).ipynb](file:///c:/Users/User/OneDrive/KDU/3yr5sem/GPDS/2ProgressReview/vegetable_model_prep%20(2).ipynb)*
- **Consolidating the 15-Year Panel (2010–2024):** Focused on the 30 agricultural seasons (`2010 Maha` to `2024 Yala`, $N = 240$ balanced rows across the 8 district–crop series).
- **Backcasting & Synthetic Flat-Variance Discovery:** Backcasting models were initially tested to reconstruct pre-2015 prices ([wholesale_price_backcasting_model_comparison (1).ipynb](file:///c:/Users/User/OneDrive/KDU/3yr5sem/GPDS/wholesale_price_backcasting_model_comparison%20(1).ipynb)). However, a rigorous variance audit in [vegetable_model_prep (2).ipynb](file:///c:/Users/User/OneDrive/KDU/3yr5sem/GPDS/2ProgressReview/vegetable_model_prep%20(2).ipynb) revealed that backcast 2010–2014 farm-gate prices had near-zero variance ($\text{SD} \approx 0.00$ for Cabbage at Rs. 58.01 and Carrot at Rs. 69.63).
  - **Methodological Decision:** Kept 2010–2024 ($N=240$) for physical production modeling, but restricted price model validation (`PeriodTimeSeriesSplit`) and risk validation (`10E`/`10F`) strictly to the **observed price regime (`2016/2017–2024`)** so synthetic backcast artefacts never distort price evaluation.
- **Robust Anomaly Detection ($\text{MAD} > 4$ Rule):**
  - Differentiated *real extreme events* (e.g., 2016 Maha Cabbage glut at Rs. 14/kg; 2022–2023 inflation surge — **kept**) from *official recording typos* (**fixed** using strictly prior same-season $t-2$ bounds):
    1. `Nuwara Eliya Leeks (2024 Maha)`: Recorded as `64,807.3 MT` on `1,123.8 Ha` (impossible yield of `57.67 MT/Ha` vs. historical `17.8 MT/Ha`).
    2. `Badulla Knolkhol (2024 Maha)`: Recorded `Extent = 1,195.6 Ha` (copy-paste typo from Yala production; yield `1.43 MT/Ha` vs. historical `~195 Ha` and `~9.2 MT/Ha`).

### Phase 3: Feature Engineering & Leak-Free Variable Selection
*Evidence: [Vegetable_EDA_Spearman_Variable_Selection_new1.ipynb](file:///c:/Users/User/OneDrive/KDU/3yr5sem/GPDS/2ProgressReview/Vegetable_EDA_Spearman_Variable_Selection_new1.ipynb), [selected_features.json](file:///c:/Users/User/OneDrive/KDU/3yr5sem/GPDS/2ProgressReview/model_ready/selected_features.json)*
- **Strict Anti-Leakage Protocol:** Excluded same-season yield ($\text{Yield}_t = \text{Prod}_t / \text{Extent}_t$) and same-season wholesale price ($\text{WS}_t$) from ex-ante predictors. Created chronological lags ($t-1, t-2, t-3, t-4$) strictly within each `District × Vegetable` series.
- **Multi-Lens Variable Screening:** Combined **Spearman rank correlation ($\rho$) with Benjamini–Hochberg (BH) False Discovery Rate adjustment**, Mutual Information, Random Forest Permutation Importance, LASSO shrinkage, and VIF collinearity checks:
  - **Top Production Predictors:** Same-season previous year production (`Log_Prod_Lag2`, $\rho = 0.916$ in Badulla, $\rho = 0.864$ in Nuwara Eliya), proposed cultivation area (`Log_Extent`), minimum expected yield anchor (`Log_Expected_MinYield`), `Log_Prod_Lag1`, and `Rainfall_Lag1`.
  - **Inflation Deflation & Stationary Price Target:** Because 2022–2024 nominal prices exceeded the 2010–2021 training range by $2\times\text{--}3\times$ (causing standard level-based Random Forests to hit an extrapolation ceiling), prices were deflated to **Constant 2021 Rupees** using the official Sri Lanka CPI ($\text{Real Price}_t = \text{Nominal}_t / (\text{CPI}_t / \text{CPI}_{2021})$) and modeled as a **Seasonal Log-Ratio**:
    $$y_t = \log(\text{RealPrice}_t) - \log(\text{RealPrice}_{t-2}), \qquad \widehat{\text{Real}}_t = \text{Real}_{t-2} \cdot e^{\hat{y}_t}$$

### Phase 4: Stage 1 — Exogenous Seasonal Production Forecasting
*Evidence: [best_production_models_by_district_vegetable.csv](file:///c:/Users/User/OneDrive/KDU/3yr5sem/GPDS/2ProgressReview/best_production_models_by_district_vegetable.csv), [NSALS27_Extended_Abstract_Final.docx](file:///c:/Users/User/OneDrive/KDU/3yr5sem/GPDS/2ProgressReview/NSALS27_Extended_Abstract_Final.docx)*
- Evaluated under chronological expanding-window validation (`Train: 2010–2021`, `Test: 2022–2024`) across pooling strategies:
  - **Why Log-Log Ridge/Huber Beat Random Forest for the DSS:** While Random Forest achieved competitive raw metrics, its partial dependence response to extent changes is a **jagged step-function** (zero response outside split points). Regularized linear models (`Enhanced Log-Log Ridge` and `Enhanced Huber`) provide a **smooth, biologically valid monotonic elasticity** ($\epsilon = +0.546$ in Badulla; $+0.712$ in Nuwara Eliya).
  - **Final Stage 1 Production Accuracy (2022–2024 Out-of-Sample Test):**
    - **Badulla (`Enhanced Log-Log Ridge`, $\alpha=5.0$):** $\text{MT } R^2 = \mathbf{0.852}$ ($\text{Log } R^2 = 0.925$), $\text{MAE} = 860.3\text{ MT}$, $\text{MAPE} = 16.3\%$.
    - **Nuwara Eliya (`Enhanced Log-Log Huber`, $\alpha=1.0$):** $\text{MT } R^2 = \mathbf{0.953}$ ($\text{Log } R^2 = 0.981$), $\text{MAE} = 2,043.7\text{ MT}$, $\text{MAPE} = 10.9\%$.
    - **Combined Mean Production Accuracy:** $\text{MT } R^2 = \mathbf{0.902}$ (**90.2%**), $\text{Log } R^2 = \mathbf{0.953}$ (**95.3%**), $\text{Mean MAPE} = \mathbf{13.6\%}$.

### Phase 5: Stage 2 — Explainable AI (SHAP), Supply-Price Paradox & Optimal Price Models
*Evidence: [xai_shap_price_feature_importance.csv](file:///c:/Users/User/OneDrive/KDU/3yr5sem/GPDS/2ProgressReview/eda_variable_selection_outputs/xai_shap_price_feature_importance.csv), [xai_enhanced_best_price_models.csv](file:///c:/Users/User/OneDrive/KDU/3yr5sem/GPDS/2ProgressReview/eda_variable_selection_outputs/xai_enhanced_best_price_models.csv), `10A`–`10B` Excel workbooks*
- **Resolving the Supply–Price Elasticity Paradox (`10A` & TreeSHAP):**
  - Pooled regression of seasonal farm-gate price on district production yielded an elasticity statistically indistinguishable from zero ($\beta = -0.03$, $95\%\text{ CI}: [-0.20, +0.14]$).
  - **Global TreeSHAP Attribution** across RF, Gradient Boosting, and Ridge revealed *why*:
    - **Past Farm-Gate Price Memory** explains **72.2%** (YoY price momentum `39.8%`, real price anchor `25.0%`, short-run price change `7.4%`).
    - **Lagged Production Change ($t-1$)** explains **13.0%**.
    - **Wholesale-Farmgate Spread** explains **8.8%**.
    - **Current-Season District Production Shock** explains only **3.0%** (and lagged rainfall only **2.9%**).
  - *Economic Explanation:* Unlike the textbook Cobweb theorem, Sri Lankan hill-country vegetables are harvested continuously over 60–120 days and cleared through national Dedicated Economic Centres (Dambulla, Keppetipola, Meegoda), where inter-district arbitrage, transport fuel costs, and cross-vegetable basket substitution dominate single-district seasonal tonnage.
- **XAI-Guided Feature Pruning & Crop-Selective Two-Stage Architecture:**
  - Pruning noisy rainfall/wholesale lags and introducing cross-district (`HillCountry_FG_Lag2`, $r=0.94$), cross-crop (`District_VegBasket_Lag1/2`), and 2-year mean-reversion (`FG_Gap_vs_Mean2`) features raised mean out-of-sample **Nominal $R^2$ from $+0.394 \rightarrow +0.635$** (and $+0.604$ using 100% Pure Farm-Gate features without wholesale prices), cutting mean MAE from $37.31 \rightarrow \mathbf{28.76\text{ Rs/kg}}$ with **77.1%–85.4% directional accuracy**:
    - `Knolkhol × Nuwara Eliya` (Two-Stage Gradient Boosting): **Nominal $R^2 = +0.912$**, Real $R^2 = +0.897$, $\text{MAE} = \mathbf{7.70\text{ Rs/kg}}$.
    - `Knolkhol × Badulla` (Huber + GB Ensemble): **Nominal $R^2 = +0.800$**, $\text{MAE} = \mathbf{10.20\text{ Rs/kg}}$.
    - `Leeks × Nuwara Eliya` (Ridge $\alpha=0.5$): **Nominal $R^2 = +0.795$**, $\text{MAE} = \mathbf{14.30\text{ Rs/kg}}$.
    - `Carrot × Badulla` (Bayesian Ridge): **Nominal $R^2 = +0.749$**, $\text{MAE} = \mathbf{36.70\text{ Rs/kg}}$.
    - `Carrot × Nuwara Eliya` (Huber Basket Spillover): **Nominal $R^2 = +0.568$**, $\text{MAE} = 49.80\text{ Rs/kg}$.
    - `Leeks × Badulla` (Ultra-Compact RF): **Nominal $R^2 = +0.538$**, $\text{MAE} = 22.20\text{ Rs/kg}$.
    - `Cabbage × Nuwara Eliya` (Distance-Weighted KNN): **Nominal $R^2 = +0.420$**, $\text{MAE} = 41.40\text{ Rs/kg}$.
    - `Cabbage × Badulla` (Gradient Boosting): **Nominal $R^2 = +0.295$**, $\text{MAE} = 47.80\text{ Rs/kg}$ (Note: pre-crisis 2018–2021 Cabbage MAE was only **17.3 Rs/kg** before the 17-fold crisis variance spike).

### Phase 6: Financial Risk Validation (`10C`–`10F`) & Interactive Cultivation DSS Dashboard
*Evidence: `10C`–`10F` Excel files, [cultivation_dss_dashboard.html](file:///c:/Users/User/OneDrive/KDU/3yr5sem/GPDS/2ProgressReview/cultivation_dss_dashboard.html)*
- **Why Scenario & Risk Assessment Replaces Fixed "Optimal Quotas" (`10C`–`10F`):**
  - Because seasonal price is nearly inelastic to single-district supply ($\beta = -0.03$), an unconstrained revenue optimizer ($\text{Rev} = \widehat{Q} \times \widehat{P}$) would trivially recommend expanding acreage to the maximum boundary.
  - Therefore, your system restricts cultivation scenarios to biologically feasible historical bounds ($80\%\text{--}120\%$ of baseline extent, or 10th–90th percentile in `10D`), computes **Calibrated Joint 80% Gross Revenue Intervals** accounting for the empirical error correlation ($\text{corr}(e_Q, e_P) = -0.077$), calculates **Break-Even Price Thresholds** (`10E`), and validates **Historical Financial Vulnerability Rankings** via Leave-One-Year-Out analysis (`10F`).
- **Interactive Web Application ([cultivation_dss_dashboard.html](file:///c:/Users/User/OneDrive/KDU/3yr5sem/GPDS/2ProgressReview/cultivation_dss_dashboard.html)):**
  - Built with HTML5, CSS3, and Chart.js containing embedded validated configurations for all 8 series across 3 planning horizons (`2024 Yala 1-step`, `2025 Maha 1-step`, `2025 Yala 2-step recursive`).
  - Features 4 interactive controls, 4 KPI cards, Scenario Comparison Bar Chart, Historical Trajectory (2016–2024) Line Chart, Local SHAP Waterfall Breakdown Chart, Global Diagnostic XAI Chart, Scenario Table, and Model Performance Card.

---

## 3. Recommended Module Division Among Your 4 Group Members

> [!IMPORTANT]
> The KDU Project Manual states in **Chapter 5 (p. 14)** and **Chapter 7 (p. 24)** that:
> 1. Each member must write the analysis, design, and implementation sections for **their own module**.
> 2. During the **Project Demonstration (30% of total grade)**, each student is interviewed individually for **10 minutes** to demonstrate and explain the functionality and development of their assigned module.

Even though the manual's sample table header prints columns `1 | 2 | 3`, your group has **4 registered members**. Dividing your system into **4 distinct, interconnected modules** gives every member a clear, substantial module to write about and demonstrate live:

| Member | Assigned System Module | What They Own in the Report (Analysis, Design, Implementation) | What They Demonstrate in the 10-Min Individual Viva |
| :--- | :--- | :--- | :--- |
| **Member 1:**<br>E.J. Wijethilaka<br>(`D/DBA/24/0019`) | **Module 1: Multi-Source Data Harmonization, Backcasting Audit & Anomaly Detection Engine** | • Fact-finding (DCS, HARTI, Met Dept, CROPIX audit)<br>• Pre-backcast (2001–2025) vs. Post-backcast (2010–2024) data audit<br>• Robust $\text{MAD} > 4$ yield anomaly detection & time-series interpolation<br>• Data Design (ERD, Data Dictionary, Schema) | • Walkthrough of raw vs. cleaned dataset & backcast variance diagnosis<br>• Live execution/explanation of [Book1_Commented_EDA.ipynb](file:///c:/Users/User/OneDrive/KDU/3yr5sem/GPDS/2ProgressReview/Book1_Commented_EDA.ipynb) & $\text{MAD} > 4$ cleaning on the 2024 Maha Leeks/Knolkhol anomalies |
| **Member 2:**<br>A.M. Absheer<br>(`D/DBA/24/0026`) | **Module 2: Leak-Free Feature Screening & Stage-1 Exogenous Production Forecasting Engine** | • Chronological lag generation & 5-lens feature selection (Spearman + BH FDR, MI, RF Permutation, LASSO, VIF)<br>• Custom `PeriodTimeSeriesSplit` anti-leakage architecture<br>• Stage-1 Log-Log Ridge & Huber Production Models (`Mean MT R² = 90.2%`) | • Demonstration of Spearman/BH screening & why `Log_Prod_Lag2` ($\rho=0.92$) + `Log_Extent` drive production<br>• Live comparison of Smooth Log-Log Ridge/Huber vs. Step-Function RF on Badulla (`85.2%`) & Nuwara Eliya (`95.3%`) |
| **Member 3:**<br>H.R. Weerasuriya<br>(`D/DBA/24/0029`) | **Module 3: CPI-Deflated Log-Ratio Farm-Gate Price Forecasting & Explainable AI (SHAP) Engine** | • CPI deflation (Constant 2021 Rs.) & Seasonal Log-Ratio target formulation<br>• Stage-2 Price Models (Ridge, Huber, RF, GB, KNN, Ensembles — `Mean R² = 63.5%`, Knolkhol `91.2%`)<br>• TreeSHAP & PDP elasticity diagnosis (72.2% price memory vs. 3.0% supply shock) & XAI feature pruning | • Demonstration of CPI deflation & Log-Ratio transformation across the 2022–2024 crisis<br>• Live walkthrough of Global & Local **TreeSHAP** plots explaining the supply-price decoupling paradox and Stage-3 XAI accuracy jump |
| **Member 4:**<br>K.J.N. Kadupitiya<br>(`D/DBA/21/0042`) | **Module 4: Financial Risk Validation (`10C`–`10F`) & Interactive Cultivation DSS Dashboard** | • Supply-price feasibility & break-even price threshold modeling (`10C`–`10F`)<br>• Joint 80% revenue uncertainty calibration ($\text{corr}(e_Q, e_P) = -0.077$)<br>• Interface Design, Conversion Plan, User Guide & Web Dashboard ([cultivation_dss_dashboard.html](file:///c:/Users/User/OneDrive/KDU/3yr5sem/GPDS/2ProgressReview/cultivation_dss_dashboard.html)) | • Live interactive demo of [cultivation_dss_dashboard.html](file:///c:/Users/User/OneDrive/KDU/3yr5sem/GPDS/2ProgressReview/cultivation_dss_dashboard.html)<br>• Changing districts, crops, horizons, and extent sliders ($60\%\text{--}140\%$), explaining the joint 80% revenue risk bands and break-even warnings |

*(Note: You can swap which member takes which module number 1–4 based on your team's preference!)*

---

## 4. Blueprint for the Final Combined Project Document (~100 Pages + Appendix)

Per **Chapter 5 (p. 14)** and **Chapter 10 (p. 28)** of your manual, the final submission is organized into **one master bound file** containing the following exact sections and page targets:

### Front Matter & Preamble (10 Marks)
1. **Cover Page** (Project Title, Group Number, 4 Members' Names & IDs, Supervisor Name: Dr. D.U. Vidanagama, Time Frame, Live Hosted URL of [cultivation_dss_dashboard.html](file:///c:/Users/User/OneDrive/KDU/3yr5sem/GPDS/2ProgressReview/cultivation_dss_dashboard.html))
2. **Table of Contents** (Main Document + Appendices — *mandatory; 5% penalty if omitted*)
3. **Abstract** (~200 words / half page — *10 marks*; we already have a polished draft in your NSALS '27 Extended Abstract!)

### Part I: Project Proposal (20 Marks | Target: 10–12 Pages)
1. **Introduction & Organization Background** (Department of Agriculture / HARTI / DCS & Hill-Country Agrarian Planning Context) — *2 marks*
2. **Background and Motivation** (65% upcountry supply from Badulla & Nuwara Eliya, post-harvest gluts, 2022 inflation shock) — *2 marks*
3. **Aim and Objectives** (Primary aim + 4 specific objectives matching your system) — *2 marks*
4. **Problem in Brief** (Unverified supply-price assumption, reporting anomalies/inflation breaks, lack of leak-free joint volume-price DSS) — *2 marks*
5. **Significance of Research** (Benefits to agrarian officers, farmers, and policy planners + Cost-Benefit & ROI study) — *2 marks*
6. **Literature Review** (Synthesis of your 10 reviewed papers `[1]`–`[10]` + Cobweb theorem & spatial market integration) — *3 marks*
7. **Proposed Methodology & Work Distribution** (6-phase pipeline, hardware/software stack, 4-member module allocation) — *3 marks*
8. **Time Plan (Gantt Chart)** (30-week detailed week-by-week Gantt chart across Analysis, Design, Implementation, Evaluation) — *2 marks*
9. **References** (IEEE/APA citations) — *2 marks*

### Part II: Analysis Report (55 Marks | Target: ~25 Pages)
1. **Introduction** (2 pages) — *5 marks*
2. **Fact-Finding** (8 pages) — *15 marks*
   - *2.1 Justification of Fact-Finding Techniques Used* (2 pages — Secondary institutional data audit of DCS/HARTI/Met Dept, System benchmarking of DOA CROPIX `digital.doa.gov.lk`, Domain literature & market chain observation) — *5 marks*
   - *2.2 Completeness, Quality & Analysis of Fact-Finding Results* (6 pages — Your Pre-Backcast 2001–2025 EDA vs. 2010–2024 Backcast Audit, missing value matrix, Shapiro-Wilk normality tests, distribution plots, rolling volatility spikes) — *10 marks*
3. **Description of the Current System** (13 pages) — *25 marks*
   - *3.1 Narrative & Organizational Structure* (5 pages — How DOA, HARTI, DCS, Dedicated Economic Centres [Dambulla/Keppetipola], and Agrarian Service Centres currently collect data and advise farmers; inputs, processes, outputs) — *5 marks*
   - *3.2 Illustrations Supporting Narrative* (System breakdown & organizational role charts) — *5 marks*
   - *3.3 Process Flows / Data Flow Diagrams (DFDs)* (3 pages + Level-2 in Appendix — Context Diagram [Level 0] & Level-1 DFD of the current manual/CROPIX seasonal planning & price discovery workflow) — *5 marks*
   - *3.4 Problems and Limitations of the Current System* (3 pages — Descriptive-only CROPIX portal, 6-to-12 month reporting lags, `20.4%`/`60.2%` missing historical price records, unflagged data-entry typos, inability to handle CPI regime shifts or quantify revenue risk) — *5 marks*
   - *3.5 Scope and Constraints* (2 pages — Scope: 2 districts $\times$ 4 hill-country crops $\times$ 30 seasons; Constraints: seasonal aggregation vs. daily spot auctions, absence of farm-level input cost ledger, small-sample time-series limits) — *5 marks*
4. **Requirements Specification for the New System** (2–3 pages — Enumerated Functional Requirements `FR-01` to `FR-16` across the 4 modules + Non-Functional Requirements `NFR-01` to `NFR-08`) — *10 marks*

### Part III: Design Report (60 Marks | Target: ~25 Pages)
1. **Description of the New System** (8 pages) — *15 marks*
   - *1.1 Narrative & Module Breakdown* (3 marks)
   - *1.2 Illustrations Supporting Narrative* (2 marks)
   - *1.3 Technology, Tools & Statistical/ML Techniques Adopted* (Python, scikit-learn, statsmodels, SHAP, Chart.js, Log-Log Ridge/Huber, CPI-Deflated Log-Ratio Ensembles) (5 marks)
   - *1.4 Proposed System Process Flows (Context & Level-1 DFDs of the New Cultivation DSS)* (5 marks)
2. **Detailed Design** (16 pages) — *40 marks*
   - *2.1 Data Design* (4 pages + Appendix — Conceptual/Logical Entity-Relationship Diagram [ERD] of `District`, `Vegetable`, `Season_Calendar`, `CPI_Macro_Index`, `Seasonal_Observation`, `Engineered_Lag_Features`, `Model_Forecast`, `DSS_Scenario_Risk`; 3NF normalization justification; main Data Dictionary summary) — *10 marks*
   - *2.2 Architectural Design* (4 pages + Appendix — 4-Module System Architecture Diagram, module coupling, control hierarchy, and JSON/CSV data exchange interfaces between Python ML backend and HTML/JS DSS frontend) — *10 marks*
   - *2.3 Procedural Design* (4 pages + Appendix — Flowcharts & structured pseudocode for the 4 core algorithms: [1] $\text{MAD} > 4$ Anomaly & Backcast Filter, [2] `PeriodTimeSeriesSplit` & 5-Lens Feature Selector, [3] Two-Stage Production-to-Log-Ratio Price & TreeSHAP Engine, [4] Calibrated Joint 80% Revenue Risk & Break-Even Simulator) — *10 marks*
   - *2.4 Interface Design* (4 pages + Appendix — Screen layout wireframes, visual hierarchy, color psychology [teal for safe/baseline, amber for XAI diagnostic notes, red/blue for SHAP directional pushes], typography, and cognitive-load justification *before* showing actual screen captures) — *10 marks*
3. **Hardware and Software Selection** (4 pages — Detailed justification of Development environment vs. Implementation/Client environment for DOA/Agrarian Service Centres) — *5 marks*

### Part IV: Implementation and Evaluation Report (55 Marks | Target: ~25 Pages)
1. **Software & Model Development** (6 pages — Implementation of the 4 modules: data cleaning pipeline, Stage-1 Production models, Stage-2 Price & TreeSHAP models, and Stage-3 XAI feature pruning & dashboard compilation) — *20 marks*
2. **Evaluation of the Proposed System** (6 pages) — *20 marks*
   - *2.1 Techniques Used to Evaluate the System* (Expanding-window `PeriodTimeSeriesSplit`, Rolling-Origin Cross-Validation, Seasonal Naïve $U_2$ skill score, MAE, RMSE, MAPE, Nominal vs. Real $R^2$, Directional Accuracy, Leave-One-Year-Out risk stability) — *10 marks*
   - *2.2 Statistical Analysis of System Evaluation Results* (Complete tables & charts for Production `90.2% R²`, Price `63.5% Mean R²` / `91.2% Knolkhol`, Multi-Window Crisis vs. Pre-Crisis benchmarks, and `10A`–`10F` Financial Risk Validation results) — *10 marks*
3. **Implementation: Conversion and Training Plan** (4 pages — Justification of **Pilot Conversion Strategy** in Badulla & Nuwara Eliya Agrarian Service Centres alongside DOA CROPIX, 12-week rollout Gantt chart, resource allocation [who, what, where, when, how], and officer training plan) — *5 marks*
4. **Implementation: User Guide** (6–10 pages — Step-by-step installation, system requirements, operating the 4 dashboard controls, interpreting KPI cards, reading Local SHAP waterfalls, and error/warning handling) — *5 marks*
5. **Conclusion and Future Work** (4–5 pages — Macro group appraisal of the completed system, individual module appraisals by each of the 4 members, limitations, and future integration with weekly DEC fuel indices, satellite NDVI, and live CROPIX APIs) — *5 marks*

### Consolidated Appendix
- **Appendix A:** Fact-Finding Documentation & Data Audit Logs (Pre-backcast vs. Post-backcast tables, CROPIX benchmark screenshots)
- **Appendix B:** Level-2 Data Flow Diagrams (Current & Proposed Systems)
- **Appendix C:** Complete Data Element Dictionary (All raw, lagged, CPI-deflated, and basket spillover variables)
- **Appendix D:** Key Procedural Code Listings (Clean, commented Python modules from your notebooks)
- **Appendix E:** Complete Model Comparison Tables (`9J`, `9K`, `10A`–`10F`, Spearman BH-adjusted correlation matrices)
- **Appendix F:** Additional Dashboard Screen Captures across all 8 District $\times$ Vegetable Series
