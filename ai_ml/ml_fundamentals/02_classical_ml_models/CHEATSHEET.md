# Classical Machine Learning Models Quick Reference

---

## 1. Classical Model Comparison Matrix

| Algorithm | When to Use | Key Strengths / Pros | Primary Limitations / Cons |
| :--- | :--- | :--- | :--- |
| Linear Regression | Continuous targets, linear relationships, baselines | Fast analytical solution, interpretable weights | Assumes linearity, sensitive to outliers and collinearity |
| Logistic Regression | Binary/multiclass probabilities, regulated credit/health | Calibrated odds ratios, convex loss, microsecond inference | Cannot model non-linear boundaries without manual features |
| Decision Trees | High interpretability, non-linear rules, rule extraction | Handles mixed scales, no scaling needed, transparent rules | High variance, greedy splits overfit easily |
| Random Forests | Tabular data, low-tuning baseline, robust against noise | Reduces variance via bagging, OOB error, parallel training | Slower inference than linear models, memory-heavy |
| Gradient Boosting | Tabular competitions, maximum predictive accuracy | State-of-the-art on tabular data, custom loss optimization | Prone to overfitting if unregularized, sequential training |
| Support Vector Machine | High-dimensional data (d >> N), small clean datasets | Global optimum, robust to overfitting via max margin | O(N^3) training complexity, slow on massive N, sensitive to scale |
| k-Nearest Neighbors | Small datasets, metric learning, recommendation seeds | Simple instance-based logic, zero training phase | O(N * d) query latency, sensitive to curse of dimensionality |
| Naive Bayes | Text classification, spam filtering, high-dim counts | Fast O(N*d) training, works well with small samples | Conditional independence assumption rarely holds in reality |

---

## 2. Key Hyperparameters Reference

| Algorithm | Primary Hyperparameters | Tuning Guidance |
| :--- | :--- | :--- |
| Ridge / Lasso | `alpha` (or `C = 1/alpha`) | Higher `alpha` increases regularization; search logarithmically `[1e-4, 1e2]`. |
| Logistic Regression | `C`, `penalty` ('l1', 'l2', 'elasticnet') | Smaller `C` increases regularization; match solver (`'lbfgs'` for l2, `'saga'` for l1/elasticnet). |
| Decision Tree | `max_depth`, `min_samples_leaf`, `ccp_alpha` | Constrain `max_depth` (3-8) or increase `min_samples_leaf` (>=5) to prevent memorization. |
| Random Forest | `n_estimators`, `max_features`, `max_depth` | Set `n_estimators` >= 200; `max_features='sqrt'` for classification, `'log2'` or `d/3` for regression. |
| XGBoost / LightGBM | `learning_rate`, `max_depth`, `subsample`, `reg_lambda` | Set low `learning_rate` (0.01-0.05), pair with early stopping; tune `colsample_bytree` (0.6-0.8). |
| SVM | `C`, `kernel` ('linear', 'rbf'), `gamma` | Jointly tune `C` and `gamma` on log grid; scale features with `StandardScaler` first. |
| k-NN | `n_neighbors`, `metric` ('euclidean', 'manhattan') | Odd `n_neighbors` (3-15) to prevent ties; metric depends on data distribution. |
| Naive Bayes | `alpha` (Laplace smoothing) | Default `alpha=1.0`; decrease to `0.1` if feature vocabulary is very large. |

---

## 3. Support Vector Machine Kernel Formulations

| Kernel Type | Mathematical Definition: K(x, z) | Hyperparameters | Best Suited Problem Domains |
| :--- | :--- | :--- | :--- |
| Linear | x^T z | None (only SVM `C`) | High-dimensional text, gene expression, d >> N |
| Polynomial | (gamma * x^T z + coef0)^d | `degree` (d), `gamma`, `coef0` | Structured physical interactions, low-degree polynomials |
| Radial Basis Function (RBF) | exp( - gamma * \|\|x - z\|\|_2^2 ) | `gamma`, `C` | General non-linear tabular manifolds (default choice) |
| Sigmoid | tanh( gamma * x^T z + coef0 ) | `gamma`, `coef0` | Approximates neural network activation layers |

---

## 4. Scikit-Learn Fast API Reference

```python
from sklearn.linear_model import LogisticRegression
from sklearn.ensemble import RandomForestClassifier, StackingClassifier
from sklearn.svm import SVC
import xgboost as xgb

# Regularized Logistic Regression
clf_lr = LogisticRegression(C=1.0, penalty='l2', solver='lbfgs', max_iter=500)

# Random Forest with OOB Evaluation
clf_rf = RandomForestClassifier(n_estimators=300, max_features='sqrt', oob_score=True, n_jobs=-1)

# XGBoost with Early Stopping
clf_xgb = xgb.XGBClassifier(n_estimators=500, learning_rate=0.03, max_depth=4, subsample=0.8)

# SVM with RBF Kernel
clf_svm = SVC(C=1.0, kernel='rbf', gamma='scale', probability=True)

# Stacking Meta-Ensemble
stack = StackingClassifier(
    estimators=[('rf', clf_rf), ('xgb', clf_xgb), ('svm', clf_svm)],
    final_estimator=LogisticRegression(),
    cv=5
)
```
