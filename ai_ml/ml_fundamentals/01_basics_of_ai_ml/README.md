# Module 01: Basics of Artificial Intelligence and Machine Learning

## Table of Contents
1. AI vs ML vs DL vs Generative AI
2. Types of Machine Learning
3. The End-to-End Machine Learning Workflow
4. Hypothesis Space and Inductive Bias
5. The Bias-Variance Tradeoff: Mathematical Decomposition
6. Overfitting and Underfitting in Practice
7. Train, Validation, and Test Partitioning
8. Cross-Validation Methodologies
9. Regularization: L1, L2, Elastic Net, and Dropout
10. The No Free Lunch Theorem
11. Foundations of Reinforcement Learning
12. Loss Functions: Formulation and Gradient Behavior
13. Gradient Descent Optimization Variants
14. Practical Data Partitioning and Small Dataset Strategy
15. Runnable Code Implementations
    - 15.1 Polynomial Regression and Complexity Analysis
    - 15.2 k-Fold Cross-Validation Pipeline with scikit-learn
    - 15.3 Empirical Bias-Variance Decomposition
    - 15.4 Stratified Splitting and Leak-Free Preprocessing

---

## 1. AI vs ML vs DL vs Generative AI

The computational spectrum spanning automated reasoning encompasses distinct hierarchical paradigms. Understanding the technical boundaries separating these tiers prevents conceptual conflation and guides appropriate architectural selection.

```
+---------------------------------------------------------------+
| Artificial Intelligence (AI)                                  |
|   Rule-based expert systems, heuristic search, logic solvers  |
|  +---------------------------------------------------------+  |
|  | Machine Learning (ML)                                   |  |
|  |   Statistical learning, parametric & non-parametric     |  |
|  |  +---------------------------------------------------+  |  |
|  |  | Deep Learning (DL)                                |  |  |
|  |  |   Hierarchical neural representations             |  |  |
|  |  |  +---------------------------------------------+  |  |  |
|  |  |  | Generative AI (GenAI)                       |  |  |  |
|  |  |  |   Distribution modeling: p(x) or p(x|y)     |  |  |  |
|  |  |  +---------------------------------------------+  |  |  |
|  |  +---------------------------------------------------+  |  |
|  +---------------------------------------------------------+  |
+---------------------------------------------------------------+
```

### Artificial Intelligence (AI)
Artificial Intelligence is the broad umbrella discipline focused on constructing agents capable of performing tasks that typically demand human cognitive ability. Historically, AI relied heavily on symbolic computing, propositional logic, knowledge bases, and deterministic heuristic search algorithms such as A* pathfinding, minimax alpha-beta pruning, and rule-based expert systems (e.g., MYCIN).
- Distinguishing characteristic: Behavior is determined by explicitly programmed rules, ontologies, and search heuristics without requiring statistical parameter estimation from historical data.
- Concrete example: The Deep Blue chess engine (1997), which combined tree search algorithms with hand-crafted board evaluation heuristics.

### Machine Learning (ML)
Machine Learning is a subset of AI defined formally by Tom Mitchell (1997): "A computer program is said to learn from experience E with respect to some class of tasks T and performance measure P, if its performance at tasks in T, as measured by P, improves with experience E." Instead of hand-coding decision branches, ML algorithms optimize parameter vectors theta of a model family f(x; theta) using optimization criteria over sample datasets.
- Distinguishing characteristic: Decision boundaries and mapping functions are learned statistically from empirical data distributions rather than programmed deterministically.
- Concrete example: An elastic net logistic regression model predicting hospital readmission probability from demographic and clinical tabular variables.

### Deep Learning (DL)
Deep Learning is a specialized subfield of ML centered on artificial neural networks possessing multiple sequential hidden processing layers. Traditional ML requires manual feature engineering, where domain experts extract representations (e.g., SIFT, HOG, Fourier features). Deep learning automates representation learning: lower layers extract low-level spatial or temporal primitives (e.g., edges, frequencies), intermediate layers compose structural primitives (e.g., textures, phonemes), and higher layers form semantic abstractions (e.g., object parts, whole words).
- Distinguishing characteristic: End-to-end representation learning via backpropagation and differentiable computational graphs, bypassing manual feature extraction pipelines.
- Concrete example: ResNet-50 classifying radiographs into diagnostic categories directly from raw pixel intensity arrays.

### Generative AI (GenAI)
Generative AI comprises deep probabilistic architectures designed to model the underlying probability distribution p(x) of high-dimensional data, or the conditional distribution p(x|c) given a conditioning signal c. Contrast this with discriminative modeling, which models the conditional probability p(y|x) of a discrete class or continuous target given input features. Generative models can sample synthetic instances that reside on the learned data manifold.
- Distinguishing characteristic: Synthesis of novel, high-dimensional artifacts (text, continuous audio, photorealistic imagery, protein structures) by sampling from learned distributions using architectures like Diffusion Models, Generative Adversarial Networks (GANs), Variational Autoencoders (VAEs), and Autoregressive Transformers.
- Concrete example: A decoder-only autoregressive transformer predicting p(w_t | w_1, ..., w_{t-1}) over a vocabulary of tokens to generate coherent analytical prose.

---

## 2. Types of Machine Learning

Machine learning paradigms are categorized by the operational nature of their feedback signal, optimization target, and interaction dynamic with the environment.

### 2.1 Supervised Learning
Supervised learning operates on a dataset D = {(x_i, y_i)}_{i=1}^N drawn identically and independently (i.i.d.) from a joint distribution P(X, Y). The objective is to estimate a mapping function f: X -> Y that minimizes an expected loss (risk) function:

R(f) = E_{(X,Y) ~ P}[L(f(X), Y)]

Since the true joint distribution P(X, Y) is unknown, the empirical risk is minimized instead:

R_{emp}(f) = (1 / N) * sum_{i=1}^N L(f(x_i), y_i)

- Sub-tasks:
  - Regression: The target space Y is continuous (Y in R^d). Example: Predicting continuous property appraisal value given structural, geographic, and macro-economic features.
  - Classification: The target space Y is categorical (Y in {0, 1} for binary, or Y in {1, ..., K} for multiclass). Example: Flagging fraudulent credit card transactions given transaction metadata and historical customer behavior embeddings.

### 2.2 Unsupervised Learning
Unsupervised learning operates on unlabelled datasets D = {x_i}_{i=1}^N drawn from marginal distribution P(X). The goal is to discover latent geometric structure, probability density, low-dimensional manifolds, or cluster memberships within the feature space without explicit supervisory targets.

