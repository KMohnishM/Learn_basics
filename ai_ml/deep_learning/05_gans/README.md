# Module 05: Generative Adversarial Networks (GANs) and Deep Generative Modeling

## Table of Contents
1. The Generative Modeling Paradigm
2. The GAN Minimax Game: Theoretical Foundations
3. Training Dynamics: Alternating Updates and Non-Saturating Loss
4. Mode Collapse: Pathology, Diagnostics, and Countermeasures
5. Deep Convolutional GAN (DCGAN) Architecture
6. Conditional GANs (cGAN): Guided Synthesis
7. Wasserstein GAN (WGAN) and WGAN-GP
8. Progressive Growing of GANs (ProGAN)
9. StyleGAN Architecture and Latent Manifold Disentanglement
10. CycleGAN: Unpaired Image-to-Image Translation
11. Pix2Pix: Paired Image Translation with PatchGAN
12. The Generative Shift: Diffusion Models Displacing GANs
13. Quantitative Evaluation Metrics: FID, IS, Precision/Recall, KID, and LPIPS
14. Practical GAN Training Recipes and Stabilization Techniques
15. Complete Runnable PyTorch Implementations
    - 15.1 Vanilla GAN on MNIST
    - 15.2 Deep Convolutional GAN (DCGAN)
    - 15.3 Wasserstein GAN with Gradient Penalty (WGAN-GP)
    - 15.4 Conditional GAN (cGAN) for Class-Conditional Synthesis
    - 15.5 CycleGAN Training Loop and Loss Pipeline

---

## 1. The Generative Modeling Paradigm

### Explicit vs Implicit Density Estimation
The fundamental objective of unsupervised generative modeling is to approximate the unknown true data probability distribution $p_{\text{data}}(x)$ over an observed training dataset $\mathcal{D} = \{x^{(1)}, x^{(2)}, \dots, x^{(N)}\} \subset \mathcal{X}$, such that new, previously unobserved samples $\tilde{x} \sim p_{\text{model}}(x)$ can be synthesized.

Generative models branch into two distinct mathematical paradigms:

1. Explicit Density Models:
Explicit models define a parametric density function $p_\theta(x)$ and optimize parameters $\theta$ directly via maximum likelihood estimation (MLE) or a tractable lower bound:
- Tractable Explicit Models (Autoregressive models like PixelCNN, Normalizing Flows): Evaluate exact likelihood $\log p_\theta(x)$ by enforcing invertible mappings with triangular Jacobians or causal factorization $p(x) = \prod_i p(x_i \mid x_{<i})$.
- Approximate Explicit Models (Variational Autoencoders - VAEs): The true data log-likelihood $\log p(x)$ is intractable due to marginalization over continuous latent variables $z$. VAEs optimize the Evidence Lower Bound (ELBO):

$$\log p_\theta(x) \ge \mathbb{E}_{q_\phi(z \mid x)}[\log p_\theta(x \mid z)] - D_{\text{KL}}(q_\phi(z \mid x) \parallel p(z))$$

VAEs optimize likelihood under an assumed Gaussian likelihood function, which frequently yields blurry synthesized images because pixel-space mean squared error averages multiple modes of high-frequency textures.

2. Implicit Density Models (GANs):
Generative Adversarial Networks (Goodfellow et al., 2014) abandon explicit probability density formulation entirely. GANs do not compute or approximate $p_\theta(x)$; instead, they learn a deterministic push-forward mapping $G_\theta: \mathcal{Z} \rightarrow \mathcal{X}$ that transforms a simple, known prior distribution $p_z(z)$ (typically a standard isotropic Gaussian $\mathcal{N}(0, I)$) into an implicit generated distribution $p_g$. A sample is drawn simply by sampling $z \sim p_z$ and evaluating $x = G_\theta(z)$.

```
Generative Modeling Taxonomy:

                      Generative Models
                             |
         +-------------------+-------------------+
         |                                       |
  Explicit Density                        Implicit Density
         |                                       |
   +-----+-----+                         +-------+-------+
   |           |                         |               |
Tractable  Approximate                  GANs     Diffusion / Score
(Flows,     (VAEs)                  (Goodfellow)   (Sohl-Dickstein,
 PixelCNN)                                           Song, Ho)
```

### Why Image Generation is High-Dimensional and Hard
Natural images reside on an extremely thin, curved, non-linear low-dimensional manifold embedded within an astronomical dimensional space. For example, a modest $256 \times 256 \times 3$ RGB image represents a coordinate vector in $\mathbb{R}^{196,608}$. The vast majority of coordinates in this space correspond to uncorrelated random Gaussian noise.

An effective generative model must:
1. Capture complex spatial hierarchies (edges $\rightarrow$ textures $\rightarrow$ object parts $\rightarrow$ coherent global scene compositions).
2. Model multi-modal distributions (a model synthesizing a "dog" must handle hundreds of distinct breeds, poses, backgrounds, and lighting configurations without generating an unphysical blended average).
3. Preserve sharp, high-frequency details across long-range pixel correlations.

---

## 2. The GAN Minimax Game: Theoretical Foundations

### The Game-Theoretic Framework
Goodfellow et al. (2014) formulated generative modeling as a two-player zero-sum game between two competing parameterized neural networks:
1. The Generator $G(z; \theta_g)$: A differentiable mapping taking noise $z \sim p_z(z)$ to synthetic data points $G(z) \in \mathcal{X}$. Its objective is to capture the data distribution and produce synthetic samples indistinguishable from real samples.
2. The Discriminator $D(x; \theta_d)$: A differentiable classifier outputting a scalar probability $D(x) \in [0, 1]$ indicating the likelihood that an input $x$ originates from the real data distribution $p_{\text{data}}$ rather than the generator distribution $p_g$.

```
The GAN Minimax Architecture:

 Real Data x ~ p_data --------+
                              |
                              v
 Latent Noise z ~ p_z ---> [Generator G(z)] ---> Fake x_fake ---> [Discriminator D(x)] ---> Scalar Probability D(x)
                                                                          |
                                                                          v
                                                          Binary Cross-Entropy Loss
                                                          (Real vs Fake Classification)
```

### The Minimax Objective Function
The interaction is governed by the value function $V(D, G)$:

$$\min_G \max_D V(D, G) = \mathbb{E}_{x \sim p_{\text{data}}(x)}[\log D(x)] + \mathbb{E}_{z \sim p_z(z)}[\log (1 - D(G(z)))]$$

- The Discriminator aims to maximize $V(D, G)$: outputting $D(x) \rightarrow 1$ for real samples and $D(G(z)) \rightarrow 0$ for fake samples.
- The Generator aims to minimize $V(D, G)$: forcing $D(G(z)) \rightarrow 1$ such that $\log(1 - D(G(z))) \rightarrow -\infty$.

### Optimal Discriminator Derivation
For any fixed generator $G$, the value function can be expressed in continuous integral form over data space $\mathcal{X}$:

$$V(D, G) = \int_{\mathcal{X}} p_{\text{data}}(x) \log D(x) \, dx + \int_{\mathcal{Z}} p_z(z) \log(1 - D(G(z))) \, dz$$

Applying the change of variables using the push-forward measure $p_g(x)$ induced by $G(z)$:

$$V(D, G) = \int_{\mathcal{X}} \left[ p_{\text{data}}(x) \log D(x) + p_g(x) \log(1 - D(x)) \right] dx$$

