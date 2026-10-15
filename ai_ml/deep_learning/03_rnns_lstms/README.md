# Recurrent Neural Networks (RNNs) and Long Short-Term Memory (LSTM)

## Table of Contents
1. The Sequence Modeling Problem
2. Vanilla Recurrent Neural Networks (RNNs)
3. Backpropagation Through Time (BPTT) and the Gradient Catastrophe
4. Long Short-Term Memory (LSTM) Networks
5. Gated Recurrent Units (GRUs)
6. Bidirectional Recurrent Neural Networks
7. Deep and Stacked Recurrent Architectures
8. Attention Mechanisms in Sequence-to-Sequence Models
9. Time Series Forecasting with Recurrent Architectures
10. Character-Level Language Modeling and Generation
11. Practical Engineering Considerations for Recurrent Networks
12. Comparative Architectural Analysis: RNNs vs. Transformers
13. Comprehensive Python and PyTorch Implementations
    - 13.1 Vanilla RNN from Scratch in NumPy: Vanishing Gradient Demonstration
    - 13.2 Production PyTorch LSTM for Text Sentiment Classification
    - 13.3 Bidirectional LSTM with Multi-Layer Stacking
    - 13.4 Sequence-to-Sequence Model with Bahdanau Additive Attention
    - 13.5 Multivariate Time Series Forecasting with PyTorch LSTM
    - 13.6 Character-Level Autoregressive Language Model with Temperature Sampling

---

## 1. The Sequence Modeling Problem

Standard feedforward neural networks (such as Multilayer Perceptrons and Convolutional Networks) operate under the foundational assumption that input samples are **independent and identically distributed (i.i.d.)**:

$$P(X_1, X_2, \dots, X_N) = \prod_{i=1}^{N} P(X_i)$$

While this assumption holds for tabular records or isolated photographic snapshots, it fails fundamentally for sequential data. In natural language, audio waveforms, financial time series, biological sequences (DNA, RNA, proteins), and robotic sensor trajectories, the value of a variable at time step $t$ is strictly conditioned upon its preceding historical context:

$$P(x_1, x_2, \dots, x_T) = \prod_{t=1}^{T} P(x_t \mid x_1, x_2, \dots, x_{t-1}) = \prod_{t=1}^{T} P(x_t \mid x_{<t})$$

### The Failure of Static Windows

A naive approach to sequence modeling uses fixed-size sliding windows feeding into a standard dense feedforward network:

$$y_t = f(x_t, x_{t-1}, x_{t-2}, \dots, x_{t-k}; \theta)$$

This formulation suffers from three fatal limitations:
1. **Fixed Temporal Horizon**: The network cannot model dependencies extending beyond the arbitrary window size $k$. In natural language, a subject introduced at token 2 may determine a verb agreement at token 50.
2. **Lack of Positional Invariance**: A phrase appearing at the beginning of an input window activates completely distinct weights than if the identical phrase appeared at the end of the window. Parameters are not shared across temporal displacements.
3. **Inability to Process Variable-Length Inputs**: Feedforward networks require rigid input vector dimensions, failing when sequences naturally vary in length from 3 tokens to 3,000 tokens.

Sequential modeling requires architectures that maintain an internal **state** (memory) that updates dynamically as elements arrive, allowing arbitrary sequence lengths and parameter sharing across time.

---

## 2. Vanilla Recurrent Neural Networks (RNNs)

A Recurrent Neural Network (RNN) introduces a directed recurrent cycle in its hidden layer. At each discrete time step $t$, the recurrent unit receives two inputs: the current external input vector $x_t \in \mathbb{R}^d$ and the previous hidden state vector $h_{t-1} \in \mathbb{R}^h$.

```
Folded Graph Representation:        Unrolled Computational Graph Across Time:

         y_t                                y_1            y_2            y_3            y_T
          ▲                                  ▲              ▲              ▲              ▲
        [W_y]                              [W_y]          [W_y]          [W_y]          [W_y]
          │                                  │              │              │              │
      ┌───┴───┐                         ┌────┴────┐    ┌────┴────┐    ┌────┴────┐    ┌────┴────┐
  ┌──►│  h_t  │──┐                      │   h_1   ├───►│   h_2   ├───►│   h_3   ├───►│   h_T   │
  └───│ [W_h] │◄─┘               h_0 ──►│  [W_h]  │    │  [W_h]  │    │  [W_h]  │    │  [W_h]  │
      └───┬───┘                         └────▲────┘    └────▲────┘    └────▲────┘    └────▲────┘
        [W_x]                              [W_x]          [W_x]          [W_x]          [W_x]
          │                                  │              │              │              │
         x_t                                x_1            x_2            x_3            x_T
```

### Mathematical Formulation

The hidden state update and output emission equations are defined as:

$$a_t = W_h h_{t-1} + W_x x_t + b_h$$
$$h_t = \tanh(a_t) = \tanh(W_h h_{t-1} + W_x x_t + b_h)$$
$$\hat{y}_t = \text{softmax}(W_y h_t + b_y) \quad \text{or} \quad \hat{y}_t = W_y h_t + b_y$$

where:
- $x_t \in \mathbb{R}^d$: Input feature vector at time step $t$.
- $h_t \in \mathbb{R}^h$: Hidden state vector at time step $t$, encoding summary of history $x_1, \dots, x_t$.
- $W_x \in \mathbb{R}^{h \times d}$: Input-to-hidden transition weight matrix.
- $W_h \in \mathbb{R}^{h \times h}$: Hidden-to-hidden recurrent transition weight matrix.
- $W_y \in \mathbb{R}^{c \times h}$: Hidden-to-output emission weight matrix.
- $b_h \in \mathbb{R}^h, b_y \in \mathbb{R}^c$: Bias vectors.
- $\tanh$: Non-linear activation mapping unbounded linear sums into $(-1, 1)$.

### Parameter Sharing Across Time

A critical property of the unrolled computational graph is that **the weight matrices $W_x, W_h, W_y$ and biases $b_h, b_y$ are identical at every time step $t$**. 

This parameter sharing allows the model to process sequences of arbitrary length $T$ using a fixed number of parameters:

$$\text{Total Parameters} = (h \times d) + (h \times h) + (c \times h) + h + c$$

which is completely independent of sequence length $T$.

### Sequence Modeling Topologies

Depending on input and target lengths, recurrent computations are configured into four canonical topological structures:

```
1. Many-to-One (Sequence Classification):
   x1 ──► [h1] ──► x2 ──► [h2] ──► x3 ──► [h3] ──► Output y
   Applications: Sentiment analysis, document classification, video action recognition.

2. One-to-Many (Sequence Generation):
   Input x ──► [h1] ──► y1
                 │
                [h2] ──► y2
                 │
                [h3] ──► y3
   Applications: Image captioning (image -> text sequence), music generation.

3. Many-to-Many Synchronous (Token-Level Labeling):
   x1 ──► [h1] ──► y1
            │
   x2 ──► [h2] ──► y2
            │
   x3 ──► [h3] ──► y3
   Applications: Part-of-speech (POS) tagging, named entity recognition (NER), frame-level video classification.

4. Many-to-Many Asynchronous / Seq2Seq (Encoder-Decoder):
   [Encoder]: x1 ──► [h1] ──► x2 ──► [h2] ──► Context Vector c = h2
                                                   │
   [Decoder]:                              c ──► [s1] ──► y1
                                                   │
                                                 [s2] ──► y2
   Applications: Neural Machine Translation, text summarization, speech-to-text.
```

---

## 3. Backpropagation Through Time (BPTT) and the Gradient Catastrophe

Training recurrent networks requires computing partial derivatives of the total sequence loss with respect to all shared parameters. This adaptation of backpropagation across the unrolled computational graph is called **Backpropagation Through Time (BPTT)**.

### Mathematical Derivation of BPTT

Consider a sequence of length $T$ with total scalar loss:

$$\mathcal{L} = \sum_{t=1}^{T} \mathcal{L}_t(y_t, \hat{y}_t)$$

To update the recurrent weight matrix $W_h$, we compute the total gradient:

$$\frac{\partial \mathcal{L}}{\partial W_h} = \sum_{t=1}^{T} \frac{\partial \mathcal{L}_t}{\partial W_h}$$

Focusing on the loss at a specific terminal time step $T$, the hidden state $h_T$ depends on $h_{T-1}$, which in turn depends on $h_{T-2}$, continuing recursively back to $h_0$. Applying the multivariate chain rule:

$$\frac{\partial \mathcal{L}_T}{\partial W_h} = \sum_{k=1}^{T} \frac{\partial \mathcal{L}_T}{\partial h_T} \cdot \frac{\partial h_T}{\partial h_k} \cdot \frac{\partial^+ h_k}{\partial W_h}$$

where $\frac{\partial^+ h_k}{\partial W_h}$ represents the direct derivative of $h_k$ with respect to $W_h$, treating $h_{k-1}$ as a constant. The critical term is the temporal Jacobian chain:

$$\frac{\partial h_T}{\partial h_k} = \prod_{j=k+1}^{T} \frac{\partial h_j}{\partial h_{j-1}}$$

### The Vanishing and Exploding Gradient Dilemma

Each individual temporal Jacobian $\frac{\partial h_j}{\partial h_{j-1}}$ is computed as:

$$\frac{\partial h_j}{\partial h_{j-1}} = \text{diag}(1 - \tanh^2(a_j)) \cdot W_h^T$$

Consequently, the gradient propagating from step $T$ back to step $k$ involves a continuous product of $T - k$ matrix multiplications:

$$\frac{\partial h_T}{\partial h_k} = \prod_{j=k+1}^{T} \left( \text{diag}(1 - \tanh^2(a_j)) \cdot W_h^T \right)$$

Let $\lambda_{\max}$ denote the largest eigenvalue (spectral radius) of the matrix $W_h$, and let $\gamma$ denote the upper bound of the activation derivative. For $\tanh$, $\gamma = 1$ (since $\frac{d}{dx}\tanh(x) \in (0, 1]$), but in practice activations saturate and $\gamma \ll 1$.

1. **Vanishing Gradient ($\lambda_{\max} < 1$ or $\gamma < 1$)**:
   As the temporal distance $T - k$ grows large, the product scales exponentially:

   $$\left\| \frac{\partial h_T}{\partial h_k} \right\| \le (\gamma \lambda_{\max})^{T - k} \xrightarrow{T - k \to \infty} 0$$

   The error gradient decays exponentially toward zero as it travels backward through time. Consequently, weights receive zero update signal from temporal dependencies occurring more than 5 to 10 steps in the past. The model cannot learn long-term temporal dependencies.

2. **Exploding Gradient ($\lambda_{\max} > 1$)**:
   If the spectral radius exceeds 1 and neurons operate in linear non-saturated regions:

   $$\left\| \frac{\partial h_T}{\partial h_k} \right\| \propto (\lambda_{\max})^{T - k} \xrightarrow{T - k \to \infty} \infty$$

   The gradient norm explodes exponentially, causing arithmetic overflow (NaNs), numerical oscillation, and catastrophic divergence of parameter weights.

### Truncated BPTT (TBPTT)

To alleviate computational complexity and bound memory consumption, practical training applies **Truncated Backpropagation Through Time**. Instead of backpropagating across entire sequences (which may span thousands of steps), TBPTT unrolls the computation for a fixed window of $k_1$ forward steps and limits backpropagation to $k_2$ steps. While TBPTT bounds memory, it fundamentally prevents the vanilla RNN from capturing dependencies exceeding $k_2$ steps.

---

## 4. Long Short-Term Memory (LSTM) Networks

Introduced by Sepp Hochreiter and Jürgen Schmidhuber (1997) and refined with forget gates by Gers et al. (2000), the **Long Short-Term Memory (LSTM)** network is designed to overcome the vanishing gradient problem through architectural gating.

```
Detailed LSTM Cell Topology:

                      Cell State Highway (C_{t-1} -> C_t)
         C_{t-1} ───────► ( x ) ───────────────────► ( + ) ───────────────────────► C_t
                           ▲                          ▲                              │
                           │ Forget Gate (f_t)        │ Input Gate (i_t)             │
                           │                          │ * Candidate (~C_t)           │
                         [ σ ]                 ┌────►( x )                           │
                           ▲                   │      ▲                              ▼
                           │                 [ σ ]  [tanh]                         [tanh]
                           │                   ▲      ▲                              │
                           │                   │      │                              ▼
         h_{t-1} ────┬─────┴───────────────────┴──────┴───────┬──────► [ σ ] ───► ( x ) ──► h_t
                     │                                        │         ▲        Output Gate (o_t)
         x_t ────────┴────────────────────────────────────────┴─────────┘
```

### The Dual-State Mechanism

Unlike vanilla RNNs which maintain only a single hidden state $h_t$, an LSTM decouples internal representation into two complementary states:
1. **Cell State ($C_t \in \mathbb{R}^h$)**: The internal long-term memory conveyor belt. Information travels down the cell state with minimal linear interaction, allowing gradients to propagate across hundreds of time steps without exponential decay.
2. **Hidden State ($h_t \in \mathbb{R}^h$)**: The external short-term working memory, representing the filtered output emitted at time step $t$ used for predictions and gating subsequent steps.

### Step-by-Step Gate Formulations

At time step $t$, the concatenated vector $[h_{t-1}, x_t] \in \mathbb{R}^{h + d}$ passes through four gating operations:

#### 1. The Forget Gate ($f_t$)
Determines what fraction of the historical cell state $C_{t-1}$ to retain versus discard. The sigmoid activation $\sigma$ outputs values between 0 ("completely forget") and 1 ("completely retain"):

