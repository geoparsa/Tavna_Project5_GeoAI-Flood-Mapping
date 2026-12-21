# Model Architectures

This document describes the deep learning architectures implemented for flood mapping in this project.

All models perform binary semantic segmentation using 13-channel input patches with a spatial size of 256 × 256 pixels. Each model produces a single-channel output representing flood probability.

## 1. U-Net

**Framework:** PyTorch  
**Architecture:** U-Net  
**Input channels:** 13  
**Output channels:** 1  
**Base filters:** 32  
**Depth:** 4

### Architecture Overview

The U-Net architecture consists of three main components:

- **Encoder:** Four convolutional blocks progressively extract spatial features while reducing spatial resolution using 2 × 2 max-pooling.
- **Bottleneck:** A deeper convolutional block captures high-level features at the lowest spatial resolution.
- **Decoder:** Four upsampling stages reconstruct spatial information using transposed convolutions and skip connections from the corresponding encoder levels.

Each convolutional block contains two 3 × 3 convolutional layers, followed by batch normalization and ReLU activation.

The channel configuration is:

| Stage | Channels |
|---|---:|
| Encoder 1 | 32 |
| Encoder 2 | 64 |
| Encoder 3 | 128 |
| Encoder 4 | 256 |
| Bottleneck | 512 |
| Decoder 1 | 256 |
| Decoder 2 | 128 |
| Decoder 3 | 64 |
| Decoder 4 | 32 |
| Output | 1 |

A final 1 × 1 convolution generates the single-channel segmentation logits.

## 2. DeepLabV3+

**Framework:** PyTorch / Segmentation Models PyTorch  
**Architecture:** DeepLabV3+  
**Encoder:** ResNet34  
**Input channels:** 13  
**Output channels:** 1  
**Encoder initialization:** Random initialization (training from scratch)

### Architecture Overview

DeepLabV3+ combines a ResNet34 encoder with an Atrous Spatial Pyramid Pooling (ASPP) module and a decoder.

- **Encoder:** ResNet34 extracts hierarchical image features.
- **ASPP:** Captures contextual information at multiple spatial scales using atrous convolutions.
- **Decoder:** Combines high-level contextual features with lower-level encoder features to recover spatial details.

The model is configured to accept 13 input channels and produce one output channel.

Pretrained ImageNet weights are disabled in the active experiment. Therefore, the ResNet34 encoder is randomly initialized and trained from scratch.

The final output consists of a single-channel segmentation logit map.

## 3. SegFormer

**Framework:** PyTorch / Hugging Face Transformers  
**Architecture:** SegFormer  
**Backbone:** MiT-B2 (`nvidia/mit-b2`)  
**Input channels:** 13  
**Output channels:** 1  
**Encoder initialization:** Random initialization (training from scratch)

### Architecture Overview

SegFormer uses a hierarchical Transformer encoder, known as Mix Transformer (MiT), to extract multiscale representations.

The architecture consists of:

- **MiT-B2 Encoder:** A four-stage hierarchical Transformer backbone that extracts features at different spatial resolutions.
- **All-MLP Decoder:** Projects and combines multiscale encoder features using lightweight multilayer perceptron layers.
- **Segmentation Head:** Produces a single-channel output for binary flood segmentation.

The model is configured with 13 input channels and one output class.

Although the model configuration is loaded using the pretrained MiT-B2 configuration, pretrained model weights are disabled in the active experiment. Consequently, the model is trained from scratch.

The output logits are bilinearly upsampled to the original input resolution of 256 × 256 pixels.

## 4. TerraMind with Late Fusion and UPerNet Decoder

**Framework:** PyTorch / TerraTorch  
**Backbone:** `terramind_v1_small`  
**Pretrained weights:** Enabled  
**Input channels:** 13  
**Output channels:** 1  
**Encoder input size:** 256 × 256  
**Decoder channels:** 256  
**Auxiliary feature channels:** 32

### Architecture Overview

The TerraMind architecture combines a pretrained multimodal encoder with a custom feature-pyramid module, a UPerNet-style decoder, and an auxiliary convolutional branch for late fusion.

The model uses three native TerraMind modalities:

- **Sentinel-2 (S2L2A):** Six spectral bands — B2, B3, B4, B8, B11, and B12.
- **Sentinel-1 (S1GRD):** Post-event VV and VH bands.
- **DEM:** Elevation data.

The remaining four input channels are processed separately through an auxiliary convolutional branch:

- Pre-event Sentinel-1 VV and VH.
- Slope.
- Permanent water.

### 4.1. Multimodal TerraMind Encoder

The pretrained `terramind_v1_small` backbone is initialized through TerraTorch using the three native modalities: S2L2A, S1GRD, and DEM.

The encoder receives the corresponding inputs as separate modality tensors rather than treating all 13 channels as a single conventional image.

Four intermediate encoder representations are selected and converted into spatial feature maps for subsequent processing.

### 4.2. Learnable Feature Pyramid

Since the selected Transformer representations do not directly provide the required four spatial resolutions, a learnable Pyramid module transforms them into a four-level feature hierarchy.

The module uses:

- Transposed convolutions for spatial upsampling.
- A 1 × 1 convolution for channel projection.
- Max pooling for spatial downsampling.
- Batch normalization and GELU activation where specified.

The resulting feature levels provide different spatial resolutions for multiscale feature extraction.

### 4.3. UPerNet-Style Decoder

A custom UPerNet-style decoder combines Pyramid features through two main components.

**Pyramid Pooling Module (PPM)**

The deepest feature map is processed using adaptive average pooling at four scales:

`1 × 1`, `2 × 2`, `3 × 3`, and `6 × 6`.

The pooled features are projected, upsampled, and concatenated with the original deepest feature map to capture contextual information at multiple scales.

**Feature Pyramid Network (FPN)**

The decoder applies lateral projections and top-down feature fusion to combine information from different pyramid levels.

The resulting feature maps are upsampled to the highest spatial resolution, concatenated, and passed through a convolutional fusion layer.

### 4.4. Auxiliary Branch and Late Fusion

The four auxiliary channels — pre-event Sentinel-1 VV/VH, slope, and permanent water — are processed independently using two convolutional blocks.

This branch preserves their spatial information at the original input resolution.

Its output is concatenated with the upsampled UPerNet decoder features immediately before the final segmentation head. This operation implements **Late Fusion**.

### 4.5. Segmentation Head

The concatenated decoder and auxiliary features are processed through:

- A convolutional block with 64 output channels.
- A final 1 × 1 convolution producing one output channel.

The model returns a single-channel logit map, which is converted to flood probabilities using the sigmoid function. A threshold of 0.5 is used to generate binary predictions during evaluation.

### 4.6. Fine-Tuning Strategies

Two fine-tuning strategies are implemented using the same TerraMind architecture.

**TerraMind Full**

In the Full configuration, the pretrained TerraMind encoder, UPerNet-style decoder, auxiliary fusion branch, and segmentation head are all trainable.

The encoder and decoder use separate learning rates:

| Component | Learning Rate |
|---|---:|
| Encoder | 1e-5 |
| Decoder and Fusion | 1e-4 |

**TerraMind Frozen**

In the Frozen configuration, the pretrained TerraMind encoder remains frozen throughout training. Its parameters are excluded from gradient updates, and the encoder is kept in evaluation mode.

Only the UPerNet-style decoder, auxiliary fusion branch, and segmentation head are trainable.

| Component | Training Status |
|---|---|
| TerraMind Encoder | Frozen |
| Feature Pyramid | Trainable |
| UPerNet Decoder | Trainable |
| Auxiliary Fusion Branch | Trainable |
| Segmentation Head | Trainable |

The decoder and fusion components use a learning rate of 1e-4.

### 4.7. Common Training Configuration

Both TerraMind configurations use the following main settings:

| Parameter | Value |
|---|---|
| Backbone | `terramind_v1_small` |
| Pretrained weights | Enabled |
| Encoder input size | 256 × 256 |
| Decoder channels | 256 |
| Auxiliary channels | 32 |
| Batch size | 8 |
| Maximum epochs | 100 |
| Weight decay | 1e-4 |
| Early stopping patience | 15 |
| Gradient clipping | 1.0 |
| Prediction threshold | 0.5 |

Both configurations are evaluated using five-fold cross-validation.

**Implementation note:** The Pyramid module and UPerNet-style decoder are custom components implemented in the project code. The TerraMind backbone itself is provided through TerraTorch.

---

## General Model Output

All five architectures produce a single-channel logit map for binary flood segmentation.

During evaluation, sigmoid activation converts logits into probabilities, and a threshold of 0.5 is applied to obtain binary predictions.

The target classes are defined as:

- `1`: Flood
- `0`: Non-Flood
- `255`: Ignore label (excluded from loss and evaluation)
