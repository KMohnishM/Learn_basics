# Unsupervised Learning Cheatsheet

## 1. Clustering Algorithms Comparison

| Algorithm | Cluster Geometry | Scalability (Samples $N$) | Scalability (Dims $d$) | Outlier / Noise Handling | Key Parameters |
|---|---|---|---|---|---|
| **K-Means** | Spherical, convex | Large ($\mathcal{O}(N K d)$) | High | Poor (forces all into clusters) | `n_clusters`, `init`, `n_init` |
| **DBSCAN** | Arbitrary non-convex | Medium ($\mathcal{O}(N \log N)$ w/ tree) | Poor ($d > 20 \to \mathcal{O}(N^2)$) | Excellent (labels noise as `-1`) | `eps`, `min_samples`, `metric` |
| **Hierarchical (Ward)** | Spherical, compact | Small ($\mathcal{O}(N^2 \log N)$) | Moderate | Moderate (sensitive to outliers) | `n_clusters`, `linkage='ward'` |
| **Hierarchical (Single)** | Arbitrary, chained | Small ($\mathcal{O}(N^2)$) | Moderate | Poor (severe chaining effect) | `n_clusters`, `linkage='single'` |
| **GMM** | Ellipsoidal, soft | Medium ($\mathcal{O}(N K d^3)$ full) | Moderate | Moderate (assigns low likelihood) | `n_components`, `covariance_type` |

---

## 2. Dimensionality Reduction Comparison

| Algorithm | Linearity | Manifold Topology Preserved | Out-of-Sample Transform | Primary Application | Complexity |
|---|---|---|---|---|---|
| **PCA** | Linear | Global variance | Yes (`transform(X)`) | Preprocessing, compression | $\mathcal{O}(d^2 N + d^3)$ |
| **t-SNE** | Non-linear | Local neighborhoods | No (visualization only) | 2D/3D visual inspection | $\mathcal{O}(N \log N)$ Barnes-Hut |
| **UMAP** | Non-linear | Local and global structure | Yes (`transform(X)`) | Visualization, feature reduction | $\mathcal{O}(N \log N)$ approximate |
| **Autoencoder** | Non-linear | Complex learned manifold | Yes (`forward(X)`) | Anomaly detection, compression | $\mathcal{O}(\text{Epochs} \cdot N \cdot W)$ |

---

## 3. PCA Step-by-Step Mathematical Recipe

1. **Mean Center Data:** $\mathbf{X}_c = \mathbf{X} - \boldsymbol{\mu}$ where $\boldsymbol{\mu} = \frac{1}{N} \mathbf{1}^T \mathbf{X}$.
2. **Standardize (Mandatory):** $\mathbf{Z} = \mathbf{X}_c \mathbf{D}_{\sigma}^{-1}$ where $\mathbf{D}_\sigma = \text{diag}(\sigma_1, \dots, \sigma_d)$.
3. **Compute Sample Covariance:** $\mathbf{C} = \frac{1}{N-1} \mathbf{Z}^T \mathbf{Z}$.
4. **Eigendecomposition:** Solve $\mathbf{C} \mathbf{v}_j = \lambda_j \mathbf{v}_j$; sort such that $\lambda_1 \ge \lambda_2 \ge \dots \ge \lambda_d$.
5. **Compute SVD Alternative:** $\mathbf{Z} = \mathbf{U} \boldsymbol{\Sigma} \mathbf{V}^T \implies \lambda_j = \frac{\sigma_j^2}{N-1}, \mathbf{v}_j = \mathbf{V}_{*, j}$.
6. **Explained Variance Ratio:** $\text{EVR}_j = \frac{\lambda_j}{\sum_{k=1}^d \lambda_k}$; select $p$ components where $\sum_{j=1}^p \text{EVR}_j \ge 0.95$.
7. **Project to Subspace:** $\mathbf{X}_{\text{pca}} = \mathbf{Z} \mathbf{V}_p \in \mathbb{R}^{N \times p}$.

---

## 4. Cluster Validation Metrics Reference

| Metric | Category | Formula / Definition | Optimal Value | Interpretation |
|---|---|---|---|---|
| **Silhouette Score** | Internal | $s = \frac{b - a}{\max(a, b)}$ | $+1.0$ | $+1$: compact & separated; $0$: overlapping; $-1$: misassigned |
| **Davies-Bouldin** | Internal | $\frac{1}{K} \sum \max_{j \neq i} \frac{s_i + s_j}{d(\mu_i, \mu_j)}$ | $0.0$ (Lower) | Measures cluster similarity ratio; lower values mean better separation |
| **Calinski-Harabasz** | Internal | $\frac{\text{Tr}(B)/(K-1)}{\text{Tr}(W)/(N-K)}$ | Higher | Ratio of between-cluster variance to within-cluster variance |
| **Adjusted Rand (ARI)** | External | $\frac{\text{Index} - \mathbb{E}[\text{Index}]}{\max - \mathbb{E}[\text{Index}]}$ | $+1.0$ | Chance-adjusted pair agreement; $0.0$ is random chance |
| **Normalized MI (NMI)** | External | $\frac{2 I(Y; C)}{H(Y) + H(C)}$ | $+1.0$ | Information-theoretic similarity normalized by entropy |

---

## 5. Scikit-Learn API Quick Reference

```python
from sklearn.cluster import KMeans, DBSCAN, AgglomerativeClustering
from sklearn.mixture import GaussianMixture
from sklearn.decomposition import PCA
from sklearn.manifold import TSNE
from sklearn.metrics import silhouette_score, davies_bouldin_score, adjusted_rand_score

# 1. K-Means
km = KMeans(n_clusters=4, init='k-means++', n_init=10, random_state=42).fit(X)
km_labels, centroids, inertia = km.labels_, km.cluster_centers_, km.inertia_

# 2. DBSCAN
db = DBSCAN(eps=0.3, min_samples=5, metric='euclidean').fit(X)
db_labels, core_idx = db.labels_, db.core_sample_indices_

# 3. Hierarchical
agg = AgglomerativeClustering(n_clusters=3, linkage='ward').fit(X)

# 4. GMM (Soft clustering)
gmm = GaussianMixture(n_components=3, covariance_type='full', random_state=42).fit(X)
probs = gmm.predict_proba(X)  # Soft posterior responsibilities

# 5. PCA
pca = PCA(n_components=0.95).fit(X_scaled)  # Retain 95% variance
X_proj = pca.transform(X_scaled)

# 6. t-SNE
X_tsne = TSNE(n_components=2, perplexity=30.0, init='pca', random_state=42).fit_transform(X)

# 7. Metrics
sil = silhouette_score(X, km_labels)
dbi = davies_bouldin_score(X, km_labels)
ari = adjusted_rand_score(y_true, km_labels)
```
