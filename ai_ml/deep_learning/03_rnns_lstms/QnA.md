# Module 03: Recurrent Neural Networks and LSTMs - Questions and Answers

---

### Q1: What is the vanishing gradient problem in RNNs and why do LSTMs solve it?

#### Answer
In a vanilla Recurrent Neural Network (RNN), computing gradients of the loss $\mathcal{L}_T$ at time step $T$ with respect to the hidden state $h_k$ at an earlier time step $k$ requires expanding the chain rule across all intermediate time steps:

$$\frac{\partial \mathcal{L}_T}{\partial h_k} = \frac{\partial \mathcal{L}_T}{\partial h_T} \prod_{j=k+1}^{T} \frac{\partial h_j}{\partial h_{j-1}} = \frac{\partial \mathcal{L}_T}{\partial h_T} \prod_{j=k+1}^{T} \left( \text{diag}(1 - \tanh^2(a_j)) \cdot W_h^T \right)$$

This product involves $T - k$ repeated matrix multiplications by the recurrent weight matrix $W_h^T$ and the derivative of the $\tanh$ activation function (which is strictly bounded in $(0, 1]$ and often $\ll 1$ in practice). If the largest eigenvalue $\lambda_{\max}$ of $W_h$ is less than 1, or if activations saturate, the norm of the gradient shrinks exponentially:

$$\left\| \frac{\partial \mathcal{L}_T}{\partial h_k} \right\| \le c \cdot (\lambda_{\max} \cdot \gamma)^{T - k} \xrightarrow{T - k \to \infty} 0$$

As a result, the network cannot propagate error signals back to tokens occurring more than 5 to 10 steps in the past, rendering it incapable of learning long-term dependencies.

The Long Short-Term Memory (LSTM) network eliminates this problem through its **cell state ($C_t$)**. The cell state update equation is strictly additive:

$$C_t = f_t \odot C_{t-1} + i_t \odot \tilde{C}_t$$

Taking the partial derivative of $C_t$ with respect to $C_{t-1}$ yields:

$$\frac{\partial C_t}{\partial C_{t-1}} = f_t + \left( \frac{\partial f_t}{\partial C_{t-1}} \odot C_{t-1} + \frac{\partial i_t}{\partial C_{t-1}} \odot \tilde{C}_t + i_t \odot \frac{\partial \tilde{C}_t}{\partial C_{t-1}} \right)$$

Across multiple time steps, the gradient propagation across the cell state conveyor belt is:

$$\frac{\partial C_T}{\partial C_k} \approx \prod_{j=k+1}^{T} f_j$$

Unlike vanilla RNNs, there is no repeated matrix multiplication by a recurrent weight matrix $W_h^T$. If the forget gates are open ($f_j \approx 1$), **the gradient flows backward across hundreds of time steps with essentially zero attenuation**.

```python
import torch
import torch.nn as nn

# Comparing gradient persistence between Vanilla RNN and LSTM
seq_len = 50
vanilla_rnn = nn.RNN(input_size=10, hidden_size=32, batch_first=True)
lstm = nn.LSTM(input_size=10, hidden_size=32, batch_first=True)

# Create input requiring tracking gradients at step 0
x_rnn = torch.randn(1, seq_len, 10, requires_grad=True)
x_lstm = torch.randn(1, seq_len, 10, requires_grad=True)

out_rnn, _ = vanilla_rnn(x_rnn)
out_lstm, _ = lstm(x_lstm)

# Compute loss strictly from the final time step
loss_rnn = out_rnn[:, -1, :].sum()
loss_lstm = out_lstm[:, -1, :].sum()

loss_rnn.backward()
loss_lstm.backward()

# Gradient norm reaching the very first time step (t=0)
grad_norm_rnn_t0 = x_rnn.grad[:, 0, :].norm().item()
grad_norm_lstm_t0 = x_lstm.grad[:, 0, :].norm().item()

print(f"Gradient at step 0 (Vanilla RNN): {grad_norm_rnn_t0:.8e}")
print(f"Gradient at step 0 (LSTM):        {grad_norm_lstm_t0:.8e}")
print(f"LSTM preserves gradient significantly better over {seq_len} steps.")
```

---

### Q2: Explain each gate in an LSTM — what does each one do?

#### Answer
An LSTM replaces the simple recurrent unit with a memory block containing a long-term **cell state ($C_t$)**, an exposed **hidden state ($h_t$)**, and four interactive gating mechanisms parameterized by learnable weight matrices:

1. **The Forget Gate ($f_t$)**:
   Computes a scalar between 0 and 1 for each element in the cell state using a sigmoid activation:
   $$f_t = \sigma(W_f \cdot [h_{t-1}, x_t] + b_f)$$
   *Function*: Decides what information from the previous cell state $C_{t-1}$ is outdated and must be forgotten. If $f_t = 0$, the historical information in that channel is wiped out; if $f_t = 1$, it is completely preserved.

