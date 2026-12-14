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
  - **Live Employability Predictor** — In-browser 30-tree Random Forest inference, strict input validation, 30-tree ensemble vote count, auto-saved form drafts (`localStorage`), **Saved Graduate Assessments** table (`Save`, `Load`, `Delete`, risk filter), **Excel-ready `.CSV` export & batch `.CSV` import/prediction**, shareable profile links, and a 1-page printable **PDF Career Counseling Slip**
  - **Data Cleaning & Model Analytics** — Dual-mode Data Cleaning & 80/20 Split Math comparing **Filtered Job-Market (`90.48%`)** vs. **Full-Cohort (`85.80%`)**, Feature Importance, Confusion Matrices paired with visible step-by-step solved metric equations (**Accuracy, Precision, Recall, F1-Score, Gini Impurity, 30-Tree Voting**) with a one-click `Hide / Show Math Formulas` toggle, RF vs. Logistic Regression Baseline, and Learning Curve
  - **Flowchart & Architecture** — Native HTML/CSS **System Flowchart**, crisp 3-layer **System Architecture (Figure 4)**, **Interactive Random Forest Decision Tree Explorer** (`Tree #1–#30`, depth `3` or `4`, live active path highlighting), and **Conceptual Framework (IPO Model)**
  - **Documentation & Sources** — Full Kaggle attribution and Data Privacy note (RA 10173 / FERPA)
- `models/rf_browser_models.json` — Serialized browser-executable Random Forest ensembles.
- `Graduate_Employability_System_Flowchart.drawio` — System Flowcharts, Detailed Data Cleaning Pipeline, IPO Conceptual Framework, and System Architecture.
- `300k_random_forest_charts.png`, `300k_unfiltered_charts.png`, `pit_classification_metrics.png`, `pit_learning_curve.png` — PIT paper evaluation figures.
