# Generative Adversarial Networks (GANs) Quick Reference

---

## 1. GAN Variants Comparison

| Variant | Key Innovation | Objective Function / Loss | Primary Use Case |
| :--- | :--- | :--- | :--- |
| Vanilla GAN (2014) | Minimax game; adversarial formulation | $\min_G \max_D \mathbb{E}[\log D(x)] + \mathbb{E}[\log(1 - D(G(z)))]$ | Foundational proof of concept |
| DCGAN (2015) | Deep convolutional rules; all-conv layers | Non-saturating BCE: $-\mathbb{E}[\log D(G(z))]$ | Unsupervised image generation ($64\times 64$) |
| cGAN (2014) | Conditional vector concatenation | $\mathbb{E}[\log D(x, y)] + \mathbb{E}[\log(1 - D(G(z, y), y))]$ | Class-directed synthesis, text-to-image |
| WGAN-GP (2017) | Earth Mover distance; Gradient Penalty | $\mathbb{E}[D(\tilde{x})] - \mathbb{E}[D(x)] + \lambda \mathbb{E}[(\|\nabla D\|_2 - 1)^2]$ | Stable generation without mode collapse |
| ProGAN (2017) | Progressive multi-scale layer fade-in | Wasserstein loss with minibatch std dev | High-resolution face generation ($1024\times 1024$)|
| StyleGAN 1-3 | Mapping network $\mathcal{W}$, AdaIN / weight demod| Non-saturating logistic with $R_1$ regularization | Disentangled photorealistic image synthesis |
| Pix2Pix (2017) | U-Net generator + PatchGAN discriminator| $\mathcal{L}_{\text{cGAN}} + \lambda \|y - G(x)\|_1$ | Paired image-to-image translation |
| CycleGAN (2017) | Dual generators; cycle consistency | $\mathcal{L}_{\text{GAN}} + \lambda_{\text{cyc}} \mathcal{L}_{\text{cyc}} + \lambda_{\text{id}} \mathcal{L}_{\text{id}}$ | Unpaired cross-domain translation |

---

## 2. Practical GAN Training Stabilization Recipes

| Recipe / Technique | Implementation Rule | Failure Mode Prevented |
| :--- | :--- | :--- |
| Non-Saturating Loss | Train $G$ to maximize $\log D(G(z))$ rather than minimize $\log(1 - D(G(z)))$ | Early training gradient vanishing |
| One-Sided Label Smoothing | Set real target to 0.9, keep fake target strictly at 0.0 | Discriminator saturation and overconfidence |
| Two Time-Scale (TTUR) | Set $\text{lr}_D$ higher than $\text{lr}_G$ (e.g., $4\cdot 10^{-4}$ vs $1\cdot 10^{-4}$) | Discriminator falling behind generator |
| Spectral Normalization | Apply `spectral_norm` to discriminator conv/linear layers | Unbounded Lipschitz constants; gradient explosions|
| LeakyReLU Activations | Use LeakyReLU ($\alpha = 0.2$) across all discriminator layers | Dead neurons in discriminator |
| No Pooling Layers | Use strided conv for downsampling; transposed conv for upsampling | Loss of spatial coordinate gradients |

---

## 3. Quantitative Evaluation Metrics

| Metric | Target Quantity | Mathematical Basis | Sample Requirement | Direction |
| :--- | :--- | :--- | :--- | :--- |
| FID (Fréchet Inception Dist)| Realism + Diversity | $\|\mu_r - \mu_g\|_2^2 + \text{Tr}(\Sigma_r + \Sigma_g - 2(\Sigma_r\Sigma_g)^{1/2})$ | Large ($N \ge 10,000$, standard 50k) | Lower is better |
| IS (Inception Score) | Realism + Class Diversity | $\exp(\mathbb{E}[D_{\text{KL}}(p(y \mid x) \parallel p(y))])$ | Evaluates generated samples only | Higher is better |
| KID (Kernel Inception Dist)| Unbiased Feature Distance | Polynomial kernel Maximum Mean Discrepancy (MMD) | Robust on small sets ($N \approx 1,000$)| Lower is better |
| Precision / Recall | Fidelity vs Coverage | k-NN manifold overlap in Inception feature space | Large ($N \ge 10,000$) | Higher is better |
| LPIPS | Perceptual Distance | Weighted feature distance across pretrained VGG/AlexNet | Paired images ($x, y$) | Lower is better |

---

## 4. Architecture Patterns: Generator vs Discriminator

| Design Component | Standard Generator (G) | Standard Discriminator (D / Critic) |
| :--- | :--- | :--- |
| Input Layer | Latent noise $z \sim \mathcal{N}(0, I) \in \mathbb{R}^{100}$ | Raw image tensor $x \in [-1, 1]^{C \times H \times W}$ |
| Down/Upsampling | `ConvTranspose2d` or `Upsample` + `Conv2d` | Strided `Conv2d` (stride=2) |
| Normalization | `BatchNorm2d` on all hidden layers | `InstanceNorm2d` or `SpectralNorm` (no BN in WGAN-GP) |
| Hidden Activations | `ReLU` or `GELU` | `LeakyReLU(0.2)` |
| Output Layer | `Conv2d` + `Tanh` (maps to $[-1, 1]$) | Global Linear + `Sigmoid` (Standard) or Unbounded (WGAN)|

---

## 5. WGAN-GP Gradient Penalty Reference Implementation

```python
import torch
import torch.autograd as autograd

def compute_wgan_gp(critic, real_data, fake_data, lambda_gp=10.0, device="cuda"):
    batch_size = real_data.size(0)
    eps = torch.rand(batch_size, 1, 1, 1, device=device).expand_as(real_data)
    interpolated = (eps * real_data + (1.0 - eps) * fake_data).requires_grad_(True)
    
    critic_scores = critic(interpolated)
    grads = autograd.grad(
        outputs=critic_scores,
        inputs=interpolated,
        grad_outputs=torch.ones_like(critic_scores, device=device),
        create_graph=True,
        retain_graph=True
    )[0]
    
    grad_norm = grads.view(batch_size, -1).norm(2, dim=1)
    gradient_penalty = lambda_gp * torch.mean((grad_norm - 1.0) ** 2)
    return gradient_penalty
```
