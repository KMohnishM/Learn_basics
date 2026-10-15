# Questions and Answers: Transformers and Modern Sequence Architectures

This document provides rigorous, mathematically and architecturally detailed technical answers to 15 core questions in Transformer design, training dynamics, and contemporary large language model architectures.

---

### Question 1: Explain scaled dot-product attention — why scale by sqrt(d_k)?

#### Answer:
Scaled dot-product attention maps a set of query vectors against a set of key vectors to produce a dynamic weighting distribution applied across value vectors. Formally, for queries $Q \in \mathbb{R}^{N \times d_k}$, keys $K \in \mathbb{R}^{M \times d_k}$, and values $V \in \mathbb{R}^{M \times d_v}$:

$$\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{Q K^T}{\sqrt{d_k}}\right) V$$

The scaling factor $1 / \sqrt{d_k}$ is essential for preserving gradient flow through the softmax function. Consider the scalar dot product between two independent $d_k$-dimensional vectors $q$ and $k$ whose components are identically and independently distributed (i.i.d.) random variables with mean 0 and unit variance 1:

$$\mathbb{E}[q_i] = 0, \quad \text{Var}(q_i) = 1, \quad \mathbb{E}[k_i] = 0, \quad \text{Var}(k_i) = 1$$

The resulting dot product $z = \sum_{i=1}^{d_k} q_i k_i$ has mean $\mathbb{E}[z] = 0$ and variance $\text{Var}(z) = \sum_{i=1}^{d_k} \text{Var}(q_i k_i) = d_k$. The standard deviation is therefore $\sqrt{d_k}$. For large projection dimensions (such as $d_k = 64$ or $128$), the dot products grow substantially in absolute magnitude. 

When input magnitudes to the softmax function are large, the exponential terms $e^{z_i}$ cause the output distribution to become extremely peaky (approximating an argmax one-hot vector). In these saturated regions, the Jacobian matrix of the softmax function approaches zero:

$$\frac{\partial \text{softmax}(z)_i}{\partial z_j} = \text{softmax}(z)_i (\delta_{ij} - \text{softmax}(z)_j) \approx 0$$

Consequently, gradients vanishingly approach zero during backward error propagation, halting parameter updates in the projection layers. Dividing by $\sqrt{d_k}$ scales the variance of the logits back to 1.0, ensuring stable gradients regardless of embedding dimension.

```python
import torch
import torch.nn.functional as F

d_k = 128
q = torch.randn(1, 10, d_k)
k = torch.randn(1, 10, d_k)

# Unscaled dot product: variance scales with d_k
unscaled_logits = torch.matmul(q, k.transpose(-2, -1))
print("Unscaled variance:", unscaled_logits.var().item())  # ~128.0

# Scaled dot product: variance remains ~1.0
scaled_logits = unscaled_logits / (d_k ** 0.5)
print("Scaled variance:", scaled_logits.var().item())      # ~1.0
```

---

### Question 2: What is multi-head attention and why is having multiple heads better than one large attention?

#### Answer:
Multi-Head Attention (MHA) linearly projects Queries, Keys, and Values into $h$ distinct lower-dimensional representation subspaces before executing scaled dot-product attention in parallel:

$$\text{head}_i = \text{Attention}(Q W_i^Q, K W_i^K, V W_i^V)$$

$$\text{MultiHead}(Q, K, V) = \text{Concat}(\text{head}_1, \dots, \text{head}_h) W^O$$

Where $W_i^Q \in \mathbb{R}^{d_{\text{model}} \times d_k}$, $W_i^K \in \mathbb{R}^{d_{\text{model}} \times d_k}$, $W_i^V \in \mathbb{R}^{d_{\text{model}} \times d_v}$, and $W^O \in \mathbb{R}^{h d_v \times d_{\text{model}}}$. In practice, $d_k = d_v = d_{\text{model}} / h$.

Having multiple heads is fundamentally superior to a single monolithic attention head of dimension $d_{\text{model}}$ for several theoretical and empirical reasons:

1. Subspace Diversity: A single attention head produces a single distribution of attention weights over the sequence, forcing an averaging compromise. If a token must simultaneously attend to syntactic modifiers, coreferent antecedents, and neighboring punctuation, a single distribution blurs these distinct relations. Multi-head attention allows individual heads to specialize in distinct semantic, syntactic, and positional subspaces.
2. Ensemble-like Expressive Capacity: Empirical analyses of trained transformers demonstrate clear functional division of labor across heads: some heads track immediate lexical neighbors, others track syntactic verbs and direct objects, others resolve pronouns across long distances, and others track delimiter tokens (`[SEP]`, periods).
3. Parameter and Computational Parity: Because the dimension per head is scaled down to $d_{\text{model}} / h$, the total parameter count and floating-point operation (FLOP) count of Multi-Head Attention are mathematically identical to a single attention head operating on full $d_{\text{model}}$ vectors ($h \times O(N^2 (d/h)) = O(N^2 d)$). Multi-head attention maximizes expressivity without incurring computational overhead.

