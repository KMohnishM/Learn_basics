# Questions and Answers: Model Evaluation and Validation

---

### Question 1: Why is accuracy a poor metric for imbalanced datasets? What should you use instead?

**Answer:**
Accuracy is defined as the ratio of correctly predicted observations to the total number of observations:

$$\text{Accuracy} = \frac{\text{TP} + \text{TN}}{\text{TP} + \text{TN} + \text{FP} + \text{FN}}$$

When classes are severely imbalanced, accuracy creates the **Accuracy Paradox**: a trivial model that always predicts the majority class will achieve high accuracy while providing zero predictive utility.
For example, in a medical diagnostics dataset with 990 healthy patients ($y = 0$) and 10 cancer patients ($y = 1$), a model that simply predicts $\hat{y} = 0$ for every patient achieves:
$$\text{Accuracy} = \frac{0 + 990}{0 + 990 + 0 + 10} = \frac{990}{1000} = 99.0\%$$
Despite its 99% accuracy, the model fails to detect a single cancer patient ($\text{Recall} = 0.0$).

**What to Use Instead:**
1. **Precision and Recall:** Measure exact positive predictive value and capture rate.
2. **$F_1$ or Generalized $F_\beta$ Score:** The harmonic mean between precision and recall, balancing both types of error.
3. **PR-AUC (Average Precision):** Area under the Precision-Recall curve, directly reflecting true positive detection across all decision thresholds.
4. **Matthews Correlation Coefficient (MCC):** Evaluates all four confusion matrix quadrants symmetrically and remains reliable even under extreme class skew.
5. **Balanced Accuracy:** The unweighted arithmetic mean of sensitivity and specificity: $\frac{1}{2}(\text{TPR} + \text{TNR})$.

```python
from sklearn.metrics import accuracy_score, balanced_accuracy_score, f1_score, matthews_corrcoef

# On imbalanced predictions (e.g., all predicted as majority class 0)
y_true = [0] * 990 + [1] * 10
y_pred_null = [0] * 1000

print(f"Accuracy:          {accuracy_score(y_true, y_pred_null):.4f}")
print(f"Balanced Accuracy: {balanced_accuracy_score(y_true, y_pred_null):.4f}")
print(f"F1 Score:          {f1_score(y_true, y_pred_null, zero_division=0):.4f}")
print(f"MCC:               {matthews_corrcoef(y_true, y_pred_null):.4f}")
```

---

### Question 2: What is the difference between ROC-AUC and PR-AUC? When do you prefer each?

**Answer:**
Both ROC-AUC and PR-AUC evaluate classification performance across all possible decision thresholds, but they use different components of the confusion matrix.

**Receiver Operating Characteristic (ROC-AUC):**
- Plots True Positive Rate ($\frac{\text{TP}}{\text{TP} + \text{FN}}$) vs. False Positive Rate ($\frac{\text{FP}}{\text{FP} + \text{TN}}$).
- Represents the probability that a randomly selected positive instance is ranked higher than a randomly selected negative instance.
- **Limitation:** The denominator of FPR includes True Negatives ($\text{TN}$). If the negative class is massive ($\text{TN} \gg \text{FP}$), large increases in False Positives result in negligible changes to FPR. This can make the ROC curve look deceptively strong even when the model generates many false alarms.

**Precision-Recall Curve (PR-AUC):**
- Plots Precision ($\frac{\text{TP}}{\text{TP} + \text{FP}}$) vs. Recall ($\frac{\text{TP}}{\text{TP} + \text{FN}}$).
- Directly compares True Positives against False Positives without relying on True Negatives.
- The baseline for a random classifier on a PR curve equals the positive class prevalence ($\frac{N_+}{N}$), rather than a fixed $0.5$.

**When to Prefer Each:**
- **Use ROC-AUC:** When the classes are approximately balanced, or when True Negatives are an operationally critical outcome (e.g., biometric verification, where correctly verifying an authorized person is as important as denying an impostor).
- **Use PR-AUC:** When evaluating highly imbalanced datasets where the positive class is rare (e.g., fraud detection, disease diagnosis, defect detection). PR-AUC drops sharply if precision is compromised, providing a much clearer picture of performance.

