# Frequently Asked Questions: Feature Engineering

---

### Question 1: What is the difference between MCAR, MAR, and MNAR missing data? Why does it matter?

**Answer:**
Understanding missing data mechanisms is foundational because applying the wrong imputation or deletion strategy introduces severe statistical bias into machine learning models. Donald Rubin established three distinct missing data regimes:

1. **Missing Completely at Random (MCAR):** Missingness is completely independent of both observed covariates and the unobserved missing values:
   $$P(M \mid Y_{\text{obs}}, Y_{\text{mis}}) = P(M)$$
   For instance, a lab technician randomly drops a test tube. Complete-case analysis (listwise deletion) remains unbiased under MCAR, though it sacrifices sample size and statistical power.
2. **Missing at Random (MAR):** Missingness depends systematically on observed data, but conditional on those observed variables, it does not depend on the unobserved missing values:
   $$P(M \mid Y_{\text{obs}}, Y_{\text{mis}}) = P(M \mid Y_{\text{obs}})$$
   For instance, men may report lower rates of survey responses regarding depression scores, but within the male subgroup, missingness is unrelated to the actual level of depression. Imputing values conditional on observed covariates (e.g., using MICE or KNN) yields asymptotically unbiased parameters.
3. **Missing Not at Random (MNAR):** Missingness depends directly on the unobserved value itself:
   $$P(M \mid Y_{\text{obs}}, Y_{\text{mis}}) \neq P(M \mid Y_{\text{obs}})$$
   For example, individuals with very high annual incomes routinely decline to disclose their earnings. Simple or conditional imputation will underestimate the true mean and variance. Handling MNAR requires explicit pattern mixture models or adding missing indicator columns.

```python
import numpy as np
import pandas as pd
from sklearn.impute import SimpleImputer

# Adding a missing indicator preserves MNAR predictive signal
data = pd.DataFrame({'income': [25000, np.nan, 45000, np.nan, 120000, 30000]})
imputer = SimpleImputer(strategy='median', add_indicator=True)
imputed_array = imputer.fit_transform(data)
# Column 0 is imputed income; Column 1 is binary indicator (1 if was missing)
print("Imputed with indicator:\n", imputed_array)
```

---

### Question 2: What is target encoding and what is the risk of data leakage?

**Answer:**
Target encoding (mean encoding) replaces each level of a categorical variable with the expected value of the target variable for that level. For binary classification with target $y \in \{0, 1\}$, target encoding computes the empirical posterior probability $P(y=1 \mid x = c)$.

The catastrophic risk is **target leakage**: if target statistics are computed using the entire dataset (or using the validation split), the encoded feature directly leaks ground truth labels into the input feature space. On extreme or rare categories (e.g., a zip code containing only one observation where $y=1$), naive target encoding assigns an exact target value of $1.0$, creating an artificial feature that overfits the training split while failing completely on unseen test samples.

To prevent leakage:
1. **Out-of-Fold (OOF) Target Encoding:** Split the training data into $K$ folds. For samples in fold $k$, calculate the target means using only samples in folds $j \neq k$.
2. **Smoothing (Empirical Bayes Shrinkage):** Blend local category means with the global target mean weighted by category sample size:
   $$\hat{S}_c = \frac{n_c \cdot \bar{y}_c + m \cdot \bar{y}_{\text{global}}}{n_c + m}$$
   where $m$ is the smoothing regularization parameter.

```python
import numpy as np
import pandas as pd
from sklearn.model_selection import KFold

df = pd.DataFrame({
    'category': ['A', 'B', 'A', 'A', 'B', 'C', 'B', 'C', 'A', 'B'],
    'target': [1, 0, 1, 0, 1, 0, 0, 1, 1, 0]
})

kf = KFold(n_splits=3, shuffle=True, random_state=42)
df['oof_encoded'] = np.nan
global_mean = df['target'].mean()
smoothing = 5.0

for train_idx, val_idx in kf.split(df):
    train_fold = df.iloc[train_idx]
    stats = train_fold.groupby('category')['target'].agg(['count', 'mean'])
    smoothed = (stats['count'] * stats['mean'] + smoothing * global_mean) / (stats['count'] + smoothing)
    df.iloc[val_idx, df.columns.get_loc('oof_encoded')] = df.iloc[val_idx]['category'].map(smoothed).fillna(global_mean)

print(df)
```

