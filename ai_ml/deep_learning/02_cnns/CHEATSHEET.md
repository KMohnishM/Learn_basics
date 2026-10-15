# Convolutional Neural Networks (CNNs) Cheatsheet

## 1. CNN Architecture Evolution Reference

| Architecture | Year | Authors / Lab | Depth (Layers) | Key Architectural Innovation |
| :--- | :---: | :--- | :---: | :--- |
| **LeNet-5** | 1998 | LeCun et al. | 5 | First practical CNN for digit recognition; tanh, average pooling |
| **AlexNet** | 2012 | Krizhevsky et al. | 8 | ReLU activation, Dropout, heavy augmentation, GPU-trained, won ImageNet |
| **VGG-16 / 19** | 2014 | Simonyan & Zisserman | 16 / 19 | Exclusively stacks homogeneous 3x3 convs; deep, uniform architecture |
| **Inception (GoogLeNet)** | 2014 | Szegedy et al. | 22 | Multi-scale branches; 1x1 convs for channel dimensionality reduction |
| **ResNet** | 2015 | He et al. | 18 - 152 | Residual skip connections $H(x) = F(x) + x$; enables 100+ layer networks |
| **EfficientNet** | 2019 | Tan & Le | Variable | Compound scaling: jointly scales depth, width, and resolution |
| **ConvNeXt** | 2022 | Liu et al. (Meta) | 18 - 152 | Modernized ResNet with 7x7 depthwise convs, inverted bottleneck, LayerNorm |

---

## 2. Spatial Dimension Output Formulas

```
General Output Dimension:
O = floor((I - K + 2*P - (D - 1)*(K - 1)) / S) + 1

Standard Conv2D (Dilation D=1):
O = floor((I - K + 2*P) / S) + 1

Transposed Conv2D (Fractionally Strided):
O = (I - 1) * S - 2*P + D*(K - 1) + OutputPadding + 1

Parameters in Conv2D Layer:
Weights = Cout * Cin * Kh * Kw
Biases  = Cout (if bias=True, else 0)
Total   = Cout * (Cin * Kh * Kw + (1 if bias else 0))
```

---

## 3. Pooling Layers Comparison

| Pooling Type | PyTorch Module | Operation | Gradient Flow | Key Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **Max Pooling** | `nn.MaxPool2d(k, s)` | $\max(\text{window})$ | Routes 100% of gradient to max pixel; 0 to rest | Captures dominant salient edges and textures |
| **Average Pooling** | `nn.AvgPool2d(k, s)` | $\text{mean}(\text{window})$ | Distributes gradient equally: $\frac{1}{k^2}$ to each pixel | Smooth spatial background downsampling |
| **Global Avg Pooling** | `nn.AdaptiveAvgPool2d((1,1))` | $\frac{1}{HW}\sum_{i,j} x_{i,j}$ | Scaled gradient: $\frac{1}{HW}$ across all spatial units | Replaces dense FC layers; resolution invariant |

---

## 4. Transfer Learning Strategy Decision Matrix

| Target Dataset Size | Domain Similarity to Source | Strategy | Backbone Action | Head Action | Learning Rates |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Small** (< 1,000) | **High** (natural photos) | Feature Extraction | Freeze all layers (`requires_grad=False`) | Train new linear head | Head: $10^{-3}$ |
| **Small** (< 1,000) | **Low** (radiology, SAR) | Partial Fine-Tuning | Freeze early blocks; unfreeze top 1 block | Train new linear head | Backbone: $10^{-5}$, Head: $10^{-3}$ |
| **Large** (> 50,000) | **High** (similar objects) | Full Fine-Tuning | Unfreeze entire network | Train new linear head | Backbone: $10^{-5}$, Head: $10^{-4}$ |
| **Large** (> 50,000) | **Low** (different physics) | Full / Scratch | Train all layers or initialize Kaiming | Train new linear head | All layers: $10^{-3}$ or $10^{-4}$ |

---

## 5. torchvision.models Quick Reference

```python
import torchvision.models as models

# ResNet-50 with latest V2 ImageNet weights
weights = models.ResNet50_Weights.DEFAULT
model = models.resnet50(weights=weights)

# ConvNeXt Tiny
convnext = models.convnext_tiny(weights=models.ConvNeXt_Tiny_Weights.DEFAULT)

# EfficientNet B0
effnet = models.efficientnet_b0(weights=models.EfficientNet_B0_Weights.DEFAULT)

# Freeze backbone and replace classification head (ResNet-50 example)
for param in model.parameters():
    param.requires_grad = False
model.fc = nn.Linear(model.fc.in_features, num_classes)
```

---

## 6. Common Augmentation Transforms Reference (torchvision.transforms.v2)

```python
import torchvision.transforms.v2 as T

train_transforms = T.Compose([
    T.ToImage(),
    T.RandomResizedCrop(size=(224, 224), scale=(0.08, 1.0), antialias=True),
    T.RandomHorizontalFlip(p=0.5),
    T.ColorJitter(brightness=0.2, contrast=0.2, saturation=0.2, hue=0.1),
    T.RandomErasing(p=0.2, scale=(0.02, 0.33), value=0),
    T.ToDtype(torch.float32, scale=True),
    T.Normalize(mean=[0.485, 0.456, 0.406], std=[0.229, 0.224, 0.225])
])

val_transforms = T.Compose([
    T.ToImage(),
    T.Resize(size=256, antialias=True),
    T.CenterCrop(size=(224, 224)),
    T.ToDtype(torch.float32, scale=True),
    T.Normalize(mean=[0.485, 0.456, 0.406], std=[0.229, 0.224, 0.225])
])
```
