# Questions and Answers: Unsupervised Learning

---

### Question 1: Explain the K-Means algorithm step by step and what K-Means++ improves.

**Answer:**
K-Means partitions an unlabeled dataset $X \in \mathbb{R}^{N \times d}$ into $K$ disjoint clusters by minimizing the Within-Cluster Sum of Squares (inertia) $J = \sum_{k=1}^K \sum_{x \in S_k} \|x - \boldsymbol{\mu}_k\|_2^2$.

The classical Lloyd's algorithm executes four sequential stages:
1. **Centroid Initialization:** Pick $K$ initial points in $\mathbb{R}^d$ to serve as candidate cluster means $\{\boldsymbol{\mu}_1, \dots, \boldsymbol{\mu}_K\}$.
2. **Assignment Step:** Assign each sample $x_i$ to its closest centroid based on Euclidean distance:
   $$c_i = \arg\min_{k \in \{1, \dots, K\}} \|x_i - \boldsymbol{\mu}_k\|_2^2$$
3. **Centroid Update Step:** Recalculate each centroid as the geometric mean of all points assigned to that cluster:
   $$\boldsymbol{\mu}_k = \frac{1}{|S_k|} \sum_{x_i \in S_k} x_i$$
4. **Convergence Check:** Recompute assignments and centroids iteratively until centroids stabilize within tolerance $\epsilon$ or assignments do not change.

Standard Lloyd's algorithm initializes centroids uniformly at random. If two centroids are initialized close to one another in the same true cluster, the algorithm easily becomes trapped in poor local minima with suboptimal inertia.

K-Means++ improves initialization by spreading out initial centroids:
- The first centroid $\boldsymbol{\mu}_1$ is selected uniformly at random from the dataset.
- For all remaining points $x_i$, compute $D(x_i)$, the shortest Euclidean distance from $x_i$ to the closest already chosen centroid.
- The next centroid is sampled from the remaining points according to the probability distribution:
  $$P(x_i) = \frac{D(x_i)^2}{\sum_{j=1}^N D(x_j)^2}$$
- This process repeats until $K$ centroids are selected.

By favoring points far from existing centroids, K-Means++ achieves an $\mathcal{O}(\log K)$ competitive bound against the optimal clustering, drastically reducing convergence time and convergence to degenerate local minima.

```python
from sklearn.cluster import KMeans

# k-means++ is the default initialization strategy in scikit-learn
kmeans = KMeans(n_clusters=4, init='k-means++', n_init=10, max_iter=300, random_state=42)
cluster_labels = kmeans.fit_predict(X)
print("Final Inertia:", kmeans.inertia_)
```

---

### Question 2: How do you choose the optimal number of clusters in K-Means?

**Answer:**
Because K-Means requires specifying $K$ prior to execution, practitioners rely on quantitative diagnostics: the Elbow Method and Silhouette Analysis.

**The Elbow Method:**
Inertia (within-cluster sum of squares) decreases monotonically as $K$ increases because additional centroids provide more degrees of freedom. At $K = N$, inertia reaches zero.
- Plot inertia as a function of $K$.
- Look for the point of diminishing returns ("elbow point"), where the slope decreases sharply.
- The elbow represents the optimal trade-off between compactness and model complexity.
- If clusters overlap or vary in density, the elbow may be ambiguous.

**The Silhouette Method:**
The silhouette coefficient evaluates how isolated each cluster is from its neighboring clusters. For each sample $x_i$:
$$s(i) = \frac{b(i) - a(i)}{\max(a(i), b(i))}$$
where $a(i)$ is the mean intra-cluster distance to points in the same cluster, and $b(i)$ is the mean nearest-cluster distance.
- Average silhouette scores across all samples for each candidate $K$.
- The $K$ value maximizing the mean silhouette score indicates the most distinct clustering configuration.