$$f_t = \sigma(W_f \cdot [h_{t-1}, x_t] + b_f)$$

#### 2. The Input Gate ($i_t$)
Determines which dimensions of the candidate state are updated into the long-term cell state:

$$i_t = \sigma(W_i \cdot [h_{t-1}, x_t] + b_i)$$

#### 3. The Candidate Cell State ($\tilde{C}_t$)
Generates a new vector of candidate values that could potentially be added to the cell state, bounded between $-1$ and $+1$ via $\tanh$:

$$\tilde{C}_t = \tanh(W_c \cdot [h_{t-1}, x_t] + b_c)$$

#### 4. The Cell State Update ($C_t$)
The previous cell state $C_{t-1}$ is modulated by the forget gate $f_t$, and the new candidate information $\tilde{C}_t$ is scaled by the input gate $i_t$. These two terms are combined via **element-wise addition ($\odot$)**:

$$C_t = f_t \odot C_{t-1} + i_t \odot \tilde{C}_t$$

#### 5. The Output Gate ($o_t$)
Controls what information from the updated cell state is exposed to the hidden state $h_t$:

$$o_t = \sigma(W_o \cdot [h_{t-1}, x_t] + b_o)$$

#### 6. The Hidden State Emission ($h_t$)
The updated cell state $C_t$ is squashed through $\tanh$ to bound values to $(-1, 1)$, and element-wise multiplied by the output gate $o_t$:

$$h_t = o_t \odot \tanh(C_t)$$

### Why LSTMs Eliminate Vanishing Gradients

The mathematical root of the vanishing gradient in vanilla RNNs was the continuous product of Jacobians involving matrix multiplications by $W_h^T$. 

In an LSTM, examine the gradient of the cell state $C_t$ with respect to the previous cell state $C_{t-1}$:

$$\frac{\partial C_t}{\partial C_{t-1}} = f_t + \frac{\partial f_t}{\partial C_{t-1}} \odot C_{t-1} + \frac{\partial i_t}{\partial C_{t-1}} \odot \tilde{C}_t + i_t \odot \frac{\partial \tilde{C}_t}{\partial C_{t-1}}$$

In practice, the direct linear pathway $f_t$ dominates. Across $T - k$ steps:

$$\frac{\partial C_T}{\partial C_k} \approx \prod_{j=k+1}^{T} f_j$$

If the network learns to keep the forget gate open ($f_j \approx 1$), **the gradient flows backward through the cell state without multiplying by weight matrices or decaying exponentially**. The additive update $C_t = f_t C_{t-1} + i_t \tilde{C}_t$ acts as a gradient superhighway, analogous to residual skip connections in ResNets.

---

## 5. Gated Recurrent Units (GRUs)

Introduced by Kyunghyun Cho et al. (2014) in the context of neural machine translation, the **Gated Recurrent Unit (GRU)** simplifies the LSTM architecture while retaining its gradient-highway properties.

```
GRU Cell Topology:

                          ┌────────────────────── ( 1 - z_t ) ──┐
                          │                                      │
         h_{t-1} ───┬─────┴────────────► ( x ) ──────────► ( + ) ┴──► h_t
                    │                     ▲                 ▲
                    │                     │ Reset (r_t)     │ Candidate (~h_t)
                    │                   [ σ ]             [tanh]
                    │                     ▲                 ▲
                    │                     │                 │
                    ├───────► [ σ ] ──────┴─────────────────┼─────► ( x ) Update Gate (z_t)
                    │          ▲                            │
         x_t ───────┴──────────┴────────────────────────────┘
```

### Architectural Simplifications
1. **No Separate Cell State**: GRU merges the cell state and hidden state into a single unified state vector $h_t \in \mathbb{R}^h$.
2. **Two Gates Instead of Four**: GRU replaces the forget, input, and output gates with two gates: the **Reset Gate** ($r_t$) and the **Update Gate** ($z_t$).
3. **Coupled Retention and Update**: The update gate $z_t$ simultaneously controls forgetting the past and writing new candidate state via linear interpolation $(1 - z_t) \odot h_{t-1} + z_t \odot \tilde{h}_t$.

### Mathematical Formulation

$$r_t = \sigma(W_r \cdot [h_{t-1}, x_t] + b_r) \quad \text{(Reset Gate)}$$
$$z_t = \sigma(W_z \cdot [h_{t-1}, x_t] + b_z) \quad \text{(Update Gate)}$$
$$\tilde{h}_t = \tanh(W_h \cdot [r_t \odot h_{t-1}, x_t] + b_h) \quad \text{(Candidate State)}$$
$$h_t = (1 - z_t) \odot h_{t-1} + z_t \odot \tilde{h}_t \quad \text{(Hidden State)}$$

### LSTM vs. GRU Comparative Trade-offs

| Dimension | LSTM | GRU |
| :--- | :--- | :--- |
| **Internal States** | 2 ($C_t$ and $h_t$) | 1 ($h_t$) |
| **Number of Gates** | 4 ($f, i, \tilde{C}, o$) | 3 ($r, z, \tilde{h}$) |
| **Parameter Count** | $4 \times (d \cdot h + h^2 + h)$ | $3 \times (d \cdot h + h^2 + h)$ |
| **Relative Parameters** | $100\%$ (baseline) | $75\%$ (25% fewer parameters) |
| **Computational Speed** | Slower per epoch | Faster per epoch, lower GPU memory |
| **Long Sequence Capacity** | Superior on sequences > 500 tokens | Optimal on short-to-medium sequences |
| **Counting / Memorization** | Stronger due to isolated cell state | Weaker on complex state counting |

---

## 6. Bidirectional Recurrent Neural Networks

In many sequence tasks (e.g., sentiment analysis, named entity recognition, protein structure prediction), the entire sequence is available simultaneously offline. Standard causal RNNs only incorporate historical context from the left ($x_1 \dots x_{t-1}$), ignoring future context from the right ($x_{t+1} \dots x_T$).

```
Bidirectional Architecture:

Output y_t:         y_1                  y_2                  y_3                  y_T
                     ▲                    ▲                    ▲                    ▲
                     └─── [Concat / Linear Projection: [h_fwd ; h_bwd]] ────────────┘
                     │                    │                    │                    │
Forward RNN:       [h1_f] ─────────────►[h2_f] ─────────────►[h3_f] ─────────────►[hT_f]
                     ▲                    ▲                    ▲                    ▲
                     │                    │                    │                    │
Input Sequence:     x_1                  x_2                  x_3                  x_T
                     │                    │                    │                    │
                     ▼                    ▼                    ▼                    ▼
Backward RNN:      [h1_b] ◄─────────────[h2_b] ◄─────────────[h3_b] ◄─────────────[hT_b]
```

