# Extubation-outcomes-in-adult-ICU-patients

## Project overview

This capstone explores clinical factors associated with reintubation within 48 hours of extubation in adult ICU patients using MIMIC-IV. The goal is to examine clinical risk factors, compare predictive models, and inform a proposed clinical decision support workflow.

## Methods

- Identified adult ICU extubation episodes and validated the 48-hour outcome.
- Extracted demographics, ventilation history, vital signs, ventilator measurements, and laboratory results. Time-varying measurements came from the six hours before extubation.
- Compared outcome groups using descriptive statistics and standardized mean differences.
- Used complete-case multivariable logistic regression with patient-clustered 95% confidence intervals to estimate adjusted clinical associations.
- Compared logistic regression, random forest, and XGBoost using patient-level development/test separation and grouped cross-validation. Thresholds were selected using development predictions. No oversampling or class weighting was applied.
- Evaluated accuracy, precision, recall, F1-score, AUROC, and supplementary performance measures, along with reintubation timing and hospital outcomes.

## Main findings

The poster reported 21,046 extubation episodes from 18,154 patients, with 1,273 documented reintubations (6.05%). Longer mechanical ventilation and several physiological characteristics were associated with higher adjusted odds of reintubation. XGBoost had the highest observed AUROC (0.739), but limited precision and recall. These findings inform a proposed clinical decision support approach, not a validated clinical intervention.

## How to run

Install dependencies (Python 3.11 recommended):

```bash
python -m pip install -r requirements.txt
jupyter lab
```

Open `capstone_analysis.ipynb`, update `DATA_DIR` in the first code cell, and run the cells in order. The `MIMIC_IV_DIR` environment variable can also set the path.

With `REBUILD = False`, the notebook expects the following files in an authorized local data folder outside this repository:

```text
MIMIC-IV/
  patients.csv
  admissions.csv
  Filtered_final/
    extubation_train_final_cleaned.csv
    extubation_test_final_cleaned.csv
    extubation_outcome_validation.csv
```

To rebuild the cohort, set `REBUILD = True` and place the original `patients.csv`, `admissions.csv`, `icustays.csv`, `d_items.csv`, `d_labitems.csv`, `procedureevents.csv`, `chartevents.csv`, and `labevents.csv` in the local data folder. Rebuilding can overwrite derived files and requires substantial memory and disk space; original source files are not modified.

Results are saved as CSV files under the local `Capstone_improvement_results` directory. The notebook contains no visualization code. The final analysis uses 1,000 patient-cluster bootstrap draws and random seed 42. All cells have been syntax-checked; exact reproduction and the raw-data rebuild still need verification using the original local data.

## Limitations

The study is retrospective and uses single-center data. Missing data, complete-case selection, and unmeasured clinical factors may introduce bias. Low event prevalence limits precision. Internal test results are exploratory; external and prospective validation are needed before clinical use. Adjusted odds are not absolute probabilities, and associations do not establish causation.

## Data access

[MIMIC-IV on PhysioNet](https://physionet.org/content/mimiciv/) requires credentialed access and adherence to its data-use terms. No patient-level data, trained models, or notebook outputs are included. Keep restricted source and derived files outside GitHub and clear notebook outputs before committing. Use the citation for the exact MIMIC-IV version used in the analysis.
