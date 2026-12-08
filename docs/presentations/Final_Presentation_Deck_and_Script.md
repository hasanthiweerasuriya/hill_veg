# Final Presentation Slide Deck & 4-Member Demonstration Guide (DS3993)

**Project Title:** Data-Driven Seasonal Production Optimization and Farm-Gate Price Stabilization in Sri Lanka’s Hill-Country Vegetable Sector  
**Supervisor:** Dr. D.U. Vidanagama  
**Presenters:**
- **Member 1:** E.J. Wijethilaka (`D/DBA/24/0019`) — *Module 1: Data Harmonization, Pre-Backcast EDA & Anomaly Audit*
- **Member 2:** A.M. Absheer (`D/DBA/24/0026`) — *Module 2: Leak-Free Feature Screening & Stage-1 Production Forecasting*
- **Member 3:** H.R. Weerasuriya (`D/DBA/24/0029`) — *Module 3: CPI-Deflated Log-Ratio Price Forecasting & Explainable AI (SHAP)*
- **Member 4:** K.J.N. Kadupitiya (`D/DBA/21/0042`) — *Module 4: Financial Risk Validation (`10C`–`10F`) & Interactive Cultivation DSS*

---

## Presentation Map (20 Slides — Equal 5-Slide Ownership per Member)

| Slide # | Slide Title | Presenter | Core Visual / Table on Slide |
| :---: | :--- | :--- | :--- |
| **1** | Title Slide & Project Identity | **Member 1** | Title, KDU Logo, Team & Supervisor, Live DSS Badge |
| **2** | Background, Motivation & Problem Statement | **Member 1** | 65% Hill-Country Supply Share + 3 Core Research Problems |
| **3** | Benchmarking the Current System: DOA CROPIX (`digital.doa.gov.lk`) | **Member 1** | Side-by-Side Comparison Table: CROPIX vs. Proposed DSS |
| **4** | Multi-Source Dataset & Pre-Backcast EDA (2001–2025, $N=400$) | **Member 1** | Missingness Table (`20.4%` FG, `60.2%` WS) + Shapiro-Wilk & Volatility Charts |
| **5** | Backcasting Variance Audit & Robust $\text{MAD} > 4$ Data Cleaning | **Member 1** | 2010–2014 Flat Backcast Diagnosis + 2024 Maha Typo Correction Table |
| **6** | Aim, Specific Objectives & End-to-End 4-Module System Architecture | **Member 2** | 4-Module System Architecture Flowchart |
| **7** | Anti-Leakage Protocol & `PeriodTimeSeriesSplit` Validation Design | **Member 2** | Expanding-Window Timeline (`Train: 2010–2021`, `Val: 2017–2021`, `Test: 2022–2024`) |
| **8** | 5-Lens Feature Screening & Spearman + Benjamini–Hochberg Results | **Member 2** | 5-Lens Selection Matrix + Top Spearman Rank Correlations ($\rho = 0.92$) |
| **9** | Stage-1 Exogenous Production Forecasting: Why Log-Log Ridge/Huber Beats RF | **Member 2** | Partial Dependence Elasticity Curve (Smooth Monotonic vs. RF Step-Function) |
| **10** | Stage-1 Production Forecasting Results (`Mean MT R² = 90.2%`) | **Member 2** | Before vs. After Cleaning Table (Badulla `85.2%`, Nuwara Eliya `95.3%`) |
| **11** | The 2022–2024 Macroeconomic Crisis & CPI-Deflated Log-Ratio Formulation | **Member 3** | Real CPI Deflation Formula + Seasonal Log-Ratio Equation ($y_t = \log P_t - \log P_{t-2}$) |
| **12** | Resolving the Supply–Price Elasticity Paradox (`10A`–`10B` & TreeSHAP) | **Member 3** | Global TreeSHAP Bar Chart (`72.2%` Price Memory vs. `3.0%` Supply Shock, $\beta = -0.03$) |
| **13** | Stage-3 XAI-Guided Feature Pruning & Basket Spillover Innovation | **Member 3** | Feature Evolution Diagram (`R²: +0.394` $\rightarrow$ `+0.622` / `+0.635`; Pure FG `+0.604`) |
| **14** | Optimal Farm-Gate Price Forecasting Results Across All 8 Series | **Member 3** | Master Price Results Table (`Knolkhol NE R² = 91.2%, MAE = 7.70 Rs/kg`) |
| **15** | Multi-Window Robustness Benchmark (Pre-Crisis vs. Crisis Windows) | **Member 3** | Historical Window Table (`2018–2021` Cabbage MAE `17.3 Rs/kg` vs. `2020–2024` Modern Era) |
| **16** | Why Scenario Risk Assessment Replaces Fixed Quotas (`10C`–`10F` Validation) | **Member 4** | Break-Even Price Drop Thresholds & Leave-One-Year-Out Vulnerability Ranking |
| **17** | Calibrating Joint 80% Gross Revenue Uncertainty Intervals | **Member 4** | Joint Log-Revenue Variance Formula ($\text{corr}(e_Q, e_P) = -0.077 / -0.368$) & Coverage Audit |
| **18** | Interactive Cultivation DSS + XAI Dashboard Design & Live Demo | **Member 4** | Dashboard UI Layout + Live Walkthrough (`2025 Maha` & `2025 Yala` Scenarios) |
| **19** | System Implementation: Pilot Conversion Plan in DOA / Agrarian Centres | **Member 4** | Pilot Conversion Strategy & Stakeholder Value Matrix |
| **20** | Conclusions, Individual Appraisal & Future Enhancements | **Member 4** | 4 Core Takeaways + Future Roadmap (DEC Fuel Indices, Satellite NDVI, CROPIX API) |

---

## Slide-by-Slide Content & Verbatim Speaker Scripts

---

### PART 1: DATA HARMONIZATION, CURRENT SYSTEM & ANOMALY AUDIT (Member 1: E.J. Wijethilaka)

#### Slide 1: Title Slide & Project Identity
- **On-Slide Text:**
  - **DATA-DRIVEN SEASONAL PRODUCTION OPTIMIZATION AND FARM-GATE PRICE STABILIZATION IN SRI LANKA’S HILL-COUNTRY VEGETABLE SECTOR**
  - *A Leak-Free Two-Stage Forecasting, Explainable AI (SHAP), and Financial Risk Decision-Support System*
  - **Module:** DS3993 — Group Project in Data Science | General Sir John Kotelawala Defence University
  - **Supervisor:** Dr. D.U. Vidanagama
  - **Group Members:** E.J. Wijethilaka (`D/DBA/24/0019`), A.M. Absheer (`D/DBA/24/0026`), H.R. Weerasuriya (`D/DBA/24/0029`), K.J.N. Kadupitiya (`D/DBA/21/0042`)
- **Speaker Script (Member 1):**
  > "Good morning/afternoon to our supervisor Dr. Vidanagama and the panel of examiners. Today, our group presents our final data science decision-support system: *Data-Driven Seasonal Production Optimization and Farm-Gate Price Stabilization in Sri Lanka’s Hill-Country Vegetable Sector*. I am Wijethilaka, and along with my teammates Absheer, Weerasuriya, and Kadupitiya, we will take you through our complete journey—from our early pre-backcast exploratory data analysis and our benchmarking against the Department of Agriculture’s CROPIX platform, all the way to our two-stage forecasting models, Explainable AI diagnosis, and live interactive Cultivation Decision-Support Dashboard."

---