- Sub-tasks:
  - Density Estimation: Approximating the continuous generative distribution p(x) using Gaussian Mixture Models (GMMs) or Kernel Density Estimation (KDE).
  - Clustering: Partitioning observations into distinct subsets such that intra-cluster variance is minimized and inter-cluster separation is maximized (e.g., k-Means, DBSCAN, Hierarchical Clustering). Example: Customer behavioral segmentation for targeted cohort retention strategies.
  - Dimensionality Reduction: Mapping data from high-dimensional space R^D to low-dimensional space R^d (where d << D) while preserving maximal variance (Principal Component Analysis) or local neighborhood topologies (t-SNE, UMAP). Example: Compacting thousands of gene expression variables to two visual dimensions for cancer subgroup inspection.

### 2.3 Self-Supervised Learning
Self-supervised learning (SSL) bridges unsupervised data abundance with supervised gradient optimization mechanics. In SSL, training signals (pseudo-labels) are automatically derived from the intrinsic structural properties of unlabeled data without human annotation. The model solves a pretext task, learning robust semantic representations transferrable to downstream target tasks via fine-tuning.

- Core Pretext Paradigms:
  - Masked Language / Image Modeling: Corrupting subsets of input tokens or image patches and training an encoder-decoder to reconstruct the masked components (e.g., BERT predicting masked words, Masked Autoencoders reconstructing occluded pixel patches).
  - Contrastive Learning: Pulling representations of semantically identical samples (positive pairs, generated via data augmentations such as cropping and jittering) together in embedding space while pushing representations of distinct samples (negative pairs) apart via InfoNCE loss:

L_{InfoNCE} = -log [ exp(sim(z_i, z_j) / tau) / sum_k exp(sim(z_i, z_k) / tau) ]

- Concrete example: Pre-training a vision backbone on millions of unannotated medical CT scans using SimCLR contrastive pairs, then fine-tuning on 100 annotated rare disease samples.

### 2.4 Reinforcement Learning (RL)
Reinforcement Learning models the interaction between an autonomous decision-making agent and an external, stochastic environment formalized as a Markov Decision Process (MDP). Unlike supervised learning, there is no supervisor providing optimal labels; instead, the agent receives evaluative scalar rewards through trial-and-error trajectory exploration.

- Distinguishing characteristics:
  - Closed feedback loop: The agent's actions alter the future environmental state distribution.
  - Delayed reward attribution: An action taken at time t may only produce an observable reward signal at time t + k.
  - Exploration vs. exploitation tradeoff: Balancing the pursuit of known high-reward actions with the exploration of untried actions that may yield higher returns.
- Concrete example: Optimizing real-time cooling distribution and power consumption in enterprise data centers using Deep Q-Networks.

---

## 3. The End-to-End Machine Learning Workflow

A production-grade machine learning system requires disciplined execution across sequential stages. Failure at early stages propagates compounding errors downstream.

```
+---------------+     +-----------------+     +-----------------------+
| 1. Problem    | --> | 2. Data         | --> | 3. Exploratory Data   |
|    Framing    |     |    Acquisition  |     |    Analysis (EDA)     |
+---------------+     +-----------------+     +-----------------------+
                                                          |
                                                          v
+---------------+     +-----------------+     +-----------------------+
| 6. Training & | <-- | 5. Model        | <-- | 4. Feature            |
|    Validation |     |    Architecture |     |    Engineering        |
+---------------+     +-----------------+     +-----------------------+
        |
        v
+---------------+     +-----------------+     +-----------------------+
| 7. Model      | --> | 8. Production   | --> | 9. Continuous Drift   |
|    Evaluation |     |    Deployment   |     |    Monitoring         |
+---------------+     +-----------------+     +-----------------------+
```

1. Problem Framing:
   Translating an operational objective into a rigorous mathematical formulation. Determining whether the problem is regression, classification, ranking, or density estimation; identifying primary performance metrics (e.g., Log-Loss, F-beta, Expected Value); and establishing non-functional latency and compute constraints.

2. Data Collection and Ingestion:
   Aggregating raw signals from databases, distributed event logs, external APIs, and hardware telemetry. Establishing data provenance, versioning raw artifacts, and verifying schema consistency.

3. Exploratory Data Analysis (EDA):
   Characterizing empirical distributions, computing summary statistics, inspecting missingness patterns (MCAR, MAR, MNAR), uncovering collinear relationships, and detecting distributional anomalies or skewness.

4. Feature Engineering and Transformation:
   Imputing missing values using statistically grounded estimators, encoding categorical topologies (one-hot, ordinal, target-based), normalizing continuous variables (standard scaling, min-max, robust quantile transforms), and engineering interaction terms based on domain mechanics. All transform parameters must be learned strictly on training splits.

5. Model Architecture Selection:
   Selecting candidate model families (e.g., regularized linear models, tree-based ensembles, neural architectures) whose inductive biases match the problem's dimensional profile, tabular or perceptual structure, and interpretability constraints.

6. Training and Hyperparameter Optimization:
   Minimizing empirical loss over training partitions using numerical optimization (e.g., L-BFGS, AdamW, Tree-structured Parzen Estimators) while tuning regularization hyperparameters over independent validation splits.

7. Model Evaluation and Verification:
   Assessing generalization capability on a strictly isolated test set using domain-aligned evaluation metrics, fairness metrics across demographic slices, calibration curves, and adversarial robustness stress tests.

8. Production Deployment:
   Serializing model binaries (ONNX, TorchScript), embedding them within high-throughput inference services (gRPC, REST), optimizing execution via tensor compilers, and managing canary rollouts.

9. Continuous Monitoring and Drift Detection:
   Tracking data drift (shifts in P(X)), concept drift (shifts in P(Y|X)), and prediction drift (shifts in P(hat{Y})) using statistical divergence metrics (Population Stability Index, Kolmogorov-Smirnov test). Triggering automated retraining when performance decays.

---

## 4. Hypothesis Space and Inductive Bias

### 4.1 The Hypothesis Space
Let X denote the input domain and Y the output domain. The set of all possible mathematical functions mapping X to Y is denoted by Y^X. This set is unimaginably vast; for a binary classification task over n boolean variables, there are 2^n possible inputs and 2^{2^n} distinct candidate functions.