```python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.cluster import KMeans
from sklearn.metrics import silhouette_score

k_values = range(2, 9)
inertias, silhouettes = [], []

for k in k_values:
    km = KMeans(n_clusters=k, init='k-means++', n_init=10, random_state=42)
    labels = km.fit_predict(X)
    inertias.append(km.inertia_)
    silhouettes.append(silhouette_score(X, labels))

best_k_silhouette = k_values[np.argmax(silhouettes)]
print(f"Optimal K via Silhouette: {best_k_silhouette} (Score: {max(silhouettes):.3f})")
```

---

### Question 3: What is DBSCAN and what are its advantages over K-Means?

**Answer:**
DBSCAN (Density-Based Spatial Clustering of Applications with Noise) is a non-parametric clustering algorithm that defines clusters as continuous regions of high point density separated by regions of low density.

Points are categorized based on two parameters: neighborhood radius ($\varepsilon$) and minimum neighbor count ($\text{min\_samples}$):
- **Core Point:** Has at least $\text{min\_samples}$ within its $\varepsilon$-neighborhood.
- **Border Point:** Has fewer than $\text{min\_samples}$ in its neighborhood, but falls within $\varepsilon$ of a core point.
- **Noise Point:** Neither a core nor a border point; assigned cluster label $-1$.

DBSCAN expands clusters by connecting mutually density-reachable core points and absorbing border points.

**Key Advantages over K-Means:**
1. **Arbitrary Geometric Shapes:** K-Means implicitly assumes convex, spherical clusters due to its Euclidean centroid minimization. DBSCAN discovers non-convex, manifold structures such as concentric rings, interleaved arcs, or serpentine ribbons.
2. **Robust Noise Handling:** K-Means forces every single point—including extreme anomalies—into a cluster, which distorts centroid positions. DBSCAN isolates noise explicitly.
3. **No Prior $K$ Specification:** DBSCAN discovers the number of clusters automatically based on local density properties.

```python
from sklearn.cluster import DBSCAN

# eps and min_samples govern density boundaries
dbscan = DBSCAN(eps=0.3, min_samples=10, metric='euclidean')
labels = dbscan.fit_predict(X)

n_clusters = len(set(labels)) - (1 if -1 in labels else 0)
n_noise = np.sum(labels == -1)
print(f"Identified {n_clusters} clusters and {n_noise} noise points.")
```

---

### Question 4: What is the difference between single-linkage and Ward linkage in hierarchical clustering?

**Answer:**
In agglomerative hierarchical clustering, the linkage criterion defines how pairwise dissimilarity between two clusters $A$ and $B$ is measured when deciding which pair to merge.

**Single Linkage (Minimum Distance):**
$$D_{\text{single}}(A, B) = \min_{x \in A, y \in B} d(x, y)$$
- Measures the shortest Euclidean distance between any single point in $A$ and any point in $B$.
- **Behavior:** Capable of tracking non-elliptical, elongated cluster structures.
- **Flaw (Chaining Effect):** Highly sensitive to noise. A sparse trail of outlier points between two distinct clusters can cause single linkage to merge them prematurely into a long, thin chain.

**Ward's Linkage (Minimum Variance):**
$$\Delta \text{ESS}_{AB} = \frac{|A||B|}{|A| + |B|} \|\boldsymbol{\mu}_A - \boldsymbol{\mu}_B\|_2^2$$
- Measures the increase in the total Within-Cluster Sum of Squares (Error Sum of Squares) that would occur if clusters $A$ and $B$ were merged.
- **Behavior:** Heavily penalizes merges between distant centroids or clusters with large radii.
- **Outcome:** Produces compact, balanced, spherical clusters with low intra-cluster variance, mirroring K-Means while maintaining a full hierarchical tree structure.

```python
from scipy.cluster.hierarchy import linkage, dendrogram
import matplotlib.pyplot as plt

# Compute linkage matrices
linkage_single = linkage(X, method='single', metric='euclidean')
linkage_ward = linkage(X, method='ward', metric='euclidean')

# Ward's linkage produces balanced dendrogram branches
plt.figure(figsize=(10, 4))
dendrogram(linkage_ward, truncate_mode='lastp', p=10)
plt.title("Agglomerative Dendrogram (Ward Linkage)")
plt.xlabel("Cluster Size")
plt.ylabel("Ward Distance Threshold")
plt.show()
```