### Mathematical Formulation
A Bidirectional RNN maintains two independent hidden recurrent layers:
1. **Forward Recurrent Layer**: Processes the sequence in temporal order from $t=1$ to $t=T$:

   $$\vec{h}_t = \text{RNN}_{\text{fwd}}(x_t, \vec{h}_{t-1})$$

2. **Backward Recurrent Layer**: Processes the sequence in reverse temporal order from $t=T$ down to $t=1$:

   $$\overleftarrow{h}_t = \text{RNN}_{\text{bwd}}(x_t, \overleftarrow{h}_{t+1})$$

At each time step $t$, the forward and backward hidden representations are concatenated:

$$h_t = [\vec{h}_t \,;\, \overleftarrow{h}_t] \in \mathbb{R}^{2h}$$

This concatenated representation simultaneously encodes the entire preceding history and all upcoming future context. 

*Critical Constraint*: Bidirectional networks **cannot** be used for causal, autoregressive generation (such as real-time audio streaming or auto-regressive text completion) because future tokens $x_{t+1}$ are unavailable at generation time $t$.

---

## 7. Deep and Stacked Recurrent Architectures

Just as deep convolutional networks extract hierarchical spatial representations (edges $\to$ textures $\to$ object parts), stacked recurrent networks extract hierarchical temporal representations.

```
Stacked 3-Layer Recurrent Network:

Output:             y_1                  y_2                  y_3
                     ▲                    ▲                    ▲
Layer 3 (h^(3)):  [h1^(3)] ────────────►[h2^(3)] ────────────►[h3^(3)]
                     ▲                    ▲                    ▲
Layer 2 (h^(2)):  [h1^(2)] ────────────►[h2^(2)] ────────────►[h3^(2)]
                     ▲                    ▲                    ▲
Layer 1 (h^(1)):  [h1^(1)] ────────────►[h2^(1)] ────────────►[h3^(1)]
                     ▲                    ▲                    ▲
Input Sequence:     x_1                  x_2                  x_3
```

In a stacked RNN with $L$ layers:
- Layer 1 receives raw input features $x_t$:

  $$h_t^{(1)} = \text{RNN}^{(1)}(x_t, h_{t-1}^{(1)})$$

- Intermediate layer $l \in [2, L]$ receives the hidden state sequence emitted by layer $l-1$:

  $$h_t^{(l)} = \text{RNN}^{(l)}(h_t^{(l-1)}, h_{t-1}^{(l)})$$

Lower layers capture high-frequency, local temporal dynamics (e.g., phonemes in speech, character transitions in text), while higher layers capture low-frequency, abstract temporal structures (e.g., semantic intent, paragraph themes).

---

## 8. Attention Mechanisms in Sequence-to-Sequence Models

In standard sequence-to-sequence encoder-decoder networks (Sutskever et al., 2014), the encoder processes an input sequence $(x_1, \dots, x_{T_x})$ and compresses it into a single fixed-length vector:

$$c = h_{T_x}$$

The decoder then attempts to generate the target sequence $(y_1, \dots, y_{T_y})$ conditioned entirely on this single static context vector $c$.

### The Encoder-Decoder Information Bottleneck
This formulation imposes an unrealistic **information bottleneck**: an entire paragraph, sentence, or document containing hundreds of words must be compressed into a single vector of 512 or 1024 floating-point numbers. As sequence lengths exceed 20 to 30 words, translation and summarization performance degrades severely.

```
The Bottleneck Problem:
Input: [Word 1] [Word 2] ... [Word 50] ──► (Encoder) ──► [Single Static Vector c] ──► (Decoder) ──► Target
                                                            ▲
                                                            │ Severe Information Loss!
```

### Bahdanau Additive Attention (1994)
Bahdanau, Cho, and Bengio (2014) resolved the bottleneck by allowing the decoder to dynamically search ("attend to") relevant encoder positions at every decoding step.

```
Dynamic Attention Alignment:

Decoder State s_t ──────────────────┐
                                     ▼
Encoder States:  h_1     h_2     h_3     h_s
                  │       │       │       │
Alignment Score:  e_t1    e_t2    e_t3    e_ts   (e_ts = v^T tanh(W s_t + U h_s))
                  │       │       │       │
Softmax:          α_t1    α_t2    α_t3    α_ts   (Sum = 1.0)
                  │       │       │       │
                  └───────┴───┬───┴───────┘
                              ▼
Context Vector:              c_t = Σ α_ts * h_s
                              │
Decoder Next Token:          y_t = g(s_t, c_t)
```

**Step 1: Alignment Scores**:
Compute the compatibility score between the current decoder hidden state $s_t$ and every encoder hidden state $h_s$:

$$e_{t, s} = v_a^T \tanh(W_a s_t + U_a h_s)$$

where $v_a^T, W_a, U_a$ are learnable projection parameters.

**Step 2: Attention Distribution (Softmax)**:
Normalize alignment scores across all source time steps $s \in [1, T_x]$:

$$\alpha_{t, s} = \frac{\exp(e_{t, s})}{\sum_{k=1}^{T_x} \exp(e_{t, k})}$$

The scalar $\alpha_{t, s}$ defines how much attention the decoder assigns to encoder position $s$ when predicting token $t$.

**Step 3: Dynamic Context Vector**:
Synthesize the step-specific context vector $c_t$ as a weighted sum over all encoder states:

$$c_t = \sum_{s=1}^{T_x} \alpha_{t, s} h_s$$

**Step 4: Decoder Update**:
The decoder generates target token probabilities by combining its current state $s_t$ and the dynamic context vector $c_t$:

$$\hat{y}_t = \text{softmax}(W_o [s_t \,;\, c_t] + b_o)$$

### Luong Multiplicative Attention (2015)
Luong et al. introduced simplified multiplicative score functions:

$$\text{score}(s_t, h_s) = \begin{cases} s_t^T h_s & \text{Dot} \\ s_t^T W_a h_s & \text{General} \\ v_a^T \tanh(W_a [s_t \,;\, h_s]) & \text{Concat} \end{cases}$$

Dot-product attention computes significantly faster via matrix-matrix multiplication, directly anticipating the scaled dot-product attention of the Transformer.

---

## 9. Time Series Forecasting with Recurrent Architectures

Recurrent architectures excel at modeling physical processes, financial indicators, and sensor networks by mapping past temporal observations to future horizons.

### The Sliding Window Formulation
Given a time series $X = \{x_1, x_2, \dots, x_N\}$ where each observation $x_t \in \mathbb{R}^D$ is a multivariate vector:
- **Lookback Window ($L$)**: The number of preceding historical time steps fed to the LSTM: $[x_{t-L+1}, x_{t-L+2}, \dots, x_t]$.
- **Forecast Horizon ($H$)**: The number of future steps predicted by the model: $[x_{t+1}, x_{t+2}, \dots, x_{t+H}]$.