The hypothesis space H is the restricted subset of functions H subset Y^X that a specific learning algorithm is capable of considering and searching over.
- In Ordinary Least Squares regression, H is strictly the set of all linear combinations: H = {f(x) = w^T x + b | w in R^d, b in R}.
- In a Decision Tree of maximum depth 3, H is the set of all axis-aligned piecewise constant orthogonal hyperplanes with at most 8 terminal leaf regions.
- In a Multi-Layer Perceptron with specified layer widths and activation functions, H is the class of continuous compositions parameterized by the network weights.

If the true function f* that generated the physical phenomenon does not belong to H, the model incurs unavoidable approximation error (representation error), regardless of training dataset size.

### 4.2 Inductive Bias
Because an infinite number of functions can perfectly fit any finite training dataset, a learning algorithm cannot generalize to unseen instances without prior assumptions about the nature of the target function. The set of assumptions an algorithm employs to prioritize one hypothesis over another—independent of the observed data—is known as its **inductive bias**.

Without inductive bias, an algorithm would treat every unseen input as entirely random, having zero predictive capability outside the training set. Inductive bias is therefore the essential engine of generalization.

| Model Family | Core Inductive Bias | What it Cannot Easily Represent |
| :--- | :--- | :--- |
| Linear / Logistic Regression | Target response varies linearly with input features; additive feature effects | Highly non-linear, non-monotonic interactions without explicit feature transforms |
| Decision Trees | Target function can be approximated by recursive, orthogonal axis-aligned partition steps | Diagonal or spherical decision boundaries; smooth continuous curves |
| k-Nearest Neighbors | Geographic locality: points close together in metric space share similar output labels | Uniform patterns scattered broadly across high-dimensional space |
| Convolutional Neural Nets | Spatial locality and translation invariance: local spatial patches carry meaning regardless of absolute coordinate | Disorganized permutations of pixels where spatial adjacency is discarded |
| Recurrent Neural Nets / Transformers | Sequential temporal continuity / permutation-equivariant relational attention | Arbitrary unordered graph relations without positional encoding |

---

## 5. The Bias-Variance Tradeoff: Mathematical Decomposition

The bias-variance tradeoff provides the foundational theoretical framework for understanding model generalization and empirical error decomposition.

### 5.1 Mathematical Derivation
Assume the true data-generating process is governed by:

y = f(x) + epsilon

Where:
- f(x) is the true, unknown deterministic mapping function.
- epsilon is an independent and identically distributed random noise variable with zero mean and constant variance sigma^2:
  E[epsilon] = 0, Var(epsilon) = E[epsilon^2] = sigma^2
- epsilon is conditionally independent of x.

Let D = {(x_1, y_1), ..., (x_n, y_n)} be a training set sampled from the true distribution. A learning algorithm uses D to estimate an approximating function hat{f}(x; D). Because D is a random sample, hat{f}(x; D) is itself a random variable.

We seek to evaluate the Expected Mean Squared Error of our estimator at an arbitrary query point x_0 across all possible training datasets D:

E_D[(y_0 - hat{f}(x_0; D))^2]

For notational conciseness, let hat{f} denote hat{f}(x_0; D), let f denote f(x_0), and let y denote y_0 = f(x_0) + epsilon.

Expand the expectation:

E[(y - hat{f})^2] = E[((f + epsilon) - hat{f})^2]
                 = E[( (f - hat{f}) + epsilon )^2]
                 = E[(f - hat{f})^2] + 2 * E[(f - hat{f}) * epsilon] + E[epsilon^2]

Because epsilon is independent of the training data D and hat{f}:
E[(f - hat{f}) * epsilon] = E[f - hat{f}] * E[epsilon] = E[f - hat{f}] * 0 = 0

And since E[epsilon^2] = sigma^2:
E[(y - hat{f})^2] = E[(f - hat{f})^2] + sigma^2

Now, focus on the term E[(f - hat{f})^2]. Add and subtract the expected value of the estimator across datasets, E[hat{f}]:

E[(f - hat{f})^2] = E[( (f - E[hat{f}]) + (E[hat{f}] - hat{f}) )^2]
                 = E[(f - E[hat{f}])^2] + 2 * E[(f - E[hat{f}]) * (E[hat{f}] - hat{f})] + E[(E[hat{f}] - hat{f})^2]

Analyze each of these three terms:
1. (f - E[hat{f}]) is deterministic (not a random variable relative to D), so:
   E[(f - E[hat{f}])^2] = (f - E[hat{f}])^2 = [Bias(hat{f})]^2

2. For the cross-term, pull out constants:
   2 * E[(f - E[hat{f}]) * (E[hat{f}] - hat{f})] = 2 * (f - E[hat{f}]) * E[E[hat{f}] - hat{f}]
   Since E[E[hat{f}] - hat{f}] = E[hat{f}] - E[hat{f}] = 0, the cross-term vanishes.

3. The final term is the formal definition of variance:
   E[(hat{f} - E[hat{f}])^2] = Var(hat{f})

Combining the components yields the decomposition:

Total Expected Error = [Bias(hat{f})]^2 + Var(hat{f}) + sigma^2

```
Error
  ^
  |        Total Expected Generalization Error
  |               \           /
  |                \  _---_  /
  |                 \/     \/
  |                 /\     /\
  |  Variance      /  \   /  \          Bias^2
  |  (Overfitting)/    \_/    \________ (Underfitting)
  |              /        \
  |  -----------+----------+------------------------ Irreducible Noise (sigma^2)
  +----------------------------------------------------> Model Complexity
              Low Complexity            High Complexity
```

### 5.2 Interpretations of the Components
- Bias^2 (Approximation Error): Measures how much the average prediction over all possible training datasets differs from the true underlying function f(x). High bias signifies that the model's hypothesis space is fundamentally too restrictive to capture the complexity of the data generation process (underfitting).
- Variance (Estimation Error): Measures how sensitive the model's predictions are to fluctuations in the specific training dataset drawn. High variance signifies that the model fits random statistical noise in the sample rather than only the generalizable pattern (overfitting).
- Irreducible Noise (sigma^2): The fundamental uncertainty inherent in the physical system being measured, including unobserved latent variables and sensor noise. No algorithm, regardless of capacity or sample size, can reduce error below sigma^2.

---

## 6. Overfitting and Underfitting in Practice

Identifying whether an empirical model is suffering from high bias or high variance is the core diagnostic step during development.

### 6.1 Diagnostic Symptoms

```
Underfitting (High Bias)              Optimal Generalization              Overfitting (High Variance)
  y                                     y                                   y
  ^   x       x                         ^         x                         ^     x_
  |    x    x                           |      x     x                      |    /  \   x
  |  -------x---- (Linear)              |    x'-------`x (Quadratic)        |   x    \_/ \_x (Poly Deg 15)
  |   x    x                            |   x           x                   |  x           x
  +--------------> x                    +--------------> x                  +--------------> x
