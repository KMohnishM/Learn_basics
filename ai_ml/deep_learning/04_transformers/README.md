# Module 04: Transformers and Modern Sequence Architectures

## Table of Contents
1. The Attention Revolution
2. Scaled Dot-Product Attention: Mathematical Mechanics
3. Multi-Head Attention: Subspace Decomposition
4. Positional Encodings: Injecting Spatial Geometry
5. The Transformer Encoder Architecture
6. The Transformer Decoder Architecture
7. The Full Encoder-Decoder Architecture
8. BERT: Bidirectional Masked Representations
9. The GPT Family: Autoregressive Decoder Models
10. T5: The Unified Text-to-Text Paradigm
11. Vision Transformer (ViT): Images as Sequences of Patches
12. Efficient Transformers and Hardware-Aware Attention
13. Modern LLM Architectural Refinements
14. Tokenization Algorithms: BPE, WordPiece, and SentencePiece
15. Complete Runnable PyTorch Implementations
    - 15.1 Scaled Dot-Product Attention from Scratch
    - 15.2 Multi-Head Attention Module from Scratch
    - 15.3 Sinusoidal Positional Encoding Generation
    - 15.4 Complete Transformer Encoder Block
    - 15.5 Fine-Tuning BERT for Text Classification with HuggingFace
    - 15.6 GPT-2 Autoregressive Text Generation Pipeline

---

## 1. The Attention Revolution

### The Failure of Sequential Recurrent Architectures
Prior to 2017, the foundational paradigm for sequence processing in natural language processing (NLP), speech recognition, and time-series modeling was rooted in recurrent neural networks (RNNs), specifically Long Short-Term Memory (LSTM) networks and Gated Recurrent Units (GRUs). While recurrent architectures introduced internal state recurrence to model temporal dynamics, they suffered from two fundamental mathematical and computational limitations:

1. Inability to Parallelize Computations (Sequential Bottleneck):
Recurrent architectures process sequences step-by-step. The hidden state $h_t$ at time step $t$ depends strictly upon the preceding hidden state $h_{t-1}$ and the current input $x_t$:

$$h_t = f(W_h h_{t-1} + W_x x_t + b)$$

This recurrent formulation forces an inherently sequential computation graph across temporal length $T$. During training, forward propagation must execute in serial order $t = 1, \dots, T$, precluding parallel processing across tensor cores on modern accelerators (GPUs/TPUs). The sequential execution leads to severe compute under-utilization when scaling to large training corpora.

2. Long-Range Dependency Degradation (Information Bottleneck):
In standard recurrent encoder-decoder frameworks (Sutskever et al., 2014; Cho et al., 2014), an entire input sequence of arbitrary length $T$ must be compressed into a single fixed-dimensional context vector $c = h_T$. As sequence length increases beyond 20 to 30 tokens, backpropagation through time (BPTT) leads to vanishing and exploding gradients. Even with the additive memory cells of LSTMs, information from early tokens decays exponentially as subsequent tokens overwrite cell states. The fixed vector $c$ acts as an extreme information bottleneck.

```
Recurrent Sequential Bottleneck:
x_1 ----> [RNN Layer] ----> h_1
             |
             v
x_2 ----> [RNN Layer] ----> h_2
             |
             v
x_3 ----> [RNN Layer] ----> h_3  (Must wait for h_2, no parallelization across time)
```

### The Seminal Insight: "Attention Is All You Need"
In 2017, Vaswani et al. published "Attention Is All You Need", introducing the Transformer architecture. The foundational thesis was radical: discard recurrence and convolution entirely, relying solely on an attention mechanism to model global dependencies between input and output tokens.

Instead of transmitting information through a sequential chain of hidden states, attention computes direct pairwise affinities between all tokens in a sequence simultaneously. The path length between any two arbitrary positions in an input sequence of length $N$ drops from $O(N)$ in an RNN to $O(1)$ in a self-attention layer.

```
Self-Attention Direct Connectivity (O(1) path length):
[Token 1] <===========================> [Token N]
    ^                                       ^
    |-------> [All-to-All Attention] <------|
```

| Layer Type | Computational Complexity per Layer | Sequential Operations | Maximum Path Length |
| :--- | :--- | :--- | :--- |
| Self-Attention | $O(N^2 \cdot d)$ | $O(1)$ | $O(1)$ |
| Recurrent (LSTM/GRU) | $O(N \cdot d^2)$ | $O(N)$ | $O(N)$ |
| Convolutional (Dilated) | $O(k \cdot N \cdot d^2)$ | $O(1)$ | $O(\log_k(N))$ |

Where $N$ represents sequence length, $d$ represents representation dimensionality, and $k$ represents kernel size.

---

## 2. Scaled Dot-Product Attention: Mathematical Mechanics

### Queries, Keys, and Values: Information Retrieval Analogy
The Transformer attention mechanism borrows its operational terminology from database information retrieval systems:
- Query ($Q$): Vector representation of the token searching for relevant contextual information.
- Key ($K$): Vector representation of all tokens acting as searchable indices or identity tags.
- Value ($V$): Vector representation containing the actual semantic payload of each token.

Given an input matrix of packed token representations $X \in \mathbb{R}^{N \times d_{\text{model}}}$, linear projection matrices $W^Q \in \mathbb{R}^{d_{\text{model}} \times d_k}$, $W^K \in \mathbb{R}^{d_{\text{model}} \times d_k}$, and $W^V \in \mathbb{R}^{d_{\text{model}} \times d_v}$ map the inputs into Query, Key, and Value spaces:

$$Q = X W^Q, \quad K = X W^K, \quad V = X W^V$$

### Mathematical Formulation
Scaled Dot-Product Attention computes the inner product of queries with all keys, scales the resulting raw scores, normalizes them via softmax to obtain a probability distribution over positions, and computes a weighted linear combination of values:

$$\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{Q K^T}{\sqrt{d_k}}\right) V$$

```
Scaled Dot-Product Attention Computation Graph:

  Queries (Q)    Keys (K)
       \          /
        \        /
         v      v
      [MatMul: Q @ K^T]  --> Shape: (Batch, N, N)
             |
             v
      [Scale: / sqrt(d_k)]
             |
             v
      [Mask (Optional: -inf)]
             |
             v
         [Softmax]       --> Attention Weights A: sum(A, dim=-1) = 1.0
             \
              \    Values (V)
               \   /
                v v
           [MatMul: A @ V] --> Output Matrix: (Batch, N, d_v)
```

