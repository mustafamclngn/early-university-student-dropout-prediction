# Early Detection of At-Risk University Students  
**A Comparative Analysis of Naive Bayes, Decision Tree and Random Forest Models Using First-Semester Data**  
**CSC172 Data Mining and Analysis Final Project**  
*Mindanao State University - Iligan Institute of Technology*  
**Student:** Muhammad Mustafa M. Macalangan, 2023-0971    
![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-3.0.5-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Arrays-013243?logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.9.1-F7931E?logo=scikitlearn&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Figures-11557C)

[Paper](docs/Early%20Detection%20of%20At-Risk%20University%20Students.pdf) · [Presentation](docs/Early%20Detection%20of%20At-Risk%20University%20Students%20Presentation.pdf) · [Results](results/results.md)
 
---
 
## Overview
 
About one in three students in this dataset dropped out. This study asks whether a university can find those students early, after the first semester, using only the data it already has at that point.
 
Three models were compared: **Naive Bayes**, **Decision Tree** and **Random Forest**.
 
### Research questions
 
1. Which model best detects at-risk students after the first semester, and do the models beat a simple rule?
2. How much does first-semester data improve detection, and how much would waiting for second-semester data add?
3. Which features are the strongest warning signs?
 
### Key findings
 
- **Random Forest** gave the best overall balance (F1 0.777, accuracy 0.853) with the fewest false alarms.
- **Decision Tree** caught the most dropouts (recall 0.835, 237 of 284) and gives rules an adviser can read.
- All three models caught more dropouts than a simple rule (fees unpaid or 0 units passed), which found only 170 of 284.
- First-semester data improved every model a lot. Waiting for second-semester data added at most 0.021 recall.
- The strongest warning signs are **first-semester units passed** and **tuition fee status**.  

## Repository structure

```
early-university-student-dropout-prediction/
├── README.md
├── requirements.txt
├── data/
│   ├── README.md                 ← dataset source and license
│   ├── raw/
│   │   └── students_dropout_academic_success.csv
│   └── processed/                ← train/test split (made by notebook 02)
├── notebooks/                    ← the study, run in order 02 → 05
│   ├── 02_Data_Preparation_Macalangan.ipynb
│   ├── 03_Model_Training_Macalangan.ipynb
│   ├── 04_Evaluation_Macalangan.ipynb
│   └── 05_Interpretation_Macalangan.ipynb
├── models/                       ← the 9 tuned models (made by notebook 03)
├── results/
│   ├── results.md                ← all result tables (source of every number in the paper)
│   ├── tables/                   ← result tables (CSV)
│   ├── figures/                  ← figures used in the paper (PNG)
│   └── presentation/             ← presentation slides
└── reports/
    ├── eda/                      ← exploratory data analysis (notebook, HTML, PDF)
    ├── html/                     ← notebooks 02–05 as web pages
    └── paper/                    ← final paper
```
 
## Dataset
 
