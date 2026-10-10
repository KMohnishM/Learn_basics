# Unsupervised Learning: Clustering, Dimensionality Reduction, and Latent Structure

Unsupervised learning is a paradigm of machine learning where algorithms discover latent patterns, geometric manifolds, and intrinsic probability distributions from data without ground-truth labels. Unlike supervised learning, which models an explicit functional mapping $f: X \to Y$, unsupervised learning models the data generation distribution $P(X)$ or seeks an optimal low-dimensional projection $Z = g(X)$ that preserves geometric or topological properties.

---

## 1. Foundations of Unsupervised Learning

In supervised learning, every observation $x_i \in \mathbb{R}^d$ is coupled with a supervisory target $y_i$. Optimization directly minimizes empirical risk with respect to $y_i$. In contrast, unsupervised learning operates strictly on an unlabeled dataset:

$$\mathcal{D} = \{x_1, x_2, \dots, x_N\}, \quad x_i \in \mathbb{R}^d$$

Without target feedback, the objective functions in unsupervised learning are formulated around intrinsic geometric, statistical, or information-theoretic principles:
- **Compactness and Separation:** Minimizing intra-cluster dispersion while maximizing inter-cluster distance.
- **Maximum Variance and Minimum Reconstruction Error:** Finding orthogonal subspaces that capture dominant directions of data variability.
- **Neighborhood and Topological Preservation:** Preserving local affinities and geodesic manifolds when projecting to lower dimensions.
- **Density Estimation:** Fitting parametric or non-parametric probability density functions to model $P(X)$.

Unsupervised learning addresses two primary tasks:
1. **Clustering:** Partitioning the discrete sample space into homogeneous groups such that samples within a group share higher mutual similarity than samples across groups.
2. **Dimensionality Reduction:** Compressing continuous high-dimensional feature spaces into lower-dimensional representations while mitigating the curse of dimensionality, filtering noise, and enabling interpretable visualization.

---

## 2. K-Means Clustering

K-Means is a centroid-based, iterative partitioning algorithm designed to segment $N$ observations into $K$ disjoint clusters.

### Mathematical Formulation
Let $\mathcal{S} = \{S_1, S_2, \dots, S_K\}$ denote a partition of the dataset $\mathcal{D}$. K-Means minimizes the Within-Cluster Sum of Squares (WCSS), also known as cluster inertia:

$$J(\mathcal{S}, \boldsymbol{\mu}) = \sum_{k=1}^K \sum_{x_i \in S_k} \|x_i - \boldsymbol{\mu}_k\|_2^2$$

where $\boldsymbol{\mu}_k$ represents the centroid (mean vector) of cluster $S_k$:

$$\boldsymbol{\mu}_k = \frac{1}{|S_k|} \sum_{x_i \in S_k} x_i$$

Minimizing $J$ is an NP-hard combinatorial optimization problem. Lloyd's algorithm provides a local heuristic via coordinate descent.

### Lloyd's Algorithm
1. **Initialization:** Select $K$ initial centroid vectors $\{\boldsymbol{\mu}_1^{(0)}, \dots, \boldsymbol{\mu}_K^{(0)}\}$.
2. **Assignment Step (Voronoi Partitioning):** Assign each sample $x_i$ to its nearest centroid in Euclidean space:
   $$S_k^{(t)} = \left\{ x_i : \|x_i - \boldsymbol{\mu}_k^{(t)}\|_2^2 \le \|x_i - \boldsymbol{\mu}_j^{(t)}\|_2^2 \quad \forall j \in \{1, \dots, K\} \right\}$$
3. **Update Step:** Recalculate each centroid as the arithmetic mean of all data points currently assigned to that partition:
   $$\boldsymbol{\mu}_k^{(t+1)} = \frac{1}{|S_k^{(t)}|} \sum_{x_i \in S_k^{(t)}} x_i$$
4. **Convergence Check:** Repeat steps 2 and 3 until centroid shifts fall below a tolerance $\epsilon$ ($\|\boldsymbol{\mu}_k^{(t+1)} - \boldsymbol{\mu}_k^{(t)}\| < \epsilon$) or cluster assignments remain static.

### K-Means++ Initialization
Standard random centroid initialization frequently yields suboptimal local minima. Arthur and Vassilvitskii (2007) introduced K-Means++, which guarantees an expected approximation ratio of $\mathcal{O}(\log K)$ relative to the optimal clustering:
1. Choose the first centroid $\boldsymbol{\mu}_1$ uniformly at random from $\mathcal{D}$.
2. For each remaining point $x_i$, compute $D(x_i) = \min_{j} \|x_i - \boldsymbol{\mu}_j\|_2$, the shortest Euclidean distance to any previously selected centroid.
3. Select the next centroid $\boldsymbol{\mu}_m$ from $\mathcal{D}$ using a weighted probability distribution proportional to squared distances:
   $$P(x_i) = \frac{D(x_i)^2}{\sum_{j=1}^N D(x_j)^2}$$
4. Repeat steps 2 and 3 until $K$ centroids have been initialized.

### Choosing the Number of Clusters ($K$)
- **Elbow Method:** Plot inertia $J$ as a function of $K$. Inertia monotonically decreases with increasing $K$. The optimal $K$ corresponds to the inflection point ("elbow") where marginal reduction in WCSS diminishes sharply.
- **Silhouette Analysis:** Evaluates how well-separated cluster boundaries are. For an observation $i \in S_k$:
  - Mean intra-cluster distance:
    $$a(i) = \frac{1}{|S_k| - 1} \sum_{j \in S_k, j \neq i} \|x_i - x_j\|_2$$
  - Mean nearest-cluster distance:
    $$b(i) = \min_{l \neq k} \frac{1}{|S_l|} \sum_{j \in S_l} \|x_i - x_j\|_2$$
  - Silhouette coefficient:
    $$s(i) = \frac{b(i) - a(i)}{\max(a(i), b(i))}, \quad s(i) \in [-1, +1]$$
  A score near $+1$ indicates strong clustering; $0$ denotes boundary overlap; negative values signify misclassification.

### Limitations
1. Assumes isotropic, spherical clusters with comparable variance across dimensions.
2. Cannot capture non-convex geometries (e.g., concentric circles, interleaved rings).
3. Highly vulnerable to outlier distortion, as the centroid calculation uses the $L_2$ norm mean.
4. $K$ must be predefined prior to fitting.

