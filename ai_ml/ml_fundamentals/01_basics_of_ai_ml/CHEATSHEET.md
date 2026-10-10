# Machine Learning Fundamentals Quick Reference

---

## 1. Machine Learning Paradigms Comparison

| Paradigm | Input Data | Feedback / Target Signal | Core Objective | Representative Algorithms / Models | Typical Production Use Cases |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Supervised Learning | Features X with labels Y | Explicit ground-truth labels y_i | Minimize empirical risk E[L(f(X), Y)] | Linear/Logistic Regression, GBDT, Random Forest | Fraud detection, property valuation, medical diagnosis |
| Unsupervised Learning | Unlabeled features X | None (intrinsic data geometry) | Discover latent distribution, clusters, manifolds | k-Means, PCA, DBSCAN, Gaussian Mixture Models | Customer segmentation, anomaly detection, embeddings |
| Self-Supervised Learning | Unlabeled features X | Pseudo-labels extracted from structure | Pretext representation optimization | Masked Autoencoders, BERT, SimCLR, MoCo | Vision & NLP foundation pretraining, speech encoding |
| Reinforcement Learning | State observations S | Scalar reward signal R from environment | Maximize expected discounted return E[sum gamma^t R_t] | Q-Learning, PPO, SAC, Deep Q-Networks | Robotics, autonomous systems, resource scheduling |

---

## 2. Bias-Variance Tradeoff Diagnostics and Remediation

| Condition | Training Loss | Validation Loss | Primary Root Cause | Effective Engineering Remedies |
| :--- | :--- | :--- | :--- | :--- |
| High Bias (Underfitting) | Unacceptably High | Nearly equal to Train Loss | Hypothesis space too constrained; model under-parameterized | 1. Increase model capacity (depth, width, poly degree)<br>2. Engineer non-linear features & interactions<br>3. Relax regularization (decrease lambda, increase C) |
| Balanced (Optimal) | Low | Low (near Train Loss) | Optimal hypothesis alignment with data distribution | 1. Maintain current hyperparameters<br>2. Evaluate on isolated pristine test set |
| High Variance (Overfitting)| Exceptionally Low | Diverges upward from Train Loss| Model fitting sample noise and spurious correlations | 1. Increase training dataset volume / data augmentation<br>2. Add regularization (L1, L2, dropout)<br>3. Apply feature selection / reduce dimensionality<br>4. Implement early stopping |

---

## 3. Regularization Comparison

| Technique | Mathematical Penalty | Gradient Behavior | Sparsity | Primary Advantage | Best Suited Scenarios |
| :--- | :--- | :--- | :--- | :--- | :--- |
| L2 (Ridge) | (lambda / 2) * ||w||_2^2 | -alpha * lambda * w (linear decay) | No (weights -> 0 asymptotically) | Stable solution; handles multicollinearity | Correlated features, continuous tabular signals |
| L1 (Lasso) | lambda * ||w||_1 | -alpha * lambda * sign(w) (constant) | Yes (weights driven exactly to 0.0) | Automated feature selection | Sparse high-dimensional data (d >> N), gene arrays |
| Elastic Net | r*lambda*||w||_1 + (1-r)*(lambda/2)*||w||_2^2 | Combined L1 subgradient + L2 shrinkage | Yes (controlled by l1_ratio r) | Feature selection with group preservation | Correlated features where feature selection is required |
| Dropout | Stochastic neuron masking (prob p) | Inverted scaling: a / (1 - p) during train | Dynamic run-time sparsity | Prevents co-adaptation; approximates ensembles| Deep neural networks, dense multi-layer perceptrons |

---

## 4. Loss Functions Quick Reference

| Loss Function | Target Domain | Mathematical Definition | Gradient w.r.t Activation (z) | Key Characteristic |
| :--- | :--- | :--- | :--- | :--- |
| Mean Squared Error (MSE) | Regression (y in R) | (1/2) * (y - y_hat)^2 | (y_hat - y) * y_hat' | Sensitive to outliers; quadratic penalty |
| Mean Absolute Error (MAE) | Regression (y in R) | \|y - y_hat\| | sign(y_hat - y) | Robust to outliers; constant gradient magnitude |
| Binary Cross-Entropy (BCE) | Binary Class (y in {0,1}) | -[y*log(y_hat) + (1-y)*log(1-y_hat)] | y_hat - y (with sigmoid) | Cancels sigmoid saturation; steep gradient on errors |
| Categorical Cross-Entropy | Multiclass (y in {1..K}) | -sum_{c=1}^K y_c * log(y_hat_c) | y_hat_c - y_c (with softmax) | Information-theoretic log-likelihood maximization |

---

## 5. Cross-Validation Strategies

| Strategy | Partitioning Mechanism | Computational Cost | Variance of Estimator | Recommended Use Case |
| :--- | :--- | :--- | :--- | :--- |
| Standard k-Fold | Uniform random k non-overlapping folds | O(k * Fit_Time) | Moderate | Balanced regression and general classification |
| Stratified k-Fold | Partitions preserving class proportions | O(k * Fit_Time) | Low on imbalanced data | Imbalanced classification tasks (mandatory) |
| Leave-One-Out (LOOCV) | k = N folds (train on N-1, validate on 1) | O(N * Fit_Time) | High variance across correlated folds | Small sample sizes (N < 100); low estimation bias |
| Time-Series Split | Chronological forward-expanding window | O(k * Fit_Time) | Moderate | Autocorrelated temporal or sequential data |

---

## 6. Gradient Descent Variants

| Variant | Batch Size | Update Frequency per Epoch | Trajectory Dynamics | Memory Footprint | Hardware Utilization |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Batch GD | N (all samples) | 1 update | Smooth, deterministic descent | High (O(N * d)) | Poor on massive datasets |
| Stochastic GD (SGD) | 1 sample | N updates | Highly erratic, noisy oscillation | Minimal (O(d)) | Poor SIMD / GPU tensor core utilization |
| Mini-Batch GD | B (32 to 512) | N / B updates | Balanced stochastic descent | Moderate (O(B * d)) | Optimal parallel vectorized GPU execution |

---

## 7. Python Scikit-Learn Fast API Snippets

```python
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import ElasticNet
from sklearn.model_selection import StratifiedKFold, cross_val_score

# Complete leak-free pipeline with stratified evaluation
pipe = Pipeline([
    ('scaler', StandardScaler()),
    ('model', ElasticNet(alpha=0.1, l1_ratio=0.5, random_state=42))
])

cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
scores = cross_val_score(pipe, X, y, cv=cv, scoring='neg_mean_squared_error')
```
