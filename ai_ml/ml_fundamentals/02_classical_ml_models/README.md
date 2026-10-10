# Module 02: Classical Machine Learning Models

## Table of Contents
1. Linear Regression: Foundations, OLS Derivation, and Diagnostics
2. Logistic Regression: Classification, Log-Loss, and Multi-Class Extensions
3. Decision Trees: Impurity Measures, Recursive Splitting, and Pruning
4. Random Forests: Bagging, Variance Reduction, and Feature Importance
5. Gradient Boosting Frameworks: Additive Modeling, XGBoost, LightGBM, and CatBoost
6. Support Vector Machines: Margin Maximization, Slack Formulations, and Kernel Methods
7. k-Nearest Neighbors: Metric-Based Instance Learning and Spatial Indexing
8. Naive Bayes: Probabilistic Independence, Smoothing, and Generative Modeling
9. Gradient Boosting Hyperparameter Reference
10. Ensemble Architectures: Voting, Blending, and Stacking
11. Model Selection Decision Framework
12. Runnable Code Implementations
    - 12.1 Linear Regression from Scratch via Normal Equation
    - 12.2 Logistic Regression on Real Tabular Data with scikit-learn
    - 12.3 Decision Tree Classifier and Text-Based Decision Rules
    - 12.4 Random Forest Classifier with MDI Feature Importance Plotting
    - 12.5 Gradient Boosting with XGBoost and Validation Early Stopping
    - 12.6 Support Vector Machine Kernel Boundary Comparison

---

## 1. Linear Regression: Foundations, OLS Derivation, and Diagnostics

Linear Regression models the conditional expectation of a continuous scalar target y given a vector of input features x in R^d.

```
Model formulation: y = w^T x + b + epsilon = sum_{j=1}^d w_j x_j + b + epsilon
```

For algebraic simplicity, let the feature vector include an augmented intercept term x_0 = 1, such that x = [1, x_1, ..., x_d]^T and parameter vector w = [b, w_1, ..., w_d]^T in R^{d+1}.

Given a dataset of N observations stacked in design matrix X in R^{N x (d+1)} and target vector y in R^N:

X = [ [1, x_{11}, ..., x_{1d}],
      [1, x_{21}, ..., x_{2d}],
      ...,
      [1, x_{N1}, ..., x_{Nd}] ]

### 1.1 Ordinary Least Squares (OLS) Derivation
The Ordinary Least Squares objective minimizes the Sum of Squared Residuals (SSR):

SSR(w) = sum_{i=1}^N (y_i - x_i^T w)^2 = ||y - Xw||_2^2 = (y - Xw)^T (y - Xw)

Expand the matrix quadratic product:

SSR(w) = (y^T - w^T X^T) (y - Xw)
       = y^T y - y^T X w - w^T X^T y + w^T X^T X w

Since y^T X w is a scalar, it equals its transpose (y^T X w)^T = w^T X^T y. Thus:

SSR(w) = y^T y - 2 w^T X^T y + w^T X^T X w

To find the critical point that minimizes SSR(w), compute the matrix gradient with respect to w and set it to the zero vector 0:

nabla_w SSR(w) = -2 X^T y + 2 X^T X w = 0

Dividing by 2 yields the **Normal Equations**:

X^T X w = X^T y

Assuming the Gram matrix X^T X is non-singular (full column rank d + 1, meaning no perfect multicollinearity and N >= d + 1), invert X^T X to obtain the unique analytical OLS estimator:

w* = (X^T X)^{-1} X^T y

When X^T X is ill-conditioned (singular or near-singular due to multicollinearity), a pseudo-inverse (Moore-Penrose SVD) is used, or L2 regularization (Ridge Regression) is applied:

w_{Ridge} = (X^T X + lambda I)^{-1} X^T y

### 1.2 Gradient Descent Alternative
When the feature dimension d is exceptionally large (e.g., d > 50,000), computing the matrix inverse (X^T X)^{-1} requires O(d^3) floating point operations, which becomes computationally prohibitive. In such regimes, iterative gradient descent minimizes the Mean Squared Error loss L(w) = (1 / (2N)) ||Xw - y||_2^2:

nabla_w L(w) = (1 / N) X^T (Xw - y)
w^{(t+1)} = w^{(t)} - alpha * (1 / N) X^T (Xw^{(t)} - y)

Each iteration requires only O(N * d) operations.

### 1.3 Core Classical Assumptions (Gauss-Markov Theorem)
Under the Gauss-Markov theorem, the OLS estimator w* is the Best Linear Unbiased Estimator (BLUE) if the following assumptions hold:
1. Linearity: The relationship between features X and target y is linear in parameters w.
2. Strict Exogeneity: E[epsilon | X] = 0. The error term has zero conditional mean given the features.
3. Homoscedasticity: Var(epsilon_i | X) = sigma^2 for all i. The variance of the residuals is constant across all feature values.
4. No Autocorrelation: Cov(epsilon_i, epsilon_j | X) = 0 for all i != j. Errors are uncorrelated.
5. No Perfect Multicollinearity: rank(X) = d + 1. No feature is an exact linear combination of other features.
6. Normality of Residuals (for hypothesis testing and p-values): epsilon ~ N(0, sigma^2 I).

### 1.4 Goodness of Fit: R^2 and Adjusted R^2
The Coefficient of Determination R^2 measures the proportion of total variance in y explained by the linear model:

R^2 = 1 - (SS_{res} / SS_{tot}) = 1 - ( sum_{i=1}^N (y_i - hat{y}_i)^2 / sum_{i=1}^N (y_i - bar{y})^2 )

R^2 has an inherent mathematical limitation: adding arbitrary additional features into X (even pure random noise) will never decrease R^2, and almost always increases it slightly because SS_{res} cannot increase under unconstrained optimization.

To penalize model complexity, the **Adjusted R^2** incorporates sample size N and parameter count p:

R^2_{adj} = 1 - [ ((1 - R^2)(N - 1)) / (N - p - 1) ]

Adjusted R^2 only increases if the newly added predictor improves model fit more than would be expected by random chance.