---

### Question 5: How does PCA work mathematically? What is the covariance matrix and why do we decompose it?

**Answer:**
Principal Component Analysis (PCA) identifies an orthogonal coordinate basis that maximizes the variance of projected data points, which is mathematically equivalent to minimizing the orthogonal reconstruction error.

**Mathematical Formulation:**
1. **Centering:** Mean-center the data matrix $\mathbf{X} \in \mathbb{R}^{N \times d}$ such that $\frac{1}{N}\sum_{i=1}^N x_{ij} = 0$.
2. **Covariance Matrix:** Compute the sample covariance matrix $\mathbf{C} \in \mathbb{R}^{d \times d}$:
   $$\mathbf{C} = \frac{1}{N - 1} \mathbf{X}^T \mathbf{X}$$
   The diagonal element $C_{jj}$ represents the sample variance of feature $j$, while off-diagonal elements $C_{jk}$ represent the pairwise covariance between features $j$ and $k$.
3. **Variance Maximization:** Projecting centered data onto a unit direction vector $\mathbf{v}$ yields coordinates $\mathbf{z} = \mathbf{X}\mathbf{v}$ with variance $\mathbf{v}^T \mathbf{C} \mathbf{v}$. Maximizing this subject to $\|\mathbf{v}\|_2 = 1$ via Lagrange multipliers gives:
   $$\nabla_{\mathbf{v}} [\mathbf{v}^T \mathbf{C} \mathbf{v} - \lambda (\mathbf{v}^T \mathbf{v} - 1)] = 0 \implies \mathbf{C} \mathbf{v} = \lambda \mathbf{v}$$
   This is the standard eigenvalue equation.
4. **Decomposition Purpose:** Eigendecomposition diagonalizes $\mathbf{C}$:
   $$\mathbf{C} = \mathbf{V} \boldsymbol{\Lambda} \mathbf{V}^T$$
   - The eigenvectors ($\mathbf{V}$) define the orthogonal principal axes.
   - The eigenvalues ($\boldsymbol{\Lambda}$) indicate the variance preserved along each axis.
   - Truncating to the top $p$ eigenvectors compresses data into $\mathbb{R}^{N \times p}$ while retaining maximum variance.

```python
import numpy as np

# Centering
X_centered = X - np.mean(X, axis=0)

# Covariance matrix calculation
cov_matrix = np.dot(X_centered.T, X_centered) / (X.shape[0] - 1)

# Eigendecomposition
eigenvalues, eigenvectors = np.linalg.eigh(cov_matrix)
sort_order = np.argsort(eigenvalues)[::-1]
eigenvalues = eigenvalues[sort_order]
eigenvectors = eigenvectors[:, sort_order]

# Projection onto top 2 components
Z = np.dot(X_centered, eigenvectors[:, :2])
```

---

### Question 6: What is the difference between PCA and t-SNE and when should you use each?

**Answer:**
PCA and t-SNE represent fundamentally different paradigms of dimensionality reduction:

| Property | Principal Component Analysis (PCA) | t-Distributed Stochastic Neighbor Embedding (t-SNE) |
|---|---|---|
| Transformation Type | Linear, orthogonal projection | Non-linear, manifold embedding |
| Preserved Structure | Global variance and pairwise Euclidean distances | Local neighborhood affinities |
| Out-of-sample Mapping | Supported: $\mathbf{Z}_{\text{new}} = \mathbf{X}_{\text{new}} \mathbf{V}_p$ | Not supported: requires full re-optimization |
| Downstream ML Utility | Suitable for feature extraction and compression | Strictly exploratory visualization |
| Computational Scaling | Fast, $\mathcal{O}(d^2 N + d^3)$ or SVD $\mathcal{O}(d N \min(N, d))$ | Slower, $\mathcal{O}(N \log N)$ via Barnes-Hut |
| Determinism | Deterministic (exact analytical solution) | Stochastic (depends on random initialization and perplexity) |

