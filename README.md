# 📚 Economics Education as a Tool for Combating Unemployment in Nigeria
 
> **Education Economics | Labour Market | ARDL Econometrics | Human Capital | Nigeria**
 
---
 
## 🔍 Overview
 
This repository presents an empirical investigation into whether **economics education significantly reduces unemployment in Nigeria**, using **35 years of annual time series data (1990–2024)** and an **Autoregressive Distributed Lag (ARDL) bounds testing framework**.
 
The study addresses a critical paradox: Nigeria has simultaneously expanded tertiary education enrolment and experienced persistently high youth unemployment — raising fundamental questions about curriculum quality, public funding adequacy, and structural labour market barriers.
 
---
 
## 📋 Abstract
 
Three econometric models examine the economics education–unemployment nexus:
- **Model 1 (ARDL):** Impact of educational attainment on unemployment
- **Model 2 (ARDL):** Education's contribution to employment creation and self-reliance
- **Model 3 (OLS):** Macroeconomic challenges as moderators of education's employment returns
**Core Findings:**
- ✅ **H₀₁ Rejected:** Educational attainment significantly reduces unemployment long-run (β = −0.156, p = 0.028)
- ✅ **H₀₂ Rejected:** Education significantly promotes employment creation (β = +0.167, p = 0.027)
- ⚠️ **H₀₃ Partially Rejected:** Macroeconomic challenges (inflation, population growth) moderate education's employment returns (F = 5.489, p = 0.002)
- 🔑 **Government education expenditure** has the strongest long-run effect of all variables (β = −0.892 on unemployment; β = +0.945 on employment)
- 📉 Nigeria's education spending averages **0.61% of GDP** — critically below the UNESCO benchmark of **6%**
---
 
## 🧮 Methodology
 
### Data Sources
 
| Source | Variables Covered |
|---|---|
| World Bank Development Indicators (WDI) | GDP growth, educational attainment, inflation, population growth |
| ILO – ILOSTAT | Unemployment rate |
| UNESCO Institute for Statistics | Government expenditure on education |
| National Bureau of Statistics (NBS) | Nigeria-specific labour market data |
 
**Period:** 1990–2024 | **Observations:** N = 35 | **Software:** EViews + Excel + Power BI
 
### Variables
 
| Variable | Symbol | Measurement | Expected Sign |
|---|---|---|---|
| Unemployment Rate | `UEMP` | % of total labour force | Dependent |
| Employment Rate | `EMP` | 100 − UEMP | Dependent |
| Educational Attainment | `EDU` | % population with bachelor+ | **−** |
| Govt. Expenditure on Education | `GEXEDU` | % of GDP | **−** |
| GDP Growth Rate | `GDPG` | Annual % change | **−** |
| Inflation Rate | `INFL` | Consumer price index % | **+** |
| Population Growth | `POPG` | Annual % change | **+** |
 
### Model Equations
 
**Model 1 — Unemployment (ARDL):**
```
ΔUEMPt = α₀ + ΣβᵢΔUEMPt₋ᵢ + ΣγⱼΔEDUt₋ⱼ + ΣδₖΔGEXEDUt₋ₖ + ΣηₘΔGDPGt₋ₘ
         + θ₁UEMPt₋₁ + θ₂EDUt₋₁ + θ₃GEXEDUt₋₁ + θ₄GDPGt₋₁ + εt
```
 
**Model 2 — Employment Creation (ARDL):**
```
ΔEMPt = α₀ + ΣβᵢΔEMPt₋ᵢ + ΣγⱼΔEDUt₋ⱼ + ΣδₖΔGEXEDUt₋ₖ
        + θ₁EMPt₋₁ + θ₂EDUt₋₁ + θ₃GEXEDUt₋₁ + εt
```
 
**Model 3 — Challenges (OLS):**
```
UEMPt = β₀ + β₁EDUt + β₂GEXEDUt + β₃INFLt + β₄POPGt + εt
```
 
### Estimation Pipeline
 
```
Annual Data 1990–2024 (N=35)
        ↓
ADF Unit Root Tests → Mixed I(0)/I(1) orders confirmed
        ↓
ARDL Selected (handles mixed integration, small samples)
        ↓
Bounds Test → F-stats: 6.892 (Model 1) & 7.345 (Model 2) > upper bound 4.35
        ↓
Long-Run Coefficient Estimation
        ↓
Error Correction Models (ECM)
        ↓
OLS Challenges Model (Model 3)
        ↓
Diagnostic Tests (Serial Correlation, Heteroscedasticity, Normality, CUSUM)
        ↓
Hypothesis Testing & Policy Recommendations
```
 
---
 
## 📊 Key Results
 
### Descriptive Statistics (1990–2024)
 
