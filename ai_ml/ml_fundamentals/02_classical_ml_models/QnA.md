# Questions and Answers: Classical Machine Learning Models

This document provides rigorous, in-depth technical explanations and code implementations for 15 core questions in classical machine learning algorithms.

---

### Question 1: Derive the normal equation for linear regression.

#### Answer:
Ordinary Least Squares (OLS) regression models the relationship y approx Xw, where X in R^{N x d} is the feature design matrix (including a constant column of ones for the intercept), y in R^N is the target vector, and w in R^d is the coefficient parameter vector.

The objective function minimizes the Sum of Squared Residuals (SSR):

SSR(w) = ||y - Xw||_2^2 = (y - Xw)^T (y - Xw)

Expanding the vector quadratic form:
SSR(w) = y^T y - y^T Xw - w^T X^T y + w^T X^T X w

Because the inner product y^T Xw is a scalar, it equals its own transpose:
(y^T Xw)^T = w^T X^T y
Therefore:
SSR(w) = y^T y - 2 w^T X^T y + w^T X^T X w

To locate the parameter vector w that minimizes SSR(w), compute the partial vector derivative with respect to w using standard matrix calculus identities (d(a^T w)/dw = a and d(w^T A w)/dw = 2 Aw for symmetric A):

nabla_w SSR(w) = -2 X^T y + 2 X^T X w

Set the gradient to the zero vector 0:
-2 X^T y + 2 X^T X w = 0
X^T X w = X^T y

Assuming the Gram matrix X^T X is non-singular (invertible), multiply both sides by the inverse (X^T X)^{-1}:

w* = (X^T X)^{-1} X^T y

This is the analytical Normal Equation. The solution exists and is unique whenever X has full column rank d (no perfect multicollinearity and N >= d).

```python
import numpy as np

def normal_equation(X, y):
    # Add column of 1s for bias: X_aug in R^{N x (d+1)}
    X_aug = np.c_[np.ones((X.shape[0], 1)), X]
    # w = (X^T X)^(-1) X^T y
    w = np.linalg.inv(X_aug.T @ X_aug) @ X_aug.T @ y
    intercept = w[0]
    slopes = w[1:]
    return intercept, slopes
```

---

### Question 2: How does the kernel trick work in SVMs and why is it computationally efficient?

#### Answer:
Support Vector Machines classify non-linearly separable data by mapping the input vector x in R^d into a higher-dimensional (potentially infinite-dimensional) feature space H via a non-linear mapping function phi(x): R^d -> H. In this transformed space, the dataset becomes linearly separable.

1. The Dual Formulation:
The optimization problem of soft-margin SVM can be expressed in its Wolfe Dual form:

max_alpha sum_{i=1}^N alpha_i - (1 / 2) * sum_{i=1}^N sum_{j=1}^N alpha_i alpha_j y_i y_j <phi(x_i), phi(x_j)>

Notice that the mapped features phi(x) never appear in isolation; they appear strictly as pairwise inner products <phi(x_i), phi(x_j)>.

2. The Kernel Trick:
Directly computing phi(x) and evaluating the dot product in high-dimensional space H is computationally prohibitive or impossible (if H is infinite-dimensional).
The **Kernel Trick** exploits Mercer's Theorem: any continuous, symmetric, positive semi-definite kernel function K(x, z) computes the exact inner product in H directly using the coordinates of x and z in the original low-dimensional space R^d:

K(x, z) = <phi(x), phi(z)>

3. Computational Efficiency Example:
Consider a polynomial kernel of degree 2 for x, z in R^d:
K(x, z) = (x^T z + c)^2
- Explicit transformation: phi(x) contains all d(d+1)/2 pairwise monomial terms. Expanding and computing the inner product requires O(d^2) operations.
- Kernel trick: First compute the dot product x^T z (O(d) operations), add c, and square the resulting scalar. The computational cost drops from O(d^2) to O(d).
For the Radial Basis Function (RBF) kernel K(x, z) = exp(-gamma ||x - z||^2), phi(x) lives in an infinite-dimensional Hilbert space; the kernel trick enables exact computation in O(d) steps.