2. **The Input Gate ($i_t$)**:
   Computes an update coefficient between 0 and 1:
   $$i_t = \sigma(W_i \cdot [h_{t-1}, x_t] + b_i)$$
   *Function*: Regulates which dimensions of the candidate update should be written into the long-term cell state.

3. **The Candidate Cell State ($\tilde{C}_t$)**:
   Generates newly extracted candidate information squashed into $(-1, 1)$ via hyperbolic tangent:
   $$\tilde{C}_t = \tanh(W_c \cdot [h_{t-1}, x_t] + b_c)$$
   *Function*: Represents the newly formulated factual concepts extracted from current input $x_t$ and immediate context $h_{t-1}$.

4. **The Cell State Update ($C_t$)**:
   Combines previous memory and new candidate information via linear element-wise operations:
   $$C_t = f_t \odot C_{t-1} + i_t \odot \tilde{C}_t$$

5. **The Output Gate ($o_t$) and Hidden State ($h_t$)**:
   $$o_t = \sigma(W_o \cdot [h_{t-1}, x_t] + b_o)$$
   $$h_t = o_t \odot \tanh(C_t)$$
   *Function*: Controls what subset of the long-term memory $C_t$ should be emitted into the external hidden state $h_t$ at time step $t$ for task predictions and passing to the next step.

```python
import torch

def manual_lstm_cell_step(x_t, h_prev, c_prev, W_ih, W_hh, b_ih, b_hh):
    """
    Computes a single forward step of an LSTM cell explicitly.
    Weight shapes: (4 * hidden_dim, input_dim) and (4 * hidden_dim, hidden_dim)
    """
    gates = (torch.matmul(x_t, W_ih.t()) + b_ih) + (torch.matmul(h_prev, W_hh.t()) + b_hh)
    
    # Split into 4 chunks: i, f, g (candidate), o
    i_gate, f_gate, g_gate, o_gate = gates.chunk(4, dim=-1)
    
    i_t = torch.sigmoid(i_gate)
    f_t = torch.sigmoid(f_gate)
    c_cand = torch.tanh(g_gate)
    o_t = torch.sigmoid(o_gate)
    
    c_next = f_t * c_prev + i_t * c_cand
    h_next = o_t * torch.tanh(c_next)
    
    return h_next, c_next

# Verification with PyTorch dimensions
batch_size, in_d, hid_d = 2, 4, 8
x = torch.randn(batch_size, in_d)
h0 = torch.zeros(batch_size, hid_d)
c0 = torch.zeros(batch_size, hid_d)

w_ih = torch.randn(4 * hid_d, in_d)
w_hh = torch.randn(4 * hid_d, hid_d)
b_ih = torch.zeros(4 * hid_d)
b_hh = torch.zeros(4 * hid_d)

h1, c1 = manual_lstm_cell_step(x, h0, c0, w_ih, w_hh, b_ih, b_hh)
print(f"h_1 shape: {h1.shape}, c_1 shape: {c1.shape}")
```

---

### Q3: What is the difference between GRU and LSTM? When would you prefer GRU?

#### Answer
The Gated Recurrent Unit (GRU) is a streamlined variant of the LSTM introduced by Cho et al. (2014). The differences encompass internal state representation, gating mechanisms, and parameter complexity:

1. **Internal State**: An LSTM maintains two distinct state vectors: the cell state $C_t$ (long-term memory) and the hidden state $h_t$ (short-term output). A GRU maintains strictly **a single hidden state $h_t$**, merging long-term and short-term representations.
2. **Number and Coupling of Gates**: An LSTM has four gates ($f_t, i_t, \tilde{C}_t, o_t$). A GRU has only two explicit control gates: the **Reset Gate ($r_t$)** (which decides how to combine the new input with previous memory) and the **Update Gate ($z_t$)** (which controls memory retention). The GRU couples retention and replacement via $(1 - z_t) \odot h_{t-1} + z_t \odot \tilde{h}_t$, eliminating the separate forget and input gates.
3. **Parameter Footprint**: A GRU has $3 \times (d \cdot h + h^2 + h)$ parameters compared to $4 \times (d \cdot h + h^2 + h)$ for an LSTM—a **25% reduction in parameter count**.

**When to Prefer GRU**:
- **Smaller Training Datasets**: With fewer parameters, GRUs are less prone to overfitting on small or noisy datasets.
- **Constrained Compute / Low Latency**: Faster forward and backward passes make GRUs preferable on edge devices, microcontrollers, and real-time streaming services.
- **Empirically Equivalent Performance**: On short to medium sequence tasks (e.g., sequences under 100-200 steps), GRU accuracy is typically on par with LSTM.

**When to Prefer LSTM**:
- Sequences with very long temporal spans (> 500 steps) or tasks that require distinct persistent counting/tracking over long horizons (where an isolated, unexposed cell state is advantageous).