```python
from sklearn.metrics import roc_auc_score, average_precision_score

# y_true has 1% positive prevalence
y_true = [0] * 990 + [1] * 10
# Model outputs moderately noisy probability scores
y_scores = [0.1] * 900 + [0.7] * 90 + [0.8] * 10

roc_auc = roc_auc_score(y_true, y_scores)
pr_auc = average_precision_score(y_true, y_scores)

print(f"ROC-AUC: {roc_auc:.3f} (Looks high despite false alarms)")
print(f"PR-AUC:  {pr_auc:.3f} (Correctly reflects precision degradation)")
```

---

### Question 3: Explain precision, recall, and F1 — when would you prioritize recall over precision?

**Answer:**
Precision and recall quantify complementary aspects of a classifier's performance:

**Precision (Positive Predictive Value):**
$$\text{Precision} = \frac{\text{TP}}{\text{TP} + \text{FP}}$$
- Measures the fraction of predicted positive instances that are truly positive.
- High precision means the model rarely raises false alarms.

**Recall (Sensitivity, True Positive Rate):**
$$\text{Recall} = \frac{\text{TP}}{\text{TP} + \text{FN}}$$
- Measures the fraction of actual positive instances that the model successfully detects.
- High recall means the model rarely misses positive cases.

**F1-Score:**
$$F_1 = 2 \cdot \frac{\text{Precision} \cdot \text{Recall}}{\text{Precision} + \text{Recall}}$$
- The harmonic mean of precision and recall. It penalizes extreme imbalances between the two metrics and reaches its maximum ($1.0$) only when both precision and recall are high.

**When to Prioritize Recall Over Precision:**
You should prioritize recall whenever the cost of a **False Negative** (missing a positive case) is far greater than the cost of a **False Positive** (raising a false alarm).
- **Medical Diagnostics:** Missing a malignant tumor (False Negative) can be fatal. In contrast, a false alarm (False Positive) leads to follow-up testing, which is inconvenient but manageable.
- **Airport Security & Threat Screening:** Missing a concealed weapon is unacceptable, whereas a false alarm simply requires a quick manual bag inspection.
- **Industrial Predictive Maintenance:** Missing an impending turbine breakdown results in catastrophic mechanical failure and downtime, whereas a false alarm triggers an inexpensive visual inspection.

```python
from sklearn.metrics import precision_score, recall_score, fbeta_score

y_actual = [1, 1, 1, 1, 0, 0, 0, 0]
y_predict = [1, 1, 1, 0, 1, 0, 0, 0]  # 3 TP, 1 FN, 1 FP, 3 TN

prec = precision_score(y_actual, y_predict)
rec = recall_score(y_actual, y_predict)
# F-beta with beta=2 weights recall twice as heavily as precision
f2 = fbeta_score(y_actual, y_predict, beta=2)

print(f"Precision: {prec:.3f}, Recall: {rec:.3f}, F2 Score: {f2:.3f}")
```

---

### Question 4: What is the difference between macro, micro, and weighted averaging for multiclass metrics?

**Answer:**
When evaluating multiclass problems ($K > 2$ classes), binary metrics (Precision, Recall, F1) must be computed for each individual class and aggregated into a single summary score.

**Macro-Averaging:**
$$\text{Macro } M = \frac{1}{K} \sum_{k=1}^K M_k$$
- Computes the metric independently for each class and calculates the unweighted arithmetic mean.
- **Property:** Treats all classes equally, regardless of their size. If a model performs poorly on a rare minority class, the macro score drops significantly.
- **Best For:** Problems where minority classes are just as important as majority classes.

**Micro-Averaging:**
$$\text{Micro } M = \frac{\sum_{k=1}^K \text{TP}_k}{\sum_{k=1}^K (\text{TP}_k + \text{FP}_k)}$$
- Globally sums true positives, false positives, and false negatives across all classes before calculating the metric.
- **Property:** In single-label multiclass classification, Micro-Precision, Micro-Recall, and Micro-F1 are mathematically identical to overall Accuracy.
- **Best For:** Problems where each individual observation matters equally, regardless of which class it belongs to.

