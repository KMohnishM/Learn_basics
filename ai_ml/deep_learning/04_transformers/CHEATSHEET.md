# Transformers and Modern Sequence Architectures Quick Reference

---

## 1. Attention Formulas and Computational Complexity

| Operation | Mathematical Formulation | Output Shape | Time Complexity | Memory Complexity |
| :--- | :--- | :--- | :--- | :--- |
| Dot-Product Attention | $\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}} + M\right)V$ | $(B, N, d_v)$ | $O(N^2 \cdot d_k)$ | $O(N^2)$ |
| Multi-Head Attention | $\text{MHA}(Q, K, V) = \text{Concat}(\text{head}_1, \dots, \text{head}_h)W^O$ | $(B, N, d_{\text{model}})$ | $O(N^2 \cdot d_{\text{model}})$ | $O(h \cdot N^2)$ |
| Recurrent Step (LSTM) | $h_t = \sigma(W_x x_t + W_h h_{t-1} + b)$ | $(B, d_{\text{hidden}})$ | $O(N \cdot d^2)$ | $O(N \cdot d)$ |
| Convolutional Layer | $y_t = \sum_{\tau=0}^{k-1} W_\tau x_{t-\tau}$ | $(B, N, d_{\text{out}})$ | $O(k \cdot N \cdot d^2)$ | $O(N \cdot d)$ |

---

## 2. Model Paradigm Comparison: BERT vs GPT vs T5

| Dimension | BERT (Devlin et al., 2018) | GPT Family (Radford et al., 2018+) | T5 (Raffel et al., 2019) |
| :--- | :--- | :--- | :--- |
| Topology | Encoder-Only | Decoder-Only | Encoder-Decoder |
| Attention Visibility | Bidirectional (all-to-all) | Causal / Autoregressive (look-left) | Bidirectional (enc), Causal (dec) |
| Pretraining Task | Masked LM (MLM) + NSP | Next-Token Prediction (CLM) | Span Corruption with Sentinel Tokens |
| Primary Strength | NLU, Classification, NER | Open Generation, In-Context Few-Shot | Unified Text-to-Text Mapping |
| Typical Tokenizer | WordPiece (30,522 vocab) | Byte-level BPE (50,257 / 100k+ vocab)| SentencePiece Unigram (32,128 vocab) |

---

## 3. Positional Encoding Schemes

| Method | Formulation / Mechanism | Type | Relative Distance Awareness | Extrapolation Ability |
| :--- | :--- | :--- | :--- | :--- |
| Sinusoidal | $PE_{(pos, 2i)} = \sin(pos / 10000^{2i/d})$ | Absolute (Fixed Additive) | Weak (linear projection shift) | Moderate |
| Learned Embeddings | $E_{\text{pos}} \in \mathbb{R}^{N_{\max} \times d}$ | Absolute (Learned Additive) | None | Zero (fails beyond $N_{\max}$) |
| RoPE (Rotary) | $R_{\Theta, m} q$ (2D plane rotation) | Relative (Multiplicative on Q/K) | Strong (inner product decays) | High (with RoPE scaling) |
| ALiBi | Attention logits: $q_i k_j^T - m \cdot \|i - j\|$| Relative (Logit Bias) | Strong (direct linear penalty) | High (up to $8\times$ training length)|

---

## 4. Modern LLM Architectural Enhancements

| Component | Classical Transformer (2017) | Modern LLM Standard (2024+) | Primary Engineering Advantage |
| :--- | :--- | :--- | :--- |
| Normalization | Post-LayerNorm ($x + \text{LN}(f(x))$) | Pre-RMSNorm ($x + f(\text{RMSNorm}(x))$)| Eliminates mean centering; stable gradients without warmup |
| Activation | ReLU / GELU in 2-matrix FFN | SwiGLU: $(\text{Swish}(xW_1) \otimes xW_3)W_2$ | Gated non-linearity improves token-level perplexity |
| Head Topology | Multi-Head Attention (MHA) | Grouped-Query Attention (GQA) | Reduces KV Cache memory footprint by $4\times$ to $8\times$ |
| Kernel Execution | Eager PyTorch (writes $N \times N$ to HBM)| FlashAttention-2 / FlashAttention-3 | Fuses kernels, tiles SRAM, avoids $O(N^2)$ HBM memory IO |

---

## 5. HuggingFace Transformers Quick Reference

```python
import torch
from transformers import AutoTokenizer, AutoModelForCausalLM, AutoModelForSequenceClassification

# 1. Text Classification Pipeline (BERT)
tokenizer_bert = AutoTokenizer.from_pretrained("bert-base-uncased")
model_bert = AutoModelForSequenceClassification.from_pretrained("bert-base-uncased", num_labels=2)
inputs = tokenizer_bert("Transformers revolutionized NLP.", return_tensors="pt")
with torch.no_grad():
    logits = model_bert(**inputs).logits
predicted_class = torch.argmax(logits, dim=-1).item()

# 2. Autoregressive Causal Generation (GPT-2)
tokenizer_gpt = AutoTokenizer.from_pretrained("gpt2")
model_gpt = AutoModelForCausalLM.from_pretrained("gpt2")
tokens = tokenizer_gpt("Attention mechanisms allow", return_tensors="pt")
output_ids = model_gpt.generate(**tokens, max_new_tokens=30, do_sample=True, temperature=0.7)
generated_text = tokenizer_gpt.decode(output_ids[0], skip_special_tokens=True)
```
