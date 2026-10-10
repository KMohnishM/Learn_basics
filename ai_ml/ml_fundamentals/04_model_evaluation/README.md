# Model Evaluation, Validation, and Statistical Assessment

Model evaluation is the systematic discipline of measuring how effectively a machine learning model generalizes beyond its training distribution. An algorithm that achieves zero training loss has merely memorized empirical data points. Without rigorous validation protocols, metric alignment with business costs, threshold calibration, and statistical significance testing, models deployed to production degrade catastrophically under distribution shift and unseen variance.

---

## 1. Why Evaluation Matters and the Evaluation Pipeline

### Generalization Error vs. Empirical Risk
In supervised learning, we assume training instances $(x_i, y_i) \sim \mathcal{D}$ are drawn independently and identically distributed (i.i.d.) from an unknown joint probability distribution $P(X, Y)$.

The true risk (expected loss) of a predictive hypothesis $h \in \mathcal{H}$ under loss function $L(y, h(x))$ is:

$$R(h) = \mathbb{E}_{(x, y) \sim P}[L(y, h(x))] = \int_{\mathcal{X} \times \mathcal{Y}} L(y, h(x)) \, dP(x, y)$$

Because $P(X, Y)$ is unknown, algorithms minimize empirical risk across observed training data $\mathcal{S}_{\text{train}} = \{(x_i, y_i)\}_{i=1}^N$:

$$\hat{R}_N(h) = \frac{1}{N} \sum_{i=1}^N L(y_i, h(x_i))$$

The fundamental challenge of statistical learning is that empirical risk is an optimistically biased estimator of true risk:

$$\mathbb{E}[\hat{R}_N(h_{\text{emp}})] < R(h_{\text{emp}})$$

Complex models (e.g., deep neural networks, unconstrained decision trees) can achieve $\hat{R}_N(h) = 0$ simply by memorizing noise. Generalization error is defined as the gap between true risk and empirical risk:

$$\text{gen\_gap}(h) = |R(h) - \hat{R}_N(h)|$$

### The End-to-End Evaluation Pipeline
A disciplined machine learning evaluation protocol enforces strict separation between training, model selection, and final performance assessment:
1. **Raw Ingestion & Partitioning:** Stratify data into three strictly isolated subsets:
   - **Training Set (60-70%):** Ingested by the optimization algorithm to update model weights.
   - **Validation Set (15-20%):** Used for hyperparameter tuning, feature selection, and early stopping.
   - **Test Set (15-20%):** Held out until final model freeze. Touched only once to estimate expected production risk.
2. **Data Leakage Prevention:** All transformation parameters (e.g., imputation medians, standard scaler means $\mu$ and variances $\sigma^2$, target encoders, PCA projection bases) must be computed strictly on the training partition and applied outward to validation and test sets.
3. **Threshold Calibration:** Determine decision boundaries based on asymmetric business utility costs rather than arbitrary default thresholds.
4. **Error Slicing & Diagnostics:** Evaluate metrics across demographic, temporal, and feature slices to uncover localized failure modes.

---

## 2. Classification Metrics

In binary classification, predictions $\hat{y} \in \{0, 1\}$ are compared against ground-truth labels $y \in \{0, 1\}$.

### The Confusion Matrix
The confusion matrix organizes all classification outcomes into four fundamental quadrants:

| | Actual Positive ($y = 1$) | Actual Negative ($y = 0$) |
|---|---|---|
| **Predicted Positive ($\hat{y} = 1$)** | True Positive (TP) | False Positive (FP) (Type I Error) |
| **Predicted Negative ($\hat{y} = 0$)** | False Negative (FN) (Type II Error) | True Negative (TN) |

Total sample count: $N = \text{TP} + \text{TN} + \text{FP} + \text{FN}$.

### Accuracy and the Imbalance Paradox
$$\text{Accuracy} = \frac{\text{TP} + \text{TN}}{\text{TP} + \text{TN} + \text{FP} + \text{FN}}$$
- **Failure Mode:** Under severe class imbalance, accuracy is meaningless. In fraud detection with 99.9% non-fraudulent transactions ($y = 0$) and 0.1% fraudulent transactions ($y = 1$), a trivial null model that always predicts $\hat{y} = 0$ achieves 99.9% accuracy while detecting 0% of fraud instances.

### Precision (Positive Predictive Value)
$$\text{Precision} = \frac{\text{TP}}{\text{TP} + \text{FP}}$$
- **Intuition:** Out of all instances flagged as positive, what proportion was actually positive?
- **Operational Focus:** Minimize False Positives. Critical in spam filtering (preventing legitimate emails from landing in spam folders) or automated investment trade execution.

### Recall (Sensitivity, True Positive Rate)
$$\text{Recall} = \text{TPR} = \frac{\text{TP}}{\text{TP} + \text{FN}}$$
- **Intuition:** Out of all actual positive instances, what proportion did the model successfully capture?
- **Operational Focus:** Minimize False Negatives. Critical in malignant tumor screening or nuclear reactor failure alerts, where missing a true positive is catastrophic.

### F1-Score and Generalized $F_\beta$
The F1-score is the harmonic mean of precision and recall:

$$F_1 = 2 \cdot \frac{\text{Precision} \cdot \text{Recall}}{\text{Precision} + \text{Recall}} = \frac{2\text{TP}}{2\text{TP} + \text{FP} + \text{FN}}$$

The harmonic mean heavily penalizes extreme disparities. A model with $\text{Precision} = 1.0$ and $\text{Recall} = 0.02$ has an arithmetic mean of $0.51$, but an $F_1$ of only $0.039$.

The generalized $F_\beta$ score weights recall $\beta$ times as heavily as precision:

$$F_\beta = (1 + \beta^2) \cdot \frac{\text{Precision} \cdot \text{Recall}}{\beta^2 \cdot \text{Precision} + \text{Recall}}$$
- $\beta = 2$: Prioritizes recall (medical diagnosis).
- $\beta = 0.5$: Prioritizes precision (legal document discovery).

### Specificity and False Positive Rate
$$\text{Specificity} = \text{TNR} = \frac{\text{TN}}{\text{TN} + \text{FP}}$$
$$\text{False Positive Rate (FPR)} = 1 - \text{Specificity} = \frac{\text{FP}}{\text{TN} + \text{FP}}$$

### Matthews Correlation Coefficient (MCC)
MCC treats binary classification as a correlation problem between true and predicted binary labels:

$$\text{MCC} = \frac{\text{TP} \cdot \text{TN} - \text{FP} \cdot \text{FN}}{\sqrt{(\text{TP} + \text{FP})(\text{TP} + \text{FN})(\text{TN} + \text{FP})(\text{TN} + \text{FN})}}$$

- Range: $[-1, +1]$. $+1$ indicates perfect prediction, $0$ indicates random performance, $-1$ indicates total inverse disagreement.
- Unlike $F_1$, which ignores True Negatives, MCC evaluates all four quadrants of the confusion matrix symmetrically, making it exceptionally reliable on imbalanced datasets.

### Cohen's Kappa ($\kappa$)
Cohen's Kappa measures agreement between model predictions and true labels while accounting for chance agreement:

$$\kappa = \frac{p_o - p_e}{1 - p_e}$$
where $p_o = \frac{\text{TP} + \text{TN}}{N}$ is observed accuracy, and $p_e$ is the expected hypothetical probability of chance agreement:
$$p_e = \left(\frac{\text{TP} + \text{FP}}{N} \cdot \frac{\text{TP} + \text{FN}}{N}\right) + \left(\frac{\text{FN} + \text{TN}}{N} \cdot \frac{\text{FP} + \text{TN}}{N}\right)$$

---

## 3. ROC Curves, PR Curves, and AUC

Most classification models output continuous posterior probabilities or decision confidence scores $s_i = \hat{P}(y = 1 \mid x_i) \in [0, 1]$. Mapping these scores to discrete labels requires selecting a decision threshold $\tau$:

$$\hat{y}_i = \begin{cases} 1 & \text{if } s_i \ge \tau \\ 0 & \text{if } s_i < \tau \end{cases}$$

### Receiver Operating Characteristic (ROC) Curve
The ROC curve plots the True Positive Rate (Sensitivity) on the $y$-axis against the False Positive Rate ($1 - \text{Specificity}$) on the $x$-axis as the classification threshold $\tau$ varies continuously from $1.0$ down to $0.0$.

- At $\tau = 1.0$: $\hat{y} = 0$ for all samples $\implies \text{TPR} = 0, \text{FPR} = 0$ (coordinate $(0, 0)$).
- At $\tau = 0.0$: $\hat{y} = 1$ for all samples $\implies \text{TPR} = 1, \text{FPR} = 1$ (coordinate $(1, 1)$).
- A purely random classifier produces the diagonal line $y = x$ ($\text{AUC} = 0.5$).
- A perfect classifier passes through the top-left coordinate $(0, 1)$ ($\text{AUC} = 1.0$).

### Probabilistic Interpretation of ROC-AUC
The Area Under the ROC Curve (ROC-AUC) represents the exact probability that the model will score a randomly chosen positive sample higher than a randomly chosen negative sample:

$$\text{AUC-ROC} = P(s(x^+) > s(x^-)) \quad \text{where } y(x^+) = 1, y(x^-) = 0$$

Equivalently, it is the Wilcoxon-Mann-Whitney $U$ statistic normalized by sample counts:

$$\text{AUC-ROC} = \frac{1}{N_+ N_-} \sum_{i: y_i = 1} \sum_{j: y_j = 0} \mathbb{I}(s_i > s_j)$$

### When ROC-AUC is Misleading: The Imbalance Problem
In datasets with extreme negative class dominance ($N_- \gg N_+$):
$$\text{FPR} = \frac{\text{FP}}{\text{FP} + \text{TN}}$$
Because $\text{TN}$ is massive, $\text{FP}$ can surge into thousands while FPR remains deceptively small (e.g., $0.01$). Consequently, the ROC curve appears nearly ideal ($\text{AUC} > 0.95$) even when precision is unacceptably low.

### Precision-Recall (PR) Curve
The PR curve plots Precision ($y$-axis) against Recall ($x$-axis) across all threshold values $\tau \in [1, 0]$.
- **Baseline for PR:** The baseline for a random classifier on a PR curve is not $0.5$; it equals the positive class prevalence:
  $$\text{Baseline}_{\text{PR}} = \frac{N_+}{N_+ + N_-}$$
