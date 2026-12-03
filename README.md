# Graduate Employability Prediction System (Random Forest)

A clean, aligned Machine Learning & Web Decision-Support System built by our group to predict **Graduate Employability (`Employed` vs. `Unemployed`)** using the **300,000-row Kaggle International Graduates Employment Dataset**.

**Live GitHub Pages Demo:** https://tuskclems.github.io/DataLearning2/

---

## Group Members
- Joshua Agusan
- Jolina Ramao
- Tristan Amiel Clemen
- Julianna Alasan
- Edzel Auditor

---

## Dual Evaluation Modes Included in the Web Dashboard
| Mode | Target Rule | Cleaned Rows (Train / Test) | RF Test Accuracy |
| :--- | :--- | :---: | :---: |
| **1. Filtered Job-Market Model** *(Default)* | Excludes `Continuing Education` (strict `Employed` vs. `Unemployed`) | 225,382 (`180,305` / `45,077`) | **90.48%** |
| **2. Full-Cohort Model** *(Teammate's `Python.ipynb`)* | Keeps all graduates (`Continuing Education` grouped as Not Currently Employed `0`) | 299,997 (`239,997` / `60,000`) | **85.80%** *(85.42% in notebook)* |

---

## Clean Repository Structure
- `Python.ipynb` — Teammate's 4-phase Random Forest Jupyter Notebook (Data Collection, Cleaning, Training/Evaluation, Feature Importance & Career Support).
- `index.html` — Live GitHub Pages dashboard featuring:
  - **Live Employability Predictor** (in-browser Random Forest + strict input validation & error handling)
  - **Data Cleaning & Model Analytics** (Feature Importance, Confusion Matrices, RF vs. Logistic Regression Baseline, Learning Curve)
  - **Formulas & Math (2 Evaluators)** — Step-by-step Accuracy, Precision, Recall, F1-Score, Gini Impurity & Ensemble Voting for both evaluation modes
  - **Documentation & Sources** — Full Kaggle attribution and Data Privacy note (RA 10173 / FERPA)
- `models/rf_browser_models.json` — Serialized browser-executable Random Forest ensembles.
- `Graduate_Employability_System_Flowchart.drawio` — System Flowcharts, Detailed Data Cleaning Pipeline, IPO Conceptual Framework, and System Architecture.
- `300k_random_forest_charts.png`, `300k_unfiltered_charts.png`, `pit_classification_metrics.png`, `pit_learning_curve.png` — PIT paper evaluation figures.