#### Slide 2: Background, Motivation & Problem Statement
- **On-Slide Bullet Points:**
  - **Strategic Importance:** Badulla and Nuwara Eliya supply **over 65%** of Sri Lanka’s upcountry vegetables—primarily **Cabbage, Carrot, Leeks, and Knolkhol**.
  - **Recurring Sector Crisis:** Severe seasonal price volatility, periodic harvest gluts, post-harvest losses (30%–40%), and uncoordinated planting decisions threaten smallholder farmer livelihoods.
  - **Three Core Research Problems Addressed:**
    1. **Unverified Supply–Price Assumption:** Agrarian planners assume local district harvest tonnage dictates seasonal farm-gate prices without empirical validation.
    2. **Data Anomalies & Macroeconomic Regime Breaks:** Official records contain missing historical prices, recording typos, and the **2022–2024 economic crisis** (49.7% CPI jump, fertilizer ban) that broke standard nominal price models.
    3. **Lack of an Ex-Ante Leak-Free DSS:** Existing Sri Lankan studies forecast national/retail prices in isolation without linking pre-planting extent (`Ha`) to production volume, farm-gate price, and calibrated revenue risk.
- **Speaker Script (Member 1):**
  > "Badulla and Nuwara Eliya account for over 65% of Sri Lanka's hill-country vegetable output. Yet every Yala and Maha season, farmers and agrarian officers face wild price swings and harvest gluts. Through our investigation, we identified three core problems: First, agricultural planners operate on an untested assumption that local district harvest volume directly controls farm-gate prices. Second, historical agricultural datasets suffer from severe missingness prior to 2015, unflagged recording anomalies, and the massive 2022 inflation shock that invalidated standard nominal models. Third, there was no integrated, leak-free decision-support system linking pre-planting cultivation area to harvest volume, price forecasts, and farmer revenue risk."

---

#### Slide 3: Benchmarking the Current System — DOA CROPIX (`digital.doa.gov.lk`)
- **On-Slide Comparison Table:**

| System Feature | Current System: DOA CROPIX (`digital.doa.gov.lk`) & HARTI/DCS | Proposed System: Our Hill-Country Cultivation DSS + XAI |
| :--- | :--- | :--- |
| **Primary Function** | **Descriptive Portal:** Displays live/historical HARTI commodity prices & biweekly planting advisories. | **Predictive & Prescriptive DSS:** Ex-ante seasonal production & CPI-deflated price forecasting + scenario risk simulator. |
| **Supply–Price Logic** | Assumes simple supply-driven advisories without testing district elasticity. | **Explainable AI (TreeSHAP):** Quantifies exact drivers (`72.2%` price memory vs. `3.0%` local supply shock). |
| **Data Hygiene** | Fragmented PDF/Excel reports across DCS, HARTI & Met Dept; unflagged 2024 typos. | Harmonized 8-series panel (`2010–2024`) with backcast variance filter & robust $\text{MAD} > 4$ anomaly cleaning. |
| **Financial Risk Support** | None (no revenue confidence bands or break-even drop warnings). | **Calibrated Joint 80% Revenue Intervals** & `10E`/`10F` Break-Even Price Thresholds. |

- **Speaker Script (Member 1):**
  > "To ground our system analysis in Sri Lanka's current agricultural infrastructure, we benchmarked our work against **CROPIX (`digital.doa.gov.lk`)**, the official digital portal of the Department of Agriculture and FAO, alongside HARTI and DCS publications. While CROPIX is an important step forward for digital agriculture, it is fundamentally descriptive—it reports current HARTI prices and broad biweekly crop suitability. It does not generate ex-ante seasonal farm-gate price forecasts, it does not account for inflation regime shifts, and it provides no financial uncertainty intervals or Explainable AI breakdown when an agrarian officer evaluates changing cultivation extent. Our Cultivation DSS directly fills these analytical gaps."

---

#### Slide 4: Multi-Source Dataset & Pre-Backcast EDA (2001–2025, $N = 400$)
- **On-Slide Visual Summary:**
  - **Sources Integrated:** Department of Census & Statistics (DCS: Production `mt`, Extent `ha`), HARTI (Farm-gate & Wholesale Prices `LKR/kg`), Department of Meteorology (Seasonal Rainfall `mm`).
  - **Initial 25-Year Audit (2001–2025, 400 rows across 2 Districts $\times$ 4 Crops $\times$ 2 Seasons):**
    - Removed **2 exact duplicate rows**; verified zero negative values.
    - **Missing Data Discovery:**
      - `production_mt`: 8 missing (`1.99%`) | `extent_ha`: 10 missing (`2.49%`) | `rainfall_mm`: 0 missing (`0.00%`)
      - `farmgate_price`: **82 missing (`20.40%`)** — *Only recorded from 2015 onwards!*
      - `wholesale_price`: **242 missing (`60.20%`)** — *Only partially recorded from 2006 onwards!*
  - **Pre-Backcast Statistical Findings:**
    - **Shapiro-Wilk Normality Tests:** All 6 numeric variables rejected normality ($p < 0.001$; right-skewed), justifying log-transforms and Spearman rank correlation.
    - **Key Correlations:** Production–Yield ($r = 0.83$), Production–Extent ($r = 0.62$), Farmgate–Wholesale ($r = 0.71$), but **raw Production–Farmgate Price was weak ($r = 0.19$)**.
- **Speaker Script (Member 1):**
  > "In Phase 1, we compiled 25 years of raw seasonal records from 2001 to 2025—400 observations across Badulla and Nuwara Eliya for Cabbage, Carrot, Leeks, and Knolkhol. Our initial exploratory data analysis uncovered two crucial facts that shaped the rest of our project: First, while production, extent, and rainfall were nearly complete back to 2001, official farm-gate prices had 20.4% missing values—available only from 2015—and wholesale prices had 60.2% missing values. Second, Shapiro-Wilk tests confirmed all variables were heavily right-skewed and non-normal, while rolling standard deviations showed a massive volatility explosion after 2021."

---

#### Slide 5: Backcasting Variance Audit & Robust $\text{MAD} > 4$ Data Cleaning
- **On-Slide Content:**
  - **1. The Backcasting Experiment & Variance Audit (2010–2024 Panel, $N = 240$):**
    - We tested backcasting models to reconstruct pre-2015 prices (2010–2014).
    - **Critical Audit Finding:** In `Merged_Data_Backcast.xlsx`, backcast 2010–2014 farm-gate prices had **zero seasonal variance** ($\text{SD} = 0.00$ for Cabbage at `Rs. 58.01` and Carrot at `Rs. 69.63`).
    - **Rigorous Fix:** Kept full 30 seasons (`2010–2024`) for physical production modeling, but restricted price model validation (`2017–2021`) and financial risk validation (`2016–2024`) strictly to the **observed price regime** so synthetic flat prices never inflate accuracy!
  - **2. Robust $\text{MAD} > 4$ Outlier Audit (Real Crises Kept vs. Typos Fixed):**
    - Used Median Absolute Deviation ($|z_{\text{MAD}}| > 4$) on implied yields ($\text{MT/Ha}$):
    - **Kept Real Extremes:** 2016 Maha Cabbage glut (`Rs. 14.04/kg`) and 2022–2023 inflation surges.
    - **Corrected Two Official 2024 Maha Recording Typos** (using strictly past same-season $t-2$ values, zero future leakage):
      - `Nuwara Eliya Leeks (2024 Maha)`: Reported `64,807.3 MT` on `1,123.8 Ha` (impossible yield of `57.67 MT/Ha` vs. historical median `17.8 MT/Ha`).
      - `Badulla Knolkhol (2024 Maha)`: Reported `1,195.6 Ha` extent (copy-paste typo from Yala production; implied yield `1.43 MT/Ha` vs. historical `~195 Ha` & `9.2 MT/Ha`).