- If positive prevalence is 1%, a random model has a horizontal PR curve at $y = 0.01$.
- **PR-AUC (Average Precision):** Measures the area under the PR curve:
  $$\text{PR-AUC} = \sum_k (\text{Recall}_k - \text{Recall}_{k-1}) \cdot \text{Precision}_k$$
- **Rule of Thumb:** On imbalanced datasets, use PR-AUC rather than ROC-AUC to accurately reflect precision degradation caused by false positives.

---

## 4. Regression Metrics

In regression problems, the goal is to evaluate the discrepancy between continuous ground-truth values $y \in \mathbb{R}$ and continuous predictions $\hat{y} \in \mathbb{R}$.

### Mean Squared Error (MSE)
$$\text{MSE} = \frac{1}{N} \sum_{i=1}^N (y_i - \hat{y}_i)^2$$
- **Properties:** Smooth and everywhere differentiable, making it ideal as an optimization loss function.
- **Outlier Penalty:** Errors are squared, meaning an error of $10$ units is penalized $100$ times more heavily than an error of $1$ unit. Susceptible to distortion by extreme anomalies.

### Root Mean Squared Error (RMSE)
$$\text{RMSE} = \sqrt{\frac{1}{N} \sum_{i=1}^N (y_i - \hat{y}_i)^2}$$
- **Properties:** Preserves the squaring penalty of MSE while converting the error metric back into the original units of the target variable $y$.

### Mean Absolute Error (MAE)
$$\text{MAE} = \frac{1}{N} \sum_{i=1}^N |y_i - \hat{y}_i|$$
- **Properties:** Represents the expected $L_1$ norm distance. Penalizes all errors linearly.
- **Robustness:** Highly robust to extreme outliers. Minimizing MAE corresponds mathematically to estimating the conditional **median**, whereas minimizing MSE estimates the conditional **mean**.

### Mean Absolute Percentage Error (MAPE)
$$\text{MAPE} = \frac{100\%}{N} \sum_{i=1}^N \left| \frac{y_i - \hat{y}_i}{y_i} \right|$$
- **Properties:** Scale-independent metric expressed as a percentage, enabling comparisons across series with different units.
- **Severe Pitfalls:** Undefined when $y_i = 0$. Asymmetric penalty: heavily penalizes over-predictions (errors where $\hat{y}_i > y_i$ have no upper bound, whereas under-predictions $\hat{y}_i = 0$ can never exceed 100% error).

### Coefficient of Determination ($R^2$)
$$R^2 = 1 - \frac{\text{SS}_{\text{res}}}{\text{SS}_{\text{tot}}} = 1 - \frac{\sum_{i=1}^N (y_i - \hat{y}_i)^2}{\sum_{i=1}^N (y_i - \bar{y})^2}$$
- **Interpretation:** The proportion of variance in the dependent variable explained by the model relative to a trivial baseline that always predicts the sample mean $\bar{y}$.
- **Values:**
  - $R^2 = 1.0$: Perfect predictions ($\hat{y}_i = y_i$).
  - $R^2 = 0.0$: The model performs identically to the constant mean baseline $\bar{y}$.
  - $R^2 < 0.0$: The model's predictions have larger squared error than simply predicting the mean. This occurs when an overfitted model is evaluated on unseen test data.

### Adjusted $R^2$
Standard $R^2$ never decreases when new features are added to a model, even if those features are pure noise. Adjusted $R^2$ incorporates a degrees-of-freedom penalty:

$$R_{\text{adj}}^2 = 1 - \left[ \frac{(1 - R^2)(N - 1)}{N - p - 1} \right]$$
where $N$ is sample size and $p$ is the number of explanatory features. Adjusted $R^2$ increases only if an added feature reduces unexplained variance by more than what would be expected by random chance.

---

## 5. Multiclass Metrics and Aggregation

When the target variable comprises $K > 2$ discrete classes, binary metrics must be aggregated across individual One-vs-Rest (OvR) evaluations.

Let $M_k$ denote a metric (Precision, Recall, F1) computed treating class $k$ as positive and all remaining classes as negative, with class support $N_k = \sum_{i=1}^N \mathbb{I}(y_i = k)$.

### Macro-Averaging
$$\text{Macro } M = \frac{1}{K} \sum_{k=1}^K M_k$$
- Computes the unweighted arithmetic mean of metric values across all classes.
- **Application:** Assigns equal importance to every class regardless of sample frequency. Sensitive to poor performance on small minority classes. Recommended when all classes are equally critical.

### Micro-Averaging
$$\text{Micro Precision} = \frac{\sum_{k=1}^K \text{TP}_k}{\sum_{k=1}^K (\text{TP}_k + \text{FP}_k)}$$
- Globally pools true positives, false positives, and false negatives across all classes before computing the final metric.
- **Application:** In single-label multiclass classification, Micro-Precision, Micro-Recall, and Micro-F1 are mathematically identical to overall Accuracy. Dominated by majority classes.

### Weighted-Averaging
$$\text{Weighted } M = \sum_{k=1}^K \left( \frac{N_k}{N} \right) M_k$$
- Weights each class's metric by its support in the dataset.
- **Application:** Reflects real-world class distributions, but can mask poor performance on critical minority classes.

