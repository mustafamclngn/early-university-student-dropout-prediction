# results.md — Early detection of at-risk students (all numbers from notebooks 02–05)

Data: 4,424 students; 1,421 dropouts (32.12%). Split: train 3,539 (1,137 dropouts), test 885 (284 dropouts), stratified, seed 42.

Feature sets: ENROL 23, EARLY 29 (main), FULL 35 (upper bound only). Nacionality dropped.

## Selected hyperparameters (5-fold CV, F2 scoring)

| feature_set   | model         |   cv_F2 | best_params                                                         |
|:--------------|:--------------|--------:|:--------------------------------------------------------------------|
| ENROL         | Naive Bayes   |  0.6076 | {'clf__var_smoothing': 1e-05, 'transform': 'passthrough'}           |
| ENROL         | Decision Tree |  0.6649 | {'criterion': 'gini', 'max_depth': 5, 'min_samples_leaf': 50}       |
| ENROL         | Random Forest |  0.6465 | {'max_depth': 8, 'max_features': 'sqrt', 'min_samples_leaf': 10}    |
| EARLY         | Naive Bayes   |  0.7084 | {'clf__var_smoothing': 1e-09, 'transform': 'PowerTransformer'}      |
| EARLY         | Decision Tree |  0.7612 | {'criterion': 'gini', 'max_depth': 3, 'min_samples_leaf': 50}       |
| EARLY         | Random Forest |  0.7573 | {'max_depth': None, 'max_features': 'sqrt', 'min_samples_leaf': 10} |
| FULL          | Naive Bayes   |  0.7306 | {'clf__var_smoothing': 1e-09, 'transform': 'passthrough'}           |
| FULL          | Decision Tree |  0.7835 | {'criterion': 'entropy', 'max_depth': 3, 'min_samples_leaf': 50}    |
| FULL          | Random Forest |  0.7863 | {'max_depth': None, 'max_features': 'sqrt', 'min_samples_leaf': 10} |

## Cross-validation (training set)

| feature_set   | model         |   recall_mean |   precision_mean |   f1_mean |   f2_mean |   roc_auc_mean |   pr_auc_mean |   recall_sd |   precision_sd |   f1_sd |   f2_sd |   roc_auc_sd |   pr_auc_sd |
|:--------------|:--------------|--------------:|-----------------:|----------:|----------:|---------------:|--------------:|------------:|---------------:|--------:|--------:|-------------:|------------:|
| ENROL         | Naive Bayes   |         0.706 |            0.392 |     0.503 |     0.608 |          0.63  |         0.438 |       0.053 |          0.018 |   0.019 |   0.031 |        0.028 |       0.026 |
| ENROL         | Decision Tree |         0.702 |            0.55  |     0.616 |     0.665 |          0.779 |         0.662 |       0.016 |          0.01  |   0.006 |   0.01  |        0.011 |       0.008 |
| ENROL         | Random Forest |         0.658 |            0.606 |     0.63  |     0.646 |          0.81  |         0.723 |       0.031 |          0.01  |   0.018 |   0.026 |        0.011 |       0.009 |
| EARLY         | Naive Bayes   |         0.727 |            0.642 |     0.682 |     0.708 |          0.844 |         0.763 |       0.016 |          0.012 |   0.009 |   0.012 |        0.006 |       0.009 |
| EARLY         | Decision Tree |         0.798 |            0.646 |     0.713 |     0.761 |          0.848 |         0.728 |       0.026 |          0.031 |   0.015 |   0.016 |        0.008 |       0.015 |
| EARLY         | Random Forest |         0.761 |            0.746 |     0.752 |     0.757 |          0.893 |         0.841 |       0.027 |          0.025 |   0.015 |   0.02  |        0.009 |       0.009 |
| FULL          | Naive Bayes   |         0.735 |            0.714 |     0.724 |     0.731 |          0.859 |         0.77  |       0.015 |          0.023 |   0.007 |   0.009 |        0.008 |       0.017 |
| FULL          | Decision Tree |         0.806 |            0.704 |     0.752 |     0.784 |          0.868 |         0.768 |       0.023 |          0.021 |   0.015 |   0.018 |        0.008 |       0.005 |
| FULL          | Random Forest |         0.789 |            0.777 |     0.783 |     0.786 |          0.913 |         0.868 |       0.018 |          0.032 |   0.022 |   0.018 |        0.01  |       0.012 |

## Test set (used once)

