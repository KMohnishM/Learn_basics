# Feature Engineering Cheatsheet

---

## 1. Missing Value Imputation Methods

| Method | Best For | Assumptions / Notes | Distortion Risk |
| :--- | :--- | :--- | :--- |
| **Listwise Deletion** | MCAR missingness only (<3% data missing) | Preserves original distributions | Extreme loss of statistical power |
| **Mean / Median** | Quick baseline, low missingness | Fast; median is robust to outliers | Deflates variance, alters covariance |
| **KNN Imputation** | Moderate missingness, localized clusters | Distance metric holds in feature space | High computation $\mathcal{O}(n^2)$ at inference |
| **Iterative (MICE)** | MAR missingness with correlated features | Features can be modeled conditionally | Expensive; fits $k$ models iteratively |
| **Indicator Column** | MNAR (missingness is informative) | Combines with any imputation method | Increases feature count |

---

## 2. Categorical Encoding Strategies

| Method | When to Use | Scalability | Primary Risk / Drawback |
| :--- | :--- | :--- | :--- |
| **Ordinal Encoding** | True ranked categories (Low/Med/High) | High (single column) | False linear interval assumption |
| **One-Hot Encoding** | Nominal data with low cardinality ($<30$) | Low (creates $K$ columns) | Dimensional explosion, multicollinearity |
| **Target (Mean)** | High-cardinality nominals in tree models | High (single column) | Severe target leakage (needs OOF + smoothing) |
| **Frequency / Count** | High cardinality; frequency reflects target | High (single column) | Collides distinct classes with equal frequency |
| **Feature Hashing** | Streaming data, massive cardinality ($>10^5$) | High (fixed $B$ buckets) | Unresolvable hash collisions |

---

## 3. Numerical Scaling and Normalization

| Scaler | Mathematical Formula | Output Range | Outlier Sensitivity |
| :--- | :--- | :--- | :--- |
| **StandardScaler** | $z = (x - \mu) / \sigma$ | $(-\infty, \infty)$ | High (distorts mean and std) |
| **MinMaxScaler** | $z = (x - x_{\min}) / (x_{\max} - x_{\min})$ | $[0, 1]$ | Extreme (inliers collapse if max is outlier) |
| **RobustScaler** | $z = (x - \text{Median}) / \text{IQR}$ | $(-\infty, \infty)$ | Negligible (uses quartiles) |
| **MaxAbsScaler** | $z = x / |x_{\max}|$ | $[-1, 1]$ | High (preserves sparsity in zero-entries) |
| **L2 Normalizer** | $\mathbf{x}' = \mathbf{x} / \|\mathbf{x}\|_2$ | Unit norm | Row-wise operation, not column-wise |

---

## 4. Feature Selection Paradigms

| Class | Algorithm | When to Use | Computational Cost |
| :--- | :--- | :--- | :--- |
| **Filter** | VarianceThreshold | Drop zero/near-zero variance columns | $\mathcal{O}(p)$ (Instant) |
| **Filter** | Mutual Information / ANOVA | Initial rapid screening across large $p$ | $\mathcal{O}(p)$ (Fast) |
| **Wrapper** | RFE (Recursive Elimination) | Optimize subset for a specific model | $\mathcal{O}(p \cdot \text{train\_time})$ (High) |
| **Embedded** | Lasso (L1 Regularization) | Linear models with sparse feature subsets | $\mathcal{O}(\text{train\_time})$ (Moderate) |
| **Validation**| Permutation Importance | Unbiased post-hoc importance on validation | $\mathcal{O}(p \cdot \text{predict\_time})$ (Moderate) |

---

## 5. Imbalanced Data Resampling Strategies

| Technique | Category | Working Principle | Key Warning |
| :--- | :--- | :--- | :--- |
| **Class Weighting** | Cost-Sensitive | Modifies loss function weights | Does not change data coordinates |
| **SMOTE** | Oversampling | Linear interpolation between $k$-NN minority points | Interpolates across noise/outliers |
| **ADASYN** | Oversampling | Focuses synthesis on borderline minority points | Can oversample severe noise |
| **Tomek Links** | Undersampling | Strips ambiguous border pairs across classes | Drops limited majority samples |
| **SMOTEENN** | Combined | Oversamples minority, then edits dirty neighbors | Recommended for noisy boundary spaces |

---

## 6. Production Scikit-Learn Pipeline Template

```python
from sklearn.compose import ColumnTransformer
from sklearn.pipeline import Pipeline
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import RobustScaler, OneHotEncoder
from sklearn.ensemble import HistGradientBoostingClassifier

num_cols = ['age', 'tenure', 'balance']
cat_cols = ['geo', 'segment']

numeric_pipe = Pipeline([
    ('impute', SimpleImputer(strategy='median', add_indicator=True)),
    ('scale', RobustScaler())
])

categorical_pipe = Pipeline([
    ('impute', SimpleImputer(strategy='most_frequent')),
    ('encode', OneHotEncoder(drop='first', handle_unknown='ignore', sparse_output=False))
])

preprocessor = ColumnTransformer(transformers=[
    ('num', numeric_pipe, num_cols),
    ('cat', categorical_pipe, cat_cols)
])

pipeline = Pipeline([
    ('prep', preprocessor),
    ('clf', HistGradientBoostingClassifier(random_state=42))
])

# Fit ONLY on training split to prevent leakage
# pipeline.fit(X_train, y_train)
# y_pred = pipeline.predict(X_test)
```