- **Speaker Script (Member 1):**
  > "To address the pre-2015 missing price gap, we initially experimented with backcasting models over the 2010–2024 window. However, when we audited the backcast dataset, we discovered that the 2010–2014 backcast prices had near-zero variance—for example, Cabbage was flat at 58.01 rupees for five straight years. Training or validating a price model on flat synthetic data would artificially distort results. Therefore, we made a key methodological decision: we retained all 30 seasons from 2010 to 2024 for physical production modeling, but enforced a strict observed-regime filter for price validation and financial risk analysis. Furthermore, using a Median Absolute Deviation threshold greater than 4 on biological yield, we separated real market crises—which we kept—from two obvious 2024 Maha data-entry typos in Nuwara Eliya Leeks and Badulla Knolkhol, restoring them using strictly prior same-season history. I now hand over to Absheer to present Module 2."

---

### PART 2: SYSTEM ARCHITECTURE, FEATURE SCREENING & STAGE-1 PRODUCTION FORECASTING (Member 2: A.M. Absheer)

#### Slide 6: Aim, Specific Objectives & 4-Module System Architecture
- **On-Slide Architecture Diagram & Objectives:**
  - **Primary Aim:** Develop a leak-free, time-series Decision-Support System that forecasts seasonal vegetable production and farm-gate prices, diagnoses supply–price feedback via Explainable AI, and quantifies cultivation revenue risk.
  - **4 Interconnected System Modules:**
    - **Module 1 (Data & Anomaly Engine):** Harmonizes DCS/HARTI/Met data, filters synthetic backcast periods, and applies $\text{MAD} > 4$ cleaning.
    - **Module 2 (Feature Screening & Stage-1 Production Engine):** Screens ex-ante predictors via 5 lenses and forecasts seasonal tonnage ($\widehat{Q}_t$) from proposed extent (`Ha`).
    - **Module 3 (Stage-2 Price & TreeSHAP XAI Engine):** Forecasts CPI-deflated seasonal log-ratio prices ($\widehat{P}_t$) and computes global/local SHAP attributions.
    - **Module 4 (Financial Risk & Interactive DSS Dashboard):** Computes calibrated joint 80% revenue bounds, break-even price thresholds, and renders `cultivation_dss_dashboard.html`.
- **Speaker Script (Member 2):**
  > "Thank you, Wijethilaka. I am Absheer, and I will present our system architecture, anti-leakage validation framework, feature selection, and Stage-1 Production Forecasting Engine. As shown in our architecture diagram, our system is organized into four modular engines that flow sequentially from data harmonization and exogenous log-log production forecasting into CPI-deflated price modeling, TreeSHAP attribution, and finally our interactive Cultivation Decision-Support Dashboard."

---

#### Slide 7: Anti-Leakage Protocol & `PeriodTimeSeriesSplit` Validation Design
- **On-Slide Protocol Checklist:**
  - **1. Strict Ex-Ante Predictor Availability Audit:**
    - At planting decision time (start of season $t$), only **Proposed Extent ($\text{Extent}_t$)** and historical lags ($t-1, t-2, t-3, t-4$) are known.
    - **Excluded on Leakage Grounds:** Same-season yield ($\text{Yield}_t = \text{Prod}_t / \text{Extent}_t$ contains the target) and same-season wholesale price ($\text{WS}_t$).
  - **2. Custom `PeriodTimeSeriesSplit` (Zero Cross-Series Bleed):**
    - Because panel data has 8 rows per season (2 districts $\times$ 4 crops), standard row-based `TimeSeriesSplit` can split the same `(Year, Season)` across train and validation.
    - Our custom `PeriodTimeSeriesSplit` splits strictly on chronological `Period = Year * 2 + Season_Code` with an automated assertion: `assert max(train_period) < min(val_period)`.
  - **3. Chronological Expanding-Window Split:**
    - **Training Window:** `2010 Maha – 2021 Yala` (24 seasons / 192 rows)
    - **Validation CV Folds:** Placed strictly in the observed price regime (`2017 Maha – 2021 Yala`)
    - **Out-of-Sample Test Window:** `2022 Maha – 2024 Yala` (6 crisis & recovery seasons / 48 rows, evaluated via expanding window).
- **Speaker Script (Member 2):**
  > "In small-sample agricultural forecasting, temporal data leakage is the most common pitfall. We enforced two strict safeguards. First, we excluded same-season yield and same-season wholesale prices because neither is known before planting. Second, because our panel contains 8 district-crop rows per season, a standard row-based split could leak the same season across training and validation. We engineered a custom `PeriodTimeSeriesSplit` that groups all rows by unique chronological season index and asserts that every training period precedes every validation period. Hyperparameters were tuned strictly on 2017–2021 validation folds, leaving 2022–2024 as a 100% untouched out-of-sample test window."

---

#### Slide 8: 5-Lens Feature Screening & Spearman + Benjamini–Hochberg Results
- **On-Slide Feature Selection Summary:**
  - **Why 5 Independent Lenses (Fit on Training Set Only)?**
    1. **Spearman Rank Correlation ($\rho$) with Benjamini–Hochberg (BH) FDR Adjustment** (monotonic non-parametric link)
    2. **Mutual Information (MI)** (any non-linear dependence)
    3. **Random Forest Permutation Importance** (out-of-sample validation impact)
    4. **Time-Ordered LASSO Shrinkage** (penalized survival)
    5. **Variance Inflation Factor (VIF)** (collinearity diagnosis)
  - **Key Screening Findings:**
    - **#1 Production Predictor:** Same-season previous year production `Log_Prod_Lag2` ($t-2$) achieved **Spearman $\rho = 0.916$ ($p_{\text{BH}} < 0.0001$) in Badulla** and **$\rho = 0.864$ ($p_{\text{BH}} < 0.0001$) in Nuwara Eliya**, outperforming previous-season lag $t-1$.
    - **Proposed Cultivated Area (`Log_Extent`):** Strong physical driver across all 5 tools (SHAP share `38.2%–42.7%`).
    - **Post-2021 Yield Regime Anchor:** Added `Log_Expected_MinYield` ($\log(\text{Extent}_t \times \min(\text{Yield}_{t-1}, \text{Yield}_{t-2}))$) and `Rainfall_Lag1`.
- **Speaker Script (Member 2):**
  > "Rather than guessing predictors, we screened all candidate lags through five independent statistical lenses on the training set, led by Spearman rank correlation with Benjamini-Hochberg false discovery rate adjustment. Our screening revealed a critical domain insight: because Maha and Yala have distinct monsoon and cropping patterns, same-season last-year production (`Log_Prod_Lag2`, $t-2$) is the number-one correlate of current production, reaching a Spearman rho of 0.92 in Badulla and 0.86 in Nuwara Eliya. Combining `Log_Prod_Lag2` with proposed `Log_Extent`, `Log_Prod_Lag1`, `Rainfall_Lag1`, and our conservative minimum expected yield anchor formed our final Stage-1 predictor set."

---

#### Slide 9: Stage-1 Exogenous Production Forecasting — Why Log-Log Ridge/Huber Beats RF
- **On-Slide Model Comparison (DSS Suitability vs. Raw Accuracy):**
  - **Models Benchmarked:** Seasonal Naïve ($t-2$), Random Forest Regressor, Log-Log Ridge Regression ($L_2$ penalty), and Log-Log Huber Regressor (outlier-robust linear loss).
  - **The Partial Dependence (PDP) Discovery:**
    - In a Decision-Support Simulator, an officer drags the **Proposed Extent slider** from `80%` to `120%` of baseline acreage.
    - **Random Forest Failure Mode:** Tree splits produce a **jagged step-function** with flat zero-response plateaus whenever extent moves within a leaf node.
    - **Log-Log Ridge & Huber Advantage:** Deliver a **smooth, biologically valid monotonic elasticity curve**:
      $$\widehat{\log Q}_t = \beta_0 + \epsilon \cdot \log(\text{Extent}_t) + \sum \gamma_k X_{k,t} \implies \widehat{Q}(\text{Extent}_{\text{new}}) = \widehat{Q}_{\text{base}} \left(\frac{\text{Extent}_{\text{new}}}{\text{Extent}_{\text{base}}}\right)^{\epsilon}$$
    - Estimated extent elasticities: **$\epsilon = +0.546$ in Badulla** and **$\epsilon = +0.712$ in Nuwara Eliya**.
