# Predicting Kidney Transplant Waitlist Outcomes & Optimizing Allocation

> 💡 **Plain-language summary:** Since 2015, about 1 in 7 U.S. kidney waitlist registrations has ended with the patient dying or becoming too sick for a transplant. Working with the MediMate Foundation, we used national U.S. waitlist data (OPTN, 2015–2026) to estimate who is most at risk at the time they are listed, how long a transplant is likely to take, and whether those estimates work equally well for every group of patients. These models are research tools, not clinical decision tools.

---

### 👥 **Team Members**

| Name             | GitHub Handle | Contribution                                                             |
|------------------|---------------|--------------------------------------------------------------------------|
| Kai La           | @Kai1708      | EDA: data discovery and pre/post-2021 policy-era analysis; connected the modeling notebooks into one pipeline |
| Valarie TODO     | @vgitau-lab   | EDA: missingness and outlier analysis, BMI cleaning rule                  |
| Sofija Bulatovic | @sofija4      | Baseline classification (logistic regression, random forest, XGBoost), feature engineering, explainability (SHAP) |
| Johnny Aryeetey  | @p1ut6        | Shared prep pipeline (encoding, scaling, labels), calibration and threshold selection |
| Anthony Do       | @anthonysk0215 | Survival and competing-risks modeling, fairness audit                     |
| TODO             | TODO          | TODO                                                                     |

---

## 🎯 **Project Highlights**

- Built a 1-year **adverse-outcome classifier** (died or too sick to transplant) and **time-to-transplant survival models** on **494,862** U.S. kidney waitlist registrations from the OPTN STAR files.
- Tested every model on patients listed **after the March 2021 Acuity Circles allocation policy change**, so results reflect how the models would work under today's rules, not the rules they were trained on.
- Showed that ignoring **competing risks** overstates a patient's chance of a transplant by **7.2 percentage points at 5 years** (66.1% naive vs. 58.9% corrected). We recommend the corrected estimate for any number shown to patients.
- The best classifier flags the riskiest 10% of new listings and catches **24.8%** of adverse outcomes (**2.5× lift**), with well-calibrated probabilities (calibration slope 1.01).
- Ran a **subgroup fairness audit** across age, sex, race/ethnicity, blood type and OPTN region, and reported every gap. The model works **less well for Black candidates** (ROC-AUC 0.625 vs. 0.691 for White candidates), and age alone does not explain the gap.
- Found that the **listing center** explains more of the variation in time to transplant than any individual patient feature, which points to geographic differences in access.
- Used **SHAP** to explain the 1-year risk model for the whole test set and for individual (made-up) patients. **Age at listing** and **physical functioning** drive the estimates most, followed by time on dialysis before listing. We turned these into plain-language explanations for patients and clinicians.

---

## 👩🏽‍💻 **Setup and Installation**

**Pre-requisite:** you need access to the Break Through Tech organization

**1. Clone the repository** 

```bash
git clone https://github.com/Break-Through-Tech/Healthcare-1B-predicting-organ-transplant-waitlist-outcomes-and-optimizing-allocation.git
cd Healthcare-1B-predicting-organ-transplant-waitlist-outcomes-and-optimizing-allocation
```

**2. Create an environment and install dependencies** 

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Use the scikit-learn and xgboost versions noted in `requirements.txt`. The saved model file (`task2_models.joblib`) may not load under other versions. On macOS, XGBoost also needs `brew install libomp`. 

Every notebook also runs on Jupyter Notebook, using the Medimate Python kernel!

**3. Access the dataset**

The team's analytic extract is at `data/kidney_waitlist_analytic.csv.gz`, and every notebook finds it automatically. It comes from the OPTN STAR files and is covered by a **Data Use Agreement**: **DO NOT** copy, upload, or share it outside the team. See [`data/README.md`](data/README.md) for how the raw STAR file was requested and [`data/DATA_DICTIONARY.md`](data/DATA_DICTIONARY.md) for the field definitions.

**4. Set the output folder**

If you use Google Colab to edit your notebooks, remember to upload these results (predictions, trained models, plots) to the team's `Medimate_Outputs` on Google Drive, **never commit to the repo**. 

If you use Jupyter Notebook, save these result to the local folders ```/path/to/model-training-output``` only, then upload them to the team's `Medimate_Outputs` on Google Drive.

```bash
export MEDIMATE_OUTPUT_DIR="/path/to/model-training-output"
```

