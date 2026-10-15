# Module 02: Convolutional Neural Networks - Questions and Answers

---

### Q1: What is the output size formula for a convolutional layer and how does padding affect it?

#### Answer
The output spatial dimension of a 2D convolutional layer is determined by five primary variables: input dimension ($I$), kernel spatial dimension ($K$), padding applied symmetrically to borders ($P$), stride step size ($S$), and dilation rate ($D$). When dilation is 1 (standard convolution), the formula governing the output height $H_{out}$ and width $W_{out}$ is:

$$O = \left\lfloor \frac{I - K + 2P}{S} \right\rfloor + 1$$

Without padding ($P=0$, known as valid padding), the output spatial resolution decreases by $K - 1$ at every layer when $S=1$. In deep networks with dozens of stacked layers, valid padding leads to rapid spatial shrinkage, causing spatial dimensions to collapse before high-level hierarchical representations can be formed. Furthermore, pixels along the perimeter of the input participate in far fewer receptive field windows than central pixels, causing boundary information to be prematurely lost.

Padding adds rows and columns of synthetic pixels (typically zeros) around the input boundaries. Setting "same" padding ($P = \frac{K - 1}{2}$ for odd $K$) ensures that $O = I$ when $S=1$, thereby preserving the exact spatial resolution across consecutive layers and giving perimeter pixels equal contribution to intermediate feature maps.

```python
import math

def calculate_conv2d_output_dim(input_dim: int, kernel_size: int, padding: int = 0, stride: int = 1, dilation: int = 1) -> int:
    """
    Computes output spatial dimension for a Conv2D layer.
    Formula: floor((I + 2*P - D*(K - 1) - 1) / S) + 1
    """
    effective_kernel = kernel_size + (kernel_size - 1) * (dilation - 1)
    output_dim = math.floor((input_dim + 2 * padding - effective_kernel) / stride) + 1
    return output_dim

# Example comparison:
in_size = 32
k = 3

# Valid padding (P=0): shrinks by 2 pixels
valid_out = calculate_conv2d_output_dim(in_size, k, padding=0, stride=1)
# Same padding (P=1 for K=3): preserves exact dimensions
same_out = calculate_conv2d_output_dim(in_size, k, padding=1, stride=1)
# Strided downsampling (P=1, S=2): halves spatial dimension
strided_out = calculate_conv2d_output_dim(in_size, k, padding=1, stride=2)

print(f"Input: {in_size}x{in_size}")
print(f"Valid Padding (P=0): {valid_out}x{valid_out}")
print(f"Same Padding  (P=1): {same_out}x{same_out}")
print(f"Strided Conv  (S=2): {strided_out}x{strided_out}")
```

---

### Q2: What problem do residual connections in ResNet solve?

#### Answer
Residual connections address the **degradation problem** in deep neural networks. As networks grow deeper (e.g., beyond 20 layers), their training error—and subsequently testing error—saturates and degrades rapidly. Crucially, this degradation is not caused by overfitting (since training error increases alongside validation error) nor by vanishing gradients (which are controlled by Batch Normalization and proper weight initialization). Instead, deep plain networks suffer from optimization difficulty: learning an unconstrained identity mapping $H(x) = x$ across dozens of non-linear parameter layers is numerically challenging for gradient descent.

ResNet reformulates the objective. Instead of requiring the stacked non-linear layers to directly fit the underlying target mapping $H(x)$, the layers are tasked with learning a residual mapping:

$$F(x) = H(x) - x \implies H(x) = F(x) + x$$

If an identity mapping is optimal, the network can easily drive the weights of $F(x)$ toward zero, leaving $H(x) = x$. Mathematically, residual connections provide an uninterrupted gradient highway during backpropagation. The gradient of the loss $\mathcal{L}$ with respect to layer input $x$ is:

$$\frac{\partial \mathcal{L}}{\partial x} = \frac{\partial \mathcal{L}}{\partial H} \cdot \left( \frac{\partial F(x)}{\partial x} + 1 \right) = \frac{\partial \mathcal{L}}{\partial H} \frac{\partial F(x)}{\partial x} + \frac{\partial \mathcal{L}}{\partial H}$$

The additive term $+1$ guarantees that the gradient $\frac{\partial \mathcal{L}}{\partial H}$ flows backward directly to earlier layers without diminishing, even if the layer weights produce vanishing gradients through $\frac{\partial F(x)}{\partial x}$.

```python
import torch
import torch.nn as nn

class ResidualBlock(nn.Module):
    def __init__(self, channels: int):
        super().__init__()
        self.conv1 = nn.Conv2d(channels, channels, kernel_size=3, padding=1, bias=False)
        self.bn1 = nn.BatchNorm2d(channels)
        self.relu = nn.ReLU(inplace=True)
        self.conv2 = nn.Conv2d(channels, channels, kernel_size=3, padding=1, bias=False)
        self.bn2 = nn.BatchNorm2d(channels)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        # Identity shortcut preserved
        identity = x
        out = self.relu(self.bn1(self.conv1(x)))
        out = self.bn2(self.conv2(out))
        # Additive skip connection prevents gradient decay
        out += identity
        return self.relu(out)

# Verification of clean gradient flow
x = torch.randn(2, 64, 16, 16, requires_grad=True)
block = ResidualBlock(channels=64)
out = block(x)
loss = out.sum()
loss.backward()
print(f"Gradient norm through residual block: {x.grad.norm().item():.4f}")
```

