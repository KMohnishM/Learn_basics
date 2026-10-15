# Neural Network Fundamentals Cheatsheet

---

## 1. Activation Functions Comparison

| Function | Mathematical Formula | Output Range | Ideal Use Case | Primary Limitation |
| :--- | :--- | :--- | :--- | :--- |
| **Sigmoid** | $\sigma(z) = 1 / (1 + e^{-z})$ | $(0, 1)$ | Binary classification output | Severe vanishing gradient |
| **Tanh** | $\tanh(z) = (e^z - e^{-z}) / (e^z + e^{-z})$ | $(-1, 1)$ | Zero-centered shallow layers | Vanishing gradient at tails |
| **ReLU** | $\max(0, z)$ | $[0, \infty)$ | Standard hidden layers | Dying ReLU (zero gradient if $z<0$) |
| **Leaky ReLU**| $\max(\alpha z, z), \alpha \approx 0.01$ | $(-\infty, \infty)$ | Prevents dying neurons | Requires tuning hyperparameter $\alpha$ |
| **GELU** | $z \cdot \Phi(z) \approx 0.5z(1 + \tanh(\dots))$ | $(-0.17, \infty)$ | Transformers (BERT, GPT, ViT) | Higher compute cost |
| **Softmax** | $e^{z_i} / \sum_j e^{z_j}$ | $(0, 1), \sum=1$ | Multi-class classification output| Output layer only |

---

## 2. Optimization Algorithms Comparison

| Optimizer | Update Mechanics | Memory Overhead | Best Use Case |
| :--- | :--- | :--- | :--- |
| **SGD** | $\mathbf{w} \leftarrow \mathbf{w} - \eta \mathbf{g}$ | Low (no moment buffers) | Simple convex baselines |
| **SGD+Momentum** | $\mathbf{v} \leftarrow \beta \mathbf{v} + \mathbf{g}; \; \mathbf{w} \leftarrow \mathbf{w} - \eta \mathbf{v}$ | Low ($+1$ buffer per parameter) | Vision models (ResNets, ConvNets) |
| **RMSProp** | Divides by moving root squared gradient | Medium ($+1$ variance buffer) | Non-stationary problems, RNNs |
| **Adam** | Combines Momentum + RMSProp + Bias Correction | High ($+2$ buffers per parameter)| General default, fast initial progress|
| **AdamW** | Decouples true weight decay from adaptive step | High ($+2$ buffers per parameter)| Transformers, Modern SOTA models |

---

## 3. Loss Functions Reference

| Loss Function | Mathematical Formulation | Typical Target $y$ | Paired Output Activation |
| :--- | :--- | :--- | :--- |
| **MSE Loss** | $\frac{1}{2n}\sum (y - \hat{y})^2$ | Continuous $\mathbb{R}$ | Linear (None) |
| **BCE with Logits**| $-\frac{1}{n}\sum [y \ln \sigma(z) + (1-y)\ln(1-\sigma(z))]$ | Binary $\{0, 1\}$ | Raw Linear Logits |
| **Cross-Entropy** | $-\sum_{c=1}^C y_c \ln(\text{softmax}(z)_c)$ | Discrete index / One-Hot | Raw Linear Logits |
| **Focal Loss** | $-\alpha_t (1 - p_t)^\gamma \log(p_t)$ | Severe Class Imbalance | Raw Linear Logits |

---

## 4. Normalization Layers: Batch vs. Layer Normalization

| Feature | Batch Normalization (`BatchNorm`) | Layer Normalization (`LayerNorm`) |
| :--- | :--- | :--- |
| **Normalization Axis** | Across batch dimension $B$ per channel $C$ | Across feature dimensions $(C, H, W)$ per sample |
| **Batch Size Sensitivity**| Degrades heavily when batch size $B < 4$ | Completely invariant to batch size ($B=1$ valid) |
| **Inference Behavior** | Uses frozen running stats ($\mu_{\text{run}}, \sigma^2_{\text{run}}$) | Computes mean/var directly from test sample |
| **Domain Standard** | Convolutional networks (CNNs, Computer Vision) | Transformers, Recurrent models, NLP |

---

## 5. Weight Initialization Schemes

| Method | Distribution / Variance Formula | Designed For Activation | PyTorch Function |
| :--- | :--- | :--- | :--- |
| **Zero Init** | $\mathbf{W} = \mathbf{0}$ | Biases only (Breaks symmetry if used on W) | `nn.init.constant_(b, 0.0)` |
| **Xavier Uniform** | $U(-\sqrt{6/(n_{\text{in}} + n_{\text{out}})}, \sqrt{6/(n_{\text{in}} + n_{\text{out}})})$ | Tanh, Sigmoid | `nn.init.xavier_uniform_(w)` |
| **Xavier Normal** | $\mathcal{N}(0, 2 / (n_{\text{in}} + n_{\text{out}}))$ | Tanh, Sigmoid | `nn.init.xavier_normal_(w)` |
| **He (Kaiming)** | $\mathcal{N}(0, \sqrt{2 / n_{\text{in}}})$ | ReLU, Leaky ReLU, GELU | `nn.init.kaiming_normal_(w)` |

---

## 6. PyTorch Training Loop Skeleton

```python
import torch
import torch.nn as nn
import torch.optim as optim

model = nn.Sequential(
    nn.Linear(input_dim, hidden_dim),
    nn.LayerNorm(hidden_dim),
    nn.GELU(),
    nn.Dropout(p=0.2),
    nn.Linear(hidden_dim, num_classes)
).to(device)

criterion = nn.CrossEntropyLoss()
optimizer = optim.AdamW(model.parameters(), lr=1e-3, weight_decay=1e-2)
scheduler = optim.lr_scheduler.CosineAnnealingLR(optimizer, T_max=epochs)

for epoch in range(epochs):
    model.train()
    for x_b, y_b in train_loader:
        x_b, y_b = x_b.to(device), y_b.to(device)
        optimizer.zero_grad()
        loss = criterion(model(x_b), y_b)
        loss.backward()
        nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
        optimizer.step()
    scheduler.step()
```
