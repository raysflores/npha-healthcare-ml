# Healthcare Utilization Prediction — National Poll on Healthy Aging

**Raymond Santiago Flores · Tarana Ahad · Todd Balwinski · Emma Gallacher · Riley Goetz · DS 3001: Foundations of Machine Learning · Fall 2025 · University of Virginia**

A supervised and unsupervised machine learning analysis of the [National Poll on Healthy Aging (NPHA)](https://archive.ics.uci.edu/dataset/936/national+poll+on+healthy+aging+(npha)) dataset, predicting physician visit frequency among U.S. adults aged 65–80 using Random Forest classification and K-Means clustering.

---

## Overview

The National Poll on Healthy Aging is a nationally representative survey tracking health behaviors, conditions, and quality-of-life indicators among older Americans. This project applies Decision Tree, Random Forest, and K-Means clustering to 714 survey respondents with categorical features spanning physical health, mental health, dental health, sleep quality, demographics, and employment status.

The target variable — number of doctors visited — was binned into three ordinal classes: **0–1**, **2–3**, and **4+** visits per year.

---

## Key Deliverables

| File | Description |
|---|---|
| `NHPA_Random_Forest.ipynb` | Full analysis notebook — EDA, preprocessing, modeling, evaluation |
| `requirements.txt` | Python dependencies |
| `data/README.md` | Dataset source and download instructions |
| `presentation/` | Project presentation slides |
| `docs/index.html` | GitHub Pages project landing page |

---

## Methods & Technical Stack

- **Language:** Python
- **Key libraries:** `pandas`, `NumPy`, `scikit-learn`, `matplotlib`, `seaborn`
- **Methods:**

| Stage | Approach |
|---|---|
| **Preprocessing** | Label encoding, ordinal binning, one-hot encoding, class imbalance documentation |
| **Supervised (Baseline)** | Decision Tree — full depth and shallow (max_depth=3) |
| **Supervised (Primary)** | Random Forest — vanilla and GridSearchCV-tuned (72 configs, 5-fold CV) |
| **Unsupervised** | K-Means Clustering (k=3 via elbow + silhouette analysis) + PCA visualization |
| **Evaluation** | Accuracy, Macro F1, Weighted F1, confusion matrices (raw + normalized), feature importance |

---

## Key Results

| Model | Accuracy | Weighted F1 |
|---|---|---|
| Decision Tree (full) | 0.44 | 0.45 |
| Decision Tree (shallow) | 0.39 | 0.41 |
| Random Forest (vanilla) | 0.49 | 0.46 |
| **Random Forest (tuned)** | **0.525** | **0.47** |
| K-Means (k=3) | 0.148 | 0.166 |

**Top predictors across all models:** dental health, mental health, physical health, and sleep disruption.

The tuned Random Forest failed to predict any respondent in the lowest-visit group (0–1 doctors), reflecting real class imbalance in healthcare utilization data. K-Means identified three distinct health clusters — the smallest cluster showed consistently lower physical, mental, and dental health scores and more sleep disruption, aligning with higher physician utilization.

---

## Dataset

**National Poll on Healthy Aging (NPHA) — University of Michigan, 2017**
- UCI Machine Learning Repository — [Dataset #936](https://archive.ics.uci.edu/dataset/936/national+poll+on+healthy+aging+(npha))
- n = 714 respondents, aged 65–80
- Features: self-rated health, dental health, mental health, sleep quality, pain, employment status, demographics

To reproduce: download `NPHA-data.csv` from the UCI link above and place it in the `data/` folder.

---

## Repository Structure

```
npha-healthcare-ml/
├── NHPA_Random_Forest.ipynb   # Full analysis: EDA → preprocessing → modeling → evaluation
├── requirements.txt            # Python dependencies
├── data/
│   └── README.md               # Data source and download instructions
├── presentation/
│   └── National Poll on Healthy Aging.pptx
└── docs/
    └── index.html              # GitHub Pages project landing page
```

---

## About

Completed as a group project for DS 3001: Foundations of Machine Learning at the University of Virginia.

**Authors:** Raymond Santiago Flores · Tarana Ahad · Todd Balwinski · Emma Gallacher · Riley Goetz  
**Contact:** [raymondosf@gmail.com](mailto:raymondosf@gmail.com)