**Weighted-Averaging:**
$$\text{Weighted } M = \sum_{k=1}^K \left(\frac{N_k}{N}\right) M_k$$
- Calculates the metric for each class and takes a weighted average based on class support ($N_k$).
- **Property:** Reflects the empirical class distribution, but can mask poor performance on small minority classes.
- **Best For:** Aligning overall metrics with observed operational distributions.

```python
from sklearn.metrics import f1_score

# Multiclass labels: Class 0 (frequent), Class 1 (moderate), Class 2 (rare)
y_true = [0, 0, 0, 0, 0, 0, 1, 1, 1, 2]
y_pred = [0, 0, 0, 0, 0, 0, 1, 1, 0, 0]  # Completely fails on class 2

print("Macro F1:   ", f1_score(y_true, y_pred, average='macro'))     # Penalized by class 2 failure
print("Micro F1:   ", f1_score(y_true, y_pred, average='micro'))     # Dominated by class 0 success
print("Weighted F1:", f1_score(y_true, y_pred, average='weighted'))  # Weighted by class frequency
```

---

### Question 5: How does stratified k-fold differ from regular k-fold and when is it necessary?

**Answer:**
Both methods split a dataset into $K$ disjoint partitions (folds) to evaluate model generalization, but they differ in how they sample data points.

**Regular K-Fold:**
- Randomly partitions the data into $K$ equal-sized folds without considering the target labels.
- **Risk:** Under random assignment, some folds may end up with disproportionately few—or even zero—minority class instances, leading to unstable training and unreliable validation estimates.

**Stratified K-Fold:**
- Preserves the overall percentage of samples for each class in every single fold.
- If the full dataset has 90% Class 0 and 10% Class 1, each of the $K$ folds will contain exactly 90% Class 0 and 10% Class 1.

**When Stratified K-Fold is Necessary:**
1. **Imbalanced Classification:** Whenever class proportions are skewed, stratification prevents folds from having unrepresentative class distributions.
2. **Small Datasets:** In small datasets, random variation across splits is magnified. Stratification ensures consistent class representation across all iterations.
3. **Multiclass Classification with Long-Tailed Distributions:** For rare classes with few examples, unstratified splitting can leave some folds without any positive instances, making metric calculation mathematically impossible.

```python
import numpy as np
from sklearn.model_selection import KFold, StratifiedKFold

y = np.array([0] * 90 + [1] * 10)  # 10% positive rate
X = np.random.randn(100, 4)

skf = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
kf = KFold(n_splits=5, shuffle=True, random_state=42)

for fold, (train_idx, val_idx) in enumerate(skf.split(X, y)):
    print(f"Stratified Fold {fold} positive rate: {np.mean(y[val_idx]):.2f}")

for fold, (train_idx, val_idx) in enumerate(kf.split(X, y)):
    print(f"Standard Fold {fold} positive rate:   {np.mean(y[val_idx]):.2f}")
```

---

### Question 6: Why is time-series cross-validation different from standard k-fold?

**Answer:**
Standard K-Fold cross-validation assumes that all observations are independent and identically distributed (i.i.d.). It randomly shuffles and assigns samples into folds.

**The Problem with Standard K-Fold on Time-Series Data:**
Time-series data exhibits temporal dependency (autocorrelation). If you randomly shuffle time-series data:
- Past observations will be predicted using models trained on future data points.
- This creates **lookahead bias** (data leakage from the future into the past).
- Validation scores become artificially optimistic because the model has already seen patterns and trends from the future during training.

**Time-Series Split (Walk-Forward Validation):**
Time-series validation strictly respects the temporal arrow of time:
1. **Temporal Ordering:** Data is sorted chronologically and never shuffled.
2. **Forward-Chaining (Expanding Window):**
   - Fold 1: Train on $[t_1 \dots t_k]$, Test on $[t_{k+1} \dots t_{k+m}]$
   - Fold 2: Train on $[t_1 \dots t_{k+m}]$, Test on $[t_{k+m+1} \dots t_{k+2m}]$
   - Fold $j$: Train on all historical data up to $t_{\text{current}}$, Test on the immediate next time window.