```

- Underfitting (High Bias):
  - Training loss is unacceptably high.
  - Validation loss is nearly equal to training loss.
  - Both curves plateau early during optimization.
  - Remediation: Increase model capacity (e.g., deeper trees, higher-order polynomial terms, larger neural layer dimensions), engineer interaction features, reduce regularization penalties (decrease L2 lambda or increase C).

- Overfitting (High Variance):
  - Training loss is exceptionally low (near zero).
  - Validation loss diverges sharply upward from training loss as training progresses.
  - Model exhibits extreme sensitivity to small perturbations in input features.
  - Remediation: Collect more training samples, apply dimensionality reduction, introduce regularization constraints (L1, L2, dropout), reduce model depth or parameter count, apply early stopping.

### 6.2 Learning Curve Dynamics

```
Loss                                  Loss
  ^                                     ^
  |  Validation Loss                    |         Validation Loss (Diverging)
  |  ===================                |            /-----------------
  |  Training Loss                      |           /
  |  -------------------                |  Training Loss
  |                                     |  ---------------------------
  +----------------------> Epochs       +----------------------> Epochs
     High Bias Profile                     High Variance Profile
```

---

## 7. Train, Validation, and Test Partitioning

Partitioning a dataset into three structurally isolated subsets is essential for unbiased empirical risk estimation.

```
+-----------------------------------------------------------------------+
| Entire Available Dataset (100%)                                       |
+-----------------------------------+-------------------+---------------+
| Training Set (~70%)               | Validation (~15%) | Test (~15%)   |
| Parameter Optimization            | Hyperparameter    | Final Unbiased|
| (Gradient descent, OLS solve)     | Tuning & Selection| Generalization|
+-----------------------------------+-------------------+---------------+
```

### 7.1 Purpose of Each Partition
1. Training Set: The empirical sample presented directly to the optimization algorithm to estimate model internal parameters (e.g., weights w, biases b, decision tree split thresholds).
2. Validation Set: Held out from parameter estimation; used iteratively by the practitioner to evaluate different model families, tune hyperparameters (e.g., learning rates, tree depth, regularization strength), select feature subsets, and trigger early stopping.
3. Test Set: Strictly isolated from all parameter estimation, hyperparameter tuning, and model selection decisions. It is evaluated exactly once at the conclusion of development to provide an unbiased estimate of the system's operational generalization performance.

### 7.2 Data Leakage
Data leakage occurs when information from outside the training partition influences the model development pipeline prior to final evaluation. This inflates validation and test metrics, leading to failure when deployed to production.

- Mechanisms of Leakage:
  1. Preprocessing Leakage: Fitting normalizers (e.g., standard scalers, imputers, PCA transforms) on the entire dataset prior to splitting. If the mean and standard deviation of the validation or test set contaminate the training normalization, the model learns parameters conditioned on test distribution statistics.
  2. Temporal Leakage: Splitting time-series or sequential data randomly rather than chronologically. The model uses future context to predict past events, violating causality.
  3. Group/Entity Leakage: Multiple records belonging to the same entity (e.g., repeated diagnostic images from the same patient) are split across both training and validation sets. The model memorizes patient-specific idiosyncrasies rather than learning general disease representations.

### 7.3 Stratified Splitting
When dealing with imbalanced categorical targets (e.g., fraud detection where the positive class represents 0.1% of transactions), standard random sampling can yield partitions with divergent class proportions, or completely omit the minority class from validation or test subsets. Stratified splitting enforces that the relative class frequency P(Y = c) observed in the overall dataset is preserved exactly within each partitioned subset.

---

## 8. Cross-Validation Methodologies

While simple train/validation splits suffice for massive datasets (millions of rows), they suffer from high evaluation variance on small-to-moderate sample sizes. The validation score becomes heavily dependent on which specific observations fell into the validation partition.

### 8.1 Standard k-Fold Cross-Validation
In k-fold cross-validation, the dataset D is partitioned into k non-overlapping, equally sized subsets (folds) {F_1, F_2, ..., F_k}. The model is trained and evaluated k times:

For fold i in {1, ..., k}:
- Training partition: D_{train}^{(i)} = D \ F_i
- Evaluation partition: D_{val}^{(i)} = F_i
- Score: s_i = Metric(f(D_{train}^{(i)}), F_i)

The cross-validation estimate is the empirical mean:

CV_k = (1 / k) * sum_{i=1}^k s_i

Standard convention favors k = 5 or k = 10:
- When k is small (e.g., k = 2), the training folds are substantially smaller than the original dataset (50% size), introducing pessimistic bias into the performance estimate.
- When k is large (e.g., k = 10), each training fold uses 90% of the data, minimizing bias.
- Computational cost scales linearly with k: O(k * Training_Time).

### 8.2 Stratified k-Fold
Identical to standard k-fold cross-validation, but each of the k folds is generated via stratified sampling to guarantee that each fold contains approximately identical class label distributions. This is mandatory for classification problems exhibiting class imbalance.

### 8.3 Leave-One-Out Cross-Validation (LOOCV)
An extreme case of k-fold where k = N (the number of observations). In each iteration, N - 1 instances form the training set, and a single instance serves as validation.
- Advantage: Virtually zero estimation bias because each training partition contains almost the complete dataset.
- Disadvantage: Computational cost is severe (requires fitting N models). Furthermore, the validation estimates have high variance because the N training sets are nearly identical (differing by only one sample), leading to highly correlated model predictions whose average has higher variance than averaging over more diverse splits.

### 8.4 Time-Series Cross-Validation (Expanding and Rolling Window)
Standard cross-validation assumes that samples are independently and identically distributed (i.i.d.). In time-series and sequential domains, temporal autocorrelation violates this assumption. Standard k-fold would train on future timestamps to predict past timestamps.

To preserve temporal causality, time-series cross-validation uses an expanding window (forward chaining) or sliding window strategy:
- Fold 1: Train on [t_1 to t_k], Validate on [t_{k+1} to t_{k+m}]
- Fold 2: Train on [t_1 to t_{k+m}], Validate on [t_{k+m+1} to t_{k+2m}]
- Fold 3: Train on [t_1 to t_{k+2m}], Validate on [t_{k+2m+1} to t_{k+3m}]

```
Fold 1: [ Train ] [ Val ]
Fold 2: [ Train ------- ] [ Val ]
Fold 3: [ Train ---------------- ] [ Val ]
------------------------------------------> Time
```

---

## 9. Regularization: L1, L2, Elastic Net, and Dropout

Regularization introduces prior structural constraints into the optimization objective to discourage model complexity, restrict parameter capacity, and prevent overfitting.

### 9.1 L2 Regularization (Ridge)
L2 regularization penalizes the sum of squared model parameter magnitudes:

L_{Ridge}(w) = L_0(w) + (lambda / 2) * ||w||_2^2 = L_0(w) + (lambda / 2) * sum_{j=1}^d w_j^2

Where L_0(w) is the empirical loss (e.g., MSE) and lambda >= 0 controls regularization severity.

Compute the gradient with respect to w:

nabla_w L_{Ridge}(w) = nabla_w L_0(w) + lambda * w

In gradient descent with learning rate alpha, the parameter update rule becomes:

w^{(t+1)} = w^{(t)} - alpha * [ nabla_w L_0(w^{(t)}) + lambda * w^{(t)} ]
          = (1 - alpha * lambda) * w^{(t)} - alpha * nabla_w L_0(w^{(t)})

Notice the factor (1 - alpha * lambda). Because alpha * lambda > 0, at every iteration, the existing weight vector is geometrically shrunken toward zero prior to taking the loss gradient step. For this reason, L2 regularization is termed **weight decay**. L2 distributes weights smoothly across collinear features rather than discarding any single feature.

### 9.2 L1 Regularization (Lasso)
L1 regularization penalizes the sum of absolute parameter values:

L_{Lasso}(w) = L_0(w) + lambda * ||w||_1 = L_0(w) + lambda * sum_{j=1}^d |w_j|

The subgradient with respect to w_j is:

partial L_{Lasso} / partial w_j = partial L_0 / partial w_j + lambda * sign(w_j)  (for w_j != 0)

Under gradient updates, L1 subtracts a constant amount lambda from w_j if positive, or adds lambda if negative, driving small weights directly to zero.

Geometric Intuition:
Consider optimizing L_0(w) subject to a constraint region. In two dimensions:
- The L2 constraint region is a circle: w_1^2 + w_2^2 <= C.
- The L1 constraint region is a diamond (rhombus): |w_1| + |w_2| <= C.

```
       L2 (Ridge)                         L1 (Lasso)
           w2                                 w2
           |                                  |
        .-----.                            .  /\  .
      /    |    \      Contours          /   /  \   \    Contours
     |-----+-----|    of Loss L0        |   /    \   |  of Loss L0
      \    |    /      \                 \  \    /  /    \
        `-----'         v                 `  \/  '        v
    -------+---------> w1             -------+---------> w1
           |                              (Corner: w1=0)
    Tangency hits curved boundary.    Tangency hits sharp corners on axes,
    Both w1, w2 != 0.                 forcing coordinates directly to 0.
