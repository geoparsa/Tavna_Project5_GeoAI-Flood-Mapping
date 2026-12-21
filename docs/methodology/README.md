# Methodology

## 1. Overview

This project presents a multi-source GeoAI framework for flood mapping using satellite imagery, topographic information, classical image thresholding, and deep learning techniques.

The methodology consists of several interconnected stages, beginning with the selection of study areas and preparation of multi-source geospatial data, followed by dataset construction, model development, flood prediction, map generation, and quantitative evaluation.

Two main approaches are investigated:

1. **Classical approach:** Otsu thresholding for flood detection.
2. **Deep learning approach:** Semantic segmentation using U-Net, DeepLabV3+, SegFormer, and TerraMind-based models.

The overall workflow is designed to provide a comparative assessment of traditional image processing and deep learning methods for flood mapping.

## 2. Study Areas and Data Preparation

Two flood-affected regions in Iran were selected:

- Aq Qala, Golestan Province (2019).
- Dezful, Khuzestan Province (2019).

The dataset integrates multiple remote sensing and topographic sources to represent both pre-event and post-event surface conditions.

The input data include:

- Sentinel-1 Synthetic Aperture Radar (SAR) imagery.
- Sentinel-2 multispectral imagery.
- Digital Elevation Model (DEM).
- Slope information.
- Permanent water information.

The Sentinel-1 data provide pre-event and post-event VV and VH polarization information, while Sentinel-2 contributes multispectral observations.

DEM and slope provide topographic information, and permanent water data help distinguish existing water bodies from newly inundated areas.

## 3. Multi-Source Data Integration

All input layers were prepared and aligned to a common spatial reference and grid to ensure pixel-level correspondence.

The final dataset consists of 13 input channels:

| No. | Input Channel |
|---:|---|
| 1 | Sentinel-1 Post-event VV |
| 2 | Sentinel-1 Post-event VH |
| 3 | Sentinel-1 Pre-event VV |
| 4 | Sentinel-1 Pre-event VH |
| 5 | DEM |
| 6 | Slope |
| 7 | Permanent Water |
| 8 | Sentinel-2 B2 |
| 9 | Sentinel-2 B3 |
| 10 | Sentinel-2 B4 |
| 11 | Sentinel-2 B8 |
| 12 | Sentinel-2 B11 |
| 13 | Sentinel-2 B12 |

The integrated dataset provides complementary information about surface reflectance, radar backscatter, and terrain characteristics.

Further details regarding data sources and preprocessing procedures are provided in the corresponding documentation directories.

## 4. Dataset Construction

The prepared spatial data were divided into image patches of 256 × 256 pixels.

Each patch contains 13 input channels and a corresponding reference flood label.

The reference labels use the following encoding:

| Value | Class |
|---|---|
| 0 | Non-Flood |
| 1 | Flood |
| 255 | Ignore / NoData |

Invalid pixels are excluded from model evaluation and loss calculations according to the validity criteria implemented in the dataset pipeline.

The resulting patch dataset provides a consistent input structure for all deep learning models.

## 5. Experimental Design

A five-fold spatial cross-validation strategy was adopted to evaluate model generalization.

The dataset is divided into training, validation, and test subsets for each fold.

The validation and test subsets are kept separate from the training data. Spatial separation is used to reduce the risk of spatial information leakage between subsets.

Data augmentation is applied exclusively to training samples, while validation and test samples remain unaugmented.

Each model is trained and evaluated using the same general fold structure to support comparative analysis.

Detailed information about the splitting strategy, augmentation, normalization, and training configurations is provided in `training_strategy/README.md`.

## 6. Classical Flood Mapping: Otsu Thresholding

As a traditional image-processing baseline, Otsu thresholding is implemented to identify potential flooded areas.

The method estimates thresholds from the intensity distributions of radar-derived features.

Four Otsu thresholds are calculated:

- Pre-event and post-event VV change.
- Pre-event and post-event VH change.
- Post-event VV backscatter.
- Post-event VH backscatter.

The thresholding procedure is combined with a parameter-search strategy to identify suitable flood-detection conditions.

