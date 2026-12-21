# Training Strategy

This document describes the training procedures and experimental configurations used for the five deep learning models implemented in this project: U-Net, DeepLabV3+, SegFormer, TerraMind Full, and TerraMind Frozen.

## 1. Training Configuration

All deep learning models are trained as binary semantic segmentation models for flood mapping.

The main training configuration is summarized below:

| Parameter | Configuration |
|---|---|
| Task | Binary Semantic Segmentation |
| Input channels | 13 |
| Input patch size | 256 × 256 pixels |
| Output channels | 1 |
| Number of folds | 5 |
| Positive class | Flood (1) |
| Negative class | Non-Flood (0) |
| Ignore label | 255 |
| Prediction threshold | 0.5 |
| Random seed | 42 |
| Maximum training epochs | Model-dependent |
| Loss function | Combined BCE and Dice Loss |

All models use the same flood mapping dataset and five-fold spatial cross-validation framework to support a consistent experimental comparison.

Invalid input pixels and ignored target pixels are excluded from loss computation and evaluation.

The training configurations are adapted to the requirements of each architecture, while maintaining consistent dataset splits and evaluation principles.

## 2. Five-Fold Spatial Cross-Validation

A five-fold spatial cross-validation strategy is used to evaluate the generalization performance of the deep learning models.

The dataset is divided into five distinct folds. In each iteration, one fold is reserved for testing, while the remaining data are used for training and validation according to the predefined dataset manifests.

The process is repeated five times so that each fold is used exactly once as the test set.

### 2.1. Data Splits

Each fold contains three subsets:

- **Training set:** Used to optimize model parameters.
- **Validation set:** Used to monitor model performance, adjust the learning rate, and determine the best checkpoint.
- **Test set:** Reserved for final evaluation.

### 2.2. Spatial Separation

The dataset is organized using spatially defined patches and predefined fold assignments.

Spatial separation is applied to reduce the risk of spatial data leakage between training, validation, and test subsets.

### 2.3. Augmentation and Split Integrity

Data augmentation is applied exclusively to the training subset.

Original training patches and their augmented versions are included in the training process. Validation and test subsets contain only original, non-augmented patches.

The same predefined fold assignments are used across all five deep learning architectures to ensure a consistent comparison.

### 2.4. Cross-Validation Procedure

The five-fold evaluation follows this general procedure:

1. Select one fold as the test subset.
2. Use the remaining predefined training and validation subsets.
3. Train the model using the training data.
4. Monitor performance on the validation data.
5. Save the best-performing model checkpoint.
6. Evaluate the selected checkpoint on the held-out test fold.

This procedure is repeated until all five folds have been used as the test subset.

## 3. Data Augmentation

Data augmentation is applied to increase the diversity of training samples and reduce the effects of class imbalance in the flood mapping dataset.

An adaptive patch-level augmentation strategy is implemented separately for each fold and study region.

### 3.1. Adaptive Oversampling

Training patches are grouped into four flood-related categories:

- Very Low
- Low
- Medium
- High

The augmentation strategy adaptively oversamples underrepresented groups to improve the balance of the training dataset.

Oversampling is performed with replacement, while all original training samples are preserved.

The maximum augmentation rate is limited to 50% per group.

### 3.2. Spatial Transformations

Seven non-identity transformations from the D4 group are used:

- Rotation by 90°, 180°, or 270°.
- Horizontal flipping, optionally combined with rotation.

The same transformation is applied to both the input image and its corresponding segmentation mask to preserve spatial alignment.

### 3.3. Augmentation Scope

Augmentation is performed exclusively on the training subset.

No augmented samples are introduced into the validation or test subsets.

The augmentation process is performed independently for each fold and study region (Golestan and Khuzestan).

A fixed random seed is used to support reproducibility.

### 3.4. Online Augmentation

In addition to the pre-generated augmented dataset, the training pipeline supports optional online D4 augmentation.


## 4. Input Normalization

Input normalization is performed independently for each fold using statistics calculated from the original training patches.

### 4.1. Statistics Calculation

- Mean and standard deviation are calculated separately for each of the 13 input channels.
- Only original training samples are used (`is_augmented = 0`).
- Augmented samples, validation samples, and test samples are excluded from the calculation.
- Invalid pixels are excluded from the statistics.

### 4.2. Normalization Formula

Each input channel is normalized using:

```text
X_normalized = (X - mean) / std
```

To avoid division by zero or very small values, the standard deviation is limited to a minimum value of `1e-6`.

### 4.3. Invalid Pixel Detection

A pixel is considered invalid if any of the following conditions is met:

- At least one input channel contains a non-finite value or a value below -9000.
- All six Sentinel-2 bands are equal to zero.
- Sentinel-2 B8 is less than or equal to zero.
- Any Sentinel-2 band has a value below -0.05.

Invalid input pixels are set to zero after normalization.

### 4.4. Label Masking

Pixels with label value `255` are ignored during loss calculation and evaluation. They are not used as valid training targets.

### 4.5. Fold-Specific Statistics

Normalization statistics are calculated separately for each fold and saved as JSON files. The corresponding fold statistics are used consistently across the five models:

- U-Net
- DeepLabV3+
- SegFormer
- TerraMind Full
- TerraMind Frozen

This ensures consistent input normalization across model experiments.

## 5. Loss Function

The models use a combination of Binary Cross-Entropy (BCE) and Dice Loss for binary flood segmentation.

### 5.1. Combined Loss

The total loss is calculated as:

```text
Total Loss = 0.5 * BCE Loss + 0.5 * Dice Loss
```

Both loss components contribute equally to the optimization process.

### 5.2. Binary Cross-Entropy (BCE)

BCE measures the difference between predicted flood probabilities and ground-truth labels.

A positive class weight (`pos_weight`) is used to address class imbalance between flood and non-flood pixels.

### 5.3. Dice Loss

Dice Loss measures the overlap between predicted flood regions and reference flood masks.

It helps the models learn spatial overlap, particularly when flood pixels are less frequent than non-flood pixels.

### 5.4. Valid Pixel Masking

Pixels with label value `255` and pixels identified as invalid in the input data are excluded from loss calculation.

Only valid pixels contribute to the optimization process.

### 5.5. Model-Specific Settings

Although the combined BCE and Dice objective is used, some implementation details may differ between models, including:

- Positive class weighting (`pos_weight`).
- Dice calculation strategy.
- Numerical stabilization parameters.

These settings are defined in each model's training configuration.

## 6. Optimizer and Learning Rate Strategy

The models are trained using the AdamW optimizer.

### 6.1. Optimizer

AdamW is used to update model parameters during training.

Weight decay is applied to help reduce overfitting.

```text
Optimizer: AdamW
Weight Decay: 0.0001
```

### 6.2. Learning Rate

Learning rates are defined according to the model architecture and its trainable components.

For TerraMind:

- **Full Fine-Tuning:** The pretrained encoder uses a learning rate of `1e-5`, while the decoder, fusion modules, and segmentation head use `1e-4`.
- **Frozen Encoder:** The encoder parameters are frozen, and the trainable decoder, fusion modules, and segmentation head use a learning rate of `1e-4`.

For the other models, learning rates are specified in their respective training configurations.

### 6.3. Learning Rate Scheduling

A learning rate scheduler is used in training configurations where applicable to reduce the learning rate when validation performance stops improving.

The scheduler settings are defined separately for each model.

## 7. Training Control and Early Stopping

Training is monitored using validation performance to reduce overfitting and avoid unnecessary training epochs.

### 7.1. Maximum Epochs

The maximum number of training epochs is defined in each model's configuration.

For the TerraMind experiments:

```text
Maximum Epochs: 100
```

### 7.2. Early Stopping

Early stopping is used to stop training when validation performance does not improve for a predefined number of consecutive epochs.

The patience value depends on the model configuration.

For TerraMind:

```text
Early Stopping Patience: 15 epochs
```

### 7.3. Best Model Checkpoint

During training, model checkpoints are saved based on validation performance.

The checkpoint corresponding to the best validation result is retained for subsequent evaluation.

### 7.4. Gradient Clipping

Gradient clipping is applied in the TerraMind training configuration to limit excessively large gradients and improve training stability.

```text
Maximum Gradient Norm: 1.0
```

Other training-control settings are defined in each model's configuration.

## 8. Model-Specific Training Strategies

Five model configurations are used to compare different deep learning approaches for flood segmentation.

All models use the same input dataset, spatial cross-validation folds, preprocessing pipeline, and evaluation framework.

### 8.1. U-Net

- Architecture: Custom U-Net.
- Encoder and decoder are trained from scratch.
- Base number of filters: `32`.
- Network depth: `4`.
- Training uses the combined BCE and Dice loss.

### 8.2. DeepLabV3+

- Architecture: DeepLabV3+.
- Backbone: ResNet34.
- Input channels: `13`.
- The model is initialized without pretrained weights.
- The encoder and decoder are trained jointly.

### 8.3. SegFormer

- Architecture: SegFormer.
- Backbone: MiT-B2.
- The model is initialized without pretrained weights.
- The hierarchical Transformer encoder and segmentation decoder are trained jointly.
- Output logits are resized to the original patch resolution.

### 8.4. TerraMind Full Fine-Tuning

- Backbone: Pretrained TerraMind V1 Small.
- The encoder is trainable during the training process.
- Encoder learning rate: `1e-5`.
- Decoder, fusion modules, and segmentation head learning rate: `1e-4`.
- All trainable components are optimized jointly.

### 8.5. TerraMind Frozen Encoder

- Backbone: Pretrained TerraMind V1 Small.
- Encoder parameters are frozen and excluded from gradient updates.
- The encoder remains in evaluation mode.
- Decoder, fusion modules, and segmentation head remain trainable.
- Learning rate for trainable components: `1e-4`.

### 8.6. Comparison Strategy

The five configurations allow comparison between:

- CNN-based segmentation architectures (U-Net and DeepLabV3+).
- Transformer-based segmentation (SegFormer).
- Pretrained foundation-model transfer learning (TerraMind Full).
- Frozen-encoder feature extraction (TerraMind Frozen).