**When to Use PCA:**
- As a feature preprocessing step before training linear models, SVMs, or neural networks.
- When you need to preserve global variance and reduce collinearity.
- When transforming streaming or new test samples in production.

**When to Use t-SNE:**
- For 2D or 3D qualitative visualizations of high-dimensional clusters (e.g., single-cell RNA-seq, word embeddings, image feature representations).
- When data resides on complex non-linear manifolds that linear planes fail to capture.

```python
from sklearn.decomposition import PCA
from sklearn.manifold import TSNE

# Feature preprocessing for models: PCA
pca = PCA(n_components=10)
X_features = pca.fit_transform(X_train)

# Qualitative visual inspection: t-SNE
tsne = TSNE(n_components=2, perplexity=30, random_state=42)
X_2d_viz = tsne.fit_transform(X_features)
```

---

### Question 7: What is the EM algorithm in Gaussian Mixture Models?

**Answer:**
The Expectation-Maximization (EM) algorithm is an optimization technique used to find maximum likelihood estimates for parameters in probabilistic models with unobserved latent variables.

In Gaussian Mixture Models, the observed sample $x_i$ is assumed to be generated by one of $K$ latent Gaussian components denoted by indicator $z_i \in \{1, \dots, K\}$. Because $z_i$ is unobserved, direct maximization of the marginal log-likelihood $\sum_{i=1}^N \ln \left( \sum_{k=1}^K \pi_k \mathcal{N}(x_i \mid \boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k) \right)$ contains a sum inside the logarithm and has no closed-form solution.

The EM algorithm resolves this iteratively:

1. **E-Step (Expectation):**
   Calculate the conditional expectation of the latent variables given current parameter estimates $\boldsymbol{\theta}^{(t)} = \{\pi_k, \boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k\}$. This yields the posterior responsibilities $\gamma_{ik}$:
   $$\gamma_{ik} = p(z_i = k \mid x_i, \boldsymbol{\theta}^{(t)}) = \frac{\pi_k^{(t)} \mathcal{N}(x_i \mid \boldsymbol{\mu}_k^{(t)}, \boldsymbol{\Sigma}_k^{(t)})}{\sum_{j=1}^K \pi_j^{(t)} \mathcal{N}(x_i \mid \boldsymbol{\mu}_j^{(t)}, \boldsymbol{\Sigma}_j^{(t)})}$$

2. **M-Step (Maximization):**
   Update the parameters to maximize the expected complete-data log-likelihood using weights $\gamma_{ik}$:
   $$N_k = \sum_{i=1}^N \gamma_{ik}, \quad \pi_k^{(t+1)} = \frac{N_k}{N}$$
   $$\boldsymbol{\mu}_k^{(t+1)} = \frac{1}{N_k} \sum_{i=1}^N \gamma_{ik} x_i$$
   $$\boldsymbol{\Sigma}_k^{(t+1)} = \frac{1}{N_k} \sum_{i=1}^N \gamma_{ik} (x_i - \boldsymbol{\mu}_k^{(t+1)})(x_i - \boldsymbol{\mu}_k^{(t+1)})^T$$

The EM algorithm guarantees that the marginal likelihood increases monotonically with each iteration until reaching a stationary point.

```python
from sklearn.mixture import GaussianMixture

gmm = GaussianMixture(n_components=3, covariance_type='full', max_iter=100, random_state=42)
gmm.fit(X)

# Posterior responsibilities for soft cluster membership
responsibilities = gmm.predict_proba(X)
print("Component Weights (pi):", gmm.weights_)
```

---

### Question 8: What are the key parameters in DBSCAN and how do you tune them?

**Answer:**
DBSCAN clustering depends on two key hyperparameters:
1. **`min_samples` (minPts):** The minimum number of points required within distance $\varepsilon$ to establish a core point.
2. **`eps` ($\varepsilon$):** The maximum Euclidean radius defining the neighborhood of a point.