| feature_set   | model          |   recall |   precision |     f1 |     f2 |   accuracy |   balanced_acc |   roc_auc |   pr_auc |   TP |   FN |   FP |   TN |
|:--------------|:---------------|---------:|------------:|-------:|-------:|-----------:|---------------:|----------:|---------:|-----:|-----:|-----:|-----:|
| ENROL         | Naive Bayes    |   0.7254 |      0.3872 | 0.5049 | 0.6175 |     0.5435 |         0.5915 |    0.654  |   0.4913 |  206 |   78 |  326 |  275 |
| ENROL         | Decision Tree  |   0.7183 |      0.5258 | 0.6071 | 0.6693 |     0.7017 |         0.7061 |    0.7924 |   0.6734 |  204 |   80 |  184 |  417 |
| ENROL         | Random Forest  |   0.6866 |      0.6132 | 0.6478 | 0.6706 |     0.7605 |         0.741  |    0.8236 |   0.7429 |  195 |   89 |  123 |  478 |
| EARLY         | Naive Bayes    |   0.7289 |      0.6699 | 0.6981 | 0.7163 |     0.7977 |         0.7796 |    0.8536 |   0.7777 |  207 |   77 |  102 |  499 |
| EARLY         | Decision Tree  |   0.8345 |      0.6253 | 0.7149 | 0.7822 |     0.7864 |         0.7991 |    0.8601 |   0.7437 |  237 |   47 |  142 |  459 |
| EARLY         | Random Forest  |   0.7958 |      0.7584 | 0.7766 | 0.788  |     0.8531 |         0.838  |    0.9043 |   0.864  |  226 |   58 |   72 |  529 |
| FULL          | Naive Bayes    |   0.7359 |      0.7411 | 0.7385 | 0.737  |     0.8328 |         0.8072 |    0.8665 |   0.8005 |  209 |   75 |   73 |  528 |
| FULL          | Decision Tree  |   0.831  |      0.7445 | 0.7854 | 0.8121 |     0.8542 |         0.8481 |    0.897  |   0.819  |  236 |   48 |   81 |  520 |
| FULL          | Random Forest  |   0.8169 |      0.8    | 0.8084 | 0.8135 |     0.8757 |         0.8602 |    0.9301 |   0.8979 |  232 |   52 |   58 |  543 |
| baseline      | Majority class |   0      |      0      | 0      | 0      |     0.6791 |         0.5    |  nan      | nan      |    0 |  284 |    0 |  601 |
| baseline      | All at risk    |   1      |      0.3209 | 0.4859 | 0.7026 |     0.3209 |         0.5    |  nan      | nan      |  284 |    0 |  601 |    0 |
| baseline      | Simple rule    |   0.5986 |      0.8374 | 0.6982 | 0.6348 |     0.8339 |         0.7718 |  nan      | nan      |  170 |  114 |   33 |  568 |

## McNemar exact test (EARLY, test set; p_holm = Holm-adjusted within each family of 3)

| model_A                       | model_B       |   A_right_B_wrong |   A_wrong_B_right |   p_value |   p_holm |
|:------------------------------|:--------------|------------------:|------------------:|----------:|---------:|
| Naive Bayes                   | Decision Tree |                98 |                88 |    0.5094 |   0.5094 |
| Naive Bayes                   | Random Forest |                40 |                89 |    0      |   0      |
| Decision Tree                 | Random Forest |                15 |                74 |    0      |   0      |
| Naive Bayes (dropouts only)   | Decision Tree |                 9 |                39 |    0      |   0      |
| Naive Bayes (dropouts only)   | Random Forest |                11 |                30 |    0.0043 |   0.0086 |
| Decision Tree (dropouts only) | Random Forest |                13 |                 2 |    0.0074 |   0.0086 |

## Recall, precision, F1 and PR-AUC by prediction time (test set)

| model         |   ('recall', 'ENROL') |   ('recall', 'EARLY') |   ('recall', 'FULL') |   ('precision', 'ENROL') |   ('precision', 'EARLY') |   ('precision', 'FULL') |   ('f1', 'ENROL') |   ('f1', 'EARLY') |   ('f1', 'FULL') |   ('pr_auc', 'ENROL') |   ('pr_auc', 'EARLY') |   ('pr_auc', 'FULL') |
|:--------------|----------------------:|----------------------:|---------------------:|-------------------------:|-------------------------:|------------------------:|------------------:|------------------:|-----------------:|----------------------:|----------------------:|---------------------:|
| Decision Tree |                0.7183 |                0.8345 |               0.831  |                   0.5258 |                   0.6253 |                  0.7445 |            0.6071 |            0.7149 |           0.7854 |                0.6734 |                0.7437 |               0.819  |
| Naive Bayes   |                0.7254 |                0.7289 |               0.7359 |                   0.3872 |                   0.6699 |                  0.7411 |            0.5049 |            0.6981 |           0.7385 |                0.4913 |                0.7777 |               0.8005 |
| Random Forest |                0.6866 |                0.7958 |               0.8169 |                   0.6132 |                   0.7584 |                  0.8    |            0.6478 |            0.7766 |           0.8084 |                0.7429 |                0.864  |               0.8979 |