```python
import torch
import torch.nn as nn

d_in, d_hid = 64, 128

lstm_layer = nn.LSTM(input_size=d_in, hidden_size=d_hid, batch_first=True)
gru_layer = nn.GRU(input_size=d_in, hidden_size=d_hid, batch_first=True)

lstm_params = sum(p.numel() for p in lstm_layer.parameters())
gru_params = sum(p.numel() for p in gru_layer.parameters())

print(f"LSTM Parameters: {lstm_params:,}")
print(f"GRU Parameters:  {gru_params:,}")
print(f"Parameter Ratio (GRU / LSTM): {gru_params / lstm_params:.2f} (Exactly 75%)")
```

---

### Q4: What is Backpropagation Through Time (BPTT)?

#### Answer
Backpropagation Through Time (BPTT) is the mathematical application of the generalized backpropagation algorithm to an unrolled recurrent computational graph. When an RNN processes an input sequence $(x_1, x_2, \dots, x_T)$, the recurrent loop is conceptually unfolded across $T$ distinct time steps, creating a feedforward network with $T$ successive layers where all layers share the exact same parameter matrices ($W_x, W_h, W_y$).

**The Computational Flow of BPTT**:
1. **Forward Pass**: Sequences are propagated forward in temporal sequence from $t=1$ to $t=T$, caching intermediate hidden states $h_t$ and pre-activations $a_t$. The total scalar loss is accumulated across time steps:
   $$\mathcal{L} = \sum_{t=1}^{T} \mathcal{L}_t(y_t, \hat{y}_t)$$
2. **Backward Pass**: Error gradients are propagated backward from step $T$ down to step 1. Because the weight matrix $W_h$ participates in every step, the total gradient of $\mathcal{L}$ with respect to $W_h$ is the sum of gradients contributed at each time step:
   $$\frac{\partial \mathcal{L}}{\partial W_h} = \sum_{t=1}^{T} \frac{\partial \mathcal{L}_t}{\partial W_h} = \sum_{t=1}^{T} \sum_{k=1}^{t} \frac{\partial \mathcal{L}_t}{\partial h_t} \frac{\partial h_t}{\partial h_k} \frac{\partial^+ h_k}{\partial W_h}$$
3. **Parameter Update**: The accumulated gradients across all time steps are used by the optimizer to update $W_h$.

```python
import torch

# Explicit demonstration of BPTT gradient accumulation
steps = 5
h_dim = 2
x_dim = 2

# Recurrent weight requiring gradient
W_h = torch.tensor([[0.5, -0.2], [0.1, 0.4]], requires_grad=True)
W_x = torch.tensor([[0.3, 0.1], [-0.1, 0.2]])

h = torch.zeros(1, h_dim)
h_history = [h]

# Forward Pass unrolled through time
for t in range(steps):
    x_t = torch.ones(1, x_dim) * (t + 1)
    h = torch.tanh(h @ W_h.t() + x_t @ W_x.t())
    h_history.append(h)

# Loss defined at final step T
loss = (h_history[-1] ** 2).sum()

# Backward pass through time
loss.backward()

print("BPTT gradient dL/dW_h successfully computed:")
print(W_h.grad)
```

---

### Q5: How does the encoder-decoder bottleneck problem arise in seq2seq models?

#### Answer
In classical sequence-to-sequence models (such as the original models of Sutskever et al., 2014 and Cho et al., 2014), the architecture is divided into two distinct sub-networks:
1. **The Encoder**: Reads the variable-length source sequence $(x_1, x_2, \dots, x_{T_x})$ step-by-step and updates its hidden state until reaching the final token $x_{T_x}$.
2. **The Bottleneck**: The terminal hidden state $h_{T_x}$ is assigned as the **fixed context vector $c$**:
   $$c = h_{T_x}$$
3. **The Decoder**: Initializes its hidden state from $c$ and emits the target sequence $(y_1, y_2, \dots, y_{T_y})$.

**Why the Bottleneck Fails**:
This topology forces an entire paragraph, sentence, or document containing arbitrarily many semantic ideas, syntactic subtleties, and numerical entities to be compressed into a single static vector of fixed dimensional size (e.g., 512 or 1024 floats).

As the input sequence length exceeds 20 to 30 words:
- The earliest tokens in the source sequence suffer from severe information degradation because their signal has undergone dozens of non-linear compressions through the encoder recurrence.
- The fixed vector $c$ lacks the capacity to store complex, multi-clause relational structures.
- Empirical BLEU scores on machine translation drop dramatically as sentence lengths grow beyond 25 tokens.

```python
import torch
import torch.nn as nn

class BottleneckSeq2Seq(nn.Module):
    """Demonstrates classical seq2seq bottleneck without attention."""
    def __init__(self, vocab_sz: int, embed_sz: int, hidden_sz: int):
        super().__init__()
        self.embedding = nn.Embedding(vocab_sz, embed_sz)
        self.encoder = nn.LSTM(embed_sz, hidden_sz, batch_first=True)
        self.decoder = nn.LSTM(embed_sz, hidden_sz, batch_first=True)
        self.classifier = nn.Linear(hidden_sz, vocab_sz)

    def forward(self, src_tokens, tgt_tokens):
        # 1. Encode full source sequence
        _, (h_final, c_final) = self.encoder(self.embedding(src_tokens))
        
        # 2. Bottleneck: Only the final hidden state (h_final, c_final) is passed!
        # All intermediate encoder outputs are discarded.
        dec_out, _ = self.decoder(self.embedding(tgt_tokens), (h_final, c_final))
        return self.classifier(dec_out)

model = BottleneckSeq2Seq(vocab_sz=100, embed_sz=16, hidden_sz=32)
src = torch.randint(0, 100, (2, 40))  # 40-token long sequence
tgt = torch.randint(0, 100, (2, 10))
print(f"Output passing through single static bottleneck: {model(src, tgt).shape}")
```

