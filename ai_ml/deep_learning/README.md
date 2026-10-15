# Deep Learning

A complete curriculum covering deep learning from neural network fundamentals through convolutional networks, recurrent networks, transformers, generative models, and production-scale training.

## Module Map

| Module | Topic | Key Concepts |
|--------|-------|-------------|
| [01_neural_networks_fundamentals](./01_neural_networks_fundamentals/) | Neural Networks Fundamentals | Forward/backpropagation, activation functions, loss functions, optimizers (Adam/AdamW), learning rate schedules, batch norm, dropout, weight initialization |
| [02_cnns](./02_cnns/) | Convolutional Neural Networks | Convolution, pooling, receptive field, ResNet, EfficientNet, transfer learning, data augmentation, object detection, segmentation |
| [03_rnns_lstms](./03_rnns_lstms/) | RNNs and LSTMs | Vanishing gradient, LSTM gates, GRU, bidirectional RNNs, seq2seq, attention, time series forecasting, character LM |
| [04_transformers](./04_transformers/) | Transformers and Attention | Self-attention, multi-head attention, positional encoding, BERT, GPT, T5, ViT, FlashAttention, RoPE, GQA, tokenization |
| [05_gans](./05_gans/) | Generative Adversarial Networks | Minimax game, DCGAN, Wasserstein GAN, StyleGAN, CycleGAN, Pix2Pix, diffusion models, FID, evaluation metrics |
| [06_training_at_scale](./06_training_at_scale/) | Training at Scale | Mixed precision, gradient checkpointing, DDP, FSDP/ZeRO, tensor parallelism, torch.compile, FlashAttention, quantization, serving |

## Recommended Study Order

```
1. Neural Networks Fundamentals   -- forward/backprop before any architecture
2. CNNs                           -- spatial data and the dominant vision architecture
3. RNNs and LSTMs                 -- sequence modeling and the path to attention
4. Transformers                   -- the architecture that dominates everything now
5. GANs                           -- generative modeling, training instability, evaluation
6. Training at Scale              -- make it run fast and fit on real hardware
```

## Prerequisites

- Python 3.10+
- PyTorch 2.0+ (`pip install torch torchvision`)
- numpy, matplotlib, scikit-learn
- GPU recommended (CUDA) for modules 2 onwards
- Read ml_fundamentals/ first for ML foundations