**5. Run the model training notebooks in this order:** 

Inside (`notebooks/model-training/`):

| Step | Notebook | Reads | Writes |
|---|---|---|---|
| 1 | `task_1_add_categorical_encoding_and_numerical_scaling_pipeline.ipynb` | `data/kidney_waitlist_analytic.csv.gz` | `01_prep_output/modeling_table.parquet`, `prep_config.json` |
| 2 | `task2_baseline_classification.ipynb` | Step 1 output | `02_classification_model_output/` (test predictions, features, models, plots) |
| 3 | `task4_calibration_thresholds.ipynb` | Step 2 predictions | `04_calibration_model_output/` |
| 4 | `task3_survival_competing_risks.ipynb` | Step 1 output | `03_survival_model_output/` |
| 5 | `nov_task2_fairness_audit.ipynb` | Step 2 predictions | `05_fairness_audit_output/` |

All of these models take the post-cleaning output from the EDA steps. 

**6. Run the explainability notebook:**

Inside (`notebooks/model-finalization/`):

| Step | Notebook | Reads | Writes |
|---|---|---|---|
| 6 | `explainability_shap.ipynb` | Step 2 models and test features (`task2_models.joblib`, `task2_test_features.csv`) | `06_explainability_output/shap_beeswarm.png` |

This notebook does not rebuild the data or retrain anything. It loads the exact XGBoost pipeline that Step 2 saved, so if the classification notebook changes, rerun Step 2 first. It prints when the model file was last updated so you can check. `shap` is included in `requirements.txt`.

---

## 🏗️ **Project Overview**

This project was completed as part of the **Break Through Tech AI Program**'s Fall 2026 AI Studio, in which teams of fellows work on a real-world machine learning problem for a host organization under the guidance of a Challenge Advisor Deepti and AI Studio Coach Nagalakshmi.

Our host organization is the **MediMate Foundation**, a California nonprofit that builds AI-powered navigation and decision-support tools for people living with chronic kidney disease and kidney transplant candidates. The project objective was to build predictive models and analytical tools that:

- identify which waitlist candidates are at highest risk of dying or becoming too sick to transplant,
- estimate how long a candidate can expect to wait for a transplant, and
- quantify geographic and systemic factors that influence outcomes,

in a way that is **fair across patient subgroups** and **explainable to patients, caregivers, and clinicians**. The full brief is in [`Challenge-Project-Overview.md`](Challenge-Project-Overview.md).

**Why it matters:** Tens of thousands of people join the U.S. kidney waitlist each year, and a large share die or are removed before they get a transplant. Patients rarely get a clear, personal answer to "how long will I wait, and what is my risk while I wait?" Transparent, well-calibrated estimates, together with an honest account of where they fall short for some groups, are a step toward answering that question and toward exposing inequities in who gets a transplant.

---

## 📊 **Data Exploration**

**Dataset:** OPTN **STAR** (Standard Transplant Analysis and Research) file `KIDPAN_DATA`, released by OPTN/UNOS under contract to HRSA by request and covered by a signed Data Use Agreement. We built an analytic extract of **kidney-alone waitlist registrations listed from 1 January 2015 on**: **494,862 registrations × 38 columns**, with a data cut-off of 3 July 2026.

**Possible registrations' outcomes distribution:**

| Outcome | Registrations | Share |
|---|---|---|
| Transplanted | 234,429 | 47.4% |
| Still waiting (censored) | 103,300 | 20.9% |
| Removed, administrative | 45,332 | 9.2% |
| Transplanted elsewhere | 37,243 | 7.5% |
| Removed, too sick | 35,219 | 7.1% |
| Died | 34,524 | 7.0% |
| Unknown | 4,815 | 1.0% |

**Preprocessing**

- Dropped two fields more than 90% empty (`MULTIORG`, `A2A2B_ELIGIBILITY`). The seven transplant-only fields (e.g. `TX_DATE`, `DONOR_ID`) are about 53% empty by design: they are blank for anyone who was not transplanted.
- Set 503 implausible BMI values (below 10 or above 100, up to 430,226) to missing and kept the rows.
- Grouped blood-type subtypes (A1/A2 → A, A1B/A2B → AB).
- Rebuilt dialysis status from `DIALYSIS_DATE` vs. listing date. The original `ON_DIALYSIS` flag counted 41,498 patients as on dialysis when their dialysis started *after* listing.
- Grouped removal codes (`REM_CD`) following the STAR data guide, and dropped 59 rows with a missing or negative duration.
- Used **listing-time features only**. Anything known only at or after the end of the wait (e.g. `END_CPRA`, `DAYSWAIT_ALLOC`, `REGION`) is excluded as a model input.