## Permutation importance (EARLY, test set, PR-AUC, 30 repeats), top 10 per model

| model         | feature                                |   importance_mean |   importance_sd |   rf_gini_importance |
|:--------------|:---------------------------------------|------------------:|----------------:|---------------------:|
| Decision Tree | Curricular units 1st sem (approved)    |            0.2221 |          0.0137 |               0.2785 |
| Decision Tree | Tuition fees up to date                |            0.142  |          0.0093 |               0.1031 |
| Decision Tree | Curricular units 1st sem (enrolled)    |            0.0136 |          0.0024 |               0.0274 |
| Decision Tree | Curricular units 1st sem (grade)       |            0.0116 |          0.0042 |               0.1625 |
| Decision Tree | Age at enrollment                      |            0.0028 |          0.0016 |               0.0637 |
| Decision Tree | Marital Status                         |            0      |          0      |               0.0016 |
| Decision Tree | Application mode                       |            0      |          0      |               0.0234 |
| Decision Tree | Application order                      |            0      |          0      |               0.0061 |
| Decision Tree | Course                                 |            0      |          0      |               0.036  |
| Decision Tree | Daytime/evening attendance             |            0      |          0      |               0.0016 |
| Random Forest | Curricular units 1st sem (approved)    |            0.155  |          0.0141 |               0.2785 |
| Random Forest | Tuition fees up to date                |            0.0576 |          0.006  |               0.1031 |
| Random Forest | Curricular units 1st sem (grade)       |            0.0263 |          0.0083 |               0.1625 |
| Random Forest | Age at enrollment                      |            0.0137 |          0.0034 |               0.0637 |
| Random Forest | Scholarship holder                     |            0.0099 |          0.0022 |               0.0335 |
| Random Forest | Gender                                 |            0.006  |          0.0015 |               0.0172 |
| Random Forest | Course                                 |            0.0059 |          0.0013 |               0.036  |
| Random Forest | Curricular units 1st sem (enrolled)    |            0.0055 |          0.001  |               0.0274 |
| Random Forest | Curricular units 1st sem (evaluations) |            0.005  |          0.0012 |               0.0476 |
| Random Forest | GDP                                    |            0.0015 |          0.0004 |               0.0136 |

## Decision Tree leaves (EARLY)

| rule                                                                                                                                        | predicted   |   train_n |   train_dropout_rate |   test_n |   test_dropout_rate |
|:--------------------------------------------------------------------------------------------------------------------------------------------|:------------|----------:|---------------------:|---------:|--------------------:|
| Curricular units 1st sem (approved) <= 4.50 AND Curricular units 1st sem (approved) <= 2.50 AND Curricular units 1st sem (enrolled) <= 0.50 | At risk     |       146 |                0.384 |       34 |               0.618 |
| Curricular units 1st sem (approved) <= 4.50 AND Curricular units 1st sem (approved) <= 2.50 AND Curricular units 1st sem (enrolled) > 0.50  | At risk     |       665 |                0.848 |      160 |               0.838 |
| Curricular units 1st sem (approved) <= 4.50 AND Curricular units 1st sem (approved) > 2.50 AND Tuition fees up to date <= 0.50              | At risk     |        81 |                0.901 |       24 |               0.958 |
| Curricular units 1st sem (approved) <= 4.50 AND Curricular units 1st sem (approved) > 2.50 AND Tuition fees up to date > 0.50               | At risk     |       467 |                0.34  |      130 |               0.323 |
| Curricular units 1st sem (approved) > 4.50 AND Tuition fees up to date <= 0.50 AND Curricular units 1st sem (grade) <= 12.19                | At risk     |        53 |                0.868 |       14 |               0.786 |
| Curricular units 1st sem (approved) > 4.50 AND Tuition fees up to date <= 0.50 AND Curricular units 1st sem (grade) > 12.19                 | At risk     |        64 |                0.484 |       17 |               0.353 |
| Curricular units 1st sem (approved) > 4.50 AND Tuition fees up to date > 0.50 AND Age at enrollment <= 22.50                                | Not at risk |      1596 |                0.08  |      386 |               0.08  |
| Curricular units 1st sem (approved) > 4.50 AND Tuition fees up to date > 0.50 AND Age at enrollment > 22.50                                 | Not at risk |       467 |                0.173 |      120 |               0.133 |

## The 180 students with 0 enrolled units in both semesters

| Target   |   count |
|:---------|--------:|
| Dropout  |      77 |
| Graduate |      75 |
| Enrolled |      28 |
