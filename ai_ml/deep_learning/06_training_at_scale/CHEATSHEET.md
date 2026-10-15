# Training and Serving at Scale Quick Reference

---

## 1. Mixed Precision Formats Comparison

| Format | Total Bits | Exponent Bits | Mantissa Bits | Dynamic Range | Min Positive Normal | Primary Tradeoffs & Hardware Support |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **FP32** | 32 | 8 | 23 | ~1.4e-45 to ~3.4e38 | ~1.18e-38 | Standard baseline; slow memory bandwidth; universal hardware |
| **FP16** | 16 | 5 | 10 | ~5.96e-8 to 65,504 | ~6.10e-5 | Requires dynamic loss scaling; Volta/Turing/Ampere+ |
| **BF16** | 16 | 8 | 7 | ~1.4e-45 to ~3.39e38 | ~1.18e-38 | Identical dynamic range to FP32; no loss scaling; Ampere/Hopper/TPU |
| **FP8 (E4M3)**| 8 | 4 | 3 | -448 to 448 | ~0.00195 | High precision for weights and forward activations; Hopper/Ada |
| **FP8 (E5M2)**| 8 | 5 | 2 | ~-57,344 to 57,344 | ~6.10e-5 | High dynamic range for backward gradients; Hopper/Ada |
| **INT8** | 8 | 0 | 7 + sign | -128 to 127 | 1 (integer) | Integer Tensor Cores (DP4A); inference & PTQ/QAT |

---

## 2. Distributed Parallelism Strategies

| Strategy | Partitioning Dimension | Memory Redundancy | Interconnect Dependency | Communication Collectives | Best Suited Model Scale |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **DDP** | Batch dimension | 100% weights, grads, opt states | Low to Moderate (Overlapped) | Ring AllReduce | Fits on single GPU (< 10B params) |
| **ZeRO-1** | Optimizer states across $N$ | 100% weights, grads; 1/N opt | Low (Overlapped) | Ring AllReduce | 10B - 20B params |
| **ZeRO-2** | Optimizer states + Gradients | 100% weights; 1/N grads, opt | Low to Moderate | ReduceScatter + AllGather | 20B - 40B params |
| **FSDP (ZeRO-3)**| Weights, Grads, Opt States | 0% redundancy (1/N everywhere)| High (1.5x DDP volume) | AllGather (FW/BW) + ReduceScatter | 40B - 200B params |
| **Tensor Parallel (TP)**| Matrix rows/columns | Sharded intra-layer tensors | Extreme (NVLink only: >600 GB/s)| AllReduce per Transformer layer | Models exceeding single GPU (>70B) |
| **Pipeline Parallel (PP)**| Sequential layers | Partitioned by stage | Low (inter-node boundary only) | P2P activation / gradient send/recv | Multi-node mega-models (>100B) |

---

## 3. Memory Optimization Techniques

| Technique | Memory Savings | Compute / Latency Cost | Implementation Primitive | Key Hyperparameters / Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Gradient Checkpointing** | Reduces activations $\mathcal{O}(L) \to \mathcal{O}(\sqrt{L})$ | +33% forward recompute | `torch.utils.checkpoint.checkpoint` | `use_reentrant=False` |
| **Gradient Accumulation** | Scales effective batch size arbitrarily | None (serial microbatches) | Manual loop or `accelerate` | Micro steps in `model.no_sync()` |
| **CPU Offloading** | Offloads weights/optimizer to CPU RAM | High (PCIe bus bottleneck) | `CPUOffload(offload_params=True)` | Use with NVMe/PCIe Gen5 |
| **FlashAttention-2** | Reduces attention memory $\mathcal{O}(S^2) \to \mathcal{O}(S)$ | 2-4x faster (I/O-aware tiling) | `F.scaled_dot_product_attention` | Enabled by default in PyTorch 2.0+ |
| **Data Packing** | Eliminates zero-padding token waste | Zero padding waste (+2x tokens) | Custom dataset / sequence packing | Adjust attention causal masks |

---

## 4. `torch.compile` Execution Modes

| Compilation Mode | Primary Mechanism | Memory Overhead | Compile Latency | Ideal Deployment Scenario |
| :--- | :--- | :--- | :--- | :--- |
| `mode="default"` | TorchInductor Triton kernel fusion | Minimal | Fast | General training and research loops |
| `mode="reduce-overhead"` | Generates static CUDA Graphs | Moderate (static buffers) | Medium | Small batch sizes, CPU-bound dispatch |
| `mode="max-autotune"` | Exhaustive Triton kernel tuning + cuBLAS | Minimal | Very Slow (minutes) | Production serving and pretraining runs |

---

## 5. Quantization Methods Comparison

| Paradigm | Quantized Tensors | Calibration Required | Accuracy Retention | Primary Production Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **Dynamic PTQ** | Weights only (Activations dynamic)| No (zero dataset needed) | High on large models | Fast CPU/GPU deployment of Transformers |
| **Static PTQ** | Weights and Activations (INT8) | Yes (~100-512 samples) | Moderate (can drop) | Edge and embedded device inference |
| **QAT** | Simulated INT8 during training | Yes (full training loop) | Near 100% FP32 parity | Computer Vision & latency-critical apps |
| **GPTQ** | 4-bit / 3-bit Weights (Second-order) | Yes (~128-256 samples) | Very High (>99% perplexity) | Fast GPU serving (ExLlamaV2, AutoGPTQ) |
| **AWQ** | 4-bit Weights (Protects salient 1%) | Yes (~128 samples) | Superior on small LLMs | High-throughput vLLM / SGLang serving |
| **NF4 (bitsandbytes)**| NormalFloat4 Quantile Weights | No | Optimal for normal dists | Parameter-Efficient Fine-Tuning (QLoRA) |

---

## 6. Inference Optimization & Serving Engines

| Engine / Framework | Core Architecture | Key Capability | Primary Serving Benefit |
| :--- | :--- | :--- | :--- |
| **TorchScript** | C++ static JIT representation | Scripting & Tracing | Runs without Python runtime dependency |
| **ONNX Runtime (ORT)** | Standardized multi-vendor runtime | Graph optimization & execution providers | Cross-hardware CPU/GPU/NPU deployment |
| **NVIDIA TensorRT** | GPU-specific kernel compiler | Layer fusion, INT8 PTQ calibration | Lowest possible latency on NVIDIA GPUs |
| **vLLM** | PagedAttention KV management | Continuous iteration-level batching | 2-4x higher throughput for LLM generation |
| **Triton Server** | Enterprise multi-backend server | Dynamic batching & model pipelining | Concurrent multi-model production routing |

---

## 7. Essential Distributed CLI Commands and Flags

```bash
# Launch DDP across 8 GPUs on a single node
torchrun --standalone --nproc_per_node=8 train.py

# Launch multi-node DDP (Node 0 of 2, 8 GPUs per node)
torchrun --nproc_per_node=8 --nnodes=2 --node_rank=0 --master_addr="10.0.0.1" --master_port=29500 train.py

# Launch HuggingFace Accelerate with FSDP
accelerate launch --multi_gpu --num_processes=8 --use_fsdp train.py

# Profile GPU training with NVIDIA Nsight Systems
nsys profile -t cuda,nvtx,osrt -o train_profile --force-overwrite true python train.py
```