---

### Q3: Why are 3x3 kernels stacked in VGG instead of using larger kernels directly?

#### Answer
VGG demonstrated that a stack of two $3 \times 3$ convolutional layers has an effective receptive field of $5 \times 5$, and a stack of three $3 \times 3$ convolutional layers has an effective receptive field of $7 \times 7$. Stacking smaller kernels over large individual filters provides two major mathematical and architectural advantages: parameter efficiency and non-linear expressive capacity.

First, consider parameter count assuming $C$ input and output channels:
- A single $7 \times 7$ convolutional layer has $7^2 \cdot C^2 = 49 C^2$ parameters.
- Three stacked $3 \times 3$ convolutional layers have $3 \cdot (3^2 \cdot C^2) = 27 C^2$ parameters.
Stacking three $3 \times 3$ convolutions achieves a $45\%$ reduction in parameters compared to a single $7 \times 7$ convolution ($28\%$ reduction for two $3 \times 3$ vs. one $5 \times 5$).

Second, a single $7 \times 7$ layer incorporates only one non-linear activation function. In contrast, three stacked $3 \times 3$ layers incorporate three successive non-linear activation functions (e.g., ReLUs), allowing the network to learn significantly richer, more discriminative feature representations with lower risk of overfitting.

```python
import torch
import torch.nn as nn

def compare_filter_complexity(channels: int = 64):
    # Single 7x7 conv
    single_7x7 = nn.Conv2d(channels, channels, kernel_size=7, padding=3, bias=False)
    params_7x7 = sum(p.numel() for p in single_7x7.parameters())

    # Three stacked 3x3 convs
    stacked_3x3 = nn.Sequential(
        nn.Conv2d(channels, channels, kernel_size=3, padding=1, bias=False),
        nn.ReLU(),
        nn.Conv2d(channels, channels, kernel_size=3, padding=1, bias=False),
        nn.ReLU(),
        nn.Conv2d(channels, channels, kernel_size=3, padding=1, bias=False)
    )
    params_3x3 = sum(p.numel() for p in stacked_3x3.parameters())

    print(f"Channels: {channels}")
    print(f"Params (Single 7x7): {params_7x7:,}")
    print(f"Params (Three 3x3s): {params_3x3:,}")
    print(f"Parameter Savings:   {100.0 * (1.0 - params_3x3 / params_7x7):.2f}%")

compare_filter_complexity(channels=64)
```

---

### Q4: What is the difference between feature extraction and fine-tuning in transfer learning?

#### Answer
In transfer learning, **feature extraction** treats a pretrained backbone network as an immutable, deterministic feature representation generator. All backbone parameters are frozen (`requires_grad = False`), and only the final classification head (the fully connected layer or projection head) is replaced and trained. Backpropagation computes gradients strictly through the new head, leaving the pretrained feature extractors untouched. This method is computationally lightweight, converges rapidly, and is ideal when the target dataset is small (under 1,000 images) or when the target images closely resemble the source dataset (e.g., natural consumer photographs).

In contrast, **fine-tuning** unfreezes some or all layers of the pretrained backbone, allowing their weights to adapt to the target distribution during training. Typically, fine-tuning is initialized from the weights obtained after training the new classification head, and uses a significantly smaller learning rate (e.g., $10^{-4}$ or $10^{-5}$) to prevent catastrophic forgetting of general visual features. Differential learning rates are commonly applied: earlier layers (which capture generic edge and texture primitives) receive very low learning rates, while deeper layers receive higher rates. Fine-tuning is required when the target domain diverges significantly from the pretraining domain (e.g., medical MRI scans vs. ImageNet) or when large quantities of labeled target data are available.

```python
import torch
import torch.nn as nn
from torchvision.models import resnet18, ResNet18_Weights

# 1. Feature Extraction Setup
model_fe = resnet18(weights=ResNet18_Weights.DEFAULT)
for param in model_fe.parameters():
    param.requires_grad = False  # Freeze all backbone layers

# Replace head
model_fe.fc = nn.Linear(model_fe.fc.in_features, 5)  # Only this layer trains
opt_fe = torch.optim.Adam(model_fe.fc.parameters(), lr=1e-3)

# 2. Fine-Tuning Setup with Differential Learning Rates
model_ft = resnet18(weights=ResNet18_Weights.DEFAULT)
# Unfreeze top residual stage (layer4) and classifier head
for name, param in model_ft.named_parameters():
    if "layer4" in name or "fc" in name:
        param.requires_grad = True
    else:
        param.requires_grad = False

opt_ft = torch.optim.Adam([
    {"params": model_ft.layer4.parameters(), "lr": 1e-5},  # Slower adaptation
    {"params": model_ft.fc.parameters(), "lr": 1e-3}       # Faster adaptation
])

print(f"Feature Extraction Trainable Params: {sum(p.numel() for p in model_fe.parameters() if p.requires_grad):,}")
print(f"Fine-Tuning Trainable Params:        {sum(p.numel() for p in model_ft.parameters() if p.requires_grad):,}")
```

