# Predicting Organ Transplant Waitlist Outcomes & Optimizing Allocation

**Break Through Tech AI Studio | MediMate Foundation | Healthcare 1B**

---

### 👥 **Team Members**

| Name             | GitHub Handle | Contribution                                                                                          |
|------------------|---------------|-------------------------------------------------------------------------------------------------------|
| Val Gitau        | @vgitau-lab   | Data preprocessing, dataset documentation, overall project coordination                               |
| Kai La           | @Kuail33      | Data exploration, exploratory data analysis (EDA), dataset documentation, overall project coordination |
| Sofija Bulatovic | @sofija4      | Feature engineering, data validation                                                                  |
| Johnny Aryeetey  | @p1ut6        | Model selection, hyperparameter tuning, model training and optimization                               |
| Hirav Shah       | N/A           | Model evaluation, performance analysis, results interpretation                                        |
| Anthony Do       | @anthonysk0215 | Model evaluation, performance analysis, results interpretation                                       |

---

## 🎯 **Project Highlights**

- Built baseline classification models (logistic regression, Random Forest, XGBoost) to predict which kidney waitlist patients will die or become too sick for a transplant within their first year.
- Applied competing-risks survival modeling (Cox proportional hazards, cause-specific Cox, and a Fine-Gray model built from scratch) to estimate how long until a waitlist registration ends in a transplant, given that death or becoming too sick can end the wait first.
- Showed that standard Kaplan-Meier estimates overstate 5-year transplant probability by 7 points (66% vs. 59%) and death by 18 points, and that competing-risks models cut the error in predicted 3-year transplant probability from 3.6 points to under 1 point.
- Used SHAP to explain model predictions in plain language, and audited the XGBoost model for fairness across age, sex, race/ethnicity, blood type, and OPTN region against a 0.05 AUC gap target.
- Surfaced insights for the MediMate Foundation, including a large geographic gap in access: listing center predicted transplant better than any patient feature.

---

## 👩🏽‍💻 **Setup and Installation**

> Update the repository URL, file names, and commands below to match the final repository layout.

**1. Clone the repository**

```bash
git clone https://github.com/<org-or-user>/<repo-name>.git
cd <repo-name>
```

**2. Create and activate a virtual environment**

```bash
python -m venv venv
source venv/bin/activate
```

On Windows, activate with `venv\Scripts\activate` instead.

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Access the dataset**