```
Time Series Sliding Window Construction:
Series: [ x1, x2, x3, x4, x5, x6, x7, x8, x9, x10 ]
Window 1: Lookback Input: [x1, x2, x3, x4, x5]  ---> Target: [x6, x7]
Window 2: Lookback Input: [x2, x3, x4, x5, x6]  ---> Target: [x7, x8]
Window 3: Lookback Input: [x3, x4, x5, x6, x7]  ---> Target: [x8, x9]
```

### Teacher Forcing and Scheduled Sampling
When training autoregressive sequence models to forecast multiple steps ahead:
- **Teacher Forcing**: The model receives the ground-truth target $y_{t-1}^*$ as its input at step $t$, regardless of what it predicted at $t-1$.
  - *Advantage*: Rapid convergence; prevents error accumulation during early training.
  - *Disadvantage (Exposure Bias)*: During inference, true ground-truth targets are unavailable; the model must consume its own predictions. Small errors compound exponentially over long rollout trajectories.
- **Scheduled Sampling (Bengio et al., 2015)**: During training, the model selects ground-truth inputs with probability $\epsilon$ and its own predicted output with probability $1 - \epsilon$, with $\epsilon$ decayed gradually from 1.0 down to 0.0 across training epochs.

### Stateful vs. Stateless LSTMs
- **Stateless LSTM (Standard PyTorch Default)**: The hidden and cell states $(h, C)$ are re-initialized to zeros at the start of every mini-batch. Samples within each batch are treated as temporally independent sequences.
- **Stateful LSTM**: The final hidden and cell states $(h_T, C_T)$ from batch $k$ are preserved and used as the initial states $(h_0, C_0)$ for batch $k+1$. This is essential for continuous streaming sensor telemetry where long-term trends persist across arbitrary chunked intervals.

### Walk-Forward Temporal Validation
Standard $k$-fold cross-validation randomly shuffles data, leaking future observations into past training splits (lookahead bias). Time series validation must strictly enforce **Walk-Forward Validation**:

```
Walk-Forward Temporal Split:
Fold 1: Train [=====] Test [==]
Fold 2: Train [=======] Test [==]
Fold 3: Train [=========] Test [==]
Fold 4: Train [===========] Test [==]
(Test windows strictly succeed training chronologically)
```

---

## 10. Character-Level Language Modeling and Generation

A character-level language model processes text as a sequence of discrete characters. Given a context sequence of characters $c_1, c_2, \dots, c_t$, the model predicts the probability distribution over the vocabulary for the immediate next character $c_{t+1}$.

### Decoding and Sampling Strategies

Given raw unnormalized model output logits $z \in \mathbb{R}^{|V|}$:

#### 1. Greedy Argmax Decoding
Always selects the single character with the highest logit:

$$\hat{c} = \arg\max_i z_i$$

*Limitation*: Causes generation to collapse into repetitive loops (e.g., "the the the the").

#### 2. Temperature-Scaled Softmax Sampling
Applies a temperature parameter $T > 0$ to scale logits prior to softmax normalization:

$$P(c_i) = \frac{\exp(z_i / T)}{\sum_{j} \exp(z_j / T)}$$

- **Low Temperature ($T \to 0$)**: Sharpens the distribution, approaching greedy argmax. Generates conservative, grammatically accurate, but repetitive text.
- **Standard Temperature ($T = 1.0$)**: Samples directly according to the model's learned distribution.
- **High Temperature ($T > 1.0$)**: Flattens the distribution toward uniform probability. Increases diversity, creativity, and vocabulary variety, but increases typographic errors and hallucinated tokens.

#### 3. Top-$k$ and Top-$p$ (Nucleus) Truncation
- **Top-$k$**: Truncates candidate sampling strictly to the $k$ most probable characters, redistributing probability mass over that subset.
- **Top-$p$ (Nucleus)**: Dynamically selects the smallest subset of characters whose cumulative probability mass exceeds threshold $p$ (e.g., $p = 0.9$).

---

## 11. Practical Engineering Considerations for Recurrent Networks

### Gradient Clipping
Because recurrent backpropagation accumulates gradients across time, large spectral components can trigger catastrophic gradient explosions. To maintain optimization stability, **gradient norm clipping** rescales the entire parameter gradient vector whenever its $L_2$ norm exceeds a threshold $c$:

$$\mathbf{g} \leftarrow \begin{cases} \mathbf{g} & \text{if } \|\mathbf{g}\|_2 \le c \\ c \cdot \frac{\mathbf{g}}{\|\mathbf{g}\|_2} & \text{if } \|\mathbf{g}\|_2 > c \end{cases}$$

In PyTorch, this is implemented as:
```python
torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
```

### Handling Variable-Length Sequences: Packed Sequences
When batching sentences of varying lengths (e.g., lengths ranging from 4 to 80 tokens), shorter sequences are typically right-padded with zero tokens. Standard computation across padded tokens wastes compute and corrupts the final hidden state representation.

PyTorch provides specialized utilities to eliminate compute overhead on padding tokens:
1. `torch.nn.utils.rnn.pack_padded_sequence`: Transforms a padded tensor of shape $(B, T, D)$ into a 1D interleaved buffer ordered by length, accompanied by a tensor tracking batch sizes per time step.
2. `torch.nn.utils.rnn.pad_packed_sequence`: Restores the unrolled padded tensor output after recurrent processing.

### Recurrent Dropout: Variational Dropout vs. Inter-Layer Dropout
- **Inter-Layer Dropout**: Standard PyTorch `nn.LSTM(..., dropout=0.2)` applies dropout **exclusively between stacked recurrent layers** (e.g., between Layer 1 output and Layer 2 input). It applies zero dropout between temporal time steps within the same layer.
- **Variational Recurrent Dropout (Gal & Ghahramani, 2016)**: Applying independent dropout masks at every time step disrupts internal memory retention. Variational recurrent dropout samples a single binary dropout mask at $t=1$ and locks that identical mask across all subsequent time steps $t=2 \dots T$.

---

## 12. Comparative Architectural Analysis: RNNs vs. Transformers

```
Computational Paradigms:

Recurrent Neural Network (Sequential Bottleneck):
h_1 ──► [Step 1] ──► h_2 ──► [Step 2] ──► h_3 ──► [Step 3] ──► h_T
* Cannot compute step t until step t-1 is completely finished.
* Sequential time complexity O(T): Training cannot be parallelized across sequence length.

Transformer (Fully Parallel Attention):
[ x_1, x_2, x_3, ..., x_T ] ──► Matrix Self-Attention Q * K^T ──► All positions attend simultaneously
* O(1) sequential execution depth across entire sequence.
* Training is fully parallelized across GPU tensor cores.
```

### Comprehensive Comparison Matrix