### The Scaling Factor: Why Divide by $\sqrt{d_k}$?
The scaling factor $\frac{1}{\sqrt{d_k}}$ is mathematically vital to gradient stability.

Consider two independent random vectors $q \in \mathbb{R}^{d_k}$ and $k \in \mathbb{R}^{d_k}$ whose components are independent, identically distributed (i.i.d.) random variables with mean 0 and variance 1:

$$\mathbb{E}[q_i] = 0, \quad \text{Var}(q_i) = 1, \quad \mathbb{E}[k_i] = 0, \quad \text{Var}(k_i) = 1$$

Their dot product is the sum of $d_k$ independent random variables:

$$z = q \cdot k = \sum_{i=1}^{d_k} q_i k_i$$

Calculating the expected value and variance of $z$:

$$\mathbb{E}[z] = \sum_{i=1}^{d_k} \mathbb{E}[q_i k_i] = \sum_{i=1}^{d_k} \mathbb{E}[q_i]\mathbb{E}[k_i] = 0$$

$$\text{Var}(z) = \sum_{i=1}^{d_k} \text{Var}(q_i k_i) = \sum_{i=1}^{d_k} \left(\mathbb{E}[q_i^2]\mathbb{E}[k_i^2] - (\mathbb{E}[q_i]\mathbb{E}[k_i])^2\right) = \sum_{i=1}^{d_k} (1 \cdot 1 - 0) = d_k$$

The standard deviation of the dot product is $\sqrt{d_k}$. For large dimensionalities (e.g., $d_k = 64$ or $128$), dot products grow large in absolute magnitude. When inputs to the softmax function have large magnitudes, the softmax function:

$$\text{softmax}(z)_i = \frac{e^{z_i}}{\sum_j e^{z_j}}$$

is pushed into regions with extremely small gradients. The derivative of softmax with respect to its input is:

$$\frac{\partial \text{softmax}(z)_i}{\partial z_j} = \text{softmax}(z)_i (\delta_{ij} - \text{softmax}(z)_j)$$

If one element $z_m \gg z_j$ for all $j \neq m$, then $\text{softmax}(z)_m \approx 1$ and $\text{softmax}(z)_j \approx 0$. In this saturated state, the derivative approaches zero for all inputs, causing vanishing gradients during backpropagation. Dividing by $\sqrt{d_k}$ normalizes the variance of $z / \sqrt{d_k}$ back to 1.0, preserving gradient dynamics.

### Complexity: The $O(N^2 d)$ Bottleneck
The computation of $Q K^T$ involves multiplying an $(N \times d_k)$ matrix by a $(d_k \times N)$ matrix. This yields an $(N \times N)$ attention matrix requiring $O(N^2 d_k)$ floating point operations (FLOPs) and $O(N^2)$ memory storage per attention head. For sequences of length $N = 1000$, $N^2 = 10^6$. For sequences of length $N = 100,000$, $N^2 = 10^{10}$, which exhausts GPU SRAM and HBM memory. This quadratic dependence constitutes the core scalability constraint of pure self-attention.

---

## 3. Multi-Head Attention: Subspace Decomposition

### The Motivation for Multiple Heads
In a single-head attention module, attention weights average representations across all positions. If a token needs to simultaneously attend to:
1. Syntactic dependents (e.g., matching a verb with its direct object),
2. Semantic coreferences (e.g., resolving a pronoun "it" to "the dog"),
3. Positional neighbors (e.g., immediate context tokens),

a single attention distribution forces an averaging compromise, smoothing out fine-grained distinctions across feature dimensions.

Multi-Head Attention (MHA) resolves this by linearly projecting Queries, Keys, and Values $h$ distinct times with learned parameter matrices into lower-dimensional representation subspaces:

$$d_k = d_v = \frac{d_{\text{model}}}{h}$$

Each of the $h$ heads independently executes scaled dot-product attention in parallel.

```
Multi-Head Attention Architecture:

       Queries (Q)               Keys (K)               Values (V)
       /    |    \              /    |    \              /    |    \
     W_1^Q W_2^Q W_h^Q        W_1^K W_2^K W_h^K        W_1^V W_2^V W_h^V
       |    |    |              |    |    |              |    |    |
       v    v    v              v    v    v              v    v    v
     [Q_1] [Q_2] [Q_h]        [K_1] [K_2] [K_h]        [V_1] [V_2] [V_h]
       \    |    /              \    |    /              \    |    /
        v   v   v                v   v   v                v   v   v
       [Head 1 Attention]      [Head 2 Attention]   ...  [Head h Attention]
               \                       |                       /
                v                      v                      v
                               [Concatenate]
                                     |
                                     v
                           [Linear Projection: W^O]
                                     |
                                     v
                                   Output
```

### Formal Mathematical Specification
For $i \in \{1, \dots, h\}$:

$$\text{head}_i = \text{Attention}(Q W_i^Q, K W_i^K, V W_i^V)$$

$$\text{MultiHead}(Q, K, V) = \text{Concat}(\text{head}_1, \text{head}_2, \dots, \text{head}_h) W^O$$

Where projections have parameter dimensions:
- $W_i^Q \in \mathbb{R}^{d_{\text{model}} \times d_k}$
- $W_i^K \in \mathbb{R}^{d_{\text{model}} \times d_k}$
- $W_i^V \in \mathbb{R}^{d_{\text{model}} \times d_v}$
- $W^O \in \mathbb{R}^{h d_v \times d_{\text{model}}}$

Because $d_k = d_v = d_{\text{model}} / h$, the total computational complexity of multi-head attention is identical to single-head attention with full dimensionality $d_{\text{model}}$:

$$h \times O\left(N^2 \cdot \frac{d_{\text{model}}}{h}\right) = O(N^2 \cdot d_{\text{model}})$$

---

## 4. Positional Encodings: Injecting Spatial Geometry

### The Permutation Equivariance Problem
Self-attention possesses an inherent property known as permutation equivariance. If the rows of input matrix $X$ are permuted by a permutation matrix $P$, the output matrix is permuted by the exact same transformation:

$$\text{Attention}(P X, P X, P X) = P \cdot \text{Attention}(X, X, X)$$

Without an explicit mechanism to inject sequence order, the model treats "The dog bit the man" and "The man bit the dog" as entirely identical sets of tokens.

### Sinusoidal Positional Encodings
Vaswani et al. introduced fixed, deterministic sinusoidal functions of varying frequencies added directly to the input token embeddings:

$$PE_{(pos, 2i)} = \sin\left(\frac{pos}{10000^{2i / d_{\text{model}}}}\right)$$