---

## 2. Logistic Regression: Classification, Log-Loss, and Multi-Class Extensions

Logistic regression adapts linear modeling to classification by mapping real-valued affine projections into valid probability distributions bounded within the open interval (0, 1).

### 2.1 The Sigmoid Link Function
Let z = w^T x + b denote the raw logit (log-odds). The logistic (sigmoid) function sigma(z) maps z in (-infinity, +infinity) to probability p in (0, 1):

sigma(z) = 1 / (1 + exp(-z)) = exp(z) / (1 + exp(z))

Key properties of the sigmoid function:
- Symmetry: 1 - sigma(z) = sigma(-z)
- Derivative: d sigma / dz = sigma(z) * (1 - sigma(z))
- Odds: p / (1 - p) = exp(w^T x + b)
- Log-Odds (Logit): log( p / (1 - p) ) = w^T x + b

Because the log-odds is a strictly linear combination of input features, the resulting decision boundary where P(y = 1 | x) = P(y = 0 | x) = 0.5 (logit z = 0) is a linear hyperplane in feature space: w^T x + b = 0.

### 2.2 Maximum Likelihood and Negative Log-Likelihood (Log-Loss)
For binary classification y_i in {0, 1}, treat each observation as an independent Bernoulli trial with parameter p_i = sigma(w^T x_i):

P(y_i | x_i; w) = (p_i)^{y_i} * (1 - p_i)^{1 - y_i}

The likelihood function over the independent dataset D is:

L(w) = prod_{i=1}^N (p_i)^{y_i} * (1 - p_i)^{1 - y_i}

Taking the natural logarithm yields the log-likelihood:

l(w) = sum_{i=1}^N [ y_i * log(p_i) + (1 - y_i) * log(1 - p_i) ]

Minimizing the negative log-likelihood (empirical log-loss / binary cross-entropy) over N samples:

J(w) = - (1 / N) * sum_{i=1}^N [ y_i * log(sigma(w^T x_i)) + (1 - y_i) * log(1 - sigma(w^T x_i)) ]

Because J(w) is strictly convex everywhere with respect to w, it has no suboptimal local minima; second-order optimization methods (such as Newton-Raphson / L-BFGS) converge reliably to the global minimum.

### 2.3 Regularization and the C Hyperparameter
In scikit-learn, logistic regression includes regularization by default. The objective is parameterized using inverse regularization strength C = 1 / lambda:

min_w C * sum_{i=1}^N L(y_i, f(x_i)) + (1 / 2) ||w||_2^2   (for L2 penalty)

- A small C (e.g., C = 0.01) implies strong regularization (high lambda), shrinking weights heavily toward zero to prevent overfitting.
- A large C (e.g., C = 1000) implies weak regularization (low lambda), allowing weights to fit training data closely.

### 2.4 Multi-Class Generalizations
1. One-vs-Rest (OvR / One-vs-All): For K classes, train K separate binary classifiers. Classifier k predicts whether a sample belongs to class k or to any other class. At inference, choose hat{y} = argmax_k sigma(w_k^T x).
2. Softmax Regression (Multinomial Logistic Regression): Directly generalizes the sigmoid to K mutually exclusive classes using the softmax link function:

P(y = k | x) = exp(w_k^T x) / sum_{j=1}^K exp(w_j^T x)

The loss function becomes Categorical Cross-Entropy:

J(W) = - (1 / N) * sum_{i=1}^N sum_{k=1}^K 1{y_i = k} * log(P(y = k | x_i))

---

## 3. Decision Trees: Impurity Measures, Recursive Splitting, and Pruning

Decision Trees are non-parametric hierarchical models that recursively partition feature space into axis-aligned hyper-rectangles.

```
                  [ Feature_1 <= 2.5 ]
                     /            \
                   Yes             No
                  /                  \
        [ Feature_2 <= 5.0 ]      [ Class B ]
           /            \
        Class A       Class B
```

### 3.1 Impurity Criteria: Gini Impurity and Shannon Entropy
At any node m containing training subset D_m with total samples N_m, let p_{mk} be the proportion of samples belonging to class k in {1, ..., K}:

p_{mk} = (1 / N_m) * sum_{x_i in D_m} 1{y_i = k}

1. Shannon Entropy: Measures the information-theoretic uncertainty in bits:

H(D_m) = - sum_{k=1}^K p_{mk} * log_2(p_{mk})

If a node is completely pure (all samples belong to one class), H = 0. If classes are uniformly distributed across K categories, entropy achieves its maximum H = log_2(K).

2. Gini Impurity: Measures the probability that a randomly chosen element from the set would be incorrectly labeled if it were randomly labeled according to the class distribution:

G(D_m) = 1 - sum_{k=1}^K p_{mk}^2 = sum_{k=1}^K p_{mk} * (1 - p_{mk})

Comparison: Gini impurity is computationally faster because it avoids expensive logarithmic calls. In practice, Gini and Entropy lead to nearly identical tree structures in over 98% of splits.

### 3.2 Splitting Algorithm and Information Gain
The Classification and Regression Tree (CART) algorithm employs a greedy, top-down recursive splitting approach. At each node m, it evaluates every candidate feature j and every candidate threshold theta to maximize **Information Gain** (or Impurity Reduction):

IG(D_m, j, theta) = Impurity(D_m) - [ (|D_L| / |D_m|) * Impurity(D_L) + (|D_R| / |D_m|) * Impurity(D_R) ]

Where:
- D_L = {x in D_m | x_j <= theta}
- D_R = {x in D_m | x_j > theta}

The split (j*, theta*) that maximizes IG is selected, creating two child nodes. This procedure repeats recursively on child nodes.

### 3.3 Stopping Criteria and Pruning Strategies
Unconstrained trees grow until every leaf is pure (H = 0), yielding training error = 0, but massive variance (severe overfitting).
- Pre-Pruning (Early Stopping): Halt recursion during tree construction if:
  - `max_depth` is reached.
  - `min_samples_split` is not met.
  - `min_samples_leaf` would be violated by the split.
  - `max_leaf_nodes` threshold is reached.
  - Information gain is below `min_impurity_decrease`.