3. **Rolling Window Alternative:** If older historical patterns become obsolete due to non-stationarity, use a fixed-size window that slides forward in time.

```python
import numpy as np
from sklearn.model_selection import TimeSeriesSplit

# 10 sequential time points
X_time = np.arange(10).reshape(-1, 1)
tscv = TimeSeriesSplit(n_splits=3)

for fold, (train_idx, test_idx) in enumerate(tscv.split(X_time)):
    print(f"Fold {fold}: Train indices {train_idx} -> Test indices {test_idx}")
```

---

### Question 7: How does Bayesian optimization work and why is it better than grid search?

**Answer:**
Hyperparameter optimization aims to find the parameter vector $\boldsymbol{\lambda}^*$ that maximizes an expensive black-box objective function $f(\boldsymbol{\lambda})$ (such as cross-validation accuracy).

**Limitations of Grid Search:**
- Evaluates an exhaustive Cartesian grid of candidate values.
- Suffers from the **Curse of Dimensionality**: testing $d$ hyperparameters with $m$ options requires $m^d$ evaluations.
- Completely ignores information from previous evaluations. A poor region of parameter space continues to be searched exhaustively.

**How Bayesian Optimization Works:**
Bayesian optimization builds a probabilistic model of the objective function and uses it to choose the most promising hyperparameters to evaluate next:
1. **Surrogate Model:** Fits a probabilistic model (e.g., Gaussian Process or Tree-structured Parzen Estimator, TPE) to all evaluated configurations $\{(\boldsymbol{\lambda}_i, y_i)\}_{i=1}^t$.
2. **Acquisition Function:** Uses an acquisition function (such as Expected Improvement, EI) to balance:
   - **Exploitation:** Searching regions where the surrogate model predicts high performance.
   - **Exploration:** Searching regions where surrogate uncertainty is high.
3. **Iterative Update:** The algorithm evaluates the single best configuration suggested by the acquisition function, updates the surrogate model with the new result, and repeats.

**Why It Is Better:**
Bayesian optimization typically finds superior hyperparameter configurations in $10\%$ to $20\%$ of the evaluations required by grid search, making it far more efficient for computationally intensive models.

```python
import optuna

def objective(trial):
    # Suggest parameters from defined search intervals
    max_depth = trial.suggest_int('max_depth', 3, 10)
    lr = trial.suggest_float('lr', 1e-4, 1e-1, log=True)
    # Return evaluated objective score (e.g., cross-validation metric)
    return -(max_depth - 6)**2 - (np.log10(lr) - (-2))**2

study = optuna.create_study(direction='maximize')
study.optimize(objective, n_trials=30)
print("Best hyperparameters found:", study.best_params)
```

---

### Question 8: What is model calibration and why does a well-calibrated model matter?

**Answer:**
A classifier is **calibrated** if its predicted probabilities match the empirical frequencies of the outcomes.

**Mathematical Definition:**
For all predictions where the model outputs probability score $\hat{p} = \alpha$, the true long-run proportion of positive outcomes must equal $\alpha$:

$$P(Y = 1 \mid \hat{P}(Y = 1 \mid X) = \alpha) = \alpha \quad \forall \alpha \in [0, 1]$$

For example, out of 100 patients assigned an 80% risk of heart disease, approximately 80 should actually experience the condition.

**Why Uncalibrated Models Are Common:**
- **Support Vector Machines:** Raw decision function values represent margin distances, not true probabilities.
- **Modern Deep Neural Networks:** Cross-entropy training with high model capacity and weight decay often produces severely overconfident probability estimates (e.g., predicting 0.99 for an outcome that occurs only 75% of the time).
- **Random Forests:** Averaging across trees pushes extreme probabilities toward the middle, underestimating confidence near 0 and 1.

