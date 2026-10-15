# Questions and Answers: Generative Adversarial Networks (GANs)

This document provides rigorous, mathematically and architecturally detailed technical answers to 15 core questions in Generative Adversarial Networks, adversarial training dynamics, and contemporary deep generative modeling.

---

### Question 1: Explain the GAN minimax game — what is each player optimizing and what is the Nash equilibrium?

#### Answer:
The GAN framework (Goodfellow et al., 2014) is formulated as a two-player zero-sum game between a Generator $G(z; \theta_g)$ and a Discriminator $D(x; \theta_d)$, governed by the minimax value function $V(D, G)$:

$$\min_G \max_D V(D, G) = \mathbb{E}_{x \sim p_{\text{data}}(x)}[\log D(x)] + \mathbb{E}_{z \sim p_z(z)}[\log (1 - D(G(z)))]$$

1. Discriminator Objective:
The Discriminator acts as a binary classifier optimizing $\max_D V(D, G)$. It aims to output $D(x) \rightarrow 1$ for samples drawn from the empirical data distribution $p_{\text{data}}$ and $D(G(z)) \rightarrow 0$ for synthetic samples produced by the generator from noise prior $p_z(z) \sim \mathcal{N}(0, I)$. For any fixed generator $G$, the optimal discriminator is derived analytically by setting the functional derivative to zero:

$$D^*(x) = \frac{p_{\text{data}}(x)}{p_{\text{data}}(x) + p_g(x)}$$

2. Generator Objective:
The Generator acts as an adversary optimizing $\min_G V(D, G)$. It attempts to synthesize samples $G(z)$ such that the discriminator is fooled into classifying them as real, forcing $D(G(z)) \rightarrow 1$ so that $\log(1 - D(G(z))) \rightarrow -\infty$.

3. Nash Equilibrium:
When the optimal discriminator $D^*$ is substituted into $V(D, G)$, the value function simplifies to:

$$V(D^*, G) = -\log(4) + 2 \cdot D_{\text{JS}}(p_{\text{data}} \parallel p_g)$$

Because the Jensen-Shannon divergence $D_{\text{JS}}(p_{\text{data}} \parallel p_g)$ is non-negative and reaches zero if and only if the distributions are identical ($p_g = p_{\text{data}}$), the global Nash equilibrium occurs when:
- The generator distribution perfectly matches the true data distribution: $p_g(x) = p_{\text{data}}(x) \; \forall x \in \mathcal{X}$.
- The discriminator cannot distinguish real from fake, outputting a constant chance probability everywhere:

$$D^*(x) = \frac{p_{\text{data}}(x)}{p_{\text{data}}(x) + p_{\text{data}}(x)} = \frac{1}{2}$$

At this equilibrium point, neither player can unilaterally decrease their loss by altering their parameters.

```python
import torch

def bce_minimax_losses(real_scores, fake_scores):
    # Discriminator aims to maximize: log(D(x)) + log(1 - D(G(z)))
    d_loss_real = -torch.log(real_scores + 1e-8).mean()
    d_loss_fake = -torch.log(1.0 - fake_scores + 1e-8).mean()
    loss_d = d_loss_real + d_loss_fake
    
    # Original Generator aims to minimize: log(1 - D(G(z)))
    loss_g_minimax = torch.log(1.0 - fake_scores + 1e-8).mean()
    return loss_d, loss_g_minimax
```

---

### Question 2: What is mode collapse in GANs and what techniques address it?

#### Answer:
Mode collapse (also referred to as the "Helvetica scenario") is a pathological failure mode in GAN training where the generator maps diverse latent noise vectors $z$ to a tiny subset of output modes that successfully fool the discriminator, rather than covering the full support of $p_{\text{data}}$.

In complete mode collapse, the generator produces identical images regardless of $z$. In partial (or cycling) mode collapse, the generator synthesizes only one mode at a time (e.g., generating only digit "1" during epoch 1, then switching entirely to digit "8" during epoch 2 as the discriminator adapts), endlessly cycling through modes without achieving joint coverage.

Mathematical Cause:
The minimax game seeks a saddle point $\min_G \max_D V(D, G)$. If the generator is updated too fast relative to the discriminator, it exploits the weakness of the current discriminator state by placing all probability mass on the single point $x^* = \arg\max_x D(x)$. This arises because the standard JS divergence does not strongly penalize mode dropping: when $p_g(x) = 0$ on a mode where $p_{\text{data}}(x) > 0$, $D_{\text{JS}}$ remains bounded, unlike reverse KL divergence.

Engineering Solutions:
1. Minibatch Discrimination (Salimans et al., 2016):
Intermediate discriminator features are mapped into a tensor space where pairwise $L_1$ distances across all samples in the minibatch are computed. The resulting diversity statistics are concatenated to the feature maps. If the generator generates identical samples within a batch, the discriminator easily flags the lack of intra-batch diversity.
2. Wasserstein GAN (WGAN / WGAN-GP):
Replaces JS divergence with the Earth Mover's Distance. Because the Wasserstein distance is continuous and linear with respect to probability mass movement, it penalizes missing modes smoothly and eliminates mode collapse in practice.
3. Feature Matching:
Replaces the scalar adversarial target with an objective that penalizes the $L_2$ difference between the expected intermediate activation vectors of real versus generated samples:

$$\mathcal{L}_{\text{FM}} = \|\mathbb{E}_{x \sim p_{\text{data}}}[f(x)] - \mathbb{E}_{z \sim p_z}[f(G(z))]\|_2^2$$

```python
import torch
import torch.nn as nn

class FeatureMatchingLoss(nn.Module):
    def __init__(self):
        super().__init__()
        self.mse = nn.MSELoss()

    def forward(self, intermediate_real_features, intermediate_fake_features):
        mean_real = torch.mean(intermediate_real_features, dim=0)
        mean_fake = torch.mean(intermediate_fake_features, dim=0)
        return self.mse(mean_fake, mean_real)
```

---

### Question 3: Why does the original GAN loss suffer from vanishing gradients early in training?

#### Answer:
In the original minimax GAN formulation (Goodfellow et al., 2014), the generator optimizes:

$$\min_G \mathbb{E}_{z \sim p_z}[\log(1 - D(G(z)))]$$

Early in training, the generator is randomly initialized and produces samples that look like uncorrelated Gaussian noise, while the discriminator is presented with clean, structured real images. Because real and fake distributions are disjoint and easily separable, the discriminator learns very quickly, assigning $D(G(z)) \approx 0$ with high confidence.

Let $a = D(G(z)) = \sigma(s) \in (0, 1)$ represent the discriminator output for a generated sample, where $s$ is the pre-activation logit and $\sigma(s) = \frac{1}{1 + e^{-s}}$ is the sigmoid activation function. 
The generator's loss contribution for this sample is $L_G = \log(1 - a) = \log(1 - \sigma(s))$.

Computing the gradient of $L_G$ with respect to the discriminator's logit $s$ via the chain rule:

$$\frac{\partial L_G}{\partial s} = \frac{\partial \log(1 - a)}{\partial a} \cdot \frac{\partial \sigma(s)}{\partial s} = \left(-\frac{1}{1 - a}\right) \cdot [a(1 - a)] = -a = -D(G(z))$$

Notice the behavior of this gradient:
- As the discriminator becomes highly competent early in training, $D(G(z)) \rightarrow 0$.
- Consequently, $\frac{\partial L_G}{\partial s} \rightarrow 0$.
The gradient transmitted through backpropagation to update the generator's weights vanishes completely.

The Non-Saturating Heuristic:
To resolve this, Goodfellow et al. replaced the objective with the non-saturating loss: $\max_G \log D(G(z))$, or equivalently minimizing $L_G^{\text{NS}} = -\log D(G(z))$.
Computing the gradient under this formulation:

$$\frac{\partial L_G^{\text{NS}}}{\partial s} = -\frac{1}{a} \cdot [a(1 - a)] = -(1 - a) = -(1 - D(G(z)))$$

When $D(G(z)) \rightarrow 0$ (generator is failing completely early on), the gradient magnitude is $|-(1 - 0)| = 1.0$ (its theoretical maximum). This delivers strong learning signals to the generator when it is weakest.

```python
import torch

logits = torch.tensor([-10.0, -5.0, 0.0, 5.0], requires_grad=True)
probs = torch.sigmoid(logits)

# Minimax loss gradient: vanishes as logits -> -inf (probs -> 0)
loss_minimax = torch.log(1.0 - probs).sum()
loss_minimax.backward()
print("Minimax gradient w.r.t logits:", logits.grad)  # Close to 0 for small logits!

# Reset gradients
logits.grad.zero_()

# Non-saturating loss gradient: large as logits -> -inf (probs -> 0)
loss_ns = -torch.log(torch.sigmoid(logits)).sum()
loss_ns.backward()
print("Non-saturating gradient w.r.t logits:", logits.grad)  # Close to -1.0 for small logits!
```

---

### Question 4: What is the Wasserstein distance and why is it better than JS divergence for GANs?