| Property | Vanilla RNN | LSTM / GRU | Transformer |
| :--- | :--- | :--- | :--- |
| **Sequential Training Steps** | $O(T)$ (Strictly serial) | $O(T)$ (Strictly serial) | $O(1)$ (Fully parallel) |
| **Compute Complexity per Layer** | $O(T \cdot d^2)$ | $O(T \cdot d^2)$ | $O(T^2 \cdot d + T \cdot d^2)$ |
| **Memory per Layer (Inference)** | $O(d)$ (Constant hidden state) | $O(d)$ (Constant cell + hidden) | $O(T \cdot d)$ (KV cache scales with context) |
| **Maximum Path Length** | $O(T)$ | $O(T)$ | $O(1)$ (Direct attention alignment) |
| **Vanishing Gradient** | Severe exponential decay | Mitigated via linear cell gates | Non-existent (direct residual paths) |
| **Streaming / Edge Suitability** | High | High | Low (requires windowing / KV cache management) |
| **Long-Horizon Generalization** | Poor (< 10 tokens) | Moderate (100 - 500 tokens) | Extremely High (thousands to millions of tokens) |

While Transformers dominate large-scale language and multimodal tasks due to parallel training efficiency, modern linear recurrent architectures (such as Mamba, RWKV, and State Space Models) combine the parallel training of Transformers with the constant-memory $O(1)$ inference of recurrent models.

---

## 13. Comprehensive Python and PyTorch Implementations

### 13.1 Vanilla RNN from Scratch in NumPy: Vanishing Gradient Demonstration

The following script implements an unrolled vanilla RNN in pure NumPy, computes the temporal Jacobian chain explicitly, and verifies the exponential decay of backpropagating gradients over time.

```python
import numpy as np

class VanillaRNNNumPy:
    """
    Pure NumPy implementation of a Vanilla Recurrent Neural Network
    demonstrating the mathematical vanishing gradient problem.
    """
    def __init__(self, input_dim: int, hidden_dim: int, spectral_scale: float = 0.8):
        self.input_dim = input_dim
        self.hidden_dim = hidden_dim
        
        # Initialize hidden recurrent matrix with specific spectral scaling
        W_h_raw = np.random.randn(hidden_dim, hidden_dim)
        # Rescale eigenvalues so max eigenvalue equals spectral_scale
        max_eigenval = np.max(np.abs(np.linalg.eigvals(W_h_raw)))
        self.W_h = (W_h_raw / max_eigenval) * spectral_scale
        
        self.W_x = np.random.randn(hidden_dim, input_dim) * 0.1
        self.b_h = np.zeros((hidden_dim, 1))

    def forward_and_compute_gradient_decay(self, sequence_length: int):
        """
        Runs forward pass for sequence_length steps and evaluates
        the norm of d(h_T) / d(h_t) as temporal distance (T - t) increases.
        """
        # Generate synthetic input sequence: list of (input_dim, 1) vectors
        inputs = [np.random.randn(self.input_dim, 1) for _ in range(sequence_length)]
        
        # Store hidden states and pre-activations
        h_states = [np.zeros((self.hidden_dim, 1))]  # h_0
        a_states = []
        
        for t in range(sequence_length):
            a_t = np.dot(self.W_h, h_states[-1]) + np.dot(self.W_x, inputs[t]) + self.b_h
            h_t = np.tanh(a_t)
            a_states.append(a_t)
            h_states.append(h_t)
            
        # Compute gradient norm of dh_T / dh_k for all k from T-1 down to 0
        T = sequence_length
        grad_norms = []
        
        # dh_T / dh_T is Identity matrix
        current_jacobian = np.eye(self.hidden_dim)
        
        for k in range(T - 1, -1, -1):
            # dh_{j} / dh_{j-1} = diag(1 - tanh^2(a_j)) * W_h^T
            # evaluated at step j = k + 1
            dtanh = 1.0 - h_states[k + 1] ** 2  # Shape (hidden_dim, 1)
            J_local = np.diag(dtanh.squeeze()) @ self.W_h
            
            current_jacobian = current_jacobian @ J_local
            grad_norm = np.linalg.norm(current_jacobian, ord=2)
            grad_norms.append((T - k, grad_norm))
            
        return grad_norms


if __name__ == "__main__":
    np.random.seed(42)
    seq_len = 20
    
    # 1. Model with sub-unitary spectral radius (Vanishing Gradient)
    rnn_sub = VanillaRNNNumPy(input_dim=4, hidden_dim=16, spectral_scale=0.7)
    decay_sub = rnn_sub.forward_and_compute_gradient_decay(seq_len)
    
    print("Temporal Gradient Decay (Spectral Radius = 0.7):")
    print("Distance (T - t) | Gradient Norm ||dh_T / dh_t||")
    print("-------------------------------------------------")
    for distance, norm in decay_sub[:10]:
        print(f"      {distance:2d}         | {norm:.8e}")
```

---

### 13.2 Production PyTorch LSTM for Text Sentiment Classification

Complete, runnable text classification pipeline demonstrating token embeddings, bidirectional LSTM processing, and variable-length sequence handling.

```python
import torch
import torch.nn as nn
from torch.nn.utils.rnn import pack_padded_sequence, pad_packed_sequence

class TextSentimentLSTM(nn.Module):
    """
    Production-grade LSTM for binary/multi-class text classification.
    Supports PackedSequence handling and dropout regularization.
    """
    def __init__(
        self,
        vocab_size: int,
        embedding_dim: int,
        hidden_dim: int,
        output_dim: int,
        num_layers: int = 2,
        bidirectional: bool = True,
        dropout: float = 0.3,
        pad_idx: int = 0
    ):
        super().__init__()
        
        self.embedding = nn.Embedding(
            num_embeddings=vocab_size,
            embedding_dim=embedding_dim,
            padding_idx=pad_idx
        )
        
        self.lstm = nn.LSTM(
            input_size=embedding_dim,
            hidden_size=hidden_dim,
            num_layers=num_layers,
            bidirectional=bidirectional,
            batch_first=True,
            dropout=dropout if num_layers > 1 else 0.0
        )
        
        direction_factor = 2 if bidirectional else 1
        self.dropout = nn.Dropout(p=dropout)
        self.fc = nn.Linear(hidden_dim * direction_factor, output_dim)

    def forward(self, text_tokens: torch.Tensor, lengths: torch.Tensor) -> torch.Tensor:
        # text_tokens: Shape (Batch, Max_Seq_Len)
        embedded = self.dropout(self.embedding(text_tokens))  # Shape (Batch, Seq_Len, Embed_Dim)
        
        # Pack padded sequence to eliminate padding computation
        packed_embedded = pack_padded_sequence(
            embedded, lengths.cpu(), batch_first=True, enforce_sorted=False
        )
        
        packed_output, (hidden, cell) = self.lstm(packed_embedded)
        
        # Extract final layer hidden states
        if self.lstm.bidirectional:
            # Concatenate final forward (hidden[-2]) and backward (hidden[-1]) states
            final_hidden = torch.cat((hidden[-2], hidden[-1]), dim=1)  # Shape (Batch, hidden_dim * 2)
        else:
            final_hidden = hidden[-1]  # Shape (Batch, hidden_dim)
            
        logits = self.fc(self.dropout(final_hidden))
        return logits


if __name__ == "__main__":
    vocab_sz = 1000
    embed_d = 64
    hidden_d = 128
    num_classes = 2
    
    model = TextSentimentLSTM(
        vocab_size=vocab_sz,
        embedding_dim=embed_d,
        hidden_dim=hidden_d,
        output_dim=num_classes,
        num_layers=2,
        bidirectional=True
    )
    
    # Synthetic batch: 4 samples with varying sequence lengths
    sample_tokens = torch.randint(1, vocab_sz, (4, 15))
    seq_lengths = torch.tensor([15, 12, 8, 4], dtype=torch.int64)
    # Zero out padded positions
    for i, l in enumerate(seq_lengths):
        sample_tokens[i, l:] = 0
        
    predictions = model(sample_tokens, seq_lengths)
    print(f"Classification Logits Shape: {predictions.shape}")
```