- Post-Pruning (Cost-Complexity Pruning): Grow a full tree T_0, then prune back leaves to minimize a cost-complexity objective:

R_alpha(T) = R(T) + alpha * |T|

Where R(T) is misclassification error, |T| is the number of terminal leaves, and alpha >= 0 controls tree size penalty.

---

## 4. Random Forests: Bagging, Variance Reduction, and Feature Importance

Random Forests (Breiman, 2001) are an ensemble of de-correlated decision trees constructed via **Bootstrap Aggregating (Bagging)** and random feature sub-spacing.

### 4.1 Bagging and the Diversity Mechanism
Given a training dataset D of size N:
1. Row Bootstrapping: For each tree b in {1, ..., B}, draw a bootstrap sample D_b of size N uniformly at random *with replacement* from D.
   - The probability of an individual sample NOT being selected in N draws is:
     lim_{N -> infinity} (1 - (1/N))^N = 1 / e approx 0.368 (36.8%)
   - Approximately 63.2% of unique samples appear in each bootstrap sample; the remaining 36.8% are **Out-Of-Bag (OOB)** samples.
2. Feature Sub-spacing: When evaluating each split within tree b, consider only a random subset of m features chosen from the total d features:
   - For classification: standard convention is m = floor(sqrt(d)).
   - For regression: standard convention is m = floor(d / 3).

Why feature sub-spacing is critical:
If one predictor is exceptionally dominant, every standard bagged tree would choose that predictor for the primary root split, making all trees structurally correlated. Randomly restricting candidate features forces trees to explore alternative predictive paths, de-correlating their individual prediction errors.

### 4.2 Mathematical Mechanism of Variance Reduction
Consider an ensemble of B estimators, each having variance sigma^2, with pairwise correlation rho between any two trees:

Var( (1 / B) * sum_{b=1}^B T_b(x) ) = rho * sigma^2 + ((1 - rho) / B) * sigma^2

- As the number of trees B -> infinity, the second term ((1 - rho) / B) * sigma^2 approaches 0.
- The remaining variance is bounded by rho * sigma^2.
- By injecting randomness via feature sub-spacing, Random Forests minimize the correlation coefficient rho, driving overall ensemble variance lower without increasing individual tree bias.

### 4.3 Out-Of-Bag (OOB) Evaluation
Because 36.8% of training samples are withheld from each tree b during bootstrapping, each sample x_i is out-of-bag for approximately B / 3 trees. We evaluate x_i by aggregating predictions only from trees that did not include x_i in their training bootstrap. The resulting OOB score provides an unbiased estimate of generalization error without requiring an explicit validation split.

### 4.4 Feature Importance via Mean Decrease in Impurity (MDI)
Feature importance for feature j is computed by summing the total impurity reduction brought by all splits on feature j across all trees, normalized by total splits:

Importance(j) = (1 / B) * sum_{b=1}^B sum_{t in T_b, split(t)=j} Delta Impurity(t)

Caution: MDI exhibits a known statistical bias toward continuous features and categorical variables with high cardinality (many categories), because high-cardinality features offer more candidate split points, giving them greater opportunities to reduce impurity purely by chance.

---

## 5. Gradient Boosting Frameworks: Additive Modeling, XGBoost, LightGBM, and CatBoost

Gradient Boosting builds an ensemble of weak predictive models (typically shallow decision trees) sequentially in an additive manner.

### 5.1 Additive Sequential Residual Fitting
Let f_M(x) denote the final boosted ensemble of M trees:

f_M(x) = sum_{m=1}^M eta * h_m(x)

Where h_m(x) is the m-th weak learner, and eta in (0, 1] is the **learning rate (shrinkage factor)**.

At stage m, given the current ensemble prediction f_{m-1}(x), the algorithm seeks a new tree h_m(x) that minimizes total loss:

h_m = argmin_h sum_{i=1}^N L(y_i, f_{m-1}(x_i) + h(x_i))

Taking a first-order Taylor expansion of L around f_{m-1}(x_i):

L(y_i, f_{m-1}(x_i) + h(x_i)) approx L(y_i, f_{m-1}(x_i)) + [ partial L(y_i, f_{m-1}(x_i)) / partial f_{m-1}(x_i) ] * h(x_i)

To minimize this expression, the new tree h_m(x_i) should step in the direction of the negative gradient:

r_{im} = - [ partial L(y_i, f(x_i)) / partial f(x_i) ]_{f(x)=f_{m-1}(x)}

For Mean Squared Error L(y, f) = 0.5 * (y - f)^2, the negative gradient is simply the residual:
r_{im} = - [ -(y_i - f_{m-1}(x_i)) ] = y_i - f_{m-1}(x_i)

In general gradient boosting, each sequential tree fits the negative gradients (pseudo-residuals) of the loss function.

```
Stage 0: Base prediction f0(x) = mean(y)
Stage 1: Residuals r1 = y - f0(x) ---------> Train Tree 1 h1(x) on r1
Stage 2: Residuals r2 = y - (f0 + eta*h1) -> Train Tree 2 h2(x) on r2
...
Stage M: fM(x) = f0(x) + eta * h1(x) + eta * h2(x) + ... + eta * hM(x)
```

### 5.2 XGBoost (Extreme Gradient Boosting)
Chen & Guestrin (2016) extended classical gradient boosting with critical architectural and mathematical innovations:
1. Second-Order Taylor Expansion: XGBoost optimizes an objective using both first-order gradients g_i and second-order Hessian terms h_i:
   g_i = partial L / partial f_{m-1}(x_i),  h_i = partial^2 L / partial f_{m-1}(x_i)^2
2. Explicit Tree Regularization: The objective function directly penalizes tree complexity:
   Omega(h) = gamma * T + (1 / 2) * lambda * sum_{j=1}^T w_j^2
   Where T is the number of terminal leaves and w_j are leaf weights.