---

### Q6: What is Bahdanau attention and how does it solve the bottleneck problem?

#### Answer
Bahdanau, Cho, and Bengio (2014) solved the encoder-decoder bottleneck problem by introducing a dynamic alignment mechanism. Instead of discarding intermediate encoder hidden states and relying on a single static terminal vector $c = h_{T_x}$, the decoder has access to **all intermediate encoder representations $\bar{h}_1, \dots, \bar{h}_{T_x}$**.

At each decoding time step $t$, the decoder generates a custom, dynamic context vector $c_t$ through a three-step process:

1. **Alignment Scores**: Compute an additive compatibility score between the current decoder state $s_{t-1}$ and each source encoder state $\bar{h}_s$:
   $$e_{t, s} = v_a^T \tanh(W_a s_{t-1} + U_a \bar{h}_s)$$
   where $v_a, W_a, U_a$ are learnable projection parameters.
2. **Softmax Normalization**: Transform scores into a probability distribution over source positions:
   $$\alpha_{t, s} = \frac{\exp(e_{t, s})}{\sum_{k=1}^{T_x} \exp(e_{t, k})}$$
   The weight $\alpha_{t, s}$ indicates how much the model attends to source token $s$ when producing target token $t$.
3. **Dynamic Context Aggregation**: Compute $c_t$ as the weighted sum of encoder hidden states:
   $$c_t = \sum_{s=1}^{T_x} \alpha_{t, s} \bar{h}_s$$

**How It Solves the Bottleneck**:
The model is no longer forced to compress the entire sentence into one vector. If the input sentence contains 80 tokens, all 80 states remain directly accessible in memory. When translating the 5th word, the decoder directs its attention probability $\alpha_{t, s}$ to the relevant source words, maintaining high translation quality regardless of sequence length.

```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class BahdanauScore(nn.Module):
    def __init__(self, dec_dim: int, enc_dim: int, attn_dim: int):
        super().__init__()
        self.W_dec = nn.Linear(dec_dim, attn_dim, bias=False)
        self.W_enc = nn.Linear(enc_dim, attn_dim, bias=False)
        self.v = nn.Linear(attn_dim, 1, bias=False)

    def forward(self, dec_state: torch.Tensor, enc_states: torch.Tensor):
        # dec_state: (Batch, Dec_Dim)
        # enc_states: (Batch, Src_Len, Enc_Dim)
        score = self.v(torch.tanh(self.W_dec(dec_state).unsqueeze(1) + self.W_enc(enc_states))).squeeze(2)
        attn_weights = F.softmax(score, dim=1)  # (Batch, Src_Len)
        # Dynamic context vector: weighted sum
        context = torch.bmm(attn_weights.unsqueeze(1), enc_states).squeeze(1)
        return context, attn_weights

enc_out = torch.randn(2, 20, 64)  # 20 source tokens
dec_hidden = torch.randn(2, 32)
attn = BahdanauScore(dec_dim=32, enc_dim=64, attn_dim=32)
ctx, weights = attn(dec_hidden, enc_out)
print(f"Context vector shape: {ctx.shape} (Matches encoder feature depth)")
print(f"Weights sum per sequence: {weights.sum(dim=1)}")  # Exactly 1.0
```

---

### Q7: What is teacher forcing in sequence models and what is its drawback?

#### Answer
In autoregressive sequence generation tasks (such as language translation, text summarization, or time series forecasting), the model emits predictions step-by-step, where the input token at step $t$ depends on what was generated at step $t-1$.

**Teacher Forcing** is a training strategy where, instead of feeding the model's own predicted token $\hat{y}_{t-1}$ as input to the next step, **the ground-truth target token $y_{t-1}^*$ is explicitly supplied as the input**:

$$h_t = \text{RNN}(y_{t-1}^*, h_{t-1}) \quad [\text{Teacher Forcing}]$$
$$\text{vs. } h_t = \text{RNN}(\hat{y}_{t-1}, h_{t-1}) \quad [\text{Free Running}]$$

**Advantages of Teacher Forcing**:
- Prevents early catastrophic divergence during training. If an untrained model makes an error at step 1, feeding its own erroneous prediction would compound errors across the sequence, stalling gradient updates.
- Enables parallel cross-entropy computation across all target time steps during training.