---

## 6. Threshold Selection Strategies

Using a default threshold of $\tau = 0.5$ assumes symmetric error costs ($C(\text{FP}) = C(\text{FN})$) and balanced class distributions. In practice, costs are almost always asymmetric.

### Business-Driven Cost Optimization
Let $C(\text{FP})$ denote the monetary or operational cost of a False Positive, and $C(\text{FN})$ denote the cost of a False Negative. The expected total cost as a function of threshold $\tau$ is:

$$\text{Cost}(\tau) = C(\text{FP}) \cdot \text{FP}(\tau) + C(\text{FN}) \cdot \text{FN}(\tau)$$

The optimal operational threshold minimizes total cost:

$$\tau^* = \arg\min_{\tau \in [0, 1]} \text{Cost}(\tau)$$

### Maximizing $F_\beta$ or MCC Across Thresholds
When explicit financial costs cannot be quantified:
1. Sweep candidate thresholds $\tau \in [0.01, 0.99]$ across out-of-fold validation predictions.
2. For each candidate threshold, evaluate the target objective ($F_1$, $F_2$, or MCC).
3. Select $\tau^*$ that maximizes the metric, then freeze this value for deployment.

---

## 7. Cross-Validation Strategies

Cross-validation provides unbiased estimates of generalization performance while quantifying variance across different data splits.

### K-Fold Cross-Validation
1. Partition dataset $\mathcal{D}$ into $K$ disjoint subsets (folds) of approximately equal size: $\mathcal{D}_1, \dots, \mathcal{D}_K$.
2. For each iteration $k \in \{1, \dots, K\}$:
   - Train the model on $\mathcal{D} \setminus \mathcal{D}_k$.
   - Evaluate performance on held-out fold $\mathcal{D}_k$.
3. Compute the mean score $\bar{S} = \frac{1}{K}\sum_{k=1}^K S_k$ and standard error $\text{SE} = \frac{s}{\sqrt{K}}$.

### Stratified K-Fold
In standard K-Fold, random sampling can yield folds with skewed class proportions. Stratified K-Fold enforces that each fold maintains the identical class label distribution as the complete dataset.
- **Mandatory for:** Imbalanced classification tasks.

### Repeated K-Fold
Runs $K$-fold cross-validation $R$ times using different random partitioning seeds (e.g., $5$ repeats of $10$ folds = $50$ total fits).
- **Benefit:** Reduces the variance of the performance estimate, providing tighter confidence intervals.

### Leave-One-Out Cross-Validation (LOOCV)
A special case where $K = N$. The model is trained on $N - 1$ samples and evaluated on the single remaining sample, repeated $N$ times.
- **Pros:** Almost unbiased estimate of true risk.
- **Cons:** High computational cost ($\mathcal{O}(N)$ fits); estimates exhibit high variance because training sets overlap by $\frac{N-2}{N-1}$, creating strong positive covariance between fold estimates.

### Time-Series Split (Walk-Forward Validation)
Standard K-Fold randomly shuffles samples, which causes **lookahead bias** on time-dependent data (training on future information to predict past events).
- Walk-forward validation enforces strict temporal ordering:
  - Fold 1: Train on $[t_0 \dots t_k]$, Test on $[t_{k+1} \dots t_{k+m}]$
  - Fold 2: Train on $[t_0 \dots t_{k+m}]$, Test on $[t_{k+m+1} \dots t_{k+2m}]$
  - Fold $j$: Expanding training window with strictly subsequent testing window.

### Group K-Fold
When multiple observations originate from the same underlying entity (e.g., multiple medical images from the same patient, multiple audio clips from the same speaker), random splitting leaks patient-specific features between training and validation sets.
- Group K-Fold ensures that all observations from any given group appear exclusively in either the training set or the validation set, never both.

---

## 8. Hyperparameter Optimization

Hyperparameter tuning explores the configuration space $\boldsymbol{\Lambda}$ to find $\boldsymbol{\lambda}^* = \arg\max_{\boldsymbol{\lambda} \in \boldsymbol{\Lambda}} f(\boldsymbol{\lambda})$, where $f$ represents cross-validation performance.

### Grid Search (`GridSearchCV`)
Evaluates the full Cartesian product across discrete candidate values:
$$\boldsymbol{\Lambda} = \Lambda_1 \times \Lambda_2 \times \dots \times \Lambda_d$$
- **Flaw:** Suffers from the curse of dimensionality. For $d$ hyperparameters with $m$ candidates each, complexity scales as $\mathcal{O}(m^d)$. Inefficient when some hyperparameters have low impact on performance.

### Randomized Search (`RandomizedSearchCV`)
Bergstra and Bengio (2012) proved that sampling configurations uniformly at random from continuous probability distributions is significantly more efficient than grid search. Because most models are sensitive to only a small subset of hyperparameters, random search tests far more distinct values along each individual dimension for the same computational budget.

