# Feature Engineering in Machine Learning

Feature engineering is the process of transforming raw data into representations that better expose the underlying problem structure to machine learning algorithms. While deep learning models can perform automated representation learning on unstructured data like images and text, tabular data still heavily relies on disciplined, domain-informed feature engineering. In practice, the quality and relevance of features dictate the performance ceiling of any statistical learning algorithm.

---

## Table of Contents
1. [The Foundational Role of Feature Engineering](#1-the-foundational-role-of-feature-engineering)
2. [Handling Missing Data](#2-handling-missing-data)
3. [Encoding Categorical Variables](#3-encoding-categorical-variables)
4. [Scaling and Normalization](#4-scaling-and-normalization)
5. [Feature Selection Techniques](#5-feature-selection-techniques)
6. [Handling Imbalanced Data](#6-handling-imbalanced-data)
7. [Outlier Detection and Treatment](#7-outlier-detection-and-treatment)
8. [Feature Creation and Transformation](#8-feature-creation-and-transformation)
9. [Scikit-Learn Pipelines and ColumnTransformers](#9-scikit-learn-pipelines-and-columntransformers)
10. [Feature Importance and Model Interpretability](#10-feature-importance-and-model-interpretability)
11. [The Curse and Blessing of Dimensionality](#11-the-curse-and-blessing-of-dimensionality)
12. [Complete Production-Grade Pipeline Example](#12-complete-production-grade-pipeline-example)

---

## 1. The Foundational Role of Feature Engineering

Machine learning algorithms are functional approximators that learn mappings from an input vector space to a target space:

$$f: \mathcal{X} \to \mathcal{Y}$$

The geometry and coordinates of $\mathcal{X}$ are defined entirely by the features you provide. If the input space does not linearly or non-linearly separate classes, or if the relationship between the features and the target is obscured by noisy, high-cardinality, or poorly scaled representations, no model family—regardless of complexity—can extract an optimal decision boundary.

### The Performance Ceiling Principle
- **Garbage In, Garbage Out (GIGO):** An algorithm optimizes strictly over the empirical distribution presented in the training matrix. Spurious correlations, unhandled missingness mechanisms, and target leakage become baked into model weights.
- **Domain Knowledge as an Asset:** Mathematical transformations must mirror the physics, business logic, or operational reality of the system generating the data. For instance, computing velocity from position and timestamp introduces domain physics directly into the hypothesis space.
- **Inductive Bias Alignment:** Different models embody distinct inductive biases. Linear models assume additive linear relationships; tree-based ensembles build axis-aligned hyperplanes; neural networks require smooth, continuous manifolds. Feature engineering aligns data representations with algorithm biases.

---

## 2. Handling Missing Data

Data can be missing for various physical, mechanical, or behavioral reasons. Understanding the mathematical mechanism behind missingness is crucial before selecting an imputation strategy.

### 2.1 Missingness Mechanisms
Let $Y$ represent observed variables and $M$ denote a binary indicator matrix where $M_{ij} = 1$ if feature $j$ of observation $i$ is missing, and $0$ otherwise.

1. **Missing Completely at Random (MCAR):**
   The probability of missingness is independent of both observed and unobserved data:
   $$P(M \mid Y_{\text{obs}}, Y_{\text{mis}}) = P(M)$$
   *Example:* A blood sample tube accidentally drops and breaks in the lab. Dropping is entirely unrelated to patient characteristics or test values. Deletion does not induce bias, though statistical power decreases.

2. **Missing at Random (MAR):**
   The probability of missingness depends on observed data, but not on the missing value itself:
   $$P(M \mid Y_{\text{obs}}, Y_{\text{mis}}) = P(M \mid Y_{\text{obs}})$$
   *Example:* Male patients are less likely to report depression scores in a survey, but conditional on gender, missingness is unrelated to the actual depression severity. Imputation conditional on observed covariates restores unbiased estimates.

3. **Missing Not at Random (MNAR):**
   The probability of missingness depends directly on the unobserved missing value:
   $$P(M \mid Y_{\text{obs}}, Y_{\text{mis}}) \neq P(M \mid Y_{\text{obs}})$$
   *Example:* Individuals with very high income refuse to disclose their earnings on tax or census surveys. Standard imputation will underestimate the true mean and variance.

### 2.2 Imputation Strategies
- **Listwise Deletion (Complete-Case Analysis):** Removes any row containing missing entries. Valid only under MCAR; induces severe selection bias under MAR or MNAR.
- **Mean / Median / Mode Imputation:** Replaces missing entries with univariate summary statistics. While computationally trivial, it severely deflates feature variance, distorts covariance with other variables, and creates artificial spikes at the mean in distributions.
- **Missing Indicator Column:** Adds an auxiliary binary indicator $I_m \in \{0, 1\}$ marking whether an entry was imputed. This allows models to learn whether the act of non-reporting carries predictive signal (critical for MNAR).
- **K-Nearest Neighbors (KNN) Imputation:** Imputes missing values by computing a distance metric (e.g., Euclidean or Gower) over observed coordinates and calculating the weighted average of the $k$ nearest samples.
- **Iterative Imputer (MICE - Multivariate Imputation by Chained Equations):** Models each feature with missing values as a function of all other features in a round-robin sequence:
  $$X_j^{(t)} \sim f(X_{-j}^{(t-1)})$$
  Iterates until convergence, preserving covariance structures and conditional distributions.

### 2.3 Code: KNN and Iterative Imputation in Python
```python
import numpy as np
import pandas as pd
from sklearn.experimental import enable_iterative_imputer
from sklearn.impute import IterativeImputer, KNNImputer, SimpleImputer

# Construct synthetic dataset with MCAR and MAR missingness
np.random.seed(42)
n_samples = 100
age = np.random.normal(loc=40, scale=12, size=n_samples)
income = age * 1200 + np.random.normal(loc=5000, scale=8000, size=n_samples)
credit_score = 700 + (income / 1000) * 2 - age * 0.5 + np.random.normal(0, 15, size=n_samples)

data = pd.DataFrame({'age': age, 'income': income, 'credit_score': credit_score})

# Inject missing values
mask_age = np.random.binomial(1, 0.1, size=n_samples).astype(bool)
mask_income = np.random.binomial(1, 0.15, size=n_samples).astype(bool)
data.loc[mask_age, 'age'] = np.nan
data.loc[mask_income, 'income'] = np.nan

# 1. Simple Imputation with Indicator
simple_imputer = SimpleImputer(strategy='median', add_indicator=True)
data_simple = simple_imputer.fit_transform(data)
print("Simple Imputation Shape (with indicators):", data_simple.shape)

# 2. KNN Imputer
knn_imputer = KNNImputer(n_neighbors=5, weights='distance')
data_knn = knn_imputer.fit_transform(data)

# 3. Iterative Imputer (MICE)
iter_imputer = IterativeImputer(max_iter=15, random_state=42)
data_mice = iter_imputer.fit_transform(data)

print("Original Mean Income (observed):", np.nanmean(data['income']))
print("KNN Imputed Mean Income:", np.mean(data_knn[:, 1]))
print("MICE Imputed Mean Income:", np.mean(data_mice[:, 1]))
```

---

## 3. Encoding Categorical Variables

Statistical models compute dot products and Euclidean distances across numerical tensors. Categorical data (strings, tokens, identifiers) must be mapped into numerical vectors while avoiding unintended arithmetic hierarchies.

### 3.1 Encoding Methodologies
1. **Ordinal Encoding:** Maps ordered categories into integers $\{0, 1, \dots, K-1\}$. Preserves inherent mathematical ordering (e.g., Low < Medium < High). Tree models can partition this effectively; linear or distance-based models will falsely assume uniform numerical intervals between categories.
2. **One-Hot Encoding (OHE):** Creates $K$ binary indicator columns. To avoid the dummy variable trap (perfect multicollinearity) in linear models, drop one category using `drop='first'`, producing $K-1$ columns. Causes dimensionality explosion when categorical cardinality $|C| > 50$.
3. **Frequency / Count Encoding:** Replaces category labels with their normalized frequency or raw count in the training split. Captures category prevalence without increasing matrix dimensionality.
4. **Target (Mean) Encoding:** Replaces each categorical level with the expected value of the target variable conditional on that category:
   $$\hat{S}_c = \frac{n_c \cdot \bar{y}_c + m \cdot \bar{y}_{\text{global}}}{n_c + m}$$
   where $n_c$ is category sample count, $\bar{y}_c$ is local category target mean, and $m$ is a smoothing weight. High predictive power, but vulnerable to severe target leakage and overfitting on rare levels if computed naively. Out-of-fold (OOF) computation is strictly required.
5. **Feature Hashing (The Hashing Trick):** Uses a hash function (e.g., MurmurHash3) to map arbitrary strings directly into a fixed-size vector space of dimension $B$:
   $$h: \text{String} \to \{0, 1, \dots, B-1\}$$
   Enables bounded memory usage in streaming contexts, though hash collisions can merge unrelated categories.
6. **CatBoost Ordered Target Encoding:** Computes target statistics sequentially over random permutations of the dataset, ensuring the target encoding for row $i$ uses only rows $1, \dots, i-1$.

### 3.2 Code: One-Hot and Out-of-Fold Target Encoding
```python
import numpy as np
import pandas as pd
from sklearn.model_selection import KFold
from sklearn.preprocessing import OneHotEncoder

# Synthetic categorical dataset with high cardinality and target
np.random.seed(42)
n_rows = 200
cities = ['New York', 'London', 'Paris', 'Tokyo', 'Berlin', 'Sydney']
city_col = np.random.choice(cities, size=n_rows, p=[0.3, 0.25, 0.2, 0.1, 0.1, 0.05])
# City affects target directly
city_effects = {'New York': 120, 'London': 110, 'Paris': 95, 'Tokyo': 105, 'Berlin': 90, 'Sydney': 100}
target = np.array([city_effects[c] + np.random.normal(0, 10) for c in city_col])

df = pd.DataFrame({'city': city_col, 'target': target})

# --- Standard One-Hot Encoding ---
ohe = OneHotEncoder(drop='first', sparse_output=False)
ohe_encoded = ohe.fit_transform(df[['city']])
print("One-Hot Encoded Shape:", ohe_encoded.shape)

# --- Out-of-Fold Target Encoding (Prevents Leakage) ---
kf = KFold(n_splits=5, shuffle=True, random_state=42)
df['target_encoded_oof'] = np.nan
smoothing_weight = 10
global_mean = df['target'].mean()

for train_idx, val_idx in kf.split(df):
    train_fold = df.iloc[train_idx]
    val_fold = df.iloc[val_idx]
    
    # Calculate smoothed target stats on train fold only
    stats = train_fold.groupby('city')['target'].agg(['count', 'mean'])
    smoothed = (stats['count'] * stats['mean'] + smoothing_weight * global_mean) / (stats['count'] + smoothing_weight)
    
    # Map onto validation fold
    df.iloc[val_idx, df.columns.get_loc('target_encoded_oof')] = val_fold['city'].map(smoothed).fillna(global_mean)

print(df.head(10))
```

---

## 4. Scaling and Normalization

Numerical variables often span disparate units and magnitudes (e.g., Age in $[18, 90]$ vs. Annual Income in $[20000, 500000]$). Distance-based algorithms (KNN, SVM, K-Means) and gradient descent optimizers require features to live on comparable scales.

### 4.1 Scaling Mathematics
1. **StandardScaler (Z-Score Standardization):**
   $$z = \frac{x - \mu}{\sigma}$$
   Transforms the feature to have mean $\mu = 0$ and standard deviation $\sigma = 1$. It assumes an approximately Gaussian distribution and does not bound values to a finite interval. It is sensitive to extreme outliers because $\mu$ and $\sigma$ depend on all observations.

2. **MinMaxScaler (Range Scaling):**
   $$x_{\text{scaled}} = \frac{x - x_{\min}}{x_{\max} - x_{\min}} \cdot (\text{max\_range} - \text{min\_range}) + \text{min\_range}$$
   Maps observations strictly into $[0, 1]$ (or a specified interval). It compresses standard variance heavily if extreme outliers dominate $x_{\min}$ or $x_{\max}$.

3. **RobustScaler (Quantile-Based Scaling):**
   $$x_{\text{robust}} = \frac{x - Q_2(x)}{Q_3(x) - Q_1(x)} = \frac{x - \text{Median}}{\text{IQR}}$$
   Subtracts the median and divides by the Interquartile Range (IQR). Because median and quartiles ignore values at the extreme tails, this scaler is resilient to massive outlier contamination.

4. **MaxAbsScaler:**
   $$x_{\text{maxabs}} = \frac{x}{|x_{\max}|}$$
   Scales entries to $[-1, 1]$ by dividing by the maximum absolute value. Crucially, it does not center the data ($\mu$ is not shifted), preserving zero-entry sparsity in large sparse matrices (e.g., text document-term matrices).

5. **L1 and L2 Sample Normalization (Row Normalization):**
   Unlike column scalers that transform across observations, row normalizers scale across feature values for a single sample vector $\mathbf{x} = [x_1, \dots, x_p]$:
   - **L1 Normalization:** $\|\mathbf{x}\|_1 = \sum_{j=1}^p |x_j| \implies \mathbf{x}' = \frac{\mathbf{x}}{\|\mathbf{x}\|_1}$
   - **L2 Normalization:** $\|\mathbf{x}\|_2 = \sqrt{\sum_{j=1}^p x_j^2} \implies \mathbf{x}' = \frac{\mathbf{x}}{\|\mathbf{x}\|_2}$
   Used extensively in text modeling and cosine distance calculations.

### 4.2 Algorithm Sensitivity to Scaling
- **Requires Scaling:** Gradient descent algorithms (Neural Networks, Logistic Regression with regularization), Support Vector Machines (margin maximization relies on Euclidean distance), K-Nearest Neighbors, Principal Component Analysis (eigenvectors maximize variance along coordinate axes).
- **Invariant to Monotonic Scaling:** Tree-based models (Decision Trees, Random Forests, Gradient Boosted Trees like XGBoost, LightGBM, CatBoost). Splits evaluate rank orders: $x_j \le \theta$. Monotonic transformations do not alter split entropy or Gini gain.

---

## 5. Feature Selection Techniques

Feature selection reduces model complexity, prevents overfitting, accelerates training, and improves model interpretability by eliminating redundant, irrelevant, or noisy dimensions.

### 5.1 The Three Classical Paradigms

```
Feature Selection Paradigms:
├── Filter Methods (Statistical properties of X and y, model-agnostic, fast)
│   ├── Pearson / Spearman Correlation (|r| > 0.85 indicates collinearity)
│   ├── Mutual Information (Non-linear dependency detection)
│   ├── Chi-Squared Test (Categorical features vs categorical target)
│   ├── ANOVA F-Test (Continuous features vs categorical target)
│   └── Variance Threshold (Removes near-constant features)
│
├── Wrapper Methods (Search algorithms using model performance as feedback, high computation)
│   ├── Recursive Feature Elimination (RFE)
│   ├── Sequential Forward Selection (SFS)
│   └── Sequential Backward Elimination (SBE)
│
└── Embedded Methods (Selection built directly into model optimization)
    ├── L1 Regularization (Lasso: enforces sparsity by driving weights to zero)
    ├── Tree Impurity-Based Importance (MDI: Gini/Variance reduction)
    └── Permutation Importance (Permutes feature values, measures validation metric degradation)
```

### 5.2 Pitfalls of Impurity-Based Importance
Tree-based Mean Decrease in Impurity (MDI) calculates how much each feature split decreases impurity across all trees. However, MDI possesses two documented flaws:
1. It is computed on in-sample training data, making it prone to reporting high importance for noisy, overfitted features.
2. It exhibits systematic statistical bias toward high-cardinality features and continuous variables because they offer more potential split points.
*Remedy:* Use **Permutation Importance** evaluated on a held-out validation set.

### 5.3 Code: Filter, Wrapper, and Embedded Feature Selection
```python
import numpy as np
import pandas as pd
from sklearn.datasets import make_classification
from sklearn.feature_selection import (
    RFE,
    SelectFromModel,
    SelectKBest,
    VarianceThreshold,
    f_classif,
    mutual_info_classif,
)
from sklearn.linear_model import LogisticRegression
from sklearn.ensemble import RandomForestClassifier

# Generate classification dataset with 20 features (5 informative, 5 redundant, 10 noise)
X, y = make_classification(
    n_samples=500,
    n_features=20,
    n_informative=5,
    n_redundant=5,
    n_repeated=0,
    random_state=42
)

# 1. Filter Method: Variance Threshold (remove constant/quasi-constant)
vt = VarianceThreshold(threshold=0.01)
X_vt = vt.fit_transform(X)

# 2. Filter Method: Mutual Information & ANOVA F-Test
selector_mi = SelectKBest(score_func=mutual_info_classif, k=8)
X_mi = selector_mi.fit_transform(X_vt, y)

selector_f = SelectKBest(score_func=f_classif, k=8)
X_f = selector_f.fit_transform(X_vt, y)
print("Filter Selected Indices (MI):", selector_mi.get_support(indices=True))

# 3. Wrapper Method: Recursive Feature Elimination (RFE)
estimator = LogisticRegression(penalty='l2', solver='lbfgs', max_iter=500, random_state=42)
rfe = RFE(estimator=estimator, n_features_to_select=5, step=1)
rfe.fit(X_vt, y)
print("RFE Selected Mask:", rfe.support_)
print("RFE Feature Rankings:", rfe.ranking_)

# 4. Embedded Method: Lasso (L1) Regularization via SelectFromModel
lasso_model = LogisticRegression(penalty='l1', solver='liblinear', C=0.2, random_state=42)
embedded_selector = SelectFromModel(estimator=lasso_model, prefit=False)
X_embedded = embedded_selector.fit_transform(X_vt, y)
print("L1 Embedded Selected Features Count:", X_embedded.shape[1])
```

---

## 6. Handling Imbalanced Data

Class imbalance occurs when one class (the majority) substantially outnumbers another (the minority), common in fraud detection, rare disease diagnosis, and anomaly detection. Under unweighted cross-entropy or zero-one loss, models default to predicting the majority class to achieve deceptively high accuracy.

### 6.1 Resampling Algorithms
1. **Class Weighting:** Rather than altering the data distribution, modify the loss function:
   $$\mathcal{L}(y, \hat{y}) = - \sum_{i} w_{y_i} [y_i \log \hat{y}_i + (1 - y_i) \log (1 - \hat{y}_i)]$$
   In scikit-learn, setting `class_weight='balanced'` assigns weights inversely proportional to class frequencies:
   $$w_c = \frac{N}{K \cdot n_c}$$
2. **SMOTE (Synthetic Minority Over-sampling Technique):**
   Instead of duplicating minority instances, SMOTE creates synthetic points along the line segment connecting a minority sample $\mathbf{x}_i$ to one of its $k$-nearest minority neighbors $\mathbf{x}_{zi}$:
   $$\mathbf{x}_{\text{new}} = \mathbf{x}_i + \lambda (\mathbf{x}_{zi} - \mathbf{x}_i), \quad \lambda \sim U(0, 1)$$
3. **ADASYN (Adaptive Synthetic):**
   Extends SMOTE by focusing synthesis on minority samples that are harder to learn, based on the proportion of majority class neighbors surrounding them.
4. **Undersampling Techniques:**
   - **Random Under-Sampling:** Drops majority samples at random. Discards potentially critical distribution information.
   - **Tomek Links:** Identifies pairs of instances $(\mathbf{x}_i, \mathbf{x}_j)$ from different classes that are each other's nearest neighbor. Dropping the majority sample clears ambiguous class borders.
   - **Edited Nearest Neighbors (ENN):** Removes samples whose class disagrees with the majority of their $k$-nearest neighbors.
5. **Combined Methods (SMOTEENN / SMOTETomek):**
   Applies SMOTE oversampling first to bolster the minority class, followed by ENN or Tomek links to strip out noisy synthetic boundary points.

### 6.2 The Golden Rule of Resampling
**Never resample the test or validation datasets.** Resampling changes the empirical class prior $P(y)$. Evaluating a model on artificially balanced test data produces invalid performance metrics, inflated precision/recall statistics, and uncalibrated probabilities. Resampling must occur solely within training cross-validation folds.

### 6.3 Code: Resampling with Imbalanced-Learn
```python
import numpy as np
from collections import Counter
from sklearn.datasets import make_classification
from sklearn.model_selection import train_test_split
from imblearn.over_sampling import SMOTE, ADASYN
from imblearn.combine import SMOTEENN
from imblearn.under_sampling import TomekLinks

# Generate severe 95:5 imbalanced dataset
X, y = make_classification(
    n_samples=1000,
    n_features=10,
    n_informative=6,
    weights=[0.95, 0.05],
    random_state=42
)
print("Original Class Distribution:", Counter(y))

# Partition FIRST to avoid data contamination
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42, stratify=y)
print("Training Set Prior Distribution:", Counter(y_train))

# 1. SMOTE Oversampling
smote = SMOTE(sampling_strategy='auto', k_neighbors=5, random_state=42)
X_train_smote, y_train_smote = smote.fit_resample(X_train, y_train)
print("SMOTE Resampled Distribution:", Counter(y_train_smote))

# 2. ADASYN Adaptive Oversampling
adasyn = ADASYN(sampling_strategy='auto', n_neighbors=5, random_state=42)
X_train_ada, y_train_ada = adasyn.fit_resample(X_train, y_train)
print("ADASYN Resampled Distribution:", Counter(y_train_ada))

# 3. SMOTE + Edited Nearest Neighbors (SMOTEENN)
smote_enn = SMOTEENN(random_state=42)
X_train_senn, y_train_senn = smote_enn.fit_resample(X_train, y_train)
print("SMOTEENN Resampled Distribution:", Counter(y_train_senn))
```

---

## 7. Outlier Detection and Treatment

Outliers are data points that deviate markedly from the overall distribution. They can arise from measurement errors, sensor malfunctions, transcription typos, or genuine extreme physical processes (e.g., flash crashes in finance).

### 7.1 Detection Methodologies
1. **Parametric Z-Score Method:**
   $$z = \frac{x - \mu}{\sigma}, \quad \text{Flag if } |z| > 3$$
   Valid only when data is Gaussian. In the presence of extreme outliers, both $\mu$ and $\sigma$ distort, reducing detection sensitivity (masking effect).
2. **Interquartile Range (IQR) Method (Tukey's Fences):**
   $$\text{Lower Bound} = Q_1 - 1.5 \cdot \text{IQR}, \quad \text{Upper Bound} = Q_3 + 1.5 \cdot \text{IQR}$$
   Non-parametric and robust against skewed distributions.
3. **Isolation Forest:**
   An ensemble method that isolates anomalies rather than profiling normal points. It constructs random trees by randomly selecting a feature and a random split value. Outliers require fewer recursive splits to isolate, resulting in noticeably shorter tree path lengths $h(x)$:
   $$s(x, n) = 2^{-\frac{\mathbb{E}(h(x))}{c(n)}}$$
   An anomaly score $s \in [0, 1]$ close to 1 indicates an anomaly.
4. **Local Outlier Factor (LOF):**
   Computes the local reachability density of an object relative to its $k$-nearest neighbors. Samples with lower density than their neighbors are tagged as local outliers.

### 7.2 Treatment Strategies
- **Trimming / Deletion:** Dropping outlier rows. Risk: loss of valid extreme events.
- **Winsorization (Capping):** Constraining values to specified percentiles (e.g., 1st and 99th percentiles). Preserves row count while preventing extreme gradients.
- **Non-Linear Transformations:** Applying $\log(x + 1)$, Box-Cox, or Yeo-Johnson transformations to compress heavy right tails and stabilize variance.

### 7.3 Code: Outlier Detection and Winsorization
```python
import numpy as np
import pandas as pd
from scipy.stats import mstats
from sklearn.ensemble import IsolationForest
from sklearn.neighbors import LocalOutlierFactor

np.random.seed(42)
# Log-normal distribution with injected anomalies
values = np.random.lognormal(mean=2.0, sigma=0.8, size=300)
values = np.append(values, [450.0, 520.0, -50.0])  # Extreme outliers

df_out = pd.DataFrame({'metric': values})

# 1. IQR Tukey Detection
Q1 = df_out['metric'].quantile(0.25)
Q3 = df_out['metric'].quantile(0.75)
IQR = Q3 - Q1
lower_bound = Q1 - 1.5 * IQR
upper_bound = Q3 + 1.5 * IQR
iqr_outliers = df_out[(df_out['metric'] < lower_bound) | (df_out['metric'] > upper_bound)]
print(f"IQR Detected Outliers Count: {len(iqr_outliers)}")

# 2. Isolation Forest Detection
iso = IsolationForest(contamination=0.02, random_state=42)
df_out['iso_anomaly'] = iso.fit_predict(df_out[['metric']])
print(f"Isolation Forest Anomalies Count: {(df_out['iso_anomaly'] == -1).sum()}")

# 3. Treatment: Winsorization (capping at 2nd and 98th percentiles)
df_out['winsorized'] = mstats.winsorize(df_out['metric'], limits=[0.02, 0.02])
print(f"Original Max: {df_out['metric'].max():.2f} -> Winsorized Max: {df_out['winsorized'].max():.2f}")
```

---

## 8. Feature Creation and Transformation

Constructing new features from raw signals allows linear and tree models to capture non-linear mechanics and physical relationships without exponentially scaling model depth.

### 8.1 Methodologies
1. **Polynomial and Interaction Terms:**
   $$[x_1, x_2] \to [1, x_1, x_2, x_1^2, x_1 x_2, x_2^2]$$
   Exposes interaction dynamics directly to linear models. For $p$ features and degree $d$, parameter space scales as $\mathcal{O}(p^d)$.
2. **Temporal and Cyclical Engineering:**
   Extract calendar features: day of week, hour, month, holiday flags.
   *Crucial mathematical insight:* Cyclical time features (e.g., Hour 23 and Hour 0) are contiguous. Encoding them as integers breaks continuity. Instead, project onto the unit circle using sine and cosine components:
   $$x_{\sin} = \sin\left(\frac{2\pi \cdot t}{T}\right), \quad x_{\cos} = \cos\left(\frac{2\pi \cdot t}{T}\right)$$
3. **Text Feature Representations:**
   - **TF-IDF (Term Frequency - Inverse Document Frequency):**
     $$\text{TF-IDF}(t, d, D) = \text{TF}(t, d) \times \log\left(\frac{1 + |D|}{1 + |\{d \in D : t \in d\}|}\right) + 1$$
     Quantifies the informational uniqueness of token $t$ in document $d$ relative to corpus $D$.
   - **Dense Embeddings:** Static word vectors (Word2Vec, GloVe, FastText) or contextual transformer embeddings (Sentence-BERT) mapping variable-length text to dense vectors $\mathbb{R}^d$ preserving semantic geometry.

### 8.2 Code: Cyclical Time, Polynomials, and TF-IDF
```python
import numpy as np
import pandas as pd
from sklearn.preprocessing import PolynomialFeatures
from sklearn.feature_extraction.text import TfidfVectorizer

# --- Cyclical Time Encoding ---
hours = np.array([22, 23, 0, 1, 2, 12])
df_time = pd.DataFrame({'hour': hours})
df_time['sin_hour'] = np.sin(2 * np.pi * df_time['hour'] / 24.0)
df_time['cos_hour'] = np.cos(2 * np.pi * df_time['hour'] / 24.0)
print("Cyclical Hour Representation:\n", df_time[['hour', 'sin_hour', 'cos_hour']])

# --- Polynomial Features ---
X_poly_raw = np.array([[2, 3], [4, 5]])
poly = PolynomialFeatures(degree=2, include_bias=False)
X_poly = poly.fit_transform(X_poly_raw)
print("Polynomial Feature Names:", poly.get_feature_names_out(['x1', 'x2']))

# --- TF-IDF Text Vectorization ---
documents = [
    "Machine learning algorithms optimize predictive loss functions.",
    "Deep neural networks require substantial feature transformations or representations.",
    "Feature engineering extracts maximum information from raw tabular data."
]
tfidf = TfidfVectorizer(ngram_range=(1, 2), stop_words='english', max_features=10)
X_tfidf = tfidf.fit_transform(documents)
print("TF-IDF Vocabulary:\n", tfidf.get_feature_names_out())
```

---

## 9. Scikit-Learn Pipelines and ColumnTransformers

### 9.1 The Critical Risk of Data Leakage
Data leakage occurs when information from outside the training dataset is used to build the model.
- **Common Mistake:** Running `StandardScaler().fit_transform(X)` or `SimpleImputer().fit(X)` across the entire dataset prior to calling `train_test_split()`.
- **Consequence:** The validation metrics become optimistic because $\mu_{\text{test}}$ and $\sigma_{\text{test}}$ were encoded into the scaling parameters. In production on novel data, the model degrades significantly.
- **Solution:** Scikit-Learn `Pipeline` and `ColumnTransformer` strictly isolate the estimation phase (`.fit()`) to training folds, applying the fitted transformation (`.transform()`) to validation and test sets.

### 9.2 Architecture of ColumnTransformer
A `ColumnTransformer` applies targeted preprocessing pipelines selectively to distinct column types (e.g., imputation and scaling to numerical columns, one-hot encoding to categorical columns) and concatenates the resulting tensor blocks horizontally.

```
Incoming Data Matrix
│
├── Numerical Columns ─── [SimpleImputer] ─── [RobustScaler] ──┐
│                                                              ├── Concatenate ──> Model
└── Categorical Columns ─ [SimpleImputer] ─── [OneHotEncoder] ─┘
```

---

## 10. Feature Importance and Model Interpretability

Black-box models require rigorous interpretability tooling to validate fairness, detect spurious features, and comply with audit requirements.

### 10.1 Permutation Feature Importance
Permutation feature importance evaluates the drop in model score after randomly shuffling the values of a single feature on a validation set:
$$\Delta \text{Metric}_j = \text{Score}(f, X_{\text{val}}, y_{\text{val}}) - \text{Score}(f, X_{\text{val}}^{\text{permuted } j}, y_{\text{val}})$$
- **Advantage:** Unbiased, model-agnostic, computed on out-of-sample data.
- **Pitfall:** If two features are highly collinear ($r > 0.9$), permuting one produces unrealistic feature combinations (e.g., Height = 6'5", Weight = 80 lbs), which can distort the importance score.

### 10.2 SHAP (SHapley Additive exPlanations)
Rooted in cooperative game theory, SHAP allocates credit for a model's prediction among input features:
$$\phi_i = \sum_{S \subseteq F \setminus \{i\}} \frac{|S|! (|F| - |S| - 1)!}{|F|!} \left[ f_x(S \cup \{i\}) - f_x(S) \right]$$
SHAP values possess four foundational mathematical properties:
1. **Efficiency:** $\sum_{i=1}^M \phi_i = f(x) - \mathbb{E}[f(x)]$. The sum of feature contributions equals the difference between model output and expected baseline.
2. **Symmetry:** If feature $i$ and feature $j$ contribute identically across all coalitions, $\phi_i = \phi_j$.
3. **Dummy (Null Player):** If feature $i$ provides zero marginal contribution across all subsets, $\phi_i = 0$.
4. **Additivity:** For ensemble models $f = f_1 + f_2$, $\phi_i(f) = \phi_i(f_1) + \phi_i(f_2)$.

### 10.3 Partial Dependence Plots (PDP) and ICE Plots
- **PDP (Partial Dependence Plot):** Shows the marginal effect of one or two features on the predicted target outcome, averaging out the effects of all other features:
  $$\hat{f}_{x_S}(x_S) = \frac{1}{n} \sum_{i=1}^n f(x_S, x_{C}^{(i)})$$
- **ICE (Individual Conditional Expectation):** Plots a distinct line per individual instance showing how that specific instance's prediction changes as feature $x_S$ varies. Unmasks heterogeneous effects hidden by PDP averages.

---

## 11. The Curse and Blessing of Dimensionality

### 11.1 The Geometric Curse
As dimensionality $D$ increases:
1. **Exponential Volume Expansion:** The volume of the hypercube $[0, 1]^D$ grows as $1^D = 1$, but the volume of an inscribed hypersphere of radius $0.5$ approaches zero:
   $$\lim_{D \to \infty} V_{\text{hypersphere}}(D) = 0$$
   Almost all the volume of high-dimensional space resides in the outer corners and surface crust.
2. **Distance Metric Collapse:** The distance between any sample and its nearest neighbor approaches the distance to its farthest neighbor:
   $$\lim_{D \to \infty} \frac{\text{dist}_{\max} - \text{dist}_{\min}}{\text{dist}_{\min}} = 0$$
   Euclidean distance loses its discriminative capacity. KNN, K-Means, and radial basis functions degrade into uniform noise without dimensional pruning.

### 11.2 The Blessing
High-dimensional spaces can make previously intertwined, non-separable classes linearly separable (the core theoretical principle behind Support Vector Machine kernel projections into Hilbert spaces, via Cover's Theorem).

---

## 12. Complete Production-Grade Pipeline Example

The following self-contained script builds an end-to-end scikit-learn workflow featuring custom transformers, `ColumnTransformer`, `Pipeline`, stratified cross-validation, and SHAP interpretability.

```python
import numpy as np
import pandas as pd
import shap
from sklearn.compose import ColumnTransformer
from sklearn.ensemble import RandomForestClassifier
from sklearn.impute import SimpleImputer
from sklearn.inspection import permutation_importance
from sklearn.metrics import classification_report, roc_auc_score
from sklearn.model_selection import train_test_split
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import OneHotEncoder, RobustScaler

# 1. Synthesize realistic heterogeneous customer dataset
np.random.seed(42)
n = 1000

ages = np.random.randint(18, 75, size=n).astype(float)
incomes = np.random.exponential(scale=50000, size=n) + 15000
credit_scores = np.random.normal(loc=650, scale=80, size=n)
contract_types = np.random.choice(['Month-to-Month', 'One-Year', 'Two-Year'], size=n, p=[0.5, 0.3, 0.2])
support_tickets = np.random.poisson(lam=1.5, size=n)

# Inject missing values
ages[np.random.choice(n, size=50, replace=False)] = np.nan
incomes[np.random.choice(n, size=80, replace=False)] = np.nan

# Construct target: Churn (1 = Yes, 0 = No)
logits = (
    -0.03 * np.nan_to_num(ages, nan=40)
    + 0.000015 * np.nan_to_num(incomes, nan=50000)
    - 0.008 * credit_scores
    + 0.8 * (contract_types == 'Month-to-Month')
    + 0.4 * support_tickets
    - 1.5
)
probabilities = 1.0 / (1.0 + np.exp(-logits))
churn = (np.random.uniform(0, 1, size=n) < probabilities).astype(int)

df = pd.DataFrame({
    'age': ages,
    'income': incomes,
    'credit_score': credit_scores,
    'contract': contract_types,
    'support_tickets': support_tickets,
    'churn': churn
})

# 2. Train/Test Split BEFORE any preprocessing
X = df.drop(columns=['churn'])
y = df['churn']
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.25, random_state=42, stratify=y
)

# 3. Define ColumnTransformer pipelines
numeric_features = ['age', 'income', 'credit_score', 'support_tickets']
categorical_features = ['contract']

numeric_transformer = Pipeline(steps=[
    ('imputer', SimpleImputer(strategy='median', add_indicator=True)),
    ('scaler', RobustScaler())
])

categorical_transformer = Pipeline(steps=[
    ('imputer', SimpleImputer(strategy='most_frequent')),
    ('onehot', OneHotEncoder(drop='first', sparse_output=False, handle_unknown='ignore'))
])

preprocessor = ColumnTransformer(
    transformers=[
        ('num', numeric_transformer, numeric_features),
        ('cat', categorical_transformer, categorical_features)
    ]
)

# 4. Assemble Full Production Pipeline
full_pipeline = Pipeline(steps=[
    ('preprocessor', preprocessor),
    ('classifier', RandomForestClassifier(n_estimators=100, max_depth=6, random_state=42))
])

# 5. Fit pipeline strictly on training data
full_pipeline.fit(X_train, y_train)

# 6. Evaluate on Test Set
y_pred = full_pipeline.predict(X_test)
y_prob = full_pipeline.predict_proba(X_test)[:, 1]

print("Test Set Classification Report:")
print(classification_report(y_test, y_pred))
print(f"Test ROC-AUC Score: {roc_auc_score(y_test, y_prob):.4f}")

# 7. Model-Agnostic Permutation Importance
perm_importance = permutation_importance(
    full_pipeline, X_test, y_test, n_repeats=10, random_state=42, scoring='roc_auc'
)
for idx in perm_importance.importances_mean.argsort()[::-1]:
    print(f"Feature: {X_test.columns[idx]:<18} Importance: {perm_importance.importances_mean[idx]:.4f} +/- {perm_importance.importances_std[idx]:.4f}")

# 8. SHAP Explanation via TreeExplainer
# Transform test data through preprocessor
X_test_transformed = full_pipeline.named_steps['preprocessor'].transform(X_test)
cat_names = full_pipeline.named_steps['preprocessor'].named_transformers_['cat'].named_steps['onehot'].get_feature_names_out(categorical_features)
# Get imputer indicator feature names if created
num_imputer = full_pipeline.named_steps['preprocessor'].named_transformers_['num'].named_steps['imputer']
num_feature_names = list(numeric_features)
if hasattr(num_imputer, 'indicator_') and num_imputer.indicator_ is not None:
    for col_idx in num_imputer.indicator_.features_:
        num_feature_names.append(f"{numeric_features[col_idx]}_missing")

transformed_feature_names = list(num_feature_names) + list(cat_names)

rf_model = full_pipeline.named_steps['classifier']
explainer = shap.TreeExplainer(rf_model)
shap_values = explainer.shap_values(X_test_transformed)

# Class 1 (Churn) SHAP summary
print("Transformed Feature Names for SHAP:", transformed_feature_names)
print("SHAP Values matrix shape:", np.array(shap_values).shape)
```