```python
import torch
import torch.nn as nn

d_model, num_heads = 512, 8
d_k = d_model // num_heads

# Single packed projection matrix for all heads
q_proj = nn.Linear(d_model, d_model, bias=False)
x = torch.randn(2, 16, d_model)

# Project and reshape into 8 distinct subspace streams
proj = q_proj(x)
q_heads = proj.view(2, 16, num_heads, d_k).transpose(1, 2)
print("Parallel head projection tensor shape:", q_heads.shape)  # (2, 8, 16, 64)
```

---

### Question 3: What is the difference between BERT and GPT architecturally and in pretraining objectives?

#### Answer:
BERT and GPT represent the two divergent branches of Transformer evolution: Encoder-only bidirectional representation learning versus Decoder-only causal autoregressive modeling.

1. Architectural Topology:
- BERT (Devlin et al., 2018) is an Encoder-only model. Every token in every layer can attend bidirectionally to all other tokens in the sequence (both left and right context simultaneously). Self-attention matrices are unmasked.
- GPT (Radford et al., 2018) is a Decoder-only model. Token representations are strictly causal: token $t$ is only allowed to attend to tokens at indices $\le t$. An upper-triangular causal attention mask ($-\infty$) prevents lookahead bias.

2. Pretraining Objectives:
- BERT utilizes Masked Language Modeling (MLM) and Next Sentence Prediction (NSP). In MLM, 15% of tokens are corrupted (80% `[MASK]`, 10% random, 10% unchanged), and the model is trained with cross-entropy to reconstruct original identities. Because the objective is reconstruction, BERT excels at discriminative feature extraction (classification, named entity recognition, extractive question answering), but cannot naturally generate fluent sequential text.
- GPT utilizes Causal Language Modeling (CLM): maximizing the log-likelihood of predicting token $x_t$ given prefix $x_{<t}$:

$$\mathcal{L}_{\text{CLM}} = \sum_{t=1}^T \log P(x_t \mid x_1, \dots, x_{t-1})$$

This autoregressive objective trains the model as a generative density estimator, enabling open-ended text synthesis, in-context zero/few-shot learning, and chain-of-thought reasoning.

```python
# Causal mask in GPT vs Bidirectional attention in BERT
seq_len = 4
bert_mask = torch.zeros(seq_len, seq_len)  # Full bidirectional visibility
gpt_mask = torch.triu(torch.full((seq_len, seq_len), float('-inf')), diagonal=1)

print("BERT Attention Mask:\n", bert_mask)
print("GPT Causal Mask:\n", gpt_mask)
```

---

### Question 4: How does positional encoding work and what is the advantage of RoPE over sinusoidal?

#### Answer:
Because self-attention is permutation-equivariant ($\text{Attention}(PX) = P \text{Attention}(X)$ for any permutation matrix $P$), the architecture has no inherent awareness of sequence order without explicit positional signals.

1. Sinusoidal Positional Encoding (Vaswani et al., 2017):
Injects absolute positions by adding deterministic sinusoidal waves directly to the token embeddings:

$$PE_{(pos, 2i)} = \sin\left(\frac{pos}{10000^{2i/d}}\right), \quad PE_{(pos, 2i+1)} = \cos\left(\frac{pos}{10000^{2i/d}}\right)$$

While sinusoidal encodings provide continuous coordinates and theoretically allow relative shifts via linear rotation matrices, they are absolute additive embeddings that distort the semantic embedding space.

2. Rotary Position Embedding (RoPE; Su et al., 2021):
RoPE encodes relative positions multiplicatively by rotating Query and Key vectors in the 2D complex plane. Given a 2D chunk of a query vector $q = (q_1, q_2)^T$ at position $m$, it is transformed by orthogonal rotation matrix $R_{\theta, m}$:

$$R_{\theta, m} q = \begin{bmatrix} \cos(m\theta) & -\sin(m\theta) \\ \sin(m\theta) & \cos(m\theta) \end{bmatrix} \begin{bmatrix} q_1 \\ q_2 \end{bmatrix}$$