3. Optimal Leaf Weight Solution:
   w_j* = - [ sum_{i in I_j} g_i / (sum_{i in I_j} h_i + lambda) ]
4. Split Criterion:
   Gain = (1 / 2) * [ (G_L^2 / (H_L + lambda)) + (G_R^2 / (H_R + lambda)) - ((G_L + G_R)^2 / (H_L + H_R + lambda)) ] - gamma
5. Histogram Optimization (`tree_method='hist'`): Discretizes continuous features into binned integer containers (e.g., 256 bins), reducing split evaluation time from O(N * d) to O(n_bins * d).

### 5.3 LightGBM (Light Gradient Boosting Machine)
Developed by Microsoft (Ke et al., 2017), LightGBM introduces two algorithmic advances for massive scale:
1. Leaf-Wise (Best-First) Tree Growth: Unlike standard level-wise (depth-first) growth used by classical CART and early XGBoost, LightGBM chooses the leaf that yields the maximum delta loss reduction to split, regardless of depth balance. This achieves lower loss with fewer leaves, but requires setting `max_depth` to prevent overfitting on small data.
2. Gradient-based One-Side Sampling (GOSS): Instances with large gradients g_i contribute more to information gain calculation. GOSS retains all instances with large gradients and takes a random sample of instances with small gradients, weighting the small-gradient samples to maintain unbiased variance estimation.
3. Exclusive Feature Bundling (EFB): High-dimensional sparse features are often mutually exclusive (they rarely take non-zero values simultaneously). EFB bundles them into single composite features, reducing feature dimensionality.

### 5.4 CatBoost (Categorical Boosting)
Developed by Yandex (Prokhorenkova et al., 2018), CatBoost addresses two failure modes:
1. Target Leakage in Categorical Encoding: Standard target encoding computes the mean target of a category across the whole dataset, causing target leakage. CatBoost uses **Ordered Target Encoding**, where target statistics for sample i are computed strictly over samples preceding i in a random permutation of the data.
2. Prediction Shift via Ordered Boosting: In standard boosting, the gradient at sample i is calculated using a model trained on a dataset that includes sample i. CatBoost trains independent intermediate models on subsets of permutations to ensure residual estimation remains unbiased.

---

## 6. Support Vector Machines: Margin Maximization, Slack Formulations, and Kernel Methods

Support Vector Machines (SVM) find the optimal separating hyperplane that maximizes the geometric margin between two classes.

```
          x2
           ^            Support Vector
           |             /
           |       [+]  /   [+]
           |          [+]               Hyperplane: w^T x + b = 0
           |  -----------------------   Margin boundary: w^T x + b = +1
           |         /       /
           |        / Margin/ (2 / ||w||)
           |       /       /
           |  -----------------------   Margin boundary: w^T x + b = -1
           |    [-]       /
           |         [-] /
           |            Support Vector
           +-----------------------------------> x1
```

### 6.1 The Hard Margin Formulation
For linearly separable data where y_i in {-1, +1}, the separating hyperplane is w^T x + b = 0.
The geometric margin of the hyperplane relative to the dataset is 1 / ||w||_2. Maximizing the margin 1 / ||w|| is equivalent to minimizing (1 / 2) ||w||_2^2 subject to correct classification:

min_{w, b} (1 / 2) ||w||_2^2   subject to   y_i * (w^T x_i + b) >= 1,  for all i in {1, ..., N}

Observations that satisfy y_i * (w^T x_i + b) = 1 lie precisely on the margin boundaries; these critical data points are the **support vectors**. All other training points can be removed from the dataset without altering the resulting hyperplane.

### 6.2 The Soft Margin Formulation with Slack Variables (xi_i)
Real-world data is rarely linearly separable. The soft-margin SVM introduces slack variables xi_i >= 0 allowing samples to violate margin boundaries:

min_{w, b, xi} (1 / 2) ||w||_2^2 + C * sum_{i=1}^N xi_i

Subject to:
y_i * (w^T x_i + b) >= 1 - xi_i,   xi_i >= 0,   for all i in {1, ..., N}

- If xi_i = 0: Sample is classified correctly outside or on the margin boundary.
- If 0 < xi_i <= 1: Sample is classified correctly, but falls inside the margin.
- If xi_i > 1: Sample is misclassified on the wrong side of the hyperplane.

The hyperparameter C controls the tradeoff between margin width and classification violations:
- Large C: Severe penalty for slack violations. Prioritizes zero misclassifications, leading to a narrower margin (higher variance, risk of overfitting).
- Small C: Lenient penalty for violations. Prioritizes a wider margin, allowing training errors (higher bias, risk of underfitting).

### 6.3 The Dual Problem and the Kernel Trick
Using Lagrange multipliers alpha_i >= 0, the primal problem transforms into its Wolfe Dual:

max_alpha sum_{i=1}^N alpha_i - (1 / 2) * sum_{i=1}^N sum_{j=1}^N alpha_i alpha_j y_i y_j (x_i^T x_j)

Subject to: sum_{i=1}^N alpha_i y_i = 0,   0 <= alpha_i <= C

Notice that features appear exclusively as inner products: x_i^T x_j.

If the data is non-linearly separable in the original space R^d, we can project it to a higher-dimensional Hilbert space H via a mapping function phi(x). The dual requires computing <phi(x_i), phi(x_j)>.

The **Kernel Trick** replaces this inner product in high-dimensional space with a direct kernel function evaluation computed in the original low-dimensional space, avoiding explicit coordinate transformation:

K(x_i, x_j) = <phi(x_i), phi(x_j)>

Standard Kernel Functions:
1. Linear: K(x, z) = x^T z
2. Polynomial: K(x, z) = (gamma * x^T z + r)^d
3. Radial Basis Function (RBF / Gaussian):

K(x, z) = exp( - gamma * ||x - z||_2^2 )

The RBF kernel corresponds to an infinite-dimensional feature space! The hyperparameter gamma controls the influence radius of individual support vectors:
- Large gamma: The Gaussian bell is narrow; only points very close to a support vector are influenced (complex decision boundary, high variance).
- Small gamma: The Gaussian bell is wide; support vector influence spans broad regions (smoother decision boundary, high bias).

