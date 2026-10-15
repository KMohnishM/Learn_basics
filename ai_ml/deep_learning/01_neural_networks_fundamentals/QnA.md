# Frequently Asked Questions: Neural Network Fundamentals

---

### Question 1: What is backpropagation and derive the gradient for a simple two-layer network.

**Answer:**
Backpropagation is the application of reverse-mode automatic differentiation over computational graphs using the multivariable chain rule. It enables the efficient calculation of partial derivatives of a scalar loss function $\mathcal{L}$ with respect to all parameter matrices in $\mathcal{O}(N)$ operations, where $N$ is the parameter count.

Consider a 2-layer network with input $\mathbf{X} \in \mathbb{R}^{d \times m}$, hidden layer pre-activation $\mathbf{Z}^{[1]} = \mathbf{W}^{[1]}\mathbf{X} + \mathbf{b}^{[1]}$, activation $\mathbf{A}^{[1]} = \sigma(\mathbf{Z}^{[1]})$, output pre-activation $\mathbf{Z}^{[2]} = \mathbf{W}^{[2]}\mathbf{A}^{[1]} + \mathbf{b}^{[2]}$, predictions $\hat{\mathbf{Y}} = \sigma(\mathbf{Z}^{[2]})$, and binary cross-entropy loss $\mathcal{L}$.

**Mathematical Derivation:**
1. Gradient with respect to output pre-activation:
   $$d\mathbf{Z}^{[2]} = \frac{\partial \mathcal{L}}{\partial \mathbf{Z}^{[2]}} = \frac{1}{m}(\hat{\mathbf{Y}} - \mathbf{Y})$$
2. Gradient with respect to layer 2 weights and bias:
   $$d\mathbf{W}^{[2]} = \frac{\partial \mathcal{L}}{\partial \mathbf{W}^{[2]}} = d\mathbf{Z}^{[2]} (\mathbf{A}^{[1]})^T, \quad d\mathbf{b}^{[2]} = \sum_{i=1}^m d\mathbf{Z}^{[2]}$$
3. Gradient propagated to hidden activation:
   $$d\mathbf{A}^{[1]} = \frac{\partial \mathcal{L}}{\partial \mathbf{A}^{[1]}} = (\mathbf{W}^{[2]})^T d\mathbf{Z}^{[2]}$$
4. Gradient with respect to hidden pre-activation:
   $$d\mathbf{Z}^{[1]} = d\mathbf{A}^{[1]} \odot \sigma'(\mathbf{Z}^{[1]})$$
5. Gradient with respect to layer 1 weights and bias:
   $$d\mathbf{W}^{[1]} = d\mathbf{Z}^{[1]} \mathbf{X}^T, \quad d\mathbf{b}^{[1]} = \sum_{i=1}^m d\mathbf{Z}^{[1]}$$

```python
import numpy as np

# Forward and analytical backprop verification for a single sample
x = np.array([[0.5], [-0.2]])  # 2x1
y = np.array([[1.0]])          # 1x1
W1 = np.array([[0.1, 0.2], [-0.3, 0.4]])  # 2x2
b1 = np.zeros((2, 1))
W2 = np.array([[0.5, -0.6]])  # 1x2
b2 = np.zeros((1, 1))

# Forward pass (Sigmoid)
sigmoid = lambda z: 1.0 / (1.0 + np.exp(-z))
z1 = np.dot(W1, x) + b1
a1 = sigmoid(z1)
z2 = np.dot(W2, a1) + b2
a2 = sigmoid(z2)

# Backward pass
dz2 = a2 - y
dW2 = np.dot(dz2, a1.T)
da1 = np.dot(W2.T, dz2)
dz1 = da1 * (a1 * (1.0 - a1))
dW1 = np.dot(dz1, x.T)

print("Analytical dW2:\n", dW2)
print("Analytical dW1:\n", dW1)
```

---

### Question 2: What is the vanishing gradient problem and how do ReLU and batch normalization solve it?