### Bayesian Optimization and Optuna
Bayesian optimization treats hyperparameter evaluation as a black-box function $f(\boldsymbol{\lambda})$ and constructs a probabilistic surrogate model (such as a Gaussian Process or Tree-structured Parzen Estimator, TPE):
1. Fit a surrogate model to all historically evaluated points $\{(\boldsymbol{\lambda}_i, y_i)\}_{i=1}^t$.
2. Optimize an acquisition function (e.g., Expected Improvement $\text{EI}(\boldsymbol{\lambda})$) to choose the next configuration that balances:
   - **Exploitation:** Sampling regions with high predicted performance.
   - **Exploration:** Sampling regions with high surrogate uncertainty.
3. Optuna uses Tree-structured Parzen Estimators (TPE) to model $p(\boldsymbol{\lambda} \mid y > y^*)$ and $p(\boldsymbol{\lambda} \mid y \le y^*)$, enabling efficient search across complex mixed spaces.

### Hyperband and Successive Halving
Bandit-based early-stopping algorithms allocate minimal resources (epochs, subsets of samples) to a large pool of configurations, iteratively pruning the worst-performing fraction (e.g., lower half) and doubling resource allocations for surviving candidates until optimal configurations remain.

---

## 9. Learning Curves and Diagnostic Analysis

A learning curve plots training performance and validation performance as a function of the number of training observations $N$.

### Diagnosing High Bias (Underfitting)
- **Visual Signature:** Both training error and validation error plateau early at an unacceptably high error rate. The generalization gap between the two curves is narrow.
- **Underlying Cause:** The model lacks the representational capacity to capture patterns in the data (e.g., fitting a linear model to a quadratic relationship).
- **Corrective Actions:**
  - Increase model capacity (e.g., deeper trees, more neural network layers, polynomial features).
  - Engineer new informative features.
  - Decrease regularization strength ($\lambda \downarrow$, $C \uparrow$).
  - **Adding more data will NOT help.**

### Diagnosing High Variance (Overfitting)
- **Visual Signature:** Training error remains very low, but validation error remains substantially higher, leaving a wide generalization gap.
- **Underlying Cause:** The model has sufficient capacity to memorize noise and idiosyncrasies of the training sample.
- **Corrective Actions:**
  - Collect and ingest more training observations (the validation curve will steadily trend toward the training curve).
  - Increase regularization strength ($\lambda \uparrow$, dropout, $L_1/L_2$ penalties).
  - Perform dimensionality reduction or prune uninformative features.
  - Simplify model architecture (constrain tree depth, decrease hidden units).

---

## 10. Probability Calibration

Many algorithms output values that resemble probabilities but do not reflect true posterior likelihoods $P(y = 1 \mid x)$.
- **Support Vector Machines:** Distance to the separating hyperplane is not calibrated.
- **Tree Ensembles (Random Forests, Gradient Boosting):** Bagging and extreme leaf purity push predicted probabilities away from $0$ and $1$ toward the empirical baseline.
- **Deep Neural Networks:** Modern deep architectures trained with cross-entropy and weight decay often produce severely overconfident probability estimates (Guo et al., 2017).

### Calibration Curve (Reliability Diagram)
To construct a reliability diagram:
1. Divide predicted probabilities $s_i \in [0, 1]$ into $M$ discrete bins (e.g., $[0, 0.1), [0.1, 0.2), \dots$).
2. For each bin $B_m$, calculate:
   - Mean predicted probability: $\text{conf}(B_m) = \frac{1}{|B_m|} \sum_{i \in B_m} s_i$
   - Empirical fraction of positives: $\text{acc}(B_m) = \frac{1}{|B_m|} \sum_{i \in B_m} y_i$
3. Plot $\text{acc}(B_m)$ vs. $\text{conf}(B_m)$. A perfectly calibrated model aligns with the diagonal line $y = x$.

### Calibration Methods
1. **Platt Scaling (Sigmoid Fit):** Fits a univariate logistic regression model on validation decision logits $f(x)$:
   $$P(y = 1 \mid f) = \frac{1}{1 + \exp(A f(x) + B)}$$
   Parameters $A$ and $B$ are optimized via maximum likelihood on a holdout validation set. Assumes calibration errors follow a sigmoid profile.
2. **Isotonic Regression:** Fits a non-parametric, monotonic step function $\hat{y} = m(f)$ using the pair-adjacent violators algorithm (PAVA). Flexible and assumption-free, but requires larger sample sizes ($N > 1000$) to prevent overfitting.

### The Brier Score
The Brier score measures the mean squared error of probabilistic predictions:

$$\text{BS} = \frac{1}{N} \sum_{i=1}^N (s_i - y_i)^2$$

- Range: $[0, 1]$. Optimal score is $0.0$.
- The Brier score can be decomposed into three components:
  $$\text{BS} = \text{Reliability} - \text{Resolution} + \text{Uncertainty}$$
  This makes it a proper scoring rule that penalizes miscalibration and poor discriminative power simultaneously.

---

## 11. Experiment Tracking and Reproducibility

Modern machine learning requires tracking code, hyperparameters, datasets, and artifacts across hundreds of training runs to ensure reproducibility.

### Core Tracking Principles
- **Configuration Logging:** Record all hyperparameter values, random seeds, and pipeline settings.
- **Metric Time-Series:** Track loss, accuracy, and validation metrics per epoch or step to inspect training dynamics.
- **Artifact Versioning:** Persist trained model binaries, confusion matrix plots, and dataset hashes.