To find the optimal discriminator $D^*$, consider the objective for any individual point $x \in \mathcal{X}$:

$$f(y) = a \log(y) + b \log(1 - y)$$

where $y = D(x)$, $a = p_{\text{data}}(x)$, and $b = p_g(x)$. Taking the first derivative with respect to $y$ and setting it to zero:

$$f'(y) = \frac{a}{y} - \frac{b}{1 - y} = 0 \implies a(1 - y) = b y \implies a = (a + b)y \implies y^* = \frac{a}{a + b}$$

Therefore, the optimal discriminator for any given generator $G$ is:

$$D^*(x) = \frac{p_{\text{data}}(x)}{p_{\text{data}}(x) + p_g(x)}$$

### Global Optimality and Jensen-Shannon Divergence
Substituting the optimal discriminator $D^*$ back into the minimax value function:

$$V(D^*, G) = \int_{\mathcal{X}} \left[ p_{\text{data}}(x) \log \left(\frac{p_{\text{data}}(x)}{p_{\text{data}}(x) + p_g(x)}\right) + p_g(x) \log \left(\frac{p_g(x)}{p_{\text{data}}(x) + p_g(x)}\right) \right] dx$$

Rewriting using base-2 logarithms:

$$\log \left(\frac{p_{\text{data}}(x)}{p_{\text{data}}(x) + p_g(x)}\right) = \log \left(\frac{p_{\text{data}}(x)}{\frac{p_{\text{data}}(x) + p_g(x)}{2}}\right) - \log 2$$

$$V(D^*, G) = -\log(4) + D_{\text{KL}}\left(p_{\text{data}} \,\parallel\, \frac{p_{\text{data}} + p_g}{2}\right) + D_{\text{KL}}\left(p_g \,\parallel\, \frac{p_{\text{data}} + p_g}{2}\right)$$

Recalling the definition of Jensen-Shannon Divergence ($D_{\text{JS}}$):

$$D_{\text{JS}}(P \parallel Q) = \frac{1}{2} D_{\text{KL}}\left(P \,\parallel\, \frac{P + Q}{2}\right) + \frac{1}{2} D_{\text{KL}}\left(Q \,\parallel\, \frac{P + Q}{2}\right)$$

We arrive at the central theorem of GAN theory:

$$V(D^*, G) = -\log(4) + 2 \cdot D_{\text{JS}}(p_{\text{data}} \parallel p_g)$$

Because the Jensen-Shannon divergence is non-negative and equals zero if and only if the two distributions are identical ($p_g = p_{\text{data}}$):
1. The global minimum of the virtual training criterion $C(G) = \max_D V(D, G)$ is achieved if and only if $p_g = p_{\text{data}}$.
2. At this global Nash equilibrium, $V(D^*, G^*) = -\log(4) \approx -1.386$, and the optimal discriminator outputs:

$$D^*(x) = \frac{p_{\text{data}}(x)}{p_{\text{data}}(x) + p_{\text{data}}(x)} = \frac{1}{2} \quad \forall x \in \text{supp}(p_{\text{data}})$$

---

## 3. Training Dynamics: Alternating Updates and Non-Saturating Loss

### The Alternating Optimization Algorithm
In practice, $G$ and $D$ are optimized iteratively using stochastic gradient descent. In each iteration:
1. Discriminator Step: Sample mini-batch of $m$ real examples $\{x^{(1)}, \dots, x^{(m)}\} \sim p_{\text{data}}$ and $m$ noise vectors $\{z^{(1)}, \dots, z^{(m)}\} \sim p_z$. Ascend the discriminator stochastic gradient:

$$\nabla_{\theta_d} \frac{1}{m} \sum_{i=1}^m \left[ \log D(x^{(i)}) + \log(1 - D(G(z^{(i)}))) \right]$$

2. Generator Step: Sample a fresh mini-batch of $m$ noise vectors $\{z^{(1)}, \dots, z^{(m)}\} \sim p_z$. Descend the generator stochastic gradient.

### Vanishing Gradients in the Minimax Formulation
In the minimax loss, $G$ minimizes $\mathbb{E}_{z \sim p_z}[\log(1 - D(G(z)))]$. Early in training, $G$ is poorly initialized, and synthetic samples $G(z)$ are visibly distinct from real data. Consequently, the discriminator learns quickly to distinguish real from fake, outputting $D(G(z)) \approx 0$ with high confidence.

Evaluating the derivative of the generator's loss term with respect to the discriminator's output $a = D(G(z))$:

$$\frac{d}{da} \log(1 - a) = -\frac{1}{1 - a}$$

When $a \approx 0$, this slope is $-1$, but the gradient of $D$ with respect to its pre-activation logit $s$ (where $a = \sigma(s)$) is:

$$\frac{da}{ds} = \sigma(s)(1 - \sigma(s)) = a(1 - a)$$

By the chain rule:

$$\frac{d}{ds} \log(1 - \sigma(s)) = -\frac{1}{1 - \sigma(s)} \cdot \sigma(s)(1 - \sigma(s)) = -\sigma(s) = -a \approx 0$$

The gradient vanishes completely when the discriminator is confident. The generator receives negligible learning signal when it needs it most.

```
Generator Gradient Dynamics:
Minimax Loss:       log(1 - D(G(z)))  --> Gradient vanishes as D(G(z)) -> 0 (Early training stall)
Non-Saturating Loss: -log(D(G(z)))    --> Gradient is massive as D(G(z)) -> 0 (Strong early signal)
```

### The Non-Saturating Heuristic
To prevent early vanishing gradients, Goodfellow et al. proposed the non-saturating loss heuristic. Instead of minimizing $\log(1 - D(G(z)))$, the generator is trained to maximize $\log D(G(z))$, or equivalently minimize $-\log D(G(z))$:

$$\mathcal{L}_G^{\text{NS}} = -\mathbb{E}_{z \sim p_z}[\log D(G(z))]$$

Evaluating the derivative under this formulation:

$$\frac{d}{ds} (-\log \sigma(s)) = -\frac{1}{\sigma(s)} \cdot \sigma(s)(1 - \sigma(s)) = -(1 - \sigma(s)) = -(1 - a)$$

When $a \approx 0$ (generator is failing completely), the magnitude of the gradient is $|-(1 - 0)| = 1.0$ (maximum value). As the generator improves and $a \rightarrow 1$, the gradient gracefully approaches 0. This formulation provides large gradients early in training and stabilizes optimization.

---

## 4. Mode Collapse: Pathology, Diagnostics, and Countermeasures

### What is Mode Collapse?
Mode collapse (the "Helvetica scenario") occurs when the generator maps diverse latent noise vectors $z$ to a tiny subset of output modes that fool the discriminator, rather than covering the full support of $p_{\text{data}}$.

In severe mode collapse, $G(z)$ produces identical or near-identical images regardless of $z$. In partial mode collapse, $G$ cycles through different modes over time: generating only digit "1" in epoch 1, switching to digit "8" in epoch 2, and abandoning previous modes as the discriminator adapts.

```
Mode Collapse Pathology:
True Data Distribution (Multi-modal):
    Mode 1 (Dogs)      Mode 2 (Cats)      Mode 3 (Birds)
       (***)               (***)              (***)

Mode Collapse in Generator:
    All z ------> Mode 2 (Cats only)  [Modes 1 and 3 completely omitted]
```