---

### Q5: How does Global Average Pooling differ from using FC layers and what are its advantages?

#### Answer
In classical architectures like AlexNet and VGG, the final convolutional feature maps are flattened into a large 1D vector and passed to one or more dense Fully Connected (FC) layers. For instance, in VGG-16, a feature map of shape $512 \times 7 \times 7$ is flattened into a 25,088-dimensional vector, requiring over 102 million parameters in the first dense layer ($25,088 \times 4096$).

Global Average Pooling (GAP) eliminates spatial flattening entirely. Given an incoming 4D tensor of shape $(B, C, H, W)$, GAP computes the spatial mean across the entire height and width for each feature channel independently, outputting a tensor of shape $(B, C, 1, 1)$, which simplifies to a $(B, C)$ vector.

**Advantages of Global Average Pooling**:
1. **Dramatic Parameter Reduction**: GAP has zero learnable parameters. The only parameters required are in the single linear classification layer ($C \times \text{num\_classes}$), reducing model parameter counts by 70% to 90% and mitigating overfitting.
2. **Resolution Invariance**: Flattened dense layers enforce a fixed input image resolution because changing $(H, W)$ changes the flattened vector length. GAP operates over any spatial dimensions, allowing the network to process variable-sized images without modifying weights.
3. **Interpretability via Class Activation Maps (CAM)**: GAP enforces a direct correspondence between feature maps and categories, allowing feature maps to act as category confidence maps.

```python
import torch
import torch.nn as nn

class GAPClassificationHead(nn.Module):
    def __init__(self, in_channels: int, num_classes: int):
        super().__init__()
        # Adaptive pooling forces spatial dimensions to (1, 1) regardless of input size
        self.gap = nn.AdaptiveAvgPool2d((1, 1))
        self.classifier = nn.Linear(in_channels, num_classes)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        # Input shape: (B, C, H, W)
        x = self.gap(x)           # Shape: (B, C, 1, 1)
        x = torch.flatten(x, 1)   # Shape: (B, C)
        logits = self.classifier(x)
        return logits

# Demonstration on variable spatial resolutions
head = GAPClassificationHead(in_channels=512, num_classes=10)
input_standard = torch.randn(4, 512, 7, 7)
input_high_res = torch.randn(4, 512, 14, 14)

print(f"Standard Input Output: {head(input_standard).shape}")  # (4, 10)
print(f"High-Res Input Output:  {head(input_high_res).shape}")  # (4, 10)
```

---

### Q6: What is a 1x1 convolution and what is it used for?

#### Answer
A $1 \times 1$ convolution (also known as a cross-channel parametric pooling or pointwise convolution) performs a convolution with a kernel of spatial dimensions $1 \times 1$. Because the spatial size is 1, it performs no spatial neighborhood aggregation. Instead, it computes a linear combination of feature values across all input channels at every spatial position independently, followed by a non-linear activation.

Mathematically, for an input tensor $X \in \mathbb{R}^{C_{in} \times H \times W}$ and filter weights $W \in \mathbb{R}^{C_{out} \times C_{in} \times 1 \times 1}$:

$$Y_{k, i, j} = \sum_{c=0}^{C_{in}-1} W_{k, c, 0, 0} \cdot X_{c, i, j} + b_k$$

**Primary Applications**:
1. **Dimensionality Reduction (Bottlenecking)**: In architectures such as Inception and ResNet-50, computing $3 \times 3$ or $5 \times 5$ convolutions over deep feature maps (e.g., 256 channels) is computationally expensive. A $1 \times 1$ convolution reduces channels from 256 to 64 before spatial filtering, and another $1 \times 1$ convolution projects channels back up to 256, cutting compute by over $75\%$.
2. **Channel Pooling and Mixing**: It enables cross-channel information integration across separate feature maps.
3. **Inexpensive Non-Linearity**: By pairing $1 \times 1$ convolutions with activations like ReLU or GELU, the network increases representational depth without altering spatial dimensions.

```python
import torch
import torch.nn as nn

class BottleneckReduction(nn.Module):
    def __init__(self, in_channels: int, reduced_channels: int):
        super().__init__()
        # 1x1 conv to compress channels
        self.reduce = nn.Conv2d(in_channels, reduced_channels, kernel_size=1, bias=False)
        self.bn_red = nn.BatchNorm2d(reduced_channels)
        self.relu = nn.ReLU(inplace=True)
        # Standard 3x3 conv on reduced channels
        self.conv = nn.Conv2d(reduced_channels, reduced_channels, kernel_size=3, padding=1, bias=False)
        self.bn_conv = nn.BatchNorm2d(reduced_channels)
        # 1x1 conv to restore channels
        self.expand = nn.Conv2d(reduced_channels, in_channels, kernel_size=1, bias=False)
        self.bn_exp = nn.BatchNorm2d(in_channels)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        out = self.relu(self.bn_red(self.reduce(x)))
        out = self.relu(self.bn_conv(self.conv(out)))
        out = self.bn_exp(self.expand(out))
        return out

x = torch.randn(2, 256, 28, 28)
block = BottleneckReduction(in_channels=256, reduced_channels=64)
print(f"Output shape preserving channels: {block(x).shape}")
```