**Heuristics for Tuning `min_samples`:**
- A general baseline is $\text{min\_samples} \ge d + 1$, where $d$ is feature dimensionality.
- For noisy, large-scale datasets, setting $\text{min\_samples} = 2d$ provides better stability against outlier chaining.

**Heuristics for Tuning `eps` via the K-Distance Graph:**
1. Fix $k = \text{min\_samples} - 1$.
2. For every point in the dataset, compute its Euclidean distance to its $k$-th nearest neighbor.
3. Sort these $k$-distances in ascending order and plot them.
4. Locate the sharp inflection point ("knee" or "elbow") in the curve:
   - Distances below the knee correspond to points within dense clusters.
   - Distances above the knee correspond to noise or sparse boundary points.
   - The $y$-axis value at this knee serves as the optimal $\varepsilon$.

```python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.neighbors import NearestNeighbors

k = 5
neighbors = NearestNeighbors(n_neighbors=k)
neighbors_fit = neighbors.fit(X)
distances, _ = neighbors_fit.kneighbors(X)

# Sort distance to k-th nearest neighbor
k_distances = np.sort(distances[:, k - 1])

plt.figure(figsize=(8, 4))
plt.plot(k_distances)
plt.title("K-Distance Graph for DBSCAN Epsilon Tuning")
plt.xlabel("Points Sorted by Distance")
plt.ylabel(f"{k}-NN Distance")
plt.grid(True)
plt.show()
```

---

### Question 9: What does the silhouette score measure and what is a good value?

**Answer:**
The Silhouette Coefficient measures how well an individual data point fits within its assigned cluster compared to neighboring clusters, balancing cluster tightness (cohesion) against cluster separation.

For sample $i$ assigned to cluster $A$:
$$s(i) = \frac{b(i) - a(i)}{\max(a(i), b(i))}$$
where:
- $a(i)$ is the mean Euclidean distance from sample $i$ to all other points within its own cluster $A$.
- $b(i)$ is the mean Euclidean distance from sample $i$ to all points in the nearest neighboring cluster $B \neq A$.

**Score Interpretation:**
- $s(i) \approx +1$: $a(i) \ll b(i)$. The point is tightly grouped within its cluster and well-separated from other clusters.
- $s(i) \approx 0$: $a(i) \approx b(i)$. The point lies along the decision boundary between two clusters.
- $s(i) < 0$: $a(i) > b(i)$. The point is on average closer to a neighboring cluster than its assigned cluster, indicating a poor assignment.

**Practical Thresholds for Mean Silhouette Score:**
- **0.71 to 1.00:** Strong structure; clusters are distinct and compact.
- **0.51 to 0.70:** Reasonable structure; clusters are clearly formed.
- **0.26 to 0.50:** Weak or overlapping structure.
- **$\le 0.25$:** No substantial clustering structure found.

```python
from sklearn.metrics import silhouette_score, silhouette_samples

score = silhouette_score(X, labels)
sample_scores = silhouette_samples(X, labels)
print(f"Dataset Mean Silhouette Score: {score:.3f}")
print(f"Fraction of negative samples: {np.mean(sample_scores < 0):.2%}")
```

---

### Question 10: What is UMAP and how does it differ from t-SNE?

**Answer:**
Uniform Manifold Approximation and Projection (UMAP) is a non-linear dimensionality reduction algorithm based on Riemannian geometry and algebraic topology. It constructs a fuzzy simplicial set representation of the high-dimensional data manifold and optimizes a low-dimensional layout to match its topology.

**Key Technical Differences from t-SNE:**

1. **Theoretical Formulation:**
   - t-SNE minimizes Kullback-Leibler divergence between high- and low-dimensional Gaussian/Student-t distributions.
   - UMAP minimizes fuzzy set cross-entropy, which includes both an attractive term (preserving local neighbors) and a repulsive term (repelling non-neighbors, preserving global topology).

2. **Global Structure Preservation:**
   - In t-SNE, distances between separated clusters are largely arbitrary.
   - UMAP preserves relative distances and broad relationships between distant clusters much more faithfully.