---

## 3. DBSCAN (Density-Based Spatial Clustering of Applications with Noise)

DBSCAN (Ester et al., 1996) partitions data according to contiguous high-density regions separated by low-density zones.

### Core Definitions
Given radius parameter $\varepsilon > 0$ and minimum neighbor count $\text{min\_samples} \in \mathbb{N}^+$:
- **$\varepsilon$-Neighborhood:** The open ball around point $p$:
  $$N_\varepsilon(p) = \{q \in \mathcal{D} : \|p - q\|_2 \le \varepsilon\}$$
- **Core Point:** Any point $p$ whose neighborhood contains at least $\text{min\_samples}$ points:
  $$|N_\varepsilon(p)| \ge \text{min\_samples}$$
- **Border Point:** A point $q$ that is not a core point, but falls within the $\varepsilon$-neighborhood of a core point $p$ ($q \in N_\varepsilon(p)$ where $p$ is core).
- **Noise Point:** Any point that is neither a core point nor a border point. Designated by cluster label $-1$.
- **Direct Density-Reachability:** A point $q$ is directly density-reachable from $p$ if $p$ is a core point and $q \in N_\varepsilon(p)$.
- **Density-Reachability:** A point $q$ is density-reachable from $p$ if there exists a chain of core points $p_1, p_2, \dots, p_m$ where $p_1 = p$, $p_m = q$, and each $p_{i+1}$ is directly density-reachable from $p_i$.
- **Density-Connectivity:** Points $p$ and $q$ are density-connected if there exists an intermediate point $o$ such that both $p$ and $q$ are density-reachable from $o$.

### Algorithm Workflow
1. Initialize all points as unvisited.
2. For each unvisited point $p$:
   - Mark $p$ as visited and query its neighborhood $N_\varepsilon(p)$.
   - If $|N_\varepsilon(p)| < \text{min\_samples}$, temporarily label $p$ as noise.
   - If $|N_\varepsilon(p)| \ge \text{min\_samples}$, instantiate a new cluster $C$. Add all points in $N_\varepsilon(p)$ to an expansion queue.
   - For each point $q$ in the expansion queue:
     - If $q$ is unvisited, mark $q$ as visited and fetch $N_\varepsilon(q)$.
     - If $|N_\varepsilon(q)| \ge \text{min\_samples}$, append $N_\varepsilon(q)$ to the queue.
     - If $q$ does not belong to any cluster, assign $q$ to cluster $C$.
3. Continue until all points are assigned to a cluster or confirmed as noise.

### Trade-offs
- **Advantages:** Discovers arbitrary non-convex cluster shapes; automatically isolates outliers; does not require the user to pre-specify the number of clusters.
- **Disadvantages:** Degrades on datasets with wide variations in local density (a single global $\varepsilon$ cannot capture both dense and sparse clusters); selecting optimal $(\varepsilon, \text{min\_samples})$ pairs can be challenging in high dimensions; computational complexity is $\mathcal{O}(N \log N)$ with spatial indexing (KD-Tree / Ball-Tree) but scales to $\mathcal{O}(N^2)$ when dimension $d > 20$.

---

## 4. Hierarchical Clustering

Hierarchical clustering constructs a tree of nested cluster partitions without requiring a fixed $K$.

### Taxonomies
1. **Agglomerative (Bottom-Up):** Starts with $N$ singleton clusters. At each iteration, the two clusters with the smallest pairwise dissimilarity are merged until a single root cluster remains.
2. **Divisive (Top-Down):** Starts with all data points in a single cluster and recursively splits clusters using bisection routines (e.g., DIANA algorithm).

### Linkage Criteria
Let $A$ and $B$ denote two disjoint clusters. Pairwise dissimilarity $D(A, B)$ is defined by the linkage metric:
- **Single Linkage (Minimum Distance):**
  $$D_{\text{single}}(A, B) = \min_{x \in A, y \in B} \|x - y\|_2$$
  *Phenomenon:* Susceptible to the "chaining effect," where thin lines of points bridge separate clusters.
- **Complete Linkage (Maximum Distance):**
  $$D_{\text{complete}}(A, B) = \max_{x \in A, y \in B} \|x - y\|_2$$
  *Phenomenon:* Avoids chaining; forces clusters into compact, roughly equal-diameter spheres.
- **Average Linkage (UPGMA):**
  $$D_{\text{average}}(A, B) = \frac{1}{|A||B|} \sum_{x \in A} \sum_{y \in B} \|x - y\|_2$$
  *Phenomenon:* Balances single and complete linkage; relatively robust to noise.
- **Ward's Linkage:** Minimizes the total within-cluster variance increase resulting from merging $A$ and $B$:
  $$\Delta \text{ESS}_{AB} = \frac{|A||B|}{|A| + |B|} \|\boldsymbol{\mu}_A - \boldsymbol{\mu}_B\|_2^2$$
  Ward's method yields clusters with spherical geometry, similar to K-Means, but preserves a deterministic hierarchical tree.

### Dendrogram Interpretation
The hierarchical merge sequence is visualized via a dendrogram, where horizontal lines represent merges and vertical heights correspond to cophenetic dissimilarity $D(A, B)$. Cutting the dendrogram horizontally at height threshold $h$ yields a discrete partition of $K$ clusters.

---

## 5. Gaussian Mixture Models (GMM) and Expectation-Maximization

A Gaussian Mixture Model represents an arbitrary probability density function as a convex combination of $K$ multivariate Gaussian components.

### Probabilistic Formulation
The marginal distribution of an observation $x \in \mathbb{R}^d$ is:

$$p(x \mid \boldsymbol{\theta}) = \sum_{k=1}^K \pi_k \mathcal{N}(x \mid \boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k)$$

subject to the constraints:

$$\sum_{k=1}^K \pi_k = 1, \quad 0 \le \pi_k \le 1$$

where $\pi_k$ is the prior mixture weight, and the multivariate Gaussian density is:

$$\mathcal{N}(x \mid \boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k) = \frac{1}{(2\pi)^{d/2} |\boldsymbol{\Sigma}_k|^{1/2}} \exp\left( -\frac{1}{2} (x - \boldsymbol{\mu}_k)^T \boldsymbol{\Sigma}_k^{-1} (x - \boldsymbol{\mu}_k) \right)$$