---

### Q7: How does depthwise separable convolution reduce parameters?

#### Answer
Standard 2D convolution filters spatial features and cross-channel correlations simultaneously in a single operation. For a kernel size of $K \times K$, $C_{in}$ input channels, and $C_{out}$ output channels, a standard convolutional layer requires:

$$\text{Params}_{\text{standard}} = K \cdot K \cdot C_{in} \cdot C_{out}$$

Depthwise separable convolution (pioneered in MobileNet) factorizes this monolithic operation into two disjoint steps:
1. **Depthwise Convolution**: Applies an independent $K \times K$ spatial filter to each input channel separately without cross-channel communication. Requires $K \cdot K \cdot C_{in}$ parameters.
2. **Pointwise Convolution**: Applies a $1 \times 1$ standard convolution across all channels to linearly combine spatial features into $C_{out}$ channels. Requires $1 \cdot 1 \cdot C_{in} \cdot C_{out}$ parameters.

The total parameters for depthwise separable convolution are:

$$\text{Params}_{\text{separable}} = K^2 \cdot C_{in} + C_{in} \cdot C_{out}$$

Dividing the two counts yields the reduction factor:

$$\frac{\text{Params}_{\text{separable}}}{\text{Params}_{\text{standard}}} = \frac{K^2 \cdot C_{in} + C_{in} \cdot C_{out}}{K^2 \cdot C_{in} \cdot C_{out}} = \frac{1}{C_{out}} + \frac{1}{K^2}$$

For standard $3 \times 3$ kernels ($K=3$) and typical channel sizes ($C_{out} \ge 64$), $\frac{1}{C_{out}}$ is negligible, resulting in an approximate $\frac{1}{9}$ ratio—an **8 to 9 times parameter and compute reduction** with minimal accuracy loss.

```python
import torch
import torch.nn as nn

class DepthwiseSeparableConv(nn.Module):
    def __init__(self, in_channels: int, out_channels: int, kernel_size: int = 3, padding: int = 1):
        super().__init__()
        # Depthwise: groups = in_channels applies spatial conv independently per channel
        self.depthwise = nn.Conv2d(
            in_channels, in_channels, kernel_size=kernel_size,
            padding=padding, groups=in_channels, bias=False
        )
        # Pointwise: 1x1 conv mixes channel information
        self.pointwise = nn.Conv2d(
            in_channels, out_channels, kernel_size=1, bias=False
        )
        self.bn = nn.BatchNorm2d(out_channels)
        self.relu = nn.ReLU(inplace=True)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        return self.relu(self.bn(self.pointwise(self.depthwise(x))))

c_in, c_out = 128, 256
std_conv = nn.Conv2d(c_in, c_out, kernel_size=3, padding=1, bias=False)
sep_conv = DepthwiseSeparableConv(c_in, c_out, kernel_size=3, padding=1)

std_params = sum(p.numel() for p in std_conv.parameters())
sep_params = sum(p.numel() for p in sep_conv.parameters())

print(f"Standard Conv Params:  {std_params:,}")
print(f"Separable Conv Params: {sep_params:,}")
print(f"Ratio (Sep / Std):     {sep_params / std_params:.4f} (~1/9th)")
```

---

### Q8: What is the difference between semantic segmentation and instance segmentation?

#### Answer
The fundamental difference lies in how pixel identity is handled with respect to individual object entities:

- **Semantic Segmentation** performs pixel-level categorical classification. Every individual pixel in the image is assigned a semantic label (e.g., "road", "sky", "car", "pedestrian"). However, it does not distinguish between distinct instances of the same object class. If five pedestrians are walking together, semantic segmentation colors all of them with the identical pedestrian label mask, merging their boundaries into a single contiguous segment.
- **Instance Segmentation** combines object detection and semantic segmentation. It restricts segmentation strictly to countable objects (things) and assigns a unique identifier and binary mask to every individual instance of a class. If five pedestrians appear in the frame, instance segmentation outputs five separate masks: Pedestrian #1, Pedestrian #2, etc.

Additionally, **Panoptic Segmentation** unifies both paradigms: it segments countable "things" with distinct instance IDs while simultaneously segmenting uncountable background "stuff" (sky, grass, road) with semantic category labels.