---

### Question 3: What is SMOTE and how does it differ from random oversampling?

**Answer:**
Random oversampling balances an imbalanced dataset by duplicating minority class samples with replacement. While simple, it induces severe overfitting because the classifier fits tight, redundant decision boundaries around exact duplicate points in feature space, creating sharp decision memorization.

**SMOTE (Synthetic Minority Over-sampling Technique)** synthesizes novel, non-existent minority observations by interpolating between neighboring minority instances in feature space.

**Algorithm Mechanism:**
1. For each minority class sample $\mathbf{x}_i$, compute its $k$-nearest neighbors among the minority class samples using Euclidean distance.
2. Randomly select one neighbor $\mathbf{x}_{zi}$ from the $k$-nearest neighbors.
3. Generate a synthetic sample along the line segment connecting $\mathbf{x}_i$ and $\mathbf{x}_{zi}$:
   $$\mathbf{x}_{\text{synthetic}} = \mathbf{x}_i + \lambda (\mathbf{x}_{zi} - \mathbf{x}_i), \quad \lambda \sim U(0, 1)$$

By populating the convex hull between real observations, SMOTE expands the minority class decision region continuously, preventing the learner from collapsing into point-wise memorization.

```python
from imblearn.over_sampling import SMOTE
from collections import Counter
import numpy as np

X = np.array([[1.0, 2.0], [1.1, 2.2], [0.9, 1.9], [1.2, 2.1], [10.0, 20.0], [11.0, 21.0], [10.5, 20.5], [10.2, 20.1], [10.8, 20.9], [11.2, 21.5]])
y = np.array([1, 1, 1, 1, 0, 0, 0, 0, 0, 0]) # 4 minority (1), 6 majority (0)

smote = SMOTE(k_neighbors=2, random_state=42)
X_res, y_res = smote.fit_resample(X, y)
print("Original distribution:", Counter(y))
print("Resampled distribution:", Counter(y_res))
```

---

### Question 4: When should you apply feature scaling and when is it not necessary?

**Answer:**
Feature scaling transforms numerical variables onto a uniform mathematical scale. Whether scaling is necessary depends on the underlying optimization mechanism and inductive bias of the learning algorithm:

1. **Algorithms that strictly require scaling:**
   - **Distance-based algorithms:** K-Nearest Neighbors (KNN), Support Vector Machines (SVM with RBF/Linear kernels), and K-Means clustering calculate Euclidean or Manhattan distances: $d(\mathbf{u}, \mathbf{v}) = \sqrt{\sum (u_j - v_j)^2}$. An unscaled feature spanning $[0, 100000]$ completely dominates a feature spanning $[0, 1]$.
   - **Gradient Descent optimizers:** Neural networks and regularized logistic/linear regression optimize via gradient steps $\mathbf{w} \leftarrow \mathbf{w} - \alpha \nabla L$. Unscaled features produce elongated, elliptical loss surfaces causing zig-zagging, slow convergence, or numerical instability.
   - **Dimensionality reduction:** Principal Component Analysis (PCA) searches for directions maximizing variance. Unscaled features with large raw scales dominate the principal eigenvectors regardless of informative content.
   - **Regularized models (L1/L2):** Regularization penalties $\lambda \sum |w_j|$ or $\lambda \sum w_j^2$ penalize all weights uniformly. Unscaled features have smaller weights for large scale variables, artificially shielding them from regularization.

2. **Algorithms invariant to scaling:**
   - **Tree-based models:** Decision Trees, Random Forests, Gradient Boosted Decision Trees (XGBoost, LightGBM, CatBoost) perform greedy threshold splits: $x_j \le \theta$. Any monotonic transformation (scaling, translation) preserves rank ordering, resulting in identical split points and identical tree structures.

```python
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import Ridge
import numpy as np

X = np.array([[1.0, 100000.0], [2.0, 200000.0], [3.0, 300000.0]])
y = np.array([10.0, 20.0, 30.0])

scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)

# Ridge without scaling penalizes feature 1 unfairly compared to feature 2
model = Ridge(alpha=1.0)
model.fit(X_scaled, y)
print("Fitted coefficients with scaling:", model.coef_)
```

---

### Question 5: What is the difference between filter, wrapper, and embedded feature selection methods?

**Answer:**
Feature selection methods fall into three architectural categories based on how they evaluate feature subsets:

1. **Filter Methods:**
   - Evaluate feature relevance using statistical properties independent of model training.
   - Metrics include Pearson/Spearman correlation (linear collinearity), Mutual Information (non-linear dependency), ANOVA F-test, and Chi-Squared tests.
   - **Pros:** Fast $\mathcal{O}(p)$, scalable to millions of features, immune to model overfitting.
   - **Cons:** Ignores feature interactions and model inductive biases; may select redundant features if evaluated univariately.

2. **Wrapper Methods:**
   - Use an actual machine learning model as an evaluation oracle. Search algorithms traverse feature space to optimize validation metrics.
   - Examples: Recursive Feature Elimination (RFE), Sequential Forward Selection (SFS), Backward Elimination.
   - **Pros:** Captures complex feature interactions and tailors selection directly to model bias.
   - **Cons:** Computationally expensive $\mathcal{O}(2^p)$ or $\mathcal{O}(p^2)$; high risk of overfitting to the validation split.

3. **Embedded Methods:**
   - Feature selection is built into the loss function or objective during training.
   - Examples: Lasso (L1 regularization drives coefficients to zero), Tree-based Feature Importance (MDI, Gini gain).
   - **Pros:** Balanced computational cost; accounts for interactions while avoiding separate iterative wrappers.

```python
from sklearn.datasets import load_diabetes
from sklearn.feature_selection import SelectKBest, f_regression, RFE
from sklearn.linear_model import Lasso, LinearRegression

X, y = load_diabetes(return_X_y=True)

# Filter: Select top 4 via ANOVA F-statistic
filter_sel = SelectKBest(score_func=f_regression, k=4).fit(X, y)
print("Filter Selected Indices:", filter_sel.get_support(indices=True))

# Wrapper: Recursive Feature Elimination
wrapper_sel = RFE(estimator=LinearRegression(), n_features_to_select=4).fit(X, y)
print("Wrapper Selected Indices:", wrapper_sel.get_support(indices=True))

# Embedded: Lasso L1 penalty
embedded_sel = Lasso(alpha=0.1).fit(X, y)
print("Embedded Non-zero Indices:", np.where(embedded_sel.coef_ != 0)[0])
```

---

### Question 6: How does a sklearn Pipeline prevent data leakage?

**Answer:**
Data leakage occurs when information from outside the training dataset (such as validation or test set distributions) is inadvertently incorporated into feature transformers, yielding overly optimistic evaluation metrics that fail to generalize in production.

For example, calculating `StandardScaler().fit(X)` or `SimpleImputer().fit(X)` on the complete dataset before train/test splitting calculates global parameters:
$$\mu_{\text{global}} = \frac{1}{N_{\text{train}} + N_{\text{test}}} \sum_{i=1}^{N_{\text{all}}} x_i$$
This exposes the training phase to the test distribution's central tendency and spread.

A Scikit-Learn `Pipeline` encapsulates sequential transformations and estimators into a single atomic object. When passed into cross-validation (`cross_val_score`, `GridSearchCV`), the pipeline ensures:
1. `.fit()` is invoked **exclusively** on the designated training fold, estimating parameters $\mu_{\text{train}}, \sigma_{\text{train}}$ solely from training instances.
2. `.transform()` is subsequently applied to the validation or test fold using the stored training statistics, without recalculating parameters.
3. Transformers never observe validation target labels or feature distributions during the fitting phase.

```python
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import cross_val_score
import numpy as np

X = np.random.randn(100, 10)
y = np.random.randint(0, 2, size=100)

# Pipeline guarantees zero leakage during cross-validation folds
pipeline = Pipeline([
    ('scaler', StandardScaler()),
    ('classifier', LogisticRegression())
])

scores = cross_val_score(pipeline, X, y, cv=5)
print("Leakage-free CV Scores:", scores)
```

---

### Question 7: What is permutation importance and how is it different from tree-based feature importance?

**Answer:**
Tree-based models provide default feature importances via **Mean Decrease in Impurity (MDI)**, which sums the total reduction in Gini impurity or variance brought by splits on a given feature across all trees.