```

Because the L1 ball possesses sharp corners situated directly on the coordinate axes, the elliptical contours of the unconstrained loss function L_0(w) typically make first contact with the constraint boundary at an axis intercept. Consequently, L1 forces coefficients to become exactly 0, functioning as an automated feature selection mechanism.

### 9.3 Elastic Net
Lasso exhibits limitations when features are highly correlated; it tends to select an arbitrary single feature from a correlated group and ignore the remainder. Elastic Net combines both L1 and L2 penalties:

L_{ElasticNet}(w) = L_0(w) + r * lambda * ||w||_1 + ((1 - r) / 2) * lambda * ||w||_2^2

Where r in [0, 1] is the l1_ratio. It provides the sparsity and feature selection advantages of L1 while retaining the grouping effect and numerical stability of L2.

### 9.4 Dropout in Neural Networks
In deep neural architectures, dropout acts as a stochastic form of regularization. During each forward pass of training, each neuron's activation is set to zero with probability p (typically p = 0.5 for hidden layers).
- Dropout prevents co-adaptation of features: individual neurons cannot rely on the presence of specific other neurons to compensate for errors.
- Mathematically, dropout approximates training an ensemble of 2^M distinct sub-networks (where M is the total number of dropped neurons) sharing parameters, averaged at inference time by scaling weights by (1 - p).

---

## 10. The No Free Lunch Theorem

Formulated by David Wolpert and William Macready (1997), the No Free Lunch (NFL) Theorem provides an essential mathematical limitation on universal learning algorithms.

### Formal Statement
Let F denote the set of all possible discrete mathematical functions f: X -> Y over a finite domain. Let a_1 and a_2 be two distinct learning algorithms. If all possible functions f in F are equally likely to be the true data-generating function (a uniform prior over F), then the sum of performance measures across all possible functions is identical for both algorithms:

sum_{f in F} P(Error | f, D, a_1) = sum_{f in F} P(Error | f, D, a_2)

### Technical Implications
1. There is no universally superior machine learning algorithm. An advanced gradient-boosted tree or 100-layer transformer is not universally better than a nearest-neighbor classifier or random guessing when averaged across the space of all mathematically conceivable problems.
2. An algorithm achieves high performance on a specific real-world problem domain precisely because its inductive bias happens to align with the geometric or structural properties of that specific problem.
3. Model selection is inherently an empirical discipline: you cannot know a priori which model family will perform best on an unfamiliar problem domain without formulating hypotheses regarding the data-generating distribution and conducting empirical cross-validation.

---

## 11. Foundations of Reinforcement Learning

Reinforcement Learning formally models decision-making using the mathematical framework of a Markov Decision Process (MDP).

### 11.1 The MDP Tuple
An MDP is formally defined by the tuple (S, A, P, R, gamma):
- S: The set of all valid environmental states.
- A: The set of all valid actions available to the agent.
- P: State transition probability function, P(s' | s, a) = Pr(S_{t+1} = s' | S_t = s, A_t = a). This satisfies the Markov Property: the future is conditionally independent of the past given the present state.
- R: Reward function, R(s, a, s') = E[R_{t+1} | S_t = s, A_t = a, S_{t+1} = s'].
- gamma: Discount factor, gamma in [0, 1), determining the present value of future rewards.

### 11.2 Core Mathematical Formulations
- Policy pi(a | s): The probability distribution over actions given the agent is in state s:
  pi(a | s) = Pr(A_t = a | S_t = s)

- State-Value Function V^pi(s): Expected cumulative discounted return starting from state s and following policy pi thereafter:
  V^pi(s) = E_pi [ sum_{k=0}^infinity gamma^k R_{t+k+1} | S_t = s ]

- Action-Value Function Q^pi(s, a): Expected cumulative discounted return taking action a in state s, and following policy pi thereafter:
  Q^pi(s, a) = E_pi [ sum_{k=0}^infinity gamma^k R_{t+k+1} | S_t = s, A_t = a ]

- Bellman Optimality Equation for Q*(s, a):
  Q*(s, a) = R(s, a) + gamma * sum_{s'} P(s' | s, a) * max_{a'} Q*(s', a')

### 11.3 Q-Learning Update Rule
Q-learning is a model-free, off-policy Temporal Difference (TD) control algorithm that directly estimates the optimal action-value function Q* without requiring knowledge of the transition probability matrix P:

Q(S_t, A_t) <- Q(S_t, A_t) + alpha * [ R_{t+1} + gamma * max_a Q(S_{t+1}, a) - Q(S_t, A_t) ]

Where:
- alpha in (0, 1] is the learning rate.
- [ R_{t+1} + gamma * max_a Q(S_{t+1}, a) - Q(S_t, A_t) ] is the Temporal Difference (TD) Error delta_t.
- R_{t+1} + gamma * max_a Q(S_{t+1}, a) is the TD Target.

---

## 12. Loss Functions: Formulation and Gradient Behavior

Loss functions measure the discrepancy between true targets y and predicted outputs hat{y}. The geometric characteristics of their gradient determine optimization stability.

### 12.1 Mean Squared Error (MSE) - Regression
Used for continuous prediction targets:

L_{MSE}(y, hat{y}) = (1 / 2) * (y - hat{y})^2

The derivative with respect to the prediction is:
partial L_{MSE} / partial hat{y} = -(y - hat{y}) = hat{y} - y

MSE penalizes large residuals quadratically, making it sensitive to outliers in the training distribution. Mean Absolute Error (MAE) uses L1 loss |y - hat{y}|, which yields constant gradient magnitude but is non-differentiable at 0.

### 12.2 Binary Cross-Entropy (Log-Loss) - Classification
For binary classification where y in {0, 1} and the model outputs predicted probability hat{y} = sigma(z) = 1 / (1 + exp(-z)):

L_{BCE}(y, hat{y}) = -[ y * log(hat{y}) + (1 - y) * log(1 - hat{y}) ]

### 12.3 Why Cross-Entropy Beats MSE for Classification: The Gradient Vanishing Problem
Suppose we incorrectly use MSE with a sigmoid activation function for binary classification:

L(y, hat{y}) = (1 / 2) * (y - sigma(z))^2

Let us calculate the gradient with respect to the linear pre-activation logit z:
partial L / partial z = (partial L / partial sigma) * (partial sigma / partial z)

The derivative of the sigmoid function sigma(z) is:
d sigma / dz = sigma(z) * (1 - sigma(z)) = hat{y} * (1 - hat{y})

Therefore, under MSE:
partial L_{MSE} / partial z = (hat{y} - y) * hat{y} * (1 - hat{y})

Observe what happens when the model is confidently wrong:
Suppose the true label is y = 1, but the model outputs a confident wrong prediction hat{y} = 0.0001 (z << 0).
The gradient becomes:
partial L_{MSE} / partial z = (0.0001 - 1) * 0.0001 * (1 - 0.0001) approx -1 * 0.0001 * 1 = -0.0001

The gradient vanishes to nearly zero. The model is completely wrong, yet its update step is infinitesimal; it cannot recover within reasonable training iterations.

Now calculate the gradient under Binary Cross-Entropy:
L_{BCE} = -[ y * log(sigma(z)) + (1 - y) * log(1 - sigma(z)) ]

Differentiate with respect to z:
partial L_{BCE} / partial z = - [ y / sigma(z) - (1 - y) / (1 - sigma(z)) ] * [ sigma(z) * (1 - sigma(z)) ]
                             = - [ y * (1 - sigma(z)) - (1 - y) * sigma(z) ]
                             = - [ y - y * sigma(z) - sigma(z) + y * sigma(z) ]
                             = sigma(z) - y = hat{y} - y

The term hat{y} * (1 - hat{y}) completely cancels out.
Under BCE, if y = 1 and hat{y} = 0.0001:
partial L_{BCE} / partial z = 0.0001 - 1 = -0.9999

The gradient is directly proportional to the prediction error. A confident error produces a massive gradient that immediately corrects the network weights.

---

## 13. Gradient Descent Optimization Variants

Gradient descent iteratively steps model parameters opposite the direction of the gradient of the loss function.

```
Update equation: w^{(t+1)} = w^{(t)} - alpha * nabla_w L(w^{(t)})
```

```
Batch GD                            Mini-Batch GD                       Stochastic GD (SGD)
Computes gradient over ALL          Computes gradient over a random     Computes gradient over ONE
N samples per update.               subset (batch size B: 32, 64, 256). sample per update.
Stable, slow per step,              Balances vectorization speed        Extremely noisy trajectory,
high memory footprint.              and stochastic regularization.      escapes shallow local minima.
```

### 13.1 Mathematical Comparison of Variants

| Characteristic | Batch Gradient Descent | Stochastic Gradient Descent (SGD) | Mini-Batch Gradient Descent |
| :--- | :--- | :--- | :--- |
| Samples per step | Full dataset N | 1 single sample | Mini-batch B (typically 32 to 512) |
| Gradient computation | (1 / N) * sum_{i=1}^N nabla L_i(w) | nabla L_i(w) for random index i | (1 / B) * sum_{k=1}^B nabla L_{i_k}(w) |
| Trajectory smoothness | Deterministic, smooth monotonic descent | High variance, erratic oscillation | Moderately smooth with stochastic noise |
| Computational efficiency | Poor on big data; matrix fits memory | Poor vectorization; GPU underutilized | Optimal; maximizes GPU tensor cores |
| Escape saddle points | Gets trapped easily in saddle regions | Random noise helps escape flat regions | Balanced noise assists saddle traversal |

### 13.2 Learning Rate Effects and High-Dimensional Landscapes
- If the learning rate alpha is too small: Convergence is exceptionally sluggish, and the optimizer can stall indefinitely in shallow plateau regions.
- If alpha is too large: The optimizer overshoots the minimum and diverges, causing loss to explode (NaN values).

In high-dimensional parameter spaces (thousands or millions of parameters), true local minima where all eigenvalues of the Hessian matrix are strictly positive are rare. Instead, optimization is dominated by **saddle points**, where the gradient is zero, but some directions curve upward (positive eigenvalues) while others curve downward (negative eigenvalues). Stochastic noise in mini-batch sampling provides the necessary perturbation to fall off saddle points along downward directions.

---

## 14. Practical Data Partitioning and Small Dataset Strategy

Allocating data across train, validation, and test splits requires balancing parameter estimation power against validation reliability.

### 14.1 Dataset Sizing Rules of Thumb
- Large Datasets (N > 1,000,000):
  A 98% / 1% / 1% split is appropriate. Even 1% yields 10,000 validation samples, which is statistically sufficient to establish tight confidence intervals on performance metrics.
- Moderate Datasets (10,000 <= N <= 1,000,000):
  Standard splits of 70% / 15% / 15% or 80% / 10% / 10% are standard.
- Small Datasets (N < 10,000):
  Holding out an independent validation set sacrifices too much data needed for parameter learning. Use an 80% / 20% or 85% / 15% Train / Test split, and perform 5-fold or 10-fold cross-validation entirely inside the training split for model selection and hyperparameter tuning.
- Very Small Datasets (N < 500):
  Use Repeated Stratified k-Fold or Leave-One-Out Cross-Validation. Simpler, highly constrained parametric models (regularized linear models, small Naive Bayes, Support Vector Machines) must be chosen over complex neural or ensemble models to prevent catastrophic overfitting.

### 14.2 Guarding Against Test Set Contamination
To guarantee that the test set remains a pristine indicator of generalization:
1. Lock the test set in cold storage immediately after initial collection and partitioning.
2. Under no circumstances execute exploratory data analysis, feature selection, outlier trimming, or imputer fitting on the test set.
3. Construct all scikit-learn pipelines such that `fit()` is called exclusively on training data, while `transform()` is called on test data.
4. Evaluate on the test set only after model architecture, feature sets, and hyperparameters have been locked.

---

## 15. Runnable Code Implementations

The following self-contained Python scripts demonstrate foundational machine learning mechanics using NumPy, scikit-learn, and Matplotlib.

### 15.1 Polynomial Regression and Complexity Analysis
This script demonstrates underfitting, optimal fitting, and overfitting by fitting polynomials of varying degrees (1, 3, and 15) to noisy non-linear data, computing train and test MSE.

```python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import PolynomialFeatures
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_squared_error

