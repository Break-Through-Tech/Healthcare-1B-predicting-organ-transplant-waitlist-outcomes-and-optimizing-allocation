# AI Studio Challenge Project Title


---

### 👥 **Team Members**

**Example:**

| Name             | GitHub Handle | Contribution                                                             |
|------------------|---------------|--------------------------------------------------------------------------|
| Val Gitau    | @vgitau-lab | Data preprocessing, dataset documentation, overall project coordination            |
| Kai La   | @Kuail33     | Data exploration, exploratory data analysis (EDA), dataset documentation, overall project coordination  |
| Sofija Bulatovic     | @sofija4  | Feature engineering, data validation                 |
| Johnny Aryeetey      | @p1ut6       | Model selection, hyperparameter tuning, model training and optimization  |
| Hirav Shah       | N/A    | Model evaluation, performance analysis, results interpretation           |
| Anthony Do       | @anthonysk0215    | Model evaluation, performance analysis, results interpretation           |

---

## 🎯 **Project Highlights**

**Example:**

- Built baseline classification models (logistic regression, Random Forest, XGBoost) to predict which kidney waitlist patients will die or become too sick for a transplant within their first year.
- Applied competing-risks survival modeling (Cox proportional hazards, cause-specific Cox, and a Fine-Gray model built from scratch) to estimate how long until a waitlist registration ends in a transplant, given that death or becoming too sick can end the wait first.
- Showed that standard Kaplan-Meier estimates overstate 5-year transplant probability by 7 points (66% vs. 59%) and death by 18 points, and that competing-risks models cut the error in predicted 3-year transplant probability from 3.6 points to under 1 point.
- Used SHAP to explain model predictions in plain language, and audited the XGBoost model for fairness across age, sex, race/ethnicity, blood type, and OPTN region against a 0.05 AUC gap target.
- Surfaced insights for the MediMate Foundation, including a large geographic gap in access: listing center predicted transplant better than any patient feature.

---

## 👩🏽‍💻 **Setup and Installation**

**Provide step-by-step instructions so someone else can run your code and reproduce your results. Depending on your setup, include:**

* How to clone the repository
* How to install dependencies
* How to set up the environment
* How to access the dataset(s)
* How to run the notebook or scripts

---

## 🏗️ **Project Overview**

**Describe:**

This project was completed as part of the Break Through Tech AI Program AI Studio, in partnership with the MediMate Foundation. Our Challenge Advisor was MediMate founder Deepti Bahel, and our Break Through Tech coach was Nagalakshmi Pulivarthi.

Project question: At the moment someone joins the kidney transplant waitlist, can we predict whether they are likely to receive a transplant, or to fall into the high-risk group (dying or becoming too sick for transplant) first?

Why it matters:

* More than 94,000 people in the U.S. are waiting for a kidney transplant, and 87% of all people waiting for a transplant are waiting for a kidney.
* More than 49,000 new patients joined the kidney waitlist in 2024.
* Only 27,660 kidney transplants were performed in 2024, a record high.
* 10.7% of adult candidates have waited 5+ years, and 28.9% were listed before starting dialysis.

Sources: OPTN (12/2025), OPTN/SRTR 2024 Annual Data Report: Kidney.

Better early estimates of waitlist outcomes, along with transparent and fair models, can help support more informed conversations with patients and highlight inequities in access.

Methodology: EDA → Baseline Classification → SHAP → Survival Modeling → Calibration & Thresholds → Fairness Audit

---

## 📊 **Data Exploration**

Dataset: OPTN STAR Kidney Transplant Record, 2015 to 2025.

* About 495,000 kidney waitlist registrations (n = 494,862, INIT_DATE 2015 onward), each ending in one of 7 outcomes.
* Roughly 47% of registrations ended in a transplant (234,429), and about 1 in 7 (14%) ended in death or removal for being too sick.
* About 21% of registrations were still waiting at the time of the data (treated as censored).
Outcome	Registrations	Share
Transplanted	234,429	47.4%
Still waiting (censored)	103,300	20.9%
Removed (administrative)	45,332	9.2%
Transplanted elsewhere	37,243	7.5%
Removed (too sick)	35,219	7.1%
Died	34,524	7.0%
Unknown	4,815	1.0%

---

## 🧠 **Model Development**

Baseline classification

* Target: whether a patient dies or becomes too sick for transplant within their first year on the waitlist.
* Models: logistic regression, Random Forest, and XGBoost.
* Split: trained on listings before March 2021 and tested on later listings.
* Metrics: PR-AUC, ROC AUC, Brier score, Brier skill score (BSS), and top-decile lift.

Explainability

* Used SHAP to identify which features drive each model's risk estimates, then explained them in plain language using made-up example patients.

Survival modeling

* Question: how long until a kidney waitlist registration ends in a transplant, given that death or becoming too sick can end the wait first?
* Data: about 470K registrations. Trained on listings from before 2021 and tested on 2021 to 2025 listings, using only features known at listing time.
* Models: Cox proportional hazards, cause-specific Cox (separate models for transplant and death), and a Fine-Gray model built from scratch.

Calibration and thresholds

* Evaluated how well predicted probabilities match observed outcomes and examined decision thresholds.

Fairness audit

* Ran the team's XGBoost model on 202,028 listings from 2021 to 2025.
* Split results by age, sex, race/ethnicity, blood type, and OPTN region.
* Scored each group with ROC AUC and 95% confidence intervals, then compared the best and worst groups to a 0.05 AUC gap target.


---

## 📈 **Results & Key Findings**

**You might consider describing the following (as applicable):**

* Performance metrics (e.g., Accuracy, F1 score, RMSE)
* How your model performed
* Insights from evaluating model fairness

**Potential visualizations to include:**

* Confusion matrix, precision-recall curve, feature importance plot, prediction distribution, outputs from fairness or explainability tools

---

## 🚀 **Next Steps**

**You might consider addressing the following (as applicable):**

* What are some of the limitations of your model?
* What would you do differently with more time/resources?
* What additional datasets or techniques would you explore?

---

## 📝 **License**

Specify how your project can be used by others. Choose an appropriate license and link it here (e.g., MIT, Apache 2.0). Make sure your Challenge Advisor approves of the selected license type. 

**Example:**
This project is licensed under the MIT License.

---

## 📄 **References** (Optional but encouraged)

Cite relevant papers, articles, or resources that supported your project.

---

## 🙏 **Acknowledgements** 

A deep thanks to Deepti Bahel and Nagalakshmi Pulivarthi for supporting our project! 