### Soft Assignments vs. Hard Assignments
Unlike K-Means, which forces hard partition boundaries, GMM computes the posterior probability (responsibility) that component $k$ generated sample $x_i$:

$$\gamma_{ik} = p(z_i = k \mid x_i, \boldsymbol{\theta}) = \frac{\pi_k \mathcal{N}(x_i \mid \boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k)}{\sum_{j=1}^K \pi_j \mathcal{N}(x_i \mid \boldsymbol{\mu}_j, \boldsymbol{\Sigma}_j)}$$

### The Expectation-Maximization (EM) Algorithm
Direct maximum likelihood estimation $\arg\max_{\boldsymbol{\theta}} \sum_{i=1}^N \ln p(x_i \mid \boldsymbol{\theta})$ cannot be solved in closed form due to the sum inside the logarithm. The EM algorithm iteratively maximizes the expected complete-data log-likelihood:

1. **Initialization:** Initialize parameters $\boldsymbol{\theta}^{(0)} = \{\pi_k, \boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k\}_{k=1}^K$ (often initialized via K-Means).
2. **Expectation Step (E-step):** Evaluate responsibilities $\gamma_{ik}$ for all $i \in \{1, \dots, N\}$ and $k \in \{1, \dots, K\}$ using current parameter values $\boldsymbol{\theta}^{(t)}$.
3. **Maximization Step (M-step):** Update parameters using the calculated responsibilities:
   $$N_k = \sum_{i=1}^N \gamma_{ik}$$
   $$\pi_k^{(t+1)} = \frac{N_k}{N}$$
   $$\boldsymbol{\mu}_k^{(t+1)} = \frac{1}{N_k} \sum_{i=1}^N \gamma_{ik} x_i$$
   $$\boldsymbol{\Sigma}_k^{(t+1)} = \frac{1}{N_k} \sum_{i=1}^N \gamma_{ik} (x_i - \boldsymbol{\mu}_k^{(t+1)})(x_i - \boldsymbol{\mu}_k^{(t+1)})^T$$
4. **Convergence:** Evaluate the log-likelihood $\ln L(\boldsymbol{\theta}) = \sum_{i=1}^N \ln \left( \sum_{k=1}^K \pi_k \mathcal{N}(x_i \mid \boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k) \right)$. Terminate when $|\ln L^{(t+1)} - \ln L^{(t)}| < \epsilon$.

### Covariance Constraints
- **Spherical:** $\boldsymbol{\Sigma}_k = \sigma_k^2 \mathbf{I}$ (isotropic variance, spherical clusters).
- **Diagonal:** $\boldsymbol{\Sigma}_k = \text{diag}(\sigma_{k,1}^2, \dots, \sigma_{k,d}^2)$ (axis-aligned ellipsoids).
- **Tied:** All components share a common covariance matrix $\boldsymbol{\Sigma}_k = \boldsymbol{\Sigma}$.
- **Full:** Each component possesses an unconstrained positive semi-definite covariance matrix $\boldsymbol{\Sigma}_k$.

### Model Selection: BIC and AIC
To prevent overfitting when selecting the number of components $K$:
- **Akaike Information Criterion (AIC):** $\text{AIC} = 2p - 2\ln L$
- **Bayesian Information Criterion (BIC):** $\text{BIC} = p \ln(N) - 2\ln L$
where $p$ is the number of free estimable parameters, and $L$ is the maximized likelihood. Models with the lowest BIC/AIC are preferred.

### K-Means as a Special Case of GMM
When all covariance matrices are constrained to be spherical with equal variance $\boldsymbol{\Sigma}_k = \sigma^2 \mathbf{I}$, uniform priors $\pi_k = \frac{1}{K}$, and the variance limit approaches zero ($\sigma^2 \to 0$), the soft posterior probabilities collapse to binary Kronecker deltas:
$$\lim_{\sigma^2 \to 0} \gamma_{ik} = \begin{cases} 1 & \text{if } k = \arg\min_j \|x_i - \boldsymbol{\mu}_j\|_2^2 \\ 0 & \text{otherwise} \end{cases}$$
Under these conditions, the EM update rules become mathematically identical to Lloyd's algorithm.

---

## 6. Principal Component Analysis (PCA)

Principal Component Analysis is an orthogonal linear transformation that maps data into a new coordinate system where the greatest variance lies along the first coordinate (first principal component), the second greatest variance along the second, and so on.

### Mathematical Derivation
Let $\mathbf{X} \in \mathbb{R}^{N \times d}$ be a centered design matrix such that the sample mean along each feature is zero: $\sum_{i=1}^N X_{ij} = 0$.

The sample covariance matrix $\mathbf{C} \in \mathbb{R}^{d \times d}$ is:

$$\mathbf{C} = \frac{1}{N - 1} \mathbf{X}^T \mathbf{X}$$

We seek a unit vector $\mathbf{v}_1 \in \mathbb{R}^d$ ($\|\mathbf{v}_1\|_2 = 1$) that maximizes the variance of the projected coordinates $\mathbf{z}_1 = \mathbf{X}\mathbf{v}_1$:

$$\text{Var}(\mathbf{z}_1) = \frac{1}{N - 1} (\mathbf{X}\mathbf{v}_1)^T (\mathbf{X}\mathbf{v}_1) = \mathbf{v}_1^T \left( \frac{1}{N - 1} \mathbf{X}^T \mathbf{X} \right) \mathbf{v}_1 = \mathbf{v}_1^T \mathbf{C} \mathbf{v}_1$$

Formulating the Lagrangian objective with constraint $\mathbf{v}_1^T \mathbf{v}_1 = 1$:

$$\mathcal{L}(\mathbf{v}_1, \lambda_1) = \mathbf{v}_1^T \mathbf{C} \mathbf{v}_1 - \lambda_1 (\mathbf{v}_1^T \mathbf{v}_1 - 1)$$

Differentiating with respect to $\mathbf{v}_1$ and setting to zero:

$$\nabla_{\mathbf{v}_1} \mathcal{L} = 2 \mathbf{C} \mathbf{v}_1 - 2 \lambda_1 \mathbf{v}_1 = \mathbf{0} \implies \mathbf{C} \mathbf{v}_1 = \lambda_1 \mathbf{v}_1$$