### MLflow Integration
```python
import mlflow
import mlflow.sklearn

with mlflow.start_run(run_name="gradient_boosting_baseline"):
    # Log hyperparameters
    mlflow.log_param("n_estimators", 150)
    mlflow.log_param("learning_rate", 0.05)
    
    # Train and evaluate
    model.fit(X_train, y_train)
    val_auc = roc_auc_score(y_val, model.predict_proba(X_val)[:, 1])
    
    # Log evaluation metrics
    mlflow.log_metric("val_roc_auc", val_auc)
    
    # Log model artifact
    mlflow.sklearn.log_model(model, "model")
```

### Weights & Biases (W&B) Integration
```python
import wandb

wandb.init(project="credit-default-risk", config={"learning_rate": 0.05, "epochs": 50})
# Log per-epoch validation metrics
for epoch in range(epochs):
    train_loss = train_one_epoch()
    val_loss = validate()
    wandb.log({"epoch": epoch, "train_loss": train_loss, "val_loss": val_loss})
wandb.finish()
```

---

## 12. Statistical Significance Testing

Comparing two models based on a single point estimate (e.g., Model A: 89.2% accuracy vs. Model B: 88.7% accuracy on a test set) can be misleading. Statistical tests determine whether an observed performance difference reflects genuine superiority or random variation.

### McNemar's Test for Paired Classifiers
McNemar's test compares two classifiers evaluated on the exact same test dataset. It constructs a $2 \times 2$ contingency table focusing exclusively on discordant predictions:

| | Model B Correct | Model B Incorrect |
|---|---|---|
| **Model A Correct** | $n_{00}$ | $n_{01}$ (A correct, B wrong) |
| **Model A Incorrect** | $n_{10}$ (A wrong, B correct) | $n_{11}$ |

Under the null hypothesis $H_0$, both models have identical error rates ($P(n_{01}) = P(n_{10})$). The test statistic with continuity correction is:

$$\chi^2 = \frac{(|n_{01} - n_{10}| - 1)^2}{n_{01} + n_{10}} \sim \chi^2(1)$$

If $p < 0.05$, reject $H_0$; the performance difference between Model A and Model B is statistically significant.

### Corrected Resampled Paired t-Test on CV Folds
Standard Student's t-tests on cross-validation folds violate the fundamental assumption of sample independence because training sets overlap substantially across folds. Nadeau and Bengio (2003) introduced the corrected resampled t-test:

$$t = \frac{\bar{d}}{\sqrt{\left( \frac{1}{K} + \frac{N_{\text{test}}}{N_{\text{train}}} \right) s^2}}$$
where $\bar{d}$ is the mean difference between fold scores, $s^2$ is the sample variance across folds, and $\frac{N_{\text{test}}}{N_{\text{train}}}$ adjusts for the training overlap.

---

## 13. End-to-End Implementation Code Examples

### Example 1: Confusion Matrix Visualization and Metric Diagnostics

```python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.datasets import make_classification
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import confusion_matrix, ConfusionMatrixDisplay, classification_report, matthews_corrcoef

# Generate synthetic dataset with 85:15 class distribution
X, y = make_classification(
    n_samples=2000, n_features=20, n_informative=10,
    weights=[0.85, 0.15], random_state=42
)

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.25, stratify=y, random_state=42)

model = LogisticRegression(max_iter=1000, random_state=42)
model.fit(X_train, y_train)
y_preds = model.predict(X_test)

# Compute Confusion Matrix and MCC
cm = confusion_matrix(y_test, y_preds)
mcc = matthews_corrcoef(y_test, y_preds)

print("Classification Report:")
print(classification_report(y_test, y_preds, digits=4))
print(f"Matthews Correlation Coefficient (MCC): {mcc:.4f}")

# Plot normalized Confusion Matrix
fig, ax = plt.subplots(figsize=(6, 5))
disp = ConfusionMatrixDisplay(confusion_matrix=cm, display_labels=['Majority (0)', 'Minority (1)'])
disp.plot(cmap='Blues', ax=ax, values_format='d')
plt.title(f"Confusion Matrix (MCC = {mcc:.3f})")
plt.tight_layout()
plt.savefig("confusion_matrix_display.png", dpi=150)
plt.close()
```

---

### Example 2: Multi-Model ROC and Precision-Recall Curves