def run_polynomial_overfitting_demo():
    # 1. Generate synthetic non-linear ground truth: y = cos(1.5 * pi * x) + noise
    np.random.seed(42)
    n_samples = 30
    x_train = np.sort(np.random.rand(n_samples))
    y_train = np.cos(1.5 * np.pi * x_train) + np.random.randn(n_samples) * 0.1

    x_test = np.sort(np.random.rand(n_samples))
    y_test = np.cos(1.5 * np.pi * x_test) + np.random.randn(n_samples) * 0.1

    degrees = [1, 3, 15]
    plt.figure(figsize=(15, 5))

    x_dense = np.linspace(0, 1, 200)
    y_true_dense = np.cos(1.5 * np.pi * x_dense)

    for i, degree in enumerate(degrees):
        ax = plt.subplot(1, len(degrees), i + 1)
        plt.setp(ax, xticks=(), yticks=())

        # Build pipeline: Polynomial feature expansion followed by OLS regression
        polynomial_features = PolynomialFeatures(degree=degree, include_bias=False)
        linear_regression = LinearRegression()
        pipeline = Pipeline([
            ("poly_features", polynomial_features),
            ("linear_regression", linear_regression)
        ])

        # Fit model on training set
        pipeline.fit(x_train[:, np.newaxis], y_train)

        # Evaluate performance
        y_train_pred = pipeline.predict(x_train[:, np.newaxis])
        y_test_pred = pipeline.predict(x_test[:, np.newaxis])
        train_mse = mean_squared_error(y_train, y_train_pred)
        test_mse = mean_squared_error(y_test, y_test_pred)

        # Plot fitted curve against data
        y_dense_pred = pipeline.predict(x_dense[:, np.newaxis])

        plt.plot(x_dense, y_true_dense, label="Ground Truth", color="green", linestyle="--")
        plt.plot(x_dense, y_dense_pred, label=f"Degree {degree}", color="red")
        plt.scatter(x_train, y_train, edgecolor='b', s=25, label="Train Samples")
        plt.xlabel("Feature x")
        plt.ylabel("Target y")
        plt.xlim((0, 1))
        plt.ylim((-2, 2))
        plt.legend(loc="best")
        plt.title(f"Degree {degree}\nTrain MSE: {train_mse:.3e}\nTest MSE: {test_mse:.3e}")

    plt.tight_layout()
    plt.savefig("polynomial_overfitting_comparison.png", dpi=150)
    plt.close()
    print("Polynomial overfitting demonstration completed. Saved to polynomial_overfitting_comparison.png")