| Variable | Mean | Std. Dev. | Min | Max |
|---|---|---|---|---|
| UEMP (%) | 4.029 | 0.585 | 2.989 | 5.742 |
| EDU (%) | 8.135 | 1.681 | 3.477 | 10.965 |
| GDPG (%) | 4.291 | 3.857 | −2.035 | 15.329 |
| GEXEDU (% GDP) | **0.605** | 0.190 | 0.288 | 0.919 |
| INFL (%) | **18.372** | 15.676 | 5.388 | 72.836 |
| POPG (%) | 2.582 | 0.224 | 2.093 | 2.803 |
 
> ⚠️ Education spending averages just 0.61% of GDP — 10× below UNESCO's 6% benchmark
 
### Unit Root Tests (ADF)
 
| Variable | Level | 1st Diff. | Order |
|---|---|---|---|
| UEMP | −2.234 | −5.892*** | I(1) |
| EDU | −1.876 | −6.234*** | I(1) |
| GDPG | **−4.123*** | — | **I(0)** |
| GEXEDU | −2.456 | −5.678*** | I(1) |
| INFL | −3.234* | −6.891*** | I(1) |
| POPG | −2.567 | −5.456*** | I(1) |
 
> Mixed I(0)/I(1) → ARDL is the appropriate framework
 
### Bounds Test (Cointegration Confirmed)
 
| Model | F-Statistic | 5% Upper Bound I(1) | Decision |
|---|---|---|---|
| Model 1: UEMP = f(EDU, GEXEDU, GDPG) | **6.892** | 4.35 | ✅ Cointegrated |
| Model 2: EMP = f(EDU, GEXEDU) | **7.345** | 4.35 | ✅ Cointegrated |
 
### Long-Run Coefficients Summary
 
| Variable | Effect on UEMP | Effect on EMP | Significance |
|---|---|---|---|
| **EDU** | −0.156 | +0.167 | p < 0.05 ✅ |
| **GEXEDU** | **−0.892** | **+0.945** | p < 0.05 ✅ |
| GDPG | −0.089 | — | p < 0.05 ✅ |
| INFL | +0.009 | — | p = 0.111 |
| POPG | −0.856 | — | p < 0.05 ✅ |
 
### Error Correction Models
 
| Model | ECM Coefficient | Adjustment Speed | Significance |
|---|---|---|---|
| Model 1 (Unemployment) | −0.634 | **63.4% per year** | p < 0.001 *** |
| Model 2 (Employment) | −0.589 | **58.9% per year** | p < 0.001 *** |
 
### Hypothesis Testing
 
| Hypothesis | Key Statistic | Decision |
|---|---|---|
| H₀₁: EDU → no influence on employment | β = −0.156, p = 0.028 | ✅ **Rejected** |
| H₀₂: EDU → no contribution to self-reliance | β = +0.167, p = 0.027 | ✅ **Rejected** |
| H₀₃: Challenges → do not hinder EDU effectiveness | F = 5.489, p = 0.002 | ⚠️ **Partially Rejected** |
 
### Diagnostic Tests (All Pass ✓)
 
| Test | Result | Inference |
|---|---|---|
| Breusch-Godfrey LM | p > 0.05 (all models) | No serial correlation |
| Heteroscedasticity | p > 0.05 (all models) | Homoscedastic residuals |
| Jarque-Bera | p > 0.05 (all models) | Normally distributed residuals |
| CUSUM | Stable (all models) | Parameter stability confirmed |
 
---
 
## 🧭 Theoretical Frameworks
 
| Theory | Scholar(s) | Role in Study |
|---|---|---|
| **Keynesian Theory of Unemployment** | Keynes (1936) | Aggregate demand deficit → cyclical unemployment; justifies fiscal policy |
| **Human Capital Theory** | Schultz (1961), Becker (1964) | Education raises productivity and employability |
| **Labour Market Signalling Theory** | Spence (1973) | Credentials signal competence to employers → better job matching |
| **Human Development Theory** | Sen (1999) | Education expands capabilities and freedoms → meaningful labour participation |
 
---
 
## 🔑 The Central Insight: Education Is Necessary But Not Sufficient
 
```
Education alone: β = −0.156  (modest effect)
                      ↓
Government funding quality: β = −0.892  (6× stronger effect)
                      ↓
Macroeconomic environment: inflation (0.611% → 6% GDP) and stability
                      ↓
Curriculum alignment: practical vs. theoretical content
                      ↓
Structural barriers: access to credit, industry linkages, infrastructure
```
 
> Investing in **quality** of education (funding, curriculum, industry linkages) yields far greater
> returns than simply expanding enrollment numbers.
 
---
 
## ⚠️ Key Policy Concerns
 