```python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.datasets import make_classification
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LogisticRegression
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import roc_curve, auc, precision_recall_curve, average_precision_score

# Generate imbalanced classification dataset (95:5 ratio)
X, y = make_classification(
    n_samples=3000, n_features=20, weights=[0.95, 0.05],
    flip_y=0.02, random_state=42
)
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.3, stratify=y, random_state=42)

# Fit two candidate models
lr_model = LogisticRegression(max_iter=1000, random_state=42).fit(X_train, y_train)
rf_model = RandomForestClassifier(n_estimators=100, max_depth=5, random_state=42).fit(X_train, y_train)

y_prob_lr = lr_model.predict_proba(X_test)[:, 1]
y_prob_rf = rf_model.predict_proba(X_test)[:, 1]

# Compute ROC Curves and AUC
fpr_lr, tpr_lr, _ = roc_curve(y_test, y_prob_lr)
fpr_rf, tpr_rf, _ = roc_curve(y_test, y_prob_rf)
roc_auc_lr = auc(fpr_lr, tpr_lr)
roc_auc_rf = auc(fpr_rf, tpr_rf)

# Compute Precision-Recall Curves and Average Precision
prec_lr, rec_lr, _ = precision_recall_curve(y_test, y_prob_lr)
prec_rf, rec_rf, _ = precision_recall_curve(y_test, y_prob_rf)
pr_auc_lr = average_precision_score(y_test, y_prob_lr)
pr_auc_rf = average_precision_score(y_test, y_prob_rf)

# Plot ROC and PR side by side
fig, axes = plt.subplots(1, 2, figsize=(14, 5))

# Plot ROC
axes[0].plot(fpr_lr, tpr_lr, label=f'Logistic Regression (AUC = {roc_auc_lr:.3f})', lw=2)
axes[0].plot(fpr_rf, tpr_rf, label=f'Random Forest (AUC = {roc_auc_rf:.3f})', lw=2)
axes[0].plot([0, 1], [0, 1], 'k--', alpha=0.6, label='Random Chance')
axes[0].set_title("ROC Curves (Deceptive under Imbalance)")
axes[0].set_xlabel("False Positive Rate (FPR)")
axes[0].set_ylabel("True Positive Rate (TPR)")
axes[0].legend(loc='lower right')
axes[0].grid(True, alpha=0.3)

# Plot Precision-Recall
baseline_prevalence = np.mean(y_test)
axes[1].plot(rec_lr, prec_lr, label=f'Logistic Regression (PR-AUC = {pr_auc_lr:.3f})', lw=2)
axes[1].plot(rec_rf, prec_rf, label=f'Random Forest (PR-AUC = {pr_auc_rf:.3f})', lw=2)
axes[1].axhline(y=baseline_prevalence, color='k', linestyle='--', alpha=0.6, label=f'Baseline ({baseline_prevalence:.3f})')
axes[1].set_title("Precision-Recall Curves (Informative)")
axes[1].set_xlabel("Recall")
axes[1].set_ylabel("Precision")
axes[1].legend(loc='lower left')
axes[1].grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig("roc_vs_pr_curves.png", dpi=150)
plt.close()
```

---

### Example 3: Cross-Validation Strategies with Scikit-Learn

```python
import numpy as np
from sklearn.model_selection import (
    KFold, StratifiedKFold, TimeSeriesSplit, GroupKFold, cross_val_score
)
from sklearn.ensemble import GradientBoostingClassifier

X = np.random.randn(200, 10)
y = np.random.choice([0, 1], size=200, p=[0.8, 0.2])
groups = np.repeat(np.arange(40), 5)  # 40 distinct groups/subjects

clf = GradientBoostingClassifier(n_estimators=30, random_state=42)

# 1. Standard K-Fold
kf = KFold(n_splits=5, shuffle=True, random_state=42)
scores_kf = cross_val_score(clf, X, y, cv=kf, scoring='roc_auc')

# 2. Stratified K-Fold
skf = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
scores_skf = cross_val_score(clf, X, y, cv=skf, scoring='roc_auc')

# 3. Time Series Split (Walk-forward)
tscv = TimeSeriesSplit(n_splits=5)
scores_tscv = cross_val_score(clf, X, y, cv=tscv, scoring='roc_auc')

# 4. Group K-Fold (Prevents subject leakage)
gkf = GroupKFold(n_splits=5)
scores_gkf = cross_val_score(clf, X, y, groups=groups, cv=gkf, scoring='roc_auc')

print(f"K-Fold ROC-AUC:            {np.mean(scores_kf):.3f} +/- {np.std(scores_kf):.3f}")
print(f"Stratified K-Fold ROC-AUC: {np.mean(scores_skf):.3f} +/- {np.std(scores_skf):.3f}")
print(f"TimeSeriesSplit ROC-AUC:   {np.mean(scores_tscv):.3f} +/- {np.std(scores_tscv):.3f}")
print(f"Group K-Fold ROC-AUC:      {np.mean(scores_gkf):.3f} +/- {np.std(scores_gkf):.3f}")
```

---

### Example 4: Optuna Bayesian Hyperparameter Optimization

```python
import optuna
import numpy as np
from sklearn.datasets import load_breast_cancer
from sklearn.ensemble import GradientBoostingClassifier
from sklearn.model_selection import StratifiedKFold, cross_val_score

# Suppress Optuna logging messages during optimization
optuna.logging.set_verbosity(optuna.logging.WARNING)

data = load_breast_cancer()
X, y = data.data, data.target

def objective(trial):
    # Suggest hyperparameter values from defined prior distributions
    params = {
        'n_estimators': trial.suggest_int('n_estimators', 40, 200, step=20),
        'learning_rate': trial.suggest_float('learning_rate', 0.01, 0.2, log=True),
        'max_depth': trial.suggest_int('max_depth', 2, 6),
        'subsample': trial.suggest_float('subsample', 0.6, 1.0),
        'random_state': 42
    }
    
    clf = GradientBoostingClassifier(**params)
    skf = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
    scores = cross_val_score(clf, X, y, cv=skf, scoring='roc_auc')
    return np.mean(scores)

# Run Tree-structured Parzen Estimator (TPE) Bayesian search
study = optuna.create_study(direction='maximize', sampler=optuna.samplers.TPESampler(seed=42))
study.optimize(objective, n_trials=25, timeout=120)

print("Best Trial:")
print(f"  CV ROC-AUC: {study.best_value:.4f}")
print("  Optimal Parameters:")
for key, value in study.best_params.items():
    print(f"    {key}: {value}")
```