When SVM beats tree-based models:
SVMs excel in high-dimensional settings where the feature count d is large relative to sample size N (e.g., d > 10,000, N < 5,000), such as genomic microarrays, spectral analyses, and text embeddings. Trees struggle in such regimes due to the curse of dimensionality.

---

## 7. k-Nearest Neighbors: Metric-Based Instance Learning and Spatial Indexing

k-Nearest Neighbors (k-NN) is an instance-based lazy learner that postpones all computation until query time.

### 7.1 Mechanics
Given a query point x_q:
1. Compute the distance d(x_q, x_i) between x_q and all N training samples.
2. Identify the k closest instances: N_k(x_q).
3. Aggregate predictions:
   - Classification: Majority vote among the k neighbors:
     hat{y} = argmax_c sum_{i in N_k(x_q)} 1{y_i = c}
   - Regression: Arithmetic mean of neighbor responses:
     hat{y} = (1 / k) * sum_{i in N_k(x_q)} y_i

### 7.2 Distance Metrics
The choice of distance metric defines the geometry of neighborhood boundaries:
1. Euclidean Distance (L2 norm): d(x, z) = sqrt( sum_{j=1}^d (x_j - z_j)^2 )
2. Manhattan Distance (L1 norm): d(x, z) = sum_{j=1}^d |x_j - z_j|
3. Minkowski Distance (L_p norm): d(x, z) = ( sum_{j=1}^d |x_j - z_j|^p )^{1/p}
4. Cosine Distance: d(x, z) = 1 - [ (x^T z) / (||x||_2 ||z||_2) ]

All continuous features MUST be standardized before computing L1 or L2 distances. Otherwise, features with larger numeric scales (e.g., annual income in tens of thousands) will dominate features with smaller scales (e.g., age in tens), rendering smaller-scale features irrelevant.

### 7.3 Tuning the Neighborhood Size k
- k = 1: The decision boundary wraps tightly around every individual training point. Zero training error, but maximum variance (highly sensitive to label noise).
- k = N: The model predicts the majority class or dataset mean for every input query. Maximum bias, zero variance.
- Selection of k is tuned via cross-validation, typically choosing an odd integer for binary classification to eliminate tie votes.

### 7.4 The Curse of Dimensionality and Spatial Partitioning Trees
As feature dimensionality d increases, the volume of feature space grows exponentially (2^d). Data points become extremely sparse. In high-dimensional space:
lim_{d -> infinity} [ (dist_{max} - dist_{min}) / dist_{min} ] -> 0

The distance to the nearest neighbor approaches the distance to the farthest neighbor; all points become equidistant, breaking proximity-based inductive biases.

Computational acceleration:
- Brute Force Search: O(N * d) per query. Infeasible for large datasets.
- k-d Tree: Recursively partitions space along median values of alternating coordinate axes. Query complexity reduces to O(log N) for low dimensions (d < 20), but degrades to O(N * d) as d grows.
- Ball Tree: Partitions space into nested hyperspheres (balls). Better suited for moderate dimensions where geometric clustering exists.

---

## 8. Naive Bayes: Probabilistic Independence, Smoothing, and Generative Modeling

Naive Bayes is a generative classification algorithm based on Bayes' Theorem with an assumption of conditional feature independence.

### 8.1 Derivation via Bayes' Theorem
Given a feature vector x = [x_1, ..., x_d]^T, we seek the posterior probability of class y in {1, ..., K}:

P(y | x) = [ P(x | y) * P(y) ] / P(x) = [ P(x | y) * P(y) ] / [ sum_{c=1}^K P(x | c) * P(c) ]

By the chain rule of probability:
P(x_1, ..., x_d | y) = P(x_1 | y) * P(x_2 | x_1, y) * ... * P(x_d | x_1, ..., x_{d-1}, y)

Estimating full conditional dependencies requires sample sizes that grow exponentially with d. To make estimation tractable, the **Naive Independence Assumption** posits that features are conditionally independent given the class label:

P(x | y) = prod_{j=1}^d P(x_j | y)

Substituting this into Bayes' theorem yields the Naive Bayes classification rule:

hat{y} = argmax_y [ P(y) * prod_{j=1}^d P(x_j | y) ]

In logarithmic form (to prevent floating-point underflow):

hat{y} = argmax_y [ log P(y) + sum_{j=1}^d log P(x_j | y) ]

### 8.2 Variants by Feature Likelihood Distribution
1. Gaussian Naive Bayes: Used for continuous features. Models P(x_j | y) as a normal distribution parameterized by class-conditional mean mu_{yj} and variance sigma^2_{yj}:

P(x_j | y) = (1 / sqrt(2 pi sigma^2_{yj})) * exp( - ((x_j - mu_{yj})^2 / (2 sigma^2_{yj})) )

2. Multinomial Naive Bayes: Used for discrete word counts / token frequency histograms in text categorization.
3. Bernoulli Naive Bayes: Used for binary feature indicators (e.g., whether a word appears or does not appear in a document).

### 8.3 Laplace (Additive) Smoothing
In discrete models (Multinomial/Bernoulli), if word w never appeared with class y in the training set, the maximum likelihood estimate P(w | y) = 0. Because probabilities are multiplied, a single zero probability forces the entire posterior to zero:

P(x | y) = 0 * prod_{j != k} P(x_j | y) = 0

To eliminate this zero-frequency issue, **Laplace Smoothing** adds pseudo-counts (alpha >= 1, typically alpha = 1):

P(w_j | y) = (count(w_j, y) + alpha) / (sum_{w'} count(w', y) + alpha * |V|)

Where |V| is the total vocabulary size.

### 8.4 Why Naive Bayes Works Despite the Independence Assumption
In reality, features in tabular and text datasets are almost never strictly independent. Yet Naive Bayes remains competitive. Why?
Classification accuracy depends solely on ranking class posteriors (finding the argmax), NOT on accurate estimation of the underlying posterior probabilities. Even if the probability estimates are poorly calibrated (biased toward 0 or 1), the ranking of the classes remains correct as long as the true class maintains the highest relative probability.