$$PE_{(pos, 2i+1)} = \cos\left(\frac{pos}{10000^{2i / d_{\text{model}}}}\right)$$

Where $pos \in [0, N-1]$ represents token position, and $i \in [0, d_{\text{model}}/2 - 1]$ indexes the embedding dimension.

Mathematical Properties:
1. Wavelength Progression: The wavelengths form a geometric progression from $2\pi$ to $10000 \cdot 2\pi$. Lower dimensions oscillate rapidly, encoding fine-grained local position; higher dimensions oscillate slowly, encoding coarse-grained global position.
2. Linear Relative Shift: For any fixed offset $k$, there exists a linear transformation matrix $M_k \in \mathbb{R}^{2 \times 2}$ such that:

$$\begin{bmatrix} PE_{(pos+k, 2i)} \\ PE_{(pos+k, 2i+1)} \end{bmatrix} = \begin{bmatrix} \cos(\omega_i k) & \sin(\omega_i k) \\ -\sin(\omega_i k) & \cos(\omega_i k) \end{bmatrix} \begin{bmatrix} PE_{(pos, 2i)} \\ PE_{(pos, 2i+1)} \end{bmatrix}$$

This property enables the self-attention mechanism to learn to attend by relative distances.

### Learned Positional Embeddings
In models such as BERT and GPT-2, positional encodings are treated as learnable parameter tensors $E_{\text{pos}} \in \mathbb{R}^{N_{\max} \times d_{\text{model}}}$ optimized via gradient descent alongside token embeddings. While flexible, learned positional embeddings cannot extrapolate beyond the maximum sequence length $N_{\max}$ observed during pretraining.

### Rotary Position Embedding (RoPE)
Modern large language models (LLaMA, Mistral, PaLM, Qwen) utilize Rotary Position Embeddings (Su et al., 2021). Rather than adding positional vectors to token embeddings, RoPE rotates the Query and Key vectors in the 2D complex plane by an angle proportional to their sequence position.

For a 2D vector $x = (x_1, x_2)^T$ at position $m$:

$$R_{\Theta, m} x = \begin{bmatrix} \cos(m\theta) & -\sin(m\theta) \\ \sin(m\theta) & \cos(m\theta) \end{bmatrix} \begin{bmatrix} x_1 \\ x_2 \end{bmatrix}$$

For a $d$-dimensional vector, $R_{\Theta, m}^d$ is a block-diagonal matrix composed of $d/2$ such 2D rotation matrices with frequencies $\theta_i = 10000^{-2(i-1)/d}$.

The inner product between rotated query $q_m = R_{\Theta, m} q$ and rotated key $k_n = R_{\Theta, n} k$ depends exclusively on the relative distance $(m - n)$:

$$\langle R_{\Theta, m} q, R_{\Theta, n} k \rangle = q^T R_{\Theta, m}^T R_{\Theta, n} k = q^T R_{\Theta, n-m} k = g(q, k, m-n)$$

RoPE provides decay of attention weights with increasing relative distance and allows length extrapolation via positional interpolation.

### ALiBi (Attention with Linear Biases)
ALiBi (Press et al., 2021) eliminates positional embeddings entirely from inputs. Instead, it adds a non-learnable static linear bias directly to the pre-softmax attention logits:

$$\text{AttentionScore}_{i, j} = q_i k_j^T - m \cdot |i - j|$$

where $m$ is a head-specific geometric slope (e.g., $2^{-8/h}$). ALiBi provides out-of-the-box context extrapolation to sequence lengths multiples of the pretraining context length.

---

## 5. The Transformer Encoder Block

### Canonical Block Topology
A Transformer Encoder is composed of a stack of $N$ identical blocks (typically $N=6, 12, 24, \dots$). Each block comprises two primary sub-layers:
1. Multi-Head Self-Attention Mechanism
2. Position-Wise Feed-Forward Network (FFN)

Each sub-layer employs a residual connection (He et al., 2016) followed by or preceded by Layer Normalization (Ba et al., 2016).

```
Pre-LN Transformer Encoder Block:

       Input x
          |
    +-----+-----+
    |           |
    |      [LayerNorm]
    |           |
    |      [Multi-Head Attention]
    |           |
    |      [Dropout]
    |           |
    +--------> [Add]
          |
    +-----+-----+
    |           |
    |      [LayerNorm]
    |           |
    |      [Feed-Forward Network (FFN)]
    |           |
    |      [Dropout]
    |           |
    +--------> [Add]
          |
       Output
```

### Position-Wise Feed-Forward Network (FFN)
The FFN operates independently and identically on each token representation position. It consists of two linear affine transformations separated by an activation function:

$$\text{FFN}(x) = \max(0, x W_1 + b_1) W_2 + b_2$$

Where $W_1 \in \mathbb{R}^{d_{\text{model}} \times d_{\text{ff}}}$ and $W_2 \in \mathbb{R}^{d_{\text{ff}} \times d_{\text{model}}}$. In standard architectures, the intermediate dimension expands by a factor of 4:

$$d_{\text{ff}} = 4 \times d_{\text{model}}$$

The FFN acts as a key-value associative memory: the first layer projects the token into a high-dimensional feature space detecting patterns, and the second layer recombines these features into the model dimension.

### Pre-LN vs Post-LN Architectures
The placement of Layer Normalization is critical to optimization stability:

1. Post-LN (Original Transformer):
$$x^{(l+1)} = \text{LayerNorm}(x^{(l)} + \text{SubLayer}(x^{(l)}))$$
In Post-LN, gradients passing through the residual connection must pass through LayerNorm at every layer. The expected variance of activations grows with depth, causing gradients near the output to be large while gradients in early layers diminish. Post-LN requires a strict learning rate warmup schedule; without warmup, training diverges instantly.

2. Pre-LN (Modern Transformer Standard):
$$x^{(l+1)} = x^{(l)} + \text{SubLayer}(\text{LayerNorm}(x^{(l)}))$$
In Pre-LN, the identity path $x^{(l)}$ is preserved cleanly without normalization. Gradients flow unimpeded directly from the final layer to the initial layer via the residual highway:

$$\frac{\partial x^{(L)}}{\partial x^{(l)}} = I + \sum_{j=l}^{L-1} \frac{\partial \text{SubLayer}}{\partial x^{(j)}}$$

Pre-LN models train reliably without delicate warm-up phases and support scaling to hundreds of layers.

---

## 6. The Transformer Decoder Block