3. **Computational Scalability:**
   - t-SNE scales as $\mathcal{O}(N \log N)$ using Barnes-Hut quad-trees, which becomes slow for $N > 100,000$.
   - UMAP uses Nearest Neighbor Descent and stochastic gradient descent, scaling effectively to millions of points.

4. **Out-of-Sample Transform:**
   - Standard t-SNE cannot project new samples without re-running optimization.
   - UMAP provides a `.transform()` method to project unseen test data into the existing embedding space.

```python
import umap

# UMAP preserves both local and macroscopic manifold structure
reducer = umap.UMAP(n_neighbors=15, min_dist=0.1, n_components=2, metric='euclidean', random_state=42)
embedding = reducer.fit_transform(X_train)

# Transform new test samples
test_embedding = reducer.transform(X_test)
```

---

### Question 11: Why must you standardize features before applying PCA?

**Answer:**
Principal Component Analysis finds orthogonal axes that maximize sample variance $\text{Var}(\mathbf{X}\mathbf{v}) = \mathbf{v}^T \mathbf{C} \mathbf{v}$. The sample covariance between features $j$ and $k$ is directly proportional to the scale of the original features:

$$C_{jk} = \frac{1}{N - 1} \sum_{i=1}^N (x_{ij} - \bar{x}_j)(x_{ik} - \bar{x}_k)$$

If features have different units or measurement scales, unscaled features will distort the analysis:
- Consider a dataset with feature $x_1$ = annual salary in dollars ($\sigma_1 \approx 25,000$) and feature $x_2$ = years of education ($\sigma_2 \approx 3$).
- The variance of salary is roughly $(25000)^2 = 625,000,000$, whereas the variance of education is $9$.
- Without scaling, the first principal component will align almost entirely along salary, simply because of its unit of measurement, even if education is more informative.

**Standardization (Z-score Scaling):**
Transforming each feature to zero mean and unit variance ($z = \frac{x - \mu}{\sigma}$) ensures every feature contributes equally to the initial variance budget. Performing PCA on standardized data is mathematically equivalent to computing the eigendecomposition of the feature **correlation matrix** rather than the covariance matrix.

```python
from sklearn.preprocessing import StandardScaler
from sklearn.decomposition import PCA

# Mandatory standard scaler before PCA
scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)

pca = PCA(n_components=2)
X_projected = pca.fit_transform(X_scaled)
print("Explained variance ratio:", pca.explained_variance_ratio_)
```

---

### Question 12: How do autoencoders detect anomalies?

**Answer:**
Autoencoders perform unsupervised anomaly detection by learning a compressed representation of normal data patterns and identifying observations that deviate from them.

**Mechanism:**
1. **Training Phase:**
   The network (encoder $f_\phi$ and decoder $g_\theta$) is trained exclusively on normal (nominal) data.
   Through an information bottleneck of lower dimensionality ($p \ll d$), the network is forced to learn the dominant correlations and low-dimensional manifold structure of nominal instances:
   $$\min_{\phi, \theta} \frac{1}{N} \sum_{i=1}^N \|x_i - g_\theta(f_\phi(x_i))\|_2^2$$
2. **Inference Phase:**
   When an unseen sample $x^*$ is passed through the network, the autoencoder reconstructs it: $\hat{x}^* = g_\theta(f_\phi(x^*))$.
3. **Reconstruction Error as Anomaly Score:**
   - **Nominal Sample:** Conforms to the learned manifold. The decoder reconstructs it accurately, resulting in a low reconstruction error $\|x^* - \hat{x}^*\|_2^2$.
   - **Anomalous Sample:** Lies off the normal manifold. The bottleneck cannot encode its anomalous patterns, so the decoder fails to reconstruct it accurately, producing a high reconstruction error.
4. **Decision Boundary:**
   Anomalies are flagged when reconstruction error exceeds a threshold $\tau$, typically set using a high percentile (e.g., 99th percentile) of nominal validation errors.