---

## 9. Gradient Boosting Hyperparameter Reference

Tuning gradient boosted decision trees (XGBoost, LightGBM, CatBoost) requires managing parameter interactions to balance learning rate, depth, and regularization.

| Parameter | Recommended Default Range | Mechanistic Function and Tuning Strategy |
| :--- | :--- | :--- |
| `n_estimators` | 100 - 3000 | Number of sequential boosting rounds. Do not tune in isolation; set high (e.g. 2000) and pair with early stopping based on holdout validation loss. |
| `learning_rate` (eta) | 0.01 - 0.1 | Shrinkage step size scaling each tree's contribution. Lower values prevent overfitting and yield better generalization, but require proportionally more `n_estimators`. |
| `max_depth` | 3 - 8 | Maximum depth of individual decision trees. Shallow trees (3-6) capture low-order interactions and prevent overfitting. LightGBM uses `num_leaves` instead (default 31). |
| `subsample` | 0.6 - 0.9 | Fraction of training rows randomly sampled for each tree. Introduces stochastic bagging behavior; reduces variance. Values < 1.0 accelerate training. |
| `colsample_bytree` | 0.6 - 0.9 | Fraction of columns (features) sampled per tree. De-correlates trees similarly to Random Forests; highly effective when features are correlated. |
| `min_child_weight` | 1 - 10 | Minimum sum of instance Hessian (second-order gradient) weights required in a child leaf. Prevents tree from partitioning down to tiny, noisy leaf subsets. |
| `reg_alpha` (L1) | 0.0 - 10.0 | L1 regularization on leaf weights. Encourages leaf weights toward zero; useful for feature selection on high-dimensional sparse inputs. |
| `reg_lambda` (L2) | 1.0 - 20.0 | L2 regularization on leaf weights. Prevents extreme leaf prediction magnitudes; stabilizes updates when sample size per leaf is small. |

---

## 10. Ensemble Architectures: Voting, Blending, and Stacking

Ensemble learning combines predictions from multiple diverse base estimators to achieve superior predictive accuracy and lower variance than any individual component.

```
+-------------------------------------------------------------------------+
| Stacking Meta-Learner Architecture                                      |
|                                                                         |
|                +---------------------------------------+                |
|                |            Training Data              |                |
|                +---------------------------------------+                |
|                   /                 |               \                   |
|                  v                  v                v                  |
|          +--------------+   +--------------+   +--------------+         |
|          | Base Model 1 |   | Base Model 2 |   | Base Model 3 |         |
|          | (e.g. GBDT)  |   | (e.g. SVM)   |   | (e.g. RF)    |         |
|          +--------------+   +--------------+   +--------------+         |
|                  \                  |                /                  |
|       Out-Of-Fold \  Out-Of-Fold    |   Out-Of-Fold /                   |
|       Preds Z1     \ Preds Z2       |  Preds Z3    /                    |
|                     v               v             v                     |
|                +---------------------------------------+                |
|                |   Meta-Feature Matrix Z = [Z1, Z2, Z3]|                |
|                +---------------------------------------+                |
|                                     |                                   |
|                                     v                                   |
|                +---------------------------------------+                |
|                |      Meta-Learner (Logistic Regr)     |                |
|                +---------------------------------------+                |
|                                     |                                   |
|                                     v                                   |
|                               Final Output                              |
+-------------------------------------------------------------------------+
```

### 10.1 Voting Classifiers
1. Hard Voting: Majority rule voting. Each model outputs a discrete class prediction c. The ensemble selects the class that received the most votes:
   hat{y} = mode(M_1(x), M_2(x), ..., M_K(x))
2. Soft Voting: Argmax over sum of predicted probabilities. Each model outputs a calibrated probability vector p_k. Soft voting computes the weighted average of probabilities:
   hat{y} = argmax_c sum_{k=1}^K w_k * P_{M_k}(y = c | x)
Soft voting generally outperforms hard voting because it weights confident predictions more heavily than marginal ones.

### 10.2 Blending
A simple stacking approach that avoids out-of-fold iterations:
1. Split the training data into two partitions: Train_Base (e.g. 70%) and Holdout_Blend (e.g. 30%).
2. Train all base models on Train_Base.
3. Generate predictions from all base models on Holdout_Blend.
4. Train a meta-learner (e.g., Logistic Regression or Elastic Net) using the base models' holdout predictions as features and the true labels of Holdout_Blend as targets.
- Drawback: Information is sacrificed because base models only see 70% of the training data.

### 10.3 Stacking (Stacked Generalization)
Wolpert (1992) resolved the data loss problem of blending by generating meta-features via **k-Fold Out-Of-Fold (OOF)** predictions:
1. Divide the training set D into k folds.
2. For each base model M:
   - For each fold i in {1, ..., k}:
     - Train M on the other k - 1 folds.
     - Predict on fold i.
   - Concatenate all k holdout predictions into an N-length column vector z_M.
3. Construct meta-feature matrix Z = [z_1, z_2, ..., z_M].
4. Train the meta-learner on Z with the original labels y.
5. Retrain all base models on the entire dataset D for deployment.

Why ensembles work: Condorcet's Jury Theorem
If individual base classifiers have an error rate p < 0.5 and their errors are **uncorrelated**, the probability that a majority vote of K independent classifiers is wrong decays exponentially toward zero as K increases.

---

## 11. Model Selection Decision Framework

Selecting the appropriate machine learning algorithm requires evaluating trade-offs across dataset dimensions, inference latency, interpretability requirements, and structural characteristics.