---

### Example 5: Learning Curve Plotting for Bias-Variance Diagnosis

```python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.datasets import load_digits
from sklearn.linear_model import RidgeClassifier
from sklearn.model_selection import learning_curve, StratifiedKFold

digits = load_digits()
X, y = digits.data, digits.target

cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
train_sizes, train_scores, val_scores = learning_curve(
    RidgeClassifier(alpha=100.0), X, y, cv=cv, scoring='accuracy',
    train_sizes=np.linspace(0.1, 1.0, 8), random_state=42
)

# Compute mean and standard deviations
train_mean = np.mean(train_scores, axis=1)
train_std = np.std(train_scores, axis=1)
val_mean = np.mean(val_scores, axis=1)
val_std = np.std(val_scores, axis=1)

plt.figure(figsize=(8, 5))
plt.plot(train_sizes, train_mean, 'o-', color='navy', label='Training Score')
plt.fill_between(train_sizes, train_mean - train_std, train_mean + train_std, alpha=0.15, color='navy')

plt.plot(train_sizes, val_mean, 's-', color='darkred', label='Cross-Validation Score')
plt.fill_between(train_sizes, val_mean - val_std, val_mean + val_std, alpha=0.15, color='darkred')

plt.title("Learning Curves (Diagnosing Bias and Variance)")
plt.xlabel("Number of Training Instances")
plt.ylabel("Accuracy Score")
plt.legend(loc="lower right")
plt.grid(True, alpha=0.3)
plt.tight_layout()
plt.savefig("learning_curve_diagnosis.png", dpi=150)
plt.close()

print(f"Final Training Score: {train_mean[-1]:.4f}")
print(f"Final Validation Score: {val_mean[-1]:.4f}")
print(f"Generalization Gap: {train_mean[-1] - val_mean[-1]:.4f}")
```

---

### Example 6: Calibration Curves (Reliability Diagram) and Brier Score

```python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.datasets import make_classification
from sklearn.model_selection import train_test_split
from sklearn.svm import SVC
from sklearn.calibration import CalibratedClassifierCV, calibration_curve
from sklearn.metrics import brier_score_loss

# Generate synthetic dataset
X, y = make_classification(n_samples=2500, n_features=15, n_informative=8, random_state=42)
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.4, random_state=42)

# Uncalibrated Support Vector Classifier (raw margin distance)
base_svc = SVC(kernel='rbf', probability=True, random_state=42)
base_svc.fit(X_train, y_train)

# Platt Scaled (Sigmoidal) Calibrated Classifier
platt_svc = CalibratedClassifierCV(estimator=SVC(kernel='rbf', random_state=42), method='sigmoid', cv=3)
platt_svc.fit(X_train, y_train)

# Isotonic Regressed Calibrated Classifier
isotonic_svc = CalibratedClassifierCV(estimator=SVC(kernel='rbf', random_state=42), method='isotonic', cv=3)
isotonic_svc.fit(X_train, y_train)

# Predict probabilities
prob_uncal = base_svc.predict_proba(X_test)[:, 1]
prob_platt = platt_svc.predict_proba(X_test)[:, 1]
prob_iso = isotonic_svc.predict_proba(X_test)[:, 1]

# Evaluate Brier scores (lower is better)
brier_uncal = brier_score_loss(y_test, prob_uncal)
brier_platt = brier_score_loss(y_test, prob_platt)
brier_iso = brier_score_loss(y_test, prob_iso)

print(f"Uncalibrated SVC Brier Score: {brier_uncal:.4f}")
print(f"Platt Scaled SVC Brier Score: {brier_platt:.4f}")
print(f"Isotonic SVC Brier Score:     {brier_iso:.4f}")

# Generate calibration curves
prob_true_uncal, prob_pred_uncal = calibration_curve(y_test, prob_uncal, n_bins=10)
prob_true_platt, prob_pred_platt = calibration_curve(y_test, prob_platt, n_bins=10)
prob_true_iso, prob_pred_iso = calibration_curve(y_test, prob_iso, n_bins=10)

plt.figure(figsize=(8, 6))
plt.plot([0, 1], [0, 1], "k--", label="Perfect Calibration")
plt.plot(prob_pred_uncal, prob_true_uncal, "s-", label=f"Uncalibrated (Brier = {brier_uncal:.3f})")
plt.plot(prob_pred_platt, prob_true_platt, "o-", label=f"Platt Scaling (Brier = {brier_platt:.3f})")
plt.plot(prob_pred_iso, prob_true_iso, "^-", label=f"Isotonic (Brier = {brier_iso:.3f})")

plt.title("Reliability Diagram (Calibration Curves)")
plt.xlabel("Mean Predicted Probability")
plt.ylabel("Fraction of Positives")
plt.legend(loc="upper left")
plt.grid(True, alpha=0.3)
plt.tight_layout()
plt.savefig("calibration_reliability_curves.png", dpi=150)
plt.close()
```