```python
import torch

def demonstrate_segmentation_masks():
    # Simulate a 10x10 image with two separate persons
    # Person 1 at rows 2-4, cols 2-4; Person 2 at rows 6-8, cols 6-8
    
    # Semantic Mask: Class 0 = Background, Class 1 = Person
    semantic_mask = torch.zeros((10, 10), dtype=torch.int64)
    semantic_mask[2:5, 2:5] = 1
    semantic_mask[6:9, 6:9] = 1  # Both receive identical label '1'

    # Instance Masks: Each person has their own binary mask and instance ID
    instance_masks = torch.zeros((2, 10, 10), dtype=torch.uint8)
    instance_masks[0, 2:5, 2:5] = 1  # Instance ID 0
    instance_masks[1, 6:9, 6:9] = 1  # Instance ID 1

    print("Semantic Mask Unique Labels:", torch.unique(semantic_mask).tolist())
    print("Instance Masks Count:", instance_masks.shape[0])
    print("Instance 0 Active Pixels:", instance_masks[0].sum().item())
    print("Instance 1 Active Pixels:", instance_masks[1].sum().item())

demonstrate_segmentation_masks()
```

---

### Q9: How does U-Net's skip connections help in segmentation?

#### Answer
In dense prediction tasks like segmentation, models follow an encoder-decoder topology. The encoder contracts the input via pooling or strided convolutions to extract high-level semantic context. However, successive downsampling causes severe spatial information loss: fine-grained edge locations, thin boundaries, and precise pixel coordinates are irreversibly degraded. Standard decoders upsampling from a bottleneck must reconstruct fine details from heavily compressed representations, leading to blurry, inaccurate boundaries.

U-Net solves this dilemma through **long skip connections** that bridge corresponding stages of the contracting path (encoder) and expanding path (decoder). At each resolution level, the high-resolution feature map from the encoder is transferred across and **concatenated along the channel dimension** directly with the upsampled feature map in the decoder.

**Key Benefits of U-Net Skip Connections**:
1. **Preserving Fine Spatial Details**: Early encoder layers contain low-level visual primitives (exact edge coordinates, sharp textural boundaries). Skip connections deliver these intact coordinates directly to decoder convolutions.
2. **Multi-Scale Feature Fusion**: Convolutions in the decoder can simultaneously evaluate high-level abstract semantics ("what" is present) from the upsampled path alongside localized spatial boundaries ("where" it is located) from the skip connection.
3. **Gradient Propagation**: Skip connections shorten the path for backpropagating gradients from the output to early encoder layers, accelerating model convergence.

```python
import torch
import torch.nn as nn

class UNetDecoderBlock(nn.Module):
    def __init__(self, in_channels: int, skip_channels: int, out_channels: int):
        super().__init__()
        # Transposed conv for spatial 2x upsampling
        self.upsample = nn.ConvTranspose2d(in_channels, in_channels // 2, kernel_size=2, stride=2)
        # Conv block processes concatenated channels (upsampled + skip)
        total_in = (in_channels // 2) + skip_channels
        self.conv = nn.Sequential(
            nn.Conv2d(total_in, out_channels, kernel_size=3, padding=1),
            nn.BatchNorm2d(out_channels),
            nn.ReLU(inplace=True)
        )

    def forward(self, x: torch.Tensor, skip: torch.Tensor) -> torch.Tensor:
        x_up = self.upsample(x)
        # Channel-wise concatenation of upsampled features and encoder skip connection
        combined = torch.cat([x_up, skip], dim=1)
        return self.conv(combined)

# Verification:
decoder_block = UNetDecoderBlock(in_channels=256, skip_channels=64, out_channels=128)
bottleneck_feature = torch.randn(2, 256, 16, 16)
encoder_skip = torch.randn(2, 64, 32, 32)

output = decoder_block(bottleneck_feature, encoder_skip)
print(f"Decoder Output Shape: {output.shape}")  # (2, 128, 32, 32)
```

---

### Q10: What is data augmentation and why must it be applied only to training data?

#### Answer
Data augmentation is a regularization technique that generates synthetic training variations by applying label-preserving transformations (e.g., random cropping, horizontal flipping, affine rotation, color jittering, MixUp) to existing training samples. It artificially expands the support of the training data distribution, encouraging the model to learn invariant representations (e.g., an object is invariant to horizontal orientation or illumination changes) and mitigating memorization of spurious background correlations.

**Why Augmentation Must Only Be Applied to Training Data**:
1. **Evaluation Integrity**: The validation and test sets exist strictly to evaluate model generalization on the true, unaltered target distribution. Introducing random stochastic transformations during evaluation distorts the ground truth and produces non-deterministic, unreliable performance metrics.
2. **Information Leakage and Distribution Shift**: Applying augmentations to evaluation data alters the evaluation distribution away from real-world operational distributions. Validation data should be normalized using deterministic parameters (e.g., deterministic center-cropping and standard channel normalization) to ensure reproducible benchmarks.
3. **The Only Exception (Test-Time Augmentation / TTA)**: During inference, TTA can be intentionally used by generating multiple deterministic variants of a test image, running forward passes on each, and averaging predictions. However, this is an ensembling inference technique, not standard evaluation.