Parameters are selected using validation data, including threshold offsets, logical combination rules, slope constraints, and spatial post-processing options.

Additional spatial operations, including median filtering, removal of small objects, and optional flood-region growing, are incorporated into the baseline workflow.

Permanent water information is also used to exclude existing water bodies from the resulting flood mask.

The final Otsu configuration is evaluated on the test subset.

## 7. Deep Learning-Based Flood Mapping

Five deep learning configurations are investigated:

1. U-Net
2. DeepLabV3+
3. SegFormer (MiT-B2)
4. TerraMind-Frozen
5. TerraMind-Full

The first three models represent conventional semantic segmentation architectures, while TerraMind-based configurations investigate the use of pretrained geospatial foundation model representations.

All models are designed to predict flood probabilities from the prepared multi-source input patches.

The TerraMind experiments include two configurations:

- **TerraMind-Frozen:** The pretrained encoder is frozen, and the decoder and fusion components are trained.
- **TerraMind-Full:** The encoder and the remaining trainable components are fine-tuned.

The TerraMind architecture also incorporates auxiliary input features through a late-fusion mechanism.

Detailed model architectures and their training configurations are documented in `model_architectures/README.md` and `training_strategy/README.md`.

## 8. Model Prediction and Flood Map Generation

After model training, the trained checkpoints are used to generate spatial flood predictions for both study areas.

A separate prediction strategy is applied to validation and test patches to ensure that predictions are generated using models that have not been trained on the corresponding patches.

### 8.1 Validation Prediction

Each validation patch is predicted using the model trained on the corresponding fold.

Since each validation patch belongs to only one validation fold, its prediction is generated by a model that did not use that patch during training.

This procedure produces out-of-fold validation predictions.

### 8.2 Test Prediction

For the test subset, all five fold-specific models are used.

Each model generates a flood probability map for the test patches. The resulting probability maps are averaged across the five models to produce the final ensemble probabilities.

This provides an ensemble-based prediction for the test areas.

### 8.3 Binary Flood Map Generation

The final flood probabilities are converted into binary flood maps using a threshold of 0.5:

- Probability greater than or equal to 0.5: Flood.
- Probability below 0.5: Non-Flood.
- Invalid or uncovered pixels: NoData.

The predictions are reconstructed into spatially referenced raster maps using the original patch coordinates and geospatial metadata.

For each model and study area, three GeoTIFF products are generated:

| Output | Description |
|---|---|
| Binary Map | Flood and non-flood classification |
| Probability Map | Continuous flood probability values |
| Error Map | Spatial representation of classification outcomes |

The error map uses the following encoding:

| Value | Meaning |
|---:|---|
| 0 | True Negative (TN) |
| 1 | True Positive (TP) |
| 2 | False Positive (FP) |
| 3 | False Negative (FN) |
| 255 | NoData |

Reference ground-truth maps and spatial maps identifying validation and test patches are also generated.

## 9. Model Evaluation

The performance of the models is assessed using five standard classification metrics:

- Intersection over Union (IoU).
- Dice Similarity Coefficient.
- Precision.
- Recall.
- Overall Accuracy (OA).

Two complementary evaluation strategies are employed:

### 9.1 Pixel-Based Evaluation

Confusion-matrix values are aggregated across all valid pixels before calculating the evaluation metrics.

This approach measures the overall pixel-level classification performance.

### 9.2 Patch-Based Evaluation

Metrics are calculated independently for each eligible patch and subsequently averaged.

Patches without reference flood pixels are excluded from patch-level averaging.

This approach provides an additional perspective on the consistency of model performance across individual patches.

The results are summarized using the mean and standard deviation across the five folds.

Further details and complete numerical results are provided in `evaluation/README.md`.

## 10. Comparative Analysis

The final stage compares the performance of the classical Otsu baseline and the five deep learning configurations.

The comparison considers both pixel-level performance and patch-level consistency.

In addition to numerical evaluation, the generated flood probability maps, binary classification maps, and error maps provide spatial information for examining model predictions.

The combined experimental framework enables an assessment of the capabilities and limitations of classical thresholding, conventional semantic segmentation architectures, and pretrained geospatial foundation models for multi-source flood mapping.