[Predict Students' Dropout and Academic Success](https://archive.ics.uci.edu/dataset/697/predict+students+dropout+and+academic+success) (Realinho *et al.*, UCI Machine Learning Repository), from the Polytechnic Institute of Portalegre, Portugal.
 
| | |
|---|---|
| Students | 4,424 from 17 undergraduate programmes |
| Features | 36: demographic, socioeconomic, economic, admission, 1st- and 2nd-semester academic results |
| Outcome | Graduate 2,209 (49.9%) · Dropout 1,421 (32.1%) · Enrolled 794 (17.9%) |
| Quality | No missing values, no duplicate rows |
 
The outcome was made binary: **at risk = Dropout**; not at risk = Graduate or Enrolled.
 
## Method
 
- **Feature sets:** ENROL (23 features, known at enrolment), **EARLY (29, after semester 1, main)**, FULL (35, after semester 2, comparison only). `Nacionality` was dropped because it repeats `International`.
- **Split:** stratified 80/20 (3,539 train / 885 test), random seed 42. The test set was used only once.
- **Models:** Gaussian Naive Bayes (equal priors, optional Yeo-Johnson transform), Decision Tree and Random Forest (300 trees) with class weights. No SMOTE.
- **Tuning:** grid search with 5-fold stratified cross-validation, scored on F2 (recall counts twice as much as precision).
- **Evaluation:** recall on dropouts (main metric), precision, F1, accuracy, PR-AUC; three baselines; McNemar's exact test with Holm correction; permutation importance.
 
## Results
 
Test set, EARLY feature set (885 students, 284 dropouts):
 
| Model | Recall | Precision | F1 | Accuracy | PR-AUC |
|---|---|---|---|---|---|
| Naive Bayes | 0.729 | 0.670 | 0.698 | 0.798 | 0.778 |
| Decision Tree | **0.835** | 0.625 | 0.715 | 0.786 | 0.744 |
| Random Forest | 0.796 | 0.758 | **0.777** | **0.853** | **0.864** |
| Simple rule | 0.599 | **0.837** | 0.698 | 0.834 | – |
| Predict nobody | 0.000 | – | – | 0.679 | – |
 
| Confusion matrices | Recall by prediction time |
|---|---|
| ![Confusion matrices](results/figures/fig_confusion.png) | ![Timing](results/figures/fig_timing.png) |
 
| Warning signs (permutation importance) | Decision Tree rules |
|---|---|
| ![Importance](results/figures/fig_importance.png) | ![Tree](results/figures/fig_tree.png) |
 
Every number in the paper is in [`results/results.md`](results/results.md), with the full tables in `results/tables/`.
 
## Repository structure
 
```
early-university-student-dropout-prediction/
├── README.md
├── requirements.txt
├── data/
│   ├── README.md                 ← dataset source and license
│   ├── raw/                      ← the original CSV
│   └── processed/                ← train/test split and feature sets (notebook 02)
├── notebooks/                    ← the study, run in order 02 → 05
├── models/                       ← the 9 tuned models (notebook 03)
├── results/
│   ├── results.md                ← all result tables
│   ├── tables/                   ← results as CSV
│   ├── figures/                  ← figures used in the paper
│   └── presentation/             ← slides (PowerPoint)
├── reports/
│   ├── eda/                      ← exploratory data analysis (notebook, HTML, PDF)
│   └── html/                     ← notebooks 02–05 as web pages
└── docs/                         ← final paper and presentation (PDF)
```
 
### Notebooks
 
The exploratory data analysis is in [`reports/eda/`](reports/eda/). The study is in [`notebooks/`](notebooks/):
 
| Notebook | What it does |
|---|---|
| [`02_Data_Preparation`](notebooks/02_Data_Preparation_Macalangan.ipynb) | Binary target, the three feature sets, stratified 80/20 split |
| [`03_Model_Training`](notebooks/03_Model_Training_Macalangan.ipynb) | Grid search with 5-fold CV, cross-validated results, saves the tuned models |
| [`04_Evaluation`](notebooks/04_Evaluation_Macalangan.ipynb) | Test results, baselines, confusion matrices, PR curves, McNemar's test, timing comparison |
| [`05_Interpretation`](notebooks/05_Interpretation_Macalangan.ipynb) | Permutation importance, Decision Tree rules, the 180 zero-unit students, writes `results.md` |
 
The notebooks already contain their outputs. If GitHub can't display one, open its web version in [`reports/html/`](reports/html/).
 
## How to run
 
Each notebook saves what the next one needs, so run them in order the first time. Notebook 03 takes a few minutes; the others take seconds.
 
**Locally**
```bash
git clone https://github.com/mustafamclngn/early-university-student-dropout-prediction.git
cd early-university-student-dropout-prediction
pip install -r requirements.txt
cd notebooks
jupyter notebook
```
 
**Google Colab**
```python
!git clone https://github.com/mustafamclngn/early-university-student-dropout-prediction.git
%cd early-university-student-dropout-prediction/notebooks
```
Then open each notebook from that folder and run them in order. Files saved in Colab are lost when the session ends.
 
Results were produced with Python 3.13, scikit-learn 1.9.1 and pandas 3.0.5. Other versions may change a few numbers in the third decimal.
 
## Limitations
 
- Data from one Portuguese institution; results may differ elsewhere, including in the Philippines.
- Enrolled students were counted as not at risk, though some may still drop out.
- No enrolment years in the data, so the models could not be tested on a later cohort.