```python
import torchvision.transforms.v2 as T

# Correct Partitioning of Transforms:
# 1. Training Pipeline: Stochastic augmentations active
train_pipeline = T.Compose([
    T.ToImage(),
    T.RandomResizedCrop(size=(224, 224), scale=(0.8, 1.0), antialias=True),
    T.RandomHorizontalFlip(p=0.5),
    T.ColorJitter(brightness=0.2, contrast=0.2),
    T.ToDtype(torch.float32, scale=True),
    T.Normalize(mean=[0.485, 0.456, 0.406], std=[0.229, 0.224, 0.225])
])

# 2. Validation / Test Pipeline: Strictly deterministic, no stochastic perturbations
val_pipeline = T.Compose([
    T.ToImage(),
    T.Resize(size=256, antialias=True),
    T.CenterCrop(size=(224, 224)),
    T.ToDtype(torch.float32, scale=True),
    T.Normalize(mean=[0.485, 0.456, 0.406], std=[0.229, 0.224, 0.225])
])

print("Pipelines successfully separated: Train has stochastic transforms, Val is deterministic.")
```

---

### Q11: What is Intersection over Union (IoU) and how is it used in object detection?

#### Answer
Intersection over Union (IoU), also known as the Jaccard Index, measures the degree of geometric overlap between two bounding boxes: a predicted box $B_p$ and a ground-truth box $B_g$. It is formulated as the ratio between the area of overlap and the area of their union:

$$\text{IoU}(B_p, B_g) = \frac{\text{Area}(B_p \cap B_g)}{\text{Area}(B_p \cup B_g)} = \frac{\text{Area}(B_p \cap B_g)}{\text{Area}(B_p) + \text{Area}(B_g) - \text{Area}(B_p \cap B_g)}$$

IoU ranges strictly between $0.0$ (disjoint bounding boxes) and $1.0$ (perfect coordinate alignment).

**Critical Uses in Object Detection**:
1. **Positive/Negative Anchor Assignment**: During training, anchor boxes with $\text{IoU} \ge 0.7$ against a ground-truth box are designated as positive training targets; anchors with $\text{IoU} < 0.3$ are labeled background/negative.
2. **Non-Maximum Suppression (NMS)**: Post-processing uses IoU thresholds (typically 0.5) to identify and suppress duplicate detections around the same physical object.
3. **Evaluation Benchmarks (mAP)**: In Pascal VOC and MS-COCO, a detection is counted as a True Positive only if its IoU with a ground-truth box exceeds a threshold (e.g., $\text{IoU} \ge 0.5$ for mAP@50, or averaged across thresholds from $0.50$ to $0.95$ for COCO mAP@[.50:.95]).
4. **Bounding Box Regression Loss**: Modern detectors optimize GIoU, DIoU, or CIoU losses directly derived from IoU.

```python
import torch

def compute_single_iou(boxA: torch.Tensor, boxB: torch.Tensor) -> float:
    """Computes IoU between two boxes in [x1, y1, x2, y2] format."""
    # Determine intersection rectangle coordinates
    x1 = max(boxA[0], boxB[0])
    y1 = max(boxA[1], boxB[1])
    x2 = min(boxA[2], boxB[2])
    y2 = min(boxA[3], boxB[3])

    inter_w = max(0.0, float(x2 - x1))
    inter_h = max(0.0, float(y2 - y1))
    inter_area = inter_w * inter_h

    areaA = max(0.0, float((boxA[2] - boxA[0]) * (boxA[3] - boxA[1])))
    areaB = max(0.0, float((boxB[2] - boxB[0]) * (boxB[3] - boxB[1])))
    union_area = areaA + areaB - inter_area

    return inter_area / union_area if union_area > 0 else 0.0

box1 = torch.tensor([50.0, 50.0, 150.0, 150.0])
box2 = torch.tensor([100.0, 100.0, 200.0, 200.0])
iou_val = compute_single_iou(box1, box2)
print(f"Calculated IoU: {iou_val:.4f}")  # 50x50 intersection / (10000+10000-2500) union = 2500 / 17500 = 0.1429
```

---

### Q12: What is the receptive field and how do dilated convolutions increase it?

#### Answer
The receptive field (RF) of an individual unit in a deep convolutional network is the spatial area of the original input image that directly influences that unit's activation. For standard convolutions with kernel size $K$ and stride $S$, the receptive field grows linearly with depth:

$$RF_l = RF_{l-1} + (K_l - 1) \cdot \prod_{i=1}^{l-1} S_i$$

To capture large global context (e.g., classifying an entire landscape or segmenting large objects), standard networks must aggressively downsample feature maps using pooling or strided convolutions. However, downsampling destroys high-frequency spatial localization, which is detrimental to dense prediction tasks like semantic segmentation.

**Dilated (atrous) convolutions** expand the receptive field exponentially without downsampling the feature map and without introducing any new learnable parameters. By inserting spaces (dilation rate $d$) between kernel elements, a filter with nominal size $K$ samples from an expanded footprint:

$$K' = K + (K - 1) \cdot (d - 1)$$