**Why Calibration Matters:**
1. **Decision Threshold Optimization:** Setting cost-optimal decision boundaries requires accurate probability estimates.
2. **Risk Assessment and Cost Forecasting:** If an insurance model systematically overestimates risk, pricing will be non-competitive; if it underestimates risk, claims will exceed reserves.
3. **Multi-Model Ensembling:** Blending predictions from multiple models via probability averaging produces erratic results if the underlying probabilities are uncalibrated.

```python
from sklearn.calibration import CalibratedClassifierCV, calibration_curve
from sklearn.svm import SVC

# Calibrate an SVC using Platt Scaling (sigmoid)
base_model = SVC(kernel='rbf')
calibrated_model = CalibratedClassifierCV(base_model, method='sigmoid', cv=3)
calibrated_model.fit(X_train, y_train)

prob_calibrated = calibrated_model.predict_proba(X_test)[:, 1]
fraction_positives, mean_predicted_val = calibration_curve(y_test, prob_calibrated, n_bins=10)
```

---

### Question 9: How do you use learning curves to diagnose bias and variance?

**Answer:**
A learning curve plots model performance (training error vs. validation error) as a function of training set size $N$. It helps diagnose whether model errors stem primarily from underfitting (bias) or overfitting (variance).

**Diagnosing High Bias (Underfitting):**
- **Visual Pattern:**
  - Training error starts low on tiny samples, but quickly rises to an unacceptably high error plateau.
  - Validation error decreases slightly, then plateaus at nearly the same high error level.
  - The gap between training error and validation error is very small.
- **Diagnosis:** The model lacks the capacity to capture patterns in the data (e.g., fitting a linear model to a non-linear relationship).
- **Remedy:** Increase model capacity (use deeper networks, add polynomial features), engineer new informative features, or reduce regularization. **Adding more training data will not help.**

**Diagnosing High Variance (Overfitting):**
- **Visual Pattern:**
  - Training error remains very low or near zero.
  - Validation error remains substantially higher, leaving a wide generalization gap.
- **Diagnosis:** The model has sufficient capacity to memorize training noise, failing to generalize to unseen data.
- **Remedy:** Collect more training data (the validation curve will gradually converge toward the training curve), increase regularization ($L_1, L_2$, dropout), or simplify the model architecture.

```python
import numpy as np
from sklearn.model_selection import learning_curve
from sklearn.linear_model import LogisticRegression

train_sizes, train_scores, val_scores = learning_curve(
    LogisticRegression(C=1.0), X, y, cv=5,
    train_sizes=np.linspace(0.1, 1.0, 5), scoring='neg_mean_squared_error'
)

train_error = -np.mean(train_scores, axis=1)
val_error = -np.mean(val_scores, axis=1)
gap = val_error - train_error

print("Training Errors:  ", train_error)
print("Validation Errors:", val_error)
print("Generalization Gap:", gap)
```

---

### Question 10: What is the Matthews Correlation Coefficient and when is it preferred over F1?

**Answer:**
The Matthews Correlation Coefficient (MCC) treats binary classification as a correlation problem between the true binary labels and the predicted binary labels.

$$\text{MCC} = \frac{\text{TP} \cdot \text{TN} - \text{FP} \cdot \text{FN}}{\sqrt{(\text{TP} + \text{FP})(\text{TP} + \text{FN})(\text{TN} + \text{FP})(\text{TN} + \text{FN})}}$$

- Range: $[-1, +1]$. $+1$ indicates perfect prediction, $0$ indicates performance no better than random guessing, and $-1$ indicates complete disagreement.

**Why MCC is Preferred Over F1:**
The F1 score depends only on TP, FP, and FN:
$$F_1 = \frac{2\text{TP}}{2\text{TP} + \text{FP} + \text{FN}}$$
- **F1 Ignores True Negatives:** The number of True Negatives ($\text{TN}$) has no effect on the F1 score. A model that misclassifies a large portion of actual negatives can still maintain a high F1 score if TP is large.
- **F1 is Asymmetric:** Flipping the definition of positive and negative classes produces completely different F1 values, whereas MCC is mathematically invariant to class relabeling.
- **Reliability Under Extreme Imbalance:** MCC incorporates all four quadrants of the confusion matrix into both numerator and denominator. It achieves a high score only if the model predicts both positive and negative classes accurately.