This is the standard eigenvalue problem. The variance of the projection equals the eigenvalue:

$$\mathbf{v}_1^T \mathbf{C} \mathbf{v}_1 = \mathbf{v}_1^T (\lambda_1 \mathbf{v}_1) = \lambda_1$$

Therefore, the principal components are the orthonormal eigenvectors of the sample covariance matrix $\mathbf{C}$, sorted in descending order of their corresponding eigenvalues $\lambda_1 \ge \lambda_2 \ge \dots \ge \lambda_d \ge 0$.

### Singular Value Decomposition (SVD) Relationship
Computing the explicit covariance matrix $\mathbf{C} = \frac{1}{N-1}\mathbf{X}^T\mathbf{X}$ is computationally inefficient and numerically sensitive when $d \gg N$. Modern implementations perform SVD directly on the centered data matrix:

$$\mathbf{X} = \mathbf{U} \boldsymbol{\Sigma} \mathbf{V}^T$$

where:
- $\mathbf{U} \in \mathbb{R}^{N \times N}$ contains orthonormal left singular vectors.
- $\boldsymbol{\Sigma} \in \mathbb{R}^{N \times d}$ contains singular values $\sigma_1 \ge \sigma_2 \ge \dots \ge 0$ on its diagonal.
- $\mathbf{V} \in \mathbb{R}^{d \times d}$ contains right singular vectors.

The right singular vectors $\mathbf{V}$ are identical to the eigenvectors of $\mathbf{X}^T \mathbf{X}$. The eigenvalues satisfy:

$$\lambda_j = \frac{\sigma_j^2}{N - 1}$$

### Explained Variance and Dimensionality Reduction
The explained variance ratio for component $j$ is:

$$\text{EVR}_j = \frac{\lambda_j}{\sum_{k=1}^d \lambda_k}$$

The cumulative explained variance determines the minimal subspace dimensionality $p < d$ required to capture a target variance threshold (e.g., 95%):

$$\sum_{j=1}^p \text{EVR}_j \ge 0.95$$

The low-dimensional projection is obtained via matrix multiplication:

$$\mathbf{Z} = \mathbf{X} \mathbf{V}_p \in \mathbb{R}^{N \times p}$$

where $\mathbf{V}_p \in \mathbb{R}^{d \times p}$ contains the top $p$ eigenvectors.

### Standardization Requirement
Because PCA maximizes variance, features with arbitrarily large scales (e.g., income in dollars vs. age in years) will artificially dominate the first principal component regardless of their intrinsic informative content. Standardizing all features to zero mean and unit variance ($\mu = 0, \sigma = 1$) is mandatory before fitting PCA.

---

## 7. t-Distributed Stochastic Neighbor Embedding (t-SNE)

t-SNE (van der Maaten and Hinton, 2008) is a non-linear, probabilistic technique designed for mapping high-dimensional manifolds to 2D or 3D for exploratory visualization.

### High-Dimensional Affinity
In the original feature space $\mathbb{R}^d$, t-SNE models the conditional probability $p_{j|i}$ that sample $x_i$ picks $x_j$ as its neighbor under a Gaussian centered at $x_i$:

$$p_{j|i} = \frac{\exp(-\|x_i - x_j\|_2^2 / 2\sigma_i^2)}{\sum_{k \neq i} \exp(-\|x_i - x_k\|_2^2 / 2\sigma_i^2)}, \quad p_{i|i} = 0$$

The variance $\sigma_i^2$ is determined dynamically via binary search such that the Shannon entropy of the distribution matches a user-specified perplexity:

$$\text{Perp}(P_i) = 2^{H(P_i)}, \quad H(P_i) = -\sum_{j \neq i} p_{j|i} \log_2 p_{j|i}$$

To handle outliers, conditional probabilities are symmetrized into joint probabilities:

$$p_{ij} = \frac{p_{j|i} + p_{i|j}}{2N}$$

### Low-Dimensional Affinity and the Crowding Problem
If a standard Gaussian were used in the low-dimensional embedding space $\mathbb{R}^2$, the volume of a sphere scales quadratically with radius, whereas in $\mathbb{R}^d$ it scales as $r^d$. Consequently, moderate distances in high dimensions cannot be mapped without crushing separate clusters together in 2D. This is known as the **crowding problem**.

t-SNE resolves this by modeling low-dimensional affinities with a Student's t-distribution with one degree of freedom (Cauchy distribution), which features heavy polynomial tails:

$$q_{ij} = \frac{(1 + \|y_i - y_j\|_2^2)^{-1}}{\sum_{k \neq l} (1 + \|y_k - y_l\|_2^2)^{-1}}, \quad q_{ii} = 0$$

Because the Cauchy distribution decays as $\frac{1}{r^2}$ instead of $\exp(-r^2)$, points that are moderately distant in high-dimensional space are pushed further apart in the low-dimensional map.

### Optimization via Kullback-Leibler Divergence
The embedding coordinates $\mathbf{Y} = \{y_1, \dots, y_N\} \subset \mathbb{R}^2$ are learned by minimizing the KL divergence between distributions $P$ and $Q$:

$$\mathcal{L} = \text{KL}(P \parallel Q) = \sum_{i \neq j} p_{ij} \ln \left( \frac{p_{ij}}{q_{ij}} \right)$$

Gradient computation yields an interpretable physical analogy of springs:

$$\frac{\partial \mathcal{L}}{\partial y_i} = 4 \sum_{j} (p_{ij} - q_{ij})(y_i - y_j)(1 + \|y_i - y_j\|_2^2)^{-1}$$

Optimization is carried out via gradient descent with early exaggeration and momentum.

### Critical Limitations
1. **Non-metric:** Distances between distant clusters in a t-SNE plot are not geometrically meaningful. Cluster sizes and densities in t-SNE space reflect algorithm dynamics, not true underlying variance.
2. **Non-parametric:** t-SNE does not learn a functional projection operator $f: \mathbb{R}^d \to \mathbb{R}^2$. Out-of-sample points cannot be mapped without re-running optimization on the entire dataset.
3. **Computational Cost:** Exact calculation scales as $\mathcal{O}(N^2)$. The Barnes-Hut quad-tree approximation reduces this to $\mathcal{O}(N \log N)$, but execution remains slower than linear techniques.
4. **Use Case:** Strictly intended for visualization, not as a general feature extraction step for downstream ML models.