**Key EDA insights**

- **Policy-era shift.** The Acuity Circles allocation policy took effect on 15 March 2021. Before 2021, 54.3% of registrations ended in transplant. After 2021, 41.2% did, but 36.8% are still waiting (vs. 2.9% before), mostly because recent listings have not had time to reach an outcome. We trained on pre-policy listings and tested on post-policy listings so that this shift is part of the evaluation.
- **CPRA collection changed in 2023.** `INIT_CPRA` (antibody sensitization at listing) is complete through 2022 and about 80% missing from 2023 on. This reflects a change in data collection, not in patients. Refitting every model without CPRA changed PR-AUC by 0.001 or less.
- **Class imbalance.** Only 3.8% of registrations have an adverse outcome within 1 year, so we lead with PR-AUC and calibration rather than ROC-AUC alone.

**TODO: add figures** (aggregate charts only, exported from `notebooks/data-exploration/data-plotting.ipynb` into a committed folder such as `docs/figures/`):

* Outcome distribution
* Outcome rates before vs. after 2021
* Missingness by column and by era

---

## 🧠 **Model Development**

**Features (all known at listing):** age, BMI, CPRA, sex, blood type, functional status (Karnofsky score), initial waitlist status, on dialysis at listing, and dialysis vintage. Race/ethnicity (`ETHCAT`) and OPTN region are used **only** to slice results for the fairness audit, never as model inputs.

**Train/test split:** temporal. We trained on registrations listed **before 15 March 2021** and tested on registrations listed **on or after** that date (the Acuity Circles policy change). Preprocessing (imputation, one-hot encoding, scaling) is fit on the training set only, inside a scikit-learn pipeline.

**1. Classification: adverse outcome within 1 year**

- **Target:** `y = 1` if the registration ended in death or removal as too sick (`REM_CD` 5, 8, 13, 21, 23) within 365 days of listing. We kept only registrations listed at least one year before the cut-off, so every patient has a full year of follow-up (442,082 registrations; 240,054 train / 202,028 test).
- **Models:** logistic regression (baseline), random forest, XGBoost. We did not use class weighting, so predicted probabilities stay honest for calibration.
- **Metrics:** PR-AUC (with lift over the 3.8% base rate), ROC-AUC, Brier score and Brier Skill Score, calibration by decile, top-decile lift.
- **Sensitivity checks:** dropping non-medical removals, and refitting without CPRA.

**2. Survival: time to transplant, with competing risks**

- **Cox proportional hazards** for time to transplant, evaluated with Harrell's and Uno's C-index (τ = 3 years).
- **Competing risks:** death or becoming too sick makes a transplant impossible. We compared naive Kaplan-Meier with Aalen-Johansen estimates, fit a cause-specific Cox model for the competing event, and fit a **Fine-Gray** subdistribution model (weighted Cox on expanded data, 60,000-registration sample).
- **Extension:** a cross-fitted observed-to-expected transplant ratio per **listing center**.

**3. Calibration and operating point:** calibration curves, expected calibration error, gains curves, and precision/recall at review shares of 5%–50%. We chose **flag the top 10%** as the operating point.

**4. Fairness audit:** subgroup ROC-AUC with bootstrap 95% CIs, calibration-in-the-large, and sensitivity/PPV at the chosen operating point, by age, sex, race/ethnicity, blood type and OPTN region. **Target:** subgroup AUC within 0.05 of overall.

**5. Explainability (SHAP):** exact TreeSHAP values for the XGBoost classifier saved by Task 2 (essentially tied with the random forest on ranking: ROC-AUC 0.676 vs. 0.674), computed on a random sample of 10,000 test patients. One-hot columns are added back together into their original feature, so each of the nine features gets a single value.

- **Global explanation:** a beeswarm plot ranking the features by how much the model relies on them, and showing whether high or low values raise or lower the estimate.
- **Local explanations:** waterfall plots for three **made-up** example patients, showing how each feature pushes that patient's estimate up or down from the average.
- **Plain-language write-up:** what the model relies on, example explanations a patient could read, and what the explanations do **not** mean.
- Only aggregate plots and made-up patients are shown, as the Data Use Agreement requires.

---

## 📈 **Results & Key Findings**