Mathematical Origin:
The minimax game seeks a saddle point:

$$\min_G \max_D V(D, G) \neq \max_D \min_G V(D, G)$$

If $G$ is optimized in the inner loop (or moves too quickly relative to $D$), it places all probability mass on the single point $x^* = \arg\max_x D(x)$.

### Detection and Diagnostic Indicators
1. Diversity Collapse: Computing pairwise structural similarity (SSIM) or LPIPS distance across randomly generated batches shows near-zero variance.
2. Critic Oscillation: Discriminator loss fluctuates erratically without steady convergence.
3. Unbalanced Latent Sensitivity: The Jacobian matrix $\frac{\partial G(z)}{\partial z}$ has near-zero singular values, indicating that changes in $z$ produce negligible changes in $G(z)$.

### Algorithmic Solutions
1. Minibatch Discrimination (Salimans et al., 2016):
Allows the discriminator to examine relationships across multiple examples in a batch rather than evaluating each sample in isolation. Intermediate discriminator features are projected to a tensor, pairwise $L_1$ distances are computed across the batch, and cross-sample diversity statistics are concatenated to the feature representation. If all samples in a batch are identical, the discriminator detects the lack of diversity and penalizes the generator.

2. Feature Matching:
Replaces the standard discriminator score objective for $G$ with an objective that requires $G$ to match the expected value of intermediate feature activations in the discriminator:

$$\mathcal{L}_G = \|\mathbb{E}_{x \sim p_{\text{data}}}[f(x)] - \mathbb{E}_{z \sim p_z}[f(G(z))]\|_2^2$$

where $f(x)$ denotes activations from an intermediate layer of $D$.

3. Unrolled GANs (Metz et al., 2016):
Updates the generator with respect to an unrolled discriminator that looks $k$ steps into the future, preventing $G$ from over-exploiting a single static discriminator state.

---

## 5. Deep Convolutional GAN (DCGAN) Architecture

### Architectural Principles of DCGAN
Radford, Metz, and Chintala (2015) established the foundational architectural constraints required to stabilize deep convolutional adversarial networks:

```
DCGAN Generator Pipeline:
Latent z in R^100 
    |
 [Linear + Reshape] ---> 4x4 x 1024 feature map
    |
 [TransposedConv 4x4, stride 2, pad 1] + [BatchNorm] + [ReLU] ---> 8x8 x 512
    |
 [TransposedConv 4x4, stride 2, pad 1] + [BatchNorm] + [ReLU] ---> 16x16 x 256
    |
 [TransposedConv 4x4, stride 2, pad 1] + [BatchNorm] + [ReLU] ---> 32x32 x 128
    |
 [TransposedConv 4x4, stride 2, pad 1] + [Tanh] ---> 64x64 x 3 Output Image
```

Core Architectural Rules:
1. Elimination of Pooling Layers: Replace spatial pooling (MaxPooling, AveragePooling) with strided convolutions in the Discriminator and transposed convolutions (fractionally-strided convolutions) in the Generator.
2. Batch Normalization: Apply Batch Normalization to both networks to prevent internal covariate shift and avoid mode collapse.
   - Crucial Exception: Do NOT apply BatchNorm to the Generator's final output layer (prevents sample correlation and range restriction) or the Discriminator's input layer (preserves raw pixel signal statistics).
3. Fully Connected Layers: Eliminate fully connected hidden layers in deep models; use a single linear projection at the input of $G$ to reshape into a 4D spatial tensor.
4. Activation Functions:
   - Generator: Use ReLU in all hidden layers; use $\text{Tanh}$ in the final output layer (mapping pixel values to $[-1, 1]$).
   - Discriminator: Use LeakyReLU ($\alpha = 0.2$) across all layers to allow gradients to flow freely through deactivated regions; use Sigmoid on the scalar output.

### Hyperparameter Standards
- Optimizer: Adam with tuned parameters: learning rate $\alpha = 0.0002$, momentum $\beta_1 = 0.5$ (lowering $\beta_1$ from default $0.9$ prevents oscillation), $\beta_2 = 0.999$.
- Normalization: Input images normalized strictly to range $[-1, 1]$ via $x_{\text{norm}} = (x / 127.5) - 1.0$.

---

## 6. Conditional GANs (cGAN): Guided Synthesis

### Mathematical Formulation
Mirza and Osindero (2014) extended the GAN framework to conditional distributions. In a Conditional GAN (cGAN), both the Generator and Discriminator are conditioned on auxiliary information $y$ (such as class labels, text embeddings, or segmentation maps):

$$\min_G \max_D V(D, G) = \mathbb{E}_{x, y \sim p_{\text{data}}(x, y)}[\log D(x, y)] + \mathbb{E}_{z \sim p_z, y \sim p_y}[\log(1 - D(G(z, y), y))]$$

```
Conditional GAN Data Flow:

 Class Label y ----> [Embedding] --------+
                                         |
 Latent Noise z -------------------------> [Concatenate] ---> [Generator] ---> Fake x
                                                                                  |
 Real x / Fake x ------------------------+                                        |
                                         |                                        |
 Class Label y ----> [Spatial Embedding] -> [Concatenate Channels] --------------> [Discriminator] ---> P(Real & Matches y)
```

Operational Implementation:
- In Generator $G(z, y)$: The label $y$ (represented as a one-hot vector or continuous embedding) is concatenated directly to the noise vector $z$ before the linear expansion.
- In Discriminator $D(x, y)$: The label $y$ is mapped to a spatial embedding tensor of dimensions $(C_{\text{embed}} \times H \times W)$ and concatenated along the channel axis with the input image $x$.

The discriminator must satisfy a dual criterion: it must output high scores if and only if the image $x$ is photorealistic AND corresponds accurately to conditioning label $y$.

---

## 7. Wasserstein GAN (WGAN) and WGAN-GP

### The Flaw of JS Divergence
In high-dimensional space, the true data distribution $p_{\text{data}}$ and the generated distribution $p_g$ have supports that lie on low-dimensional manifolds of dimension at most $\dim(\mathcal{Z}) \ll \dim(\mathcal{X})$.

Arjovsky, Chintala, and Bottou (2017) proved that if two manifolds are in general position, the probability that their intersection has non-zero measure is 0.
When the supports of $P$ and $Q$ do not overlap or intersect on a set of measure zero:
- Kullback-Leibler Divergence: $D_{\text{KL}}(P \parallel Q) = +\infty$.
- Jensen-Shannon Divergence: $D_{\text{JS}}(P \parallel Q) = \log 2 \approx 0.693$ (constant!).

Because $D_{\text{JS}}$ is flat and saturated when distributions do not overlap, its gradient with respect to generator parameters is zero. Standard GANs cannot provide meaningful learning signals when the generator's distribution is distant from the true data distribution.

### The Earth Mover's (Wasserstein-1) Distance
The Wasserstein-1 distance measures the minimum expected cost of transporting probability mass from distribution $P_r$ to distribution $P_g$:

$$W(P_r, P_g) = \inf_{\gamma \in \Pi(P_r, P_g)} \mathbb{E}_{(x, y) \sim \gamma}[\|x - y\|]$$

where $\Pi(P_r, P_g)$ denotes the set of all joint distributions $\gamma(x, y)$ whose marginals are $P_r$ and $P_g$.

Crucial Property: Wasserstein distance is continuous and differentiable almost everywhere, providing smooth, linear gradient signals even when two distributions have completely disjoint supports.