**The Major Drawback: Exposure Bias**:
During inference, ground-truth labels do not exist; the model must consume its own predictions ($\hat{y}_{t-1}$). Because the model was conditioned exclusively on perfect ground-truth inputs during training, it is brittle when encountering its own imperfect predictions. A single slight error at inference time nudges the hidden state into an unfamiliar region of latent space, causing errors to compound rapidly down the remainder of the sequence.

**Solution: Scheduled Sampling**:
Bengio et al. proposed scheduled sampling: during training, randomly choose ground truth with probability $\epsilon$ and model prediction with probability $1 - \epsilon$, decaying $\epsilon$ across epochs.

```python
import torch
import random

def decode_step_with_scheduled_sampling(model_cell, input_emb, hidden, ground_truth_emb, teacher_forcing_ratio):
    """Demonstrates scheduled sampling selection during training."""
    # Compute next state
    hidden = model_cell(input_emb, hidden)
    predicted_logits = torch.randn(1, 100)  # Simulated output
    predicted_id = predicted_logits.argmax(dim=-1)
    
    # Scheduled sampling decision
    use_teacher = random.random() < teacher_forcing_ratio
    next_input = ground_truth_emb if use_teacher else torch.randn(1, 16)
    
    return hidden, next_input, use_teacher

# Testing scheduled sampling transitions
tf_ratio = 0.5
cell = torch.nn.GRUCell(16, 32)
h = torch.zeros(1, 32)
gt = torch.randn(1, 16)
inp = torch.randn(1, 16)

h, next_inp, used_tf = decode_step_with_scheduled_sampling(cell, inp, h, gt, tf_ratio)
print(f"Step executed. Used Teacher Forcing: {used_tf}")
```

---

### Q8: How do you handle variable-length sequences in PyTorch?

#### Answer
In real-world NLP and temporal data, sentences and recording durations vary widely in length. To process sequences in mini-batches on GPUs, tensors must have uniform dimensions.

A naive approach pads shorter sequences with zeros to match the longest sequence in the batch:
```
Batch tensor shape: (batch_size, max_seq_len, feature_dim)
```
However, standard recurrent layers running over padded positions waste substantial GPU compute. More dangerously, the final hidden state extracted from the end of the sequence will be corrupted by the trailing zero padding rather than reflecting the final actual token.

**The Idiomatic PyTorch Solution: Packed Sequences**:
PyTorch provides `pack_padded_sequence` and `pad_packed_sequence`:
1. Sequences are padded and sorted in descending order of actual length (or `enforce_sorted=False` is set).
2. `pack_padded_sequence` flattens the padded tensor into a continuous 1D buffer that skips all padding steps, maintaining a `batch_sizes` tracking vector.
3. The recurrent layer executes matrix multiplications strictly across active tokens, saving computational cycles.
4. `pad_packed_sequence` unrolls the packed representation back into a padded tensor, or the final hidden states are extracted accurately.

```python
import torch
import torch.nn as nn
from torch.nn.utils.rnn import pack_padded_sequence, pad_packed_sequence

# Batch of 3 sequences with actual lengths 4, 3, and 1
padded_inputs = torch.tensor([
    [[1.0], [2.0], [3.0], [4.0]],  # Length 4
    [[5.0], [6.0], [7.0], [0.0]],  # Length 3 (padded 1 zero)
    [[8.0], [0.0], [0.0], [0.0]]   # Length 1 (padded 3 zeros)
])
actual_lengths = torch.tensor([4, 3, 1])

lstm = nn.LSTM(input_size=1, hidden_size=2, batch_first=True)

# 1. Pack padded sequence
packed_in = pack_padded_sequence(padded_inputs, actual_lengths, batch_first=True, enforce_sorted=False)

# 2. Forward through LSTM (skips zero padding calculations)
packed_out, (h_n, c_n) = lstm(packed_in)

# 3. Unpack back to standard padded representation
unpacked_out, lengths_out = pad_packed_sequence(packed_out, batch_first=True)

print(f"Unpacked Output Tensor Shape: {unpacked_out.shape}")
print(f"Final Hidden State Shape:     {h_n.shape} (accurately extracted without pad corruption)")
```

---

### Q9: What is the difference between a stateful and stateless LSTM?

#### Answer
The difference between stateful and stateless LSTMs lies in whether the internal recurrent states (hidden state $h$ and cell state $C$) are persisted or reset between consecutive mini-batches:

- **Stateless LSTM (Default in PyTorch)**:
  At the beginning of every training and evaluation mini-batch, the hidden and cell states are re-initialized to zeros:
  $$(h_0, C_0) = (\mathbf{0}, \mathbf{0})$$
  Each sequence in the batch is assumed to be an independent entity (e.g., separate independent movie reviews). There is no temporal dependency carried over from batch $B_k$ to batch $B_{k+1}$.
- **Stateful LSTM**:
  The terminal states $(h_T, C_T)$ from batch $B_k$ are preserved and explicitly passed as the initial states $(h_0, C_0)$ for batch $B_{k+1}$:
  $$(h_0^{(k+1)}, C_0^{(k+1)}) = (h_T^{(k)}, C_T^{(k)})$$