---

## 8. Uniform Manifold Approximation and Projection (UMAP)

UMAP (McInnes et al., 2018) is a non-linear dimensionality reduction algorithm grounded in Riemannian geometry, fuzzy simplicial sets, and algebraic topology.

### Theoretical Foundations
UMAP assumes:
1. The data resides on an underlying Riemannian manifold $\mathcal{M}$ of dimension $m < d$.
2. The Riemannian metric is locally constant (or approximately locally flat).
3. The manifold is locally connected.

Under these assumptions, UMAP models the manifold as a fuzzy simplicial set. In the high-dimensional space, the local connectivity around point $x_i$ uses a locally adaptive metric:

$$p_{i|j} = \exp\left( -\frac{\max(0, d(x_i, x_j) - \rho_i)}{\sigma_i} \right)$$

where $\rho_i$ is the distance from $x_i$ to its nearest neighbor (enforcing local connectivity), and $\sigma_i$ is solved numerically such that:

$$\sum_{j=1}^K \exp\left( -\frac{\max(0, d(x_i, x_j) - \rho_i)}{\sigma_i} \right) = \log_2(k)$$

High-dimensional fuzzy directed edges are symmetrized via algebraic t-conorm:

$$p_{ij} = p_{i|j} + p_{j|i} - p_{i|j} p_{j|i}$$

### Low-Dimensional Layout Optimization
In the target space $\mathbb{R}^m$, low-dimensional fuzzy affinities are parameterized using a smooth curve:

$$q_{ij} = \left( 1 + a \|y_i - y_j\|_2^{2b} \right)^{-1}$$

where $a$ and $b$ are fitted to approximate a continuous function controlled by the user hyperparameter `min_dist`.

Rather than minimizing KL divergence, UMAP minimizes the fuzzy set cross-entropy:

$$\mathcal{L}_{CE}(P, Q) = \sum_{i \neq j} \left[ p_{ij} \ln\left(\frac{p_{ij}}{q_{ij}}\right) + (1 - p_{ij}) \ln\left( \frac{1 - p_{ij}}{1 - q_{ij}} \right) \right]$$

The second term penalizes pairs where $p_{ij} \approx 0$ but $q_{ij} > 0$, actively pushing dissimilar points apart and preserving broader global structure.

### Hyperparameters
- `n_neighbors`: Size of the local neighborhood. Small values emphasize fine local structure; large values prioritize macroscopic manifold topology.
- `min_dist`: Minimum distance between points in the low-dimensional embedding. Controls how tightly packed points are within clusters.
- `metric`: Choice of distance function in the original space (e.g., Euclidean, Cosine, Manhattan, Minkowski).

### Comparison: UMAP vs. t-SNE
- **Global Structure:** UMAP preserves significantly more global cluster arrangements due to its cross-entropy loss formulation.
- **Scalability:** UMAP utilizes approximate nearest-neighbor search (Nearest Neighbor Descent) and stochastic gradient descent, scaling comfortably to millions of samples.
- **Downstream Utility:** UMAP supports an `update()` / `transform()` interface, permitting projection of unseen test samples, making it suitable for feature engineering pipelines.

---

## 9. Autoencoders for Unsupervised Learning

An autoencoder is a self-supervised neural network trained to copy its input to its output via an information bottleneck.

### Architecture
An autoencoder consists of two continuous mappings:
1. **Encoder:** Maps input vector $x \in \mathbb{R}^d$ to a lower-dimensional latent representation $z \in \mathbb{R}^p$ ($p \ll d$):
   $$z = f_\phi(x) = \sigma(W_e x + b_e)$$
2. **Decoder:** Reconstructs the original vector from the latent code:
   $$\hat{x} = g_\theta(z) = \sigma(W_d z + b_d)$$

The network is trained end-to-end by minimizing reconstruction loss:
- For continuous data (Mean Squared Error):
  $$\mathcal{L}_{\text{MSE}}(x, \hat{x}) = \frac{1}{d} \sum_{j=1}^d (x_j - \hat{x}_j)^2$$
- For normalized data in $[0, 1]$ (Binary Cross-Entropy):
  $$\mathcal{L}_{\text{BCE}}(x, \hat{x}) = -\sum_{j=1}^d \left[ x_j \ln \hat{x}_j + (1 - x_j) \ln(1 - \hat{x}_j) \right]$$

When the encoder and decoder use linear activations and the loss is MSE, the optimal $p$-dimensional bottleneck spans the exact same subspace as standard PCA. Non-linear activation functions permit learning non-linear manifold topologies.

### Denoising Autoencoders (DAE)
To prevent the network from learning trivial identity functions, Vincent et al. (2008) introduced the Denoising Autoencoder. The input $x$ is corrupted by a stochastic process $\tilde{x} \sim q_D(\tilde{x} \mid x)$ (e.g., additive Gaussian noise $\mathcal{N}(0, \sigma^2 \mathbf{I})$ or masking noise). The objective forces the autoencoder to map $\tilde{x}$ back to the clean source $x$:

$$\mathcal{L}_{\text{DAE}} = \|x - g_\theta(f_\phi(\tilde{x}))\|_2^2$$

This encourages the latent space to capture the orthogonal projection back onto the clean data manifold.

### Anomaly Detection Methodology
Autoencoders provide an effective unsupervised anomaly detection framework:
1. Train the network exclusively on nominal (healthy/inlier) instances. The network learns the structural correlations of the nominal manifold.
2. During inference, evaluate the reconstruction error for incoming sample $x_{\text{test}}$:
   $$\text{Score}(x_{\text{test}}) = \|x_{\text{test}} - \hat{x}_{\text{test}}\|_2^2$$
3. Anomalous points do not conform to the learned nominal manifold. The decoder fails to accurately reconstruct these unseen structural arrangements, yielding high reconstruction error.
4. Classify samples exceeding a pre-calibrated threshold $\tau$ (e.g., 99th percentile of nominal validation error) as anomalies.

### Variational Autoencoders (VAE)
A standard autoencoder maps an input to a deterministic point $z \in \mathbb{R}^p$. A Variational Autoencoder (Kingma & Welling, 2013) is a directed probabilistic graphical model where the encoder outputs the parameters of a conditional probability distribution:

$$q_\phi(z \mid x) = \mathcal{N}(z \mid \boldsymbol{\mu}_\phi(x), \text{diag}(\boldsymbol{\sigma}_\phi^2(x)))$$

The objective maximizes the Evidence Lower Bound (ELBO):

$$\mathcal{L}_{\text{ELBO}}(\theta, \phi; x) = \mathbb{E}_{q_\phi(z \mid x)} [\ln p_\theta(x \mid z)] - D_{\text{KL}}(q_\phi(z \mid x) \parallel p(z))$$

where $p(z) = \mathcal{N}(\mathbf{0}, \mathbf{I})$ is the prior distribution.
- **Reconstruction Term:** Encourages faithful data reconstruction.
- **KL Divergence Term:** Regularizes the latent space toward a smooth standard normal distribution, preventing gaps.
- **Reparameterization Trick:** Direct sampling $z \sim \mathcal{N}(\boldsymbol{\mu}, \boldsymbol{\sigma}^2)$ has no analytical gradient with respect to $\phi$. The reparameterization trick decouples stochasticity:
  $$z = \boldsymbol{\mu}_\phi(x) + \boldsymbol{\sigma}_\phi(x) \odot \boldsymbol{\epsilon}, \quad \boldsymbol{\epsilon} \sim \mathcal{N}(\mathbf{0}, \mathbf{I})$$
  This allows backpropagation through $\boldsymbol{\mu}_\phi$ and $\boldsymbol{\sigma}_\phi$.

---

## 10. Cluster Validation Metrics

Evaluating clustering performance requires distinct strategies depending on whether external ground-truth labels are available.

### Internal Metrics (No Ground Truth)
1. **Silhouette Coefficient:** Measures cohesion relative to separation. Range $[-1, +1]$. Values above $0.5$ indicate well-defined clustering structure.
2. **Davies-Bouldin Index (DBI):** Evaluates the similarity between each cluster $S_i$ and its most similar counterpart $S_j$:
   $$R_{ij} = \frac{s_i + s_j}{d(\boldsymbol{\mu}_i, \boldsymbol{\mu}_j)}$$
   $$\text{DBI} = \frac{1}{K} \sum_{i=1}^K \max_{j \neq i} R_{ij}$$
   where $s_i$ is the average distance of samples in $S_i$ to centroid $\boldsymbol{\mu}_i$, and $d(\boldsymbol{\mu}_i, \boldsymbol{\mu}_j)$ is the centroid separation. **Lower values indicate better clustering (0 is optimal).**
3. **Calinski-Harabasz Index (Variance Ratio Criterion):** Ratio of between-cluster dispersion matrix $\mathbf{B}$ to within-cluster dispersion matrix $\mathbf{W}$:
   $$\text{CHI} = \frac{\text{Tr}(\mathbf{B})}{\text{Tr}(\mathbf{W})} \times \frac{N - K}{K - 1}$$
   **Higher values indicate denser, better-separated clusters.**

### External Metrics (Ground Truth Available)
When evaluating benchmark algorithms against true class labels $Y$:
1. **Adjusted Rand Index (ARI):** Computes pair agreement between true partitions $Y$ and cluster assignments $C$, corrected for chance:
   $$\text{ARI} = \frac{\text{Index} - \mathbb{E}[\text{Index}]}{\max(\text{Index}) - \mathbb{E}[\text{Index}]}$$
   Range $[-1, +1]$. $1.0$ represents identical clusterings; $0.0$ corresponds to random assignments.
2. **Normalized Mutual Information (NMI):** Information-theoretic metric measuring mutual dependence:
   $$\text{NMI}(Y, C) = \frac{2 I(Y; C)}{H(Y) + H(C)}$$
   where $I(Y; C)$ is mutual information and $H$ denotes entropy. Range $[0, 1]$. Invariant to label permutations.

---

## 11. Practical Considerations

### Feature Scaling
Distance-based clustering algorithms (K-Means, Hierarchical with Euclidean linkage, DBSCAN) rely directly on metric distances. If one feature has variance $\sigma_1^2 = 10000$ and another has $\sigma_2^2 = 1$, the first feature will dominate the distance calculation by four orders of magnitude. Features must be standardized ($z = \frac{x - \mu}{\sigma}$) or Min-Max scaled prior to clustering.

### Categorical Features
Standard Euclidean metrics are mathematically invalid for categorical variables. Strategies include:
- **Gower's Distance:** Computes metric distances for continuous features and simple matching coefficients for nominal categorical variables, normalizing the composite distance to $[0, 1]$.
- **K-Modes:** Adapts K-Means for discrete variables by substituting cluster means with cluster modes and replacing Euclidean distance with matching dissimilarity.

### The Curse of Dimensionality
As feature dimensionality $d$ increases:
1. Volume grows exponentially, making the data space sparse.
2. Distances concentrate: the relative difference between the distance to the nearest neighbor and the distance to the farthest neighbor approaches zero:
   $$\lim_{d \to \infty} \frac{\text{dist}_{\max} - \text{dist}_{\min}}{\text{dist}_{\min}} \to 0$$
3. Standard Euclidean distance loses discriminative capability.
*Mitigation:* Apply linear or non-linear dimensionality reduction (PCA, UMAP) to project data into a lower-dimensional subspace prior to density estimation or clustering.

---

## 12. End-to-End Implementation Code Examples

### Example 1: K-Means with Elbow Method and Silhouette Analysis