Advantages of RoPE over Sinusoidal:
- Explicit Relative Geometry: The inner product $\langle R_{\theta, m} q, R_{\theta, n} k \rangle$ simplifies mathematically to a function solely of the relative distance $(m - n)$, decaying gracefully as distance increases.
- Unpolluted Value Vectors: RoPE applies strictly to Queries and Keys, leaving Value vectors unperturbed, preserving pure semantic content.
- Context Extrapolation: RoPE enables context window extension through frequency interpolation techniques (e.g., YaRN, Positional Interpolation) without retraining from scratch.

```python
import torch

def apply_rotary_emb(x: torch.Tensor, pos: int, theta: float = 10000.0) -> torch.Tensor:
    # 2D toy demonstration of RoPE rotation
    dim = x.shape[-1]
    freq = 1.0 / (theta ** (torch.arange(0, dim, 2).float() / dim))
    m_theta = pos * freq
    cos_m = torch.cos(m_theta)
    sin_m = torch.sin(m_theta)
    
    x1, x2 = x[..., 0::2], x[..., 1::2]
    rotated_x1 = x1 * cos_m - x2 * sin_m
    rotated_x2 = x1 * sin_m + x2 * cos_m
    return torch.stack([rotated_x1, rotated_x2], dim=-1).flatten(-2)
```

---

### Question 5: What is causal masking in the decoder and why is it necessary?

#### Answer:
Causal masking (also called autoregressive or lookahead masking) is an upper-triangular masking operation applied to self-attention logits in decoder blocks to prevent tokens at position $i$ from attending to tokens at future positions $j > i$.

In autoregressive language generation, tokens are emitted sequentially: the probability distribution of token $t$ is strictly conditioned on the historical context $y_1, \dots, y_{t-1}$. During model training, target sequences are processed in parallel using teacher forcing to achieve computational throughput on GPUs. Without a causal mask, token $t$ could attend to token $t+1$ during the training forward pass, causing catastrophic label leakage: the model would merely learn an identity copying function rather than learning to predict subsequent tokens.

Mathematically, given attention logits $S = \frac{QK^T}{\sqrt{d_k}} \in \mathbb{R}^{N \times N}$, the causal mask matrix $M \in \mathbb{R}^{N \times N}$ is defined as:

$$M_{i, j} = \begin{cases} 0 & \text{if } j \le i \\ -\infty & \text{if } j > i \end{cases}$$

The masked logits become $\tilde{S} = S + M$. When softmax is evaluated:

$$\text{softmax}(\tilde{S})_{i, j} = \frac{\exp(S_{i, j} + M_{i, j})}{\sum_{k=1}^N \exp(S_{i, k} + M_{i, k})}$$

For any position where $j > i$, $\exp(-\infty) = 0$, guaranteeing that future attention weights are strictly zero.

```python
import torch
import torch.nn.functional as F

seq_len = 4
logits = torch.randn(seq_len, seq_len)
causal_mask = torch.triu(torch.full((seq_len, seq_len), float('-inf')), diagonal=1)

masked_logits = logits + causal_mask
attn_weights = F.softmax(masked_logits, dim=-1)
print("Causal Attention Weights Matrix:\n", attn_weights)
# Upper triangular elements are guaranteed to be 0.0
```

---

### Question 6: What is the quadratic complexity problem in self-attention and how does FlashAttention address it?

#### Answer:
Self-attention requires computing the pairwise affinity between every query and every key:

$$\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{Q K^T}{\sqrt{d_k}}\right) V$$

Given an input sequence of length $N$ and hidden dimension $d$, the matrix multiplication $Q K^T$ produces an intermediate tensor of shape $(N \times N)$. This requires $O(N^2 d)$ arithmetic operations and $O(N^2)$ memory storage per attention head. For long sequences (e.g., $N = 32,768$ or $131,072$), materializing this $(N \times N)$ tensor in GPU High Bandwidth Memory (HBM) consumes tens to hundreds of gigabytes of VRAM and causes high memory-traffic latency.

FlashAttention (Dao et al., 2022) addresses this not by approximating attention, but by restructuring execution around GPU memory hierarchy:
1. GPU Memory Disparity: Modern GPUs have large, high-latency HBM (~2 TB/s bandwidth) and small, ultra-fast on-chip SRAM (~19 TB/s bandwidth). Standard attention constantly reads and writes intermediate $(N \times N)$ matrices to HBM, making it memory-bandwidth bound.
2. Tiling & Online Softmax: FlashAttention loads sub-blocks (tiles) of $Q, K, V$ into fast SRAM. It computes partial dot products and leverages the online softmax formulation:

$$m = \max(m_1, m_2), \quad d = d_1 e^{m_1 - m} + d_2 e^{m_2 - m}$$