```python
from sklearn.metrics import matthews_corrcoef, f1_score

# Dataset with 90 negatives, 10 positives
# Model correctly predicts 8 positives, but has 40 false positives
y_true = [0] * 90 + [1] * 10
y_pred = [0] * 50 + [1] * 40 + [0] * 2 + [1] * 8

print(f"F1 Score: {f1_score(y_true, y_pred):.3f} (Deceptively acceptable)")
print(f"MCC:      {matthews_corrcoef(y_true, y_pred):.3f} (Correctly penalizes high FP rate)")
```

---

### Question 11: Why is adjusted R² better than R² when comparing models with different numbers of features?

**Answer:**
The standard Coefficient of Determination ($R^2$) measures the proportion of variance in the dependent variable explained by the regression model:

$$R^2 = 1 - \frac{\text{SS}_{\text{res}}}{\text{SS}_{\text{tot}}} = 1 - \frac{\sum_{i=1}^N (y_i - \hat{y}_i)^2}{\sum_{i=1}^N (y_i - \bar{y})^2}$$

**The Flaw of Standard $R^2$:**
In ordinary least squares regression, adding an additional feature—even one composed of purely random Gaussian noise—will always either decrease $\text{SS}_{\text{res}}$ or leave it unchanged. As a result, standard $R^2$ is **monotonically non-decreasing** with the addition of features:

$$R^2(X_1, \dots, X_p, X_{\text{noise}}) \ge R^2(X_1, \dots, X_p)$$

Using standard $R^2$ for feature selection inevitably encourages overfitting by favoring unnecessarily complex models.

**Adjusted $R^2$ Formulation:**
Adjusted $R^2$ incorporates a degrees-of-freedom penalty for every explanatory feature added to the model:

$$R_{\text{adj}}^2 = 1 - \left[ \frac{(1 - R^2)(N - 1)}{N - p - 1} \right]$$
where $N$ is sample size and $p$ is the number of features.
- If an added feature reduces unexplained variance by more than what would be expected by random chance, $R_{\text{adj}}^2$ increases.
- If an added feature provides marginal or no predictive improvement, the degrees-of-freedom penalty dominates and $R_{\text{adj}}^2$ decreases.

```python
import numpy as np

def compute_adjusted_r2(r2, n_samples, n_features):
    return 1 - ((1 - r2) * (n_samples - 1)) / (n_samples - n_features - 1)

n, p = 100, 10
r2_base = 0.800
# Adding 15 pure noise features slightly reduces SS_res, artificially bumping R2
r2_noisy = 0.815
p_noisy = 25

adj_r2_base = compute_adjusted_r2(r2_base, n, p)
adj_r2_noisy = compute_adjusted_r2(r2_noisy, n, p_noisy)

print(f"Base Model    -> R2: {r2_base:.3f}, Adj R2: {adj_r2_base:.3f}")
print(f"Overfit Model -> R2: {r2_noisy:.3f}, Adj R2: {adj_r2_noisy:.3f} (Correctly penalizes noise)")
```

---

### Question 12: What is the Brier Score?

**Answer:**
The Brier Score (Brier, 1950) evaluates the accuracy of probabilistic predictions in classification tasks. It is defined as the mean squared difference between predicted probabilities and actual binary outcomes:

$$\text{BS} = \frac{1}{N} \sum_{i=1}^N (s_i - y_i)^2$$
where $s_i \in [0, 1]$ is the predicted probability for the positive class, and $y_i \in \{0, 1\}$ is the ground-truth binary label.

**Properties:**
- Range: $[0, 1]$. An optimal, perfectly accurate and confident model achieves a Brier Score of $0.0$. A model that constantly predicts $0.5$ on a balanced dataset achieves $0.25$.
- **Strictly Proper Scoring Rule:** The Brier Score incentivizes the model to output true posterior probabilities; gaming the score by systematically exaggerating or attenuating probabilities increases the expected penalty.