**Flaws of MDI Impurity-Based Importance:**
1. **In-Sample Evaluation:** MDI is calculated during tree training on training data. Consequently, a completely random feature with high cardinality (e.g., a unique ID column) can achieve the highest MDI score because trees use it to memorize training splits.
2. **Cardinality Bias:** Continuous features and high-cardinality categorical variables present more candidate thresholds $\theta$, leading trees to favor them over low-cardinality binary features with true predictive signal.

**Permutation Feature Importance (Breiman):**
Permutation importance is model-agnostic and evaluated on a held-out validation set.
1. Compute the baseline validation metric $S_{\text{base}} = \text{Score}(f, X_{\text{val}}, y_{\text{val}})$.
2. For each feature $j$, shuffle the values of column $j$ across rows in $X_{\text{val}}$, breaking its relationship with both the target and all other features while preserving the marginal distribution.
3. Compute the degraded validation metric $S_{\text{perm}(j)}$.
4. The importance is the performance drop: $\Delta S_j = S_{\text{base}} - S_{\text{perm}(j)}$.

```python
from sklearn.ensemble import RandomForestClassifier
from sklearn.inspection import permutation_importance
from sklearn.datasets import make_classification
import numpy as np

X, y = make_classification(n_samples=500, n_features=5, n_informative=2, random_state=42)
# Add a random noise column with high cardinality
X[:, 4] = np.random.permutation(np.arange(500))

rf = RandomForestClassifier(random_state=42).fit(X, y)
print("MDI Impurity Importances (Biased):", rf.feature_importances_)

perm = permutation_importance(rf, X, y, n_repeats=10, random_state=42)
print("Permutation Importances (Unbiased):", perm.importances_mean)
```

---

### Question 8: What is TF-IDF and how is it computed?

**Answer:**
TF-IDF (Term Frequency - Inverse Document Frequency) is a numerical statistic reflecting how important a word is to a document in a collection or corpus. It converts unstructured text into a sparse vector representation suitable for linear models, SVMs, and tree ensembles.

**Mathematical Formulation:**
1. **Term Frequency (TF):** The relative frequency of term $t$ in document $d$:
   $$\text{TF}(t, d) = \frac{f_{t, d}}{\sum_{t' \in d} f_{t', d}}$$
2. **Inverse Document Frequency (IDF):** Penalizes ubiquitous terms (e.g., "the", "is") and amplifies rare terms carrying distinct topical information. Scikit-learn's smooth IDF formula is:
   $$\text{IDF}(t, D) = \log\left(\frac{1 + |D|}{1 + |\{d \in D : t \in d\}|}\right) + 1$$
   where $|D|$ is the total number of documents in corpus $D$.
3. **TF-IDF Score:**
   $$\text{TF-IDF}(t, d, D) = \text{TF}(t, d) \times \text{IDF}(t, D)$$
4. **L2 Normalization:** Resulting document vectors are typically L2-normalized: $\mathbf{v}' = \frac{\mathbf{v}}{\|\mathbf{v}\|_2}$, ensuring document length does not skew distance calculations.

```python
from sklearn.feature_extraction.text import TfidfVectorizer
import pandas as pd

corpus = [
    "Gradient boosting optimizes differentiable loss functions.",
    "Neural networks optimize loss functions using backpropagation.",
    "Decision trees split nodes using impurity metrics."
]

vectorizer = TfidfVectorizer(smooth_idf=True, norm='l2')
tfidf_matrix = vectorizer.fit_transform(corpus)
feature_names = vectorizer.get_feature_names_out()

df_tfidf = pd.DataFrame(tfidf_matrix.toarray(), columns=feature_names)
print(df_tfidf[['loss', 'functions', 'backpropagation', 'trees']])
```

---

### Question 9: How do SHAP values explain individual predictions?

**Answer:**
SHAP (SHapley Additive exPlanations) is a unified game-theoretic approach that explains the output of any machine learning model by computing the marginal contribution of each feature to an individual prediction.

For a specific prediction $f(x)$ on instance $x$, the SHAP value $\phi_i$ for feature $i$ is calculated across all possible feature subsets $S \subseteq F \setminus \{i\}$:
$$\phi_i(x) = \sum_{S \subseteq F \setminus \{i\}} \frac{|S|! (|F| - |S| - 1)!}{|F|!} \left[ f(S \cup \{i\}) - f(S) \right]$$

**Core Axiomatic Guarantees:**
1. **Local Accuracy (Efficiency):** The sum of feature attributions equals the model prediction minus the expected base value:
   $$f(x) = \mathbb{E}[f(X)] + \sum_{i=1}^M \phi_i(x)$$
