# Neural Network Fundamentals

Deep learning is built on artificial neural networks: computational graphs of parameterized mathematical transformations optimized via gradient-based methods. This module covers the foundational mechanics of artificial neurons, multi-layer perceptron (MLP) architectures, forward and backward propagation derivations, activation and loss functions, optimization dynamics, normalization layers, regularization, and production-grade PyTorch implementations.

---

## Table of Contents
1. [From Biological to Artificial Neurons](#1-from-biological-to-artificial-neurons)
2. [Multi-Layer Perceptron (MLP) Architecture](#2-multi-layer-perceptron-mlp-architecture)
3. [The Forward Pass: Mathematical Mechanics](#3-the-forward-pass-mathematical-mechanics)
4. [Activation Functions Deep Dive](#4-activation-functions-deep-dive)
5. [Loss Functions and Optimization Objectives](#5-loss-functions-and-optimization-objectives)
6. [Backpropagation and Computational Graphs](#6-backpropagation-and-computational-graphs)
7. [Numerical Gradient Checking](#7-numerical-gradient-checking)
8. [First-Order Optimization Algorithms](#8-first-order-optimization-algorithms)
9. [Learning Rate Scheduling and Warmup](#9-learning-rate-scheduling-and-warmup)
10. [Batch Normalization and Layer Normalization](#10-batch-normalization-and-layer-normalization)
11. [Regularization via Inverted Dropout](#11-regularization-via-inverted-dropout)
12. [Weight Initialization Schemes](#12-weight-initialization-schemes)
13. [Vanishing and Exploding Gradients](#13-vanishing-and-exploding-gradients)
14. [Hyperparameter Optimization Methodology](#14-hyperparameter-optimization-methodology)
15. [Production PyTorch Implementation](#15-production-pytorch-implementation)
16. [Complete MLP from Scratch in Pure NumPy](#16-complete-mlp-from-scratch-in-pure-numpy)

---

## 1. From Biological to Artificial Neurons

Modern deep learning architectures trace their conceptual lineage to biological nervous systems, though their mathematical implementation departs significantly from wetware biology.

```
Biological Neuron                Artificial Neuron (Perceptron)
-----------------                -----------------------------
Dendrites (Input receptors)  ->  Input vector x = [x1, x2, ..., xd]
Synapses (Electrochemical)   ->  Synaptic weights w = [w1, w2, ..., wd]
Soma (Cell body accumulator) ->  Affine combination z = sum(wi * xi) + b
Axon Hillock (Action firing) ->  Non-linear activation function a = sigma(z)
Axon (Output transmission)   ->  Activation signal sent to downstream layers
```

### 1.1 The McCulloch-Pitts Neuron (1943)
The earliest mathematical model of a neuron was proposed by Warren McCulloch and Walter Pitts. It modeled binary inputs $x_i \in \{0, 1\}$ with binary weights. The unit fired ($y = 1$) if the weighted sum exceeded a threshold $\theta$:
$$y = \Theta\left(\sum_{i=1}^d w_i x_i - \theta\right)$$
where $\Theta(z)$ is the Heaviside step function. While capable of simulating basic Boolean gates (AND, OR, NOT), it possessed no learning mechanism; weights had to be manually configured.

### 1.2 Rosenblatt's Perceptron (1958)
Frank Rosenblatt introduced the Perceptron, introducing an iterative weight update rule driven by classification error:
$$w_i^{(t+1)} = w_i^{(t)} + \eta (y - \hat{y}) x_i$$
where $\eta \in (0, 1]$ is the learning rate, $y \in \{0, 1\}$ is the ground truth, and $\hat{y}$ is the predicted binary step.

### 1.3 The XOR Catastrophe and Multi-Layer Networks
In 1969, Marvin Minsky and Seymour Papert published *Perceptrons*, mathematically demonstrating that a single-layer perceptron can only separate linearly separable decision boundaries.

Consider the XOR (exclusive OR) Boolean truth table:
- $(0, 0) \to 0$
- $(0, 1) \to 1$
- $(1, 0) \to 1$
- $(1, 1) \to 0$

No single straight line in $\mathbb{R}^2$ can isolate the positive outputs from the negative outputs. The XOR problem requires projecting the input into an intermediate hidden representation that folds or twists the manifold, allowing a subsequent linear hyperplane to separate the classes. This necessity established the requirement for Multi-Layer Perceptrons (MLPs).

---

## 2. Multi-Layer Perceptron (MLP) Architecture

An MLP is a feedforward artificial neural network consisting of at least three layers of nodes: an input layer, one or more hidden layers, and an output layer.

```
[Input Layer x in R^3]     [Hidden Layer 1 a^(1) in R^4]    [Output Layer y_hat in R^2]
       ( x1 ) --------------> ( h1_1 ) -----------------------> ( y_hat_1 )
       ( x2 ) --------------> ( h1_2 ) -----------------------> ( y_hat_2 )
       ( x3 ) --------------> ( h1_3 )
                              ( h1_4 )
```

### 2.1 Width vs. Depth
- **Width:** The number of neurons within a specific layer.
- **Depth:** The number of parameterized hidden layers between input and output.

### 2.2 The Universal Approximation Theorem
Formulated by George Cybenko (1989) for sigmoid activations and generalized by Kurt Hornik (1991):
> *A feedforward neural network with a single hidden layer containing a finite number of neurons can approximate any continuous function $f: \mathbb{R}^n \to \mathbb{R}^m$ on compact subsets of $\mathbb{R}^n$ to arbitrary precision $\epsilon > 0$, provided the activation function is continuous, bounded, and non-constant.*

### 2.3 Why Depth Trumps Width
While a single hidden layer can theoretically represent any continuous function, doing so may require an exponentially large number of hidden neurons ($\mathcal{O}(2^n)$), making training and statistical generalization intractable.

Deep architectures factor complex target functions into compositional hierarchies:
$$f(x) = f_L(f_{L-1}(\dots f_1(x)\dots))$$
Each layer reuses features computed by antecedent layers. Lower layers learn primitive primitives (edges, textures), middle layers assemble parts (contours, motifs), and higher layers represent semantic objects. Depth achieves exponential expressive efficiency with polynomial parameter scaling.

---

## 3. The Forward Pass: Mathematical Mechanics

During the forward pass, data flows from input to output through successive affine matrix multiplications and non-linear activations.

### 3.1 Layer-wise Equations
For layer $l \in \{1, 2, \dots, L\}$:
$$\mathbf{Z}^{[l]} = \mathbf{W}^{[l]} \mathbf{A}^{[l-1]} + \mathbf{b}^{[l]}$$
$$\mathbf{A}^{[l]} = \sigma^{[l]}(\mathbf{Z}^{[l]})$$
where:
- $\mathbf{A}^{[0]} = \mathbf{X} \in \mathbb{R}^{d_{\text{in}} \times m}$ is the input data matrix of $m$ samples.
- $\mathbf{W}^{[l]} \in \mathbb{R}^{n_l \times n_{l-1}}$ is the weight matrix for layer $l$.
- $\mathbf{b}^{[l]} \in \mathbb{R}^{n_l \times 1}$ is the bias vector, broadcast across $m$ columns.
- $\mathbf{Z}^{[l]} \in \mathbb{R}^{n_l \times m}$ is the pre-activation tensor.
- $\sigma^{[l]}(\cdot)$ is an element-wise non-linear activation function.
- $\mathbf{A}^{[l]} \in \mathbb{R}^{n_l \times m}$ is the post-activation tensor.

### 3.2 Concrete Numerical Walkthrough
Consider a single sample $\mathbf{x} = \begin{bmatrix} 0.5 \\ -0.2 \end{bmatrix}$ passed through a 2-layer network with 2 hidden units and 1 scalar output.

**Layer 1 (Hidden, Tanh activation):**
$$\mathbf{W}^{[1]} = \begin{bmatrix} 0.4 & -0.6 \\ 0.8 & 0.2 \end{bmatrix}, \quad \mathbf{b}^{[1]} = \begin{bmatrix} 0.1 \\ -0.1 \end{bmatrix}$$
$$\mathbf{z}^{[1]} = \begin{bmatrix} (0.4)(0.5) + (-0.6)(-0.2) + 0.1 \\ (0.8)(0.5) + (0.2)(-0.2) - 0.1 \end{bmatrix} = \begin{bmatrix} 0.20 + 0.12 + 0.10 \\ 0.40 - 0.04 - 0.10 \end{bmatrix} = \begin{bmatrix} 0.42 \\ 0.26 \end{bmatrix}$$
$$\mathbf{a}^{[1]} = \tanh(\mathbf{z}^{[1]}) = \begin{bmatrix} \tanh(0.42) \\ \tanh(0.26) \end{bmatrix} \approx \begin{bmatrix} 0.3969 \\ 0.2543 \end{bmatrix}$$

**Layer 2 (Output, Sigmoid activation):**
$$\mathbf{W}^{[2]} = \begin{bmatrix} 1.2 & -0.5 \end{bmatrix}, \quad b^{[2]} = [0.05]$$
$$z^{[2]} = (1.2)(0.3969) + (-0.5)(0.2543) + 0.05 = 0.4763 - 0.1272 + 0.05 = 0.3991$$
$$\hat{y} = a^{[2]} = \sigma(0.3991) = \frac{1}{1 + e^{-0.3991}} \approx \frac{1}{1 + 0.6709} \approx 0.5985$$

---

## 4. Activation Functions Deep Dive

Without non-linear activations, composing multiple linear layers collapses into a single linear map:
$$\mathbf{W}_2(\mathbf{W}_1 \mathbf{x} + \mathbf{b}_1) + \mathbf{b}_2 = (\mathbf{W}_2 \mathbf{W}_1)\mathbf{x} + (\mathbf{W}_2 \mathbf{b}_1 + \mathbf{b}_2) = \mathbf{W}_{\text{eff}}\mathbf{x} + \mathbf{b}_{\text{eff}}$$
Non-linearities allow the network to warp input geometry into complex manifolds.

```
Activation Function Mathematical Profiles:
-----------------------------------------------------------------------------------------------------------------
Name         Formula                       Output Range     Derivative Formula                  Primary Pitfall
-----------------------------------------------------------------------------------------------------------------
Sigmoid      1 / (1 + e^(-z))              (0, 1)           sigma(z) * (1 - sigma(z))           Vanishing gradient
Tanh         (e^z - e^(-z))/(e^z + e^(-z)) (-1, 1)          1 - tanh^2(z)                       Vanishing gradient
ReLU         max(0, z)                     [0, inf)         1 if z > 0 else 0                   Dying ReLU
Leaky ReLU   max(alpha * z, z)             (-inf, inf)      1 if z > 0 else alpha               Heuristic alpha
ELU          z if z>0 else alpha*(e^z - 1) (-alpha, inf)    1 if z > 0 else ELU(z) + alpha      Expensive exp()
GELU         z * Phi(z)                    (-0.17, inf)     Complex (smooth non-monotonic)      Compute cost
Swish / SiLU z * sigma(beta * z)           (-0.28, inf)     sigma(z) + z*sigma(z)*(1-sigma(z))  Compute cost
Softmax      e^(z_i) / sum(e^(z_j))        (0, 1), sum=1    p_i * (delta_ij - p_j)              Output layer only
```

### 4.1 Sigmoid and Tanh: The Vanishing Gradient Culprits
- **Sigmoid:** $\sigma(z) = \frac{1}{1 + e^{-z}}$. Its maximum derivative occurs at $z = 0$, where $\sigma'(0) = 0.25$. When backpropagating through $L$ layers, multiplying factors of $\le 0.25$ causes the gradient to decay as $\mathcal{O}(0.25^L)$, vanishing near input layers.
- **Tanh:** Zero-centered, which accelerates gradient descent compared to sigmoid, but saturates when $|z| > 3$, driving $\tanh'(z) \to 0$.

### 4.2 ReLU and the Dying Neuron Problem
ReLU computes $f(z) = \max(0, z)$. Its derivative is $1$ for $z > 0$, bypassing vanishing gradients on positive inputs.
- **The Dying ReLU Failure:** If a large negative gradient update pushes neuron weights such that $z = \mathbf{w}^T \mathbf{x} + b < 0$ for all training samples, the gradient through that neuron becomes permanently zero:
  $$\frac{\partial \text{ReLU}}{\partial z} = 0 \quad \forall \mathbf{x}$$
  The neuron dies and ceases learning.

### 4.3 Modern Variants: Leaky ReLU, ELU, and GELU
- **Leaky ReLU:** Assigns a slight slope $\alpha \approx 0.01$ to the negative regime: $f(z) = \max(\alpha z, z)$, ensuring gradient flow is never zero.
- **GELU (Gaussian Error Linear Unit):** Used in Transformers (BERT, GPT, LLaMA). Scales input by the probability that a standard Gaussian variable is less than $x$:
  $$\text{GELU}(x) = x \Phi(x) = x P(X \le x), \quad X \sim \mathcal{N}(0, 1)$$
  Approximated numerically as:
  $$\text{GELU}(x) \approx 0.5x \left(1 + \tanh\left(\sqrt{\frac{2}{\pi}} \left(x + 0.044715 x^3\right)\right)\right)$$

### 4.4 Code: Activation Functions and Their Derivatives
```python
import numpy as np
import matplotlib.pyplot as plt

def sigmoid(z):
    return 1.0 / (1.0 + np.exp(-np.clip(z, -500, 500)))

def sigmoid_grad(z):
    s = sigmoid(z)
    return s * (1.0 - s)

def relu(z):
    return np.maximum(0.0, z)

def relu_grad(z):
    return (z > 0).astype(float)

def gelu(z):
    return 0.5 * z * (1.0 + np.tanh(np.sqrt(2.0 / np.pi) * (z + 0.044715 * np.power(z, 3))))

z = np.linspace(-4.0, 4.0, 500)
print(f"Max Sigmoid Gradient: {np.max(sigmoid_grad(z)):.4f}")
print(f"ReLU Gradient at z=-1: {relu_grad(np.array([-1.0]))[0]}")
print(f"GELU value at z=-0.5: {gelu(np.array([-0.5]))[0]:.4f}")
```

---

## 5. Loss Functions and Optimization Objectives

The loss function measures model error on predictions, defining the optimization landscape.

### 5.1 Mean Squared Error (Regression)
$$\mathcal{L}_{\text{MSE}}(y, \hat{y}) = \frac{1}{2n} \sum_{i=1}^n (y_i - \hat{y}_i)^2$$
Penalizes large errors quadratically, making it sensitive to outliers.

### 5.2 Binary Cross-Entropy (Binary Classification)
For target $y \in \{0, 1\}$ and predicted probability $\hat{y} \in (0, 1)$:
$$\mathcal{L}_{\text{BCE}}(y, \hat{y}) = -\frac{1}{n} \sum_{i=1}^n \left[ y_i \ln(\hat{y}_i) + (1 - y_i) \ln(1 - \hat{y}_i) \right]$$

### 5.3 Categorical Cross-Entropy (Multi-Class Classification)
For $C$ mutually exclusive classes with one-hot target vector $\mathbf{y}$:
$$\mathcal{L}_{\text{CCE}}(\mathbf{y}, \hat{\mathbf{y}}) = -\sum_{c=1}^C y_c \ln(\hat{y}_c)$$
Paired with a Softmax output layer: $\hat{y}_c = \frac{e^{z_c}}{\sum_{j=1}^C e^{z_j}}$.

### 5.4 Why Cross-Entropy Outperforms MSE for Classification
When using MSE with a Sigmoid activation, the gradient with respect to pre-activation logits $z$ is:
$$\frac{\partial \mathcal{L}_{\text{MSE}}}{\partial z} = (\hat{y} - y) \sigma'(z) = (\hat{y} - y) \hat{y} (1 - \hat{y})$$
If the model is confidently wrong ($\hat{y} \approx 0$ when $y = 1$), the term $\hat{y} (1 - \hat{y}) \to 0$. The gradient vanishes, and the model struggles to escape its mistake.

Under Binary Cross-Entropy, the sigmoid derivative cancels algebraically:
$$\frac{\partial \mathcal{L}_{\text{BCE}}}{\partial z} = \frac{\partial \mathcal{L}}{\partial \hat{y}} \cdot \frac{\partial \hat{y}}{\partial z} = \left( \frac{\hat{y} - y}{\hat{y}(1 - \hat{y})} \right) \cdot \hat{y}(1 - \hat{y}) = \hat{y} - y$$
The gradient is proportional to the prediction error $(\hat{y} - y)$. Even if confidently wrong, the error signal remains large, driving steep corrective updates.

### 5.5 Advanced Losses: Focal Loss and Contrastive Loss
- **Focal Loss (Lin et al., 2017):** Adds a modulating factor $(1 - p_t)^\gamma$ to cross-entropy to suppress easy examples and focus learning on hard negative samples:
  $$\text{FL}(p_t) = -\alpha_t (1 - p_t)^\gamma \log(p_t)$$
- **Contrastive Loss (Chopra et al., 2005):** Pulls paired embeddings of identical classes together while pushing dissimilar pairs apart beyond a margin $m$:
  $$\mathcal{L}_{\text{cont}}(d, y) = (1 - y) \frac{1}{2} d^2 + y \frac{1}{2} \max(0, m - d)^2$$

---

## 6. Backpropagation and Computational Graphs

Backpropagation is reverse-mode automatic differentiation applied to computational graphs. It leverages the multivariable chain rule to compute partial derivatives of scalar loss $\mathcal{L}$ with respect to all network weights and biases in $\mathcal{O}(N)$ operations, where $N$ is the number of parameters.

### 6.1 Derivation for a Two-Layer Network
Let the network equations be:
$$\mathbf{Z}^{[1]} = \mathbf{W}^{[1]} \mathbf{X} + \mathbf{b}^{[1]}$$
$$\mathbf{A}^{[1]} = \text{ReLU}(\mathbf{Z}^{[1]})$$
$$\mathbf{Z}^{[2]} = \mathbf{W}^{[2]} \mathbf{A}^{[1]} + \mathbf{b}^{[2]}$$
$$\hat{\mathbf{Y}} = \sigma(\mathbf{Z}^{[2]})$$
$$\mathcal{L} = -\frac{1}{m} \sum \left[ \mathbf{Y} \ln \hat{\mathbf{Y}} + (1 - \mathbf{Y}) \ln(1 - \hat{\mathbf{Y}}) \right]$$

**Step 1: Output Layer Gradient**
$$d\mathbf{Z}^{[2]} = \frac{\partial \mathcal{L}}{\partial \mathbf{Z}^{[2]}} = \frac{1}{m} (\hat{\mathbf{Y}} - \mathbf{Y}) \in \mathbb{R}^{n_2 \times m}$$

**Step 2: Layer 2 Parameter Gradients**
$$d\mathbf{W}^{[2]} = \frac{\partial \mathcal{L}}{\partial \mathbf{W}^{[2]}} = d\mathbf{Z}^{[2]} (\mathbf{A}^{[1]})^T \in \mathbb{R}^{n_2 \times n_1}$$
$$d\mathbf{b}^{[2]} = \frac{\partial \mathcal{L}}{\partial \mathbf{b}^{[2]}} = \sum_{i=1}^m d\mathbf{Z}^{[2]} \quad (\text{row-wise sum, keeping dims}) \in \mathbb{R}^{n_2 \times 1}$$

**Step 3: Hidden Layer Activation Gradient**
$$d\mathbf{A}^{[1]} = \frac{\partial \mathcal{L}}{\partial \mathbf{A}^{[1]}} = (\mathbf{W}^{[2]})^T d\mathbf{Z}^{[2]} \in \mathbb{R}^{n_1 \times m}$$

**Step 4: Hidden Layer Pre-activation Gradient**
$$d\mathbf{Z}^{[1]} = d\mathbf{A}^{[1]} \odot \sigma'(\mathbf{Z}^{[1]}) = d\mathbf{A}^{[1]} \odot \mathbb{I}(\mathbf{Z}^{[1]} > 0) \in \mathbb{R}^{n_1 \times m}$$
where $\odot$ denotes the element-wise Hadamard product.

**Step 5: Layer 1 Parameter Gradients**
$$d\mathbf{W}^{[1]} = d\mathbf{Z}^{[1]} \mathbf{X}^T \in \mathbb{R}^{n_1 \times d_{\text{in}}}$$
$$d\mathbf{b}^{[1]} = \sum_{i=1}^m d\mathbf{Z}^{[1]} \in \mathbb{R}^{n_1 \times 1}$$

### 6.2 Why Backpropagation is $\mathcal{O}(N)$ vs. Numerical Differentiation $\mathcal{O}(N^2)$
Forward numerical differentiation approximates each partial derivative individually by perturbing parameter $\theta_i$:
$$\frac{\partial \mathcal{L}}{\partial \theta_i} \approx \frac{\mathcal{L}(\theta + \epsilon \mathbf{e}_i) - \mathcal{L}(\theta - \epsilon \mathbf{e}_i)}{2\epsilon}$$
Evaluating this across $N$ parameters requires $2N$ forward passes through the network. For a network with $10^8$ weights, this is computationally prohibitive.

Reverse-mode automatic differentiation performs a single forward pass caching intermediate activations $\mathbf{A}^{[l]}$ and pre-activations $\mathbf{Z}^{[l]}$, followed by a single backward sweep propagating gradients from the output scalar back to the inputs. Every parameter gradient is computed in a single reverse sweep, achieving $\mathcal{O}(N)$ runtime complexity.

---

## 7. Numerical Gradient Checking

When authoring custom layers or training loops from scratch, numerical gradient checking verifies the analytical implementation of backpropagation by comparing analytical gradients to two-sided finite difference approximations.

### 7.1 Relative Error Formula
$$\text{Relative Error} = \frac{\|\nabla_{\text{analytical}} - \nabla_{\text{numerical}}\|_2}{\|\nabla_{\text{analytical}}\|_2 + \|\nabla_{\text{numerical}}\|_2}$$
- **Thresholds:**
  - $\text{Relative Error} \le 10^{-7}$: Excellent agreement.
  - $10^{-5} \le \text{Relative Error} \le 10^{-4}$: Acceptable for non-smooth activations (ReLU).
  - $\text{Relative Error} > 10^{-3}$: Indicates a bug in the analytical gradient derivation.

### 7.2 Code: Gradient Check Implementation
```python
import numpy as np

def numerical_gradient_check(f, x, analytical_grad, eps=1e-5):
    """
    Computes numerical gradient via two-sided difference and compares to analytical.
    """
    grad_num = np.zeros_like(x)
    it = np.nditer(x, flags=['multi_index'], op_flags=['readwrite'])
    
    while not it.finished:
        idx = it.multi_index
        orig_val = x[idx]
        
        x[idx] = orig_val + eps
        f_plus = f(x)
        
        x[idx] = orig_val - eps
        f_minus = f(x)
        
        x[idx] = orig_val  # restore
        
        grad_num[idx] = (f_plus - f_minus) / (2.0 * eps)
        it.iternext()
        
    diff = np.linalg.norm(analytical_grad - grad_num)
    denom = np.linalg.norm(analytical_grad) + np.linalg.norm(grad_num) + 1e-12
    rel_error = diff / denom
    return rel_error

# Verification on a scalar loss function: L(w) = sum(w^3)
w = np.random.randn(3, 3)
f = lambda weights: np.sum(weights ** 3)
analytical = 3 * (w ** 2)
err = numerical_gradient_check(f, w, analytical)
print(f"Gradient Check Relative Error: {err:.2e}")
assert err < 1e-7, "Gradient check failed!"
```

---

## 8. First-Order Optimization Algorithms

Gradient descent navigates non-convex parameter spaces to minimize objective functions.

### 8.1 SGD and Momentum
Standard Stochastic Gradient Descent (SGD):
$$\mathbf{w}_{t+1} = \mathbf{w}_t - \eta \mathbf{g}_t$$
In ravines where the surface curves more steeply along one dimension than another, SGD oscillates heavily, stalling forward progress.

**Classical Momentum:** Introduces a velocity vector $\mathbf{v}$ that acts as an exponential moving average of past gradients:
$$\mathbf{v}_{t+1} = \beta \mathbf{v}_t + (1 - \beta)\mathbf{g}_t$$
$$\mathbf{w}_{t+1} = \mathbf{w}_t - \eta \mathbf{v}_{t+1}$$
This dampens perpendicular oscillations while accelerating progress along persistent descent directions.

### 8.2 AdaGrad and RMSProp
- **AdaGrad:** Scales the learning rate inversely with the square root of the sum of historical squared gradients:
  $$\mathbf{G}_t = \mathbf{G}_{t-1} + \mathbf{g}_t^2, \quad \mathbf{w}_{t+1} = \mathbf{w}_t - \frac{\eta}{\sqrt{\mathbf{G}_t + \epsilon}} \odot \mathbf{g}_t$$
  *Flaw:* $\mathbf{G}_t$ accumulates monotonically, continuously shrinking the step size until updates stop before convergence.
- **RMSProp:** Fixes AdaGrad by replacing the indefinite sum with an exponentially decaying moving average of squared gradients:
  $$\mathbf{v}_t = \beta \mathbf{v}_{t-1} + (1 - \beta)\mathbf{g}_t^2, \quad \mathbf{w}_{t+1} = \mathbf{w}_t - \frac{\eta}{\sqrt{\mathbf{v}_t + \epsilon}} \odot \mathbf{g}_t$$

### 8.3 Adam and AdamW
**Adam (Adaptive Moment Estimation):** Combines momentum (first moment $\mathbf{m}_t$) and RMSProp (second raw moment $\mathbf{v}_t$):
$$\mathbf{m}_t = \beta_1 \mathbf{m}_{t-1} + (1 - \beta_1)\mathbf{g}_t$$
$$\mathbf{v}_t = \beta_2 \mathbf{v}_{t-1} + (1 - \beta_2)\mathbf{g}_t^2$$

Because $\mathbf{m}_0$ and $\mathbf{v}_0$ are initialized to zero, they are biased toward zero in initial iterations. Adam applies bias correction:
$$\hat{\mathbf{m}}_t = \frac{\mathbf{m}_t}{1 - \beta_1^t}, \quad \hat{\mathbf{v}}_t = \frac{\mathbf{v}_t}{1 - \beta_2^t}$$
$$\mathbf{w}_{t+1} = \mathbf{w}_t - \frac{\eta}{\sqrt{\hat{\mathbf{v}}_t} + \epsilon} \hat{\mathbf{m}}_t$$
Default parameters: $\beta_1 = 0.9, \beta_2 = 0.999, \epsilon = 10^{-8}$.

**AdamW (Decoupled Weight Decay):**
Loshchilov and Hutter (2019) demonstrated that in standard Adam with L2 regularization ($\mathcal{L}_{\text{reg}} = \mathcal{L} + \frac{1}{2}\lambda \|\mathbf{w}\|^2$), the weight penalty is folded directly into the gradient $\mathbf{g}_t \leftarrow \mathbf{g}_t + \lambda \mathbf{w}$. When divided by $\sqrt{\mathbf{v}_t}$, parameters with large historical gradients receive disproportionately less regularization.

AdamW restores true weight decay by decoupling the penalty from the gradient update step:
$$\mathbf{w}_{t+1} = \mathbf{w}_t - \eta \lambda \mathbf{w}_t - \frac{\eta}{\sqrt{\hat{\mathbf{v}}_t} + \epsilon} \hat{\mathbf{m}}_t$$

---

## 9. Learning Rate Scheduling and Warmup

The learning rate is the most critical hyperparameter in neural network training. Static learning rates are rarely optimal throughout training.

### 9.1 Schedulers
1. **Step Decay:** Decreases learning rate by factor $\gamma$ every $s$ epochs:
   $$\eta_t = \eta_0 \cdot \gamma^{\lfloor t / s \rfloor}$$
2. **Cosine Annealing (Loshchilov & Hutter):** Gradually lowers learning rate following a cosine curve:
   $$\eta_t = \eta_{\min} + \frac{1}{2}(\eta_{\max} - \eta_{\min})\left(1 + \cos\left(\frac{t}{T_{\max}}\pi\right)\right)$$
3. **Linear Warmup:** Critical for Transformers and large batch training. In initial steps, weights change rapidly and statistics are uncalibrated. Starting with a large learning rate can destabilize training. Warmup ramps $\eta$ linearly from $0$ to $\eta_{\max}$ over $T_{\text{warmup}}$ steps before beginning decay:
   $$\eta_t = \eta_{\max} \cdot \min\left(1.0, \frac{t}{T_{\text{warmup}}}\right)$$

### 9.2 Learning Rate Finder (Smith, 2017)
The learning rate finder identifies the optimal learning rate range by running a single training epoch where the learning rate increases exponentially from a small value ($\sim 10^{-7}$) to a large value ($\sim 10^1$) at each mini-batch:
$$\eta_k = \eta_{\min} \cdot \left(\frac{\eta_{\max}}{\eta_{\min}}\right)^{\frac{k}{K}}$$
Plotting loss against learning rate produces a characteristic curve. The optimal initial learning rate corresponds to the point of steepest negative loss gradient, typically one order of magnitude below the minimum loss before divergence.

```python
import torch
import torch.nn as nn

class SimpleLRFinder:
    def __init__(self, model, optimizer, criterion):
        self.model = model
        self.optimizer = optimizer
        self.criterion = criterion
        
    def find_lr(self, train_loader, start_lr=1e-7, end_lr=10.0, num_iter=100):
        lr_factor = (end_lr / start_lr) ** (1.0 / num_iter)
        lr = start_lr
        self.optimizer.param_groups[0]['lr'] = lr
        
        lrs = []
        losses = []
        best_loss = float('inf')
        
        for i, (inputs, targets) in enumerate(train_loader):
            if i >= num_iter:
                break
            self.optimizer.zero_grad()
            outputs = self.model(inputs)
            loss = self.criterion(outputs, targets)
            
            # Stop if loss explodes
            if torch.isnan(loss) or loss.item() > 4.0 * best_loss:
                break
            if loss.item() < best_loss:
                best_loss = loss.item()
                
            loss.backward()
            self.optimizer.step()
            
            lrs.append(lr)
            losses.append(loss.item())
            
            lr *= lr_factor
            self.optimizer.param_groups[0]['lr'] = lr
            
        return lrs, losses
```

---

## 10. Batch Normalization and Layer Normalization

Deep neural networks suffer from internal covariate shift: the distribution of layer inputs changes continuously as preceding layer parameters update during training.

### 10.1 Batch Normalization (Ioffe & Szegedy, 2015)
Batch Normalization normalizes the activation tensor along the batch dimension for each mini-batch $\mathcal{B} = \{x_1, \dots, x_m\}$:
1. Compute mini-batch mean: $\mu_{\mathcal{B}} = \frac{1}{m} \sum_{i=1}^m x_i$
2. Compute mini-batch variance: $\sigma_{\mathcal{B}}^2 = \frac{1}{m} \sum_{i=1}^m (x_i - \mu_{\mathcal{B}})^2$
3. Normalize: $\hat{x}_i = \frac{x_i - \mu_{\mathcal{B}}}{\sqrt{\sigma_{\mathcal{B}}^2 + \epsilon}}$
4. Affine transformation with learned scale $\gamma$ and shift $\beta$:
   $$y_i = \gamma \hat{x}_i + \beta$$

**Train vs. Inference Phase:**
During training, $\mu_{\mathcal{B}}$ and $\sigma_{\mathcal{B}}^2$ are calculated from the current mini-batch, while running exponential moving averages are tracked:
$$\mu_{\text{running}} \leftarrow (1 - \alpha)\mu_{\text{running}} + \alpha \mu_{\mathcal{B}}$$
$$\sigma_{\text{running}}^2 \leftarrow (1 - \alpha)\sigma_{\text{running}}^2 + \alpha \sigma_{\mathcal{B}}^2$$
During inference (`model.eval()`), normalization uses the fixed running statistics $\mu_{\text{running}}, \sigma_{\text{running}}^2$ instead of mini-batch statistics, ensuring deterministic individual predictions.

### 10.2 Layer Normalization (Ba, Kiros, & Hinton, 2016)
Batch Normalization depends heavily on mini-batch size and breaks down when $m < 4$ or when dealing with variable-length sequences in NLP.

Layer Normalization normalizes across all hidden features within a single sample, independent of other batch elements:
$$\mu_i = \frac{1}{H} \sum_{j=1}^H x_{ij}, \quad \sigma_i^2 = \frac{1}{H} \sum_{j=1}^H (x_{ij} - \mu_i)^2$$
$$\hat{x}_{ij} = \frac{x_{ij} - \mu_i}{\sqrt{\sigma_i^2 + \epsilon}}, \quad y_{ij} = \gamma_j \hat{x}_{ij} + \beta_j$$
Layer Normalization operates identically in both training and inference modes and is the standard normalization layer in Transformers.

---

## 11. Regularization via Inverted Dropout

Dropout (Srivastava et al., 2014) addresses over-parameterized neural network overfitting by temporarily zeroing out each neuron with probability $p$ during forward propagation.

### 11.1 Mathematical Mechanics of Inverted Dropout
Let $p$ be the drop probability and $q = 1 - p$ be the retention probability. An inverted dropout layer applies a scaled Bernoulli mask $\mathbf{m}$:
$$m_j \sim \text{Bernoulli}(1 - p)$$
$$\mathbf{a}_{\text{train}} = \frac{1}{1 - p} (\mathbf{a} \odot \mathbf{m})$$
Scaling by $\frac{1}{1 - p}$ during training ensures the expected value of activations matches the test-time expectation:
$$\mathbb{E}[\mathbf{a}_{\text{train}}] = \frac{1}{1 - p} \mathbb{E}[\mathbf{a} \odot \mathbf{m}] = \frac{1}{1 - p} (1 - p)\mathbf{a} = \mathbf{a}$$
During test time (`model.eval()`), the dropout layer becomes an identity operation:
$$\mathbf{a}_{\text{test}} = \mathbf{a}$$
This eliminates the need to rescale weights at inference time.

### 11.2 Why Dropout Works
1. **Prevents Co-adaptation:** A neuron cannot rely on specific other neurons being active to compensate for its errors. Each neuron must learn features that are robust across varied contexts.
2. **Implicit Ensemble:** In a network with $N$ neurons, dropout randomly samples from $2^N$ possible thinned subnetworks. Training with dropout approximates bagging an exponentially large ensemble of models sharing parameters.

---

## 12. Weight Initialization Schemes

The initialization of network weights determines whether activations and gradients maintain stable variance across layers or explode/collapse.

### 12.1 The Zero-Initialization Trap
Setting all weights to zero ($\mathbf{W} = \mathbf{0}$) causes all hidden neurons in a layer to compute the exact same affine output and receive the exact same gradient update:
$$\frac{\partial \mathcal{L}}{\partial w_{ij}^{[l]}} = \frac{\partial \mathcal{L}}{\partial w_{ik}^{[l]}}$$
The neurons remain symmetric throughout training, collapsing the representation capacity to that of a single neuron.

### 12.2 Xavier / Glorot Initialization (for Tanh / Sigmoid)
Glorot and Bengio (2010) proved that to preserve activation and gradient variance across layers:
$$\text{Var}(A^{[l]}) = \text{Var}(A^{[l-1]}), \quad \text{Var}(dZ^{[l]}) = \text{Var}(dZ^{[l+1]})$$
Weights must be drawn from a distribution with variance:
$$\text{Var}(W) = \frac{2}{n_{\text{in}} + n_{\text{out}}}$$
- **Glorot Uniform:** $W \sim U\left(-\sqrt{\frac{6}{n_{\text{in}} + n_{\text{out}}}}, \sqrt{\frac{6}{n_{\text{in}} + n_{\text{out}}}}\right)$
- **Glorot Normal:** $W \sim \mathcal{N}\left(0, \frac{2}{n_{\text{in}} + n_{\text{out}}}\right)$

### 12.3 He / Kaiming Initialization (for ReLU / Leaky ReLU)
ReLU zeros out approximately half of the incoming activation distribution (all negative pre-activations), halving the variance:
$$\text{Var}(\text{ReLU}(Z)) = \frac{1}{2}\text{Var}(Z)$$
Kaiming He et al. (2015) introduced a correction factor of 2 to maintain variance across layers:
$$\text{Var}(W) = \frac{2}{n_{\text{in}}}$$
- **He Normal:** $W \sim \mathcal{N}\left(0, \sqrt{\frac{2}{n_{\text{in}}}}\right)$

---

## 13. Vanishing and Exploding Gradients

### 13.1 Root Causes
During backpropagation through $L$ layers:
$$\frac{\partial \mathcal{L}}{\partial \mathbf{Z}^{[1]}} = \frac{\partial \mathcal{L}}{\partial \mathbf{Z}^{[L]}} \prod_{l=1}^{L-1} \left( \mathbf{W}^{[l+1]} \text{diag}(\sigma'(\mathbf{Z}^{[l]})) \right)$$
- **Vanishing Gradients:** If singular values of weight matrices $\mathbf{W}$ are $< 1$ and activation derivatives $\sigma'(z) \le 0.25$ (sigmoid), the product decays exponentially toward zero: $\lim_{L \to \infty} \nabla_{\mathbf{W}^{[1]}} \mathcal{L} = \mathbf{0}$. Early layer weights receive no updates.
- **Exploding Gradients:** If singular values are $> 1$, the product grows exponentially toward infinity: $\lim_{L \to \infty} \|\nabla_{\mathbf{W}^{[1]}} \mathcal{L}\| \to \infty$, causing weight divergence and `NaN` losses.

### 13.2 Systematic Remedies
1. **Activation Choices:** Use non-saturating activations (ReLU, GELU, Swish).
2. **Weight Initialization:** Use He or Xavier initialization to match layer variances.
3. **Normalization Layers:** Insert Batch Normalization or Layer Normalization between layers.
4. **Residual Connections (ResNets):** Add identity skip connections $\mathbf{x} + F(\mathbf{x})$, providing an uninterrupted gradient highway:
   $$\frac{\partial (\mathbf{x} + F(\mathbf{x}))}{\partial \mathbf{x}} = \mathbf{I} + \frac{\partial F(\mathbf{x})}{\partial \mathbf{x}}$$
   The identity term $\mathbf{I}$ ensures gradients propagate backward even if $\frac{\partial F}{\partial \mathbf{x}}$ vanishes.
5. **Gradient Clipping (Pascanu et al., 2013):** Bounds gradient norms to maximum threshold $C$:
   $$\mathbf{g} \leftarrow \frac{C}{\max(C, \|\mathbf{g}\|_2)} \mathbf{g}$$

---

## 14. Hyperparameter Optimization Methodology

Systematic hyperparameter search is essential to achieve peak neural network performance.

```
Hyperparameter Importance Hierarchy:
1. Learning Rate (Alpha)             -> Highest Impact (Tuned on log scale: 1e-4, 1e-3, 1e-2)
2. Batch Size & Optimizer Momentum   -> High Impact (Batch sizes: 32, 64, 128, 256; Beta1: 0.9)
3. Weight Decay & Regularization     -> Moderate Impact (1e-5, 1e-4, 1e-2)
4. Network Depth and Layer Width     -> Moderate Impact (Residual blocks, hidden dims)
5. Dropout Rate                      -> Low-to-Moderate (0.1 - 0.5)
```

### 14.1 Search Strategies
- **Grid Search:** Evaluates Cartesian products of pre-defined parameter sets. Inefficient in high dimensions because unimportant hyperparameters consume trial evaluations.
- **Random Search (Bergstra & Bengio, 2012):** Evaluates points sampled randomly from continuous probability distributions. Far more efficient than grid search because each trial tests unique values for the critical parameters.
- **Bayesian Optimization (Tree-structured Parzen Estimator / Gaussian Processes):** Constructs a probabilistic surrogate model of the objective function $P(\text{Metric} \mid \theta)$ and chooses subsequent hyperparameter sets by maximizing expected improvement (EI).

---

## 15. Production PyTorch Implementation

Below is a self-contained, production-grade PyTorch implementation of a Multi-Layer Perceptron trained on binary classification data. It includes Kaiming initialization, LayerNorm, Dropout, Learning Rate Scheduling, Gradient Clipping, Checkpointing, and evaluation metrics.

```python
import os
import torch
import torch.nn as nn
import torch.optim as optim
from torch.utils.data import DataLoader, TensorDataset
from sklearn.datasets import make_moons
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score, roc_auc_score

# 1. Reproducibility Configuration
def seed_everything(seed=42):
    torch.manual_seed(seed)
    torch.cuda.manual_seed_all(seed)
    torch.backends.cudnn.deterministic = True
    np.random.seed(seed)

seed_everything(42)
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
print(f"Executing training pipeline on compute device: {device}")

# 2. Data Preparation
X_raw, y_raw = make_moons(n_samples=2000, noise=0.25, random_state=42)
X_train_np, X_val_np, y_train_np, y_val_np = train_test_split(
    X_raw, y_raw, test_size=0.2, random_state=42, stratify=y_raw
)

train_dataset = TensorDataset(
    torch.tensor(X_train_np, dtype=torch.float32),
    torch.tensor(y_train_np, dtype=torch.float32).unsqueeze(1)
)
val_dataset = TensorDataset(
    torch.tensor(X_val_np, dtype=torch.float32),
    torch.tensor(y_val_np, dtype=torch.float32).unsqueeze(1)
)

train_loader = DataLoader(train_dataset, batch_size=32, shuffle=True)
val_loader = DataLoader(val_dataset, batch_size=64, shuffle=False)

# 3. Model Architecture with Production Components
class DeepClassifier(nn.Module):
    def __init__(self, input_dim=2, hidden_dim=64, dropout_rate=0.2):
        super().__init__()
        self.network = nn.Sequential(
            nn.Linear(input_dim, hidden_dim),
            nn.LayerNorm(hidden_dim),
            nn.GELU(),
            nn.Dropout(dropout_rate),
            
            nn.Linear(hidden_dim, hidden_dim),
            nn.LayerNorm(hidden_dim),
            nn.GELU(),
            nn.Dropout(dropout_rate),
            
            nn.Linear(hidden_dim, 1)
        )
        self._init_weights()
        
    def _init_weights(self):
        for m in self.modules():
            if isinstance(m, nn.Linear):
                nn.init.kaiming_normal_(m.weight, nonlinearity='relu')
                if m.bias is not None:
                    nn.init.constant_(m.bias, 0.0)
                    
    def forward(self, x):
        return self.network(x)

# 4. Model Setup
model = DeepClassifier(input_dim=2, hidden_dim=64, dropout_rate=0.2).to(device)
criterion = nn.BCEWithLogitsLoss()
optimizer = optim.AdamW(model.parameters(), lr=1e-3, weight_decay=1e-4)
scheduler = optim.lr_scheduler.CosineAnnealingLR(optimizer, T_max=30, eta_min=1e-5)

# 5. Training Loop with Gradient Clipping and Checkpointing
num_epochs = 30
best_val_auc = 0.0
checkpoint_path = "best_model.pth"

for epoch in range(1, num_epochs + 1):
    model.train()
    total_train_loss = 0.0
    
    for inputs, targets in train_loader:
        inputs, targets = inputs.to(device), targets.to(device)
        
        optimizer.zero_grad()
        logits = model(inputs)
        loss = criterion(logits, targets)
        loss.backward()
        
        # Gradient Clipping
        nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
        optimizer.step()
        total_train_loss += loss.item() * inputs.size(0)
        
    scheduler.step()
    avg_train_loss = total_train_loss / len(train_loader.dataset)
    
    # Validation Evaluation
    model.eval()
    val_preds = []
    val_targets = []
    total_val_loss = 0.0
    
    with torch.no_grad():
        for inputs, targets in val_loader:
            inputs, targets = inputs.to(device), targets.to(device)
            logits = model(inputs)
            loss = criterion(logits, targets)
            total_val_loss += loss.item() * inputs.size(0)
            
            probs = torch.sigmoid(logits)
            val_preds.extend(probs.cpu().numpy())
            val_targets.extend(targets.cpu().numpy())
            
    avg_val_loss = total_val_loss / len(val_loader.dataset)
    val_auc = roc_auc_score(val_targets, val_preds)
    val_acc = accuracy_score(val_targets, (np.array(val_preds) > 0.5).astype(int))
    
    if val_auc > best_val_auc:
        best_val_auc = val_auc
        torch.save(model.state_dict(), checkpoint_path)
        
    if epoch % 5 == 0 or epoch == 1:
        print(f"Epoch {epoch:02d}/{num_epochs:02d} | Train Loss: {avg_train_loss:.4f} | Val Loss: {avg_val_loss:.4f} | Val Acc: {val_acc:.4f} | Val AUC: {val_auc:.4f}")

# 6. Load Best Checkpoint
if os.path.exists(checkpoint_path):
    model.load_state_dict(torch.load(checkpoint_path))
    print(f"Optimal Model Restored. Peak Validation ROC-AUC: {best_val_auc:.4f}")
    os.remove(checkpoint_path)
```

---

## 16. Complete MLP from Scratch in Pure NumPy

The following implementation builds a fully functional multi-layer perceptron with vectorized forward propagation, analytical backpropagation, binary cross-entropy loss, and gradient descent optimization—without deep learning frameworks.

```python
import numpy as np
from sklearn.datasets import make_classification
from sklearn.metrics import accuracy_score

class PureNumPyMLP:
    def __init__(self, layer_dims, learning_rate=0.01):
        """
        layer_dims: List containing layer dimensions [input_dim, hidden1, hidden2, ..., output_dim]
        """
        self.layer_dims = layer_dims
        self.learning_rate = learning_rate
        self.parameters = {}
        self.L = len(layer_dims) - 1  # Number of parameterized layers
        self._initialize_parameters()
        
    def _initialize_parameters(self):
        """He / Kaiming normal initialization for hidden layers; Xavier for sigmoid output."""
        np.random.seed(42)
        for l in range(1, self.L + 1):
            n_in = self.layer_dims[l - 1]
            n_out = self.layer_dims[l]
            # He initialization for hidden ReLU; Xavier for output sigmoid
            scale = np.sqrt(2.0 / n_in) if l < self.L else np.sqrt(1.0 / n_in)
            self.parameters[f"W{l}"] = np.random.randn(n_out, n_in) * scale
            self.parameters[f"b{l}"] = np.zeros((n_out, 1))
            
    def _relu(self, z):
        return np.maximum(0.0, z)
        
    def _relu_deriv(self, z):
        return (z > 0).astype(float)
        
    def _sigmoid(self, z):
        return 1.0 / (1.0 + np.exp(-np.clip(z, -250, 250)))
        
    def forward(self, X):
        """
        Vectorized forward pass across batch matrix X of shape (d_in, m)
        Returns final activation and cache dictionary.
        """
        cache = {'A0': X}
        A = X
        
        # Hidden Layers: Linear + ReLU
        for l in range(1, self.L):
            W = self.parameters[f"W{l}"]
            b = self.parameters[f"b{l}"]
            Z = np.dot(W, A) + b
            A = self._relu(Z)
            cache[f"Z{l}"] = Z
            cache[f"A{l}"] = A
            
        # Final Output Layer: Linear + Sigmoid
        W_last = self.parameters[f"W{self.L}"]
        b_last = self.parameters[f"b{self.L}"]
        Z_last = np.dot(W_last, A) + b_last
        A_last = self._sigmoid(Z_last)
        cache[f"Z{self.L}"] = Z_last
        cache[f"A{self.L}"] = A_last
        
        return A_last, cache
        
    def compute_loss(self, y_hat, y):
        """Numerically stable Binary Cross-Entropy loss."""
        m = y.shape[1]
        eps = 1e-15
        y_hat = np.clip(y_hat, eps, 1.0 - eps)
        loss = - (1.0 / m) * np.sum(y * np.log(y_hat) + (1.0 - y) * np.log(1.0 - y_hat))
        return np.squeeze(loss)
        
    def backward(self, y, cache):
        """Vectorized reverse-mode automatic differentiation."""
        grads = {}
        m = y.shape[1]
        
        # Output layer gradient for BCE + Sigmoid: dZ = (1/m)*(A - Y)
        A_last = cache[f"A{self.L}"]
        dZ = (1.0 / m) * (A_last - y)
        
        grads[f"dW{self.L}"] = np.dot(dZ, cache[f"A{self.L - 1}"].T)
        grads[f"db{self.L}"] = np.sum(dZ, axis=1, keepdims=True)
        
        # Propagate backward through hidden layers
        for l in range(self.L - 1, 0, -1):
            dA = np.dot(self.parameters[f"W{l + 1}"].T, dZ)
            dZ = dA * self._relu_deriv(cache[f"Z{l}"])
            grads[f"dW{l}"] = np.dot(dZ, cache[f"A{l - 1}"].T)
            grads[f"db{l}"] = np.sum(dZ, axis=1, keepdims=True)
            
        return grads
        
    def update_parameters(self, grads):
        """Vanilla SGD parameter updates."""
        for l in range(1, self.L + 1):
            self.parameters[f"W{l}"] -= self.learning_rate * grads[f"dW{l}"]
            self.parameters[f"b{l}"] -= self.learning_rate * grads[f"db{l}"]
            
    def fit(self, X_train, y_train, epochs=200, verbose=True):
        """
        X_train shape: (m, d_in) -> Transposed internally to (d_in, m)
        y_train shape: (m,) or (m, 1) -> Reshaped internally to (1, m)
        """
        X_t = X_train.T
        y_t = y_train.reshape(1, -1)
        history = []
        
        for epoch in range(1, epochs + 1):
            y_hat, cache = self.forward(X_t)
            loss = self.compute_loss(y_hat, y_t)
            grads = self.backward(y_t, cache)
            self.update_parameters(grads)
            history.append(loss)
            
            if verbose and (epoch % 20 == 0 or epoch == 1):
                preds = (y_hat > 0.5).astype(int)
                acc = accuracy_score(y_t.ravel(), preds.ravel())
                print(f"NumPy MLP Epoch {epoch:03d}/{epochs:03d} | Loss: {loss:.4f} | Train Acc: {acc:.4f}")
                
        return history
        
    def predict(self, X):
        X_t = X.T
        probs, _ = self.forward(X_t)
        return (probs > 0.5).astype(int).ravel()

# --- Verify NumPy MLP Execution ---
X_synth, y_synth = make_classification(
    n_samples=1000, n_features=6, n_informative=4, n_classes=2, random_state=42
)
# Construct 3-layer architecture: 6 inputs -> 32 neurons -> 16 neurons -> 1 output
mlp_scratch = PureNumPyMLP(layer_dims=[6, 32, 16, 1], learning_rate=0.05)
training_history = mlp_scratch.fit(X_synth, y_synth, epochs=100, verbose=True)

test_predictions = mlp_scratch.predict(X_synth)
final_accuracy = accuracy_score(y_synth, test_predictions)
print(f"NumPy MLP Final In-Sample Accuracy: {final_accuracy * 100:.2f}%")
```
