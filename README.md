# Machine_Learning_PR1

Corporate Bankruptcy Prediction - Classification Under Class Imbalance

A Machine Learning coursework project (University of Macedonia, Applied Informatics, 7th semester) that compares 8 classification algorithms for predicting corporate bankruptcy from financial indicators, with a strong focus on handling severe class imbalance.

Overview

Companies are labeled Healthy (1) or Bankrupt (2) based on financial ratios (liquidity, profitability, etc.) and binary activity indicators, across reporting years 2006–2009. Bankrupt companies represent a small minority of the dataset, which shapes almost every methodological choice below.

Pipeline


1. Data loading & exploration: Loaded financial data (Excel) into Pandas (visualized the healthy/bankrupt split per year and compared min/max/mean of financial ratios between the two classes, confirming strong class imbalance)
2. Missing value check: Verified there were no missing values before proceeding, to avoid skewing model training or evaluation.
3. Normalization: Applied Min-Max scaling to numerical features, since several of the algorithms used (e.g., k-NN, SVM, Neural Network) are sensitive to feature scale.
4. Stratified K-Fold Cross-Validation (k=4): Used stratified folds to preserve the healthy/bankrupt ratio in every split, avoiding unreliable results from a single random train/test split.
5. Class imbalance handling: Applied random undersampling on the training set only (test set left untouched), targeting a 3:1 healthy-to-bankrupt ratio, so models could learn the minority class without distorting evaluation.
6. Model training: Trained and compared 8 classifiers: Decision Tree, Random Forest, k-Nearest Neighbors, Linear Discriminant Analysis, Logistic Regression, Naive Bayes, Support Vector Machine (SVM), and an MLP Neural Network.
7. Evaluation: For each classifier and fold, computed confusion matrices and multiple metrics  (Accuracy, Precision, Recall, F1-score, Specificity, and NPV)  since accuracy alone is misleading on imbalanced data.
8. Results aggregation: Consolidated all fold results into CSV/Excel and visualized comparative performance across models.


Key Results

| Metric | Best Model | Score |
|---|---|---|
| F1-score (overall best) | Random Forest | 0.201 |
| Recall / Sensitivity (bankrupt detection) | MLP Neural Network | 0.508 (50.8%) |
| Specificity (healthy detection) | Support Vector Machine | 0.948 (94.8%) |


* Random Forest achieved the best F1-score overall, suggesting the problem involves non-linear relationships between financial indicators that tree-based ensembles capture better than linear models like Logistic Regression.
* All models were strongly biased toward the majority (healthy) class, specificity averaged 0.905 across models, but recall on bankrupt companies never exceeded ~51%.
* Business constraint check: the task required both Recall ≥ 60% and Specificity ≥ 70% simultaneously. While specificity targets were comfortably met by nearly every model, no model reached the 60% recall threshold, meaning none could reliably catch at-risk companies at the rate required for a real early-warning system.


Conclusion

Given the low absolute F1-scores and the recall ceiling (~51%), the available features and undersampling approach are not sufficient for a standalone bankruptcy early-warning tool — though models are reliable for confirming the solvency of healthy companies. Suggested next steps: SMOTE-based oversampling instead of undersampling (to avoid discarding data), cost-sensitive learning to penalize missed bankruptcies more heavily, and exploring additional financial indicators more correlated with bankruptcy risk.

Tech Stack


* Python, Pandas, NumPy
* scikit-learn: StratifiedKFold, MinMaxScaler, classifiers (DecisionTreeClassifier, RandomForestClassifier, KNeighborsClassifier, LinearDiscriminantAnalysis, LogisticRegression, GaussianNB, SVC, MLPClassifier), evaluation metrics
* Matplotlib - visualizations
  
Run in Google Colab


Repository Contents


Classification_E1.ipynb  (full notebook (data prep, cross-validation, model training & evaluation))
Report (PDF) with methodology, results tables, and business-constraint analysis



Authors

Theodora Stamoglou

Georgiana Petridou


Coursework project (1st assignment) for the Machine Learning module, Applied Informatics, University of Macedonia, 2025–2026. Supervisor: Eftychios Protopapadakis.