2. **Missingness:** A feature that has zero impact on model predictions across all coalitions receives a SHAP value of zero ($\phi_i = 0$).
3. **Consistency:** If a model changes such that the marginal contribution of feature $i$ increases or stays the same for all subsets, its SHAP value will not decrease.

Unlike global feature importances that provide a single summary number for the entire dataset, SHAP provides **local explanations** showing the sign and magnitude of impact for every feature on every single individual prediction.

```python
import shap
from sklearn.ensemble import RandomForestRegressor
from sklearn.datasets import fetch_california_housing

X, y = fetch_california_housing(return_X_y=True, as_frame=True)
model = RandomForestRegressor(n_estimators=50, max_depth=5, random_state=42).fit(X.iloc[:500], y.iloc[:500])

explainer = shap.TreeExplainer(model)
sample = X.iloc[[0]]
shap_values = explainer.shap_values(sample)

print("Base Value (Expected Output):", explainer.expected_value[0])
print("Predicted Output:", model.predict(sample)[0])
print("Sum of SHAP + Base:", explainer.expected_value[0] + shap_values[0].sum())
```

---

### Question 10: What is the difference between StandardScaler, MinMaxScaler, and RobustScaler?

**Answer:**
The three primary column scalers differ fundamentally in their sensitivity to outliers, distribution assumptions, and output ranges:

1. **StandardScaler:**
   $$z = \frac{x - \mu}{\sigma}$$
   - Centers data to mean $\mu = 0$ and scales to unit variance $\sigma = 1$.
   - **Properties:** Unbounded output range $(-\infty, \infty)$. Preserves zero entries only if $\mu = 0$.
   - **Vulnerability:** Sensitive to outliers because both the sample mean $\mu$ and standard deviation $\sigma$ are calculated using all observations, pulling the mean toward extreme tails.

2. **MinMaxScaler:**
   $$x_{\text{scaled}} = \frac{x - x_{\min}}{x_{\max} - x_{\min}}$$
   - Transforms data linearly into a fixed interval (typically $[0, 1]$).
   - **Properties:** Bounded range. Ideal for algorithms requiring strictly non-negative inputs or image pixel normalization.
   - **Vulnerability:** Extremely sensitive to outliers. A single massive outlier compresses the inlier distribution into a tight sub-interval near 0 or 1.

3. **RobustScaler:**
   $$x_{\text{scaled}} = \frac{x - \text{Median}(x)}{Q_3(x) - Q_1(x)} = \frac{x - \text{Median}}{\text{IQR}}$$
   - Centers data using the median and scales using the Interquartile Range (IQR).
   - **Properties:** Robust against extreme outliers because the median (50th percentile) and IQR (75th - 25th percentiles) disregard the extreme outer tails.

```python
import numpy as np
from sklearn.preprocessing import StandardScaler, MinMaxScaler, RobustScaler

# Distribution with one extreme outlier
data = np.array([[10.0], [12.0], [11.0], [13.0], [12.0], [1000.0]])

s_scaled = StandardScaler().fit_transform(data)
m_scaled = MinMaxScaler().fit_transform(data)
r_scaled = RobustScaler().fit_transform(data)

print("StandardScaler:\n", s_scaled.ravel())
print("MinMaxScaler:\n", m_scaled.ravel())
print("RobustScaler:\n", r_scaled.ravel())
```

---

### Question 11: What is the ColumnTransformer and why is it useful?

**Answer:**
Real-world tabular datasets contain heterogeneous feature types—numerical features, nominal categories, high-cardinality categories, text fields, and dates. Applying a single monolithic preprocessing transformation across all columns is impossible because:
- One-hot encoding numeric floats creates an uninterpretable matrix.
- Scaling strings throws immediate runtime type errors.
- Missing value strategies differ: numerical variables use median imputation, while categorical variables use mode or constant imputation.

`ColumnTransformer` allows you to define distinct preprocessing pipelines for separate subsets of columns and seamlessly combine their transformed outputs into a single numerical feature array.

**Key Advantages:**
1. **Separation of Concerns:** Each data modality receives its mathematically appropriate transformation.
2. **Leakage Prevention:** Integrates directly into a Scikit-Learn `Pipeline`, ensuring fit operations execute exclusively on training folds during cross-validation.
3. **Production Modularity:** Incoming production data in raw dataframe format can be fed directly to `.predict()` without manual preprocessing steps outside the model artifact.