```
Toy 1D Disjoint Distributions:
P_r at x = 0,  P_theta at x = theta
JS Divergence:    log(2) for all theta != 0 (gradient = 0)
Wasserstein-1:    |theta| (gradient = 1 or -1, smooth linear slope everywhere!)
```

### Kantorovich-Rubinstein Duality
The infimum over all joint couplings is computationally intractable. By the Kantorovich-Rubinstein duality theorem:

$$W(P_r, P_g) = \sup_{\|f\|_L \le 1} \mathbb{E}_{x \sim P_r}[f(x)] - \mathbb{E}_{x \sim P_g}[f(x)]$$

where the supremum is taken over all 1-Lipschitz continuous functions $f: \mathcal{X} \rightarrow \mathbb{R}$.

In WGAN:
- The Discriminator is renamed the Critic $D(x)$, which outputs an unbounded real scalar $D(x) \in \mathbb{R}$ (no final Sigmoid activation).
- Objective:

$$\max_{w \in \mathcal{W}} \mathbb{E}_{x \sim P_r}[D_w(x)] - \mathbb{E}_{z \sim p_z}[D_w(G_\theta(z))]$$

$$\min_\theta -\mathbb{E}_{z \sim p_z}[D_w(G_\theta(z))]$$

### The Lipschitz Constraint: Weight Clipping vs Gradient Penalty
To enforce the 1-Lipschitz constraint ($\|D(x_1) - D(x_2)\| \le \|x_1 - x_2\|$):

1. Weight Clipping (WGAN, Arjovsky 2017):
Clips all weights of $D$ to a compact interval $[-c, c]$ (e.g., $[-0.01, 0.01]$).
Flaws: Weight clipping causes the critic to saturate at extreme values, leading to capacity underutilization and vanishing/exploding gradients.

2. Gradient Penalty (WGAN-GP, Gulrajani et al., 2017):
A differentiable function is 1-Lipschitz if and only if the norm of its gradient is bounded by 1 everywhere: $\|\nabla_{\hat{x}} D(\hat{x})\|_2 \le 1$.
WGAN-GP enforces this by adding a soft two-sided penalty term directly to the Critic loss evaluated at randomly interpolated points $\hat{x}$:

$$\hat{x} = \epsilon x + (1 - \epsilon) \tilde{x}, \quad \text{for } \epsilon \sim U(0, 1), \; x \sim P_r, \; \tilde{x} \sim P_g$$

$$\mathcal{L}_{\text{Critic}} = \underbrace{\mathbb{E}_{\tilde{x} \sim P_g}[D(\tilde{x})] - \mathbb{E}_{x \sim P_r}[D(x)]}_{\text{Wasserstein Loss}} + \underbrace{\lambda \mathbb{E}_{\hat{x}}\left[\left(\|\nabla_{\hat{x}} D(\hat{x})\|_2 - 1\right)^2\right]}_{\text{Gradient Penalty}}$$

Standard hyperparameter: $\lambda = 10$. Critic is updated $n_{\text{critic}} = 5$ times per generator step. WGAN-GP completely eliminates mode collapse and provides a meaningful loss curve that correlates with sample quality.

---

## 8. Progressive Growing of GANs (ProGAN)

### The Principle of Progressive Growing
Karras et al. (2017) recognized that generating high-resolution images ($1024 \times 1024$) in one step is unstable because the discriminator easily identifies micro-textures early on, derailing the generator.

ProGAN stabilizes training by starting at a tiny resolution ($4 \times 4$ pixels):
1. Both $G$ and $D$ begin with a few low-resolution layers.
2. Once training converges at resolution $R$, new layers are appended to both $G$ and $D$, doubling resolution ($4 \times 4 \rightarrow 8 \times 8 \rightarrow 16 \times 16 \rightarrow \dots \rightarrow 1024 \times 1024$).
3. Smooth Fade-In: When adding a new resolution block, a residual fade-in parameter $\alpha \in [0, 1]$ smoothly interpolates between the new high-resolution branch and the previous low-resolution branch over several training epochs.

```
ProGAN Smooth Transition:
Previous Resolution (e.g., 16x16) ------ (1 - alpha) ---+
                                                        |
                                                        v
New Higher Layer (32x32 Conv) ---------> alpha --------> [+] ---> Combined Representation
```

### Supporting Architectural Innovations
- Equalized Learning Rate: Initializes weights from $\mathcal{N}(0, 1)$ and dynamically scales weights at runtime by He's constant $c = \sqrt{2 / d_{\text{in}}}$, ensuring equal dynamic range across all layers.
- Minibatch Standard Deviation: Computes the standard deviation of features across the minibatch, averages it to a single scalar feature map, and concatenates it to the end of $D$ to preserve batch diversity.
- Pixel Normalization: Normalizes the feature vector in each pixel to unit length in the Generator after each convolution layer: $a_{x, y} = a_{x, y} / \sqrt{\frac{1}{C}\sum_j (a_{x, y}^j)^2 + \epsilon}$.

---

## 9. StyleGAN Architecture and Latent Manifold Disentanglement

### The Architecture of StyleGAN
Karras et al. (2018) introduced StyleGAN, decoupling the generator architecture into an external Mapping Network and a Synthesis Network.

```
StyleGAN Architectural Pipeline:

 Latent z in R^512
       |
 [8-Layer MLP Mapping Network]
       |
 Disentangled Latent w in R^512
       |
       +-----------------------+-----------------------+ ...
       | (Affine Transform)    | (Affine Transform)    |
       v (Style y = (y_s, y_b)) v                       v
  [AdaIN Layer 1]         [AdaIN Layer 2]         [AdaIN Layer L]
       ^                       ^                       ^
       |                       |                       |
 Learned Constant 4x4 -> [Conv 3x3] ----------> [Conv 3x3] ----> Output Image
       |                       |
   [+ Noise B_1]           [+ Noise B_2]
```

### Components of StyleGAN
1. Mapping Network $f: \mathcal{Z} \rightarrow \mathcal{W}$:
An 8-layer multi-layer perceptron (MLP) transforms standard Gaussian noise $z \in \mathcal{Z}$ into an intermediate latent vector $w \in \mathcal{W}$. The intermediate space $\mathcal{W}$ is not constrained to match a fixed probability density like $\mathcal{N}(0, I)$, allowing it to uncurl and disentangle the underlying factors of variation.

2. Synthesis Network and Learned Constant:
StyleGAN discards the traditional latent noise input at the start of $G$. Instead, the synthesis network starts from a learned, fixed constant tensor of shape $(512 \times 4 \times 4)$.

3. Adaptive Instance Normalization (AdaIN):
The latent vector $w$ controls the synthesis network via style transformations injected after every convolutional layer:

$$\text{AdaIN}(x_i, y) = y_{s, i} \left(\frac{x_i - \mu(x_i)}{\sigma(x_i)}\right) + y_{b, i}$$

where $x_i$ is a normalized feature map, and style scalar parameters $y = (y_s, y_b)$ are computed from $w$ via learned affine projections.

4. Stochastic Variation via Explicit Noise:
Per-pixel Gaussian noise tensors $B \sim \mathcal{N}(0, I)$ scaled by learned per-channel factors are added directly after each convolution layer. This delegates fine stochastic details (individual strands of hair, freckles, skin pores) to noise inputs, freeing latent vector $w$ to encode high-level semantic attributes (pose, face shape, glasses).