**Decomposition of Brier Score (Murphy Decomposition):**
The Brier Score can be decomposed into three distinct components:
$$\text{BS} = \text{Reliability} - \text{Resolution} + \text{Uncertainty}$$
1. **Reliability (Calibration):** Measures how closely predicted probabilities match observed frequencies within probability bins. Perfect calibration yields a reliability term of $0$.
2. **Resolution:** Measures how much the model's predictions diverge from the sample base rate. High resolution means the model makes distinct, confident predictions for different instances.
3. **Uncertainty:** Reflects the inherent entropy of the event: $\bar{y}(1 - \bar{y})$. This component depends entirely on the dataset and cannot be reduced by the model.

```python
from sklearn.metrics import brier_score_loss

y_true = [1, 1, 0, 0]
perfect_probs = [1.0, 1.0, 0.0, 0.0]
uncalibrated_probs = [0.6, 0.7, 0.4, 0.3]

print("Perfect Brier Score:      ", brier_score_loss(y_true, perfect_probs))
print("Uncalibrated Brier Score: ", brier_score_loss(y_true, uncalibrated_probs))
```

---

### Question 13: How do you select the classification threshold beyond the default 0.5?

**Answer:**
Most classification algorithms output continuous probabilities $\hat{p} = \hat{P}(y = 1 \mid x)$. The standard decision rule assigns $\hat{y} = 1$ if $\hat{p} \ge 0.5$. This default assumes equal misclassification costs ($C(\text{FP}) = C(\text{FN})$) and balanced class distributions.

When misclassification costs are asymmetric or classes are imbalanced, optimal decision boundaries are established using quantitative threshold tuning:

**1. Expected Cost Minimization:**
Define explicit financial or operational costs for False Positives ($C_{\text{FP}}$) and False Negatives ($C_{\text{FN}}$). The expected misclassification cost at threshold $\tau$ is:
$$\text{Cost}(\tau) = C_{\text{FP}} \cdot \text{FP}(\tau) + C_{\text{FN}} \cdot \text{FN}(\tau)$$
Sweep candidate thresholds $\tau \in [0.01, 0.99]$ on cross-validation out-of-fold predictions and select:
$$\tau^* = \arg\min_{\tau} \text{Cost}(\tau)$$

**2. Metric Maximization ($F_\beta$ or MCC):**
If explicit financial costs cannot be quantified, sweep thresholds to directly maximize an operational metric (such as $F_1$, $F_2$, or Matthews Correlation Coefficient).

**3. Operating Constraint Matching:**
In many production environments, business requirements impose hard constraints:
- "Maintain Recall $\ge 95\%$ while maximizing Precision."
- "Limit False Positive Rate to $\le 1\%$ while maximizing Recall."
The threshold is selected directly from the Precision-Recall or ROC curve to satisfy the constraint.

```python
import numpy as np
from sklearn.metrics import precision_recall_curve

# Example: Finding threshold that guarantees at least 90% recall
precisions, recalls, thresholds = precision_recall_curve(y_test, y_probs)
# Find index where recall is at least 0.90 with maximum precision
valid_indices = np.where(recalls[:-1] >= 0.90)[0]
optimal_idx = valid_indices[np.argmax(precisions[valid_indices])]
optimal_threshold = thresholds[optimal_idx]

print(f"Optimal Threshold for >= 90% Recall: {optimal_threshold:.4f}")
print(f"Achieved Precision at this threshold: {precisions[optimal_idx]:.4f}")
```

---

### Question 14: What is group k-fold cross-validation and when do you need it?

**Answer:**
Standard K-Fold and Stratified K-Fold cross-validation assume that all samples are statistically independent. In many real-world applications, however, multiple observations originate from the same underlying entity, subject, or group.

**The Risk of Data Leakage:**
Consider a medical image classification dataset where each patient contributes $10$ distinct X-ray images. If you apply standard K-Fold cross-validation:
- Images from Patient A will likely appear in both the training fold and the validation fold simultaneously.
- The model can memorize patient-specific artifacts (e.g., patient anatomy, scanner brand, bone density) rather than general pathology markers.
- Validation performance will appear exceptionally high, but will collapse when the model is evaluated on new patients in production.