| Scenario / Constraints | Recommended Algorithm Family | Primary Technical Rationale |
| :--- | :--- | :--- |
| Tabular data, tabular benchmarks, maximum predictive accuracy | Gradient Boosted Trees (XGBoost, LightGBM, CatBoost) | Dominates tabular benchmarks; naturally handles missing values, mixed scales, non-linearities, and interactions. |
| Strict regulatory compliance, credit scoring, legal interpretability | Logistic Regression, Constrained Linear Models, EBMs | Coefficients represent direct marginal log-odds; fully auditable and monotonic. |
| High-dimensional sparse text / document classification | Linear SVM, Multinomial Naive Bayes, Logistic Regression | Linear decision boundaries scale well to 100,000+ sparse vocabulary tokens without severe overfitting. |
| Small sample size (N < 2,000), continuous features, non-linear boundary | Support Vector Machines (SVM with RBF Kernel) | Maximum margin formulation provides strong regularization against overfitting on small samples. |
| Fast baseline prototyping with minimal preprocessing required | Random Forest | Robust to unscaled data, outliers, and monotonic transformations; virtually impossible to overfit via `n_estimators`. |
| Extreme real-time inference latency budget (< 0.5 milliseconds) | Linear / Logistic Regression with feature hashing | Inference is a single dot product w^T x, requiring microsecond execution on standard CPUs. |

---

## 12. Runnable Code Implementations

The following self-contained Python scripts demonstrate classical machine learning models using NumPy, scikit-learn, XGBoost, and Matplotlib.

### 12.1 Linear Regression from Scratch via Normal Equation
This script implements Ordinary Least Squares using the analytical Normal Equation w = (X^T X)^{-1} X^T y and compares results against scikit-learn.

```python
import numpy as np
from sklearn.linear_model import LinearRegression

def run_ols_from_scratch():
    # 1. Synthesize regression dataset: y = 3.5*x1 - 2.0*x2 + 5.0 + noise
    np.random.seed(42)
    N = 100
    X_raw = np.random.uniform(-3, 3, size=(N, 2))
    true_weights = np.array([3.5, -2.0])
    true_intercept = 5.0
    y = np.dot(X_raw, true_weights) + true_intercept + np.random.normal(0, 0.5, size=N)

    # 2. Add bias column (x0 = 1) for the intercept term
    X_augmented = np.hstack([np.ones((N, 1)), X_raw])

    # 3. Solve Normal Equation: w* = (X^T X)^(-1) X^T y
    XT_X = np.dot(X_augmented.T, X_augmented)
    XT_y = np.dot(X_augmented.T, y)
    w_star = np.linalg.solve(XT_X, XT_y)

    b_scratch = w_star[0]
    w_scratch = w_star[1:]

    # 4. Compare with scikit-learn implementation
    sklearn_reg = LinearRegression().fit(X_raw, y)

    print("--- OLS Parameter Verification ---")
    print(f"Ground Truth: Intercept = {true_intercept:.4f}, Weights = {true_weights}")
    print(f"Scratch Soln: Intercept = {b_scratch:.4f}, Weights = {w_scratch}")
    print(f"Sklearn Soln: Intercept = {sklearn_reg.intercept_:.4f}, Weights = {sklearn_reg.coef_}")

    # Verify predictions match within floating point precision
    y_pred_scratch = np.dot(X_augmented, w_star)
    y_pred_sklearn = sklearn_reg.predict(X_raw)
    np.testing.assert_allclose(y_pred_scratch, y_pred_sklearn, rtol=1e-5)
    print("Verification Successful: Scratch Normal Equation matches scikit-learn exactly.")

if __name__ == "__main__":
    run_ols_from_scratch()
```

### 12.2 Logistic Regression on Real Tabular Data with scikit-learn
This script trains a regularized logistic regression model on the Breast Cancer Wisconsin dataset, inspecting coefficients and odds ratios.

```python
import numpy as np
import pandas as pd
from sklearn.datasets import load_breast_cancer
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import classification_report, roc_auc_score

def run_logistic_regression_tabular():
    data = load_breast_cancer()
    X, y = data.data, data.target
    feature_names = data.feature_names

    X_train, X_test, y_train, y_test = train_test_split(
        X, y, test_size=0.2, stratify=y, random_state=42
    )

    scaler = StandardScaler()
    X_train_scaled = scaler.fit_transform(X_train)
    X_test_scaled = scaler.transform(X_test)

    # Train L2 regularized logistic regression (C=1.0)
    clf = LogisticRegression(penalty='l2', C=1.0, solver='lbfgs', max_iter=1000, random_state=42)
    clf.fit(X_train_scaled, y_train)

    y_pred = clf.predict(X_test_scaled)
    y_prob = clf.predict_proba(X_test_scaled)[:, 1]

    print("--- Logistic Regression Evaluation ---")
    print(f"Test ROC-AUC: {roc_auc_score(y_test, y_prob):.4f}")
    print("\nClassification Report:")
    print(classification_report(y_test, y_pred, target_names=data.target_names))

    # Feature Importance via Log-Odds Ratios
    coef_df = pd.DataFrame({
        'Feature': feature_names,
        'Coefficient': clf.coef_[0],
        'Odds_Ratio': np.exp(clf.coef_[0])
    }).sort_values(by='Coefficient', ascending=False)

    print("\nTop 5 Predictors Increasing Likelihood of Benign Class:")
    print(coef_df.head(5).to_string(index=False))

if __name__ == "__main__":
    run_logistic_regression_tabular()
```

### 12.3 Decision Tree Classifier and Text-Based Decision Rules
This script builds a decision tree with cost-complexity pruning and displays the learned hierarchical rules.

```python
from sklearn.datasets import load_iris
from sklearn.tree import DecisionTreeClassifier, export_text
from sklearn.model_selection import train_test_split

def run_decision_tree_demo():
    iris = load_iris()
    X, y = iris.data, iris.target

    X_train, X_test, y_train, y_test = train_test_split(
        X, y, test_size=0.3, random_state=42, stratify=y
    )

    # Train CART tree with depth constraint
    dt = DecisionTreeClassifier(
        criterion='gini',
        max_depth=3,
        min_samples_leaf=3,
        random_state=42
    )
    dt.fit(X_train, y_train)

    train_acc = dt.score(X_train, y_train)
    test_acc = dt.score(X_test, y_test)

    print(f"--- Decision Tree Results ---")
    print(f"Train Accuracy: {train_acc:.4f} | Test Accuracy: {test_acc:.4f}")
    print("\nLearned Tree Structure:")
    tree_rules = export_text(dt, feature_names=list(iris.feature_names))
    print(tree_rules)

if __name__ == "__main__":
    run_decision_tree_demo()
```