if __name__ == "__main__":
    run_polynomial_overfitting_demo()
```

### 15.2 k-Fold Cross-Validation Pipeline with scikit-learn
This script builds a leakage-free pipeline with preprocessing and evaluates performance using k-fold cross-validation.

```python
import numpy as np
from sklearn.datasets import make_classification
from sklearn.model_selection import KFold, cross_val_score
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression
from sklearn.pipeline import Pipeline

def run_kfold_cv_pipeline():
    # 1. Synthesize binary classification problem
    X, y = make_classification(
        n_samples=1000,
        n_features=20,
        n_informative=12,
        n_redundant=4,
        random_state=42
    )

    # 2. Build Pipeline: Preprocessor fitted ONLY inside training folds
    pipeline = Pipeline([
        ('scaler', StandardScaler()),
        ('classifier', LogisticRegression(penalty='l2', C=1.0, solver='lbfgs', random_state=42))
    ])

    # 3. Configure 5-fold cross-validation
    k_folds = 5
    kf = KFold(n_splits=k_folds, shuffle=True, random_state=42)

    # 4. Execute cross-validation evaluation
    scores = cross_val_score(pipeline, X, y, cv=kf, scoring='roc_auc')

    print(f"--- {k_folds}-Fold Cross-Validation Results ---")
    for fold_idx, score in enumerate(scores, 1):
        print(f"Fold {fold_idx} ROC-AUC: {score:.4f}")
    print(f"Mean ROC-AUC: {np.mean(scores):.4f}")
    print(f"Standard Deviation: {np.std(scores):.4f}")

if __name__ == "__main__":
    run_kfold_cv_pipeline()
```

### 15.3 Empirical Bias-Variance Decomposition
This script simulates empirical bias, variance, and error over 100 randomly drawn training datasets for models of low vs high complexity.

```python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.linear_model import LinearRegression
from sklearn.preprocessing import PolynomialFeatures
from sklearn.pipeline import Pipeline