5. StyleGAN2 Improvements:
StyleGAN2 (Karras et al., 2020) resolved characteristic "droplet" artifacts caused by AdaIN normalization by replacing AdaIN with Weight Demodulation: scaling the convolution weights directly by style coefficients before convolving.

6. StyleGAN3 (Alias-Free GAN):
StyleGAN3 (Karras et al., 2021) redesigned the entire network around continuous signal processing, replacing standard non-linearities and upsampling with carefully antialiased sinc filters, achieving strict equivariance to sub-pixel translation and rotation.

---

## 10. CycleGAN: Unpaired Image-to-Image Translation

### The Unpaired Formulation
Traditional image-to-image translation requires paired training datasets (e.g., photo and exact corresponding semantic sketch). In many domains (e.g., Monet paintings $\leftrightarrow$ real landscape photos, zebra $\leftrightarrow$ horse), paired datasets are impossible to obtain.

Zhu et al. (2017) proposed CycleGAN to learn mappings between two visual domains $X$ and $Y$ using unpaired collections $\{x_i\}_{i=1}^N \subset X$ and $\{y_j\}_{j=1}^M \subset Y$.

```
CycleGAN Dual-Cycle Architecture:

Forward Cycle:
  Real x ---> [Generator G: X -> Y] ---> Fake y ---> [Generator F: Y -> X] ---> Reconstructed x_hat
                                |
                                v
                      [Discriminator D_Y] (Checks if fake y looks like domain Y)

Backward Cycle:
  Real y ---> [Generator F: Y -> X] ---> Fake x ---> [Generator G: X -> Y] ---> Reconstructed y_hat
                                |
                                v
                      [Discriminator D_X] (Checks if fake x looks like domain X)
```

### The Three Loss Components
CycleGAN optimizes two Generators ($G: X \rightarrow Y$ and $F: Y \rightarrow X$) and two Discriminators ($D_Y$ and $D_X$):

1. Adversarial Losses ($\mathcal{L}_{\text{GAN}}$):
Ensures generated images match the target domain distribution:

$$\mathcal{L}_{\text{GAN}}(G, D_Y, X, Y) = \mathbb{E}_{y \sim p_{\text{data}}(y)}[\log D_Y(y)] + \mathbb{E}_{x \sim p_{\text{data}}(x)}[\log(1 - D_Y(G(x)))]$$

$$\mathcal{L}_{\text{GAN}}(F, D_X, Y, X) = \mathbb{E}_{x \sim p_{\text{data}}(x)}[\log D_X(x)] + \mathbb{E}_{y \sim p_{\text{data}}(y)}[\log(1 - D_X(F(y)))]$$

2. Cycle Consistency Loss ($\mathcal{L}_{\text{cyc}}$):
Adversarial loss alone permits infinite mappings that map $X$ to $Y$ (mode collapse). Cycle consistency enforces that mapping an image to domain $Y$ and back to domain $X$ must reconstruct the original image:

$$\mathcal{L}_{\text{cyc}}(G, F) = \mathbb{E}_{x \sim p_{\text{data}}(x)}[\|F(G(x)) - x\|_1] + \mathbb{E}_{y \sim p_{\text{data}}(y)}[\|G(F(y)) - y\|_1]$$

3. Identity Loss ($\mathcal{L}_{\text{identity}}$):
Prevents generator from modifying colors or contrast when fed images that already belong to the target domain:

$$\mathcal{L}_{\text{identity}}(G, F) = \mathbb{E}_{y \sim p_{\text{data}}(y)}[\|G(y) - y\|_1] + \mathbb{E}_{x \sim p_{\text{data}}(x)}[\|F(x) - x\|_1]$$

Total Objective:

$$\mathcal{L}_{\text{total}} = \mathcal{L}_{\text{GAN}}(G, D_Y) + \mathcal{L}_{\text{GAN}}(F, D_X) + \lambda_{\text{cyc}} \mathcal{L}_{\text{cyc}}(G, F) + \lambda_{\text{id}} \mathcal{L}_{\text{identity}}(G, F)$$

Typically, $\lambda_{\text{cyc}} = 10.0$ and $\lambda_{\text{id}} = 5.0$.

---

## 11. Pix2Pix: Paired Image Translation with PatchGAN

### The Paired Image Translation Framework
Isola et al. (2017) established the Pix2Pix framework for paired conditional image translation tasks (e.g., satellite photos $\leftrightarrow$ maps, facade labels $\leftrightarrow$ buildings).

Generator Architecture:
Pix2Pix employs a U-Net architecture. A standard encoder-decoder compresses an image through bottlenecks, losing fine spatial information. The U-Net adds skip connections directly between mirroring layers $i$ and $n-i$, shuttling high-frequency spatial coordinate details across the bottleneck.

```
U-Net Generator with Skip Connections:
Input Image ---> [Conv Layer 1] -----------------------------> [Concat] ---> Output
                     |                                           ^
                  [Conv Layer 2] ------------------> [Concat] ---|
                         |                              ^
                      [Bottleneck Conv] ---> [UpConv] --|
```

### The PatchGAN Discriminator
Standard discriminators output a single global real/fake probability for an entire image. Pix2Pix introduces the PatchGAN discriminator:
- Rather than classifying the full image, PatchGAN classifies each overlapping $N \times N$ image patch as real or fake (typically $70 \times 70$ pixels).
- Implemented as a fully convolutional network whose receptive field corresponds to $70 \times 70$ input pixels.
- The output is a 2D matrix of logits averaged across the spatial grid.
- Mathematical Benefit: PatchGAN focuses explicitly on high-frequency structural realism and local texture fidelity, while an $L_1$ reconstruction loss enforces low-frequency structural alignment:

$$\mathcal{L}_{\text{Pix2Pix}} = \mathcal{L}_{\text{cGAN}}(G, D) + \lambda_{L1} \mathbb{E}_{x, y}[\|y - G(x)\|_1]$$

---

## 12. The Generative Shift: Diffusion Models Displacing GANs

### Denoising Diffusion Probabilistic Models (DDPM)
Over the period 2021-2024, Diffusion Models (Sohl-Dickstein 2015, Ho et al. 2020, Song et al. 2020) displaced GANs across foundational visual generative tasks (e.g., Stable Diffusion, Midjourney, DALL-E 3, Sora).

Diffusion Fundamentals:
1. Forward Process (Noise Addition): A fixed Markov chain gradually degrades data $x_0$ by injecting Gaussian noise over $T$ steps ($T \approx 1000$):

$$q(x_t \mid x_{t-1}) = \mathcal{N}(x_t; \sqrt{1 - \beta_t} x_{t-1}, \beta_t I)$$

Using the reparameterization trick, any arbitrary step $t$ can be sampled in closed form:

$$x_t = \sqrt{\bar{\alpha}_t} x_0 + \sqrt{1 - \bar{\alpha}_t} \epsilon, \quad \text{where } \alpha_t = 1 - \beta_t, \; \bar{\alpha}_t = \prod_{s=1}^t \alpha_s, \; \epsilon \sim \mathcal{N}(0, I)$$

2. Reverse Process (Denoising): A neural network $\epsilon_\theta(x_t, t)$ (typically a U-Net or Diffusion Transformer - DiT) learns to predict the noise $\epsilon$ added at step $t$:

$$\mathcal{L}_{\text{simple}}(\theta) = \mathbb{E}_{t, x_0, \epsilon}\left[\|\epsilon - \epsilon_\theta(x_t, t)\|^2\right]$$

```
Diffusion vs GAN Comparison:

GAN:        z ~ N(0, I) ---> [Single-Step Forward Pass G(z)] ---> Synthetic Image
Diffusion:  x_T ~ N(0, I) ---> [Step T-1] ---> [Step T-2] ---> ... ---> [Step 0] ---> Synthetic Image
```

### Comparative Analysis: Why Diffusion Surpassed GANs

| Attribute | Generative Adversarial Networks (GANs) | Diffusion Models (DDPM / DiT) |
| :--- | :--- | :--- |
| Optimization Nature | Minimax game (Adversarial, non-convex) | Direct Mean Squared Error (MSE) regression |
| Training Stability | Notoriously fragile; prone to mode collapse | Extremely stable; monotonically decreasing loss |
| Mode Coverage | Prone to mode dropping; misses data distribution tails | Exceptional coverage; captures full data distribution |
| Sampling Speed | Instantaneous ($O(1)$ single forward pass)| Slow ($O(T)$ iterative steps; 20-1000 evaluations) |
| Conditioning | cGAN requires delicate discriminator conditioning | Seamless via Classifier-Free Guidance (CFG) |
| Peak Image Fidelity | High, but hard to train reliably | State-of-the-art Fréchet Inception Distance (FID) |

Diffusion models eliminate adversarial min-max instabilities, allowing stable scaling across billions of parameters and web-scale image datasets.

---

## 13. Quantitative Evaluation Metrics: FID, IS, Precision/Recall, KID, and LPIPS

Evaluating implicit generative models is challenging because exact log-likelihood $\log p(x)$ cannot be computed.

```
Evaluation Metric Pipeline:
Real Images ------> [Pretrained Inception-v3] ---> Real Feature Vectors (mu_r, Sigma_r)
                                                                 |
                                                                 v
Generated Images -> [Pretrained Inception-v3] ---> Fake Feature Vectors (mu_g, Sigma_g)
                                                                 |
                                                                 v
                                                  Frechet Inception Distance (FID)
```

### Fréchet Inception Distance (FID)
FID (Heusel et al., 2017) is the primary standard benchmark for visual generative models:
1. Pass $N$ real images and $N$ synthetic images (typically $N=50,000$) through a pretrained Inception-v3 network.
2. Extract the 2048-dimensional activation vectors from the penultimate pooling layer.
3. Fit multivariate Gaussian distributions to real features $(\mu_r, \Sigma_r)$ and generated features $(\mu_g, \Sigma_g)$.
4. Compute the Fréchet distance (Wasserstein-2 distance between multivariate Gaussians):

$$\text{FID} = \|\mu_r - \mu_g\|_2^2 + \text{Tr}\left(\Sigma_r + \Sigma_g - 2(\Sigma_r \Sigma_g)^{1/2}\right)$$

Lower FID indicates higher photorealism and statistical fidelity.

### Inception Score (IS)
IS (Salimans et al., 2016) evaluates sample quality and diversity without requiring real reference data:

$$\text{IS} = \exp\left(\mathbb{E}_{x \sim p_g}[D_{\text{KL}}(p(y \mid x) \parallel p(y))]\right)$$

- High Quality: The conditional label distribution $p(y \mid x)$ should have low entropy (confident classification).
- High Diversity: The marginal label distribution $p(y) = \int p(y \mid x) p_g(x) dx$ should have high entropy (uniform class coverage).
Higher IS is better. Limitation: Vulnerable to adversarial attacks and cannot detect intra-class mode collapse.

### Kernel Inception Distance (KID)
KID (Bińkowski et al., 2018) computes the squared Maximum Mean Discrepancy (MMD) between Inception representations using a polynomial kernel. Unlike FID, KID is an unbiased estimator and works reliably on small evaluation batches.

### Precision and Recall for Generative Models
Sajjadi et al. (2018) decoupled evaluation into two independent dimensions:
- Precision: Fraction of generated samples that fall within the support of the true data manifold (sample fidelity/quality).
- Recall: Fraction of the true data distribution covered by the generated samples (diversity/mode coverage).

### LPIPS (Learned Perceptual Image Patch Similarity)
Zhang et al. (2018) demonstrated that deep neural network features correlate closely with human perceptual judgments. LPIPS computes distance between deep layer activations of a VGG or AlexNet model, commonly used to evaluate paired image translation quality.

---

## 14. Practical GAN Training Recipes and Stabilization Techniques

1. Spectral Normalization (Miyato et al., 2018):
Enforces the 1-Lipschitz constraint on discriminator layers by dividing weight matrices by their largest singular value (spectral norm $\sigma(W)$):

$$W_{\text{SN}} = \frac{W}{\sigma(W)}, \quad \text{where } \sigma(W) = \max_{h \neq 0} \frac{\|W h\|_2}{\|h\|_2}$$

Computed efficiently via power iteration during the forward pass.

2. One-Sided Label Smoothing:
Replace hard real targets ($1.0$) with softened targets (e.g., $0.9$), while keeping fake targets strictly at $0.0$:
- Setting real target to $0.9$ prevents the discriminator from emitting excessively large logits.
- Softening fake targets to $0.1$ is mathematically incorrect: it encourages the discriminator to assign probability mass to generated samples.

3. Discriminator Input Noise Injection (Instance Noise):
Add decaying Gaussian noise to both real and fake images before feeding them to the discriminator: $\tilde{x} = x + \mathcal{N}(0, \sigma_t^2 I)$. This artificially expands the support manifolds, ensuring overlap and preventing the discriminator from saturating early.

4. Balanced Capacity and Learning Rates:
Use Two Time-Scale Update Rule (TTUR; Heusel et al., 2017). Setting different learning rates for $D$ and $G$ (e.g., $\text{lr}_D = 0.0004$, $\text{lr}_G = 0.0001$) ensures the discriminator tracks the optimal solution along the generator's optimization path.

---

## 15. Complete Runnable PyTorch Implementations