**Answer:**
The vanishing gradient problem occurs during backpropagation when error gradients decay exponentially as they propagate backward through deep network layers. By the time the gradient signal reaches the initial layers, its magnitude is near zero:
$$\lim_{L \to \infty} \left\| \frac{\partial \mathcal{L}}{\partial \mathbf{W}^{[1]}} \right\| \to 0$$
Consequently, the earliest layers fail to update their representations, rendering deep networks ineffective.

**Root Causes in Classical Networks:**
Saturating activation functions like Sigmoid ($\sigma$) and Tanh have derivatives bounded by $\le 0.25$ and $\le 1.0$, respectively:
$$\sigma'(z) = \sigma(z)(1 - \sigma(z)) \le 0.25$$
In an $L$-layer network, the chain rule computes a product of $L$ Jacobian matrices: $\prod_{l=1}^L \mathbf{W}^{[l]} \text{diag}(\sigma'(\mathbf{Z}^{[l]}))$. Multiplying repeated factors of $0.25$ results in exponential decay $\mathcal{O}(0.25^L)$.

**How ReLU Solves It:**
The Rectified Linear Unit, $\text{ReLU}(z) = \max(0, z)$, has a piecewise derivative:
$$\frac{d}{dz}\text{ReLU}(z) = 1 \quad \text{if } z > 0, \quad 0 \quad \text{if } z < 0$$
For any active neuron ($z > 0$), the local derivative is exactly $1.0$, allowing gradients to backpropagate across arbitrarily deep networks without attenuation.

**How Batch Normalization Solves It:**
Batch Normalization normalizes pre-activations to zero mean and unit variance: $\hat{z} = \frac{z - \mu}{\sqrt{\sigma^2 + \epsilon}}$. This prevents activations from drifting into the saturated outer regions of activation functions, ensuring inputs remain in high-gradient regimes.

```python
import numpy as np

# Demonstrate gradient attenuation across 10 layers
sigmoid_grad = 0.25
relu_grad = 1.0

depth = 10
grad_sigmoid = sigmoid_grad ** depth
grad_relu = relu_grad ** depth

print(f"Gradient after {depth} Sigmoid layers: {grad_sigmoid:.10f}")
print(f"Gradient after {depth} ReLU active layers: {grad_relu:.1f}")
```

---

### Question 3: What is the difference between batch normalization and layer normalization?

**Answer:**
Batch Normalization (BatchNorm) and Layer Normalization (LayerNorm) address internal covariate shift by standardizing activation distributions, but they normalize along completely different tensor axes.

Let an activation tensor have shape $(B, C, H, W)$ for vision or $(B, T, D)$ for sequences, where $B$ is batch size and $D$ is feature dimension.

1. **Batch Normalization:**
   - Normalizes across the **batch dimension** independently for each feature channel.
   - Computes mean and variance over $(B, H, W)$ for each channel $c \in \{1, \dots, C\}$.
   - **Inference Dependence:** Uses running exponential moving averages calculated during training.
   - **Limitations:** Breaks down when batch sizes are small ($B < 4$), varies across distributed workers, and fails on variable-length sequences.

2. **Layer Normalization:**
   - Normalizes across the **feature dimension** independently for each sample.
   - Computes mean and variance over $(C, H, W)$ or $D$ for each individual instance $i \in \{1, \dots, B\}$.
   - **Inference Invariance:** Operates identically during training and evaluation; no running statistics are tracked.
   - **Standard Application:** Universal in natural language processing and Transformer architectures (BERT, GPT, LLaMA).

```python
import torch
import torch.nn as nn

batch_size, seq_len, feature_dim = 4, 10, 16
x = torch.randn(batch_size, seq_len, feature_dim)

# LayerNorm normalizes across the feature dimension for each token independently
ln = nn.LayerNorm(feature_dim)
y_ln = ln(x)

print(f"LayerNorm Output Mean (first token): {y_ln[0, 0].mean().item():.6f}")
print(f"LayerNorm Output Var (first token): {y_ln[0, 0].var(unbiased=False).item():.6f}")
```

---

### Question 4: How does Adam optimizer work and what does AdamW fix?

**Answer:**
Adam (Adaptive Moment Estimation) combines first-order momentum (exponential moving average of gradients) and RMSProp (exponential moving average of squared gradients) with bias corrections.

**Standard Adam Formulation:**
$$\mathbf{m}_t = \beta_1 \mathbf{m}_{t-1} + (1 - \beta_1)\mathbf{g}_t, \quad \hat{\mathbf{m}}_t = \frac{\mathbf{m}_t}{1 - \beta_1^t}$$
$$\mathbf{v}_t = \beta_2 \mathbf{v}_{t-1} + (1 - \beta_2)\mathbf{g}_t^2, \quad \hat{\mathbf{v}}_t = \frac{\mathbf{v}_t}{1 - \beta_2^t}$$
$$\mathbf{w}_{t+1} = \mathbf{w}_t - \frac{\eta}{\sqrt{\hat{\mathbf{v}}_t} + \epsilon} \hat{\mathbf{m}}_t$$

**What AdamW Fixes:**
In deep learning frameworks, L2 regularization is commonly implemented by adding $\lambda \mathbf{w}$ to the gradient: $\mathbf{g}_t \leftarrow \nabla \mathcal{L} + \lambda \mathbf{w}_t$.
In Adam, this regularized gradient is fed into the second moment estimator $\mathbf{v}_t$:
$$\mathbf{v}_t = \beta_2 \mathbf{v}_{t-1} + (1 - \beta_2)(\nabla \mathcal{L} + \lambda \mathbf{w}_t)^2$$
When updating weights, the effective weight penalty is divided by $\sqrt{\hat{\mathbf{v}}_t}$:
$$\Delta \mathbf{w}_{\text{decay}} \propto \frac{\eta \lambda \mathbf{w}_t}{\sqrt{\hat{\mathbf{v}}_t} + \epsilon}$$
Parameters with large historical gradients receive disproportionately less regularization, while parameters with small gradients are over-regularized.

**AdamW (Decoupled Weight Decay):**
Loshchilov & Hutter (2019) resolved this by applying weight decay directly to the weights, separate from the adaptive gradient moment calculation:
$$\mathbf{w}_{t+1} = \mathbf{w}_t - \eta \lambda \mathbf{w}_t - \frac{\eta}{\sqrt{\hat{\mathbf{v}}_t} + \epsilon} \hat{\mathbf{m}}_t$$
This preserves true scale-invariant weight decay and consistently improves generalization.

```python
import torch
import torch.nn as nn
import torch.optim as optim

model = nn.Linear(10, 2)
# AdamW decouples weight decay parameter from gradient scaling
optimizer = optim.AdamW(model.parameters(), lr=1e-3, weight_decay=1e-2)

inputs = torch.randn(8, 10)
loss = model(inputs).sum()
loss.backward()
optimizer.step()
print("AdamW Step completed successfully.")
```

---

### Question 5: What is the universal approximation theorem and what does it NOT guarantee?

**Answer:**
The Universal Approximation Theorem (Hornik, Stinchcombe, & White, 1989; Cybenko, 1989) is a foundational theoretical result establishing the expressive capacity of feedforward neural networks.

**The Theorem States:**
> Let $\sigma(\cdot)$ be a non-constant, bounded, continuous activation function. For any continuous function $f \in C(K)$ defined on a compact subset $K \subset \mathbb{R}^n$ and any arbitrary error tolerance $\epsilon > 0$, there exists an integer $N$ and sets of real parameters $\{v_i, w_{ij}, b_i\}$ such that:
> $$F(x) = \sum_{i=1}^N v_i \sigma\left(\sum_{j=1}^n w_{ij} x_j + b_i\right)$$
> satisfies:
> $$\sup_{x \in K} |F(x) - f(x)| < \epsilon$$

**What the Theorem Does NOT Guarantee:**
1. **Learnability:** It proves the mathematical *existence* of approximating weights, but does not guarantee that gradient descent, backpropagation, or any optimization algorithm can actually find them.
2. **Efficiency / Tractability:** Approximating a target function may require an exponentially large number of hidden neurons ($N \approx \mathcal{O}(2^n)$), rendering the network impossible to store or train.
3. **Generalization:** The theorem pertains solely to in-sample approximation over compact set $K$. It provides no guarantees regarding out-of-distribution generalization.
4. **Architectural Optimality:** It does not state that a single hidden layer is the preferred architecture. Deep compositional networks achieve identical approximation accuracy with polynomial parameter complexity.

```python
import numpy as np

# A wide single-layer network approximating a non-linear sine wave
np.random.seed(42)
x = np.linspace(-np.pi, np.pi, 200).reshape(-1, 1)
y = np.sin(x)

# Random fixed projection into wide 50-neuron space (Extreme Learning Machine style)
W_hidden = np.random.randn(1, 50) * 2.0
b_hidden = np.random.randn(1, 50)
H = np.tanh(np.dot(x, W_hidden) + b_hidden)

# Solve output weights analytically via ridge linear regression
W_out = np.linalg.pinv(H).dot(y)
y_approx = H.dot(W_out)
mae = np.mean(np.abs(y - y_approx))
print(f"Universal Approximation MAE with 50 neurons: {mae:.4f}")
```

---

### Question 6: Why is weight initialization important and what is the difference between Xavier and He initialization?

**Answer:**
Improper weight initialization causes activations and gradient signals to either vanish or explode during the first forward and backward passes, preventing gradient descent from initiating stable updates.

If weights are drawn from $\mathcal{N}(0, \sigma^2)$, the variance of pre-activation $z_i = \sum_{j=1}^{n_{\text{in}}} w_{ij} a_j$ is:
$$\text{Var}(z_i) = n_{\text{in}} \text{Var}(w) \text{Var}(a)$$
To maintain constant variance across layers ($\text{Var}(z) = \text{Var}(a)$), we require $n_{\text{in}} \text{Var}(w) = 1$.

**1. Xavier / Glorot Initialization (2010):**
Designed for symmetric, zero-centered activation functions with linear behavior around zero (Tanh, Sigmoid).
To reconcile forward activation variance ($\text{Var}(w) = 1/n_{\text{in}}$) and backward gradient variance ($\text{Var}(w) = 1/n_{\text{out}}$), Xavier uses the harmonic mean:
$$\text{Var}(W) = \frac{2}{n_{\text{in}} + n_{\text{out}}}$$
- **Xavier Uniform:** $W \sim U\left(-\sqrt{\frac{6}{n_{\text{in}} + n_{\text{out}}}}, \sqrt{\frac{6}{n_{\text{in}} + n_{\text{out}}}}\right)$
- **Xavier Normal:** $W \sim \mathcal{N}\left(0, \frac{2}{n_{\text{in}} + n_{\text{out}}}\right)$

**2. He / Kaiming Initialization (2015):**
Designed specifically for Rectified Linear Units (ReLU).
ReLU sets all negative inputs to zero, halving the variance of activations:
$$\text{Var}(\text{ReLU}(z)) = \frac{1}{2}\text{Var}(z)$$
To offset this 50% variance reduction, He initialization doubles the variance:
$$\text{Var}(W) = \frac{2}{n_{\text{in}}}$$
- **He Normal:** $W \sim \mathcal{N}\left(0, \sqrt{\frac{2}{n_{\text{in}}}}\right)$

```python
import torch
import torch.nn as nn

linear_tanh = nn.Linear(512, 512)
nn.init.xavier_normal_(linear_tanh.weight)
print(f"Xavier weight std: {linear_tanh.weight.std().item():.5f} (Target: {np.sqrt(2.0/(512+512)):.5f})")

linear_relu = nn.Linear(512, 512)
nn.init.kaiming_normal_(linear_relu.weight, nonlinearity='relu')
print(f"Kaiming weight std: {linear_relu.weight.std().item():.5f} (Target: {np.sqrt(2.0/512):.5f})")
```

---

### Question 7: How does dropout work during training vs inference?

**Answer:**
Dropout (Srivastava et al., 2014) is a regularization technique that prevents co-adaptation of hidden features by randomly deactivating a subset of neurons during training.

**During Training:**
Each neuron's activation $a_j$ is multiplied by an independent Bernoulli random variable $m_j \sim \text{Bernoulli}(1 - p)$, where $p$ is the dropout probability.
Under **Inverted Dropout** (the standard in modern frameworks):
$$\mathbf{a}_{\text{train}} = \frac{1}{1 - p} (\mathbf{a} \odot \mathbf{m})$$
The division by $1 - p$ scales active neurons up during the forward pass. This preserves the expected value across states:
$$\mathbb{E}[\mathbf{a}_{\text{train}}] = \frac{1}{1 - p} (1 - p)\mathbf{a} = \mathbf{a}$$

**During Inference:**
No neurons are dropped ($\mathbf{m} = \mathbf{1}$).
Because the forward pass was scaled during training, the evaluation phase performs an unmodified linear pass:
$$\mathbf{a}_{\text{test}} = \mathbf{a}$$
In PyTorch, switching between these modes is governed by `model.train()` and `model.eval()`.

```python
import torch
import torch.nn as nn

dropout = nn.Dropout(p=0.5)
x = torch.ones(1, 6)

# Training Mode: ~50% zeros, remaining scaled by 1/(1-0.5) = 2.0
dropout.train()
print("Training output:\n", dropout(x))

# Evaluation Mode: Identity pass
dropout.eval()
print("Inference output:\n", dropout(x))
```

---

### Question 8: What is the difference between cross-entropy loss and MSE for classification?

**Answer:**
Mean Squared Error (MSE) measures the geometric Euclidean distance between predictions and targets, whereas Cross-Entropy (CE) is derived from Maximum Likelihood Estimation (MLE) under a Bernoulli or Multinomial distribution.

**Key Differences for Classification:**

1. **Gradient Magnitude and Plateaus:**
   When using MSE with a Sigmoid output $\hat{y} = \sigma(z)$:
   $$\frac{\partial \mathcal{L}_{\text{MSE}}}{\partial z} = (\hat{y} - y)\sigma'(z) = (\hat{y} - y)\hat{y}(1 - \hat{y})$$
   If the model makes an extreme, confident error ($y = 1$, but $\hat{y} \approx 0.001$), the derivative term $\hat{y}(1 - \hat{y})$ approaches zero. The gradient vanishes, leaving the model stuck.
   
   With Binary Cross-Entropy:
   $$\frac{\partial \mathcal{L}_{\text{BCE}}}{\partial z} = \hat{y} - y$$
   The gradient scales linearly with the residual error. An extreme mistake produces a large gradient of $\approx -1.0$, rapidly steering parameters away from wrong predictions.

2. **Convexity of Loss Surface:**
   Cross-entropy paired with softmax/sigmoid produces a strictly convex loss landscape with respect to pre-activation logits $z$. MSE paired with sigmoid is non-convex with numerous local plateaus.

```python
import numpy as np

# Prediction is confidently wrong: y = 1, y_hat = 0.01 (z = -4.595)
y = 1.0
y_hat = 0.01

grad_mse = (y_hat - y) * (y_hat * (1.0 - y_hat))
grad_bce = y_hat - y

print(f"MSE Gradient when confidently wrong: {grad_mse:.6f} (Vanished!)")
print(f"BCE Gradient when confidently wrong: {grad_bce:.6f} (Strong error signal)")
```

---

### Question 9: What is learning rate warmup and why is it used for Transformers?

**Answer:**
Learning rate warmup is an optimization schedule where the learning rate starts at a value near zero and increases linearly over a fixed number of warmup steps $T_{\text{warmup}}$ until reaching the peak target learning rate $\eta_{\max}$:
$$\eta_t = \eta_{\max} \cdot \frac{t}{T_{\text{warmup}}} \quad \text{for } t \le T_{\text{warmup}}$$
After warmup, the learning rate follows a decay schedule (e.g., Cosine Annealing or Linear Decay).

**Why Warmup is Essential for Transformers:**
1. **Unstable Initial Statistics:**
   In Transformers, self-attention layers and LayerNorm statistics undergo high variance during the opening optimization iterations. Early weight gradients $\nabla \mathcal{L}$ are noisy and large.
2. **Adam Second Moment Distortion:**
   In Adam, the variance accumulator $\mathbf{v}_t = \beta_2 \mathbf{v}_{t-1} + (1 - \beta_2)\mathbf{g}_t^2$ is initialized to zero. During the earliest steps, $\mathbf{v}_t$ estimates are noisy and sensitive to outliers. Taking large steps can destabilize optimization.
3. **Exploding Activations in Attention:**
   Without warmup, large initial weight updates can knock query-key projections out of well-conditioned spaces, causing softmax attention distributions to collapse into one-hot spikes.

```python
import torch
import torch.optim as optim
from torch.optim.lr_scheduler import LambdaLR

model = torch.nn.Linear(10, 2)
optimizer = optim.AdamW(model.parameters(), lr=1e-3)
warmup_steps = 100

# Linear warmup lambda
warmup_lambda = lambda step: min(1.0, (step + 1) / warmup_steps)
scheduler = LambdaLR(optimizer, lr_lambda=warmup_lambda)

for step in [0, 25, 50, 99, 100]:
    optimizer.step()
    current_lr = scheduler.get_last_lr()[0]
    scheduler.step()
    print(f"Step {step:03d} Learning Rate: {current_lr:.6f}")
```

---

### Question 10: What is the dying ReLU problem and how do Leaky ReLU and ELU address it?

**Answer:**
The dying ReLU problem occurs when a neuron's weights are updated such that its pre-activation $z = \mathbf{w}^T \mathbf{x} + b$ is negative for every sample in the training dataset.

Because $\text{ReLU}(z) = 0$ and $\text{ReLU}'(z) = 0$ for all $z \le 0$:
$$\frac{\partial \mathcal{L}}{\partial \mathbf{w}} = \frac{\partial \mathcal{L}}{\partial a} \cdot \text{ReLU}'(z) \cdot \mathbf{x} = \frac{\partial \mathcal{L}}{\partial a} \cdot 0 \cdot \mathbf{x} = \mathbf{0}$$
The neuron emits zero activation for all inputs, produces zero gradient during backpropagation, and can never update its weights again. If a substantial fraction of neurons die (often due to an excessively large learning rate), model capacity collapses.

**How Alternatives Fix It:**
1. **Leaky ReLU:** Assigns a small constant slope $\alpha \approx 0.01$ when $z < 0$:
   $$\text{LeakyReLU}(z) = \max(\alpha z, z), \quad \frac{d}{dz} = 1 \text{ if } z > 0 \text{ else } \alpha$$
   Gradient flow remains non-zero for negative values, allowing dead neurons to recover.
2. **ELU (Exponential Linear Unit):** Uses an exponential curve for negative values that saturates smoothly:
   $$\text{ELU}(z) = \begin{cases} z & z > 0 \\ \alpha(e^z - 1) & z \le 0 \end{cases}$$
   ELU brings mean activations closer to zero, accelerating convergence while maintaining gradient flow.

```python
import torch
import torch.nn as nn

z_negative = torch.tensor([-2.0, -1.0, -0.5])

relu = nn.ReLU()
leaky_relu = nn.LeakyReLU(negative_slope=0.01)
elu = nn.ELU(alpha=1.0)

print("ReLU on negative inputs:", relu(z_negative))
print("Leaky ReLU on negative inputs:", leaky_relu(z_negative))
print("ELU on negative inputs:", elu(z_negative))
```

---

### Question 11: What is gradient clipping and when is it necessary?

**Answer:**
Gradient clipping is a numerical optimization technique that enforces an upper bound on parameter gradients during backpropagation, preventing exploding gradients from corrupting model weights with `NaN` or `Inf` values.

**Clipping Algorithms:**
1. **Clip by Global Norm (Standard in PyTorch):** Computes the total L2 norm of all parameter gradients concatenated:
   $$\|\mathbf{g}\|_2 = \sqrt{\sum_{i} \|\mathbf{g}_i\|_2^2}$$
   If $\|\mathbf{g}\|_2 > C$, rescale all gradients proportionally:
   $$\mathbf{g} \leftarrow \frac{C}{\max(C, \|\mathbf{g}\|_2)} \mathbf{g}$$
   *Advantage:* Preserves the relative directional vector of parameter updates while bounding step magnitude.
2. **Clip by Value:** Truncates individual gradient components to a fixed range $[-c, c]$:
   $$\mathbf{g}_i \leftarrow \min(c, \max(-c, \mathbf{g}_i))$$
   *Drawback:* Alters the gradient vector direction.

**When it is Necessary:**
- **Recurrent Neural Networks (RNNs/LSTMs):** Backpropagation Through Time (BPTT) unrolls networks over hundreds of steps, leading to exponential gradient amplification $\mathcal{O}(\lambda_{\max}^T)$.
- **Transformers and Language Models:** Deep attention layers can experience gradient spikes when encountering anomalous tokens or abrupt loss changes.

```python
import torch
import torch.nn as nn

model = nn.Linear(5, 1)
inputs = torch.randn(2, 5)
targets = torch.randn(2, 1)

loss = nn.MSELoss()(model(inputs), targets)
loss.backward()

# Clip total gradient norm to 1.0 before optimizer step
total_norm = nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
print(f"Original Gradient Total Norm: {total_norm.item():.4f}")
```

---

### Question 12: How does batch size affect training dynamics?

**Answer:**
The mini-batch size $B$ directly balances gradient estimate variance, generalization capability, and hardware utilization.

**Dynamics Across Batch Sizes:**

1. **Small Batch Sizes ($B \in [16, 64]$):**
   - **High Stochasticity:** Gradient updates $\mathbf{g}_{\mathcal{B}}$ exhibit high variance relative to the true population gradient $\nabla \mathcal{L}$. This stochastic noise helps gradient descent escape sharp local minima and saddle points, often leading to flatter, better-generalizing minima (Keskar et al., 2017).
   - **Hardware Under-utilization:** Small batches may not fully saturate tensor cores on modern GPUs.

2. **Large Batch Sizes ($B \ge 1024$):**
   - **Low Variance:** Gradients approximate the true batch gradient accurately, enabling smooth descent steps.
   - **Generalization Gap:** Without compensatory adjustments, large batches tend to converge to sharp minima with inferior test set generalization.
   - **Linear Scaling Rule (Goyal et al., 2017):** When multiplying batch size by $k$, scale the learning rate by $k$ ($\eta \leftarrow k \eta$) and incorporate learning rate warmup to maintain consistent update magnitudes per epoch.

```python
import numpy as np

# Variance of batch gradient estimate scales as sigma^2 / B
sample_variance = 4.0
batch_sizes = [16, 64, 256, 1024]

for b in batch_sizes:
    gradient_estimator_variance = sample_variance / b
    print(f"Batch Size {b:4d} | Gradient Estimator Variance: {gradient_estimator_variance:.5f}")
```

---

### Question 13: What is the difference between model.train() and model.eval() in PyTorch?

**Answer:**
In PyTorch, `model.train()` and `model.eval()` toggle the operational state of layers whose behavior differs between training and inference phases. They do **not** freeze gradients or stop autograd tracking (that requires `torch.no_grad()`).

**Layers Affected:**

1. **`nn.Dropout`:**
   - `model.train()`: Randomly drops activations with probability $p$ and scales remaining active neurons by $\frac{1}{1 - p}$.
   - `model.eval()`: Disables dropping entirely; activations pass through as the identity function.

2. **`nn.BatchNorm1d / 2d / 3d`:**
   - `model.train()`: Calculates mean and variance from the current mini-batch and updates internal running accumulators via exponential moving average:
     $$\mu_{\text{running}} \leftarrow (1 - \alpha)\mu_{\text{running}} + \alpha \mu_{\mathcal{B}}$$
   - `model.eval()`: Freezes running accumulators and normalizes features using the stored $\mu_{\text{running}}$ and $\sigma_{\text{running}}^2$, ensuring deterministic predictions for individual samples.

```python
import torch
import torch.nn as nn

bn = nn.BatchNorm1d(num_features=2, momentum=0.1)
x = torch.tensor([[1.0, 2.0], [3.0, 4.0]])

# In training mode, running stats update with the batch
bn.train()
_ = bn(x)
print("Updated Running Mean (Train):", bn.running_mean)

# In eval mode, running stats remain frozen
bn.eval()
_ = bn(torch.tensor([[10.0, 20.0], [30.0, 40.0]]))
print("Unchanged Running Mean (Eval):", bn.running_mean)
```

---

### Question 14: What is momentum in SGD and how does it help with oscillations?

**Answer:**
Standard SGD updates parameters along the negative gradient direction: $\mathbf{w}_{t+1} = \mathbf{w}_t - \eta \nabla \mathcal{L}(\mathbf{w}_t)$.
In loss ravines where curvature is significantly steeper along one axis than another (ill-conditioned Hessian matrices), SGD oscillates perpendicularly across the ravine rather than descending smoothly along the valley floor.

**Momentum Mechanism:**
Momentum introduces a velocity vector $\mathbf{v}_t$ that computes an exponentially decaying moving average of past gradients:
$$\mathbf{v}_{t+1} = \beta \mathbf{v}_t + \nabla \mathcal{L}(\mathbf{w}_t)$$
$$\mathbf{w}_{t+1} = \mathbf{w}_t - \eta \mathbf{v}_{t+1}$$
where $\beta \in [0, 1)$ is the momentum coefficient (typically $0.9$).

**How it Reduces Oscillations:**
- Along oscillating dimensions, gradient signs alternate between positive and negative across consecutive steps ($+g, -g, +g$). Summing them in the velocity vector cancels out the perpendicular fluctuations.
- Along the ravine floor, gradient directions are consistent. The velocity vector accumulates along this shared direction, accelerating forward progress:
  $$\mathbf{v}_{\text{terminal}} = \frac{1}{1 - \beta} \nabla \mathcal{L} = 10 \cdot \nabla \mathcal{L} \quad (\text{for } \beta = 0.9)$$

```python
import numpy as np

# Simulate ravine gradients: alternating oscillating axis g_x, constant axis g_y
velocity = np.zeros(2)
beta = 0.9

# 4 steps in an oscillating landscape
oscillating_grads = [np.array([10.0, -1.0]), np.array([-9.5, -1.0]), np.array([10.2, -1.0]), np.array([-9.8, -1.0])]

for i, g in enumerate(oscillating_grads):
    velocity = beta * velocity + g
    print(f"Step {i+1} Velocity -> Oscillating Axis: {velocity[0]:6.2f} | Persistent Axis: {velocity[1]:6.2f}")
```

---

### Question 15: What is the GELU activation function and why do modern transformers use it over ReLU?

**Answer:**
GELU (Gaussian Error Linear Unit, Hendrycks & Gimpel, 2016) is a smooth, non-monotonic activation function that weights inputs by their probability under a Gaussian distribution:
$$\text{GELU}(x) = x \Phi(x) = x P(X \le x), \quad X \sim \mathcal{N}(0, 1)$$
where $\Phi(x)$ is the cumulative distribution function (CDF) of the standard normal distribution:
$$\Phi(x) = \frac{1}{2}\left[1 + \text{erf}\left(\frac{x}{\sqrt{2}}\right)\right]$$

**Why Modern Transformers Use GELU over ReLU:**
1. **Probabilistic Regularization / Stochastic Dropout Connection:**
   GELU can be viewed as a smooth, deterministic expectation of adaptive dropout, where an input $x$ is multiplied by $0$ or $1$ based on its magnitude. Inputs that are substantially negative are zeroed out with high probability, while positive inputs pass through with high probability.
2. **Smooth Non-Monotonic Curvature:**
   Unlike ReLU, which has a hard, non-differentiable threshold at $z = 0$ with derivative jumping from $0$ to $1$, GELU is infinitely differentiable ($C^\infty$). It produces non-zero curvature and negative values for slightly negative inputs (reaching a minimum of $\approx -0.17$ near $x \approx -0.75$). This smooth curvature facilitates gradient flow and avoids dead neuron regimes.

```python
import torch
import torch.nn as nn
import numpy as np

gelu = nn.GELU()
x = torch.tensor([-3.0, -1.0, -0.75, 0.0, 1.0, 3.0])
y = gelu(x)

for val_in, val_out in zip(x, y):
    print(f"GELU({val_in.item():5.2f}) = {val_out.item():6.3f}")
```