This allows tracking the running softmax normalization factor incrementally without ever instantiating the full $(N \times N)$ matrix in HBM.
3. Kernel Fusion: The entire scaled dot-product attention calculation (matrix multiply, scale, mask, online softmax, value reduction) executes in a single fused GPU kernel. This yields a $2\times$ to $4\times$ wall-clock speedup and reduces memory footprint from $O(N^2)$ to $O(N)$.

```python
# Conceptual tiling logic of FlashAttention
import torch

def block_online_softmax_update(m_prev, d_prev, out_prev, scores_tile, v_tile):
    m_curr = torch.max(scores_tile, dim=-1, keepdim=True).values
    m_new = torch.maximum(m_prev, m_curr)
    
    # Rescale historical denominator and tile exponent
    alpha = torch.exp(m_prev - m_new)
    p_tile = torch.exp(scores_tile - m_new)
    
    d_new = d_prev * alpha + p_tile.sum(dim=-1, keepdim=True)
    out_new = (out_prev * d_prev * alpha + torch.matmul(p_tile, v_tile)) / d_new
    return m_new, d_new, out_new
```

---

### Question 7: What is the difference between pre-LN and post-LN transformer architectures?

#### Answer:
Pre-LN and Post-LN refer to the placement of Layer Normalization relative to the residual addition in Transformer blocks.

1. Post-LN (Original Transformer, Vaswani 2017):
$$x^{(l+1)} = \text{LayerNorm}\left(x^{(l)} + \text{SubLayer}(x^{(l)})\right)$$
In Post-LN, normalization is applied to the combined sum of the identity branch and the sub-layer output. 
- Mathematical Consequence: As activations propagate through $L$ layers, gradients flowing through the residual connections are repeatedly multiplied by the normalization Jacobian. Near the output layer, gradients are large, but they degrade rapidly in early layers.
- Optimization Instability: Post-LN cannot be trained with large learning rates from step zero; it strictly requires a delicate learning rate warm-up phase to avoid immediate gradient explosion/divergence.

2. Pre-LN (Modern Transformer Standard, Radford 2019, Touvron 2023):
$$x^{(l+1)} = x^{(l)} + \text{SubLayer}\left(\text{LayerNorm}(x^{(l)})\right)$$
In Pre-LN, normalization is applied to the input of each sublayer *before* the multi-head attention or feed-forward transformation.
- Mathematical Consequence: The identity path $x^{(l)}$ is preserved in an unnormalized, pristine state from layer 0 to layer $L$. By the fundamental property of residual networks:

$$\frac{\partial x^{(L)}}{\partial x^{(l)}} = I + \sum_{k=l}^{L-1} \frac{\partial \text{SubLayer}}{\partial x^{(k)}}$$

Gradients flow directly and unimpeded across all layers.
- Empirical Benefit: Pre-LN models train reliably with larger learning rates, eliminate the strict requirement for warm-up phases, and enable stable convergence when scaling to hundreds of stacked layers.

```python
import torch
import torch.nn as nn

class PostLNBlock(nn.Module):
    def __init__(self, d_model):
        super().__init__()
        self.norm = nn.LayerNorm(d_model)
        self.linear = nn.Linear(d_model, d_model)
    def forward(self, x):
        return self.norm(x + self.linear(x))  # Post-LN: Norm after residual

class PreLNBlock(nn.Module):
    def __init__(self, d_model):
        super().__init__()
        self.norm = nn.LayerNorm(d_model)
        self.linear = nn.Linear(d_model, d_model)
    def forward(self, x):
        return x + self.linear(self.norm(x))  # Pre-LN: Norm before sublayer
```

---

### Question 8: How does ViT differ from CNNs and why does it need more data?

#### Answer:
Vision Transformers (ViT; Dosovitskiy et al., 2020) and Convolutional Neural Networks (CNNs; LeCun 1989, He 2016) represent fundamentally contrasting philosophies regarding architectural inductive biases in visual processing.

1. Inductive Bias Differences:
- CNNs possess strong, hardcoded inductive biases:
  - Locality: Neurons have small localized receptive fields ($3 \times 3$ or $5 \times 5$), enforcing the assumption that adjacent pixels share high mutual information.
  - Translation Equivariance: Weight sharing across sliding kernels guarantees that shifting an object in pixel space translates the corresponding feature map without altering its structural response ($f(g(x)) = g(f(x))$).
- ViT possesses virtually zero 2D spatial inductive bias:
  - Images are split into non-overlapping patches ($16 \times 16$), flattened, and projected linearly into 1D token embeddings.
  - Full self-attention operates across all patches globally from Layer 1. The model must *learn* spatial proximity, 2D coordinates, and hierarchical structure entirely from raw data via position embeddings and self-attention weights.