### Architectural Differences from Encoder
The Transformer Decoder generates sequences autoregressively. It differs from the Encoder in two critical structural ways:
1. Masked Multi-Head Self-Attention: Enforces causal autoregression so token $t$ cannot observe tokens at $t+1, \dots, T$.
2. Multi-Head Cross-Attention (Encoder-Decoder Attention): Queries arrive from the decoder's prior sub-layer, while Keys and Values arrive from the final hidden states of the Encoder stack.

```
Transformer Decoder Block:

       Decoder Input (Target Tokens)
          |
     [LayerNorm]
          |
     [Causal Masked Self-Attention]
          |
        [Add] <--- Residual Connection
          |
     [LayerNorm]
          |
     [Cross-Attention] <==== Keys & Values from Encoder Output
          |
        [Add] <--- Residual Connection
          |
     [LayerNorm]
          |
     [Feed-Forward Network]
          |
        [Add] <--- Residual Connection
          |
       Decoder Output
```

### Causal Masking Mechanics
To train an autoregressive model in parallel using teacher forcing, all target tokens are supplied to the decoder simultaneously. To prevent information leakage from future tokens, attention logits are masked using an additive upper-triangular matrix $M \in \mathbb{R}^{N \times N}$:

$$M_{i, j} = \begin{cases} 0 & \text{if } j \le i \\ -\infty & \text{if } j > i \end{cases}$$

The scaled attention scores become:

$$\text{CausalAttentionScores} = \frac{Q K^T}{\sqrt{d_k}} + M$$

When passing through the softmax function, $\exp(-\infty) = 0$, guaranteeing that attention weights for future positions are strictly zero.

```
Causal Mask Structure (Upper Triangular = -inf):
[[ 0,   -inf, -inf, -inf],
 [ 0,    0,   -inf, -inf],
 [ 0,    0,    0,   -inf],
 [ 0,    0,    0,    0  ]]
```

### Cross-Attention Dynamics
In the cross-attention layer:
- $Q = X_{\text{decoder}} W^Q \in \mathbb{R}^{N_{\text{target}} \times d_k}$
- $K = H_{\text{encoder}} W^K \in \mathbb{R}^{N_{\text{source}} \times d_k}$
- $V = H_{\text{encoder}} W^V \in \mathbb{R}^{N_{\text{source}} \times d_v}$

This allows every token in the generated target sequence to selectively attend to the representations produced by the encoder across the entire source sequence.

---

## 7. The Full Encoder-Decoder Transformer

### Machine Translation Workflow
The complete encoder-decoder architecture operates as a sequence-to-sequence transducer:
1. Source sequence tokens are embedded and encoded in parallel by the Encoder stack into representations $H \in \mathbb{R}^{N_{\text{src}} \times d_{\text{model}}}$.
2. Target sequence is shifted right by one position with a start-of-sequence token `[BOS]`.
3. Decoder processes shifted target tokens, attends to $H$ via cross-attention, and outputs token logits over the vocabulary via a linear projection and softmax.

```
Full Encoder-Decoder Pipeline:

 Source Text: "The brown fox"                Target Text (Shifted Right): "[BOS] Le renard"
        |                                                     |
 [Token Embeddings + PE]                               [Token Embeddings + PE]
        |                                                     |
 [Encoder Stack (Nx)]                                 [Decoder Stack (Nx)]
        |                                                     |
   Encoder Memory H -------------------------------------> Cross-Attention
                                                              |
                                                       [Linear Head]
                                                              |
                                                       [Softmax Vocabulary Logits]
                                                              |
                                                       Target Token: "brun"
```

### Padding Masks
Sequences in a batch possess variable lengths and are padded to a common maximum length with a special `[PAD]` token. A `src_key_padding_mask` of shape $(\text{Batch}, N_{\text{src}})$ identifies padding positions and sets their attention scores to $-\infty$, preventing real tokens from attending to meaningless padding noise.

### Inference Decoding Strategies
During inference, target tokens are generated sequentially one by one:
1. Greedy Decoding: Selects the token with maximum probability at each step:

$$\hat{y}_t = \arg\max_{w \in V} P(w \mid y_{<t}, X)$$

Greedy search is computationally fast ($O(T)$), but susceptible to suboptimal local minima.

2. Beam Search: Maintains the top-$B$ most probable cumulative candidate hypotheses (beams) at each generation step. Hypotheses are scored by log-probability normalized by length penalties:

$$\text{Score}(Y) = \frac{\sum_{t=1}^T \log P(y_t \mid y_{<t}, X)}{T^\alpha}$$

where $\alpha \in [0.6, 0.8]$ prevents penalizing longer generations.

---

## 8. BERT: Bidirectional Masked Representations

### Architectural Identity
BERT (Devlin et al., 2018) is an Encoder-only architecture designed to generate deep bidirectional representations by conditioning jointly on both left and right context across all layers.

### Pretraining Objectives
1. Masked Language Modeling (MLM):
Standard autoregressive language models condition only on prior tokens $P(w_t \mid w_{<t})$, creating an asymmetric directional bias. BERT masks 15% of all input tokens at random:
- 80% of the time: Replace the token with the special token `[MASK]`.
- 10% of the time: Replace the token with a random token from the vocabulary.
- 10% of the time: Leave the token unchanged.
The model is trained with cross-entropy loss to predict the original token identities.

2. Next Sentence Prediction (NSP):
To capture sentence-level relationships, BERT receives pairs of sentences $(A, B)$:
- 50% of the time: Sentence $B$ is the actual subsequent sentence following $A$ (`IsNext`).
- 50% of the time: Sentence $B$ is a random sentence from the corpus (`NotNext`).
Binary cross-entropy loss is applied to the output of the first token `[CLS]`.

```
BERT Input Representation:
Tokens:       [CLS]  The   dog  is  hairy [SEP]   It   likes play  [SEP]
Token Emb:     E_CLS E_The ...            E_SEP   E_It ...         E_SEP
Segment Emb:   E_A   E_A   ...            E_A     E_B  ...         E_B
Position Emb:  E_0   E_1   ...            E_5     E_6  ...         E_10
                +     +                    +       +                +
Final Input:   Sum of Token, Segment, and Position Embeddings
```

### Parameter Configurations
- BERT-base: $L=12$ layers, $H=768$ hidden dimensions, $A=12$ attention heads, Total Parameters = 110M.
- BERT-large: $L=24$ layers, $H=1024$ hidden dimensions, $A=16$ attention heads, Total Parameters = 340M.

---

## 9. The GPT Family: Autoregressive Decoder Models

### Architectural Foundations
The Generative Pre-trained Transformer (GPT) family (Radford et al., 2018; Brown et al., 2020) relies on a Decoder-only architecture. Unlike BERT, GPT is trained strictly under a causal autoregressive language modeling objective:

$$\mathcal{L}_{\text{CLM}}(\theta) = \sum_{i=1}^N \log P(u_i \mid u_1, u_2, \dots, u_{i-1}; \theta)$$

Because there is no encoder, cross-attention layers are completely removed from every block.

```
GPT Architecture Stack:
Input Tokens ---> [Token + Pos Embedding] ---> [Decoder Block 1 (Causal)] ---> ... ---> [Decoder Block L] ---> [LM Head] ---> Next Token
```

### Generational Evolution
- GPT-1 (2018): 117M parameters, demonstrated that unsupervised generative pretraining followed by supervised task-specific fine-tuning yielded superior performance across natural language understanding benchmarks.
- GPT-2 (2019): 1.5B parameters, trained on WebText (40GB). Demonstrated that sufficiently scaled language models perform zero-shot task transfer without any parameter fine-tuning.
- GPT-3 (2020): 175B parameters (96 layers, $d_{\text{model}}=12288$, 96 heads). Unveiled emergent in-context learning: the model adapts to tasks at inference time solely through few-shot demonstration prompts in its context window.
- GPT-4 (2023): Scaled multimodal architecture incorporating Mixture-of-Experts (MoE) and extensive Reinforcement Learning from Human Feedback (RLHF).

### Why Decoder-Only Architectures Dominate
1. Unification of Tasks: Every NLP task (classification, summarization, translation, code synthesis, reasoning) can be formulated as free-form next-token prediction.
2. Inference Efficiency with KV Caching: Autoregressive decoders naturally reuse prior key-value states without recalculating historical representations.
3. Scaling Laws: Empirical scaling laws (Kaplan et al., 2020; Chinchilla / Hoffmann et al., 2022) demonstrated smooth power-law reductions in cross-entropy loss as compute, parameters, and tokens scale.

---

## 10. T5: The Unified Text-to-Text Paradigm

### Text-to-Text Framing
The Text-to-Text Transfer Transformer (T5; Raffel et al., 2019) resolved task fragmentation by casting every natural language task into an identical text-to-text format:

```
Task Formulation in T5:
Translation:    "translate English to German: The door is open." -> "Die Tur ist offen."
Classification: "sst2 sentence: The movie was breathtaking."    -> "positive"
Summarization:  "summarize: Artificial intelligence has..."     -> "AI research has..."
Regression:     "stsb sentence1: The cat sat. sentence2: A cat is sitting." -> "4.8"
```

### Span Corruption Objective
Instead of masking individual isolated tokens as in BERT, T5 masks contiguous variable-length spans of tokens with unique sentinel tokens (`<extra_id_0>`, `<extra_id_1>`, etc.):

```
Original:       "The quick brown fox jumps over the lazy dog"
Corrupted Input:"The <extra_id_0> fox jumps <extra_id_1> dog"
Target Output:  "<extra_id_0> quick brown <extra_id_1> over the lazy <extra_id_2>"
```

Span corruption is computationally more efficient (targets are much shorter than inputs) and forces the model to learn phrase-level context.

---

## 11. Vision Transformer (ViT): Images as Sequences of Patches

### Architecture and Tokenization of Images
Dosovitskiy et al. (2020) demonstrated that the standard Transformer architecture can be applied directly to computer vision with minimal modifications.

To feed a 2D image $x \in \mathbb{R}^{H \times W \times C}$ into a Transformer:
1. Reshape the image into a sequence of flattened 2D patches $x_p \in \mathbb{R}^{N \times (P^2 C)}$, where $(P, P)$ is the patch resolution and $N = \frac{HW}{P^2}$ is the number of patches.
   For a $224 \times 224$ image with $16 \times 16$ patches:
   $$N = \frac{224 \times 224}{16 \times 16} = 14 \times 14 = 196 \text{ tokens}$$
2. Map each flattened patch to dimension $d_{\text{model}}$ via a trainable linear projection $E$:

$$z_0 = [x_{\text{class}}; x_p^1 E; x_p^2 E; \dots; x_p^N E] + E_{\text{pos}}$$

3. Prepend a learnable classification token $[x_{\text{class}}]$ to the sequence and add 1D learnable position embeddings $E_{\text{pos}} \in \mathbb{R}^{(N+1) \times d_{\text{model}}}$.
4. Process through standard Transformer Encoder blocks.

```
Vision Transformer (ViT) Flowchart:

 224x224 Image ---> Split into 16x16 Patches (196 patches)
                         |
                 Flatten each patch to 768-dim vector
                         |
              Linear Projection to d_model
                         |
           Prepend [CLS] token + Add 1D Positional Encodings
                         |
              Standard Transformer Encoder Stack
                         |
             MLP Head on [CLS] Output -> Class Predictions
```

### Inductive Bias vs Scale
Convolutional Neural Networks (CNNs) encode strong hardcoded inductive biases:
- Translation Equivariance: $f(g(x)) = g(f(x))$ for translations $g$.
- Locality: Pixels close to each other in 2D space interact through localized receptive fields.

ViT possesses no localized 2D receptive fields; every patch attends to every other patch across the entire image from Layer 1. Consequently:
- On small datasets (ImageNet-1K), ViT underperforms ResNets due to lack of inductive bias.
- When pretrained on massive datasets (JFT-300M), ViT outperforms CNNs, demonstrating that learned spatial relationships exceed hand-crafted inductive biases at scale.

---

## 12. Efficient Transformers and Hardware-Aware Attention

### Memory Hierarchy Bottlenecks
Modern GPUs feature a hierarchical memory structure:
- High Bandwidth Memory (HBM / VRAM): Large capacity (e.g., 80GB on A100), but relatively slow bandwidth (~2.0 TB/s).
- Static RAM (SRAM): Ultra-fast on-chip cache per Streaming Multiprocessor (~19 TB/s bandwidth), but small capacity (~20MB total).

Standard PyTorch self-attention computes and writes intermediate matrices ($S = Q K^T \in \mathbb{R}^{N \times N}$, $P = \text{softmax}(S) \in \mathbb{R}^{N \times N}$) to high-latency HBM, causing execution time to be memory-bound rather than compute-bound.

### FlashAttention: Exact Attention via Tiling
FlashAttention (Dao et al., 2022) computes exact attention without materializing the large $N \times N$ attention matrix in HBM:
1. Tiling: Blocks of $Q, K, V$ are loaded into fast SRAM.
2. Online Softmax: Updates softmax normalizers incrementally across tiles using the mathematical identity:

$$m(x \cup y) = \max(m(x), m(y))$$

$$e^{x_i - m(x \cup y)} = e^{x_i - m(x)} \cdot e^{m(x) - m(x \cup y)}$$

3. Kernel Fusion: Performs the matrix multiplications, scaling, masking, softmax, and value projection in a single fused GPU kernel.

FlashAttention achieves a $2\times$ to $4\times$ wall-clock speedup and reduces memory footprint from $O(N^2)$ to $O(N)$. FlashAttention-2 further optimizes warp scheduling, achieving up to 73% theoretical peak FLOPs on A100 GPUs.

---

## 13. Modern LLM Architectural Refinements

```
Modern LLM Architecture Stack (LLaMA / Mistral Style):
Input Tokens
    |
 [Embedding Layer]
    |
    +-----> [RMSNorm] ---> [Grouped-Query Attention (RoPE)] ---> [Add Residual]
    |                                                                 |
    +-----------------------------------------------------------------+
    |
    +-----> [RMSNorm] ---> [SwiGLU Feed-Forward Network] -------> [Add Residual]
    |                                                                 |
    +-----------------------------------------------------------------+
    |
 [Final RMSNorm]
    |
 [Unembedded Vocabulary Logits]
```

### RMSNorm (Root Mean Square Normalization)
LayerNorm normalizes inputs across feature dimension $d$ by subtracting the mean $\mu$ and dividing by the standard deviation $\sigma$:

$$\text{LayerNorm}(x) = \frac{x - \mu}{\sqrt{\sigma^2 + \epsilon}} \odot \gamma + \beta$$

Zhang and Sennrich (2019) demonstrated that the scaling property provides the primary regularization benefit, while mean centering is computationally redundant. RMSNorm modifies normalization:

$$\text{RMSNorm}(x) = \frac{x}{\text{RMS}(x)} \odot \gamma, \quad \text{where } \text{RMS}(x) = \sqrt{\frac{1}{d} \sum_{i=1}^d x_i^2 + \epsilon}$$

RMSNorm eliminates mean calculation, saving 7% to 15% execution latency per normalization layer.

### SwiGLU: Swish-Gated Linear Units
Shazeer (2020) proposed Gated Linear Units (GLU) where one linear projection modulates the activation of another. SwiGLU replaces the standard ReLU/GELU activation function in the FFN:

$$\text{SwiGLU}(x) = \left(\text{Swish}(x W_1) \otimes (x W_3)\right) W_2$$

where $\text{Swish}(z) = z \cdot \sigma(\beta z) = z \cdot \frac{1}{1 + e^{-z}}$.
To preserve parameter count parity with standard 2-matrix FFNs ($8 d_{\text{model}}^2$ parameters), the hidden dimension is scaled to $\frac{8}{3} d_{\text{model}}$ instead of $4 d_{\text{model}}$.

### Grouped-Query Attention (GQA) and Multi-Query Attention (MQA)
In standard Multi-Head Attention (MHA), there are $H$ query heads, $H$ key heads, and $H$ value heads. During autoregressive decoding, keys and values for all past tokens must be preserved in memory (the KV Cache).
- Multi-Query Attention (MQA; Shazeer, 2019): Uses $H$ query heads, but collapses keys and values to a single shared head ($H_k = H_v = 1$). Reduces KV cache size by $H\times$, but may degrade expressive capacity.
- Grouped-Query Attention (GQA; Ainslie et al., 2023): Divides $H_q$ query heads into $G$ groups, with each group sharing a single key-value head ($H_{kv} = G$). For instance, LLaMA-2 70B uses 64 query heads and 8 KV heads ($8\times$ compression).

```
Attention Head Topologies:

Multi-Head Attention (MHA)      Grouped-Query Attention (GQA)      Multi-Query Attention (MQA)
  Q1 Q2 Q3 Q4 Q5 Q6 Q7 Q8          Q1 Q2  Q3 Q4  Q5 Q6  Q7 Q8          Q1 Q2 Q3 Q4 Q5 Q6 Q7 Q8
  |  |  |  |  |  |  |  |           \  /   \  /   \  /   \  /           \  \  \  |  /  /  /  /
  K1 K2 K3 K4 K5 K6 K7 K8           KV1    KV2    KV3    KV4                     KV1
  V1 V2 V3 V4 V5 V6 V7 V8
  (Equal Q, K, V heads)          (Groups of Q share one KV)         (All Q share one single KV)
```

### The Key-Value (KV) Cache
In autoregressive inference, generating token $t$ requires computing attention against all tokens $1, \dots, t-1$. Without caching, past key and value vectors are recomputed at every step, requiring $O(T^2)$ operations per generation.

The KV Cache stores precomputed Key and Value tensors for all layers. At step $t$, the model projects only the newest token to obtain $q_t, k_t, v_t$, appends $k_t, v_t$ to the cache, and computes attention against the concatenated cache:

$$\text{CacheMemoryPerToken} = 2 \times (\text{layers}) \times (\text{heads}_{kv}) \times (d_{\text{head}}) \times (\text{bytes\_per\_elem})$$

---

## 14. Tokenization Algorithms: BPE, WordPiece, and SentencePiece

Tokenization decomposes raw Unicode text strings into discrete integer indices.

### Byte-Pair Encoding (BPE)
BPE (Sennrich et al., 2015; Radford et al., 2019) is a data-driven subword segmentation algorithm:
1. Initialize vocabulary with all individual base characters/bytes in the training corpus.
2. Count frequencies of all adjacent character/token pairs across the corpus.
3. Merge the most frequently occurring pair $(c_1, c_2)$ into a new single token $c_{\text{new}}$.
4. Repeat steps 2 and 3 iteratively until the target vocabulary size $V$ is reached.

Modern implementations (e.g., Tiktoken for GPT-4) operate at the byte level rather than the character level, ensuring that zero out-of-vocabulary (OOV) tokens exist.

### WordPiece
Used in BERT (Devlin et al., 2018). WordPiece also builds a subword vocabulary iteratively, but instead of merging based on raw pair frequency, it selects the pair that maximizes the likelihood of the training data under a unigram language model:

$$\text{Score}(u, v) = \frac{\text{count}(uv)}{\text{count}(u) \times \text{count}(v)}$$

Subsequent segments within a word are marked with a prefix (e.g., `##ing`).

### SentencePiece
SentencePiece (Kudo and Richardson, 2018) treats the input as a raw byte stream where whitespace is treated as a normal character (represented by `_` or ` `). This avoids language-dependent heuristics (such as splitting on whitespace, which fails for Chinese or Japanese). It supports both BPE and Unigram vocabulary pruning algorithms.