- **Speaker Script (Member 2):**
  > "When selecting the Stage-1 production model for our DSS, we evaluated both forecasting accuracy and scenario response behavior using Partial Dependence Plots. We discovered that while Random Forest performs reasonably on static points, its response to changing cultivation extent is a jagged step-function with flat plateaus—meaning a planner could increase acreage by 15% and see zero predicted change in output! In contrast, our Log-Log Ridge and Log-Log Huber models capture a smooth, Diminishing Marginal Returns elasticity of +0.55 in Badulla and +0.71 in Nuwara Eliya, making them both more accurate and mathematically sound for scenario simulation."

---

#### Slide 10: Stage-1 Production Forecasting Results (`Mean MT R² = 90.2%`)
- **On-Slide Results Table (Out-of-Sample Test Window: 2022–2024, $N = 48$):**

| District | Model Evolution Stage | Selected Specification | MAE (MT) | MAPE (%) | MT $R^2$ | Log $R^2$ | Extent Elasticity ($\epsilon$) |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **Badulla** | Baseline Ridge (Raw, no Lag 2) | `Ridge (alpha=5.0)` | 1,575.8 | 37.9% | `0.636` | `0.812` | $+0.482$ |
| **Badulla** | **Stage-1 Final (Cleaned + Lag 2)** | **`Enhanced Ridge (alpha=5.0, Win=8)`** | **860.3** | **16.3%** | **`0.852`** | **`0.925`** | **$+0.546$** |
| **Nuwara Eliya** | Baseline Ridge (Raw, with 2024 typo) | `Ridge (alpha=5.0)` | 4,984.0 | 16.0% | `0.527` | `0.884` | $+0.634$ |
| **Nuwara Eliya** | **Stage-1 Final (Cleaned + Lag 2)** | **`Enhanced Huber (alpha=1.0)`** | **2,043.7** | **10.9%** | **`0.953`** | **`0.981`** | **$+0.712$** |
| **Combined Mean** | **Final Production Architecture** | **District-Specific Log-Log Models** | **1,452.0** | **13.6%** | **`0.902` (90.2%)** | **`0.953` (95.3%)** | **$+0.629$** |

- **Speaker Script (Member 2):**
  > "This table summarizes the dramatic improvement in our out-of-sample production forecasts across the 2022–2024 test window. By restoring `Log_Prod_Lag2`, correcting the two MAD-flagged 2024 Maha typos, and accounting for Badulla's post-2021 yield regime, Badulla's metric-ton R-squared jumped from 63.6% to 85.2% with an MAE of just 860 metric tons. In Nuwara Eliya, our Enhanced Log-Log Huber model jumped from 52.7% to 95.3% R-squared in metric tons—and 98.1% in log space—with a MAPE of only 10.9%. Overall, our Stage-1 Production Engine achieves a mean metric-ton R-squared of 90.2%, providing highly reliable harvest volume forecasts for Stage 2. I now invite Weerasuriya to present Module 3."

---

### PART 3: CPI-DEFLATED PRICE FORECASTING & EXPLAINABLE AI (SHAP) (Member 3: H.R. Weerasuriya)

#### Slide 11: The 2022–2024 Macroeconomic Crisis & CPI-Deflated Log-Ratio Target
- **On-Slide Mathematical Formulation:**
  - **Why Standard Nominal Level Models Failed on 2022–2024 (`9A`–`9K` Diagnosis):**
    - Between 2010 and 2020, nominal farm-gate prices rarely exceeded `Rs. 154/kg`.
    - During the 2022–2024 economic crisis (49.7% annual CPI spike, currency depreciation, fuel/fertilizer shock), nominal prices surged up to **`Rs. 372/kg`**.
    - Tree models (Random Forest) cannot extrapolate above their training maximum (`Rs. 154/kg`), resulting in severe downward bias on nominal levels.
  - **Our Two-Part Solution:**
    1. **Macroeconomic CPI Deflation (Constant 2021 Rupees):**
       $$\text{RealPrice}_t = \frac{\text{NominalPrice}_t}{\text{CPI}_t / \text{CPI}_{2021}}$$
    2. **Stationary Seasonal Log-Ratio Target (Anchored to Same Season Last Year, $t-2$):**
       $$y_t = \log(\text{RealPrice}_t) - \log(\text{RealPrice}_{t-2}) \implies \widehat{\text{RealPrice}}_t = \text{RealPrice}_{t-2} \cdot \exp(\hat{y}_t)$$
- **Speaker Script (Member 3):**
  > "Thank you, Absheer. I am Weerasuriya, and I will present Module 3: our Farm-Gate Price Forecasting and Explainable AI Engine. In our early experiments predicting raw nominal prices, every model hit a wall during 2022–2024. Why? Because the 2022 macroeconomic crisis caused nominal vegetable prices to double or triple up to 372 rupees per kilo—far outside the 154-rupee maximum seen in the training data, where tree models cannot extrapolate. We solved this by first deflating all nominal prices into Constant 2021 Real Rupees using the official Sri Lanka Consumer Price Index, and second, formulating our target as a stationary seasonal log-ratio relative to the same season of the previous year ($t-2$). This allows all models—including trees and ensembles—to predict relative real price movements across any inflation regime."

---

#### Slide 12: Resolving the Supply–Price Elasticity Paradox (`10A`–`10B` & TreeSHAP)
- **On-Slide Global TreeSHAP Attribution Table & Elasticity Verdict:**
  - **Empirical Elasticity Test (`10A`):** Pooled regression of seasonal farm-gate price on district harvest volume yielded **$\beta = -0.03$ ($95\%\text{ CI}: [-0.20, +0.14]$)**—statistically indistinguishable from zero!
  - **Global TreeSHAP Attribution Across RF, Gradient Boosting & Ridge:**

| Predictor Category | Specific Engineered Feature | RF SHAP (%) | GB SHAP (%) | Ridge SHAP (%) | **Mean SHAP Share (%)** |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **1. Past Farm-Gate Price Memory** | `FG_SeasonalChange_Lag2` (YoY Momentum) | 47.0% | 36.1% | 36.2% | **39.8%** |
| **1. Past Farm-Gate Price Memory** | `Log_Real_FG_Lag2` (Same-Season Price Anchor) | 22.4% | 21.8% | 30.9% | **25.0%** |
| **1. Past Farm-Gate Price Memory** | `FG_Lag1_vs_Lag2` (Short-Run Price Change) | 7.8% | 5.9% | 8.4% | **7.4%** |
| **2. Lagged Supply Memory** | `Prod_SeasonalChange_Lag1` ($t-1$ vs $t-3$) | 8.6% | 14.4% | 15.9% | **13.0%** |
| **3. Wholesale Market Spread** | `Log_Real_WS_Lag2` + `WS_Lag1_vs_FG_Lag2` | 9.6% | 13.4% | 3.6% | **8.8%** |
| **4. Current District Supply Shock** | **`Current_Prod_SeasonalChange` ($t$ vs $t-2$)** | **2.1%** | **2.9%** | **4.1%** | **3.0%** |
| **5. Weather / Rainfall** | `Rainfall_Lag2` (Seasonal Rainfall $t-2$) | 2.4% | 5.5% | 0.8% | **2.9%** |