```python
import numpy as np

def rbf_kernel(X1, X2, gamma=0.1):
    # Efficient pairwise squared Euclidean distance without explicit high-dim projection
    sq_dists = np.sum(X1**2, axis=1)[:, None] + np.sum(X2**2, axis=1)[None, :] - 2 * (X1 @ X2.T)
    return np.exp(-gamma * sq_dists)
```

---

### Question 3: What is the difference between Gini impurity and information gain for decision tree splitting?

#### Answer:
Gini impurity and Information Gain (based on Shannon Entropy) are two statistical criteria used by decision tree algorithms (CART and ID3/C4.5 respectively) to evaluate the quality of candidate splits.

1. Mathematical Definitions:
Let p_k be the proportion of samples belonging to class k in {1, ..., K} within a node m:
- Shannon Entropy: H(m) = - sum_{k=1}^K p_k * log_2(p_k)
- Gini Impurity: G(m) = 1 - sum_{k=1}^K p_k^2 = sum_{k=1}^K p_k * (1 - p_k)

2. Information Gain:
Information Gain measures the expected reduction in entropy or impurity resulting from splitting a node into child nodes {L, R}:

Gain = Metric(Parent) - [ (|Child_L| / |Parent|) * Metric(Child_L) + (|Child_R| / |Parent|) * Metric(Child_R) ]

3. Technical Differences:
- Computational Complexity: Gini impurity requires only basic addition and multiplication (summing squares of probabilities). Entropy requires calculating logarithmic terms (log_2), which is computationally more demanding on large datasets with many continuous features.
- Scale and Sensitivity: For a binary classification problem:
  - Maximum Gini impurity is 0.5 (at p = 0.5).
  - Maximum Entropy is 1.0 bit (at p = 0.5).
  - Entropy penalizes mixed, impure class distributions slightly more aggressively than Gini impurity.