**When to Use Stateful LSTMs**:
Stateful LSTMs are critical in continuous long-horizon time series (such as financial tick data, continuous electrical grid monitoring, or infinite audio streaming), where an ongoing signal is chunked into consecutive sequential windows due to memory limits. To preserve statefulness in PyTorch, state tensors must be explicitly detached (`h.detach()`) before passing to the next batch to prevent backpropagation graphs from growing indefinitely across batches.

```python
import torch
import torch.nn as nn

class StatefulLSTMTracker:
    def __init__(self, in_dim: int, hid_dim: int):
        self.lstm = nn.LSTM(in_dim, hid_dim, batch_first=True)
        self.state = None  # Holds (h, c) across batches

    def process_continuous_batch(self, x_batch: torch.Tensor):
        if self.state is None:
            # First batch initializes zero states
            out, self.state = self.lstm(x_batch)
        else:
            # Crucial: Detach state to prevent memory leaks across batch boundaries
            h, c = self.state
            detached_state = (h.detach(), c.detach())
            out, self.state = self.lstm(x_batch, detached_state)
            
        return out

tracker = StatefulLSTMTracker(in_dim=4, hid_dim=8)
batch1 = torch.randn(1, 10, 4)
batch2 = torch.randn(1, 10, 4)  # Consecutive continuation of batch 1

out1 = tracker.process_continuous_batch(batch1)
out2 = tracker.process_continuous_batch(batch2)
print("Batch 2 processed seamlessly using terminal state from Batch 1.")
```

---

### Q10: What is temperature in text generation and how does it affect output?

#### Answer
In autoregressive text and character generation models, the network emits unnormalized output scores (logits $z_i \in \mathbb{R}$) for each vocabulary token at every step. Temperature scaling $T > 0$ divides the raw logits before they are converted into a probability distribution via softmax:

$$P(c_i) = \frac{\exp(z_i / T)}{\sum_{j=1}^{|V|} \exp(z_j / T)}$$

**Mathematical and Behavioral Effects of Temperature**:
1. **Low Temperature ($T \to 0$, e.g., $T = 0.2$)**:
   Dividing logits by a fraction scales their differences: a logit that is slightly larger than others becomes dominant. The softmax distribution approaches a one-hot distribution, behaving like greedy argmax decoding. Output is grammatically precise, conservative, and low-entropy, but prone to repetitive loops.
2. **Standard Temperature ($T = 1.0$)**:
   The model samples directly according to its true learned training distribution.
3. **High Temperature ($T > 1.0$, e.g., $T = 1.5$)**:
   Dividing logits by a number greater than 1 compresses the differences between scores. The probability distribution flattens toward a uniform distribution. Sampling becomes diverse and creative, introducing rare words and unconventional stylistic combinations, but increases the rate of typographic errors and incoherent text.

```python
import torch
import torch.nn.functional as F

logits = torch.tensor([2.0, 1.0, 0.5, -1.0])

for temp in [0.2, 1.0, 2.0]:
    probs = F.softmax(logits / temp, dim=-1)
    print(f"Temperature {temp:3.1f} -> Probs: {probs.numpy().round(4).tolist()}")

# Temperature 0.2 concentrates 99% probability on the top logit
# Temperature 2.0 spreads probabilities evenly across all tokens
```

---

### Q11: How does bidirectional LSTM work and when can't you use it?

#### Answer
A Bidirectional LSTM processes sequential inputs concurrently using two separate hidden recurrent layers operating in opposite directions:
1. **Forward Path ($\vec{h}_t$)**: Processes inputs in chronological order from $t = 1$ to $t = T$:
   $$\vec{h}_t = \text{LSTM}_{\text{fwd}}(x_t, \vec{h}_{t-1})$$
2. **Backward Path ($\overleftarrow{h}_t$)**: Processes inputs in reverse chronological order from $t = T$ down to $t = 1$:
   $$\overleftarrow{h}_t = \text{LSTM}_{\text{bwd}}(x_t, \overleftarrow{h}_{t+1})$$

At each time step $t$, the two states are combined (typically concatenated along the channel axis):
$$h_t = [\vec{h}_t \,;\, \overleftarrow{h}_t] \in \mathbb{R}^{2h}$$
This allows $h_t$ to encode both preceding historical context ($x_1 \dots x_{t-1}$) and upcoming future context ($x_{t+1} \dots x_T$) simultaneously. For example, resolving whether the word "bank" refers to a riverbank or a financial institution depends on surrounding words from both directions.

**When You CANNOT Use a Bidirectional LSTM**:
Bidirectional LSTMs **cannot be used for causal, autoregressive generation** (such as autoregressive language modeling, real-time speech synthesis, or online streaming sensor forecasting). During causal generation at time step $t$, future tokens $x_{t+1} \dots x_T$ do not yet exist. A backward recurrent pass would require access to future tokens that are yet to be generated, violating temporal causality.