2. Why ViT Requires More Data:
Because ViT does not have hardcoded assumptions of 2D geometry, it must learn spatial geometry from empirical statistical associations. When trained on moderate-sized datasets (e.g., ImageNet-1K with 1.3M images), ViT significantly underfits or overfits compared to ResNet architectures of comparable capacity. However, when pretrained on massive-scale corpora (e.g., ImageNet-21k with 14M images or JFT-300M), ViT's high capacity and lack of restrictive inductive biases allow it to break through the representation ceiling of CNNs, achieving superior accuracy and transferability.

```python
import torch
import torch.nn as nn

# ViT Patch Projection: Transforming 2D spatial patches into 1D sequence tokens
class PatchEmbed(nn.Module):
    def __init__(self, img_size=224, patch_size=16, in_channels=3, embed_dim=768):
        super().__init__()
        self.num_patches = (img_size // patch_size) ** 2
        # Convolution with kernel_size = stride = patch_size acts as linear projection
        self.proj = nn.Conv2d(in_channels, embed_dim, kernel_size=patch_size, stride=patch_size)
        
    def forward(self, x):
        # (B, C, H, W) -> (B, embed_dim, num_patches_h, num_patches_w) -> (B, num_patches, embed_dim)
        return self.proj(x).flatten(2).transpose(1, 2)

pe = PatchEmbed()
img = torch.randn(2, 3, 224, 224)
tokens = pe(img)
print("ViT Patch sequence tokens shape:", tokens.shape)  # (2, 196, 768)
```

---

### Question 9: What is KV Cache and why is it critical for LLM inference?

#### Answer:
The Key-Value (KV) Cache is an inference-time memory optimization technique for autoregressive decoder architectures (such as GPT, LLaMA, and Mistral) that prevents redundant recomputation of past key and value projections during token generation.

In autoregressive generation, tokens are emitted sequentially:
$$\hat{y}_t = \arg\max P(y_t \mid y_1, \dots, y_{t-1})$$

In standard self-attention, token $t$ attends to all previous tokens $1, \dots, t-1$. Notice that:
- The representations of past tokens $y_1, \dots, y_{t-1}$ are completely static and deterministic; their historical Query, Key, and Value vectors do not change when new token $y_t$ is generated.
- When generating token $t$, the only new Query vector needed is $q_t$. This single query must take the dot product with the Keys of all tokens $1, \dots, t$, and weight the Values of all tokens $1, \dots, t$.

Without a KV Cache:
At step $t$, the entire sequence of length $t$ must be passed through all linear projections and attention layers, resulting in an algorithmic complexity of $\sum_{t=1}^T O(t^2) = O(T^3)$ FLOPs to generate $T$ tokens.

With a KV Cache:
The Key and Value tensors for historical tokens $1, \dots, t-1$ are retained in GPU VRAM across all layers. At step $t$, the model processes only the single newly generated token $y_t$, computes its single $q_t, k_t, v_t$, appends $k_t$ and $v_t$ to the cache, and performs attention against the accumulated cache. This drops the computational complexity per step from $O(t)$ to $O(1)$, reducing total generation complexity from $O(T^3)$ to $O(T^2)$.

```python
import torch

# Conceptual KV Cache step during generation
def inference_step_with_kv_cache(q_t, k_t, v_t, k_cache, v_cache):
    # Append newest key and value to historical cache
    new_k_cache = torch.cat([k_cache, k_t], dim=1) if k_cache is not None else k_t
    new_v_cache = torch.cat([v_cache, v_t], dim=1) if v_cache is not None else v_t
    
    # Compute attention between newest single query and all cached keys
    d_k = q_t.size(-1)
    scores = torch.matmul(q_t, new_k_cache.transpose(-2, -1)) / (d_k ** 0.5)
    attn_weights = torch.softmax(scores, dim=-1)
    out = torch.matmul(attn_weights, new_v_cache)
    return out, new_k_cache, new_v_cache
```

---

### Question 10: What is Grouped Query Attention (GQA) and what problem does it solve?

#### Answer:
Grouped Query Attention (GQA; Ainslie et al., 2023) is an attention topology that interpolates between standard Multi-Head Attention (MHA) and Multi-Query Attention (MQA) to reduce the memory bandwidth footprint of the KV Cache during autoregressive inference without sacrificing model quality.

1. The Memory Bandwidth Bottleneck:
During LLM inference with batch size $B$ and sequence length $N$, the KV Cache memory consumption scales as:

$$\text{Memory}_{\text{KV}} = 2 \times B \times N \times L \times H_{\text{kv}} \times d_{\text{head}} \times \text{bytes\_per\_element}$$

For an 8-billion parameter model with 32 layers, 32 heads, and $d=128$, serving 64 concurrent users at 4k context requires dozens of gigabytes solely for the KV Cache. More critically, every decoding step must stream this entire cache from GPU HBM to SRAM, causing GPU arithmetic units to stall waiting for memory.

2. Attention Topologies:
- Multi-Head Attention (MHA): $H_q = H_k = H_v = H$. Every query head has a dedicated key and value head. Excellent quality, but huge KV cache.
- Multi-Query Attention (MQA; Shazeer 2019): $H_q = H$, but $H_k = H_v = 1$. All query heads share a single key-value head. KV cache size drops by $H\times$, but model expressivity and fine-tuning stability degrade.
- Grouped Query Attention (GQA): Partitions $H_q$ query heads into $G$ groups, with each group sharing 1 key and 1 value head ($H_{\text{kv}} = G$). For example, LLaMA-3 8B uses 32 query heads and 8 KV heads ($G=8$, with 4 query heads per group).

GQA achieves an 80-90% reduction in KV cache memory and bandwidth pressure while maintaining task performance statistically indistinguishable from full MHA.

```python
import torch

def expand_gqa_keys_values(k_gqa, num_queries_per_group=4):
    # k_gqa shape: (Batch, Num_KV_Heads, Seq_Len, D_Head)
    # Broadcast/repeat across query heads in each group
    b, h_kv, t, d = k_gqa.shape
    k_expanded = k_gqa.repeat_interleave(num_queries_per_group, dim=1)
    # k_expanded shape: (Batch, Num_KV_Heads * 4, Seq_Len, D_Head)
    return k_expanded
```

---

### Question 11: How does T5's text-to-text framing unify NLP tasks?

#### Answer:
Before the introduction of the Text-to-Text Transfer Transformer (T5; Raffel et al., 2019), different NLP tasks required distinct task-specific architectural heads and output representations:
- Sequence classification (e.g., sentiment analysis) used a linear head over the `[CLS]` token emitting class logits.
- Token classification (e.g., Named Entity Recognition) required per-token classification heads.
- Span extraction (e.g., SQuAD question answering) required start-token and end-token regression heads.
- Machine translation and abstractive summarization required sequence-to-sequence decoders.

T5 unified all these disparate formulations into a single, standardized framework: every problem is cast as generating a textual output string conditioned on a textual input prompt string:
- Binary Classification: Input `"sst2 sentence: The acting was stellar."` $\rightarrow$ Target String `"positive"`.
- Regression: Input `"stsb sentence1: The cat ran. sentence2: A cat is running."` $\rightarrow$ Target String `"4.8"`.
- Translation: Input `"translate English to German: Good morning."` $\rightarrow$ Target String `"Guten Morgen."`.

Theoretical and Engineering Advantages:
1. Universal Loss and Architecture: A single encoder-decoder model trained with standard maximum likelihood cross-entropy loss over text tokens handles every task across NLP.
2. Cross-Task Transfer: Pretraining, multitask fine-tuning, and task transfer occur naturally within the same parameter space without replacing architectural heads.
3. Precursor to Modern Instruction Tuning: T5's text prompt prefixes (`"translate..."`, `"summarize..."`) served as the conceptual precursor to contemporary prompt engineering and instruction-following foundation models.

---

### Question 12: What is the difference between BPE and WordPiece tokenization?

#### Answer:
Byte-Pair Encoding (BPE; Sennrich et al., 2015) and WordPiece (Schuster & Nakajima, 2012; Devlin et al., 2018) are both subword tokenization algorithms designed to balance vocabulary size against sequence length while eliminating out-of-vocabulary (OOV) tokens, but they differ fundamentally in their merge selection criteria.

1. Byte-Pair Encoding (BPE):
- Mechanism: BPE is purely frequency-driven. It begins with a base vocabulary containing all individual characters (or raw bytes).
- Merge Criterion: In each iteration, it counts the absolute co-occurrence frequency of all adjacent symbol pairs across the entire text corpus and merges the single pair $(c_i, c_j)$ that has the highest raw frequency:

$$\text{Pair}_{\text{merge}} = \arg\max_{(u, v)} \text{Count}(u, v)$$

- Deterministic and Bottom-Up: BPE greedily merges frequent character n-grams. Used in GPT-2, GPT-3, GPT-4 (Tiktoken), LLaMA, and RoBERTa.