```python
from sklearn.compose import ColumnTransformer
from sklearn.preprocessing import StandardScaler, OneHotEncoder
from sklearn.impute import SimpleImputer
from sklearn.pipeline import Pipeline
import pandas as pd

df = pd.DataFrame({
    'age': [25.0, 40.0, np.nan],
    'income': [50000.0, 90000.0, 75000.0],
    'department': ['Sales', 'Engineering', 'Sales']
})

num_pipeline = Pipeline([
    ('imputer', SimpleImputer(strategy='median')),
    ('scaler', StandardScaler())
])

preprocessor = ColumnTransformer(transformers=[
    ('num', num_pipeline, ['age', 'income']),
    ('cat', OneHotEncoder(drop='first'), ['department'])
])

processed = preprocessor.fit_transform(df)
print("Transformed Matrix Shape:", processed.shape)
```

---

### Question 12: What is Iterative Imputer (MICE) and when should you use it over mean imputation?

**Answer:**
Simple mean or median imputation treats features as independent univariate entities. When a feature has missing entries, replacing them with the column mean artificially deflates the feature's variance and severely distorts its covariance and correlation with all other features.

**IterativeImputer (Multivariate Imputation by Chained Equations - MICE):**
MICE models each feature with missing values as a function of all other observed features in a round-robin regression sequence.

**Algorithm Mechanism:**
1. Initialize missing values with simple median imputation.
2. For each feature $j \in \{1, \dots, p\}$ that has missing values:
   - Treat feature $j$ as the target variable $y$.
   - Treat all other features $\mathbf{X}_{-j}$ as predictor variables.
   - Fit a regression model (e.g., Bayesian Ridge or ExtraTrees) using rows where feature $j$ was observed.
   - Predict missing entries for feature $j$ using the fitted model.
3. Repeat step 2 across all features iteratively for $T$ cycles until imputed values converge.

**When to Use MICE:**
Use MICE under Missing at Random (MAR) settings where features exhibit strong non-zero correlations. For instance, in medical records where blood pressure, age, BMI, and cholesterol are interdependent, MICE restores realistic conditional values rather than inserting an artificial constant mean spike.

```python
from sklearn.experimental import enable_iterative_imputer
from sklearn.impute import IterativeImputer
import numpy as np

# Height and weight have strong positive correlation
data = np.array([
    [170, 68],
    [180, 80],
    [160, 55],
    [175, np.nan],  # Missing weight should be ~73, not mean (67.6)
    [185, 85]
])

mice = IterativeImputer(max_iter=10, random_state=42)
imputed_data = mice.fit_transform(data)
print("MICE Imputed Height & Weight:\n", imputed_data)
```

---

### Question 13: What is a Partial Dependence Plot?

**Answer:**
A Partial Dependence Plot (PDP) displays the marginal effect that one or two features have on the predicted outcome of a trained machine learning model. It reveals whether the relationship between the target and the feature is linear, monotonic, thresholded, or complex and non-linear.

**Mathematical Definition:**
Let $X_S$ be the subset of features of interest (e.g., 1 or 2 features) and $X_C$ be all complementary features:
$$\hat{f}_{X_S}(x_S) = \mathbb{E}_{X_C}[f(x_S, X_C)] = \int f(x_S, x_C) dP(x_C)$$
In practice, the expectation is estimated via Monte Carlo averaging across all $n$ samples in the dataset:
$$\bar{f}_{X_S}(x_S) = \frac{1}{n} \sum_{i=1}^n f(x_S, x_C^{(i)})$$

**PDP vs. ICE (Individual Conditional Expectation):**
A PDP computes the average prediction across all samples, which can obscure heterogeneous effects. If a feature affects half the population positively and the other half negatively, the PDP line appears flat (zero average effect). An ICE plot plots individual curves for each sample, uncovering such interactions.

```python
from sklearn.ensemble import GradientBoostingRegressor
from sklearn.inspection import PartialDependenceDisplay
from sklearn.datasets import fetch_california_housing

X, y = fetch_california_housing(return_X_y=True, as_frame=True)
model = GradientBoostingRegressor(n_estimators=50, random_state=42).fit(X.iloc[:500], y.iloc[:500])

# Computes PDP data points for 'MedInc' (Median Income)
disp = PartialDependenceDisplay.from_estimator(
    model, X.iloc[:500], features=['MedInc'], kind='average'
)
print("Computed Partial Dependence Line values:", disp.pdp_lim)
```