**Group K-Fold Protocol:**
Group K-Fold ensures that **all observations from any given group appear exclusively in either the training set or the validation set, never both**.
- If there are $M$ groups (e.g., patients, customers, recording devices), the groups themselves are partitioned into $K$ folds.
- Folds are balanced such that the total number of samples in each fold remains roughly equal, while strictly preventing group overlap across splits.

**When You Need Group K-Fold:**
1. **Medical Diagnostics:** Multiple scans, biopsies, or readings from the same patient.
2. **Speech and Audio Recognition:** Multiple utterances recorded by the same speaker.
3. **E-Commerce and Recommendation Systems:** Multiple browsing actions or transactions from the same user.
4. **Time/Location Clusters:** Multiple sensor readings from the same geographical station or device.

```python
import numpy as np
from sklearn.model_selection import GroupKFold

X = np.random.randn(8, 2)
y = np.array([0, 1, 0, 1, 0, 1, 0, 1])
# Groups identify which patient/entity generated each row
groups = np.array(['patient_1', 'patient_1', 'patient_2', 'patient_2',
                   'patient_3', 'patient_3', 'patient_4', 'patient_4'])

gkf = GroupKFold(n_splits=2)
for fold, (train_idx, val_idx) in enumerate(gkf.split(X, y, groups=groups)):
    print(f"Fold {fold}: Train groups {set(groups[train_idx])} vs Val groups {set(groups[val_idx])}")
```

---

### Question 15: What is Platt Scaling?

**Answer:**
Platt Scaling (Platt, 1999) is a parametric method for calibrating continuous outputs produced by classification models into well-calibrated posterior probabilities.

**Historical Context:**
Support Vector Machines (SVMs) produce continuous uncalibrated margin distances $f(x) = \mathbf{w}^T \phi(x) + b$, where $f(x) \in (-\infty, +\infty)$. Platt proposed transforming these margin distances into posterior probabilities by fitting a sigmoid function.

**Mathematical Formulation:**
The calibrated probability is modeled via a two-parameter logistic sigmoid:

$$P(y = 1 \mid f(x)) = \frac{1}{1 + \exp(A f(x) + B)}$$

The scalar parameters $A$ and $B$ are estimated by minimizing the cross-entropy (negative log-likelihood) loss over a holdout validation set:

$$\min_{A, B} -\sum_{i=1}^{N_{\text{val}}} \left[ t_i \ln P_i + (1 - t_i) \ln(1 - P_i) \right]$$

To prevent overfitting during parameter estimation, Platt introduced regularized target values $t_i$ using Bayesian priors rather than raw binary labels:
$$t_i = \begin{cases} \frac{N_+ + 1}{N_+ + 2} & \text{if } y_i = 1 \\ \frac{1}{N_- + 2} & \text{if } y_i = 0 \end{cases}$$

**Practical Characteristics:**
- **Parametric:** Assumes that the calibration error curve follows a sigmoidal profile.
- **Sample Efficiency:** Requires only two parameters ($A$ and $B$) to be fitted, making it effective even on relatively small validation sets ($N \approx 100 \text{ to } 1000$).
- **Comparison to Isotonic Regression:** Isotonic regression is non-parametric and can fit arbitrary monotonic curves, but is prone to overfitting on small datasets. Platt Scaling is preferred when validation data is limited.

```python
from sklearn.svm import SVC
from sklearn.calibration import CalibratedClassifierCV

# Train SVM with Platt Scaling calibration (cv='prefit' uses holdout validation set)
svm = SVC(kernel='linear')
svm.fit(X_train, y_train)

# Fit Platt scaling parameters on independent validation data
calibrated_svm = CalibratedClassifierCV(estimator=svm, method='sigmoid', cv='prefit')
calibrated_svm.fit(X_val, y_val)

calibrated_probabilities = calibrated_svm.predict_proba(X_test)
print("Calibrated probabilities sample:\n", calibrated_probabilities[:3])
```