### 15.1 Vanilla GAN on MNIST
```python
import torch
import torch.nn as nn
import torch.optim as optim
from torchvision import datasets, transforms
from torch.utils.data import DataLoader

class VanillaGenerator(nn.Module):
    def __init__(self, latent_dim=100, img_dim=784):
        super().__init__()
        self.net = nn.Sequential(
            nn.Linear(latent_dim, 256),
            nn.LeakyReLU(0.2),
            nn.Linear(256, 512),
            nn.LeakyReLU(0.2),
            nn.Linear(512, 1024),
            nn.LeakyReLU(0.2),
            nn.Linear(1024, img_dim),
            nn.Tanh()  # Output values bounded in [-1, 1]
        )

    def forward(self, z):
        return self.net(z)


class VanillaDiscriminator(nn.Module):
    def __init__(self, img_dim=784):
        super().__init__()
        self.net = nn.Sequential(
            nn.Linear(img_dim, 512),
            nn.LeakyReLU(0.2),
            nn.Linear(512, 256),
            nn.LeakyReLU(0.2),
            nn.Linear(256, 1),
            nn.Sigmoid()  # Output scalar probability in [0, 1]
        )

    def forward(self, x):
        return self.net(x)


def train_vanilla_gan():
    device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
    latent_dim = 100
    batch_size = 64
    lr = 0.0002
    
    transform = transforms.Compose([
        transforms.ToTensor(),
        transforms.Normalize((0.5,), (0.5,))
    ])
    dataset = datasets.MNIST(root="./data", train=True, transform=transform, download=True)
    loader = DataLoader(dataset, batch_size=batch_size, shuffle=True)
    
    generator = VanillaGenerator(latent_dim).to(device)
    discriminator = VanillaDiscriminator().to(device)
    
    opt_g = optim.Adam(generator.parameters(), lr=lr, betas=(0.5, 0.999))
    opt_d = optim.Adam(discriminator.parameters(), lr=lr, betas=(0.5, 0.999))
    criterion = nn.BCELoss()
    
    for epoch in range(1):  # Single epoch demonstration
        for real_imgs, _ in loader:
            b_size = real_imgs.size(0)
            real_imgs = real_imgs.view(b_size, -1).to(device)
            
            real_labels = torch.full((b_size, 1), 0.9, device=device)  # Label smoothing
            fake_labels = torch.zeros(b_size, 1, device=device)
            
            # 1. Update Discriminator: max log(D(x)) + log(1 - D(G(z)))
            opt_d.zero_grad()
            out_real = discriminator(real_imgs)
            loss_d_real = criterion(out_real, real_labels)
            
            z = torch.randn(b_size, latent_dim, device=device)
            fake_imgs = generator(z)
            out_fake = discriminator(fake_imgs.detach())
            loss_d_fake = criterion(out_fake, fake_labels)
            
            loss_d = loss_d_real + loss_d_fake
            loss_d.backward()
            opt_d.step()
            
            # 2. Update Generator: Non-saturating heuristic max log(D(G(z)))
            opt_g.zero_grad()
            out_gen = discriminator(fake_imgs)
            loss_g = criterion(out_gen, torch.ones(b_size, 1, device=device))
            loss_g.backward()
            opt_g.step()
            
        print(f"Vanilla GAN Step Complete. Loss D: {loss_d.item():.4f}, Loss G: {loss_g.item():.4f}")


if __name__ == "__main__":
    print("Vanilla GAN module loaded successfully.")
```

---

### 15.2 Deep Convolutional GAN (DCGAN)
```python
class DCGANGenerator(nn.Module):
    def __init__(self, latent_dim=100, feature_g=64, channels=3):
        super().__init__()
        self.net = nn.Sequential(
            # Input is latent vector Z: (B, latent_dim, 1, 1)
            nn.ConvTranspose2d(latent_dim, feature_g * 8, kernel_size=4, stride=1, padding=0, bias=False),
            nn.BatchNorm2d(feature_g * 8),
            nn.ReLU(True),
            # State: (B, feature_g * 8, 4, 4)
            nn.ConvTranspose2d(feature_g * 8, feature_g * 4, kernel_size=4, stride=2, padding=1, bias=False),
            nn.BatchNorm2d(feature_g * 4),
            nn.ReLU(True),
            # State: (B, feature_g * 4, 8, 8)
            nn.ConvTranspose2d(feature_g * 4, feature_g * 2, kernel_size=4, stride=2, padding=1, bias=False),
            nn.BatchNorm2d(feature_g * 2),
            nn.ReLU(True),
            # State: (B, feature_g * 2, 16, 16)
            nn.ConvTranspose2d(feature_g * 2, feature_g, kernel_size=4, stride=2, padding=1, bias=False),
            nn.BatchNorm2d(feature_g),
            nn.ReLU(True),
            # State: (B, feature_g, 32, 32)
            nn.ConvTranspose2d(feature_g, channels, kernel_size=4, stride=2, padding=1, bias=False),
            nn.Tanh()
            # Output state: (B, channels, 64, 64)
        )

    def forward(self, z):
        return self.net(z)


class DCGANDiscriminator(nn.Module):
    def __init__(self, channels=3, feature_d=64):
        super().__init__()
        self.net = nn.Sequential(
            # Input image: (B, channels, 64, 64)
            nn.Conv2d(channels, feature_d, kernel_size=4, stride=2, padding=1, bias=False),
            nn.LeakyReLU(0.2, inplace=True),
            # State: (B, feature_d, 32, 32)
            nn.Conv2d(feature_d, feature_d * 2, kernel_size=4, stride=2, padding=1, bias=False),
            nn.BatchNorm2d(feature_d * 2),
            nn.LeakyReLU(0.2, inplace=True),
            # State: (B, feature_d * 2, 16, 16)
            nn.Conv2d(feature_d * 2, feature_d * 4, kernel_size=4, stride=2, padding=1, bias=False),
            nn.BatchNorm2d(feature_d * 4),
            nn.LeakyReLU(0.2, inplace=True),
            # State: (B, feature_d * 4, 8, 8)
            nn.Conv2d(feature_d * 4, feature_d * 8, kernel_size=4, stride=2, padding=1, bias=False),
            nn.BatchNorm2d(feature_d * 8),
            nn.LeakyReLU(0.2, inplace=True),
            # State: (B, feature_d * 8, 4, 4)
            nn.Conv2d(feature_d * 8, 1, kernel_size=4, stride=1, padding=0, bias=False),
            nn.Sigmoid()
            # Output: (B, 1, 1, 1)
        )

    def forward(self, x):
        return self.net(x).view(-1, 1)


def weights_init(m):
    """Initializes weights according to DCGAN paper guidelines."""
    classname = m.__class__.__name__
    if classname.find('Conv') != -1:
        nn.init.normal_(m.weight.data, 0.0, 0.02)
    elif classname.find('BatchNorm') != -1:
        nn.init.normal_(m.weight.data, 1.0, 0.02)
        nn.init.constant_(m.bias.data, 0)
```

---