For a $3 \times 3$ filter:
- Standard ($d=1$): $K' = 3$ (samples a $3 \times 3$ patch)
- Dilated ($d=2$): $K' = 3 + 2 \cdot 1 = 5$ (samples a $5 \times 5$ patch using the same 9 weights)
- Dilated ($d=4$): $K' = 3 + 2 \cdot 3 = 9$ (samples a $9 \times 9$ patch using the same 9 weights)

This allows networks to aggregate contextual information across broad spatial regions while retaining fine pixel resolution throughout deep layers.

```python
import torch
import torch.nn as nn

# Standard Conv vs Dilated Conv
std_conv = nn.Conv2d(in_channels=1, out_channels=1, kernel_size=3, dilation=1, padding=1)
dil_conv = nn.Conv2d(in_channels=1, out_channels=1, kernel_size=3, dilation=2, padding=2)

print(f"Std Conv Weights Shape: {std_conv.weight.shape} (9 weights)")
print(f"Dil Conv Weights Shape: {dil_conv.weight.shape} (9 weights)")

# Input feature map
x = torch.randn(1, 1, 15, 15)
out_std = std_conv(x)
out_dil = dil_conv(x)

print(f"Output shapes are identical: Std={out_std.shape}, Dilated={out_dil.shape}")
print("Dilated Conv covered a 5x5 spatial receptive window per unit vs 3x3 for Std Conv.")
```

---

### Q13: How does MixUp augmentation work?

#### Answer
MixUp (Zhang et al., 2017) is an advanced data-agnostic augmentation method based on the principle of Vicinal Risk Minimization (VRM). Standard Empirical Risk Minimization (ERM) trains models on discrete delta distributions centered at the exact training samples, which leads networks to memorize data points and form sharp, overconfident decision boundaries near training clusters.

MixUp constructs virtual training examples by computing linear convex combinations of pairs of training examples $(x_i, y_i)$ and $(x_j, y_j)$:

$$\tilde{x} = \lambda x_i + (1 - \lambda) x_j$$
$$\tilde{y} = \lambda y_i + (1 - \lambda) y_j$$

where $\lambda \in [0, 1]$ is drawn from a Beta distribution: $\lambda \sim \text{Beta}(\alpha, \alpha)$ for hyperparameter $\alpha \in (0, \infty)$ (commonly $\alpha \in [0.2, 0.4]$).

**Why MixUp Improves Model Robustness**:
1. **Decision Boundary Regularization**: It forces the network to behave linearly in the spaces between training classes, removing sharp, erratic transitions in the latent space.
2. **Mitigating Overconfidence**: By providing continuous soft target distributions rather than rigid one-hot vectors, MixUp prevents softmax outputs from becoming saturated and overconfident.
3. **Robustness to Adversarial Attacks**: Smoothed gradients and soft decision boundaries significantly improve resilience against adversarial perturbations and label noise.

```python
import torch
import torch.nn.functional as F

def mixup_batch(images: torch.Tensor, targets: torch.Tensor, alpha: float = 0.2):
    """Generates a MixUp augmented batch and blended target loss components."""
    if alpha > 0:
        lam = torch.distributions.Beta(alpha, alpha).sample().item()
    else:
        lam = 1.0

    batch_size = images.size(0)
    perm = torch.randperm(batch_size)

    mixed_images = lam * images + (1 - lam) * images[perm]
    targets_a = targets
    targets_b = targets[perm]

    return mixed_images, targets_a, targets_b, lam

def mixup_cross_entropy(criterion, predictions, targets_a, targets_b, lam):
    return lam * criterion(predictions, targets_a) + (1 - lam) * criterion(predictions, targets_b)

# Demonstration
imgs = torch.randn(4, 3, 32, 32)
labels = torch.tensor([0, 2, 1, 3])
mixed_x, y_a, y_b, lam = mixup_batch(imgs, labels, alpha=0.4)

print(f"MixUp Blending Factor (Lambda): {lam:.4f}")
print(f"Images blended between primary index and permuted indices.")
```

---

### Q14: What is the key innovation of EfficientNet's compound scaling?

#### Answer
Historically, scaling deep convolutional networks to improve accuracy was executed along one of three arbitrary dimensions:
1. **Depth ($d$)**: Adding more layers (e.g., scaling ResNet-50 to ResNet-152). Deeper networks capture complex hierarchical features, but suffer from diminishing returns and optimization difficulty.
2. **Width ($w$)**: Increasing the number of channels per layer (e.g., WideResNet). Wider networks capture fine-grained granular features and train easily, but extremely wide, shallow networks fail to learn complex abstractions.
3. **Resolution ($r$)**: Feeding higher-resolution input images (e.g., $224 \times 224 \to 448 \times 448$). Higher resolutions reveal fine patterns, but computational FLOPs scale quadratically with image dimensions ($O(r^2)$).

Tan & Le (2019) demonstrated that these three dimensions are deeply interdependent: an image with higher resolution requires a deeper network (so its receptive field can encompass larger visual structures) and a wider network (to extract fine visual patterns across expanded pixel grids). Scaling any single dimension in isolation leads to rapid accuracy saturation.

**The Compound Scaling Innovation**:
EfficientNet systematically scales depth, width, and resolution concurrently with a fixed compound coefficient $\phi$:

$$\text{depth: } d = \alpha^\phi, \quad \text{width: } w = \beta^\phi, \quad \text{resolution: } r = \gamma^\phi$$
$$\text{subject to: } \alpha \cdot \beta^2 \cdot \gamma^2 \approx 2, \quad \alpha \ge 1, \beta \ge 1, \gamma \ge 1$$

Because doubling depth doubles FLOPs ($d$), while doubling width ($w^2$) or resolution ($r^2$) quadruples FLOPs, the constraint $\alpha \cdot \beta^2 \cdot \gamma^2 \approx 2$ guarantees that scaling by coefficient $\phi$ increases total FLOPs predictably by $2^\phi$.

```python
def calculate_efficientnet_dimensions(phi: float, alpha: float = 1.2, beta: float = 1.1, gamma: float = 1.15):
    """
    Computes scaled network parameters using EfficientNet compound scaling.
    alpha * beta^2 * gamma^2 approx 1.2 * 1.21 * 1.32 = 1.92 approx 2
    """
    scaled_depth = alpha ** phi
    scaled_width = beta ** phi
    scaled_resolution = int(224 * (gamma ** phi))
    
    # Calculate approximate FLOPS multiplier
    flops_multiplier = 2 ** phi
    
    return {
        "phi": phi,
        "depth_factor": round(scaled_depth, 2),
        "width_factor": round(scaled_width, 2),
        "input_resolution": f"{scaled_resolution}x{scaled_resolution}",
        "approx_flops_increase": f"{flops_multiplier:.1f}x"
    }

# Compare B0 baseline (phi=0) to B1 (phi=1) and B3 (phi=3)
for p in [0.0, 1.0, 3.0]:
    config = calculate_efficientnet_dimensions(p)
    print(f"EfficientNet-B{int(p)}: Resolution={config['input_resolution']}, Depth={config['depth_factor']}x, Width={config['width_factor']}x, FLOPs={config['approx_flops_increase']}")
```

---

### Q15: What is Non-Maximum Suppression (NMS) in object detection?

#### Answer
Dense object detectors (both single-stage models like YOLO and two-stage models like Faster R-CNN) evaluate thousands of candidate anchor boxes and feature cells across an image. Consequently, for a single physical object, dozens of overlapping anchor boxes produce high confidence scores for the same class label.

Non-Maximum Suppression (NMS) is an essential post-processing algorithm that eliminates these redundant, overlapping duplicate boxes, retaining only the single best bounding box per physical entity.

**The Step-by-Step NMS Algorithm**:
1. Filter out all bounding boxes whose predicted class confidence score is below a predefined threshold $T_{\text{conf}}$ (e.g., $0.05$).
2. Sort the remaining candidate bounding boxes in descending order of confidence score.
3. Select the box $M$ with the highest confidence score, remove it from the candidate set, and append it to the final output list.
4. Compute the Intersection over Union (IoU) between $M$ and every remaining box in the candidate set.
5. Discard (suppress) any box whose IoU with $M$ exceeds the suppression threshold $T_{\text{nms}}$ (commonly $0.45$ to $0.5$).
6. Repeat steps 3 through 5 until no candidate boxes remain in the set.

```python
import torch

def run_nms(boxes: torch.Tensor, scores: torch.Tensor, iou_thresh: float = 0.5) -> list[int]:
    """
    Executes standard greedy Non-Maximum Suppression.
    boxes: Tensor of shape (N, 4) in [x1, y1, x2, y2] format
    scores: Tensor of shape (N,)
    """
    x1, y1, x2, y2 = boxes[:, 0], boxes[:, 1], boxes[:, 2], boxes[:, 3]
    areas = (x2 - x1).clamp(min=0) * (y2 - y1).clamp(min=0)
    order = scores.argsort(descending=True)

    keep = []
    while order.numel() > 0:
        i = order[0].item()
        keep.append(i)
        if order.numel() == 1:
            break

        # Vectorized IoU with remaining candidates
        xx1 = torch.maximum(x1[i], x1[order[1:]])
        yy1 = torch.maximum(y1[i], y1[order[1:]])
        xx2 = torch.minimum(x2[i], x2[order[1:]])
        yy2 = torch.minimum(y2[i], y2[order[1:]])

        w = (xx2 - xx1).clamp(min=0)
        h = (yy2 - yy1).clamp(min=0)
        inter = w * h
        union = areas[i] + areas[order[1:]] - inter
        iou = inter / union.clamp(min=1e-8)

        # Keep candidates with IoU below suppression threshold
        surviving_mask = iou <= iou_thresh
        order = order[1:][surviving_mask]

    return keep

# Test data with two overlapping boxes around the same object
b = torch.tensor([[10., 10., 50., 50.], [12., 11., 48., 52.], [100., 100., 150., 150.]])
s = torch.tensor([0.90, 0.85, 0.95])
retained = run_nms(b, s, iou_thresh=0.5)
print(f"Retained box indices after NMS: {retained}")  # Retains 2 (score 0.95) and 0 (score 0.90); suppresses 1
```