---

### 13.3 Bidirectional LSTM with Multi-Layer Stacking

Demonstrates multi-layer bidirectional recurrent representations with feature extraction across all temporal states.

```python
import torch
import torch.nn as nn

class DeepStackedBiLSTM(nn.Module):
    """
    Stacked 3-Layer Bidirectional LSTM extracting dense per-token representations.
    """
    def __init__(self, input_dim: int, hidden_dim: int, num_layers: int = 3, dropout: float = 0.2):
        super().__init__()
        
        self.num_layers = num_layers
        self.hidden_dim = hidden_dim
        
        self.lstm = nn.LSTM(
            input_size=input_dim,
            hidden_size=hidden_dim,
            num_layers=num_layers,
            bidirectional=True,
            batch_first=True,
            dropout=dropout
        )
        
        # Projection layer mapping concatenated bidirectional states back to target dimension
        self.projection = nn.Linear(hidden_dim * 2, hidden_dim)
        self.layer_norm = nn.LayerNorm(hidden_dim)

    def forward(self, x: torch.Tensor) -> tuple[torch.Tensor, tuple[torch.Tensor, torch.Tensor]]:
        # x shape: (batch_size, seq_len, input_dim)
        lstm_out, (h_n, c_n) = self.lstm(x)
        # lstm_out shape: (batch_size, seq_len, hidden_dim * 2)
        
        projected = self.projection(lstm_out)
        normalized = self.layer_norm(projected)
        return normalized, (h_n, c_n)


if __name__ == "__main__":
    batch = 8
    seq = 30
    in_d = 32
    hid_d = 64
    
    deep_lstm = DeepStackedBiLSTM(input_dim=in_d, hidden_dim=hid_d, num_layers=3)
    x = torch.randn(batch, seq, in_d)
    out, (h, c) = deep_lstm(x)
    
    print(f"Deep Stacked Output Shape: {out.shape}")  # (8, 30, 64)
    print(f"Final Hidden State Shape:  {h.shape}")    # (3 layers * 2 directions = 6, 8, 64)
```

---

### 13.4 Sequence-to-Sequence Model with Bahdanau Additive Attention

A complete encoder-decoder architecture with Bahdanau attention implemented from first principles.

```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class BahdanauAttention(nn.Module):
    """
    Computes additive attention alignment scores:
    score = v^T * tanh(W_decoder * s_t + W_encoder * h_s)
    """
    def __init__(self, enc_hidden_dim: int, dec_hidden_dim: int, attn_dim: int):
        super().__init__()
        self.W_enc = nn.Linear(enc_hidden_dim * 2, attn_dim, bias=False)
        self.W_dec = nn.Linear(dec_hidden_dim, attn_dim, bias=False)
        self.v = nn.Linear(attn_dim, 1, bias=False)

    def forward(self, decoder_hidden: torch.Tensor, encoder_outputs: torch.Tensor) -> torch.Tensor:
        # decoder_hidden: (Batch, Dec_Hidden)
        # encoder_outputs: (Batch, Src_Len, Enc_Hidden * 2)
        src_len = encoder_outputs.size(1)
        
        dec_proj = self.W_dec(decoder_hidden).unsqueeze(1)  # (Batch, 1, Attn_Dim)
        enc_proj = self.W_enc(encoder_outputs)               # (Batch, Src_Len, Attn_Dim)
        
        energy = torch.tanh(enc_proj + dec_proj)            # (Batch, Src_Len, Attn_Dim)
        scores = self.v(energy).squeeze(2)                   # (Batch, Src_Len)
        
        attention_weights = F.softmax(scores, dim=1)        # (Batch, Src_Len)
        return attention_weights


class AttentionSeq2Seq(nn.Module):
    """
    Complete Seq2Seq Architecture with Bidirectional Encoder and Attention Decoder.
    """
    def __init__(
        self,
        src_vocab: int,
        tgt_vocab: int,
        embed_dim: int,
        enc_hidden: int,
        dec_hidden: int,
        attn_dim: int
    ):
        super().__init__()
        
        # Encoder
        self.enc_embedding = nn.Embedding(src_vocab, embed_dim)
        self.encoder = nn.LSTM(embed_dim, enc_hidden, batch_first=True, bidirectional=True)
        
        # Attention
        self.attention = BahdanauAttention(enc_hidden, dec_hidden, attn_dim)
        
        # Decoder
        self.dec_embedding = nn.Embedding(tgt_vocab, embed_dim)
        self.bridge = nn.Linear(enc_hidden * 2, dec_hidden)
        self.decoder_cell = nn.LSTMCell(embed_dim + (enc_hidden * 2), dec_hidden)
        self.output_head = nn.Linear(dec_hidden + (enc_hidden * 2) + embed_dim, tgt_vocab)

    def forward(self, src: torch.Tensor, tgt: torch.Tensor) -> torch.Tensor:
        batch_size = src.size(0)
        tgt_len = tgt.size(1)
        
        # Encode source sequence
        enc_emb = self.enc_embedding(src)
        enc_outputs, (h_n, c_n) = self.encoder(enc_emb)
        
        # Initialize decoder state by bridging concatenated final encoder hidden states
        cat_hidden = torch.cat((h_n[-2], h_n[-1]), dim=1)
        s_t = torch.tanh(self.bridge(cat_hidden))
        c_t = torch.zeros_like(s_t)
        
        outputs = []
        for step in range(tgt_len):
            y_prev = tgt[:, step]
            y_emb = self.dec_embedding(y_prev)
            
            # Compute attention weights and context vector
            alpha = self.attention(s_t, enc_outputs)  # (Batch, Src_Len)
            context = torch.bmm(alpha.unsqueeze(1), enc_outputs).squeeze(1)  # (Batch, Enc_Hidden * 2)
            
            # Update decoder LSTM cell
            cell_input = torch.cat([y_emb, context], dim=1)
            s_t, c_t = self.decoder_cell(cell_input, (s_t, c_t))
            
            # Predict next token logits
            token_logits = self.output_head(torch.cat([s_t, context, y_emb], dim=1))
            outputs.append(token_logits.unsqueeze(1))
            
        return torch.cat(outputs, dim=1)


if __name__ == "__main__":
    src_v, tgt_v = 500, 500
    model = AttentionSeq2Seq(src_v, tgt_v, embed_dim=32, enc_hidden=64, dec_hidden=64, attn_dim=32)
    
    src_seq = torch.randint(0, src_v, (4, 10))
    tgt_seq = torch.randint(0, tgt_v, (4, 12))
    
    dec_logits = model(src_seq, tgt_seq)
    print(f"Decoder Output Logits Shape: {dec_logits.shape}")  # (4, 12, 500)
```