**Performance vs. project targets** (test set: listings from 15 March 2021 on)

| Metric | Target | Achieved | Met? |
|---|---|---|---|
| ROC-AUC (1-year adverse outcome) | ≥ 0.78 | 0.674 (random forest) | ❌ |
| PR-AUC | ≥ 0.65 | 0.083 (2.2× the 3.8% base rate) | ❌ |
| Brier score | ≤ 0.18 | 0.036 (skill score 0.019 vs. predicting the average) | ✅* |
| Top-decile lift | ≥ 2.5× | 2.48× | ❌ (narrowly) |
| C-index, time to transplant | ≥ 0.72 | 0.648 Harrell's / 0.643 Uno's (0.682 with listing center) | ❌ |
| Subgroup AUC within 0.05 | All groups | Sex ✅, blood type ✅, region ✅; age ❌, race/ethnicity ❌ | Partial |

\* With a 3.8% base rate, almost any model scores a low Brier score, so the skill score is the more meaningful number.

**What we learned**

- **Listing-time data has a ceiling.** Logistic regression, random forest and XGBoost all land within 0.008 ROC-AUC of each other, so adding model complexity did not help. Performance is stable across test years (ROC-AUC 0.664–0.684 for 2021–2025). The targets were likely set for a richer feature set than our extract contains.
- **The probabilities are trustworthy even where the ranking is modest.** The random forest's predicted risk matches observed risk closely (calibration slope 1.01, expected calibration error 0.002). Flagging the top 10% catches 24.8% of adverse outcomes at a 9.3% hit rate, and the top 20% catches 40.1%.
- **Competing risks change absolute numbers, not rankings.** Naive estimates say 51.0% of patients are transplanted within 3 years. Correcting for death says 48.2%, and the gap grows to 7.2 points at 5 years. The naive estimate of dying or becoming too sick is almost double the corrected one (37.9% vs. 20.0% at 5 years). Age and dialysis at listing hurt a patient twice: they lower the transplant rate *and* raise the death rate.
- **What drives time to transplant:** blood type AB (hazard ratio 2.05) and A (1.49) vs. O, longer dialysis vintage (1.26 per SD), inactive status at listing (0.71), and older age (0.88 per SD).
- **What drives the 1-year risk estimate (SHAP):** age at listing matters most, and older patients get higher estimates. Next is physical functioning (Karnofsky score): patients who needed more help with daily activities get higher estimates, and for those who needed a lot of help it is the biggest factor of all. Then come years on dialysis before listing and being on dialysis at listing. BMI, inactive status and CPRA have smaller effects, and sex and blood type barely move the estimate.
- **What an explanation looks like.** A made-up 42-year-old with good physical functioning who is not yet on dialysis gets a **0.7%** estimate, vs. **3.9%** for the average test patient. A made-up 69-year-old who needs help with daily care, has 5 years on dialysis and is listed as inactive gets **20.1%**, or about 1 in 5, driven mostly by physical functioning, age and time on dialysis.
- **SHAP shows what the model relies on, not causes.** Being listed as inactive does not make a patient sicker; patients are often listed as inactive because they are not yet well enough for a transplant. Some patterns may also reflect how the system works: patients with high CPRA are harder to match, so they wait longer and have more time for something to happen.
- **Where a patient lists matters.** Adding listing center raises the C-index from 0.648 to 0.682, more than any patient feature adds.
- **Fairness gaps.** For Black candidates (30% of the test set), the model's ROC-AUC is 0.625 vs. 0.691 for White candidates, and the gap holds within every adult age band. At the top-10% operating point, the model catches 20.1% of adverse outcomes for Black candidates vs. 27.4% for White candidates. With one threshold, **0%** of pediatric and **4%** of age 18–34 adverse outcomes are flagged, vs. 40% for patients 65 and older.

**TODO: add figures** (aggregate only; copy from the `Medimate_Outputs` folder into `docs/figures/`):

* Calibration by decile (`task2_calibration_by_decile.png`)
* Calibration and gains curves (`task4_calibration_and_gains.png`)
* Naive vs. competing-risks cumulative incidence (`task3_naive_vs_competing_risks.png`)
* Subgroup AUC forest plot (`fairness_auc_forest.png`)
* SHAP feature importance beeswarm (`shap_beeswarm.png`, in `06_explainability_output/`)

---

## 🚀 **Next Steps**

**Limitations**