- **Speaker Script (Member 3):**
  > "Here is the most important scientific finding of our project. Both classical Cobweb theory and conventional agrarian planning assume that when a district produces more in a season, its seasonal farm-gate price falls proportionally. However, when we tested the empirical elasticity across our 30-season panel, the pooled elasticity was minus 0.03, with a 95% confidence interval spanning zero. To understand why, we deployed TreeSHAP across Random Forest, Gradient Boosting, and Ridge models. The SHAP attributions are unmistakable: Past Farm-Gate Price Memory accounts for 72.2% of predictions, and lagged production change accounts for 13.0%—meaning historical market memory drives 85.2% of seasonal price formation. In contrast, current-season single-district production shock explains only 3.0%! Economically, this happens because upcountry vegetables are harvested continuously over 60 to 120 days and traded through national Dedicated Economic Centres like Dambulla and Keppetipola, where inter-district arbitrage, transport fuel costs, and cross-vegetable substitution dilute single-district seasonal tonnage."

---

#### Slide 13: Stage-3 XAI-Guided Feature Pruning & Basket Spillover Innovation
- **On-Slide Architecture Progression:**
  - **What SHAP Taught Us to Prune & Add:**
    - **Pruned Low-SHAP Noise:** Removed `Rainfall_Lag2` (`2.9%` SHAP) and noisy wholesale lags (`8.8%` SHAP, which also suffered from `60.2%` missing pre-2015 history).
    - **Engineered 3 High-Signal Domain Anchors:**
      1. **Cross-District Anchor (`HillCountry_FG_Lag2`):** Pooled Badulla–Nuwara Eliya real price index ($r = 0.94$ spatial market integration).
      2. **Cross-Crop Basket Spillover (`District_VegBasket_Lag1/2`):** Captures buyer substitution across the 4 upcountry vegetables.
      3. **2-Year Mean-Reversion Gap (`FG_Gap_vs_Mean2`):** Captures multi-season cyclical reversion after price spikes.
    - **Crop-Selective Two-Stage Supply Integration:** Fed Stage-1 predicted production shock ($\widehat{\log Q}_t - \log Q_{t-2}$) strictly into **Knolkhol × Nuwara Eliya**, where localized market sensitivity boosted Nominal $R^2$ to **91.2%**.
  - **Accuracy Jump Across Stages (2022–2024 Out-of-Sample Test):**
    - Stage-2 Baseline (7 Features): **Nominal $R^2 = +0.394$**, $\text{MAE} = 37.31\text{ Rs/kg}$
    - Stage-3 Pure Farm-Gate (Zero Wholesale Used!): **Nominal $R^2 = +0.604$**, $\text{Dir. Acc.} = 87.5\%$
    - Stage-3 Optimal Crop-Selective XAI Architecture: **Nominal $R^2 = +0.635$**, **$\text{MAE} = 28.76\text{ Rs/kg}$**
- **Speaker Script (Member 3):**
  > "We didn't just use Explainable AI for charts—we used SHAP to re-engineer and optimize our models in Stage 3. Because SHAP showed that lagged rainfall and wholesale lags contributed mostly noise, we pruned them and introduced three domain features capturing spatial and cross-crop market integration: the Hill-Country cross-district price index, the District Vegetable Basket spillover index, and a two-year mean-reversion gap. We also coupled our Stage-1 predicted production shock into Knolkhol Nuwara Eliya, which exhibits strong localized supply sensitivity. This XAI-guided optimization boosted our mean out-of-sample Nominal R-squared from 0.394 up to 0.635 and cut mean absolute error from 37.31 down to 28.76 rupees per kilo—even during the worst economic crisis in Sri Lankan history."

---

#### Slide 14: Optimal Farm-Gate Price Forecasting Results Across All 8 Series
- **On-Slide Master Results Table (2022–2024 Test Window):**

| Vegetable $\times$ District Series | Optimal Feature Architecture | Selected Model | Nominal $R^2$ | Real $R^2$ | MAE (Rs/kg) | Theil's $U_2$ vs. Naïve | Directional Acc. (%) |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **Knolkhol $\times$ Nuwara Eliya** | Two-Stage Supply-to-Price | `GradientBoosting (lr=0.05, d=2)` | **`+0.912`** | **`+0.897`** | **`7.70`** | `0.312` | **83.3%** |
| **Knolkhol $\times$ Badulla** | Mean-Rev + Basket Spillover (Pure FG) | `Ensemble (Huber + GB)` | **`+0.800`** | **`+0.790`** | **`10.15`** | `0.361` | **100.0%** |
| **Leeks $\times$ Nuwara Eliya** | Veg Basket & Seasonal Memory (Pure FG) | `Ridge (alpha=0.5)` | **`+0.795`** | **`+0.775`** | **`14.34`** | `0.352` | **83.3%** |
| **Carrot $\times$ Badulla** | Bayesian Multi-Lag Dynamics | `BayesianRidge` | **`+0.749`** | **`+0.722`** | **`36.71`** | `0.289` | **83.3%** |
| **Carrot $\times$ Nuwara Eliya** | Veg Basket Spillover (Pure FG) | `HuberRegressor (alpha=1.0)` | `+0.568` | `+0.483` | `49.80` | `0.390` | **100.0%** |
| **Leeks $\times$ Badulla** | Ultra-Compact Mean-Rev (Pure FG) | `RandomForest (d=3, leaf=2)` | `+0.538` | `+0.533` | `22.24` | `0.526` | **100.0%** |
| **Cabbage $\times$ Nuwara Eliya** | Distance-Weighted Multi-Lag | `KNN (k=3, distance)` | `+0.420` | `+0.405` | `41.41` | `0.432` | **66.7%** |
| **Cabbage $\times$ Badulla** | SHAP Top-5 Non-Linear | `GradientBoosting (lr=0.03, d=2)` | `+0.295` | `+0.287` | `47.80` | `0.489` | **66.7%** |
| **All 8 Series (Mean)** | **Crop-Selective XAI Architecture** | **Optimal Series Ensembles** | **`+0.635`** | **`+0.611`** | **`28.76`** | **`0.394`** | **85.4% / 77.1%** |

- **Speaker Script (Member 3):**
  > "Looking across all eight district-vegetable series on the 2022–2024 test window, every single series achieves a positive out-of-sample R-squared and beats the Seasonal Naïve benchmark by 47% to 71%, as shown by Theil's U2 values averaging 0.394. Four of our eight series achieve high R-squared values between 75% and 91%: Knolkhol Nuwara Eliya reaches 91.2% with an MAE of just 7.70 rupees per kilo; Knolkhol Badulla reaches 80.0%; Leeks Nuwara Eliya reaches 79.5%; and Carrot Badulla reaches 74.9%. Notice also that half of our winning models require zero wholesale price inputs, relying purely on farm-gate basket spillovers."

---

#### Slide 15: Multi-Window Robustness Benchmark (Pre-Crisis vs. Crisis Windows)
- **On-Slide Multi-Window Evaluation Table:**

| Evaluation Window | Macroeconomic Context | Sample ($N$) | Pooled District $R^2$ | Series Mean $R^2$ | Mean MAE (Rs/kg) | Key Diagnostic Insight |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **2018–2021 (Pre-Crisis Era)** | Normal inflation & stable input supply | $N = 8$ | `+0.610` | `+0.585` | **19.80** | **Cabbage MAE was only `17.3 Rs/kg`** (variance $= 229$ vs. $3,899$ in crisis). |
| **2020–2024 (Modern 5-Yr Era)** | Full cycle: Pre-crisis, Covid, 2022 shock & recovery | $N = 10$ | **`+0.551`** | `+0.507` | **29.42** | Knolkhol achieves `78.9%–80.4%`, Carrot achieves `60.4%–65.2%`. |
| **2023–2024 (Stabilized Era)** | Post-crisis period after 2022 CPI doubling | $N = 4$ | **`+0.557`** | `+0.406` | `39.38` | Cabbage $R^2$ recovers to `35.2%–44.6%` as inflation stabilizes. |
| **2022–2024 (Primary Test Window)** | Peak inflation (`49.7%`), fuel rationing & fertilizer ban | $N = 6$ | `+0.448` | **`+0.635`** | **28.76** | High resilience across extreme macroeconomic turbulence. |