- Empirical Equivalence: In practice, Gini impurity and Information Gain select the exact same feature and split threshold in over 98% of decisions. As a result, modern libraries (like scikit-learn's CART implementation) use Gini impurity as the default for computational efficiency.

```python
import numpy as np

def gini_impurity(y):
    _, counts = np.unique(y, return_counts=True)
    probs = counts / len(y)
    return 1.0 - np.sum(probs ** 2)

def entropy(y):
    _, counts = np.unique(y, return_counts=True)
    probs = counts / len(y)
    return -np.sum(probs * np.log2(probs + 1e-12))
```

---

### Question 4: Why do random forests generalize better than single decision trees?

#### Answer:
A single decision tree grown to full depth has low bias but very high variance: it is sensitive to minor perturbations in the training dataset, readily memorizing noise and outliers.

Random Forests solve this problem by combining two de-correlation mechanisms: Bootstrap Aggregating (Bagging) and random feature subspace projection.

1. Bagging:
From a training set of size N, B bootstrap samples of size N are drawn uniformly at random with replacement. Each tree is trained on a distinct bootstrap sample, introducing data diversity.

2. Feature Sub-spacing:
At every single split node in every tree, the algorithm considers only a random subset of m features (typically m = sqrt(d)) rather than all d features. This prevents a few dominant features from dictating the root split across all trees, which would cause the trees to be structurally correlated.

3. Mathematical Proof of Variance Reduction:
Let an ensemble consist of B decision trees, where each tree has individual prediction variance sigma^2, and any pair of trees has correlation coefficient rho. The variance of the average ensemble prediction is:

Var( (1 / B) * sum_{b=1}^B T_b(x) ) = rho * sigma^2 + ((1 - rho) / B) * sigma^2

As the number of trees B grows large:
lim_{B -> infinity} [ rho * sigma^2 + ((1 - rho) / B) * sigma^2 ] = rho * sigma^2

The variance of a standard bagged ensemble cannot drop below rho * sigma^2. By restricting the candidate features at each split, Random Forests decrease the inter-tree correlation rho, reducing the asymptotic variance floor without substantially increasing individual tree bias.

```python
# Demonstrating variance reduction via ensembling
import numpy as np

# Suppose 100 correlated trees with individual variance 4.0 and rho = 0.2
B = 100
sigma_sq = 4.0
rho = 0.2

ensemble_var = rho * sigma_sq + ((1 - rho) / B) * sigma_sq
print(f"Individual Tree Variance: {sigma_sq:.2f}")
print(f"Ensemble Variance:        {ensemble_var:.4f} (Reduction: {(1 - ensemble_var/sigma_sq)*100:.1f}%)")
```

---

### Question 5: How does gradient boosting differ from random forests?

#### Answer:
While both are ensemble methods constructed from decision trees, Random Forests and Gradient Boosted Decision Trees (GBDT) operate on opposing architectural principles:

1. Ensemble Construction Mechanism:
- Random Forests use **parallel bagging**: Trees are grown independently in parallel. Each tree is trained on a bootstrap sample of the original data.
- Gradient Boosting uses **sequential boosting**: Trees are trained iteratively in a dependent chain. Each new tree explicitly fits the pseudo-residuals (negative loss gradients) of the accumulated prior ensemble.

2. Base Learner Characteristics:
- Random Forests use deep, unpruned trees with high capacity and low bias. The ensemble reduces variance through averaging.
- Gradient Boosting uses shallow, constrained trees (weak learners, typically depth 3 to 6) with high bias. The ensemble reduces bias iteratively by adding trees, while using a shrinkage parameter (learning rate eta) to control variance.

3. Objective and Loss Adaptability:
- Random Forests rely on heuristic impurity reduction (Gini/MSE) and cannot directly optimize custom arbitrary differentiable loss functions.
- Gradient Boosting is a numerical gradient descent algorithm in function space. Any custom loss function L(y, f(x)) can be optimized simply by calculating its first derivative (and second derivative in XGBoost).

4. Risk of Overfitting:
- Random Forests are robust against overfitting as `n_estimators` increases; adding more trees asymptotically stabilizes performance.
- Gradient Boosting will overfit if `n_estimators` is too large; it requires early stopping and learning rate tuning.

```python
# Comparison of scikit-learn APIs
from sklearn.ensemble import RandomForestClassifier, GradientBoostingClassifier

# RF: Parallel, deep trees, no shrinkage
rf = RandomForestClassifier(n_estimators=300, max_depth=None, n_jobs=-1)

# GBDT: Sequential, shallow trees, shrinkage
gbdt = GradientBoostingClassifier(n_estimators=300, learning_rate=0.05, max_depth=4)
```

---

### Question 6: What is the curse of dimensionality and how does it affect k-NN?

#### Answer:
The "curse of dimensionality" (coined by Richard Bellman) refers to the exponential growth of hyperspace volume and the resulting sparsity of data points as the number of feature dimensions d increases.

1. Geometric Sparsity:
Consider a unit hypercube in d dimensions [0, 1]^d. To capture a fraction r of the total data volume around a query point, the edge length e of the local hypercube must be:
e = r^{1 / d}
- In d = 1 dimension, capturing 10% (r = 0.1) of data requires an edge length of e = 0.10 (local neighborhood).
- In d = 10 dimensions, e = (0.1)^{1/10} approx 0.794 (spanning 80% of the entire feature range).
- In d = 100 dimensions, e = (0.1)^{1/100} approx 0.977.
In high dimensions, a "neighborhood" is no longer local; it must span virtually the entire domain, violating the core assumption of k-NN that nearby points share similar response values.

2. Distance Concentration Phenomenon:
As d -> infinity, the difference between the distance to the farthest point and the distance to the nearest point becomes negligible relative to the nearest distance:

lim_{d -> infinity} [ (dist_{max} - dist_{min}) / dist_{min} ] = 0

In high-dimensional spaces, all pairwise distances converge to roughly the same value. The concept of "nearest neighbor" becomes meaningless because every point is essentially equidistant from the query point.

3. Impact on k-NN:
k-NN relies entirely on metric distances (e.g., Euclidean). In high dimensions, irrelevant noise features distort distance calculations, leading to severe misclassification and degradation to random guessing unless dimensionality reduction (e.g., PCA) or feature selection is applied.

---

### Question 7: What does the C parameter in SVM control?

#### Answer:
In Support Vector Machines, the hyperparameter C is the regularization parameter that controls the penalty trade-off between maximizing the geometric margin and minimizing classification errors (slack variable violations).

1. Mathematical Context:
In the soft-margin primal formulation:

min_{w, b, xi} (1 / 2) ||w||_2^2 + C * sum_{i=1}^N xi_i
subject to: y_i (w^T x_i + b) >= 1 - xi_i,   xi_i >= 0

Where xi_i is the slack variable measuring the distance by which sample i violates the margin.
- The term (1 / 2) ||w||_2^2 maximizes the margin width (since margin = 2 / ||w||).
- The term C * sum xi_i penalizes training points falling inside the margin or on the incorrect side of the decision boundary.

2. Behavior under Extreme Values:
- High C (e.g., C = 1000):
  The optimization algorithm heavily penalizes any margin violation. It forces slack variables xi_i toward 0, striving to classify every training point correctly. This results in a narrower geometric margin that bends tightly around individual points, increasing model variance (risk of overfitting). As C -> infinity, the formulation becomes the hard-margin SVM.
- Low C (e.g., C = 0.01):
  The optimization places little weight on slack penalties, prioritizing a wide, flat margin even if many training samples are misclassified or lie within the margin. This increases model bias (risk of underfitting), but improves robustness against label noise.

```python
from sklearn.svm import SVC
# Narrow margin, low bias, high variance:
svm_strict = SVC(kernel='rbf', C=100.0)

# Wide margin, high bias, low variance (tolerant to noise):
svm_regularized = SVC(kernel='rbf', C=0.01)
```

---

### Question 8: Why does Naive Bayes work well despite its independence assumption being almost always violated?

#### Answer:
The Naive Bayes classifier posits the **conditional independence assumption**: that all input features x_j are conditionally independent given the class label y:

P(x | y) = prod_{j=1}^d P(x_j | y)

In real-world data (e.g., natural language text, financial transactions), features are rarely independent (e.g., the word "San" strongly correlates with "Francisco"). Despite this mathematical violation, Naive Bayes frequently achieves classification accuracy competitive with much more complex models.

1. Ranking vs Probability Estimation:
The optimal classification decision rule is:
hat{y} = argmax_c P(y = c | x)
Classification accuracy does not require that the estimated posterior probability P(y = c | x) be calibrated or accurate. It only requires that the correct class has the highest relative score. Even if the independence violation causes estimated probabilities to become extreme (biased toward 0 or 1), the argmax order often remains preserved.

2. Distribution of Error Cancellation:
Dominici (2000) and Hand & Yu (2001) proved that feature dependencies can affect the numerator terms in opposing directions. The distortions introduced by correlated features frequently cancel each other out across classes when computing posterior ratios.

3. Low Variance Estimator:
Estimating a full joint distribution requires estimating covariance matrices with O(d^2) parameters, which suffers from high estimation variance on small training sets. Naive Bayes requires estimating only O(d) univariate parameters (mean and variance per feature). This low model capacity produces low estimation variance, making it resilient to overfitting on small datasets.

---

### Question 9: What is the difference between XGBoost, LightGBM, and CatBoost?

#### Answer:
XGBoost, LightGBM, and CatBoost represent the state-of-the-art implementations of Gradient Boosted Decision Trees (GBDT), each introducing distinct algorithmic optimizations:

1. Tree Growth Strategy:
- XGBoost: Uses level-wise (depth-first) tree growth by default. It splits nodes row-by-row across the same depth, resulting in symmetric, balanced trees.
- LightGBM: Uses leaf-wise (best-first) tree growth. It finds the single leaf across the entire tree that provides the maximum loss reduction and splits it, regardless of tree balance. This reaches lower loss faster, but can overfit on small datasets without `max_depth` constraints.
- CatBoost: Uses symmetric (oblivious) trees. The exact same feature and split condition is used across all nodes at the same tree depth. This serves as a strong regularizer and allows ultra-fast CPU inference via bitwise SIMD operations.

2. Large-Scale Data Handling:
- XGBoost: Uses exact greedy splits or approximate quantile sketches (`tree_method='hist'`), binning continuous features into histograms.
- LightGBM: Uses Gradient-based One-Side Sampling (GOSS) and Exclusive Feature Bundling (EFB). GOSS keeps samples with large gradients and subsamples instances with small gradients. EFB bundles mutually exclusive sparse features.
- CatBoost: Uses Ordered Boosting. Standard boosting calculates gradients using samples that were also used to train earlier iterations, introducing prediction shift. CatBoost evaluates gradients on permutations to eliminate target leakage.

3. Categorical Feature Processing:
- XGBoost: Historically required one-hot encoding or partition encoding; modern versions support experimental experimental target encoding.
- LightGBM: Uses integer-based histogram binning for categories (splits based on categorical subsets).
- CatBoost: Best-in-class native handling via **Ordered Target Statistics**, encoding high-cardinality categories on-the-fly using historical permutations to eliminate target leakage.

---

### Question 10: How does bagging reduce variance without increasing bias?

#### Answer:
Bootstrap Aggregating (Bagging) reduces the variance of an estimator while preserving its expected value (bias) through the mathematics of averaging independent random variables.

1. Theoretical Expectation (Bias Preservation):
Let D be a dataset drawn from distribution P, and let hat{f}(x; D) be an unbiased or low-bias base estimator (e.g., a deep decision tree).
In bagging, we generate B bootstrap datasets D_1, ..., D_B by sampling with replacement from D, and construct the bagged ensemble:

hat{f}_{bag}(x) = (1 / B) * sum_{b=1}^B hat{f}(x; D_b)

Compute the expected value of the ensemble prediction:
E[hat{f}_{bag}(x)] = E[ (1 / B) * sum_{b=1}^B hat{f}(x; D_b) ] = (1 / B) * sum_{b=1}^B E[hat{f}(x; D_b)] = E[hat{f}(x; D)]

Because expectation is a linear operator, the expected prediction of the bagged ensemble is identical to the expected prediction of a single base model. Therefore:
Bias(hat{f}_{bag}(x)) = Bias(hat{f}(x))
Bagging does not increase bias.

2. Variance Reduction:
If each individual base model has variance Var(hat{f}(x; D_b)) = sigma^2, and if the bootstrap models were completely independent (correlation rho = 0):
Var(hat{f}_{bag}(x)) = Var( (1 / B) * sum_{b=1}^B hat{f}(x; D_b) ) = (1 / B^2) * sum_{b=1}^B Var(hat{f}) = sigma^2 / B

In practice, because bootstrap samples are drawn from the same parent dataset D, the estimators are pairwise correlated with correlation rho > 0:
Var(hat{f}_{bag}(x)) = rho * sigma^2 + ((1 - rho) / B) * sigma^2

As B becomes large, the second term approaches zero, leaving rho * sigma^2. Because rho < 1, the variance of the ensemble is strictly lower than the variance of an individual tree (sigma^2).

---

### Question 11: What is out-of-bag error in random forests?

#### Answer:
Out-Of-Bag (OOB) error is an internal cross-validation metric computed automatically during the construction of a bagged ensemble (such as Random Forest) without requiring a separate holdout validation set.

1. Probability Derivation of OOB Samples:
Given a training dataset D of size N, each bootstrap sample is created by drawing N samples uniformly at random with replacement.
The probability that a specific observation x_i is NOT selected in a single random draw is:
P(Not chosen in 1 draw) = 1 - (1 / N)

The probability that x_i is not selected across all N independent draws is:
P(x_i is OOB) = (1 - (1 / N))^N

Taking the limit as the dataset size N approaches infinity:
lim_{N -> infinity} (1 - (1 / N))^N = 1 / e approx 0.367879 (36.8%)

Thus, for each tree in the ensemble, approximately 36.8% of the training instances are completely excluded from its training process.

2. Computation of OOB Error:
For each sample x_i in the dataset:
- Identify the subset of trees in the forest that did NOT include x_i in their bootstrap sample (approximately 36.8% of B trees).
- Aggregate the predictions of only these trees to produce the out-of-bag prediction hat{y}_i^{OOB}.
- Compute the loss between y_i and hat{y}_i^{OOB} across all N samples:

Error_{OOB} = (1 / N) * sum_{i=1}^N L(y_i, hat{y}_i^{OOB})

The OOB error provides an unbiased estimate of generalization error that closely tracks k-fold cross-validation performance while saving substantial computational time.

```python
from sklearn.ensemble import RandomForestClassifier
from sklearn.datasets import load_digits

digits = load_digits()
rf = RandomForestClassifier(n_estimators=200, oob_score=True, random_state=42)
rf.fit(digits.data, digits.target)

print(f"Random Forest OOB Accuracy Score: {rf.oob_score_:.4f}")
```

---

### Question 12: When would you prefer logistic regression over a tree-based model?

#### Answer:
While tree-based models (such as LightGBM or Random Forest) often achieve higher unconstrained accuracy on tabular benchmarks, Logistic Regression is preferred under several key conditions:

1. Regulatory Compliance and Strict Interpretability:
In highly regulated sectors (e.g., credit risk underwriting, consumer lending under the Fair Credit Reporting Act, clinical medical triage), models must provide transparent reasoning for adverse actions. Logistic regression coefficients have a direct mathematical interpretation: exp(w_j) is the exact odds ratio change associated with a one-unit change in feature x_j, holding all other features constant. Tree ensembles produce non-linear, non-monotonic split boundaries that are difficult to formally audit.

2. Extreme Low-Latency Inference Requirements:
In algorithmic high-frequency trading or real-time ad bidding (RTB) where inference budgets are under 0.5 milliseconds, logistic regression evaluates as a single vector dot product: sigma(w^T x + b). Tree ensembles require traversing hundreds of branch nodes across cache lines, introducing higher latency and memory overhead.

3. High-Dimensional Sparse Categorical Data:
In applications like natural language text classification, search query matching, or recommendation click prediction with millions of sparse one-hot encoded categories (e.g., d > 1,000,000), logistic regression scales smoothly with L1/L2 regularization. Tree models struggle to evaluate splits over high-dimensional sparse matrices.

4. Linear Separability and Monotonicity Guarantees:
If domain physics requires guaranteed monotonic behavior (e.g., higher debt ratio must never decrease predicted default risk), logistic regression guarantees monotonicity directly via sign constraints on coefficients.

---

### Question 13: How does gradient boosting handle the residuals mathematically?

#### Answer:
Gradient Boosting frames model training as numerical gradient descent in function space, where each sequential tree fits the negative gradient of the loss function with respect to the current ensemble output.

1. General Mathematical Formulation:
Let f_{m-1}(x) be the ensemble prediction after m - 1 boosting iterations. We wish to minimize the total empirical loss:
L_total = sum_{i=1}^N L(y_i, f_{m-1}(x_i) + h_m(x_i))

Treat the model outputs f(x_1), ..., f(x_N) as parameters to be optimized. The steepest descent step in this function space is given by the negative gradient of the loss evaluated at each training sample:

r_{im} = - [ partial L(y_i, f(x_i)) / partial f(x_i) ]_{f(x) = f_{m-1}(x)}

The pseudo-residual r_{im} indicates the direction and magnitude in which the prediction f(x_i) must be shifted to achieve maximum local loss reduction.

2. Case 1: Squared Error Loss (Regression):
L(y, f) = (1 / 2) * (y - f)^2
r_{im} = - [ -(y_i - f_{m-1}(x_i)) ] = y_i - f_{m-1}(x_i)
For squared error, the pseudo-residual is the exact arithmetic residual.

3. Case 2: Binary Cross-Entropy (Classification):
L(y, f) = - [ y * log(sigma(f)) + (1 - y) * log(1 - sigma(f)) ]
Compute derivative with respect to raw logit f:
partial L / partial f = sigma(f) - y = p - y
The negative gradient becomes:
r_{im} = - (p_{i} - y_i) = y_i - p_{i}

Where p_i = sigma(f_{m-1}(x_i)) is the predicted probability.
- If true label y_i = 1 and current predicted probability is p_i = 0.2, the residual is +0.8 (tree must output a positive logit to push probability up).
- If y_i = 0 and p_i = 0.9, residual is -0.9 (tree outputs negative logit).

The new decision tree h_m(x) is trained using regression to predict these pseudo-residuals r_{im}. The model is updated using learning rate eta:
f_m(x) = f_{m-1}(x) + eta * h_m(x)

---

### Question 14: What is Laplace smoothing in Naive Bayes and why is it needed?

#### Answer:
Laplace smoothing (also called additive smoothing) is a regularization technique applied in Naive Bayes to prevent the **zero-frequency problem** when computing categorical feature likelihoods.

1. The Zero-Frequency Problem:
In discrete Naive Bayes (e.g., Multinomial Naive Bayes for text classification), the conditional probability of word w_j appearing given class c is estimated via Maximum Likelihood Estimation (MLE):

P(w_j | c) = count(w_j, c) / sum_{w in V} count(w, c)

If a word w_k appears in a test document, but was never observed in training documents belonging to class c, the empirical count is zero:
count(w_k, c) = 0  =>  P(w_k | c) = 0

Because Naive Bayes multiplies feature probabilities together:
P(x | c) = P(w_1 | c) * P(w_2 | c) * ... * P(w_k | c) * ... * P(w_d | c)

A single zero likelihood forces the entire product P(x | c) to evaluate to 0.0, completely overriding all other strong predictive evidence in the document.

2. The Laplace Smoothing Formulation:
Laplace smoothing adds a pseudo-count alpha > 0 (typically alpha = 1) to the numerator, and adds alpha * |V| to the denominator to maintain a valid probability distribution summing to 1:

P_{Laplace}(w_j | c) = ( count(w_j, c) + alpha ) / ( sum_{w in V} count(w, c) + alpha * |V| )

Where |V| is the total vocabulary size (number of distinct features).
- If count(w_j, c) = 0, the probability evaluates to alpha / (total_tokens + alpha * |V|) > 0, preventing total probability collapse.
- As the training corpus grows large (N -> infinity), the relative effect of alpha diminishes toward zero, converging back to the true empirical distribution.

```python
import numpy as np

def multinomial_nb_smooth(word_counts_class, total_words_class, vocab_size, alpha=1.0):
    # word_counts_class: array of counts for each word in vocabulary
    smoothed_probs = (word_counts_class + alpha) / (total_words_class + alpha * vocab_size)
    return smoothed_probs
```

---

### Question 15: What is soft voting vs hard voting in ensemble classifiers?

#### Answer:
Voting ensembles combine the discrete predictions or class probability distributions of multiple individual classifiers to produce an aggregated decision.

1. Hard Voting (Majority Rule):
In hard voting, each base model M_k predicts a discrete class label c in {1, ..., K}. The ensemble aggregates predictions by taking the mode (majority vote):

hat{y}_{hard} = mode( M_1(x), M_2(x), ..., M_B(x) )

- Limitation: Hard voting treats all votes equally, ignoring classifier confidence. A model predicting class 1 with 99% certainty carries the exact same influence as a model predicting class 2 with 51% certainty.

2. Soft Voting (Weighted Probability Averaging):
In soft voting, each base model must output a calibrated class probability vector:
P_{M_k}(y = c | x)
The ensemble computes the weighted average predicted probability for each class across all models, and selects the class with the maximum aggregated score:

hat{y}_{soft} = argmax_c sum_{k=1}^B w_k * P_{M_k}(y = c | x)

Where w_k >= 0 are model weights (defaulting to uniform weights 1 / B).

3. Technical Comparison:
Soft voting consistently achieves higher classification accuracy and better calibration than hard voting because it preserves confidence information. For soft voting to succeed, all base classifiers must produce reasonably well-calibrated probabilities (e.g., Logistic Regression or Platt-scaled SVMs).

```python
from sklearn.ensemble import VotingClassifier
from sklearn.linear_model import LogisticRegression
from sklearn.ensemble import RandomForestClassifier
from sklearn.naive_bayes import GaussianNB

clf1 = LogisticRegression(random_state=42)
clf2 = RandomForestClassifier(n_estimators=100, random_state=42)
clf3 = GaussianNB()

# Hard Voting: Argmax of class counts
hard_ensemble = VotingClassifier(
    estimators=[('lr', clf1), ('rf', clf2), ('gnb', clf3)],
    voting='hard'
)

# Soft Voting: Argmax of sum of predicted probabilities (Recommended)
soft_ensemble = VotingClassifier(
    estimators=[('lr', clf1), ('rf', clf2), ('gnb', clf3)],
    voting='soft',
    weights=[1.0, 2.0, 1.0] # Optional: give more weight to high-performing models
)
```