The project uses the OPTN STAR Kidney Transplant Record (2015 to 2025). Because of its size and data-use terms, the raw data is not stored in this repository. Request or download it from OPTN/UNOS (https://optn.transplant.hrsa.gov/data/) and place the files in the `data/` folder, following the structure described in the data dictionary.

**5. Run the notebooks or scripts**

```bash
jupyter notebook
```

Run the notebooks in this order:

1. Data understanding and preprocessing (EDA, missingness, outliers)
2. Baseline classification
3. SHAP explainability
4. Survival and competing-risks modeling
5. Calibration and thresholds
6. Fairness audit

**6. Streamlit dashboard (in progress)**

```bash
streamlit run app.py
```

The dashboard is still being finished after final model refinements.

---

## 🏗️ **Project Overview**

This project was completed as part of the **Break Through Tech AI Program** AI Studio, in partnership with the **MediMate Foundation**. Our Challenge Advisor was MediMate founder Deepti Bahel, and our Break Through Tech coach was Nagalakshmi Pulivarthi.

**Project question:** At the moment someone joins the kidney transplant waitlist, can we predict whether they are likely to receive a transplant, or to fall into the high-risk group (dying or becoming too sick for transplant) first?

**Why it matters:**

- More than 94,000 people in the U.S. are waiting for a kidney transplant, and 87% of all people waiting for a transplant are waiting for a kidney.
- More than 49,000 new patients joined the kidney waitlist in 2024.
- Only 27,660 kidney transplants were performed in 2024, a record high.
- 10.7% of adult candidates have waited 5+ years, and 28.9% were listed before starting dialysis.

*Sources: OPTN (12/2025), OPTN/SRTR 2024 Annual Data Report: Kidney.*

Better early estimates of waitlist outcomes, along with transparent and fair models, can help support more informed conversations with patients and highlight inequities in access.

**Methodology:** EDA → Baseline Classification → SHAP → Survival Modeling → Calibration & Thresholds → Fairness Audit

---

## 📊 **Data Exploration**

**Dataset:** OPTN STAR Kidney Transplant Record, 2015 to 2025.

- About 495,000 kidney waitlist registrations (n = 494,862, INIT_DATE 2015 onward), each ending in one of 7 outcomes.
- Roughly 47% of registrations ended in a transplant (234,429), and about 1 in 7 (14%) ended in death or removal for being too sick.
- About 21% of registrations were still waiting at the time of the data (treated as censored).

| Outcome                  | Registrations | Share |
|--------------------------|---------------|-------|
| Transplanted             | 234,429       | 47.4% |
| Still waiting (censored) | 103,300       | 20.9% |
| Removed (administrative) | 45,332        | 9.2%  |
| Transplanted elsewhere   | 37,243        | 7.5%  |
| Removed (too sick)       | 35,219        | 7.1%  |
| Died                     | 34,524        | 7.0%  |
| Unknown                  | 4,815         | 1.0%  |

**Preprocessing and data cleaning**

- Determined how common each outcome is and confirmed outcome rates and missingness for every column, updating the data dictionary along the way.
- Removed 503 BMI outliers (240 with BMI below 10 and 263 with BMI above 100).
- Dropped the columns `MULTIORG` (97.6% missing) and `A2A2B_ELIGIBILITY` (92.3% missing) for exceeding the 90% missingness cutoff.
- Used only information known on the day a patient joins the waitlist (sex, blood type, functional status, initial urgency status, and similar), so the model cannot "see the future."
- Removed features that leaked the outcome (for example, `REGION`). Race/ethnicity is excluded from the models and used only in the fairness audit.
- **Categorical features:** one-hot encoded, with blood-type subtypes grouped (A1/A2 → A, A1B/A2B → AB) and missing values given their own "Missing" category.
- **Numerical features:** age, BMI, CPRA (antibody level), and dialysis time before listing. Missing values were filled with the median plus a missing-value flag column (CPRA was the largest gap at about 23% missing), then standardized.
- Preprocessing was fit on training data only, so every row is model-ready with no missing values. The final modeling set contained 442,082 registrations.

**Challenges and assumptions**

- Patients still waiting are censored, which requires survival methods rather than simple classification.
- Death and removal for being too sick are competing risks that can end the wait before a transplant.
- CPRA has a substantial amount of missing data.

---

## 🧠 **Model Development**

**Baseline classification**

- **Target:** whether a patient dies or becomes too sick for transplant within their first year on the waitlist.
- **Models:** logistic regression, Random Forest, and XGBoost.
- **Split:** trained on listings before March 2021 and tested on later listings.
- **Metrics:** PR-AUC, ROC AUC, Brier score, Brier skill score (BSS), and top-decile lift.

**Explainability**

- Used SHAP to identify which features drive each model's risk estimates, then explained them in plain language using made-up example patients.

**Survival modeling**

- **Question:** how long until a kidney waitlist registration ends in a transplant, given that death or becoming too sick can end the wait first?
- **Data:** about 470K registrations. Trained on listings from before 2021 and tested on 2021 to 2025 listings, using only features known at listing time.
- **Models:** Cox proportional hazards, cause-specific Cox (separate models for transplant and death), and a Fine-Gray model built from scratch.

**Calibration and thresholds**

- Evaluated how well predicted probabilities match observed outcomes and examined decision thresholds.

**Fairness audit**

- Ran the team's XGBoost model on 202,028 listings from 2021 to 2025.
- Split results by age, sex, race/ethnicity, blood type, and OPTN region.
- Scored each group with ROC AUC and 95% confidence intervals, then compared the best and worst groups to a 0.05 AUC gap target.

---

## 📈 **Results & Key Findings**

### Baseline classification

| Model               | PR-AUC | ROC AUC | Brier | BSS   | Top-decile lift |
|---------------------|--------|---------|-------|-------|-----------------|
| Logistic Regression | 0.081  | 0.668   | 0.036 | 0.015 | 2.348           |
| Random Forest       | 0.083  | 0.674   | 0.036 | 0.019 | 2.469           |
| XGBoost             | 0.083  | 0.676   | 0.036 | 0.016 | 2.452           |

Outcome prevalence was 0.038.

- The complex models were no better than the simple one (within 0.01).
- Performance is about 2x better than random guessing (PR-AUC 0.081 vs. 0.038).
- Models are only slightly better than guessing the average risk for everyone.

### Explainability (SHAP)

- Age matters most (older means higher estimated risk).
- Physical functioning is next (needing more help means higher risk).
- Time on dialysis comes after that (longer means higher risk).
- Sex and blood type barely matter.

### Survival modeling

- **Ranking accuracy:** C-index = 0.648, below the 0.72 target but steady across every test year (0.639 to 0.653).
- **Probability accuracy:** competing-risks models cut the error in predicted 3-year transplant probability from 3.6 points to under 1 point.
- **Competing risks matter:** Kaplan-Meier overstates 5-year transplant probability by 7 points (66% vs. 59%) and death by 18 points.
- **Strongest predictors:** blood type AB (2.05x) and A (1.49x) vs. O, and time on dialysis. Older age lowers the chance of transplant and raises the risk of death.
- **Listing center:** predicted transplant better than any patient feature, raising the C-index to 0.682, which points to a large geographic gap in access.
- **Fairness (C-index gap):** sex and blood type pass the 0.05 goal. Ethnicity and age narrowly miss, and the gap comes from small groups.
- **Recommendation:** use the competing-risks models for any probability shown to patients, and recalibrate them on recent listings first.

### Fairness audit (XGBoost, AUC gap vs. 0.05 target)

| Group dimension  | AUC gap | Result        |
|------------------|---------|---------------|
| Race / ethnicity | 0.072   | Missed target |
| OPTN region      | 0.059   | Missed target |
| Blood type       | 0.043   | Within target |
| Age (adults)     | 0.029   | Within target |
| Sex              | 0.017   | Within target |

- Passed for sex, adult age, and blood type.
- Missed for OPTN region, with Region 3 lowest at 0.653.
- Missed for race/ethnicity, with Black patients lowest at 0.628 vs. 0.700 for Hispanic patients.
- Race and region are not model inputs, so the gaps come from other features acting differently across groups.

---

## 🚀 **Next Steps**

**Limitations**

- Predictive power at listing time is modest (ROC AUC around 0.67, survival C-index 0.648 against a 0.72 target), because only information known on day one of listing is used.
- Fairness targets were missed for race/ethnicity and OPTN region.
- Some subgroup gaps come from small groups, which makes estimates less certain.
- CPRA is missing for about 23% of registrations and was median-imputed.

**Planned improvements**

- Update this README as the project is finalized.
- Finish the Streamlit dashboard after final model refinements.
- Recalibrate the competing-risks models on recent listings before showing probabilities to patients.
- Investigate why performance differs across race/ethnicity and OPTN region, and explore mitigation approaches.
- Explore adding listing-center and geographic context in a way that supports analysis of access gaps without leaking outcomes.

---

## 📝 **License**

This project is licensed under the MIT License. *(Pending approval from our Challenge Advisor. Update this section if a different license is selected.)*

---

## 📄 **References**

- Organ Procurement and Transplantation Network (OPTN), data and statistics: https://optn.transplant.hrsa.gov/data/
- OPTN/SRTR 2024 Annual Data Report: Kidney.
- Lundberg, S. M., & Lee, S.-I. (2017). A Unified Approach to Interpreting Model Predictions (SHAP). *NeurIPS*.
- Fine, J. P., & Gray, R. J. (1999). A Proportional Hazards Model for the Subdistribution of a Competing Risk. *Journal of the American Statistical Association*.

---

## 🙏 **Acknowledgements**

A deep thanks to Deepti Bahel and Nagalakshmi Pulivarthi for supporting our project!