#### Answer:
The Wasserstein-1 distance (also known as the Earth Mover's Distance) measures the minimum cost of transporting probability mass to transform one probability distribution $P_r$ into another distribution $P_g$:

$$W(P_r, P_g) = \inf_{\gamma \in \Pi(P_r, P_g)} \mathbb{E}_{(x, y) \sim \gamma}[\|x - y\|]$$

where $\Pi(P_r, P_g)$ is the collection of all joint distributions $\gamma(x, y)$ whose marginals are $P_r$ and $P_g$. Intuitively, if probability mass is viewed as dirt, $W(P_r, P_g)$ is the minimum work (mass $\times$ distance) required to morph the dirt pile $P_r$ into $P_g$.

Why JS Divergence Fails in High Dimensions:
In deep learning, images reside on low-dimensional submanifolds embedded in high-dimensional ambient space $\mathbb{R}^D$ (e.g., $D = 256 \times 256 \times 3 \approx 200,000$). When two manifolds $P_r$ and $P_g$ are low-dimensional, they almost surely have measure-zero intersection in general position.
When supports do not overlap:
- $D_{\text{JS}}(P_r \parallel P_g) = \log 2$ (a constant maximum value).
Because $D_{\text{JS}}$ is completely constant whenever supports are disjoint, its derivative with respect to generator parameters $\theta$ is identically zero. The generator receives no gradient indicating which direction in ambient space to move its manifold toward the real data manifold.

Why Wasserstein Distance is Superior:
1. Continuity and Differentiability Everywhere: Even when $P_r$ and $P_g$ have completely disjoint supports with zero overlap, $W(P_r, P_g)$ provides a smooth, continuous, and linear gradient that reflects the Euclidean distance between the supports.
2. Meaningful Loss Curve: In standard GANs, discriminator and generator losses oscillate chaotically and do not correlate with visual fidelity. In WGAN, the Critic loss approximates the negative Wasserstein distance; as the model trains, the loss decreases monotonically and correlates directly with visual image quality.

```python
import torch

# 1D comparison: Real distribution at x=0, Generated at x=theta
theta = torch.tensor([5.0], requires_grad=True)

# Wasserstein distance: simply |theta - 0|
w_dist = torch.abs(theta)
w_dist.backward()
print("Wasserstein gradient w.r.t theta:", theta.grad.item())  # Constant 1.0 (smooth slope!)
```

---

### Question 5: What is the gradient penalty in WGAN-GP and why is it better than weight clipping?

#### Answer:
Under the Kantorovich-Rubinstein duality theorem, computing the Wasserstein distance requires evaluating the supremum over all 1-Lipschitz continuous functions:

$$W(P_r, P_g) = \sup_{\|D\|_L \le 1} \mathbb{E}_{x \sim P_r}[D(x)] - \mathbb{E}_{\tilde{x} \sim P_g}[D(\tilde{x})]$$

A function $D: \mathcal{X} \rightarrow \mathbb{R}$ is 1-Lipschitz if $\|D(x) - D(y)\| \le \|x - y\|$ for all $x, y$, which is equivalent to requiring the gradient norm to be bounded by 1 everywhere: $\|\nabla_x D(x)\|_2 \le 1$.

1. Weight Clipping (WGAN, Arjovsky et al., 2017):
The original WGAN enforced the Lipschitz constraint by clamping all weights of the Critic network to a compact box $[-c, c]$ (e.g., $c = 0.01$) after each gradient update.
Failure Modes of Weight Clipping:
- Capacity Underutilization: Weight clipping forces the network to learn overly simple linear functions.
- Vanishing/Exploding Gradients: If $c$ is chosen slightly too small, gradients vanish exponentially as they backpropagate through Critic layers; if $c$ is slightly too large, gradients explode.

2. Gradient Penalty (WGAN-GP, Gulrajani et al., 2017):
WGAN-GP enforces the Lipschitz condition dynamically via a soft penalty added to the Critic's objective. Because the optimal Critic under the Kantorovich-Rubinstein duality has gradient norm exactly equal to 1 almost everywhere along the straight lines connecting points in $P_r$ and $P_g$, WGAN-GP samples interpolated points:

$$\hat{x} = \epsilon x + (1 - \epsilon) \tilde{x}, \quad \text{where } \epsilon \sim U(0, 1), \; x \sim P_r, \; \tilde{x} \sim P_g$$

and penalizes deviations of the gradient norm from 1:

$$\mathcal{L}_{\text{GP}} = \lambda \mathbb{E}_{\hat{x}}\left[\left(\|\nabla_{\hat{x}} D(\hat{x})\|_2 - 1\right)^2\right]$$

with penalty coefficient typically set to $\lambda = 10$.

Why WGAN-GP is Superior:
- Preserves full representational capacity without constraining individual weight tensors.
- Yields stable gradient propagation across deep architectures (ResNets, 100+ layers) without hyperparameter sensitivity.

```python
import torch
import torch.autograd as autograd

def calc_gradient_penalty(critic, real, fake, device="cpu", lambda_gp=10.0):
    b_size = real.size(0)
    eps = torch.rand(b_size, 1, 1, 1, device=device).expand_as(real)
    x_hat = (eps * real + (1 - eps) * fake).requires_grad_(True)
    
    c_out = critic(x_hat)
    grads = autograd.grad(
        outputs=c_out,
        inputs=x_hat,
        grad_outputs=torch.ones_like(c_out),
        create_graph=True,
        retain_graph=True
    )[0]
    
    grad_norm = grads.view(b_size, -1).norm(2, dim=1)
    gp = lambda_gp * torch.mean((grad_norm - 1.0) ** 2)
    return gp
```

---

### Question 6: How does StyleGAN's mapping network and AdaIN work?

#### Answer:
StyleGAN (Karras et al., 2018) redesigns the generator by separating latent space mapping from image synthesis, drawing inspiration from neural style transfer.

1. The Mapping Network ($f: \mathcal{Z} \rightarrow \mathcal{W}$):
Traditional GANs feed a noise vector $z \sim \mathcal{N}(0, I)$ directly into the initial convolution layer. Because $z$ is constrained to follow a fixed isotropic Gaussian distribution, the latent dimensions are unavoidably entangled: changing a single attribute (such as hair length) unintentionally alters unrelated attributes (such as gender or facial expression) because the data manifold has curved topological holes.
StyleGAN passes $z$ through an 8-layer MLP mapping network to generate an intermediate latent vector $w \in \mathcal{W}$ (dimension 512). The intermediate space $\mathcal{W}$ is not restricted to any fixed density, allowing it to uncurl and become linearly disentangled.

2. Synthesis Network and Learned Constant:
StyleGAN discards traditional spatial noise input at the beginning of the synthesis network. Instead, synthesis begins with a learned, trainable constant tensor of shape $(512 \times 4 \times 4)$.

3. Adaptive Instance Normalization (AdaIN):
The latent vector $w$ controls the synthesis network by modulating feature statistics after each convolutional layer. AdaIN normalizes each feature channel independently and applies scale and shift parameters derived from $w$:

$$\text{AdaIN}(x_i, y) = y_{s, i} \left(\frac{x_i - \mu(x_i)}{\sigma(x_i)}\right) + y_{b, i}$$

where:
- $x_i$ is an intermediate feature map of channel $i$.
- $\mu(x_i)$ and $\sigma(x_i)$ are the spatial mean and standard deviation of channel $i$.
- $y = (y_s, y_b)$ is a style tuple generated by specialized linear affine transformations of $w$: $y = \text{Affine}(w)$.

By injecting $w$ at different resolutions, StyleGAN achieves coarse-to-fine attribute control: early layers ($4 \times 4$ to $8 \times 8$) control pose and face shape; middle layers ($16 \times 16$ to $32 \times 32$) control facial features and hairstyle; fine layers ($64 \times 64$ to $1024 \times 1024$) control color palette and micro-textures.

```python
import torch
import torch.nn as nn

class AdaIN(nn.Module):
    def __init__(self, channels, w_dim=512):
        super().__init__()
        self.affine = nn.Linear(w_dim, channels * 2)

    def forward(self, x, w):
        # x shape: (B, C, H, W); w shape: (B, w_dim)
        style = self.affine(w).unsqueeze(-1).unsqueeze(-1)
        scale, bias = style.chunk(2, dim=1)
        
        # Instance normalization across spatial dimensions H, W
        mean = x.mean(dim=[2, 3], keepdim=True)
        var = x.var(dim=[2, 3], keepdim=True, unbiased=False)
        norm_x = (x - mean) / torch.sqrt(var + 1e-8)
        
        return norm_x * (scale + 1.0) + bias
```

---

### Question 7: What is CycleGAN's cycle consistency loss and what problem does it solve?

#### Answer:
CycleGAN (Zhu et al., 2017) performs image-to-image translation between two visual domains $X$ and $Y$ in the absence of paired training examples (e.g., translating photos of horses to zebras, or summer landscapes to winter scenes).

1. The Indeterminacy Problem of Pure Adversarial Loss:
Given unpaired sets $\{x_i\} \subset X$ and $\{y_j\} \subset Y$, an adversarial loss $\mathcal{L}_{\text{GAN}}(G, D_Y)$ trained to map $G: X \rightarrow Y$ requires only that the distribution of $G(X)$ matches the distribution of $Y$. 
However, there exist infinitely many possible bijective mappings that can map the set $X$ onto the distribution $Y$. A generator guided purely by adversarial loss can arbitrarily map any input horse $x$ to any random zebra $y$, completely ignoring the input image's geometry, background, pose, and orientation. In extreme cases, $G$ suffers from mode collapse, mapping all inputs to a single photorealistic zebra.

2. The Cycle Consistency Formulation:
To constrain the solution space, CycleGAN introduces the structural assumption of cycle consistency: translating an image from domain $X$ to domain $Y$ via $G$, and then translating it back to domain $X$ via inverse mapping $F: Y \rightarrow X$, must recover the original input image:

$$\hat{x} = F(G(x)) \approx x, \quad \hat{y} = G(F(y)) \approx y$$

The cycle consistency loss is defined using the pixel-level $L_1$ norm:

$$\mathcal{L}_{\text{cyc}}(G, F) = \mathbb{E}_{x \sim p_{\text{data}}(x)}[\|F(G(x)) - x\|_1] + \mathbb{E}_{y \sim p_{\text{data}}(y)}[\|G(F(y)) - y\|_1]$$

Why $L_1$ is Used:
The $L_1$ norm encourages sharp structural reconstructions without encouraging blurriness, forcing the networks $G$ and $F$ to preserve structural topology, object boundaries, and spatial poses across translations.

```python
import torch
import torch.nn as nn

l1_criterion = nn.L1Loss()

def compute_cycle_consistency_loss(gen_G, gen_F, real_x, real_y, lambda_cyc=10.0):
    fake_y = gen_G(real_x)
    rec_x = gen_F(fake_y)
    loss_cyc_x = l1_criterion(rec_x, real_x)
    
    fake_x = gen_F(real_y)
    rec_y = gen_G(fake_x)
    loss_cyc_y = l1_criterion(rec_y, real_y)
    
    return lambda_cyc * (loss_cyc_x + loss_cyc_y)
```

---

### Question 8: What is progressive growing in ProGAN?

#### Answer:
Progressive Growing of GANs (ProGAN; Karras et al., 2017) is a training methodology designed to overcome the instability of synthesizing high-resolution images ($1024 \times 1024$) directly from scratch.

1. The High-Resolution Instability Problem:
When training high-resolution GANs end-to-end:
- The Discriminator easily detects microscopic high-frequency artifacts (unnatural pixel gradients), allowing it to overpower the generator instantly.
- The Generator struggles because gradient updates are dominated by noise, leading to mode collapse or divergence.
- Training requires massive GPU memory footprints to store intermediate activations for large spatial grids across deep stacks.

2. The Progressive Growing Mechanism:
ProGAN begins training at a low spatial resolution: $4 \times 4$ pixels.
- Both the Generator and Discriminator start with only 1 or 2 convolutional layers.
- At this resolution, the networks learn only global color distributions and coarse structural silhouettes, training quickly and stably.
- Once training stabilizes at $4 \times 4$, layers are added to both networks simultaneously, doubling the spatial resolution ($8 \times 8 \rightarrow 16 \times 16 \rightarrow 32 \times 32 \rightarrow \dots \rightarrow 1024 \times 1024$).

3. Smooth Fade-In Phase:
To avoid catastrophic shocks to existing learned representations when appending new layers, ProGAN introduces new layers using a smooth fade-in parameter $\alpha \in [0, 1]$ that linearly increases over training steps:
- For Generator: The output is a linear combination of the upsampled low-resolution image and the new high-resolution convolutional output:

$$x_{\text{out}} = (1 - \alpha) \cdot \text{Upsample}(x_{\text{low}}) + \alpha \cdot \text{Conv}_{\text{high}}(x_{\text{feat}})$$

- For Discriminator: An analogous fade-in smoothly blends downsampled inputs with new downsampling convolutional layers.

This staged curriculum breaks a difficult high-dimensional generative task into a sequence of simpler, incremental resolution steps.

```python
import torch
import torch.nn as nn
import torch.nn.functional as F

def progressive_fade_in_generator(low_res_feat, high_res_feat, to_rgb_low, to_rgb_high, alpha):
    # Upsample lower resolution representation
    rgb_low = to_rgb_low(F.interpolate(low_res_feat, scale_factor=2, mode='nearest'))
    # Process through new high resolution block
    rgb_high = to_rgb_high(high_res_feat)
    # Smooth linear interpolation
    return (1.0 - alpha) * rgb_low + alpha * rgb_high
```

---

### Question 9: How does a PatchGAN discriminator work?

#### Answer:
A PatchGAN discriminator (introduced by Isola et al., 2017 in Pix2Pix) is a fully convolutional network designed to penalize visual artifacts strictly at the scale of local image patches rather than classifying the image globally.

1. Limitations of Standard Global Discriminators:
A standard discriminator maps an entire image ($H \times W \times C$) down to a single global scalar logit $D(x) \in \mathbb{R}$. This architecture compresses all spatial relationships into a single pooled representation. Consequently, it often misses localized blurriness or texture degradation and requires a large number of parameters to cover global receptive fields.

2. The PatchGAN Architecture:
PatchGAN classifies each overlapping $N \times N$ patch in an image as real or fake:
- The network consists exclusively of convolutional layers (no fully connected layers or global pooling).
- The output of the network is a 2D spatial feature map of shape $(B, 1, H_{\text{out}}, W_{\text{out}})$.
- Each coordinate $(i, j)$ in the output grid has a receptive field corresponding to an $N \times N$ patch in the original input image. A typical configuration uses $N = 70$ (a $70 \times 70$ PatchGAN).

3. Loss Formulation and Statistical Advantage:
The final discriminator loss is computed by averaging binary cross-entropy or mean squared error across all spatial elements of the output grid:

$$\mathcal{L}_{\text{PatchGAN}} = \frac{1}{H_{\text{out}} W_{\text{out}}} \sum_{i=1}^{H_{\text{out}}} \sum_{j=1}^{W_{\text{out}}} \ell(D(x)_{i, j}, y)$$

Advantages:
- Local Texture Realism: It focuses explicitly on high-frequency details (sharp edges, textures, style consistency).
- Independent of Image Size: Because it is fully convolutional, a $70 \times 70$ PatchGAN can run on arbitrarily large images at inference time without architectural modification.
- Parameter Efficiency: It requires significantly fewer parameters than a global discriminator.

```python
import torch
import torch.nn as nn

class PatchGANDiscriminator(nn.Module):
    def __init__(self, in_channels=3, features=[64, 128, 256, 512]):
        super().__init__()
        layers = []
        c = in_channels
        for f in features:
            layers.append(nn.Conv2d(c, f, kernel_size=4, stride=2, padding=1))
            layers.append(nn.BatchNorm2d(f))
            layers.append(nn.LeakyReLU(0.2, inplace=True))
            c = f
        # Final conv produces a 2D spatial grid of patch logits
        layers.append(nn.Conv2d(c, 1, kernel_size=4, stride=1, padding=1))
        self.net = nn.Sequential(*layers)

    def forward(self, x):
        return self.net(x)  # Shape: (B, 1, H_out, W_out)
```

---

### Question 10: What is FID (Fréchet Inception Distance) and how is it computed?

#### Answer:
Fréchet Inception Distance (FID; Heusel et al., 2017) is the standard metric used to quantitatively evaluate the realism and diversity of images synthesized by generative models.

1. Theoretical Intuition:
Pixel-space metrics (such as MSE or SSIM) fail because pixel differences do not correlate with human perceptual judgments of quality. FID addresses this by comparing statistical distributions in a high-level feature space extracted from a standard pretrained deep neural network (Inception-v3 trained on ImageNet).

2. Mathematical Formulation:
- A large sample of real images $X_r$ (typically $N = 50,000$) and generated images $X_g$ are passed through Inception-v3.
- The 2048-dimensional feature vectors are extracted from the penultimate average pooling layer.
- The feature representations of real and synthetic images are modeled as multivariate Gaussian distributions: $\mathcal{N}(\mu_r, \Sigma_r)$ and $\mathcal{N}(\mu_g, \Sigma_g)$, where $\mu$ is the empirical mean vector and $\Sigma$ is the empirical covariance matrix.
- FID is defined as the Fréchet distance (the Wasserstein-2 distance) between these two continuous Gaussian distributions:

$$\text{FID} = \|\mu_r - \mu_g\|_2^2 + \text{Tr}\left(\Sigma_r + \Sigma_g - 2(\Sigma_r \Sigma_g)^{1/2}\right)$$

where $\text{Tr}$ denotes the matrix trace, and $(\Sigma_r \Sigma_g)^{1/2}$ is the unique positive semi-definite matrix square root.

3. Properties:
- Lower is Better: An FID of 0 indicates that the feature distributions match identically.
- Sensitive to Fidelity and Diversity: If generated images are noisy or blurry, $\|\mu_r - \mu_g\|_2^2$ increases. If the generator suffers from mode collapse, $\Sigma_g$ collapses, which increases the covariance term.
- Sample Size Dependency: FID has a positive empirical bias on small sample sizes; evaluations must report sample count (standard is 50k samples).

```python
import numpy as np
from scipy import linalg

def calculate_fid(mu_r, sigma_r, mu_g, sigma_g):
    diff = mu_r - mu_g
    # Product of covariances
    covmean, _ = linalg.sqrtm(sigma_r.dot(sigma_g), disp=False)
    if np.iscomplexobj(covmean):
        covmean = covmean.real
    
    fid = diff.dot(diff) + np.trace(sigma_r + sigma_g - 2.0 * covmean)
    return float(fid)
```

---

### Question 11: How do diffusion models differ from GANs and why have they largely replaced GANs?

#### Answer:
Diffusion models (DDPM; Ho et al., 2020) and GANs (Goodfellow et al., 2014) represent fundamentally different generative paradigms.

1. Paradigm Divergence:
- GANs optimize a two-player adversarial minimax game ($\min_G \max_D V(D, G)$). The generator learns in a single step to map noise $z \sim \mathcal{N}(0, I)$ directly to the data manifold via non-convex game-theoretic dynamics.
- Diffusion Models optimize a stable, non-adversarial regression objective. The generative process is decomposed into a forward process that adds Gaussian noise over $T$ steps (a fixed Markov chain), and a reverse denoising process parameterized by a neural network $\epsilon_\theta(x_t, t)$ trained via simple Mean Squared Error (MSE):

$$\mathcal{L}_{\text{simple}}(\theta) = \mathbb{E}_{t, x_0, \epsilon}\left[\|\epsilon - \epsilon_\theta(x_t, t)\|^2\right]$$

2. Why Diffusion Has Displaced GANs:
- Optimization Stability: Diffusion training minimizes a convex regression loss over noise predictions. There is no discriminator, no minimax instability, and zero hyperparameter balance required between competing networks.
- Full Distribution Coverage (No Mode Collapse): Because diffusion models maximize a variational lower bound on log-likelihood, they cover the entire data distribution, capturing rare modes and tails that GANs drop.
- Scalability: Diffusion architectures (such as Diffusion Transformers - DiT) scale predictably with model parameters and compute, following smooth empirical scaling laws.
- Controllability via Classifier-Free Guidance (CFG): Diffusion supports text-to-image conditioning through CFG, providing sharp alignment with user prompts.

3. The Trade-Off:
The main drawback of diffusion is sampling latency: while GANs generate images in a single forward pass ($O(1)$), standard diffusion requires 20 to 1000 iterative sequential denoising evaluations ($O(T)$), although distillation techniques (e.g., LCM, Consistency Models) are bridging this gap.

---

### Question 12: What is label smoothing in GAN training?

#### Answer:
Label smoothing is a regularization technique in GAN training that replaces hard binary targets (0 and 1) in the discriminator's binary cross-entropy objective with softened target values (Salimans et al., 2016).

1. The Problem with Hard Binary Targets:
When trained with hard labels ($y_{\text{real}} = 1.0$), the discriminator minimizes:

$$\mathcal{L}_D = -\log(\sigma(s_{\text{real}})) = \log(1 + e^{-s_{\text{real}}})$$

To drive this loss to zero, the discriminator is forced to drive pre-activation logits $s_{\text{real}} \rightarrow +\infty$. As logits grow large, the sigmoid function saturates, and its derivative $\sigma'(s) = \sigma(s)(1 - \sigma(s))$ approaches zero. This results in vanishing gradients transmitted back to the generator and makes the discriminator vulnerable to adversarial overconfidence.

2. One-Sided Label Smoothing:
Salimans et al. proved that smoothing must be applied strictly to the real targets (one-sided), replacing $1.0$ with $0.9$:
- Real Targets: $y_{\text{real}} = 0.9$ (or $1.0 - \alpha$, where $\alpha = 0.1$).
- Fake Targets: $y_{\text{fake}} = 0.0$ (strictly unsmoothed!).

Why One-Sided Smoothing is Essential:
If fake targets are also smoothed (e.g., $y_{\text{fake}} = 0.1$):

$$D^*(x) = \frac{p_{\text{data}}(x) \cdot 0.9 + p_g(x) \cdot 0.1}{p_{\text{data}}(x) + p_g(x)}$$

In regions where $p_{\text{data}}(x) = 0$ but $p_g(x) > 0$ (unrealistic generated samples), the optimal discriminator would evaluate to $D^*(x) = 0.1 / 1.0 = 0.1$. The discriminator is rewarded for placing probability mass on fake samples, encouraging the generator to reinforce incorrect modes. One-sided smoothing avoids this error while preventing discriminator overconfidence.

```python
import torch
import torch.nn as nn

criterion = nn.BCELoss()

def train_step_label_smoothing(discriminator, real_imgs, fake_imgs):
    b_size = real_imgs.size(0)
    # One-sided label smoothing: real is 0.9, fake is strictly 0.0
    real_labels = torch.full((b_size, 1), 0.9, device=real_imgs.device)
    fake_labels = torch.zeros(b_size, 1, device=fake_imgs.device)
    
    loss_real = criterion(discriminator(real_imgs), real_labels)
    loss_fake = criterion(discriminator(fake_imgs.detach()), fake_labels)
    return loss_real + loss_fake
```

---

### Question 13: How does conditional GAN differ from unconditional GAN?

#### Answer:
An unconditional GAN models the marginal distribution of data $p(x)$ by mapping an unstructured latent noise vector $z \sim p_z$ to synthetic data $x = G(z)$. The user has no control over the class, semantics, or attributes of the generated sample.

A Conditional GAN (cGAN; Mirza & Osindero, 2014) models the conditional distribution $p(x \mid y)$ by feeding auxiliary conditioning information $y$ (such as class labels, text prompts, or segmentation masks) into both the Generator and the Discriminator.

1. Architectural Mechanics:
- Generator: $G(z, y)$ takes both latent noise $z$ and condition $y$. The condition $y$ is projected (e.g., via an embedding layer) and concatenated to $z$:

$$x_{\text{fake}} = G([z, \text{Embed}(y)])$$

- Discriminator: $D(x, y)$ takes the image $x$ (real or fake) and condition $y$. The condition $y$ is spatially expanded and concatenated along the channel dimension with $x$:

$$\text{Validity} = D([x, \text{SpatialEmbed}(y)])$$

2. The Dual Classification Role of $D(x, y)$:
In an unconditional GAN, the discriminator only evaluates whether $x$ looks photorealistic. In a conditional GAN, the discriminator evaluates two distinct criteria simultaneously:
- Is image $x$ photorealistic?
- Does image $x$ accurately match conditioning label $y$?

If a generator generates a flawless, photorealistic cat when prompted with the label "dog", the cGAN discriminator penalizes the sample because the image features do not align with the conditioning channel.

```python
import torch
import torch.nn as nn

class CGANInputProjection(nn.Module):
    def __init__(self, num_classes=10, embed_dim=32, latent_dim=100):
        super().__init__()
        self.embedding = nn.Embedding(num_classes, embed_dim)

    def forward(self, z, labels):
        # Concatenate embedded class vector to noise vector
        emb = self.embedding(labels)
        return torch.cat([z, emb], dim=-1)  # Shape: (B, latent_dim + embed_dim)
```

---

### Question 14: What is spectral normalization and why is it used in GANs?

#### Answer:
Spectral Normalization (Miyato et al., 2018) is a layer-level normalization technique that enforces a 1-Lipschitz constraint on the discriminator by bounding the spectral norm of each weight matrix.

1. The Lipschitz Requirement:
The stability of Wasserstein GANs and the prevention of exploding discriminator gradients depend on ensuring that the discriminator $D$ is a 1-Lipschitz continuous function:

$$\|D(x) - D(y)\| \le M \|x - y\|$$

For a neural network composed of alternating linear transformations $W_l$ and activation functions $a_l$:

$$\|D\|_{\text{Lip}} \le \prod_{l=1}^L \|W_l\|_{\text{Lip}}$$

If the activation functions (e.g., ReLU, LeakyReLU) have Lipschitz constant $\le 1$, the Lipschitz constant of each linear layer is exactly equal to its operator norm (the matrix spectral norm $\sigma(W)$), which is the largest singular value of $W$:

$$\sigma(W) = \max_{h \neq 0} \frac{\|W h\|_2}{\|h\|_2}$$

2. Operational Mechanism:
Spectral normalization replaces each weight matrix $W$ with a normalized matrix:

$$W_{\text{SN}} = \frac{W}{\sigma(W)}$$

Computing the exact largest singular value via full Singular Value Decomposition (SVD) at every training iteration is computationally prohibitive ($O(d^3)$). Instead, spectral normalization applies power iteration:
Given vectors $u$ and $v$, the power iteration updates:

$$v \leftarrow \frac{W^T u}{\|W^T u\|_2}, \quad u \leftarrow \frac{W v}{\|W v\|_2}$$

$$\sigma(W) \approx u^T W v$$

In practice, a single power iteration per training step converges smoothly because $W$ changes slowly between SGD iterations.

Why Spectral Normalization is Superior:
- Unlike weight clipping, it does not collapse the rank of weight matrices.
- Unlike gradient penalty, it requires no extra backward passes for gradient computation, making it computationally lightweight.

```python
import torch
import torch.nn as nn
from torch.nn.utils import spectral_norm

# Applying Spectral Normalization directly to a PyTorch Conv2d layer
conv_layer = nn.Conv2d(64, 128, kernel_size=4, stride=2, padding=1)
sn_conv = spectral_norm(conv_layer)

x = torch.randn(4, 64, 32, 32)
out = sn_conv(x)
print("Spectrally normalized conv output shape:", out.shape)
```

---

### Question 15: What is the difference between the Z latent space and W latent space in StyleGAN?

#### Answer:
In StyleGAN (Karras et al., 2018), the latent representation is split into an initial noise space $\mathcal{Z}$ and an intermediate learned space $\mathcal{W}$.

1. The Input Latent Space $\mathcal{Z}$:
- Typically an isotropic multivariate Gaussian $\mathcal{Z} \sim \mathcal{N}(0, I)$ or uniform distribution $\mathcal{Z} \sim \mathcal{U}(-1, 1)^d$ in $\mathbb{R}^{512}$.
- The Entanglement Dilemma: Natural data attributes (e.g., eyeglasses, age, hair length, ethnicity) do not follow an independent Gaussian distribution; their true manifold has complex curved shapes and missing combinations (e.g., long beards on infants do not exist). Because $z$ is forced to match an isotropic sphere, the network must warp and distort the latent space to map onto the data distribution. As a result, attributes become entangled: moving along one direction in $\mathcal{Z}$ changes multiple visual features simultaneously.

2. The Intermediate Latent Space $\mathcal{W}$:
- Produced by passing $z \in \mathcal{Z}$ through an 8-layer MLP Mapping Network $f: \mathcal{Z} \rightarrow \mathcal{W}$.
- Disentanglement: The intermediate space $\mathcal{W} \subset \mathbb{R}^{512}$ is not constrained to match any predefined fixed probability distribution. The mapping network can "uncurl" and deform $\mathcal{W}$ such that factors of variation align linearly with orthogonal axes.

3. Quantifying Disentanglement:
- Perceptual Path Length (PPL): Evaluates the smoothness of interpolations. In entangled space $\mathcal{Z}$, interpolating between two points causes abrupt, non-linear visual jumps (high PPL). In $\mathcal{W}$, linear interpolation $w = (1 - \alpha)w_1 + \alpha w_2$ produces smooth transitions (low PPL).
- Linear Separability: A linear hyperplane in $\mathcal{W}$ can cleanly segment binary attributes (e.g., smiling vs. not smiling), whereas in $\mathcal{Z}$, attributes require highly non-linear decision boundaries.

```
Z space vs W space Manifold Geometry:

Data Manifold (Curved, non-convex)     Latent Space Z (Constrained sphere)    Intermediate Space W (Uncurled)
           /\                                     (   )                              | |
          /  \  <--- Missing modes                 ( O )  <--- Severe distortion      | |  <--- Linear orthogonal
         /____\                                   (   )                              |_|       disentanglement
```

```python
import torch
import torch.nn as nn

class StyleGANMappingNetwork(nn.Module):
    def __init__(self, z_dim=512, w_dim=512, num_layers=8):
        super().__init__()
        layers = []
        for _ in range(num_layers):
            layers.append(nn.Linear(z_dim if _ == 0 else w_dim, w_dim))
            layers.append(nn.LeakyReLU(0.2))
        self.mapping = nn.Sequential(*layers)

    def forward(self, z):
        # Pixel-normalize z prior to mapping
        z_norm = z / torch.sqrt(torch.mean(z ** 2, dim=-1, keepdim=True) + 1e-8)
        w = self.mapping(z_norm)
        return w  # Disentangled intermediate latent representation
```
