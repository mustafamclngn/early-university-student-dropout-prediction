# Early Detection of At-Risk University Students

**A Comparative Analysis of Naive Bayes, Decision Tree and Random Forest Models Using First-Semester Data**

Muhammad Mustafa M. Macalangan · CSC 172 – Data Mining and Analysis · MSU-IIT

This repository holds the data, notebooks, results, paper and slides of the study. The study predicts which students will drop out using only enrolment and first-semester data, so that a school can act before the end of the first year.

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

The exploratory data analysis (notebook 01) is in `reports/eda/`. The study itself is in `notebooks/`:

| Notebook | What it covers |
|---|---|
| `02_Data_Preparation_Macalangan.ipynb` | Binary target, the three feature sets, stratified 80/20 split |
| `03_Model_Training_Macalangan.ipynb` | Grid search with 5-fold CV (F2), cross-validated results, saves the tuned models |
| `04_Evaluation_Macalangan.ipynb` | Test results, baselines, confusion matrices, PR curves, McNemar's test, timing comparison |
| `05_Interpretation_Macalangan.ipynb` | Permutation importance, Decision Tree rules, the 180 zero-unit students, `results.md` |

Each notebook saves what the next one needs, so run them in order the first time. Notebook 03 takes a few minutes; the others take seconds.

## Method in brief

- **Target:** at risk = Dropout (1,421 students, 32.1%); not at risk = Graduate or Enrolled.
- **Feature sets:** ENROL (23 features, at enrolment), EARLY (29, after semester 1, **main**), FULL (35, after semester 2, comparison only). `Nacionality` dropped (duplicates `International`).
- **Split:** stratified 80/20 (3,539 train / 885 test), random seed 42. Test set used once.
- **Models:** Gaussian Naive Bayes (optional Yeo-Johnson transform, equal priors), Decision Tree and Random Forest (300 trees), both with class weights. No SMOTE.
- **Tuning:** grid search, 5-fold stratified cross-validation, F2 score.
- **Evaluation:** recall on dropouts (main), precision, F1, accuracy, PR-AUC; three baselines; McNemar's exact test with Holm correction; permutation importance.

## Main results (test set, EARLY features)

| Model | Recall | Precision | F1 | Accuracy |
|---|---|---|---|---|
| Naive Bayes | 0.729 | 0.670 | 0.698 | 0.798 |
| Decision Tree | **0.835** | 0.625 | 0.715 | 0.786 |
| Random Forest | 0.796 | **0.758** | **0.777** | **0.853** |
| Simple rule (fees unpaid or 0 units passed) | 0.599 | 0.837 | 0.698 | 0.834 |

Strongest warning signs: first-semester units passed and tuition fee status.

## How to run

**Locally**
```bash
pip install -r requirements.txt
cd notebooks
jupyter notebook
```
Open the notebooks in order (02 to 05) and run all cells. They read the data from `../data/raw/` and save their outputs to `../data/processed/`, `../models/` and `../results/`.

**Google Colab**

Notebooks 02–05 pass files to each other, so clone the whole repository first. In a new Colab notebook, run:
```python
!git clone https://github.com/mustafamclngn/early-university-student-dropout-prediction.git
%cd early-university-student-dropout-prediction/notebooks
```
Then open each notebook from that folder and run them in order. Files saved in Colab are lost when the session ends.

Results were produced with Python 3.13, scikit-learn 1.9.1 and pandas 3.0.5.

## License

Data: CC BY 4.0, by Realinho *et al.* (see `data/README.md`).