- **Speaker Script (Member 3):**
  > "Examiners might ask why Cabbage had a lower R-squared of 30% to 42% during 2022–2024 compared to 75%–91% on our other crops. To answer this rigorously, we conducted a multi-window evaluation benchmark. During the pre-crisis years of 2018–2021, Cabbage price variance was only 229, and our model's Mean Absolute Error on Cabbage was just 17.3 rupees per kilo! During 2022–2024, Cabbage swung wildly from 53 rupees to 239 rupees within a single year—a 17-fold jump in variance driven by intra-seasonal fuel and transport shocks. Across the broader 10-season modern era from 2020 to 2024, pooled district R-squared reaches +0.551 with a low mean MAE of 29.42 rupees per kilo, confirming strong operational reliability. I now hand over to Kadupitiya to present Module 4 and our live dashboard demonstration."

---

### PART 4: FINANCIAL RISK VALIDATION (`10C`–`10F`) & INTERACTIVE CULTIVATION DSS (Member 4: K.J.N. Kadupitiya)

#### Slide 16: Why Scenario Risk Assessment Replaces Fixed Quotas (`10C`–`10F` Validation)
- **On-Slide Decision-Support Logic:**
  - **The Mathematical Consequence of Low Price Elasticity (`10C` Feasibility Audit):**
    - Because single-district seasonal price elasticity is near zero ($\beta = -0.03$), expected gross revenue $\widehat{\text{Rev}}(\text{Extent}) = \widehat{Q}(\text{Extent}) \times \widehat{P}$ increases monotonically with extent.
    - An unconstrained numerical optimizer would trivially push extent to its upper boundary (`120%` or `140%`), ignoring downside market crash risk!
  - **Our Validated Risk-Management Solution (`10D`, `10E`, `10F`):**
    1. **Biologically Bounded Scenarios (`10D`):** Restrict simulations to historically observed $80\%\text{--}120\%$ extent bands (10th–90th percentile).
    2. **Break-Even Price Drop Thresholds (`10E`):** For any planned production expansion $+\Delta Q\%$, calculate the exact price drop $-\Delta P_{\text{break-even}} = -\frac{\Delta Q}{1 + \Delta Q}$ that wipes out the extra volume gain (e.g., a $+10\%$ production increase loses money if market price drops by $>9.1\%$).
    3. **Leave-One-Year-Out Vulnerability Ranking (`10F`):** Validated across observed history (2016–2024) to flag high-volatility crops (Cabbage & Carrot) with explicit downside risk warnings.
- **Speaker Script (Member 4):**
  > "Thank you, Weerasuriya. I am Kadupitiya, and I will present Module 4: our Financial Risk Validation Engine and Interactive Cultivation DSS Dashboard. A key question we answered in Sections 10C to 10F is: *If district production has near-zero elasticity on seasonal price, how should a decision-support system advise planners?* If you run a naive revenue maximizer when price is flat, it will always tell farmers to plant the maximum possible acreage—which is dangerous if a national market glut occurs. Therefore, our DSS replaces rigid cultivation quotas with three validated risk tools: first, bounding scenarios within historical 80% to 120% acreage limits; second, computing exact break-even price-drop thresholds; and third, validating crop vulnerability rankings using leave-one-year-out cross-validation."

---

#### Slide 17: Calibrating Joint 80% Gross Revenue Uncertainty Intervals
- **On-Slide Statistical Calibration Formula & Audit:**
  - **Why Naive Interval Multiplication Fails:**
    - Multiplying the lower 80% production bound by the lower 80% price bound assumes production errors and price errors fail simultaneously in lockstep ($\rho = +1$), creating overly wide, uncalibrated revenue intervals (`Naive Sigma = 0.63 to 0.79`).
  - **Our Exact Joint Log-Revenue Variance Calibration:**
    - Since $\log(\text{Revenue}_t) = \log(Q_t) + \log(P_t)$, out-of-sample joint residual variance is calibrated using the empirical residual correlation $\rho_{e_Q, e_P} = \text{corr}(e_Q, e_P)$:
      $$\sigma_{\log \text{Rev}} = \sqrt{\sigma_{e_Q}^2 + \sigma_{e_P}^2 + 2\rho_{e_Q, e_P}\sigma_{e_Q}\sigma_{e_P}}, \qquad \text{CI}_{80\%}(\text{Rev}) = \widehat{\text{Rev}} \cdot \exp\left(\pm 1.2816 \cdot \sigma_{\log \text{Rev}}\right)$$
    - Because empirical residual correlation is slightly negative (**$\rho_{e_Q, e_P} = -0.077$ in Badulla** and **$-0.368$ in Nuwara Eliya**), natural volume–price offsetting narrows the joint log-revenue uncertainty by **29% to 44%** while achieving **83.3%–100% empirical out-of-sample coverage** across key series!
- **Speaker Script (Member 4):**
  > "To give agrarian planners actionable financial bands, we calibrated joint 80% uncertainty intervals for Expected Gross Revenue. Simply multiplying the lower production bound by the lower price bound overestimates risk by assuming volume and price errors are perfectly positively correlated. Instead, we derived the exact joint variance in log-revenue space using the empirical out-of-sample error correlation between our production and price models, which is minus 0.077 in Badulla and minus 0.368 in Nuwara Eliya. This natural negative error correlation tightens our 80% revenue bands by nearly a third while maintaining 83% to 100% empirical coverage on our test data."

---