def run_bias_variance_simulation():
    np.random.seed(42)
    n_datasets = 100
    n_samples_per_dataset = 40
    sigma_noise = 0.2

    # True function
    def f_true(x):
        return np.sin(np.pi * x)

    # Fixed evaluation grid
    x_test = np.linspace(-1, 1, 100)
    y_true = f_true(x_test)

    degrees = [1, 3, 10]
    results = {}

    for deg in degrees:
        predictions = np.zeros((n_datasets, len(x_test)))

        for d in range(n_datasets):
            # Sample independent dataset
            x_train = np.random.uniform(-1, 1, n_samples_per_dataset)
            noise = np.random.normal(0, sigma_noise, n_samples_per_dataset)
            y_train = f_true(x_train) + noise

            # Fit model
            model = Pipeline([
                ('poly', PolynomialFeatures(degree=deg)),
                ('linear', LinearRegression())
            ])
            model.fit(x_train[:, np.newaxis], y_train)
            predictions[d, :] = model.predict(x_test[:, np.newaxis])

        # Expected prediction across all datasets: E[f_hat(x)]
        expected_pred = np.mean(predictions, axis=0)

        # Bias^2: (E[f_hat(x)] - f(x))^2
        bias_squared = np.mean((expected_pred - y_true) ** 2)

        # Variance: E[(f_hat(x) - E[f_hat(x)])^2]
        variance = np.mean(np.var(predictions, axis=0))

        # Empirical MSE across test points
        total_error = bias_squared + variance + (sigma_noise ** 2)

        results[deg] = {
            'bias_squared': bias_squared,
            'variance': variance,
            'total_error': total_error,
            'expected_pred': expected_pred,
            'sample_predictions': predictions[:10] # retain 10 for plotting
        }

    # Print quantitative breakdown
    print("--- Empirical Bias-Variance Breakdown ---")
    for deg in degrees:
        b2 = results[deg]['bias_squared']
        var = results[deg]['variance']
        err = results[deg]['total_error']
        print(f"Degree {deg:2d} | Bias^2: {b2:.4f} | Variance: {var:.4f} | Total Exp Error: {err:.4f}")

    # Plot prediction fan-outs
    plt.figure(figsize=(15, 4))
    for i, deg in enumerate(degrees):
        plt.subplot(1, len(degrees), i + 1)
        for d in range(10):
            plt.plot(x_test, results[deg]['sample_predictions'][d], color='gray', alpha=0.3)
        plt.plot(x_test, y_true, color='black', linewidth=2, label='True f(x)')
        plt.plot(x_test, results[deg]['expected_pred'], color='red', linestyle='--', label='E[f_hat(x)]')
        plt.title(f"Degree {deg}\nBias^2: {results[deg]['bias_squared']:.3f}, Var: {results[deg]['variance']:.3f}")
        plt.ylim(-2, 2)
        plt.legend()
    plt.tight_layout()
    plt.savefig("bias_variance_empirical.png", dpi=150)
    plt.close()
    print("Bias-variance empirical visualization saved to bias_variance_empirical.png")

if __name__ == "__main__":
    run_bias_variance_simulation()
```

### 15.4 Stratified Splitting and Leak-Free Preprocessing
This script demonstrates the end-to-end best-practice splitting pipeline for imbalanced tabular data with missing values, ensuring zero data leakage.

```python
import numpy as np
import pandas as pd
from sklearn.datasets import make_classification
from sklearn.model_selection import train_test_split, StratifiedKFold
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression
from sklearn.pipeline import Pipeline
from sklearn.metrics import classification_report, roc_auc_score

def run_leak_free_pipeline():
    # 1. Synthesize imbalanced dataset (90% class 0, 10% class 1)
    X_raw, y_raw = make_classification(
        n_samples=2000,
        n_features=10,
        weights=[0.90, 0.10],
        flip_y=0.01,
        random_state=42
    )

    # Introduce synthetic missing values (MCAR)
    rng = np.random.RandomState(42)
    missing_mask = rng.rand(*X_raw.shape) < 0.05
    X_raw[missing_mask] = np.nan

    # 2. Outer Stratified Split: Isolate Final Test Set (85% Train+Val, 15% Test)
    X_train_val, X_test, y_train_val, y_test = train_test_split(
        X_raw, y_raw,
        test_size=0.15,
        stratify=y_raw,
        random_state=42
    )

    print(f"Overall Class Distribution: {np.bincount(y_raw)}")
    print(f"Train+Val Class Distribution: {np.bincount(y_train_val)}")
    print(f"Test Class Distribution:     {np.bincount(y_test)}")

    # 3. Construct unified Pipeline to eliminate preprocessing leakage
    # The imputer and scaler will ONLY learn statistics on training folds
    pipeline = Pipeline([
        ('imputer', SimpleImputer(strategy='median')),
        ('scaler', StandardScaler()),
        ('clf', LogisticRegression(class_weight='balanced', solver='liblinear', random_state=42))
    ])

    # 4. Inner Stratified K-Fold for Model Assessment
    skf = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
    val_aucs = []

    for fold, (train_idx, val_idx) in enumerate(skf.split(X_train_val, y_train_val), 1):
        X_fold_train, X_fold_val = X_train_val[train_idx], X_train_val[val_idx]
        y_fold_train, y_fold_val = y_train_val[train_idx], y_train_val[val_idx]

        # Pipeline fits imputer and scaler ONLY on X_fold_train
        pipeline.fit(X_fold_train, y_fold_train)

        # Evaluates on holdout fold
        val_preds_prob = pipeline.predict_proba(X_fold_val)[:, 1]
        auc = roc_auc_score(y_fold_val, val_preds_prob)
        val_aucs.append(auc)

    print(f"Mean Inner Validation ROC-AUC: {np.mean(val_aucs):.4f} +/- {np.std(val_aucs):.4f}")

    # 5. Final Evaluation: Fit pipeline on full Train+Val, evaluate ONCE on test set
    pipeline.fit(X_train_val, y_train_val)
    test_probs = pipeline.predict_proba(X_test)[:, 1]
    test_preds = pipeline.predict(X_test)

    print("\n--- Final Model Performance on Pristine Test Set ---")
    print(f"Test ROC-AUC: {roc_auc_score(y_test, test_probs):.4f}")
    print("\nClassification Report:")
    print(classification_report(y_test, test_preds, digits=4))

if __name__ == "__main__":
    run_leak_free_pipeline()
```
