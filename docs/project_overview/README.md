# Project Overview

## Project Title
**GeoAI-Based Flood Mapping Using Multi-Source Remote Sensing Data and Deep Learning**

## 1. Introduction

Floods are among the most significant natural hazards, causing considerable damage to human settlements, infrastructure, agricultural lands, and natural ecosystems. Accurate and timely flood extent mapping is essential for disaster management, damage assessment, and informed decision-making.

Remote sensing technologies provide valuable information for flood monitoring over large geographic areas. Synthetic Aperture Radar (SAR) imagery, in particular, enables flood observation under cloudy conditions and during both day and night. Optical satellite imagery and topographic information can further improve the characterization of flooded areas.

This project investigates the application of Geospatial Artificial Intelligence (GeoAI) and deep learning techniques for flood extent mapping using multi-source remote sensing data.

## 2. Project Objectives

The main objectives of this project are:

- To develop deep learning-based approaches for flood extent segmentation.
- To investigate the contribution of multi-source remote sensing and topographic data to flood mapping.
- To compare different deep learning architectures under a consistent experimental framework.
- To establish a traditional image-processing baseline using the Otsu thresholding method for comparison with deep learning approaches.

## 3. Study Areas

The project focuses on two flood-affected regions in Iran:

- **Golestan Province:** Aq Qala-Goomishan-Bandar torkaman flood-affected areas.
- **Khuzestan Province:**  areas in the southern Dezful–northern Ahvaz region.

These regions provide different geographic and environmental conditions for evaluating flood mapping methods.

## 4. Data Sources

The proposed framework integrates multiple geospatial datasets:

- **Sentinel-1 SAR:** VV and VH polarization channels from pre-flood and post-flood observations.
- **Sentinel-2 Optical Imagery:** Blue, Green, Red, Near-Infrared, and two Short-Wave Infrared bands.
- **Digital Elevation Model (DEM):** Elevation information derived from Copernicus DEM GLO-30.
- **Slope:** Terrain slope derived from the DEM.
- **Permanent Water:** Historical water information derived from the JRC Global Surface Water dataset.

The input data are prepared on a common 10 m output grid.

## 5. Deep Learning Models

Five deep learning configurations are investigated:

1. U-Net
2. SegFormer
3. DeepLabV3+
4. TerraMind Full
5. TerraMind Frozen

These architectures are evaluated for binary semantic segmentation of flooded and non-flooded areas.

## 6. Experimental Framework

The flood mapping task is formulated as a binary semantic segmentation problem:

- **Flood:** 1
- **Non-Flood:** 0
 ## NoData Handling and Invalid Pixel Masking

A consistent invalid-pixel handling strategy is applied to the 13-channel input data to identify pixels containing missing, non-finite, or physically invalid values.

### 1. Input NoData Threshold

The following threshold is defined:

- **NoData Threshold:** `-9000.0`
- **Source NoData Value:** `-9999`

Any input value smaller than `-9000`, as well as NaN and infinite values, is considered invalid.

The threshold-based approach allows the identification of NoData values without relying exclusively on an exact numerical match.

### 2. Sentinel-2 Validity Checks

Additional validity conditions are applied to the six Sentinel-2 bands (B2, B3, B4, B8, B11, and B12):

- Pixels where all six Sentinel-2 bands are simultaneously equal to zero are considered invalid.
- Pixels with non-positive B8 values are excluded.
- Pixels containing any Sentinel-2 reflectance value below `-0.05` are considered invalid.

These conditions are used to identify missing or potentially corrupted optical observations.

### 3. Unified Invalid Pixel Mask

The function `invalid_input_pixels()` combines the above conditions into a single spatial mask.

A pixel is marked as invalid if at least one of the following conditions is satisfied:

1. At least one of the 13 input channels contains a non-finite value or a value below the NoData threshold.
2. All six Sentinel-2 bands are equal to zero.
3. The Sentinel-2 B8 band contains a value less than or equal to zero.
4. At least one Sentinel-2 band contains a value below `-0.05`.

The resulting mask is used to identify pixels that should be excluded from valid model supervision and evaluation.

### 4. Label Encoding and Ignore Value

The segmentation labels use the following encoding:

| Label Value | Meaning |
|---|---|
| `0` | Non-Flood |
| `1` | Flood |
| `255` | Ignore / Invalid Label |

The value `255` is reserved for invalid or ignored target pixels. These pixels are excluded from loss and evaluation calculations rather than being treated as a separate land-cover or flood class.

### 5. Patch Configuration

The input data are organized into patches with the following spatial dimensions:

- **Input Channels:** 13
- **Patch Size:** 256 × 256 pixels
- **Ignore Label:** 255

This consistent handling strategy is intended to maintain valid input observations and reliable evaluation across the study areas. 

A spatial 5-fold cross-validation strategy is used to evaluate model performance while accounting for spatial separation between data subsets.

All deep learning models are evaluated using a consistent dataset organization and evaluation framework.

## 7. Baseline Method

In addition to deep learning approaches, the Otsu thresholding method is implemented as a traditional image-processing baseline.

This baseline provides a reference for assessing the improvements achieved by the deep learning models.

## 8. Evaluation

Model performance is assessed using standard binary segmentation metrics, including:

- Intersection over Union (IoU)
- Dice Coefficient
- F1-Score
- Overall Accuracy (OA)
- Precision
- Recall

The evaluation framework supports comparison of the selected architectures and the traditional baseline.

## 9. Project Repository

This repository contains the project documentation, data organization, preprocessing procedures, model implementations, training configurations, and evaluation results.

Large geospatial datasets and model checkpoints may be maintained separately due to their storage requirements.

