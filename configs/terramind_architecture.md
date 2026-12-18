# TerraMind Architecture

This document describes the TerraMind segmentation implementation used in the flood-mapping experiments.

## Overview

The model combines a pretrained TerraMind V1 Small encoder, a learnable four-level feature pyramid, a UPerNet decoder, and a full-resolution late-fusion branch for auxiliary inputs.

**Output:** one-channel flood logits with spatial size `256 × 256`.

## Input channels

The HDF5 input tensor has 13 channels in this exact order:

| Index (0-based) | Channel |
|---:|---|
| 0 | Sentinel-1 after-flood VV |
| 1 | Sentinel-1 after-flood VH |
| 2 | Sentinel-1 before-flood VV |
| 3 | Sentinel-1 before-flood VH |
| 4 | DEM |
| 5 | Slope |
| 6 | Permanent water |
| 7 | Sentinel-2 B2 |
| 8 | Sentinel-2 B3 |
| 9 | Sentinel-2 B4 |
| 10 | Sentinel-2 B8 |
| 11 | Sentinel-2 B11 |
| 12 | Sentinel-2 B12 |

## Architecture flow

1. **Pretrained encoder — `terramind_v1_small`**
   - Built through TerraTorch.
   - Native modalities: `S2L2A`, `S1GRD`, and `DEM`.
   - Encoder inputs: six Sentinel-2 bands, post-flood Sentinel-1 VV/VH, and DEM.
   - Four intermediate transformer feature outputs are selected.

2. **Learnable feature pyramid (neck)**
   - Converts the selected transformer features into four spatial scales.
   - Uses transposed convolutions, a 1×1 convolution, and pooling.
   - Decoder feature width: 256 channels.

3. **UPerNet decoder**
   - Pyramid Pooling Module (PPM) on the deepest feature level.
   - Feature Pyramid Network (FPN) with top-down feature fusion.
   - PPM pooling scales: 1, 2, 3, and 6.
   - Multi-scale features are resized and concatenated.

4. **Auxiliary late-fusion branch**
   - Inputs: pre-flood Sentinel-1 VV/VH, slope, and permanent water.
   - Two convolution-BatchNorm-ReLU blocks.
   - Auxiliary feature width: 32 channels.
   - Fused with the decoder output at full spatial resolution.

5. **Segmentation head**
   - Convolution-BatchNorm-ReLU block with 64 channels.
   - Final 1×1 convolution produces one flood-logit channel.

## Full fine-tuning vs. frozen encoder

Both experiments use the same TerraMind architecture, pretrained initialization, data pipeline, decoder, auxiliary branch, and segmentation head.

| Component | TerraMind Full | TerraMind Frozen |
|---|---|---|
| Pretrained encoder | Trainable | Frozen |
| UPerNet decoder / neck | Trainable | Trainable |
| Auxiliary late-fusion branch | Trainable | Trainable |
| Segmentation head | Trainable | Trainable |
| Encoder learning rate | 1e-5 | Not applicable |
| Decoder + fusion learning rate | 1e-4 | 1e-4 |

For the frozen experiment, the encoder is kept in evaluation mode during training and its parameters do not receive gradient updates. The user confirmed that the frozen run used the same code/architecture, with the frozen experiment enabled rather than commented out.

## TerraMind training parameters

| Parameter | Value |
|---|---:|
| Backbone | `terramind_v1_small` |
| Pretrained weights | Enabled |
| Encoder input size | 256 |
| Decoder channels | 256 |
| Auxiliary feature channels | 32 |
| Batch size | 8 |
| Maximum epochs | 100 |
| Early-stopping patience | 15 |
| Minimum improvement | 1e-4 |
| Decoder/fusion learning rate | 1e-4 |
| Encoder learning rate (Full only) | 1e-5 |
| Warm-up steps | 200 |
| Optimizer | AdamW |
| Weight decay | 1e-4 |
| Scheduler | ReduceLROnPlateau |
| Scheduler factor / patience | 0.5 / 5 |
| Gradient clipping | 1.0 |
| Loss | 0.5 BCE + 0.5 Dice |
| Dice mode / smoothing | batch / 1.0 |
| Positive class weight | automatic, capped at 30 |
| Online augmentation | Disabled |
| Threshold | 0.5 (`>=`) |
| Random seed | 42 |
| Cross-validation | Spatial 5-Fold |

## Invalid-pixel handling and normalization

The implementation uses the same invalid-pixel mask and fold-specific normalization statistics as the other model training pipeline:

- Invalid if any channel is non-finite or below `-9000`.
- Invalid if all six Sentinel-2 channels are zero.
- Invalid if Sentinel-2 B8 (channel index 10) is non-positive.
- Invalid if any Sentinel-2 band is below `-0.05`.
- Per-band Z-score statistics are computed from valid pixels in original training patches only, separately for each fold.
- Invalid input pixels are set to zero after normalization.
- Label value `255` is ignored; flood is `1`, non-flood is `0`.

## Implementation note

The code selects four intermediate encoder outputs and reshapes transformer tokens into spatial feature maps. The implementation uses a learnable pyramid before UPerNet rather than assuming the transformer directly returns a conventional CNN feature pyramid.