---

### 13.5 Multivariate Time Series Forecasting with PyTorch LSTM

Complete time series pipeline implementing sliding window preprocessing, multi-step ahead prediction, and autoregressive forecasting.

```python
import torch
import torch.nn as nn
import numpy as np

class TimeSeriesLSTM(nn.Module):
    """
    Multivariate LSTM for multi-step ahead time series forecasting.
    """
    def __init__(self, num_features: int, hidden_dim: int, num_layers: int, forecast_horizon: int):
        super().__init__()
        self.lstm = nn.LSTM(
            input_size=num_features,
            hidden_size=hidden_dim,
            num_layers=num_layers,
            batch_first=True
        )
        self.fc = nn.Linear(hidden_dim, forecast_horizon * num_features)
        self.horizon = forecast_horizon
        self.num_features = num_features

    def forward(self, history: torch.Tensor) -> torch.Tensor:
        # history shape: (Batch, Lookback_Len, Num_Features)
        batch_size = history.size(0)
        lstm_out, _ = self.lstm(history)
        
        # Take the terminal hidden state
        last_hidden = lstm_out[:, -1, :]  # Shape: (Batch, Hidden_Dim)
        
        predictions = self.fc(last_hidden)  # Shape: (Batch, Horizon * Num_Features)
        predictions = predictions.view(batch_size, self.horizon, self.num_features)
        return predictions


def generate_synthetic_multivariate_series(num_steps: int = 1000):
    """Generates synthetic multivariate sinusoidal waves with noise."""
    t = np.linspace(0, 50, num_steps)
    s1 = np.sin(t) + np.random.normal(0, 0.05, num_steps)
    s2 = np.cos(t * 0.5) + np.random.normal(0, 0.05, num_steps)
    data = np.stack([s1, s2], axis=1)  # Shape (1000, 2)
    return data


def create_sliding_windows(data: np.ndarray, lookback: int, horizon: int):
    """Converts continuous series into supervised learning window tensors."""
    X, Y = [], []
    for i in range(len(data) - lookback - horizon + 1):
        x_window = data[i:i + lookback]
        y_window = data[i + lookback:i + lookback + horizon]
        X.append(x_window)
        Y.append(y_window)
    return torch.tensor(np.array(X), dtype=torch.float32), torch.tensor(np.array(Y), dtype=torch.float32)


if __name__ == "__main__":
    series = generate_synthetic_multivariate_series(500)
    lookback_steps = 30
    forecast_steps = 5
    features = 2
    
    X_train, Y_train = create_sliding_windows(series, lookback_steps, forecast_steps)
    print(f"Input Feature Windows:  {X_train.shape}")   # (466, 30, 2)
    print(f"Target Forecast Windows: {Y_train.shape}")   # (466, 5, 2)
    
    ts_model = TimeSeriesLSTM(
        num_features=features,
        hidden_dim=64,
        num_layers=2,
        forecast_horizon=forecast_steps
    )
    
    predictions = ts_model(X_train[:8])
    print(f"Forecast Output Shape:   {predictions.shape}")  # (8, 5, 2)
```

---

### 13.6 Character-Level Autoregressive Language Model with Temperature Sampling

A character-level recurrent language model trained on arbitrary text, demonstrating next-character probability prediction and temperature-controlled generative sampling.

```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class CharRNN(nn.Module):
    """
    Character-level language model using stacked GRU cells.
    """
    def __init__(self, vocab_size: int, embed_dim: int, hidden_dim: int, num_layers: int = 2):
        super().__init__()
        self.vocab_size = vocab_size
        self.embedding = nn.Embedding(vocab_size, embed_dim)
        self.gru = nn.GRU(embed_dim, hidden_dim, num_layers=num_layers, batch_first=True)
        self.fc = nn.Linear(hidden_dim, vocab_size)

    def forward(self, x: torch.Tensor, hidden: torch.Tensor = None):
        # x shape: (Batch, Seq_Len)
        embeds = self.embedding(x)
        out, hidden = self.gru(embeds, hidden)
        logits = self.fc(out)  # Shape: (Batch, Seq_Len, Vocab_Size)
        return logits, hidden


def generate_text_sample(
    model: CharRNN,
    seed_str: str,
    char_to_idx: dict[str, int],
    idx_to_char: dict[int, str],
    predict_len: int = 100,
    temperature: float = 0.8
) -> str:
    """
    Generates text autoregressively with temperature-scaled softmax sampling.
    """
    model.eval()
    generated = seed_str
    
    # Encode prime string
    input_ids = torch.tensor([char_to_idx[c] for c in seed_str], dtype=torch.long).unsqueeze(0)
    hidden = None
    
    with torch.no_grad():
        # Prime the hidden state
        for i in range(len(seed_str) - 1):
            _, hidden = model(input_ids[:, i:i+1], hidden)
            
        current_input = input_ids[:, -1:]
        
        for _ in range(predict_len):
            logits, hidden = model(current_input, hidden)
            
            # Apply temperature scaling to output logits
            logits = logits.squeeze(0).squeeze(0) / max(temperature, 1e-5)
            probs = F.softmax(logits, dim=-1)
            
            # Sample next token from probability distribution
            sampled_idx = torch.multinomial(probs, num_samples=1).item()
            
            generated += idx_to_char[sampled_idx]
            current_input = torch.tensor([[sampled_idx]], dtype=torch.long)
            
    return generated


if __name__ == "__main__":
    text_corpus = "deep learning with recurrent networks and sequence memory."
    unique_chars = sorted(list(set(text_corpus)))
    c2i = {ch: i for i, ch in enumerate(unique_chars)}
    i2c = {i: ch for i, ch in enumerate(unique_chars)}
    
    char_model = CharRNN(vocab_size=len(unique_chars), embed_dim=16, hidden_dim=32, num_layers=1)
    
    sample_output = generate_text_sample(
        char_model,
        seed_str="deep",
        char_to_idx=c2i,
        idx_to_char=i2c,
        predict_len=30,
        temperature=0.7
    )
    print(f"Generated Text Sample: '{sample_output}'")
```
