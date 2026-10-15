# Recurrent Neural Networks and LSTMs Cheatsheet

## 1. Recurrent Architecture Topologies

| Topology | Input Dimensions | Output Dimensions | Typical Applications |
| :--- | :--- | :--- | :--- |
| **One-to-One** | $(B, D)$ | $(B, C)$ | Standard classification / regression (MLP) |
| **One-to-Many** | $(B, D)$ | $(B, T_y, C)$ | Image captioning, music generation |
| **Many-to-One** | $(B, T_x, D)$ | $(B, C)$ | Sentiment classification, document classification, action recognition |
| **Many-to-Many (Sync)** | $(B, T, D)$ | $(B, T, C)$ | Part-of-speech tagging, NER, video frame segmentation |
| **Many-to-Many (Seq2Seq)** | $(B, T_x, D)$ | $(B, T_y, C)$ | Machine translation, dialogue systems, abstractive summarization |

---

## 2. LSTM and GRU Mathematical Gate Formulations

```
LSTM Gate System:
Forget Gate:     f_t = sigmoid(W_f * [h_{t-1}, x_t] + b_f)
Input Gate:      i_t = sigmoid(W_i * [h_{t-1}, x_t] + b_i)
Candidate State: ~C_t = tanh(W_c * [h_{t-1}, x_t] + b_c)
Cell Update:     C_t = f_t (elem_mult) C_{t-1} + i_t (elem_mult) ~C_t
Output Gate:     o_t = sigmoid(W_o * [h_{t-1}, x_t] + b_o)
Hidden State:    h_t = o_t (elem_mult) tanh(C_t)

GRU Gate System:
Reset Gate:      r_t = sigmoid(W_r * [h_{t-1}, x_t] + b_r)
Update Gate:     z_t = sigmoid(W_z * [h_{t-1}, x_t] + b_z)
Candidate State: ~h_t = tanh(W_h * [r_t (elem_mult) h_{t-1}, x_t] + b_h)
Hidden State:    h_t = (1 - z_t) (elem_mult) h_{t-1} + z_t (elem_mult) ~h_t
```

---

## 3. Architectural Comparison: LSTM vs. GRU vs. RNN vs. Transformer

| Dimension | Vanilla RNN | LSTM | GRU | Transformer |
| :--- | :--- | :--- | :--- | :--- |
| **Hidden States** | 1 ($h_t$) | 2 ($h_t, C_t$) | 1 ($h_t$) | None (KV cache) |
| **Gate Count** | 0 | 4 | 2 | None |
| **Parameter Scale** | $1 \times (d \cdot h + h^2)$ | $4 \times (d \cdot h + h^2)$ | $3 \times (d \cdot h + h^2)$ | $4 \times d_{model}^2 + 2 \times d_{ffn} d$ |
| **Training Execution** | Sequential $O(T)$ | Sequential $O(T)$ | Sequential $O(T)$ | Fully Parallel $O(1)$ |
| **Inference Memory** | $O(h)$ | $O(h)$ | $O(h)$ | $O(T \cdot d)$ (KV Cache) |
| **Max Dependency** | < 10 steps | 100 - 500 steps | 50 - 250 steps | Thousands of tokens |

---

## 4. PyTorch Recurrent API Quick Reference

```python
import torch
import torch.nn as nn
from torch.nn.utils.rnn import pack_padded_sequence, pad_packed_sequence

# 1. Multi-Layer Bidirectional LSTM
lstm = nn.LSTM(
    input_size=64, hidden_size=128, num_layers=2,
    batch_first=True, bidirectional=True, dropout=0.3
)
# Forward pass: inputs shape (batch_size, seq_len, input_size)
out, (h_n, c_n) = lstm(x)
# out: (B, T, 256) | h_n: (2 layers * 2 dir = 4, B, 128)

# 2. Variable-length PackedSequence
packed = pack_padded_sequence(x, lengths.cpu(), batch_first=True, enforce_sorted=False)
packed_out, (h_n, c_n) = lstm(packed)
unpacked_out, out_lengths = pad_packed_sequence(packed_out, batch_first=True)

# 3. Gradient Norm Clipping (Applied before optimizer.step())
torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
```

---

## 5. Sequence Modeling Task Types and Objective Functions

| Problem Category | Input Format | Target Label | Loss Function | Metric |
| :--- | :--- | :--- | :--- | :--- |
| **Sentiment Analysis** | Word token IDs | Scalar class $\{0, 1\}$ | `nn.CrossEntropyLoss()` | Accuracy / F1-Score |
| **Time Series (1-Step)** | Sensor floats $(T, D)$ | Next float $(1, D)$ | `nn.MSELoss()` / `nn.L1Loss()` | RMSE / MAE / MAPE |
| **Time Series (Horizon)** | Lookback $(L, D)$ | Forecast $(H, D)$ | `nn.MSELoss()` / Huber | WAPE / MASE |
| **Language Modeling** | Character/Token IDs | Shifted IDs ($t+1$) | `nn.CrossEntropyLoss()` | Perplexity (PPL) |
| **Seq2Seq Translation** | Source sequence | Target sequence | `nn.CrossEntropyLoss(ignore_index=pad)` | BLEU / ROUGE |