| Problem | Evidence |
|---|---|
| 📉 Chronic underfunding | Avg. GEXEDU = 0.61% of GDP vs. UNESCO benchmark of 6% |
| 💭 Theoretical curriculum gap | >75% rated entrepreneurship curricula as only moderately designed |
| 👔 Graduate-labour market mismatch | 15.2% graduate unemployment; employers cite skills deficiencies |
| 🏭 Jobless growth pattern | Economic expansion not generating proportionate formal employment |
| 📈 Macro instability | Avg. inflation 18.4%; peaked at 72.84% (SAP era, mid-1990s) |
| 👶 Demographic pressure | Nigeria projected 3rd most populous country globally by 2050 |
 
---
 
## ✅ Recommendations
 
### Fiscal & Policy
1. **Increase Education Funding** — Roadmap to UNESCO 6% of GDP benchmark, with ring-fenced allocations for curriculum reform, teacher training, and entrepreneurship infrastructure
2. **Macroeconomic Stabilisation** — Inflation control and fiscal discipline as prerequisites for maximising education's employment dividend
3. **Youth Employment Frameworks** — Graduate entrepreneurship financing, structured apprenticeships, and job creation in agriculture, manufacturing, and technology
### Curriculum & Institutional
4. **Practical Curriculum Reform** — Problem-based learning, financial literacy modules, data analytics, and real-world economic applications
5. **Mandatory Entrepreneurship Education** — Business incubation centres, startup ecosystems, and seed-funding within institutions
6. **Industry-Education Partnerships** — Formal school-to-industry linkages; Germany's dual education system as benchmark
7. **Nigeria-Specific Content** — Real-sector economics, agricultural economics, digital economy, and adaptation of Western economic models to Nigerian realities
### Research & Data
8. **Improve Data Collection** — Disaggregated graduate employment outcomes by field of study, institution, and region
9. **Future Studies** — Primary survey data, panel comparisons across Sub-Saharan Africa, digital economy-specific research
---
 
## 📁 Repository Structure
 
```
📦 economics-education-unemployment-nigeria
├── 📄 README.md                             ← This file
├── 📄 journal_article.docx                  ← Full journal-formatted article
├── 📄 full_project_report.docx              ← Original research project
├── 📊 data/
│   └── nigeria_edu_unemployment_1990_2024.xlsx  ← Annual time series dataset
└── 📈 outputs/
    ├── unit_root_tests.txt                  ← ADF results (EViews output)
    ├── bounds_test.txt                      ← ARDL bounds test results
    ├── ardl_model1.txt                      ← Unemployment model output
    ├── ardl_model2.txt                      ← Employment model output
    ├── ols_model3.txt                       ← Challenges model output
    └── diagnostic_tests.txt                ← Post-estimation tests
```
 
---
 
## 🌍 Related Empirical Studies
 
| Study | Method | Key Finding |
|---|---|---|
| Ramzan et al. (2018) | Panel ARDL-PMG | 1% increase in education expenditure → 0.165% decrease in unemployment |
| Binuomoyo (2020) | OLS (27 years, Nigeria) | Educational capacity increased but economy cannot absorb graduates |
| Adeyemi & Ogunsanmi (2021) | Time series (ADF/PP/KPSS) | Mixed effects of education levels on employment across Nigeria |
| Seyingbo (2020) | OLS / Okun's Law | Nigeria's growth-unemployment nexus diverges from standard patterns |
| Efunbajo et al. (2022) | Social opportunity function | 'Jobless growth' — GDP expansion without proportionate employment creation |
| Chukwu et al. (2021) | Multiple Regression | Practical entrepreneurship training → significant unemployment reduction |
| Iweh et al. (2021) | Mixed methods (705 respondents) | >75% rate EEP curricula as only moderately designed |
| Oluwaseun & Adebayo (2025) | Policy analysis | Only 9% of Nigerian youth aged 15–34 participate in entrepreneurial activities |
 
---
 
## 📚 Citation
 
```
Seun, O. (2025). Economics education as a tool for combating unemployment in Nigeria:
An ARDL time-series analysis, 1990–2024 [Research Project]. Nigeria.
```
 
**BibTeX:**
```bibtex
@thesis{seun2025econeduc,
  author  = {Seun, O.},
  title   = {Economics Education as a Tool for Combating Unemployment in Nigeria:
             An ARDL Time-Series Analysis},
  year    = {2025},
  type    = {Research Project},
  address = {Nigeria}
}
```
 
---
 
## 🔖 Keywords
 
`Economics Education` · `Unemployment` · `ARDL` · `Cointegration` · `Human Capital` · `Labour Market` · `Nigeria` · `Government Education Expenditure` · `Employment Creation` · `Entrepreneurship` · `Youth Unemployment` · `Time Series` · `Error Correction Model`
 
---
 
*© 2025 Seun, O. — Economics Education Research, Nigeria*
