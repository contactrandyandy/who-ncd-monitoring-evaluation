# Global & Regional Monitoring & Evaluation (M&E) of Non-Communicable Diseases (2000–2024)

**A Health Informatics & Epidemiological Indicator Assessment Using WHO Global Health Observatory (GHO) Data**

---

## 1. Executive Summary & Evaluation Objective
Non-communicable diseases (NCDs) account for over 70% of global mortality, making standardized indicator tracking essential for national health systems and global health programs. 

This project conducts a longitudinal **Monitoring & Evaluation (M&E) assessment** across **232 countries and territories (2000–2024)** using four core metabolic and behavioral indicators from the **World Health Organization (WHO) Global Health Observatory (GHO)**. The analysis benchmarks **Nigeria (`NGA`)** and the **WHO African Region (`AFR`)** against global trajectories, audits cross-indicator data completeness, and segments countries into policy-action quadrants.

---

## 2. Indicator Metadata & Harmonization (Health Informatics Standard)
To ensure interoperability and accurate longitudinal tracking, raw records were standardized using **ISO-3 country codes**, **WHO regional classifications**, and official **WHO GHO indicator definitions**:

| WHO GHO Code | Indicator Description | Target Population | Valid WHO Modeling Window |
| :--- | :--- | :--- | :--- |
| **`NCD_BMI_30A`** | Adult Obesity Prevalence (BMI ≥ 30 kg/m², age-standardized %) | Adults 18+ years | 2000–2022 |
| **`NCD_HYP_PREVALENCE_A`** | Hypertension Prevalence (age-standardized %) | Adults 30–79 years | 2000–2019 |
| **`NCD_GLUC_04`** | Raised Fasting Blood Glucose / Diabetes Proxy (≥ 7.0 mmol/L or on medication, %) | Adults 18+ years | 2000–2014 |
| **`M_Est_tob_curr`** | Current Tobacco Use Prevalence (age-standardized %) | Population 15+ years | 2022–2024 |

> **Data Quality & Completeness Note:** Auditing revealed asymmetric WHO modeling cycles across indicators (e.g., fasting blood glucose ends in 2014; hypertension ends in 2019; tobacco estimates cover 2022–2024). Rather than introducing imputation bias, baseline-to-endline variance (Δ pp) and Compound Annual Growth Rates (CAGR) were harmonized to each indicator's validated WHO reporting window.

---

## 3. Key Epidemiological & M&E Findings

* **Hypertension Burden Peak & Declining Trajectory (`NCD_HYP_PREVALENCE_A`):**
  * **WHO African Region (`AFR`):** Hypertension prevalence climbed to a peak of **~42.0%** between **2005 and 2010** before declining to **~37.0%** during **2015–2020**, reflecting gradual improvements in blood pressure awareness and treatment coverage.
  * **Global Benchmark:** The global mean peaked at **~38.4%** in **2009–2010** before edging down to **~37.6%** between **2018 and 2020**.
  * **Nigeria (`NGA`) Spotlight:** Nigeria followed the broader `AFR` trajectory—rising to its peak prevalence between **2005 and 2010** before entering a sustained downward trend through 2019.
* **Adult Obesity Divergence (`NCD_BMI_30A`):**
  * The **global mean** remained substantially higher than regional averages throughout the 2000–2022 window, whereas **Nigeria (`NGA`)** and the **WHO African Region (`AFR`)** tracked closely together along a lower, steady upward curve.
* **Accelerated Global Diabetes Growth (`NCD_GLUC_04`):**
  * Raised fasting blood glucose (diabetes proxy) increased at a significantly steeper rate in the **global mean** than in either the **WHO African Region (`AFR`)** or **Nigeria (`NGA`)**, signaling widening metabolic divergence across income regions.

---

## 4. Visual Analytics

### Longitudinal Trajectories: Nigeria (`NGA`) vs. WHO African Region (`AFR`) & Global Mean
![NCD Longitudinal Benchmarks](visuals/01_ncd_longitudinal_benchmarks.png)

### Cross-Indicator Risk Stratification: Policy Action Quadrants (2019)
![Obesity vs Hypertension Policy Quadrants](visuals/02_obesity_hypertension_quadrants_2019.png)

---

## 5. Repository Architecture

```text
who-ncd-monitoring-evaluation/
├── data/
│   ├── cleaned_who_ncd_longitudinal_2000_2024.csv   # Audited & standardized panel dataset
│   └── who_ncd_me_evaluation_harmonized.csv       # Baseline-to-endline variance & CAGR scorecard
├── notebooks/
│   └── 01_who_ncd_me_evaluation.ipynb             # End-to-end Python audit, M&E analysis & visuals
├── visuals/
│   ├── 01_ncd_longitudinal_benchmarks.png         # 300 DPI multi-indicator trend comparison
│   └── 02_obesity_hypertension_quadrants_2019.png # 300 DPI median-segmented policy quadrant plot
└── README.md
```

---

## 6. Tools & Methodology
* **Languages & Libraries:** Python (`pandas`, `numpy`, `matplotlib`, `seaborn`, `kagglehub`)
* **M&E & Health Informatics Techniques:** Primary-key deduplication (`country_code` + `year`), range validation (`0–100%`), regional completeness auditing, harmonized baseline-to-endline variance ($\Delta\text{ pp}$), CAGR modeling, and median-threshold quadrant stratification.
* **Data Source:** World Health Organization (WHO) Global Health Observatory (GHO) OData Repository (via Kaggle: `abdurrahmanhakanacar/who-ncd-and-metabolic-risk-factors-2000-2024`).

---

## 7. How to Reproduce
1. Open `notebooks/01_who_ncd_me_evaluation.ipynb` directly in **Google Colab** or JupyterLab.
2. Run all cells sequentially—the notebook automatically fetches the source dataset via `kagglehub`, executes the data quality audit, generates the harmonized M&E CSVs in `/data`, and exports 300 DPI PNG visuals to `/visuals`.