- Our extract has only nine listing-time features. Diagnosis, diabetes, EPTS, albumin and prior transplants are not included, which likely limits ranking performance.
- Every test listing comes from a different allocation era than the training data. Under-prediction of transplant after 2021 shows the models need recalibration on recent listings before any real use.
- Test follow-up is short (median 374 days), so estimates beyond 3 years rely on pre-2021 data.
- The label reflects historical removal decisions, which may be recorded differently across centers, so the model can re-learn existing inequities.
- Results come from a kidney-alone cohort. The STAR guide also includes kidney-pancreas listings.
- Two survival sensitivity checks are still open: counting "transplanted elsewhere" as a transplant, and using a deceased-donor-only outcome.
- The SHAP explanations are for the XGBoost model, while the random forest is the model we report for calibration and fairness. The two rank patients almost identically, but XGBoost is slightly overconfident at the top (calibration slope 0.83; 11.3% predicted vs. 9.3% observed in the top decile), so the example-patient percentages may run a little high for the riskiest patients.
- SHAP explains the model, not the patient. The estimates use only listing-day information, and the model is only somewhat better than predicting the average, so an explanation should support a conversation with the care team, not replace it.

**With more time, we would:**

1. Add the extra listing-time features from the STAR guide and test whether the gap for Black candidates narrows. If it does, the gap comes from missing information rather than the model.
2. Recalibrate per group (e.g. isotonic regression by region and age band) and report sensitivity/PPV by group alongside any threshold.
3. Decide with MediMate whether listing center belongs in a patient-facing model or only in the geographic analysis.
4. Review the open coding questions with our Challenge Advisor: `REM_CD` 21/23 (died during transplant) and Karnofsky 20–30% registrations with very short waits.
5. Build a lightweight stakeholder dashboard that shows corrected "probability of transplant by year X" estimates with plain-language explanations.

---

## 📝 **License**

**TODO: confirm with our Challenge Advisor.** The code in this repository is licensed under the `[LICENSE]` license. The OPTN data, including `data/kidney_waitlist_analytic.csv.gz`, is **not** covered by this license. It is governed by the OPTN Data Use Agreement and may not be redistributed.

---

## 📄 **References** (Optional but encouraged)

- Organ Procurement and Transplantation Network (OPTN). *National data and STAR files.* https://optn.transplant.hrsa.gov/data/
- Scientific Registry of Transplant Recipients (SRTR). https://www.srtr.org/
- Fine, J. P., & Gray, R. J. (1999). A proportional hazards model for the subdistribution of a competing risk. *Journal of the American Statistical Association*, 94(446), 496–509.
- Geskus, R. B. (2011). Cause-specific cumulative incidence estimation and the Fine and Gray model under both left truncation and right censoring. *Biometrics*, 67(1), 39–49.
- Uno, H., Cai, T., Pencina, M. J., D'Agostino, R. B., & Wei, L. J. (2011). On the C-statistics for evaluating overall adequacy of risk prediction procedures with censored survival data. *Statistics in Medicine*, 30(10), 1105–1117.
- Davidson-Pilon, C. *lifelines: survival analysis in Python.* https://lifelines.readthedocs.io/
- Pölsterl, S. *scikit-survival.* https://scikit-survival.readthedocs.io/
- Lundberg, S. M., & Lee, S.-I. (2017). A unified approach to interpreting model predictions. *Advances in Neural Information Processing Systems*, 30.
- Lundberg, S. M., Erion, G., Chen, H., DeGrave, A., Prutkin, J. M., Nair, B., Katz, R., Himmelfarb, J., Bansal, N., & Lee, S.-I. (2020). From local explanations to global understanding with explainable AI for trees. *Nature Machine Intelligence*, 2(1), 56–67.
- Lundberg, S. *SHAP: SHapley Additive exPlanations.* https://shap.readthedocs.io/

---

## 🙏 **Acknowledgements** (Optional but encouraged)

Special thanks to our Challenge Advisor **Deepti Bahel** and the **MediMate Foundation** for the project, the data access, and the patient perspective behind it; to our AI Studio Coach **Nagalakshmi Pulivarthi**; and to the **Break Through Tech AI** team for making this program possible.

**TODO: check this statement against the exact wording our Data Use Agreement requires.** This work uses data from the Organ Procurement and Transplantation Network (OPTN). The interpretation and reporting of these data are the responsibility of the authors and in no way should be seen as an official policy of or interpretation by the OPTN or the U.S. Government.