---

## 15. Complete Runnable PyTorch Implementations

### 15.1 Scaled Dot-Product Attention from Scratch
```python
import math
import torch
import torch.nn as nn
import torch.nn.functional as F

class ScaledDotProductAttention(nn.Module):
    """
    Computes Scaled Dot-Product Attention:
    Attention(Q, K, V) = softmax(Q @ K.T / sqrt(d_k) + mask) @ V
    """
    def __init__(self, dropout_p: float = 0.0):
        super().__init__()
        self.dropout = nn.Dropout(p=dropout_p)

    def forward(
        self,
        query: torch.Tensor,
        key: torch.Tensor,
        value: torch.Tensor,
        mask: torch.Tensor = None
    ) -> tuple[torch.Tensor, torch.Tensor]:
        """
        Args:
            query: Tensor of shape (batch_size, num_heads, seq_len_q, d_k)
            key: Tensor of shape (batch_size, num_heads, seq_len_k, d_k)
            value: Tensor of shape (batch_size, num_heads, seq_len_k, d_v)
            mask: Optional boolean or additive tensor broadcastable to (batch_size, num_heads, seq_len_q, seq_len_k)
        Returns:
            output: Attention-weighted values (batch_size, num_heads, seq_len_q, d_v)
            attention_weights: Normalized attention probability matrix (batch_size, num_heads, seq_len_q, seq_len_k)
        """
        d_k = query.size(-1)
        
        # 1. Compute raw dot-product similarity scores
        # Shape: (batch_size, num_heads, seq_len_q, seq_len_k)
        scores = torch.matmul(query, key.transpose(-2, -1)) / math.sqrt(d_k)
        
        # 2. Apply attention mask if provided
        if mask is not None:
            if mask.dtype == torch.bool:
                # Replace True positions (masked) with large negative value
                scores = scores.masked_fill(mask, float('-inf'))
            else:
                scores = scores + mask
        
        # 3. Compute softmax over the last dimension (key positions)
        attention_weights = F.softmax(scores, dim=-1)
        attention_weights = self.dropout(attention_weights)
        
        # 4. Context projection with values
        output = torch.matmul(attention_weights, value)
        
        return output, attention_weights


# Verification and execution
if __name__ == "__main__":
    torch.manual_seed(42)
    B, H, T, D = 2, 4, 8, 32
    q = torch.randn(B, H, T, D)
    k = torch.randn(B, H, T, D)
    v = torch.randn(B, H, T, D)
    
    attention_layer = ScaledDotProductAttention(dropout_p=0.0)
    out, weights = attention_layer(q, k, v)
    
    print("Scaled Dot-Product Output shape:", out.shape)
    print("Attention Weights shape:", weights.shape)
    print("Row stochasticity check (sum across keys):", weights[0, 0, 0].sum().item())
```

---

### 15.2 Multi-Head Attention Module from Scratch
```python
class MultiHeadAttention(nn.Module):
    """
    Standard Multi-Head Attention layer with packed projection tensors.
    """
    def __init__(self, d_model: int, num_heads: int, dropout: float = 0.1):
        super().__init__()
        assert d_model % num_heads == 0, "d_model must be divisible by num_heads"
        
        self.d_model = d_model
        self.num_heads = num_heads
        self.d_k = d_model // num_heads
        
        # Projections for Q, K, V
        self.w_q = nn.Linear(d_model, d_model, bias=False)
        self.w_k = nn.Linear(d_model, d_model, bias=False)
        self.w_v = nn.Linear(d_model, d_model, bias=False)
        
        # Final output projection
        self.w_o = nn.Linear(d_model, d_model, bias=False)
        
        self.attention = ScaledDotProductAttention(dropout_p=dropout)
        self.dropout = nn.Dropout(dropout)

    def forward(
        self,
        q: torch.Tensor,
        k: torch.Tensor,
        v: torch.Tensor,
        mask: torch.Tensor = None
    ) -> tuple[torch.Tensor, torch.Tensor]:
        batch_size = q.size(0)
        seq_len_q = q.size(1)
        seq_len_k = k.size(1)
        
        # 1. Linear projections: (B, T, d_model) -> (B, T, d_model)
        proj_q = self.w_q(q)
        proj_k = self.w_k(k)
        proj_v = self.w_v(v)
        
        # 2. Reshape and transpose for multi-head processing:
        # (B, T, H, d_k) -> (B, H, T, d_k)
        q_heads = proj_q.view(batch_size, seq_len_q, self.num_heads, self.d_k).transpose(1, 2)
        k_heads = proj_k.view(batch_size, seq_len_k, self.num_heads, self.d_k).transpose(1, 2)
        v_heads = proj_v.view(batch_size, seq_len_k, self.num_heads, self.d_k).transpose(1, 2)
        
        # 3. Scaled dot-product attention per head
        out_heads, weights = self.attention(q_heads, k_heads, v_heads, mask=mask)
        
        # 4. Concatenate heads back to d_model:
        # (B, H, T_q, d_k) -> (B, T_q, H, d_k) -> (B, T_q, d_model)
        out_concat = out_heads.transpose(1, 2).contiguous().view(batch_size, seq_len_q, self.d_model)
        
        # 5. Output linear projection
        output = self.w_o(out_concat)
        output = self.dropout(output)
        
        return output, weights


# Verification
if __name__ == "__main__":
    mha = MultiHeadAttention(d_model=512, num_heads=8)
    dummy_x = torch.randn(4, 16, 512)
    out, weights = mha(dummy_x, dummy_x, dummy_x)
    print("MHA Output shape:", out.shape)
    print("MHA Weights shape:", weights.shape)
```

---

### 15.3 Sinusoidal Positional Encoding Generation
```python
class SinusoidalPositionalEncoding(nn.Module):
    """
    Fixed Sinusoidal Positional Encoding implementation.
    """
    def __init__(self, d_model: int, max_seq_len: int = 5000):
        super().__init__()
        
        # Create a positional encoding matrix of shape (max_seq_len, d_model)
        pe = torch.zeros(max_seq_len, d_model)
        position = torch.arange(0, max_seq_len, dtype=torch.float32).unsqueeze(1)
        
        # Compute geometric division term: 10000^(2i / d_model)
        div_term = torch.exp(
            torch.arange(0, d_model, 2, dtype=torch.float32) * (-math.log(10000.0) / d_model)
        )
        
        # Apply sine to even indices; cosine to odd indices
        pe[:, 0::2] = torch.sin(position * div_term)
        pe[:, 1::2] = torch.cos(position * div_term)
        
        # Register as persistent non-trainable buffer
        self.register_buffer('pe', pe.unsqueeze(0))

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        """
        Args:
            x: Input embeddings of shape (batch_size, seq_len, d_model)
        Returns:
            Embeddings with added positional encodings
        """
        seq_len = x.size(1)
        return x + self.pe[:, :seq_len, :]


if __name__ == "__main__":
    pos_encoder = SinusoidalPositionalEncoding(d_model=64, max_seq_len=100)
    sample_tokens = torch.zeros(1, 50, 64)
    encoded = pos_encoder(sample_tokens)
    print("Positional Encoding Buffer shape:", pos_encoder.pe.shape)
    print("Encoded sequence shape:", encoded.shape)
```