This comparison helps investigate the contribution of model architecture, pretrained representations, and encoder fine-tuning to flood mapping performance.

## 9. Checkpointing and Model Saving

Model checkpoints are saved during training to preserve the best-performing model for each fold.

### 9.1. Best Model Selection

- Model performance is monitored using validation results.
- The checkpoint with the best validation performance is selected.
- Each fold maintains its own model checkpoint.

### 9.2. Checkpoint Contents

Depending on the model implementation, saved checkpoints may contain:

- Model state dictionary (learned weights).
- Model configuration.
- Additional information required to reproduce or evaluate the model.

### 9.3. Training History

Training histories are saved to record the progress of each experiment.

They include relevant training and validation metrics and loss values across epochs.

### 9.4. Model Organization

Checkpoints and training histories are organized separately for each model and fold.

This organization supports independent evaluation, comparison, and reproducibility of the experiments.

## 10. Training Reproducibility

Several measures are used to improve the reproducibility and consistency of the experiments.

### 10.1. Random Seed

A fixed random seed is used to control random operations during training and data processing.

```text
Random Seed: 42
```

### 10.2. Consistent Data Splits

All five models use the same predefined five-fold spatial cross-validation assignments.

This ensures that model comparisons are performed using consistent training, validation, and test data.

### 10.3. Consistent Preprocessing

The same input features, patch dimensions, invalid-pixel handling, and fold-specific normalization statistics are used across model experiments.

### 10.4. Controlled Experiments

Model-specific hyperparameters are documented in their respective training configurations.

This allows the experiments to be repeated and their results to be compared under consistent data conditions.

**Note:** A fixed random seed improves reproducibility but does not necessarily guarantee identical results across different hardware or software environments.


## 11. Otsu Thresholding Baseline

Otsu thresholding is implemented as a traditional image-processing baseline to compare against the deep learning models.

Unlike deep learning approaches, this method does not require model training or backpropagation. It combines automatically determined Otsu thresholds with additional spectral, terrain, and spatial constraints.

### 11.1. Input Features

The method uses the following Sentinel-1 and auxiliary data:

- Pre-event Sentinel-1 VV and VH.
- Post-event Sentinel-1 VV and VH.
- VV and VH backscatter differences between pre-event and post-event images.
- Slope.
- Permanent water mask.

All input rasters are aligned to the post-event Sentinel-1 grid.

### 11.2. Otsu Threshold Calculation

Four independent Otsu thresholds are calculated:

- VV backscatter change.
- VH backscatter change.
- Post-event VV backscatter.
- Post-event VH backscatter.

The thresholds are calculated from histograms of valid pixels using 1024 histogram bins.

The Otsu thresholds are calculated independently for each study region without using ground-truth labels.

### 11.3. Flood Candidate Generation

Flood candidates are identified using the following conditions:

- Decreases in VV and VH backscatter between pre-event and post-event observations.
- Low post-event VV and VH backscatter values.
- Exclusion of permanent water bodies.
- Slope-based filtering.

Two alternative logical rules are evaluated for combining VV and VH change conditions:

- OR: at least one change condition must be satisfied.
- AND: both change conditions must be satisfied.

### 11.4. Spatial Post-processing

Additional spatial operations are applied to improve the resulting flood maps:

- Median filtering to reduce speckle noise.
- Removal of connected objects smaller than 20 pixels.
- Optional region growing to recover additional connected flood areas.

### 11.5. Parameter Optimization

The classification parameters are optimized independently for each study region using validation patches only (`patch_split = 1`).

The optimization includes:

- VV and VH threshold offsets.
- Post-event backscatter threshold offset.
- OR/AND decision rule.
- Maximum slope threshold.
- Region-growing option.

An initial parameter search is performed using a random subsample of up to 4 million validation pixels.

The top three parameter combinations are then evaluated using the complete spatial processing pipeline. The configuration with the highest validation F1-score is selected.

### 11.6. Independent Test Evaluation

After parameter selection, the final configuration is applied without further tuning.

The primary reported results are calculated on test patches (`patch_split = 2`).

Validation results are retained for parameter-selection analysis, while test results provide the main independent performance assessment.

The same valid ground-truth pixels used for deep learning model evaluation are used for Otsu evaluation.

### 11.7. Evaluation Metrics

The Otsu baseline is evaluated using:

- Accuracy
- Precision
- Recall
- F1-score (Dice)
- Intersection over Union (IoU)
- Cohen's Kappa

Results are reported separately for Golestan and Khuzestan, as well as for the pooled test pixels from both regions.

### 11.8. Output Products

The generated outputs are saved in `Model/Maps/Otsu/`.

They include:

- Binary flood classification maps.
- Error maps.
- Region-specific evaluation metrics.
- Selected parameter configurations.
- Combined test metrics for both study regions.

The error maps use the following encoding:

| Value | Meaning |
|---|---|
| 0 | True Negative (TN) |
| 1 | True Positive (TP) |
| 2 | False Positive (FP) |
| 3 | False Negative (FN) |
| 255 | NoData |
