# Transfusion demand prediction for surgical patients (MSBOS)

English | [한국어](README.ko.md)

How many red-cell units will each surgical patient need? Hospitals usually order blood by the MSBOS (Maximum Surgical Blood Order Schedule), a fixed amount per surgery type. This multicenter study builds patient-level prediction models on data from two tertiary hospitals and compares them with MSBOS.

> **Status.** M.S. thesis and a Ministry of Health and Welfare project. The manuscript is under revision at PLOS ONE. The figure and numbers below come from the submitted manuscript and **may change in the revision**. Oral presentation at the KOSMI Fall Conference 2024; selected as one of the 2026 Top 30 Health and Medical R&D Achievements.

![Study flow and results](docs/images/study-figure.png)

## What the code does

1. **Load and standardize** (R, `scripts/01–02`): read each hospital's extracts and map them to one set of variable names, codes, ranges and units using a data dictionary of about 180 items; map surgery codes to ICD-9.
2. **Build the cohort** (R, `scripts/03`): apply exclusion rules, handle missing values by missing rate (fill 0 / MICE / drop) and remove IQR-based outliers.
3. **Harmonize institutions** (Python, `notebooks/04`): align the two hospitals' data for pooled modeling.
4. **Train and evaluate** (Python, `notebooks/05`): stratified 7:3 split by surgery code; five models (linear regression, random forest, XGBoost, SVR, neural network) trained on each hospital and on both combined, with 10 × 10-fold cross-validation; RMSE, MAE and adjusted R² with bootstrap intervals; SHAP for interpretation; a blood-order simulation that orders exactly what the model predicts.

## Results (submitted manuscript)

- 36,059 surgeries from two tertiary hospitals.
- RMSE vs. MSBOS: 1.670 → 1.491 at Hospital A (about 11% lower) and 2.845 → 1.872 at Hospital B (about 34% lower); integrated adjusted R² 0.632.
- In simulation, ordering by the model would cut red-cell over-ordering by 33%.

## Data availability

Patient data are not included and cannot be shared. They were used under institutional review board approval at each hospital. Paths are read from `MSBOS_DATA_ROOT` and `MSBOS_OUTPUT_ROOT` (see `project_paths.py` and `scripts/00_setup.R`).

## Running

Run order and setup details are in the [Korean README](README.ko.md). Python dependencies are in `requirements.txt`; R packages are listed in `r-packages.txt`.

**Built with:** R · Python · scikit-learn · XGBoost · SHAP · pandas