### 12.4 Random Forest Classifier with MDI Feature Importance Plotting
This script trains a Random Forest ensemble, computes Out-Of-Bag (OOB) score, and plots feature importance.

```python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.datasets import make_classification
from sklearn.ensemble import RandomForestClassifier

def run_random_forest_demo():
    # Synthesize dataset with informative and redundant features
    X, y = make_classification(
        n_samples=1500,
        n_features=15,
        n_informative=6,
        n_redundant=4,
        random_state=42
    )

    # Train Random Forest with OOB scoring enabled
    rf = RandomForestClassifier(
        n_estimators=200,
        max_depth=8,
        max_features='sqrt',
        oob_score=True,
        n_jobs=-1,
        random_state=42
    )
    rf.fit(X, y)

    print(f"--- Random Forest Results ---")
    print(f"Out-of-Bag (OOB) Accuracy: {rf.oob_score_:.4f}")

    # Extract Mean Decrease in Impurity (MDI) feature importances
    importances = rf.feature_importances_
    indices = np.argsort(importances)[::-1]

    plt.figure(figsize=(10, 5))
    plt.title("Random Forest MDI Feature Importances")
    plt.bar(range(X.shape[1]), importances[indices], align="center", color="steelblue")
    plt.xticks(range(X.shape[1]), [f"Feat_{i}" for i in indices], rotation=45)
    plt.xlim([-1, X.shape[1]])
    plt.ylabel("Normalized Importance (Gini Impurity Reduction)")
    plt.tight_layout()
    plt.savefig("random_forest_importance.png", dpi=150)
    plt.close()
    print("Feature importance visualization saved to random_forest_importance.png")

if __name__ == "__main__":
    run_random_forest_demo()
```

### 12.5 Gradient Boosting with XGBoost and Validation Early Stopping
This script builds an XGBoost classifier, monitors evaluation metric loss across boosting rounds, and applies early stopping.

```python
import xgboost as xgb
from sklearn.datasets import make_classification
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score, roc_auc_score

def run_xgboost_early_stopping():
    X, y = make_classification(
        n_samples=3000,
        n_features=25,
        n_informative=15,
        random_state=42
    )

    X_train, X_val, y_train, y_val = train_test_split(
        X, y, test_size=0.25, random_state=42, stratify=y
    )

    # Configure XGBoost Classifier with regularization parameters
    model = xgb.XGBClassifier(
        n_estimators=1000,
        learning_rate=0.03,
        max_depth=4,
        subsample=0.8,
        colsample_bytree=0.8,
        reg_alpha=0.1,
        reg_lambda=1.5,
        eval_metric="logloss",
        early_stopping_rounds=30,
        random_state=42
    )

    # Train with early stopping monitoring holdout validation set
    model.fit(
        X_train, y_train,
        eval_set=[(X_train, y_train), (X_val, y_val)],
        verbose=False
    )

    best_iteration = model.best_iteration
    val_probs = model.predict_proba(X_val)[:, 1]
    val_preds = model.predict(X_val)

    print(f"--- XGBoost Early Stopping Results ---")
    print(f"Best Boosting Round: {best_iteration} (Halted before 1000 trees)")
    print(f"Validation ROC-AUC:  {roc_auc_score(y_val, val_probs):.4f}")
    print(f"Validation Accuracy: {accuracy_score(y_val, val_preds):.4f}")

if __name__ == "__main__":
    run_xgboost_early_stopping()
```

### 12.6 Support Vector Machine Kernel Boundary Comparison
This script compares Linear, Polynomial, and RBF kernels on a non-linear synthetic dataset.

```python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.datasets import make_moons
from sklearn.svm import SVC

def run_svm_kernel_comparison():
    # Synthesize two interleaving half circles (non-linear manifold)
    X, y = make_moons(n_samples=200, noise=0.2, random_state=42)

    kernels = ['linear', 'poly', 'rbf']
    models = {
        'Linear': SVC(kernel='linear', C=1.0),
        'Polynomial (deg=3)': SVC(kernel='poly', degree=3, C=1.0),
        'RBF (gamma=1.0)': SVC(kernel='rbf', gamma=1.0, C=1.0)
    }

    # Setup meshgrid for decision boundary contours
    x_min, x_max = X[:, 0].min() - 0.5, X[:, 0].max() + 0.5
    y_min, y_max = X[:, 1].min() - 0.5, X[:, 1].max() + 0.5
    xx, yy = np.meshgrid(np.linspace(x_min, x_max, 200), np.linspace(y_min, y_max, 200))

    plt.figure(figsize=(15, 4))

    for idx, (name, clf) in enumerate(models.items(), 1):
        clf.fit(X, y)
        Z = clf.predict(np.c_[xx.ravel(), yy.ravel()])
        Z = Z.reshape(xx.shape)

        plt.subplot(1, 3, idx)
        plt.contourf(xx, yy, Z, alpha=0.3, cmap=plt.cm.coolwarm)
        plt.scatter(X[:, 0], X[:, 1], c=y, cmap=plt.cm.coolwarm, edgecolors='k', s=30)
        
        # Highlight support vectors
        sv = clf.support_vectors_
        plt.scatter(sv[:, 0], sv[:, 1], s=80, facecolors='none', edgecolors='black', linewidths=1.2, label='Support Vectors')
        plt.title(f"{name}\nSupport Vectors: {len(sv)}")
        plt.legend(loc='lower right')

    plt.tight_layout()
    plt.savefig("svm_kernel_boundaries.png", dpi=150)
    plt.close()
    print("SVM kernel boundary comparison saved to svm_kernel_boundaries.png")

if __name__ == "__main__":
    run_svm_kernel_comparison()
```