```python
import torch
import numpy as np

# Compute sample-wise MSE reconstruction loss
model.eval()
with torch.no_grad():
    x_tensor = torch.tensor(X_test, dtype=torch.float32)
    x_reconstructed = model(x_tensor)
    reconstruction_errors = torch.mean((x_tensor - x_reconstructed)**2, dim=1).numpy()

# Classify points exceeding threshold as anomalous
threshold = np.percentile(nominal_val_errors, 99)
is_anomaly = reconstruction_errors > threshold
```

---

### Question 13: What is the crowding problem in t-SNE and how does using the t-distribution solve it?

**Answer:**
The **crowding problem** arises when attempting to map high-dimensional manifolds into a low-dimensional Euclidean space (e.g., 2D or 3D).

**The Geometric Cause:**
In high-dimensional space $\mathbb{R}^d$, the volume of a hypersphere scales with radius as $V(r) \propto r^d$. At $d = 50$ or $100$, an enormous volume exists at moderate distances from any reference point.
When projecting into $\mathbb{R}^2$, the available area scales only quadratically ($r^2$). There is simply not enough physical area in 2D to accommodate all points that are moderately distant in high-dimensional space without collapsing them toward the center and crushing separate clusters together.

**The t-Distribution Solution:**
Earlier neighbor embedding methods (SNE) used a Gaussian distribution in both high- and low-dimensional spaces:
$$q_{ij} \propto \exp(-\|y_i - y_j\|_2^2)$$
Because the Gaussian distribution decays exponentially fast ($\exp(-r^2)$), moderately distant points in 2D were assigned near-zero probabilities unless pulled very close together.

t-SNE replaces the low-dimensional Gaussian with a Student's t-distribution with 1 degree of freedom (standard Cauchy distribution):
$$q_{ij} \propto \left(1 + \|y_i - y_j\|_2^2\right)^{-1}$$
The heavy polynomial tail of the Student's t-distribution decays as $\frac{1}{r^2}$ instead of $\exp(-r^2)$. This means:
- Moderate distances in high-dimensional space map to substantially larger distances in low-dimensional space to achieve the same probability value $q_{ij} = p_{ij}$.
- Dissimilar clusters are pushed apart, eliminating the crowding problem and revealing clear cluster boundaries in 2D visualizations.

```python
import numpy as np
import matplotlib.pyplot as plt

r = np.linspace(0, 4, 200)
gaussian_tail = np.exp(-r**2)
cauchy_tail = 1.0 / (1.0 + r**2)

plt.figure(figsize=(7, 4))
plt.plot(r, gaussian_tail, label='Gaussian (SNE)', color='red')
plt.plot(r, cauchy_tail, label="Student-t df=1 (t-SNE)", color='blue', lw=2)
plt.title("Comparison of Low-Dimensional Affinity Kernels")
plt.xlabel("Distance in Embedding Space (r)")
plt.ylabel("Affinity Density")
plt.legend()
plt.show()
```

---

### Question 14: What is the difference between internal and external cluster validation metrics?

**Answer:**
Cluster validation evaluates the quality and reliability of partitions generated by clustering algorithms. Validation metrics fall into two distinct categories based on whether ground-truth reference labels are available:

**Internal Validation Metrics:**
Internal metrics evaluate cluster quality using only the geometry and distribution of the input data points, without any external reference labels.
- **Silhouette Coefficient:** Measures relative cluster compactness versus separation (optimal near $+1$).
- **Davies-Bouldin Index:** Measures average similarity between each cluster and its most similar counterpart (lower is better; $0$ is optimal).
- **Calinski-Harabasz Index:** Evaluates the ratio of between-cluster dispersion to within-cluster dispersion (higher is better).
- **Primary Use Case:** Model selection in real-world unsupervised pipelines (e.g., determining the optimal $K$, comparing linkage criteria).

**External Validation Metrics:**
External metrics compare algorithm-generated cluster partitions against pre-existing ground-truth class labels.
- **Adjusted Rand Index (ARI):** Measures the proportion of sample pairs grouped together or separated in both partitions, corrected for chance (range $[-1, +1]$).
- **Normalized Mutual Information (NMI):** Quantifies shared information between true class labels and cluster assignments, normalized by entropy (range $[0, 1]$).
- **Primary Use Case:** Academic benchmarking and algorithm comparison on standardized datasets where ground-truth classes are known.