```python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.datasets import make_blobs
from sklearn.cluster import KMeans
from sklearn.metrics import silhouette_score, silhouette_samples

# Generate synthetic dataset with 4 distinct clusters
X, y_true = make_blobs(
    n_samples=600,
    n_features=2,
    centers=4,
    cluster_std=0.85,
    random_state=42
)

# Evaluate K-Means across a range of cluster candidates
k_range = range(2, 9)
inertias = []
silhouette_scores = []

for k in k_range:
    kmeans = KMeans(n_clusters=k, init='k-means++', n_init=10, random_state=42)
    labels = kmeans.fit_predict(X)
    inertias.append(kmeans.inertia_)
    silhouette_scores.append(silhouette_score(X, labels))

# Plot Elbow and Silhouette curves side by side
fig, axes = plt.subplots(1, 2, figsize=(14, 5))

axes[0].plot(k_range, inertias, marker='o', color='navy', lw=2)
axes[0].set_title("Elbow Method (Inertia vs. K)")
axes[0].set_xlabel("Number of Clusters (K)")
axes[0].set_ylabel("Within-Cluster Sum of Squares (Inertia)")
axes[0].grid(True, alpha=0.3)

axes[1].plot(k_range, silhouette_scores, marker='s', color='darkred', lw=2)
axes[1].set_title("Silhouette Score vs. K")
axes[1].set_xlabel("Number of Clusters (K)")
axes[1].set_ylabel("Mean Silhouette Coefficient")
axes[1].grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig("kmeans_selection.png", dpi=150)
plt.close()

# Fit optimal model (K=4)
optimal_kmeans = KMeans(n_clusters=4, init='k-means++', n_init=10, random_state=42)
optimal_labels = optimal_kmeans.fit_predict(X)
centroids = optimal_kmeans.cluster_centers_

print("K-Means Fitting Complete.")
print(f"Optimal Inertia (K=4): {optimal_kmeans.inertia_:.2f}")
print(f"Optimal Silhouette Score: {silhouette_score(X, optimal_labels):.4f}")
```

---

### Example 2: DBSCAN on Non-Convex Moon-Shaped Data

```python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.datasets import make_moons
from sklearn.cluster import DBSCAN, KMeans

# Generate non-convex interleaved two moons with additive noise
X_moons, _ = make_moons(n_samples=500, noise=0.08, random_state=42)

# Fit K-Means (which assumes convex/spherical clusters)
kmeans_moon = KMeans(n_clusters=2, init='k-means++', n_init=10, random_state=42)
kmeans_preds = kmeans_moon.fit_predict(X_moons)

# Fit DBSCAN (which identifies density-connected manifolds)
dbscan_moon = DBSCAN(eps=0.2, min_samples=5)
dbscan_preds = dbscan_moon.fit_predict(X_moons)

# Identify core points, border points, and noise points in DBSCAN
core_samples_mask = np.zeros_like(dbscan_preds, dtype=bool)
core_samples_mask[dbscan_moon.core_sample_indices_] = True

n_clusters_db = len(set(dbscan_preds)) - (1 if -1 in dbscan_preds else 0)
n_noise_ = np.sum(dbscan_preds == -1)

fig, axes = plt.subplots(1, 2, figsize=(14, 5))

# Plot K-Means Failure
axes[0].scatter(X_moons[:, 0], X_moons[:, 1], c=kmeans_preds, cmap='coolwarm', s=30, alpha=0.8)
axes[0].set_title("K-Means: Fails on Non-Convex Clusters")
axes[0].set_xlabel("Feature 1")
axes[0].set_ylabel("Feature 2")

# Plot DBSCAN Success
scatter = axes[1].scatter(
    X_moons[:, 0], X_moons[:, 1],
    c=dbscan_preds, cmap='viridis', s=30, alpha=0.8
)
axes[1].set_title(f"DBSCAN: Discovers Arbitrary Shapes (Clusters: {n_clusters_db}, Noise: {n_noise_})")
axes[1].set_xlabel("Feature 1")
axes[1].set_ylabel("Feature 2")

plt.tight_layout()
plt.savefig("dbscan_vs_kmeans.png", dpi=150)
plt.close()

print(f"DBSCAN identified {n_clusters_db} clusters and {n_noise_} noise points.")
```

---

### Example 3: PCA from Scratch and Scikit-Learn Validation

```python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.datasets import load_wine
from sklearn.preprocessing import StandardScaler
from sklearn.decomposition import PCA

# Load multidimensional Wine classification dataset
wine = load_wine()
X_raw = wine.data
y_wine = wine.target

# Step 1: Standardize features to mean=0, variance=1
scaler = StandardScaler()
X_std = scaler.fit_transform(X_raw)

# Step 2: Compute Sample Covariance Matrix
n_samples = X_std.shape[0]
cov_matrix = np.dot(X_std.T, X_std) / (n_samples - 1)

# Step 3: Perform Eigendecomposition on Covariance Matrix
eigenvalues, eigenvectors = np.linalg.eigh(cov_matrix)

# Sort eigenvalues and eigenvectors in descending order
sort_indices = np.argsort(eigenvalues)[::-1]
eigenvalues_sorted = eigenvalues[sort_indices]
eigenvectors_sorted = eigenvectors[:, sort_indices]

# Compute Explained Variance Ratio
total_variance = np.sum(eigenvalues_sorted)
evr_scratch = eigenvalues_sorted / total_variance

# Project data onto top 2 eigenvectors
projection_matrix_scratch = eigenvectors_sorted[:, :2]
X_pca_scratch = np.dot(X_std, projection_matrix_scratch)

# Validate against scikit-learn PCA
pca_sklearn = PCA(n_components=2)
X_pca_sklearn = pca_sklearn.fit_transform(X_std)

# Verify numerical equivalence (up to eigenvector sign flip)
diff = np.abs(np.abs(X_pca_scratch) - np.abs(X_pca_sklearn))
print(f"Max absolute projection discrepancy: {np.max(diff):.2e}")
print(f"Top 2 Explained Variance Ratios (Scratch): {evr_scratch[:2]}")
print(f"Top 2 Explained Variance Ratios (Sklearn): {pca_sklearn.explained_variance_ratio_}")

# Plot Scree Plot and 2D Projection
pca_full = PCA().fit(X_std)
cum_var = np.cumsum(pca_full.explained_variance_ratio_)

fig, axes = plt.subplots(1, 2, figsize=(14, 5))

axes[0].plot(range(1, len(cum_var) + 1), cum_var, marker='o', color='purple', lw=2)
axes[0].axhline(y=0.95, color='red', linestyle='--', label='95% Explained Variance')
axes[0].set_title("PCA Scree Plot (Cumulative Variance)")
axes[0].set_xlabel("Number of Principal Components")
axes[0].set_ylabel("Cumulative Explained Variance")
axes[0].legend()
axes[0].grid(True, alpha=0.3)

scatter = axes[1].scatter(
    X_pca_sklearn[:, 0], X_pca_sklearn[:, 1],
    c=y_wine, cmap='Set1', s=40, edgecolors='k', alpha=0.8
)
axes[1].set_title("Wine Dataset: 2D PCA Projection")
axes[1].set_xlabel(f"PC1 ({pca_sklearn.explained_variance_ratio_[0]*100:.1f}%)")
axes[1].set_ylabel(f"PC2 ({pca_sklearn.explained_variance_ratio_[1]*100:.1f}%)")

plt.tight_layout()
plt.savefig("pca_analysis.png", dpi=150)
plt.close()
```

