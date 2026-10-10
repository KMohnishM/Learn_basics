# Model Evaluation Cheatsheet

## 1. Classification Metrics Formula Reference

| Metric | Formula | Range | Best For | Failure Mode |
|---|---|---|---|---|
| **Accuracy** | $\frac{\text{TP} + \text{TN}}{\text{TP} + \text{TN} + \text{FP} + \text{FN}}$ | $[0, 1]$ | Balanced classes | Fails on imbalanced data (predicts majority) |
| **Precision** | $\frac{\text{TP}}{\text{TP} + \text{FP}}$ | $[0, 1]$ | Minimizing False Positives (Spam) | Ignores False Negatives |
| **Recall (TPR)** | $\frac{\text{TP}}{\text{TP} + \text{FN}}$ | $[0, 1]$ | Minimizing False Negatives (Cancer) | Ignores False Positives |
| **Specificity (TNR)** | $\frac{\text{TN}}{\text{TN} + \text{FP}}$ | $[0, 1]$ | Measuring true negative coverage | Ignores False Negatives |
| **F1-Score** | $2 \cdot \frac{\text{Prec} \cdot \text{Rec}}{\text{Prec} + \text{Rec}}$ | $[0, 1]$ | Harmonic balance of Precision & Recall | Ignores True Negatives |
| **MCC** | $\frac{\text{TP}\cdot\text{TN} - \text{FP}\cdot\text{FN}}{\sqrt{(\text{TP}+\text{FP})(\text{TP}+\text{FN})(\text{TN}+\text{FP})(\text{TN}+\text{FN})}}$ | $[-1, +1]$ | Symmetrical metric on imbalanced data | Computationally slightly heavier |
| **Brier Score** | $\frac{1}{N}\sum(s_i - y_i)^2$ | $[0, 1]$ | Probability calibration assessment | Proper score (lower is better, 0 optimal) |

---

## 2. Confusion Matrix Structure

| | Actual Positive ($y = 1$) | Actual Negative ($y = 0$) | Marginal Totals |
|---|---|---|---|
| **Predicted Positive ($\hat{y} = 1$)** | True Positive (TP) | False Positive (FP) (Type I) | Predicted Positives = $\text{TP} + \text{FP}$ |
| **Predicted Negative ($\hat{y} = 0$)** | False Negative (FN) (Type II) | True Negative (TN) | Predicted Negatives = $\text{FN} + \text{TN}$ |
| **Marginal Totals** | Actual Positives = $\text{TP} + \text{FN}$ | Actual Negatives = $\text{FP} + \text{TN}$ | Total Sample Size = $N$ |

---

## 3. Regression Metrics Reference

| Metric | Formula | Sensitivity / Robustness | Target Units | Key Property |
|---|---|---|---|---|
| **MSE** | $\frac{1}{N}\sum(y_i - \hat{y}_i)^2$ | Heavily penalizes large outlier errors | Squared units ($y^2$) | Smooth, differentiable loss function |
| **RMSE** | $\sqrt{\frac{1}{N}\sum(y_i - \hat{y}_i)^2}$ | Penalizes large errors; easier to interpret | Original units ($y$) | Sensitive to extreme residuals |
| **MAE** | $\frac{1}{N}\sum\|y_i - \hat{y}_i\|$ | Highly robust to outlier contamination | Original units ($y$) | Estimates the conditional median |
| **MAPE** | $\frac{100\%}{N}\sum\|\frac{y_i - \hat{y}_i}{y_i}\|$ | Relative error percentage | Percentage (%) | Undefined when $y_i = 0$; asymmetric |
| **$R^2$** | $1 - \frac{\sum(y_i - \hat{y}_i)^2}{\sum(y_i - \bar{y})^2}$ | Normalized relative to sample mean | Dimensionless $(\le 1)$ | Can be negative on unseen test sets |
| **Adj $R^2$** | $1 - \frac{(1 - R^2)(N - 1)}{N - p - 1}$ | Penalizes extraneous non-informative features | Dimensionless $(\le 1)$ | Used for linear model feature selection |

---

## 4. Cross-Validation Schemes Comparison

| CV Method | Shuffling | Class Distribution | Entity / Group Leakage Handled | Primary Use Case |
|---|---|---|---|---|
| **KFold** | Optional | Random | No | Balanced tabular data with i.i.d. assumption |
| **StratifiedKFold** | Optional | Preserved per fold | No | Imbalanced classification tasks |
| **TimeSeriesSplit** | No (Strict order) | Time-dependent | Temporal leakage prevented | Forecasting, financial series, audio sequence |
| **GroupKFold** | Optional | Random | Subject / Group leakage prevented | Medical (patients), Multi-recording (speakers) |
| **RepeatedKFold** | Randomized runs | Random | No | Small datasets to reduce score variance |

---

## 5. Metric Selection Guide: Use Case to Metric Mapping

| Production Use Case | Primary Decision Metric | Secondary Metric | Recommended Diagnostic Tool |
|---|---|---|---|
| **Rare Fraud Detection (1:1000)** | PR-AUC (Average Precision) | Precision at Recall $\ge 90\%$ | Cost-curve threshold sweeping |
| **Malignant Tumor Screening** | Recall (Sensitivity) | False Discovery Rate (FP / Pos) | Threshold tuning on ROC curve |
| **Email Spam Filtering** | Precision | False Negative Rate (FN / Neg) | Precision-Recall curve |
| **Real Estate Price Prediction** | MAE (Median robustness) | RMSE (Detect severe misses) | Residuals vs Fitted scatter plot |
| **Credit Scoring / Loan Default** | Brier Score & Expected Cost | ROC-AUC | Reliability diagram (Calibration) |
| **Multiclass Balanced Categorization**| Macro-F1 | Overall Accuracy | Multiclass Confusion Matrix Display |

---

## 6. Scikit-Learn API Quick Reference

```python
from sklearn.metrics import (
    confusion_matrix, classification_report, roc_auc_score, average_precision_score,
    mean_squared_error, mean_absolute_error, r2_score, brier_score_loss, precision_recall_curve
)
from sklearn.model_selection import StratifiedKFold, cross_val_score
from sklearn.calibration import CalibratedClassifierCV

# 1. Classification Metrics
y_preds = model.predict(X_test)
y_probs = model.predict_proba(X_test)[:, 1]
cm = confusion_matrix(y_test, y_preds)
roc_auc = roc_auc_score(y_test, y_probs)
pr_auc = average_precision_score(y_test, y_probs)
brier = brier_score_loss(y_test, y_probs)

# 2. Regression Metrics
y_reg_preds = reg_model.predict(X_test)
mse = mean_squared_error(y_test, y_reg_preds)
mae = mean_absolute_error(y_test, y_reg_preds)
r2 = r2_score(y_test, y_reg_preds)

# 3. Stratified Cross-Validation
cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
scores = cross_val_score(model, X, y, cv=cv, scoring='roc_auc')

# 4. Probability Calibration
calibrated = CalibratedClassifierCV(model, method='sigmoid', cv=3).fit(X_train, y_train)
cal_probs = calibrated.predict_proba(X_test)[:, 1]
```