```python
from sklearn.metrics import silhouette_score, davies_bouldin_score
from sklearn.metrics import adjusted_rand_score, normalized_mutual_info_score

# Internal metrics (unsupervised setting)
sil = silhouette_score(X, cluster_preds)
dbi = davies_bouldin_score(X, cluster_preds)
print(f"Internal Validation -> Silhouette: {sil:.3f}, Davies-Bouldin: {dbi:.3f}")

# External metrics (supervised benchmark comparison)
ari = adjusted_rand_score(y_true, cluster_preds)
nmi = normalized_mutual_info_score(y_true, cluster_preds)
print(f"External Validation -> ARI: {ari:.3f}, NMI: {nmi:.3f}")
```

---

### Question 15: What is a Variational Autoencoder and how does it differ from a standard autoencoder?

**Answer:**
A standard autoencoder is a deterministic neural network trained to minimize reconstruction loss. It maps an input $x$ to a discrete coordinate $z = f_\phi(x)$ in latent space. Because there are no continuity or regularity constraints on $z$, the latent space often develops isolated clusters separated by empty regions. Sampling an arbitrary point from these empty regions produces nonsensical decoder outputs.

A **Variational Autoencoder (VAE)** (Kingma & Welling, 2013) is a probabilistic generative model that maps inputs to probability distributions over the latent space.

**Key Architectural and Theoretical Differences:**
1. **Probabilistic Latent Mapping:**
   Instead of outputting a deterministic vector $z$, the VAE encoder outputs parameters of a Gaussian distribution: a mean vector $\boldsymbol{\mu}_\phi(x)$ and log-variance vector $\log \boldsymbol{\sigma}_\phi^2(x)$.
2. **Loss Function (Evidence Lower Bound - ELBO):**
   The VAE objective combines reconstruction fidelity with a regularization penalty:
   $$\mathcal{L}_{\text{VAE}} = \mathbb{E}_{q_\phi(z \mid x)} [\ln p_\theta(x \mid z)] - D_{\text{KL}}(q_\phi(z \mid x) \parallel \mathcal{N}(\mathbf{0}, \mathbf{I}))$$
   - The reconstruction loss ensures the decoded output resembles the input.
   - The Kullback-Leibler (KL) divergence penalizes departures from a standard normal prior $\mathcal{N}(\mathbf{0}, \mathbf{I})$, preventing clusters from drifting apart and ensuring a smooth, continuous latent space.
3. **The Reparameterization Trick:**
   Directly sampling $z \sim \mathcal{N}(\boldsymbol{\mu}, \boldsymbol{\sigma}^2)$ is a non-differentiable stochastic operation that blocks backpropagation.
   The reparameterization trick isolates the random element into an auxiliary noise vector:
   $$z = \boldsymbol{\mu} + \boldsymbol{\sigma} \odot \boldsymbol{\epsilon}, \quad \boldsymbol{\epsilon} \sim \mathcal{N}(\mathbf{0}, \mathbf{I})$$
   This makes the operation differentiable with respect to $\boldsymbol{\mu}$ and $\boldsymbol{\sigma}$, enabling standard end-to-end gradient descent.

```python
import torch
import torch.nn as nn

class VAEEncoder(nn.Module):
    def __init__(self, input_dim, latent_dim):
        super().__init__()
        self.fc = nn.Linear(input_dim, 64)
        self.fc_mu = nn.Linear(64, latent_dim)
        self.fc_logvar = nn.Linear(64, latent_dim)

    def forward(self, x):
        h = torch.relu(self.fc(x))
        mu = self.fc_mu(h)
        logvar = self.fc_logvar(h)
        # Reparameterization trick
        std = torch.exp(0.5 * logvar)
        eps = torch.randn_like(std)
        z = mu + eps * std
        return z, mu, logvar
```