```python
import torch
import torch.nn as nn

# Bidirectional LSTM definition
bilstm = nn.LSTM(input_size=16, hidden_size=32, batch_first=True, bidirectional=True)
x = torch.randn(4, 10, 16)  # Batch of 4, sequence length 10

out, (h_n, c_n) = bilstm(x)

print(f"Input Shape:        {x.shape}")
print(f"Output State Shape: {out.shape} (Hidden dimension doubled: 32 * 2 = 64)")
print(f"h_n Shape:          {h_n.shape} (2 directions, 4 batch, 32 hidden)")
```

---

### Q12: What is gradient clipping and when is it needed?

#### Answer
In recurrent neural networks, Backpropagation Through Time computes gradients via repeated matrix multiplications across unrolled time steps:

$$\frac{\partial \mathcal{L}}{\partial h_0} \propto \prod_{t=1}^{T} W_h^T$$

If the spectral radius (largest eigenvalue) of $W_h$ exceeds 1, or if loss landscapes contain steep valleys, the norm of the gradient can grow exponentially with sequence length $T$. This produces **exploding gradients**, where parameter updates take massive steps, causing arithmetic overflow (NaNs), weight corruption, and training failure.

**Gradient Clipping** is an optimization stabilization technique introduced by Pascanu et al. (2013). Instead of allowing unbounded gradient steps, it rescales the parameter gradient vector whenever its total Euclidean ($L_2$) norm exceeds a predefined threshold $c$:

$$\mathbf{g} \leftarrow \begin{cases} \mathbf{g} & \text{if } \|\mathbf{g}\|_2 \le c \\ c \cdot \frac{\mathbf{g}}{\|\mathbf{g}\|_2} & \text{if } \|\mathbf{g}\|_2 > c \end{cases}$$

**Key Properties**:
- Gradient clipping **preserves the direction** of the gradient vector in parameter space, altering only its magnitude.
- It is applied immediately after `loss.backward()` and immediately before `optimizer.step()`.
- Standard threshold values for $c$ range between $0.5$ and $5.0$.

```python
import torch
import torch.nn as nn

# Simulating an explosive gradient
model = nn.Linear(10, 1)
# Artificially inject massive gradients
for p in model.parameters():
    p.grad = torch.randn_like(p) * 50.0

initial_norm = nn.utils.clip_grad_norm_(model.parameters(), max_norm=float('inf'))
print(f"Original Gradient Norm: {initial_norm:.2f}")

# Clip gradients to max norm of 1.0
clipped_norm = nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
final_norm = torch.norm(torch.stack([torch.norm(p.grad) for p in model.parameters()]))
print(f"Clipped Gradient Norm:  {final_norm:.2f} (Restricted strictly to <= 1.0)")
```

---

### Q13: What are the differences between many-to-one, one-to-many, and many-to-many RNN architectures?

#### Answer
Recurrent neural networks are categorized into distinct topologies depending on whether inputs and outputs are individual vectors or sequences:

1. **Many-to-One (Sequence Classification)**:
   - *Structure*: Receives a variable-length sequence of inputs $(x_1, x_2, \dots, x_T)$ and emits a single output vector $\hat{y}$ at the final step $T$.
   - *Mechanism*: Intermediate hidden states are updated recurrently; only the terminal hidden state $h_T$ is fed to the classification/regression layer.
   - *Applications*: Text sentiment analysis, document topic categorization, video action recognition.
2. **One-to-Many (Sequence Generation)**:
   - *Structure*: Receives a single static input vector $x$ and generates a variable-length sequence of outputs $(\hat{y}_1, \dots, \hat{y}_T)$.
   - *Mechanism*: The input initializes the recurrent hidden state or is passed at every step, and the model unrolls autoregressively.
   - *Applications*: Image captioning (input = image feature vector, output = caption), music generation.
3. **Many-to-Many Synchronous (Token-Level Labeling)**:
   - *Structure*: Input length equals output length ($T_x = T_y$). Emits a prediction at every time step.
   - *Applications*: Part-of-Speech tagging, Named Entity Recognition (NER), frame-by-frame video segmentation.
4. **Many-to-Many Asynchronous (Encoder-Decoder / Seq2Seq)**:
   - *Structure*: Input length does not need to equal output length ($T_x \neq T_y$).
   - *Applications*: Machine translation, automated speech recognition, text summarization.

```python
import torch
import torch.nn as nn

class TopologiesDemo(nn.Module):
    def __init__(self, in_d=8, hid_d=16, num_cls=3):
        super().__init__()
        self.rnn = nn.LSTM(in_d, hid_d, batch_first=True)
        self.head = nn.Linear(hid_d, num_cls)

    def many_to_one(self, x):
        # x: (Batch, Seq_Len, In_D) -> return single prediction
        out, (hn, cn) = self.rnn(x)
        return self.head(out[:, -1, :])  # Shape: (Batch, Num_Cls)

    def many_to_many_sync(self, x):
        # x: (Batch, Seq_Len, In_D) -> return prediction per time step
        out, _ = self.rnn(x)
        return self.head(out)  # Shape: (Batch, Seq_Len, Num_Cls)

demo = TopologiesDemo()
x = torch.randn(2, 5, 8)
print(f"Many-to-One Output Shape:       {demo.many_to_one(x).shape}")       # (2, 3)
print(f"Many-to-Many Sync Output Shape: {demo.many_to_many_sync(x).shape}") # (2, 5, 3)
```