2. WordPiece:
- Mechanism: WordPiece is likelihood-driven. It builds vocabulary iteratively to maximize the likelihood of the training data according to a statistical unigram language model.
- Merge Criterion: Rather than selecting the most frequent raw pair, WordPiece merges the pair whose combination maximizes the mutual information / likelihood ratio:

$$\text{Score}(u, v) = \frac{\text{Count}(uv)}{\text{Count}(u) \times \text{Count}(v)}$$

This ratio penalizes pairs where individual components $u$ or $v$ are already extremely frequent on their own, unless they co-occur with disproportionate frequency.
- Boundary Marking: WordPiece explicitly marks subwords occurring within words using a special delimiter prefix (e.g., `##ing` in BERT).

```python
# Conceptual difference in scoring pairs
count_u = 100000   # "the"
count_v = 50000    # "ir"
count_uv = 45000   # "their"
score_wordpiece = count_uv / (count_u * count_v)  # 9e-6

count_x = 200      # "un"
count_y = 150      # "canny"
count_xy = 140     # "uncanny"
score_wordpiece_rare = count_xy / (count_x * count_y)  # 4.6e-3
# WordPiece prioritizes "uncanny" over "their" because of higher mutual information
```

---

### Question 13: What is span corruption in T5 and how does it differ from BERT's MLM?

#### Answer:
Span corruption is the self-supervised pretraining objective developed for T5 (Raffel et al., 2019) that refines the Masked Language Modeling (MLM) objective originally introduced in BERT.

1. BERT's Masked Language Modeling (MLM):
- BERT randomly selects 15% of all tokens independently across the input sequence.
- Each selected token is replaced with `[MASK]` (80%), a random token (10%), or preserved (10%).
- The model computes loss across the entire sequence length, predicting the masked tokens independently at each masked position:

$$\mathcal{L}_{\text{MLM}} = -\sum_{i \in \mathcal{M}} \log P(x_i \mid \tilde{X})$$

2. T5's Span Corruption:
- Instead of masking individual isolated tokens, T5 identifies contiguous spans of tokens (sampled from a Poisson distribution with an average span length of 3 tokens).
- In total, 15% of the input tokens are masked.
- Each contiguous corrupted span is replaced by a single unique sentinel token (`<extra_id_0>`, `<extra_id_1>`, `<extra_id_2>`, etc.).
- Crucially, the target sequence for the decoder consists solely of the sentinel tokens followed by the omitted tokens, terminated by a closing sentinel.

Why Span Corruption is Superior:
1. Computational Efficiency: In BERT MLM, the target sequence is the same length as the input. In T5, the target sequence contains only the corrupted spans (~15% of the input length), vastly accelerating decoder training.
2. Realistic Phrase Infilling: Masking multi-token spans forces the model to learn phrase-level syntax and semantic cohesion rather than predicting single words from immediate left-right context.

```
Example of Span Corruption:
Original Sentence:
"The quick brown fox jumps over the lazy dog in the park"

Corrupted Input to Encoder:
"The <extra_id_0> fox jumps <extra_id_1> dog in the park"

Target Output for Decoder:
"<extra_id_0> quick brown <extra_id_1> over the lazy <extra_id_2>"
```

---

### Question 14: How does cross-attention in the decoder work?

#### Answer:
Cross-attention (also known as encoder-decoder attention) is the mechanism within a Transformer decoder block that bridges the representations learned by the encoder with the sequence generation process of the decoder.

In an Encoder-Decoder model:
1. The Encoder processes the source sequence $X_{\text{src}} \in \mathbb{R}^{N_{\text{src}} \times d_{\text{model}}}$ through its layers, producing final hidden contextual representations $H_{\text{enc}} \in \mathbb{R}^{N_{\text{src}} \times d_{\text{model}}}$.
2. In the Decoder, each layer contains two successive attention sublayers:
   - Causal Self-Attention: Operates on target sequence tokens $Y_{<t}$ to establish dependencies within generated target text.
   - Cross-Attention: Takes the representations from the causal self-attention sublayer and conditions them on the encoder output $H_{\text{enc}}$.

Mathematical Formulation:
In the cross-attention layer:
- The Queries ($Q$) are linearly projected from the intermediate decoder state $Z_{\text{dec}} \in \mathbb{R}^{N_{\text{tgt}} \times d_{\text{model}}}$:

$$Q = Z_{\text{dec}} W^Q \in \mathbb{R}^{N_{\text{tgt}} \times d_k}$$

- The Keys ($K$) and Values ($V$) are linearly projected from the encoder memory $H_{\text{enc}} \in \mathbb{R}^{N_{\text{src}} \times d_{\text{model}}}$:

$$K = H_{\text{enc}} W^K \in \mathbb{R}^{N_{\text{src}} \times d_k}, \quad V = H_{\text{enc}} W^V \in \mathbb{R}^{N_{\text{src}} \times d_v}$$

The cross-attention output is computed as:

$$\text{CrossAttention}(Q, K, V) = \text{softmax}\left(\frac{Q K^T}{\sqrt{d_k}}\right) V$$

The attention score matrix has shape $(N_{\text{tgt}} \times N_{\text{src}})$. Each row corresponds to a target token querying all source tokens. Because the encoder sequence is already fully known, no causal mask is applied to cross-attention; target tokens can attend across the entire source sequence.

```python
import torch
import torch.nn.functional as F

N_tgt, N_src, d_model = 5, 12, 64
z_dec = torch.randn(1, N_tgt, d_model)  # From decoder masked self-attention
h_enc = torch.randn(1, N_src, d_model)  # From encoder final output

# Queries come from decoder; Keys and Values come from encoder
q = z_dec
k = h_enc
v = h_enc

scores = torch.matmul(q, k.transpose(-2, -1)) / (d_model ** 0.5)
cross_weights = F.softmax(scores, dim=-1)
out = torch.matmul(cross_weights, v)
print("Cross-attention weight matrix shape (N_tgt x N_src):", cross_weights.shape)
```

---

### Question 15: What is SwiGLU and why do modern LLMs prefer it over ReLU in FFN?

#### Answer:
SwiGLU (Swish Gated Linear Unit; Shazeer, 2020) is an activation and gating mechanism adopted in modern large language models (such as LLaMA, PaLM, Mistral, and Gemma) that replaces traditional non-linear activations (like ReLU or GELU) in the Position-Wise Feed-Forward Network.

1. Classical FFN Formulation (Vaswani et al., 2017):
$$\text{FFN}_{\text{ReLU}}(x) = \max(0, x W_1 + b_1) W_2 + b_2$$
A standard FFN consists of two linear projections where the intermediate dimension is expanded by $4\times$.

2. Gated Linear Units (GLU; Dauphin et al., 2016):
A GLU multiplies a linear projection of the input element-wise by a gating branch modulated by a non-linear activation:

$$\text{GLU}(x, W_1, W_3, b_1, b_3) = (x W_1 + b_1) \otimes \sigma(x W_3 + b_3)$$

3. SwiGLU Formulation:
SwiGLU uses the Swish activation function ($\text{Swish}_\beta(z) = z \cdot \text{sigmoid}(\beta z)$, also known as SiLU when $\beta=1$) as the gating function:

$$\text{SwiGLU}(x) = \left(\text{Swish}(x W_1) \otimes (x W_3)\right) W_2$$

Where $W_1, W_3 \in \mathbb{R}^{d_{\text{model}} \times d_{\text{ff}}}$ and $W_2 \in \mathbb{R}^{d_{\text{ff}} \times d_{\text{model}}}$.

Why Modern LLMs Prefer SwiGLU:
1. Dynamic Gating: Unlike static activations where an input coordinate either activates or deactivates based strictly on its own scalar sign, SwiGLU provides dynamic multiplicative gating: one projection pathway ($x W_3$) modulates the amplitude of the features passing through the non-linear pathway ($x W_1$).
2. Superior Gradient Behavior: Swish is smooth, non-monotonic, and retains non-zero gradients for slightly negative inputs, avoiding the "dying ReLU" problem while providing bounded negative values and unbounded positive values.
3. Empirical Superiority: Shazeer (2020) demonstrated consistent perplexity reductions across various parameter scales when using SwiGLU. To maintain identical parameter counts with standard 2-matrix FFNs, the hidden dimension $d_{\text{ff}}$ is typically scaled to $\approx \frac{8}{3} d_{\text{model}}$ rather than $4 d_{\text{model}}$.

```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class SwiGLUFFN(nn.Module):
    def __init__(self, d_model: int, d_ff: int):
        super().__init__()
        # W1 (gating), W3 (feature projection), W2 (output projection)
        self.w1 = nn.Linear(d_model, d_ff, bias=False)
        self.w3 = nn.Linear(d_model, d_ff, bias=False)
        self.w2 = nn.Linear(d_ff, d_model, bias=False)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        # SwiGLU: (SiLU(x @ W1) * (x @ W3)) @ W2
        return self.w2(F.silu(self.w1(x)) * self.w3(x))

ffn = SwiGLUFFN(d_model=512, d_ff=1376)
x = torch.randn(2, 16, 512)
print("SwiGLU output shape:", ffn(x).shape)
```