---

### Example 4: t-SNE Visualization Across Multiple Perplexity Values

```python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.datasets import load_digits
from sklearn.manifold import TSNE

# Load 8x8 handwritten digits dataset (64 dimensions)
digits = load_digits()
X_digits = digits.data[:800]  # Subset for fast computation
y_digits = digits.target[:800]

perplexities = [5, 30, 50]
fig, axes = plt.subplots(1, 3, figsize=(18, 5))

for idx, perp in enumerate(perplexities):
    tsne = TSNE(
        n_components=2,
        perplexity=perp,
        learning_rate='auto',
        init='pca',
        random_state=42,
        n_iter=1000
    )
    X_embedded = tsne.fit_predict(X_digits)
    
    scatter = axes[idx].scatter(
        X_embedded[:, 0], X_embedded[:, 1],
        c=y_digits, cmap='tab10', s=25, alpha=0.75
    )
    axes[idx].set_title(f"t-SNE (Perplexity = {perp})")
    axes[idx].set_xlabel("Dimension 1")
    axes[idx].set_ylabel("Dimension 2")

plt.tight_layout()
plt.savefig("tsne_perplexities.png", dpi=150)
plt.close()

print("t-SNE Embeddings Generated across perplexities [5, 30, 50].")
```

---

### Example 5: PyTorch Autoencoder for Anomaly Detection

```python
import torch
import torch.nn as nn
import torch.optim as optim
from torch.utils.data import DataLoader, TensorDataset
import numpy as np
import matplotlib.pyplot as plt

# Set random seeds for reproducibility
torch.manual_seed(42)
np.random.seed(42)

# Generate synthetic nominal data (10-dimensional manifold)
n_nominal = 3000
feature_dim = 16
latent_dim = 4

# Nominal data has linear correlations with Gaussian noise
true_basis = np.random.randn(latent_dim, feature_dim)
z_nominal = np.random.randn(n_nominal, latent_dim)
X_nominal = np.dot(z_nominal, true_basis) + 0.1 * np.random.randn(n_nominal, feature_dim)

# Generate synthetic anomalies (independent uniform noise)
n_anomalies = 150
X_anomalies = np.random.uniform(low=-4.0, high=4.0, size=(n_anomalies, feature_dim))

# Train / Test split on nominal data
split_idx = int(0.8 * n_nominal)
X_train = torch.tensor(X_nominal[:split_idx], dtype=torch.float32)
X_val_nominal = torch.tensor(X_nominal[split_idx:], dtype=torch.float32)
X_test_anomalies = torch.tensor(X_anomalies, dtype=torch.float32)

train_loader = DataLoader(TensorDataset(X_train), batch_size=64, shuffle=True)

# Define Autoencoder Architecture
class AnomalyAutoencoder(nn.Module):
    def __init__(self, input_dim, bottleneck_dim):
        super(AnomalyAutoencoder, self).__init__()
        self.encoder = nn.Sequential(
            nn.Linear(input_dim, 10),
            nn.LeakyReLU(0.2),
            nn.Linear(10, bottleneck_dim)
        )
        self.decoder = nn.Sequential(
            nn.Linear(bottleneck_dim, 10),
            nn.LeakyReLU(0.2),
            nn.Linear(10, input_dim)
        )

    def forward(self, x):
        encoded = self.encoder(x)
        decoded = self.decoder(encoded)
        return decoded

# Initialize Model, Loss, and Optimizer
model = AnomalyAutoencoder(input_dim=feature_dim, bottleneck_dim=latent_dim)
criterion = nn.MSELoss()
optimizer = optim.Adam(model.parameters(), lr=0.005, weight_decay=1e-5)

# Training Loop
epochs = 30
model.train()
for epoch in range(epochs):
    epoch_loss = 0.0
    for batch in train_loader:
        inputs = batch[0]
        optimizer.zero_grad()
        outputs = model(inputs)
        loss = criterion(outputs, inputs)
        loss.backward()
        optimizer.step()
        epoch_loss += loss.item() * inputs.size(0)
    epoch_loss /= len(train_loader.dataset)

# Inference and Reconstruction Loss Computation
model.eval()
with torch.no_grad():
    recon_val_nominal = model(X_val_nominal)
    recon_anomalies = model(X_test_anomalies)

    mse_nominal = torch.mean((X_val_nominal - recon_val_nominal) ** 2, dim=1).numpy()
    mse_anomalies = torch.mean((X_test_anomalies - recon_anomalies) ** 2, dim=1).numpy()

# Calibrate anomaly threshold at 98th percentile of nominal errors
threshold = np.percentile(mse_nominal, 98)

# Evaluate Anomaly Detection Metrics
false_positive_rate = np.mean(mse_nominal > threshold)
true_positive_rate = np.mean(mse_anomalies > threshold)

print(f"Calibrated Anomaly Threshold: {threshold:.4f}")
print(f"Validation False Positive Rate (Nominal): {false_positive_rate:.4f}")
print(f"Anomaly Detection Recall (True Positive Rate): {true_positive_rate:.4f}")

# Plot Reconstruction Error Distributions
plt.figure(figsize=(9, 5))
plt.hist(mse_nominal, bins=40, alpha=0.6, color='blue', label='Nominal Validation Data', density=True)
plt.hist(mse_anomalies, bins=40, alpha=0.6, color='crimson', label='Synthetic Anomalies', density=True)
plt.axvline(x=threshold, color='black', linestyle='--', lw=2, label=f'Decision Threshold ({threshold:.2f})')
plt.title("Autoencoder Anomaly Detection: Reconstruction Error Separation")
plt.xlabel("Reconstruction MSE")
plt.ylabel("Density")
plt.legend()
plt.tight_layout()
plt.savefig("autoencoder_anomaly_detection.png", dpi=150)
plt.close()
```