---

### Question 14: Why should oversampling only be applied to the training set?

**Answer:**
Applying oversampling techniques (such as SMOTE, ADASYN, or random duplication) to the entire dataset prior to splitting or directly to the test/validation set invalidates the evaluation.

**Reasons:**
1. **Target Distribution Shift:** In real-world deployment, the production environment maintains the true, unmanipulated prior class distribution $P(y)$ (e.g., 99.8% legitimate transactions, 0.2% fraud). Resampling the test set artificially alters $P(y)$ to 50/50, yielding invalid precision, recall, and ROC-AUC metrics that fail to reflect actual production performance.
2. **Data Leakage via Neighborhood Synthesis:** SMOTE creates synthetic points by finding the $k$-nearest neighbors of minority samples. If SMOTE is executed before splitting, a test sample can be selected as a neighbor to synthesize an observation that ends up in the training set. Information about the test point's exact coordinates leaks directly into the training partition.
3. **Probability Calibration Collapse:** Classifiers trained and evaluated on balanced test sets output uncalibrated posterior probabilities $P(y=1 \mid \mathbf{x})$, requiring post-hoc calibration adjustments before use in decision thresholds.

**Correct Procedure:** Split raw data first into training and test splits. Apply SMOTE strictly to `(X_train, y_train)` within cross-validation folds.

```python
from sklearn.model_selection import train_test_split
from imblearn.over_sampling import SMOTE
import numpy as np

X = np.random.randn(1000, 5)
y = np.random.choice([0, 1], size=1000, p=[0.95, 0.05])

# CORRECT: Split first
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, stratify=y, random_state=42)

# Apply SMOTE exclusively to training data
smote = SMOTE(random_state=42)
X_train_resampled, y_train_resampled = smote.fit_resample(X_train, y_train)

# Test set retains authentic imbalanced distribution
print(f"Train minority count: {sum(y_train_resampled == 1)} / {len(y_train_resampled)}")
print(f"Test minority count: {sum(y_test == 1)} / {len(y_test)}")
```

---

### Question 15: What is the hashing trick and when is it used for categorical encoding?

**Answer:**
The hashing trick (feature hashing) uses a deterministic hash function (e.g., MurmurHash3) to map high-cardinality categorical strings directly into indices of a fixed-size numerical vector $\mathbb{R}^B$, where $B$ is a pre-allocated hash table dimension.

$$\text{index} = h(\text{category}) \pmod B$$

**Why it is used:**
1. **Memory Efficiency:** When categorical features have extreme cardinality ($|C| > 1,000,000$, such as user IDs, search queries, or IP addresses), maintaining a global string-to-integer dictionary requires gigabytes of RAM. Feature hashing requires zero dictionary storage.
2. **Streaming and Distributed Settings:** In online learning, new unseen categories appear continuously. Standard One-Hot Encoding crashes on unseen levels or requires dynamic array expansion. Feature hashing encodes incoming streams into fixed dimension $B$ on the fly without state synchronization across distributed workers.

**The Trade-off: Hash Collisions:**
Because $B < |C|$, multiple distinct categories can hash to the identical index ($h(c_1) \equiv h(c_2) \pmod B$). Collisions introduce noise into weight updates. The collision rate is controlled by tuning the number of bits $B = 2^b$.

```python
from sklearn.feature_extraction import FeatureHasher

# High-cardinality categorical data represented as dicts
samples = [
    {'user_id': 'u_984321', 'country': 'US', 'device': 'mobile'},
    {'user_id': 'u_112049', 'country': 'DE', 'device': 'desktop'},
    {'user_id': 'u_984321', 'country': 'US', 'device': 'tablet'}
]

# Map infinite dictionary space into a fixed 2^4 = 16 dimensional space
hasher = FeatureHasher(n_features=16, input_type='dict')
hashed_sparse_matrix = hasher.transform(samples)

print("Hashed Matrix Shape:", hashed_sparse_matrix.shape)
print("Hashed Dense Representation:\n", hashed_sparse_matrix.toarray())
```