---

### Q14: How do you apply dropout in an LSTM properly?

#### Answer
Applying dropout to recurrent neural networks requires careful consideration. In standard feedforward layers, dropout randomly zeroes out activations independently with probability $p$. However, naively zeroing activations across recurrent connections disrupts the network's internal memory: if an element in $h_t$ is randomly zeroed out at every step, long-term memory is erased, preventing the network from retaining information across time.

**Proper Dropout Application in LSTMs**:
1. **Inter-Layer Dropout**:
   Standard PyTorch `nn.LSTM(..., num_layers=L, dropout=p)` applies dropout **only between successive vertical layers** (e.g., between the output of Layer 1 and the input of Layer 2). It applies zero dropout along the horizontal temporal recurrence within a layer, preserving memory propagation. Note: for a single-layer LSTM (`num_layers=1`), PyTorch's `dropout` argument has no effect.
2. **Variational Recurrent Dropout (Gal & Ghahramani, 2016)**:
   To regularize horizontal recurrent connections without destroying memory, variational dropout samples a single binary dropout mask at the start of the sequence ($t=1$) and **locks that identical mask across all time steps $t=2 \dots T$**. This simulates dropping specific neuron units entirely during that forward pass rather than randomly perturbing activations at each step.

```python
import torch
import torch.nn as nn

# Proper multi-layer LSTM dropout setup
num_layers = 2
dropout_prob = 0.3

# PyTorch applies dropout between layer 1 and layer 2
lstm = nn.LSTM(
    input_size=32,
    hidden_size=64,
    num_layers=num_layers,
    dropout=dropout_prob,
    batch_first=True
)

# Adding dropout before the final classification head
head = nn.Sequential(
    nn.Dropout(p=dropout_prob),
    nn.Linear(64, 2)
)

x = torch.randn(4, 10, 32)
out, (h_n, _) = lstm(x)
# Extract final layer hidden state
logits = head(h_n[-1])
print(f"Logits computed with proper inter-layer and head dropout: {logits.shape}")
```

---

### Q15: Why have Transformers largely replaced RNNs for NLP tasks?

#### Answer
While LSTMs and GRUs dominated Natural Language Processing from 2014 to 2017, the Transformer architecture (Vaswani et al., 2017) has largely supplanted them across modern NLP. This shift was driven by three fundamental architectural properties:

1. **Parallel Training vs. Sequential Bottleneck**:
   Recurrent networks are inherently sequential: the hidden state $h_t$ cannot be computed until $h_{t-1}$ is fully calculated. This creates an $O(T)$ sequential dependency, preventing the parallelization of training across sequence length on modern GPU tensor cores. In contrast, Transformers process all tokens simultaneously using matrix-matrix multiplications ($Q K^T$), with an execution depth of $O(1)$. This allows Transformers to train on massive web-scale corpora (hundreds of billions of tokens) within realistic timeframes.
2. **Path Length for Information Propagation**:
   In an RNN, information from token 1 must pass through $T$ recurrent transitions to reach token $T$. Even with LSTM gates, memory degrades over hundreds of tokens. In a Transformer, self-attention computes direct pairwise interactions between all positions, giving information a path length of $O(1)$ regardless of distance.
3. **Scaling Laws**:
   Empirical scaling studies demonstrate that Transformer performance scales predictably with increased parameter counts, dataset sizes, and training compute, whereas recurrent models tend to hit performance plateaus earlier.

*Where Recurrent Architectures Still Excel*:
Recurrent models maintain an $O(1)$ constant memory footprint and $O(1)$ compute cost per token during inference, whereas standard Transformers require accumulating an expanding Key-Value (KV) cache of size $O(T)$. For continuous real-time streaming, low-power edge devices, and resource-constrained microcontrollers, recurrent and modern state-space architectures (e.g., Mamba) remain compelling choices.

```python
import time
import torch
import torch.nn as nn

# Comparing execution parallelism: LSTM vs Self-Attention
batch_size, seq_len, dim = 32, 256, 128

lstm = nn.LSTM(dim, dim, batch_first=True)
mha = nn.MultiheadAttention(embed_dim=dim, num_heads=4, batch_first=True)
x = torch.randn(batch_size, seq_len, dim)

# Multi-head attention processes all tokens in parallel
start = time.time()
attn_out, _ = mha(x, x, x)
print(f"Self-Attention parallel execution: {x.shape} -> {attn_out.shape}")

# LSTM must iterate sequentially through time steps internally
out_lstm, _ = lstm(x)
print(f"LSTM sequential execution:         {x.shape} -> {out_lstm.shape}")
```