---

### 15.4 Complete Transformer Encoder Block
```python
class PositionwiseFeedForward(nn.Module):
    """
    Position-wise two-layer Feed-Forward Network with expansion ratio 4x.
    """
    def __init__(self, d_model: int, d_ff: int, dropout: float = 0.1):
        super().__init__()
        self.linear1 = nn.Linear(d_model, d_ff)
        self.linear2 = nn.Linear(d_ff, d_model)
        self.dropout = nn.Dropout(dropout)
        self.activation = nn.GELU()

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        return self.linear2(self.dropout(self.activation(self.linear1(x))))


class TransformerEncoderBlock(nn.Module):
    """
    Pre-LN Transformer Encoder Block.
    """
    def __init__(self, d_model: int, num_heads: int, d_ff: int, dropout: float = 0.1):
        super().__init__()
        self.norm1 = nn.LayerNorm(d_model)
        self.attn = MultiHeadAttention(d_model, num_heads, dropout=dropout)
        
        self.norm2 = nn.LayerNorm(d_model)
        self.ffn = PositionwiseFeedForward(d_model, d_ff, dropout=dropout)
        self.dropout = nn.Dropout(dropout)

    def forward(self, x: torch.Tensor, mask: torch.Tensor = None) -> torch.Tensor:
        # Pre-LN Self-Attention Sublayer with residual
        norm_x1 = self.norm1(x)
        attn_out, _ = self.attn(norm_x1, norm_x1, norm_x1, mask=mask)
        x = x + self.dropout(attn_out)
        
        # Pre-LN Feed-Forward Sublayer with residual
        norm_x2 = self.norm2(x)
        ffn_out = self.ffn(norm_x2)
        x = x + self.dropout(ffn_out)
        
        return x


if __name__ == "__main__":
    block = TransformerEncoderBlock(d_model=256, num_heads=4, d_ff=1024)
    x = torch.randn(2, 20, 256)
    out = block(x)
    print("Encoder Block Output shape:", out.shape)
```

---

### 15.5 Fine-Tuning BERT for Text Classification with HuggingFace
```python
import torch
from torch.utils.data import DataLoader, Dataset
from transformers import AutoTokenizer, AutoModelForSequenceClassification
from torch.optim import AdamW
from transformers import get_linear_schedule_with_warmup

class SimpleTextDataset(Dataset):
    def __init__(self, texts, labels, tokenizer, max_length=128):
        self.encodings = tokenizer(
            texts,
            truncation=True,
            padding="max_length",
            max_length=max_length,
            return_tensors="pt"
        )
        self.labels = torch.tensor(labels, dtype=torch.long)

    def __len__(self):
        return len(self.labels)

    def __getitem__(self, idx):
        item = {key: val[idx] for key, val in self.encodings.items()}
        item['labels'] = self.labels[idx]
        return item


def train_bert_classifier():
    # Synthetic dataset for demonstration
    texts = [
        "The film was absolutely phenomenal and moving.",
        "Terrible acting, wasted two hours of my life.",
        "A brilliant narrative exploring deep philosophical dilemmas.",
        "Boring plot with predictable and flat characters."
    ]
    labels = [1, 0, 1, 0]
    
    model_name = "bert-base-uncased"
    tokenizer = AutoTokenizer.from_pretrained(model_name)
    model = AutoModelForSequenceClassification.from_pretrained(model_name, num_labels=2)
    
    dataset = SimpleTextDataset(texts, labels, tokenizer)
    dataloader = DataLoader(dataset, batch_size=2, shuffle=True)
    
    optimizer = AdamW(model.parameters(), lr=2e-5, weight_decay=0.01)
    total_steps = len(dataloader) * 2
    scheduler = get_linear_schedule_with_warmup(optimizer, num_warmup_steps=1, num_training_steps=total_steps)
    
    device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
    model.to(device)
    model.train()
    
    for epoch in range(2):
        total_loss = 0.0
        for batch in dataloader:
            optimizer.zero_grad()
            input_ids = batch['input_ids'].to(device)
            attention_mask = batch['attention_mask'].to(device)
            b_labels = batch['labels'].to(device)
            
            outputs = model(input_ids=input_ids, attention_mask=attention_mask, labels=b_labels)
            loss = outputs.loss
            loss.backward()
            
            torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
            optimizer.step()
            scheduler.step()
            total_loss += loss.item()
            
        print(f"Epoch {epoch+1} Complete. Mean Loss: {total_loss / len(dataloader):.4f}")


if __name__ == "__main__":
    # Ready for execution with transformers installed
    print("BERT fine-tuning pipeline initialized.")
```

---

### 15.6 GPT-2 Autoregressive Text Generation Pipeline
```python
import torch
from transformers import AutoTokenizer, AutoModelForCausalLM

def run_gpt2_generation(prompt_text: str, max_new_tokens: int = 40):
    model_name = "gpt2"
    tokenizer = AutoTokenizer.from_pretrained(model_name)
    model = AutoModelForCausalLM.from_pretrained(model_name)
    
    device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
    model.to(device)
    model.eval()
    
    inputs = tokenizer(prompt_text, return_tensors="pt").to(device)
    
    with torch.no_grad():
        output_tokens = model.generate(
            **inputs,
            max_new_tokens=max_new_tokens,
            do_sample=True,
            top_k=50,
            top_p=0.95,
            temperature=0.8,
            pad_token_id=tokenizer.eos_token_id
        )
        
    generated_text = tokenizer.decode(output_tokens[0], skip_special_tokens=True)
    return generated_text


if __name__ == "__main__":
    prompt = "The fundamental principle of self-attention in artificial intelligence is"
    print("Prompt:", prompt)
    # generated = run_gpt2_generation(prompt)
    # print("Generated:", generated)
    print("GPT-2 generation pipeline ready.")
```