#### Slide 18: Interactive Cultivation DSS + XAI Dashboard Design & Live Demo
- **On-Slide Interface Architecture ([cultivation_dss_dashboard.html](file:///c:/Users/User/OneDrive/KDU/3yr5sem/GPDS/2ProgressReview/cultivation_dss_dashboard.html)):**
  - **UI Design Rationale (Per Manual SD206 Guidelines):**
    - **Top Control Bar:** 4 high-contrast controls (`1. District`, `2. Vegetable`, `3. Planning Horizon [2024 Yala 1-step, 2025 Maha 1-step, 2025 Yala 2-step]`, `4. Proposed Extent Input & 60%–140% Slider`).
    - **Amber Diagnostic Banner:** Explains *why* price is held fixed across extent scenarios ($\beta = -0.03$, `72.2%` SHAP memory) to prevent user misinterpretation.
    - **4 KPI Summary Cards:** Proposed Extent (`Ha`), Forecasted Production (`MT` + 80% range), Indicative Farm-Gate Price (`Rs/kg` + 80% range), Expected Gross Revenue (`Million Rs` + Joint 80% range).
    - **4 Interactive Chart.js Visuals + 2 Audit Tables:**
      1. *Scenario Comparison Bar Chart* (80% to 120% + Custom Slider with 80% error bars)
      2. *Historical Trajectory (2016–2024) + Forecast Chart* (Nominal vs. Real Price & Production)
      3. *Local SHAP Waterfall Breakdown* (Color-coded green/red directional push `%` for the selected forecast)
      4. *Global Diagnostic XAI Bar Chart* (`72.2%` Price Memory vs. `3.0%` Supply Shock)
- **Speaker Script (Member 4 — Transitioning to Live Browser Demo):**
  > "We designed our web interface, `cultivation_dss_dashboard.html`, around low cognitive load and transparent explainability. At the top, planners select the District, Vegetable, Planning Horizon, and adjust Proposed Cultivated Extent via a live slider from 60% to 140%. Immediately below, four KPI cards display the forecasted harvest tonnage, indicative price, and calibrated joint 80% gross revenue range. Crucially, the dashboard pairs every forecast with a live Local SHAP Waterfall chart on the left—showing the exact percentage push of each feature for that specific season—and the Global SHAP diagnostic on the right. Let us now demonstrate the live system."

---

#### Slide 19: System Implementation — Pilot Conversion Plan in DOA / Agrarian Centres
- **On-Slide Implementation Roadmap:**
  - **Recommended Conversion Strategy: Pilot Conversion (Phased Rollout)**
    - *Why Pilot Conversion (Not Direct Cutover)?* Agricultural planning carries high livelihood stakes. Running our DSS as a **Pilot Module in Badulla and Nuwara Eliya District Agrarian Service Centres** alongside existing DOA CROPIX bulletins allows officers to compare 1-step ex-ante forecasts against actual harvest outcomes over 2 seasons (1 full Yala + Maha cycle) with zero disruption.
  - **Zero-Cost Lightweight Deployment Architecture:**
    - **Client Side:** Standalone HTML5/JS/Chart.js engine runs in any standard web browser (even offline in rural Agrarian Service Centres after initial load).
    - **Backend Retraining Pipeline:** Python scripts re-run at the end of each season (every 6 months) when DCS and HARTI publish new seasonal figures.
- **Speaker Script (Member 4):**
  > "For real-world deployment within the Department of Agriculture, we recommend a **Pilot Conversion strategy** in the Badulla and Nuwara Eliya Agrarian Service Centres alongside the existing CROPIX portal. Because our frontend is engineered as a lightweight, self-contained HTML5 and Chart.js application, it requires zero expensive server hardware at rural agrarian centers and even operates offline once loaded, while the Python modeling pipeline updates the JSON weights semi-annually at the end of each Yala and Maha harvest."

---

#### Slide 20: Conclusions, Individual Appraisal & Future Enhancements
- **On-Slide Summary:**
  - **4 Core Conclusions:**
    1. **High Physical Predictability:** Seasonal vegetable production is forecasted with **`90.2%` Mean MT $R^2$ (`95.3%` Log $R^2$)** using proposed extent and same-season lag memory (`Log_Prod_Lag2`, $\rho = 0.92$).
    2. **Supply–Price Paradox Resolved:** TreeSHAP proves seasonal farm-gate prices are governed by **market memory and basket spillovers (`72.2%–85.2%`)** rather than single-district harvest tonnage (**`3.0%`**, $\beta = -0.03$).
    3. **Crisis-Resilient Price Forecasting:** CPI-deflated seasonal log-ratio models with XAI feature pruning achieved **`63.5%` Mean Nominal $R^2$** across all 8 series (reaching **`91.2%` on Knolkhol Nuwara Eliya**, `80.0%` on Knolkhol Badulla, `79.5%` on Leeks, and `74.9%` on Carrot).
    4. **Actionable Risk Decision Support:** The DSS empowers planners with **calibrated joint 80% revenue bands** and **break-even price drop thresholds** rather than rigid, unrealistic planting quotas.
  - **Future Work:**
    - Integrate **weekly Dedicated Economic Centre (DEC) diesel/transport fuel cost indices** and **Sentinel-2 satellite NDVI vegetation metrics** to capture intra-seasonal Cabbage price spikes.
    - Direct REST API integration into the **DOA CROPIX (`digital.doa.gov.lk`)** portal.
- **Speaker Script (Member 4):**
  > "In conclusion, our project demonstrates that seasonal vegetable production in Sri Lanka's central highlands can be forecasted with 90.2% accuracy before the season begins, while our TreeSHAP analysis resolves a long-standing agricultural paradox by showing that seasonal farm-gate prices are driven by market memory and cross-vegetable basket spillovers rather than localized district tonnage. Even across the historic 2022–2024 economic crisis, our CPI-deflated log-ratio models achieved a mean R-squared of 63.5% and up to 91.2% on Knolkhol. In future work, integrating weekly DEC transport fuel indices and satellite NDVI vegetation data will further enhance intra-seasonal Cabbage forecasting, ready for direct API integration into the Department of Agriculture's CROPIX platform. Thank you, and we now welcome your questions and individual module demonstrations!"

---

## 10-Minute Individual Demonstration & Viva Defense Guide (Chapter 7 of KDU Manual — 30% of Total Grade!)

> [!IMPORTANT]
> **How Chapter 7 (Page 24) Grades Your Demonstration:**
> Each member is interviewed **in isolation for 10 minutes** to demonstrate and explain the functionality and development aspects of **their assigned module**, followed by a group Q&A. Here is the exact 10-minute checklist and top viva question/answer for each of your 4 members:

### Member 1: E.J. Wijethilaka — Module 1 (Data Harmonization, Pre-Backcast EDA & Anomaly Audit)
- **What to Have Open on Your Screen:**
  1. [Group project EDA presentation.pdf](file:///c:/Users/User/OneDrive/KDU/3yr5sem/GPDS/2ProgressReview/Group%20project%20EDA%20presentation.pdf) (Slides 9–22 showing the 2001–2025 raw dataset, missing value tables, Shapiro-Wilk tests, and Q-Q plots).
  2. [Book1_Commented_EDA.ipynb](file:///c:/Users/User/OneDrive/KDU/3yr5sem/GPDS/2ProgressReview/Book1_Commented_EDA.ipynb) & [vegetable_model_prep (2).ipynb](file:///c:/Users/User/OneDrive/KDU/3yr5sem/GPDS/2ProgressReview/vegetable_model_prep%20(2).ipynb) (Sections 1, 2, 3, and 3A).
- **Your 10-Minute Demo Flow:**
  - **Min 0–3:** Show how you merged DCS (production/extent), HARTI (farm-gate/wholesale prices), and Met Dept (rainfall) data, and found `20.4%` missing farm-gate prices (pre-2015) and `60.2%` missing wholesale prices.
  - **Min 3–6:** Show the backcast audit in Section 2 of `vegetable_model_prep (2).ipynb`: demonstrate why 2010–2014 backcast prices had zero standard deviation ($\text{SD}=0.00$) and why filtering price validation to `2016/2017+` prevented artificial data leakage.
  - **Min 6–10:** Show the robust $\text{MAD} > 4$ outlier detector in Section 3A: explain why you **kept** the 2016 glut and 2022 inflation crisis (real events) but **corrected** the 2024 Maha Nuwara Eliya Leeks (`57.67 MT/Ha` impossible yield) and Badulla Knolkhol (`1,195.6 Ha` copy-paste typo) using strictly prior $t-2$ same-season values.
- **Top Examiner Question & Winning Answer:**
  - *Q: "Why didn't you just delete or winsorize all 27 price outliers flagged by IQR/MAD?"*
  - *A:* "Because 25 of those 27 price points occurred during the 2021–2024 economic crisis or the 2016 Maha cabbage glut. Those are real macroeconomic regime shifts, not data-entry typos. If we deleted or capped them, our model would look artificially good on paper but fail completely in real-world crisis conditions. We only corrected the 2 rows where physical biological yield ($\text{MT/Ha}$) exceeded $\text{MAD} > 4$ due to obvious recording errors."

### Member 2: A.M. Absheer — Module 2 (Leak-Free Feature Screening & Stage-1 Production Engine)
- **What to Have Open on Your Screen:**
  1. [Vegetable_EDA_Spearman_Variable_Selection_new1.ipynb](file:///c:/Users/User/OneDrive/KDU/3yr5sem/GPDS/2ProgressReview/Vegetable_EDA_Spearman_Variable_Selection_new1.ipynb) (Sections 6–11 for Spearman + BH FDR, and Section 19.1 for Stage-1 Production optimization).
  2. [vegetable_model_prep (2).ipynb](file:///c:/Users/User/OneDrive/KDU/3yr5sem/GPDS/2ProgressReview/vegetable_model_prep%20(2).ipynb) (Section 7B for the 5-lens feature selection table).
- **Your 10-Minute Demo Flow:**
  - **Min 0–3:** Explain how chronological lag features ($t-1$ to $t-4$) are generated strictly inside each `District × Vegetable` group (`groupby(['district', 'vegetable']).shift(k)`) so Badulla never leaks into Nuwara Eliya.
  - **Min 3–6:** Walk through the 5-lens feature selection table (Spearman with Benjamini–Hochberg FDR, Mutual Information, RF Permutation Importance, LASSO, VIF) and show why `Log_Prod_Lag2` ($\rho = 0.916$ in Badulla, $0.864$ in Nuwara Eliya) + `Log_Extent` were selected while same-season yield was excluded as target leakage.
  - **Min 6–10:** Show the Stage-1 Production results (`Enhanced Log-Log Ridge` in Badulla at `85.2% MT R²` and `Enhanced Huber` in Nuwara Eliya at `95.3% MT R²`, averaging **90.2%**) and explain the Partial Dependence comparison showing why Ridge/Huber gives a smooth elasticity curve whereas Random Forest gives a jagged step-function.
- **Top Examiner Question & Winning Answer:**
  - *Q: "Why is lag-2 production (`t-2`) a much stronger predictor than lag-1 production (`t-1`)?"*
  - *A:* "Because our time step is agricultural season (Maha vs. Yala), not calendar year. Lag-1 ($t-1$) is the *opposite* monsoon season (e.g., predicting Maha from Yala), whereas Lag-2 ($t-2$) is the *exact same monsoon season of the previous year* (predicting Maha from last year's Maha). That seasonal agronomic memory is why Spearman correlation reaches 0.92 at Lag-2."

### Member 3: H.R. Weerasuriya — Module 3 (CPI-Deflated Log-Ratio Price Engine & TreeSHAP XAI)
- **What to Have Open on Your Screen:**
  1. [Vegetable_EDA_Spearman_Variable_Selection_new1.ipynb](file:///c:/Users/User/OneDrive/KDU/3yr5sem/GPDS/2ProgressReview/Vegetable_EDA_Spearman_Variable_Selection_new1.ipynb) (Sections 15, 18, 19.2, and 20).
  2. [price_regression_models.ipynb](file:///c:/Users/User/OneDrive/KDU/3yr5sem/GPDS/2ProgressReview/price_regression_models.ipynb) and the SHAP CSVs ([xai_shap_price_feature_importance.csv](file:///c:/Users/User/OneDrive/KDU/3yr5sem/GPDS/2ProgressReview/eda_variable_selection_outputs/xai_shap_price_feature_importance.csv), [xai_enhanced_best_price_models.csv](file:///c:/Users/User/OneDrive/KDU/3yr5sem/GPDS/2ProgressReview/eda_variable_selection_outputs/xai_enhanced_best_price_models.csv)).
- **Your 10-Minute Demo Flow:**
  - **Min 0–3:** Explain the CPI deflation formula ($\text{Real}_t = \text{Nominal}_t / (\text{CPI}_t / \text{CPI}_{2021})$) and the Seasonal Log-Ratio target ($y_t = \log(\text{Real}_t) - \log(\text{Real}_{t-2})$) and show how `PeriodTimeSeriesSplit` prevents same-season rows from leaking across train/validation folds.
  - **Min 3–6:** Present the **Global TreeSHAP Attribution** table and plot: demonstrate that Past Farm-Gate Price Memory explains **72.2%**, Lagged Production explains **13.0%**, Wholesale spread explains **8.8%**, and Current-Season District Production Shock explains only **3.0%** ($\beta = -0.03$).
  - **Min 6–10:** Show how XAI-guided feature pruning (removing noisy rainfall/wholesale lags and adding `HillCountry_FG_Lag2` and `District_VegBasket_Lag1/2`) raised mean Nominal $R^2$ from `+0.394` to **`+0.635`** (and **`+0.912` on Knolkhol Nuwara Eliya** with Two-Stage supply coupling).
- **Top Examiner Question & Winning Answer:**
  - *Q: "How did you reconstruct Nominal Rupee predictions from the Real Log-Ratio model, and is there any look-ahead leakage?"*
  - *A:* "The model predicts the real seasonal log-ratio $\hat{y}_t$. We exponentiate and multiply by observed $\text{RealPrice}_{t-2}$ ($100\%$ known two seasons prior) to get $\widehat{\text{RealPrice}}_t = \text{RealPrice}_{t-2} \cdot e^{\hat{y}_t}$. Both Real $R^2$ (`+0.611`) and Nominal $R^2$ (`+0.635`, reconstructed conditional on the macro CPI index) are reported transparently side-by-side so examiners can evaluate pure real price skill independently of macroeconomic inflation."

### Member 4: K.J.N. Kadupitiya — Module 4 (Financial Risk Validation `10C`–`10F` & Interactive DSS Dashboard)
- **What to Have Open on Your Screen:**
  1. [cultivation_dss_dashboard.html](file:///c:/Users/User/OneDrive/KDU/3yr5sem/GPDS/2ProgressReview/cultivation_dss_dashboard.html) open live in your web browser.
  2. [vegetable_model_prep (2).ipynb](file:///c:/Users/User/OneDrive/KDU/3yr5sem/GPDS/2ProgressReview/vegetable_model_prep%20(2).ipynb) (Sections `10C`, `10D`, `10E`, `10F`) & [dss_uncertainty_calibration_audit.csv](file:///c:/Users/User/OneDrive/KDU/3yr5sem/GPDS/2ProgressReview/eda_variable_selection_outputs/dss_uncertainty_calibration_audit.csv).
- **Your 10-Minute Demo Flow:**
  - **Min 0–3:** Explain why fixed optimization quotas are mathematically invalid when price elasticity is near zero (`10C`), and show how `10E` and `10F` calculate **Break-Even Price Drop Thresholds** and **Leave-One-Year-Out Vulnerability Rankings**.
  - **Min 3–6:** Explain the **Joint 80% Gross Revenue Uncertainty Calibration** formula ($\sigma_{\log \text{Rev}} = \sqrt{\sigma_Q^2 + \sigma_P^2 + 2\rho_{Q,P}\sigma_Q\sigma_P}$) and show how accounting for $\rho_{Q,P} = -0.077 / -0.368$ narrows naive revenue intervals by ~30% while maintaining 83%–100% out-of-sample coverage.
  - **Min 6–10:** **Live Interactive Browser Demo of `cultivation_dss_dashboard.html`:**
    - Select `Nuwara Eliya` $\rightarrow$ `Knolkhol` $\rightarrow$ `2025 Maha (1-Step Ex-Ante Demo)`. Point out the KPI cards (`324.1 Ha`, `4,945.8 MT`, `156.25 Rs/kg`, `772.77 M Rs`).
    - Drag the **Proposed Extent Slider** from `100%` to `115%` and show how Forecasted Production and Expected Gross Revenue update dynamically in the chart and table using the smooth log-log elasticity ($\epsilon = +0.712$).
    - Switch to `Badulla` $\rightarrow$ `Carrot` and point out the **Local SHAP Waterfall** chart explaining the exact directional feature pushes (`%`) for that forecast.
- **Top Examiner Question & Winning Answer:**
  - *Q: "When you move the Proposed Extent slider in the dashboard, why does Forecasted Production change while Indicative Farm-Gate Price stays constant?"*
  - *A:* "That is an intentional, empirically validated design choice explained in our dashboard's diagnostic banner. As shown in our `dss_price_sensitivity_check.csv` and TreeSHAP audit, single-district seasonal production elasticity on price is $-0.03$ (indistinguishable from zero), and feeding uncalibrated supply shocks into non-elastic crops actually degraded out-of-sample price accuracy in 7 of 8 series. Holding indicative price fixed across single-district extent scenarios prevents false precision while allowing planners to evaluate volume and revenue ranges alongside break-even price sensitivity thresholds."