### 15.3 Wasserstein GAN with Gradient Penalty (WGAN-GP)
```python
import torch.autograd as autograd

class WGAN_Critic(nn.Module):
    def __init__(self, channels=3, feature_d=64):
        super().__init__()
        # In WGAN, BatchNorm is avoided in Critic (violates instance-level Lipschitzness)
        # LayerNorm or InstanceNorm is used instead
        self.net = nn.Sequential(
            nn.Conv2d(channels, feature_d, kernel_size=4, stride=2, padding=1),
            nn.LeakyReLU(0.2, inplace=True),
            nn.Conv2d(feature_d, feature_d * 2, kernel_size=4, stride=2, padding=1),
            nn.InstanceNorm2d(feature_d * 2, affine=True),
            nn.LeakyReLU(0.2, inplace=True),
            nn.Conv2d(feature_d * 2, feature_d * 4, kernel_size=4, stride=2, padding=1),
            nn.InstanceNorm2d(feature_d * 4, affine=True),
            nn.LeakyReLU(0.2, inplace=True),
            nn.Conv2d(feature_d * 4, 1, kernel_size=4, stride=1, padding=0)
            # No Sigmoid! Raw scalar output
        )

    def forward(self, x):
        return self.net(x).view(-1, 1)


def compute_gradient_penalty(critic, real_samples, fake_samples, device):
    """Calculates the gradient penalty loss for WGAN GP."""
    batch_size = real_samples.size(0)
    # Random interpolation factor epsilon ~ U(0, 1)
    epsilon = torch.rand(batch_size, 1, 1, 1, device=device).expand_as(real_samples)
    
    # Interpolated sample between real and fake
    interpolated = (epsilon * real_samples + (1 - epsilon) * fake_samples).requires_grad_(True)
    critic_scores = critic(interpolated)
    
    grad_outputs = torch.ones_like(critic_scores, device=device)
    
    # Calculate gradients of critic scores w.r.t. interpolated samples
    gradients = autograd.grad(
        outputs=critic_scores,
        inputs=interpolated,
        grad_outputs=grad_outputs,
        create_graph=True,
        retain_graph=True,
        only_inputs=True
    )[0]
    
    # Flatten gradients to compute L2 norm per sample
    gradients = gradients.view(batch_size, -1)
    gradient_norm = gradients.norm(2, dim=1)
    
    # Two-sided penalty: (||grad||_2 - 1)^2
    gradient_penalty = torch.mean((gradient_norm - 1.0) ** 2)
    return gradient_penalty


def train_wgan_gp_step(critic, generator, opt_c, opt_g, real_imgs, latent_dim, lambda_gp=10.0, device="cpu"):
    b_size = real_imgs.size(0)
    real_imgs = real_imgs.to(device)
    
    # ---------------------
    #  Train Critic
    # ---------------------
    opt_c.zero_grad()
    z = torch.randn(b_size, latent_dim, 1, 1, device=device)
    fake_imgs = generator(z).detach()
    
    critic_real = critic(real_imgs)
    critic_fake = critic(fake_imgs)
    
    gp = compute_gradient_penalty(critic, real_imgs, fake_imgs, device)
    
    # Wasserstein loss: E[C(fake)] - E[C(real)] + lambda * GP
    loss_c = critic_fake.mean() - critic_real.mean() + lambda_gp * gp
    loss_c.backward()
    opt_c.step()
    
    # ---------------------
    #  Train Generator
    # ---------------------
    opt_g.zero_grad()
    gen_z = torch.randn(b_size, latent_dim, 1, 1, device=device)
    gen_fake = generator(gen_z)
    loss_g = -critic(gen_fake).mean()
    loss_g.backward()
    opt_g.step()
    
    return loss_c.item(), loss_g.item()
```

---

### 15.4 Conditional GAN (cGAN) for Class-Conditional Synthesis
```python
class ConditionalGenerator(nn.Module):
    def __init__(self, num_classes=10, latent_dim=100, embed_dim=32, out_channels=1):
        super().__init__()
        self.label_embedding = nn.Embedding(num_classes, embed_dim)
        
        self.model = nn.Sequential(
            nn.Linear(latent_dim + embed_dim, 256),
            nn.BatchNorm1d(256),
            nn.LeakyReLU(0.2, inplace=True),
            nn.Linear(256, 512),
            nn.BatchNorm1d(512),
            nn.LeakyReLU(0.2, inplace=True),
            nn.Linear(512, 1024),
            nn.BatchNorm1d(1024),
            nn.LeakyReLU(0.2, inplace=True),
            nn.Linear(1024, 784),
            nn.Tanh()
        )

    def forward(self, z, labels):
        # Embed and concatenate label with latent vector
        c = self.label_embedding(labels)
        x = torch.cat([z, c], dim=-1)
        img = self.model(x)
        return img.view(img.size(0), 1, 28, 28)


class ConditionalDiscriminator(nn.Module):
    def __init__(self, num_classes=10, in_channels=1):
        super().__init__()
        self.label_embedding = nn.Embedding(num_classes, 28 * 28)
        
        self.model = nn.Sequential(
            nn.Linear(28 * 28 * 2, 512),
            nn.LeakyReLU(0.2, inplace=True),
            nn.Linear(512, 256),
            nn.LeakyReLU(0.2, inplace=True),
            nn.Linear(256, 1),
            nn.Sigmoid()
        )

    def forward(self, img, labels):
        flat_img = img.view(img.size(0), -1)
        c = self.label_embedding(labels)
        # Concatenate image features with label embedding
        x = torch.cat([flat_img, c], dim=-1)
        validity = self.model(x)
        return validity
```

---

### 15.5 CycleGAN Training Loop and Loss Pipeline
```python
class CycleGANTrainingEngine:
    def __init__(self, gen_G, gen_F, disc_X, disc_Y, opt_G, opt_D, lambda_cyc=10.0, lambda_id=5.0, device="cpu"):
        self.gen_G = gen_G  # Maps X -> Y
        self.gen_F = gen_F  # Maps Y -> X
        self.disc_X = disc_X  # Discriminates domain X
        self.disc_Y = disc_Y  # Discriminates domain Y
        self.opt_G = opt_G
        self.opt_D = opt_D
        self.lambda_cyc = lambda_cyc
        self.lambda_id = lambda_id
        self.device = device
        
        self.criterion_gan = nn.MSELoss()  # LSGAN objective
        self.criterion_l1 = nn.L1Loss()

    def train_step(self, real_x, real_y):
        real_x, real_y = real_x.to(self.device), real_y.to(self.device)
        
        # ------------------
        #  Train Generators
        # ------------------
        self.opt_G.zero_grad()
        
        # 1. Identity loss: G(y) ~ y; F(x) ~ x
        loss_id_G = self.criterion_l1(self.gen_G(real_y), real_y) * self.lambda_id
        loss_id_F = self.criterion_l1(self.gen_F(real_x), real_x) * self.lambda_id
        
        # 2. Adversarial loss
        fake_y = self.gen_G(real_x)
        pred_fake_y = self.disc_Y(fake_y)
        loss_gan_G = self.criterion_gan(pred_fake_y, torch.ones_like(pred_fake_y))
        
        fake_x = self.gen_F(real_y)
        pred_fake_x = self.disc_X(fake_x)
        loss_gan_F = self.criterion_gan(pred_fake_x, torch.ones_like(pred_fake_x))
        
        # 3. Cycle consistency loss: F(G(x)) ~ x; G(F(y)) ~ y
        rec_x = self.gen_F(fake_y)
        loss_cyc_x = self.criterion_l1(rec_x, real_x) * self.lambda_cyc
        
        rec_y = self.gen_G(fake_x)
        loss_cyc_y = self.criterion_l1(rec_y, real_y) * self.lambda_cyc
        
        # Combined generator loss
        total_loss_G = loss_gan_G + loss_gan_F + loss_cyc_x + loss_cyc_y + loss_id_G + loss_id_F
        total_loss_G.backward()
        self.opt_G.step()
        
        # --------------------
        #  Train Discriminators
        # --------------------
        self.opt_D.zero_grad()
        
        # Disc X
        loss_dx_real = self.criterion_gan(self.disc_X(real_x), torch.ones_like(self.disc_X(real_x)))
        loss_dx_fake = self.criterion_gan(self.disc_X(fake_x.detach()), torch.zeros_like(self.disc_X(fake_x.detach())))
        loss_disc_X = (loss_dx_real + loss_dx_fake) * 0.5
        
        # Disc Y
        loss_dy_real = self.criterion_gan(self.disc_Y(real_y), torch.ones_like(self.disc_Y(real_y)))
        loss_dy_fake = self.criterion_gan(self.disc_Y(fake_y.detach()), torch.zeros_like(self.disc_Y(fake_y.detach())))
        loss_disc_Y = (loss_dy_real + loss_dy_fake) * 0.5
        
        total_loss_D = loss_disc_X + loss_disc_Y
        total_loss_D.backward()
        self.opt_D.step()
        
        return total_loss_G.item(), total_loss_D.item()
```
